# django-crud-views Quick Start

Step-by-step setup of a fresh project and a first complete `ViewSet` (list with table and filter, detail,
create, update, delete) for package 1.0.0rc1. Distilled from the package tutorial (an Author model in a
`library` app); each step names the file it touches. Deeper topics live in the other references.

**Steps:** [1 Install](#1-install) · [2 Settings](#2-settings) ·
[3 Base template and layout](#3-base-template-and-crud-layout) · [4 Model](#4-model) ·
[5 ViewSet](#5-viewset-and-a-project-breadcrumb-mixin) · [6 List](#6-list-view-with-a-table) ·
[7 Create/update/delete](#7-create-update-delete) · [8 Detail](#8-detail-view-property-grid) ·
[9 Filter](#9-filter-optional) · [10 URLs](#10-urls) · [11 Check and permissions](#11-check-migrate-permissions) ·
[Next steps](#next-steps)

## 1. Install

```bash
pip install --pre django-crud-views              # or: uv add --prerelease=allow django-crud-views
pip install --pre "django-crud-views[ordered]"   # extras: workflow, polymorphic, ordered, guardian, all
```

**1.0.0rc1 is a pre-release:** without `--pre` (uv: `--prerelease=allow`), pip installs the latest stable
release, 0.30.0, and this skill's 1.0 code fails on it. Pin it in requirements as `django-crud-views>=1.0.0rc1`.

Supported (1.0): **Python 3.12–3.15**, **Django 5.2, 6.0 and 6.1** (Django 6.1 since 1.0.0rc1). Django 4.2 is
supported only on Python 3.12–3.13. The core dependency already pulls in django-tables2, django-filter,
django-crispy-forms and crispy-bootstrap5.

1.0 raised dependency floors (refresh lock files and keep your extras when upgrading): Django >= 4.2.8,
Pydantic >= 2.9.0, typing-extensions >= 4.12.0, django-polymorphic >= 4.6.0 (`polymorphic` extra),
django-guardian >= 3.3.1 (`guardian` extra).

**django-bootstrap5 is no longer a dependency** (since 1.0.0rc1). Nothing in the package needs it. Use
`{% cv_messages %}` instead of `{% bootstrap_messages %}`. If your own templates still use other
`django_bootstrap5` tags (`{% bootstrap_css %}` ...), add `django-bootstrap5` to your own requirements and keep
`django_bootstrap5` in `INSTALLED_APPS`, otherwise `{% load django_bootstrap5 %}` raises `TemplateSyntaxError`.

## 2. Settings

Keep Django's generated settings (auth, sessions, messages, CSRF middleware and the messages context processor);
add:

```python
INSTALLED_APPS += [
    "django.contrib.humanize",        # NaturalDayColumn / NaturalTimeColumn
    "crispy_forms",
    "crispy_bootstrap5",
    "django_tables2",
    "crud_views",                     # or "crud_views.apps.CrudViewsConfig"
    "crud_views_object_detail",       # only if you use ObjectDetailView (step 8)
    "library",                        # your app
]
TEMPLATES[0]["DIRS"] = [BASE_DIR / "templates"]
CRISPY_TEMPLATE_PACK = "bootstrap5"
CRISPY_ALLOWED_TEMPLATE_PACKS = "bootstrap5"
CRUD_VIEWS_EXTENDS = "project/crud_views.html"   # required: the CRUD layout of step 3
LOGIN_URL = "admin:login"                         # anonymous users are redirected here
```

The distribution contains six apps; add only those you use: `crud_views`, `crud_views_object_detail` (no
extra), `crud_views_workflow` (`workflow`), `crud_views_polymorphic` (`polymorphic`), `crud_views_guardian`
(`guardian`), `crud_views_experimental` (explicit opt-in). Ordering is the `ordered` extra plus the third-party
`"ordered_model"` app, not a package app. `crud_views_workflow` ships migrations (run `migrate`
after adding it); `crud_views` and `crud_views_object_detail` need none.

## 3. Base template and CRUD layout

Every crud_views page renders `{% extends cv_extends %}`. Use two project templates: a **site base** (HTML
document and assets) and a **CRUD layout** (heading, actions, content blocks) that `CRUD_VIEWS_EXTENDS` points
to. Since 1.0.0rc1 this layout contract is documented and checked (#444).

`templates/project/base.html`:

```django
{% load crud_views %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{% block title %}My site{% endblock title %}</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.7.2/css/all.min.css">
    {% cv_css %}
</head>
<body>
    <main class="container py-3">
        {% cv_messages %}
        {% block content %}{% endblock content %}
    </main>
    {% cv_config %}
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
    {% cv_js %}
</body>
</html>
```

`templates/project/crud_views.html`:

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

Rules that bite:

- **`cv_content` is mandatory.** Stock views fill it; without it the page renders but the table/form/detail
  disappears. `crud_views.W111` (since 1.0.0rc1) warns when the global `CRUD_VIEWS_EXTENDS` template's
  literal `{% extends %}` chain declares no `cv_content` block (a block from an `{% include %}` does not count;
  dynamic parents are inconclusive and silent). It checks only the global layout, not per-view/per-ViewSet ones.
- Unset `CRUD_VIEWS_EXTENDS` or a missing template: `crud_views.E100`. A missing per-ViewSet `extends` /
  per-view `cv_extends_template`: `viewset.E111`. Those override templates must not themselves
  `{% extends cv_extends %}` (raises `TemplateDoesNotExist`).
- `{% cv_css %}`, `{% cv_config %}` (before `{% cv_js %}`), `{% cv_js %}` and `{% cv_messages %}` render
  nothing until placed; without `{% cv_messages %}` the success messages queued by `MessageMixin` never show.
  Bootstrap CSS/JS and Font Awesome are not Python dependencies: load them yourself. Font Awesome makes the
  default icons visible (icon-only actions are invisible without it).
- Theme packages (CoreUI, Tabler) supply a page template: a layout containing only
  `{% extends "crud_views_tabler/page.html" %}` is valid because the inherited chain defines `cv_content`.

Full block table, heading levels and resolution order: [templates-and-navigation.md](templates-and-navigation.md).

## 4. Model

A plain Django model. The primary key type decides the URL converter and the link column (step 6).

```python
# library/models.py
import uuid
from django.db import models
from django.utils.translation import gettext_lazy as _

class Author(models.Model):
    id = models.UUIDField(_("ID"), primary_key=True, default=uuid.uuid4, editable=False)
    first_name = models.CharField(_("first name"), max_length=100)
    last_name = models.CharField(_("last name"), max_length=100)
    pseudonym = models.CharField(_("pseudonym"), max_length=100, blank=True)

    class Meta:
        ordering = ["last_name", "first_name"]
        verbose_name = _("author")            # verbose names become UI labels
        verbose_name_plural = _("authors")

    def __str__(self):
        return f"{self.first_name} {self.last_name}"
```

## 5. ViewSet and a project breadcrumb mixin

```python
# project/views.py
from crud_views.lib.breadcrumb import CrudViewBreadcrumbMixin

class BreadcrumbMixin(CrudViewBreadcrumbMixin):
    """Project-wide adoption point: every CRUD view inherits this first."""
```

```python
# library/views.py
from crud_views.lib.viewset import ViewSet
from library.models import Author

cv_author = ViewSet(model=Author, name="author", icon_header="far:user")
```

`name` is the URL prefix and the view-key namespace. `icon_header` takes an icon value (`prefix:name`,
semantic name or raw CSS class, see [icons.md](icons.md)). Every view class with `cv_viewset = cv_author`
registers itself on the ViewSet when its module is imported; sibling links and row actions appear only for
registered views.

## 6. List view with a table

```python
import django_tables2 as tables
from crud_views.lib.table import Table, UUIDLinkDetailColumn
from crud_views.lib.views import ListViewPermissionRequired, ListViewTableMixin

class AuthorTable(Table):
    id = UUIDLinkDetailColumn(attrs=Table.ca.ID)   # integer/slug pk: LinkDetailColumn()
    first_name = tables.Column()
    last_name = tables.Column()
    pseudonym = tables.Column()

class AuthorListView(BreadcrumbMixin, ListViewTableMixin, ListViewPermissionRequired):
    cv_viewset = cv_author
    table_class = AuthorTable
    # cv_list_actions defaults to CRUD_VIEWS_LIST_ACTIONS = ["detail", "update", "delete"]
```

The detail-link column needs a registered detail view (step 8); use a plain `tables.Column` until then.
Sorting and pagination come from `ListViewTableMixin`. More: [lists-and-cards.md](lists-and-cards.md).

## 7. Create, update, delete

```python
from crispy_forms.layout import Row
from django.utils.translation import gettext_lazy as _
from crud_views.lib.crispy import Column4, CrispyDeleteForm, CrispyModelForm, CrispyViewMixin
from crud_views.lib.views import (
    CreateViewPermissionRequired, DeleteViewPermissionRequired, MessageMixin, UpdateViewPermissionRequired,
)

class AuthorForm(CrispyModelForm):            # submit button label defaults to "Save"; set submit_label to change
    class Meta:
        model = Author
        fields = ["first_name", "last_name", "pseudonym"]

    def get_layout_fields(self):
        return Row(Column4("first_name"), Column4("last_name"), Column4("pseudonym"))

class AuthorCreateView(BreadcrumbMixin, CrispyViewMixin, MessageMixin, CreateViewPermissionRequired):
    cv_viewset = cv_author
    form_class = AuthorForm
    cv_message_template_code = _("Created author “{{ object }}”")
    cv_success_keys = ["list"]
    cv_cancel_keys = ["list"]

class AuthorUpdateView(BreadcrumbMixin, CrispyViewMixin, MessageMixin, UpdateViewPermissionRequired):
    cv_viewset = cv_author
    form_class = AuthorForm
    cv_message_template_code = _("Updated author “{{ object }}”")
    cv_success_keys = ["list"]
    cv_cancel_keys = ["list"]

class AuthorDeleteView(BreadcrumbMixin, CrispyViewMixin, MessageMixin, DeleteViewPermissionRequired):
    cv_viewset = cv_author
    form_class = CrispyDeleteForm             # confirmation checkbox form
    cv_message_template_code = _("Deleted author “{{ object }}”")
    cv_success_keys = ["list"]
    cv_cancel_keys = ["list"]
```

- `CrispyViewMixin` passes the view into the form kwargs so `CrispyModelForm` builds its helper; it goes before
  the view base. `Column2`/`Column4`/`Column6` default to `col-md-2/4/6`.
- `cv_message_template_code` is a Django template string rendered with `object` in context: write
  `{{ object }}`, not `{object}`. `cv_message_template` names a template file instead. The message is only
  queued; `{% cv_messages %}` shows it.
- `cv_success_keys` / `cv_cancel_keys` are view keys tried in order (here back to the list).
- Delete previews/modals (`cv_show_related_objects`, `cv_modal`): see [form-views.md](form-views.md).

## 8. Detail view (property grid)

Needs `"crud_views_object_detail"` in `INSTALLED_APPS` (step 2).

```python
from crud_views_object_detail.lib import ObjectDetailViewPermissionRequired

class AuthorDetailView(BreadcrumbMixin, ObjectDetailViewPermissionRequired):
    cv_viewset = cv_author
    cv_property_display = [
        {
            "title": _("Author"),
            "icon": "fas:user",          # prefixed icon value; a bare "user" renders an invisible <i class="user">
            "properties": [
                "id", "first_name", "last_name", "pseudonym",
                {"path": "book_count", "detail": _("Number of books")},
            ],
        },
    ]

    def book_count(self, instance):      # view-callable fallback: path not found on the model
        return instance.book_set.count()
```

For a hand-written template use `DetailViewPermissionRequired` + `template_name` instead. Everything about
both detail views (paths, links, badges, layouts, help text, choice labels): [detail-views.md](detail-views.md).

## 9. Filter (optional)

```python
import django_filters
from crispy_forms.layout import Layout, Row
from crud_views.lib.views import ListViewFilterFormHelper, ListViewTableFilterMixin

class AuthorFilter(django_filters.FilterSet):
    first_name = django_filters.CharFilter(lookup_expr="icontains")
    last_name = django_filters.CharFilter(lookup_expr="icontains")

    class Meta:
        model = Author
        fields = ["first_name", "last_name"]

class AuthorFilterFormHelper(ListViewFilterFormHelper):
    layout = Layout(Row(Column4("first_name"), Column4("last_name")))   # Apply/Reset are appended for you

class AuthorListView(BreadcrumbMixin, ListViewTableMixin, ListViewTableFilterMixin, ListViewPermissionRequired):
    cv_viewset = cv_author
    table_class = AuthorTable
    filterset_class = AuthorFilter
    formhelper_class = AuthorFilterFormHelper
```

Declare only fields in the helper `layout`; override `get_form_actions()` to change the buttons
(`helper.inputs = []` no longer hides them in 1.0).

## 10. URLs

```python
# library/urls.py
from library.views import cv_author
urlpatterns = cv_author.urlpatterns          # several ViewSets: cv_author.urlpatterns + cv_book.urlpatterns

# project/urls.py
urlpatterns = [
    path("", HomeView.as_view(), name="home"),
    path("admin/", admin.site.urls),
    path("library/", include("library.urls")),
]
```

Resulting URLs: `/library/author/`, `/library/author/create/`, `/library/author/<pk>/detail/`,
`.../<pk>/update/`, `.../<pk>/delete/`. Import the views module from `urls.py` so every view registers.

## 11. Check, migrate, permissions

```bash
python manage.py check            # expect no issues, in particular no crud_views.W111
python manage.py makemigrations library && python manage.py migrate
```

`*PermissionRequired` views check Django model permissions; buttons for denied targets are hidden, and direct
requests return 403. A superuser bypasses everything, so test with a staff user holding explicit grants.

| Page/action | Permission |
|---|---|
| list, detail | `view` |
| create | `add` |
| update, ordered up/down | `change` |
| delete | `delete` |

Nested ViewSets additionally check their URL ancestors (reads need parent `view`, writes parent `change`).

## Next steps

- Reorderable rows: `uv add "django-crud-views[ordered]"`, model extends `ordered_model.models.OrderedModel`
  (`class Meta(OrderedModel.Meta)`), add `"ordered_model"` to `INSTALLED_APPS`, views
  `OrderedUpViewPermissionRequired` / `OrderedDownViewPermissionRequired`, and `"up"`, `"down"` in
  `cv_list_actions` ([lists-and-cards.md](lists-and-cards.md)).
- Leading breadcrumb item: `CRUD_VIEWS_BREADCRUMB_PREFIX = [{"title": "Home", "url_name": "home"}]`
  ([templates-and-navigation.md](templates-and-navigation.md)).
- Upgrading an existing 0.29/0.30 project: run `python manage.py check` first, then [migration.md](migration.md).
