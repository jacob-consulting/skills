# Polymorphic models (`crud_views_polymorphic`)

Scope: CRUD views for django-polymorphic models — the two-step create flow (choose subtype, then fill the subtype
form), subtype-aware update/detail/delete, per-subtype property grids, subtype filtering, error behavior and system
checks.

*Available since 0.5.0.*

## Setup

```bash
pip install django-crud-views[polymorphic]   # django-polymorphic >= 4.6.0 (since 1.0.0rc1; was 3.1.0)
```

```python
INSTALLED_APPS = [..., "polymorphic", "crud_views_polymorphic.apps.CrudViewsPolymorphicConfig"]
```

The 4.6.0 minimum: 3.1.0 imports the undeclared `pkg_resources`, and earlier 4.x releases break the delete preview.

```python
from polymorphic.models import PolymorphicModel

class Vehicle(PolymorphicModel):
    name = models.CharField(max_length=128)

class Car(Vehicle):
    doors = models.IntegerField()

class Truck(Vehicle):
    payload_tons = models.FloatField()
```

## Views

Everything is exported from `crud_views_polymorphic.lib`:

| Class | `cv_key` | Permission |
|---|---|---|
| `PolymorphicCreateSelectView` / `…PermissionRequired` | `create_select` (path `create/select`) | `add` |
| `PolymorphicCreateView` / `…PermissionRequired` | `create` (path `create/ct/<polymorphic_ctype_id>/`) | `add` |
| `PolymorphicUpdateView` / `…PermissionRequired` | `update` | `change` |
| `PolymorphicDetailView` / `…PermissionRequired` | `detail` | `view` |
| `PolymorphicDeleteView` / `…PermissionRequired` | `delete` | `delete` |
| `PolymorphicContentTypeForm` | selector form for step 1 | — |

```python
from django.forms import modelform_factory

from crud_views.lib.crispy import CrispyDeleteForm, CrispyViewMixin
from crud_views.lib.views import ListViewPermissionRequired, ListViewTableMixin
from crud_views.lib.viewset import ViewSet
from crud_views_object_detail.lib import ObjectDetailMixin, PropertyGroupConfig
from crud_views_polymorphic.lib import (
    PolymorphicContentTypeForm,
    PolymorphicCreateSelectViewPermissionRequired,
    PolymorphicCreateViewPermissionRequired,
    PolymorphicDeleteViewPermissionRequired,
    PolymorphicDetailViewPermissionRequired,
    PolymorphicUpdateViewPermissionRequired,
)

cv_vehicle = ViewSet(model=Vehicle, name="vehicle")

CarForm = modelform_factory(Car, fields=["name", "doors"])
TruckForm = modelform_factory(Truck, fields=["name", "payload_tons"])
COMMON_GROUP = PropertyGroupConfig(title="Vehicle", properties=["name"])


class VehicleListView(ListViewTableMixin, ListViewPermissionRequired):
    cv_viewset = cv_vehicle
    cv_list_actions = ["detail", "update", "delete"]
    cv_context_actions = ["create_select"]          # not "create"


class VehicleCreateSelectView(CrispyViewMixin, PolymorphicCreateSelectViewPermissionRequired):
    form_class = PolymorphicContentTypeForm
    cv_viewset = cv_vehicle
    # cv_polymorphic_include = [Car, Truck]   # optional whitelist
    # cv_polymorphic_exclude = [...]          # optional blacklist (not both: E220)


class VehicleCreateView(CrispyViewMixin, PolymorphicCreateViewPermissionRequired):
    cv_viewset = cv_vehicle
    polymorphic_forms = {Car: CarForm, Truck: TruckForm}


class VehicleUpdateView(CrispyViewMixin, PolymorphicUpdateViewPermissionRequired):
    cv_viewset = cv_vehicle
    polymorphic_forms = {Car: CarForm, Truck: TruckForm}


class VehicleDeleteView(CrispyViewMixin, PolymorphicDeleteViewPermissionRequired):
    form_class = CrispyDeleteForm
    cv_viewset = cv_vehicle


class VehicleDetailView(ObjectDetailMixin, PolymorphicDetailViewPermissionRequired):   # mixin first
    cv_viewset = cv_vehicle
    cv_property_display = {                          # model mapping, since 1.0.0rc1
        Car: [COMMON_GROUP, {"title": "Car", "properties": ["doors"]}],
        Truck: [COMMON_GROUP, {"title": "Truck", "properties": ["payload_tons"]}],
    }

# urls.py: urlpatterns = cv_vehicle.urlpatterns
```

`PolymorphicDetailViewPermissionRequired` is a simple template-driven view; the property grid needs
`ObjectDetailMixin` **first** in the bases ([detail-views.md](detail-views.md)).

For a "type" list column: `tables.Column(accessor="polymorphic_ctype__model", verbose_name="Type")`.

## Two-step create flow

