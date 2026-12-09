# Theming and JavaScript

How to use a published theme (Tabler, CoreUI), how to change the stock bootstrap5 look and browser behaviour with
registered hooks instead of template copies, and how a downstream theme app (like `crud_views_tabler` / `crud_views_coreui`) is built: the compatibility surface,
startup registrations, CSS tokens, theme-facing class keys, form/alert/table/heading template hooks, the
`cv.adapters` JavaScript contract, events and initializers, and the 1.0 theme upgrade. The base-template contract,
template list and template tags are in [templates-and-navigation.md](templates-and-navigation.md); icons in
[icons.md](icons.md); the full button class table and leaf contracts in [buttons.md](buttons.md).

## Contents

- [Using a published theme (Tabler, CoreUI)](#using-a-published-theme-tabler-coreui) (install, settings, icons, branding, menus)
- [Which mechanism](#which-mechanism)
- [Compatibility surface](#compatibility-surface)
- [Theme app basics](#theme-app-basics)
- [Startup registrations](#startup-registrations) (data prefix, JS namespace, tooltip placements, label floors)
- [CSS tokens](#css-tokens)
- [Theme-facing class keys](#theme-facing-class-keys)
- [Headings](#headings)
- [Form pages](#form-pages) (form frame, page-owned forms, form-button templates, action groups)
- [Alerts](#alerts)
- [Other template contracts](#other-template-contracts) (dropdown DOM, disabled/authorized data, tables, navbar, manage)
- [JavaScript](#javascript) (scripts, `cv.adapters`, factory, modal, tooltip, alert, events, initializers)
- [Patterns from the shipped themes](#patterns-from-the-shipped-themes) (structure, class table, overrides, tokens, checks, tests)
- [Upgrading a downstream theme to 1.0](#upgrading-a-downstream-theme-to-10)

## Using a published theme (Tabler, CoreUI)

Two themes are on PyPI, each needing django-crud-views **1.0.0rc1 or later** (an older pin fails to resolve). Each is
two apps: a plain-Django UI kit (`django_tabler` / `django_coreui`: page shell, crispy template pack, inline-SVG
icons, sign-in page) and the bridge to crud_views (`crud_views_tabler` / `crud_views_coreui`).

```bash
pip install django-crud-views-tabler     # or django-crud-views-coreui (both 0.1.0); their
                                         # pin django-crud-views>=1.0.0rc1 pulls the rc without --pre
```

```python
INSTALLED_APPS = [
    # django.contrib.*, ...
    "crispy_forms",
    "django_tables2",
    "django_filters",
    "django_tabler",                    # or "django_coreui"   (UI kit + crispy pack)
    "crud_views_tabler",                # or "crud_views_coreui": MUST come before crud_views
    "crud_views.apps.CrudViewsConfig",
    # crud_views_object_detail, crud_views_workflow, ... anywhere after
    "myapp",
]
CRUD_VIEWS_EXTENDS = "crud_views_tabler/page.html"           # or "crud_views_coreui/page.html"
CRISPY_TEMPLATE_PACK = "crispy_tabler"                         # or "crispy_coreui"
CRISPY_ALLOWED_TEMPLATE_PACKS = ("crispy_tabler",)             # or ("crispy_coreui",)
DJANGO_TABLES2_TEMPLATE = "crud_views/table/bootstrap5.html"   # the theme's override of this name
COREUI = {"edition": "free"}                                   # CoreUI only; "free" is the only edition (django_coreui.E001)
```

- Don't add `crispy_bootstrap5` or `django_bootstrap5` to `INSTALLED_APPS`: the theme's pack replaces them (the
  `crispy-bootstrap5` distribution stays installed as a dependency).
- The theme registers everything in its `ready()`: icon library and an icon for every semantic name, the button
  class table, label-mode floor `{"form": "both"}` (form buttons show icon + label), JS namespace (`tabler` /
  `coreui`), data prefix (CoreUI only: `coreui`), toolbar tooltips below, and its stylesheet via `register_assets`.
  A project needs **no** button, icon or JS settings; override single entries with `CRUD_VIEWS_BUTTON_CLASSES` /
  `CRUD_VIEWS_ICONS` / `CRUD_VIEWS_LABEL_MODE_DEFAULTS`, which beat the theme.
- **Icons** are `tabler:<name>` (Tabler outline, e.g. `icon_header="tabler:building-store"`) or `coreui:cil-<name>`
  (CoreUI Icons Free). Only icons in the kit's `ICONS` dict render; add more at startup in an `AppConfig.ready()`:
  `django_tabler.icons.ICONS["rocket"] = ["<path d>", ...]` (the `d` strings of the SVG paths) or
  `django_coreui.icons.ICONS["cil-rocket"] = "<path .../>"` (inner SVG, 512×512 viewBox). Font Awesome classes on
  views are not translated: use semantic names or the theme prefix. Templates outside crud_views use the kit's
  `{% load tabler %}{% icon "users" %}` / `{% load coreui %}{% icon "cil-people" %}`, with aliases in
  `TABLER_ICON_ALIASES` / `COREUI_ICON_ALIASES`.
- **Checks:** `crud_views_tabler.W001` / `crud_views_coreui.W001` (a theme-prefixed icon with no SVG),
  `crud_views_coreui.E002` (theme listed after `crud_views`; Tabler has no such check, the symptom is the stock look).
  Run `manage.py check --fail-level WARNING`.
- **Add to every CRUD page** by pointing `CRUD_VIEWS_EXTENDS` at your own template that extends the theme page:
  `{% extends "crud_views_tabler/page.html" %}{% block actions %}{{ block.super }}…{% endblock %}`. Blocks come from
  the kit's `layouts/app.html` (`page_header_before`, `page_header_top`, `breadcrumb`, `page_heading` around
  `page_title`, `subtitle`, `actions`, `messages`, `content`, plus `extra_head` / `extra_js`; CoreUI also `pretitle`,
  `title`, `body`). Non-CRUD pages extend `django_tabler/layouts/app.html` / `django_coreui/layouts/app.html` directly.
- **Branding:** override the kit's include templates from a project `TEMPLATES[0]["DIRS"]` directory:
  `django_<kit>/includes/site_name.html`, `brand.html`, `head.html` (favicon, your CSS), `nav_menu.html`,
  `user_menu_items.html` (keep the Sign out form), `layout_defaults.html`, `footer.html`. The primary colour is a CSS
  variable in a stylesheet loaded from `head.html`: `:root { --tblr-primary: #a0522d; --tblr-primary-rgb: 160, 82, 45; }`
  (CoreUI: `--cui-primary` / `--cui-primary-rgb`, and restate `.btn-primary` / `.btn-outline-primary`, which CoreUI
  compiles from the hex value).
- **Layout defaults** are JSON in `layout_defaults.html`: Tabler keys `layout`, `navbar-position`, `navbar-style`,
  `navbar-theme`, `sidebar` (e.g. `{"navbar-position": "vertical", "navbar-theme": "dark"}`); CoreUI keys `theme`
  (`light`/`dark`/`auto`) and `sidebar` (`default`/`narrow`/`unfoldable`), where an unknown key or value raises
  `ValueError` at render. Users override them through the layout switch (stored in `localStorage`).
- **Menu:** `nav_menu.html` renders `<li>` items into the shell's list (Tabler includes it twice, with
  `nav_layout="horizontal"` and `"vertical"`; CoreUI once, in the sidebar). With experimental navigation, render the
  theme's own menu template, not the stock `navbar.html` (which brings its own `<nav><ul>`):
  `{% render_navigation main template="crud_views_tabler/navigation/menu_horizontal.html" %}` (or
  `menu_vertical.html`; CoreUI: `crud_views_coreui/navigation/menu_sidebar.html`). Only top-level links and one level
  of group children render. Tree pages still include upstream's `navigation.css` / `tree.js` themselves.
- **Formsets** still need jQuery in your base template (`formset.js` is the only core script using it); the themes
  load none.
- Type-ahead widgets of django-crud-views-extensions are styled from extensions 0.4.0 on.

## Which mechanism

| You want to… | Use | Not |
|---|---|---|
| Different site chrome around CRUD pages | `CRUD_VIEWS_EXTENDS` / `extends=` ([templates-and-navigation.md](templates-and-navigation.md)) | copying crud_views templates |
| Different classes on buttons, cards, alerts, breadcrumb, headings, columns, navbar, manage | `register_button_classes()` (theme) / `CRUD_VIEWS_BUTTON_CLASSES` (project) | template copies |
| Different icons, or icon class on the button itself | `register_icon_library()` / `register_icons()`, `placement: "host"` ([icons.md](icons.md)) | leaf copies |
| Wrap create/update/delete/custom-form/workflow forms in a card | override `crud_views/snippets/form_frame.html` only | copying `view_*.content.html` |
| Heading levels/sizes | `CRUD_VIEWS_HEADER_LEVEL`, `heading:size-N` keys | copying `tags/card.html`, `modal/content.html` |
| Bootstrap fork with another global (`coreui`, `tabler`) or `data-coreui-*` attributes | `register_js_namespace()`, `register_data_prefix()` | adapter scripts, prefix-only template copies |
| Non-Bootstrap modal/tooltip/collapse/alert library | assign `cv.adapters.<name>` from a script after core | patching core scripts |
| Different dropdown DOM, alert markup, button markup | override the specific **leaf** template | overriding logic templates |

## Compatibility surface

What a theme may rely on (1.0 stability policy). Stable = no rename/removal in a minor release; Presentation = values may
change in a minor with a changelog note; Provisional = may change in a minor with changelog + migration guidance,
patches stay compatible; Internal = never depend on it.

| Surface | Tier |
|---|---|
| `register_js_namespace`, `register_tooltip_placements`, `register_data_prefix` (`crud_views.lib`), `register_label_mode_defaults` (`crud_views.lib.view.label_mode`) | Stable |
| Button-class registration/lookups (`register_button_classes`, `get_button_classes`, `get_button_class`), icon registration | Stable |
| Class-key **names** (core + workflow, incl. breadcrumb, navbar, bulk, heading, manage) and semantic icon names | Stable |
| Default class **values** and icon glyphs; CSS token literal fallback values | Presentation |
| The six `--cv-*` CSS token names and their token → `--bs-*` → literal fallback chain | Stable |
| `cv.adapters` entries/methods, `cv.bootstrapAdapters`, initializers (`cv.initConditional`, `cv.initFormsets`, `cv.initObjectDetailTabs`), events, modal shell IDs, documented `data-cv-*` attributes | Stable |
| Legacy `cv-data-*` / `cv-form-*` conditional/formset hooks, formset fragment GET/JSON transport, individual static asset paths | Provisional (the object-detail bundle key is stable) |
| Leaf-template contexts other than explicit stable contracts (button/form leaf, base/layout, navbar, bulk), `cv_form_helper` selected-helper projection | Provisional |
| Exact diagnostic/warning wording; `_REGISTRY`, `_get_default_button_classes`; the 8 undocumented attributes `data-cv-access-results`, `data-cv-access-row`, `data-cv-access-trace`, `data-cv-guardian-policy`, `data-cv-trace-outcome`, `data-cv-trace-result`, `data-cv-trace-summary`, `data-cv-url` | Internal |
| `crud_views_experimental` navigation templates, class slots, assets, `cv.experimentalNavigation.init`, markers | Experimental |

Core reserves the `data-cv-*` attribute prefix; third-party apps use an app-named sub-prefix (`data-cv-typeahead-*`).
Theme tests should read `get_button_classes()` (public), never `_REGISTRY`.

## Theme app basics

There is **no theme setting**: theming is Django template override by name. `CRUD_VIEWS_THEME` is ignored with
`crud_views.W110`. A theme app is an ordinary app with an `AppConfig`, a `templates/crud_views/` dir holding only the
templates it changes (everything else falls through to bootstrap5), and optional static assets registered through
the asset registry ([assets.md](assets.md)).

```python
INSTALLED_APPS = [
    "myapp_theme.apps.MyAppThemeConfig",   # MUST be before crud_views, or its templates never render
    "crud_views.apps.CrudViewsConfig",
    # ...
]
```

Assumes `APP_DIRS: True` (or the `app_directories` loader); a custom `loaders` list decides order itself.

All registrations belong in `AppConfig.ready()`. Two orders apply and they are opposite:

- **Templates**: the *first* app in `INSTALLED_APPS` with the name wins.
- **Registrations** (`register_*`): `ready()` runs in `INSTALLED_APPS` order and the *last* valid call wins (per key for
  class/icon/label tables; whole value for namespace/prefix/placements).

Layering for class keys, icons and label floors is **package defaults → theme registration → project settings**,
per key. Project `CRUD_VIEWS_BUTTON_CLASSES` / `CRUD_VIEWS_ICONS` always beat the theme. `None` or `""` clears a
class key's contribution. Unknown class keys warn `crud_views.W362` (including workflow keys when workflow is not
installed).

## Startup registrations

All are startup-owned (not request-scoped, not runtime theme switching), validated before changing state, and raise
`ValueError` on invalid input leaving the previous registration intact.

```python
from django.apps import AppConfig


class CoreUIThemeConfig(AppConfig):
    name = "coreui_theme"

    def ready(self):
        from crud_views.lib import register_data_prefix, register_js_namespace, register_tooltip_placements
        from crud_views.lib.view.label_mode import register_label_mode_defaults

        register_data_prefix("coreui")               # data-coreui-toggle, hide.coreui.modal
        register_js_namespace("coreui")              # window.coreui.Modal / Tooltip / Collapse / Alert / Tab
        register_tooltip_placements({"context": "bottom"})
        register_label_mode_defaults({"form": "both"})
```

| Function | Default | Accepts | Notes |
|---|---|---|---|
| `register_data_prefix(prefix)` (since 1.0.0rc1) | `"bs"` | regex `^[a-z][a-z0-9]*(-[a-z0-9]+)*$` | Native data-API attribute prefix |
| `register_js_namespace(name)` (since 1.0.0rc1) | `"bootstrap"` | one JS identifier `^[A-Za-z_$][A-Za-z0-9_$]*$` (no dotted path) | Global the stock adapters look up |
| `register_tooltip_placements(mapping)` (since 1.0.0rc1) | `{}` | locations `context` `list` `card` `card-order` `formset` `object-detail` `form` `""`; placements `top` `bottom` `left` `right` `auto` | Each call **replaces the whole mapping** (no merge); `{}` resets; one bad entry rejects all |
| `register_label_mode_defaults(dict)` (since 1.0.0rc1) | package: context/list `icon`, card `both`, form `label`, bulk `both` | locations `context` `list` `card` `form` `bulk`; modes `label` `icon` `both` | Per-key merge package → theme → project; validates whole dict atomically |

**Namespace and prefix are independent**: Bootstrap = `bootstrap` + `bs`; Tabler = `tabler` + `bs`; CoreUI = `coreui` +
`coreui`. Registering one never infers the other.

**What the data prefix changes**: `{% cv_data_prefix %}` (tag in the `crud_views` library) emits the prefix for four
components: actions-menu toggle, language selector, vertical object-detail tabs, accordion groups (toggle, target,
parent and Popper-config attributes); object-detail `tabs.js` matches `data-<prefix>-toggle="tab|pill|list"` inside
`data-cv-od-tabs` tablists; the stock modal adapter listens to `hide.{prefix}.modal` / `hidden.{prefix}.modal` (read
once per modal element at first use). It does **not** change host-app markup, CSS custom properties, crispy
templates, the namespace, or add a dropdown adapter. A library whose modal event names differ from its data prefix
must assign its own `cv.adapters.modal`.

**Tooltip placements**: the stock tooltip adapter passes `{placement}` for the marker's location only when the trigger
has no `data-{prefix}-placement` attribute (an explicit attribute wins **even when empty**); unmatched locations keep
the one-argument library call.

**Label floors**: explicit button/view modes and selected owner maps (selected whole, not merged) still win over the
floor. `default_label_mode(location)` reads project settings on every call. Invalid project values raise
`ValueError` in strict mode, otherwise log once and fall back to theme, then package; `crud_views.E108` reports
malformed project configuration.

### The `#cv-config` contract

`{% cv_config %}` and its alias `{% cv_const_js %}` always emit three registration attributes on `#cv-config`. A theme
that copies `crud_views/tags/cv_config.html` must keep them (plus request path, query string, CSRF, the hidden config
element and the modal-shell content):

```django
data-data-prefix="{{ data_prefix }}"
data-js-namespace="{{ js_namespace }}"
data-tooltip-placements="{{ tooltip_placements_json|escape }}"
```

Fallbacks for an **old copy**: missing namespace → `bootstrap`, missing placements or malformed/non-object JSON → `{}`,
missing `data-data-prefix` → `bs`. So an old copy silently ignores a registered `coreui` prefix: `data-coreui-toggle`
tabs are not discovered and the modal adapter waits for `*.bs.modal` events, so CoreUI modals close without focus
return. Present-but-empty namespace/prefix values are invalid, not "use default". A selected namespace whose bundle
is missing does **not** fall back to Bootstrap: modal and collapse throw an error naming the missing component.
Render the config and load the library **before** initialization; later availability is picked up only on a later
call, with no retry and no reconfiguration of existing instances.

After adopting these, CoreUI/Tabler themes can delete their `coreui-adapters.js` / `tabler-adapters.js` scripts and
bundle registration, the four prefix-only template copies, the dedicated tabs script and the app-order check.

## CSS tokens

(since 1.0.0rc1, #394) Manage pages and formsets consume six tokens without declaring them upstream (not even on
`:root`); every use keeps its Bootstrap and literal fallback:

| Token | Fallback chain |
|---|---|
| `--cv-secondary-color` | `var(--bs-secondary-color, #6c757d)` |
| `--cv-secondary-text-emphasis` | `var(--bs-secondary-text-emphasis, #495057)` |
| `--cv-body-bg` | `var(--bs-body-bg, #fff)` |
| `--cv-border-color` | `var(--bs-border-color, #dee2e6)` |
| `--cv-border-radius` | `var(--bs-border-radius, .375rem)` |
| `--cv-tertiary-bg` | `var(--bs-tertiary-bg, #f8f9fa)` |

Map all six on **every theme root**, not just `:root`: custom properties resolve before inheritance, so a `:root`-only
mapping freezes the outer colour mode into nested dark sections.

```css
:root, [data-demo-theme] {
    --cv-secondary-color: var(--demo-secondary-color);
    --cv-secondary-text-emphasis: var(--demo-secondary-text-emphasis);
    --cv-body-bg: var(--demo-body-bg);
    --cv-border-color: var(--demo-border-color);
    --cv-border-radius: var(--demo-border-radius);
    --cv-tertiary-bg: var(--demo-tertiary-bg);
}
/* Only if you keep the stock btn-outline-secondary help button: bridge to your own button variable */
[data-cv-manage] [data-cv-manage-help].btn-outline-secondary {
    --demo-btn-color: var(--cv-secondary-text-emphasis, var(--bs-secondary-text-emphasis, #495057));
}
```

Or replace the `manage:help` class via registration. Themes that map `--bs-*` on upstream elements keep working.
Compact formset heading and field rows use Bootstrap `gx-3` (the stylesheet no longer supplies the gutter): copied
compact headings must keep `row cv-formset-compact-headings` **and add `gx-3`**.

## Theme-facing class keys

All are ordinary `register_button_classes()` keys (full table, defaults and grammar in [buttons.md](buttons.md)).
Values are complete class strings; registering replaces the whole value (to keep a Bootstrap utility, include it).

| Keys | Default | Notes |
|---|---|---|
| `breadcrumb:list`, `breadcrumb:item`, `breadcrumb:item-active` (since 1.0.0rc1, #393) | `breadcrumb`, `breadcrumb-item`, `active` | `ol`, each `li`, final `li`; `aria-current="page"` independent of classes |
| `alert:error` `alert:warning` `alert:success` `alert:info` `alert:debug` | `alert alert-danger` … `alert alert-secondary` | alert level colours |
| `alert:dismissible`, `alert:close` (since 1.0.0rc1) | `alert-dismissible fade show`, `btn-close` | restyle dismissal without copying the frame |
| `form:actions`, `form:filter-actions` (since 1.0.0rc1) | `""` | added to the crispy pack's action-group wrapper; base-only (no mode suffix) |
| `form:column-1` … `form:column-12` (since 1.0.0rc1) | `col-md-N` | `Column1`…`Column12`; constructor `css_class` is appended, not replacing |
| `heading:size-1` … `heading:size-6` (since 1.0.0rc1) | `h1` … `h6` | visual size, independent of semantic level |
| `heading:icon-host` / `heading:icon-inline`, plus `heading-page:`, `heading-modal:`, `heading-group:` overrides | `{name_class}` / `me-2` (page/modal inline `""`) | layer-first lookup: project loc → project shared → theme loc → theme shared → builtin loc → builtin shared |
| `pagination:hidden-label` | visually-hidden | hidden previous/next labels (table and card pagination) |
| `*:active`, `*:hidden-label`, `card:flex`, `card:root`/`card:body`/`card:title`, `*:icon-host`, `*:container*`, `form:*`, `bulk:*` | | see [buttons.md](buttons.md) |
| `navbar:wrapper` `navbar:identity` `navbar:nav` `navbar:item` `navbar:link` `navbar:link-active` | | ViewSet Navigation; no label-mode variants |
| 20 `manage:*` keys (`manage:badge-*`, `manage:row-default`, `manage:help`, `manage:trace-*`) | | manage page |
| `workflow:badge-<colour>`, `workflow:history-wrapper`, `workflow:history-table`, `workflow:transition-<variant>` (8 variants, default `btn btn-<variant>`) | | only when `crud_views_workflow` is installed |

Register optional-app keys conditionally inside `ready()` (not at import), or W362 fires when the app is absent:

```python
def ready(self):
    from django.apps import apps
    from crud_views.lib.button_classes import register_button_classes

    register_button_classes({"form:actions": "d-flex flex-wrap gap-2", "breadcrumb:list": "breadcrumb my-0"})
    if apps.is_installed("crud_views_workflow"):
        register_button_classes({"workflow:history-table": "table table-hover",
                                 "workflow:badge-purple": "badge custom-purple"})
```

Column classes resolve at each render (layouts built before registration still follow it). An explicit subclass
`css_class` default or direct instance assignment of `css_class` owns the whole string. Custom crispy column/action
templates must consume `css_class` / `formactions.css_class` themselves to show the value. To add a class to the
library action group from your own helper, keep `super()`:

```python
class SpacedActions:   # place before your library form or ListViewFilterFormHelper base
    def get_form_actions(self):
        group = super().get_form_actions()
        group.css_class = " ".join(v for v in (group.css_class, "theme-actions") if v)
        return group
```

## Headings

`CRUD_VIEWS_HEADER_LEVEL` (`None` or int 1–5, default `None`; invalid → `crud_views.E107`) says which level your base
template's `{% cv_header %}` is. The package's own headings (card titles, workflow "Workflow Action"/"Workflow
History", object-detail group headings, accordion) render one level below it and keep their stock look via the
size class (e.g. `<h2 class="h5 card-title">`); the modal title renders at the configured level. `None` leaves
stock levels (`h5`; object-detail accordion `h2`). Use this instead of copying templates to change levels.

In theme templates use `{% cv_heading ["header"] level=N [size=N] [class=…] [icon_class=…] %}…{% endcv_heading %}`
so your headings follow the same setting (tag details in [templates-and-navigation.md](templates-and-navigation.md)).
`size` selects `heading:size-N` independently of the semantic level; omitted, the size class is added only when the
level moved. Keep application utility classes in `class=`, not in `size`.

Copied page/modal/group title templates must migrate (1.0): resolve the icon once with
`{% cv_heading_icon view.cv_get_header_icon location="page" as title_icon %}`, put `title_icon.host_class` on the
title-bearing element via `icon_class=` (for an interactive title, on the button, not the heading) and render
`title_icon.inline_html` exactly once; replace literal `class="h3 mb-0"` with `size=3 class="mb-0"`; remove nested
heading wrappers. The old page `cv_header_icon` **block** is superseded (override `cv_get_header_icon()` or the
classes); the `cv_header_icon` **tag** still exists for standalone icons; `cv_header` block stays for visible-title
content. Split-card group icons now use `heading-group` slots; move copied `text-default fs-5` styling there.

## Form pages

### The form frame

Create, update, custom-form, delete and full-page workflow action content templates all extend
`crud_views/snippets/form_frame.html` and fill `cv_form_body`:

```django
{% block cv_form_frame %}{% block cv_form_body %}{% endblock %}{% endblock %}
```

Override **only the frame** to decorate forms; `enctype`, `action` (keeps `cv_from`) and media stay upstream's.
Modal requests carry the `X-CV-Modal: true` header; leave the modal bare:

```django
{% block cv_form_frame %}
{% if request.headers.x_cv_modal != "true" %}<div class="card"><div class="card-body">{% endif %}
{% block cv_form_body %}{% endblock %}
{% if request.headers.x_cv_modal != "true" %}</div></div>{% endif %}
{% endblock %}
```

Workflow puts its heading + form (or only the no-transitions message) inside the frame; history stays before and
outside it, its table wrapped by `workflow:history-wrapper`. Workflow's `cv_transition_presentation="buttons"`
template `crud_views_workflow/widgets/transitions.html` (block `actions`) is a public theme surface; see
[workflow.md](workflow.md).

### Page-owned forms (1.0 breaking)

The page owns one outer `<form>` and one CSRF token. Library helpers set `form_tag=False`; with `cv_render_form`
an application helper with `form_tag=True` raises `ImproperlyConfigured` (even outside strict mode). Wrapper settings
(`form_action`, `form_id`, `attrs`, `form_class`, `form_method` other than `"post"`) on a `form_tag=False` helper are
unused: warning, or `ImproperlyConfigured` in strict mode. Move them to the page template.

```django
{% load crud_views %}
<form class="cv-form" id="{{ form_id }}" method="post" action="{{ request.get_full_path }}" enctype="multipart/form-data" novalidate>
    {% csrf_token %}
    {{ form.non_field_errors }}
    {% cv_render_form %}
</form>
```

- A copied `crud_views/tags/form.html` must become exactly
  `{% load crispy_forms_tags %}{% crispy form cv_form_helper %}`. Re-resolving `form.helper` or bare
  `{% crispy form %}` emits duplicate CSRF tokens, silently (no diagnostic).
- A copied `crud_views_workflow/view_workflow.action.html` must extend `crud_views/snippets/form_frame.html`, fill
  `cv_form_body` around both branches (heading via `{% cv_heading level=5 %}`, `<form class="cv-form" method="post"
  novalidate>` + `{% csrf_token %}` + `{% cv_render_form %}`, else the no-steps message), and drop the
  `crispy_forms_tags` load.
- Standalone `{% crispy form form.helper %}` of a library form now emits fields + its token without a wrapper: add
  your own `<form>` but **no second `{% csrf_token %}`**.

### Custom form-button templates

Crispy buttons (`crud_views.lib.crispy.Submit`/`Button`/`Reset`) render through the leaf
`crud_views/tags/button/form.html`. Per class or instance, the first set wins: `template=` argument (empty string =
unset) → subclass `template` attribute → bundled leaf. `%s` is replaced by the crispy pack. These templates receive
only the form leaf contract ([buttons.md](buttons.md)), no crispy `input`, `form` or page variables:

| crispy `input` | Form leaf contract |
|---|---|
| `input.value` | `cv_value` (submitted), `cv_label` (text) |
| `input.name` / `input.id` / `input.input_type` | `cv_name` / `cv_id` / `cv_type` |
| `input.field_classes` | `{% cv_button_class "form" cv_key cv_label_mode %}` + `cv_css_class` + `cv_icon_class` |
| `input.flat_attrs` | `cv_flat_attrs` (already escaped; output as is) |
| cancel URL | `cv_cancel_url`; effective element `cv_tag` (`"a"` or `"button"`) |

```django
{% load crud_views %}
{% if cv_tag == "a" %}<a href="{{ cv_cancel_url }}" id="{{ cv_id }}" class="{% cv_button_class 'form' cv_key cv_label_mode %} rounded-pill{% if cv_css_class %} {{ cv_css_class }}{% endif %}{% if cv_icon_class %} {{ cv_icon_class }}{% endif %}"{% if cv_title %} title="{{ cv_title }}" data-cv-tooltip="form"{% endif %}{{ cv_flat_attrs }}>
{% else %}<button type="{{ cv_type }}" name="{{ cv_name }}" value="{{ cv_value }}" id="{{ cv_id }}"
        class="{% cv_button_class 'form' cv_key cv_label_mode %} rounded-pill{% if cv_css_class %} {{ cv_css_class }}{% endif %}{% if cv_icon_class %} {{ cv_icon_class }}{% endif %}"
        {% if cv_cancel_url is not None %}data-cv-cancel-url="{{ cv_cancel_url }}"{% endif %}
        {% if cv_title %}title="{{ cv_title }}" data-cv-tooltip="form"{% endif %}{{ cv_flat_attrs }}>{% endif %}
    {% if cv_label_mode != "label" and cv_icon and cv_icon_inline is not False %}{% cv_icon cv_icon %}{% endif %}
    <span{% if cv_label_mode == "icon" %} class="{% cv_button_class 'form' 'hidden-label' %}"{% endif %}>{{ cv_label }}</span>
{% if cv_tag == "a" %}</a>{% else %}</button>{% endif %}
```

Save as `myapp_theme/templates/bootstrap5/buttons/pill.html`, select with `class PillSubmit(Submit): template =
"%s/buttons/pill.html"`. Rules: output text keys with `{{ }}`, never `|safe`; keep `data-cv-cancel-url` on button
cancels (`viewset.js` navigates with it); on the `<a>` branch never add `type`/`name`/`value`/`data-cv-cancel-url`.
A pre-`cv_tag` template keeps working (renders a `<button>`). Buttons added with `helper.add_input()` still use the
pack's `baseinput.html`.

## Alerts

Every alert (flash messages, delete protection/related-objects alerts, guardian manage) renders through one frame,
`crud_views/tags/alert.html`, which includes `alert.body_template` (`snippets/alert/text.html` or
`snippets/alert/list.html` for alerts with `items`). Restyle in three independent places: the frame, the bodies, and
the `alert:*` keys. `tags/messages.html` and the delete snippets only call `{% cv_alert %}`: never copy them.

A custom frame must keep: `role="alert"` on the frame; `data-cv-alert-dismiss` on the close control (and **not**
`data-bs-dismiss="alert"` as well, or Bootstrap and core both dismiss); the `{% if alert.dismissible %}` guard; a
`type="button"` control with translated `aria-label`; `{% cv_button_class "alert" alert.level %}`;
`alert.extra_tags`; icon, heading and `{% include alert.body_template %}`.

```django
{% load crud_views i18n %}
<div class="notice {% cv_button_class "alert" alert.level %}{% if alert.dismissible %} notice-dismissible{% endif %}{% if alert.extra_tags %} {{ alert.extra_tags }}{% endif %}" role="alert">
    {% cv_icon alert.icon_name "notice-icon" %}{% if alert.heading %}<strong>{{ alert.heading }}</strong>{% if alert.text %} {% endif %}{% endif %}{% include alert.body_template %}
    {% if alert.dismissible %}<button type="button" class="notice-close" data-cv-alert-dismiss aria-label="{% translate 'Close' %}"><span aria-hidden="true">&times;</span></button>{% endif %}
</div>
```

If only the classes differ, register `alert:dismissible` / `alert:close` instead of copying.

## Other template contracts

**Logic templates vs leaves.** `tags/context_action.html`, `tags/list_action.html`, `tags/card_action.html`,
`tags/actions_menu_item.html` are logic templates: never copy them; override leaves (`tags/button/action.html`,
`tags/button/menu_item.html`, `tags/button/container.html`, `tags/button/bulk.html`), see [buttons.md](buttons.md).

**Bootstrap DOM templates.** Dropdown structure is not class-configurable. Override these only when your framework's
DOM differs (a prefix-only difference uses `register_data_prefix`): `tags/actions_menu.html`,
`tags/actions_menu_toggle.html`, `snippets/language_selector.html`; object-detail
`layouts/accordion/group.html` and `layouts/tabs-vertical/object_detail.html`. Keep calling
`{% cv_button_class %}` for `*:menu-wrapper`, `*:menu-toggle`, `*:hidden-label`.

**Disabled and authorized data.** Overridden `tags/button/action.html` / `menu_item.html` must keep the
`disabled data-cv-disabled` handling for `cv_disabled` / `cv_disabled_reason` (`CRUD_VIEWS_INACCESSIBLE_ACTIONS =
"disable"`), or disabled actions look enabled. Leaves receive only actions the user may see; list/card templates only
permitted rows (never re-query); the bulk leaf only admitted destinations; a copied card template guards its
selection cell with `view.cv_bulk_buttons`. Delete templates: decide the blocked notice from `has_protected_objects`
(not `protected_objects`, which may be filtered empty) and render the confirmation form only inside
`{% if not has_protected_objects %}`; details in [form-views.md](form-views.md).

**Table header and sort (#393).** `crud_views/table/bootstrap5.html` (django-tables2 template) renders
`aria-sort="ascending|descending|none"` on orderable headers and the `table-sort-asc` / `table-sort-desc` icons from
the table's **effective** ordering (URL, `Meta.order_by`, constructor `order_by`, prefixed tables), so the icon shows on
first load. Remove caller-supplied `aria-sort` from header attrs. CoreUI/Tabler can delete their copied `table.thead`
blocks; override `table.thead` only for different header semantics.

**Table pagination (1.0 silent break).** Blocks `pagination`, `pagination.previous`, `pagination.range`,
`pagination.next` keep their names, but the direction blocks now run on **every** paginated page and contain the
availability test. A copied override calling `table.page.previous_page_number` / `next_page_number` without testing
`has_previous` / `has_next` raises `django.core.paginator.EmptyPage` on the first/last page. If you only changed arrows,
delete the override and map `page-previous` / `page-next` icons plus `pagination:hidden-label`. A kept structural
override extends the stock template under its own name:

```django
{% extends "crud_views/table/bootstrap5.html" %}
{% load crud_views i18n %}
{% block pagination.previous %}
{% if table.page.has_previous %}
    <li class="previous page-item"><a href="{% cv_querystring table.prefixed_page_field=table.page.previous_page_number %}" class="page-link" rel="prev">{% cv_icon "page-previous" %}<span class="{% cv_button_class 'pagination' 'hidden-label' %}">{% translate 'previous' %}</span></a></li>
{% else %}
    <li class="previous page-item disabled"><a class="page-link" aria-disabled="true">{% cv_icon "page-previous" %}<span class="{% cv_button_class 'pagination' 'hidden-label' %}">{% translate 'previous' %}</span></a></li>
{% endif %}
{% endblock pagination.previous %}
{# pagination.next mirrors it: hidden 'next' label before {% cv_icon "page-next" %}, rel="next" #}
```

Select it with `DJANGO_TABLES2_TEMPLATE = "myproject/table.html"` (read when a table class is created; a
`Meta.template_name` / `template_name=` takes precedence). Contract: `<nav>` label is translated `pagination`; disabled
end is `<a class="page-link" aria-disabled="true">` without `href`/`tabindex`; current page is
`<span class="page-link">` in `li.active[aria-current="page"]`. Card pagination (`snippets/pagination.html`) has no
blocks and the same accessible markup.

**ViewSet Navigation.** Three overridable templates receive the lazy `cv_navbar`: `crud_views/tags/navbar.html`
(wrapper), `navbar_identity.html`, `navbar_items.html`. Keep each empty guard (no whitespace), escaping, clickable
active links with `aria-current="true"`; class-only changes use the `navbar:*` keys. See
[templates-and-navigation.md](templates-and-navigation.md). Experimental navigation
(`crud_views_experimental/navigation/{navbar,tree,children,node_content}.html`, keys
`experimental-navigation-top:*` / `experimental-navigation-tree:*`) is experimental-tier; its stock tree enhancer
needs `cv.adapters.collapse.toggle` **and** a Bootstrap-compatible `Collapse` on the configured namespace.

**Manage page.** `crud_views/view_manage.html` (Guardian's `view_guardian_manage.html` extends it) exposes blocks
`manage_checks`, `permission_holders`, `manage_access_trace`, `manage_views`, `manage_presentation`,
`manage_checks_clean`, `manage_viewset`, `manage_hierarchy`, `manage_urls`, `ancestor_policy`, `guardian_config`,
fed by prepared `manage_*` context (plain strings: never `|safe`). Override the shared partial
`crud_views/includes/access_trace.html` (inputs `result` > `step` > `trace`) rather than Guardian's page. Keep the
`data-cv-manage`, `data-cv-show-defaults`, `data-cv-defaults-control`, `data-cv-config-row`, `data-cv-default-row`,
`data-cv-section`, `data-cv-default-count`, `data-cv-manage-help` markers and the `manage.css`/`manage.js` assets.

## JavaScript

Classic scripts, no build step, no inline code (strict-CSP safe). Core needs **neither jQuery nor a global
`bootstrap`**: every UI-library call goes through `cv.adapters`, prefilled with Bootstrap 5 defaults.

### Scripts and order

`{% cv_js %}` (and `cv_sources("js")` for django-pipeline) renders, in order:

| Script | Needs at use |
|---|---|
| `adapters.js` | optional `#cv-config` + selected provider |
| `viewset.js` | `cv.adapters.alert` (on alert close click); defines `cvGetConfig()` |
| `formset.js` | jQuery, only on pages with formsets (one `console.error` naming jQuery if missing) |
| `list.filter.js` | `cvGetConfig`, `cv.adapters.collapse` |
| `modal.js` | `cv.adapters.modal` |
| `toggle.js` | nothing (conditional fields) |
| `tooltip.js` | `cv.adapters.tooltip` (does nothing without it) |
| `manage.js`, `bulk.js` | nothing |
| object-detail `tabs.js` | `cv.adapters.tab` (absent entry = no-op) |

Adapters are looked up at **call** time. Wire initialization adapters (tooltip, tab) before initialization, not just
before the first click. jQuery is not managed by the asset registry.

### `cv.adapters`

| Adapter | Method | Called when | Stock (configured namespace) |
|---|---|---|---|
| `modal` | `show(modalEl)` | partial injected | `Modal.getOrCreateInstance(el).show()`; throws if no `Modal` |
| `modal` | `onHidden(modalEl, cb)` → unsubscribe (since 1.0.0rc1, required) | before showing | `hidden.{prefix}.modal` after hide + focus-trap release |
| `modal` | `hide(modalEl)` | `[data-cv-modal-dismiss]` in the shell clicked | `Modal.getInstance(el)?.hide()` |
| `modal` | `setSize(dialogEl, size)` | before `show`, with `cv_modal_size` token | ensures `modal-dialog`, swaps `modal-sm`/`-lg`/`-xl` for `sm`/`lg`/`xl`; `""`/unknown removes; keeps other classes |
| `tooltip` | `init(el, {location})` | each `[data-cv-tooltip]` on load, `cv:modal:loaded`, `cv:formset:row-added` | registered placement unless `data-{prefix}-placement` present; no-op without `Tooltip` |
| `tooltip` | `hide(el)` (optional) | click/Enter/Space on or inside a trigger | `Tooltip.getInstance(el)?.hide()` |
| `tooltip` | `dispose(el)` (optional) | each marker under `#cv-modal` on `cv:modal:unload` | `Tooltip.getInstance(el)?.dispose()` |
| `collapse` | `toggle(el)` | filter toggle clicked, with `#filter-collapse` | `Collapse.getOrCreateInstance(el).toggle()`; returns `false` while `.collapsing`; throws if no `Collapse` |
| `alert` | `close(el)` | click on/inside `[data-cv-alert-dismiss]`, with nearest `role="alert"` | `Alert.getOrCreateInstance(el).close()`; `el.remove()` if no `Alert` |
| `tab` | `init(el)` / `dispose(el)` | owned object-detail triggers on init / modal unload | `Tab.getOrCreateInstance(el)` (never shows/focuses) / `Tab.getInstance(el)?.dispose()` |

Failure semantics: a throwing `modal.show` is logged and the flow opens the full page. `collapse.toggle` that throws
or returns exactly `false` changes nothing (icon, `aria-expanded`, persisted state); any other return counts as
toggled. Errors from `alert.close` are not caught; a no-op adapter leaves the alert. A present `tab` entry must have
both callable methods (malformed entries throw).

**Assigning adapters** (the merge rules bite):

```javascript
// After core: replace one entry (whole adapter: provide show, hide, setSize AND onHidden for modal)
cv.adapters.tooltip = {init(el, {location} = {}) { /* ... */ }, hide(el) {}, dispose(el) {}};

// Before core: partial map is fine, adapters.js fills every missing entry with its default
globalThis.cv ??= {}; cv.adapters ??= {}; cv.adapters.collapse = myCollapse;

// After core, whole map: defaults are NOT refilled -> must include alert and tab, else alert close throws TypeError
cv.adapters = {
    modal: myModal, tooltip: myTooltip, collapse: myCollapse,
    alert: cv.bootstrapAdapters(() => globalThis.tabler).alert,
    tab: cv.bootstrapAdapters(() => globalThis.tabler).tab,
};
```

Prefer single-entry replacement or `Object.assign(cv.adapters, {...})`. An `init(el)` tooltip adapter without the
context argument keeps working. Native browser tooltips instead of Bootstrap ones: `cv.adapters.tooltip = {init() {}}`.

### `cv.bootstrapAdapters(ns)`

Builds all five adapters for a Bootstrap-compatible API. `ns` is an object or a function returning one (resolved on
every call). An explicit factory provider overrides the registered namespace but still uses registered placements and
data prefix. Prefer `register_js_namespace()`; the factory is for bundlers and explicit wiring (register the script
as an asset after core and before tab initialization):

```javascript
Object.assign(cv.adapters, cv.bootstrapAdapters(() => globalThis.tabler));
// bundlers: import * as bootstrap from "bootstrap"; Object.assign(cv.adapters, cv.bootstrapAdapters(bootstrap));
```

### Non-Bootstrap modal (completed-hide lifecycle, 1.0 breaking)

Override `crud_views/modal/shell.html`; the ids `cv-modal`, `cv-modal-dialog`, `cv-modal-content` are the contract.
`crud_views/modal/content.html`'s close button uses `data-cv-modal-dismiss` (a copy with `data-bs-dismiss` works only
under the Bootstrap adapter).

```javascript
cv.adapters.modal = {
    onHidden(modalEl, callback) {
        const closed = event => { if (event.target === modalEl && !modalEl.open) callback(); };
        modalEl.addEventListener("close", closed);
        return () => modalEl.removeEventListener("close", closed);
    },
    show(modalEl) { modalEl.showModal(); },
    hide(modalEl) { modalEl.close(); },
    setSize(dialogEl, size) { dialogEl.dataset.size = size; },
};
```

`onHidden` is mandatory with no grace period: it must not call back during subscription, must notify only after the
modal is hidden **and** its focus trap/inertness released (Close, Escape, backdrop, API alike), must not notify a
prevented hide, and returns an idempotent unsubscribe. Asynchronous adapters must await the completed-hide event
(calling back when the animation starts is too early). Missing `onHidden` or a non-function return logs an error and
falls back to full-page navigation. Factory adapters get it automatically. Core restores focus to the opener after
dismissal (fallback: main landmark, then another focusable, then body); initial-show focus is the adapter's job.

Modal size tokens are `sm`/`lg`/`xl`/`""`: `cv.cvModalOpen(url, "lg")` and `data-cv-modal-size="lg"`. An old
`"modal-lg"` silently opens the default size.

### Tooltips

`tooltip.js` calls `cv.adapters.tooltip.init(el, {location})` for every `data-cv-tooltip`; text comes from `title`.
Locations (the marker's value): `context` (icon-only toolbar buttons incl. the filter toggle, icon mode only), `list`
(icon-only row buttons with nonempty titles), `card` (icon-only card buttons), `card-order` (card ordering toggles),
`formset` (row controls), `object-detail` (property-detail button), `form` (icon-only crispy buttons), `""` (a bare
marker in your own templates).

Menu items and the `⋯` toggle carry no marker. For injected markup call `cv.initTooltips(root)`; before removing marked
markup yourself call `cv.adapters.tooltip.dispose?.(el)`. A non-Bootstrap library must read and **remove** `title`
(or the native tooltip also shows):

```javascript
cv.adapters.tooltip = {
    init(el, {location} = {}) {
        const text = el.getAttribute("title");
        if (!text) return;                      // already initialised or nothing to show
        el.removeAttribute("title");
        tippy(el, {content: text, placement: location === "context" ? "bottom" : "top"});
    },
    hide(el) { el._tippy?.hide(); },
    dispose(el) { el._tippy?.destroy(); },
};
```

Custom initializers must keep their own guards against stale transition callbacks; `hide`/`dispose` alone are not
enough.

### Alerts, collapse/filter toggle, tabs

- **Alerts**: `viewset.js` has one delegated `click` listener; works for alerts inserted later (modals too) with no
  init. A control without a `role="alert"` ancestor is ignored. Custom close:
  `cv.adapters.alert = {close(el) { el.classList.add("is-leaving"); el.addEventListener("transitionend", () => el.remove(), {once: true}); }};`
- **Filter toggle** (`tags/context_action_filter.html`): button `#cv-filter-toggle` drives `#filter-collapse` (id is a
  contract); render `aria-expanded` and `aria-controls="filter-collapse"`. Icon forms: element icons
  (`<span data-cv-filter-icon="open">` / `="close"`, inactive one `hidden`, not `d-none`) or host icons
  (`data-cv-filter-icon-open` / `-close` class strings, presence of `-open` selects this form). In `"label"` mode no
  icon hooks at all. The context carries `cv_label_mode`; a copy ignoring it renders icons in every mode.
- **Object-detail tabs**: `cv.initObjectDetailTabs(root=document)` initializes only triggers owned by
  `data-cv-od-tabs` tablists, repeat-safe; reads the prefix from the document's `#cv-config` on every scan.

### Events

Bubbling `CustomEvent`s, listen on `document`:

| Event | Dispatched on | When |
|---|---|---|
| `cv:modal:unload` | `#cv-modal` | before every modal content replacement, old content still attached (dispose here) |
| `cv:modal:loaded` | `#cv-modal` | after every injection, incl. 422 invalid-form replacements (init here) |
| `cv:formset:row-added` | the new `div.cv-formset-row` | after a row insert; `detail` is exactly `{prefix, rows}`; one event per outer row |

### Initializers

All public, repeat-safe, accept a `Document`, `Element` or `DocumentFragment`; core already calls them on startup
(including late-loaded scripts on an already-ready document), `cv:modal:loaded` and `cv:formset:row-added`, and
releases bindings on `cv:modal:unload`. For markup you insert yourself, after both scripts are loaded:

```javascript
cv.initConditional(root);   // conditional field groups (toggle.js)
cv.initFormsets(root);      // formset controllers (needs jQuery)
cv.initTooltips(root);
cv.initObjectDetailTabs(root);
cv.initManageDefaults(root);
```

Keep the provisional `cv-data-toggle-*` conditional attributes in overrides (see
[forms-and-formsets.md](forms-and-formsets.md)). Formset delete toggles
(`formsets/control.html`) need `data-cv-class` and `data-cv-class-danger` (read by `formset.js`) plus
`data-cv-tooltip="formset"` and translated `title`s. Bulk toolbar markers: `data-cv-bulk`, `data-cv-bulk-item`,
`data-cv-bulk-all`, `data-cv-bulk-count`, `data-cv-bulk-action`, `data-cv-bulk-enhanced`.

## Patterns from the shipped themes

What `crud_views_tabler` and `crud_views_coreui` (both built only on the hooks in this file) show about building a
theme. CoreUI needs two template overrides, Tabler eight; neither overrides a button template.

**Structure.** Split a plain-Django UI kit (shell layout, crispy pack, icon SVGs, no crud_views import) from a thin
bridge app. The bridge's `page.html` (the `CRUD_VIEWS_EXTENDS` target) extends the kit's layout and maps crud_views'
pieces onto its slots: `{% cv_breadcrumb %}` → breadcrumb, `{% cv_heading %}` with `{% cv_header %}` → page title
(so `CRUD_VIEWS_HEADER_LEVEL` applies), `{% cv_paragraph %}` → subtitle, `{% cv_context_actions object %}` → the
header's action area, `{% cv_messages %}` → messages, `cv_filter` / `cv_content` / `{% cv_config %}` → content,
`{% cv_css %}` / `{% cv_js %}` → head / end of body, and the ViewSet Navigation owner row and tabs
(`cv_navbar.icon`, `cv_navbar.label`, `{% cv_navbar_items %}` in a `cv_navbar` block) at the top of the page header.

**`ready()` registers everything**, so projects configure nothing (see the CoreUI example under
[Startup registrations](#startup-registrations)), plus the theme stylesheet through
`register_assets("<app>", css=[...])` ([assets.md](assets.md)) so no base-template edit is needed.

**Class table.**
- Keep it in one module (`buttons.py`) as a dict and register it whole. Hold **every action key twice**:
  `location:variant` for labelled buttons and `location:variant:icon` for icon-only ones, which carries the square
  class (`btn-icon`, or a theme class such as `cv-coreui-icon-btn` when the kit has none). The mode key wins when the
  resolved label mode matches, the base key otherwise.
- Register optional-app keys only when the app is installed, or `crud_views.W362` fires:
  ```python
  def theme_button_classes(is_installed):
      classes = dict(THEME_BUTTON_CLASSES)
      if not is_installed("crud_views_workflow"):
          classes = {k: v for k, v in classes.items() if not k.startswith("workflow:")}
      if not is_installed("crud_views_experimental"):
          classes = {k: v for k, v in classes.items() if not k.startswith("experimental-navigation-")}
      return classes
  # in ready(): register_button_classes(theme_button_classes(self.apps.is_installed))
  ```
- Set `bulk:primary|secondary|tertiary|danger` (+ `:icon`) to the `context:*` values: the bulk toolbar is a
  page-level row like the context toolbar. `card:root` usually drops upstream's `mb-3` in a gap-based grid (Tabler
  `card`) or keeps a gutter where the grid has none (CoreUI `card mb-4`). Manage-page badges should use named colours,
  not `primary`: its legend names them ("Blue: required permission · Magenta: required group").
- Experimental navigation tree keys: add your own classes (e.g. `cv-tabler-tree-row`) next to the kit's utilities and
  style only those classes. Upstream keeps the tree's visual defaults in `:where()`, so any class wins regardless of
  stylesheet order; select the current item by `[aria-current]`, not by the `link-active` class, so projects may
  override that key.

**Template overrides: extend, don't copy.** Worth overriding: `crud_views/snippets/form_frame.html` (form in a card;
bare when `request.headers.x_cv_modal`), `crud_views/table/bootstrap5.html` (table on a card, pagination in the
footer; CoreUI extends upstream's table and fills three blocks with `{{ block.super }}`), `modal/shell.html` (keep
the ids `cv-modal`, `cv-modal-dialog`, `cv-modal-content`), `tags/alert.html` (the one frame for every alert),
`tags/list_filter.html` / `list_filter.inner.html`. Traps:
- An override of `crud_views/tags/card.html` must not extend `crud_views/tags/card.html` (it would extend itself);
  project card templates *with another name* should extend it and fill `card_root`, `card_header`, `card_title`,
  `card_content`, `card_actions`, and then work with or without the theme. A footer for the actions needs the card
  override, since stock actions sit in the body.
- Overriding `view_card.content.html` silently drops the bulk toolbar and the per-card `bulk:card-cell` checkbox
  wrapper (upstream has no block for them): copy both fragments from upstream's template.

**CSS tokens.** Map the six `--cv-*` tokens from your kit's variables in the theme stylesheet (Tabler on
`:root, [data-bs-theme]`; CoreUI on the elements the rules style, so `[data-coreui-theme]` subtrees follow). Check
each source variable in dark mode: CoreUI's `--cui-secondary-text-emphasis` stays dark, so CoreUI maps
`--cv-secondary-text-emphasis` from `--cui-body-color`. Tabler maps `--cv-body-bg` from the card surface
(`--tblr-bg-surface`), because formset rows sit on cards. django-crud-views-extensions' type-ahead (0.4.0+) reads two
more: `--cv-border-color-translucent` and `--cv-highlight-bg`. A kit whose `.btn` reads its own variable needs the
help-button bridge shown under [CSS tokens](#css-tokens).

**JavaScript.** With the namespace (and prefix) registered, the stock adapters drive the kit's components and a theme
ships no script; the kit's bundle may load `defer`red. Tabler: `register_js_namespace("tabler")`, prefix stays `bs`.
CoreUI: namespace and prefix `coreui`; its dropdowns then open through CoreUI's own data API (there is no dropdown
adapter).

**Bootstrap forks: translate, don't assume.** CoreUI's plain `.btn` is transparent (use `btn btn-outline-secondary`
where Tabler's `btn` is a bordered button), it has no `btn-icon` (theme class), Tabler's `bg-<c>-lt` badges are
`bg-<c>-subtle text-<c>-emphasis`, `btn-list` is `d-flex flex-wrap gap-2`, `table-vcenter` is `align-middle`, and
palette colours without utilities (`--cui-blue`, `--cui-pink`) need theme classes. `breadcrumb:list` = `breadcrumb my-0`
where the kit puts the breadcrumb in a header row.

**Ship your own checks** (`@register(Tags.templates)` in a `checks.py` imported from `ready()`):
- app order: an `Error` when the theme comes after `crud_views` in `apps.get_app_configs()`;
- icons: for each name in `get_icons()`, `resolve_icon(name)`; warn when the prefix is yours and the SVG is missing.
  Skip the check when `get_icon_renderer("<prefix>")` is no longer your renderer (the project remapped it).

**Guard tests that catch upstream drift** (nothing upstream detects a stale override):
- copied fragments (e.g. the bulk toolbar include) equal the installed upstream template;
- with a custom data prefix, no rendered page or modal partial contains `data-bs-`, and no upstream template or
  script hard-codes it;
- parse upstream's CSS and fail on a `--cv-*` token the theme does not map;
- the overridden template set is exactly the intended one (e.g. `view_*.content.html` are *not* overridden).

## Upgrading a downstream theme to 1.0

Upgrading is mostly deleting copies. `crud_views_tabler` ships its own 1.0 update.

**Delete** these copies:

- `tags/messages.html`: now a loop over `tags/alert.html` with dicts carrying `level`/`text` (not `css_class`/`message`);
  an old copy renders `class="alert alert-"` with an empty body. Python importing `ALERT_CLASSES`/`ICON_NAMES` from
  `crud_views.lib.messages` uses `LEVELS` and `message-<level>` icon names.
- `tags/button_submit.html`, `tags/button_cancel.html`, `tags/button_delete.html`, `tags/icon.html`,
  `crud_views/detail/`: nothing renders them.
- `view_create.content.html`, `view_update.content.html`, `view_custom_form.content.html`, `view_delete.content.html`
  copied to wrap the form: override `form_frame.html`. 0.29 copies also lack `enctype="multipart/form-data"` (file
  uploads lost) and the create copy renders `{{ form.media }}` twice.
- Copies made only to change a heading level (`tags/card.html`, `modal/content.html`, workflow action/history,
  object-detail `layouts/*/group.html`): set `CRUD_VIEWS_HEADER_LEVEL`.
- Leaf/toggle copies made only to put the icon class on the button: register the icon library with
  `placement: "host"`.
- `snippets/pagination.html` / table pagination blocks overridden only for arrows: map `page-previous`/`page-next`.
- Adapter scripts that only set namespace/placements and prefix-only template copies: use the startup registrations.

**Move** markup from 0.29 single-button templates into leaves (old copies still render but bypass label modes,
variants and disabled actions). Rename context keys as you move; unchanged markup renders `href=""` and no icon:

| 0.29 key | Leaf key |
|---|---|
| `cv_url` | `cv_href` (only when `cv_tag == "a"`) |
| `cv_icon_action` | `cv_icon`, rendered `{% cv_icon cv_icon %}` |
| `cv_action_label` / `cv_label`, `cv_action_short_label` | `cv_label`, `cv_short_label` |
| `cv_is_active` | `cv_active` |
| `cv_form_{{ cv_oid }}`, `cv_list_action_method` | `cv_submit_target` (POST actions only) |
| `cv_access`, `cv_action_enabled` | gone; `cv_disabled`, `cv_disabled_reason` |
| `cv_no_label` | `cv_label_mode` (`label`/`icon`/`both`); a copy branching on `cv_no_label` silently shows labels everywhere |

| 0.29 copy | Move to |
|---|---|
| `tags/context_action.html`, `list_action.html`, `card_action.html` | `tags/button/action.html` (branch on `cv_location`) |
| `tags/actions_menu_item.html` / `actions_menu_item_label.html` | `tags/button/menu_item.html` / `menu_item_label.html` |
| `tags/context_actions.html`, `columns/actions.html` | `tags/button/container.html` (`cv_buttons`, `cv_group`, `cv_location`; element from `<location>:container-tag`) |

**Contract changes in templates you still override:**

- Icon values (`cv_icon_action`, `cv_icon_header`, `cv_menu_icon`) are names, not classes: `<i class="{{ cv_icon_action }}">`
  is invisible. Object-detail filters `icon_class`/`named_icon_class` are gone (`TemplateSyntaxError`). `fa-fw` →
  `cv-icon-fw`. Host icons: append `{{ cv_icon_class }}` and render inline only when `cv_icon_inline`; the menu toggle
  reads `cv_menu_icon_class` / `cv_menu_icon_inline`.
- `tags/actions_menu.html` / `actions_menu_toggle.html`: `cv_menu_wrapper_class` / `cv_toggle_class` removed; use
  `{% cv_button_class cv_location "menu-wrapper" %}` / `"menu-toggle"`.
- `tags/alert.html`: `data-bs-dismiss="alert"` → `data-cv-alert-dismiss` (replace, don't add). An unmigrated copy still
  closes via Bootstrap's data API but never reaches `cv.adapters.alert`.
- `tags/button/container.html`: `cv_container_tag` gone (renders `<>`); use `{% cv_container_layout %}` →
  `cv_layout.tag`, `cv_layout.label`, render nothing when `cv_layout.empty`.
- `formsets/control.html`, object-detail property-detail button (`title` + `data-cv-tooltip="object-detail"` instead
  of `data-bs-title`, class key `object-detail:property-detail`), `table/bootstrap5.html` sort icons
  (`{% cv_icon "table-sort-asc" %}`), `*:active` keys for `snippets/card_order.html` (hard-coded `active` still works).
  Also `tags/form.html`, workflow action, title templates, `gx-3`, `cv_config.html`, filter toggle: sections above.

**CSS, JS selectors and tests that select on markup** (nothing raises):

- Icons carry `aria-hidden="true"`; table sort icons are FA6 `fas:angles-up` / `fas:angles-down` (asc points up);
  `hidden` attribute instead of `d-none` on filter icon spans and hidden POST forms; filter toggle has
  `aria-expanded`, `aria-controls="filter-collapse"`, `cv-key="filter"`.
- Pagination: icons + hidden labels instead of `&laquo;`/`&raquo;`; disabled end `<a class="page-link"
  aria-disabled="true">`; current page `aria-current="page"`; table `<nav>` label "pagination" (was "Table navigation").
- Buttons: crispy form buttons are `<button>` not `<input>`; cancel `btn btn-secondary`; card POST actions render
  `<button type="button">`; active toolbar action `aria-current="page"`; card buttons carry `cv-key`; card row
  `cv-card-container`. Empty button containers render nothing (`[cv-list-container]` may be absent); container
  `aria-label` is translated.
- Formset control titles are translated ("Move up", "Add row", …); context/list icon titles use short captions,
  context-menu native titles removed; delete/guardian alerts gain `role="alert"` and an icon.
