# Form, delete and action views

Create, update, delete, custom-form and one-click action views: their classes, the Cancel and success redirect
targets, delete previews, protection and custom deletion effects, modal rendering, and the write lifecycle
(transactions, `cv_on_commit`, hook order). Form-button styling (classes, variants, label modes, cancel links) is in
[buttons.md](buttons.md); per-object Guardian delete details in [guardian.md](guardian.md).

**Contents:** [View classes](#view-classes) · [Create and update](#create-and-update) ·
[Cancel and success targets](#cancel-and-success-targets) · [DeleteView](#deleteview) ·
[Custom form views](#custom-form-views) · [Action views](#action-views) · [Modals](#modals) ·
[Transactions and hooks](#transactions-and-hooks) · [Form page templates](#form-page-templates)

---

## View classes

All import from `crud_views.lib.views` (the four custom-form classes and `ManageView` are exported there
since 1.0.0rc1; `crud_views.lib.views.form` still works).

| Class | Default `cv_permission` | Modal (`cv_modal`) | POST handler |
|---|---|---|---|
| `CreateView` / `CreateViewPermissionRequired` | `"add"` | no (`viewset.E251`) | form |
| `UpdateView` / `UpdateViewPermissionRequired` | `"change"` | no (`viewset.E251`) | form |
| `DeleteView` / `DeleteViewPermissionRequired` | `"delete"` | yes | delete |
| `CustomFormView` / `CustomFormViewPermissionRequired` | `"view"` | yes | form |
| `CustomFormNoObjectView` / `CustomFormNoObjectViewPermissionRequired` | `"view"` | yes | form |
| `ActionView` / `ActionViewPermissionRequired` | `"change"` | no | action |

Form views add `CrispyViewMixin` (passes `cv_view` to the form so it can build the Submit/Cancel buttons) and,
for a flash message, `MessageMixin` with `cv_message_template_code` (`{{ object }}` available). Messages render
via `{% cv_messages %}` in the base template.

---

## Create and update

```python
from crispy_forms.layout import Row
from django.utils.translation import gettext_lazy as _
from crud_views.lib.crispy import Column4, CrispyModelForm, CrispyViewMixin
from crud_views.lib.views import (
    CreateViewParentMixin, CreateViewPermissionRequired, MessageMixin, UpdateViewPermissionRequired,
)

class AuthorCreateForm(CrispyModelForm):
    submit_label = _("Create")
    class Meta:
        model = Author
        fields = ["first_name", "last_name", "pseudonym"]
    def get_layout_fields(self):
        return Row(Column4("first_name"), Column4("last_name"), Column4("pseudonym"))

class AuthorUpdateForm(AuthorCreateForm):          # reuse the create form, change only the label
    submit_label = _("Update")

class AuthorCreateView(CrispyViewMixin, MessageMixin, CreateViewPermissionRequired):
    form_class = AuthorCreateForm
    cv_viewset = cv_author
    cv_message_template_code = "Created author »{{ object }}«"

class AuthorUpdateView(CrispyViewMixin, MessageMixin, UpdateViewPermissionRequired):
    form_class = AuthorUpdateForm
    cv_viewset = cv_author
    cv_message_template_code = "Updated author »{{ object }}«"

# child of a ParentViewSet: sets the FK to the URL's parent before saving
class BookCreateView(CrispyViewMixin, MessageMixin, CreateViewParentMixin, CreateViewPermissionRequired):
    form_class = BookCreateForm
    cv_viewset = cv_book
```

Defaults: `cv_success_key = "list"`, `cv_cancel_key = "list"`, `cv_cancel_keys = "auto"`, `cv_success_keys = None`;
`cv_context_actions` create `["home", "create"]`, update/delete `["home", "detail", "update", "delete"]`.
`Column1`..`Column12` are in `crud_views.lib.crispy` (default `col-md-N`, restyled via `form:column-N` keys, see
[buttons.md](buttons.md)). Form building blocks (`CrispyForm`, formsets, conditional groups) are in
[forms-and-formsets.md](forms-and-formsets.md).

Button hooks on `CrispyModelForm` / `CrispyForm` (what a form author writes; styling in [buttons.md](buttons.md)):

| Hook | Returns | Notes |
|---|---|---|
| `submit_label`, `submit_icon` (`"save"`) | attrs | label/icon of Submit |
| `get_submit_button_kwargs()` | `dict` | default `{"name": "submit", "value": submit_label}` |
| `get_submit_button()` | `Submit` | |
| `get_cancel_button_kwargs()` | `dict` | `name="reset"`, `value`, `data_cv_cancel_url` |
| `get_cancel_button()` | **`Button \| None`** (since 1.0.0rc1) | `None` when no accessible Cancel destination exists |
| `get_form_actions()` | `FormActions` | must filter out `None` buttons |

Button values/labels are literal text since 1.0.0rc1: `Submit("submit", "{{ request.user }}")` shows the braces.
Compute dynamic labels in `get_submit_button_kwargs()` (`self.cv_view.request` is available). A `tag=` keyword
accepts only `None`, `"button"`, `"a"`; anything else raises `ValueError`. The old tags `cv_submit_button`,
`cv_cancel_button`, `cv_delete_button` are removed.

---

## Cancel and success targets

*Cancel since 0.21.0, success since 0.26.0, dynamic `"auto"` Cancel since 1.0.0rc1.*

### Cancel (`cv_cancel_keys`, default `"auto"` since 1.0.0rc1)

Create/Update/Delete/CustomForm/CustomFormNoObject views default to `cv_cancel_keys = "auto"`: Cancel returns to an
accessible registered `list` or `card` origin, and object forms also to same-object `detail` (detail → create is
excluded). An explicit list allows other registered keys. The link into the form carries the origin key plus
**signed captured query state** (filters, ordering, page, repeated and empty values), so Cancel restores the list
exactly as it was. Same ViewSet and parent coordinates only; no external return path.

| Setting | Meaning |
|---|---|
| `cv_cancel_keys = "auto"` | default on form views (base `CrudView` default is `None`) |
| `cv_cancel_keys = ["list", "contact"]` | explicit allowed origins; each must be registered (`viewset.E252`) |
| `cv_cancel_keys = None` or `[]` | no origin selection: always the static `cv_cancel_key` |
| `cv_cancel_key = "list"` | static fallback (default; resolves to `card` when no list exists) |
| `cv_cancel_key = None` | fallback is the **current view** (singular `None` differs from plural `None`!) |

Resolution: accessible allowed origin → accessible fallback → **Cancel omitted** (the form still submits). Access
checks (core/Guardian permissions, parent/ancestor rules, action state) apply to the destination independently of
the permission to submit the form. A fallback that is needed but has no usable registered route is a configuration
error: startup `viewset.E256`, runtime `ImproperlyConfigured` (`viewset.E255` is the unrelated context-button check).

```python
class StaticCancelMixin:          # put before the form view in the bases
    cv_cancel_keys = None
    cv_cancel_key = "list"

class CustomOriginCancelMixin:
    cv_cancel_keys = ["list", "contact"]   # "contact" must be registered and usable
    cv_cancel_key = "list"
```

APIs:

- `view.cv_get_cancel_url(obj=None, user=None, request=None) -> str | None` (defaults: `view.object`,
  `request.user`, `view.request`; a request is required).
- Template tag `{% cv_cancel_url as url %}` (context-taking, `obj=None` optional; needs `view` and `request`).
- `cv_get_cancel_key()` still exists but is only a key helper: it does **not** do the permission omission or query
  restoration. The 0.x recipe `{% cv_context_url view.cv_get_cancel_key as url %}` is unsupported for Cancel.

```django
{% load crud_views i18n %}
{% cv_cancel_url as url %}
{% if url %}<a href="{{ url }}" class="btn btn-secondary">{% translate "Cancel" %}</a>{% endif %}
```

Keep autoescaping; never `|safe` the URL. Custom form-action groups must filter the possibly-`None` Cancel and keep
the page-owned form (`helper.form_tag = False`):

```python
from crispy_forms.bootstrap import FormActions
from crispy_forms.helper import FormHelper
from crispy_forms.layout import Layout

class CancelAwareActionsMixin:          # before your CrispyModelForm subclass
    def get_form_actions(self):
        buttons = [self.get_submit_button(), self.get_cancel_button()]
        return FormActions(*[b for b in buttons if b is not None])

class CancelAwareDeleteHelperMixin:     # before your CrispyDeleteForm subclass
    @property
    def helper(self):
        helper = FormHelper()
        helper.form_tag = False
        buttons = [self.get_delete_button(), self.get_cancel_button()]
        helper.layout = Layout("confirm", FormActions(*[b for b in buttons if b is not None]))
        return helper
```

The cancel button stays a `<button data-cv-cancel-url=...>` by default; to render a real `<a href>` set the class key
`form:cancel-tag` to `"a"` (or `tag="a"` on one button), see [buttons.md](buttons.md).

### Success (`cv_success_keys`)

A successful submit redirects to `cv_success_key` (`"list"`). With `cv_success_keys = ["list", "detail"]` it
returns to the origin the user came from when that key is listed and registered (`cv_get_success_key()`), else to
`cv_success_key`. Save keeps key-based resolution and does **not** restore Cancel's captured query.

- Cancel and success lists resolve independently; a link carries the origin if either list allows it.
- Object views (`detail`) need a persisted object: fine after create/update/custom form, never after delete.
  `viewset.E254` rejects object views in a delete view's `cv_success_key` or `cv_success_keys`.
- Also honoured by `ActionView`, `OrderedUpView` / `OrderedDownView` and workflow views.
- `viewset.E253`: unregistered key in `cv_success_keys` (`"list"` accepted when only a card view exists).
- Modal success puts the resolved URL in `X-CV-Redirect`.

### Origin parameter and links

`CRUD_VIEWS_ORIGIN_PARAM` (default `cv_from`; renamed from `CRUD_VIEWS_CANCEL_ORIGIN_PARAM` in 0.26.0; must match
`^[a-z][a-z0-9_]*$`, else `crud_views.E103`). Derived reserved names `<param>_cancel` (signed capture) and
`<param>_restore`. Generated link hrefs therefore changed in 1.0; tests asserting exact old URLs must follow the
emitted links. Signatures authenticate but do not encrypt query data. Details: [settings.md](settings.md).

The origin survives validation errors only because forms post to `request.get_full_path`; a template posting to
`request.path` drops it. Code that builds sibling links itself (columns, theme tags) must use
`view.cv_get_link_url(view.cv_get_cls("update"), "update", obj=record)`; plain `cv_get_url` never carries the origin.
Polymorphic type selectors forward Cancel state into the concrete create view.

---

## DeleteView

```python
from crud_views.lib.crispy import CrispyDeleteForm, CrispyViewMixin
from crud_views.lib.views import DeleteViewPermissionRequired, MessageMixin

class AuthorDeleteView(CrispyViewMixin, MessageMixin, DeleteViewPermissionRequired):
    form_class = CrispyDeleteForm
    cv_viewset = cv_author
    cv_message_template_code = "Deleted author »{{ object }}«"
```

| Attribute | Default | Meaning |
|---|---|---|
| `cv_success_key` | `"list"` | must not be an object view (`viewset.E254`) |
| `cv_show_related_objects` | `False` | show preview labels/tree/summary (inspection and blocking run regardless) |
| `cv_link_related_objects` | `False` | link selected cascade objects to their `detail` views |
| `cv_delete_preview_limit` | unset → `CRUD_VIEWS_DELETE_PREVIEW_LIMIT` (50) | positive `int` cap or explicit `None` = unlimited (since 1.0.0rc1) |
| `cv_atomic` | `True` | wrap deletion in a transaction |

### HTTP methods (since 1.0.0rc1)

Only GET (confirmation page) and POST (validated deletion) work. HTTP `DELETE` returns **405** on every package
delete view (core, Guardian, polymorphic); 0.x silently deleted via Django's `DeletionMixin.delete()`, skipping the
form, protection and hooks. Adding `"delete"` back to `http_method_names` does not reopen it; `Allow`/`OPTIONS`
never list it. The 405 comes after login/permission/parent gates (anonymous → login redirect, no permission → 403).
Clients and tests must post the form: `client.post(url, {"confirm": True})`.

### Confirmation form and delete button

`CrispyDeleteForm` has one `confirm` `BooleanField` and a Delete submit (`delete_icon = "delete"`). A click posts
`confirm` and `delete=Delete`; posting `{"confirm": True}` alone is enough. Change the label via the kwargs hook:

```python
class AuthorDeleteForm(CrispyDeleteForm):
    def get_delete_button_kwargs(self) -> dict:      # default {"name": "delete", "value": _("Delete")}
        return {**super().get_delete_button_kwargs(), "value": _("Delete author")}
    # get_delete_button() -> Submit(slot="form:delete", icon=delete_icon, **kwargs)
```

### Custom protection

```python
class PublisherDeleteView(CrispyViewMixin, MessageMixin, DeleteViewPermissionRequired):
    form_class = CrispyDeleteForm
    cv_viewset = cv_publisher

    def cv_check_delete_protection(self) -> list[str]:
        if self.object.books.filter(is_published=True).exists():
            return ["Cannot delete a publisher with published books."]
        return []
```

Runs while building the GET and POST context: with errors the whole form is **not rendered**, only the alert
(`crud_views/snippets/delete/protection_errors.html`). On POST it is re-checked before writing. For submit-time
checks, subclass `CrispyDeleteForm` and raise `ValidationError` in `clean()`. Checks do not lock rows.

### Protected objects and blocked deletions (since 1.0.0rc1)

`PROTECT`/`RESTRICT` relations (plus provider-reported protected rows) block deletion. Every delete GET/POST
context has `has_protected_objects` (unfiltered, independent of `cv_show_related_objects` and of which labels the
user may see) and `delete_preview_incomplete`. While blocked, the stock page omits the **entire** form (checkbox,
submit, cancel). A confirmed POST on a blocked object returns the protection page (**200**, **422** in a modal)
with nothing deleted instead of raising `ProtectedError`; tests expecting `ProtectedError` must change.

Execution order: (1) GET/POST context: custom protection + read-only inspection + providers; (2) POST:
`cv_post_hook`, validate form (invalid → invalid hooks); (3) valid but blocked → protection page, no write hooks;
(4) unblocked → write lifecycle on the pinned alias; (5) success hook, `cv_on_commit`, redirect/204.
A friendly race backstop exists only for exact Django `Model.delete` when native protection is seen before any
custom collection callback; for custom model `delete()` methods, signals and hooks, errors propagate.

### Preview display

```python
class PublisherDeleteView(CrispyViewMixin, MessageMixin, DeleteViewPermissionRequired):
    form_class = CrispyDeleteForm
    cv_viewset = cv_publisher
    cv_show_related_objects = True      # summary + tree + protected labels
    cv_link_related_objects = True      # cascade nodes link to their detail views
    cv_delete_preview_limit = 20        # omit to inherit the setting; None = unlimited
```

- Inspection is read-only since 1.0.0rc1: no `NestedObjects`/`Collector.collect`, no deletion handlers, `SET(...)`
  factories, model `delete()` or delete signals on GET. Exact `CASCADE`/`PROTECT`/`RESTRICT` are inspected;
  `SET(...)`, `SET_DEFAULT`, unknown handlers, generic/private relations and **custom root `delete()` methods** leave
  *boundaries*, so the page shows an "incomplete preview" warning (normal for ordered-model or polymorphic models).
  Describe them with `cv_get_delete_preview` (below); counts become "partial counts".
- Limit: `crud_views.E109` (invalid project setting), `viewset.E265` (invalid view value); only raw positive `int`
  or `None` (no `0`, bools, strings, floats). An invalid effective value raises `ImproperlyConfigured` on every
  request, even with previews off. The setting is captured at startup. The budget is shared: visible protected
  objects first, then cascade nodes depth-first; every displayed occurrence (root, repeats) uses a slot.
  `delete_preview_truncated` → one "This preview is shortened..." notice. The cap bounds display, not query cost.
- Permission filtering: labels need `view_<model>` (core) or an object grant (Guardian, with the delete view's
  `cv_guardian_accept_global_perms` as fallback; see [guardian.md](guardian.md)). Hidden nodes leave no placeholder,
  their permitted children are promoted. `related_summary` counts and model names stay **unfiltered** by design.
- Protected entries never link (`url=None` always); cascade links are ordinary full-page navigation, even from a
  modal. `cv_get_related_object_url(self, obj) -> str | None` picks the first registered ViewSet for the model with a
  `detail` view; called only for selected cascade nodes with linking on.

Context keys: `has_protected_objects`, `delete_preview_incomplete` (always); `delete_protection_errors` (only when
`cv_check_delete_protection()` returned errors);
`related_objects` (nodes `obj`, `url`, `children`), `protected_objects` (entries with exactly `obj`, `url=None`),
`related_summary` (`{verbose_name: count}`), `related_summary_items` (`"book: 3"` strings),
`delete_preview_truncated` (only with `cv_show_related_objects`).

### Overriding the preview (since 1.0.0rc1)

**`cv_get_related_objects()` overrides are rejected**: `viewset.E263` at startup, `ImproperlyConfigured` at runtime,
never called. Descriptions go to `cv_get_delete_preview`, redaction to `cv_filter_related_objects`.

```python
from crud_views.lib.deletion import DeletePreviewContribution

class DocumentDeleteView(CrispyViewMixin, DeleteViewPermissionRequired):
    cv_viewset = cv_document
    form_class = CrispyDeleteForm
    cv_show_related_objects = True

    # read-only description of effects the inspector cannot see; runs even with display off
    def cv_get_delete_preview(self, boundaries, *, using):
        contributions = list(super().cv_get_delete_preview(boundaries, using=using))   # base: ()
        for b in boundaries:
            if (b.kind == "on_delete" and b.model is Document
                    and b.field_model is Attachment and b.field_name == "document"):
                rows = tuple(Attachment.objects.using(using).filter(document_id__in=b.source_pks))
                contributions.append(DeletePreviewContribution(b, deleted=rows, complete=True))
        return contributions

    # display-only narrowing; runs only with display on
    def cv_filter_related_objects(self, user, related):
        related = super().cv_filter_related_objects(user, related)   # keeps core/Guardian authorization
        return related._replace(protected=[o for o in related.protected if not o.is_archived])
```

Rules:

- Use a boundary **supplied** to this call. Equality covers all six fields of `DeletePreviewBoundary`: `kind`
  (`"model_delete"`, `"on_delete"`, `"private_relation"`), `model` (source), `field_name`, `using`, **ordered**
  `source_pks`, `field_model` (declaring model; `None` for `model_delete`). Select field boundaries by `field_model`
  too: ownerless/stale/duplicate/cross-alias contributions and unsaved or other-alias rows raise `ValueError`.
- Query with `.using(using)`; never call deletion or the custom handler to simulate a preview.
- `DeletePreviewContribution(boundary, deleted=(), protected=(), complete=False)`: `protected` rows are an additive
  veto; contributions cannot remove native blockers. `complete=True` attests only that boundary; don't use it just to
  hide the warning.
- `cv_filter_related_objects(user, related)` gets/returns `RelatedObjects(tree, summary, protected)` of model
  instances: always start from `super()`, filter `related.protected` too (never return it raw; doing so leaks labels
  silently), leave `has_protected_objects` and summary alone. On Guardian views don't re-apply the core filter.

**Provisional public API** `crud_views.lib.deletion` (may change in minor releases): `inspect_deletion(target, *,
using) -> DeleteInspection(related, boundaries)` (`.complete`), `RelatedObjects`, `DeletePreviewBoundary`,
`DeletePreviewContribution`, `merge_delete_preview(inspection, contributions, *, using)` (returns a new, unfiltered
inspection: not authorization, not display-ready), `execute_deletion(target, *, using)` (authorized saved target;
caller owns permission checks and transaction), `NativeDeleteBlocked` (catch **outside** your `atomic()`). The old
`crud_views.lib.views.delete.RelatedObjects` import still works but use the canonical one.

### Model `delete()` signature and database (since 1.0.0rc1)

Deletion calls a custom model method once as `delete(using=...)`. A method without keyword `using` (or `**kwargs`
forwarding) fails `viewset.E264`; opaque signatures raise `ImproperlyConfigured` before the call.

```python
def delete(self, *, using=None, keep_parents=False):
    return super().delete(using=using, keep_parents=keep_parents)
```

`cv_get_delete_db_alias()` pins one alias (from `cv_get_db_alias()`, default
`router.db_for_write(type(self.object), instance=self.object)`) for inspection, deletion, atomic and `on_commit`.
Custom atomic overrides must use it (raises `ImproperlyConfigured` before a saved `self.object` exists):

```python
def cv_get_atomic(self):
    return transaction.atomic(using=self.cv_get_delete_db_alias(), savepoint=False)
```

After a native delete, `context["object"]` is the original instance with `pk=None`.

### Copied delete templates

Keep `{% if not has_protected_objects %}` around the whole `<form>`, include the related snippet on
`related_summary or has_protected_objects or related_objects or delete_preview_truncated` (a 0.x copy testing
`protected_objects` hides the blocked notice when every label is hidden), keep the incomplete warning independent,
and render protected entries via `item.obj` through `crud_views/snippets/delete/protected_objects.html` as
`body_template` (not generic alert `items=`). Snippets: `snippets/delete/related_objects.html`,
`related_objects_tree.html`, `protected_objects.html`. Full recipe: [migration.md](migration.md).

---

## Custom form views

A form attached to an object (`CustomFormView`) or to nothing (`CustomFormNoObjectView`), auto-registered by
`cv_key` + `cv_path` (both required).

```python
from django.forms.fields import CharField
from crud_views.lib.crispy import Column12, CrispyModelForm, CrispyViewMixin
from crud_views.lib.views import CustomFormViewPermissionRequired, MessageMixin

class AuthorContactForm(CrispyModelForm):
    submit_label = _("Send")
    subject = CharField(label="Subject", required=True)
    body = CharField(label="Body", required=True)
    class Meta:
        model = Author
        fields = ["subject", "body"]
    def get_layout_fields(self):
        return Column12("subject"), Column12("body")

class AuthorContactView(MessageMixin, CrispyViewMixin, CustomFormViewPermissionRequired):
    cv_key = "contact"
    cv_path = "contact"
    cv_icon_action = "fas:envelope"
    cv_viewset = cv_author
    cv_permission = "contact"          # default "view" -- choose a write permission for forms that change data
    form_class = AuthorContactForm
    cv_message_template_code = "Successfully contacted author »{{ object }}«"
    cv_context_actions = ["parent", "detail", "update", "delete", "contact"]
    cv_header_template_code = _("Contact Author")
    cv_paragraph_template_code = _("Send a message to the Author")

    def cv_form_valid(self, context):  # in the transaction; context["form"], context["object"]
        ...                             # mail goes in cv_on_commit, not here

    def cv_on_commit(self, context):
        send_contact_mail.delay(self.object.pk, context["form"].cleaned_data)
```

- The base `cv_form_valid` does nothing (no save). Default `cv_success_key = "list"`.
- **Permission of its own:** `cv_permission` is a permission-map key = codename minus its exact `_<model_name>`
  suffix (`contact_author` → `"contact"`; `change_book_status` on `Book` stays `change_book_status`). Declare it in
  `Meta.permissions = [("contact_author", "Can contact an author")]` and migrate. `viewset.E269` (since 1.0.0rc1)
  reports an undeclared key at startup (not for `GuardianViewSet`s: they fail at request time). Same for
  `ActionViewPermissionRequired`.
- **Nested ViewSets** (since 1.0.0rc1): a custom form, action or workflow view on a child ViewSet needs an exact
  `ancestor_policy=AncestorPolicy(actions={"contact": AncestorPermissions(nearest="change", higher="view")})`
  entry (both from `crud_views.lib.viewset`), else `viewset.E268` and `ImproperlyConfigured` per request.
- `CustomFormNoObjectView` Cancel only targets non-object keys. Bulk destinations use
  `BulkFormViewPermissionRequired` (see [bulk-actions.md](bulk-actions.md)).

---

## Action views

One-click POST on an object, then redirect. `cv_list_action_method = "post"`, so list/context buttons render as
forms.

```python
from django.db import transaction
from crud_views.lib.views import ActionViewPermissionRequired

class AuthorArchiveView(ActionViewPermissionRequired):     # requires "change" unless cv_permission is set
    cv_key = "archive"
    cv_path = "archive"
    cv_icon_action = "fas:box-archive"
    cv_viewset = cv_author
    cv_message_template_code = "Archived »{{ object }}«"
    cv_message_template_error_code = "Could not archive »{{ object }}«"
    cv_success_keys = ["list", "detail"]                   # optional: return to the origin

    def action(self, context) -> bool:
        obj = context["object"]
        obj.is_archived = True
        obj.save()
        if not archive_storage.store(obj):
            transaction.set_rollback(True)                 # a falsy return alone does NOT roll back
            return False
        return True

# list view: cv_list_actions = ["detail", "update", "delete", "archive"]
```

Truthy → `messages.success` from `cv_message_template(_code)` + `cv_action_success_hook` + `cv_on_commit`; falsy →
`messages.error` from `cv_message_template_error(_code)` + `cv_action_error_hook`. No `MessageMixin` needed; unset
templates emit nothing; `cv_action_messages = False` silences both. `set_rollback(True)` with `cv_atomic = False`
raises `TransactionManagementError`, and also rolls back what the error hook writes.

---

## Modals

*Since 0.11.0; size tokens and lifecycle changed in 1.0.0rc1.*

```python
class AuthorDeleteView(CrispyViewMixin, MessageMixin, DeleteViewPermissionRequired):
    form_class = CrispyDeleteForm
    cv_viewset = cv_author
    cv_modal = True          # action buttons open this view in the shared modal
    cv_modal_size = "lg"     # "" (default) | "sm" | "lg" | "xl"
```

- **Supported:** `DeleteView`, `CustomFormView`, `CustomFormNoObjectView` (and permission/Guardian/polymorphic
  variants), and `ObjectDetailView` from `crud_views_object_detail`. **Core `DetailView`, create, update, list,
  action views do not support modals** → `viewset.E251`.
- **`cv_modal_size` tokens since 1.0.0rc1:** `"modal-lg"` etc. fail `viewset.E250` (the message names the
  replacement). JS calls `cv.cvModalOpen(url, "lg")` and hand-written `data-cv-modal-size="lg"` need the tokens too;
  no check sees them and `"modal-lg"` silently opens the default size.
- Same URL: the client sends `X-CV-Modal: true` (`cv_is_modal_request(request)`, provisional, from
  `crud_views.lib.view`); the view returns the partial `crud_views/modal/content.html` (close button carries
  `data-cv-modal-dismiss`) inside the shell `crud_views/modal/shell.html` (ids `cv-modal`, `cv-modal-dialog`,
  `cv-modal-content`) rendered by `{% cv_config %}`. Responses get `Vary: X-CV-Modal`.
- Valid POST → `204` + `X-CV-Redirect` (browser navigates; messages and success keys unchanged). Invalid form,
  custom protection or blocked delete → re-render in the modal with **422**. The submit forwards the clicked button.
- Progressive enhancement: direct links, middle-click, no JS, themes without modal JS get the full page.
- Requirements: `{% cv_config %}` + `{% cv_js %}` (which includes `crud_views/js/adapters.js`; hand-listed static
  files without it lose modals) and Bootstrap 5 JS on `window.bootstrap`, a namespace set with
  `register_js_namespace`, or a custom `cv.adapters.modal`. jQuery not needed.
- **Custom modal adapters (since 1.0.0rc1)** must implement `onHidden(modalEl, callback)` next to `show`, `hide`,
  `setSize`: subscribe, return an idempotent unsubscribe function, never call back during subscription, and notify
  only after the hide completed and the focus trap is released (not on a prevented hide). Missing/malformed → error
  logged and full-page navigation. `cv.bootstrapAdapters(ns)` provides it; it listens to `hidden.{prefix}.modal`.
- Events on `#cv-modal`: `cv:modal:loaded` after every injection (init widgets), `cv:modal:unload` (since
  1.0.0rc1) before every replacement while old content is still attached (tear down). Formset rows get
  `cv:formset:row-added` ([forms-and-formsets.md](forms-and-formsets.md)).

```javascript
const modal = document.getElementById("cv-modal");
modal.addEventListener("cv:modal:loaded", () => { /* init widgets in the new content */ });
modal.addEventListener("cv:modal:unload", () => { /* dispose them; old content still in the DOM */ });
```

Focus: after a 422 the first invalid field (or dismiss control) gets focus; after dismissal focus returns to the
opener (fallback: main landmark, external control, body).

---

## Transactions and hooks

*Since 0.27.0.* Each POST handler has three phases: outside (load object, context, validate), **in the transaction**
(write + follow-up hook), after commit (`cv_on_commit`).

```text
form:   get_object (if cv_object) → get_context_data → cv_post_hook → cv_form_is_valid
          valid:   cv_form_valid_process [atomic: cv_form_valid → cv_form_valid_hook ⇢ cv_on_commit] → cv_form_valid_redirect
          invalid: cv_form_invalid_hook → cv_form_invalid
delete: get_object → get_context_data (protection, inspection) → cv_post_hook → cv_form_is_valid
          blocked: protection page (200 / 422 modal), no write hooks
          valid:   cv_form_valid_process [atomic: cv_form_valid (delete) → cv_form_valid_hook ⇢ cv_on_commit] → redirect
action: get_object → get_context_data
          → cv_action_process [atomic: action() → success (message + hook) ⇢ cv_on_commit | error (message + hook)]
          → get_success_url → redirect
```

| Hook | Views | Phase |
|---|---|---|
| `cv_post_hook(context)` | form, delete | outside (not atomic) |
| `cv_form_is_valid(context) -> bool` | form, delete | outside; call `super()` (formsets extend it) |
| `cv_form_valid(context)` | form, delete | in transaction (the save/delete) |
| `cv_form_valid_hook(context)` | form, delete | in transaction; call `super()` (`MessageMixin`) |
| `action(context) -> bool`, `cv_action_success_hook`, `cv_action_error_hook` | action | in transaction |
| `cv_on_commit(context)` | form, delete, action | after commit: mail, Celery, webhooks |
| `cv_form_invalid(context)`, `cv_form_invalid_hook(context)` | form, delete | outside |
| `cv_form_valid_redirect(context)` | form, delete | after write; custom success response |
| `cv_check_delete_protection()`, `cv_get_delete_preview(...)` | delete | outside, read-only |

- `cv_on_commit` never runs for invalid forms, rollbacks, or a falsy `action()`. Under `ATOMIC_REQUESTS` it runs
  when the request commits; with `cv_atomic = False` immediately. If it raises, the write stays committed.
- An exception in the in-transaction hooks rolls back the write (messages queued inside may still show).
- `cv_atomic = False`: no transaction (default on `ResourceViewMixin`; needed for `atomic(durable=True)` services;
  with `ATOMIC_REQUESTS` also `method_decorator(transaction.non_atomic_requests, name="dispatch")`).
- `cv_get_db_alias()` (default `router.db_for_write(viewset.model)`) selects the database of the transaction and of
  `cv_on_commit`; override `cv_get_atomic()` only for a different boundary on that alias. Deletes use the pinned
  `cv_get_delete_db_alias()`. No cross-database transactions.
- **Nested ViewSets (since 1.0.0rc1):** `cv_get_db_alias()` passes `self.object` as the router `instance` hint and
  any alias other than `default` raises `ImproperlyConfigured` before the first hook, even with `cv_atomic = False`.
- Catching `IntegrityError` in `cv_form_valid` needs a nested `with transaction.atomic(using=self.cv_get_db_alias()):`
  on PostgreSQL.
- Overriding `post()`: call `cv_form_valid_process(context)` / `cv_action_process(context)` to keep the transaction;
  delete views should delegate to `super().post()` (direct `cv_form_valid_process` skips confirmation, protection
  and the blocked-delete response).
- Tests: `cv_on_commit` runs only with `django_capture_on_commit_callbacks(execute=True)` /
  `TestCase.captureOnCommitCallbacks(execute=True)`.

---

## Form page templates

`view_create.content.html`, `view_update.content.html`, `view_custom_form.content.html` and
`view_delete.content.html` extend `crud_views/snippets/form_frame.html` (block `cv_form_body`); to wrap the form
(card etc.) override its `cv_form_frame` block instead of copying the content templates. 0.x copies lose
`enctype="multipart/form-data"` (file uploads silently empty). The page owns the single `<form>`: helpers must set
`form_tag = False` (`cv_render_form` raises `ImproperlyConfigured` otherwise), and a copied form must post to
`action="{{ request.get_full_path }}"` to keep the Cancel/success origin. Form buttons are `<button>` elements since
1.0.0rc1: selectors on `input[type="submit"]` find nothing. Theming details: [buttons.md](buttons.md) and
[templates-and-navigation.md](templates-and-navigation.md).