1. **`create_select`** renders a `ChoiceField` (`polymorphic_ctype_id`, label "Type") with every subclass of the
   ViewSet model (recursive `__subclasses__()`, concrete content types). On submit it redirects to `create` with the
   chosen content-type id and forwards a valid Cancel origin. Success key `list`. Context actions default to
   `["home", "create_select"]` (`CRUD_VIEWS_CREATE_SELECT_CONTEXT_ACTIONS`).
2. **`create`** reads `polymorphic_ctype_id` from the URL (`<prefix>/create/ct/<id>/`), resolves the subtype and
   renders its form from `polymorphic_forms`. Its context actions default to `["home"]`
   (`CRUD_VIEWS_POLYMORPHIC_CREATE_CONTEXT_ACTIONS`). **Never add `"create"`**: that button can't be reversed without a
   content type → `NoReverseMatch`. Up to 0.29.2 the view inherited `["home", "create"]` and needed
   `cv_context_actions = ["home"]` by hand ([migration.md](migration.md)). The old double-slash URL
   `create//ct/<id>/` (before 0.29.3) still resolves; `reverse()` produces the single-slash form.

Type labels use `capfirst` of the content type name (since 1.0.0rc1): `car` → `Car`, `premium USB equipment` →
`Premium USB equipment`; remaining casing and lazy translations are kept, no extra queries. Remove any application
workaround that capitalized them.

Custom selector form: set `form_class` to a subclass of `PolymorphicContentTypeForm` — it must keep the
`polymorphic_ctype_choices` keyword argument (the view passes the filtered choices).

### Filtering subtypes

| Attribute (on the create-select view) | Type | Effect |
|---|---|---|
| `cv_polymorphic_include` | `list[type]` or `None` | only these subtypes are offered |
| `cv_polymorphic_exclude` | `list[type]` or `None` | these subtypes are hidden |

Setting both fails system check `E220`. Filtering only affects the picker; a hand-built `create/ct/<id>/` URL is
decided by `polymorphic_forms` (below).

## `polymorphic_forms` and error behavior

`polymorphic_forms` (create and update) maps **each subtype model class to its form class**; the form is chosen from
the URL content type (create) or the object's `polymorphic_ctype_id` (update). Since 1.0.0rc1:

| Situation | Result |
|---|---|
| Unknown content-type id in the create URL (GET or POST) | 404 |
| Subtype not in `polymorphic_forms` (foreign/unlisted content type, or an object of an unmapped subtype on update) | 404 |
| `polymorphic_forms` missing or empty | `ValueError` (configuration error) |
| Mapping value is falsy (`{Car: None}`) | `ValueError` |

Configure a form for every subtype the picker offers, or the user picks one and gets 404.

## Per-subtype property grids

Since 1.0.0rc1 `cv_property_display` may be a **mapping from exact model class to a group list** (dicts and
`PropertyGroupConfig` mixed). Selection uses exactly `type(self.object)`: no MRO search, no default. A missing entry
raises `ImproperlyConfigured` (`myapp.views.VehicleDetailView.cv_property_display has no entry for myapp.Truck`);
serving base-model or proxy instances needs their own entries. `{Car: []}` renders no groups for Car. Invalid mapping
keys fail `viewset.E247`; values are checked like lists (`E240`–`E245`, `W246`). Details:
[detail-views.md](detail-views.md).

For groups that depend on the request or object rather than the model, override the `property_display` property
(read once at render time, after the object is loaded) and keep a class-level `cv_property_display` for the startup
checks:

```python
class VehicleDetailView(ObjectDetailMixin, PolymorphicDetailViewPermissionRequired):
    cv_viewset = cv_vehicle
    cv_property_display = [{"title": "Vehicle", "properties": ["name"]}]

    @property
    def property_display(self):
        if self.request.user.is_staff:
            return [{"title": "Staff view", "properties": ["name", "pk"]}]
        return self.cv_property_display
```

Listing every subtype's fields in one shared group instead shows the other subtypes' fields as empty rows.

## Nesting, deletes and Guardian

- **Nested polymorphic ViewSets** follow the shared ancestor authorization (since 1.0.0rc1): detail is Read (parent
  `view`); create, type selection, update and delete are Write (parent `change`). See
  [actions-and-buttons.md](actions-and-buttons.md).
- **Delete**: HTTP `DELETE` returns 405 (since 1.0.0rc1) — post the confirmation form. The delete preview counts
  concrete polymorphic parents correctly ([form-views.md](form-views.md)).
- **With django-guardian**: set
  `GUARDIAN_GET_CONTENT_TYPE = "polymorphic.contrib.guardian.get_polymorphic_base_content_type"` to keep grants on the
  base type; a `GuardianViewSet(model=Car)` then uses `app.view_vehicle` keys ([guardian.md](guardian.md)).

## System checks

| ID | Check |
|---|---|
| `E220` | `cv_polymorphic_include` and `cv_polymorphic_exclude` not both set on a create-select view |
| `viewset.E247` | `cv_property_display` mapping keys are model classes |
