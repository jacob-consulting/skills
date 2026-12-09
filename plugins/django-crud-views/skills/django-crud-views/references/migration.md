# Upgrading and older package versions

The rest of this skill describes the current package (1.0.0rc1). Read this file when a project pins an
older `django-crud-views`, when you are upgrading one, or when code or errors mention names that no
longer exist. Newest first. Each row says what you see after upgrading and what to change; the linked topic file
describes the new way.

- [1.0.0rc1 — from 0.29.x / 0.30.x](#100rc1--from-029x--030x)
- [0.30.0 — icon registry](#0300--icon-registry) and older releases
- [Feature availability](#feature-availability)

## 1.0.0rc1 — from 0.29.x / 0.30.x

Breaking. 1.0 collects the 0.30.0 icon-registry break (see the 0.30.0 section; skip it if already on 0.30) and
many changes since. Order of work: raise dependency floors, run `python manage.py check` until clean, then go
through the silent breaks, which raise nothing. Package source of truth: `docs/migrating-1.0.md` in the repo.

### Step zero: dependencies

| Dependency | Old minimum | New minimum | Applies to |
|---|---|---|---|
| Django | 4.2.0 | 4.2.8 | core |
| Pydantic | 2.2.1 | 2.9.0 | core |
| typing-extensions | 4.7.1 | 4.12.0 | core |
| django-polymorphic | 3.1.0 | 4.6.0 | `polymorphic` extra |
| django-guardian | 2.4 | 3.3.1 | `guardian` extra |

Refresh lock files with your extras selected. **`django-bootstrap5` is no longer a dependency** (#221): replace
`{% bootstrap_messages %}` with `{% cv_messages %}` (crud_views tag library); if you keep `{% bootstrap_css %}`,
`{% bootstrap_javascript %}` etc., add `django-bootstrap5` to your own requirements and keep `django_bootstrap5` in
`INSTALLED_APPS`, or `{% load django_bootstrap5 %}` raises `TemplateSyntaxError`.

### Step one: fails at startup or on first use

| Symptom after upgrading | Change |
|---|---|
| `crud_views.E350` **[0.30]** | removed icon settings → `CRUD_VIEWS_ICONS` (see 0.30.0 below, [icons.md](icons.md)) |
| `crud_views.E360` | `CRUD_VIEWS_FILTER_RESET_BUTTON_CSS_CLASS` removed → `CRUD_VIEWS_BUTTON_CLASSES = {"form:filter-reset": "btn btn-secondary"}` ([buttons.md](buttons.md)) |
| `viewset.E250` | `cv_modal_size = "modal-lg"` → tokens `""`, `"sm"`, `"lg"`, `"xl"` ([form-views.md](form-views.md)) |
| `viewset.E263` + runtime `ImproperlyConfigured` | `cv_get_related_objects()` overrides are never called: move extra rows to `cv_get_delete_preview(boundaries, *, using)` returning `DeletePreviewContribution`s and redaction to `cv_filter_related_objects(user, related)` starting from `super()` ([form-views.md](form-views.md)) |
| `viewset.E264` / runtime `ImproperlyConfigured` | model `delete()` must accept keyword `using`: `def delete(self, *, using=None, keep_parents=False): return super().delete(using=using, keep_parents=keep_parents)` or `**kwargs` |
| `crud_views.E109` / `viewset.E265` | `CRUD_VIEWS_DELETE_PREVIEW_LIMIT` / `cv_delete_preview_limit` must be a positive `int` or `None` (default now 50) ([settings.md](settings.md)) |
| `viewset.W246` **[0.30]** | object-detail group `icon` prefix not registered: register it in `CRUD_VIEWS_ICON_LIBRARIES` or fix it |
| `viewset.E268` (and `ImproperlyConfigured` on request) | a **nested** generic `ActionView`, custom form view or workflow view needs `ancestor_policy=AncestorPolicy(actions={"<registered key>": AncestorPermissions(nearest="change", higher="view")})` on its ViewSet; `viewset.E267` = key not registered ([actions-and-buttons.md](actions-and-buttons.md)) |
| `viewset.E256` | a configured Cancel fallback has no usable registered destination: point `cv_cancel_key` at an existing view ([form-views.md](form-views.md)) |
| `crud_views_guardian.E001` (and `ImproperlyConfigured`) | custom nested Guardian view missing `GuardianObjectPermissionMixin` (object views) / `GuardianQuerysetMixin` (list/card), or placed after the core class: put it first or use the shipped `Guardian*ViewPermissionRequired` ([guardian.md](guardian.md)) |
| `crud_views.E312` (was warning W320) | conditional field without a supported automatic empty value: declare `empty_values` for it ([forms-and-formsets.md](forms-and-formsets.md)) |
| `SILENCED_SYSTEM_CHECKS` no longer silences an icon alias warning | alias condition moved from `crud_views.W352` to `crud_views.W357`; keep W352 for unknown prefixes ([system-checks.md](system-checks.md)) |
| `ValidationError` naming `label_mode` when building `CardAction` | `CardAction(no_label=...)` removed, rejected for any value incl. `False`: use `label_mode="icon"` or omit it |
| `ValidationError` when a `GuardianViewSet` module is imported | `cv_guardian_accept_global_perms` key removed (it never changed access): set `cv_guardian_accept_global_perms = True` on each Guardian **view** class that should accept global perms ([guardian.md](guardian.md)) |
| `ValidationError` naming `AncestorPolicy` on a `GuardianViewSet` | `cv_guardian_parent_permission` / `cv_guardian_parent_create_permission` removed (also for `None`). Parent key now comes from the **child** ViewSet's `AncestorPolicy(read=..., write=..., actions=...)`; old `None` (skip) = `AncestorPolicy(provider="none")` on the **parent** ViewSet ([guardian.md](guardian.md)) |
| `ImportError: OrderedUpDownPermissionRequired` | renamed `OrderedDownViewPermissionRequired` (`crud_views.lib.views`), no alias ([lists-and-cards.md](lists-and-cards.md)) |
| `TypeError` on the first toolbar | `cv_get_context()` override needs keyword-only `location`: `def cv_get_context(self, key=None, obj=None, user=None, request=None, *, location=None)` and pass `location=location` to `super()` |
| `ImproperlyConfigured` from `cv_render_form` | custom crispy helper must set `helper.form_tag = False`; move `form_action`/`form_id`/`attrs`/`form_class`/non-POST `form_method` to the page `<form>` (they warn, or raise under `CRUD_VIEWS_STRICT`) ([buttons.md](buttons.md), [theming.md](theming.md)) |
| `ValueError` when a layout button renders | `slot=` must be `form:<kind>` with kind `submit`, `cancel`, `delete`, `filter-submit`, `filter-reset`; `tag=` accepts only `None`, `"button"`, `"a"` (an HTML `tag` attribute becomes `data_tag=...`) ([buttons.md](buttons.md)) |
| `ValueError` (strict) / warning on an icon-only button | an icon-only action or form button has no icon: give it one or use `"label"`/`"both"`; `viewset.W292` flags static cases |
| Duplicate-key error on a Resource ViewSet | `manage` is auto-registered for Resources now: delete your `cv_key="manage"` view and pass `manage_view_class="myapp.manage.ProjectManageView"` to the ViewSet ([manage.md](manage.md)) |
| `ValueError` instead of `KeyError` from `GuardianViewSet.assign_perm` / `remove_perm` / `get_objects_for_user` | unknown, empty or non-string permission key; catch `ValueError` or fix the key |
| `ImproperlyConfigured` on a nested write | nested `cv_get_db_alias()` now passes `instance=obj` to the router; nested ViewSets support only the `default` database. Fix the router, don't force `default` |
| `ImproperlyConfigured` / stale objects in workflow | workflow object, actor, `WorkflowInfo` and `ContentType` must live on the selected write alias; load inputs from it ([workflow.md](workflow.md)) |
| `TemplateSyntaxError` for `cv_submit_button`, `cv_cancel_button`, `cv_delete_button`, `cv_is_true`, `cv_is_false`, `cv_is_list`, `cv_filter_icon` **[0.30]**, `cv_header_icon_class` **[0.30]** | removed; form buttons come from `Submit` / `Button` / `Reset` of `crud_views.lib.crispy`; icons via `{% cv_icon %}` |
| `EmptyPage` on the first/last page of a table | an override of django-tables2 block `pagination.previous` / `.next` must test `table.page.has_previous` / `has_next` first (blocks now run on every page) ([lists-and-cards.md](lists-and-cards.md)) |
| Custom JS modal adapter: page falls back to full-page navigation, console error | `cv.adapters.modal` needs `onHidden(modalEl, callback)` returning an idempotent unsubscribe (`cv.bootstrapAdapters(ns)` supplies it) ([theming.md](theming.md)) |

### Settings and manage diagnostics

| Symptom after upgrading | Change |
|---|---|
| Manage pages / the manage action vanished for staff and superusers; or appear in production | every manage request needs an active, authenticated member of `CRUD_VIEWS_MANAGE_GROUP` (default `CRUD_VIEWS_MANAGE`); `CRUD_VIEWS_MANAGE_VIEWS_ENABLED` default is now `"yes"` (was `"debug_only"`); `"no"` is hard off even for members; `"debug_only"` = member + `DEBUG`. Run `python manage.py cv_manage_group` after `migrate` and add developers to the group; set `"no"` to disable ([manage.md](manage.md), [settings.md](settings.md)) |
| Nested manage page 403 for a group member | nested manage is a Read endpoint: ancestor `view` permission is still required |
| Card buttons show icon + label (#213) | `CRUD_VIEWS_LABEL_MODE_DEFAULTS = {"card": "label"}` for the old look; per view `cv_card_actions_label_mode = "label"`, per button `CardAction(label_mode="label")` |
| Card buttons are outline buttons (#466) | restore with `CRUD_VIEWS_BUTTON_CLASSES = {"card:primary": "btn btn-primary btn-sm", "card:secondary": "btn btn-secondary btn-sm", "card:danger": "btn btn-secondary btn-sm", "card:menu-toggle": "btn btn-secondary btn-sm"}` |
| Code reading `CardListView.cv_card_actions_label_mode` gets `None` | default is `None` (= `"card"` floor) instead of `"both"`; call `cv_get_card_actions_label_mode()` or read `cv_label_mode` from the button context |
| Card action to a create view renders primary | `CardAction.variant` defaults to the target view's variant; set `variant="secondary"` for the 0.29 look ([buttons.md](buttons.md)) |
| Object-detail pages show choice labels instead of stored codes | per property `x("process", choices_display=False)`; no global switch ([detail-views.md](detail-views.md)) |
| Object-detail model help text disappeared | hidden by default: `CRUD_VIEWS_OBJECT_DETAIL_SHOW_HELP_TEXT = True` or view `cv_object_detail_show_help_text = True`; property `detail=True/False` still wins |
| Object-detail empty strings show a muted em dash | `""` now renders like `None` in char/text/default leaves; copied leaves must use `display_value` |
| Object-detail accordion: first group open | intentional; put the most useful group first. Copied group templates must use `presentation.selected` |
| Heading levels look wrong / you copied card, modal, workflow or object-detail templates only to change the `<h5>` | set `CRUD_VIEWS_HEADER_LEVEL` to your `{% cv_header %}` level (1–5) and delete those copies ([settings.md](settings.md), [templates-and-navigation.md](templates-and-navigation.md)) |

### Nested ViewSets, permissions and links

| Symptom after upgrading | Change |
|---|---|
| 403 on child create/update/delete for users who used to pass | every nested request checks its URL ancestors first. Defaults: Read (list, card, detail, redirect, manage) needs `view` on every protected ancestor; Write (create/update/delete incl. their GET form, ordered up/down, polymorphic create/type select) needs `change` on the nearest and `view` above. Deleting a Book needs Publisher `change`, not `delete`. Grant `change`, or relax via `CRUD_VIEWS_ANCESTOR_*` / `AncestorPolicy` ([actions-and-buttons.md](actions-and-buttons.md), [settings.md](settings.md)) |
| Guardian child under a core parent: object-grant users lose access, model-grant users gain it | the **parent's** ViewSet class decides: core parent = model permission, `GuardianViewSet` parent = object grant (strict). Make the parent a `GuardianViewSet` to keep object-based protection |
| A child view's `cv_guardian_accept_global_perms` no longer relaxes the parent check | declare `AncestorPolicy(accept_global_perms=True)` on the ancestor `GuardianViewSet` |
| Ancestor rows ignore a view's `get_queryset()` (soft delete, tenant scope) | ancestors load through the parent **ViewSet's** `get_queryset()`; move shared scoping there |
| Child buttons / child card actions / bulk toolbar hidden or disabled | links now apply the destination's ancestor policy and own permission before `cv_action_enabled`; parent `view` without `change` removes child write links |
| `cv_has_access(user, obj)` override gets `None` or a different object | it receives only the target's own object (`None` for list/create). Parent/state rules → `cv_action_enabled(user, obj)` (gets own object, or the immediate parent for a nested list/create) ([actions-and-buttons.md](actions-and-buttons.md)) |
| Nested Guardian create control hidden; `cv_has_access` override ignored | nested Guardian create's `cv_has_access` denies everything: use `cv_create_has_access(user, rendering_view, parent_obj)` (`rendering_view` may be `None`); actor and parent gates run first and can't be bypassed ([guardian.md](guardian.md)) |
| `cv_get_parent_object()` override no longer affects create controls / parent buttons | they use the request-resolved URL parent (guard state); only Cancel still calls the hook |
| Custom `ContextButton.get_context` create buttons stay hidden | the key-based correction (`key_target="create"`) is gone; each button follows its actual target. Use `check_link_access(target, user, *, obj=None, known_ancestors=())` from `crud_views.lib.link_access` for a complete direct decision |
| Direct `view.cv_get_context(key, obj=obj)` raises in tests | pass `user=request.user` explicitly |
| Breadcrumb items render as plain text | generated breadcrumb links now run the target's permission/state hooks; denied items keep their label with `url=None` |
| Inactive users (`AllowAllUsersModelBackend`) get 403 on Guardian views | intended; no setting restores it |
| `GuardianViewSet(model=Car)` infers `app.view_vehicle` | default permissions follow `GUARDIAN_GET_CONTENT_TYPE`; audit grants against the selected content type |
| `guardian_config.cv_guardian_accept_global_perms` empty in a manage template | read `guardian_config.get_objects_for_user` and `views.<key>.guardian_policy.effective_policy` |

### Delete views

| Symptom after upgrading | Change |
|---|---|
| HTTP `DELETE` returns 405 | closed on core, Guardian and polymorphic delete views, no opt-in; post the confirmation form (`client.post(url, {"confirm": True})`) |
| Confirmed POST on a protected object shows the protection page (200 / 422 modal) instead of `ProtectedError` | intended; the stock page omits the whole form while `has_protected_objects` |
| Copied `view_delete.content.html` loses the blocked notice | guard the include with `related_summary or has_protected_objects or related_objects or delete_preview_truncated`, wrap the form in `{% if not has_protected_objects %}`, keep `delete_preview_incomplete` warning separate ([form-views.md](form-views.md)) |
| Copied protected list renders wrong items | `protected_objects` entries are `{obj, url}` (`url` always `None`), filtered and capped; use `node.obj` |
| Custom `cv_filter_related_objects` leaks protected labels | it must filter `related.protected` too; start from `super().cv_filter_related_objects(user, related)` |
| Copied `DeletePreviewBoundary` raises `ValueError` | boundaries gained `field_model`; match supplied descriptors on all six fields (`kind`, `model`, `field_name`, `using`, `source_pks`, `field_model`) |
| Custom `cv_get_atomic()` on a delete view | use `transaction.atomic(using=self.cv_get_delete_db_alias(), savepoint=False)` |
| Long previews shortened | `CRUD_VIEWS_DELETE_PREVIEW_LIMIT` default 50; `None` = unlimited |

### Forms, buttons and Cancel

| Symptom after upgrading | Change |
|---|---|
| Selectors/tests for `input[type="submit"]`, `input[name="reset"]`, `input#filter-button` find nothing | form buttons are `<button>` with text in a `<span>`; names, values, ids, classes unchanged ([buttons.md](buttons.md)) |
| Button label shows `{{ request.user }}` literally | form-button values/labels are literal text; compute them in Python (`get_submit_button_kwargs()`) |
| Custom form-button template renders empty attributes | it gets the `cv_*` leaf contract: `input.value` → `cv_value` / `cv_label`, `input.name` → `cv_name`, `input.id` → `cv_id`, `input.input_type` → `cv_type`, `input.flat_attrs` → `cv_flat_attrs`, classes via `{% cv_button_class "form" cv_key cv_label_mode %}` + `cv_css_class` |
| Override of crispy `layout/baseinput.html` no longer styles buttons | register `form:*` classes or override `crud_views/tags/button/form.html` |
| `helper.inputs = []` no longer hides filter Apply/Reset (and drops sort inputs) | override the filter helper's `get_form_actions()` to return `None`; buttons added with `add_input()` keep old markup — return them from `get_form_actions()` in a `FormActions` instead ([lists-and-cards.md](lists-and-cards.md)) |
| `get_cancel_button()` returns `None` | it is `Button | None` now; filter `None` before building `FormActions` |
| Cancel goes back to the origin list with its filters instead of `cv_cancel_key` | `cv_cancel_keys="auto"` is the default for standard forms; `cv_cancel_keys = None` (or `[]`) restores static cancel. Cancel is omitted when no target is accessible ([form-views.md](form-views.md)) |
| Copied template with `{% cv_context_url view.cv_get_cancel_key as url %}` | use `{% cv_cancel_url as url %}{% if url %}<a href="{{ url }}" ...>{% endif %}` |
| Tests asserting exact Cancel hrefs fail | links carry signed captured query state (`cv_from_cancel`) |
| Form buttons stay text-only | `"form"` label-mode floor is `"label"`; opt in with `CRUD_VIEWS_FORM_ACTIONS_LABEL_MODE` or the floor |
| Standalone `{% crispy form %}` of a library form has no `<form>` | library helpers use `form_tag=False`; wrap it yourself without a second `{% csrf_token %}` |
| Plain HTML string from `Column1`–`Column12` `get_rendered_fields()` renders as text | autoescaped now; build it with `format_html()` |

### Formsets and conditional fields

| Symptom after upgrading | Change |
|---|---|
| Formset rows have a card frame and legend | default for ordinary rows: `FormSet(..., row_legend=False)` per level for plain rows; compact rows are borderless — `CompactLayout(row_border=True)` restores borders ([forms-and-formsets.md](forms-and-formsets.md)) |
| Edit-only extras or forged row IDs reject the whole submission | `cv_additions_not_allowed` / `cv_invalid_row` errors before any save; send only rendered values |
| Hand-built formset row AJAX gets 400 | send `None` for create-page root/unsaved rows, `0` top-level index, declared child index per level |
| Off conditional fields keep or clear differently | field-aware empty values (file: `False` clears, `None` keeps); unsupported → `crud_views.E312` |
| Copied `conditional/toggle_group.html` / `formsets/formsets.html` | render `cv_toggle_field` / `x_formset.cv_toggle_field` directly — it is the full bound name (`editor-0-active`) |
| Widgets dead in custom-inserted DOM | call `cv.initConditional(root)` and `cv.initFormsets(root)` (repeat-safe) |

### Icons, tooltips, markup and JavaScript (raise nothing)

| Symptom after upgrading | Change |
|---|---|
| `cv_icon_header = ""` hides the ViewSet header icon | `""` now suppresses; use `None` or `Icon.VIEWSET_DEFAULT` (`from crud_views.lib.icons import Icon`) to inherit, `Icon.NONE` to suppress ([icons.md](icons.md)) |
| Icon-only context/list tooltips show the short caption | `cv_title` = short caption; hidden `cv_label` stays full; overflow items with visible labels have no title |
| Bootstrap tooltips instead of browser tooltips | `data-cv-tooltip` on icon-only buttons, filter toggle, card-order and formset controls; opt out with `cv.adapters.tooltip = {init() {}}` |
| `cv.cvModalOpen(url, "modal-lg")` / `data-cv-modal-size="modal-lg"` open the default size | use `"lg"` (no check sees these) |
| Hand-listed static files: modal, filter, tooltips, alert close dead | add `crud_views/js/adapters.js` before every other crud_views script, plus `crud_views/css/icons.css` **[0.30]**; or use `{% cv_js %}` / `cv_sources()` ([assets.md](assets.md)) |
| Alert close button throws `TypeError` | a script replacing the whole `cv.adapters` map after core must include `alert` with `close(el)` (e.g. `cv.bootstrapAdapters(ns).alert`); a `tab` entry, if present, needs both `init(el)` and `dispose(el)`. Prefer `Object.assign(cv.adapters, {...})` |
| `cv_sources("js", keys=["crud_views"])` misses object-detail tabs | use `keys=["crud_views", "crud_views_object_detail"]` |
| CSS/tests on markup fail | pagination uses `page-previous`/`page-next` icons + hidden labels, disabled ends are `<a class="page-link" aria-disabled="true">`; `hidden` attribute instead of `d-none`; empty action containers are not rendered (`[cv-list-container]` may be absent); one button attribute order; card buttons carry `cv-key`, card POST actions are `<button type="button">`; active toolbar action has `aria-current="page"` and a list/card button targeting the current view renders `active`; container `aria-label` is translated; cancel class `btn btn-secondary`; alerts get `role="alert"`; alert close uses `data-cv-alert-dismiss`; formset control titles are "Move up"/"Move down"/"Add row"/"Delete row" |
| Object-detail tab/accordion IDs changed | IDs are scoped; set `cv_object_detail_id` and explicit group `id` keys for stable targets |
| `ALERT_CLASSES` / `ICON_NAMES` import from `crud_views.lib.messages` fails | use `LEVELS` and icon names `message-<level>` |

### Workflow

| Symptom after upgrading | Change |
|---|---|
| HTML in `cv_transition_help_text` / `cv_comment_help_text` shows as text | escaped literal text now; put trusted markup in your own template |
| Comment field label gone | all-NONE comment policies omit the visible wrapper |
| Copied `crud_views_workflow/view_workflow.action.html` | extend `crud_views/snippets/form_frame.html`, fill `cv_form_body`, render with `{% cv_render_form %}` ([workflow.md](workflow.md)) |

New, optional: `workflow_check_transition(self, name, *, user)`, `run_transition(obj, name, *, user, comment=None)`
from `crud_views_workflow.lib`, `cv_transition_presentation = "buttons"`.

### Copied templates and downstream themes

Upgrading a theme is mostly deleting copies; details in [theming.md](theming.md) and [buttons.md](buttons.md).

| Copied template | Change |
|---|---|
| `tags/messages.html` | delete; renders `class="alert alert-"` (dicts now have `level`/`text`). Override `tags/alert.html` and register `alert:<level>` classes |
| `tags/alert.html` | close control: `data-cv-alert-dismiss` instead of `data-bs-dismiss="alert"` (not both); keep `role="alert"` |
| `tags/button_submit.html`, `button_cancel.html`, `button_delete.html`, `tags/icon.html` **[0.30]**, `crud_views/detail/`, `crud_views/shared/config.html` | delete; never rendered |
| `view_create/update/custom_form/delete.content.html` | delete; override block `cv_form_frame` of `snippets/form_frame.html` (old copies lack `enctype`, so file uploads fail) |
| `view_card.content.html` | delete or re-copy; old copies miss the translated empty state "No items found." — fill the `tags/card.html` blocks `card_title`, `card_content`, `card_actions` instead |
| `tags/form.html` | body is `{% load crispy_forms_tags %}{% crispy form cv_form_helper %}` |
| `tags/context_action.html`, `list_action.html`, `card_action.html`, `actions_menu_item.html` | move markup into `tags/button/action.html` / `menu_item.html` and rename keys: `cv_url`→`cv_href`, `cv_icon_action`→`cv_icon` (`{% cv_icon cv_icon %}`), `cv_action_label`→`cv_label`, `cv_action_short_label`→`cv_short_label`, `cv_is_active`→`cv_active`, `cv_no_label`/`cv_label_visible`→`cv_label_mode`; `cv_access`/`cv_action_enabled` gone (`cv_disabled`, `cv_disabled_reason`) |
| `tags/actions_menu_item_label.html` | move to `tags/button/menu_item_label.html` |
| `tags/context_actions.html`, `columns/actions.html`, `tags/button/container.html` | `cv_container_tag` gone: use `{% cv_container_layout %}` (`cv_layout.tag`, `.label`, `.empty`) and the `<location>:container-tag` key |
| `tags/actions_menu.html`, `actions_menu_toggle.html` | `cv_menu_wrapper_class` / `cv_toggle_class` gone: `{% cv_button_class cv_location "menu-wrapper" %}` / `"menu-toggle"` |
| `tags/context_action_filter.html` | honour `cv_label_mode`; two spans `data-cv-filter-icon="open"`/`"close"` hidden with `hidden`; `aria-expanded`, `aria-controls="filter-collapse"` |
| `formsets/control.html` | add `data-cv-class`, `data-cv-class-danger`, `data-cv-tooltip="formset"` |
| `modal/content.html` | close button `data-cv-modal-dismiss`; shell is `modal/shell.html` |
| `snippets/pagination.html`, table pagination blocks | delete if only for arrows: map `page-previous` / `page-next` icons and `pagination:hidden-label` |
| `tags/card.html`, `modal/content.html`, workflow and object-detail group templates copied for heading levels | delete; `CRUD_VIEWS_HEADER_LEVEL` and `{% cv_heading %}` |
| Copies made to put icon classes on the button | register the icon library with `placement: "host"` |
| Page/modal/group title templates | use `cv_heading_icon` and the `heading:size-N`, `heading:icon-host` slots |
| Manage templates | stock pages are structured cards with `manage_*` context; legacy blocks/context still work but don't get new cards ([manage.md](manage.md)) |

Theme hooks instead of copies, all from `AppConfig.ready()`: `register_button_classes()`, `register_icon_library()` /
`register_icons()`, `register_label_mode_defaults()`, `cv.adapters.{modal,tooltip,collapse,alert,tab}`.

### Experimental navigation

Opt-in only. Pre-1.0 experimental users: add `"crud_views_experimental"` to `INSTALLED_APPS`, import from
`crud_views_experimental.navigation` (was `crud_views.experimental.navigation`), move template overrides and static
includes to `crud_views_experimental/navigation/`; tree class defaults changed (`experimental-navigation-tree:group`
`fw-medium text-decoration-underline`, `:list` `list-unstyled mb-0`, `:toggle` `btn btn-outline-secondary p-2`).
The logger name `crud_views.experimental.navigation` is unchanged.

### New in 1.0.0rc1 (no migration needed)

Bulk actions ([bulk-actions.md](bulk-actions.md)), ViewSet navbar (`cv_navbar`, `NavBar`), button class table and
variants ([buttons.md](buttons.md)), label modes for every location, `check_link_access`, manage commands
`cv_manage_group`, `cv_access`, `cv_manage_view` and the Access check card ([manage.md](manage.md)), dynamic Cancel
restoring list state, delete preview providers, `CRUD_VIEWS_HEADER_LEVEL` / `{% cv_heading %}`, workflow button
presentation, `crud_views_experimental` navigation.

## 0.30.0 — icon registry

Breaking. Icons go through one registry ([icons.md](icons.md)); values are semantic names or `prefix:name`.

| Symptom after upgrading | Change |
|---|---|
| Startup error `crud_views.E350` | Removed settings. `CRUD_VIEWS_FILTER_ICON` / `CRUD_VIEWS_ACTIONS_MENU_ICON` → `CRUD_VIEWS_ICONS = {"filter": "fas:filter", "actions-menu": "fas:ellipsis"}`. `CRUD_VIEWS_OBJECT_DETAIL_ICONS_LIBRARY` / `_CLASS` / `_TYPE` / `_PREFIX` / `CRUD_VIEWS_OBJECT_DETAIL_NAMED_ICONS` → gone; object detail defaults to Font Awesome. Old Bootstrap look: `CRUD_VIEWS_ICONS = {k: BOOTSTRAP_ICONS[k] for k in ("boolean-true", "boolean-false", "property-detail", "text-icon")}`; `CRUD_VIEWS_ICONS = BOOTSTRAP_ICONS` switches every icon |
| Object detail group icons vanished, no check fires | No more auto-prefix: `"icon": "truck"` now renders `<i class="truck">`. Write `"fas:truck"` / `"bi:truck"`, or add `"truck"` to `CRUD_VIEWS_ICONS`. Unknown prefixes warn `viewset.W246` |
| Custom button/menu template shows no icon | `cv_icon_action`, `cv_icon_header`, `cv_menu_icon` hold icon values, not classes: replace `<i class="{{ cv_icon_action }}">` with `{% load crud_views %}{% cv_icon cv_icon_action %}` |
| Custom template fails (`TemplateSyntaxError`, `TemplateDoesNotExist`) or renders no icon: it uses `cv_header_icon_class`, `cv_filter_icon_class`, `{% cv_filter_icon %}`, `crud_views/tags/icon.html` or the object detail filters `icon_class` / `named_icon_class` | Removed; use `{% cv_icon value %}` or `render_icon(value)`. `cv_get_filter_icon()` on list/card views is gone: the toggle and panel header both use the `filter` icon |
| Menu icons misaligned in a custom template using `fa-fw` | Use the library-neutral `cv-icon-fw` from the new core asset `crud_views/css/icons.css`; add it to hand-written CSS lists / pipeline bundles not built with `cv_sources` |
| Boolean / sort icons look different | Booleans use `boolean-true` / `-false` (circle check / xmark); table sort icons are FA6 `angles-up` / `angles-down`, ascending now points up |
| Filter toggle showed the wrong icon after reload (up to 0.29.4) | Fixed: it follows the panel state stored in the session |

Raw CSS class strings (`cv_icon_action = "fa-solid fa-envelope"`, no colon) still work unchanged.

## 0.29.4

| Symptom on older versions | Change |
|---|---|
| Date pickers, select widgets, tooltips or conditional field-groups are dead in a formset row added with the add button (up to 0.29.3) | Since 0.29.4 `formset.js` dispatches `cv:formset:row-added` on each new row and core scripts re-initialize on it (#197). On older versions initialize widgets yourself after the row is inserted |

## 0.29.3

| Symptom on older versions | Change |
|---|---|
| Polymorphic create form page (step 2) fails with `NoReverseMatch: Reverse for '<name>-create' with no arguments not found` (up to 0.29.2) | `PolymorphicCreateView` inherited the create view's `["home", "create"]` actions, and `"create"` can't be reversed without the content type. Since 0.29.3 it defaults to `["home"]` (`CRUD_VIEWS_POLYMORPHIC_CREATE_CONTEXT_ACTIONS`) (#193). On older versions set `cv_context_actions = ["home"]` on the view |
| Polymorphic create URL is `<prefix>/create//ct/<id>/` (up to 0.29.2) | Since 0.29.3 it is `<prefix>/create/ct/<id>/`; the double-slash form still resolves. Code that reverses by name is unaffected; update hardcoded URLs in tests |

## 0.29.2

| Symptom on older versions | Change |
|---|---|
| `ImportError: cannot import name 'PrimaryKeys' from partially initialized module 'crud_views.lib.viewset'` at startup (up to 0.29.1) | Importing `crud_views.lib.viewset` or `crud_views.lib.table` before any other crud_views module — typically from a `models.py`, e.g. a `Resource` using `ViewSet.PK` — hit a circular import. Fixed in 0.29.2; on older versions keep that code in `views.py` |

## 0.29.0

| Symptom on older versions | Change |
|---|---|
| POST `ActionView` in `cv_context_actions` answers 405 when clicked (up to 0.28.0) | The toolbar rendered POST actions as GET links; fixed in 0.29.0 (#178). Upgrade. A hand-placed `{% cv_context_button %}` for a POST key also needs `{% cv_context_action_form "key" %}` |
| Backend-only view: button raised `CrudViewError: no template or template_code provided` at request time (up to 0.28.0) | Since 0.29.0 this is startup check `viewset.E110` (#179). Give the view `cv_action_label_template_code` and `cv_action_short_label_template_code` |

## 0.28.0

| Symptom | Change |
|---|---|
| Custom `list_action.html` / `card_action.html` placeholder for `not cv_access` vanished | In the default hide mode the tags pass an empty context; set the target view's `cv_inaccessible_actions = "disable"` and use the `cv_disabled` branch |
| Child card actions (`CardAction(child_name=...)`) always rendered and the target answered 403 | Since 0.28.0 they check the child view's permission, like `ChildContextButton` |
| Overridden `columns/actions.html`, `tags/context_actions.html` or `tags/card.html` show no `⋯` menu | Adopt the package's `{% if group is None %} … {% else %} … {% endif %}` structure |

## 0.27.x

| Symptom | Change |
|---|---|
| Context button silently missing (0.24.2–0.27.0) | An unresolvable target (`child_key="lsit"`) was skipped at render time; since 0.27.1 `viewset.E255` reports it at startup. Customizing a default (`home` with its own label) on a ViewSet without `list` now fails E255: drop it there |
| `viewset.W280` flags `cv_parent_key` (0.27.0) | It was never read and is removed; the parent link's target is `ParentContextButton(key="parent", key_target=...)` |
| Hooks behave differently after upgrading from 0.26 | Since 0.27.0 the write phase runs in `transaction.atomic()`: an exception in `cv_form_valid_hook` / `action()` / their hooks now rolls back the write; a caught `IntegrityError` inside `cv_form_valid` needs a nested `atomic()` on PostgreSQL; `atomic(durable=True)` in the write phase raises `RuntimeError` (set `cv_atomic = False`). Move mail/Celery side effects to `cv_on_commit(context)` |

## 0.26.0

| Symptom | Change |
|---|---|
| `CRUD_VIEWS_CANCEL_ORIGIN_PARAM` silently ignored | Renamed to `CRUD_VIEWS_ORIGIN_PARAM` (shared by `cv_cancel_keys` and `cv_success_keys`) |
| `cv_cancel_keys_registered()` missing | Replaced by `cv_origin_keys_registered(keys)` |
| `DeleteView` with `cv_success_key = "detail"` → `NoReverseMatch` | Since 0.26.0 startup check `viewset.E254`; send success to a list-type view |

## 0.23.0

| Symptom | Change |
|---|---|
| CSS/test selectors for list or filter actions broke | List actions that POST (`ActionView`s such as `up`/`down`) and the filter toggle `#cv-filter-toggle` are `<button type="button">` now, not `<a href="#">`; navigating actions are plain `<a>` without `role="button"`. Select by class/id/`cv-key`, not by tag |
| `card-rows` detail tooltip never appears | Before 0.23.0 nothing initialised it — upgrade |
| Guardian child routes 403 although the user has the model-level parent perm and `cv_guardian_accept_global_perms = True` | Before 0.23.0 the parent check ignored the flag — upgrade |
| `Table.ca.w10 \| …` adds classes to other columns too | `ColumnAttrs.__or__` modified the shared preset; fixed in 0.23.0 — upgrade, no code change |

## 0.21.0

| Symptom | Change |
|---|---|
| `CustomFormNoObjectView` crashes on GET | It inherited the detail actions, which need an object; 0.21.0 defaults to `CRUD_VIEWS_CREATE_CONTEXT_ACTIONS`. Upgrade — a `cv_context_actions` set only to dodge the crash can go |
| Crispy cancel on a `CustomFormView` with `CrispyModelForm` links to a non-existent object | It used the form's unsaved `instance`; fixed in 0.21.0 to use the view's object — upgrade, no code change |
| `cv_cancel_keys` origin lost after a validation error | Package templates switched to `action="{{ request.get_full_path }}"` in 0.21.0; overridden templates must do the same |

## 0.20.0

| Symptom | Change |
|---|---|
| Action-column CSS/test selectors broke | The `th`/`td` class changed from `d-flex justify-content-end` to `cv-col-action` (flex broke the row separator); the shipped `table.css` right-aligns with `text-align` |
| `crud_views_settings.dict` missing | Renamed to `.as_dict` (the old name shadowed the `dict` builtin and broke annotations under PEP 649 on Python 3.14) |
| `ImportError` on `import crud_views` | Since 0.20.0 a missing `django-filter` or `django-crispy-forms` fails immediately instead of later — both are required |

## 0.18.0

`AssetBundle.js` / `.css` hold `Asset` instances, not strings. Code doing
`bundle.js[0].startswith(...)` must use `bundle.js[0].path`.

## 0.17.0 — detail views restructured

| Removed / renamed | Replacement |
|---|---|
| `DetailCustomView` / `DetailCustomViewPermissionRequired` | `DetailView` / `DetailViewPermissionRequired` |
| `GuardianDetailCustomViewPermissionRequired` | `GuardianDetailViewPermissionRequired` |
| `DetailView` + `cv_property_display` | `ObjectDetailView` (add `crud_views_object_detail` to `INSTALLED_APPS`) |
| external `django-object-detail` package / `django_object_detail` app (`ImportError: No module named 'django_object_detail'`) | vendored in-tree; import from `crud_views_object_detail.lib` |
| `OBJECT_DETAIL_*` settings | `CRUD_VIEWS_OBJECT_DETAIL_*` — the old names are no longer read and fail silently |

## Feature availability

Feature sections in the other reference files carry `Available since X.Y.Z` markers. Before using a
feature in a project, compare the marker with the installed version (`pip show django-crud-views`).
