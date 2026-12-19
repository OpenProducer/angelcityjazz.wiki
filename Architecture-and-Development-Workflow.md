## Overview

This document describes the development architecture and workflow used for the Angel City Jazz WordPress codebase.

The goals of this workflow are:

- Maintain a clean and predictable deployment pipeline
- Separate **local development artifacts** from production code
- Ensure reliable **Pressable deployments**
- Support safe development of **Newspack themes and custom code**
- Keep the Git repository focused on deployable code only

For environment-specific details (site IDs, SSH access, content sync tooling, and known gotchas), see [Pressable Environments](Pressable-Environments) — that page covers the three Pressable-hosted environments and how content/code move between them in more depth than the summary below.

## Repository Architecture

Primary repository: https://github.com/OpenProducer/angelcityjazz

Local repository path (Mac Mini)

```
/Users/gusaustin/Dev/projects/angelcityjazz
```

Local Studio environment

```
/Users/gusaustin/Dev/local/wordpress/studio/angelcityjazz
```

The Git repository acts as the **source of truth for deployable code**.

The Studio environment runs WordPress locally and **consumes repository code via symlinks (themes, plus one MU plugin)**.

## WordPress Structure

Repository layout

```
angelcityjazz
├── wp-content
│   ├── mu-plugins
│   ├── plugins
│   └── themes
│       ├── newspack-theme
│       ├── newspack-angelcity-2026
│       └── (local dev themes ignored)
├── scripts
│   ├── local
│   │   └── link-studio-code.sh
│   ├── sync-pull-production.sh
│   ├── sync-newspack-theme.sh
│   └── sync-newspack-plugins.sh
├── docs
├── CLAUDE.md
├── .gitignore
└── .deployignore
```

Directory responsibilities

