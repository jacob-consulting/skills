---
name: django-crud-views
description: "Build, upgrade and debug UIs with the django-crud-views package (crud_views). Use whenever code uses or is being built on it: ViewSet/ParentViewSet wiring and nested ancestor permissions (AncestorPolicy), List/Detail/Create/Update/Delete views with django-tables2, django-filter and crispy forms, bulk actions, delete previews, per-object Guardian access, django-fsm workflows, formsets, polymorphic models, property grids, non-ORM Resource data, buttons (variants, label modes, CRUD_VIEWS_BUTTON_CLASSES), action menus, icons, base templates, messages, navbar, the Tabler and CoreUI themes and building your own, cv.adapters, static assets with CSP/SRI or django-pipeline, manage pages and cv_access, system checks like viewset.E268, and upgrading from 0.x to 1.0. Also when code imports crud_views, crud_views_guardian, crud_views_workflow, crud_views_polymorphic or crud_views_object_detail. Not for DRF, the Django admin, or plain generic views."
---

# django-crud-views

A library that wires together class-based views, django-tables2, django-filter, and django-crispy-forms into a coherent
CRUD framework. A **ViewSet** groups all views for one model and generates their URL patterns; each **CrudView**
subclass registers itself with its ViewSet through `cv_viewset`, and sibling views find each other by **key**
(`"list"`, `"detail"`, `"update"`, …) to render action buttons and redirects.

Supported: Python 3.12–3.15 with Django 5.2, 6.0 and 6.1 (6.1 since 1.0.0rc1); Django 4.2 (≥ 4.2.8) only on
Python 3.12–3.13. This skill describes package **1.0.0rc1**. If the project pins an older version, is upgrading
from 0.29/0.30, or code mentions names you can't find here, read [references/migration.md](references/migration.md).

## How to use this skill

This file holds the core model and the patterns almost every task needs. Each feature beyond that has its own
reference file with exact import paths, attribute names and the startup checks that guard it. **Read the matching
file before writing code for that feature** — the attribute names are specific (`cv_cancel_keys`, not
`cancel_keys`), many features have non-obvious rules (mixin order, which view types support modals, Guardian's
strict mode), and guessing produces code that silently does nothing or fails `manage.py check`.

