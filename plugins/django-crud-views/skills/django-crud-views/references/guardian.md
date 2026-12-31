# Per-object permissions (`crud_views_guardian`)

Scope: per-object permissions with django-guardian — `GuardianViewSet`, the `Guardian*ViewPermissionRequired`
views, strict mode and global fallback, nested Guardian ViewSets under the shared ancestor authorization, nested
create access (`cv_create_has_access`), creator grants, inherited child access, bulk actions, delete previews and the
Guardian manage page. The general nested/ancestor mechanism (`AncestorPolicy`, Read/Write pairs, `viewset.E267`/`E268`)
is in [actions-and-buttons.md](actions-and-buttons.md); this file covers what is Guardian-specific.

*Available since 0.4.0 (strict mode became the default in 0.6.0). Heavily changed in 1.0.0rc1 — see
[Changed in 1.0](#changed-in-10-checklist).*

Contents: [Setup](#setup) · [Views](#views) · [Assigning permissions and keys](#assigning-permissions-and-permission-keys) ·
[Strict mode](#strict-mode-and-global-fallback) · [Actors](#anonymous-and-inactive-actors) ·
[Nested Guardian ViewSets](#nested-guardian-viewsets) · [Create views](#create-views) ·
[Creator grants](#grant-the-creator-access-to-what-they-create) · [Inherited child access](#do-children-inherit-the-parents-grant-no-by-default) ·
[Child links](#parent-to-child-links-and-link-limits) · [Custom compositions](#custom-child-view-compositions-crud_views_guardiane001) ·
[Bulk](#bulk-actions-crud_views_guardianw002) · [Deletes](#delete-views-and-cascading-delete-previews) ·
[Manage page](#guardianmanageview) · [Changed in 1.0](#changed-in-10-checklist)

## Setup

```bash
pip install django-crud-views[guardian]   # django-guardian >= 3.3.1 (since 1.0.0rc1; was 2.4)
```

```python
INSTALLED_APPS = [..., "guardian", "crud_views_guardian.apps.CrudViewsGuardianConfig"]
AUTHENTICATION_BACKENDS = [
    "django.contrib.auth.backends.ModelBackend",
    "guardian.backends.ObjectPermissionBackend",
]
ANONYMOUS_USER_NAME = None
```

Then `python manage.py migrate`. The 3.3.1 minimum is needed for configured content-type grants, UUID object
permissions and the tested query budgets.

## Views

Swap `ViewSet` → `GuardianViewSet` and `*ViewPermissionRequired` → `Guardian*ViewPermissionRequired`.
`GuardianViewSet` rejects Resource models (`ValueError`).

```python
from crud_views_guardian.lib.viewset import GuardianViewSet
from crud_views_guardian.lib.views import (
    GuardianListViewPermissionRequired,      # GuardianParentPermissionMixin + GuardianQuerysetMixin + ListViewPermissionRequired
    GuardianCardListViewPermissionRequired,  # same, card list
    GuardianDetailViewPermissionRequired,    # GuardianParentPermissionMixin + GuardianObjectPermissionMixin + core view
    GuardianUpdateViewPermissionRequired,
    GuardianDeleteViewPermissionRequired,    # + GuardianDeleteRelatedObjectsMixin
    GuardianActionViewPermissionRequired,    # one-click ActionView
    GuardianCreateViewPermissionRequired,    # GuardianParentPermissionMixin + CreateViewPermissionRequired
)
from crud_views_guardian.lib.mixins import (
    GuardianObjectPermissionMixin, GuardianQuerysetMixin, GuardianParentPermissionMixin,
)

cv_author = GuardianViewSet(model=Author, name="author")

class AuthorListView(ListViewTableMixin, GuardianListViewPermissionRequired):
    cv_viewset = cv_author

class AuthorDetailView(GuardianDetailViewPermissionRequired):
    cv_viewset = cv_author
```

How each gate works:

| Mixin | Gate |
|---|---|
| `GuardianObjectPermissionMixin` (detail/update/delete/action) | `has_permission()` admits the actor only; `get_object()` checks the object permission, then `cv_action_enabled(user, obj)` — 403 on either. `cv_has_access(user, obj)` drives row buttons (`obj=None` → `False`) |
| `GuardianQuerysetMixin` (list/card) | `get_queryset()` filters with `guardian.shortcuts.get_objects_for_user(..., accept_global_perms=<view flag>, use_groups=True)`; the page itself is always admitted (`cv_has_access` → `True` when the key exists) |
| `GuardianParentPermissionMixin` | Validates the composition, applies Guardian actor rules, runs the shared ancestor guard on nested requests; no-op ancestry on top-level views |

For a property grid on a Guardian detail view put `ObjectDetailMixin` first:
`class BookDetailView(ObjectDetailMixin, GuardianDetailViewPermissionRequired)` ([detail-views.md](detail-views.md)).

## Assigning permissions and permission keys

```python
cv_author.assign_perm("view", user, author)       # grant (user or group)
cv_author.assign_perm("change", group, author)
cv_author.remove_perm("view", user, author)       # revoke
qs = cv_author.get_objects_for_user(user, "view", qs=None)   # strict helper, see below

from guardian.shortcuts import assign_perm          # raw guardian: use the qualified name
assign_perm(cv_author.permissions["view"], group, author)
```

Group grants count everywhere (`use_groups=True`).

**Keys are exact strings from `viewset.permissions`** (since 1.0.0rc1). An unknown, empty or non-string key
(`None`, int, bytes, list, dict) raises **`ValueError`** — before 1.0 it was `KeyError`. Replace `except KeyError`
with `ValueError`; non-strings are programming errors, not "no permission". Validation runs before the inactive-user
shortcut, queryset access and any Guardian write. No case/whitespace/Unicode normalization. Message:
`Invalid permission key 'view'. Valid keys: 'alpha', 'réviser', 'zebra'.` (sorted actual keys, `repr` each).

**Configured content-type defaults** (since 1.0.0rc1). `GuardianViewSet.default_permissions` discovers Permission rows
on the content type chosen by Guardian's `GUARDIAN_GET_CONTENT_TYPE`, custom permissions included; the key is the
codename minus the exact terminal `_<content_type.model>`, the value stays fully qualified.

- Default concrete resolver: Car → `app.view_car`; `PublisherProxy` → `app.view_publisher`.
- `GUARDIAN_GET_CONTENT_TYPE = "polymorphic.contrib.guardian.get_polymorphic_base_content_type"`: a Car ViewSet uses
  `app.view_vehicle` (querysets still return Cars); Vehicle's `inspect_status_vehicle` becomes key `inspect_status`.
  Child-only Car permissions (`child_only_car`) are **not** inferred or unioned. Before 1.0 Car inferred
  `app.view_car` and a valid `view_vehicle` grant raised `MixedContentTypeError`. Stored grant rows are not converted —
  audit them before deploying.
- An explicit `permissions` property override is used verbatim; an incompatible mapping (e.g. `app.view_car` under
  a Vehicle resolver) still raises Guardian's `MixedContentTypeError` — fix the config, don't catch it.
- Nonempty discovery is cached per ViewSet for the process; empty discovery retries. Set the resolver before
  startup; resolver/permission changes need a restart (or a fresh ViewSet).
- `viewset.E269` (declared `cv_permission`/ancestor keys vs model `Meta`) **skips** `GuardianViewSet`s, as checked
  ViewSet and as ancestor. An undeclared key on a Guardian view fails at request time instead.

**Missing view key** (since 1.0.0rc1). If a Guardian view's own `cv_permission` has no entry in `viewset.permissions`
(usually an unapplied migration), list/card and object requests raise `ImproperlyConfigured` naming ViewSet, view key
and permission key ("run `manage.py migrate`, restart a server started before the migration"); `cv_has_access` returns
`False` for everyone, superusers included, so the control is simply missing from hosting pages.

## Strict mode and global fallback

`cv_guardian_accept_global_perms = False` (default): model-level Django permissions are **not** a fallback, only
object/group grants count. It is a **per-view class attribute only**:

```python
class AuthorDetailView(GuardianDetailViewPermissionRequired):
    cv_viewset = cv_author
    cv_guardian_accept_global_perms = True   # model perm satisfies this view's own object gate / list filter
```

- Two views of one ViewSet can differ; the ViewSet never passes a value to its views.
- It covers only the view's **own** object gate or list filter, **never an ancestor** (since 1.0.0rc1; in 0.23–0.30 it
  also relaxed the parent check). Ancestor fallback is `AncestorPolicy(accept_global_perms=True)` on the ancestor's
  ViewSet — see [Nested](#ancestor-fallback-vs-view-fallback).
- **`GuardianViewSet(cv_guardian_accept_global_perms=...)` now fails** (since 1.0.0rc1) with a Pydantic
  `ValidationError` naming the per-view replacement — as keyword, `True` or `False`, or via `model_validate({...})`;
  nothing is registered. The key never changed access. Passed `True` → set the attribute on each view that should
  accept global perms; passed `False` → just drop it.
- **The ViewSet helper is always strict.** `GuardianViewSet.get_objects_for_user()` has no fallback option: object +
  group grants, active superuser gets everything, inactive user gets nothing. A list view with the fallback can show
  rows the helper doesn't return. For a query with fallback, call guardian's
  `get_objects_for_user(user, perm, qs, accept_global_perms=True)` directly. The policy object
  `crud_views_guardian.lib.viewset.STRICT_HELPER_POLICY` is a read-only `MappingProxyType`
  (`{"policy": "strict", "accept_global_perms": False, "use_groups": True}`).

## Anonymous and inactive actors

- `cv_guardian_anonymous_behavior` (view attribute, default `"redirect"`): `"redirect"` → login redirect, `"403"`,
  `"404"`. Applies on top-level and nested Guardian views.
- **Inactive users** (`is_active=False`, possible with `AllowAllUsersModelBackend`) get **no authority from any
  Guardian path**, superusers included (since 1.0.0rc1): every Guardian view answers 403 before resolving parent,
  object or formset fragment (list/card too; an HTTP DELETE gets 403, not 405); `cv_has_access`,
  `cv_create_has_access` return `False`, `get_objects_for_user` returns an empty queryset (after key validation), the
  delete-preview label filter shows nothing. No setting restores access.
- Revoking a grant or deactivating a user takes effect on the user's next request.

**Grant lifetime** (since 1.0.0rc1): package object and ancestor checks share one `ObjectPermissionChecker` per
**Python user object**; once an object's grants are loaded, later package checks on that user reuse them. Each
request has a fresh user, so this only matters in tests/shell/background tasks: **re-fetch the user** after changing
grants (`refresh_from_db()` does not reset it). `get_objects_for_user` and plain `user.has_perm(perm, obj)` neither
read nor fill this checker.

## Nested Guardian ViewSets

Since 1.0.0rc1 every nested request (plain, `*PermissionRequired`, Guardian, manage) is authorized by the **shared
ancestor guard** before the endpoint does any work: actor admission, then each URL ancestor outermost first (loaded
through its **ViewSet's** `get_queryset()`, missing → 404, gate denied → 403), then the endpoint's own gates. Ancestor
grants never replace the child's own gates (object grant, list filter, actor rules, state, forms), and vice versa.

Default pairs (settings `CRUD_VIEWS_ANCESTOR_PERMISSION_CASCADE=True`, `CRUD_VIEWS_ANCESTOR_READ_PERMISSIONS`,
`CRUD_VIEWS_ANCESTOR_WRITE_PERMISSIONS`; [settings.md](settings.md)):

| Endpoint | Nearest protected ancestor | Higher ancestors |
|---|---|---|
| Read: list, card list, detail, `ObjectDetailView`, polymorphic detail, `RedirectChildView`, manage | `view` | `view` |
| Write: create, update, delete (also their GET form), polymorphic create/update/delete/type selection, ordered up/down | `change` | `view` |
| formset fragment requests | their editor's pair | their editor's pair |
| `ActionView`, custom form views, workflow views, other custom endpoints | exact `actions` entry required (`viewset.E268`) | — |

So deleting a Book needs Publisher **`change`** (not `delete`). `cascade=False` on the requested ViewSet checks only
the nearest protected ancestor (all are still looked up).

### Core or Guardian parent

The **parent's own ViewSet class** decides how it is checked: a core `ViewSet` parent needs a **model** permission, a
`GuardianViewSet` parent an **object** grant (direct or group) on the resolved parent, strict by default.

```python
from crud_views.lib.viewset import ParentViewSet
from crud_views.lib.views import CreateViewParentMixin

cv_publisher = GuardianViewSet(model=Publisher, name="publisher")   # as ancestor: object grants, strict
cv_book = GuardianViewSet(model=Book, name="book", parent=ParentViewSet(name="publisher"))

class BookListView(GuardianListViewPermissionRequired):     # view on this Publisher + per-row filter
    cv_viewset = cv_book

class BookDetailView(GuardianDetailViewPermissionRequired): # view on Publisher + view on this Book
    cv_viewset = cv_book

class BookUpdateView(GuardianUpdateViewPermissionRequired): # change on Publisher + change on this Book
    cv_viewset = cv_book
    fields = ["title"]

class BookCreateView(CreateViewParentMixin, GuardianCreateViewPermissionRequired):  # change on Publisher; no add_book
    cv_viewset = cv_book
    fields = ["title"]
```

| Grant held on Publisher | Core `ViewSet` parent | `GuardianViewSet` parent |
|---|---|---|
| object grant only | denied | satisfied |
| model grant only | satisfied | denied (unless `accept_global_perms=True` on it) |

A Guardian child under a core parent used to check object grants on it: users with only an object grant **lose**
access, users with only a model grant **gain** it. Make the parent a `GuardianViewSet` to keep object-based protection;
`AncestorPolicy(provider="guardian")` on a core `ViewSet` is rejected.

### Ancestor fallback vs view fallback

```python
from crud_views.lib.viewset import AncestorPermissions, AncestorPolicy, ParentViewSet

cv_publisher = GuardianViewSet(model=Publisher, name="publisher",
                               ancestor_policy=AncestorPolicy(accept_global_perms=True))  # model OR object grant, as ancestor
cv_book = GuardianViewSet(model=Book, name="book", parent=ParentViewSet(name="publisher"))  # as ancestor: strict
cv_note = GuardianViewSet(model=BookNote, name="note", parent=ParentViewSet(name="book"))

class NoteListView(GuardianListViewPermissionRequired):
    cv_viewset = cv_note
    cv_guardian_accept_global_perms = True   # only this list's own filter; Book/Publisher ancestors unchanged
```

The Note list checks Publisher `view` (model or object), Book `view` (object only), then its own filter (accepts the
Note model perm). Neither setting relaxes the other: Publisher's fallback is shared by **all** descendants; a Book
model grant never opens the Note list.

### Removed parent fields

`cv_guardian_parent_permission` and `cv_guardian_parent_create_permission` are **removed** (since 1.0.0rc1). Declaring
either — constructor keyword or subclass attribute, even `None` or the old default — raises a Pydantic
`ValidationError` naming the replacement; nothing is registered. Nothing is translated automatically:

| Before | Now |
|---|---|
| `cv_guardian_parent_permission="view"` for list/detail/update/delete | list/detail keep `view`; update/delete need parent `change`. To keep `view`: `ancestor_policy=AncestorPolicy(write=AncestorPermissions(nearest="view", higher="view"))` on the **child** ViewSet |
| `cv_guardian_parent_create_permission` (`None` = inherit the parent key) | create is Write → parent `change`. The old `None` is **not** provider `"none"` |
| another parent key | `AncestorPolicy(read=..., write=..., actions={...})` on the **child** ViewSet |
| `cv_guardian_parent_permission=None` (skip the check) | `AncestorPolicy(provider="none")` on the **parent** ViewSet — skips its gate for every descendant; the parent is still resolved (404 if missing) and its `cv_action_enabled` still runs |
| child view's `cv_guardian_accept_global_perms` relaxed the parent | `AncestorPolicy(accept_global_perms=True)` on the parent ViewSet (shared by all descendants) |
| nested `ActionView` / custom form / workflow view | exact `actions` entry with a complete pair, else `viewset.E268` + `ImproperlyConfigured` at request |
| nested manage page | still needs manage mode + group, **and** normal ancestry |

### Custom endpoints need an exact entry

```python
cv_book = GuardianViewSet(
    model=Book, name="book",
    parent=ParentViewSet(name="publisher"),
    ancestor_policy=AncestorPolicy(
        write=AncestorPermissions(nearest="view", higher="view"),                 # deliberate: keep old parent "view"
        actions={"approve": AncestorPermissions(nearest="change", higher="view")},  # literal registered view key
    ),
)

class BookApproveView(GuardianActionViewPermissionRequired):   # parent change + Book change (own gate)
    cv_viewset = cv_book
    cv_key = "approve"
    cv_path = "approve"
    cv_permission = "change"
    cv_icon_action = "fa-solid fa-check"
    cv_action_label_template_code = "Approve"
    cv_action_short_label_template_code = "Approve"

    def action(self, context) -> bool:
        return True
```

Needed also with `cascade=False` and all-`"none"` ancestry. A key naming no registered endpoint → `viewset.E267`. A
top-level ViewSet rejects a nonempty `actions`.

### Boundaries that stay the application's

- **Ancestor querysets**: loaded via the ancestor **ViewSet's** `get_queryset()`; a `get_queryset()` on one of its
  views is not used — put soft-delete/tenant scope on the ViewSet.
- **Databases**: nested ancestor lookups, querysets, writes and authorization records use only `default`. Since
  1.0.0rc1 a nested write's `cv_get_db_alias()` asks `router.db_for_write(model, instance=obj)`; if that returns a
  non-default alias the request raises `ImproperlyConfigured` before any hook (also with `cv_atomic = False`). Don't
  force `default` to silence it; keep nested data on `default` or serve it top-level. Guardian gates raise
  `ImproperlyConfigured` when grant tables route elsewhere.
- **Mutations**: ancestor checks authorize the URL path, not every row an action changes (shared rows, an editable
  parent FK).
- **Links**: buttons check the immediate parent and known higher ancestors only; a visible link can still 403.

## Create views

**Top-level** (no parent): model-level `add_<model>` is checked; object grants never stand in for it.

**Nested** creates use `GuardianCreateViewPermissionRequired` to check the Write pair (parent `change` by
default) via the parent's provider. They require no model-level `add_<child>` permission. The create view calls
`cv_action_enabled(user, parent)` with the resolved parent even under `provider="none"`. A state refusal
returns 403 on the request. A missing URL parent returns 404.

The core `CreateViewPermissionRequired` also requires the child's model-level `add_<model>` permission.
Without it, the target's mode for `"permission"` hides or disables the create button. The user cannot open the form.

### `cv_create_has_access` decides nested create links

Since 1.0.0rc1 every package control targeting a nested Guardian create — child context buttons, child card actions,
navbar child items, create context actions/`key_target="create"` buttons on child object pages, create card actions,
parent and sibling buttons, the list page's create button, the create page's own controls, Cancel, M2M child pages and
the `view|cv_context_has_permission:"create"` filter — decides its own-permission step with
`cv_create_has_access(user, rendering_view, parent_obj)` on the **create view class**. Order at every consumer:
signed-in **active** actor (even under `provider="none"`; anonymous grants and inactive superusers never admit) →
known higher ancestor gates → immediate parent gate → `cv_create_has_access` → `cv_action_enabled(user, parent)`
(not for the permission-only filter). A denied gate skips the hook, even an override returning `True`.

- `rendering_view` is the real view **only when it belongs to the create's own ViewSet** (list page, object pages,
  row/card actions of that ViewSet); otherwise `None`. Overrides must handle both and must not assume a list view.
- `parent_obj` is the URL parent the request resolved — not the page object's FK, not `cv_get_parent_object()`. An
  override of `cv_get_parent_object()` on a child list no longer decides the create button. A view that did not run
  the ancestor guard (custom/non-CRUD) has no resolved parent. A missing parent denies the link for
  `"permission"` and skips state.
- The default hook repeats the bounded **immediate-parent** check (parent provider + fallback, create's nearest Write
  key; `provider="none"` skips only the permission). A direct call checks actor + immediate parent only — no higher
  ancestors, no state. For a complete direct link decision use `check_link_access`
  ([actions-and-buttons.md](actions-and-buttons.md)).
- An override of `cv_has_access` on a nested create **no longer affects any package link**.

```python
class BookCreateView(CreateViewParentMixin, GuardianCreateViewPermissionRequired):
    cv_viewset = cv_book
    form_class = BookCreateForm

    @classmethod
    def cv_create_has_access(cls, user, rendering_view, parent_obj):
        # rendering_view: a view of this create's own ViewSet, or None; parent_obj: resolved parent or None
        if not super().cv_create_has_access(user, rendering_view, parent_obj):
            return False                        # keep super(): an additional denial only
        return user.groups.filter(name="Editors").exists()
```

Custom `ContextButton.get_context` output is no longer corrected by the old list-page key rewrite (`key_target="create"`,
action key `create`): such a button now follows its actual target and can stay hidden — move the logic into the
target's `cv_create_has_access`.

### What the create access helpers accept (direct calls)

`cv_has_access(user, obj)` on a **nested** `GuardianCreateViewPermissionRequired` returns `False` for **every**
argument (parent, own child, `None`) since 1.0.0rc1. `cv_create_has_access` checks permission only:

| `parent_obj` | Result |
|---|---|
| Instance compatible with the declared parent's concrete model (proxy-declared parent included) | That row is checked as supplied (takes priority even if it also fits the child model) |
| Instance of the create's own model fitting **only** as a child, with a `ForeignKey` parent | Resolved via `ParentViewSet.get_attribute()`; the result must fit the parent's concrete model — answers as for that Book's Publisher |
| Own-model instance under `ManyToMany` nesting (`many_to_many_through_attribute`) | Denied (ambiguous); pass the parent explicitly |
| `None`, unrelated model, own child with empty/missing parent | Denied, superusers included |

Self-referential Folder: supplying `folder` checks that Folder's own PK; pass `folder.parent` for the containing row.
Under a resolver that distinguishes proxy and concrete types, supply the declared parent representation (a proxy-only
grant allows proxy input but denies concrete input).

**Parent-only non-create limitation:** ordinary links to a nested parent-only non-create view still ask its
`cv_has_access`; on a `PermissionRequired` base that asks a child model permission the request doesn't require, so the
link can be hidden while the request would succeed. A plain base uses its ordinary hook (`True`). Cancel skips
`cv_has_access` for this shape (checks actor, ancestors, immediate parent and state).

## Grant the creator access to what they create

Nothing grants per-object permissions automatically. In strict mode a user who just created an object **cannot see
it**: the success list filters it out and its detail 403s. Grant in `cv_form_valid`, after `super()` saved the object.
It's a DB write, so it belongs in the transaction (not `cv_on_commit`): a rollback also undoes the grants.

```python
class PublisherCreateView(CrispyViewMixin, MessageMixin, GuardianCreateViewPermissionRequired):
    cv_viewset = cv_publisher
    form_class = PublisherForm

    def cv_form_valid(self, context):
        super().cv_form_valid(context)                  # saves; self.object is set
        for perm in ("view", "change", "delete"):
            cv_publisher.assign_perm(perm, self.request.user, self.object)
```

On nested creates use the child ViewSet's `assign_perm` the same way (`CreateViewParentMixin` first in the bases),
unless children inherit access from the parent (next section). Nested writes run on `default`.

## Do children inherit the parent's grant? (No, by default)

A shipped Guardian child view checks the ancestors **and** the child row: a user with `view` on a publisher but no
grants on its books gets an **empty** book list and 403 on each book.

When the parent grant should cover the children, drop only the per-row gate and let the ancestor guard be the gate.
Since 1.0.0rc1 the guard protects **plain** nested views too (actor admission, parent object grant via the
`GuardianViewSet` parent's provider), so use plain views for the parent-grant-only endpoints:

```python
from crud_views.lib.views import DetailView, ListView, ListViewTableMixin


class BookListView(ListViewTableMixin, ListView):        # gate: Publisher view (object grant); all its books
    cv_viewset = cv_book
    table_class = BookTable
    cv_list_actions = ["detail"]


class BookDetailView(DetailView):                        # gate: Publisher view; cv_has_access is True
    cv_viewset = cv_book
    template_name = "catalog/book_detail.html"
```

- Don't use `PermissionRequired` bases here: they add the model-level `view_book` check.
- **Don't combine `GuardianParentPermissionMixin` with a core object/list view without the object/queryset mixin** (the
  pre-1.0 recipe `ParentGrantAccess(GuardianParentPermissionMixin) + DetailViewPermissionRequired`): it now fails
  `crud_views_guardian.E001` and raises `ImproperlyConfigured` at dispatch.
- Alternative for the list that keeps Guardian's `cv_guardian_anonymous_behavior`: stay on
  `GuardianListViewPermissionRequired` and skip only the filter with
  `def get_queryset(self): return super(GuardianQuerysetMixin, self).get_queryset()` (still parent-scoped).
- The create button no longer depends on the list class: any guard-run page of the ViewSet supplies the URL parent.
  It appears once the user also has the create's Write key on the parent (`change` by default).
- Update/delete as plain views would let anyone with parent **`change`** (the Write pair) edit/delete all children.
  Keep them on `GuardianUpdateViewPermissionRequired` / `GuardianDeleteViewPermissionRequired` for per-row grants unless
  that is intended.

## Parent-to-child links and link limits

`ChildContextButton`, child `CardAction` and a checked `LinkChildColumn` (the default since 1.0.0rc2) use the
**exact URL parent** for links to a Guardian list or card collection. Anonymous and inactive users are denied.
The parent check uses the parent's provider and fallback with the collection's nearest Read key. For example,
if Books declares `AncestorPolicy(read=AncestorPermissions(nearest="change", higher="view"))`, Publisher
`view` alone fails the parent check.

After the ancestor checks, the collection checks its own permission. By default,
`cv_has_access_for_parent(user, parent_obj)` calls `cv_has_access(user, None)`. Only if permission passes
does `cv_action_enabled(user, parent_obj)` run. The target can choose to hide or disable the control
[by refusal reason](actions-and-buttons.md#hide-or-disable-inaccessible-actions-since-0280) (`"permission"` or `"state"`).

- A **configuration error** in the parent check (required key missing from the parent's permission map, or auth
  records on a non-`default` database) raises `ImproperlyConfigured` **while the hosting page renders** the child
  action — not converted to a hidden control.
- Generated breadcrumbs check non-active container/object destinations; a denied one keeps its label without a URL.
- Direct `cv_has_access(user, child)` calls, site menus, DataPanel/DataView and other off-page callers do not
  automatically run these checks. Unknown higher ancestors are never looked up, so a visible link can still
  return 403. The destination authorizes the request.

## Custom child-view compositions (`crud_views_guardian.E001`)

Prefer the shipped `Guardian*ViewPermissionRequired` classes. `GuardianParentPermissionMixin` authorizes the URL
ancestors only; a custom nested **object** view also needs `GuardianObjectPermissionMixin`, a nested **list/card**
view `GuardianQuerysetMixin`, both **before** the core view class:

```python
from crud_views.lib.views import UpdateViewPermissionRequired
from crud_views_guardian.lib.mixins import GuardianObjectPermissionMixin, GuardianParentPermissionMixin


class BookUpdateView(GuardianParentPermissionMixin, GuardianObjectPermissionMixin, UpdateViewPermissionRequired):
    cv_viewset = cv_book
    form_class = BookForm
```

Since 1.0.0rc1 a missing or mis-ordered companion fails system check `crud_views_guardian.E001` **and** raises
`ImproperlyConfigured` at dispatch (even without running checks), before child rows load. Nested creates need no
object mixin. Keep cooperative `super()` calls in overrides — the check can't prove an override enforces access.

## Bulk actions (`crud_views_guardian.W002`)

The bulk toolbar shows an action to users holding the destination's **model permission**; object grants matter only
on submit, via `cv_bulk_has_permission(obj)` per record. Its default on `BulkFormViewPermissionRequired` returns `True`,
so on a `GuardianViewSet` the warning `crud_views_guardian.W002` fires. Implement it:

```python
class GuardianArchiveDocumentsView(ArchiveDocumentsView):
    def cv_bulk_has_permission(self, obj):
        return self.request.user.has_perm("documents.change_document", obj)
```

If `get_queryset()` already enforces the item policy, add `"crud_views_guardian.W002"` to `SILENCED_SYSTEM_CHECKS`.
W002 shows only in Django's checks (`check`, `runserver`, `migrate`), not on the manage page.

## Formset fragments and HTTP DELETE

- The AJAX formset-row request (`?template=...`) runs the editor page's gates first (since 1.0.0rc1): no object
  permission, revoked grant or disabled state → 403 and no row; missing target or wrong URL parent → 404; forged
  coordinates → 400.
- HTTP `DELETE` on Guardian delete views returns 405 (inactive users: 403). Post the confirmation form instead
  (`client.post(url, {"confirm": True})`).

## Delete views and cascading delete previews

With `cv_show_related_objects = True` on a `GuardianDeleteViewPermissionRequired`, related-object and protected-object
labels are filtered by per-object `view` instead of model permissions
([form-views.md](form-views.md) for the delete preview itself):

```python
class PublisherDeleteView(CrispyViewMixin, GuardianDeleteViewPermissionRequired):
    form_class = CrispyDeleteForm
    cv_viewset = cv_publisher
    cv_show_related_objects = True
```

- Viewable objects are eligible for labels (within `CRUD_VIEWS_DELETE_PREVIEW_LIMIT`, default 50, or
  `cv_delete_preview_limit`); others contribute only to aggregate counts, no placeholders.
- **Protected** (`on_delete=PROTECT`) labels appear only with `view` on that object; otherwise just the generic
  "blocked" notice (`has_protected_objects`). Protected entries are plain text (`url=None`). Hidden blockers still
  block deletion.
- Each model uses Guardian's content type and `view_<ct.model>`. The **delete view's** `cv_guardian_accept_global_perms`
  enables the global `<ct.app_label>.view_<ct.model>` fallback for labels (`PublisherProxy` → `app.view_publisher`;
  Car under the polymorphic-base resolver → `app.view_vehicle`).
- Since 1.0.0rc1: models without a grantable view permission (auto-created through tables, `default_permissions`
  without `view`) no longer 500 — no ordinary-user labels; active superusers keep core visibility.
- A custom `cv_filter_related_objects` must call `super()` (the Guardian filter replaces the core model-level filter)
  and narrow its result, never re-run the core filter.
- Multi-database: the actor and all auth/grant/content-type tables must be routed with the candidate's
  `_state.db`; otherwise no labels are shown (blocked state and counts unchanged).

## GuardianManageView

`GuardianViewSet.register()` auto-wires `GuardianManageView` at `<prefix>/manage/`. Access (since 1.0.0rc1, same as
core): an **active, authenticated member** of `CRUD_VIEWS_MANAGE_GROUP` (default `CRUD_VIEWS_MANAGE`), staff and
superusers included; `CRUD_VIEWS_MANAGE_VIEWS_ENABLED` = `"yes"` (default) / `"no"` / `"debug_only"`. Create the group
with `manage.py cv_manage_group`. A **nested** manage page is a Read endpoint and also needs normal ancestry; membership
never bypasses ancestors or grants. See [settings.md](settings.md).

The page uses the shared structured cards: **Permissions** (actor row, group/user direct grants, object counts),
**Ancestor policy**, **Hierarchy**, a compact **Guardian** card with the strict helper policy, and **Views** with a
per-view policy badge:

| Effective policy | When |
|---|---|
| strict | the view has an object or queryset gate and its flag is `False` |
| global fallback | same, flag `True` |
| not applicable | plain or manage views, and all create views (ancestors use the ancestor policy) |

Copied manage templates: `guardian_config.cv_guardian_accept_global_perms` is **gone** (renders empty). Read
`guardian_config.get_objects_for_user` (the strict dict) and `views.<key>.guardian_policy`
(`global_fallback_applicable`, `cv_guardian_accept_global_perms` — `None` when not applicable — and `effective_policy`:
`"strict"`, `"global fallback"`, `"not applicable"`):

```django
{% for view_key, view in views.items %}{{ view_key }}: {{ view.guardian_policy.effective_policy }}{% endfor %}
```

Stock cards consume `manage_permissions`, `manage_views`, `manage_guardian`; `crud_views/snippets/guardian/config_table.html`
remains only for explicit old includes. To inspect another user's access use the `cv_access` command or the opt-in
Access check card; `cv_manage_view` renders the manage data from the command line.

Custom class: `GuardianViewSet(..., manage_view_class="myapp.views.MyGuardianManageView")` (dotted path; priority) or
globally `CRUD_VIEWS_GUARDIAN_MANAGE_VIEW_CLASS` (`CRUD_VIEWS_MANAGE_VIEW_CLASS` for plain ViewSets). Subclass
`crud_views_guardian.lib.views.GuardianManageView`; overriding its authorization methods makes enforcing mode, actor,
membership and ancestry your responsibility.

## Changed in 1.0 checklist

| Symptom / old code | Fix |
|---|---|
| `ValidationError` constructing a `GuardianViewSet` | Remove `cv_guardian_accept_global_perms` (set it per view) and `cv_guardian_parent_permission` / `cv_guardian_parent_create_permission` (use `AncestorPolicy`) |
| Child update/delete/create now 403 | Write pair needs parent `change`; grant it or declare `write=AncestorPermissions(nearest="view", higher="view")` on the child ViewSet |
| Child view's `cv_guardian_accept_global_perms` no longer opens the parent | `AncestorPolicy(accept_global_perms=True)` on the parent ViewSet |
| Guardian child under core `ViewSet` parent changed access | Core parent = model perms; make the parent a `GuardianViewSet` for object grants |
| Nested `ActionView`/custom form/workflow view: `viewset.E268` | `actions={"<key>": AncestorPermissions(...)}` on its ViewSet |
| `crud_views_guardian.E001` | Add `GuardianObjectPermissionMixin` / `GuardianQuerysetMixin` before the core class, or use the shipped class |
| `except KeyError` around `assign_perm` etc. | `ValueError` |
| Override of `cv_has_access` on a nested create / `cv_get_parent_object()` on a child list no longer controls the create button | Override `cv_create_has_access` on the create view |
| Car ViewSet keys changed under polymorphic-base resolver | Keys come from the resolver's type (`view_vehicle`); move grants accordingly |
| Inactive users lost all access | Intended; no switch |
| Manage template shows empty global-fallback cell | Read `views.<key>.guardian_policy.effective_policy` |
