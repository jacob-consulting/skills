# Forms, formsets and conditional field-groups

Crispy form layout for create/update/custom forms (column helpers, page-owned `<form>` and helpers), inline
formsets (`FormSetMixin`, `FormSets`/`FormSet`, row cards, compact layout, the AJAX row endpoint, validation,
template and JavaScript contracts) and conditional field-groups and formsets (`crud_views.lib.conditional`:
checkbox, choice-driven and queryset-driven toggles, clearing rules, system checks `E310`-`E313`/`W321`).
Form buttons (`Submit`/`Button`/`Reset`, label modes, classes) are in [buttons.md](buttons.md).

Contents:

1. [Form layout and ownership](#form-layout-and-ownership)
2. [Formsets: the four parts](#formsets-the-four-parts)
3. [Row cards and legends](#row-cards-and-legends)
4. [Compact layout](#compact-layout)
5. [Validation and saving](#validation-and-saving)
6. [The AJAX row endpoint](#the-ajax-row-endpoint)
7. [JavaScript: events and initializers](#javascript-events-and-initializers)
8. [Formset template contract](#formset-template-contract)
9. [Conditional field-groups (checkbox)](#conditional-field-groups-checkbox)
10. [Clearing rules](#clearing-rules)
11. [Choice-driven groups (`ValueToggle`)](#choice-driven-groups-valuetoggle)
12. [Queryset-driven groups (`QuerysetConditions`)](#queryset-driven-groups-querysetconditions)
13. [Conditional formsets](#conditional-formsets)
14. [Conditional templates and browser behavior](#conditional-templates-and-browser-behavior)
15. [System checks](#system-checks)

---

## Form layout and ownership

Forms subclass `CrispyModelForm` (from `crud_views.lib.crispy`) and return their layout from
`get_layout_fields()`; the view adds `CrispyViewMixin`. The library helper appends the form buttons itself.

### Column helpers (`form:column-N`, since 1.0.0rc1)

`Column1` ... `Column12` (`crud_views.lib.crispy`) read the class keys `form:column-1` ... `form:column-12` at
each render (default `col-md-N`). A configured value **replaces the whole width string** (e.g. `col-12 col-lg-6`,
or another framework's `span-6`); `css_class=` on the constructor is **added** to it. `""` or `None` suppresses the
width classes but keeps caller extras. Set them per key in `CRUD_VIEWS_BUTTON_CLASSES` (project, wins) or with
`register_button_classes()` in a theme's `AppConfig.ready()`; layouts built before registration pick them up.

```python
CRUD_VIEWS_BUTTON_CLASSES = {"form:column-6": "col-12 col-lg-6", "form:column-12": None}
# Column6("name", css_class="extra") -> "col-12 col-lg-6 extra"; Column12("x", css_class="e") -> "e"
```

A subclass with its own `css_class` default, or direct assignment `col.css_class = ...`, owns the whole string.
Custom column templates must render `css_class` to show the configured value. Plain crispy `Column` is unchanged.
No label-mode suffixes on these keys. Theme registration details: [theming.md](theming.md).

### Page-owned forms and helpers (breaking in 1.0.0rc1)

The page template owns the single outer `<form>` and its CSRF token; crispy renders only the inner fields.
Library helpers (`CrispyModelForm`, `InlineFormSet`) already set `form_tag=False`, so **remove** old parent-form
`helper` overrides that only did `h.form_tag = False` (keeping them is harmless; removing them restores `W292`
icon inspection).

- A custom helper rendered through `{% cv_render_form %}` **must** set `helper.form_tag = False`; `form_tag=True`
  raises `ImproperlyConfigured` in strict and non-strict mode.
- Wrapper settings on the helper are never transferred: nonempty `form_action`, `form_id`, `attrs`, `form_class`,
  or a `form_method` other than `"post"` log a warning, and raise `ImproperlyConfigured` when
  `CRUD_VIEWS_STRICT` (default `DEBUG`) is on. Put method/action/id/enctype on the page's `<form>`.
- A `helper` property may return a fresh `FormHelper` each time; `cv_render_form` selects it once and exposes the
  render-local copy as `cv_form_helper` (it never mutates yours).

```python
from crispy_forms.helper import FormHelper
from crispy_forms.layout import Layout
from crud_views.lib.crispy import Submit

class ContactForm(forms.Form):
    name = forms.CharField()

    @property
    def helper(self):
        helper = FormHelper()
        helper.form_tag = False                        # mandatory
        helper.layout = Layout("name", Submit("submit", "Send", icon="save"))
        return helper
```

Custom content template (supply `form_id` in context):

```django
{% load crud_views %}
<form class="cv-form" id="{{ form_id }}" method="post" action="{{ request.get_full_path }}" enctype="multipart/form-data" novalidate>
    {% csrf_token %}
    {{ form.non_field_errors }}
    {% cv_render_form %}
</form>
```

- A copied `crud_views/tags/form.html` must be exactly `{% load crispy_forms_tags %}{% crispy form cv_form_helper %}`.
  Re-resolving `form.helper` or `{% crispy form %}` emits a duplicate CSRF token, undetectably.
- Standalone `{% crispy form form.helper %}` of a library form now emits fields **plus its token** but no
  `<form>`: wrap it yourself and do **not** add a second `{% csrf_token %}`.
- No nested `<form>` is ever valid inside the content region; sibling auxiliary forms keep their own tokens.
- Create/update views, and so every formset editor, cannot be modal (`cv_modal = True` fails `viewset.E251`).
- Create, update and custom-form views post `multipart/form-data`, so file fields in formsets upload.

---

## Formsets: the four parts

*Available since 0.5.0.* Edit a parent with its child rows on one page and one submit. Public names, all from
`crud_views.lib.formsets`: `FormSetMixin`, `FormSets`, `FormSet`, `InlineFormSet`, `Formsets`, `FormControl`,
`CompactColumn`, `CompactLayout`, `CompactWidgetCompatible`. Everything else (`XForm`, `XFormSet`, render tree,
JS controllers) is internal.

1. **Child row form**: a `CrispyModelForm` (or any `ModelForm` accepting the `cv_view=` kwarg that
   `InlineFormSet.get_form_kwargs` passes).
2. **`InlineFormSet` subclass** holding only the classic row layout (`get_helper_layout_fields()`, must return a
   list). `self.form_control_col4` / `self.form_control_col2` place the add/delete/move controls in a right-aligned
   column (`self.form_control` is the bare `FormControl`). No `model`/`fields` on it: bind it with
   `inlineformset_factory(..., formset=YourInlineFormSet)` and pass **that** result as `klass`. Passing the bare
   subclass crashes (`AttributeError: ... has no attribute 'can_order'`).
3. **Parent form** places `Formsets()` where the rows render. Without it the rows never appear.
4. **View**: `FormSetMixin` with `cv_formsets = FormSets(...)` on both create and update views.

```python
from collections import OrderedDict
from crispy_forms.layout import Row
from django.forms.models import inlineformset_factory
from django.utils.translation import gettext_lazy as _

from crud_views.lib.crispy import Column4, Column8, CrispyModelForm, CrispyViewMixin
from crud_views.lib.formsets import FormSet, FormSetMixin, FormSets, Formsets, InlineFormSet
from crud_views.lib.views import CreateViewPermissionRequired, MessageMixin, UpdateViewPermissionRequired


class QuestionnaireForm(CrispyModelForm):                # 3. parent form (no form_tag override needed)
    class Meta:
        model = Questionnaire
        fields = ["title"]

    def get_layout_fields(self):
        return [Row(Column8("title")), Formsets()]


class QuestionForm(CrispyModelForm):                     # 1. row form
    class Meta:
        model = Question
        fields = ["text"]


class QuestionInlineFormSet(InlineFormSet):              # 2. classic row layout only
    def get_helper_layout_fields(self):
        return [Row(Column8("text"), self.form_control_col4)]


QuestionFormSet = inlineformset_factory(
    Questionnaire, Question, formset=QuestionInlineFormSet, form=QuestionForm,
    fields=["text"], extra=1, can_delete=True, can_delete_extra=True, can_order=True,
)

cv_formsets = FormSets(formsets=OrderedDict(
    questions=FormSet(
        title=_("Questions"),
        klass=QuestionFormSet,                           # the factory result, not the subclass
        fields=["text"],                                 # used to detect empty rows
        pk_field="id",
        children=OrderedDict(choices=FormSet(            # nested formset per row
            title=_("Choices"), row_legend=False, klass=ChoiceFormSet, fields=["label"], pk_field="id",
        )),
    ),
))


class QuestionnaireCreateView(CrispyViewMixin, FormSetMixin, MessageMixin, CreateViewPermissionRequired):  # 4.
    cv_viewset = cv_questionnaire
    form_class = QuestionnaireForm
    cv_formsets = cv_formsets
# UpdateView: identical, against UpdateViewPermissionRequired.
```

`FormSet` fields: `title`, `klass` (required), `fields`, `pk_field`, `pk` (`FormSet.PK.INT` default, or
`FormSet.PK.UUID`; slug/text PKs are not supported by the row-prefix protocol and get HTTP 400), `children`
(dict/OrderedDict of `FormSet`, may mix `FormSet` subclasses), `row_legend`, `form_show_labels` (default `False`,
classic only), `compact_layout` (since 1.0.0rc1), `conditional`. Child order matters: a child's index in its
parent's `children` is part of the row prefix.

- `can_order=True` on the factory needs `django-ordered-model` (`crud_views.E300`).
- A nested row with data whose parent row is blank gets the error `InlineFormSet.cv_parent_required_error`
  (override per subclass); presence comes from `CrispyModelForm.cv_is_present()` (override for custom criteria).
- Pages with formsets need **jQuery** (only `formset.js` uses it; missing jQuery logs one `console.error`, and it
  retries once on `window` `load`, so deferred jQuery works). `{% cv_js %}` ships `formset.js`.
- **Fixed in 1.0.0rc1:** unmarking a row for deletion submits `DELETE=""` (was `"0"`, which Django read as checked);
  invalid nested fields redisplay instead of raising `AttributeError`; integer keys of 10+ no longer break added
  rows; unsaved UUID rows use `None` prefixes so added nested rows bind.

---

## Row cards and legends

**Changed in 1.0.0rc1:** every ordinary (classic) row renders as a bordered card (`fieldset.cv-formset-row-card`
with `legend.cv-formset-row-legend`) titled with the row model's singular `verbose_name`, capitalized. Previously
rows were unframed. `FormSet.row_legend` controls it per declaration:

| `row_legend` | Classic row | Compact row |
|---|---|---|
| `None` (default) | Card, legend = model `verbose_name` | Border per `CompactLayout.row_border`; no per-row legend |
| `"text"` / `_("text")` | Card with that exact text (escaped; lazy resolved at render) | Same as `None` |
| `False` or `""` (incl. lazy empty) | Plain: no fieldset, legend, border, background or padding | Plain, including nested padding; wins over `row_border=True` |

- To keep the old unframed look, set `row_legend=False` on **each** `FormSet` declaration, child levels included:
  the choice never inherits from parent to child.
- `True`, `0`, bytes, containers are rejected at declaration. Presentation only: fields, controls, validation and
  saving are unaffected; `div.cv-formset-row` and its data attributes stay.
- `title` is the section heading (a legend styled by class key `formset:legend`, default `""`; since 1.0.0rc1).
- Polymorphic rows take the label from each row's actual model.
- CSS that assumed `.cv-formset-form` is a direct child of `.cv-formset-row` must allow for the new fieldset.

---

## Compact layout

*Since 1.0.0rc1.* `FormSet.compact_layout=CompactLayout(...)` opts **one** formset node into shared desktop
column headings (>= 768px) and labelled mobile cards. `None`/omitted keeps the classic helper. In compact mode the
columns **replace** `get_helper_layout_fields()` (never consulted), so a bare `InlineFormSet` works; don't also
build the row in crispy. Each node (parent, child, sibling) chooses independently; a classic node still needs
its `get_helper_layout_fields()`.

```python
from crud_views.lib.formsets import CompactColumn, CompactLayout, FormSet, FormSets, InlineFormSet

class InlineRowForm(forms.ModelForm):                    # plain ModelForm is fine
    def __init__(self, *args, cv_view=None, **kwargs):
        self.cv_view = cv_view
        super().__init__(*args, **kwargs)

class BookForm(InlineRowForm):
    class Meta:
        model = Book
        fields = ["title"]
        labels = {"title": _("Book title")}

BookFormSet = inlineformset_factory(Publisher, Book, form=BookForm, formset=InlineFormSet,
                                    extra=1, can_delete=True)

cv_formsets = FormSets(formsets={
    "books": FormSet(
        title=_("Books"), klass=BookFormSet,
        compact_layout=CompactLayout(columns=[CompactColumn("title", span=8)], controls_span=4),
        children={"notes": FormSet(title=_("Notes"), klass=NoteFormSet,
                  compact_layout=CompactLayout(columns=[CompactColumn("note", span=8)], controls_span=4))},
    ),
})
```

Load `crud_views/css/formset.css` with the theme. Signatures (frozen dataclasses):
`CompactColumn(field: str, *, span: int)`,
`CompactLayout(columns, *, controls_span: int, row_border: bool = False)`.

**Declaration rules** (`ValueError` at construction; `FormSet` rejects a non-`CompactLayout` value):

- At least one column; field names nonempty, no whitespace, no duplicates; render in declaration order.
- `span` and `controls_span` are real `int` 1-12 (no bools, no `"6"`); spans + controls <= 12. Underfilled rows
  leave space; the controls width is always reserved, even with no buttons.
- `row_border` is a strict bool (`None`/`1`/`"yes"` raise). Default `False` = borderless (padding, margin,
  background, radius kept); `True` adds the border. No inheritance between nodes.

**Request-time rules** (`ImproperlyConfigured` when headings first render, including invalid POST redisplay and
AJAX fragments; never a silent fallback to classic):

- Every visible form field must appear exactly once, including optional and disabled ones. Hidden fields, PK,
  parent FK, `ORDER`, `DELETE` must **not** be columns.
- Each field needs a nonblank effective label, uniform across rows; field types, required state and widget
  shapes must be uniform across rows.
- Unmarked widgets must be **exact** stock classes with stock templates: `TextInput`, `NumberInput`, `DateInput`
  (stays `type="text"`), single `Select` (incl. `ModelChoiceField`), `CheckboxInput`. Subclasses, custom
  templates, changed `input_type`, multiple select, textareas, radios, switches, file/password inputs and
  multiwidgets are rejected.
- **`CompactWidgetCompatible`** (#349): `class MyWidget(CompactWidgetCompatible, forms.Select)` (descendants
  inherit it) bypasses all widget-specific checks; field coverage, label and uniformity checks still apply.
  You own accessible labels, escaping, prefixed IDs, and initialization of added rows. Pass model-choice widgets at
  field construction (`Meta.widgets` is fine).
- **Stock checkboxes** (#351): exact `CheckboxInput` needs no marker. Checked = `True`, omitted = `False`; a
  required BooleanField must be checked on retained rows. Formsets suppress HTML `required` on row controls.
- Compact always emits associated labels (overriding `form_show_labels=False`), clipped visually on desktop.
- Zero-row formsets build one metadata form via `form(**get_form_kwargs(None))`: the form constructor must be
  query-free and must not use the live parent as `instance` (raises `compact metadata cannot use the live parent
  instance`). Columns added in `add_fields()` are unsupported.
- `extra=0` + Add raises `IndexError`/HTTP 500 (pre-existing): configure `extra >= 1` if rows can be added.
  Zero total rows render no Add control.

Not supported: arbitrary crispy objects or HTML cells, multiple row layouts, polymorphic/heterogeneous schemas,
collapsible children, sticky headings. CSS hooks (`cv-formset-compact`, `cv-formset-compact-headings`,
`cv-formset-row-compact`, `cv-formset-row-bordered`, `cv-formset-row-plain`, `cv-formset-compact-fields`,
`cv-formset-compact-label`, `cv-formset-compact-child`), the `crud_views/formsets/compact_headings.html` include
(copies must keep `row gx-3 cv-formset-compact-headings`) and the six `--cv-*` tokens are theme-author material:
see [theming.md](theming.md).

---

## Validation and saving

`FormSetMixin` validates all formsets with the main form and saves main object, formsets and nested formsets in
one transaction (routed atomic; any failure rolls back everything). Invalid submissions re-render with HTTP 200
(modal: 422), and no save hooks run.

**Since 1.0.0rc1**, active formsets enforce row policy after cleaning and **before any save** (main, sibling or
nested), reapplied after every re-clean, so a custom `clean()` override cannot bypass it:

| Submission | Non-form error code (message) |
|---|---|
| Nonempty extra row (even DELETE-marked or nested-only) in an `edit_only` formset | `cv_additions_not_allowed` ("Additions are not allowed.") |
| Missing, malformed, foreign, queryset-filtered or mismatched existing row ID | `cv_invalid_row` ("Invalid row.") |

Membership uses the formset's authorized managed queryset and its database alias. Hiding the Add button is not
server policy. Keep `{{ formset.non_form_errors }}` and management forms in copied templates.

---

## The AJAX row endpoint

Clicking Add makes `formset.js` GET the same view URL with `template=<key path>` (e.g. `questions|choices`), `pk`,
`num`, `formset_parent_prefix_key`; `FormSetMixin` returns JSON `{"html": ..., "rows": [<form prefixes>]}`.
No wiring needed beyond `Formsets()`.

**Since 1.0.0rc1** the request is authorized and validated before rendering:

- First the editor page's own gates run: update views load via `get_object()` (Guardian object permission + action
  state; wrong/missing object or wrong URL parent = 404); create views run their dispatch gates (`add`
  permission, or parent permission + parent action state for nested creates). Denied = 403 (anonymous: login
  redirect). Inactive users get 403 on Guardian views.
- Then coordinates: `template` must be a declared path; `num` and indexes 1-9 ASCII digits; each identity must
  match the `FormSet.PK` grammar; root = the page's object (`None` on create); top-level index `0`, nested levels
  the declared child index; each saved identity must be a stored row whose FK points at the level above; after a
  `None` (unsaved) every deeper level is `None`. Any mismatch = **400**.
- Hand-built requests (custom JS, tests) must send exactly what the page renders. Second and later sibling
  children now keep their declared index (`books|memos` after `notes` uses index `1`).
- The endpoint decides who sees rows, not which choices a row's `ModelChoiceField` offers: restrict querysets in
  the form.

---

## JavaScript: events and initializers

**`cv:formset:row-added`** (since 0.29.4): bubbling `CustomEvent` on the new `div.cv-formset-row`,
`detail: {prefix, rows}`. Only the outermost inserted row fires; nested rows are inside `event.target`.

```javascript
document.addEventListener("cv:formset:row-added", (event) => initMyWidgets(event.target));
```

Core tooltips and conditional groups already listen, as do django-crud-views-extensions widgets (>= 0.3.3).
Related events: `cv:modal:loaded`, `cv:modal:unload` (both on `#cv-modal`).

**Since 1.0.0rc1:** `cv.initConditional(root=document)` and `cv.initFormsets(root=document)` are public,
repeat-safe initializers (no duplicate handlers). `root` may be a `Document`, `Element` or `DocumentFragment`.
Page load, `cv:modal:loaded` (incl. 422 re-renders) and `cv:formset:row-added` call them already; `cv:modal:unload`
releases bindings. Call them yourself only after inserting markup with your own code:

```javascript
cv.initConditional(root);   // root = inserted element or its owning form
cv.initFormsets(root);      // still needs jQuery
```

Controllers are scoped to the actual owning form (including `form=` attributes), so identical prefixes in separate
forms stay independent.

---

## Formset template contract

Copied `crud_views/formsets/*.html` overrides must keep: `cv-formset-content` with
`cv-data-formset-prefix`/`cv-data-formset`; `div.cv-formset-row` with `cv-data-formset-form-prefix`/
`cv-data-formset-form` and its containing `cv-data-formset-prefix`; management inputs, non-form errors, the form
via its helper, nested formsets inside the owning row; balanced wrappers (row-only fragments omit the outer
fieldset/content/management wrapper). Conditional formset wrappers render `x_formset.cv_toggle_field` as-is.

**Row controls** (`crud_views/formsets/control.html`, receives `form` and `formset`): native
`<button type="button">` with `cv-form-ctrl-add` / `-delete` / `-up` / `-down`, `cv-data-formset-form-prefix`, and
an accessible name. Rules since 1.0.0rc1:

- Delete eligibility is **`'DELETE' in form.fields`** (with `can_delete_extra=False`, extra rows have none), never
  `form.DELETE` truthiness or row position. A missing DELETE must not block Add/Move/submit.
- Add is governed by `not formset.edit_only`, Move by `formset.can_order`, independently.
- The delete button must carry both `data-cv-class="{% cv_button_class 'formset' 'control' %}"` and
  `data-cv-class-danger="{% cv_button_class 'formset' 'control-danger' %}"`, or the toggle no longer recolours.
- Class keys: `formset:control` (move/add), `formset:container` (button groups), `formset:control-danger`
  (row marked for deletion), `formset:legend`; restyle via `CRUD_VIEWS_BUTTON_CLASSES`
  ([buttons.md](buttons.md)).

```django
{% load crud_views i18n %}
<div class="cv-form-ctrl">
{% if formset.can_order %}
    <button type="button" class="cv-form-ctrl-up" aria-label="{% translate 'Move up' %}" cv-data-formset-form-prefix="{{ form.prefix }}">{% translate 'Move up' %}</button>
    <button type="button" class="cv-form-ctrl-down" aria-label="{% translate 'Move down' %}" cv-data-formset-form-prefix="{{ form.prefix }}">{% translate 'Move down' %}</button>
{% endif %}
{% if not formset.edit_only %}
    <button type="button" class="cv-form-ctrl-add" aria-label="{% translate 'Add row' %}" cv-data-formset-form-prefix="{{ form.prefix }}">{% translate 'Add row' %}</button>
{% endif %}
{% if 'DELETE' in form.fields %}
    <button type="button" class="cv-form-ctrl-delete" aria-label="{% translate 'Delete row' %}"
            data-cv-class="{% cv_button_class 'formset' 'control' %}"
            data-cv-class-danger="{% cv_button_class 'formset' 'control-danger' %}"
            cv-data-formset-form-prefix="{{ form.prefix }}">{% translate 'Delete row' %}</button>
{% endif %}
</div>
```

A copied `formset.html` with compact rows must emit `cv-formset-row-plain` first when
`row_legend is False or row_legend == ''` (not a truthiness test: `None` is the default), else
`cv-formset-row-bordered` when `compact_layout.row_border`.

---

## Conditional field-groups (checkbox)

Import everything from `crud_views.lib.conditional`: `ToggleSource`, `ModelFieldToggle`, `UIFieldToggle`,
`ValueToggle`, `QuerysetConditions`, `ConditionalGroup`, `ConditionalGroupFormMixin`, `ConditionalGroupModelForm`,
`ToggleGroup`, `ConditionalFormSet`. `toggle.js` ships via `{% cv_js %}`; JavaScript is presentation only, the
server enforces everything (JS-off and tampered POSTs included).

- `ConditionalGroup(toggle, fields, required=None, empty_values=None)`. `required=None` = all `fields` required
  while on; a list = that subset; `[]` = optional while on (never retains values while off).
- `ConditionalGroupFormMixin` goes **before** the form base; `ConditionalGroupModelForm` = mixin + `CrispyModelForm`.
- `ToggleGroup(toggle_field, *fields, css_class=None, legend=None)`: `toggle_field` is a field name or a toggle
  descriptor. `legend=` renders a `<fieldset>` whose legend uses class key `conditional:legend` (default `""`,
  since 1.0.0rc1). Without legend: a `<div>`.
- `ModelFieldToggle(name)`: an existing model/form field. `UIFieldToggle(name)`: a transient checkbox the mixin
  injects (no manual `BooleanField`); set its `initial` from the instance in `__init__` if needed.

```python
from crispy_forms.layout import Row
from crud_views.lib.conditional import ConditionalGroup, ConditionalGroupModelForm, ModelFieldToggle, ToggleGroup
from crud_views.lib.crispy import Column6

class RegistrationForm(ConditionalGroupModelForm):
    cv_conditional_groups = [
        ConditionalGroup(toggle=ModelFieldToggle("with_company"),
                         fields=["company_name", "vat_id"], required=["company_name"]),
    ]

    class Meta:
        model = Registration
        fields = ["name", "with_company", "company_name", "vat_id"]

    def get_layout_fields(self):
        return [Row(Column6("name"), Column6("with_company")),
                ToggleGroup("with_company", Row(Column6("company_name"), Column6("vat_id")),
                            legend="Company details")]
```

**Contract:** On = the `required` subset is enforced (the mixin disarms Django's field-level `required` for
group fields). Off = editable group fields get their clearing value on save, ordinary field errors on them are
suppressed and submitted values discarded. **Off is not a validation bypass** (changed in 1.0.0rc1): inherited
`clean()` non-field errors, model validation, uniqueness and DB constraints still apply. Server-side
`Field.disabled=True` beats clearing (trusted initial value kept).

---

## Clearing rules

**Changed in 1.0.0rc1:** off fields no longer all become `None`; each standard pair gets its native empty value.

| Editable form/model pair | Off value |
|---|---|
| Text field + nullable Char/Text/Email/URL/Slug | `None` |
| Text field + nonnullable `blank=True` text | `""` |
| Nonnullable `BooleanField` | `False` |
| Nullable `BooleanField` + `NullBooleanField` | `None` |
| Nullable integer/float/decimal/date/time/datetime/duration/UUID | `None` |
| Nullable `ForeignKey` + `ModelChoiceField` | `None` |
| `FileField` / `ImageField` | `False` (clears the reference; stored bytes are not deleted) |
| `ManyToManyField` + `ModelMultipleChoiceField` | `[]` (via `save_m2m()`) |
| Plain-form text / MultipleChoice / Boolean / NullBoolean | `empty_value` / `[]` / `False` / `None` |
| Choice field + nullable text or integer | `None` |
| Choice field + nonnullable `blank=True` text | `""` |
| Nonnullable numeric, nonnullable `blank=False` choice text, custom fields | **explicit `empty_values` required** |

Precedence: server-disabled field > explicit `empty_values` entry (`None`, `""`, `False`, `0`, `[]` all honored)
> inference. For files, `False`/`""` clear and `None` means "no change". Model defaults are not clearing values.
Unsupported automatic pairs fail **`crud_views.E312`** at startup (replaces warning `W320`); fields added at request
time raise `ImproperlyConfigured` naming group and field during `clean()`, even when the group is on.
A changed conditional state is saved even for an inline row whose `has_changed()` is false; blank extras are not
created. With `commit=False`, save the instance and call `save_m2m()`.

```python
ConditionalGroup(ModelFieldToggle("active"), ["attachment"], empty_values={"attachment": False})
```

---

## Choice-driven groups (`ValueToggle`)

*Since 1.0.0rc1 (#354).* `ValueToggle(name, values=[...])` activates a group when a native single-choice controller
has one of the listed values. Define each descriptor once and use it in **both** `ConditionalGroup` and
`ToggleGroup`. Several groups may follow one controller and several may be active at once.

```python
from crud_views.lib.conditional import ConditionalGroup, ConditionalGroupModelForm, ToggleGroup, ValueToggle

consumer = ValueToggle("kind", values=["consumer"])
business = ValueToggle("kind", values=["wholesale", "distributor"])

class CustomerForm(ConditionalGroupModelForm):
    cv_conditional_groups = [
        ConditionalGroup(consumer, ["consumer_note"], required=[]),
        ConditionalGroup(business, ["company", "price_tier", "payment_terms"],
                         required=["company", "price_tier"], empty_values={"payment_terms": "unset"}),
    ]

    class Meta:
        model = Customer
        fields = ["name", "kind", "consumer_note", "company", "price_tier", "payment_terms"]
        # widgets = {"kind": forms.RadioSelect}   # radio works too

    def get_layout_fields(self):
        return ["name", "kind",
                ToggleGroup(consumer, "consumer_note", legend="Consumer preferences"),
                ToggleGroup(business, "company", "price_tier", "payment_terms", legend="Business details")]
```

Rules (violations: `crud_views.E313` statically, `ImproperlyConfigured` at runtime):

- Controller: exact `forms.ChoiceField`/`TypedChoiceField` with exact `forms.Select` (single) or `forms.RadioSelect`,
  static choices (optgroups ok). No callable choices, subclasses, custom widgets, multiselect, relation-backed
  selectors (use `QuerysetConditions`). `TypedChoiceField` coercion only `str`/`int`/native text or integer model
  conversion, and every choice must round-trip (`"01"` -> `1` refused).
- `values`: nonempty collection of nonempty `str`/`int` (0 allowed), each a declared choice; exact token match
  (`0` == `"0"`, no case/whitespace folding); no duplicates, no bools/`None`, no empty values.
- Controlled fields of different groups must be disjoint; no group may control any controller.
- `ConditionalFormSet` refuses `ValueToggle` (checkbox toggles only).

Switching choices in the browser keeps unsaved entries; a successful save clears inactive groups (no history).

---

## Queryset-driven groups (`QuerysetConditions`)

*Since 1.0.0rc1 (#360).* For a native `ModelChoiceField` whose selected object's **category** (a direct attribute
or annotation, not its PK or label) decides which fields apply.

```python
from django.db.models import F
from crud_views.lib.conditional import ConditionalGroup, ConditionalGroupModelForm, QuerysetConditions, ToggleGroup

SERVICE = QuerysetConditions("service", conditional_key="conditional_category",
                             keys=("on_site", "remote", "general"))   # "general" activates nothing
VISIT = SERVICE.when("on_site")
REMOTE = SERVICE.when("remote")                                        # .when("a", "b") shares one group

class RequestForm(ConditionalGroupModelForm):
    service = forms.ModelChoiceField(queryset=Service.objects.annotate(conditional_category=F("category__code")))
    cv_conditional_groups = [
        ConditionalGroup(toggle=VISIT, fields=["visit_address"], required=["visit_address"]),
        ConditionalGroup(toggle=REMOTE, fields=["meeting_url"], required=["meeting_url"]),
    ]

    class Meta:
        model = ServiceRequest
        fields = ["service", "visit_address", "meeting_url"]

    def get_layout_fields(self):
        return ["service",
                ToggleGroup(VISIT, "visit_address", legend=_("On-site visit")),
                ToggleGroup(REMOTE, "meeting_url", legend=_("Remote meeting"))]
```

- Signature: `QuerysetConditions(controller, *, conditional_key, keys, allow_unmatched=False)`.
  `conditional_key` is one direct identifier: traverse relations with `annotate(...)`, never `"category__code"`.
  Keys: nonempty `str`/`int`/UUID, exact string tokens (`1` and `"1"` collide). `.when()` members must be declared.
- **Strict (default):** rendering checks every offered object; an undeclared category raises
  `QuerysetConditionCoverageError` (subclass of `ImproperlyConfigured`). POST checks the validated selected object;
  an unmatched selection becomes a controller form error. Declare categories that activate nothing in `keys`.
  `allow_unmatched=True` makes unknown categories activate no group instead.
- Restrict choices per request by replacing `self.fields["service"].queryset` after `super().__init__()`, keeping
  the annotation. A forged/stale PK or submitted category cannot activate fields.
- Controller bounds: exact stock single `Select`; selection key a unique scalar text/int/UUID field (PK or
  `to_field_name`). No AJAX/autocomplete, radio, multiselect, or whole-`ConditionalFormSet` activation.
- **All-no-fields guard:** if no category activates fields, register `ConditionalGroup(toggle=X.when(),
  fields=[], required=[])` **and** render `ToggleGroup(X.when())` (controller outside it) so GET still checks
  coverage. Compact rows insert the guard automatically.
- **Formset rows:** declare the same `cv_conditional_groups` on the row form. Classic rows need the `ToggleGroup`s
  in `InlineFormSet.get_helper_layout_fields()` (the helper owns row layout, not the form); inactive groups hide.
  Compact rows keep cells visible and **disable** inactive controls, with no extra code.
- Cost: one extra offered-object query per form and controller per render (N rows = N queries; no cache).

---

## Conditional formsets

A checkbox on the parent form toggles a whole **first-level** formset (nested: `crud_views.E310`).

```python
from crud_views.lib.conditional import ConditionalFormSet, ModelFieldToggle

sessions = FormSet(title=_("Sessions"), klass=SessionFormSet, fields=["title"], pk_field="id",
                   conditional=ConditionalFormSet(toggle=ModelFieldToggle("with_sessions"), on_off="skip"))
```

- `on_off`: `"skip"` (default) leaves existing rows untouched when off; `"purge"` deletes the formset's managed
  queryset on save, permanently, even with `can_delete=False`/`edit_only=True` (`crud_views.W321`). Only gate: the
  parent's change permission (no per-row delete check, also under Guardian). Runs in the save transaction.
- The toggle field is **never auto-injected** for formsets: use a model field, declare
  `forms.BooleanField(required=False)` on the parent form, or reuse a `UIFieldToggle` that a `ConditionalGroup` on
  the same form injects. Missing = `crud_views.E311`; otherwise the formset is permanently off, and with `purge`
  that deletes rows on every save.
- Toggles must be checkbox descriptors (`ValueToggle` and queryset toggles are refused). Off formsets ignore their
  management data.

---

## Conditional templates and browser behavior

**Breaking in 1.0.0rc1:** in `crud_views/conditional/toggle_group.html`, `cv_toggle_field` (and
`x_formset.cv_toggle_field` in `formsets.html`) is the **complete bound name** (`editor-0-active`), not the
declaration name. Render it directly; remove hand-added prefixes and suffix selectors. Full copy:

```django
{% if cv_toggle_diagnostic %}<div class="cv-queryset-condition-error" role="alert">{{ cv_toggle_diagnostic }}</div>{% endif %}
{% if not cv_toggle_guard %}
{% if cv_toggle_legend %}
<fieldset cv-data-toggle-group cv-data-toggle-field="{{ cv_toggle_field }}"{% if cv_toggle_values %} cv-data-toggle-values="{{ cv_toggle_values }}"{% endif %}{% if cv_toggle_kind %} cv-data-toggle-kind="{{ cv_toggle_kind }}"{% endif %} class="{{ cv_toggle_css }}">
    <legend>{{ cv_toggle_legend }}</legend>
    {{ cv_toggle_inner }}
</fieldset>
{% else %}
<div cv-data-toggle-group cv-data-toggle-field="{{ cv_toggle_field }}"{% if cv_toggle_values %} cv-data-toggle-values="{{ cv_toggle_values }}"{% endif %}{% if cv_toggle_kind %} cv-data-toggle-kind="{{ cv_toggle_kind }}"{% endif %} class="{{ cv_toggle_css }}">
    {{ cv_toggle_inner }}
</div>
{% endif %}
{% endif %}
```

- Never add `|safe` to `cv_toggle_values` (escaped JSON). Keep `cv_toggle_kind` (`queryset` + `[]` = inactive
  group); keep the diagnostic outside the wrapper; honor `cv_toggle_guard` (emit no container).
- To adopt the legend class: `{% load crud_views %}` and `<legend class="{% cv_button_class 'conditional' 'legend' %}">`.
- Compact queryset cells carry `cv-data-toggle-disable-only`.

Browser behavior: visibility is immediate; values survive off/on; a control is enabled only if its own disabled
baseline and all bound ancestor groups allow it; management inputs stay enabled; focus inside a hidden group moves
to the controller, then an ancestor toggle, then the form; a non-cancelled native reset resynchronizes. Two
checkboxes with the same name in one form log `console.warn("crud_views: ambiguous conditional toggle", name)` and
the group stays unmanaged (or keeps its last state) until exactly one remains and `cv.initConditional(root)` runs.

---

## System checks

| ID | Level | Meaning |
|---|---|---|
| `crud_views.E300` | Error | `can_order` formset (or ordered view) without `django-ordered-model` |
| `crud_views.E310` | Error | `conditional=` on a nested formset |
| `crud_views.E311` | Error | Toggle/controller of a `ConditionalGroup` or `ConditionalFormSet` missing from the form (and not group-injected) |
| `crud_views.E312` | Error | No automatic clearing value for an editable field pair; set `empty_values` (since 1.0.0rc1, replaces `W320`) |
| `crud_views.E313` | Error | Invalid `ValueToggle` controller/values, overlapping controlled fields, controlled controller, bad `required` subset (since 1.0.0rc1) |
| `crud_views.W321` | Warning | `on_off="purge"` on a formset with `can_delete=False` / `edit_only=True` |
