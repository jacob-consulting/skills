# django-crud-views WorkflowView Reference

`crud_views_workflow` runs django-fsm-2 transitions on a model instance through a `WorkflowView` page (radio
choices by default, native per-transition submit buttons opt-in), checks business rules and comment requirements,
and records every successful step in the `WorkflowInfo` audit log. Covers model setup, views, permissions,
business validation, standalone execution with `run_transition`, database alignment, theming and 1.0 migration.

## Table of Contents
1. [Installation](#installation)
2. [Model Setup (WorkflowModelMixin)](#model-setup-workflowmodelmixin)
3. [WorkflowComment and BadgeEnum](#workflowcomment-and-badgeenum)
4. [WorkflowForm](#workflowform)
5. [WorkflowView Classes and Configuration](#workflowview-classes-and-configuration)
6. [Opt-in Per-Transition Permissions](#opt-in-per-transition-permissions)
7. [Business Validation (workflow_check_transition)](#business-validation-workflow_check_transition)
8. [Native Transition Buttons](#native-transition-buttons)
9. [Standalone Execution (run_transition) and Refusals](#standalone-execution-run_transition-and-refusals)
10. [Database Alignment](#database-alignment)
11. [on_transition and cv_on_commit](#on_transition-and-cv_on_commit)
12. [WorkflowInfo (Audit Log)](#workflowinfo-audit-log)
13. [Badges, History Layout and Class Keys](#badges-history-layout-and-class-keys)
14. [Templates](#templates)
15. [Displaying State in Tables & Detail Views](#displaying-state-in-tables--detail-views)
16. [System Checks](#system-checks)
17. [Migrating from 0.30](#migrating-from-030)
18. [Import Paths](#import-paths)

---

## Installation

```bash
pip install django-crud-views[workflow]
```

```python
# settings.py
INSTALLED_APPS = [
    ...
    "django.contrib.contenttypes",  # required for audit log
    "django_fsm",
    "crud_views_workflow.apps.CrudViewsWorkflowConfig",
    ...
]
```

```bash
python manage.py migrate   # creates WorkflowInfo; migration 0003 (1.0) adds translated labels only, no schema change
```

`crud_views_workflow.E001` / `E002` fail at `manage.py check` when the app is installed but `django_fsm`
(django-fsm-2) or `fsm_admin` (django-fsm-2-admin) cannot be imported: install the `[workflow]` extra.

---

## Model Setup (WorkflowModelMixin)

```python
from django.db import models
from django.utils.translation import gettext_lazy as _
from django_fsm import FSMField, transition
from crud_views_workflow.lib import BadgeEnum, WorkflowComment, WorkflowModelMixin


class CampaignState(models.TextChoices):
    NEW = "new", _("New")
    ACTIVE = "active", _("Active")
    SUCCESS = "success", _("Success")
    CANCELED = "canceled", _("Cancelled")
    ERROR = "error", _("Error")


class Campaign(WorkflowModelMixin, models.Model):
    # Required attributes
    STATE_CHOICES = CampaignState
    STATE_BADGES = {
        CampaignState.NEW: BadgeEnum.LIGHT,
        CampaignState.ACTIVE: BadgeEnum.INFO,
        CampaignState.SUCCESS: BadgeEnum.PRIMARY,
        CampaignState.CANCELED: BadgeEnum.WARNING,
        CampaignState.ERROR: BadgeEnum.DANGER,
    }
    # Optional: fallback badge for states not in STATE_BADGES (default: BadgeEnum.INFO)
    STATE_BADGE_DEFAULT = BadgeEnum.SECONDARY
    # Optional: fallback comment requirement when custom["comment"] is omitted
    COMMENT_DEFAULT = WorkflowComment.OPTIONAL  # default: WorkflowComment.NONE

    name = models.CharField(max_length=128)
    activated_at = models.DateTimeField(null=True, blank=True)
    state = FSMField(default=CampaignState.NEW, choices=CampaignState.choices)

    @transition(
        field=state,
        source=CampaignState.NEW,
        target=CampaignState.ACTIVE,
        on_error=CampaignState.ERROR,
        custom={"label": _("Activate"), "comment": WorkflowComment.NONE},
    )
    def wf_activate(self, by=None, comment=None):
        pass

    @transition(
        field=state,
        source=CampaignState.ACTIVE,
        target=CampaignState.SUCCESS,
        on_error=CampaignState.ERROR,
        custom={"label": _("Done"), "comment": WorkflowComment.OPTIONAL},
    )
    def wf_done(self, by=None, comment=None):
        return {"note": "optional JSON stored in WorkflowInfo.data"}

    @transition(
        field=state,
        source=CampaignState.NEW,
        target=CampaignState.CANCELED,
        on_error=CampaignState.ERROR,
        custom={"label": _("Cancel"), "comment": WorkflowComment.REQUIRED},
    )
    def wf_cancel_new(self, by=None, comment=None):
        pass
```

The engine calls transition methods as `method(by=user, comment=comment)`; accept those keywords. The return value
is stored as JSON in `WorkflowInfo.data`. A transition without `custom["label"]` is labelled with its method name.

### Transition `custom` metadata

| Key | Used by | Meaning |
|-----|---------|---------|
| `label` | both presentations, history | Visible caption (literal text, escaped) |
| `comment` | both | `WorkflowComment` policy; falls back to `COMMENT_DEFAULT` |
| `help_text` | button mode | Literal escaped per-action help shown next to the button |
| `variant` | button mode (since 1.0.0rc1) | One of `primary`, `secondary`, `success`, `danger`, `warning`, `info`, `light`, `dark` |
| `icon` | button mode (since 1.0.0rc1) | Icon-registry name, e.g. `"tabler:check"` (see [icons.md](icons.md)) |

### Required / optional class attributes

| Attribute | Default | Description |
|-----------|---------|-------------|
| `STATE_CHOICES` | required | `models.TextChoices` subclass |
| `STATE_BADGES` | required | Dict mapping state values to `BadgeEnum` |
| `STATE_BADGE_DEFAULT` | `BadgeEnum.INFO` | Fallback badge for states absent from `STATE_BADGES` |
| `COMMENT_DEFAULT` | `WorkflowComment.NONE` | Fallback when `custom["comment"]` is omitted |

### Properties & methods

| Member | Description |
|--------|-------------|
| `state_name` | Human-readable name for current state |
| `state_badge` | HTML badge for current state (renders `crud_views_workflow/badge.html`) |
| `get_state_name(state)` / `get_state_badge(state)` | Same for any state value |
| `workflow_data` | List of dicts: `timestamp`, `user`, `state_old`, `state_new`, `state_old_badge`, `state_new_badge`, `transition`, `transition_label`, `comment` |
| `get_workflow_info_queryset()` | History queryset (ordered by timestamp) on the **persisted object's** database alias (since 1.0.0rc1) |
| `workflow_get_possible_transitions(user)` | `[(name, label, comment_policy)]` allowed by state, conditions and transition permissions |
| `workflow_has_any_possible_transition(user)` | Any transition available? |
| `workflow_has_transition(user, transition)` | Specific transition available? |
| `workflow_check_transition(name, *, user)` | Business-rule hook, no-op by default (since 1.0.0rc1); see below |
| `workflow_get_transition_label(name)` / `workflow_get_transition_label_map` | Label lookup / cached dict of all transitions |
| `workflow_get_form_kwargs(user)` | `{"choices": [...], "transition_comments": {...}}` for `WorkflowForm` |

---

## WorkflowComment and BadgeEnum

```python
from crud_views_workflow.lib import WorkflowComment, BadgeEnum
```

| `WorkflowComment` | Behaviour |
|-------|-----------|
| `NONE` | This action accepts an empty comment. Only when **every** offered action is NONE is the visible comment wrapper/label/help omitted (both presentations; a hidden input may remain) |
| `OPTIONAL` | Shared textarea stays; this action accepts an empty comment |
| `REQUIRED` | Shared textarea stays; choosing this action needs non-whitespace input. The action/button stays enabled before a comment is typed |

There is one shared comment textarea; the **chosen** action's policy decides whether it is required.

`BadgeEnum` is a `StrEnum` of Bootstrap contextual colours: `PRIMARY`, `SECONDARY`, `SUCCESS`, `DANGER`, `WARNING`,
`INFO`, `LIGHT`, `DARK` (values are the lowercase strings). See [Badges](#badges-history-layout-and-class-keys)
for how a colour becomes classes.

---

## WorkflowForm

```python
from crud_views_workflow.lib import WorkflowForm

class CampaignWorkflowForm(WorkflowForm):
    class Meta(WorkflowForm.Meta):
        model = Campaign
```

| Field | Description |
|-------|-------------|
| `transition` | Required `ChoiceField` of the offered transitions: `RadioSelect` by default, native named submit buttons with the view's `cv_transition_presentation = "buttons"`. A submitted name not among the offered choices is a field error (forged/stale names never execute) |
| `comment` | One shared `Textarea`, hidden when all offered policies are NONE |

- `clean()` attaches business-hook errors to `transition` and missing-comment errors to `comment`, independently,
  and **returns the cleaned mapping** (since 1.0.0rc1) — subclasses can `data = super().clean()`.
- A form built without an owner object/actor keeps choice/comment checks but cannot run business rules; use
  `run_transition` for programmatic execution.
- Bound redisplay keeps the raw input, not normalized execution values.
- Class attributes `submit_label` (`"Process Workflow Step"`) and `submit_icon` (`"workflow"`) drive the radio-mode submit.

Custom fields and layout: keep normal constructors, `clean()` inheritance and layout hooks:

```python
from django import forms

class OrderWorkflowForm(WorkflowForm):
    extra = forms.CharField(label="Internal reference")

    class Meta(WorkflowForm.Meta):
        model = Order

    def get_layout_fields(self):
        return ["extra", *super().get_layout_fields()]
```

The application owns any use of `extra`; `run_transition` does not accept arbitrary form fields. Radio mode keeps
`get_submit_button()` customization. A replaced `get_form_actions()` or helper must, in button mode, render **no
generic submit** and keep the eligible navigation Cancel. Don't clear the whole layout to suppress the submit slot.

---

## WorkflowView Classes and Configuration

| Class | Description |
|-------|-------------|
| `WorkflowView` | No page-permission mixin; execution still requires a saved, authenticated actor |
| `WorkflowViewPermissionRequired` | Adds `CrudViewPermissionRequiredMixin` with `cv_permission = "change"` (403 for authenticated users without it, login redirect for anonymous). Use in production |

Both inherit from `CustomFormView`, load the object from the URL `pk`, and are registered by the ViewSet.

```python
from crud_views.lib.crispy import CrispyViewMixin
from crud_views.lib.views import MessageMixin
from crud_views.lib.viewset import ViewSet
from crud_views_workflow.lib import WorkflowForm, WorkflowViewPermissionRequired
from .models import Campaign

cv_campaign = ViewSet(model=Campaign, name="campaign")


class CampaignWorkflowForm(WorkflowForm):
    class Meta(WorkflowForm.Meta):
        model = Campaign


class CampaignWorkflowView(CrispyViewMixin, MessageMixin, WorkflowViewPermissionRequired):
    cv_context_actions = ["list", "detail", "workflow"]
    cv_viewset = cv_campaign
    form_class = CampaignWorkflowForm
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `cv_key` / `cv_path` | `"workflow"` | ViewSet key / URL segment (`/<pk>/workflow/`) |
| `template_name` | `"crud_views_workflow/view_workflow.html"` | Page template |
| `form_class` | — | **Required** `WorkflowForm` subclass (E230) |
| `cv_viewset` | — | **Required** |
| `cv_transition_presentation` | `"radio"` | `"buttons"` = native per-transition submits (since 1.0.0rc1); any other value raises `ImproperlyConfigured` |
| `cv_transition_label` | `"Select a possible workflow action to take"` | Transition field label (E231 if `None`) |
| `cv_transition_help_text` | `None` | General guidance; **literal escaped text** (since 1.0.0rc1); rendered once above the actions in button mode |
| `cv_comment_label` | `"Please provide a comment for your workflow step"` | Comment label (E232 if `None`) |
| `cv_comment_help_text` | `None` | Comment guidance; literal escaped text |
| `cv_icon_action` / `cv_icon_header` | `"workflow"` | Semantic icon name |

Workflow views in a nested ViewSet are custom endpoints: the ancestor `AncestorPolicy` needs an exact
`actions={"workflow": AncestorPermissions(nearest=..., higher=...)}` entry or `viewset.E268` fails (see the
nested-ViewSet reference).

---

## Opt-in Per-Transition Permissions

`WorkflowViewPermissionRequired` keeps the `change` page gate by default. To let a user execute one dedicated step
without general change permission: set `cv_permission = "view"` on the view **and** give each restricted transition
its own django-fsm `permission=`. Lowering the page gate alone leaves transitions without a `permission=` rule open
to every page viewer.

```python
class WorkflowRequest(WorkflowModelMixin, models.Model):
    ...
    class Meta:
        permissions = [("process_workflowrequest", "Can process workflow request")]

    @transition(field=state, source=WorkflowRequestState.NEW, target=WorkflowRequestState.PROCESSED,
                permission="requests_app.process_workflowrequest",
                custom={"label": "Process", "comment": WorkflowComment.NONE})
    def wf_process(self, by=None, comment=None):
        pass

    @transition(field=state, source=WorkflowRequestState.NEW, target=WorkflowRequestState.CANCELED,
                permission="requests_app.change_workflowrequest",
                custom={"label": "Cancel", "comment": WorkflowComment.NONE})
    def wf_cancel(self, by=None, comment=None):
        pass


class WorkflowRequestWorkflowView(CrispyViewMixin, MessageMixin, WorkflowViewPermissionRequired):
    cv_viewset = cv_workflowrequest
    cv_permission = "view"                        # page gate: model view permission
    cv_context_actions = ["list", "detail", "workflow"]
    form_class = WorkflowRequestWorkflowForm
```

Declaring the permission in `Meta` doesn't enforce it; the transition's `permission=` does. Register list/detail
siblings so success redirect and Cancel have targets. Test with ordinary users (superusers pass every rule).

Authorization layers (all independent; rendering an action never authorizes execution):

1. **Page permission** (`cv_permission`) — a step permission cannot replace it.
2. **Application object/queryset/parent policy** — keep your existing restrictions.
3. **Optional `cv_action_enabled`** gate (below).
4. **State/user filtering** — `workflow_get_possible_transitions(user)` builds the offered choices.
5. **Submitted-choice validation** — a forged name (e.g. another role's same-source transition) is a field error, 200.
6. **Execution recheck** — `workflow_has_transition(user, name)` again before the method, save and history;
   failure here raises `SuspiciousOperation` (400).

With no permitted step the page shows "There are no workflow steps available from the current state."
To instead disable the action and deny the page (403 on direct GET/POST), add inside the view class:

```python
    cv_inaccessible_actions = "disable"

    @classmethod
    def cv_action_enabled(cls, user, obj=None):
        return obj is None or obj.workflow_has_any_possible_transition(user)
```

The hook runs for rendered actions and direct requests and may add permission-backend lookups.

---

## Business Validation (workflow_check_transition)

(since 1.0.0rc1) Override on the model to block a transition based on model data:

```python
from django.core.exceptions import ValidationError

class Order(WorkflowModelMixin, models.Model):
    ...
    def workflow_check_transition(self, name, *, user):
        if name == "wf_confirm":
            messages = []
            if not self.line_count:
                messages.append(_("Add at least one order line."))
            if not self.delivery_address:
                messages.append(_("Add a delivery address."))
            if messages:
                raise ValidationError(messages)
```

- Return normally to allow; raise `ValidationError` with **one message or an ordered list**. A field-keyed dict
  raises `TypeError`.
- Keep it cheap and **side-effect-free**: button previews, form validation and execution call it repeatedly.
- It receives no comment; comment requirements are validated separately.
- Radio mode has no GET preview: the rule is enforced on POST (error on `transition`). Button mode also shows a
  blocked action disabled with its reasons.

---

## Native Transition Buttons

(since 1.0.0rc1) Keep the existing `WorkflowForm` subclass and opt in on the view:

```python
class OrderWorkflowView(CrispyViewMixin, MessageMixin, WorkflowViewPermissionRequired):
    cv_viewset = cv_order
    form_class = OrderWorkflowForm
    cv_transition_presentation = "buttons"
```

```python
    @transition(
        field=state, source=OrderState.NEW, target=OrderState.CONFIRMED,
        permission="orders.change_order",
        custom={
            "label": _("Confirm"),
            "variant": "success",          # -> workflow:transition-success
            "icon": "tabler:check",        # needs a registered tabler library + assets
            "comment": WorkflowComment.OPTIONAL,
            "help_text": _("Confirm after checking the order details."),
        },
    )
    def wf_confirm(self, by=None, comment=None):
        return {"line_count": self.line_count}
```

Behaviour:

- One native `<button type="submit" name="transition" value="<method>">` per offered transition (form prefix applied
  to the name), in transition order. No radio, hidden transition input or generic submit. Missing/forged names get a
  field error; there is never an implicit server default. Works without JavaScript; modals use the existing runtime.
- Only transitions allowed by state, conditions and permissions are shown. A **business-blocked** action stays
  visible, natively `disabled`, with every reason listed in order. Unauthorized actions and their reasons are omitted.
  An empty REQUIRED comment does not disable a button.
- **Variants and icons (#362):** `custom["variant"]` selects class key `workflow:transition-<variant>` (default
  `btn btn-<variant>`). Missing, empty, non-string or unsupported variants fall back to `form:submit:label` (even with
  an icon). An explicit `""`/`None` class value suppresses the classes. `custom["icon"]` goes through the icon
  registry; it supplements the full visible caption (form icon-only label modes never hide transition captions).
  Missing/unavailable icons leave text-only buttons; host icons follow `form:icon-host` (empty/`None` host class
  suppresses the icon, no inline fallback). Metadata affects button mode only; radio rendering is unchanged.
- Accessibility: the field label has no activating `for`; the widget is `role="group"` with the label as
  `aria-label`. A REQUIRED action shows its own asterisk, an accessible "Comment required" suffix, and the
  conditional "\* Comment required" legend. General help appears once above the buttons; action help and blockers
  sit next to their button as escaped text.
- Navigation Cancel keeps its own URL/permission policy and never executes a transition named "Cancel".
- Enter in a single-line custom input submits the **first submit control in tree order** if enabled (it does not
  skip a disabled first button). The stock comment textarea inserts a newline. No sentinel/JS is added.
- Button-mode IDs (including Cancel) are instance-namespaced; use the provided IDs, not hard-coded selectors.

Overriding `crud_views_workflow/widgets/transitions.html` (block `actions`) is a theme task; the widget contract
(context `widget.*`, `action.name/id/label/variant/icon/button_class/icon_class/icon_inline/help_text/blockers/
comment_required/describedby`) is the public theme surface (package docs `theme.md`, "Workflow transition widget").
Preserve `button type="submit"`, `name=widget.name`, `value=action.name`, `disabled` for blockers. The widget must not add a form,
CSRF token or generic submit. Cached/pre-rendered custom HTML bypasses bound-form refresh.

---

## Standalone Execution (run_transition) and Refusals

(since 1.0.0rc1)

```python
from crud_views_workflow.lib import run_transition

# object and actor must be saved and loaded from the selected write database
info = run_transition(order, "wf_confirm", user=actor, comment="  Reviewed  ")   # -> WorkflowInfo
```

Signature: `run_transition(object, name, *, user, comment=None)`; `user` is required.

| Situation | Result |
|-----------|--------|
| Unknown, wrong-state or unauthorized name (rechecked first) | `SuspiciousOperation` |
| Business hook or missing required comment | `ValidationError` |
| Unsaved inputs, anonymous actor, mismatched loaded DB aliases | `ImproperlyConfigured` |
| Success | Comment trimmed (empty → `None`), method called with `by=user, comment=comment`, object saved, `WorkflowInfo` saved and returned |

**Direct decorated calls** (`order.wf_confirm()`) bypass the business hook, do not save the object and record no
history. Use `run_transition` or the view.

View refusal handling:

- Business messages attach to `transition`, missing-comment errors to `comment`. Invalid page → 200, invalid
  modal → 422.
- A **late** expected refusal (during execution) unwinds the write transaction, refetches a fresh object through the
  scoped queryset, refreshes choices on the same bound form and keeps the raw input. No redirect, message, state or
  history write, or `cv_on_commit`.
- Exceptions raised by the transition method, save/history, or `on_transition` — **including their own
  `ValidationError`** — propagate after rollback; they are not turned into friendly field errors.
- If you override `post()`, delegate to `super().post()` to keep scoped recovery and bound invalid responses.

Transactions: the engine has its own atomic block even with `cv_atomic = False`. Rollback does not restore a
mutated Python instance after a failed standalone call: refetch through your scoped queryset before reuse
(especially with `protected=True` FSM fields). No row lock / stale-object concurrency guarantee, no cross-database
or external-side-effect atomicity.

---

## Database Alignment

(since 1.0.0rc1; breaking for split read/write routing)

- The selected **write** database must hold the object, the authenticated actor, `WorkflowInfo` and `ContentType`
  rows. Both object and actor must already be saved and **loaded from that alias**.
- Object save, history/content-type writes and the transaction bind explicitly to that alias; separate routers for
  history/content types cannot redirect them. History readback uses the persisted object's alias.
- `run_transition` selects `router.db_for_write(type(object), instance=object)`; there is no alias argument.
- The view uses its instance-hinted `cv_get_db_alias()` (overridable) and pins it once for the valid POST. Changing the
  selector alone does not reload previously loaded inputs.
- Replica-loaded inputs with a different write alias raise `ImproperlyConfigured`, even when PKs match. Don't mutate
  `_state.db`, copy instances across aliases, or substitute a same-PK actor.

```python
# programmatic use: load both inputs on the write alias through your authorized querysets
actor = authorized_actors.using(write_alias).get(pk=authenticated_actor_pk)
order = authorized_orders.using(write_alias).get(pk=order_pk)
info = run_transition(order, "wf_confirm", user=actor, comment="Reviewed")
```

For requests, align your actor resolution and the view's scoped object queryset with that database, keeping all
tenant/parent/object gates. (DeleteView's support for a differently loaded target does not apply to workflow.)

---

## on_transition and cv_on_commit

`on_transition` runs **inside** the workflow transaction (also with `cv_atomic=False`), after the state save and the
`WorkflowInfo` record. Use it for database follow-ups that must roll back with the transition, **bound to the same
database**. Side effects (mail, Celery, webhooks) belong in `cv_on_commit(context)`, which runs only after commit;
`context["workflow_info"]` holds the record.

```python
class CampaignWorkflowView(CrispyViewMixin, MessageMixin, WorkflowViewPermissionRequired):
    cv_viewset = cv_campaign
    form_class = CampaignWorkflowForm

    def on_transition(self, info, transition, state_old, state_new, comment, user, data):
        CampaignAudit.objects.using(info._state.db).create(campaign=self.object, state=state_new, user=user)

    def cv_on_commit(self, context):
        info = context["workflow_info"]
        send_notification(self.object, info.state_new, info.user)
```

| Parameter | Description |
|-----------|-------------|
| `info` | New `WorkflowInfo` |
| `transition` | Method name |
| `state_old` / `state_new` | States |
| `comment` | Normalized comment or `None` |
| `user` | Actor |
| `data` | Transition method return value (or `None`) |

Request order: `cv_post_hook → cv_form_is_valid → cv_form_valid_process [atomic: recheck → business/comment checks →
transition → save → history → on_transition → cv_form_valid_hook] ⇢ cv_on_commit → cv_form_valid_redirect`.

---

## WorkflowInfo (Audit Log)

Created by every successful `run_transition`/view execution (not by direct decorated calls). Verbose names
"Workflow entry"/"Workflow entries"; `user` is labelled "Actor" (since 1.0.0rc1, #437).

| Field | Description |
|-------|-------------|
| `transition` | Method name (e.g. `"wf_activate"`) |
| `state_old` / `state_new` | States |
| `comment` | Comment or `None` |
| `user` | FK to `User` |
| `timestamp` | Date/time |
| `data` | Optional JSON from the transition return value |
| `workflow_object_pk` | `CharField(max_length=255)` (UUID, int, str PKs) |
| `workflow_object_content_type` | FK to `ContentType` |
| `workflow_object` | Generic FK |

Indexed on `(workflow_object_pk, workflow_object_content_type)`.

---

## Badges, History Layout and Class Keys

(since 1.0.0rc1, #319) Badge colour comes from the model (`STATE_BADGES`, else `STATE_BADGE_DEFAULT`), then the
class registry resolves `workflow:badge-<colour>` to a **complete class string**. Workflow's AppConfig adds 18
defaults below theme registrations, which sit below `CRUD_VIEWS_BUTTON_CLASSES`:

| Keys | Default |
|------|---------|
| `workflow:badge-<primary..dark>` (8) | `badge rounded-pill text-bg-<colour>` |
| `workflow:transition-<primary..dark>` (8) | `btn btn-<variant>` |
| `workflow:history-wrapper` | `table-responsive` (div around the history table only) |
| `workflow:history-table` | `table` (the `<table>` itself) |

```python
CRUD_VIEWS_BUTTON_CLASSES = {
    "workflow:transition-success": "btn project-confirm",
    "workflow:badge-success": "badge project-success",
    "workflow:badge-purple": "badge project-purple",   # custom colour used in STATE_BADGES
    "workflow:badge-warning": None,                    # None / "" = no classes, text kept
    "workflow:history-table": "table table-striped",
}
```

- A custom colour (a plain string such as `"purple"` in `STATE_BADGES`) with no registered key keeps `badge rounded-pill text-bg-purple`;
  a missing key does **not** fall back to `STATE_BADGE_DEFAULT`. Custom colour keys need one nonempty segment without
  whitespace or colon.
- Values are literal classes (escaped, never templates). Non-string/non-`None` values → `crud_views.E361`.
  Workflow keys in settings or a theme while `crud_views_workflow` is not installed → `crud_views.W362`; a theme must
  register them inside `ready()` only `if apps.is_installed("crud_views_workflow")`.
- There are no label-mode-suffixed workflow keys.

Page layout: history first, then actions. Empty history renders no heading and no table. The history heading sits
outside the scrolling wrapper so wide history scrolls locally.

---

## Templates

| Template | Purpose |
|----------|---------|
| `crud_views_workflow/view_workflow.html` | Page |
| `crud_views_workflow/view_workflow.content.html` | Full-page content (history + action) |
| `crud_views_workflow/view_workflow.history.html` | History section |
| `crud_views_workflow/view_workflow.action.html` | Action body; extends `crud_views/snippets/form_frame.html`, fills `cv_form_body` (since 1.0.0rc1) |
| `crud_views_workflow/badge.html` | Badge leaf; context `state`, `name`, `class` (colour) and additive `badge_class` |
| `crud_views_workflow/widgets/transitions.html` | Button-mode widget, block `actions` (since 1.0.0rc1) |

`badge_class` is the resolved string, `""` when disabled, or `None` when no key exists (the stock leaf then builds
the Bootstrap classes). Old copied badge leaves keep their markup until changed; delete a redundant copy to adopt
registry classes.

Workflow **modals** keep `crud_views/view_custom_form.content.html` (including its generic no-choice form);
don't reroute `cv_content_template` to the full-page workflow body.

---

## Displaying State in Tables & Detail Views

`state_badge` is a property, so give the column `order_by="state"` to keep it sortable:

```python
import django_tables2 as tables
from crud_views.lib.table import Table, LinkDetailColumn
from crud_views_object_detail.lib import ObjectDetailViewPermissionRequired, PropertyConfig

class CampaignTable(Table):
    id = LinkDetailColumn()
    name = tables.Column()
    state = tables.Column(accessor="state_badge", order_by="state")


# property grid → ObjectDetailView, not core DetailView (see detail-views.md)
class CampaignDetailView(ObjectDetailViewPermissionRequired):
    cv_viewset = cv_campaign
    cv_property_display = [
        {"title": "Campaign", "properties": ["name", PropertyConfig(path="state_badge", title="State")]},
    ]
```

---

## System Checks

| ID | What is checked |
|----|-----------------|
| `viewset.E230` | `form_class` is set |
| `viewset.E231` | `cv_transition_label` is not `None` |
| `viewset.E232` | `cv_comment_label` is not `None` |
| `viewset.E233` | Model extends `WorkflowModelMixin` |
| `viewset.E234` / `E235` | `STATE_CHOICES` / `STATE_BADGES` set on model |
| `viewset.E202` | (`WorkflowViewPermissionRequired`) `cv_permission` valid |
| `crud_views_workflow.E001` / `E002` | `django_fsm` / `fsm_admin` importable |
| `crud_views.W362` / `E361` | Workflow class keys without the app / invalid class value |

---

## Migrating from 0.30

**Workflow validation and database alignment (#322).** Additive: `workflow_check_transition`, `run_transition`,
`cv_transition_presentation="buttons"`; radio remains the default and existing form subclasses keep working.
`WorkflowForm.clean()` now returns the cleaned mapping. Breaking:

- **Align reads, actor identity and writes.** Execution binds to one write alias; inputs loaded from a replica (or a
  separate history/content-type database) now raise `ImproperlyConfigured`. Load object and actor on the write
  alias (see [Database Alignment](#database-alignment)).
- **Literal help and shared comment visibility.** `cv_transition_help_text` / `cv_comment_help_text` are escaped
  literal text in both presentations — replace HTML help with plain text (put trusted markup in an app template).
  All-NONE now omits the visible comment wrapper/label/help; update copied layouts/tests that expected it.
- **Optional buttons and custom renderers.** When opting into buttons, keep the transition widget, remove a generic
  submit from a replacement `get_form_actions()`/helper, keep eligible Cancel, and follow the widget contract.
- Expected business/comment refusals now render field errors after rollback with no success effects; exceptions from
  the transition/save/history/`on_transition` still propagate. Direct decorated calls still bypass everything.

**Workflow action body.** A copied `crud_views_workflow/view_workflow.action.html` must extend the shared frame,
drop `crispy_forms_tags`, and call `cv_render_form` (a direct `{% crispy %}` call can emit duplicate CSRF tokens):

```django
{% extends "crud_views/snippets/form_frame.html" %}
{% load i18n crud_views %}
{% block cv_form_body %}
{% if has_workflow_choices %}
    {% cv_heading level=5 %}{% translate "Workflow Action" %}{% endcv_heading %}
    <form class="cv-form" method="post" novalidate>
        {% csrf_token %}
        {{ form.non_form_errors }}
        {% cv_render_form %}
    </form>
{% else %}
    {% translate "There are no workflow steps available from the current state." %}
{% endif %}
{% endblock %}
```

In a copied history template, wrap **only the table** in a div with `workflow:history-wrapper`, put
`workflow:history-table` on the table, keep the heading outside the wrapper, and omit the whole section when empty.
A copied `badge.html` should consume `badge_class` (or be deleted).

---

## Import Paths

```python
# Public API (lazy package exports; safe to import in models.py)
from crud_views_workflow.lib import (
    BadgeEnum, WorkflowComment, WorkflowForm, WorkflowModelMixin,
    WorkflowView, WorkflowViewPermissionRequired, run_transition,
)

# Submodule paths still work: crud_views_workflow.lib.mixins / .enums / .forms / .views / .execution
from crud_views_workflow.models import WorkflowInfo
```

`_TransitionButtons`, private execution/refusal helpers and `_workflow_*` members are internal, not extension APIs.