| Task | Read |
|---|---|
| First ViewSet, step by step; base template and layout | [quickstart.md](references/quickstart.md) |
| Detail page: own template vs property grid (`cv_property_display`, `ObjectDetailView`) | [detail-views.md](references/detail-views.md) |
| Tables, columns, pagination, card grids, filters (django-filter), ordering, up/down reordering | [lists-and-cards.md](references/lists-and-cards.md) |
| Select rows on a page and act on them together (`BulkSelectionMixin`, `BulkFormViewPermissionRequired`) | [bulk-actions.md](references/bulk-actions.md) |
| Create/update/delete/custom form/action views, delete previews and protection, cancel/success targets, modals, transactions and `cv_on_commit` | [form-views.md](references/form-views.md) |
| Inline formsets (incl. compact), conditional field-groups and conditional formsets, form layout and ownership | [forms-and-formsets.md](references/forms-and-formsets.md) |
| Nested (child) ViewSets and ancestor authorization (`AncestorPolicy`), context buttons, which actions show or are disabled, `⋯` action menus, link access | [actions-and-buttons.md](references/actions-and-buttons.md) |
| Button look: variants (`primary`/`secondary`/`tertiary`/`danger`), `CRUD_VIEWS_BUTTON_CLASSES`, label modes (`label`/`icon`/`both`), form buttons `Submit`/`Button`/`Reset`, cancel links | [buttons.md](references/buttons.md) |
| Per-object permissions with django-guardian | [guardian.md](references/guardian.md) |
| Polymorphic models (django-polymorphic) | [polymorphic.md](references/polymorphic.md) |
| FSM workflows (django-fsm-2), transitions, `run_transition`, audit log | [workflow.md](references/workflow.md) |
| Non-ORM data (S3, REST APIs) via `Resource` | [resources.md](references/resources.md) |
| Developer manage pages, `cv_manage_group`, tracing why a user is denied (`cv_access`), `cv_manage_view` | [manage.md](references/manage.md) |
| Base template contract, template tags, flash messages (`cv_messages`, `cv_alert`), headings, breadcrumbs, navbar, experimental navigation | [templates-and-navigation.md](references/templates-and-navigation.md) |
| Icons: `CRUD_VIEWS_ICONS`, `{% cv_icon %}`, `prefix:name` values, Bootstrap Icons / SVG / theme libraries | [icons.md](references/icons.md) |
| Static assets, CSP nonces, SRI, django-pipeline bundling | [assets.md](references/assets.md) |
| Using the Tabler or CoreUI theme (`django-crud-views-tabler` / `-coreui`: settings, icons, branding, menus); restyling without copying templates, `cv.adapters` / JS events, CSS tokens; building your own theme | [theming.md](references/theming.md) |
| All `CRUD_VIEWS_*` settings | [settings.md](references/settings.md) |
| A system check fired (`viewset.E255`, `crud_views.W357`, …) | [system-checks.md](references/system-checks.md) |
| Every ViewSet / view attribute, mixins, columns, stable import paths | [api-reference.md](references/api-reference.md) |
| Upgrading (0.29/0.30 → 1.0), or a project on an older version | [migration.md](references/migration.md) |
| Date/time pickers, or a type-ahead / autocomplete select for a foreign key too large for a `<select>` (forms and filters) | not in core: package `django-crud-views-extensions` (`crud_views_widget_datetimepicker`, `crud_views_widget_typeahead`); use the **django-crud-views-extensions** skill (plugin of the same name in this marketplace) |

After wiring views, run `python manage.py check`: most misconfigurations are reported there at startup.

---

## Setup

```python
# pip install --pre django-crud-views   (extras: [guardian], [ordered], [polymorphic], [workflow], [all])
# --pre: 1.0.0rc1 is a pre-release; plain `pip install` gets 0.30.0. Pin `django-crud-views>=1.0.0rc1`.
INSTALLED_APPS = [
    ...,
    "django.contrib.humanize",
    "crispy_forms",
    "crispy_bootstrap5",
    "django_tables2",
    "crud_views_object_detail",          # only if you use ObjectDetailView (property grid)
    "crud_views.apps.CrudViewsConfig",
    "myapp",
]
CRISPY_TEMPLATE_PACK = "bootstrap5"
CRISPY_ALLOWED_TEMPLATE_PACKS = "bootstrap5"
CRUD_VIEWS_EXTENDS = "myapp/crud_views.html"   # required: your base template (crud_views.E100 if missing)
```

Since 1.0.0rc1 the package no longer depends on `django-bootstrap5`: render flash messages with
`{% cv_messages %}`, and only add `django_bootstrap5` if your own templates still use its tags.

The `CRUD_VIEWS_EXTENDS` template is what every crud_views page extends. It must `{% load crud_views %}`, render
`{% cv_css %}` and `{% cv_js %}` (core JS/CSS and registered bundles) and `{% cv_config %}` (modal shell), and define
the blocks the views fill — at least `{% block cv_content %}`, typically also `cv_header`, `cv_context` (with
`{% cv_context_actions object %}`), `cv_paragraph` and `cv_filter`. It must also load Bootstrap 5 and Font Awesome 6
(free), the default icon set, which the package does not ship. Copy the site-base and CRUD-layout recipes from
[templates-and-navigation.md](references/templates-and-navigation.md) rather than writing one from memory. All other
settings are optional: [settings.md](references/settings.md).

---

## View classes

