# Icons

Semantic icon names, icon values (`semantic` / `prefix:name` / raw class), `CRUD_VIEWS_ICONS`,
`CRUD_VIEWS_ICON_LIBRARIES`, custom renderers, host-placed icon libraries, view header icons (`Icon.NONE`),
heading icon projection, form-button icons, renderer lookup and the icon system checks. Registering icons from a
theme app is summarized here; the full theme-author picture is in [theming.md](theming.md).

*Available since 0.30.0.* Before 0.30.0 icons were raw CSS classes configured per feature; see
[migration.md](migration.md#0300--icon-registry) for the old settings.

The package names every icon semantically (`detail`, `delete`, `filter`, …). A layered table maps names to icon
values, and a renderer per **library prefix** turns a value into HTML. Module: `crud_views.lib.icons` (stable:
`Icon`, `BOOTSTRAP_ICONS`, `register_icons`, `register_icon_library`, `get_icons`, `get_libraries`, `resolve_icon`,
`get_icon_renderer`; also `render_icon`).

## Icon values

Accepted wherever the package takes an icon: `cv_icon_action`, `cv_icon_header`, `ViewSet(icon_header=...)`, an
object detail group's `"icon"`, `NavItem(icon=...)`, `CRUD_VIEWS_ICONS` values. Resolved in this order:

1. **Semantic name**: no colon and present in the icon table (`"detail"`, your own `"person"`). One lookup only; a
   table value pointing to another semantic name is not followed (`crud_views.W357`, since 1.0.0rc1; was W352).
2. **`prefix:name`**: the library's renderer gets `name` (`far:eye`, `fas:truck`, `bi:person`). Splits on the first colon.
3. **Raw CSS class**: anything else without a colon (`"fa-solid fa-truck"`) renders `<i class="…">` as is.

`None`, `""` or whitespace renders nothing (so `CRUD_VIEWS_ICONS = {"field-marker": None}` switches that icon off).
Other non-strings render nothing and raise `crud_views.E356`. A colon always means `prefix:name`, so a raw class
with a colon (Tailwind `hover:…`) needs its own library entry (`{"tw": {"renderer": "font", "class": "{name}"}}` →
`tw:hover:text-red-500`). An unknown prefix renders nothing (W352/W353/W246). Icons get `aria-hidden="true"`.

**Prefer `prefix:name`.** Bare unknown names are raw classes and are never flagged: `"icon": "truck"` renders an
invisible `<i class="truck">`. Default libraries are free Font Awesome 6, where `far` (regular) has only a small set
of icons (`user`, `eye`, `envelope`, `trash-can`, `file-lines`, …). `book`, `box`, `tag`, `truck` and most others are
solid-only, so use `fas:` when unsure, since `far:box` renders blank.

## View header icons (1.0 breaking change)

`from crud_views.lib.icons import Icon` — plain values: `Icon.VIEWSET_DEFAULT is None`, `Icon.NONE == ""`.

| `cv_icon_header` on a view | Result |
|---|---|
| omitted / `None` / `Icon.VIEWSET_DEFAULT` | inherit `ViewSet.icon_header` |
| `""` / `Icon.NONE` | **suppress** the header icon (since 1.0.0rc1, #329) |
| any icon value (`"bi:person"`, `"detail"`, raw class) | override |

**Silent break:** before 1.0, `cv_icon_header = ""` inherited the ViewSet icon; now it suppresses it. Code that used
`""` to inherit must switch to `None` / `Icon.VIEWSET_DEFAULT`. No deprecation cycle, no check.

- Inheritance applies only to `cv_icon_header`; in the registry and object-detail group icons `None` still means no icon.
- A custom `cv_header_template[_code]` does **not** suppress the icon; choose `Icon.NONE` explicitly:

```python
from crud_views.lib.icons import Icon

class CustomerDetailView(ObjectDetailViewPermissionRequired):
    cv_viewset = cv_customer
    cv_header_template = "sales/customer_header.html"   # has its own avatar
    cv_icon_header = Icon.NONE
```

- Dynamic: override `cv_get_header_icon(self)`; returning `None` suppresses (no ViewSet fallback).

## Default table

Font Awesome 6 free (`far` / `fas`). **The package does not ship Font Awesome**: load it in the base template.

| Name | Default | Used for |
|---|---|---|
| `list` / `card` | `far:rectangle-list` / `fas:rectangle-list` | list / card list view action |
| `detail` `create` `update` `delete` | `far:eye` `far:square-plus` `far:pen-to-square` `far:trash-can` | view actions |
| `order-up` / `order-down` | `far:circle-up` / `far:circle-down` | ordered views |
| `manage` / `workflow` | `fas:gear` / `fas:diagram-project` | action and header |
| `actions-menu` | `fas:ellipsis` | `⋯` menu toggle |
| `filter` / `filter-close` | `fas:filter` / `fas:filter-circle-xmark` | filter toggle (closed / open); `filter` also the filter Apply button |
| `save` / `cancel` / `filter-reset` | `far:floppy-disk` / `fas:xmark` / `fas:rotate-left` | form buttons (since 1.0.0rc1) |
| `language` | `fas:language` | language selector |
| `sort-asc` / `sort-desc` | `fas:arrow-up-short-wide` / `fas:arrow-down-wide-short` | card list ordering |
| `table-sort-asc` / `table-sort-desc` | `fas:angles-up` / `fas:angles-down` | sortable table headers |
| `page-previous` / `page-next` | `fas:chevron-left` / `fas:chevron-right` | table and card pagination (since 1.0.0rc1) |
| `formset-up` `formset-down` `formset-add` `formset-delete` | `fas:caret-up` `fas:caret-down` `fas:plus` `fas:square-xmark` | formset rows |
| `field-marker` | `fas:angles-right` | no built-in consumer; for your templates |
| `boolean-true` / `boolean-false` | `fas:circle-check` / `fas:circle-xmark` | booleans in object detail |
| `property-detail` / `text-icon` | `fas:circle-info` / `far:file-lines` | object detail `card-rows` / `list-group-3col` |
| `message-success` `message-info` `message-warning` `message-error` `message-debug` | `fas:circle-check` `fas:circle-info` `fas:triangle-exclamation` `fas:circle-exclamation` `fas:bug` | flash messages / `cv_alert` (since 1.0.0rc1) |

## Configuring

```python
CRUD_VIEWS_ICONS = {                   # merged per key over defaults and theme registrations; project always wins
    "detail": "fas:magnifying-glass",  # override a default
    "actions-menu": "fas:bars",
    "person": "far:user",              # your own name, usable anywhere an icon value is accepted
}

from crud_views.lib.icons import BOOTSTRAP_ICONS   # every default name as bi:… (kept in sync by a test)
CRUD_VIEWS_ICONS = {**BOOTSTRAP_ICONS, "detail": "bi:search"}   # load the Bootstrap Icons CSS yourself
```

```python
class AuthorDetailView(DetailViewPermissionRequired):
    cv_icon_action = "person"          # or "far:user"
```

## Rendering in templates and Python

```html+django
{% load crud_views %}            {# also available via {% load crud_views_object_detail %} #}
{% cv_icon "detail" %}
{% cv_icon cv_icon_action css="me-2" %}
```

Python: `crud_views.lib.icons.render_icon(value, css="")` returns a `SafeString`. `get_icons()` / `get_libraries()`
return the resolved, cached dicts; don't mutate them (mutation doesn't refresh caches).

The context values `cv_icon_action`, `cv_icon_header` and `cv_menu_icon` hold **icon values**, not classes. In a custom
button/menu template `<i class="{{ cv_icon_action }}">` renders an invisible icon; use `{% cv_icon cv_icon_action %}`.
In `template_code` strings, include `{% load crud_views %}`.

Fixed-width icons in menus use `.cv-icon-fw` from the core asset `crud_views/css/icons.css` (`{% cv_css %}` includes it;
hand-maintained CSS lists must add it, see [assets.md](assets.md)).

## Libraries and renderers

`CRUD_VIEWS_ICON_LIBRARIES` maps prefix → config, merged **per prefix** (an entry replaces the whole built-in entry).
Built-ins: `far` = `{"renderer": "font", "class": "fa-regular fa-{name}"}`, `fas` = `fa-solid fa-{name}`,
`bi` = `bi bi-{name}`. An omitted `renderer` means `"font"`.

```python
CRUD_VIEWS_ICON_LIBRARIES = {
    "fal": {"renderer": "font", "class": "fa-light fa-{name}"},                       # FA Pro light
    "svg": {"renderer": "myproject.icons.render_svg", "sprite": "/static/icons.svg"},  # custom renderer
}
```

A custom renderer is `renderer(name: str, *, css: str, config: dict) -> SafeString`; extra config keys (`sprite`)
arrive in `config`. It is the only place markup is produced, so escape with `format_html`:

```python
from django.utils.html import format_html

def render_svg(name, *, css, config):
    return format_html('<svg class="icon {}" aria-hidden="true"><use href="{}#{}"/></svg>', css, config["sprite"], name)
```

### Host placement (since 1.0.0rc1, #258)

For design systems that paint icons with `::before` on the element itself (`<a class="btn icon-edit">`), a **`font`**
library can declare `placement: "host"` (default `"element"`):

```python
CRUD_VIEWS_ICON_LIBRARIES = {
    "ui": {"renderer": "font", "class": "icon-{name}", "placement": "host",
           "standalone": "icon {name_class}"},   # default "{name_class}"
}
CRUD_VIEWS_ICONS = {"update": "ui:edit", "create": "ui:plus"}
```

- **Buttons** (context, list, card, "More actions" toggle, menu items, filter toggle, form buttons) get the class on
  the button and no inner icon element. What they add comes from class keys `context:icon-host`, `list:icon-host`,
  `card:icon-host`, `menu:icon-host`, `form:icon-host` (each `"{name_class}"` by default; `None` switches the icon off
  there; invalid format → `crud_views.E363`).
- **Headings / title buttons** use the heading projection below.
- **Standalone sites** (`{% cv_icon %}`: alerts, pagination, formset controls, table sort, …) render an `<i>` with the
  `standalone` classes.
- Placement is per icon: `fas:` icons on the same page still render inline. A `label`-mode button shows no icon
  either way. The filter toggle uses host placement only when both `filter` and `filter-close` resolve to host classes.
- Host placement requires the `font` renderer (else `E355`). Libraries without `placement` render as before.

In your own templates, `{% cv_icon_class value location [as var] %}` returns the host class at `location` (`""` for
element icons):

```django
{% cv_icon_class "update" "context" as icon_class %}
<a class="btn{% if icon_class %} {{ icon_class }}{% endif %}">{% if not icon_class %}{% cv_icon "update" %}{% endif %}Edit</a>
```

### Heading icons (since 1.0.0rc1)

`{% cv_heading_icon value location="page" as title_icon %}` returns `title_icon.host_class` (for host libraries) or
`title_icon.inline_html` (for element libraries) — only one is populated; empty icons yield neither and the title
stays visible. Locations: `page` (default), `modal`, `group`. Put `host_class` on the title-bearing element (via
`{% cv_heading … icon_class=title_icon.host_class %}`, or on a tab/accordion title **button**, not its outer heading)
and render `inline_html` exactly once inside; don't add `|safe` or a second `cv_icon`. Page/modal recipes:
[templates-and-navigation.md](templates-and-navigation.md#headings-and-the-page-title).

Group title: `{% cv_heading_icon group.icon location="group" as title_icon %}{% cv_heading level=5 class=title_classes
icon_class=title_icon.host_class %}{{ title_icon.inline_html }}{{ group.title }}{% endcv_heading %}`.

Styling keys: `heading:icon-host` (`"{name_class}"`), `heading:icon-inline` (`"me-2"`), with per-location
`heading-page:*`, `heading-modal:*`, `heading-group:*` overrides (`heading-page:icon-inline` and
`heading-modal:icon-inline` default `""`). Resolution: project location → project shared → theme location → theme
shared → builtin location → builtin shared; explicit `None`/`""` stops fallback (on `icon-host` it suppresses the host
icon; on `icon-inline` it only drops the extra classes). Split-card group icons lost their literal `text-default fs-5
me-2` styling; restore it through `heading-group:icon-inline` if wanted.

### Looking up a renderer (since 1.0.0rc1, #446)

```python
from crud_views.lib.icons import get_icon_renderer, resolve_icon

resolved = resolve_icon("detail")      # None | ("", raw_class) | (prefix, name) after one semantic lookup
if resolved and resolved[0]:
    renderer = get_icon_renderer(resolved[0])   # callable or None; never calls it
```

`get_icon_renderer(prefix)` returns `None` for an unknown prefix, a non-dict config, a non-callable renderer or a
failed dotted-path import; an omitted `renderer` yields the built-in font callable. It does **not** validate the
font `class` (use the system checks for that). Follows package → theme → project precedence; cached, refreshed by
`register_*` calls and `setting_changed` for `CRUD_VIEWS_ICONS` / `CRUD_VIEWS_ICON_LIBRARIES` (`override_settings` works).

## Form button icons (since 1.0.0rc1)

Crispy `Submit`/`Button`/`Reset` (from `crud_views.lib.crispy`) show an icon in `"icon"` and `"both"` label modes
(form floor is `"label"`: no icon). Kind → icon: `submit` → `save`, `cancel` → `cancel`, `delete` → `delete`,
`filter-submit` → `filter`, `filter-reset` → `filter-reset`. First that applies wins:

1. `icon=` on the button: `Submit("submit", "Send", icon="fas:paper-plane")` (`icon=None`/`""` = none);
2. the form attribute: `CrispyFormMixin.submit_icon` (default `"save"`; workflow form `"workflow"`),
   `CrispyDeleteForm.delete_icon` (default `"delete"`); an `icon` from `get_submit_button_kwargs()` /
   `get_delete_button_kwargs()` beats the attribute;
3. the slot kind's icon.

An icon-only form button whose icon can't render (empty, mapped to `None`/`""`, unknown prefix, bad font class)
raises `ValueError` under `CRUD_VIEWS_STRICT`, else logs a warning and shows its label; `viewset.W292` reports what it
can see at startup. Details: [forms-and-formsets.md](forms-and-formsets.md).

## Theme apps

```python
# myapp_theme/apps.py
def ready(self):
    from crud_views.lib.icons import register_icon_library, register_icons

    register_icon_library("tabler", renderer="myapp_theme.icons.render")       # "font", dotted path or callable
    register_icon_library("ti", **{"class": "ti ti-{name}"})                   # `class` is a keyword: dict form
    register_icon_library("ui", placement="host", **{"class": "icon-{name}", "standalone": "icon {name_class}"})
    register_icons({"detail": "tabler:eye", "delete": "tabler:trash"})
```

Precedence, later wins per key: package defaults → theme registrations (later in `INSTALLED_APPS` wins) →
`CRUD_VIEWS_ICONS` / `CRUD_VIEWS_ICON_LIBRARIES`. More in [theming.md](theming.md).

## System checks

| ID | Meaning |
|---|---|
| `crud_views.E350` | a removed icon setting is still defined; the hint names the replacement |
| `crud_views.E351` | a library's `renderer` dotted path can't be imported |
| `crud_views.E354` | a `font` library has no `class` / invalid format string, or a host library's `standalone` isn't a valid format with `{name_class}` |
| `crud_views.E355` | a library config isn't a dict; `renderer` isn't `font` / dotted path / callable; `placement` isn't `element`/`host`; or `host` without the `font` renderer |
| `crud_views.E356` | a `CRUD_VIEWS_ICONS` value, `cv_icon_action` or `cv_icon_header` is neither str nor `None` |
| `crud_views.E363` | a `*:icon-host` class-table value isn't a valid format string |
| `crud_views.W352` | a `CRUD_VIEWS_ICONS` entry uses an unregistered prefix |
| `crud_views.W357` (since 1.0.0rc1, #447) | a `CRUD_VIEWS_ICONS` entry points to another semantic name (alias chaining unsupported). **Was W352**: update `SILENCED_SYSTEM_CHECKS` |
| `crud_views.W353` | `cv_icon_action` / `cv_icon_header` / `ViewSet.icon_header` uses an unregistered prefix |
| `viewset.W246` | an object detail group `icon` uses an unregistered prefix |

Bare values that are neither a known name nor contain a colon are raw CSS classes and are not flagged.
