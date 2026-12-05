# Fork Divergence Manifest & Merge Playbook

This fork tracks [lldap/lldap](https://github.com/lldap/lldap) on branch `main` and deploys from `mitch-lldap`. This document is the authoritative list of intentional divergences and the procedure for absorbing upstream updates. **Update it whenever a merge adds or retires a divergence.**

- **Last merged upstream base:** `99c510a` (2026-10-23, fork release `v1.1.0`)
- **Current fork release:** `v1.1.1` (2026-11-26, still on base `99c510a`)
- **Pending upstream:** `3ba3bd4` — upstream `v0.6.4`, a security release with 35 commits (2026-12-04)

## Branch model

| Ref | Purpose | Rule |
| --- | --- | --- |
| `upstream/main` | Upstream `lldap/lldap` | Fetch only |
| `main` | Upstream-ready work, no fork branding | Do not merge wholesale into `mitch-lldap` |
| `mitch-lldap` | Default deployment branch | Merge `upstream/main` directly; never rebase or force-push |
| release tags | `vX.Y.Z` fork releases | Tag the merge commit on `mitch-lldap` |

Do not use GitHub's **Sync fork** button on `mitch-lldap`; it can discard divergent fork commits. Do not use `git merge -X ours` or `-X theirs` for a whole sync.

## Per-clone setup

```sh
git remote add upstream https://github.com/lldap/lldap.git
git fetch upstream --prune --tags
git config rerere.enabled true
git config rerere.autoupdate true
gh repo set-default mitchelljfranklin/mitch-lldap
```

`rerere` replays previous conflict resolutions. `gh repo set-default` matters because two remotes would otherwise send issues and PRs to upstream.

## Fork-only files

Upstream never has these files:

- `.github/README.md`
- `.github/workflows/Dockerfile.ci.multiarch`
- `.github/workflows/docker-build-fork.yml`
- `.github/workflows/fork-invariants.yml`
- `AGENTS.md`
- `FORK.md`
- `docs/upstream-issue-triage.md`
- `scripts/sync-upstream.sh`
- `scripts/verify-fork.sh`
- `app/src/components/admin_settings.rs`
- `docs/fork-upstream-sync.md` (pointer to this file)

`README.md` (root) intentionally stays upstream-clean. `CHANGELOG.md` exists upstream, but this fork replaces its content.

## Fork-owned shared files

Take upstream's structure and dependency changes, then preserve the fork content listed here.

| File(s) | Fork-owned content |
| --- | --- |
| `Cargo.toml` | Workspace author, homepage, documentation, and repository point to this fork |
| `app/Cargo.toml` | Fork release version; keep `js-sys` and the web-sys features used by the auth recovery path |
| `server/Cargo.toml` | Keep `actix-multipart` for branding/logo upload; take upstream version and dependency updates |
| `CHANGELOG.md` | Fork-only changelog body; add upstream release summaries |
| `app/index.html`, `app/index_local.html` | Bootstrap 5.3 UI, branding hooks, relative asset URLs; take upstream structural fixes |
| `app/static/style.css`, `app/static/libraries.txt`, `app/static/fonts/fonts.txt` | Fork UI and Bootstrap 5.3 assets |
| `app/src/components/{app,banner,login,reset_password_step1,reset_password_step2,user_table,group_table,router,mod}.rs` | Branding, dark mode, bottom create buttons, UI refresh |
| `app/src/infra/api.rs` | Settings API calls and proxy/401 recovery; take upstream API changes |
| `crates/frontend-options/src/lib.rs` | Fork `BrandingOptions` / `ThemeMode`; take upstream fields |
| `crates/sql-backend-handler/{Cargo.toml,src/sql_migrations.rs,src/sql_tables.rs}` | Branding table and migration; take upstream migrations and primary-key fixes |
| `server/src/{tcp_server.rs,sql_tcp_backend_handler.rs,tcp_backend_handler.rs}` | Branding endpoints, logo storage, settings; take upstream changes |
| `server/tests/{graphql,integrations,ldap}.rs` | `#![cfg(unix)]` Windows fix; take upstream tests and re-add the attribute |
| `.github/workflows/rust.yml` | `mitch-lldap` trigger and fork coverage behaviour; take upstream action bumps |
| `.gitattributes` | `*.sh text eol=lf`; take upstream attributes |
| `CONTRIBUTING.md`, `docs/faq.md`, `docs/install.md`, `example_configs/nextcloud_oidc_authelia.md`, `.github/ISSUE_TEMPLATE/integration-request.md` | Fork URLs and removed upstream-only links; take upstream content and re-apply identity edits |
| `Cargo.lock` | Never hand-merge: take upstream's lockfile, then regenerate with `cargo check`/`cargo update` |

Everything not listed above is upstream-owned. Take upstream's side unless a build failure proves otherwise.

## Hardening divergences

| # | File | Divergence | Re-verify |
| --- | --- | --- | --- |
| H1 | `crates/ldap/src/handler.rs` | Failed LDAP bind clears the previous authorization (#1548) | **Retire after next sync:** upstream `b96e3e1` now fixes this |
| H2 | `crates/ldap/src/core/utils.rs` | Lowercase DN parsing to avoid mixed-case panics (#1542) | **Retire after next sync:** upstream `37da27d` + `3cb9694` fix modify/add/delete and preserve group-name casing |
| H3 | `crates/ldap/src/handler.rs` | Unsupported critical controls return `unavailableCriticalExtension`; unknown extended operations return `protocolError`; Abandon has no response (#1552, #1553, #1551) | `scripts/verify-fork.sh` + live LDAP regression |
| H4 | `crates/ldap/src/search.rs` | Base-object searches on `ou=people` / `ou=groups` evaluate the request filter (#1554) | `scripts/verify-fork.sh` + live LDAP regression |
| H5 | `server/src/ldap_server.rs` | Paged-results response control is only emitted when the request carried it (#1513) | Live LDAP regression |
| H6 | `server/src/tcp_server.rs` | `Cache-Control: no-cache` on `index.html`, `main.js`, and both WASM responses (#1479) | `curl -I` the four routes |
| H7 | `app/src/infra/api.rs` | Clear session cookies and reload on opaque proxy redirects or unexpected 401s for authenticated endpoints (#1549) | `cargo test -p lldap_app --lib` + manual forward-auth check |
| H8 | `server/tests/*.rs` | `#![cfg(unix)]` so Windows compiles integration test targets to zero tests | `scripts/verify-fork.sh` |
| H9 | `.gitattributes` | `*.sh text eol=lf` so Windows checkouts can execute the sync scripts | `git ls-files --eol scripts/*.sh` |

## Fork feature divergences

| # | Files | Feature | Re-verify |
| --- | --- | --- | --- |
| F1 | `crates/frontend-options`, `app/src/components/admin_settings.rs`, `app/src/components/banner.rs`, `app/src/components/app.rs`, `app/static/style.css`, `server/src/tcp_server.rs`, `server/src/tcp_backend_handler.rs`, `server/src/sql_tcp_backend_handler.rs`, `crates/sql-backend-handler` | Operator branding: app name, logo upload/URL, accent colour, default theme, persisted in `branding_settings` | `scripts/verify-fork.sh` + admin settings page |
| F2 | `app/index.html`, `app/index_local.html`, `app/static/libraries.txt`, `app/static/style.css`, app components | Bootstrap 5.3.3 UI refresh, dark mode, design tokens | `./app/build.sh` + manual UI check |
| F3 | `app/src/components/app.rs` | Bottom create-user and create-group buttons for long lists | `scripts/verify-fork.sh` + manual UI check |
| F4 | `.github/workflows/Dockerfile.ci.multiarch`, `.github/workflows/docker-build-fork.yml` | Multi-arch `amd64`/`arm64` release images and release-only publishing | Docker release workflow + `docker manifest inspect` |
| F5 | `scripts/sync-upstream.sh`, `scripts/verify-fork.sh`, `.github/workflows/fork-invariants.yml`, `docs/upstream-issue-triage.md`, `FORK.md` | Fork sync process and invariant CI | `scripts/verify-fork.sh` |
| F6 | `Cargo.toml`, `app/Cargo.toml`, `.github/README.md`, issue templates, docs/example URLs, `CHANGELOG.md` | Fork identity, release version, and documentation | `scripts/verify-fork.sh` |

## Pending upstream: v0.6.4 security release

`upstream/main` is at `3ba3bd4` (`v0.6.4`, 2026-12-04), 35 commits ahead of the last merged base `99c510a`. This is a security release and should be prioritised.

A dry-run merge on 2026-12-05 produced conflicts in:

- `CHANGELOG.md`
- `Cargo.lock`
- `app/Cargo.toml`
- `crates/ldap/src/handler.rs`
- `docs/faq.md`

These auto-merged but must be inspected semantically:

- `crates/ldap/src/core/utils.rs` — upstream now normalises DNs while preserving group-name casing; remove H2's duplicate lowercasing if upstream covers every call site
- `crates/ldap/src/search.rs` — upstream hidden-attribute filtering; keep H4's OU filter
- `server/src/tcp_server.rs` — upstream configurable connection threads; keep F1 branding routes and H6 no-cache headers
- `crates/sql-backend-handler/src/sql_tables.rs` — upstream primary-key changes; keep F1 branding table
- `app/src/components/app.rs` — upstream UI changes; keep F3 bottom buttons
- `server/src/auth_service.rs`, `crates/sql-backend-handler/src/sql_opaque_handler.rs`, `crates/auth/src/access_control.rs` — large upstream session/OPAQUE security rewrite; take upstream

### Retirement queue

Upstream v0.6.4 resolves several items that were in our backlog or fork patches. On the next sync:

| Retire | Upstream commit(s) | Action |
| --- | --- | --- |
| #1548 failed bind state | `b96e3e1` | Drop H1 hunk and its test; keep upstream test |
| #1542 mixed-case DNs | `37da27d`, `3cb9694` | Drop H2 parser lowercasing; keep upstream case-preserving fix |
| #1534 hidden attributes | `b3fab85`, `ede76bf` | Remove from fork backlog; take upstream |
| #1516 current group permissions | `f498827` | Remove from fork backlog; take upstream |
| #1541 refresh-token revocation | `1fc4604`, `6582890` | Remove from fork backlog; take upstream |
| #1517 OPAQUE registration replay | `6c64577`, `c31aa91`, `87b5197`, `a4a64fd`, `b8888b5` | Remove from fork backlog; take upstream |
| Attribute-type conflicts (#1426/#1202) | `0af1350` + v0.6.4 breaking change | Take upstream; update docs |
| OPAQUE thread blocking (#1337) | `a78846b` | Take upstream configurable worker threads |
| Relative asset URLs | v0.6.4 | Keep upstream; retain only the fork Bootstrap 5.3 block |

Upstream also adds GraphQL GET mutation rejection and tighter attribute write permissions. These are upstream security fixes, not fork divergences.

## Merge playbook

1. **Pre-flight**

   ```sh
   git fetch upstream --prune --tags
   git log --oneline $(git merge-base mitch-lldap upstream/main)..upstream/main
   git diff --stat $(git merge-base mitch-lldap upstream/main)..upstream/main
   ```

   Review this file's pending-upstream and retirement sections first.

2. **Create the sync branch**

   ```sh
   sh scripts/sync-upstream.sh
   ```

   The script requires a clean tree, creates a `backup/pre-sync-*` branch, creates a `chore/sync-upstream-*` branch, merges `upstream/main`, and runs `scripts/verify-fork.sh`. It never pushes.

3. **Resolve conflicts**

   - **Retirement queue:** take upstream's side, then remove the duplicate fork hunk and its test.
   - **Fork-only files:** keep the fork version.
   - **Fork-owned shared files:** take upstream, then re-apply the fork content from the tables above.
   - **`app/Cargo.toml`:** keep the fork release version; take upstream dependency and web-sys feature changes.
   - **`CHANGELOG.md`:** keep the fork changelog; add a short summary of the upstream release.
   - **`Cargo.lock`:** take upstream's lockfile, then regenerate with `cargo check`; do not hand-edit conflict markers.
   - **`docs/faq.md`:** take upstream's content and re-apply fork URLs.

   Never use `-X ours` or `-X theirs` for the whole merge.

4. **Semantic sweep**

   ```sh
   sh scripts/verify-fork.sh
   ```

   A failure means a divergence was dropped or an upstream refactor moved a seam. Re-apply it and update this manifest if the divergence changed.

5. **Quality gates**

   ```sh
   cargo fmt --all --check
   cargo clippy --tests --all -- -D warnings
   cargo build --workspace
   cargo test --workspace --lib
   ./app/build.sh
   ./export_schema.sh
   ```

   On Unix, also run `cargo test --workspace`. For a release, build the image and check the admin UI, LDAP bind, and a search against a disposable database.

6. **Review and merge**

   Push the sync branch and open a PR into `mitch-lldap`. Wait for Rust CI, fork invariants, and the GraphQL schema check.

7. **Post-merge**

   - Update the History table with the new upstream base, date, and notes.
   - Update `docs/upstream-issue-triage.md`: remove retired items and record newly discovered work.
   - Update `CHANGELOG.md` and the fork version in `app/Cargo.toml`; regenerate `Cargo.lock`.
   - Tag the release on `mitch-lldap`; publish the GitHub release to trigger the multi-arch image workflow.

8. **Rollback**

   Before pushing:

   ```sh
   git merge --abort
   git reset --hard backup/pre-sync-<timestamp>
   ```

   After pushing, revert the merge commit on `mitch-lldap` rather than rewriting the protected branch.

## Upstream-first policy

The default remains **upstream first** for large or architectural work: TOTP, password policy, Samba, sync/SCIM, plugins, and similar changes should not become permanent fork-only patches without a deliberate decision.

Upstream development is currently slow. If an upstream-first item remains unaddressed for long enough, we may adopt it fork-first, but every move must be recorded here and in `docs/upstream-issue-triage.md`. As of 2026-12-05, no policy change has been made.

## History

| Upstream base | Merged on | Fork release | Notes |
| --- | --- | --- | --- |
| `3ba3bd4` | pending | — | Upstream v0.6.4 security release; 35 commits |
| `99c510a` | 2026-10-23 | `v1.1.0` | Last merged base; `v1.1.1` stayed on this base |
| `15a2422` | 2026-07-21 | `v1.0.0` | Initial fork base |

## Accepted practices

- Root `README.md` stays upstream-clean; fork-facing documentation lives in `.github/README.md`, `FORK.md`, `AGENTS.md`, and `docs/`.
- Fork releases use the `mitch-lldap` branch and the `ghcr.io/mitchelljfranklin/mitch-lldap` container.
- The fork release version lives in `app/Cargo.toml`; the server crate follows upstream's version.
- Windows integration test targets must keep `#![cfg(unix)]`; they are Unix-only and spawn a real server.
- Shell scripts must stay LF-normalised; `.gitattributes` enforces this.