| View class | Import from | Use for |
|---|---|---|
| `ListViewPermissionRequired` (+ `ListViewTableMixin`) | `crud_views.lib.views` | Paginated list with a django-tables2 table |
| `DetailViewPermissionRequired` | `crud_views.lib.views` | Single object with your own template |
| `ObjectDetailViewPermissionRequired` | `crud_views_object_detail.lib` | Single object as a property grid |
| `CreateViewPermissionRequired` | `crud_views.lib.views` | New object form |
| `UpdateViewPermissionRequired` | `crud_views.lib.views` | Edit object form |
| `DeleteViewPermissionRequired` | `crud_views.lib.views` | Confirm-delete form (`CrispyDeleteForm`) |
| `CustomFormViewPermissionRequired` | `crud_views.lib.views` | Custom form attached to an existing object (`CustomFormNoObjectView…` for none) |
| `ActionViewPermissionRequired` | `crud_views.lib.views` | One-click POST action on an existing object |
| `CardListViewPermissionRequired` | `crud_views.lib.views` | Card grid with action buttons |
| `OrderedUpViewPermissionRequired` / `OrderedDownViewPermissionRequired` | `crud_views.lib.views` | Up/down reordering (django-ordered-model) |
| `WorkflowViewPermissionRequired` | `crud_views_workflow.lib.views` | FSM state transitions with audit log |

Every class also exists without `PermissionRequired` (no permission check). Guardian variants
(`Guardian…PermissionRequired` in `crud_views_guardian.lib.views`) exist for list, card, detail, create, update,
delete and action views. The `PermissionRequired` variants check the Django model permission matching the view
(`view_`, `add_`, `change_`, `delete_<model>`) and hide action buttons the user can't use.

**Mixins always go before the base view class:** `CrispyViewMixin, MessageMixin, CreateViewPermissionRequired`.

Buttons are configured by key: `cv_list_actions` (per-row buttons on list/card views), `cv_context_actions`
(page-level toolbar). Custom views register a new key with `cv_key` and `cv_path`.

---

## Core pattern: one model, five views

```python
# myapp/views.py
import django_tables2 as tables
from crispy_forms.layout import Row
from crud_views.lib.crispy import Column4, CrispyDeleteForm, CrispyModelForm, CrispyViewMixin
from crud_views.lib.table import Table, UUIDLinkDetailColumn
from crud_views.lib.views import (
    CreateViewPermissionRequired, DeleteViewPermissionRequired, DetailViewPermissionRequired,
    ListViewPermissionRequired, ListViewTableMixin, MessageMixin, UpdateViewPermissionRequired,
)
from crud_views.lib.viewset import ViewSet

from .models import Author

cv_author = ViewSet(model=Author, name="author", icon_header="far:user")  # pk type auto-detected


class AuthorTable(Table):
    id = UUIDLinkDetailColumn()          # LinkDetailColumn for integer pks
    first_name = tables.Column()
    last_name = tables.Column()


class AuthorForm(CrispyModelForm):
    submit_label = "Save"

    class Meta:
        model = Author
        fields = ["first_name", "last_name", "pseudonym"]

    def get_layout_fields(self):
        return Row(Column4("first_name"), Column4("last_name"), Column4("pseudonym"))


class AuthorListView(ListViewTableMixin, ListViewPermissionRequired):
    cv_viewset = cv_author
    table_class = AuthorTable
    cv_list_actions = ["detail", "update", "delete"]


class AuthorDetailView(DetailViewPermissionRequired):
    cv_viewset = cv_author
    template_name = "myapp/author_detail.html"   # extends cv_extends, fills {% block cv_content %}


class AuthorCreateView(CrispyViewMixin, MessageMixin, CreateViewPermissionRequired):
    cv_viewset = cv_author
    form_class = AuthorForm
    cv_message_template_code = "Created »{{ object }}«"


class AuthorUpdateView(CrispyViewMixin, MessageMixin, UpdateViewPermissionRequired):
    cv_viewset = cv_author
    form_class = AuthorForm
    cv_message_template_code = "Updated »{{ object }}«"


class AuthorDeleteView(CrispyViewMixin, MessageMixin, DeleteViewPermissionRequired):
    cv_viewset = cv_author
    form_class = CrispyDeleteForm
    cv_message_template_code = "Deleted »{{ object }}«"
```

