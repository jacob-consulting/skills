# Settings

Every `CRUD_VIEWS_*` setting of django-crud-views 1.0.0rc1 with its default and allowed values, when it is read,
and the system check that guards it. Also lists the removed settings and what replaced them.

- [How settings are read](#how-settings-are-read)
- [All settings at a glance](#all-settings-at-a-glance)
- [Manage diagnostics](#manage-diagnostics)
- [Label modes](#label-modes)
- [Buttons, icons and headings](#buttons-icons-and-headings)
- [Delete preview](#delete-preview)
- [Ancestor authorization](#ancestor-authorization)
- [Origin parameter (Cancel / success targets)](#origin-parameter-cancel--success-targets)
- [Object detail (`crud_views_object_detail`)](#object-detail-crud_views_object_detail)
- [Experimental navigation](#experimental-navigation)
- [Removed and ignored settings](#removed-and-ignored-settings)

## How settings are read

Each setting is a flat, module-level Django setting (`getattr(settings, "CRUD_VIEWS_<NAME>", default)`). There is
no `CRUD_VIEWS = {...}` dict. Only `CRUD_VIEWS_EXTENDS` is required.

Most values are **captured once at startup** into the `crud_views_settings` singleton
(`from crud_views.lib.settings import crud_views_settings`). `override_settings(...)` in a test does **not** change
them; set the attribute on `crud_views_settings` instead (pytest: `monkeypatch.setattr(crud_views_settings,
"list_actions_label_mode", {...})`) or configure the value in the test settings. Exceptions:

| Read at call time (`override_settings` works) | Notes |
|---|---|
| `CRUD_VIEWS_STRICT` | read by every strict-mode decision |
| `CRUD_VIEWS_LABEL_MODE_DEFAULTS` | the label-mode floor; validated by `crud_views.E108` |
| `CRUD_VIEWS_BUTTON_CLASSES`, `CRUD_VIEWS_ICONS`, `CRUD_VIEWS_ICON_LIBRARIES` | cached, but the cache is reset on Django's `setting_changed` signal |
| `CRUD_VIEWS_CONTEXT_BUTTON_TEMPLATE` | property, read per call |
| `CRUD_VIEWS_NAVS`, `CRUD_VIEWS_NAVIGATION_DIAGNOSTICS` | experimental, read at call time |

The ancestor settings are validated strictly by Pydantic when the singleton is built: an invalid value fails at
startup with a `ValidationError` (no system check ID).

## All settings at a glance

```python
# --- Required -------------------------------------------------------------------------------------------
CRUD_VIEWS_EXTENDS = "base.html"            # base template; unset / not found -> crud_views.E100.
                                            # Chain without block cv_content -> crud_views.W111

# --- Strict mode ----------------------------------------------------------------------------------------
CRUD_VIEWS_STRICT = DEBUG                   # misconfigurations that are otherwise logged and skipped raise:
                                            # unregistered key in a button tag, icon-only button without an icon,
                                            # invalid label mode, unused form-helper wrapper attributes. pytest-django
                                            # runs with DEBUG=False -> set CRUD_VIEWS_STRICT = True in test settings

# --- Manage diagnostics (see below and manage.md) -------------------------------------------------------
CRUD_VIEWS_MANAGE_VIEWS_ENABLED = "yes"     # "yes" | "no" | "debug_only"  (crud_views.E101). Was "debug_only" before 1.0
CRUD_VIEWS_MANAGE_GROUP = "CRUD_VIEWS_MANAGE"   # membership is REQUIRED for every manage request
CRUD_VIEWS_MANAGE_SHOW_USERS = False        # show direct-user rows + active superuser names in the Permissions matrix
CRUD_VIEWS_MANAGE_ACCESS_TRACE = False      # (since 1.0.0rc1) enable the "Access check" card (trace any user/path)
CRUD_VIEWS_MANAGE_VIEW_CLASS = None         # dotted path to a ManageView subclass (base for auto-registered manage views)
CRUD_VIEWS_GUARDIAN_MANAGE_VIEW_CLASS = None  # dotted path to a GuardianManageView subclass

# --- Actions ---------------------------------------------------------------------------------------------
CRUD_VIEWS_LIST_ACTIONS = ["detail", "update", "delete"]          # default per-row actions
CRUD_VIEWS_LIST_CONTEXT_ACTIONS = ["parent", "list", "filter", "create"]
CRUD_VIEWS_DETAIL_CONTEXT_ACTIONS = ["home", "detail", "update", "delete"]
CRUD_VIEWS_CREATE_CONTEXT_ACTIONS = ["home", "create"]
CRUD_VIEWS_UPDATE_CONTEXT_ACTIONS = ["home", "detail", "update", "delete"]
CRUD_VIEWS_DELETE_CONTEXT_ACTIONS = ["home", "detail", "update", "delete"]
CRUD_VIEWS_MANAGE_CONTEXT_ACTIONS = ["home"]
CRUD_VIEWS_CREATE_SELECT_CONTEXT_ACTIONS = ["home", "create_select"]
CRUD_VIEWS_POLYMORPHIC_CREATE_CONTEXT_ACTIONS = ["home"]   # since 0.29.3; never "create" (needs the content type)
CRUD_VIEWS_CONTEXT_BUTTON_TEMPLATE = "crud_views/tags/context_action.html"  # default template of context buttons
                                            # without their own template / template_code

CRUD_VIEWS_INACCESSIBLE_ACTIONS = "hide"    # "hide" | "disable" | {"permission": mode, "state": mode} with both keys
                                            # (mapping since 1.0.0rc2; crud_views.E104) — see actions-and-buttons.md
CRUD_VIEWS_LIST_ACTIONS_INLINE = None       # keys kept as buttons, rest folds into a "⋯" menu;
CRUD_VIEWS_CONTEXT_ACTIONS_INLINE = None    # None = no menu, [] = everything in the menu
CRUD_VIEWS_CARD_ACTIONS_INLINE = None       # (crud_views.E105)

# --- Label modes (since 1.0.0rc1; see below) ------------------------------------------------------------
CRUD_VIEWS_LABEL_MODE_DEFAULTS = {}         # floor per location; effective package floor:
                                            # {"context": "icon", "list": "icon", "card": "both",
                                            #  "form": "label", "bulk": "both"}  (crud_views.E108)
CRUD_VIEWS_CONTEXT_ACTIONS_LABEL_MODE = {}  # action key -> "label" | "icon" | "both"  (crud_views.E106)
CRUD_VIEWS_LIST_ACTIONS_LABEL_MODE = {}     # action key -> mode                         (crud_views.E106)
CRUD_VIEWS_FORM_ACTIONS_LABEL_MODE = {}     # form kind -> mode; kinds: submit, cancel, delete,
                                            # filter-submit, filter-reset                (crud_views.E106)

# --- Buttons, icons, headings ---------------------------------------------------------------------------
CRUD_VIEWS_BUTTON_CLASSES = {}              # (since 1.0.0rc1) "location:slot[:mode]" -> CSS classes | None — buttons.md
CRUD_VIEWS_ICONS = {}                       # (since 0.30.0) semantic name -> icon value — icons.md
CRUD_VIEWS_ICON_LIBRARIES = {}              # (since 0.30.0) prefix -> library config; built-ins far, fas, bi — icons.md
CRUD_VIEWS_HEADER_LEVEL = None              # (since 1.0.0rc1) 1..5 or None (crud_views.E107)

# --- Delete preview (since 1.0.0rc1) ---------------------------------------------------------------------
CRUD_VIEWS_DELETE_PREVIEW_LIMIT = 50        # positive int or None (= unlimited)  (crud_views.E109)

# --- Ancestor authorization of nested ViewSets (since 1.0.0rc1) ------------------------------------------
CRUD_VIEWS_ANCESTOR_PERMISSION_CASCADE = True
CRUD_VIEWS_ANCESTOR_READ_PERMISSIONS = {"nearest": "view", "higher": "view"}
CRUD_VIEWS_ANCESTOR_WRITE_PERMISSIONS = {"nearest": "change", "higher": "view"}

# --- Navigation, session, filter -------------------------------------------------------------------------
CRUD_VIEWS_BREADCRUMB_PREFIX = []           # [{"title": "Home", "url_name": "home"}, ...]; optional args/kwargs (crud_views.E102)
CRUD_VIEWS_ORIGIN_PARAM = "cv_from"         # ^[a-z][a-z0-9_]*$ (crud_views.E103); renamed from CRUD_VIEWS_CANCEL_ORIGIN_PARAM in 0.26.0
CRUD_VIEWS_SESSION_DATA_KEY = "viewset"     # session key for package data (filter state etc.)
CRUD_VIEWS_FILTER_PERSISTENCE = True        # store filter state in the session
CRUD_VIEWS_FILTER_PINNED = False            # True = filter always open, toggle hidden; per view cv_filter_pinned

# --- Assets / CSP — see assets.md ------------------------------------------------------------------------
CRUD_VIEWS_CSP_NONCE_ATTR = "csp_nonce"     # request attribute holding the CSP nonce (custom setups)
CRUD_VIEWS_ASSETS_BUNDLED = False           # True: {% cv_js %} / {% cv_css %} emit only external (CDN) entries
```

Base-template tags (not settings): `{% cv_config %}` / `{% cv_css %}` / `{% cv_js %}` belong in the base template;
`{% cv_const_js %}` is a backwards-compatible alias of `{% cv_config %}`. For django-tables2 2.x and 3.x set
`DJANGO_TABLES2_TEMPLATE = "crud_views/table/bootstrap5.html"`.

## Manage diagnostics

Changed in 1.0.0rc1 (#361). Core and Guardian manage pages are developer diagnostics. **Every** manage request
(the action and the direct URL) needs an active, authenticated member of `CRUD_VIEWS_MANAGE_GROUP`; staff and
superusers must join too, and `DEBUG=True` alone never grants access.

| `CRUD_VIEWS_MANAGE_VIEWS_ENABLED` | Access rule |
|---|---|
| `"yes"` (default since 1.0.0rc1) | active, authenticated group member, any `DEBUG` |
| `"debug_only"` | group member **and** `DEBUG=True` |
| `"no"` | hard off for everyone, members and superusers included |

- Manage URLs stay registered in every mode (also `"no"`); denied manage actions are **hidden**, even where
  `CRUD_VIEWS_INACCESSIBLE_ACTIONS = "disable"`.
- The manage page shows a mapping declared for `inaccessible_actions` (since 1.0.0rc2) as its dict, for example
  `{'permission': 'hide', 'state': 'disable'}`, with one source label for the whole value.
- Membership grants diagnostics only: no model/object permission and no bypass of nested ancestor checks (a nested
  manage page is a Read endpoint).
- Create the group explicitly after migrating: `python manage.py migrate && python manage.py cv_manage_group`. The
  command is repeat-safe, honours a custom `CRUD_VIEWS_MANAGE_GROUP`, works with `DEBUG=False` and in mode `"no"`, and
  creates no users or memberships; assign members through the admin.
- `CRUD_VIEWS_MANAGE_ACCESS_TRACE = True` turns on the Access check card: any admitted manage viewer can trace any
  user on any CRUD path and learn whether objects exist. Off by default; disabled trace GET parameters are ignored.
  The shell command `cv_access` is always available. Details: [manage.md](manage.md).
- `manage_view_class="dotted.path"` on a ViewSet overrides both class settings for that ViewSet.

## Label modes

A button shows its label as text (`"label"`), as an icon with a visually hidden label and a tooltip (`"icon"`), or
both (`"both"`). Resolution per location is described in [actions-and-buttons.md](actions-and-buttons.md) and
[buttons.md](buttons.md); the settings layers are:

| Setting | Keys | Merge | Read |
|---|---|---|---|
| `CRUD_VIEWS_LABEL_MODE_DEFAULTS` | location: `"context"`, `"list"`, `"card"`, `"form"`, `"bulk"` | merged **per location** over theme registrations (`register_label_mode_defaults`) over package defaults | call time |
| `CRUD_VIEWS_CONTEXT_ACTIONS_LABEL_MODE` | context toolbar action key | used **whole** when neither view (`cv_context_actions_label_mode`) nor ViewSet (`context_actions_label_mode`) sets a map | startup |
| `CRUD_VIEWS_LIST_ACTIONS_LABEL_MODE` | list row action key | whole, below `cv_list_actions_label_mode` / ViewSet `list_actions_label_mode` | startup |
| `CRUD_VIEWS_FORM_ACTIONS_LABEL_MODE` | form kind `submit`, `cancel`, `delete`, `filter-submit`, `filter-reset` | whole, below `cv_form_actions_label_mode` / ViewSet `form_actions_label_mode`; also used by forms without a crud_views owner | startup |

A key no map names falls to the floor (for the toolbar first the target view's singular
`cv_context_action_label_mode`). Card views use `cv_card_actions_label_mode` (now `None` by default = the `"card"`
floor) and `CardAction(label_mode=...)`.

```python
CRUD_VIEWS_LABEL_MODE_DEFAULTS = {"card": "label"}     # 0.29 label-only card buttons back, project-wide
CRUD_VIEWS_LABEL_MODE_DEFAULTS = {"context": "both"}   # icon + text on every undecided toolbar button
CRUD_VIEWS_FORM_ACTIONS_LABEL_MODE = {"submit": "both", "cancel": "icon"}
```

Validation: `crud_views.E108` (floor not a dict, unknown location, mode not exactly `"label"`/`"icon"`/`"both"`),
`crud_views.E106` (maps; an unknown form kind is an error too). At render an unknown floor key is ignored; an
invalid value raises `ValueError` in strict mode, otherwise logs one warning and falls back to theme, then package.
Python helpers: `crud_views.lib.view.label_mode.default_label_mode(location)` (unknown location: `ValueError`),
`LABEL_MODE_DEFAULTS` (read-only `MappingProxyType`, don't assign), `register_label_mode_defaults(defaults)` (themes,
see [theming.md](theming.md)).

## Buttons, icons and headings

- **`CRUD_VIEWS_BUTTON_CLASSES`** (since 1.0.0rc1): `"location:slot"` (optionally `"location:slot:mode"`, e.g.
  `"form:submit:icon"`) to a CSS class string. Precedence per key: package defaults → installed-app defaults →
  theme `register_button_classes()` → this setting. `None` or `""` removes that key's classes (no fallback to the
  default). Special keys: `form:cancel-tag` (`"button"` | `"a"` | `None`, E365), `<location>:container-tag`,
  `<location>:container-label`, `*:container-single` (E364), `*:icon-host` (format string with only `{name_class}`,
  E363). Checks: E361 (value not str/None), W362 (unknown key or mode), E360 (removed setting still defined). It
  replaces `CRUD_VIEWS_FILTER_RESET_BUTTON_CSS_CLASS` (`"form:filter-reset"`). Full key table: [buttons.md](buttons.md).
  To restore the pre-1.0 filled card buttons (1.0 uses outline buttons):

  ```python
  CRUD_VIEWS_BUTTON_CLASSES = {
      "card:primary": "btn btn-primary btn-sm",
      "card:secondary": "btn btn-secondary btn-sm",
      "card:danger": "btn btn-secondary btn-sm",
      "card:menu-toggle": "btn btn-secondary btn-sm",
  }
  ```

- **`CRUD_VIEWS_ICONS`** / **`CRUD_VIEWS_ICON_LIBRARIES`** (since 0.30.0): merged per key over the defaults
  (Font Awesome 6 free); `actions-menu` and `filter` replace the removed icon settings. See [icons.md](icons.md).
- **`CRUD_VIEWS_HEADER_LEVEL`** (since 1.0.0rc1): the level of your `{% cv_header %}`, `1`–`5`. Package headings (card
  titles, workflow sections, object-detail groups and accordion) render one level below it and keep their look
  (`<h2 class="h5 card-title">`); the modal title renders at it. `None` leaves stock levels (`h5`; accordion `h2`).
  Anything else (including `True`, strings, `6`) fails `crud_views.E107`. Use `{% cv_heading %}` in your own
  templates to follow it ([templates-and-navigation.md](templates-and-navigation.md)).

## Delete preview

`CRUD_VIEWS_DELETE_PREVIEW_LIMIT` (since 1.0.0rc1, default `50`): maximum displayed protected/cascade occurrences
after visibility filtering, protected first, then depth-first (repeats and the root count). Explicit `None` =
unlimited. Only raw positive `int` or `None`: booleans, strings, floats, 0, negatives and containers fail
`crud_views.E109` (always, even when a view override is valid). Per view: `cv_delete_preview_limit` (unset inherits
the setting; explicit `None` is unlimited and never means inherit; invalid → `viewset.E265`, and an invalid effective
value raises `ImproperlyConfigured` before GET/POST, also with previews off). Captured at startup. The cap does not
bound inspection cost or memory. See [form-views.md](form-views.md).

## Ancestor authorization

Since 1.0.0rc1 every nested request checks the protected ancestors in its URL before the endpoint runs
([actions-and-buttons.md](actions-and-buttons.md)). Defaults for all ViewSets:

| Setting | Default | Meaning |
|---|---|---|
| `CRUD_VIEWS_ANCESTOR_PERMISSION_CASCADE` | `True` | `True`: check every protected ancestor; `False`: only the nearest protected one (all are still looked up) |
| `CRUD_VIEWS_ANCESTOR_READ_PERMISSIONS` | `{"nearest": "view", "higher": "view"}` | Read endpoints: list, card, detail, `RedirectChildView`, manage |
| `CRUD_VIEWS_ANCESTOR_WRITE_PERMISSIONS` | `{"nearest": "change", "higher": "view"}` | Write endpoints: create, update, delete (also their GET form), ordered up/down, polymorphic create/update/delete/type selection |

Values are permission-map keys looked up on each ancestor. A pair must have exactly `nearest` and `higher`, non-empty
strings without surrounding whitespace; cascade must be a real `bool`. Invalid → Pydantic `ValidationError` at
startup, no partial merge. A ViewSet's `ancestor_policy=AncestorPolicy(cascade=..., read=..., write=..., actions=...)`
replaces these for requests to that ViewSet. Custom nested endpoints (`ActionView`, custom forms, workflow) need
an exact `actions` entry (`viewset.E268`).

```python
CRUD_VIEWS_ANCESTOR_WRITE_PERMISSIONS = {"nearest": "change", "higher": "change"}   # change on every ancestor for writes
```

## Origin parameter (Cancel / success targets)

`CRUD_VIEWS_ORIGIN_PARAM` (default `"cv_from"`, must match `^[a-z][a-z0-9_]*$`, `crud_views.E103`) names the query
parameter carrying the origin view key for `cv_cancel_keys` / `cv_success_keys`. Derived reserved names:
`<origin>_cancel` (signed captured query state of the origin list) and `<origin>_restore` (restoration marker of a
returned list), so the defaults are `cv_from`, `cv_from_cancel`, `cv_from_restore`. There are no separate settings
for them. These fields are stripped before list filtering, ordering, pagination and session storage.

Since 1.0.0rc1 standard form views default to `cv_cancel_keys="auto"` and Cancel restores the list's filters,
sort and page. Signed tokens use `SECRET_KEY`; after rotation old links fall back unless the old key stays in
`SECRET_KEY_FALLBACKS`. Limits: token 16,384 ASCII bytes, decoded JSON 12,288 bytes, query 8,192 bytes, 128 pairs;
oversized input uses the fallback. With `CRUD_VIEWS_FILTER_PERSISTENCE` on, following Cancel to a list stores the
restored query. See [form-views.md](form-views.md).

## Object detail (`crud_views_object_detail`)

```python
CRUD_VIEWS_OBJECT_DETAIL_TEMPLATE_PACK_LAYOUT = "split-card"  # "accordion", "tabs-vertical", "card-rows",
                                                              # "striped-rows", "table-inline", "list-group-3col"
CRUD_VIEWS_OBJECT_DETAIL_TEMPLATE_PACK_TYPES = "default"
CRUD_VIEWS_OBJECT_DETAIL_PROPERTY_TEXT_NEWLINE = "linebreaksbr"   # or "linebreaks"
CRUD_VIEWS_OBJECT_DETAIL_SHOW_HELP_TEXT = False                   # (since 1.0.0rc1) automatic terminal model help text
```

`CRUD_VIEWS_OBJECT_DETAIL_SHOW_HELP_TEXT` defaults to `False` since 1.0.0rc1 (help was shown before). Per view:
`cv_object_detail_show_help_text = True | False | None` (`None` inherits); per property `detail=True` forces help,
`detail=False`/`""` suppresses it. These settings are cached on first access (`cached_property`). Object detail has
no icon settings since 0.30.0; for the old Bootstrap Icons look:

```python
from crud_views.lib.icons import BOOTSTRAP_ICONS

CRUD_VIEWS_ICONS = {k: BOOTSTRAP_ICONS[k] for k in ("boolean-true", "boolean-false", "property-detail", "text-icon")}
```

## Experimental navigation

Only with `"crud_views_experimental"` in `INSTALLED_APPS` (experimental API, may change in minor releases; read at
call time, not part of `crud_views_settings`):

- `CRUD_VIEWS_NAVS` (default `{}`): navigation name → `Navigation` declaration or dotted path. A project entry
  replaces the whole name registered by apps/themes (`register_navigation()`); nothing is merged. Invalid →
  configuration error.
- `CRUD_VIEWS_NAVIGATION_DIAGNOSTICS`: `"off"` | `"log"` | `"comment"` | `"both"`; absent/`None` = `"log"` with
  `DEBUG=True`, else `"off"`. Counts queries per build/render/export without logging SQL.

## Removed and ignored settings

| Setting | Status | Replacement |
|---|---|---|
| `CRUD_VIEWS_FILTER_RESET_BUTTON_CSS_CLASS` | removed in 1.0.0rc1, `crud_views.E360` while defined | `CRUD_VIEWS_BUTTON_CLASSES = {"form:filter-reset": "btn btn-secondary"}` |
| `CRUD_VIEWS_FILTER_ICON`, `CRUD_VIEWS_ACTIONS_MENU_ICON` | removed in 0.30.0, `crud_views.E350` | `CRUD_VIEWS_ICONS = {"filter": ..., "actions-menu": ...}` |
| `CRUD_VIEWS_OBJECT_DETAIL_ICONS_LIBRARY` / `_CLASS` / `_TYPE` / `_PREFIX`, `CRUD_VIEWS_OBJECT_DETAIL_NAMED_ICONS` | removed in 0.30.0, `crud_views.E350` | `CRUD_VIEWS_ICONS` (`boolean-true`, `boolean-false`, `property-detail`, `text-icon`) |
| `CRUD_VIEWS_CANCEL_ORIGIN_PARAM` | renamed in 0.26.0, no longer read | `CRUD_VIEWS_ORIGIN_PARAM` |
| `OBJECT_DETAIL_*` | renamed in 0.17.0, no longer read | `CRUD_VIEWS_OBJECT_DETAIL_*` |
| `CRUD_VIEWS_THEME` | never a setting; ignored, `crud_views.W110` | theme by overriding templates / registering classes, see [theming.md](theming.md) |

`GuardianViewSet(cv_guardian_accept_global_perms=...)`, `cv_guardian_parent_permission` and
`cv_guardian_parent_create_permission` are ViewSet keys, not settings, but were also removed in 1.0.0rc1
(see [migration.md](migration.md)).

```python
from crud_views.lib.settings import crud_views_settings
crud_views_settings.as_dict            # extends + core JS/CSS paths
crud_views_settings.manage_views_enabled
```
