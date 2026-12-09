# Static assets, CSP, SRI and django-pipeline

`{% cv_css %}` / `{% cv_js %}`, the core script and stylesheet list and its required order, hand-listed static files,
`register_assets()` / `Asset`, CSP nonces, SRI, vendoring, django-pipeline bundling with `cv_sources()`, the
object-detail bundle and the opt-in experimental navigation assets. What each script needs at runtime
(`cv.adapters`, namespaces, JS registration) is theme material: see [theming.md](theming.md). Where the tags go in
the base template: [templates-and-navigation.md](templates-and-navigation.md#base-template).

## Static assets, CSP, and SRI

*Available since 0.18.0.*

`{% cv_js %}` and `{% cv_css %}` render the package's own assets plus every bundle registered
by an installed app. They emit external `<script src>` / `<link>` tags — no inline JS or CSS.

Put both in the base template named by `CRUD_VIEWS_EXTENDS` — that is what makes a registered
bundle render:

```html
{% load crud_views %}
{% cv_css %}
{% cv_js %}
```

Core scripts, rendered in this order: `adapters.js` (**first**, since 1.0.0rc1), `viewset.js`, `formset.js`,
`list.filter.js`, `modal.js`, `toggle.js`, `tooltip.js` (since 0.23.0; call `cv.initTooltips(root)` after injecting
`[data-cv-tooltip]` markup yourself), `manage.js`, `bulk.js`, all under `crud_views/js/`. Core CSS under
`crud_views/css/`: `property.css`, `table.css`, `formset.css`, `icons.css` (`.cv-icon-fw`, since 0.30.0),
`manage.css`. Core JS uses the DOM API, not jQuery; jQuery is only needed on pages with formsets and by
jQuery-based extensions (load it yourself, anywhere before `DOMContentLoaded`; the registry doesn't manage it).

The package emits **no inline `<script>` or `<style>` anywhere**, so it needs no
`'unsafe-inline'`. `{% cv_config %}` (the modal shell) is markup only — a hidden `<div>`
carrying `data-` attributes plus an empty modal container — so it needs no nonce. Modal
content is fetched from the view's own URL, so `connect-src 'self'` suffices.

### Hand-listed static files (1.0 silent break)

If you list crud_views' files by hand instead of `{% cv_css %}`/`{% cv_js %}` or `cv_sources()`:

- add `crud_views/js/adapters.js` **before every other crud_views script**. Without it modals, the filter toggle,
  tooltips and alert dismissal silently stop working (with `viewset.js` but no `adapters.js`, each alert close click
  throws `TypeError`).
- add `crud_views/css/icons.css` (menu icon width).
- list extension files after core, e.g. `crud_views_object_detail/js/tabs.js` after `adapters.js`.

Prefer the tags or `cv_sources()`: they pick up new core files automatically.

### Contributing your own JS/CSS

Call `register_assets()` from your `AppConfig.ready()` — once per key, or startup raises
`ImproperlyConfigured`. Bundles render *after* core assets, in `INSTALLED_APPS` order.

```python
from django.apps import AppConfig
from crud_views.lib.assets import Asset, register_assets

class MyAppConfig(AppConfig):
    name = "myapp"

    def ready(self):
        register_assets(
            "myapp",                                  # unique key
            js=["myapp/js/widget.js"],                # static paths
            css=["myapp/css/widget.css"],
            # emit=False registers the bundle without rendering it
        )
```

Entries are static paths, external URLs (`http://`, `https://`, `//` — rendered verbatim),
or `Asset` instances. Plain strings are normalized to `Asset` internally. The key `crud_views` is reserved for core.
Stable API: `crud_views.lib.assets` (`Asset`, `register_assets`), `crud_views.lib.vendor` (`vendor`, `VendorSpec`,
`check_vendored`), `crud_views.lib.pipeline` (`cv_sources`).

### Subresource Integrity for CDN assets

```python
register_assets(
    "myapp",
    js=[Asset(
        path="https://cdn.example.com/lib.min.js",
        integrity="sha384-…",       # sha256-/sha384-/sha512- prefixed
        # crossorigin defaults to "anonymous" when integrity is set
    )],
)
```

Two startup checks guard this: `crud_views.E330` (integrity value is not a
`sha256-`/`sha384-`/`sha512-` hash) and `crud_views.W332` (integrity set on a same-origin
static path — it breaks on every asset edit and buys no security).

### Content-Security-Policy nonces

Nonces are automatic — **no configuration needed** in the normal case. `cv_js`/`cv_css`
resolve a nonce in this order and stamp `nonce="…"` on every tag they emit:

1. `request.<CRUD_VIEWS_CSP_NONCE_ATTR>` — default `request.csp_nonce`, the django-csp convention
2. Django 6.0's built-in CSP middleware (`django.middleware.csp.get_nonce`)
3. a `csp_nonce` template-context variable

Output is byte-identical to before when no CSP middleware is present. Only change
`CRUD_VIEWS_CSP_NONCE_ATTR` (default `"csp_nonce"`) if your middleware stores the nonce
under a different request attribute.

### Bundling with django-pipeline

*Available since 0.25.0.*

```python
# settings.py
from crud_views.lib.pipeline import cv_sources

CRUD_VIEWS_ASSETS_BUNDLED = True   # cv_js/cv_css then emit only CDN entries

PIPELINE = {
    "JAVASCRIPT": {"main": {
        "source_filenames": cv_sources("js", before=["js/jquery.js"], after=["js/app.js"]),
        "output_filename": "js/main.js",
    }},
    "STYLESHEETS": {"main": {"source_filenames": cv_sources("css"), "output_filename": "css/main.css"}},
}
```

- `cv_sources()` is **lazy** — pipeline reads it after `AppConfig.ready()`, so core plus every
  registered bundle lands in the package with no hand-maintained list. Never expand it in settings
  (`[*cv_sources(...)]` raises `AppRegistryNotReady`); use `before=`/`after=` or `list + cv_sources(...)`.
- `keys=[...]` / `exclude=[...]` select bundles (`"crud_views"` = core, a reserved key) to split across
  packages; `keys=None` = all, `keys=[]` = none.
- CDN entries cannot be bundled: they stay `{% cv_js %}`/`{% cv_css %}` tags, so keep the tags in
  the base template. Core has none; an extension must be in its vendored mode to be fully bundled
  (W345 warns otherwise). `python manage.py cv_assets --external` lists the CDN entries.
- Checks: W340 (bundled, no `cv_sources()` in `PIPELINE`), W341 (asset in no package), W342 (not
  bundled → double load), W343 (unknown key), W344 (js/css mismatch), W345 (bundle mixes CDN and local).
  Hand-written `source_filenames` strings count as coverage too; globs match per path segment like
  pipeline's own (`*` does not cross `/`).

### Listing assets: `cv_assets`

`python manage.py cv_assets` lists every asset with its delivery: `tag`, `tag (CDN)`, `pipeline:<package>`, `none`
(delivered by nothing) or `none (emit=False)`. Options: `--external` (only CDN entries, the list to vendor),
`--kind js|css`, `--format table|json` (JSON also gives CDN hosts for a CSP allowlist).

## Object-detail bundle and filtered asset lists

`crud_views_object_detail` registers the bundle key **`crud_views_object_detail`** (stable key) containing
`crud_views_object_detail/js/tabs.js` (path provisional), which initializes object-detail tabs (since 1.0.0rc1).
`{% cv_js %}` and default `cv_sources("js")` (`keys=None`) include it. **Silent break:** an explicit core-only filter
`keys=["crud_views"]` now omits the tabs script; name both keys:

```python
from crud_views.lib.pipeline import cv_sources

PIPELINE["JAVASCRIPT"]["main"]["source_filenames"] = cv_sources("js", keys=["crud_views", "crud_views_object_detail"])
```

Keep it lazy; don't also add a direct `<script>` for a bundled file. Ordering: core `adapters.js` must load before
`tabs.js`, and any custom adapter/namespace wiring and the UI library (its `Tab` component) must be ready before the
extension script runs (on an already-ready document it initializes immediately; no retry). After late library
loading or inserting markup, call `cv.initObjectDetailTabs(root)`. Modal content is (re)initialized automatically.
Theme wiring details: [theming.md](theming.md).

## Vendoring third-party files

For extension apps offering a "download the pinned version" command:

```python
from crud_views.lib.vendor import VendorSpec, vendor, check_vendored

spec = VendorSpec(key="myextension", version="1.2.3",
                  base_url="https://cdn.jsdelivr.net/npm/some-pkg@{version}/dist/",
                  files=("plugin.js", "plugin.css"), target=vendor_dir / "myextension" / "1.2.3")
vendor(spec)          # downloads files + writes a version stamp
check_vendored(spec)  # check messages: crud_views.W330 missing, crud_views.W331 version mismatch
```

`check_vendored()` is not run automatically; the extension wires it into its own system checks. The target must be a
project directory on `STATICFILES_DIRS`, never inside an installed package.

## Experimental navigation assets (opt-in)

The **experimental** `crud_views_experimental` app's `crud_views_experimental/navigation/navigation.css` and
`crud_views_experimental/navigation/tree.js` are **not** emitted by `{% cv_css %}`/`{% cv_js %}`. Include them
explicitly on pages that render experimental navigation (CSS in the head, `tree.js` after `{% cv_js %}`). Before 1.0
they lived under `crud_views/experimental/navigation/`; that path is gone with no alias. See
[templates-and-navigation.md](templates-and-navigation.md#experimental-navigation-opt-in).