```python
# urls.py — every ViewSet, including child ViewSets, adds its own patterns
urlpatterns += cv_author.urlpatterns
```

For a property grid instead of a hand-written detail template, see [detail-views.md](references/detail-views.md).

---

## Nested resources (child ViewSets)

```python
from crud_views.lib.table import LinkChildColumn
from crud_views.lib.views import CreateViewParentMixin
from crud_views.lib.viewset import ParentViewSet

cv_book = ViewSet(model=Book, name="book", parent=ParentViewSet(name="author"))  # /author/<author_pk>/book/


class BookCreateView(CrispyViewMixin, MessageMixin, CreateViewParentMixin, CreateViewPermissionRequired):
    cv_viewset = cv_book          # CreateViewParentMixin assigns the FK to the parent from the URL
    form_class = BookForm         # don't include the parent FK field in the form


class AuthorTable(Table):
    books = LinkChildColumn(name="book", verbose_name="Books")   # link from parent row to child list
```

`ParentViewSet(attribute=...)` names the FK field when it differs from the parent's name. Child list pages get a
`"parent"` context action automatically.

**Ancestor authorization (since 1.0.0rc1).** Every nested request first checks the parents in its URL: read views
need `view` on the parent, write views (create, update, delete — GET included) need `change` on the nearest parent
and `view` above it. A nested generic `ActionView`, custom form or workflow view must declare its pair, or startup
fails `viewset.E268`:

```python
from crud_views.lib.viewset import AncestorPermissions, AncestorPolicy

cv_book = ViewSet(model=Book, name="book", parent=ParentViewSet(name="author"),
                  ancestor_policy=AncestorPolicy(actions={"approve": AncestorPermissions(nearest="change", higher="view")}))
```

Policy options, child/sibling buttons (`ChildContextButton`) and which object each access hook receives:
[actions-and-buttons.md](references/actions-and-buttons.md). Nested Guardian ViewSets: [guardian.md](references/guardian.md).

---

## Hooks and side effects

- Form views: override `cv_form_valid(self, context)` (saves the instance; `context["form"]`, `context["object"]`)
  or `cv_form_valid_hook(self, context)` (after save).
