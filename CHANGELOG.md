# mitch-lldap Changelog

This is a fork of [lldap/lldap](https://github.com/lldap/lldap). Entries below describe
changes unique to this fork. Upstream changes are pulled in periodically and tracked
separately.

---

## [1.2.1] — 2026-12-15

### Changed
- **Schema page layout**: the User schema and Group schema pages now use the same
  panel styling, page headings, and create-attribute buttons as the Users and
  Groups pages.

### Fixed
- **Windows Docker builds**: static asset list files are read with carriage returns
  stripped, so local container builds from CRLF checkouts fetch Bootstrap and font
  assets correctly.

---

## [1.2.0] — 2026-12-05

Upstream base: `3ba3bd4` (lldap `v0.6.4`). This is a security release; upgrading
is recommended.

### Security
- JWT and LDAP permissions now reflect current group membership. Password
  changes and resets invalidate the affected user's sessions and pending reset
  links.
- LDAP search and compare no longer expose hidden custom attributes, hidden
  built-in attribute values, or hidden subschema definitions to regular users.
- GraphQL user updates treat hidden attributes as unknown to regular users and
  prevent removal of non-editable attributes.
- Failed LDAP binds clear any previous authorization on the connection, and
  connections close on their next operation after the user's password changes.
- LDAP Modify requests with mixed-case DNs no longer panic.
- GraphQL mutations are rejected over HTTP GET.
- OPAQUE registration-finish requests now require current authorization, expire
  after the registration start, are bound to the initiating identity, and are
  consumed on first use.
- Refresh and password-reset tokens use the operating system's random number
  generator.
- Container builds no longer trust compromised certificate authorities.

### Added
- Configurable HTTP, LDAP, and LDAPS connection handler threads via
  `advanced.connection_handler_threads`.
- Upstream examples for Elasticsearch/Kibana, FreeRADIUS, Issuerd, and
  LemonLDAP::NG.

### Changed
- **Breaking:** new user and group attributes with the same name must now have
  the same type. Existing conflicts are unchanged, but new user or group
  creation is blocked while a conflict exists.
- HTTP and LDAP bind to `::` by default, supporting IPv6 and, where permitted,
  IPv4.
- LDAP equality filters on list attributes return `UnwillingToPerform`.
- The fork retires its duplicate failed-bind and mixed-case-DN patches now that
  upstream owns those fixes.

### Fixed
- LDAP user creation saves custom attributes and validates attribute types,
  cardinality, and duplicate fields.
- LDAP add and delete requests handle mixed-case DNs while preserving group-name
  casing.
- Unauthorized LDAP password modification requests no longer panic.
- User IDs containing spaces work in web interface routes.
- Prebuilt web assets use relative URLs, including under a subpath.
- Database provisioning creates primary keys for memberships and metadata.
- The fork keeps its stricter OU base-search filtering, LDAP control handling,
  paged-results behaviour, no-cache UI headers, and proxy/401 recovery.

---

## [1.1.1] — 2026-11-26

### Fixed
- **Stale web assets**: `index.html`, the JS loader, and the WASM bundle are served
  with `Cache-Control: no-cache`, so an upgrade no longer leaves an old UI in the
  browser until a hard refresh.
- **LDAP bind state**: a failed bind now clears the previous authorization on the
  connection instead of leaving an administrator bound.
- **Mixed-case DNs**: distinguished names are normalized before parsing, so a
  Modify request with `uid=Bob,...` returns an LDAP response instead of panicking.
- **OU base searches**: filters are now evaluated for `ou=people` and `ou=groups`;
  a filter that does not match returns an empty success instead of a false entry.
- **Critical LDAP controls**: unsupported critical controls return
  `unavailableCriticalExtension` rather than being silently ignored.
- **Paged results**: the paged-results response control is only sent when the client
  requested it.
- **Abandon requests**: no response is sent, per RFC 4511.
- **Unknown extended operations**: return `protocolError` instead of
  `unwillingToPerform`.
- **Web UI auth recovery**: the frontend clears stale session cookies and reloads
  when a proxy redirects an API call or an authenticated request gets a 401.

### Changed
- **Upstream issue triage**: added `docs/upstream-issue-triage.md` with the current
  fork backlog, priorities, and upstream-first items.

---

## [1.1.0] — 2026-10-23

### Added
- **Bottom create buttons**: Create-user and create-group actions now appear below
  their tables, so long lists no longer require scrolling back to the top.
- **Upstream sync process**: `scripts/sync-upstream.sh` creates a backup branch and
  a sync branch, merges `upstream/main`, and runs fork invariant checks.
  `scripts/verify-fork.sh` guards branding, fork identity, multi-arch Docker, and
  the Windows test fixes. The new `fork-invariants` CI workflow runs on `mitch-lldap`.
- **Docker multi-arch builds**: Images are built for `linux/amd64` and `linux/arm64`
  (Raspberry Pi 3B+, 4, 5). Uses Rust cross-compilation via `cross` — no QEMU for
  the heavy compile step.
- **Docker workflow triggers on release only**: Container images are published via
  `ghcr.io/mitchelljfranklin/mitch-lldap` on each release (`v*` tag) or manual
  dispatch. Tags: `latest`, `v{major}`, `v{major}.{minor}`, `v{version}`, SHA, date.

### Changed
- **Upstream sync**: Merged `lldap/lldap` through `99c510a`, including:
  - LDAP user attributes are now persisted when creating users via `ldapadd`.
  - Primary keys are provisioned for the `metadata` and `memberships` tables.
  - The prebuilt tarball index now references the correct static assets.
  - Docker base images move to Debian Trixie with improved build caching.
  - Docker action dependencies and configuration documentation were refreshed.
- **Relative asset URLs**: The Docker UI loads `static/...` assets relative to the
  page base, so LLDAP works behind custom paths.
- **Documentation overhaul**: README fork notice, "What's the difference" section,
  container image reference. Docs updated with fork URLs, Discord/Twitter links
  removed.
- **New README**: Complete rewrite — quick-start compose, features table, badge row,
  config reference, side-by-side screenshot layout, curated upstream docs links.
- **Repository identity**: GitHub URLs point to this fork. `.github/FUNDING.yml`
  removed. Issue templates point here.
- **Footer**: Shows `mitch-lldap v{version}` with GitHub link only.
- **AGENTS.md**: Compact AI agent guide covering branch structure, the upstream sync
  process, build commands, gotchas, quality gates, and code style.

### Fixed
- **CI noise**: Codecov upload skipped on fork (no `CODECOV_TOKEN` secret).
- **Docker binary permissions**: `chmod +x` applied to cross-compiled binaries in the
  CI image.
- **Windows shell scripts**: `.gitattributes` keeps `*.sh` files on LF endings.
- **Release assets**: Prebuilt tarball `index.html` references the correct paths.

### Security
- **Dependency security**: 131 packages updated, including the `lettre` TLS hostname
  verification CVE fix, an `anyhow` unsoundness fix, and removal of the yanked `spin`
  crate.

---

## [1.0.0] — 2026-07-21

### Added
- **Branding & theme system**: Admin settings page for app name, logo upload, accent
  color, default color scheme (Light / Dark / Auto).
- **Bootstrap 5.3.3 upgrade**: Replaced Bootstrap 5.1 and Bootstrap Icons 1.5 with
  5.3.3 and 1.11.3. Removed legacy Font Awesome 4 and `bootstrap-dark-5` dependencies.
- **CSS design tokens**: Light/dark palettes defined side-by-side with custom
  properties (`--lldap-accent`, spacing variables, radius, shadows).
- **Dark mode**: Browser-native `data-bs-theme` with localStorage persistence and a
  pre-paint inline script to avoid flash.
- **UI refresh**: Sticky nav header with app logo and centered links, user dropdown
  with avatar, auth-card layout for login and password reset, table cards with hover
  highlighting, restyled footer.
- **Admin settings page**: Configure app name, logo (upload or URL), default color
  scheme, and accent color through the web UI.
- **Database migration**: `branding_settings` table (v12 schema) for persisting
  branding options.
- **Fork-specific workflows**: Docker image published to
  `ghcr.io/mitchelljfranklin/mitch-lldap`, Rust CI running on `mitch-lldap` branch.
- **Default branch**: `mitch-lldap` with branch protection.

### Security
- Random password reset and refresh tokens switched to `OsRng`.
- Password modify returns `InsufficientAccessRights` instead of panicking.
