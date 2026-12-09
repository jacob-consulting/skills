# Manage diagnostics, cv_access and cv_manage_view

Every ViewSet (model, Guardian and Resource) automatically registers a read-only, developer-only **manage page**
(`<prefix>/manage/`, `cv_key = "manage"`) that shows its permissions, views, presentation, hierarchy, routes,
ancestor policy and scoped system checks. This file covers who can open it (1.0 breaking change), its structured
cards, customization through `manage_view_class`, the opt-in Access check card, and the three management commands
`cv_manage_group`, `cv_access` (authorization traces) and `cv_manage_view` (configuration reports).

## Table of Contents
1. [Access rules and settings](#access-rules-and-settings)
2. [Setting up the manage group (cv_manage_group)](#setting-up-the-manage-group-cv_manage_group)
3. [What the page shows](#what-the-page-shows)
4. [Customizing the manage view class](#customizing-the-manage-view-class)
5. [Resource manage pages](#resource-manage-pages)
6. [Access check card](#access-check-card)
7. [cv_access: authorization traces](#cv_access-authorization-traces)
8. [cv_manage_view: configuration reports](#cv_manage_view-configuration-reports)
9. [Theming and template contracts](#theming-and-template-contracts)
10. [Migrating from 0.30](#migrating-from-030)

---

## Access rules and settings

(since 1.0.0rc1, #361) Every manage request — the action button and the direct URL — requires an **active,
authenticated member of `CRUD_VIEWS_MANAGE_GROUP`**. Staff and superusers must join the group too; `DEBUG=True`
alone grants nothing.

| `CRUD_VIEWS_MANAGE_VIEWS_ENABLED` | Who gets in |
|---|---|
| `"yes"` (default since 1.0.0rc1; was `"debug_only"`) | Active, authenticated group members, with any `DEBUG` |
| `"debug_only"` | Group members **and** `DEBUG=True` |
| `"no"` | Nobody (members and superusers included). URLs stay registered and return the denial; automatic manage actions are omitted |

Any other value fails `crud_views.E101`.

| Setting | Default | Meaning |
|---|---|---|
| `CRUD_VIEWS_MANAGE_VIEWS_ENABLED` | `"yes"` | Mode above |
| `CRUD_VIEWS_MANAGE_GROUP` | `"CRUD_VIEWS_MANAGE"` | Required group name |
| `CRUD_VIEWS_MANAGE_SHOW_USERS` | `False` | Show direct-user rows and active-superuser names in the Permissions matrix |
| `CRUD_VIEWS_MANAGE_ACCESS_TRACE` | `False` | Show the opt-in [Access check](#access-check-card) card (since 1.0.0rc1) |
| `CRUD_VIEWS_MANAGE_VIEW_CLASS` | `None` | Dotted path of the `ManageView` subclass for plain/Resource ViewSets |
| `CRUD_VIEWS_GUARDIAN_MANAGE_VIEW_CLASS` | `None` | Dotted path of the `GuardianManageView` subclass for Guardian ViewSets |
| `CRUD_VIEWS_MANAGE_CONTEXT_ACTIONS` | `["home"]` | Context actions on the manage page |

Rules that matter when writing code:

- Denied manage actions are always **hidden**, even where `cv_inaccessible_actions = "disable"` applies to
  ordinary actions (`ManageView.cv_get_inaccessible_actions()` returns `"hide"`).
- Membership grants diagnostics only, not application reads/writes. A nested manage page is a **Read** endpoint
  and must also pass its ancestor policy (needs `view` on protected ancestors); the group is no ancestor bypass.
- Custom `ManageView`/`GuardianManageView` subclasses inherit the policy. If you override `has_permission()` or
  other access methods, you own the policy (and should override `cv_get_requirement()` to describe it).
- There is no impersonation: the page shows the signed-in actor's results. Use the [Access check](#access-check-card)
  or [cv_access](#cv_access-authorization-traces) to evaluate another user.

---

## Setting up the manage group (cv_manage_group)

```bash
python manage.py migrate
python manage.py cv_manage_group     # prints "Created: <name>" or "Already present: <name>"
```

Repeat-safe; respects a custom `CRUD_VIEWS_MANAGE_GROUP`; works with `DEBUG=False` and in every mode (creating the
group does not enable anything). It creates **no users, memberships or permissions**: add developer accounts to
the group via Django admin or your own setup code, and grant their application read permissions separately.

```python
CRUD_VIEWS_MANAGE_GROUP = "Project developers"   # set before running the command
```

---

## What the page shows

Structured cards (since 1.0.0rc1, #366). Each card's **?** link opens its docs section (base URL from
`ManageView.manage_docs_base_url`).

| Card | Contents |
|---|---|
| System checks | `viewset.checks()` plus ancestor, conditional and icon checks (Guardian adds its composition check) for this ViewSet; `SILENCED_SYSTEM_CHECKS` respected. Not a replacement for `manage.py check` |
| Permissions | One column per `viewset.permissions` key. **Access for: user (you)** row = effective result (`has_perm`, groups, superuser); **Groups**/**Users** rows = direct holders only. Badges: **model** (model-level), **n objects** (Guardian object grants). Users only with `MANAGE_SHOW_USERS`; 20 rows then "+ n more". Active-superuser count always shown |
| Access check | Only with `CRUD_VIEWS_MANAGE_ACCESS_TRACE = True` |
| Views | One closed disclosure per view (`#cv-view-<key>`): key, route, dotted class, requirement badges (permission / group / "no permission required" / "custom", parent requirement, Guardian **strict** / **global fallback** / **not applicable**). Expanded: Navigation, Templates, Icons, Guardian, Other (`cv_*` attributes without the prefix) |
| Presentation | Context-button targets, `extends`, `inaccessible_actions`, inline action lists, label modes, `manage_view_class` |
| ViewSet | name, model/Resource class, prefix, app, `pk`/`pk_name`, verbose names, ordering, header icon, each with source |
| Hierarchy | Parent chain (links built from the current URL's coordinates only) and children (descriptive, no links) |
| URL names | Registered names and routes relative to where the ViewSet is `include()`d |
| Ancestor policy (`#cv-ancestor-policy`) | "As ancestor of nested requests" and "Requests to this ViewSet" — configuration only, not an access result |
| Guardian | `get_objects_for_user (strict)` helper policy `{"policy": "strict", "accept_global_perms": False, "use_groups": True}` |

A value is **set** when a project class declares it (classes in `crud_views*` packages are defaults, as for W280);
otherwise it is a default with a source label (ViewSet, setting, model Meta, Resource metadata). One **Show
defaults** switch (JS) toggles default rows in Views and Presentation; without JS all rows are visible. Assets are
external `manage.js`/`manage.css` (CSP-safe, no inline script/style).

Guardian manage page specifics (strict counts, per-view fallback policy, nested create parent requirement): see
[guardian.md](guardian.md).

### Requirement descriptions: `cv_get_requirement()`

(since 1.0.0rc1) Public `CrudView` classmethod used by the Views card and the trace plan:

```python
{"kind": "permission", "value": "change", "ancestor_applies": True}
```

`kind` is `permission` (value = permission key), `group` (value = group name), `none` or `custom` (value `None`).
If a project view overrides `has_permission()`, override `cv_get_requirement()` alongside it, or the view is
reported as **custom**. It describes configuration only; it never grants access.

---

## Customizing the manage view class

```python
# myapp/manage.py
from crud_views.lib.views import ManageView           # public export since 1.0.0rc1


class ProjectManageView(ManageView):
    manage_docs_base_url = "https://docs.example.com/reference/manage/"

    def get_manage_facts(self, viewset, user):
        rows = super().get_manage_facts(viewset, user)
        rows.append(self._manage_field(viewset, "project_note", "Supported by the project team"))
        return rows
```

```python
cv_author = ViewSet(model=Author, name="author", manage_view_class="myapp.manage.ProjectManageView")
```

- Select it with `manage_view_class=` **at ViewSet construction** (or globally with `CRUD_VIEWS_MANAGE_VIEW_CLASS`);
  the per-ViewSet field wins. Never register a second view with `cv_key = "manage"` (duplicate-key error).
- For Guardian ViewSets subclass `crud_views_guardian.lib.views.GuardianManageView` (keeps its policy/count builders).
- Card data comes from request-free builders taking `(viewset, user)`: `get_manage_actor_row`,
  `get_manage_permissions`, `get_manage_views`, `get_manage_checks`, `get_manage_facts`,
  `get_manage_hierarchy(..., *, route_kwargs=None)`, `get_manage_routes`, `get_manage_ancestor_policy`,
  `get_manage_presentation`, `get_manage_guardian`, `get_manage_access_trace(..., *, mode, object_pk=None,
  path=None, route_kwargs=None)`. Override these and call `super()` so `cv_manage_view` keeps complete export
  metadata (a replacement without it makes that export section `output_validation_failed`).
- Legacy `get_view_data()` / `get_permission_holders()` overrides now feed only the legacy `data`/`views`/
  `permission_holders` context keys, not the stock cards.
- Auth-reading builders need the ViewSet's registered manage class, else
  `ImproperlyConfigured("Manage diagnostics require a registered manage view")`.

---

## Resource manage pages

(since 1.0.0rc1, #372) Resource ViewSets register the same `ManageView` automatically (also in `"no"` mode, where it
denies). Nested Resource pages enforce their model ancestors (including Guardian ancestors). Opening the page never
calls `cv_get_item()`/`cv_get_items()`. The ViewSet card adds `app_label`, `pk_field`, `pk_type` (source "Resource
metadata"); Presentation → Other adds `resource_permissions`. Permission columns come only from
`resource_permissions`; the **resource** badge (`manage:badge-resource`, default `badge bg-info text-dark`) means a
mapped global Django permission, never a per-item grant. Details in [resources.md](resources.md#manage-diagnostics).

---

## Access check card

(since 1.0.0rc1, #370) `CRUD_VIEWS_MANAGE_ACCESS_TRACE = True` adds a card under Permissions. Default `False`: no
card, and `cv_access_*` GET parameters are ignored. Any viewer admitted to the hosting page can then trace **any
user on any project path** — this deliberately discloses object existence (not found vs denied) and other users'
access, plus project exception messages. Keep it off unless the developer group is trusted.

GET parameters: `cv_access_mode` (`viewset` | `path`), `cv_access_user` (username first, then PK; inactive users
accepted; no anonymous option in the web form), `cv_access_pk`, `cv_access_path`.

- **For this ViewSet:** user + optional object PK. Replaces only the Permissions actor row with
  "Access for: user (checked below)" and traces every registered view. Object views without a PK say
  "needs an object pk"; views needing extra URL args say "use the path field". Parent coordinates come from the
  hosting URL.
- **For any URL:** user + path or full URL (only the path is used; no request is sent). One full trace.

The viewer's request, session and holder rows are never changed.

---

## cv_access: authorization traces

(since 1.0.0rc1, #370/#375) Runs the real authorization gates for a URL through real dispatch with a synthetic GET
and a stub handler.

```bash
python manage.py cv_access /customer/5/order/12/update/ sam
python manage.py cv_access /customer/5/order/12/update/ 42 --as-json --no-color
python manage.py cv_access 'https://example.com/customer/5/order/12/update/?page=2#item' sam
python manage.py cv_access /author/list/ --anonymous
python manage.py cv_access --schema
```

Arguments: `path` (path or full URL; host/query/fragment ignored, path decoded once), `user` (username first, then
PK) **or** `--anonymous` (never both), `--as-json`, `--schema` (takes no path/user/`--anonymous`; usage error exit 2
otherwise). The management environment is the only admission gate — no group/mode check.

| Outcome | Exit | Meaning |
|---|---|---|
| `allowed` | 0 | May open the page; handler-phase checks not evaluated |
| `denied` | 1 | Observed authorization refusal (403) |
| `not_found` | 1 | Lookup raised/returned 404 |
| `login_redirect` | 1 | Recognized login response |
| `error` | 2 | Exception or unsupported response (`UnsupportedTraceResponse`) |
| `no_such_route` | 2 | Path does not resolve to a CrudView |

Traces go to stdout (also denied ones). Unknown user, wrong invocation, or output-validation failure → stderr
diagnostic, no trace, exit 2 (`CommandError: Output validation failed (ValidationError): ...`, translated — don't
match the text). Text-mode no-route prints one stderr line; JSON no-route is a full stdout document. Don't use
`--force-color` when piping JSON to a parser (`--schema` is always plain).

### Version-1 trace document

Python API: `from crud_views.lib.access_trace import trace_access, resolve_trace_user`;
`trace_access(path, user)` (`user=None` = anonymous) returns `AccessTrace`; `.to_dict()` gives the JSON-compatible
document. `resolve_trace_user(identifier)` returns a fresh user or `None`. The Pydantic models behind the schema
are internal; `AccessTrace`/`AccessStep`/`to_dict()` and the JSON are the contract. Check `version` first.

| Field | Meaning |
|---|---|
| `version` | `1` |
| `path`, `route`, `view` | Normalized path, route name, dotted view class (nullable) |
| `user` | `pk`, `username`, `active`, `anonymous` — or `{}` before actor resolution |
| `outcome`, `decided_by` | Outcome code; 1-based deciding step |
| `plan` | Declaration-only requirement rows (result only `unavailable`) |
| `steps` | Ordered steps, all fields present: `n`, `kind`, `viewset`, `object` (`model`, `pk` — never a title), `key`, `permission`, `group`, `provider` (`core`/`guardian`/`model`/`none`), `source`, `result`, `how`, `message`, `exception` (`class`, `message`), `counts` (`visible`, `total`) |
| `untraced` | Human-readable limitations |

Step kinds: `route`, `validation`, `actor_admission`, `ancestor_lookup`, `ancestor_gate`, `own_permission`,
`object_lookup`, `object_grant`, `list_filter`, `action_state`, `manage_gate`, `custom_gate`, `login_middleware`,
`limitation`. Results: `passed`, `denied`, `not_found`, `error`, `not_reached`, `not_evaluated` (`skipped`,
`login_redirect`, `unavailable` are reserved on steps). Outcomes, kinds, results and providers are closed enums;
new optional fields are additive. The schema has `additionalProperties: false` and varies with the Pydantic
version: regenerate saved copies after upgrading and validate against it rather than comparing bytes. Project
hooks returning non-strings (e.g. from `cv_get_requirement()`) now trigger the validation failure.

### Trace limits

- Allowed means **may open the page**. `not_evaluated` steps mark submit-time checks: workflow transition
  permission, nested-list and delete-preview DB checks, nested write DB configuration.
- Custom gates are opaque: `custom_gate` with `how=observed_boundary` names the outer callable, not the inner culprit.
- The default-database transaction is always rolled back (savepoint inside an existing transaction); other
  databases, external services and process caches are **not**. Resource loaders really run (external reads).
- Synthetic origin `http://localhost`, empty query, no body/headers; only `LoginRequiredMiddleware` runs, other
  middleware and URL decorators are not traced. POST-only/action endpoints get an authorization-only GET stub.
- Guardian list counts are pre-context (`total` = pre-Guardian queryset, `visible` = final `get_queryset`), before
  parent scoping/pagination; Resource lists report `visible` with `total=null`.

---

## cv_manage_view: configuration reports

(since 1.0.0rc1, #371) Inspects registered ViewSet configuration through the configured manage class, without a
page or request.

```bash
python manage.py cv_manage_view --list                 # catalogue of registered ViewSets
python manage.py cv_manage_view --list --as-json
python manage.py cv_manage_view author                 # whole ViewSet
python manage.py cv_manage_view author list --as-json  # filter views/routes to one view key
python manage.py cv_manage_view author --user alice --as-json
python manage.py cv_manage_view --schema               # JSON Schema of the version-1 contract
```

- Selectors are registered ViewSet **names** and view **keys** only (not models, dotted paths, URLs or Resource
  ids). No selector → `invalid_arguments`, exit 2. `--list` and `--schema` are mutually exclusive and reject
  positional selectors and `--user`. `--as-json` is redundant with `--schema`. No bulk mode.
- Catalogue entries: `name`, `kind` (`model`, `guardian`, `resource`), `backing_class`, nullable `parent`, `views`.
- Inspection has `identity` plus sections `facts`, `presentation`, `views`, `routes`, `hierarchy`,
  `ancestor_policy`, `permissions`, `checks`, `guardian` (`not_applicable` for non-Guardian). A view key filters
  only `views` and `routes`. Defaults and full (untruncated) values are always included.
- Without `--user`, `actor.state = "not_selected"` (no anonymous actor is faked). `--user` resolves username then
  PK, accepts inactive users; unknown → `unknown_user`. Effective grants are not URL access — use `cv_access`.
- `CRUD_VIEWS_MANAGE_SHOW_USERS=False` → `holder_visibility="hidden"`, `users=null`, `superusers.names=null`.
- Resource inspection is static (no loaders, no service connections). Live auth/Guardian queries do run; the
  command adds no transaction, snapshot or sandbox, and custom checks/overrides run unsandboxed.

Envelope (version 1): `version`, `kind` (`catalogue`/`inspection`), `status` (`complete`/`partial`/`failed`),
`selection`, `data`, `errors` (`code`, `section`, `message`, `exception_class`, `location`). Sections have
`status` (`ok`/`error`/`not_applicable`), `data`, `errors`. Error codes: `invalid_arguments`, `unknown_viewset`,
`unknown_view`, `unknown_user`, `collection_failed`, `output_validation_failed`. Value records have kinds `native`,
`class_path`, `not_declared`, `unsupported`; source codes `default`, `set`, `inherited`, `viewset`,
`global_setting`, `model_meta`, `resource_meta`, `fixed`, `not_declared`, `effective`. The machine schema is also
shipped as `docs/reference/cv_manage_view.schema.json` in the package repo; `--schema` is authoritative.

| Exit | Meaning |
|---|---|
| 0 | Complete report, no unsilenced error/critical checks; schema printed |
| 1 | Complete report with unsilenced error/critical checks (level >= 40) |
| 2 | Invalid input, runtime failure, or `partial`/`failed` report (takes precedence over 1) |

Useful in CI: `python manage.py cv_manage_view author --as-json` fails with exit 1 when the ViewSet has check errors.

---

## Theming and template contracts

Core `crud_views/view_manage.html`; Guardian `crud_views/view_guardian_manage.html` extends it. Block names (each
replaces a whole card): `manage_checks`, `permission_holders`, `manage_access_trace`, `manage_views`,
`manage_presentation`, `manage_checks_clean`, `manage_viewset`, `manage_hierarchy`, `manage_urls`,
`ancestor_policy`, `guardian_config`. Prepared context keys: `manage_permissions`, `manage_access_trace`,
`manage_views`, `manage_checks`, `manage_facts`, `manage_hierarchy`, `manage_routes`, `manage_ancestor_policy`,
`manage_presentation`, `manage_guardian`, `manage_docs_base_url`; legacy lazy keys `cv`, `data`, `views`,
`permission_holders`, `show_users`, `ancestor_policy`, `guardian_config` remain. Shared trace partial:
`crud_views/includes/access_trace.html`. Twenty `manage:*` class keys (e.g. `manage:badge-model`,
`manage:badge-resource`, `manage:help`, `manage:row-default`, `manage:trace-allowed`), overridable per key via
`register_button_classes()` in a theme or `CRUD_VIEWS_BUTTON_CLASSES` (`""`/`None` clears). Never mark prepared
strings safe; keep the `CRUD_VIEWS_MANAGE_SHOW_USERS` visibility policy in custom templates.

---

## Migrating from 0.30

**Developer-only manage diagnostics (#361).** Before, the enable setting could admit users without membership and
membership could override `"no"`. Now:

- Default mode changed `"debug_only"` → `"yes"`; every mode requires active, authenticated membership of
  `CRUD_VIEWS_MANAGE_GROUP`; `"no"` is a hard off for everyone; `DEBUG` alone grants nothing.
- Staff/superusers lose access until added to the group. After upgrading run `migrate` then `cv_manage_group`,
  and add developer accounts to the group.
- Select `"no"` to disable diagnostics, `"debug_only"` to restrict members to debug mode.
- Review custom subclasses that override permission/access methods.

**Structured manage cards (#366).** Visible output and DOM change (breaking for CSS/selectors/copied templates),
though block names and legacy context shapes stay. A block override keeps rendering its own old output (no actor
row/superuser summary until migrated). Overriding `get_view_data()`/`get_permission_holders()` only affects the
legacy keys; move customizations to the `get_manage_*(viewset, user)` builders. Both `manage_checks` and
`manage_checks_clean` must be kept when relocating checks. `crud_views/snippets/guardian/config_table.html` is no
longer included by stock cards (still usable via an explicit include with `guardian_config`).
`guardian_config["cv_guardian_accept_global_perms"]` is gone (see [guardian.md](guardian.md)).

**Resource manage registration (#372):** see [resources.md](resources.md#migrating-from-030).
