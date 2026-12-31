# System checks

Index of every system check ID of django-crud-views 1.0.0rc1, with a one-line meaning and the skill file that
explains the setting or attribute behind it. Run `python manage.py check` after wiring views: most
misconfigurations surface there rather than at request time.

- [How IDs work](#how-ids-work)
- [Writing a project check](#writing-a-project-check)
- [ViewSet and view configuration (`viewset.*`)](#viewset-and-view-configuration-viewset)
- [Core settings and integrations (`crud_views.*`)](#core-settings-and-integrations-crud_views)
- [Optional apps](#optional-apps)
- [IDs that changed or disappeared](#ids-that-changed-or-disappeared)
- [Unknown `cv_*` attributes (W280)](#unknown-cv_-attributes-w280)

## How IDs work

Since 1.0.0rc1 (#447) every full ID names exactly one condition, is documented and stable under the package's
stability policy (message wording is not). Use the full ID in `SILENCED_SYSTEM_CHECKS`. `E` = error (blocks
`runserver`/`migrate`), `W` = warning. Namespaces:

- `viewset.*` — view and ViewSet configuration, also emitted by object-detail, polymorphic, workflow and bulk helpers.
- `crud_views.*` — settings, forms/formsets, assets, icons, button classes.
- `crud_views_guardian.*`, `crud_views_workflow.*` — optional apps.
- `experimental_navigation.*` — the experimental navigation app (own, experimental policy).

Some misconfigurations raise at runtime instead of a check: removed `GuardianViewSet` keys and
`CardAction(no_label=...)` raise a Pydantic `ValidationError`; invalid ancestor settings fail at startup with
`ValidationError`; an old-signature `cv_get_context()` override raises `TypeError` on first render.

## Writing a project check

To find views missing a project access mixin, register a Django check in your app's `checks.py` with
`@register()` from `django.core.checks`. Import the module in `AppConfig.ready()` and run `python manage.py check`.
Use these two APIs, stable since 1.0.0rc2, in order.

1. Call `crud_views.checks.url_configuration_loaded() -> bool` with no arguments. Importing URLconfs can
   register new ViewSets and add views to existing ones. A missing `ROOT_URLCONF` or failed traversal,
   including a failed import, returns `False`. The reference example returns `myproject.E002` and stops
   to avoid a partial audit. Django's own URL checks can raise the import error before `manage.py check`
   displays `myproject.E002`. A `True` result means Django could traverse the root and included patterns.
   During a reentrant import, a module can expose an empty `urlpatterns` and register views later.
2. Call the static method `crud_views.lib.viewset.ViewSet.registered() -> tuple["ViewSet", ...]`.
   It never loads URLs. It returns the original ViewSets, including subclasses, in registration order.
   Take a new snapshot to see additional ViewSets. Each member's `get_all_views()` mapping remains live.
3. Inspect each class in `viewset.get_all_views().items()` with its key. The example skips subclasses of
   `ProjectAccessMixin` and the `manage` key, then reports `myproject.E001` with the offending class as `obj`.
   The stock manage view checks its own settings and group membership. Review the exemption if you replace it.

Your project owns both `myproject` IDs, the mixin and its exemptions. A system check audits declarations.
Enforce access on each request in the mixin, for example through `cv_check_request()`.

## ViewSet and view configuration (`viewset.*`)

| ID | Meaning | Details |
|---|---|---|
| `viewset.E002` | ViewSet `name` violates the naming grammar | [api-reference.md](api-reference.md) |
| `viewset.E003` | ViewSet URL `prefix` violates the path grammar | [api-reference.md](api-reference.md) |
| `viewset.E100` | a required attribute is absent or unset | [api-reference.md](api-reference.md) |
| `viewset.E101` | an attribute has the wrong type | [api-reference.md](api-reference.md) |
| `viewset.E110` | a required template / `*_template_code` is unset or unavailable (header, paragraph, action labels — backend-only views still need action labels) | [form-views.md](form-views.md) |
| `viewset.E111` | a configured optional template (`extends`, `cv_extends_template`, …) cannot be loaded or re-extends `cv_extends` | [templates-and-navigation.md](templates-and-navigation.md) |
| `viewset.E200` | view `cv_key` violates the naming grammar | [api-reference.md](api-reference.md) |
| `viewset.E201` | view `cv_path` violates the path grammar | [api-reference.md](api-reference.md) |
| `viewset.E202` | permission-required view without `cv_permission` | [api-reference.md](api-reference.md) |
| `viewset.E204` | `cv_formsets` missing or not a `FormSets` instance | [forms-and-formsets.md](forms-and-formsets.md) |
| `viewset.E205` | a typed mapping has invalid keys/values, e.g. `cv_polymorphic_formsets` not `{Model: FormSets}` | [polymorphic.md](polymorphic.md) |
| `viewset.E206` | `cv_formsets_required` unset | [forms-and-formsets.md](forms-and-formsets.md) |
| `viewset.E207` | `cv_inaccessible_actions` not `None`/`"hide"`/`"disable"` or (since 1.0.0rc2) a complete mapping with the keys `"permission"` and `"state"`; a mapping with a missing key, an unexpected key or a wrong value is reported and named in the message. The ViewSet argument `inaccessible_actions` raises a pydantic `ValidationError` at construction instead | [actions-and-buttons.md](actions-and-buttons.md) |
| `viewset.E208` | `cv_*_actions_inline` not `None` or a list of strings | [actions-and-buttons.md](actions-and-buttons.md) |
| `viewset.E209` | a variant (`cv_action_variant`, `CardAction.variant`, …) is not a known semantic variant (since 1.0.0rc1) | [buttons.md](buttons.md) |
| `viewset.E210` | a scalar label mode is invalid: `CardAction.label_mode`, `cv_card_actions_label_mode`, `cv_context_action_label_mode`, one value of a form map (since 1.0.0rc1) | [actions-and-buttons.md](actions-and-buttons.md) |
| `viewset.E211` | a view's / ViewSet's own `*_actions_label_mode` map is malformed (since 1.0.0rc1) | [actions-and-buttons.md](actions-and-buttons.md) |
| `viewset.E220` | both `cv_polymorphic_include` and `cv_polymorphic_exclude` set | [polymorphic.md](polymorphic.md) |
| `viewset.E230` | workflow `form_class` unset | [workflow.md](workflow.md) |
| `viewset.E231` | workflow transition label unset | [workflow.md](workflow.md) |
| `viewset.E232` | workflow comment label unset | [workflow.md](workflow.md) |
| `viewset.E233` | workflow model does not inherit `WorkflowModelMixin` | [workflow.md](workflow.md) |
| `viewset.E234` | workflow `STATE_CHOICES` unset | [workflow.md](workflow.md) |
| `viewset.E235` | workflow `STATE_BADGES` unset | [workflow.md](workflow.md) |
| `viewset.E240` | `cv_property_display` unset | [detail-views.md](detail-views.md) |
| `viewset.E241` | property-group container has an invalid type | [detail-views.md](detail-views.md) |
| `viewset.E242` | a group is not a dict with `title` | [detail-views.md](detail-views.md) |
| `viewset.E243` | a group is not a dict with `properties` | [detail-views.md](detail-views.md) |
| `viewset.E244` | a group's `properties` is not a list | [detail-views.md](detail-views.md) |
| `viewset.E245` | a property entry is not a supported str, dict or `PropertyConfig` | [detail-views.md](detail-views.md) |
| `viewset.E247` | a key of a per-model display mapping is not a Django model class (since 1.0.0rc1) | [detail-views.md](detail-views.md) |
| `viewset.W246` | object-detail group `icon` uses an unregistered library prefix | [icons.md](icons.md) |
| `viewset.E250` | `cv_modal_size` not `""`/`"sm"`/`"lg"`/`"xl"` (`"modal-lg"` fails since 1.0.0rc1) | [form-views.md](form-views.md) |
| `viewset.E251` | `cv_modal = True` on an unsupported view type (create/update/formset pages) | [form-views.md](form-views.md) |
| `viewset.E252` | invalid `cv_cancel_keys` | [form-views.md](form-views.md) |
| `viewset.E253` | invalid `cv_success_keys` | [form-views.md](form-views.md) |
| `viewset.E254` | delete view's success target needs the deleted object | [form-views.md](form-views.md) |
| `viewset.E255` | an explicitly configured context-button target view or ViewSet does not resolve | [actions-and-buttons.md](actions-and-buttons.md) |
| `viewset.E256` | a configured Cancel has no usable fallback destination (since 1.0.0rc1) | [form-views.md](form-views.md) |
| `viewset.E260` | Resource ViewSet: `cv_permission` missing from `resource_permissions` | [resources.md](resources.md) |
| `viewset.E261` | Resource ViewSet used as a parent (Resources are leaf-only) | [resources.md](resources.md) |
| `viewset.E262` | Create/Update/Delete view on a Resource ViewSet | [resources.md](resources.md) |
| `viewset.E263` | a delete view still overrides the legacy `cv_get_related_objects()` (since 1.0.0rc1) | [form-views.md](form-views.md) |
| `viewset.E264` | an inspectable model `delete()` cannot take keyword `using` (since 1.0.0rc1) | [form-views.md](form-views.md) |
| `viewset.E265` | invalid `cv_delete_preview_limit` (since 1.0.0rc1) | [form-views.md](form-views.md) |
| `viewset.E266` | ViewSet ancestry cannot be walked (bad `ParentViewSet` name/attribute/M2M declaration) (since 1.0.0rc1) | [actions-and-buttons.md](actions-and-buttons.md) |
| `viewset.E267` | an `AncestorPolicy.actions` key names no literally registered endpoint (aliases like list→card don't count) (since 1.0.0rc1) | [actions-and-buttons.md](actions-and-buttons.md) |
| `viewset.E268` | a nested custom endpoint (`ActionView`, custom form, workflow) has no exact `actions` entry (since 1.0.0rc1) | [actions-and-buttons.md](actions-and-buttons.md) |
| `viewset.E269` | a `cv_permission` / selected permission key is not declared on its model (since 1.0.0rc1) | [api-reference.md](api-reference.md) |
| `viewset.W270` | `cv_breadcrumb_key_object` names no registered view | [templates-and-navigation.md](templates-and-navigation.md) |
| `viewset.E271` | `cv_bulk_actions` is not a tuple of unique non-empty strings (since 1.0.0rc1) | [bulk-actions.md](bulk-actions.md) |
| `viewset.E272` | a bulk action key names no `BulkFormViewPermissionRequired` in the same ViewSet | [bulk-actions.md](bulk-actions.md) |
| `viewset.E273` | bulk selection on an unsupported view (needs a table list or card view on an ORM ViewSet) | [bulk-actions.md](bulk-actions.md) |
| `viewset.W274` | page size exceeds a bulk action's `cv_bulk_max` | [bulk-actions.md](bulk-actions.md) |
| `viewset.W275` | a bulk destination does not accept its return origin (Cancel falls back to `cv_cancel_key`) | [bulk-actions.md](bulk-actions.md) |
| `viewset.E276` | bulk target lacks an ORM model with a single scalar primary key | [bulk-actions.md](bulk-actions.md) |
| `viewset.E277` | `cv_bulk_max` not a positive int (bool rejected) | [bulk-actions.md](bulk-actions.md) |
| `viewset.E278` | bulk `form_class` is not a `CrispyForm` subclass | [bulk-actions.md](bulk-actions.md) |
| `viewset.E279` | bulk destination must write in `cv_form_valid` and set `cv_object = False` | [bulk-actions.md](bulk-actions.md) |
| `viewset.W280` | unknown `cv_*` data attribute (typo or removed name) | [below](#unknown-cv_-attributes-w280) |
| `viewset.E280` | `cv_navbar` is not a `NavBar` declaration / empty owner name (since 1.0.0rc1) | [templates-and-navigation.md](templates-and-navigation.md) |
| `viewset.E281` | navbar attached to an incompatible owner context (owner needs an object) | [templates-and-navigation.md](templates-and-navigation.md) |
| `viewset.E282` | navbar destination invalid (unknown owner or child ViewSet) | [templates-and-navigation.md](templates-and-navigation.md) |
| `viewset.E283` | navbar repeats an owner key or child ViewSet | [templates-and-navigation.md](templates-and-navigation.md) |
| `viewset.E284` | navbar template cannot be loaded | [templates-and-navigation.md](templates-and-navigation.md) |
| `viewset.W290` | a view's own `cv_*_actions_inline` names a key not among that location's actions | [actions-and-buttons.md](actions-and-buttons.md) |
| `viewset.W291` | a view's own label-mode map names an unknown action key or form kind (since 1.0.0rc1) | [actions-and-buttons.md](actions-and-buttons.md) |
| `viewset.W292` | a statically inspectable icon-only control (action or form button) has no usable icon (since 1.0.0rc1) | [buttons.md](buttons.md) |

`viewset.E280` (navbar) and `viewset.W280` (unknown attribute) share the number but are different IDs.

## Core settings and integrations (`crud_views.*`)

| ID | Meaning | Details |
|---|---|---|
| `crud_views.E100` | `CRUD_VIEWS_EXTENDS` unset or its template not found | [settings.md](settings.md) |
| `crud_views.E101` | `CRUD_VIEWS_MANAGE_VIEWS_ENABLED` not `"yes"`/`"no"`/`"debug_only"` | [settings.md](settings.md), [manage.md](manage.md) |
| `crud_views.E102` | malformed `CRUD_VIEWS_BREADCRUMB_PREFIX` entry | [templates-and-navigation.md](templates-and-navigation.md) |
| `crud_views.E103` | `CRUD_VIEWS_ORIGIN_PARAM` not matching `^[a-z][a-z0-9_]*$` | [form-views.md](form-views.md) |
| `crud_views.E104` | `CRUD_VIEWS_INACCESSIBLE_ACTIONS` not `"hide"`/`"disable"` or (since 1.0.0rc2) a complete mapping with the keys `"permission"` and `"state"`; a mapping with a missing key, an unexpected key or a wrong value is reported and named in the message | [actions-and-buttons.md](actions-and-buttons.md) |
| `crud_views.E105` | a `CRUD_VIEWS_*_ACTIONS_INLINE` setting not `None` or a list of strings | [actions-and-buttons.md](actions-and-buttons.md) |
| `crud_views.E106` | a `CRUD_VIEWS_{CONTEXT,LIST,FORM}_ACTIONS_LABEL_MODE` map is invalid (since 1.0.0rc1) | [settings.md](settings.md) |
| `crud_views.E107` | `CRUD_VIEWS_HEADER_LEVEL` not `None` or int 1–5 (since 1.0.0rc1) | [settings.md](settings.md) |
| `crud_views.E108` | `CRUD_VIEWS_LABEL_MODE_DEFAULTS` invalid: not a dict, unknown location, bad mode (since 1.0.0rc1) | [settings.md](settings.md) |
| `crud_views.E109` | `CRUD_VIEWS_DELETE_PREVIEW_LIMIT` not a positive int or `None` (since 1.0.0rc1) | [settings.md](settings.md) |
| `crud_views.W110` | `CRUD_VIEWS_THEME` is set — it has no effect | [theming.md](theming.md) |
| `crud_views.W111` | the `CRUD_VIEWS_EXTENDS` inheritance chain defines no `cv_content` block — views render empty (since 1.0.0rc1) | [templates-and-navigation.md](templates-and-navigation.md) |
| `crud_views.E300` | ordered view or `can_order` formset without `django-ordered-model` installed | [lists-and-cards.md](lists-and-cards.md) |
| `crud_views.E310` | nested conditional formsets | [forms-and-formsets.md](forms-and-formsets.md) |
| `crud_views.E311` | conditional group names a toggle field missing from the form | [forms-and-formsets.md](forms-and-formsets.md) |
| `crud_views.E312` | a conditional field has no supported automatic empty value — set `empty_values` (since 1.0.0rc1, replaces W320) | [forms-and-formsets.md](forms-and-formsets.md) |
| `crud_views.E313` | invalid conditional value-group declaration (since 1.0.0rc1) | [forms-and-formsets.md](forms-and-formsets.md) |
| `crud_views.W321` | conditional formset `purge` on a formset that forbids row deletion | [forms-and-formsets.md](forms-and-formsets.md) |
| `crud_views.E330` | SRI `integrity` without `sha256-`/`sha384-`/`sha512-` prefix | [assets.md](assets.md) |
| `crud_views.W330` | vendored asset stamps or files missing | [assets.md](assets.md) |
| `crud_views.W331` | vendored asset version differs from the manifest | [assets.md](assets.md) |
| `crud_views.W332` | `integrity` set on a same-origin static path | [assets.md](assets.md) |
| `crud_views.W340` | `CRUD_VIEWS_ASSETS_BUNDLED` without the pipeline source integration it needs | [assets.md](assets.md) |
| `crud_views.W341` | a local asset not covered by the configured pipeline | [assets.md](assets.md) |
| `crud_views.W342` | an asset delivered twice | [assets.md](assets.md) |
| `crud_views.W343` | unknown pipeline bundle key | [assets.md](assets.md) |
| `crud_views.W344` | pipeline source kind does not match the asset kind | [assets.md](assets.md) |
| `crud_views.W345` | a bundle mixes CDN and local delivery | [assets.md](assets.md) |
| `crud_views.E350` | a removed icon setting is still defined (`CRUD_VIEWS_FILTER_ICON`, `…_ACTIONS_MENU_ICON`, `…_OBJECT_DETAIL_ICONS_*`, `…_OBJECT_DETAIL_NAMED_ICONS`) | [migration.md](migration.md) |
| `crud_views.E351` | icon renderer dotted path not importable | [icons.md](icons.md) |
| `crud_views.E354` | font icon library's `class` / standalone format unusable | [icons.md](icons.md) |
| `crud_views.E355` | icon-library config invalid (not a dict, bad renderer) | [icons.md](icons.md) |
| `crud_views.E356` | icon value (`CRUD_VIEWS_ICONS`, `cv_icon_action`, `cv_icon_header`) neither str nor `None` | [icons.md](icons.md) |
| `crud_views.W352` | icon value uses an unregistered library prefix in `CRUD_VIEWS_ICONS` | [icons.md](icons.md) |
| `crud_views.W353` | a view or ViewSet icon attribute uses an unregistered library prefix | [icons.md](icons.md) |
| `crud_views.W357` | a `CRUD_VIEWS_ICONS` entry points to another semantic name (alias chaining unsupported) (since 1.0.0rc1, was part of W352) | [icons.md](icons.md) |
| `crud_views.E360` | `CRUD_VIEWS_FILTER_RESET_BUTTON_CSS_CLASS` still defined (since 1.0.0rc1) | [buttons.md](buttons.md) |
| `crud_views.E361` | a button-class value is not a str (or `None`) | [buttons.md](buttons.md) |
| `crud_views.W362` | unknown button-class key or label-mode suffix (typo?) | [buttons.md](buttons.md) |
| `crud_views.E363` | an `*:icon-host` class is not a valid format string (only `{name_class}`) | [buttons.md](buttons.md) |
| `crud_views.E364` | a `*:container-single` value is not a container mode | [buttons.md](buttons.md) |
| `crud_views.E365` | `form:cancel-tag` not `"button"`, `"a"` or `None` | [buttons.md](buttons.md) |

## Optional apps

Since 1.0.0rc2 Guardian composition and bulk each call `url_configuration_loaded()` before
`ViewSet.registered()`. Composition can report `crud_views_guardian.E001` on its first call, and bulk can
independently report `crud_views_guardian.W002` on its first call. Both still inspect registered views
when discovery returns `False`.

| ID | Meaning | Details |
|---|---|---|
| `crud_views_guardian.E001` | a custom nested Guardian view lacks its child gate or orders it after the core view (`GuardianObjectPermissionMixin` / `GuardianQuerysetMixin` before the core class); also raises `ImproperlyConfigured` at request time (since 1.0.0rc1) | [guardian.md](guardian.md) |
| `crud_views_guardian.W002` | a Guardian bulk view does not override `cv_bulk_has_permission` — every row its queryset shows counts as permitted (since 1.0.0rc1) | [bulk-actions.md](bulk-actions.md), [guardian.md](guardian.md) |
| `crud_views_workflow.E001` | `django-fsm-2` not installed | [workflow.md](workflow.md) |
| `crud_views_workflow.E002` | `django-fsm-2-admin` not installed | [workflow.md](workflow.md) |
| `experimental_navigation.E001`–`E005` | experimental navigation: declaration/registry, target, owner, template, diagnostics configuration (only with `crud_views_experimental` installed) | [templates-and-navigation.md](templates-and-navigation.md) |

## IDs that changed or disappeared

| Old | Now | Action |
|---|---|---|
| `crud_views.W352` for an alias entry | `crud_views.W357` (1.0.0rc1) | silence aliases with W357; keep W352 for unknown prefixes; both: `["crud_views.W352", "crud_views.W357"]` |
| `crud_views.W320` (cleared conditional field not null/blank) | `crud_views.E312` error (1.0.0rc1) | configure `empty_values` explicitly for that field |

---

## Unknown `cv_*` attributes (W280)

*Available since 0.19.0.*

`viewset.W280` warns when a view declares a `cv_*` data attribute that no `crud_views` class
recognizes — a typo or an attribute left behind by a rename — with a "Did you mean …?" hint.
After upgrading to 1.0 it is the main signal for renamed view attributes.

```
viewset.W280: cv_message on <class 'myapp.views.BookCreateView'> is not a known
crud_views attribute — it is silently ignored (dead attribute or typo).
Did you mean cv_message_template_code?
```

Only non-callable data attributes are flagged, so your own `cv_*` methods and properties are
safe. To keep an intentional custom data attribute, exempt it explicitly:

```python
class BookCreateView(CreateViewPermissionRequired):
    cv_viewset = cv_book
    cv_check_ignore_attributes = frozenset({"cv_my_custom_flag"})
    cv_my_custom_flag = True
```

The allowlist is unioned across the MRO, so a mixin and the leaf view can each exempt their own.
