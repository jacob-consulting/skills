# Templates, template tags, messages, breadcrumbs and navigation

The base template and CRUD layout contract (`CRUD_VIEWS_EXTENDS`, layout blocks, `crud_views.W111`), heading levels
and the page-title recipe, snippet variables, the `crud_views` template tag catalogue (including removed tags),
flash messages (`{% cv_messages %}`, `{% cv_alert %}`), breadcrumbs, stable ViewSet Navigation (`NavBar`) and the
opt-in **experimental** `crud_views_experimental.navigation` menus/trees. Theme-author material (template override
contracts in depth, JS adapters, class registration, CSS tokens, `register_*` APIs) lives in
[theming.md](theming.md); icons in [icons.md](icons.md); `{% cv_css %}`/`{% cv_js %}` in [assets.md](assets.md).

**Contents:** [Base template](#base-template) · [Headings and the page title](#headings-and-the-page-title) ·
[Snippet variables](#snippet-variables) · [Template tag catalogue](#template-tag-catalogue) ·
[Flash messages](#flash-messages) · [Breadcrumbs](#breadcrumbs) · [ViewSet Navigation](#viewset-navigation-navbar) ·
[Experimental navigation](#experimental-navigation-opt-in)

---

## Base template

Every stock template renders `{% extends cv_extends %}`. `cv_extends` resolves: view `cv_extends_template` →
ViewSet `extends` → global `CRUD_VIEWS_EXTENDS` (required).

### Host-placed tags

All load with `{% load crud_views %}` and render nothing when there is nothing to show, so place them
unconditionally. **Nothing renders until you place them** (no messages, no breadcrumb, no JS).

| Tag | Where | For |
|---|---|---|
| `{% cv_css %}` / `{% cv_js %}` | `<head>` / before `</body>` | core + registered CSS/JS bundles ([assets.md](assets.md)) |
| `{% cv_config %}` | in `<body>`, **before** `{% cv_js %}` | `#cv-config` data element + modal shell (`cv_const_js` is a legacy alias) |
| `{% cv_messages %}` | top of the content area | flash messages, including those create/update/delete/action views emit |
| `{% cv_breadcrumb %}` | above the content | breadcrumb trail |
| `{% cv_navbar %}` | before the view header/card | full ViewSet Navigation wrapper |
| `{% cv_navbar_identity %}` / `{% cv_navbar_items %}` | anywhere | split navbar components (since 1.0.0rc1) |

Bootstrap CSS/JS and Font Awesome are **not** Python dependencies and not shipped: load them yourself.

### Recommended two-template setup (since 1.0.0rc1, #444)

Use a project-owned **site base** (HTML document, assets) plus a **CRUD layout** (heading, actions, content
blocks), and point the global setting at the layout:

```python
CRUD_VIEWS_EXTENDS = "project/crud_views.html"
```

`project/base.html`:

```django
{% load crud_views %}
{% load i18n %}
<!DOCTYPE html>
{% get_current_language as LANGUAGE_CODE %}
<html lang="{{ LANGUAGE_CODE }}">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{% block title %}My site{% endblock title %}</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          integrity="sha384-QWTKZyjpPEjISv5WaRU9OFeRpok6YctnYmDr5pNlyT2bRjXh0JMhjY6hW+ALEwIH" crossorigin="anonymous">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.7.2/css/all.min.css"
          integrity="sha512-Evv84Mr4kqVGRNSgIGL/F/aIDqQb7xQ2vcrdIwxfjThSH8CSR7PBEakCr51Ck+w+/U6swU2Im1vVX0SVk9ABhg=="
          crossorigin="anonymous" referrerpolicy="no-referrer">
    {% cv_css %}
</head>
<body>
    <main class="container py-3">
        {% cv_messages %}
        {% block content %}{% endblock content %}
    </main>
    {% cv_config %}
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"
            integrity="sha384-YvpcrYf0tY3lHB60NNkmXc5s9fDVZLESaAA55NDzOxhy9GkcIdslK1eN7N6jIeHz"
            crossorigin="anonymous"></script>
    {% cv_js %}
</body>
</html>
```

`project/crud_views.html` (the CRUD layout):

```django
{% extends "project/base.html" %}
{% load crud_views %}

{% block content %}
    {% block cv_breadcrumb %}{% cv_breadcrumb %}{% endblock cv_breadcrumb %}
    {% block cv_navbar %}{% cv_navbar %}{% endblock cv_navbar %}
    <div class="card">
        <div class="card-header">
            <div class="d-flex justify-content-between align-items-center mb-2">
                {% cv_heading_icon view.cv_get_header_icon location="page" as title_icon %}
                {% cv_heading "header" level=1 size=3 class="mb-0" icon_class=title_icon.host_class %}
                    {{ title_icon.inline_html }}
                    {% block cv_header %}{% cv_header %}{% endblock cv_header %}
                {% endcv_heading %}
                {% block cv_context %}{% cv_context_actions object %}{% endblock cv_context %}
            </div>
            {% block cv_paragraph %}{% cv_paragraph %}{% endblock cv_paragraph %}
        </div>
        <div class="card-body">
            {% block cv_filter %}{% endblock cv_filter %}
            {% block cv_content %}{% endblock cv_content %}
        </div>
    </div>
{% endblock content %}
```

| Block | Filled by stock templates with |
|---|---|
| `cv_content` | **main view content** (table, form, detail). Missing → page renders, content silently disappears |
| `cv_filter` | list filter panel |
| `cv_header` | visible view title (override with escaped template content) |
| `cv_context` | context actions beside the heading |
| `cv_paragraph` | supporting text under the title |
| `cv_breadcrumb` / `cv_navbar` | breadcrumb / ViewSet Navigation above the card |

Blocks may be inherited: a layout that is only `{% extends "crud_views_tabler/page.html" %}` is valid if that
theme page (or a literal parent) declares `cv_content`.

### Checks

| ID | When |
|---|---|
| `crud_views.E100` | `CRUD_VIEWS_EXTENDS` unset, or the template can't be found |
| `crud_views.W111` (since 1.0.0rc1) | the global layout's inheritance chain declares no `{% block cv_content %}` → views render empty |
| `viewset.E111` | a ViewSet `extends` / view `cv_extends_template` (or a `cv_*_template` snippet) can't be loaded (the docs call it `crud_views.viewset.E111`; the emitted ID is `viewset.E111`) |

W111 only fires on **definite** absence: it inspects compiled block declarations and follows unfiltered
string-literal `{% extends %}` parents. A block supplied only via `{% include %}`, or named in text/comments, does
not count. Non-Django backends, dynamic/filtered/variable parents and unloadable ancestors are inconclusive (no
warning). It checks only the global `CRUD_VIEWS_EXTENDS`, not per-view/per-ViewSet layouts, and only `cv_content`.

### Per ViewSet / per view override

```python
cv_author = ViewSet(model=Author, name="author", extends="myapp/author_base.html")

class AuthorListView(ListViewTableMixin, ListViewPermissionRequired):
    cv_viewset = cv_author
    cv_extends_template = "myapp/author_list_base.html"   # or put it on a shared CrudView mixin
```

**Caveat:** the override template IS the base being extended. It MUST NOT contain `{% extends cv_extends %}`
(it would extend itself and raise `TemplateDoesNotExist`). Make it extend your site base (or nothing) and give it
the layout blocks above.

---

## Headings and the page title

`CRUD_VIEWS_HEADER_LEVEL` (1–5, default `None`; invalid → `crud_views.E107`) declares the level of your
`{% cv_header %}`; package headings (card titles, workflow sections, object-detail group headings) render one level
below with their stock size class (`<h2 class="h5 card-title">`). `None` keeps stock levels (`h5`). In a modal the
modal title renders at the setting's level.

`{% cv_heading ["header"] level=N [size=N] [class=…] [icon_class=…] %}…{% endcv_heading %}` (since 1.0.0rc1 with
`size`/`icon_class`):

- `level` is a **required literal int 1–6**, used while the setting is unset (still required when it is set).
- With `"header"` it renders at `CRUD_VIEWS_HEADER_LEVEL`; without, at setting + 1.
- `size` (literal 1–6) adds class key `heading:size-N` (defaults `h1`…`h6`); without `size` a size class is added
  only when the semantic level differs from `level`. Map/suppress size keys via the class table ([theming.md](theming.md)).
- `class` / `icon_class` take literals or variables; size, caller and icon classes are escaped and joined.

**Page title recipe** (resolve the icon once; host classes go on the heading, `inline_html` inside it):

```django
{% cv_heading_icon view.cv_get_header_icon location="page" as title_icon %}
{% cv_heading "header" level=1 size=3 class="mb-0" icon_class=title_icon.host_class %}
    {{ title_icon.inline_html }}
    {% block cv_header %}{% cv_header %}{% endblock cv_header %}
{% endcv_heading %}
```

Modal title: `{% cv_heading_icon view.cv_get_header_icon location="modal" as title_icon %}{% cv_heading "header"
level=5 class="modal-title" icon_class=title_icon.host_class %}{{ title_icon.inline_html }} {{ view.cv_header }}{% endcv_heading %}`
(keep the literal space).

**1.0 migration of copied heading templates:** replace literal sizing (`class="h3 mb-0"`) with `size=3 class="mb-0"`,
remove nested heading wrappers, replace standalone title icons with the projection. The old separate
`cv_header_icon` **block** placement is superseded; the `{% cv_header_icon %}` **tag** still exists but is a standalone
renderer that can't put a host-library icon on the heading. Customize via `view.cv_get_header_icon()`, the icon
registry and heading class slots. Header icon selection (`cv_icon_header`, `Icon.NONE`): [icons.md](icons.md).

---

## Snippet variables

A view's own texts — `cv_header_template[_code]`, `cv_paragraph_template[_code]`, `cv_message_template[_code]`,
`cv_message_template_error[_code]`, list/card `cv_filter_header_template[_code]` — render with:

| Variable | Value |
|---|---|
| `object` | the view's object, or `None` (create form, list, card pages; a create *success message* sees the created instance) |
| `view` | the view instance (`{{ view.request.user }}`) |
| `parent_object` | child ViewSets only: the immediate parent, lazy (no query when unused; reuses the guard-resolved parent). Absent at top level; no `ancestors` list |
| `verbose_name` / `verbose_name_plural` | `capfirst` of the ViewSet override, else the model's |
| `verbose_name_translate` / `verbose_name_plural_translate` | translated variants |
| `viewset` (also `cv`) | the ViewSet |

No `request`/`user` keys: use `view.request`. Action labels (`cv_action_label_template[_code]`,
`cv_action_short_label_template[_code]`) and `cv_breadcrumb_label_template[_code]` are rendered *for* a target view
from another page: same variables **except `view` and `parent_object`**. A context button's own
`label_template[_code]` gets the button's `cv_*` data instead.

Header content and header icon are independent: a custom `cv_header_template` keeps ViewSet icon inheritance; set
`cv_icon_header = Icon.NONE` to drop it ([icons.md](icons.md)).

Stable theme-template contexts (modal shell, form frame, table, alert, card, filter panel, card list, breadcrumb,
navbar) are documented in [theming.md](theming.md).

---

## Template tag catalogue

`{% load crud_views %}`. Stable tags (34):

| Group | Tags |
|---|---|
| Page/base | `cv_css`, `cv_js`, `cv_config`, `cv_const_js` (alias of `cv_config`), `cv_data_prefix`, `cv_messages`, `cv_alert`, `cv_breadcrumb`, `cv_navbar`, `cv_navbar_identity`, `cv_navbar_items` |
| Headings | `cv_header`, `cv_paragraph`, `cv_filter_header`, `cv_header_icon`, `cv_heading_icon value location="page" as x`, `cv_heading … endcv_heading` |
| Actions/buttons | `cv_context_actions [obj]`, `cv_context_button key [obj]`, `cv_context_action_form key [obj]`, `cv_button`, `cv_render_button`, `cv_container_layout`, `cv_render_list_action_form action`, `cv_cancel_url [obj]`, `cv_context_url key [obj]`, `cv_card obj`, `cv_card_action_group obj as group` |
| Lists | `cv_pagination` (no args; reads `page_obj`/`paginator`/`is_paginated`, keeps query params except `page`), `cv_querystring` (django-tables2-version-agnostic) |
| Forms | `cv_render_form` |
| Icons/classes | `cv_icon value [css=…]`, `cv_icon_class value location [as x]`, `cv_button_class location slot [mode]` |

Stable filter: `view|cv_context_has_permission:"update"` — ancestor + own permission, **not** action state (a true
result does not mean the action is enabled).

Provisional (used by stock templates; may change in minor releases): `cv_actions_menu`, `cv_card_action`,
`cv_context_action`, `cv_language_selector`, `cv_list_action`, `cv_list_action_form`, `cv_list_action_group`,
`cv_render_card_action`, `cv_render_context_action`, `cv_render_context_button`, `cv_render_filter`,
`cv_render_list_action`, `cv_render_menu_item`, `cv_user_in_group`. `crud_views_formsets` / `cv_x_formset` is
internal. The object-detail library (`{% load crud_views_object_detail %}`) has its own six stable tags
([detail-views.md](detail-views.md)).

`{% cv_button_class location slot [mode] %}` returns the resolved class-table classes for `location:slot`, or
`location:slot:mode` when that key exists (one-step fallback). Class keys: [actions-and-buttons.md](actions-and-buttons.md),
[theming.md](theming.md).

### Removed tags and filters (1.0)

| Removed | Replacement |
|---|---|
| `cv_submit_button`, `cv_cancel_button`, `cv_delete_button` (and their templates) | crispy `Submit`, `Button`, `Reset` from `crud_views.lib.crispy` ([forms-and-formsets.md](forms-and-formsets.md)) |
| `cv_filter_icon`, `cv_header_icon_class`, `cv_filter_icon_class`, `{% include "crud_views/tags/icon.html" %}` | `{% cv_icon "filter" %}` / `{% cv_icon value css="me-2" %}` |
| filters `cv_is_true`, `cv_is_false`, `cv_is_list` (with the unused `crud_views/detail/` templates, #217) | none; use plain `{% if %}` |
| `{% bootstrap_messages %}` (django-bootstrap5 no longer a dependency) | `{% cv_messages %}` |
| `crud_views/shared/config.html` template | none (it had no callers) |

A removed tag or filter left in a template raises `TemplateSyntaxError` (a removed include `TemplateDoesNotExist`)
when the template is rendered, not at `manage.py check`.

---

## Flash messages

*`{% cv_messages %}` since 1.0.0rc1 (#221).*

Create/update/delete/ordered views push a success message from `cv_message_template`; `ActionView` pushes success
or error; bulk forms use `crud_views/snippets/message/bulk.html`. `{% cv_messages %}` renders the queue. It renders
nothing without messages or without `messages` in the context (no messages context processor).

**django-bootstrap5 is no longer installed for you (1.0, #221).** Replace `{% bootstrap_messages %}` with
`{% cv_messages %}`. If you keep `{% bootstrap_css %}` / `{% bootstrap_javascript %}` etc., add `django-bootstrap5` to
your own dependencies and keep `django_bootstrap5` in `INSTALLED_APPS`, else `{% load django_bootstrap5 %}` raises
`TemplateSyntaxError`.

Each message → one dismissible alert:

```html
<div class="alert alert-success alert-dismissible fade show" role="alert">
    <i class="fa-solid fa-circle-check me-2" aria-hidden="true"></i>Created publisher <strong>Penguin</strong>
    <button type="button" class="btn-close" data-cv-alert-dismiss aria-label="Close"></button>
</div>
```

The close button uses `data-cv-alert-dismiss` (not `data-bs-dismiss="alert"`) and needs core `adapters.js` then
`viewset.js` (both from `{% cv_js %}`); with them it closes with or without Bootstrap JS. Without the scripts the X
does nothing; with `viewset.js` but no `adapters.js` each click throws `TypeError`.

| Level | Class key (default) | Icon name |
|---|---|---|
| `DEBUG` | `alert:debug` (`alert alert-secondary`; bootstrap5 used `warning`) | `message-debug` |
| `INFO` | `alert:info` (`alert alert-info`) | `message-info` |
| `SUCCESS` | `alert:success` (`alert alert-success`) | `message-success` |
| `WARNING` | `alert:warning` (`alert alert-warning`) | `message-warning` |
| `ERROR` | `alert:error` (`alert alert-danger`) | `message-error` |

No/unknown level → `info`. `extra_tags` are appended to the class list. Safe strings render unescaped (the package's
own snippets are safe and contain `<strong>`), plain strings are escaped. Switch an icon off with
`CRUD_VIEWS_ICONS = {"message-info": ""}`; `BOOTSTRAP_ICONS` covers all five.

### One alert: `{% cv_alert %}` (since 1.0.0rc1)

```django
{% load crud_views i18n %}
{% cv_alert "error" heading=_("This object cannot be deleted:") items=delete_protection_errors %}
{% cv_alert "info" text=_("Nothing to show yet.") %}
{% cv_alert "warning" body_template="myapp/snippets/quota.html" dismissible=True extra_tags="mb-0" %}
```

Signature: `cv_alert level heading="" text="" items=None body_template=None dismissible=False extra_tags=""`.
`level` ∈ `error|warning|success|info|debug` (else `info`). Body: `body_template` if given, else list body when `items`
is non-empty, else text body. A custom body template sees the **caller's context** (wrap in `{% with %}` to pass
data) plus `alert`. `heading`/`text`/items are escaped unless safe strings, even inside `{% autoescape off %}`.
Python: `crud_views.lib.messages.alert_data(level, heading=…, text=…, items=…, body_template=…, dismissible=…,
extra_tags=…)` and `message_alerts(messages)`.

Templates: `crud_views/tags/alert.html` (the one frame), `crud_views/snippets/alert/text.html`,
`crud_views/snippets/alert/list.html`. **Do not override `crud_views/tags/messages.html`**: since 1.0 its dicts are
`alert_data()` dicts (no `css_class`/`message`), so an old copy silently renders `class="alert alert-"` with an empty
body. Override `tags/alert.html` instead ([theming.md](theming.md)).

---

## Breadcrumbs

`CrudViewBreadcrumbMixin` (`crud_views.lib.breadcrumb`) adds a Bootstrap 5.3 trail following the ViewSet hierarchy:
`[prefix] › (ancestors …) › container › object › action`, e.g.
`Companies › ACME › Departments › Sales › Employees › Jane Doe › Edit`.

```python
from crud_views.lib.breadcrumb import BreadcrumbItem, CrudViewBreadcrumbMixin

class EmployeeDetailView(CrudViewBreadcrumbMixin, DetailViewPermissionRequired):   # mixin FIRST
    cv_viewset = cv_employee
```

Render `{% cv_breadcrumb %}` in the layout (renders nothing for views without the mixin). Host-site prefix:

```python
CRUD_VIEWS_BREADCRUMB_PREFIX = [{"title": "Home", "url_name": "home"}]   # malformed entry → crud_views.E102

class TeamBreadcrumbMixin(CrudViewBreadcrumbMixin):
    def cv_breadcrumb_prefix(self):                       # dynamic, per request
        return super().cv_breadcrumb_prefix() + [BreadcrumbItem(title=self.request.user.team.name, url_name="team-home")]
```

`BreadcrumbItem(title, url_name=None, args=(), kwargs={})` reverses lazily; `title` may be lazy; pass `args` **or**
`kwargs`, not both.

| Member | Default | Notes |
|---|---|---|
| `cv_breadcrumb_key_object` | `"detail"` | view object items link to; typo → `viewset.W270` |
| `cv_breadcrumb_container_label` | `None` | container (list/card) label; set on the container view (also used where it is an ancestor) |
| `cv_breadcrumb_label_template` / `cv_breadcrumb_label_template_code` (since 1.0.0rc1, #271) | `None` | label of the view's **own current-page item** (code wins); unset = short action label. Missing template → `viewset.E111` |
| `cv_get_breadcrumb_label(context)` | short label | classmethod rendering that label |
| `cv_breadcrumb_prefix()` | reads setting | leading items |
| `cv_breadcrumb_object_label(obj)` | `str(obj)` | override for expensive `__str__` |
| `cv_breadcrumb_get()` | — | builds the `Breadcrumb` |

```python
class NoteCreateView(CrudViewBreadcrumbMixin, CreateView):
    cv_viewset = cv_note
    cv_action_short_label_template_code = "New note"   # every button pointing here
    cv_breadcrumb_label_template_code = "Create"       # Notes › Create
```

The label template gets `verbose_name*`, `viewset`, `object` on object views — not `view`/`parent_object`. It has no
effect on the `cv_breadcrumb_key_object` view or the container view.

Behaviour:

- Last item: always `active`, `aria-current="page"`, never a link.
- **Generated link access (1.0):** each generated non-active container/object item is checked (parent gates → own
  permission → state). Denied → kept as a **title-only item** (`url=None`), so no denied URL reaches the stock tag or
  `Breadcrumb.resolve_items()`. Prefix items and the active item are not checked. Hook exceptions propagate.
- Overriding `cv_breadcrumb_get()` without `super()` replaces the builder and its checks (your responsibility);
  `super().cv_breadcrumb_get()` returns already-checked items.
- `get_context_data()` builds `cv_breadcrumb` eagerly (checks run even if the fragment omits the tag); memoized per
  view instance.
- Ancestors are reused from the request guard (zero extra ancestor reads); a tampered parent pk → 404 before labels.
- Classes (since 1.0.0rc1, #393): `breadcrumb:list` (`breadcrumb`), `breadcrumb:item` (`breadcrumb-item`),
  `breadcrumb:item-active` (`active`) in `CRUD_VIEWS_BUTTON_CLASSES` / theme registration — no template copy needed.
- Stable leaf `crud_views/tags/breadcrumb.html` receives only `items` (each `title`, optional `url`).

---

## ViewSet Navigation (`NavBar`)

*Since 1.0.0rc1 (#381, #384); stable.* A per-object section bar (owner identity + links to the owner's views and
direct child ViewSets) kept on owner and descendant pages. Independent of breadcrumbs and context buttons.

```python
from django.utils.translation import gettext_lazy as _
from crud_views.lib.navbar import CrudViewNavBarMixin, NavBar, NavItem

customer_navbar = NavBar(
    viewset="customer",                                   # owner ViewSet name (late-bound string)
    items=[
        NavItem(key="detail", label=_("Details")),
        NavItem(key="notes", label=_("Notes"), icon=""),  # icon="" suppresses
        NavItem(child="order"),                           # direct child: list, else card if list unregistered
        NavItem(child="address", key="directory", label=_("Address directory")),
    ],
)

class CustomerNavbarMixin(CrudViewNavBarMixin):
    cv_navbar = customer_navbar

class CustomerDetail(CustomerNavbarMixin, DetailViewPermissionRequired):   # mixin BEFORE the view base
    cv_viewset = cv_customer

class OrderList(CustomerNavbarMixin, ListViewPermissionRequired):           # descendant page
    cv_viewset = cv_order
```

- `NavBar(viewset, items, template=None)`, `NavItem(key=None, child=None, label=None, icon=None)`: Pydantic,
  **keyword-only**. `items=[]` is valid and renders nothing.
- Owner-ViewSet attachment needs `cv_object=True` (detail/update/delete yes, list/create no). Descendant views may be
  any page; intermediate views need not carry the mixin. `cv_navbar=None` is a no-op. Setting `cv_navbar` **without
  the mixin does nothing and is not diagnosed.**
- Every item targets a registered view with GET. Owner items: object views by `key`. Child items: a **direct** child,
  a view not requiring a child object; an explicit `key` selects exactly that (a denied list never falls back to card).
- Defaults: owner item = short action label + action icon; child item = ViewSet plural name + header icon. Identity =
  owner header icon + `str(owner)` as plain text (labels are escaped; never `|safe`).
- Active: on owner pages the item whose key equals the current view key; on descendants the owner's direct child on
  the ancestry path (Item page highlights Orders). Active links stay clickable, `aria-current="true"`.
- Access: denied or state-disabled items are **hidden**. No items left → whole bar absent. Modals omit it. Visibility
  is not authorization: the destination request is still checked. Lazy: no tag → no navbar work.

Placement: `{% cv_navbar %}` (wrapper = identity above items), or split with `{% cv_navbar_identity %}` and
`{% cv_navbar_items %}` anywhere (don't also place `cv_navbar`, which would duplicate). All share one lazy
`cv_navbar` context value. Templates: `crud_views/tags/navbar.html` (wrapper), `navbar_identity.html`,
`navbar_items.html` — each guards `{% if cv_navbar %}`. `NavBar(template=…)` replaces only the full wrapper for that bar.
Context: `cv_navbar.object/.label/.icon/.items/.template`; `item.label/.icon/.url/.active`.

```django
{# templates/crud_views/tags/navbar.html: one-row layout override #}
{% if cv_navbar %}{% load crud_views %}<div class="d-flex flex-wrap gap-2 mb-3">
  {% cv_navbar_identity %}
  {% cv_navbar_items %}
</div>{% endif %}
```

Class keys (#384): `navbar:wrapper` (`cv-navbar mb-3`), `navbar:identity`
(`cv-navbar-identity mb-2 fw-medium mw-100 text-break`), `navbar:nav` (`nav nav-pills flex-wrap gap-1`),
`navbar:item` (`nav-item mw-100`), `navbar:link` (`nav-link mw-100 text-break`), `navbar:link-active` (`active`).
Owner-as-page-heading layout and class registration: [theming.md](theming.md).

Checks (need `super().checks()` preserved in custom mixins): `viewset.E280` malformed declaration/names, `E281`
invalid attachment, `E282` unknown/unusable destination (POST-only, missing key, non-direct child), `E283` duplicate
owner key/child, `E284` missing custom wrapper template.

---

## Experimental navigation (opt-in)

> **EXPERIMENTAL** (ships in 1.0.0, #423). Not covered by the stable contract: **minor releases may break it** (with
> changelog/migration notes); patches stay compatible. Applies to the Python API, settings, tags, templates, class
> slots, static assets, JS API and check IDs. Use the stable `NavBar` above unless you need named menus/trees.

Enable (same wheel, no extra): `INSTALLED_APPS = [..., "crud_views", "crud_views_experimental"]`. Imports from
`crud_views_experimental.navigation`; tags `{% load crud_views_experimental_navigation %}`.

| Record | Fields (keyword-only) |
|---|---|
| `Navigation` | `items` (required); `viewset=None`, `hide_denied_branches=False`, `template="crud_views_experimental/navigation/navbar.html"`, `node_content_template="crud_views_experimental/navigation/node_content.html"`, `label=None` |
| `NavNode` | `id` (required, unique per navigation); `label`, `icon`, `viewset`, `key`, `obj`, `known_ancestors=()`, `url_name`, `url_args=()`, `url_kwargs`, `url`, `permission`, `children=()`, `metadata_hook`, extra `**attrs` → metadata |
| `NavigationContext` | `request` (real, with `user`); `view=None`, `root=None`, `known_ancestors=()` |
| `ResolvedNavigation` / `ResolvedNode` | result: `nodes`, `label`, … / `id, label, icon, url, active, active_ancestor, current_page, metadata, children` |

```python
from crud_views_experimental.navigation import Navigation, NavigationContext, NavNode

def manager_customers(context):            # synchronous provider; app owns queries and scoping
    from .models import Customer
    qs = Customer.objects.filter(account_manager_id=context.request.user.pk).order_by("name")[:5]
    return [NavNode(id=f"customer:{c.pk}", viewset="customer", key="detail", obj=c) for c in qs]

main = Navigation(items=[
    NavNode(id="help", label="Help", url="/help/"),
    NavNode(id="customers", label="My customers", children=manager_customers),
])
result = main.resolve(NavigationContext(request=request), name="main")   # builds the whole tree, fresh each call
payload = result.to_data()                                                # JSON-safe dicts; no rerun
```

- One destination form per node: CRUD (`viewset` + `key` + `obj` when required + nearest-first `known_ancestors`),
  named URL (`url_name` + args/kwargs, optional Django `permission`), literal `url` (local path or http(s)), or group
  (children + explicit label). CRUD nodes are filtered with `check_link_access`; a denied parent with children
  becomes a URL-free group, denied leaves disappear; `hide_denied_branches=True` prunes the branch.
- Malformed nodes, duplicate IDs, cycles, bad metadata raise `ImproperlyConfigured`; provider errors and
  `NoReverseMatch` propagate. Metadata must be JSON-like (no tuples, models, dates, lazy values).
- Registry: `register_navigation(name, decl)` in `AppConfig.ready()`, `get_navigation(name)`,
  `resolve_navigation(name, context)`. Setting `CRUD_VIEWS_NAVS = {"main": decl_or_dotted_path}` replaces whole
  names at call time. Lookup/resolve only after `django.setup()`.
- Views: `CrudViewNavigationMixin` with `cv_navigations = {"questionnaire": decl, "main": "main"}`;
  `view.cv_resolve_navigation(name)`, `view.cv_get_navigation_context(name)`.
- Flags: `active` (same CRUD entity or exact URL), `active_ancestor` (containing section), `current_page` (exact
  route/args).
- `CRUD_VIEWS_NAVIGATION_DIAGNOSTICS`: `off|log|comment|both` (default `log` when `DEBUG`, else `off`); logger
  `crud_views.experimental.navigation`.
- Checks `experimental_navigation.E001`–`E005` (declaration shape, targets, attachment, templates, diagnostics).

```django
{% load crud_views_experimental_navigation %}
{% resolve_navigation "main" as main %}{% render_navigation main %}
{% resolve_navigation "questionnaire" as tree %}{% render_navigation tree %}
{{ tree.to_data|json_script:"questionnaire-navigation-data" }}
```

Assets are **not** in `{% cv_css %}`/`{% cv_js %}`; include them explicitly where used:
`{% static 'crud_views_experimental/navigation/navigation.css' %}` and
`{% static 'crud_views_experimental/navigation/tree.js' %}` (after `{% cv_js %}`; the stock tree needs
`cv.adapters.collapse` and a Bootstrap-compatible `Collapse`). Templates: `crud_views_experimental/navigation/`
`navbar.html`, `tree.html`, `children.html`, `node_content.html`. 18 class slots
`experimental-navigation-top:*` / `experimental-navigation-tree:*` ([theming.md](theming.md)).

### Migrating pre-1.0 experimental navigation (#425, #430)

No aliases; every path must move:

| Surface | Before | After |
|---|---|---|
| `INSTALLED_APPS` | `"crud_views"` | `"crud_views", "crud_views_experimental"` |
| Python imports | `crud_views.experimental.navigation` | `crud_views_experimental.navigation` |
| Templates / overrides | `crud_views/experimental/navigation/` | `crud_views_experimental/navigation/` |
| Static assets | `crud_views/experimental/navigation/` | `crud_views_experimental/navigation/` |

Also update explicit `Navigation.template` / `node_content_template`, `{% include %}` and `{% static %}` paths. Unchanged:
tag library name `crud_views_experimental_navigation`, settings, class keys, JS API, and the **logger name
`crud_views.experimental.navigation`** (keep it in `LOGGING`). Restart processes, run `collectstatic`, refresh caches.

Stock tree style defaults changed (#430); overrides replace the **whole** slot value, so adopt the new defaults or
deliberately omit the stock utilities:

| Class key | Before | Now |
|---|---|---|
| `experimental-navigation-tree:group` | `fw-medium` | `fw-medium text-decoration-underline` |
| `experimental-navigation-tree:list` | `list-unstyled` | `list-unstyled mb-0` |
| `experimental-navigation-tree:toggle` | `btn btn-outline-secondary` | `btn btn-outline-secondary p-2` |

The tree's CSS now uses `:where(...)`, so theme classes win even when loaded before `navigation.css`; remove old
DOM-specific workaround selectors.
