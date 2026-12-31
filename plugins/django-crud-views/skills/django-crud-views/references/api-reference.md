# django-crud-views API Reference

Every `ViewSet` field, every common `CrudView` attribute and hook, the shipped view classes, context buttons and card
actions, mixins, table columns, crispy helpers, and the import cheatsheet of the stable public API in 1.0.0rc1. Topic
files hold the long explanations; this file is the lookup table and links to them.

## Table of Contents
1. [Public API tiers](#public-api-tiers)
2. [ViewSet](#viewset)
3. [ParentViewSet](#parentviewset)
4. [CrudView attributes and hooks](#crudview-attributes-and-hooks)
5. [View Classes](#view-classes)
6. [Modal rendering (cv_modal)](#modal-rendering-cv_modal)
7. [Context Buttons](#context-buttons)
8. [Mixins](#mixins)
9. [Bulk actions](#bulk-actions)
10. [Table & Columns](#table--columns)
11. [Forms & Crispy](#forms--crispy)
12. [Filtering](#filtering)
13. [Formsets](#formsets)
14. [Conditional Field-Groups](#conditional-field-groups)
15. [Polymorphic Models](#polymorphic-models)
16. [Settings](#settings)
17. [Import Paths Cheatsheet](#import-paths-cheatsheet)
18. [Asset registry](#asset-registry-crud_viewslibassets)
19. [System check: viewset.W280](#system-check-viewsetw280-unknown-cv_-attribute)
20. [Dynamic cancel and success target](#dynamic-cancel-and-success-target-cv_cancel_keys-cv_success_keys)

---

## Public API tiers

*Since 1.0.0rc1* the package follows semver for its **stable** public API: the names in the
[cheatsheet](#import-paths-cheatsheet), the documented `cv_*` attributes and hooks of those classes, every documented
`CRUD_VIEWS_*` setting, and the system-check IDs (never renumbered or reused). Everything else is internal and may
change in any release:

- any module or name not listed in the cheatsheet (deep submodule paths such as `crud_views.lib.views.form`,
  `crud_views.lib.views.delete`, `crud_views.lib.table.columns` still import but carry no promise);
- every `_`-prefixed name;
- `crud_views.lib.settings.crud_views_settings` (the settings singleton is **internal**; configure the Django settings);
- anything crud_views imports from its dependencies.

**Provisional** names (may change in a minor release, with changelog and migration notes): `cv_is_modal_request`,
the `crud_views.lib.deletion` API, the `crud_views.lib.conditional` API, `crud_views_workflow.lib.run_transition`,
`crud_views_object_detail.lib.conf.CrudViewsObjectDetailSettings`. **Experimental**: everything in
`crud_views_experimental.navigation` (opt-in app). Stable names that get removed are deprecated first
(`DeprecationWarning` for the rest of the major cycle).

Always import from the package path shown in the cheatsheet, never from the submodule the class happens to live in.

---

## ViewSet

```python
from crud_views.lib.viewset import ViewSet

cv_author = ViewSet(
    model=Author,           # required: Django model class (or a Resource subclass, see resources.md)
    name="author",          # required: identifier, used in URL names and registry; registers once
    prefix="authors",       # URL path prefix (defaults to name)
    app="myapp",            # URL namespace (optional)
    pk=None,                # URL regex for the pk; None (default) = auto-detected from the model's pk
                            # field (UUIDField → ViewSet.PK.UUID, auto fields → PK.INT, Char/Slug → PK.STR).
                            # Override with a ViewSet.PK constant (INT, UUID, STR, HEX) — not a bare "UUID" string
    pk_name="pk",           # URL parameter name (default "pk")
    parent=ParentViewSet(name="publisher"),  # for nested resources
    ordering="-created_dt", # default queryset ordering (applied in ViewSet.get_queryset)
    icon_header="far:user", # icon value for the page header (icons.md)
    context_buttons=[],     # buttons available to cv_context_actions; default context_buttons_default()
    verbose_name=None,      # (since 1.0.0rc1) object name override, str or gettext_lazy; None = model Meta
    verbose_name_plural=None,  # (since 1.0.0rc1) plural override; no automatic plural
    extends=None,           # base template for every view of this ViewSet (view cv_extends_template wins)
    manage_view_class=None, # dotted path of a ManageView subclass for this ViewSet's manage page
    inaccessible_actions=None,     # "hide" | "disable"; None = CRUD_VIEWS_INACCESSIBLE_ACTIONS (since 0.28.0);
                                   # or {"permission": mode, "state": mode}, both keys (since 1.0.0rc2)
    list_actions_inline=None,      # action menus (since 0.28.0): keys kept as buttons; None = setting
    context_actions_inline=None,
    card_actions_inline=None,
    list_actions_label_mode=None,     # {action key: "label"|"icon"|"both"}; None = CRUD_VIEWS_LIST_ACTIONS_LABEL_MODE
    context_actions_label_mode=None,  # same for the context toolbar; None = CRUD_VIEWS_CONTEXT_ACTIONS_LABEL_MODE
    form_actions_label_mode=None,     # (since 1.0.0rc1) {form kind: mode}; None = CRUD_VIEWS_FORM_ACTIONS_LABEL_MODE
    resource_permissions=None,     # Resource ViewSets only: {"view": "app.view_x", ...}
    ancestor_policy=AncestorPolicy(),  # (since 1.0.0rc1) nested authorization, see below
)
```

| Field | Notes |
|---|---|
| `verbose_name` / `verbose_name_plural` | *Since 1.0.0rc1.* Replace the model's `Meta` names in `get_meta()`, so header, paragraph, action labels, messages, breadcrumb container item, `LinkChildColumn` cells and `ChildContextButton` labels all follow. Each field resolves independently. A blank plain string raises `ValidationError` at construction; lazy values are not blank-checked. Per-view `cv_*_template_code` and breadcrumb label attributes still win. Deletion summaries, 404 messages and permission codenames keep the model's names. Also inherited by `GuardianViewSet` and polymorphic ViewSets; beats `Resource.Meta` names. |
| `*_label_mode` maps | A map is selected **whole** (view → ViewSet → setting, first non-`None`); layers never merge, `{}` replaces. Form kinds: `submit`, `cancel`, `delete`, `filter-submit`, `filter-reset`. `form_actions_label_mode` with an unknown kind or mode raises `ValidationError` at construction. See [buttons.md](buttons.md). |
| `ancestor_policy` | `AncestorPolicy(provider=None, accept_global_perms=False, cascade=None, read=None, write=None, actions={})`. `provider` / `accept_global_perms` apply when this ViewSet is **an ancestor**; `cascade` / `read` / `write` / `actions` apply to **requests to this ViewSet**. `read`/`write`/`actions` values are complete `AncestorPermissions(nearest=..., higher=...)` pairs of permission-map keys. `provider="none"` skips only the permission check where this ViewSet is an ancestor. Globals: `CRUD_VIEWS_ANCESTOR_PERMISSION_CASCADE`, `CRUD_VIEWS_ANCESTOR_READ_PERMISSIONS`, `CRUD_VIEWS_ANCESTOR_WRITE_PERMISSIONS`. Details: [actions-and-buttons.md](actions-and-buttons.md) and [guardian.md](guardian.md). |
| `manage_view_class` | Dotted path; global defaults `CRUD_VIEWS_MANAGE_VIEW_CLASS` / `CRUD_VIEWS_GUARDIAN_MANAGE_VIEW_CLASS`. See [manage.md](manage.md). |

**Key members:** `cv_author.urlpatterns` — include in `urls.py` with `urlpatterns += cv_author.urlpatterns`;
`ViewSet.get_viewset(name)`, `ViewSet.registered()` (static, since 1.0.0rc2),
`get_queryset(view)` (parent-filtered, ordered), `get_meta(context)`, `permissions` /
`default_permissions` (permission-map keys → codenames); `has_view(key)`, `get_view_class(key)`.

For [project checks](system-checks.md#writing-a-project-check), use these stable APIs in order (since 1.0.0rc2).

1. `crud_views.checks.url_configuration_loaded() -> bool` takes no arguments. It traverses the root and included
   URL patterns. On `False`, the project example reports `myproject.E002` and stops. Guardian composition
   and bulk still check the views already registered.
2. `crud_views.lib.viewset.ViewSet.registered() -> tuple["ViewSet", ...]` returns the original ViewSets, including
   subclasses, in registration order without loading URLs. The tuple fixes membership. Each member's
   `get_all_views()` mapping still shows views added later.

These APIs help inspect declarations. Enforce access on each request in your project.

`GuardianViewSet` (`crud_views_guardian.lib.viewset`) takes the same fields. It **no longer accepts
`cv_guardian_accept_global_perms`** (raises `ValidationError`, since 1.0.0rc1): set
`cv_guardian_accept_global_perms = True` on each Guardian view instead. See [guardian.md](guardian.md).

---

## ParentViewSet

```python
from crud_views.lib.viewset import ParentViewSet

ParentViewSet(
    name="author",              # name of the parent ViewSet
    attribute="author",         # ForeignKey field name on child model (default: parent ViewSet name)
    pk_name="author_pk",        # URL param for parent PK (default: f"{name}_pk"); must end in "_pk"
    many_to_many_through_attribute=None,  # for M2M through models
)
```

Child URLs become: `/author/<author_pk>/book/`, `/author/<author_pk>/book/<pk>/detail/`, etc. Every nested request
first resolves and authorizes each ancestor named in the URL (missing parent → 404, denied → 403), on plain views too
(*since 1.0.0rc1*). Ancestor checks never replace the child's own permission.

---

## CrudView attributes and hooks

Every view class inherits these from `crud_views.lib.view.CrudView`. Defaults shown are the base class's; concrete views
set their own (`cv_key`, `cv_path`, icons, templates).

### Identity, routing, navigation

| Attribute | Default | Notes |
|---|---|---|
| `cv_viewset` | `None` | **Required.** The ViewSet the view registers with. |
| `cv_key` / `cv_path` | per view class | Registration key (`"list"`, `"detail"`, …) and URL segment. Custom views must set both. |
| `cv_object` | `True` | View has an object (`False` on list, card, create, no-object forms). |
| `cv_backend_only` | `False` | POST/redirect views without a page; no header/paragraph needed. |
| `cv_permission` | per class | `*PermissionRequired` variants: key of the ViewSet permission map (`view`, `add`, `change`, `delete`, or a custom key from `Meta.permissions` with `_<model>` stripped). |
| `cv_list_actions` | setting | Per-row action keys (list views). `cv_list_action_method` (`"get"`, `"post"` on action views). |
| `cv_context_actions` | setting / per view | Toolbar action keys. |
| `cv_context_buttons` | `None` | View-level `ContextButton` definitions; override ViewSet buttons with the same key. |
| `cv_home_key` | `"list"` | |
| `cv_success_key` / `cv_success_keys` | `"list"` / `None` | See [dynamic targets](#dynamic-cancel-and-success-target-cv_cancel_keys-cv_success_keys). |
| `cv_cancel_key` / `cv_cancel_keys` | `"list"` / `None` (`"auto"` on form views since 1.0.0rc1) | Same. |
| `cv_extends_template` | `None` | Base template; falls back to ViewSet `extends`, then `CRUD_VIEWS_EXTENDS`. |
| `cv_content_template` | per view | Body partial shared by the full page and the modal. |
| `cv_atomic` | `True` (`False` on `ResourceViewMixin`) | Wrap the write phase in `transaction.atomic()`. |
| `cv_check_ignore_attributes` | `frozenset()` | Exempt custom `cv_*` attributes from `viewset.W280`. |

### Texts, icons, variant, label modes

| Attribute | Default | Notes |
|---|---|---|
| `cv_header_template` / `cv_header_template_code` | per view | Page header. `*_code` is inline Django template code; code wins over a file. |
| `cv_paragraph_template` / `_code` | per view | Paragraph under the header. |
| `cv_action_label_template` / `_code` | per view | Full action label (e.g. "Create new author"). |
| `cv_action_short_label_template` / `_code` | per view | Short label on every button that opens this view ("Create"). Also the menu item text. |
| `cv_filter_header_template` / `_code` | list/card | Filter panel header. |
| `cv_message_template` / `_code`, `cv_message_template_error` / `_code` | per view | Success / error flash messages (`MessageMixin`, action views). |
| `cv_breadcrumb_label_template` / `_code` | `None` | (since 1.0.0rc1, `CrudViewBreadcrumbMixin`) Label of this view's own current-page breadcrumb item; unset = short action label. Missing template → `viewset.E111`. See [templates-and-navigation.md](templates-and-navigation.md). |
| `cv_icon_action` | per view | Icon of buttons that target this view: semantic name, `prefix:name`, or raw classes. |
| `cv_icon_header` | `None` | `None` inherits the ViewSet `icon_header`; **`""` suppresses it** (since 1.0.0rc1; before, `""` inherited). Readable forms: `Icon.VIEWSET_DEFAULT` / `Icon.NONE` from `crud_views.lib.icons`. |
| `cv_action_variant` | `"secondary"` (`"primary"` create / create_select, `"danger"` delete) | (since 1.0.0rc1) Semantic variant `primary` / `secondary` / `tertiary` / `danger` of every button that targets this view; invalid → `viewset.E209`. See [buttons.md](buttons.md). |
| `cv_list_actions_label_mode` | `None` | (since 1.0.0rc1) `{key: mode}` for row actions on this list; `None` inherits ViewSet then setting map. Floor `"icon"`. |
| `cv_context_actions_label_mode` | `None` | (since 1.0.0rc1) **Plural, dict**, set on the page showing the toolbar: "on my toolbar, key X looks like this". |
| `cv_context_action_label_mode` | `None` | (since 1.0.0rc1) **Singular, str**, set on the view a button opens: "wherever a toolbar points at me, I look like this". Toolbar only, never rows. |
| `cv_form_actions_label_mode` | `None` | (since 1.0.0rc1) `{form kind: mode}` for crispy form buttons owned by this view. Floor `"label"`. |
| `cv_inaccessible_actions` | `None` | `"hide"` / `"disable"`; resolved on the action's **target** view (since 0.28.0). Or a dict `{"permission": mode, "state": mode}` with both keys, a mode for each refusal reason (since 1.0.0rc2). See [actions-and-buttons.md](actions-and-buttons.md). |
| `cv_list_actions_inline` / `cv_context_actions_inline` | `None` | Action-menu inline keys; resolved on the **rendering** view (since 0.28.0). |

Modes are exactly `"label"`, `"icon"` or `"both"`; anything else is `viewset.E210` (a non-dict map `viewset.E211`,
unknown form kind `viewset.W291`). Context resolution order: page's own map naming the key → `ContextButton.label_mode`
→ the selected map → target's `cv_context_action_label_mode` → `CRUD_VIEWS_LABEL_MODE_DEFAULTS["context"]` (package
floor `"icon"`). Full rules: [buttons.md](buttons.md).

### Access and state hooks

| Hook | Kind | Signature | Default | Description |
|------|------|-----------|---------|-------------|
| `cv_has_access` | classmethod | `(cls, user, obj=None) -> bool` | permission check | Own-permission gate. `obj` is the target's **own** object for an object target, else `None` (the parent is never passed here; ancestors are checked separately). |
| `cv_action_enabled` | classmethod | `(cls, user, obj=None) -> bool` | `True` | State gate, evaluated only after permission passes. `False` hides/disables the button and returns 403 for a direct request. `obj` is the target instance for object views, the **parent** for a nested list/create, else `None`. |
| `cv_create_has_access` | classmethod | `(cls, user, rendering_view, parent_obj) -> bool` | parent permission | (since 1.0.0rc1, nested `GuardianCreateViewPermissionRequired` only) Permission hook for links to a nested Guardian create; there `cv_has_access` denies every argument. See [guardian.md](guardian.md). |
| `cv_get_action_object` | method | `(self) -> Model \| None` | — | `get_object()` for object views, `cv_get_parent_object()` for child-create views, else `None`. |
| `cv_get_requirement` | classmethod | `(cls) -> dict` | — | (since 1.0.0rc1) Describes the view's gate for manage diagnostics; override alongside a custom `has_permission`. |
| `cv_get_inaccessible_actions` | classmethod | `(cls) -> str \| dict[str, str]` | — | The declared value, `"hide"` / `"disable"` or (since 1.0.0rc2) the declared mapping itself, not a copy; treat it as read-only. View → ViewSet → setting, the first layer that declares a value. |
| `cv_get_inaccessible_action_mode` | classmethod | `(cls, reason: str) -> str` | — | (since 1.0.0rc2) `"hide"` or `"disable"` for the refusal reason `"permission"` or `"state"`, read from `cv_get_inaccessible_actions()`. Another reason raises `ValueError`; a declared value that is neither a mode nor a complete mapping raises `ImproperlyConfigured` in strict mode (`CRUD_VIEWS_STRICT`), and otherwise logs a warning and returns `"hide"`. |
| `cv_get_list_actions_inline` / `cv_get_context_actions_inline` / `cv_get_card_actions_inline` | classmethod | `(cls) -> list[str] \| None` | — | Inline keys: view → ViewSet → setting, first non-`None` (card getter on `CardListView`). |
| `cv_get_list_action_group(obj)` / `cv_get_context_action_group(obj=None)` / `cv_get_card_action_group(obj)` | method | `-> ActionGroup` | — | Resolved actions split into `inline` / `menu`; all inline when no inline keys are set. |
| `cv_get_list_actions_label_mode` / `cv_get_context_actions_label_mode` / `cv_get_form_actions_label_mode` | classmethod | `(cls) -> dict` | — | (since 1.0.0rc1) The selected map. |
| `cv_get_action_label_mode` | classmethod | `(cls, location, key, button=None, target_default=None) -> str` | — | (since 1.0.0rc1) Mode of one key; `location` is `"context"`, `"list"` or `"form"`. |

**`cv_get_context` signature (breaking, since 1.0.0rc1):** it takes a keyword-only `location`, and every button path
passes it. An override with the old signature raises `TypeError` on the first toolbar:

```python
def cv_get_context(self, key=None, obj=None, user=None, request=None, *, location=None):
    context = super().cv_get_context(key, obj, user, request, location=location)
    ...
    return context
```

**Removed:** `cv_get_filter_icon()` (0.30; an override is silently never called — set `CRUD_VIEWS_ICONS["filter"]`).

### Form processing hooks (form, delete and custom-form views)

```python
def cv_post_hook(self, context): ...          # before validation (outside the transaction)
def cv_form_is_valid(self, context): ...      # extra validation -> bool; call super()
def cv_form_valid(self, context): ...         # the write itself (in transaction)
def cv_form_valid_hook(self, context): ...    # follow-up writes, messages (in transaction; MessageMixin relies on super())
def cv_form_invalid(self, context): ...       # custom invalid response
def cv_form_invalid_hook(self, context): ...  # logging invalid submits
def cv_form_valid_redirect(self, context): ...  # custom success response
def cv_on_commit(self, context): ...          # after commit only: mail, Celery, webhooks
```

Transaction API: `cv_atomic`, `cv_get_atomic()`, `cv_get_db_alias()`, `cv_on_commit()`, `cv_form_valid_process()`,
`cv_action_process()` — all stable. Lifecycle and recipes: [form-views.md](form-views.md).

---

## View Classes

All views require `cv_viewset`. `*PermissionRequired` variants enforce the ViewSet's model permission
(`cv_permission`) and the ancestor gates.

### ListView / ListViewPermissionRequired

```python
from crud_views.lib.views import ListViewPermissionRequired, ListViewTableMixin

class MyListView(ListViewTableMixin, ListViewPermissionRequired):
    cv_viewset = cv_my           # required
    table_class = MyTable        # required when using ListViewTableMixin
    cv_list_actions = ["detail", "update", "delete"]  # per-row action buttons
    cv_context_actions = ["parent", "filter", "create"]  # page-level action buttons
    paginate_by = 10
    cv_filter_persistence = True  # store filter (and order) query in the session
    cv_filter_pinned = False      # True = filter always open, toggle button hidden
```

### DetailView / DetailViewPermissionRequired

Core detail view — renders **your own template**, no property grid, no modal support.

```python
from crud_views.lib.views import DetailViewPermissionRequired

class MyDetailView(DetailViewPermissionRequired):
    cv_viewset = cv_my
    template_name = "myapp/my_detail.html"
```

### ObjectDetailView / ObjectDetailViewPermissionRequired

*Property grid. Separate app — add `"crud_views_object_detail"` to `INSTALLED_APPS`.* Supports `cv_modal`.

```python
from crud_views_object_detail.lib import ObjectDetailViewPermissionRequired

class MyDetailView(ObjectDetailViewPermissionRequired):
    cv_viewset = cv_my
    cv_object_detail_layout = None           # per-view layout pack; None = CRUD_VIEWS_OBJECT_DETAIL_TEMPLATE_PACK_LAYOUT
    cv_object_detail_show_help_text = None   # None = CRUD_VIEWS_OBJECT_DETAIL_SHOW_HELP_TEXT
    cv_object_detail_id = None               # component token; or override cv_get_object_detail_id()
    cv_property_display = [
        {
            "title": "Group Title",   # required
            "icon": "fas:tag",        # icon value: "prefix:name", semantic name or raw class (never a bare name)
            "description": "...",
            "properties": [
                "field_name",                                   # simple field or @property
                {"path": "field", "title": "Label", "detail": "tooltip", "type": "str",
                 "link": "url-name", "badge": "success"},       # string shorthands for LinkConfig/BadgeConfig
                "author__country__name",                        # FK traversal
                "m2m_field",
            ],
        },
    ]
```

Layout packs: `split-card` (default), `accordion`, `tabs-vertical`, `card-rows`, `striped-rows`, `table-inline`,
`list-group-3col`. Startup checks: `E240` (`cv_property_display` not set), `E241` (not a list). A bare group icon such
as `"truck"` renders an invisible `<i class="truck">` (0.30) — use `"fas:truck"`. Exports: `ObjectDetailMixin`,
`ObjectDetailView`, `PropertyConfig`, `PropertyGroupConfig`, `LinkConfig(url, args=None, kwargs=None)`,
`BadgeConfig(color=None, color_map=None, color_fn=None, label_map=None, pill=False)`, `x(path, **kwargs)`.
`PolymorphicDetailView` and `GuardianDetailViewPermissionRequired` are plain detail views: put `ObjectDetailMixin`
first in the bases to give them a grid. Full guide: [detail-views.md](detail-views.md).

### CreateView / CreateViewPermissionRequired

```python
from crud_views.lib.crispy import CrispyViewMixin
from crud_views.lib.views import CreateViewPermissionRequired, MessageMixin

class MyCreateView(CrispyViewMixin, MessageMixin, CreateViewPermissionRequired):
    cv_viewset = cv_my
    form_class = MyCreateForm
    cv_message_template_code = "Created »{{ object }}«"
    cv_success_key = "list"
    cv_context_actions = ["home"]
```

Defaults: `cv_permission = "add"`, `cv_action_variant = "primary"`. For nested resources, also inherit
`CreateViewParentMixin` (before the view class) to assign the parent FK. `cv_modal` is not supported (`viewset.E251`).

### UpdateView / UpdateViewPermissionRequired

```python
from crud_views.lib.views import UpdateViewPermissionRequired

class MyUpdateView(CrispyViewMixin, MessageMixin, UpdateViewPermissionRequired):
    cv_viewset = cv_my
    form_class = MyUpdateForm
    cv_message_template_code = "Updated »{{ object }}«"
    cv_success_key = "list"
    cv_success_keys = ["list", "detail"]  # optional: return to the origin view (since 0.26.0)
    # cv_cancel_keys defaults to "auto" (since 1.0.0rc1): Cancel returns to an accessible list/card/detail origin
```

### DeleteView / DeleteViewPermissionRequired

```python
from crud_views.lib.crispy import CrispyDeleteForm
from crud_views.lib.views import DeleteViewPermissionRequired

class MyDeleteView(CrispyViewMixin, MessageMixin, DeleteViewPermissionRequired):
    cv_viewset = cv_my
    form_class = CrispyDeleteForm     # built-in confirmation form
    cv_message_template_code = "Deleted »{{ object }}«"
    cv_success_key = "list"           # must not be an object view (viewset.E254)
    cv_show_related_objects = True    # opt-in: show cascade / protected preview
    cv_link_related_objects = False   # opt-in: link selected cascade rows to their detail views
    cv_delete_preview_limit = 20      # (since 1.0.0rc1) omit = inherit CRUD_VIEWS_DELETE_PREVIEW_LIMIT (50); None = unlimited

    def cv_check_delete_protection(self) -> list[str]:
        """Return error messages to prevent deletion. Empty list = allowed. Runs on GET and POST."""
        if self.object.has_active_contracts():
            return ["Cannot delete: active contracts exist."]
        return []
```

| Member | Notes |
|---|---|
| `cv_delete_preview_limit` | Positive `int` or explicit `None` (unlimited); unset inherits the setting. Bools, 0, strings → `viewset.E265` (setting: `crud_views.E109`), `ImproperlyConfigured` at request time. |
| `cv_check_delete_protection()` | Errors hide the whole form and show an alert. |
| `cv_get_delete_preview(self, boundaries, *, using)` | (since 1.0.0rc1) Return `DeletePreviewContribution`s describing custom deletion effects; default `()`. |
| `cv_filter_related_objects(self, user, related)` | Narrow the preview; call `super()` and filter `related.protected` too, never return it raw. |
| `cv_get_related_object_url(self, obj)` | URL of a cascade row (first registered ViewSet with `detail`). |
| `cv_get_delete_db_alias()` | (since 1.0.0rc1) Pinned write alias; use it in a custom `cv_get_atomic()`. |
| `cv_get_related_objects()` | Read-only accessor; **overriding it is rejected** (`viewset.E263`, `ImproperlyConfigured`) since 1.0.0rc1. |

Since 1.0.0rc1: HTTP `DELETE` gets **405** on every delete view (post the confirmation form instead); custom model
`delete()` methods must accept keyword `using` (`viewset.E264`); `has_protected_objects` is in every delete context and
a protected row blocks the form even with previews off. Programmatic inspection/execution: the provisional
`crud_views.lib.deletion` API (`inspect_deletion(target, *, using)`, `merge_delete_preview(...)`,
`execute_deletion(target, *, using)`, `NativeDeleteBlocked`, ...) — the caller authorizes the target and owns the
transaction. Full guide: [form-views.md](form-views.md).

### CustomFormView / CustomFormNoObjectView (+ PermissionRequired)

Object-based custom form attached to an existing model instance (contact forms, approvals).

```python
from crud_views.lib.views import CustomFormViewPermissionRequired, MessageMixin  # public since 1.0.0rc1

class MyContactView(MessageMixin, CrispyViewMixin, CustomFormViewPermissionRequired):
    cv_key = "contact"                   # unique key — auto-registers URL with the ViewSet
    cv_path = "contact"                  # URL path segment
    cv_permission = "change"             # default is "view": choose a write permission for a form that changes data
    cv_icon_action = "fas:envelope"
    cv_viewset = cv_my
    form_class = MyContactForm
    cv_message_template_code = "Contacted »{{ object }}«"
    cv_context_actions = ["detail", "update", "contact"]
    cv_header_template_code = "Contact"
    cv_paragraph_template_code = "Send a message"
    cv_success_key = "list"

    def cv_form_valid(self, context):
        form = context["form"]           # bound, validated form
        obj = context["object"]          # loaded model instance
```

`CustomFormNoObjectViewPermissionRequired` loads no object; its default `cv_context_actions` is
`CRUD_VIEWS_CREATE_CONTEXT_ACTIONS`. Both support `cv_modal`. Import all four from `crud_views.lib.views` (the
`crud_views.lib.views.form` path still works but has no stability promise).

### ActionView / ActionViewPermissionRequired

```python
from crud_views.lib.views import ActionViewPermissionRequired

class MyActionView(ActionViewPermissionRequired):
    cv_key = "my_action"
    cv_path = "my-action"
    cv_viewset = cv_my
    cv_icon_action = "fas:bolt"
    cv_message_template_code = "Did the thing to »{{ object }}«"
    cv_message_template_error_code = "Could not do the thing to »{{ object }}«"

    def action(self, context):
        obj = context["object"]
        return True   # truthy = success message, falsy = error message
```

POST-only (`cv_list_action_method = "post"`); default `cv_permission = "change"`. Messages are built in (no
`MessageMixin`); disable with `cv_action_messages = False`. Hooks: `cv_action_success_hook(context)`,
`cv_action_error_hook(context)` (in transaction), `cv_on_commit(context)` (only after a truthy result). A falsy
result does not roll back what `action()` wrote.

### OrderedUpView / OrderedDownView (requires django-ordered-model)

```python
from crud_views.lib.views import OrderedUpViewPermissionRequired, OrderedDownViewPermissionRequired

class MyUpView(OrderedUpViewPermissionRequired):
    cv_viewset = cv_my

class MyDownView(OrderedDownViewPermissionRequired):
    cv_viewset = cv_my
```

**Renamed in 1.0.0rc1:** `OrderedUpDownPermissionRequired` is now `OrderedDownViewPermissionRequired` — no alias, the
old name raises `ImportError`. Plain `OrderedUpView` / `OrderedDownView` are public too. Both require `change`, emit
default move messages (`cv_action_messages = False` disables), and are POST-only. Add `"up"` and `"down"` to
`cv_list_actions`. Model must extend `OrderedModel`; `ordered_model` in `INSTALLED_APPS`.

### CardListView / CardListViewPermissionRequired

```python
from crud_views.lib.view import CardAction
from crud_views.lib.views import CardListViewPermissionRequired, ListViewTableFilterMixin

class AuthorCardListView(ListViewTableFilterMixin, CardListViewPermissionRequired):
    cv_viewset = cv_author
    cv_card_template = "myapp/cards/author.html"   # default "crud_views/tags/card.html"
    cv_card_container_class = "col-md-12"           # default "col-md-6"
    filterset_class = AuthorFilter
    formhelper_class = AuthorFilterFormHelper
    cv_card_actions = [
        CardAction(key="detail", label="Details", variant="primary", flex=True),
        CardAction(key="update", label="Edit"),
        CardAction(key="delete", label_mode="icon", variant="tertiary"),   # icon-only
        CardAction(child_name="book", child_key="card", label="Books"),     # child viewset link
    ]
    cv_card_actions_inline = ["detail"]   # action menu (since 0.28.0): the rest goes into a ⋯ dropdown
    cv_card_actions_label_mode = None     # None = CRUD_VIEWS_LABEL_MODE_DEFAULTS["card"], else "both"
```

**CardAction fields:**

| Field | Default | Notes |
|---|---|---|
| `key` | `""` | View key in the same ViewSet. `key` or `child_name` is required. |
| `label` | `None` | Explicit label; `None` = target view's short label. |
| `label_mode` | `None` | (since 1.0.0rc1) `"label"` / `"icon"` / `"both"`; `None` = view mode, then `"card"` floor (`"both"`). |
| `variant` | `None` | `None` = **target view's `cv_action_variant`** (since 1.0.0rc1; a create target now renders primary). |
| `flex` | `False` | Adds the `card:flex` classes (`flex-grow-1`). |
| `child_name` / `child_key` | `None` / `"list"` | Link to a child ViewSet (like `LinkChildColumn`); `key` is then ignored for the URL. |

**`CardAction.no_label` is removed (since 1.0.0rc1):** supplying it at all — even `False` or `None` — raises a
Pydantic validation error. Use `label_mode="icon"`. Card buttons now show icon **and** label by default; for the
0.29 label-only look set `CRUD_VIEWS_LABEL_MODE_DEFAULTS = {"card": "label"}`, or `cv_card_actions_label_mode =
"label"` on one view. The raw attribute now reads `None` by default (was `"both"`); `cv_get_card_actions_label_mode()`
resolves the class-level value; read the effective per-action mode from `cv_label_mode` in
`cv_get_card_action_data(action, obj, user)`. `as_view(cv_card_actions_label_mode="label")` and per-request assignment
work. Unknown modes → `viewset.E210`.

Ordering & paging: `cv_order_fields` (`list[str | tuple[str, str]]`; a `+`/`-` prefix switches to signed mode: one
combo, no direction buttons), `cv_order_default`, `cv_order_param` (`"order"`), `cv_order_dir_param` (`"dir"`, plain
mode only), `paginate_by`. The order value is whitelisted. Filter, order and page coexist and persist together via
`cv_filter_persistence`. With a `"card"` view and no `"list"` view, every `"list"` key falls back to `"card"`.

Custom card templates should **extend the stock card** and fill blocks, so actions keep rendering:

```html
{% extends "crud_views/tags/card.html" %}
{% block card_title %}{{ object.name }}{% endblock card_title %}
{% block card_content %}<p>{{ object.description|truncatewords:20 }}</p>{% endblock card_content %}
```

Blocks: `card_root`, `card_header`, `card_title`, `card_content`, `card_actions`. Context: `object`, `view`,
`request`. Full guide: [lists-and-cards.md](lists-and-cards.md). Guardian variant:
`GuardianCardListViewPermissionRequired` (`crud_views_guardian.lib.views`).

### RedirectChildView

Adds a per-row button that redirects to a child viewset's list:

```python
from crud_views.lib.views import RedirectChildView

class RedirectBooksView(RedirectChildView):
    cv_viewset = cv_author
    cv_redirect = "book"         # child viewset name
    cv_redirect_key = "list"     # target key in the child viewset
    cv_icon_action = "far:address-book"
    cv_action_short_label_template_code = "Books"
```

Key `"redirect_child"`; add it to `cv_list_actions`. Ancestor policy treats it as a Read endpoint.

### ManageView

`ManageView` (`crud_views.lib.views`, public since 1.0.0rc1) is the developer-only diagnostics page registered on
every ViewSet as key `"manage"`. It enforces `CRUD_VIEWS_MANAGE_GROUP` membership itself and has no
`PermissionRequired` variant. Subclass it (e.g. to set `manage_docs_base_url`) and point the ViewSet's
`manage_view_class` at it; Guardian: `GuardianManageView`. See [manage.md](manage.md).

---

## Modal rendering (cv_modal)

| Attribute | Type | Default | Notes |
|---|---|---|---|
| `cv_modal` | bool | `False` | Opt in. Only on `DeleteView`, `ObjectDetailView`, `CustomFormView`, `CustomFormNoObjectView` (and their permission-required / Guardian / polymorphic variants); core `DetailView`, create, update and bulk destinations → `viewset.E251`. |
| `cv_modal_size` | str | `""` | **Since 1.0.0rc1 the tokens are `""`, `"sm"`, `"lg"`, `"xl"`.** Bootstrap class names (`"modal-lg"`) fail `viewset.E250`. |

```python
class AuthorDeleteView(CrispyViewMixin, MessageMixin, DeleteViewPermissionRequired):
    form_class = CrispyDeleteForm
    cv_viewset = cv_author
    cv_modal = True
    cv_modal_size = "lg"
```

Protocol: modal GET (header `X-CV-Modal: true`) returns the partial (`Vary: X-CV-Modal`); POST success returns `204` +
`X-CV-Redirect`; invalid form / delete protection re-renders with `422`. Detect a modal request in your own code with
the provisional `cv_is_modal_request(request)` from `crud_views.lib.view`. The JS calls also take the tokens:
`cv.cvModalOpen(url, "lg")`, `data-cv-modal-size="lg"` (old `"modal-lg"` silently opens the default size). See
[form-views.md](form-views.md).

---

## Context Buttons

Context buttons render in the `cv_context_actions` toolbar. The ViewSet's `context_buttons` list defines the available
buttons; default `context_buttons_default()`: `home` (list of this ViewSet), `parent` (parent's list, only when a
parent exists), `filter` (`FilterContextButton`, only on filtered list/card views; hidden when `cv_filter_pinned`).
Keys that match no button resolve as sibling view keys (`"update"`, `"create"`, …). Keys of POST-only views render a
hidden form plus a submit button. Unregistered targets fail `viewset.E255` at startup.

```python
from crud_views.lib.viewset import context_buttons_default
from crud_views.lib.view import (
    ContextButton, ParentContextButton, ChildContextButton, SiblingContextButton, FilterContextButton,
)
```

### ContextButton (base: links to a view in the same ViewSet)

| Field | Default | Notes |
|---|---|---|
| `key` | required | Referenced in `cv_context_actions`. |
| `key_target` | `None` | Target view key in the same ViewSet. |
| `label_template` / `label_template_code` | `None` | Label as a template file / inline code. |
| `template` / `template_code` | `None` | Whole-button template (never folded into a menu). Default `CRUD_VIEWS_CONTEXT_BUTTON_TEMPLATE`. |
| `variant` | `None` | (since 1.0.0rc1) `primary` / `secondary` / `tertiary` / `danger`; `None` = target's `cv_action_variant`. Invalid → `viewset.E209`. |
| `label_mode` | `None` | (since 1.0.0rc1) `"label"` / `"icon"` / `"both"` in the toolbar of every view of the ViewSet; a page's own `cv_context_actions_label_mode` naming the key still wins. Invalid → `viewset.E210`. |

Custom button types can override `cv_check_target(viewset)` (returns a problem message or `None`). Since 1.0.0rc1,
custom `get_context()` output is no longer corrected by key (e.g. `key_target="create"`).

### ParentContextButton, ChildContextButton, SiblingContextButton, FilterContextButton

```python
ParentContextButton(key="parent", key_target="list")          # up to the parent ViewSet; empty without a parent
ChildContextButton(key="books", child_name="book", child_key="list", label_template_code="Books")
SiblingContextButton(key="articles", sibling_name="article", sibling_key="list", label_template_code="Articles")
FilterContextButton(label_mode="label")                        # key defaults to "filter"
```

All accept the base fields (`label_template*`, `variant`, `label_mode`, …). `ChildContextButton` needs the current
object (it becomes the child's parent PK). `SiblingContextButton` goes on a child view and reuses the parent PK from
the URL. Every button checks its **actual target**: parent gates → own permission → state. `FilterContextButton` has
no target view, so a list view's `cv_context_action_label_mode` does not change it; configure
`CRUD_VIEWS_CONTEXT_ACTIONS_LABEL_MODE = {"filter": "both"}` or a per-view `FilterContextButton(label_mode=...)`.
Every button context has `cv_is_active` (current page; not for the filter toggle).

```python
cv_author = ViewSet(
    model=Author, name="author",
    context_buttons=context_buttons_default() + [
        ChildContextButton(key="books", child_name="book", label_template_code="Books"),
    ],
)

class AuthorDetailView(DetailViewPermissionRequired):
    cv_viewset = cv_author
    cv_context_actions = ["update", "delete", "books"]
```

A single view defines its own buttons with `cv_context_buttons` (same-key buttons override the ViewSet's); buttons
still render only when their key is in `cv_context_actions`. Template tags `cv_context_url`, `cv_context_button`,
`cv_context_action_form`, `cv_context_has_permission`, and the full rules: [actions-and-buttons.md](actions-and-buttons.md);
variants and class keys: [buttons.md](buttons.md).

---

## Mixins

| Mixin | Purpose | Import |
|-------|---------|--------|
| `ListViewTableMixin` | Render queryset as a django-tables2 table | `crud_views.lib.views` |
| `ListViewTableFilterMixin` | django-filter filtering + session persistence (`cv_filter_persistence`, `cv_filter_pinned`) | `crud_views.lib.views` |
| `CrispyViewMixin` | Render the form with crispy-forms | `crud_views.lib.crispy` |
| `MessageMixin` | Flash message after a successful save (`cv_message_template` / `_code`); not needed for action/ordered views | `crud_views.lib.views` |
| `CreateViewParentMixin` | Assign the parent FK on nested create | `crud_views.lib.views` |
| `ObjectDetailMixin` | `cv_property_display` grid on any detail view | `crud_views_object_detail.lib` |
| `CrudViewBreadcrumbMixin` | Breadcrumb from the ViewSet hierarchy (`cv_breadcrumb_key_object`, `cv_breadcrumb_container_label`, `cv_breadcrumb_label_template(_code)`, `cv_breadcrumb_prefix()`, `cv_breadcrumb_object_label(obj)`, `cv_get_breadcrumb_label(context)`) | `crud_views.lib.breadcrumb` |
| `CrudViewNavBarMixin` | ViewSet navigation (`cv_navbar = NavBar(...)`) | `crud_views.lib.navbar` |
| `BulkSelectionMixin` | Current-page checkboxes + bulk action buttons on table/card views | `crud_views.lib.bulk` |
| `ResourceViewMixin` | Views over a non-ORM `Resource`; must be the **first** base | `crud_views.lib.resource` |
| `FormSetMixin` | Inline formsets on create/update | `crud_views.lib.formsets` |
| `GuardianObjectPermissionMixin` / `GuardianParentPermissionMixin` | Custom Guardian compositions (before the core view class) | `crud_views_guardian.lib.mixins` |

Breadcrumbs and navbar: [templates-and-navigation.md](templates-and-navigation.md).

---

## Bulk actions

*Since 1.0.0rc1.* Stable, from `crud_views.lib.bulk`. Short form; full guide: [bulk-actions.md](bulk-actions.md).

```python
from crud_views.lib.bulk import BulkFormViewPermissionRequired, BulkSelectionMixin

class DocumentListView(BulkSelectionMixin, ListViewTableMixin, ListViewPermissionRequired):  # mixin first
    cv_viewset = cv_document
    table_class = DocumentTable
    cv_bulk_actions = ("archive",)            # tuple of unique destination keys (E271/E272)

class ArchiveDocumentsView(BulkFormViewPermissionRequired):
    cv_viewset = cv_document
    cv_key = "archive"
    cv_path = "archive"
    cv_permission = "change"                  # default None: set it explicitly
    cv_action_short_label_template_code = "Archive"
    cv_icon_action = "fas:box-archive"

    def cv_bulk_check(self, obj):             # reasons that block one record
        return ["Locked."] if obj.is_locked else []

    def cv_form_valid(self, context):         # required (E279); write here
        for doc in self.cv_bulk_objects:
            ...
```

| Member | Notes |
|---|---|
| `cv_bulk_actions` | Source attribute; `()` default. |
| `cv_bulk_max` | Destination; default `100`, positive int (`E277`); page size above it → `W274`. |
| `cv_bulk_confirm` | Destination; default `True` (always review). |
| `cv_bulk_objects` | Set per request: the fresh eligible objects. Never configure it. |
| `cv_bulk_has_permission(obj)` / `cv_bulk_check(obj)` | Per-record permission (unavailable) / blocking reasons. |
| `cv_bulk_header` | Read-only property: the destination's full action label. |
| `BulkConfirmForm` | Default fieldless `CrispyForm` form; `form_class` must be a `CrispyForm` subclass (`E278`). |

POST fields `cv_bulk_ids`, `cv_bulk_blocked_ids`, `cv_bulk_stage`; the `cv_bulk_` prefix is reserved. A destination
does not call `cv_form_valid_process`. No modal (`E251`), ORM single-PK models on the default database only (`E276`).

---

## Table & Columns

```python
from crud_views.lib.table import (
    Table, UUIDLinkDetailColumn, LinkDetailColumn, LinkChildColumn, NaturalDayColumn, NaturalTimeColumn,
)
import django_tables2 as tables

class MyTable(Table):
    id = UUIDLinkDetailColumn(attrs=Table.ca.ID)    # UUID PK → links to detail view
    name = tables.Column()
    child_count = LinkChildColumn(name="child", verbose_name="Children", attrs=Table.ca.w10)
    created_dt = NaturalDayColumn()    # "3 days ago"
    modified_dt = NaturalTimeColumn()  # "2 hours ago"

    class Meta:
        sequence = ("name", "...", "actions")   # honoured as written (since 1.0.0rc1)
```

`NaturalDayColumn` / `NaturalTimeColumn` import from `crud_views.lib.table` *since 1.0.0rc1* (the
`crud_views.lib.table.columns` path still works but is not promised).

**Column attrs helpers:** `Table.ca.ID`, `Table.ca.w5` … `Table.ca.w100` (steps of 5), `Table.ca.action`. They are
`ColumnAttrs` and combine with `|` (dicts merge, classes join without duplicates; returns a new object since 0.23.0):
`attrs=Table.ca.w10 | ColumnAttrs.td_class("text-end")` (`from crud_views.lib.table.attrs import ColumnAttrs` — not a
listed public path).

| Column | Description |
|--------|-------------|
| `UUIDLinkDetailColumn` | UUID primary key → link to detail view |
| `LinkDetailColumn` | Integer primary key → link to detail view |
| `LinkChildColumn(name, key="list")` | Link to a child ViewSet's list; cell text and title come from the child ViewSet's `verbose_name_plural` |
| `UUIDColumn` | Shortened UUID display |
| `NaturalDayColumn` | Date as natural day ("today", "yesterday") |
| `NaturalTimeColumn` | DateTime as natural time ("2 hours ago") |
| `ActionColumn` | The row-actions column `Table` adds as `actions` |

Also public: `LinkDetailColumnMixin`, `TableWithViewContext`. The `actions` column renders last without
`Meta.sequence`; remove it with `Meta.exclude = ("actions",)` (never `actions = None`).

---

## Forms & Crispy

```python
from crud_views.lib.crispy import CrispyModelForm, Column4, Column12
from crispy_forms.layout import Row

class MyForm(CrispyModelForm):
    submit_label = "Save"

    class Meta:
        model = MyModel
        fields = ["field1", "field2", "field3"]

    def get_layout_fields(self):
        return Row(Column4("field1"), Column4("field2"), Column4("field3"))
```

| Name | Notes |
|---|---|
| `CrispyModelForm` / `CrispyForm` | Model / plain form with a crispy helper (`form_tag=False`: the page owns the `<form>`). |
| `CrispyDeleteForm` | Confirmation checkbox; button from `get_delete_button_kwargs()` / `get_delete_button()`. |
| `Submit`, `Button`, `Reset` | *Since 1.0.0rc1* the package's themed `<button>` form controls (replace crispy's `<input>`); `{% cv_submit_button %}`, `{% cv_cancel_button %}`, `{% cv_delete_button %}` are removed. Values/labels are literal text, not template code. |
| `Column1` … `Column12` | Bootstrap `col-md-N` layout helpers; all twelve are public (themeable via class keys `form:column-1` … `form:column-12`). |

Form hooks: `get_submit_button()`, `get_cancel_button()` (returns `Button | None` — filter `None` in custom groups),
`get_form_actions()`. Buttons and their label modes: [buttons.md](buttons.md); forms: [forms-and-formsets.md](forms-and-formsets.md).

---

## Filtering

```python
import django_filters
from crud_views.lib.views import ListViewFilterFormHelper   # public path since 1.0.0rc1
from crispy_forms.layout import Layout, Row

class MyFilter(django_filters.FilterSet):
    name = django_filters.CharFilter(lookup_expr="icontains")
    class Meta:
        model = MyModel
        fields = ["name", "status"]

class MyFilterFormHelper(ListViewFilterFormHelper):
    layout = Layout(Row(Column4("name"), Column4("status")))

class MyListView(ListViewTableMixin, ListViewTableFilterMixin, ListViewPermissionRequired):
    cv_viewset = cv_my
    table_class = MyTable
    filterset_class = MyFilter
    formhelper_class = MyFilterFormHelper
```

`cv_filter_pinned = True` renders the filter always open and hides the toggle (default `CRUD_VIEWS_FILTER_PINNED`).
`helper.inputs = []` no longer removes Apply/Reset (since 1.0.0rc1); see [lists-and-cards.md](lists-and-cards.md).

---

## Formsets

`FormSetMixin` + `cv_formsets = FormSets(formsets={"key": FormSet(title=..., klass=..., fields=[...], pk_field="id",
children={...})})`. `klass` is the result of `inlineformset_factory(Parent, Child, formset=<InlineFormSet subclass>, ...)`
— not the `InlineFormSet` subclass itself. The parent form's layout needs a `Formsets()` element. Public:
`FormSetMixin`, `FormSets`, `FormSet`, `InlineFormSet`, `Formsets`, `FormControl`, and compact formsets
`CompactLayout`, `CompactColumn`, `CompactWidgetCompatible`. Full example: [forms-and-formsets.md](forms-and-formsets.md).

---

## Conditional Field-Groups

**Provisional API.** Import all from `crud_views.lib.conditional`: `ToggleSource`, `ModelFieldToggle`,
`UIFieldToggle`, `ValueToggle` (choice-driven), `QuerysetConditions` (queryset-driven), `ConditionalGroup`,
`ConditionalGroupFormMixin`, `ConditionalGroupModelForm`, `ToggleGroup`, `ConditionalFormSet`.

| Class | Purpose |
|---|---|
| `ModelFieldToggle(name)` | Toggle backed by a real model/form field |
| `UIFieldToggle(name)` | Transient checkbox, auto-injected for **groups only** (never for `ConditionalFormSet`) |
| `ConditionalGroup(toggle, fields, required=None, empty_values={})` | Declared on the form as `cv_conditional_groups = [...]` |
| `ToggleGroup(toggle_field, *fields, css_class=None, legend=None)` | Crispy layout wrapper shown/hidden by `toggle.js` |
| `ConditionalFormSet(toggle, on_off="skip" \| "purge")` | `conditional=` on a first-level `FormSet` |

Checks: `crud_views.E310`, `E311`, `E312`, `W320`, `W321`. Details: [forms-and-formsets.md](forms-and-formsets.md).

---

## Polymorphic Models

Two-step create flow. `pip install django-crud-views[polymorphic]` (django-polymorphic >= 4.6.0).

```python
INSTALLED_APPS = [..., "polymorphic", "crud_views_polymorphic.apps.CrudViewsPolymorphicConfig"]

from crud_views_polymorphic.lib import (
    PolymorphicContentTypeForm,
    PolymorphicCreateSelectViewPermissionRequired,  # step 1: pick subtype (key "create_select", variant primary)
    PolymorphicCreateViewPermissionRequired,         # step 2: fill form
    PolymorphicUpdateViewPermissionRequired,
    PolymorphicDeleteViewPermissionRequired,
    PolymorphicDetailViewPermissionRequired,
)

class VehicleCreateSelectView(CrispyViewMixin, PolymorphicCreateSelectViewPermissionRequired):
    form_class = PolymorphicContentTypeForm
    cv_viewset = cv_vehicle
    # cv_polymorphic_include = [Car, Truck]   # mutually exclusive with cv_polymorphic_exclude

class VehicleCreateView(CrispyViewMixin, PolymorphicCreateViewPermissionRequired):
    cv_viewset = cv_vehicle
    polymorphic_forms = {Car: CarForm, Truck: TruckForm}
```

List views use `cv_context_actions = ["create_select"]`. Details: [polymorphic.md](polymorphic.md).

---

## Settings

All settings with defaults: see [settings.md](settings.md).

---

## Import Paths Cheatsheet

Stable unless marked. These are the canonical paths; prefer them over submodule paths.

```python
# ViewSet, nested authorization, context-button defaults
from crud_views.lib.viewset import (
    ViewSet, ParentViewSet, context_buttons_default,
    AncestorPolicy, AncestorPermissions,              # since 1.0.0rc1
)
from crud_views.lib.exceptions import ViewSetKeyFoundError, ViewSetNotFoundError
from crud_views.checks import url_configuration_loaded  # since 1.0.0rc2

# View base, buttons, card actions
from crud_views.lib.view import (
    CrudView, CrudViewPermissionRequiredMixin, Variant, ViewContext,
    ContextButton, ParentContextButton, ChildContextButton, SiblingContextButton,
    FilterContextButton,                              # public path since 1.0.0rc1
    CardAction,
)
from crud_views.lib.view import cv_is_modal_request   # PROVISIONAL

# Views
from crud_views.lib.views import (
    ListView, ListViewPermissionRequired,
    DetailView, DetailViewPermissionRequired,
    CreateView, CreateViewPermissionRequired, CreateViewParentMixin,
    UpdateView, UpdateViewPermissionRequired,
    DeleteView, DeleteViewPermissionRequired,
    ActionView, ActionViewPermissionRequired,
    OrderedUpView, OrderedUpViewPermissionRequired,
    OrderedDownView, OrderedDownViewPermissionRequired,   # was OrderedUpDownPermissionRequired
    CustomFormView, CustomFormViewPermissionRequired,      # public here since 1.0.0rc1
    CustomFormNoObjectView, CustomFormNoObjectViewPermissionRequired,
    CardListView, CardListViewPermissionRequired,
    ManageView,                                           # since 1.0.0rc1
    RedirectChildView, ListViewFilterFormHelper,          # ListViewFilterFormHelper here since 1.0.0rc1
    MessageMixin, ListViewTableMixin, ListViewTableFilterMixin,
)

# Bulk actions (since 1.0.0rc1)
from crud_views.lib.bulk import BulkSelectionMixin, BulkFormViewPermissionRequired, BulkConfirmForm

# Deletion API — PROVISIONAL (since 1.0.0rc1)
from crud_views.lib.deletion import (
    inspect_deletion, DeleteInspection, RelatedObjects, DeletePreviewContribution,
    DeletePreviewBoundary, merge_delete_preview, execute_deletion, NativeDeleteBlocked,
)

# Link access (since 1.0.0rc1): check_link_access(target, user, *, obj=None, known_ancestors=()) -> LinkAccess
from crud_views.lib.link_access import check_link_access, LinkAccess

# Table
from crud_views.lib.table import (
    Table, TableWithViewContext, ActionColumn,
    LinkDetailColumn, UUIDLinkDetailColumn, LinkDetailColumnMixin, LinkChildColumn, UUIDColumn,
    NaturalDayColumn, NaturalTimeColumn,                  # here since 1.0.0rc1
)

# Forms / Crispy
from crud_views.lib.crispy import (
    CrispyViewMixin, CrispyModelForm, CrispyForm, CrispyDeleteForm,
    Submit, Button, Reset,
    Column1, Column2, Column3, Column4, Column5, Column6,
    Column7, Column8, Column9, Column10, Column11, Column12,
)

# Formsets
from crud_views.lib.formsets import (
    FormSetMixin, FormSets, FormSet, InlineFormSet, Formsets, FormControl,
    CompactLayout, CompactColumn, CompactWidgetCompatible,
)

# Conditional field-groups / formsets — PROVISIONAL
from crud_views.lib.conditional import (
    ToggleSource, ModelFieldToggle, UIFieldToggle, ValueToggle, QuerysetConditions,
    ConditionalGroup, ConditionalGroupFormMixin, ConditionalGroupModelForm,
    ToggleGroup, ConditionalFormSet,
)

# Resources (non-ORM data)
from crud_views.lib.resource import Resource, ResourceViewMixin

# Breadcrumbs, ViewSet navigation
from crud_views.lib.breadcrumb import Breadcrumb, BreadcrumbItem, CrudViewBreadcrumbMixin
from crud_views.lib.navbar import NavBar, NavItem, CrudViewNavBarMixin

# Icons (theme API)
from crud_views.lib.icons import (
    Icon, BOOTSTRAP_ICONS, register_icons, register_icon_library,
    get_icons, get_libraries, resolve_icon,
    get_icon_renderer,                                    # since 1.0.0rc1: renderer callable or None, not invoked
)

# Button classes, label-mode floors, browser integration (theme API)
from crud_views.lib.button_classes import register_button_classes, get_button_classes, get_button_class
from crud_views.lib.view.label_mode import register_label_mode_defaults
from crud_views.lib import register_js_namespace, register_tooltip_placements, register_data_prefix

# Static assets
from crud_views.lib.assets import Asset, register_assets
from crud_views.lib.vendor import vendor, VendorSpec, check_vendored
from crud_views.lib.pipeline import cv_sources   # django-pipeline source_filenames (settings-time safe)

# Third-party bases you use alongside
from crispy_forms.layout import Layout, Row
import django_filters
import django_tables2 as tables

# Workflow (django-crud-views[workflow]) — import from the package, not lib.views / lib.mixins
from crud_views_workflow.lib import (
    WorkflowView, WorkflowViewPermissionRequired, WorkflowModelMixin, WorkflowForm, BadgeEnum, WorkflowComment,
)
from crud_views_workflow.lib import run_transition   # PROVISIONAL
from crud_views_workflow.models import WorkflowInfo   # audit log model

# Polymorphic (django-crud-views[polymorphic])
from crud_views_polymorphic.lib import (
    PolymorphicCreateSelectView, PolymorphicCreateSelectViewPermissionRequired,
    PolymorphicCreateView, PolymorphicCreateViewPermissionRequired,
    PolymorphicUpdateView, PolymorphicUpdateViewPermissionRequired,
    PolymorphicDeleteView, PolymorphicDeleteViewPermissionRequired,
    PolymorphicDetailView, PolymorphicDetailViewPermissionRequired,
    PolymorphicContentTypeForm,
)

# Guardian (django-crud-views[guardian])
from crud_views_guardian.lib.viewset import GuardianViewSet
from crud_views_guardian.lib.views import (
    GuardianManageView,
    GuardianListViewPermissionRequired, GuardianCardListViewPermissionRequired,
    GuardianDetailViewPermissionRequired, GuardianCreateViewPermissionRequired,
    GuardianUpdateViewPermissionRequired, GuardianDeleteViewPermissionRequired,
    GuardianActionViewPermissionRequired,
)
from crud_views_guardian.lib.mixins import GuardianObjectPermissionMixin, GuardianParentPermissionMixin

# Object detail / property grid (INSTALLED_APPS: "crud_views_object_detail")
from crud_views_object_detail.lib import (
    ObjectDetailView, ObjectDetailViewPermissionRequired, ObjectDetailMixin,
    PropertyConfig, PropertyGroupConfig, LinkConfig, BadgeConfig, x,
)

# Experimental navigation — EXPERIMENTAL, opt-in app "crud_views_experimental"
from crud_views_experimental.navigation import Navigation, NavNode, register_navigation, CrudViewNavigationMixin
```

**Not public:** `crud_views.lib.settings.crud_views_settings` (internal — read Django settings instead; its `.as_dict`
still exists but carries no promise), `crud_views.lib.table.attrs.ColumnAttrs`, `crud_views.lib.assets` helpers beyond
`Asset` / `register_assets`, and deep submodule paths (`crud_views.lib.views.form`, `.views.manage`, `.views.delete`,
`.views.list`, `.table.columns`, `crud_views_polymorphic.lib.create_select`, `crud_views_polymorphic.lib.delete`,
`crud_views_workflow.lib.views` / `.mixins` / `.enums` / `.forms`) — they still import, but use the paths above.
`crud_views_guardian.lib.mixins.GuardianQuerysetMixin` exists and is what a custom Guardian list composition needs,
but it is not in the stable list.

---

## Asset registry (`crud_views.lib.assets`)

*Available since 0.18.0.* Stable: `Asset(path, integrity=None, crossorigin=None)` and
`register_assets(key, js=(), css=(), emit=True)` (call in `AppConfig.ready()`; duplicate key → `ImproperlyConfigured`),
plus `crud_views.lib.vendor` and `cv_sources(kind, *, before=(), after=(), keys=None, exclude=())` from
`crud_views.lib.pipeline`. `AssetBundle`, `get_registered`, `CORE_KEY`, `iter_bundles` and `collect` still exist but are
not part of the stable API.

`{% cv_js %}` / `{% cv_css %}` render core assets, then each emitting bundle, each tag carrying the CSP nonce. Core JS
starts with `crud_views/js/adapters.js`, which must load before every other crud_views script if you list files by
hand (without it modal, filter, tooltip and alert dismissal silently stop working); core CSS includes
`crud_views/css/icons.css`. Checks `crud_views.E330`, `W332`, `W340`–`W345`; command `manage.py cv_assets`. Full
guide: [assets.md](assets.md).

---

## System check: `viewset.W280` (unknown `cv_*` attribute)

*Available since 0.19.0.*

Warns when a view declares a `cv_*` **data** attribute that no `crud_views` class declares — a typo or a name left
behind by a rename — and suggests the closest real attribute. Callables, properties, and other descriptors are never
flagged. Exempt intentional custom attributes with `cv_check_ignore_attributes` (a `frozenset[str]`); the allowlist is
unioned across the MRO. A misspelled `cv_context_action_label_mode` / `cv_context_actions_label_mode` is a typical hit.

## Dynamic cancel and success target (`cv_cancel_keys`, `cv_success_keys`)

*Cancel available since 0.21.0, success since 0.26.0; `"auto"` default since 1.0.0rc1.*

| Name | Where | Meaning |
|---|---|---|
| `cv_cancel_key` | view attribute, `str \| None`, default `"list"` | static cancel fallback; `None` = the current view |
| `cv_cancel_keys` | view attribute, `"auto" \| list[str] \| None` | **default `"auto"` on create/update/delete/custom-form/workflow views** (since 1.0.0rc1): accept an accessible registered `list` or `card` origin, plus `detail` on object forms (detail → create excluded). An explicit list allows other registered keys; `None` or `[]` = static `cv_cancel_key` |
| `cv_get_cancel_url(obj=None, user=None, request=None)` | view method | (since 1.0.0rc1) accessible destination URL with the signed captured query (filters, order, page), or `None` when neither origin nor fallback is accessible — then Cancel is omitted |
| `{% cv_cancel_url as url %}` | template tag | use it in custom Cancel templates (`{% if url %}…{% endif %}`); the old key-only recipe is unsupported |
| `cv_get_cancel_key(obj=None)` | view method | key helper only; no permission omission or query restoration |
| `cv_success_key` | view attribute, `str \| None`, default `"list"` | static success redirect target |
| `cv_success_keys` | view attribute, `list[str] \| None`, default `None` | origin keys the success redirect may return to (0.26.0); never restores Cancel query state |
| `cv_get_success_key(obj=None)` | view method | validated origin or `cv_success_key`; object origins fall back when `obj.pk` is `None` (after delete) |
| `cv_origin_keys_registered(keys)` | view classmethod | `True` when every key is registered (`list` may fall back to `card`) |
| `cv_get_origin_key()` | view method | raw origin from the request, `None` if absent or not matching `^[a-z][a-z0-9_]*$` |
| `cv_get_link_url(cls, key, obj=None)` | view method | sibling URL carrying the origin; use it instead of `cv_get_url` in custom link builders |
| `CRUD_VIEWS_ORIGIN_PARAM` | setting, default `"cv_from"` | parameter name; `crud_views.E103` when invalid |
| `viewset.E252` / `viewset.E253` | system check | an entry of `cv_cancel_keys` / `cv_success_keys` is not a registered view key |
| `viewset.E254` | system check | a delete view's success target names an object view |
| `viewset.E256` | system check | a configured Cancel has no usable destination (runtime: `ImproperlyConfigured`) |

Details and recipes: [form-views.md](form-views.md).
