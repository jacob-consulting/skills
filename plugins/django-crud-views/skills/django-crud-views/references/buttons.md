# Buttons: variants, classes, label modes and form buttons

How a button looks and what markup it gets in 1.0.0rc1: semantic variants, the `location:slot` class table
(`CRUD_VIEWS_BUTTON_CLASSES`, `register_button_classes`, `{% cv_button_class %}`), label modes (`"label"` / `"icon"` /
`"both"`) and how each location resolves them, the crispy form buttons (`Submit` / `Button` / `Reset`, cancel links,
literal text, custom button templates, filter helpers) and the button leaf templates. Which buttons appear where
(context actions, list actions, child/sibling buttons, action menus, hide/disable) is in
[actions-and-buttons.md](actions-and-buttons.md); full theme authoring (template packs, theme registration recipes,
data-attribute prefixes) is in [theming.md](theming.md); icon values and libraries are in [icons.md](icons.md).

## Contents

- [Variants](#variants)
- [The class table](#the-class-table)
- [CRUD_VIEWS_BUTTON_CLASSES and theme registration](#crud_views_button_classes-and-theme-registration)
- [Container structure keys](#container-structure-keys)
- [Other class families](#other-class-families)
- [Label modes](#label-modes)
- [Form buttons](#form-buttons)
- [Cancel links](#cancel-links)
- [Custom form-button templates](#custom-form-button-templates)
- [Filter helper buttons](#filter-helper-buttons)
- [Action button leaves and tags](#action-button-leaves-and-tags)
- [System checks](#system-checks)
- [Migrating from 0.30](#migrating-from-030)

## Variants

(since 1.0.0rc1) Every action button has a semantic variant, a member of `crud_views.lib.view.variant.Variant`:
`primary` (main action), `secondary` (ordinary), `tertiary` (low-key), `danger` (destroys data). The variant comes
from the **target view's** class attribute `cv_action_variant`:

| View | Default `cv_action_variant` |
|---|---|
| `CreateView` (`create`), `PolymorphicCreateSelectView` (`create_select`) | `"primary"` |
| `DeleteView` (`delete`) | `"danger"` |
| every other view | `"secondary"` |

```python
class AuthorDetailView(DetailViewPermissionRequired):
    cv_action_variant = "tertiary"  # every button that targets this view, in every location
```

Per-button overrides: `ContextButton.variant` and `CardAction.variant` (`str | None`, default `None` = the target
view's `cv_action_variant`). Any value outside the four fails `viewset.E209` at startup.

Variants are semantic; the class table decides the look per location. Stock `context` and `list` classes are the
same for all four variants (`btn btn-outline-primary btn-lg` / `btn-xs`); `card` distinguishes primary
(`btn-outline-primary`) from the rest (`btn-outline-secondary`). Guidance (not checked): one `primary` per container
at most; repeated row/card actions stay outlined; keep `variant="primary"` for the lead card action.

## The class table

Every button class string is looked up by a key `location:slot` (module `crud_views.lib.button_classes`). Key grammar:

| Family | Locations | Slot | Accepted shapes |
|---|---|---|---|
| Action variants | `context`, `list`, `card`, `bulk` | `primary`, `secondary`, `tertiary`, `danger` | `location:variant`, `location:variant:mode` |
| Form kinds | `form` | `submit`, `cancel`, `delete`, `filter-submit`, `filter-reset` | `form:kind`, `form:kind:mode` |
| Structural / utility | see below | `container`, `active`, `hidden-label`, `icon-host`, ... | `location:slot` only, never a mode suffix |

`mode` is `icon`, `both` or `label`. **Mode lookup:** `location:slot:mode` is used if that key is *present*, else
`location:slot` (one step). A present mode key set to `None` or `""` gives no classes; it does not fall back. No
default defines a mode key, so `context:primary:icon` etc. are addressable but empty until you set them. Toolbar and
row buttons resolve to `icon` when nothing is configured, so `context:<variant>:icon` / `list:<variant>:icon` restyle
all of them by default.

Invalid keys warn with `crud_views.W362`: `form:submitt:icon` (unknown kind), `form:container:icon` /
`form:primary:icon` (not a form kind), `form:submit:iconn` (unknown mode; the message lists valid modes),
`bulk:toolbar:icon` (mode suffix on a utility slot).

**Button-related defaults:**

| Key | Default |
|---|---|
| `context:{primary,secondary,tertiary,danger}` | `btn btn-outline-primary btn-lg` |
| `list:{primary,secondary,tertiary,danger}` | `btn btn-outline-primary btn-xs` |
| `card:primary` | `btn btn-outline-primary btn-sm` |
| `card:{secondary,tertiary,danger}` | `btn btn-outline-secondary btn-sm` |
| `bulk:{primary,secondary,tertiary,danger}` | `btn btn-primary` (all filled, deliberately identical) |
| `context:container` / `list:container` / `card:container` | `btn-group btn-group-lg` / `btn-group btn-group-xs` / `d-flex gap-2` |
| `context:menu-toggle` / `list:menu-toggle` / `card:menu-toggle` | `btn btn-outline-primary btn-lg` / `... btn-xs` / `btn btn-outline-secondary btn-sm` |
| `context:menu-wrapper` / `list:menu-wrapper` / `card:menu-wrapper` | `btn-group` / `btn-group` / `dropdown` |
| `menu:item` / `menu:active` | `dropdown-item` / `active` |
| `form:submit` / `form:delete` / `form:filter-submit` | `btn btn-primary` |
| `form:cancel` / `form:filter-reset` | `btn btn-secondary` |
| `form:actions` / `form:filter-actions` | `""` (classes added to the `FormActions` wrapper of package forms / the filter) |
| `form:cancel-tag` | `"button"` (element selector, not classes; see [Cancel links](#cancel-links)) |
| `context:active` / `list:active` / `card:active` | `active` (button pointing at the current page) |
| `card:flex` | `flex-grow-1` (stretched card action) |
| `{context,list,card,form}:hidden-label` | `visually-hidden` (screen-reader text of icon-only buttons) |
| `pagination:hidden-label` | `visually-hidden` (prev/next arrows, table and card pagination) |
| `{context,list,card,menu,form}:icon-host` | `{name_class}` (format string for host-placed icons, see [icons.md](icons.md)) |
| `formset:control` / `formset:control-danger` / `formset:container` | `btn btn-light` / `btn btn-danger` / `btn-group` |
| `card-order:toggle` / `card-order:container` / `card-order:active` | `btn btn-outline-secondary` / `btn-group btn-group-sm` / `active` |
| `language:toggle` | `btn btn-outline-secondary` |
| `object-detail:property-detail` | `btn btn-link p-0 ms-1 align-baseline text-muted` |

The table holds only classes. Markup that makes a button work (element, `href`, `type`, `disabled`, `data-cv-*`,
`aria-*`, `cv-key`, `dropdown-toggle`) stays in templates. Exceptions that are values rather than classes:
`form:cancel-tag`, `*:container-tag`, `*:container-label`, `*:container-list`, `*:container-single`. Another CSS
framework registers its own words (`is-active`, `is-sr-only`) on `*:active` / `*:hidden-label` instead of overriding
leaves. `None` on a `hidden-label` key makes the label visible; set your framework's sr-only class instead.

`formsets/control.html` writes `formset:control` / `formset:control-danger` into `data-cv-class` /
`data-cv-class-danger` of the delete toggle; `formset.js` swaps them. An override of that template without these
attributes no longer recolours the toggle.

## CRUD_VIEWS_BUTTON_CLASSES and theme registration

(since 1.0.0rc1) Project setting, `dict[str, str | None]`, merged **per key** over defaults and theme registrations;
list only what you change:

```python
# settings.py
CRUD_VIEWS_BUTTON_CLASSES = {
    "form:filter-reset": "btn btn-outline-secondary",   # replaces CRUD_VIEWS_FILTER_RESET_BUTTON_CSS_CLASS
    "card:primary": "btn btn-outline-success btn-sm",
    "list:danger": "btn btn-outline-danger btn-xs",
    "context:primary:both": "btn btn-primary btn-lg",   # only toolbar primaries shown with icon + text
    "form:cancel": None,                                # no classes at all
}
```

- `None` or `""` switches a key's classes off. Any other non-str value (including `gettext_lazy`) is
  `crud_views.E361` and renders nothing.
- `CRUD_VIEWS_FILTER_RESET_BUTTON_CSS_CLASS` is removed; while defined, `crud_views.E360` fails startup.
- Precedence: `core defaults + installed-app defaults + theme registrations + CRUD_VIEWS_BUTTON_CLASSES`, later wins
  per key. Two themes registering one key: the later `ready()` (later in `INSTALLED_APPS`) wins.
- **Layers merge per key before the mode fallback.** Key specificity beats layer order: if a theme registers
  `card:tertiary:icon`, a project `"card:tertiary": ...` recolours labelled tertiary card buttons but *not* the
  icon-only ones; override `card:tertiary:icon` too.

Theme registration (from `AppConfig.ready()`; details in [theming.md](theming.md)):

```python
# mytheme/apps.py
class MyThemeConfig(AppConfig):
    name = "mytheme"

    def ready(self):
        from crud_views.lib.button_classes import register_button_classes

        register_button_classes({
            "context:primary": "button is-primary",
            "context:primary:icon": "button is-primary is-square",
            "context:active": "is-active",
            "context:hidden-label": "is-sr-only",
            "form:submit": "button is-primary",
        })
```

Python API (stable), `crud_views.lib.button_classes`:

| Function | Behavior |
|---|---|
| `register_button_classes(classes: dict)` | registers theme values, resets the resolved cache |
| `get_button_classes()` | resolved, cached dict; do not mutate |
| `get_button_class(location, slot, mode=None) -> str` | one resolved string; `location:slot:mode` when `mode` given and present; `""` for `None`, unknown key or non-str |
| `FORM_KINDS` | `frozenset({"submit", "cancel", "delete", "filter-submit", "filter-reset"})` |

App defaults (`AppConfig.crud_views_button_class_defaults`) are static declarations for extension apps; collisions
with core or another app's defaults are rejected. Override through `register_button_classes()`.

**Template tag** `{% cv_button_class location slot [mode] %}` (in `{% load crud_views %}` and
`{% load crud_views_object_detail %}`) prints one resolved key, autoescaped. Use it in your own templates instead
of literal classes so they follow the theme:

```django
{% load crud_views %}
<a href="{{ url }}" class="{% cv_button_class 'context' 'primary' %}">...</a>
<a href="{{ url }}" class="{% cv_button_class cv_location cv_variant cv_label_mode %}">...</a>
```

A literal class in a `ContextButton.template_code` keeps working; it is just not themed.

## Container structure keys

Per container location (`context`, `list`, `card`). None accepts a mode suffix.

| Key | Default | Meaning |
|---|---|---|
| `<loc>:container` | see table above | class of the outer element |
| `<loc>:container-tag` | `"fieldset"` (`context`, `list`), `"div"` (`card`) | element; `None` / `""` / non-str renders `div` |
| `<loc>:container-label` | `"Actions"` (`context`, `list`, translated at render), `None` (`card`) | `aria-label`; `None` / `""` renders none |
| `<loc>:container-list` | `None` | `None`: buttons are direct children. A str: buttons sit in `<ul class="...">` (`""` = `<ul>` without class) |
| `<loc>:container-item` | `""` | class of each `<li>`; read only when `container-list` is a str |
| `<loc>:container-single` | `"container"` | `"bare"`: a single rendered item renders alone, no container, no list. Other values: `crud_views.E364` |

- A custom `container-label` is translated when your catalogue has it: mark it `gettext_noop("...")`. A
  `gettext_lazy` value is not a str and fails `crud_views.E361`.
- When switching a location to `div`, also set its label to `None` (`aria-label` on a plain `div` names nothing):
  `CRUD_VIEWS_BUTTON_CLASSES = {"list:container-tag": "div", "list:container-label": None}`.
- "Single" counts *rendered* items: hidden inaccessible actions don't count; one inline button plus the `⋯` menu
  are two items. A group whose only item is the menu renders the menu bare. A group with no items renders nothing.
  A bare item has no `cv-<location>-container` attribute.
- The `<li>` comes from the container leaf, so `{% cv_context_button %}` on its own never gets one.

## Other class families

The same table (same precedence, same `None`/`""` suppression, no mode suffix) also styles non-button parts. Theme
recipes for them are in [theming.md](theming.md); listed here so W362 warnings make sense:

- Cards: `card:root` (`card mb-3`), `card:body` (`card-body`), `card:title` (`card-title`).
- Alerts (`tags/alert.html`): `alert:error|warning|success|info|debug` (`alert alert-danger` ... `alert alert-secondary`),
  `alert:dismissible` (`alert-dismissible fade show`), `alert:close` (`btn-close`).
- Headings: `heading:size-1` ... `heading:size-6` (`h1` ... `h6`), `heading:icon-host` (`{name_class}`),
  `heading:icon-inline` (`me-2`), `heading-page:icon-inline` / `heading-modal:icon-inline` (`""`); optional
  `heading-page|heading-modal|heading-group:icon-host|icon-inline`.
- Legends: `conditional:legend`, `formset:legend` (both `""`).
- Numbered columns: `form:column-1` ... `form:column-12` (`col-md-N`), read by `Column1` ... `Column12` from
  `crud_views.lib.crispy` at every render; value replaces the whole string (`"col-12 col-lg-6"`); `css_class=` extras
  are appended; `None`/`""` drops the width classes but keeps extras.
- Breadcrumbs: `breadcrumb:list` (`breadcrumb`), `breadcrumb:item` (`breadcrumb-item`), `breadcrumb:item-active` (`active`).
- ViewSet navigation: `navbar:wrapper|identity|nav|item|link|link-active`.
- Bulk selection utilities: `bulk:toolbar|controls|select-all|checkbox|actions|card-cell|card-select`.
- Manage diagnostics: 20 `manage:badge-*`, `manage:row-default`, `manage:help`, `manage:trace-*` keys.
- Workflow (only with `crud_views_workflow` installed, else W362): `workflow:badge-<colour>` (any single colour
  segment, e.g. `workflow:badge-purple`), `workflow:transition-{primary,...,dark}`, `workflow:history-wrapper|table`.
  Unsupported transition variants use `form:submit:label`.
- Experimental navigation (only with `crud_views_experimental`): `experimental-navigation-top:*`,
  `experimental-navigation-tree:*` (experimental tier).

Inventory: 142 stable core keys; +18 with workflow; +18 with experimental.

## Label modes

(since 1.0.0rc1, replacing `no_label` / `cv_label_visible`) A button shows `"label"` (text only), `"icon"` (icon,
visually hidden label, `title` + tooltip) or `"both"` (icon and visible text, no `title`/tooltip). Inline buttons only:
items folded into the `⋯` menu always show icon + short label and never get a title.

### Knobs

| Knob | Type | Merge | Keys |
|---|---|---|---|
| `CRUD_VIEWS_LABEL_MODE_DEFAULTS` (setting) | `dict[str, str]` | merged per location over theme, then package | `context`, `list`, `card`, `form`, `bulk` |
| `CRUD_VIEWS_CONTEXT_ACTIONS_LABEL_MODE` / `CRUD_VIEWS_LIST_ACTIONS_LABEL_MODE` (settings) | dict, default `{}` | replaced whole by ViewSet / view maps | action key |
| `CRUD_VIEWS_FORM_ACTIONS_LABEL_MODE` (setting) | dict, default `{}` | replaced whole; also used by forms without a crud_views owner | form kind |
| `ViewSet(context_actions_label_mode=, list_actions_label_mode=, form_actions_label_mode=)` | dict or `None` | replaces the setting whole; `None` inherits, `{}` = empty map | key / kind |
| `cv_context_actions_label_mode`, `cv_list_actions_label_mode`, `cv_form_actions_label_mode` (view) | dict or `None` | replaces ViewSet and setting whole | key / kind |
| `cv_context_action_label_mode` (target view; singular) | `str \| None` | scalar | - |
| `ContextButton.label_mode`, `CardAction.label_mode` | `str \| None` | scalar | - |
| `cv_card_actions_label_mode` (card view) | `str \| None` | scalar; `None` = the `card` floor | - |

Package floors (`crud_views.lib.view.label_mode.LABEL_MODE_DEFAULTS`, a read-only `MappingProxyType`):
`{"context": "icon", "list": "icon", "card": "both", "form": "label", "bulk": "both"}`.

Map keys are the configured action keys as written in `cv_context_actions` / `cv_list_actions` (`"home"`, not its
target `"list"`). Form maps are keyed by form kind: `submit`, `cancel`, `delete`, `filter-submit`, `filter-reset`.

**Plural vs singular, one letter apart:** `cv_context_actions_label_mode` is a dict on the page that *shows* the
toolbar ("on my toolbar, key X looks like this"); `cv_context_action_label_mode` is a str on the view a button
*opens* ("wherever a toolbar points at me, I look like this"). Neither is an alias of the other.

```python
# settings.py
CRUD_VIEWS_LABEL_MODE_DEFAULTS = {"card": "label"}            # 0.29-style label-only cards everywhere
CRUD_VIEWS_LABEL_MODE_DEFAULTS = {"context": "both"}          # icon + text on undecided toolbar buttons
CRUD_VIEWS_FORM_ACTIONS_LABEL_MODE = {"submit": "both", "cancel": "icon"}


class AuthorListView(ListViewTableMixin, ListViewPermissionRequired):
    cv_viewset = cv_author
    cv_context_actions_label_mode = {"create": "both"}       # rest follows the floor


class ProjectUpdateView(UpdateViewPermissionRequired):
    cv_context_action_label_mode = "label"  # text in any toolbar; table rows stay icon-only


class AuthorCreateView(CrispyViewMixin, CreateViewPermissionRequired):
    form_class = AuthorForm
    cv_viewset = cv_author
    cv_form_actions_label_mode = {"submit": "both"}           # Save with icon; cancel follows "form" floor
```

### Resolution per location (first step that gives a mode wins)

**Context toolbar** (and `{% cv_context_button %}`):
1. rendering view's own `cv_context_actions_label_mode`, if it names the key;
2. the key's `ContextButton.label_mode`, if not `None`;
3. the map selected whole from view `cv_context_actions_label_mode` → `ViewSet.context_actions_label_mode` →
   `CRUD_VIEWS_CONTEXT_ACTIONS_LABEL_MODE` (first not `None`), if it names the key;
4. target view's `cv_context_action_label_mode` (also for `home`, `parent`, `ChildContextButton`,
   `SiblingContextButton`, across ViewSets);
5. `default_label_mode("context")`.

The filter toggle follows its key's resolved mode but has no target view (no step 4).

**List rows:** 1. the map selected from `cv_list_actions_label_mode` → `ViewSet.list_actions_label_mode` →
`CRUD_VIEWS_LIST_ACTIONS_LABEL_MODE`, if it names the key; 2. `default_label_mode("list")`. Rows never read
`ContextButton.label_mode` or the target view's `cv_context_action_label_mode`.

**Cards:** 1. `CardAction.label_mode`; 2. the card view's own instance `cv_card_actions_label_mode` if not `None`
(an explicit instance `None`, e.g. via `as_view(cv_card_actions_label_mode=None)`, jumps to step 3, bypassing the
class value), else the class attribute; 3. `default_label_mode("card")`. An empty card label forces `"icon"`.
`CardListView.cv_get_card_actions_label_mode()` (classmethod) returns the class-level result; read one action's
effective mode from `cv_label_mode` in `cv_get_card_action_data()`.

**Form buttons** (crispy buttons in a layout): first the **owner** is selected, the first non-`None` of: the form's
`cv_view` (set by `CrispyFormMixin`, never an enclosing form's), the `view` of the current `{% crispy %}` helper (the
filter helper), the page's `view` in the template context. For a `CrudView` owner: 1. the map selected from
`cv_form_actions_label_mode` → `ViewSet.form_actions_label_mode` → `CRUD_VIEWS_FORM_ACTIONS_LABEL_MODE`, if it names
the kind; 2. `default_label_mode("form")`. A kind the selected map omits reads the floor directly, never a lower
map. A non-crud_views owner (plain Django view) or no owner uses the setting map, then the floor. The owner answers
through `cv_get_action_label_mode("form", kind)`, so overriding it or `cv_get_form_actions_label_mode()` works.
Buttons added via `helper.add_input()` have no label mode at all.

**Bulk toolbar:** `default_label_mode("bulk")` (default `"both"`), falling back to `"label"` when the icon is unavailable.

### Python API

- `crud_views.lib.view.label_mode.default_label_mode(location)` → floor for one location: setting entry, else theme
  registration, else package default. Reads the setting on every call. Unknown location raises `ValueError`.
- `crud_views.lib.view.label_mode.register_label_mode_defaults(defaults: dict)` → theme floors, merged per location,
  later calls win, invalid input raises `ValueError` before any change. Call from a theme's `ready()`; see
  [theming.md](theming.md).
- View getters: `cv_get_context_actions_label_mode()`, `cv_get_list_actions_label_mode()`,
  `cv_get_form_actions_label_mode()` (selected dict), `cv_get_action_label_mode(location, key)` with location
  `"context"`, `"list"` or `"form"`.

### Timing, strictness and testing

- `CRUD_VIEWS_LABEL_MODE_DEFAULTS` is read on every call: `override_settings` works.
- The three `*_ACTIONS_LABEL_MODE` maps are read **once at startup** into `crud_views.lib.settings.crud_views_settings`.
  `override_settings` of them does nothing; use `monkeypatch.setattr(crud_views_settings, ...)` or test settings.
- Invalid defaults/mode at render: `ValueError` under `CRUD_VIEWS_STRICT` (default `DEBUG`), else one warning per
  location/value and fallback to theme, then package default. Unknown keys are ignored at render.
- **An `"icon"` button needs an icon.** Toolbar/row/card/form buttons in `"icon"` mode with an empty or unavailable
  icon raise `ValueError` under `CRUD_VIEWS_STRICT`, else log a warning and render as `"label"`. pytest-django runs
  with `DEBUG=False`: set `CRUD_VIEWS_STRICT = True` in test settings. `viewset.W292` reports cases visible at startup.
- Class keys follow the resolved mode: style modes apart with `context:primary:both`, `form:submit:icon`, etc.

### Tooltips (since 1.0.0rc1)

Context/list icon-only buttons now use the **short** caption as `title` (`cv_title`), with full-caption fallback; the
hidden `cv_label` stays the full caption. Visible modes (and missing-icon fallbacks) get no generated title/tooltip.
Menu items never get automatic titles. Cards keep caption precedence: explicit `label`, short, full, key.

## Form buttons

(since 1.0.0rc1) `crud_views.lib.crispy` exports `Submit`, `Button`, `Reset`: drop-in subclasses of crispy's layout
objects that take classes from the table.

| Class | Default `slot` | Native `type` |
|---|---|---|
| `Submit` | `form:submit` | `submit` |
| `Button` | `form:cancel` | `button` |
| `Reset` | `form:filter-reset` | `reset` |

Signature: `Submit(name, value, *, slot=None, icon=<kind icon>, tag=None, css_id=..., css_class=..., template=..., **attrs)`.

- `slot="form:<kind>"` picks the kind (`Submit("delete", "Delete", slot="form:delete")`). **The kind, not the
  submitted name, decides classes, icon and label mode** (cancel and filter reset both submit `name="reset"`).
- In a layout, a slot that is not `form:<one of the five kinds>` (`"formset:control"`, `"form:primary"`) raises
  `ValueError` at render. There are no other kinds or variants; restyle with `css_class` or a `form:<kind>[:<mode>]` key.
- `icon=` overrides the icon (`None`/`""` = none). Default icon per kind: `submit`→`save`, `cancel`→`cancel`,
  `delete`→`delete`, `filter-submit`→`filter`, `filter-reset`→`filter-reset`. Form attributes:
  `CrispyFormMixin.submit_icon = "save"`, `CrispyDeleteForm.delete_icon = "delete"` (workflow form: `"workflow"`);
  an `icon` in `get_submit_button_kwargs()` wins over the attribute. See [icons.md](icons.md).

**Where it is placed decides how it renders:**

- **In a layout** (`Layout(...)`, typically in `FormActions`): one `<button>` (or cancel `<a>`) via the leaf
  `crud_views/tags/button/form.html`, with resolved label mode, icon and `form:<kind>:<mode>` classes. All package
  forms do this: `CrispyFormMixin` (create/update/custom), `CrispyDeleteForm`, the workflow form and the list filter.
- **Via `helper.add_input()`**: stays a crispy input rendered by the pack's `inputs.html`, old `<input>` markup, only
  `form:<kind>` classes, no label mode, no icon, slot not checked, never a link. Move it into a layout `FormActions`
  to get the leaf.

Markup: `<button type="submit" name="submit" value="Create" id="submit-id-submit" class="btn btn-primary"><span>Create</span></button>`
(was `<input type="submit" ...>`). Names, values, ids, classes and `data-cv-cancel-url` are unchanged; the filter's
`filter-button` / `filter-button-reset` ids too. A click posts `name=value` as before.

### Hooks on CrispyFormMixin / CrispyDeleteForm

```python
from crud_views.lib.crispy import CrispyModelForm


class AuthorForm(CrispyModelForm):
    submit_label = _("Create author")    # default _("Save")
    submit_icon = "fas:user-plus"

    class Meta:
        model = Author
        fields = ["first_name", "last_name"]

    def get_layout_fields(self):
        return Row(Column6("first_name"), Column6("last_name"))

    def get_submit_button_kwargs(self) -> dict:
        # labels are literal text: compute dynamic ones here, not as "{{ ... }}"
        return {**super().get_submit_button_kwargs(), "value": f"Save for {self.cv_view.request.user}"}
```

| Hook | Returns |
|---|---|
| `get_submit_button_kwargs()` / `get_submit_button()` | `{"name": "submit", "value": submit_label}` / `Submit` |
| `get_cancel_button_kwargs()` / `get_cancel_button()` | `{"name": "reset", "value": ..., "data_cv_cancel_url": url}` / `Button \| None` |
| `get_delete_button_kwargs()` / `get_delete_button()` (`CrispyDeleteForm`) | kwargs / `Submit(slot="form:delete")` |
| `get_form_actions()` | the whole `FormActions` group (also on `ListViewFilterFormHelper`) |

- `get_cancel_button()` returns `None` when neither the allowed origin nor the fallback is accessible: Cancel is
  omitted. A custom `get_form_actions()` must drop `None` before building the layout.
- The package `FormActions` adds `form:actions` (filter: `form:filter-actions`) classes per render. A replacement
  `get_form_actions()` that builds a plain crispy `FormActions` loses that lookup; to keep it, call `super()` and
  adjust: `group = super().get_form_actions(); group.css_class = "my-actions"; return group` (put such a mixin before
  `CrispyForm`/`CrispyModelForm`/`ListViewFilterFormHelper` in the bases). Custom crispy packs must render
  `formactions.css_class` to pick these up.

### Literal text

Value, label, name, id and every extra attribute are **literal text**, escaped once, never rendered as a template:
`Submit("submit", "{{ request.user }}")` shows `{{ request.user }}` (crispy used to render it). Lazy translations
resolve under the active language; `None` label renders `""`; `0` becomes `"0"`. The visible label is the value.

- Multi-word names are slugified as crispy did (`"Search the Site"` → `name="search-the-site"`); id is
  `<type>-id-<slugified name>`.
- Extra `type`, `name`, `value` keywords are dropped. `css_id` beats an extra `id`, which beats the generated id.
- `class` = table classes of `form:<kind>[:<mode>]`, then `css_class`, then extra `class`, then host icon class (no dedupe).
- `data_x` → `data-x`; hyphenated spelling wins if both given; `True` → bare attribute, `False`/`None` omitted.
  Extras render after the core attributes in sorted order (Django `flatatt`), booleans last.
- `data_cv_cancel_url` on a cancel becomes `cv_cancel_url` (rendered once); on other kinds it is an ordinary attribute.
- `tag` is never an attribute (see [Cancel links](#cancel-links)); rename an old HTML `tag` kwarg to `data_tag`.
- In `"icon"` mode the generated `title` and `data-cv-tooltip="form"` win over yours.

### Form button body by mode

| Mode | Body |
|---|---|
| `"label"` (package floor) | label only; no icon, no host class |
| `"both"` | inline icon, then visible label; no generated `title` |
| `"icon"` | icon + label in `<span class="{% cv_button_class 'form' 'hidden-label' %}">`, plus `title` and `data-cv-tooltip="form"` |

### Removed tags

`{% cv_submit_button %}`, `{% cv_cancel_button %}` and `{% cv_delete_button %}` and their templates are removed
(using them is a `TemplateSyntaxError`). Build buttons with `Submit` / `Button` / `Reset` in a crispy layout.
`{% cv_button "form" %}` raises `ValueError`: form buttons render only through the crispy classes.

## Cancel links

(since 1.0.0rc1, opt-in) By default the cancel is `<button type="button" data-cv-cancel-url="...">` that `viewset.js`
follows on click. It can render as a native `<a href>` (no JS needed, middle-click opens a tab). First set value wins:

1. `tag=` on the `Button`: `None` (default, inherit), `"button"`, `"a"`;
2. class-table key `form:cancel-tag` (theme or `CRUD_VIEWS_BUTTON_CLASSES`; absent/`None` = `"button"`).

```python
CRUD_VIEWS_BUTTON_CLASSES = {"form:cancel-tag": "a"}   # every form


class CancelLinkForm(CrispyModelForm):                  # one form; explicit tag wins over the table
    def get_cancel_button_kwargs(self) -> dict:
        return {**super().get_cancel_button_kwargs(), "tag": "a"}


actions = FormActions(                                   # own layout
    Submit("submit", "Save"),
    Button("reset", "Back", tag="a", data_cv_cancel_url=reverse("author-list"),
           target="_blank", rel="noopener"),             # new tab only if you set target/rel yourself
)
```

Rules:
- Only a cancel qualifies (slot `form:cancel`, native type `button`, `Button` subclasses included). `tag="a"` on
  `Submit`, `Reset` or a `Button` with another slot raises `ValueError` at construction. `tag="button"` is accepted
  everywhere.
- `tag=` accepts exactly `None`, `"button"`, `"a"`; anything else (`""`, `"A"`, non-str) raises `ValueError` at
  construction, even for `add_input()` buttons. A bad `form:cancel-tag` str is `crud_views.E365`, a non-str is
  `crud_views.E361` (reported even when every cancel sets `tag=` explicitly).
- Fallback: a selected `"a"` renders a link only for an enabled cancel with a destination. Missing destination
  (`None`/`""`/absent) or a `disabled` attribute (any value but `False`/`None`) renders the normal button.
- The link drops `type`, `name`, `value`, `data-cv-cancel-url` and button-only attributes (`form*`, `disabled`,
  `popovertarget`, `command`, ...); keeps classes, body, `title`/tooltip, `target`, `rel`, `aria-*`, other `data-*`.
- `href` is HTML-escaped, not URL-validated: build destinations with `reverse()`, never from request input.
- Tests/JS selecting `button[name="reset"]` must also accept `a#button-id-reset` once links are on.
- Helper inputs (`add_input()`) never read `form:cancel-tag` and never become links.

## Custom form-button templates

`template=` on a button or a `template` attribute on a subclass still work (`%s` = pack name), in that order, then
the bundled leaf. The template receives the flat `FORM_LEAF_KEYS` dict (`crud_views.lib.view.button_data`) and nothing
else from the page; crispy's `input` object is gone (templates reading `input.*` render empty, no error):

| Key | Meaning |
|---|---|
| `cv_location` | always `"form"` |
| `cv_key` | form kind |
| `cv_type` / `cv_name` / `cv_value` / `cv_id` | native type, emitted name, submitted value (str), element id |
| `cv_label` | shown text (same as `cv_value`) |
| `cv_label_mode` | `"label"` / `"icon"` / `"both"` |
| `cv_icon`, `cv_icon_class`, `cv_icon_inline` | icon value or `None`; `form:icon-host` class (`""` in label mode); `False` for host-placed icons |
| `cv_css_class` | `css_class` + extra `class` |
| `cv_flat_attrs` | other attributes, escaped `SafeString`; output as is |
| `cv_title` | only in `"icon"` mode |
| `cv_cancel_url` | only for kind `cancel` (`None` without destination) |
| `cv_tag` | effective element after all fallbacks: `"a"` or `"button"` |

| 0.30 template | 1.0 template |
|---|---|
| `{{ input.value }}` | `{{ cv_value }}` / `{{ cv_label }}` |
| `{{ input.name }}` / `{{ input.id }}` / `{{ input.input_type }}` | `{{ cv_name }}` / `{{ cv_id }}` / `{{ cv_type }}` |
| `{{ input.field_classes }}` | `{% cv_button_class "form" cv_key cv_label_mode %} {{ cv_css_class }}` |
| `{{ input.flat_attrs }}` | `{{ cv_flat_attrs }}` |

A custom template that ignores `cv_tag` keeps rendering a button even when links are selected; branch on
`cv_tag == "a"` and emit `<a href="{{ cv_cancel_url }}">` without `type`/`name`/`value`/`data-cv-cancel-url`. A theme
that restyled buttons by overriding crispy's `layout/baseinput.html` no longer reaches them: register `form:*`
classes or override `crud_views/tags/button/form.html`. Full recipe in [theming.md](theming.md).

## Filter helper buttons

`ListViewFilterFormHelper` (`crud_views.lib.views`) appends Apply (`form:filter-submit`) and Reset
(`form:filter-reset`) once, as a layout `FormActions` after the fields (each helper instance deep-copies the class
`layout`; non-deep-copyable members raise `TypeError`). Hidden `sort`/order/direction inputs stay crispy inputs in the
pack's trailing inputs wrapper.

- **Silent break:** `helper.inputs = []` / `self.inputs = []` no longer hides Apply/Reset; it only drops the hidden
  sort inputs (so filtering loses the sort). To remove the buttons, override `get_form_actions()` to return `None`:

```python
class NoButtonsFilterFormHelper(ListViewFilterFormHelper):
    layout = Layout(Row(Column4("first_name"), Column4("last_name")))

    def get_form_actions(self):
        return None   # FormActions() keeps an empty group; another FormActions replaces the buttons
```

- Buttons added with `add_input(Submit(...))` keep old `<input>` markup after the visible actions; return them from
  `get_form_actions()` in a `FormActions` to get the leaf. See [lists-and-cards.md](lists-and-cards.md) for filters.

## Action button leaves and tags

Action buttons render in two layers. **Logic templates** are one-line tag calls; do not copy them:
`crud_views/tags/context_action.html`, `tags/list_action.html`, `tags/card_action.html`, `tags/actions_menu_item.html`,
`tags/context_actions.html`, `columns/actions.html`, `tags/card.html`. **Leaves** are what you override for different
markup:

| Leaf (`crud_views/...`) | Renders |
|---|---|
| `tags/button/action.html` | one action button (`<a>` or `<button>`), shared by context, list and card |
| `tags/button/menu_item.html` | one dropdown item |
| `tags/button/menu_item_label.html` | icon + label of a menu item (`cv_icon`, `cv_short_label`) |
| `tags/button/container.html` | group + menu; gets `cv_buttons`, `cv_group`, `cv_location`; reads structure via `{% cv_container_layout cv_location cv_buttons cv_group %}` |
| `tags/button/form.html` | one crispy form button (`FORM_LEAF_KEYS`) |
| `tags/button/bulk.html` | one bulk review submit (nine flat fields; see [theming.md](theming.md)) |

`crud_views/tags/actions_menu_item_label.html` is kept only for 0.30 overrides of `tags/actions_menu_item.html`; the
stock menu no longer uses it, so override `tags/button/menu_item_label.html` instead.

Prefer class keys over leaf overrides: different classes per mode need only `<loc>:<variant>:<mode>` keys, and which
buttons show text is the project's label-mode map, not a theme decision.

**Action leaf contract** (`LEAF_KEYS`, built by `crud_views.lib.view.button_data.cv_button_data(ctx, location,
kind="action" | "menu-item")`): `cv_location` (`context`/`list`/`card`), `cv_disabled`, `cv_disabled_reason`,
`cv_tag` (`"a"` link/modal, `"button"` POST/disabled), `cv_href` (only for `a`), `cv_submit_target` (enabled POST
only), `cv_modal`, `cv_modal_size` (`""`/`sm`/`lg`/`xl`), `cv_active`, `cv_key` (target view key; filter toggle:
`"filter"`), `cv_label` (full hidden caption in icon mode on context/list, short caption otherwise; cards: explicit
label → short → full → key), `cv_short_label`, `cv_label_mode` (always present), `cv_title` (only in effective icon
mode), `cv_icon`, `cv_variant` (falls back to `secondary`), `cv_flex` (cards only), `cv_icon_class`,
`cv_icon_inline`.

When overriding `tags/button/action.html`: branch on `cv_label_mode` (`"label"` as fallback branch; icon in `"both"`
only if `cv_icon`), keep `cv_active` / `cv_flex` via `{% cv_button_class cv_location 'active' %}` /
`{% cv_button_class 'card' 'flex' %}`, keep `cv_disabled` handling (else `CRUD_VIEWS_INACCESSIBLE_ACTIONS = "disable"`
looks enabled), keep `data-cv-*` and `cv-key`, emit `title` + `data-cv-tooltip="{{ cv_location }}"` only when
`cv_title` is nonempty, and the hidden label via `{% cv_button_class cv_location 'hidden-label' %}`. Icon renderers
must emit `aria-hidden="true"`. Copy the complete recipe from the package docs (`buttons.md#copied-action-leaf`)
rather than hand-writing it; menu leaf copies must drop any native-title branch.

Tags:
- `{% cv_button "context" %}` renders the action data in context through `tags/button/action.html`;
  `{% cv_button cv_location kind="menu-item" %}` through `menu_item.html`. Hidden actions render nothing.
- `{% cv_render_button ctx location %}` renders already-resolved action data (a context button's own
  `template`/`template_code` still wins); empty data renders nothing.
- A raw `ContextButton(template=...)` / `template_code` receives raw action data, not leaf fields. Normalize through
  the tag: `{% load crud_views %}<div data-app-action="custom">{% cv_button "context" %}</div>`.
- Force a mode inside an existing action context: `{% with cv_label_mode="icon" %}{% cv_button "card" %}{% endwith %}`.

## System checks

| ID | Meaning |
|---|---|
| `crud_views.E360` | removed `CRUD_VIEWS_FILTER_RESET_BUTTON_CSS_CLASS` still defined; use `CRUD_VIEWS_BUTTON_CLASSES["form:filter-reset"]` |
| `crud_views.E361` | a button-class value (settings or theme) is neither str nor `None` (incl. lazy strings) |
| `crud_views.W362` | unknown class key, or unknown mode/kind/variant in a mode key, or a mode suffix on a utility key; workflow keys without workflow installed |
| `crud_views.E363` | an `*:icon-host` value is not a format string with only `{name_class}` |
| `crud_views.E364` | `*:container-single` not `"container"` / `"bare"` (`None`/`""` = `"container"`) |
| `crud_views.E365` | `form:cancel-tag` str is not exactly `"button"` or `"a"` |
| `viewset.E209` | `cv_action_variant`, `ContextButton.variant` or `CardAction.variant` not one of the four variants |
| `crud_views.E106` | `CRUD_VIEWS_CONTEXT_ACTIONS_LABEL_MODE` / `..._LIST_...` not a dict of key → mode; `CRUD_VIEWS_FORM_ACTIONS_LABEL_MODE` not a dict of form kind → mode (unknown kind is an error here) |
| `crud_views.E108` | `CRUD_VIEWS_LABEL_MODE_DEFAULTS` not a dict, unknown location, or mode not exactly `label`/`icon`/`both` |
| `viewset.E210` | invalid scalar mode (`CardAction.label_mode`, `cv_card_actions_label_mode`, `ContextButton.label_mode`, `cv_context_action_label_mode`); one error per invalid entry of a view's `cv_form_actions_label_mode` |
| `viewset.E211` | `cv_context_actions_label_mode` / `cv_list_actions_label_mode` not `None` or a valid dict; `cv_form_actions_label_mode` not `None`/dict or a non-str key |
| `viewset.W291` | a view's own label-mode map names a key that is not among that location's actions / not a form kind |
| `viewset.W292` | a toolbar key or form kind resolves to `"icon"` but its icon is unavailable (only what is visible at startup) |

`ViewSet(form_actions_label_mode=...)` with a bad value or unknown kind raises a validation error at construction.

## Migrating from 0.30

- `CRUD_VIEWS_FILTER_RESET_BUTTON_CSS_CLASS` → `CRUD_VIEWS_BUTTON_CLASSES = {"form:filter-reset": "..."}` (E360).
- `{% cv_submit_button %}` / `{% cv_cancel_button %}` / `{% cv_delete_button %}` removed → `Submit`/`Button`/`Reset`
  from `crud_views.lib.crispy` in a layout.
- Form buttons are `<button>`, not `<input>`: update CSS/JS/test selectors (`input[type="submit"]`,
  `input#filter-button`).
- Button values are literal text: compute dynamic labels in `get_submit_button_kwargs()`.
- Custom button templates read `cv_*` keys, not `input.*`; `baseinput.html` overrides no longer apply.
- `tag=` kwarg now selects the cancel element; rename an HTML `tag` attribute to `data_tag`.
- Layout buttons need `slot="form:<kind>"` with one of the five kinds.
- `helper.inputs = []` no longer hides filter Apply/Reset: override `get_form_actions()` → `None`.
- `CardAction(no_label=...)` raises (any value, even `False`) → `label_mode="icon"`; leaf flags `cv_no_label` /
  `cv_label_visible` → `cv_label_mode`. A copied `tags/card_action.html` branching on `cv_no_label` silently shows
  labels on icon-only buttons.
- Cards default to `"both"` now (0.29 was label-only): `CRUD_VIEWS_LABEL_MODE_DEFAULTS = {"card": "label"}` restores it.
- Copied action and menu leaves must adopt the short-caption `cv_title` / no-title-on-menu semantics.