| Directory | Purpose |
|---|---|
| wp-content/plugins | Not tracked in Git (excluded via `.gitignore`) — local runtime directories only, managed per-environment via dashboards, see [Plugin Management Strategy](#plugin-management-strategy) |
| wp-content/themes | Newspack parent and child themes |
| wp-content/mu-plugins | MU plugin source. Not deployed by git; uploaded to Pressable by hand. Only `woocommerce-performance-optimizations.php` is symlinked into Studio by the setup script |
| scripts/local | Local environment setup scripts (symlink automation) |
| scripts | Content/code sync tooling — see [Pressable Environments](Pressable-Environments#content-sync-tooling), [Updating the newspack-theme Parent Theme](#updating-the-newspack-theme-parent-theme), and [Updating GitHub-only Newspack Plugins](#updating-github-only-newspack-plugins) |
| docs | Internal documentation (e.g. known issues) |
| CLAUDE.md | Project context file read automatically by Claude Code |
| .gitignore | Prevent local artifacts entering Git |
| .deployignore | Prevent files from deploying to Pressable |

Note: this repo has no `.githooks/` directory or `core.hooksPath` config — an earlier version of this doc described one that never actually existed. If a git-hooks setup is added later, document it here.

## Development Environments

### Local Development (Studio)

Primary development occurs inside a local WordPress instance.

Studio path

```
/Users/gusaustin/Dev/local/wordpress/studio/angelcityjazz
```

**Key concept:** Studio is NOT the source of truth.

- WordPress runs in Studio
- Themes are **symlinked from the repository**; of the MU plugins, only `woocommerce-performance-optimizations.php` is (by the setup script), and the rest are plain copies
- Plugins are **managed locally as normal directories (no symlinks)**
- All code changes happen in the repository

**Rule: Never edit theme or MU plugin code directly inside the Studio directory.**

**Studio runs on SQLite, not MySQL.** No `mysql`/`mysqldump` binary exists locally, so `wp db import` and `wp db query` fail silently (exit 255, no error text). Use `studio import` for database imports instead — see [Known Issues](#known-issues) and [Pressable Environments → Known Gotchas](Pressable-Environments#known-gotchas) for the full detail.

### Symlink Architecture (Critical)

Themes are linked from the repository into Studio:

```
Studio wp-content/themes/
        ↓ (symlink)
Repo wp-content/themes/
```

One MU plugin file is also linked by `link-studio-code.sh`:

```
Studio wp-content/mu-plugins/woocommerce-performance-optimizations.php
        ↓ (symlink)
Repo wp-content/mu-plugins/woocommerce-performance-optimizations.php
```

`acj-printful-order-processing.php` was symlinked by hand on 2026-12-17. Every other MU plugin in Studio (`sso.php`, `loader.php` + `pantheon-mu-plugin/`, `wp-native-php-sessions*`) is a copy that does not follow the repo, and Studio's own `sqlite-database-integration/` lives there too.

MU plugins are tracked in the repo but **not deployed by git to any Pressable site**. Pressable's GitHub Integration syncs the themes directory only (with "delete theme files not in repository" on), so `.deployignore` not listing `mu-plugins/` has no effect. MU plugins reach Pressable only by manual upload. As of 2026-12-17, production's `wp-content/mu-plugins/` holds only `acj-printful-order-processing.php` (matches the repo), `pressable-cache-management` (Pressable's own) and `sso.php`. `woocommerce-performance-optimizations.php` is local only: it's active in Studio via symlink and is not on production.


Plugins are **NOT symlinked**:

```
Studio wp-content/plugins/ = real directories (local runtime)
```

Benefits:
- Single source of truth for theme and custom code
- No duplication for actively developed code
- Avoids WordPress overwriting symlinks during plugin updates
- Clean separation of runtime vs code

## Plugin Management Strategy

Newspack and third-party plugins are **not managed locally via symlinks**, and are **not tracked or deployed via Git**.

- Plugin updates are applied directly per-environment through the Pressable dashboard and the individual site's WordPress dashboard
- Local Studio environments use standard plugin directories
- Theme updates follow a separate, git-based path — see [Deployment Architecture](#deployment-architecture) — theme code moves via GitHub commits and Pressable's auto-deploy, not via a filesystem-level Data Transfer

### Local plugin parity with production

Plugins aren't in git, so to make local Studio's plugins match production exactly, rsync production's `wp-content/plugins` into Studio. Back up local `plugins/` and `database/.ht.sqlite` first, and run with `-n` first to review what `--delete` removes.

```
/opt/homebrew/bin/rsync -az --delete --copy-links --timeout=120 \
  --exclude='pressable-cache-management/' \
  -e "ssh -i ~/.ssh/id_ed25519_pressable -o ServerAliveInterval=30" \
  c8687c7647eef5486@ssh.pressable.com:/srv/htdocs/wp-content/plugins/ \
  ~/Dev/local/wordpress/studio/angelcityjazz/wp-content/plugins/
```

- `--copy-links` is required: on Pressable, `jetpack` and `akismet` are symlinks to Pressable's shared copies (`../../../wordpress/plugins/<name>/latest`). Without it they arrive as broken links and both plugins silently vanish locally.
- Exclude `pressable-cache-management`; it needs Pressable's hosting environment.
- Prefer Homebrew rsync (`brew install rsync`). macOS `/usr/bin/rsync` is openrsync (protocol 29), which stalled partway through this transfer on 2026-12-17; `--timeout` makes a stall fail instead of hanging.
- Local SQLite support is unaffected: it lives in `mu-plugins/sqlite-database-integration`, not `plugins/`.

**Rationale:** WordPress replaces plugin directories during updates, which breaks symlinks. Managing plugins directly on Pressable avoids broken symlinks, inconsistent local environments, and Git noise from plugin updates. Because plugin updates and theme deploys use two separate mechanisms, a plugin update on one environment can't overwrite another environment's deployed theme code.

## Pressable Environments

Three Pressable-hosted environments (production, stage, dev), each with a distinct role — stage is **not** a mirror of production, dev **is** a regularly-synced clone. Full detail (site IDs, SSH access, content sync tooling, known gotchas) lives on its own page: **[Pressable Environments](Pressable-Environments)**.

## Local Environment Setup

### 1. Clone the repository

```bash
cd /Users/gusaustin/Dev/projects
git clone git@github.com:OpenProducer/angelcityjazz.git
```

### 2. Ensure Studio site exists

```
/Users/gusaustin/Dev/local/wordpress/studio/angelcityjazz
```

### 3. Run symlink setup script

```bash
cd /Users/gusaustin/Dev/projects/angelcityjazz
bash scripts/local/link-studio-code.sh
```

### 4. Verify symlinks

```bash
ls -l /Users/gusaustin/Dev/local/wordpress/studio/angelcityjazz/wp-content/themes
```

Expected:

```
newspack-theme -> /Users/gusaustin/Dev/projects/angelcityjazz/...
newspack-angelcity-2026 -> /Users/gusaustin/Dev/projects/angelcityjazz/...
```

**Note:** CSS/JS version bumping (in `style.css`'s `Version:` header) is only required for cache-busting on Pressable-hosted environments (dev/stage/production), which sit behind Cloudflare and Jetpack Boost. Local Studio has no CDN in front of it — iterate freely there without bumping the version.

## Theme Architecture

Parent theme: `newspack-theme`
Child theme: `newspack-angelcity-2026`

### Child Theme Color Override Architecture

The parent theme (`newspack-theme/functions.php`) outputs an inline `<style>` block via `wp_head` at priority 10 that redefines all CSS color variables. Because inline styles appear after `<link>` tags in document order, this overwrites child theme stylesheet variables regardless of stylesheet load order.

**Fix implemented in `newspack-angelcity-2026/functions.php`:**
- Enqueue function runs at priority 20 with `wp_deregister_style('newspack-style')` before re-registering the parent
- A `wp_head` action at priority 20 outputs `<style id="child-theme-color-overrides">` with all six brand color variables — firing after the parent's priority-10 inline block

**Do not remove this wp_head override** even if colors appear correct without it. The parent theme's inline block activates whenever any Customizer setting (theme_colors, mobile CTA, ads_color) is non-default.

### Updating the newspack-theme Parent Theme

`Automattic/newspack-theme` (the standalone GitHub repo) was retired into the `Automattic/newspack-workspace` monorepo on 2026-08-06; the old repo is gone (404), not archived-with-a-redirect.

Script: `scripts/sync-newspack-theme.sh` — manual, human-invoked only, nothing calls it automatically.

**Branch check first:** this script only exists on `master` — it was never merged into `pressable-production`/`pressable-stage`/`pressable-dev`. Running it from one of those branches fails with "no such file or directory" even though `scripts/` itself is present there (it holds other scripts). Confirm before running:

```bash
git branch --show-current
# if it doesn't print "master":
git checkout master && git pull
```

What it does:
- Pages through `Automattic/newspack-workspace`'s shared release feed (one feed across ~20 packages, tags like `newspack-theme@2.25.0`, with `-alpha.N`/`-hotfix-*.N` pre-release noise mixed in) and picks the newest tag matching `newspack-theme@X.Y.Z` exactly
- Fetches that release's `newspack-theme.zip` asset specifically — **never** the release zipball, which on this monorepo is the entire ~20-package workspace, not just the theme
- Extracts it into `wp-content/themes/newspack-theme/` and prints `git diff --stat` for review
- Stops there — does not commit, push, or deploy anything; review the diff and commit manually

Run `./scripts/sync-newspack-theme.sh --dry-run` first to fetch/extract without touching the repo.

After any newspack-theme update lands, check [Deployment Architecture → SFTP Uploads Do Not Delete Files](#critical-sftp-uploads-do-not-delete-files) — that gotcha still applies to files removed upstream between versions.

### Updating GitHub-only Newspack Plugins

**Quick start**

Working directory: the repo clone at `~/Dev/projects/angelcityjazz` — NOT the Studio runtime at `~/Dev/local/wordpress/studio/angelcityjazz`, which doesn't contain this script at all (Studio only symlinks themes and one MU plugin; plugins there are separate local directories entirely unrelated to this script's SSH-based Pressable management). The script itself has no `PROJECT_ROOT`/cwd logic — it's pure SSH + WP-CLI and never touches local files — so the repo root is only required because the usage examples below use a relative path (`./scripts/sync-newspack-plugins.sh`), not because the script demands it.

Branch check: this script also only exists on `master` — it was never merged into `pressable-production`/`pressable-stage`/`pressable-dev`, so being on one of those branches produces the exact same "no such file or directory" error even with the correct working directory and an existing `scripts/` folder. Check and fix before running:

```bash
git branch --show-current
# if it doesn't print "master":
git checkout master && git pull
```

```bash
cd ~/Dev/projects/angelcityjazz
./scripts/sync-newspack-plugins.sh --env production
# review the printed plan, then if anything's outdated:
./scripts/sync-newspack-plugins.sh --env production --apply
```

Swap `--env production` for `stage` or `dev` as needed. `--deactivate-checker` is no longer needed for routine runs — it only mattered during the original rollout while `newspack-plugin-update-checker` was still active; it's deactivated on all three environments now.

Five plugins aren't on WordPress.org and are only available via GitHub: `newspack-plugin` and `newspack-blocks` (active everywhere), plus `newspack-ads`, `newspack-popups` (wp-admin display name "Newspack Campaigns" — the slug is still `newspack-popups`, not `newspack-campaigns`), and `newspack-sponsors` — all three actively used or roadmapped, installed but deliberately inactive everywhere; kept up to date without being activated, since activation is a separate decision. (Ground-truthed via the `pressable` MCP server across all three environments, 2026-08-18 — `newspack-listings`, `newspack-media-partners`, `newspack-rss-enhancements`, `newspack-supporters` aren't installed at all. Re-check before adding any of those to the managed list.)

These used to be checked by a third-party plugin, `newspack-plugin-update-checker` (not tracked in this repo's git — see [Plugin Management Strategy](#plugin-management-strategy) — last-tracked source recoverable via `git show 6ecb14f58^:wp-content/plugins/newspack-plugin-update-checker/newspack-plugin-update-checker.php`), which hardcoded each plugin's old per-package `Automattic/<slug>` GitHub repo URL via the vendored YahnisElsts PluginUpdateChecker library. Those repos were folded into `Automattic/newspack-workspace` on 2026-08-06.

**This isn't just stale — it's actively harmful.** The old per-package repos are archived, not deleted (HTTP 200, unlike `Automattic/newspack-theme`'s hard 404), and Automattic keeps auto-publishing a "final version, please migrate" placeholder release on each one every time the real monorepo package releases (confirmed: new placeholder releases as recently as 2026-08-18, the same day this was investigated). `newspack-plugin-update-checker` had already pulled and installed the `newspack-plugin`/`newspack-blocks` placeholders on production and dev — their plugin titles literally read `Newspack (WRONG VERSION)` / `Newspack Blocks (WRONG VERSION)` in wp-admin before the fix below. This will keep recurring indefinitely until the checker is deactivated.

`newspack-sponsors` never showed that placeholder — but not because it was current. The checker's own hardcoded plugin-slug list has a literal typo, `'newsspack-sponsors'` (double "s") instead of `'newspack-sponsors'`, in its source. That typo makes its `file_exists()` check on the plugin's real main file always fail, so it silently never even attempted to track sponsors at all. Its installed version (`2.2.0`) was genuinely two patches behind the real latest (`newspack-sponsors@2.2.2`) — and `Automattic/newspack-sponsors`' own old-repo placeholder mechanism affects it too (that repo's "final version, please migrate" release is also tagged `v2.2.2`, confirmed 2026-08-18) — the typo is the only reason it was never auto-installed. A useful reminder that "the checker didn't flag it" isn't the same as "it's fine."

We are not the maintainer of `newspack-plugin-update-checker` and are not patching it — its vendored library has no hook to strip a `"{slug}@"` monorepo tag prefix before comparing versions, so pointing it at the monorepo isn't a small fix.

Script: `scripts/sync-newspack-plugins.sh --env stage|dev|production [--apply] [--deactivate-checker]` — manual, human-invoked, no MCP/session dependency (runs standalone via SSH + WP-CLI, the same pattern already validated on this exact site by the now-archived `scripts/archive/sync-plugins.sh`).

What it does:
- Pages through `newspack-workspace`'s shared release feed the same way the theme script does, stopping early only once every tracked tag prefix has appeared as a **stable** release (not just any tag) — a hotfix wave can put a prerelease tag for every package on page 1, which would otherwise satisfy a looser check and stop pagination before the real stable release (on a later page) is ever fetched
- Compares each tracked plugin's resolved target version against what's actually installed on the target environment, over SSH + WP-CLI (read-only), and records whether it's currently active
- Default (no `--apply`): prints the plan and stops — same "fetch + report + stop" shape as `sync-newspack-theme.sh`
- `--apply`: asks for interactive confirmation, then runs `wp plugin install <url> --force` over SSH for each outdated plugin, and verifies the installed version matches the target before reporting success
- **Never activates a plugin.** `--force` only overwrites files in place; only `--activate`/`--activate-network` change activation state, and this script never passes them — confirmed against `wp-cli/extension-command`'s `Plugin_Command::install()` source directly, not assumed. Also enforced as a live runtime guard: each plugin's active/inactive state is captured before install and re-checked after, and any mismatch is treated as a hard error rather than silently trusted. This matters because `newspack-ads`/`newspack-popups`/`newspack-sponsors` are deliberately inactive and must stay that way through an update.
- `--deactivate-checker`: only fires after `--apply` verifies every managed plugin reached its target version — if any install fails or reports an unexpected version, it leaves `newspack-plugin-update-checker` alone rather than deactivating it and leaving a gap

Current mapping (verified 2026-08-18, re-check before reusing — the monorepo moves fast, and packages don't necessarily follow the same pattern as each other): the core plugin's tag prefix is `newspack` (not `newspack-plugin`) but its release zip asset is still named `newspack-plugin.zip` — prefix and asset name differ for that one entry only. `newspack-blocks`, `newspack-ads`, `newspack-popups`, and `newspack-sponsors` all have matching tag-prefix/wp-slug/zip-basename, no mismatch, as of the same date.

Apply mechanism note: Pressable has no Terminus/git-commit path for plugins (they're not tracked in this repo's git at all). The `pressable` MCP server's `install_site_plugins` operation can also take a release zip URL directly and is a reasonable ad hoc alternative from inside a Claude Code session, but this script deliberately doesn't depend on it, so it stays runnable from a plain terminal like the theme script.

#### Rollout history

Historical record of the initial rollout that replaced `newspack-plugin-update-checker` across all three environments. Not instructions for future runs — see Quick start above for that.

First real run: `--apply --deactivate-checker` on dev, 2026-08-18, `newspack-plugin`/`newspack-blocks` only — `newspack-plugin` 6.42.4 → 6.48.4, `newspack-blocks` 4.26.4 → 4.30.2, both verified at target version, checker deactivated, homepage and `/events/` both re-verified 200 with no fatal/parse errors. Table widened to all five plugins the same day; report-only verified against all three environments with the wider table.

Second real run: `--apply` on dev, 2026-08-18, the three newly-added plugins — `newspack-ads` 3.11.3 → 3.14.2, `newspack-popups` 3.12.1 → 3.16.4, `newspack-sponsors` 2.2.0 → 2.2.2, all three verified at target version and confirmed still `inactive` (unchanged) both by the script's own runtime guard and independently via the `pressable` MCP server's `list_site_plugins` afterward — no more `(WRONG VERSION)`/typo-driven staleness in their titles. Homepage re-verified 200, no fatal/parse errors. Dev fully rolled out and confirmed as the target end state (owner visually confirmed on stage's own wp-admin dashboard before this run).

Third real run: `--apply --deactivate-checker` on stage, 2026-08-18, all five plugins in one pass — `newspack-plugin` 6.42.3 → 6.48.4, `newspack-blocks` 4.26.3 → 4.30.2, `newspack-ads` 3.11.2 → 3.14.2, `newspack-popups` 3.12.0 → 3.16.4, `newspack-sponsors` 2.2.0 → 2.2.2. Confirms the earlier finding that stage never had the `(WRONG VERSION)` placeholder problem — its `newspack-plugin`/`newspack-blocks` were on plain, un-touched versions going in, unlike dev's pre-fix state. All five verified at target version and correct activation state (the three inactive ones stayed inactive) both by the script's own runtime guard and independently afterward via `list_site_plugins`; checker confirmed deactivated the same way. Site health: homepage, `/events/`, and `/shop/` (WooCommerce-related, exercises `newspack-plugin`/`newspack-blocks`) all re-verified 200 with no fatal/parse errors. **Production intentionally left untouched pending explicit go-ahead.**

Fourth real run (final environment): `--apply --deactivate-checker` on production, 2026-08-18, all five plugins in one pass, after explicit go-ahead — `newspack-plugin` 6.42.4 → 6.48.4, `newspack-blocks` 4.26.4 → 4.30.2, `newspack-ads` 3.11.3 → 3.14.2, `newspack-popups` 3.12.1 → 3.16.4, `newspack-sponsors` 2.2.0 → 2.2.2. Before-versions confirm production matched dev's pre-fix pattern, not stage's — `newspack-plugin`/`newspack-blocks` were on the checker's `(WRONG VERSION)` placeholder versions going in, same as dev had been. All five verified at target version and correct activation state (the three inactive ones stayed inactive) both by the script's own runtime guard and independently afterward via `list_site_plugins`; checker confirmed deactivated the same way. Site health: homepage, `/events/`, `/shop/`, and `/sitemap.xml` (redirects to `/sitemap_index.xml`, Yoast's normal behavior, unrelated to this change — followed to confirm it resolves 200) all re-verified 200 with no fatal/parse errors.

**This completes the newspack-plugin-update-checker replacement rollout across all three Pressable environments** (dev, stage, production) for all five GitHub-only Newspack plugins. `newspack-plugin-update-checker` is now inactive everywhere; `scripts/sync-newspack-plugins.sh` is the ongoing mechanism for checking/applying future updates to these five plugins.

## Deployment Architecture

Production hosting: Pressable

### Branch policy

| Branch | Purpose | Auto-deploys to |
|---|---|---|
| `master` | Source of truth; does not auto-deploy anywhere | — |
| `pressable-production` | Production deployment branch | Production (angelcityjazz.com) |
| `pressable-stage` | Independent workspace for new content, layout testing, and configuration — **not** a mirror of production | Stage |
| `pressable-dev` | Regularly synced clone of production; auto-deploy target for theme fixes and improvements | Dev |

`master` should be periodically merged into `pressable-dev` (and vice versa) so the branches don't silently drift apart. Full environment/site details live on [Pressable Environments](Pressable-Environments).

### Deployment Flow

```
Local Dev (Repo)
       ↓
Symlink → Studio (testing themes)
       ↓
Git Commit
       ↓
Push to pressable-dev
       ↓
Pressable auto-deploy to Dev, verify against real (synced) content
       ↓
Cherry-pick approved commit(s) to pressable-production
       ↓
Push → Pressable auto-deploy to Production
```

Stage sits outside this code-deployment flow — it's a dedicated workspace for content/layout work, not a pre-production code review step. See [Pressable Environments → Deploy Order](Pressable-Environments#deploy-order) for the full picture.

**Rule:** Only tested, production-ready code should be pushed to `pressable-production`.

### CRITICAL: SFTP Uploads Do Not Delete Files

Pressable's SFTP/file sync **adds and overwrites files but never deletes files** that no longer exist in the source. When files are removed from the upstream `newspack-theme` repo, they persist on the server until manually deleted via SSH.

**Required step after any newspack-theme SFTP upload:**

SSH into the target environment and verify no orphaned template files exist:

```bash
ssh YOUR_SSH_USERNAME@ssh.pressable.com
ls /srv/htdocs/wp-content/themes/newspack-theme/woocommerce/
```

The `woocommerce/` directory should only contain `order/` and `templates.php`. Any other files or subdirectories are orphans and must be manually deleted.

**Known orphaned files (removed in newspack-theme ~2.18):**

```bash
rm /srv/htdocs/wp-content/themes/newspack-theme/woocommerce/checkout/form-checkout.php
rm /srv/htdocs/wp-content/themes/newspack-theme/woocommerce/checkout/thankyou.php
rmdir /srv/htdocs/wp-content/themes/newspack-theme/woocommerce/checkout/
```

### Post-Deployment Cache Flush Checklist

After any CSS or theme changes deploy to production, clear caches in this order:

1. **Pressable edge cache** — Pressable dashboard → site → Clear Cache
2. **Cloudflare** — WP Admin → Settings → Cloudflare → Purge Cache
3. **Jetpack Boost Critical CSS** — WP Admin → Jetpack → Boost → Regenerate Critical CSS
4. **WordPress object cache and transients** via SSH:

```bash
wp cache flush
wp transient delete --all
```

Jetpack Boost Critical CSS regeneration is the most important step — it caches optimized CSS and will serve stale colors to mobile visitors if not regenerated after theme changes.

**Note:** there is currently no scriptable/API-driven Cloudflare purge available — this manual checklist is the current best practice. See [Pressable Environments → Open Items](Pressable-Environments#open-items--future-improvements).

## AI Integration

### Claude Code CLI

Claude Code is invoked via the `claude` command in terminal — **not** the VS Code Claude Code panel, which does not inherit shell environment variables on macOS and cannot access MCP servers configured in `~/.claude/settings.json`.

Always launch Claude Code from terminal:

```bash
claude
```

### CLAUDE.md

A `CLAUDE.md` file at the repo root provides persistent project context to Claude Code automatically at session start. It documents symlink rules, branch policy, deployment flow, known issues, and AI integration details.

### MCP Servers

Four MCP servers are configured for this project:

| Server | Target | Config location | Use for |
|---|---|---|---|
| `wordpress-studio` | Local Studio site (localhost:8882) | `~/.claude.json` | Local development, WP-CLI, testing |
| `wordpress-stage` | Pressable staging | `~/.claude/settings.json` | Production-data testing, content ops, plugin audits |
| `pressable` | Pressable account (all three hosted sites) | `~/.claude.json` | Site search/status, per-site plugin list/install/update, `sync_sites` cross-site restore, DNS — account-level operations the two WordPress MCP servers don't reach |
| `github` | GitHub repo | `~/.claude/settings.json` | Issue-driven development, PRs |

**WordPress MCP — Local Studio**
- Added via: `claude mcp add --scope user wordpress-studio -- studio mcp`
- No separate authentication required — Studio handles it automatically
- Requires Studio app to be running with the angelcityjazz site active

**WordPress MCP — Staging**
- Package: `@automattic/mcp-wordpress-remote@latest`
- Site: `https://stage-angelcityjazz.mystagingwebsite.com`
- Auth: WordPress Application Password stored directly in this server's `env` block in `~/.claude/settings.json` — not sourced from a shell variable
- Plugin required: a Pressable-managed WordPress MCP plugin, toggled via the Pressable MCP's `toggle_site_wordpress_mcp` operation

**Pressable MCP**
- Type: `http`, URL `https://mcp.pressable.com` — no local package/process, unlike the other three
- Auth: account-level, handled by the connection itself
- Exposes 150+ operations via `discover_tools`/`describe_tool`/`execute_tool`; covers all three hosted sites (production, stage, dev) by `site_id`, see [Pressable Environments](Pressable-Environments) for IDs

**GitHub MCP**
- Package: `@modelcontextprotocol/server-github`
- Auth: `gh` CLI OAuth token exported as `GITHUB_PERSONAL_ACCESS_TOKEN=$(gh auth token)` in `~/.zshrc`

**Environment note:** VS Code launched from the GUI does not inherit shell environment variables on macOS. Always launch `claude` from terminal for any session that requires MCP servers.

### Example Claude Code Workflows

```
# Inspect local Studio site
Using the wordpress-studio MCP server, list all active plugins

# Inspect staging site
Using the wordpress-stage MCP server, list all active plugins and flag any not updated in over a year

# Issue-driven development
Look at GitHub issue #75 in OpenProducer/angelcityjazz and implement the changes needed

# Audit before deployment
Using the wordpress-stage MCP server, check WooCommerce status and confirm checkout page is correctly configured
```

## Studio CLI

Studio CLI is installed and available via the `studio` command.

| Command | Purpose |
|---|---|
| `studio wp` | Run WP-CLI against local Studio site without separate WP-CLI installation |
| `studio import <file>` | Import a database dump into local Studio — SQLite-aware, use instead of `wp db import`/`wp db query` which fail silently locally |
| `studio preview create` | Generate shareable preview URLs for stakeholder review |
| `studio preview update <host>` | Update an existing preview site after code changes |
| `studio mcp` | Expose local Studio site as MCP server for Claude Code |
| `studio code` | AI agent for building WordPress sites |
| `studio site start/stop` | Start or stop the local Studio site |

Always run Studio commands from the repo root or use the `--path` flag.

Full docs: https://developer.wordpress.com/docs/developer-tools/studio/

## SSH Access (Pressable)

SSH is configured per-site in the Pressable dashboard under Sites → [site] → Collaborators. See [Pressable Environments](Pressable-Environments#overview) for the current SSH commands/usernames per environment.

Pressable SSH limits:

- No root access
- 8-hour session maximum
- 1GB RAM per session
- 25 process limit

WP-CLI is pre-installed on all Pressable environments.

**Security note:** Never share SSH credentials in chat, documents, or version-controlled files. Reset credentials immediately if exposed via Pressable dashboard → Collaborators → Reset.

## Repository Hygiene

Remove macOS metadata:

```bash
find . -name ".DS_Store" -print -delete
```

`.gitignore` already covers OS metadata (`.DS_Store*`) and the standard WordPress-core/uploads/plugins exclusions — see the file itself for the full list. There is no `.githooks/` directory to exclude (never existed in this repo, despite an earlier version of this doc implying otherwise), and no versioned theme-copy directory has ever actually shown up here either — avoiding those is a naming convention (see [Commit Best Practices](#commit-best-practices) below), not something `.gitignore` enforces.

## Known Issues

### Local Studio uses SQLite, not MySQL

No `mysql`/`mysqldump` binary exists locally, so `wp db import` and `wp db query` fail silently. Use `studio import` instead. See [Pressable Environments → Known Gotchas](Pressable-Environments#known-gotchas) for full detail.

### Font case-collision (macOS)

```
wp-content/fonts/kanit/
```

Two files differ only by case and may conflict on macOS's case-insensitive filesystem. Documented in `docs/local-known-issues.md`.

### WooCommerce template file orphans after SFTP upload

See CRITICAL note in [Deployment Architecture](#deployment-architecture) above. Any newspack-theme SFTP upload requires a manual SSH verification and cleanup step.

## Commit Best Practices

Good examples:
```
Update WooCommerce styling
Fix event archive layout
Improve mobile navigation
Adjust festival branding styles
Fix child theme color override priority
```

Do not commit:
- `*.bak-*` files
- `.DS_Store`
- Experimental or versioned theme copies such as `newspack-angelcity-2026-1.0.0/`

## Future Improvements

- Add reset/cleanup script for Studio symlinks
- Automate validation checks post-deployment
- GitHub Actions CI for theme linting on push to `master`
- Resolve font case-collision in repo
- Evaluate selective plugin version tracking strategy
- Create deployment checklist script that prompts for orphaned file verification after SFTP uploads
- Uploads-only sync script for stage (dev now has `scripts/sync-uploads-push-dev.sh`; see [Pressable Environments → Open Items](Pressable-Environments#open-items--future-improvements))

## Summary

This architecture ensures:

- Repository-driven theme development
- Plugins managed safely per-environment via Pressable, separate from the git-based theme deploy pipeline
- Clean separation of runtime vs code
- Safe and fast local iteration via symlinks (themes only)
- Reliable deployments to Pressable, now split across dedicated dev/stage/production environments — see [Pressable Environments](Pressable-Environments)
- AI-assisted development via Claude Code with GitHub and WordPress MCP integration

The repository remains the **single source of truth for code**, while Studio provides a flexible local runtime, Pressable manages plugin lifecycle and production promotion, and Claude Code provides AI assistance across the full development workflow.