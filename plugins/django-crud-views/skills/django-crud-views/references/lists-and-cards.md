# List views, card views, filtering and ordering

Table lists (`ListView` + django-tables2), card grids (`CardListView`), django-filter integration and filter helpers,
card ordering, pagination, and up/down reordering with django-ordered-model. Current-page bulk selection on tables
and cards is in [bulk-actions.md](bulk-actions.md). Button classes, variants and label-mode mechanics are in
[buttons.md](buttons.md); this file states only what a list or card author writes.

Contents: [ListView](#listview) - [Tables and columns](#tables-and-columns) - [Pagination](#pagination) -
[Filtering](#filtering) - [CardListView](#cardlistview) - [Card actions](#card-actions) -
[Card templates](#card-templates) - [Card ordering](#card-ordering) - [Cards first with a secondary table](#cards-first-with-a-secondary-table) -
[Ordered views](#ordered-views-move-updown)

## ListView

```python
import django_tables2 as tables
from crud_views.lib.table import Table, UUIDLinkDetailColumn
from crud_views.lib.views import ListViewTableMixin, ListViewPermissionRequired

class AuthorTable(Table):
    id = UUIDLinkDetailColumn()
    first_name = tables.Column()
    last_name = tables.Column()

class AuthorListView(ListViewTableMixin, ListViewPermissionRequired):
    table_class = AuthorTable
    cv_viewset = cv_author
    cv_list_actions = ["detail", "update", "delete", "up", "down"]  # per-row buttons
```

| Class / attribute | Default | Notes |
|---|---|---|
| `ListView` / `ListViewPermissionRequired` | | `crud_views.lib.views`; the latter requires `view` |
| `cv_key` / `cv_path` | `"list"` / `""` | |
| `cv_list_actions` | `["detail", "update", "delete"]` | row buttons (from settings) |
| `cv_context_actions` | `["parent", "list", "filter", "create"]` | header toolbar |
| `paginate_by` | `10` (with `ListViewTableMixin`) | |

Fold rarely used row actions into a `⋯` menu with `cv_list_actions_inline`; see
[actions-and-buttons.md](actions-and-buttons.md). Guardian: `GuardianListViewPermissionRequired` from
`crud_views_guardian.lib.views` ([guardian.md](guardian.md)).

## Tables and columns

Subclass `crud_views.lib.table.Table` (a django-tables2 `Table` that receives the view). Column helpers, all importable
from `crud_views.lib.table`:

| Column | Renders |
|---|---|
| `UUIDLinkDetailColumn` | UUID pk as a link to the detail view |
| `LinkDetailColumn` | integer pk as a link to the detail view |
| `LinkChildColumn(name="book", verbose_name="Books")` | Link to the Books list with the row as parent. Checks access by default since 1.0.0rc2. |
| `NaturalDayColumn` | date as natural day ("today", "yesterday") |
| `NaturalTimeColumn` | datetime as natural time ("2 hours ago") |
| `UUIDColumn`, `ActionColumn`, `LinkDetailColumnMixin`, `TableWithViewContext` | building blocks |

With `check_access=True` (the default), a refused child link leaves an empty cell for `"hide"` or shows the label
in a `<span>` without a link for `"disable"`. The child target chooses the
[mode for each refusal reason](actions-and-buttons.md#hide-or-disable-inaccessible-actions-since-0280).
Set `check_access=False` to skip this check on one column. The destination still authorizes each request.

`NaturalDayColumn` / `NaturalTimeColumn` are re-exported from `crud_views.lib.table` (since 1.0.0rc1; previously only
from `crud_views.lib.table.columns`). Likewise `ListViewFilterFormHelper` is now importable from
`crud_views.lib.views` (previously `crud_views.lib.views.list`). Old paths still work.

Width/class presets via `Table.ca` (`ColAttr`): `Table.ca.ID`, `Table.ca.w5` ... `Table.ca.w100` (steps of 5),
`Table.ca.action`. Example: `pseudonym = tables.Column(attrs=Table.ca.w20)`.

### Column order and the actions column (changed in 1.0.0rc1)

`Table` adds an `actions` column with the `cv_list_actions` buttons.

- No `Meta.sequence`: declaration order, `actions` last.
- `Meta.sequence` is now **used exactly as written** (before 1.0 it was silently replaced by `("...", "actions")`). A
  sequence that does not name `"actions"` puts the Actions column **first** among unlisted columns; write
  `sequence = ("last_name", "...", "actions")`.
- Remove the column only with `Meta.exclude = ("actions",)`. `cv_list_actions = []` empties it but keeps it;
  `actions = None` on the subclass fails at render with `KeyError: 'actions'`.

### Sort headers

The stock header's sort icon and `aria-sort` follow the table's **effective** ordering (URL, `Meta.order_by`,
constructor `order_by`, prefixed tables), so a default ordering shows its icon on first load (since 1.0.0rc1).
Orderable headers report `ascending`/`descending`/`none`; non-orderable headers get no sort attribute, icon or link.
The stock header owns `aria-sort`: don't pass `aria-sort` in header attrs (collisions are unsupported). For other
header semantics override the `table.thead` block.

### Numbered crispy columns with custom renderers (1.0.0rc1)

Not table columns, but often used in filter layouts: the Bootstrap 5 bridge for `crud_views.lib.crispy.Column1`..`Column12`
now autoescapes. An override of `get_rendered_fields()` returning a plain HTML string renders as **text**; build markup
with `format_html()` and never mark untrusted input safe:

```python
from django.utils.html import format_html
from crud_views.lib.crispy import Column6

class SummaryColumn(Column6):
    def get_rendered_fields(self, form, context, template_pack, **kwargs):
        return format_html("<span>{}</span>", form["name"].value())
```

## Pagination

Table (`crud_views/table/bootstrap5.html`) and card (`crud_views/snippets/pagination.html`) pagination share
accessible markup (since 1.0.0rc1): `<nav>` with translated `aria-label` (msgid `pagination`); arrows are the
`page-previous` / `page-next` icons with translated visually hidden labels `previous` / `next`; the current page is a
`<span class="page-link">` in an `li` with `aria-current="page"`; a missing direction (and the table's `...` items) is
`<a class="page-link" aria-disabled="true">` without `href`.

- Swap arrows with `CRUD_VIEWS_ICONS = {"page-previous": ..., "page-next": ...}` ([icons.md](icons.md)); no template
  override needed.
- Hidden-label class: `CRUD_VIEWS_BUTTON_CLASSES = {"pagination:hidden-label": "sr-only"}` (default
  `visually-hidden`), shared by table and card.
- Table links replace only the table's own prefixed page parameter (`table.prefixed_page_field`) via
  `{% cv_querystring %}` and keep other query values; the range comes from `DJANGO_TABLES2_PAGE_RANGE`.
- **Table pagination overrides (silent-ish break):** blocks `pagination.previous` / `pagination.next` now run on
  every page, including the first/last. A copied override calling `table.page.previous_page_number` without testing
  `table.page.has_previous` (or `next_page_number` without `has_next`) raises `EmptyPage` on the end pages. If the
  override only swapped arrows, delete it and use the icons. A kept override should be a child template extending
  `crud_views/table/bootstrap5.html`, selected with `DJANGO_TABLES2_TEMPLATE` (read at table class creation; a
  `Meta.template_name` wins). Markup details for theme authors: see [templates-and-navigation.md](templates-and-navigation.md).
- Card pagination has no blocks; enable it with `paginate_by` on the card view (default `None`).

## Filtering

```python
import django_filters
from crispy_forms.layout import Layout, Row
from crud_views.lib.crispy import Column4
from crud_views.lib.views import (
    ListViewTableMixin, ListViewTableFilterMixin, ListViewPermissionRequired, ListViewFilterFormHelper,
)

class AuthorFilter(django_filters.FilterSet):
    first_name = django_filters.CharFilter(lookup_expr="icontains")
    class Meta:
        model = Author
        fields = ["first_name", "last_name"]

class AuthorFilterFormHelper(ListViewFilterFormHelper):
    layout = Layout(Row(Column4("first_name"), Column4("last_name")))   # fields only

class AuthorListView(ListViewTableMixin, ListViewTableFilterMixin, ListViewPermissionRequired):
    table_class = AuthorTable
    cv_viewset = cv_author
    filterset_class = AuthorFilter
    formhelper_class = AuthorFilterFormHelper
```

| Attribute | Default | Notes |
|---|---|---|
| `cv_filter_persistence` | `CRUD_VIEWS_FILTER_PERSISTENCE` (`True`) | stores the whole query string (filter and card order) in the session |
| `cv_filter_pinned` | `CRUD_VIEWS_FILTER_PINNED` (`False`) | filter always open, toggle button hidden |
| `cv_session_key_querystring` | `"filter_query_string"` | session key |

The same mixin works on card views.

### Filter helpers (changed in 1.0.0rc1)

`ListViewFilterFormHelper` appends Apply and Reset **as a crispy `FormActions` layout group** after your layout, once
per form. Each instance deep-copies the class `layout` (an un-deep-copyable member raises `TypeError` naming the
helper). A helper without `layout` renders all fields, then the buttons. The hidden `sort`, `order` and `dir` inputs
that keep the sort across a filter submit are crispy inputs (`add_input()`), rendered after the buttons.

Buttons come from the hook `get_form_actions()`: return another `FormActions`, `FormActions()` for an empty group, or
`None` for none.

```python
from crispy_forms.bootstrap import FormActions
from django.utils.translation import gettext_lazy as _
from crud_views.lib.crispy import Submit

class SearchFilterFormHelper(ListViewFilterFormHelper):
    layout = Layout(Row(Column4("first_name")))
    def get_form_actions(self):
        return FormActions(Submit("submit", _("Search"), css_id="filter-button", slot="form:filter-submit"))

class NoButtonsFilterFormHelper(ListViewFilterFormHelper):
    def get_form_actions(self):
        return None
```

Migration traps (no warning for either):

- `helper.inputs = []` / `self.inputs = []` **no longer hides Apply/Reset**; it only drops the hidden sort/order/dir
  inputs, so a filter submit loses the active sort. Override `get_form_actions()` to return `None` instead.
- Buttons added with `add_input(Submit(...))` still render, as old-style crispy inputs without label mode or icon.
  Return them from `get_form_actions()` to get the form-button leaf ([buttons.md](buttons.md)).

## CardListView

*Since 0.4.0 (ordering, pagination, filter coexistence since 0.6.0).*

```python
from crud_views.lib.view import CardAction
from crud_views.lib.views import CardListViewPermissionRequired, ListViewTableFilterMixin

class AuthorCardListView(ListViewTableFilterMixin, CardListViewPermissionRequired):
    cv_viewset = cv_author
    filterset_class = AuthorFilter
    formhelper_class = AuthorFilterFormHelper
    paginate_by = 12
    cv_card_actions = [
        CardAction(key="detail", label="Details", variant="primary", flex=True),
        CardAction(key="update", label="Edit"),
        CardAction(key="delete", label_mode="icon"),   # icon-only; variant from the delete view (danger)
    ]
```

Classes: `CardListView`, `CardListViewPermissionRequired` (`view` permission), and
`GuardianCardListViewPermissionRequired` from `crud_views_guardian.lib.views` (queryset filtered by per-object view
permission; needs a `GuardianViewSet`). URLs register at `/<prefix>/card/` (`cv_key = "card"`, `cv_path = "card"`).

| Attribute | Default | Notes |
|---|---|---|
| `cv_card_actions` | `[]` | list of `CardAction` |
| `cv_card_actions_inline` | `None` | keys kept as buttons, rest go to the `⋯` menu ([actions-and-buttons.md](actions-and-buttons.md)) |
| `cv_card_actions_label_mode` | `None` | see [Label mode](#card-label-mode) |
| `cv_card_container_class` | `"col-md-6"` | grid class per card wrapper (`col-md-4` = 3/row, `col-md-12` = 1/row) |
| `cv_card_template` | `"crud_views/tags/card.html"` | per-view card body |
| `paginate_by` | `None` | set to paginate |
| `cv_order_fields`, `cv_order_default`, `cv_order_param`, `cv_order_dir_param` | `[]`, `None`, `"order"`, `"dir"` | [Card ordering](#card-ordering) |

**List key fallback:** a ViewSet with a `"card"` view and no `"list"` view resolves `"list"` keys
(`cv_success_key(s)`, `cv_cancel_key(s)`, the default "home" button) to `"card"`. Forms' default
`cv_cancel_keys="auto"` accepts list/card origins, and card actions carry the signed origin query (filter, order,
page), so Cancel returns to the same card page. See [form-views.md](form-views.md).

A card whose actions are all hidden renders no action container. The empty state "No items found." is translated.

## Card actions

| `CardAction` field | Default | Notes |
|---|---|---|
| `key` | required | view key in the ViewSet |
| `label` | `None` | `None` = target view's short label |
| `label_mode` | `None` | `"label"`, `"icon"`, `"both"`; `None` inherits the view's mode |
| `variant` | `None` | `"primary"`, `"secondary"`, `"tertiary"`, `"danger"`; `None` = target view's `cv_action_variant` (`primary` for create, `danger` for delete, else `secondary`) (changed in 1.0.0rc1) |
| `flex` | `False` | adds the `card:flex` classes (`flex-grow-1`) |
| `child_name` | `None` | child ViewSet name; when set, `key` is ignored |
| `child_key` | `"list"` | view key in the child ViewSet (`"card"` etc.) |

- The button form derives from the target view, as for table rows: a GET view renders a link, a POST-only view (ordered
  up/down, any `ActionView`) a hidden POST form plus trigger button, a `cv_modal = True` view a modal trigger. Nothing to
  configure on `CardAction` (since 0.15.0).
- Child actions: `CardAction(child_name="book", child_key="card", label="Books")`; `label` is required (no auto label).
  A child card action and a checked `LinkChildColumn` use the same access check for a child collection.
  The card object or table row supplies the URL parent. The target checks ancestors and its own permission
  (by default, `cv_has_access(user, None)`). It calls `cv_action_enabled(user, parent)` only if permission passes.
  On refusal, the target's mode for `"permission"` or `"state"` determines whether to hide or disable the control.
  See [Guardian](guardian.md#parent-to-child-links-and-link-limits) and [actions and buttons](actions-and-buttons.md).
- Stock card buttons are outline buttons since 1.0.0rc1 (classes owned by [buttons.md](buttons.md)).

### Card label mode

| Mode | Renders |
|---|---|
| `"label"` | text only |
| `"icon"` | icon only; label becomes hidden text and tooltip |
| `"both"` | icon and text (package card floor) |

Precedence: `CardAction.label_mode` > view mode (`as_view(cv_card_actions_label_mode=...)`, per-request
`self.cv_card_actions_label_mode = ...` in `setup`/`dispatch`/`get_queryset`, or the class attribute) >
`CRUD_VIEWS_LABEL_MODE_DEFAULTS["card"]` > `"both"`. Labelled card buttons now show icon and text (1.0.0rc1); restore
text-only with `CRUD_VIEWS_LABEL_MODE_DEFAULTS = {"card": "label"}`, `cv_card_actions_label_mode = "label"`, or
`CardAction(label_mode="label")`. An empty label always renders `"icon"`; `"both"` without an icon renders `"label"`.
Full resolution: [buttons.md](buttons.md).

Breaking in 1.0.0rc1:

- **`CardAction.no_label` removed.** Supplying the key at all, even `no_label=False` or `None`, raises a Pydantic
  validation error naming `label_mode` (constructor, `model_validate`, `model_validate_json`). Use
  `label_mode="icon"`, or omit to inherit. Other unknown fields follow the normal Pydantic policy.
- **`cv_card_actions_label_mode` is `None` by default** (was the resolved `"both"`). Rendering is unchanged, but code
  or templates reading the raw attribute get `None`. Use the classmethod `cv_get_card_actions_label_mode()` for the
  class-level resolved mode, or the per-action `cv_label_mode` from `cv_get_card_action_data()` / the button context.
  Setting the instance attribute to `None` opts into the project floor even if the class sets a mode.
- **`viewset.E210`** rejects an unknown `CardAction.label_mode`, or a set `cv_card_actions_label_mode` that is not
  exactly `"label"`, `"icon"` or `"both"`.
- Copied templates branching on `cv_no_label` / `cv_label_visible` must branch on `cv_label_mode`; overrides belong in
  `crud_views/tags/button/action.html` ([buttons.md](buttons.md)).

## Card templates

Since 1.0.0rc1 the stock `crud_views/tags/card.html` has blocks. Extend it instead of copying; actions (inline buttons,
overflow menu, hidden POST forms) keep rendering. The template receives `object`, `view`, `request`.

```html
{% extends "crud_views/tags/card.html" %}
{% block card_root %}<div class="author-card-status">{{ object.pseudonym }}</div>{% endblock card_root %}
{% block card_title %}{{ object.name }}{% endblock card_title %}
{% block card_content %}<p>{{ object.description|truncatewords:20 }}</p>{% endblock card_content %}
```

| Block | Default | Location |
|---|---|---|
| `card_root` | empty | first child of the card root, before the body (status stripe) |
| `card_header` | empty | inside the body, before the heading (badges) |
| `card_title` | `{{ object }}` | text of the heading |
| `card_content` | empty | between heading and actions |
| `card_actions` | hidden action forms + actions container | override only to move/drop actions |

Card class keys: `card:root` (`card mb-3`), `card:body`, `card:title`, `card:container` ([buttons.md](buttons.md)). A
theme replacing `card.html` must keep all five block names at those locations. Pre-1.0 card templates that render
buttons with `{% for action in view.cv_card_actions %}{% cv_card_action action object %}{% endfor %}` should switch to
extending the stock card so menus, label modes and POST forms work.

## Card ordering

`cv_order_fields` entries are `"field"` or `("field", "Label")`. Two shapes:

**Field plus direction buttons** (plain names): combo + asc/desc buttons, `?order=price&dir=desc`.

```python
cv_order_fields = ["title", ("price", "Price")]
cv_order_default = "title"            # leading "-" => descending
```

**Signed choices** (since 0.22.0): any entry starting with `-`/`+` switches the whole list to one combo that submits on
change (`data-cv-action="submit-on-change"`, CSP-safe), `?order=-created`.

```python
cv_order_fields = [("-created", "Newest first"), ("created", "Oldest first"), "-title"]  # "-title" auto-labelled "Title (descending)"
cv_order_default = "-created"
```

Rules: plain names in a signed list are ascending; ascending is emitted as the bare name (never `+name`; `+` decodes to
a space); `dir` is ignored; the whitelist is exact per signed value (`?order=created` rejected if only `-created` is
declared, default applies); the combo preselects the active choice including the default. Values are always
whitelisted before `order_by()`. Rename `cv_order_param` if a model field is literally `order`.

Filter, order and page coexist in the query string: the order toolbar carries the filter as hidden inputs, the filter
form carries order/dir, pagination links carry both; Reset keeps the order.

## Cards first with a secondary table

To make cards the root and offer a table as a second presentation: card view with `cv_key = "list"`, `cv_path = ""`,
`cv_context_actions = ["create", "table"]`; table view with `cv_key = "table"`, `cv_path = "table"`,
`cv_home_key = "list"`, `cv_context_actions = ["home", "create", "list"]`. Give each switch a caption with
`cv_action_label_template = None`, `cv_action_short_label_template = None`,
`cv_action_label_template_code = '{% load i18n %}{% translate "Cards" %}'` (and the short variant), `cv_icon_action`
(`"card"` / `"list"`) and `cv_context_action_label_mode = "both"`. Form views need explicit
`cv_cancel_keys = ["list", "table"]` (plus `"detail"` on update) because `"auto"` does not accept a custom `table`
origin. Success redirects stay on `cv_success_key = "list"` (cards). Switching does not carry filters/order/page. This
does not use the card-only list key fallback.

## Ordered views (move up/down)

Requires `pip install django-crud-views[ordered]`, `"ordered_model"` in `INSTALLED_APPS`, and a model extending
`ordered_model.models.OrderedModel` (with `class Meta(OrderedModel.Meta)`).

```python
from crud_views.lib.views import OrderedUpViewPermissionRequired, OrderedDownViewPermissionRequired

class AuthorUpView(OrderedUpViewPermissionRequired):
    cv_viewset = cv_author

class AuthorDownView(OrderedDownViewPermissionRequired):
    cv_viewset = cv_author

# list view: cv_list_actions = ["detail", "update", "delete", "up", "down"]
# card view: CardAction(key="up"), CardAction(key="down")
```

| Class | Key / path | Permission |
|---|---|---|
| `OrderedUpView` / `OrderedUpViewPermissionRequired` | `up` | none / `change` |
| `OrderedDownView` / `OrderedDownViewPermissionRequired` | `down` | none / `change` |

**Rename (1.0.0rc1, no alias):** `OrderedUpDownPermissionRequired` is now `OrderedDownViewPermissionRequired`; the old
name raises `ImportError`. Behavior and the `change` permission are unchanged.

POST-only (`cv_backend_only`), icons `order-up` / `order-down`. In a nested ViewSet they are write endpoints (immediate
parent needs `change`). Move messages are emitted automatically (`crud_views/snippets/message/up.html` /
`down.html`); customize with `cv_message_template` / `cv_message_template_code`, disable with
`cv_action_messages = False`. The base template must render `{% cv_messages %}`.
