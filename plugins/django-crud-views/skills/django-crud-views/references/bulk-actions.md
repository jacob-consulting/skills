# Bulk actions (since 1.0.0rc1)

Current-page bulk selection on table and card views and the action form views that review and execute a selection
(#387): opting in, defining destinations, permissions and scope, confirmation, eligibility, delete and row-locking
recipes, templates, JavaScript and system checks. Tables and cards themselves are in [lists-and-cards.md](lists-and-cards.md);
button classes and the bulk button leaf in [buttons.md](buttons.md).

Contents: [Model](#model) - [Basic usage](#basic-usage) - [Source: tables and cards](#source-tables-and-cards) -
[Which actions a user sees](#which-actions-a-user-sees) - [Destination](#destination) - [Submission flow](#submission-flow) -
[Confirmation](#confirmation) - [Eligible and blocked records](#eligible-and-blocked-records) -
[Scope and permissions](#scope-and-permissions) - [Selection limit](#selection-limit) - [Messages, success and Cancel](#messages-success-and-cancel) -
[Bulk delete](#bulk-delete) - [Row locking](#row-locking) - [Templates and buttons](#templates-and-buttons) -
[JavaScript](#javascript) - [System checks](#system-checks) - [Limits](#limits)

## Model

The selection is **explicit and current-page only**: no cross-page selection, no "select all matching", nothing is
remembered between pages or after returning. A source view offers buttons for registered destination views in the
**same ViewSet**; each destination owns admission, scope, eligibility, confirmation and the write.

All public names come from `crud_views.lib.bulk`:

| Class | Purpose |
|---|---|
| `BulkSelectionMixin` | opt a table or card source into checkboxes and the action toolbar |
| `BulkFormViewPermissionRequired` | the (only) destination class: non-object custom form view that resolves, reviews and executes |
| `BulkConfirmForm` | default fieldless `CrispyForm` with Confirm and Cancel |

## Basic usage

```python
import django_tables2 as tables
from crud_views.lib.bulk import BulkFormViewPermissionRequired, BulkSelectionMixin
from crud_views.lib.table import Table
from crud_views.lib.views import ListViewPermissionRequired, ListViewTableMixin
from crud_views.lib.viewset import ViewSet

document_viewset = ViewSet(model=Document, name="bulk_document", prefix="document")

class DocumentTable(Table):
    title = tables.Column()

class DocumentListView(BulkSelectionMixin, ListViewTableMixin, ListViewPermissionRequired):
    cv_viewset = document_viewset
    table_class = DocumentTable
    cv_bulk_actions = ("archive",)                 # tuple of destination cv_keys

class ArchiveDocumentsView(BulkFormViewPermissionRequired):
    cv_viewset = document_viewset
    cv_key = "archive"
    cv_path = "archive"
    cv_permission = "change"                       # set explicitly; default is None
    cv_action_label_template_code = "Archive selected documents"   # review page header
    cv_action_short_label_template_code = "Archive"                # toolbar button text
    cv_icon_action = "fas:box-archive"
    cv_success_key = "list"
    cv_atomic = True

    def cv_bulk_check(self, obj):                  # read-only business rule
        return ["Locked documents cannot be archived."] if obj.is_locked else []

    def cv_form_valid(self, context):              # the write; required (viewset.E279)
        for document in self.cv_bulk_objects:
            document.is_archived = True
            document.save(using=self.cv_get_db_alias(), update_fields=["is_archived"])
```

Include `document_viewset.urlpatterns` as usual. The destination's short label + `cv_icon_action` label its toolbar
button; its full label is the review header (read-only property `cv_bulk_header`). There is no separate bulk caption.

## Source: tables and cards

```python
class DocumentCardListView(BulkSelectionMixin, CardListViewPermissionRequired):
    cv_viewset = document_viewset
    cv_bulk_actions = ("archive", "bulk_delete")
    cv_card_actions = [CardAction(key="detail")]
```

- **MRO:** put `BulkSelectionMixin` before `ListViewTableMixin` (or before the card base). `ListViewTableMixin.get_table_kwargs`
  does not call `super()`, so placing the mixin after it silently loses the selection column. Only a mixin that does
  not define `get_table_kwargs` may precede it.
- Tables get a prepended non-orderable checkbox column named `cv_bulk_select` (reserve the name; it is moved to the
  front even with a `Meta.sequence`). Cards get the checkbox from the grid wrapper (class keys `bulk:card-cell`,
  `bulk:card-select`), so a custom `cv_card_template` needs no selection markup.
- Labels and the review list use `str(record)`: load what `__str__` reads (`select_related`) to avoid N+1 queries.
- One bulk source per page. The source must be an ORM table list or card view (`viewset.E273`); Resources are not
  supported.
- `cv_bulk_form_id` (default `"cv-bulk-selection"`) is the toolbar form id that checkboxes reference via `form=`.

## Which actions a user sees

For each key in `cv_bulk_actions`, in order, once per request (never per record), the source runs the shared link
check: known ancestor gates aligned with the destination's ancestry (destination requirements, so a write action
hides when the user has parent `view` but not `change`), then `cv_has_access(user, None)`, then
`cv_action_enabled(user, obj)` with `obj` = `None` (top level) or the URL parent (nested). An earlier denial skips
later hooks; a missing immediate parent makes a nested destination unavailable.

- A denied action leaves **no markup** (not a disabled button). If nothing is offered, there is no toolbar, no
  selection column and no card checkboxes; the page looks like a plain list.
- Display only: the destination re-checks everything on every POST.
- `cv_bulk_has_permission` and `cv_bulk_check` are **not** called while rendering the list.
- Admission is evaluated in Python before rendering, so configuration errors and hook exceptions propagate.
- The toolbar uses `cv_has_access`, not `has_permission`. A destination whose `has_permission` admits more users
  must override `cv_has_access` the same way, or those users never see the button. There is no setting to disable
  the toolbar check.

## Destination

`BulkFormViewPermissionRequired` (bases: `MessageMixin`, `CrispyViewMixin`, `CustomFormNoObjectViewPermissionRequired`):

| Attribute / hook | Default | Notes |
|---|---|---|
| `cv_permission` | `None` | set to a permission-map key (`"change"`, `"delete"`, ...) |
| `cv_bulk_confirm` | `True` | see [Confirmation](#confirmation) |
| `cv_bulk_max` | `100` | positive `int`, not `bool` (`viewset.E277`) |
| `form_class` | `BulkConfirmForm` | must be a `CrispyForm` subclass (`viewset.E278`); a form with fields = input action |
| `cv_object` | `False` | must stay `False` (`viewset.E279`) |
| `cv_bulk_objects` | `()` | set per request: tuple of fresh eligible instances; read it in `cv_form_valid` and templates |
| `cv_bulk_has_permission(obj)` | `True` | per-record permission, read-only bool |
| `cv_bulk_check(obj)` | `[]` | list of business-rule reasons that block the record, read-only |
| `cv_form_valid(context)` | no-op | **the write**; must be overridden (`viewset.E279`, even if you write in `cv_form_valid_hook`) |
| `cv_action_variant` | inherited (`secondary`) | toolbar button variant; set `"danger"` for destructive actions |
| `cv_modal` | | modal review unsupported: `True` fails `viewset.E251` |
| `cv_context_actions` | `["home"]` | |
| `template_name` / `cv_content_template` | `crud_views/view_bulk_form.html` / `crud_views/view_bulk_form.content.html` | |
| `cv_message_template` | `crud_views/snippets/message/bulk.html` | |

`cv_atomic`, `cv_get_db_alias()`, `cv_on_commit`, `cv_success_key(s)`, `cv_cancel_key(s)` keep their normal meaning
([form-views.md](form-views.md)). A plain GET redirects back (see [Cancel](#messages-success-and-cancel)).

## Submission flow

Reserved POST prefix `cv_bulk_`:

| Field | Meaning |
|---|---|
| `cv_bulk_ids` | repeated candidate pks |
| `cv_bulk_blocked_ids` | repeated previously excluded pks (informational) |
| `cv_bulk_stage` | exactly one of `review` / `execute` |

1. The toolbar posts (CSRF, native `formaction` per destination) with stage `review`.
2. Destination admission (permission + ancestors) runs before resolution. Then: count bound, parse/dedupe keys,
   resolve within scope, `cv_bulk_has_permission`, then `cv_bulk_check`. The review shows an unbound form and the
   eligible / blocked groups.
3. Confirm posts stage `execute` to the same URL (multipart, so file fields work; origin query kept). Inside
   `cv_get_atomic()`: fresh resolution and eligibility, `cv_post_hook`, form validation, `cv_form_valid`,
   `cv_form_valid_hook`; `cv_on_commit` via `transaction.on_commit`.

`cv_form_valid_process` is **not called** on a bulk destination; overriding it does nothing. Keep `cv_post_hook`, form
validation and both item hooks read-only. Preserve `super()` in the success hook if `MessageMixin` should queue its
message.

## Confirmation

An action "requires input" when its form class **declares fields** (use a `CrispyForm` subclass).

| `cv_bulk_confirm` | Input | Selection | Outcome |
|---|---|---|---|
| `True` | either | at least one eligible | review + form, then execute |
| `False` | no fields | all eligible | execute immediately after the checks |
| `False` | no fields | some blocked | review; nothing written until confirmed |
| `False` | fields | at least one eligible | review + input form |
| either | either | all blocked | blocked list and Cancel only, no execute button |

The review is always a full page.

## Eligible and blocked records

- Eligibility runs once per request, inside the transaction on any request that can write.
- Blocked rows are informational; they cannot be re-included on the review. An excluded record stays excluded even if
  it becomes eligible; reselect it from the source.
- If a candidate loses eligibility before execution, nothing is written and the review is shown again with fresh
  groups ("The eligible selection changed..."). Form errors also keep the groups.
- Missing, out-of-scope and permission-denied records share one anonymous "unavailable" message; business-rule blocks
  show the record name and reasons. Reasons are rebuilt on the server, never trusted from POST.
- There is no stored or signed review: an authorized direct `execute` POST runs all checks but the server does not prove
  the user saw a review.

## Scope and permissions

Invariant: **submitted IDs ∩ ViewSet queryset ∩ destination `get_queryset()` ∩ parent scope** (parent from the
destination URL). A filter that exists only on the source list is **not** an authorization gate; put shared
restrictions in the ViewSet queryset or a function used by both. A destination may narrow, never widen.

The destination enforces independently of the toolbar:

- Nested ancestor write rules: immediate parent needs `change`, farther ancestors `view` (403 otherwise).
- Per-record permission via `cv_bulk_has_permission` on submission only. A user with the model permission but no grant
  on any selected record gets an all-blocked review.

With Guardian, the default hook adds no object check; implement it:

```python
class GuardianArchiveDocumentsView(ArchiveDocumentsView):
    def cv_bulk_has_permission(self, obj):
        return self.request.user.has_perm("documents.change_document", obj)
```

`crud_views_guardian.W002` warns when a destination on a Guardian ViewSet inherits the default hook; if
`get_queryset()` already enforces the full item policy, add it to `SILENCED_SYSTEM_CHECKS`. W002 appears in
`manage.py check`, not on the manage page ([guardian.md](guardian.md)). Extra form choices (e.g. an owner picker) need
their own queryset scope.

## Selection limit

`cv_bulk_max` (default 100) counts candidate + excluded IDs before loading records, on both stages. Empty or oversized
selections redirect back with a warning and no writes. Invalid keys, duplicate stage fields or overlapping candidate /
excluded lists give HTTP 400. `viewset.W274` warns when the source's declared `paginate_by` / `table_pagination`
`per_page` exceeds a destination's limit (not page sizes computed in `get_paginate_by()`; nothing for unpaginated
sources). Above about 990 records also raise `DATA_UPLOAD_MAX_NUMBER_FIELDS` (default 1000).

## Messages, success and Cancel

- Default message (`crud_views/snippets/message/bulk.html`): "1 record processed." / "N records processed." Your own
  `cv_message_template_code` owns wording and plurals, e.g.
  `"{% load i18n %}{% blocktranslate count count=view.cv_bulk_objects|length %}{{ count }} document archived.{% plural %}{{ count }} documents archived.{% endblocktranslate %}"`.
  The message is queued inside the transaction, so a later exception can roll back writes while the message still shows.
- Success goes to `cv_success_key`, or to the source when its origin is in `cv_success_keys` (e.g. `["list", "card"]`),
  using the plain URL (a persisted filter is restored by the source itself).
- Cancel, the warning redirect and a plain GET return to the source page with filter, sort and page when its origin is
  accepted; else `cv_cancel_key`; else the success URL (not access-checked). The all-blocked page's Cancel follows the
  same three steps, so it always has a way back.
- `cv_cancel_keys = "auto"` accepts the standard `list` and `card` origins; other source keys must be listed.
  `viewset.W275` warns when a source origin is not accepted.
- The stock Cancel button needs JavaScript; `CRUD_VIEWS_BUTTON_CLASSES = {"form:cancel-tag": "a"}` makes it a native
  link ([buttons.md](buttons.md)).

## Bulk delete

Offer it only when you can explain what deleting each root means. Share the protection rule with the single-record
delete view:

```python
def document_delete_errors(document):
    return [_("Locked documents cannot be deleted.")] if document.is_locked else []

class DocumentDeleteView(CrispyViewMixin, MessageMixin, DeleteViewPermissionRequired):
    cv_viewset = cv_document
    form_class = CrispyDeleteForm
    def cv_check_delete_protection(self):
        return document_delete_errors(self.object)

class DeleteDocumentsView(BulkFormViewPermissionRequired):
    cv_viewset = cv_document
    cv_key = "bulk_delete"
    cv_path = "bulk-delete"
    cv_permission = "delete"
    cv_icon_action = "delete"
    cv_action_variant = "danger"
    cv_action_label_template_code = _("Delete selected documents")
    cv_action_short_label_template_code = _("Delete")
    cv_success_key = "list"

    def cv_bulk_check(self, obj):
        return document_delete_errors(obj)

    def cv_form_valid(self, context):
        for document in self.cv_bulk_objects:
            document.delete(using=self.cv_get_db_alias())
```

For models with related records, add `crud_views.lib.deletion.inspect_deletion(obj, using=self.cv_get_db_alias())`
(provisional API) to the check: block when `inspection.related.protected` or `not inspection.complete`. It supplies no
permissions and does not prove signal/external effects. Cascades can delete descendants listed as blocked (a folder
with a locked subfolder): block the parent too if they must survive. Delete errors are not caught; with
`cv_atomic = True` they roll back the whole submission. No retries or delivery guarantees.

## Row locking

The library takes no locks. Lock inside `cv_form_valid` (already in the transaction), compare counts and re-check:

```python
def cv_form_valid(self, context):
    keys = [obj.pk for obj in self.cv_bulk_objects]
    rows = list(self.cv_viewset.model._default_manager.using(self.cv_get_db_alias())
                .select_for_update().filter(pk__in=keys))
    if len(rows) != len(keys) or any(self.cv_bulk_check(obj) for obj in rows):
        raise DocumentChanged("Selection changed")   # rolls back everything
    ...
```

This re-check uses the default manager; re-apply your scoped queryset and `cv_bulk_has_permission` yourself if those can
change. Never put `select_for_update()` in `get_queryset()`: the review runs outside the transaction.

## Templates and buttons

| Template | Role |
|---|---|
| `crud_views/view_bulk_form.html`, `crud_views/view_bulk_form.content.html` | review page / content (holds hidden transport fields) |
| `crud_views/snippets/bulk/blocked.html` | blocked records with reasons |
| `crud_views/snippets/bulk/eligible.html` | eligible count and names |
| `crud_views/snippets/bulk_toolbar.html` | source toolbar (renders nothing when no action offered) |
| `crud_views/columns/bulk_select.html` | table checkbox cell |
| `crud_views/tags/button/bulk.html` | one toolbar submit button (leaf) |
| `crud_views/snippets/message/bulk.html` | result message |

Review snippet context `bulk_review`: `objects` (eligible instances) and `blocked` (items with `pk`, `label` (`None`
when unavailable), `reasons`).

A project overriding the stock list or card content template includes the toolbar itself:
`{% include "crud_views/snippets/bulk_toolbar.html" %}`. A card template drawing its own selection cell wraps it in
`{% if view.cv_bulk_buttons %}...{% endif %}`. Do **not** test `view.cv_bulk_actions` (the configured tuple stays
truthy for a user offered nothing); `cv_bulk_buttons` is internal and may change.

Toolbar buttons are native submit buttons (`name="cv_bulk_stage" value="review"`, per-destination `formaction`). Text,
hidden text and tooltip are the destination's short label; icon `cv_icon_action`; variant the destination's
`cv_action_variant` (the source's variant does not apply). Label mode comes only from
`CRUD_VIEWS_LABEL_MODE_DEFAULTS["bulk"]` (default `"both"`; no per-action map). Class keys `bulk:<variant>`
(+ mode suffixes) and the seven structural `bulk:*` keys, plus the leaf contract, are in [buttons.md](buttons.md).
`{% cv_button "bulk" %}` is not supported.

## JavaScript

`crud_views/js/bulk.js` ships with the package scripts rendered by `{% cv_js %}`. It adds "Select this page", a
selected count and disables action buttons while nothing is selected; no persistence, no requests. Without
JavaScript, checkboxes and buttons still post natively (empty submissions get a warning). Use the source on a full page,
not inside a native `<dialog>`. Data attributes: `data-cv-bulk`, `data-cv-bulk-item`, `data-cv-bulk-all`,
`data-cv-bulk-count`, `data-cv-bulk-action`, `data-cv-bulk-enhanced`.

## System checks

| ID | Meaning |
|---|---|
| `viewset.E271` | `cv_bulk_actions` must be a tuple of unique non-empty strings (a list fails) |
| `viewset.E272` | each key must name a registered `BulkFormViewPermissionRequired` in the same ViewSet |
| `viewset.E273` | source must be an ORM table list or card view |
| `viewset.W274` | declared page size exceeds a destination's `cv_bulk_max` |
| `viewset.W275` | destination's Cancel does not accept the source origin |
| `viewset.E276` | destination needs an ORM model with a single scalar pk |
| `viewset.E277` | `cv_bulk_max` must be a positive int, not bool |
| `viewset.E278` | `form_class` must be a `CrispyForm` subclass |
| `viewset.E279` | implement `cv_form_valid` and keep `cv_object = False` |
| `crud_views_guardian.W002` | Guardian destination inherits default `cv_bulk_has_permission` |

Existing permission, modal (`E251`), label, success-key and cancel-key checks also apply.

## Limits

- Default database only, single scalar pk (int, UUID, string). ViewSet queryset, `get_queryset()`, `cv_get_db_alias()`,
  each record's db and router write db must all be `default`, else the whole request raises `ImproperlyConfigured`.
- Querysets must be unsliced model querysets of the ViewSet model; `values()` / `values_list()` are unsupported and
  not detected by a check.
- Not included: cross-page selection, select all matching, drafts, signed selections or receipts, modal review,
  automatic delete previews, adapting single-record actions, library row locking, composite keys, Resources, other
  database aliases.
