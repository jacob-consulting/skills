# Nesting, context buttons and action visibility

Nested (parent/child) ViewSets and their ancestor authorization, context buttons (`home`, `parent`, child, sibling,
filter, custom), which actions render where and for whom, hidden vs disabled actions, `⋯` action menus, toolbar/row
label modes and the public `check_link_access` checker. Button classes, variants, the label-mode floor
(`CRUD_VIEWS_LABEL_MODE_DEFAULTS`), leaf templates and form buttons are in [buttons.md](buttons.md); Guardian
specifics in [guardian.md](guardian.md).

**Contents:** [Nested ViewSets](#nested-resources-child-viewset) ·
[Ancestor authorization](#ancestor-authorization-since-100rc1) · [ViewSet labels](#viewset-verbose_name-override-since-100rc1) ·
[Context buttons](#context-buttons) · [Which object each hook receives](#which-object-each-hook-receives-since-100rc1) ·
[Disabling an action](#conditionally-disabling-an-action) · [Hide or disable](#hide-or-disable-inaccessible-actions-since-0280) ·
[Action menus](#action-menus-since-0280) · [Label modes](#toolbar-and-row-label-modes-since-100rc1) ·
[Tooltips](#action-tooltips-since-100rc1) · [Link access](#check_link_access-since-100rc1) ·
[Custom permissions](#a-permission-of-its-own-since-100rc1)

---

## Nested Resources (Child ViewSet)

Add `parent=ParentViewSet(name="author")` to the child ViewSet (`name` is the parent's **registry name**, not the
model or variable). Use `CreateViewParentMixin` on the child's create view to set the FK (place it before the
`CreateView*` base). Add `LinkChildColumn` to the parent table to link down.

```python
from crud_views.lib.viewset import ViewSet, ParentViewSet
from crud_views.lib.table import Table, LinkDetailColumn, LinkChildColumn
from crud_views.lib.views import CreateViewParentMixin, CreateViewPermissionRequired

cv_book = ViewSet(
    model=Book,
    name="book",
    parent=ParentViewSet(name="author"),  # URL: author/<author_pk>/book/...
)

class BookCreateView(CrispyViewMixin, MessageMixin, CreateViewParentMixin, CreateViewPermissionRequired):
    form_class = BookCreateForm          # no "author" field needed: the mixin sets it from the URL
    cv_viewset = cv_book
    cv_header_template_code = "New book for {{ parent_object }}"  # resolved parent, no extra query

class AuthorTable(Table):
    id = LinkDetailColumn()
    books = LinkChildColumn(name="book", verbose_name="Books")  # header only; cell text = child verbose_name_plural
```

`urlpatterns += cv_book.urlpatterns` too.

| `ParentViewSet` param | Default | Meaning |
|---|---|---|
| `name` | required | registry name of the parent ViewSet |
| `attribute` | parent's `name` | model attribute holding the FK to the parent |
| `pk_name` | `f"{parent.name}_pk"` | URL kwarg of the parent PK |
| `many_to_many_through_attribute` | `None` | set for an M2M parent relation instead of an FK |

- Nesting composes: a grandchild names its **immediate** parent. Every ancestor's PK is in the URL
  (`company/<company_pk>/department/<department_pk>/employee/<pk>/`); own object views still use `pk`.
- Child querysets are filtered by walking the parent chain; a mismatched `company_pk`/`department_pk` pair is 404.
- A parent may be registered later; it must resolve by URL construction. Cycles, unregistered parents or a relation
  that is not one supported field: `viewset.E266`. A Resource cannot be a parent (`viewset.E261`); it can be a
  nested **leaf** (its ORM ancestors are authorized before `cv_get_items()`/`cv_get_item()`; restricting rows to the
  URL parent is the loader's job — see [resources.md](resources.md)).
- **Nested ViewSets use only the `default` database** (since 1.0.0rc1): an explicit nondefault `.using()`, a router
  answer or a `cv_get_db_alias()` override raises `ImproperlyConfigured` where reached. `.using("default")` is fine.
  Top-level ViewSets keep routing.

---

## Ancestor authorization (since 1.0.0rc1)

**Breaking:** every nested request now resolves each ancestor in its URL and checks the ancestor permission its
operation needs **before** the endpoint does anything — for plain, `*PermissionRequired`, Guardian and manage views.
Before 1.0 a plain nested view checked no ancestor. Ancestor and own gates are independent: passing one never
waives the other. A plain child view without its own permission is still protected by its ancestors. Top-level
ViewSets do no ancestor work.

**Defaults** (global settings, read at startup, see [settings.md](settings.md)):

| Endpoint class | Pair (nearest / higher) |
|---|---|
| Read: list, card list, detail, `ObjectDetailView`, polymorphic detail, `RedirectChildView`, manage | `view` / `view` (`CRUD_VIEWS_ANCESTOR_READ_PERMISSIONS`) |
| Write: create, update, delete (**GET too**), polymorphic create/update/delete/type select, ordered up/down | `change` / `view` (`CRUD_VIEWS_ANCESTOR_WRITE_PERMISSIONS`) |
| formset fragment requests | the pair of the owning editor |
| generic `ActionView`, custom form views, workflow views, other custom endpoints | **exact `actions` entry required** when nested |

`CRUD_VIEWS_ANCESTOR_PERMISSION_CASCADE = True` (default): check every protected ancestor; `False`: only the
nearest protected one (all ancestors are still looked up — not a return to pre-1.0 behavior). So deleting a Book
under a Publisher needs Publisher `change`, not `delete`; a user with all Book perms but no Publisher perms gets 403.
The pair is chosen by the endpoint's **class**, never its key, HTTP method or `cv_permission`.

```python
from crud_views.lib.viewset import AncestorPermissions, AncestorPolicy, ParentViewSet, ViewSet

cv_book = ViewSet(
    model=Book,
    name="book",
    parent=ParentViewSet(name="publisher"),
    ancestor_policy=AncestorPolicy(
        # a nested generic action/custom form/workflow view needs a complete pair under its registered key
        actions={"approve": AncestorPermissions(nearest="change", higher="view")},
        # cascade=False, read=AncestorPermissions(...), write=AncestorPermissions(...) also possible
    ),
)
```

| `AncestorPolicy` field | Default | Scope |
|---|---|---|
| `provider` | `None` (`"model"` for `ViewSet`, `"guardian"` for `GuardianViewSet`) | this ViewSet **as an ancestor**; `"none"` = no permission gate (still resolved and relation-checked, and skipped when picking the nearest protected ancestor) |
| `accept_global_perms` | `False` | as an ancestor, Guardian provider only: accept the model perm instead of the object grant |
| `cascade` | `None` (setting) | requests **to this ViewSet** |
| `read` / `write` | `None` (setting) | requests to this ViewSet; complete `AncestorPermissions` |
| `actions` | `{}` | requests to this ViewSet; exact **registered** view key → pair (replaces read/write for it) |

- `AncestorPermissions(nearest=..., higher=...)`: both required, keys of the checked ancestor's permission map; a
  pair always replaces the whole inherited pair. A ViewSet never inherits `cascade`/`read`/`write`/`actions` from
  its ancestors; an ancestor's own `cascade` has no effect on descendants.
- `actions` keys are literal registered keys (`CardListView` registered as `card` → `actions["card"]`, not `"list"`).
- Errors: bad field/incomplete pair → pydantic `ValidationError`; `provider="guardian"` on a core `ViewSet`, or
  `accept_global_perms=True` without Guardian → `ValidationError` at construction; `cascade`/`read`/`write`/nonempty
  `actions` on a top-level ViewSet → `ValidationError`; unknown `actions` key → `viewset.E267`; nested custom
  endpoint without its entry → `viewset.E268` (+ `ImproperlyConfigured` at request); required key missing from a
  core ancestor model's permissions → `viewset.E269`.
- **Request order:** static validation → actor admission (anonymous → login redirect, inactive incl. superuser →
  403, if any ancestor is protected) → ancestors outermost first (lookup via the **ancestor ViewSet's
  `get_queryset(view)`**; missing/filtered → 404; denied gate → 403) → the endpoint's own permission/state/forms.
- Put soft-delete/tenant scope for all descendants in the **ancestor ViewSet's** `get_queryset` (a subclass of
  `ViewSet`); an ancestor *view's* `get_queryset` is not used. Resolved ancestors are kept per request;
  `cv_get_parent_object()`, `CreateViewParentMixin` and state checks reuse the immediate parent.
- A mixin before the crud-views base that loads the child object/list in `dispatch()` before `super().dispatch()`
  (e.g. `UserPassesTestMixin` whose `test_func` calls `get_object()`) gets `ImproperlyConfigured`. Do that work
  after `super().dispatch()`.
- URL-path authorization does not cover side effects: an editable `publisher` field lets an update move a Book to
  another Publisher unchecked — leave such FK fields out of the form. Shared rows, cascading deletes and custom
  actions touching other objects are the application's to authorize.
- Guardian ancestors, removed Guardian parent fields and `accept_global_perms`: [guardian.md](guardian.md).
  Diagnose denials with `cv_access` / the manage page access check.

---

## ViewSet `verbose_name` override (since 1.0.0rc1)

`ViewSet(verbose_name=..., verbose_name_plural=...)` renames the objects of one ViewSet without touching the model's
`Meta` — e.g. a nested `book` ViewSet shown as "titles". Every default label containing the object name follows:
header, paragraph, full action label, messages, breadcrumb container item, `LinkChildColumn` cell text and `Go to …`
title, and default `ChildContextButton` / `SiblingContextButton` labels (from the **target** ViewSet).

```python
from django.utils.translation import gettext_lazy as _

cv_book = ViewSet(model=Book, name="book", parent=ParentViewSet(name="author"),
                  verbose_name=_("title"), verbose_name_plural=_("titles"))
```

- Each field independent; no automatic plural. `None` = unset. `get_meta()` applies `capfirst()`; lazy values are
  translated per request. Blank plain string → `ValidationError` at construction (lazy values not checked).
- Explicit `cv_*_template_code`, `cv_breadcrumb_container_label`, `cv_breadcrumb_label_template_code` and a
  button's `label_template_code` still win. Short labels (`List`, `Delete`) are unchanged.
- Deletion summaries, 404 messages and permission codenames keep the model's names. Beats
  `Resource.Meta.verbose_name`; inherited by `GuardianViewSet` and polymorphic ViewSets.
- A ViewSet `name` registers once: don't declare a second `name="book"` ViewSet to get different labels.

---

## Context buttons

Every ViewSet has `context_buttons`, default `context_buttons_default()`: `home` (→ own `list`), `parent` (→ parent's
`list`; renders nothing without a parent), `filter` (`FilterContextButton`; only with `ListViewTableFilterMixin`).
Views render them by key via `cv_context_actions`; keys that are not a context button resolve as view keys
(`"update"`, `"delete"`, `"create"`, any registered `cv_key`).

```python
from crud_views.lib.view import (ContextButton, ParentContextButton, ChildContextButton,
                                 SiblingContextButton, FilterContextButton)
from crud_views.lib.viewset import context_buttons_default
```

All button types are pydantic models sharing these `ContextButton` fields:

| Field | Default | Meaning |
|---|---|---|
| `key` | required (`"filter"` on `FilterContextButton`) | key referenced in `cv_context_actions` |
| `key_target` | `None` | target view key in the own ViewSet (`ContextButton`, `ParentContextButton(key_target="list")`) |
| `label_template` / `label_template_code` | `None` | label; also used as short label and menu-item text |
| `template` / `template_code` | `None` | whole-button template (never folded into a menu; must handle `cv_disabled`) |
| `variant` | `None` = target view's `cv_action_variant` | `primary`/`secondary`/`tertiary`/`danger` (since 1.0.0rc1, see [buttons.md](buttons.md)) |
| `label_mode` | `None` | `"label"`/`"icon"`/`"both"` in the toolbar of every view of the ViewSet (since 1.0.0rc1; invalid → `viewset.E210`) |

`ChildContextButton(key, child_name, child_key="list")` goes **down** (needs `context.object`; the page object
becomes the parent PK). `SiblingContextButton(key, sibling_name, sibling_key="list")` (since 0.7.0) goes
**sideways** to another child of the same parent, reusing the parent PK from the URL (renders nothing without a
parent). `ParentContextButton` goes **up**. Parent/child/sibling buttons use the target ViewSet's `icon_header`.

```python
cv_author = ViewSet(
    model=Author, name="author",
    context_buttons=context_buttons_default() + [
        ChildContextButton(key="books", child_name="book", label_template_code="Books", label_mode="both"),
    ],
)

class AuthorDetailView(DetailViewPermissionRequired):
    cv_viewset = cv_author
    cv_context_actions = ["update", "delete", "books"]

cv_book = ViewSet(
    model=Book, name="book", parent=ParentViewSet(name="author"),
    context_buttons=context_buttons_default() + [
        SiblingContextButton(key="articles", sibling_name="article", label_template_code="Articles"),
    ],
)

class BookListView(ListViewPermissionRequired):
    cv_viewset = cv_book
    cv_context_actions = ["parent", "create", "articles"]
```

Replace the defaults entirely with `context_buttons=[ContextButton(key="home", key_target="list"), ...]`.

**View-level buttons (`cv_context_buttons`, since 0.7.0):** a list of the same types on one `CrudView`. It only
*defines*; a button renders only when its key is in `cv_context_actions`. A view-level button overrides a
ViewSet-level one with the same key, for that view only.

**The filter toggle (since 1.0.0rc1 follows label mode):** `FilterContextButton` follows the context label mode of
its declared key (`"filter"`, or e.g. `"search"` for `FilterContextButton(key="search")`). It has no target view, so
the list view's `cv_context_action_label_mode` does not affect it. `"icon"` (floor) = unchanged markup with hidden
label and tooltip; `"both"` = icon + visible label, no tooltip; `"label"` = text only. A project that already sets
`CRUD_VIEWS_LABEL_MODE_DEFAULTS["context"]` to `"both"`/`"label"` now changes the toggle too. Never folded into a
menu; no `cv_is_active`. A copied `crud_views/tags/context_action_filter.html` must use `hidden` (not `d-none`) and
branch on `cv_label_mode`. `cv_get_filter_icon()` is no longer called (since 0.30.0): set `CRUD_VIEWS_ICONS["filter"]`.

```python
CRUD_VIEWS_CONTEXT_ACTIONS_LABEL_MODE = {"filter": "both"}          # settings.py: every filter toggle
cv_context_buttons = [FilterContextButton(label_mode="label")]      # on one list view: text only
```

**Active state:** every button (except the filter toggle) gets `cv_is_active` when it points at the current view.

**POST actions (since 0.29.0 in the toolbar):** keys of POST-only views (`ActionView`, `OrderedUpView`/`OrderedDownView`)
work in `cv_context_actions`; the toolbar renders a hidden form + `data-cv-action="submit-form"` button. When placing
one manually: `{% cv_context_button "done" %}` plus `{% cv_context_action_form "done" %}` outside any `.btn-group`.

**Target check `viewset.E255` (since 0.27.1):** every configured button must resolve at startup — `key_target` on
the own ViewSet (`ContextButton`) or on the parent (`ParentContextButton`, which needs a parent); `child_name` a child
ViewSet with `child_key`; `sibling_name` with `sibling_key`; `list` may fall back to `card`. Skipped: buttons equal
to a `context_buttons_default()` entry, and subclasses overriding `get_context()` (override
`cv_check_target(viewset)` returning a message or `None` for custom types).

### Manual placement tags

| Tag / filter | Returns |
|---|---|
| `{% cv_context_button "key" [obj] %}` | Button in the toolbar's label mode, disabled or omitted on refusal |
| `{% cv_context_url "key" [obj] as url %}` | URL for a usable action, otherwise `None` |
| `cv_context_has_permission` filter | Permission only for a view key, including known ancestors |
| `{% cv_context_action_form "key" [obj] %}` | Hidden form only for a usable POST-only action |

The tags default to the view's object. For unknown keys the URL tag returns `None`, the other tags render
nothing and the filter returns `False`.

On refusal, the target's [mode for that reason](#hide-or-disable-inaccessible-actions-since-0280) decides
what `cv_context_button` renders. With `"hide"` it renders nothing. With `"disable"` it shows a disabled button
without a URL. `cv_context_url` returns `None` in both cases.

`view|cv_context_has_permission:"key"` skips state, so it can return `True` while state hides or disables a
button. To avoid empty wrappers, use `view.cv_get_context_buttons(keys=None, obj=None)`. It omits hidden
buttons and includes disabled ones with `cv_disabled=True` and `cv_url=None`.

### `cv_get_context()` signature (breaking, since 1.0.0rc1)

`CrudView.cv_get_context()` takes a keyword-only `location` and every button path passes it. An override with the
old four-parameter signature raises **`TypeError` on the first toolbar**:

```python
def cv_get_context(self, key=None, obj=None, user=None, request=None, *, location=None):
    context = super().cv_get_context(key, obj, user, request, location=location)
    ...
    return context
```

Direct calls must pass the actor: `view.cv_get_context(key, obj=obj, user=request.user)`. `user` omitted/`None` is
unsupported when nested gates need an actor and may raise; `view.request.user` is not inferred.

---

## Which object each hook receives (since 1.0.0rc1)

Every package link consumer — context/parent/child/sibling buttons, view-key toolbar and row actions, card own and
child actions, navbar items, Cancel, bulk toolbar, generated breadcrumbs — uses one check in the order **parent
gates → own permission (`cv_has_access`) → state (`cv_action_enabled`)**. **A permission denial skips state** (a
denied context's `cv_action_enabled=True` means "not evaluated").

| Hook | Receives |
|---|---|
| `cv_has_access(user, obj)` | only the target's **own** object; `None` for list/create targets |
| `cv_action_enabled(user, obj)` | own object for object views; **immediate parent** for a nested list/create; `None` for top-level list/create |

Changes from 0.30 (silent — review overrides):

| Control | `cv_has_access`: before → now | `cv_action_enabled`: before → now |
|---|---|---|
| Child context button, child card action, navbar child item | parent → `None` | parent → parent |
| Context button, row action, non-child card action | page/row → own or `None` | page/row → request object |
| Parent button | parent → own or `None` | parent → request object |
| Sibling button | `None` → `None` | `None` → shared parent |

- An override that read the **parent** from `obj` in `cv_has_access`: move a state rule to `cv_action_enabled`
  (which gets the parent), parent permissions to the destination's `ancestor_policy`, and a nested Guardian create
  rule to `cv_create_has_access(user, rendering_view, parent_obj)` ([guardian.md](guardian.md)).
- An override that read the **page object**: a Books list linked from a Book detail gets the Publisher in its state
  hook, not that Book. A rule about the Book belongs on the Book action's own page.
- **Nested targets check known ancestors** (immediate parent + known higher ones, per the destination's policy). With
  default policies, parent `view` without `change` removes child update/delete/create links and the bulk toolbar.
- **Missing guard state denies** a nested link (unguarded create/form pages, Resource leaves, non-CRUD views,
  direct calls). Unknown higher levels stay unchecked, never looked up.
- Core create state and `ParentContextButton` objects come from guard state, so a `cv_get_parent_object()`
  override no longer annotates or rescopes them: move shared parent customization to the parent ViewSet's
  `get_queryset()`. Only Cancel still calls `cv_get_parent_object()`.
- Each button follows its actual target: the old key-based correction of parent/sibling buttons and of custom
  `ContextButton.get_context` output (incl. `key_target="create"`) is gone.
- Malformed parent policy (missing parent permission key, nested operation without requirements, non-default DB)
  raises `ImproperlyConfigured` while rendering the host page, even for a user whose own access is denied.
- **Child-link parent permissions (#380):** `ChildContextButton` and child `CardAction` now check the destination's
  **nearest** ancestor key on the URL parent (core parent: model perm; Guardian parent: object grant, model fallback
  only with that parent's `AncestorPolicy(accept_global_perms=True)`; `provider="none"` skips it), then
  `cv_has_access(user, None)`, then state. Example: a user with Book `view` and Publisher `change` but no Publisher
  `view` loses the "Books" button (the Books GET already returned 403). Fix by granting Publisher `view`, not by
  weakening policy. Test both the rendered control and the direct GET, including an empty collection.
- Generated breadcrumbs: a denied non-active container/object item keeps its label with `url=None`; see
  [templates-and-navigation.md](templates-and-navigation.md).
- A visible link can still 403/404 (URL construction proves no authorization); requests remain authoritative.

---

## Conditionally Disabling an Action

*Available since 0.6.0.*

`cv_has_access` = "may this user do this at all?" (permission). `cv_action_enabled` = "is it applicable to this
object now?" (state). It runs only after permission passes. When `False` the button is **hidden** (or disabled, see
below) and a direct GET/POST returns 403 for an authenticated user (anonymous: login redirect). Calling the hook
directly grants nothing and ignores permission.

```python
class PersonDeleteView(CrispyViewMixin, MessageMixin, DeleteViewPermissionRequired):
    form_class = CrispyDeleteForm
    cv_viewset = cv_person

    @classmethod
    def cv_action_enabled(cls, user, obj=None):
        # obj is the Person row; members of a locked group cannot be removed.
        return not (obj and obj.group.filter(locked=True).exists())


class PersonCreateView(CrispyViewMixin, MessageMixin, CreateViewParentMixin, CreateViewPermissionRequired):
    cv_viewset = cv_person

    @classmethod
    def cv_action_enabled(cls, user, obj=None):
        return super().cv_action_enabled(user, obj) and obj is not None and not obj.locked  # obj = parent Group
```

Request enforcement: `CrudViewPermissionRequiredMixin.has_permission()` calls `cv_get_action_object()` (own object,
or immediate parent for nested no-object views) then `cv_action_enabled()`; Guardian: `GuardianObjectPermissionMixin.get_object()`
and `GuardianParentPermissionMixin.dispatch()`. Full API: [api-reference.md](api-reference.md).

---

## Hide or disable inaccessible actions (since 0.28.0)

An action is **inaccessible** when a permission gate (ancestors or `cv_has_access`) denies or `cv_action_enabled`
returns `False`. Default **hidden**; `"disable"` renders it greyed out. A mapping gives one of the two for each
refusal reason (since 1.0.0rc2).

| Where | Attribute | Values |
|---|---|---|
| Django settings | `CRUD_VIEWS_INACCESSIBLE_ACTIONS` | `"hide"` (default), `"disable"`, or a mapping with the keys `"permission"` and `"state"` |
| `ViewSet` | `inaccessible_actions` | `None` (use the setting), `"hide"`, `"disable"`, or a mapping with the keys `"permission"` and `"state"` |
| `CrudView` | `cv_inaccessible_actions` | `None` (use the ViewSet), `"hide"`, `"disable"`, or a mapping with the keys `"permission"` and `"state"` |

Resolved on the action's **target** view (`cv_get_inaccessible_actions()`), not the page showing it:

```python
class PublisherDeleteView(DeleteViewPermissionRequired):
    cv_viewset = cv_publisher
    cv_inaccessible_actions = "disable"  # greyed out on list rows, cards and the detail toolbar
```

**A mode for each reason (since 1.0.0rc2).** An action is refused for one of two reasons: `"permission"` when the
user lacks the permission, `"state"` when `cv_action_enabled` returned `False`. A mapping names the mode for each:

```python
class PublisherDeleteView(DeleteViewPermissionRequired):
    cv_viewset = cv_publisher
    # no delete button without the permission, a greyed-out one while the state refuses
    cv_inaccessible_actions = {"permission": "hide", "state": "disable"}
```

- Both keys are required, and each value is `"hide"` or `"disable"`. All four combinations are valid.
- Permission is decided first. An action that is refused for both reasons follows the `"permission"` entry.
- The first layer that declares a value supplies the whole value: the view, then the ViewSet, then the setting.
  A mapping is never completed from another layer.
- The mapping is a `dict`; a subclass of `dict` is accepted. Another mapping type, for example
  `types.MappingProxyType`, is rejected by the checks and by the ViewSet. The manage export carries the mapping as a
  value only when it is a plain dict with plain string keys and values.
- The classmethod `cv_get_inaccessible_action_mode(reason)` returns the mode for a reason:
  `PublisherDeleteView.cv_get_inaccessible_action_mode("state")` is `"disable"`. Another reason raises `ValueError`.
- In strict mode (`CRUD_VIEWS_STRICT`, default `DEBUG`), a value that is neither a mode nor a complete mapping, also
  one that an override of `cv_get_inaccessible_actions()` returns, raises `ImproperlyConfigured` when a refused
  control is resolved and by a call of `cv_get_inaccessible_action_mode()`, never for a usable action.
- With strict mode off, such a value hides the refused control and logs a warning each time the control is resolved;
  `cv_get_inaccessible_action_mode()` logs the warning and returns `"hide"`.
- The declared value is read-only: `cv_get_inaccessible_actions()` returns the string, or the mapping itself and not
  a copy.
- The mode decides only what is rendered. It is not access control: the target view checks each request as before.

Rendering, checks and limits, for a string and for a mapping:

- Applies to the toolbar, list rows, cards (child card actions too), menus, the manual tags and (since 1.0.0rc2)
  child table links (`LinkChildColumn`). For a child table link the target of the link decides, and its disabled
  cell is a `<span data-cv-disabled="…">` with the label and no link, not a button.
- Disabled action button = `<button type="button" disabled data-cv-disabled="permission|state">`: no URL, no
  `data-cv-action` / `data-cv-modal`, no hidden POST form. Resolved action data has `cv_disabled`,
  `cv_disabled_reason`, `cv_url=None`. Bootstrap's `pointer-events: none` suppresses the tooltip on disabled buttons.
- A custom `ContextButton(template=...)` receives the disabled data when the mode for the refusal reason is
  `"disable"`, from the string or from an entry of a mapping, and must branch on `cv_disabled`.
  Tag templates copied before 0.28.0 test both `cv_access` and `cv_action_enabled`: for a permission refusal
  `cv_access` is not `True`, for a state refusal `cv_access` is `True` and `cv_action_enabled` is `False`. An
  unchanged copy therefore keeps hiding the action for either reason; override the leaf
  `crud_views/tags/button/action.html` instead ([buttons.md](buttons.md)).
- **Missing core permission declaration (since 1.0.0rc1):** a missing/falsy `cv_permission` entry in the ViewSet's
  permission map denies everyone, **superusers included** (reason `"permission"`); opening the URL still raises the
  missing-permission assertion. Fix the declaration / run migrations.
- Checks: `crud_views.E104` (setting), `viewset.E207` (`cv_inaccessible_actions`); the ViewSet field via pydantic.
  All three name a missing key, an unexpected key or a wrong value of a mapping (since 1.0.0rc2).

---

## Action menus (since 0.28.0)

Fold less common actions of a list row, the context toolbar or a card into one dropdown (`⋯`). Each location has an
**inline keys** list: named actions stay buttons, all others go into the menu.

| Level | List rows | Context toolbar | Cards |
|---|---|---|---|
| Django settings | `CRUD_VIEWS_LIST_ACTIONS_INLINE` | `CRUD_VIEWS_CONTEXT_ACTIONS_INLINE` | `CRUD_VIEWS_CARD_ACTIONS_INLINE` |
| `ViewSet` | `list_actions_inline` | `context_actions_inline` | `card_actions_inline` |
| `CrudView` | `cv_list_actions_inline` | `cv_context_actions_inline` | `cv_card_actions_inline` (card views) |

`None` (default): no menu. `[]`: everything in the menu. `["detail"]`: `detail` inline, rest in the menu.

```python
class AuthorListView(ListViewTableMixin, ListViewPermissionRequired):
    cv_viewset = cv_author
    cv_list_actions = ["detail", "update", "delete", "up", "down"]
    cv_list_actions_inline = ["detail", "up", "down"]  # update and delete go into the menu


class AuthorCardListView(CardListViewPermissionRequired):
    cv_viewset = cv_author
    cv_card_actions = [
        CardAction(key="detail", label="Details", variant="primary", flex=True),
        CardAction(key="update", label="Edit"),
        CardAction(child_name="book", label="Books"),
    ]
    cv_card_actions_inline = ["detail"]  # cards match CardAction.key, or child_name for child actions
```

- **Resolution:** `CrudView` → `ViewSet` → setting, first value that **is not `None`** (`[]` on a view beats a
  ViewSet list), on the view that **renders** the group (unlike hide/disable). Getters
  `cv_get_list_actions_inline()`, `cv_get_context_actions_inline()`, `cv_get_card_actions_inline()`.
- **Matching:** the key as written in `cv_list_actions` / `cv_context_actions` (`"home"`, not `"list"`). Order kept;
  new actions land in the menu automatically.
- **Never folded:** context buttons with their own `template=` / `template_code=`, incl. the filter toggle. `up` /
  `down` can be folded but belong inline.
- **Hide/disable:** hidden actions appear nowhere; an all-hidden menu renders no toggle. Disabled items are
  `<button class="dropdown-item" disabled data-cv-disabled="…">`; an all-disabled menu still renders.
- **POST and modal** items work from the menu in rows, cards and (since 0.29.0) the toolbar.
- **Labels:** menu items show the target icon (`cv-icon-fw`) and short label (`cv_action_short_label`;
  `CardAction.label` on cards) in **every** label mode, with no automatic title/tooltip (since 1.0.0rc1). The active
  toolbar action is `.active` + `aria-current="page"` in the menu.
- **Toggle icon:** semantic icon `actions-menu` (default `fas:ellipsis`): `CRUD_VIEWS_ICONS = {"actions-menu": "fas:bars"}`
  ([icons.md](icons.md)). Row menus use Popper's fixed strategy. Needs the Bootstrap JS **bundle**.
- **Templates:** `crud_views/tags/actions_menu.html`, `actions_menu_toggle.html`, `actions_menu_item.html`; leaves
  `tags/button/menu_item.html`, `menu_item_label.html`, `container.html` ([buttons.md](buttons.md)). Overrides of
  `columns/actions.html`, `tags/context_actions.html` or `tags/card.html` must include `tags/button/container.html`
  (with `cv_buttons`, `cv_group`, `cv_location`) to get the menu.
- **Custom loops:** `view.cv_get_list_action_group(obj)`, `cv_get_context_action_group(obj=None)`,
  `cv_get_card_action_group(obj)` return an `ActionGroup` (`inline`, `menu`, `all`) — always; with the menu off,
  everything is in `inline` and `menu` is empty.
- **Checks:** `crud_views.E105` (setting not `None`/list of strings), `viewset.E208` (view attribute),
  `viewset.W290` (a view's **own** inline key isn't among that location's actions — typo; ViewSet/setting values
  are never checked).

---

## Toolbar and row label modes (since 1.0.0rc1)

Toolbar and row buttons are icon-only by default (floor `"icon"`). A **label mode map** (dict key → `"label"` |
`"icon"` | `"both"`) names keys that look otherwise. Keys are the configured keys (`"home"`, not `"list"`).

| Level | List rows | Context toolbar |
|---|---|---|
| Django settings | `CRUD_VIEWS_LIST_ACTIONS_LABEL_MODE` | `CRUD_VIEWS_CONTEXT_ACTIONS_LABEL_MODE` |
| `ViewSet` | `list_actions_label_mode` | `context_actions_label_mode` |
| `CrudView` | `cv_list_actions_label_mode` | `cv_context_actions_label_mode` |
| Getter | `cv_get_list_actions_label_mode()` | `cv_get_context_actions_label_mode()` |

The map is selected **whole** (`CrudView` → `ViewSet` → setting, first not `None`; `{}` on a view replaces the
ViewSet's). `cv_get_action_label_mode(location, key)` gives one key's mode.

Two similarly named view attributes:

| Attribute | Type | Set on | Meaning |
|---|---|---|---|
| `cv_context_actions_label_mode` | dict | the page showing the toolbar | "on my toolbar, key X looks like this" |
| `cv_context_action_label_mode` | str | the view a button opens | "wherever a toolbar points at me, I look like this" |

```python
class ProjectCreateView(CreateViewPermissionRequired):
    cv_action_variant = "primary"
    cv_action_short_label_template_code = "New project"
    cv_context_action_label_mode = "both"   # icon + text in every toolbar (home/parent/child/sibling too); rows unaffected

class AuthorListView(ListViewTableMixin, ListViewPermissionRequired):
    cv_viewset = cv_author
    cv_context_actions_label_mode = {"create": "both"}
    cv_list_actions_label_mode = {"detail": "label"}
```

Context order (first that decides wins): page's own `cv_context_actions_label_mode` → `ContextButton.label_mode` →
ViewSet map / setting map → target view's `cv_context_action_label_mode` → `CRUD_VIEWS_LABEL_MODE_DEFAULTS["context"]`.
Rows: the list map → `"list"` floor; rows never read a button's `label_mode` or `cv_context_action_label_mode`. Folded
menu items ignore the mode. Full rules, the floor, card and form modes: [buttons.md](buttons.md).

A labelled button shows its **short** label, no `title`/tooltip. An `"icon"` button whose icon is empty raises
`ValueError` under `CRUD_VIEWS_STRICT` (default `DEBUG`; pytest-django runs with `DEBUG=False`, so set
`CRUD_VIEWS_STRICT = True` in test settings) and otherwise renders as `"label"` with a warning.

| Check | Meaning |
|---|---|
| `crud_views.E106` | a `CRUD_VIEWS_*_ACTIONS_LABEL_MODE` setting is not a dict of key → valid mode |
| `viewset.E211` | a view's `cv_*_actions_label_mode` is not `None` or such a dict |
| `viewset.E210` | invalid `ContextButton.label_mode`, `cv_context_action_label_mode`, card/form mode |
| `viewset.W291` | a view's **own** map names a key not among that location's actions (typo) |
| `viewset.W292` | a toolbar key resolves to `"icon"` (target-view default included) while the target has no `cv_icon_action` (folded keys, own-template buttons, `get_context()` overrides not checked) |

---

## Action tooltips (since 1.0.0rc1)

**Silent break:** icon-only context and list actions now use the **short** caption as `cv_title` / tooltip (full
caption as fallback); the hidden full `cv_label` (accessible name) is unchanged. `"label"`/`"both"` buttons and all
menu items get no generated title or tooltip; the context menu's native-title branch is gone. Tests asserting the
long title (`"Create new author"`) must expect the short one. Copied button/menu leaves must migrate via the recipes
in [buttons.md](buttons.md). Card caption precedence is unchanged (card label, short, full, key).

---

## `check_link_access` (since 1.0.0rc1)

Public, stable-at-1.0 checker for custom Python (dashboards, custom buttons, background code) that needs the same
**permission + state** decision as package buttons:

```python
from crud_views.lib.link_access import LinkAccess, check_link_access

# check_link_access(target, user, *, obj=None, known_ancestors=()) -> LinkAccess
result = check_link_access(BookDetailView, user, obj=book, known_ancestors=[publisher])  # object target
result = check_link_access(BookListView, user, known_ancestors=[publisher])             # nested collection: no obj
result = check_link_access(NoteListView, user, known_ancestors=[book, publisher])       # nearest first
if result:            # ALLOWED is truthy; DENIED_PERMISSION / DENIED_STATE are falsy
    ...
```

- `LinkAccess.ALLOWED`, `DENIED_PERMISSION` (state not asked), `DENIED_STATE`. Compare members, not strings. No
  import from `crud_views.lib`.
- `target` = the exact view **class** registered on its ViewSet (a subclass merely inheriting `cv_viewset`/`cv_key`
  is not registered). `known_ancestors` = list/tuple, nearest first, aligned with the declared ancestry; `None`
  slots/short lists = unchecked levels. Missing immediate parent → `DENIED_PERMISSION`.
- Raises `ImproperlyConfigured` (`check_link_access …` prefix) for: no/unregistered target, view instance, bad
  container (`None`, iterator, QuerySet), wrong ancestor type, wrong own-object type, missing `obj` for an object
  target, `obj` for a list/create target, more slots than levels, any slot for a top-level target. Hook and gate
  configuration errors propagate.
- Loads nothing, checks no membership or queryset; an allowed link may still 404/403. Takes no request or rendering
  view (a nested Guardian create hook gets `rendering_view=None`).
- The built-in table link columns `LinkChildColumn`, `LinkDetailColumn` and `UUIDLinkDetailColumn` make the same
  full decision, permission and then state, by default (keyword-only `check_access=True`, since 1.0.0rc2);
  `check_access=False` on one column skips the check for that column. Not adopted automatically by
  DataPanel/DataView, site menus or direct `cv_has_access` callers.
  The template filter `cv_context_has_permission` stays permission-only.

---

## A permission of its own (since 1.0.0rc1)

A non-CRUD view (`CustomFormViewPermissionRequired`, `CustomFormNoObjectViewPermissionRequired`,
`ActionViewPermissionRequired`) can require a custom permission: declare it on the model, then set the
**stripped** key (codename minus the exact `_<model_name>` suffix) as `cv_permission`.

```python
class Author(models.Model):
    class Meta:
        permissions = [("contact_author", "Can contact an author")]   # makemigrations + migrate

class AuthorContactView(CrispyViewMixin, CustomFormViewPermissionRequired):
    cv_key = "contact"
    cv_path = "contact"
    cv_viewset = cv_author
    cv_permission = "contact"          # contact_author -> "contact"; change_book_status on Book stays as is
    form_class = AuthorContactForm
```

`viewset.E269` reports at startup a `*PermissionRequired` view whose `cv_permission` is not declared on its
ViewSet's model, and a nested ViewSet whose read/write/`actions` pair names a key the ancestor model does not
declare (core ViewSets only; Guardian, Resource and `"none"` ancestors skipped). A nested custom endpoint also needs
its `ancestor_policy.actions` entry (`viewset.E268`).