- Action views: implement `action(self, context) -> bool` (truthy → success message, falsy → error message).
- The write phase runs inside `transaction.atomic()`. **Put side effects — mail, Celery tasks, webhooks — in
  `cv_on_commit(self, context)`**, which runs after the commit and never after a rollback; in `cv_form_valid_hook`,
  `action()` or a workflow's `on_transition` they would run before the commit. Details:
  [form-views.md](references/form-views.md#transactions--hooks-since-0270).

---

## Common mistakes

Rows marked **1.0** are breaking changes or silent breaks of 1.0.0rc1; the full upgrade list is in
[migration.md](references/migration.md).

| Mistake | Fix | More |
|---|---|---|
| Mixin after the base view class | Mixins come **before**: `CrispyViewMixin, MessageMixin, CreateViewPermissionRequired` | |
| Child ViewSet URLs missing | Every ViewSet needs its own `urlpatterns += cv_book.urlpatterns` | |
| FK not assigned on child create | Add `CreateViewParentMixin` to the child create view | |
| `ViewSet(pk="UUID")` → no URL matches | `pk` is a URL regex; leave it unset (auto-detected) or use `ViewSet.PK.UUID` | api-reference.md |
| Mail / Celery task sent although the save rolled back | Move it from `cv_form_valid_hook` / `action()` / `on_transition` to `cv_on_commit(context)` | form-views.md |
| **1.0** `{% bootstrap_messages %}` / `{% load django_bootstrap5 %}` → `TemplateSyntaxError` | `{% cv_messages %}`; or add `django-bootstrap5` to your own dependencies | templates-and-navigation.md |
| CRUD layout template without `{% block cv_content %}`: pages render empty (`crud_views.W111`) | Copy the site-base + CRUD-layout recipe | templates-and-navigation.md |
| **1.0** `cv_get_context(self, key, obj, user, request)` override → `TypeError` on the first toolbar | Add `*, location=None` and pass `location=location` to `super()` | actions-and-buttons.md |
| **1.0** Nested editors get 403, child links vanish | Write views need `change` on the parent (`view` above); grant it, or loosen `AncestorPolicy(write=...)` on the child ViewSet | actions-and-buttons.md |
| Startup fails `viewset.E268` | A nested `ActionView` / custom form / workflow view needs `AncestorPolicy(actions={"key": AncestorPermissions(...)})` | actions-and-buttons.md |
| **1.0** `cv_has_access` override reads the parent or page object from `obj` | It now gets the view's own object or `None`; state rules go in `cv_action_enabled`, parent rules in `ancestor_policy` | actions-and-buttons.md |
| `cv_property_display` renders nothing | Core `DetailView` has no property grid — use `ObjectDetailView`, or put `ObjectDetailMixin` first on a polymorphic/guardian detail view | detail-views.md |
| **1.0** `cv_icon_header = ""` to inherit the ViewSet icon now hides it | Use `None` (or `Icon.VIEWSET_DEFAULT`); `Icon.NONE` to suppress | icons.md |
| `cv_modal = True` raises `viewset.E251` | Modals support only `DeleteView`, `CustomFormView`, `CustomFormNoObjectView` and `ObjectDetailView` (not core `DetailView`, create or update) | form-views.md |
| **1.0** `cv_modal_size = "modal-lg"` raises `viewset.E250`; `cv.cvModalOpen(url, "modal-lg")` silently opens the default size | Tokens only: `""`, `"sm"`, `"lg"`, `"xl"` | form-views.md |
| Cascading deletes not shown | `cv_show_related_objects = True` (opt-in); links need `cv_link_related_objects = True` and a `detail` view on the related ViewSet | form-views.md |
| **1.0** Overriding `cv_get_related_objects()` fails `viewset.E263` | Describe effects in `cv_get_delete_preview`, redact in `cv_filter_related_objects` (filter `protected` too) | form-views.md |
| **1.0** Model `delete(self)` without `using` fails `viewset.E264` | `def delete(self, *args, **kwargs)` forwarding to `super()`, or accept `using` | form-views.md |
| **1.0** Test sends HTTP `DELETE` and gets 405 | POST the confirm form: `client.post(url, {"confirm": True})` | form-views.md |
| `DeleteView` success to `"detail"` fails `viewset.E254` | The object is gone after delete; send success to a list-type view | form-views.md |
| **1.0** Custom crispy helper with `form_tag=True` → `ImproperlyConfigured` | The page owns the `<form>`: `helper.form_tag = False` | forms-and-formsets.md |
| **1.0** `{% cv_submit_button %}` / `{% cv_cancel_button %}` / `{% cv_delete_button %}` gone | Build buttons with `Submit` / `Button` / `Reset` from `crud_views.lib.crispy` in the form | buttons.md |
| **1.0** `Submit("submit", "{{ request.user }}")` shows the template code | Button values are literal text; compute the label in Python (`get_submit_button_kwargs()`) | buttons.md |
| **1.0** `helper.inputs = []` no longer hides filter Apply/Reset, and drops the sort | Override `get_form_actions()` to return `None` | buttons.md |
| **1.0** `CRUD_VIEWS_FILTER_RESET_BUTTON_CSS_CLASS` fails `crud_views.E360` | `CRUD_VIEWS_BUTTON_CLASSES = {"form:filter-reset": "..."}` | buttons.md |
| Styling a button red/primary with hand-written `btn-*` classes | Set the target view's `cv_action_variant` (`"danger"` …; delete is already `danger`), or `ContextButton(variant=...)`; classes come from `CRUD_VIEWS_BUTTON_CLASSES` | buttons.md |
| Toolbar should show text, not just icons | `CRUD_VIEWS_LABEL_MODE_DEFAULTS = {"context": "both"}` (per view: `cv_context_actions_label_mode` dict on the page; per target: `cv_context_action_label_mode`) | buttons.md |
| `override_settings(CRUD_VIEWS_*_ACTIONS_LABEL_MODE=...)` has no effect in a test | Those are read at startup; only `LABEL_MODE_DEFAULTS`, `STRICT`, `BUTTON_CLASSES`, `ICONS` are live | settings.md |
| **1.0** `CardAction(no_label=True)` (even `False`) raises | `CardAction(label_mode="icon")` | lists-and-cards.md |
| **1.0** Card actions turn `btn-primary`, or show icon + label | `CardAction.variant` defaults to the target's variant; set `variant="secondary"` / `label_mode="label"` | lists-and-cards.md |
| **1.0** `ImportError: OrderedUpDownPermissionRequired` | Renamed `OrderedDownViewPermissionRequired`, no alias | lists-and-cards.md |
| **1.0** Table's Actions column moved | `Meta.sequence` is now used as written: add `"actions"` where you want it | lists-and-cards.md |
| Bulk selection column missing | `BulkSelectionMixin` goes before `ListViewTableMixin`; write the change in the destination's `cv_form_valid` | bulk-actions.md |
| `AttributeError: type object '…FormSet' has no attribute 'can_order'` | `FormSet(klass=...)` needs the result of `inlineformset_factory(..., formset=YourInlineFormSet)`, not the `InlineFormSet` subclass | forms-and-formsets.md |
| Formset rows never render | The parent form layout lacks `Formsets()` | forms-and-formsets.md |
| **1.0** Formset rows suddenly show bordered cards with legends | `row_legend=False` on each `FormSet` level that should stay plain | forms-and-formsets.md |
| **1.0** Startup fails `crud_views.E312` (was warning W320) | Add `empty_values={...}` on the `ConditionalGroup` for that field pair | forms-and-formsets.md |
| Hand-rolled date picker or autocomplete endpoint, or a `ModelChoiceField` rendering thousands of users | Use `django-crud-views-extensions` (assets come through `{% cv_js %}`; the typeahead re-checks permission per request) | **django-crud-views-extensions** skill |
| Widget dead in a row added with the formset add button | Initialize on `cv:formset:row-added` (since 0.29.4) inside `event.target` | forms-and-formsets.md |
| Polymorphic list offers `"create"` | Use `cv_context_actions = ["create_select"]` | polymorphic.md |
| Polymorphic create/update returns 404 | Every subtype the picker offers needs an entry in `polymorphic_forms` (or narrow `cv_polymorphic_include`) | polymorphic.md |
| **1.0** `ValidationError` building a `GuardianViewSet` | Remove `cv_guardian_accept_global_perms` (set it per view) and `cv_guardian_parent_permission` / `_create_permission` (use `AncestorPolicy`) | guardian.md |
| Guardian: users see no objects | Strict mode ignores model-level grants; `assign_perm`, or `cv_guardian_accept_global_perms = True` on the view | guardian.md |
| Guardian: creator can't see the object they just created | Nothing grants automatically; `assign_perm` the creator in `cv_form_valid` after `super()` | guardian.md |
| Guardian: grant on the parent, but child rows stay hidden | Use plain `ListView` / `DetailView` on the nested Guardian ViewSet (the ancestor check is the gate); `GuardianParentPermissionMixin` + core view now fails `crud_views_guardian.E001` | guardian.md |
| **1.0** `cv_has_access` override on a nested Guardian create has no effect | Override `cv_create_has_access(user, rendering_view, parent_obj)` and call `super()` | guardian.md |
| **1.0** Superusers get 403 on the manage pages | Run `manage.py cv_manage_group` and add them to `CRUD_VIEWS_MANAGE_GROUP`; DEBUG and superuser status grant nothing | manage.md |
| Need to know why a user is denied a URL | `python manage.py cv_access /path/ username` | manage.md |
| `obj.wf_confirm()` called directly: no history, no save | `run_transition(obj, "wf_confirm", user=actor)` from `crud_views_workflow.lib` | workflow.md |
| **1.0** HTML in workflow help text shows escaped | Help texts are literal; put trusted markup in an app template | workflow.md |
| Hand-placed `{% cv_context_button %}` for a POST key does nothing | Also render `{% cv_context_action_form "key" %}` outside any `.btn-group` | detail-views.md |
| Startup fails `viewset.E110` on a backend-only view | Give it `cv_action_label_template_code` and `cv_action_short_label_template_code`; `cv_backend_only = True` exempts only header/paragraph | system-checks.md |
| Startup fails `viewset.E255` | A context button's target (`key_target`, `child_name`/`child_key`, `sibling_name`) doesn't resolve | actions-and-buttons.md |
| Startup warns `viewset.W280` | A `cv_*` attribute no class recognizes — fix the typo, or allow it via `cv_check_ignore_attributes` | system-checks.md |
| Startup warns `viewset.W290`, or no `⋯` menu appears | A key in `cv_*_actions_inline` isn't among the view's actions; or an overridden actions template lacks the `{% if group is None %}` branch | actions-and-buttons.md |
| **1.0** Tests assert the long title on icon-only actions | Tooltips now use the short caption | actions-and-buttons.md |
| Icon invisible (empty `<i class="truck">`, `<i class="fa-regular fa-box">`) | Use `prefix:name` (`fas:truck`): bare unknown names are raw classes, and most FA free icons are solid-only. Templates render icon values with `{% cv_icon %}` | icons.md |
| **1.0** Silenced `crud_views.W352` but the alias warning is back | The alias case is now `crud_views.W357`; silence that (or give the entry a concrete value) | icons.md |
| **1.0** Hand-listed static files: modals, tooltips, alert close dead | Put `crud_views/js/adapters.js` before every other crud_views script, add `crud_views/css/icons.css`; or use `{% cv_js %}` / `cv_sources()` | assets.md |
| `cv_sources("js", keys=["crud_views"])` drops the object-detail tabs | Add `"crud_views_object_detail"` to `keys` | assets.md |
| `PIPELINE` built with `[*cv_sources("js"), ...]` → `AppRegistryNotReady` | Keep it lazy: `cv_sources("js", before=[...], after=[...])` or `[...] + cv_sources("js")` | assets.md |
| Extension bundled by pipeline in CDN mode (`W345`) | Switch the extension to vendored mode; list CDN entries with `manage.py cv_assets --external` | assets.md |
| **1.0** Replacing the whole `cv.adapters = {...}` map: alert close throws | Assign single entries; a custom modal adapter needs `onHidden` | theming.md |
| Tabler/CoreUI theme installed but pages look stock | The theme app must come before `crud_views` in `INSTALLED_APPS`, and `CRUD_VIEWS_EXTENDS` must point at the theme's `page.html` (CoreUI: `crud_views_coreui.E002`) | theming.md |
| Copying a stock template to change a class or colour | Prefer `CRUD_VIEWS_BUTTON_CLASSES` keys, `--cv-*` CSS tokens and the template hooks; copies break on upgrades | theming.md |
| `ImportError` on `import crud_views` | `django-filter` and `django-crispy-forms` are required dependencies; fix the install | |
