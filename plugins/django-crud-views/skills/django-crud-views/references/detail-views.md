# Detail views — `DetailView` vs `ObjectDetailView`

The two detail views: core `DetailView` (your own template) and the `crud_views_object_detail` property grid
(`ObjectDetailView`, `cv_property_display`): the property DSL, model mappings, value/choice/help rendering, links,
badges, layout packs, stable IDs, interactive templates and assets, settings and system checks.

**Contents:** [Which view](#which-view) · [DetailView](#detailview--custom-template) ·
[ObjectDetailView](#objectdetailview--property-grid) · [Composition](#composing-with-guardian-polymorphic-and-core) ·
[cv_property_display](#cv_property_display) · [Model mappings](#model-mappings-since-100rc1) ·
[System checks](#system-checks) · [Values, choices, empties](#values-choice-labels-and-empty-values-since-100rc1) ·
[Help text](#help-text-since-100rc1) · [Field types](#field-types) · [Links](#links) · [Badges](#badges) ·
[Layouts and settings](#layout-packs-and-settings) · [Stable IDs](#component-and-group-identity-since-100rc1) ·
[Tabs/accordion and assets](#tabs-accordion-and-assets-since-100rc1) ·
[Template customization](#template-customization) · [Header icon](#header-icon) ·
[Upgrading from 0.x](#upgrading-from-0x)

*Available since 0.4.0; restructured in 0.17.0 (see [migration.md](migration.md)).*

## Which view

| Want | Use | Lives in |
|---|---|---|
| Your own template, full layout control | `DetailViewPermissionRequired` | `crud_views.lib.views` |
| Property grid from `cv_property_display` | `ObjectDetailViewPermissionRequired` | `crud_views_object_detail.lib` |

Both share `cv_key = "detail"` / `cv_path = "detail"`, icons, snippets and context actions. Plain (no permission
check) variants: `DetailView`, `ObjectDetailView`. Guardian: `GuardianDetailViewPermissionRequired`.

## `DetailView` — custom template

```python
from crud_views.lib.views import DetailViewPermissionRequired

class BookDetailView(DetailViewPermissionRequired):
    cv_viewset = cv_book
    template_name = "myapp/book_detail.html"
```

```django
{% extends cv_extends %}
{% block cv_content %}
<h2>{{ object.title }}</h2>
{% endblock cv_content %}
```

Template receives `object`, `view` and `cv_extends`. Extend `cv_extends` and fill `{% block cv_content %}`.

When hand-building links in the template, use `{% cv_context_url "key" as url %}` to get a permission-gated
target URL (`None` when the user has no access or the action is disabled), then gate the markup with
`{% if url %}`. Use `{% cv_context_button "key" %}` when the library should render the full button. For a
POST-only target (`ActionView`, `up` / `down`) that button submits a hidden form: also render
`{% cv_context_action_form "key" %}` outside any `.btn-group` (since 0.29.0; renders nothing for GET, hidden or
disabled actions; the object defaults to the view's object).

Core `DetailView` does not support modals; `ObjectDetailView` sets `cv_modal_supported = True`, so `cv_modal = True` on
the view opens it in the modal (see Modals in [form-views.md](form-views.md)).

## `ObjectDetailView` — property grid

Separate app in the same distribution (vendored since 0.17.0; there is no `django-object-detail` dependency and
no `django_object_detail` app). No migrations, no extra:

```python
INSTALLED_APPS = [..., "crud_views", "crud_views_object_detail", ...]
```

```python
from crud_views_object_detail.lib import ObjectDetailViewPermissionRequired, x

class BookDetailView(ObjectDetailViewPermissionRequired):
    cv_viewset = cv_book
    cv_object_detail_layout = "accordion"   # optional per-view layout pack override

    cv_property_display = [
        {
            "title": "Attributes",
            "id": "attributes",                            # optional stable group key (since 1.0.0rc1)
            "icon": "fas:tag",                             # icon value, never auto-prefixed
            "description": "Core book information",
            "properties": [
                "title",                                   # field / property / method name
                {"path": "isbn", "title": "ISBN"},         # dict form
                x("author__email", title="Author email"),  # x() == PropertyConfig(path=..., ...)
            ],
        },
    ]
```

Public exports of `crud_views_object_detail.lib`: `ObjectDetailView`, `ObjectDetailViewPermissionRequired`,
`ObjectDetailMixin`, `PropertyConfig`, `PropertyGroupConfig`, `LinkConfig`, `BadgeConfig`, `x`.

View attributes (all on `ObjectDetailMixin`):

| Attribute / hook | Default | Meaning |
|---|---|---|
| `cv_property_display` | `None` (fails `E240`) | List of groups, or model-class → group-list mapping |
| `cv_object_detail_layout` | `None` → `CRUD_VIEWS_OBJECT_DETAIL_TEMPLATE_PACK_LAYOUT` | Layout pack for this view |
| `cv_object_detail_show_help_text` | `None` → project setting (since 1.0.0rc1) | Automatic model help on/off |
| `cv_object_detail_id` / `cv_get_object_detail_id()` | `None` (fresh random token) | Stable component token (since 1.0.0rc1) |
| `property_display` (property) | returns `cv_property_display` | Override for request/object-dependent groups |
| `get_object_for_detail()` | `self.object` | Instance the properties resolve against |

Context: `object_detail_groups` (resolved groups), `object_detail_layout`, `object_detail_id`; the content
template is `crud_views_object_detail/view_detail.content.html`.

## Composing with Guardian, polymorphic and core

`ObjectDetailView` and `ObjectDetailViewPermissionRequired` **already include** `ObjectDetailMixin`: subclass
them directly. Prepending the mixin to them gives an inconsistent MRO and fails at Python class creation (an
import-time `TypeError`, before system checks run).

Guardian and polymorphic detail views are template-only by default. Put `ObjectDetailMixin` **first**:

```python
from crud_views_object_detail.lib import ObjectDetailMixin
from crud_views_guardian.lib.views import GuardianDetailViewPermissionRequired
from crud_views_polymorphic.lib import PolymorphicDetailViewPermissionRequired

class BookDetailView(ObjectDetailMixin, GuardianDetailViewPermissionRequired):
    cv_viewset = cv_book            # a GuardianViewSet (crud_views_guardian.lib.viewset)
    cv_property_display = [{"title": "Basic Info", "properties": ["title", "publisher__name"]}]

class VehicleDetailView(ObjectDetailMixin, PolymorphicDetailViewPermissionRequired):
    cv_viewset = cv_vehicle
    cv_property_display = [{"title": "Attributes", "properties": ["name"]}]
```

The same works on core `DetailViewPermissionRequired`.

## `cv_property_display`

A list of **groups**. Each group is a dict or a `PropertyGroupConfig`; raw and typed groups can be mixed in any
order (since 1.0.0rc1, typed group identity is preserved).

| Group key | Meaning |
|---|---|
| `title` | Heading (required; lazy strings fine) |
| `id` | Optional stable key `[A-Za-z][A-Za-z0-9_-]*`, unique per component (since 1.0.0rc1) |
| `description` | Subtitle / help text |
| `icon` | Icon value: `prefix:name` (`fas:user`, `bi:book`), semantic name from `CRUD_VIEWS_ICONS`, or raw CSS class. Not auto-prefixed; `None` = no icon ([icons.md](icons.md)) |
| `properties` | List of strings, dicts or `PropertyConfig` / `x()` |

| `PropertyConfig` field | Meaning |
|---|---|
| `path` | Field/attribute/method name or `__` path (required) |
| `title` | Label override (default: field `verbose_name`) |
| `detail` | `None` inherit, `True` force model help, `False`/`""` suppress, text = explicit help ([Help text](#help-text-since-100rc1)) |
| `type` | Override the detected type (`"date"`, `"boolean"`, ...) |
| `template` | Custom value template path |
| `link` | `LinkConfig` or URL-name string ([Links](#links)) |
| `badge` | `BadgeConfig` or color string ([Badges](#badges)) |
| `choices_display` | `True` (default) shows choice labels; `False` keeps stored codes (since 1.0.0rc1) |

Paths: `"title"`, `"author__name"` (FK), `"author__country__code"` (multi-hop), `"tags"` (M2M / reverse FK,
renders all related objects), `"get_absolute_url"` (method or property).

**View-callable fallback:** if the first path segment is not an attribute/method of the instance, the resolver
calls `view.<path>(instance)`. Rules: the view attribute must be callable (otherwise the value is `None`); if
the path exists on the model, even as `None`, the model wins and the view method never runs. Works in
`ObjectDetailView`/`ObjectDetailMixin` and in `{% render_object_detail %}` inside a CBV template (`view` in
context).

```python
class AuthorDetailView(ObjectDetailViewPermissionRequired):
    cv_viewset = cv_author
    cv_property_display = [{"title": "Author", "properties": ["first_name", x("book_count", title="Books")]}]

    def book_count(self, instance):
        return instance.book_set.count()
```

`detail` text renders inline in most layout packs; `card-rows` shows it as a tooltip on an info icon,
initialised by the bundled `crud_views/js/tooltip.js` (via `{% cv_js %}`, needs Bootstrap's JS; since 0.23.0).

## Model mappings (since 1.0.0rc1)

`cv_property_display` may be a mapping of **exact Django model classes to group lists** (#326):

```python
COMMON_GROUP = {"title": "Vehicle", "properties": ["name"]}

class VehicleDetailView(ObjectDetailMixin, PolymorphicDetailViewPermissionRequired):
    cv_viewset = cv_vehicle
    cv_property_display = {
        Car: [COMMON_GROUP, {"title": "Car", "properties": ["doors"]}],
        Truck: [COMMON_GROUP, {"title": "Truck", "properties": ["payload_tons"]}],
    }
```

- Selection is exactly `type(self.object)`: no MRO/superclass search, no default key, no subtype discovery.
  A base-model or proxy instance needs its own entry.
- A missing entry raises `ImproperlyConfigured` at request time:
  `myapp.views.VehicleDetailView.cv_property_display has no entry for myapp.Truck`.
- `{}` is valid but matches nothing at runtime; `{Car: []}` and `[]` render no groups; `None` fails `E240`.
- Works for ordinary models without django-polymorphic; adds no queries for selection.
- `{% render_object_detail ... property_display=... %}` accepts only a **list**, never a mapping.
- For groups that depend on the request/object (not just the model), override the `property_display` property;
  it may return a list or a mapping. Checks only inspect the declared class attribute, so test each branch.

```python
@property
def property_display(self):
    if self.request.user.is_staff:
        return [{"title": "Staff view", "properties": ["name", "pk"]}]
    return self.cv_property_display
```

## System checks

Structural startup checks on the declared class attribute (every mapping entry included; no objects loaded,
paths not resolved):

| ID | Checks |
|---|---|
| `viewset.E240` | `cv_property_display` declared and not `None` |
| `viewset.E241` | Outer value is a list or mapping; each mapped value is a list |
| `viewset.E242` | Raw group is a dict with `title` |
| `viewset.E243` | Raw group is a dict with `properties` |
| `viewset.E244` | Raw group's `properties` is a list |
| `viewset.E245` | Each property is a string, dict or `PropertyConfig` |
| `viewset.W246` | Group `icon` has no unregistered `prefix:` (since 0.30.0) |
| `viewset.E247` | Each mapping key is a Django model class (since 1.0.0rc1) |

Mapped messages carry locations like `cv_property_display[myapp.Truck][1]['properties'][0]`. Invalid group `id`
or component tokens, and typed `PropertyConfig` mistakes, fail as Pydantic/`ValueError` when the config is built
or rendered, not as checks. A **bare icon name** (`"icon": "truck"`) is not flagged by anything: it is a raw
class and renders an invisible `<i class="truck">`.

## Values, choice labels and empty values (since 1.0.0rc1)

Defaults changed in 1.0 (#327); no data migration needed:

- **Choice labels.** Scalar string/integer/boolean fields with `choices` show `get_FIELD_display()` labels, also
  at the end of single-object FK/O2O paths (`"customer__status"`). Setting `type` does **not** disable it;
  per property use `x("process", choices_display=False)` (or the dict key). There is no project/view switch.
  Collections (M2M, reverse FK) are never label-mapped; terminal FK/O2O fields keep relation rendering;
  methods, properties and view callables are unaffected. An absent owner on a supported scalar choice path
  displays empty.
- **Empty marker.** Stock `char`, `text` and `default` leaves render a muted em dash for exact `None` **and**
  `""`. `0`, `False` and whitespace-only strings are values. Rows, labels and explicit detail always render.
  Badges, relations and collections keep their own empty handling.
- **Raw vs display.** `ResolvedProperty.value` / template `value` stay raw (used by custom templates, badge
  maps/functions and links). `prop.choice_label` is the separate label (`None` = no label result). Value
  templates also get `display_value` = `choice_label` if not `None`, else raw `value`.
- **Dispatch order** for a value: resolved badge → explicit `template=` → choice text (pack `char.html`, then pack
  `default.html`, then stock `char.html`) → ordinary type template.
- Choice labels are translated in the language active at resolution; lazy `title`/`detail` text follows the
  rendering language.

## Help text (since 1.0.0rc1)

Automatic model `help_text` is **hidden by default** now. Precedence, property first:

| Property `detail` | Result |
|---|---|
| omitted / `None` | inherit view `cv_object_detail_show_help_text` → `CRUD_VIEWS_OBJECT_DETAIL_SHOW_HELP_TEXT` → `False` |
| `True` | terminal field's `help_text` (nothing if absent) |
| `False` or `""` | suppressed regardless of policy |
| non-empty string / lazy string | that text regardless of policy (`"False"` is text) |

```python
CRUD_VIEWS_OBJECT_DETAIL_SHOW_HELP_TEXT = True      # restore project-wide (Python bool only)

class BookDetailView(ObjectDetailViewPermissionRequired):
    cv_viewset = cv_book
    cv_object_detail_show_help_text = True          # or False; None inherits
    cv_property_display = [{"title": "Book", "properties": ["title", "publisher__name"]}]
```

Only the **terminal** field supplies automatic help (`customer__country` uses `country`'s help; intermediate
relation help is no longer a fallback). Computed values have none. Raw `render_object_detail` tags use the context
`view`, else project policy. The setting is read once into a cached singleton: tests that change it must replace
`crud_views_object_detail.lib.conf.crud_views_object_detail_settings` and the same name in
`crud_views_object_detail.templatetags.crud_views_object_detail` with a fresh `CrudViewsObjectDetailSettings()`
(internal, test-only recipe).

## Field types

| Type | Django fields |
|---|---|
| `char` | `CharField`, `SlugField`, `URLField`, `EmailField` |
| `text` | `TextField` (newlines per `CRUD_VIEWS_OBJECT_DETAIL_PROPERTY_TEXT_NEWLINE`) |
| `boolean` | `BooleanField`, `NullBooleanField` |
| `datetime` / `date` | `DateTimeField` / `DateField` |
| `integer` | all integer and auto fields |
| `float` | `FloatField`, `DecimalField` |
| `foreignkey` | `ForeignKey`, `OneToOneField`, `OneToOneRel` |
| `manytomany` | `ManyToManyField`, `ManyToManyRel`, `ManyToOneRel` |
| `default` | methods, properties, anything unrecognised |

Value templates: `crud_views_object_detail/types/<pack>/<type>.html` (also `badge.html`, `timestamp.html`),
falling back to the pack's `default.html`, then `types/default/default.html`.

## Links

```python
from crud_views_object_detail.lib import x, LinkConfig

x("author", link="author-detail"),                                    # reverse(url, kwargs={"pk": value.pk})
x("author", link=LinkConfig(url="author-detail", args=["pk"])),      # attribute names on the value
x("author", link=LinkConfig(url="author-detail", kwargs={"slug": "slug"})),
```

`args`/`kwargs` values are **attribute names looked up on the resolved value** (not dotted paths, not
templates). The string shorthand only links when the value is a model instance. No link renders (silently) when
the value is `None`, the property is a collection, or `reverse()` raises `NoReverseMatch`/`AttributeError`.
URL names are the ViewSet's `"<name>-<key>"` (e.g. `author-detail`), prefixed `"<app>:"` when the ViewSet
sets `app`. Links are not permission-checked.

## Badges

```python
from crud_views_object_detail.lib import x, BadgeConfig

x("status", badge="primary"),                                         # BadgeConfig(color="primary")
x("status", badge=BadgeConfig(color_map={"active": "success", "inactive": "secondary"})),
x("priority", badge=BadgeConfig(color_fn=lambda v: "danger" if v > 8 else "warning")),
x("status", badge=BadgeConfig(color_map={"A": "success"}, label_map={"A": "Active"})),
x("category", badge=BadgeConfig(color="info", pill=True)),
```

`BadgeConfig` fields: `color`, `color_map`, `color_fn`, `label_map`, `pill` (default `False`).

- Color resolution: `color_fn` → non-empty `color_map` → `color`. An empty map falls through to `color`. A
  missing key in a non-empty map, or `color_fn` returning `None`, means **no badge**: the ordinary value
  template renders. A `None` value skips `color_fn`. `color_fn` runs once per resolution.
- Maps and functions receive the **stored** value (choice code, not label). A truthy `label_map` result wins over
  the choice label, even with `choices_display=False`; an empty label falls back to `display_value`.
- A resolved badge beats the property's `template=`; customize `types/<pack>/badge.html` instead.
- Color names pass through unchanged (theme-owned names allowed). Stock output: `text-bg-{color}` plus
  `rounded-pill`.

Badge template context (`prop` fields): `badge_color` (resolved name or `None`) and `badge_pill` (since
1.0.0rc1, for native themes that should not parse Bootstrap classes), `badge_css`, `badge_label`, `value`,
`choice_label`; plus `value` and `display_value`. Copied badge templates must keep the raw `value is None` guard
(em dash) and the truthy `prop.badge_label` override, then fall back to `display_value`; do not apply the text
empty-string marker to badges. Native-theme recipe
(`CRUD_VIEWS_OBJECT_DETAIL_TEMPLATE_PACK_TYPES = "native"`, file `crud_views_object_detail/types/native/badge.html`):

```django
{% load l10n %}{% if value is None %}<span class="text-body-tertiary">&mdash;</span>{% else %}<span class="status{% if prop.badge_color == 'brand-custom' %} status-brand{% endif %}{% if prop.badge_pill %} status-pill{% endif %}">{% if prop.badge_label %}{{ prop.badge_label }}{% elif prop.choice_label is not None %}{{ display_value|unlocalize }}{% else %}{{ display_value }}{% endif %}</span>{% endif %}
```

## Layout packs and settings

| Pack | Notes |
|---|---|
| `"split-card"` (default) | Group title left, properties right in a card |
| `"accordion"` | Collapsible panels; first group starts open |
| `"tabs-vertical"` | Vertical tabs; needs the tabs asset |
| `"card-rows"` | One card per group; `detail` as tooltip |
| `"striped-rows"` | Alternating rows |
| `"table-inline"` | Label/value table |
| `"list-group-3col"` | Label, value, detail columns |

| Setting | Default | Meaning |
|---|---|---|
| `CRUD_VIEWS_OBJECT_DETAIL_TEMPLATE_PACK_LAYOUT` | `"split-card"` | Default layout pack |
| `CRUD_VIEWS_OBJECT_DETAIL_TEMPLATE_PACK_TYPES` | `"default"` | Value-template pack |
| `CRUD_VIEWS_OBJECT_DETAIL_PROPERTY_TEXT_NEWLINE` | `"linebreaksbr"` | `TextField` newlines: `"linebreaksbr"` or `"linebreaks"` |
| `CRUD_VIEWS_OBJECT_DETAIL_SHOW_HELP_TEXT` | `False` | Automatic terminal model help (since 1.0.0rc1) |

Per view: `cv_object_detail_layout = "accordion"`. Any name works if you supply the templates
(`crud_views_object_detail/layouts/<pack>/group.html` and `property.html`; `object_detail.html` optional, falls
back to `crud_views_object_detail/object_detail.html`).

**Icons:** there are no object-detail icon settings (removed in 0.30.0, `crud_views.E350`). It uses the core
registry names `boolean-true`, `boolean-false`, `property-detail`, `text-icon` (Font Awesome by default). To keep
Bootstrap Icons only here:

```python
from crud_views.lib.icons import BOOTSTRAP_ICONS
CRUD_VIEWS_ICONS = {k: BOOTSTRAP_ICONS[k] for k in ("boolean-true", "boolean-false", "property-detail", "text-icon")}
```

`CRUD_VIEWS_HEADER_LEVEL` (since 1.0.0rc1): group headings render one level below the page header level.

## Component and group identity (since 1.0.0rc1)

Tabs/accordion IDs no longer derive from titles. For stable targets (links, Selenium selectors, scripts):

```python
class AuthorDetailView(ObjectDetailViewPermissionRequired):
    cv_viewset = cv_author
    cv_object_detail_id = "author-page"          # or override cv_get_object_detail_id()
    cv_property_display = [{"id": "bio", "title": "Biography", "properties": ["name"]}]
```

- Component tokens and group `id`s must match `[A-Za-z][A-Za-z0-9_-]*` (no empty, whitespace, non-ASCII or other
  punctuation; non-strings fail); `None` means omitted. Duplicate group ids in one component fail.
- Formula: base `cvod-c{len(C)}-{C}`; component IDs `{base}-root`, `{base}-tabs`, `{base}-content`; group
  `{base}-s{len(G)}-{G}-control` / `-panel`, or positional `{base}-i{index}-control` / `-panel` (zero-based)
  without a group id. Example: `cvod-c11-author-page-s3-bio-panel`.
- Without a component token a fresh `g<uuid hex>` is generated per render: unusable for selectors.
  Positional group targets change when groups are reordered; explicit `id`s survive reorder and translation.
- Duplicate identities inside one template render scope raise `ImproperlyConfigured`. Independently fetched
  responses (modals) and fresh `render_to_string` calls are separate scopes the library cannot check: give
  each component on the assembled page its own token.

Page vs modal identity (`cv_modal` enables modals; the request header decides):

```python
from crud_views.lib.view import cv_is_modal_request

class AuthorIdentityMixin:          # put before the object-detail base
    def cv_get_object_detail_id(self):
        return "author-modal" if cv_is_modal_request(self.request) else "author-page"
```

Raw tag: `{% render_object_detail object groups=object_detail_groups component_id="author-page" %}`.

## Tabs, accordion and assets (since 1.0.0rc1)

- **Accordion:** exactly the first group starts open on every page and fresh modal load (also a standalone
  `render_group`). Opening one closes the previous; users may close all. No configurable initial selection,
  open-all/collapsed mode or persistence: put the most useful group first.
- **Tabs:** first tab and panel are active. Need a Bootstrap-compatible Tab component and
  `crud_views_object_detail/js/tabs.js`, registered by the installed app and emitted by `{% cv_js %}`.
  `cv.initObjectDetailTabs(root=document)` initializes `data-cv-od-tabs` tablists on DOM ready and on
  `cv:modal:loaded` (disposal on `cv:modal:unload`); call it again after inserting markup yourself or when the
  UI library loads late (repeat-safe; it never activates or focuses a tab). Arrow Up/Down wrap and activate,
  Home/End jump. Missing Tab component = no-op.
- **Adapters:** `cv.bootstrapAdapters(namespaceOrProvider)` now also returns `tab`. A complete custom adapter
  map must supply callable `tab.init(el)` and `tab.dispose(el)` (or take the factory's entry).
- **Load order:** core `adapters.js` before the extension; theme wiring and the UI library before
  `tabs.js` (on an already-ready document it initializes immediately; no retry).
- **django-pipeline bundles:** `cv_sources("js")` (keys `None`) includes the extension, but a core-only filter
  `keys=["crud_views"]` silently drops it. Use
  `cv_sources("js", keys=["crud_views", "crud_views_object_detail"])` (from `crud_views.lib.pipeline`). Do not add
  a duplicate direct script. Rebuild bundles together with copied templates. See [assets.md](assets.md).
- Native toggle/target/parent attributes use `{% cv_data_prefix %}` (default `bs`); themes register another
  prefix, which tabs read from `#cv-config`.

## Template customization

Tags (`{% load crud_views_object_detail %}`):

| Tag | Signature |
|---|---|
| `render_object_detail` | `obj, groups=None, property_display=None, layout=None, component_id=None` (`property_display` = raw list, resolved with context `view`) |
| `render_group` | `group, layout=None, presentation=None, component=None` |
| `render_property` | `prop, layout=None` |
| `render_property_value` | `prop` → value template with `prop`, `value`, `display_value`, `od_settings` |

Object template context: `groups`, `layout`, `component` (`component.id`, `.tablist_id`, `.content_id`,
`.groups`). Each `component.groups` entry has `group`, `control_id`, `panel_id`, `selected` (first only). Group
templates get `group`, `layout`, `presentation`, `component`; property templates get `prop` (`path`, `label`,
`value`, `detail`, `type`, `template`, `is_many`, `link_url`, badge fields, `choice_label`). Templates receive
resolved data: never re-resolve model fields or call badge callbacks.

**Copied interactive templates (since 1.0.0rc1, must update):** replace a copied pack's `object_detail.html` and
`group.html` together. Iterate `component.groups` and call
`{% render_group entry.group layout=layout presentation=entry component=component %}`. Triggers and panels read
the same `presentation.selected` (accordion: omit `collapsed` on the button, `aria-expanded="true"`, add `show`
on the panel only when selected). Never derive selection from a `forloop` inside the group template, and do not
add selection to group config. Title-slug selectors and fixed accordion root IDs are obsolete. Title buttons
consume `{% cv_heading_icon group.icon location="group" as icon %}`: `icon.host_class` on the button,
`icon.inline_html` once. Full executable recipes: package docs `object_detail_layout_packs.md` "Copied interactive
templates".

**Copied value leaves (since 1.0.0rc1, must update):** `char.html` / `default.html` body:

```django
{% load l10n %}{% if display_value is None or display_value == "" %}<span class="text-body-tertiary">&mdash;</span>{% elif prop.choice_label is not None %}{{ display_value|unlocalize }}{% else %}{{ display_value }}{% endif %}
```

For `text.html` keep the `od_settings.property_text_newline` branch and apply `linebreaks`/`linebreaksbr` to
`display_value`. Use the exact `is None or == ""` test (not a falsy test), keep autoescaping, and never mark
labels or help safe. `unlocalize` only on the choice branch keeps unknown numeric codes ungrouped.

## Header icon

`cv_icon_header` on a view (since 1.0.0rc1, #329): omitted, `None` or `Icon.VIEWSET_DEFAULT` inherit the
ViewSet's `icon_header`; `""` or `Icon.NONE` **suppress** it (previously `""` inherited); any other value
overrides. `from crud_views.lib.icons import Icon`. `cv_header_template` / `cv_header_template_code` do not
suppress the icon by themselves. A `cv_get_header_icon()` override returning `None` still suppresses dynamically.
In group `icon`, `None` simply means no icon.

## Upgrading from 0.x

- Group icons: `"truck"` → `"fas:truck"` (bare names render invisibly; nothing flags them). Removed
  `CRUD_VIEWS_OBJECT_DETAIL_ICONS_*` / `_NAMED_ICONS` settings fail `crud_views.E350`.
- Choice fields now show labels: add `choices_display=False` where tests or users expect codes.
- Model help is hidden: set `CRUD_VIEWS_OBJECT_DETAIL_SHOW_HELP_TEXT = True` or per-view/property `detail`.
- `""` values now show the em dash; update tests asserting empty cells.
- `cv_icon_header = ""` meant to inherit: change to `None`.
- Copied `object_detail.html`/`group.html`, value leaves and `badge.html`: migrate as above; update selectors to
  the new ID formula; custom adapter maps need `tab.init`/`tab.dispose`; filtered `cv_sources` keys need
  `"crud_views_object_detail"`.
- `ObjectDetailMixin` prepended to `ObjectDetailView*`: remove it (MRO error).
