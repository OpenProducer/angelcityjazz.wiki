# Architecture and Development Workflow

## Overview

This document describes the development architecture and workflow used for the Angel City Jazz WordPress codebase.

The goals of this workflow are:

- Maintain a clean and predictable deployment pipeline
- Separate **local development artifacts** from production code
- Ensure reliable **Pressable deployments**
- Support safe development of **Newspack themes and custom code**
- Keep the Git repository focused on deployable code only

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

The Studio environment runs WordPress locally and **consumes repository code via symlinks (themes + MU plugins only)**.

## WordPress Structure

Repository layout

```
angelcityjazz
├── wp-content
│   ├── mu-plugins
│   ├── plugins
│   └── themes
│       ├── newspack-theme
│       ├── newspack-angelcity-2025
│       └── (local dev themes ignored)
├── scripts
│   └── local
│       └── link-studio-code.sh
├── docs
├── CLAUDE.md
├── .gitignore
├── .deployignore
└── .githooks
```

Directory responsibilities

| Directory | Purpose |
|---|---|
| wp-content/plugins | Plugin code tracked in Git (not used for local runtime updates) |
| wp-content/themes | Newspack parent and child themes |
| wp-content/mu-plugins | MU plugin symlinked into Studio |
| scripts/local | Local environment setup scripts (symlink automation) |
| docs | Internal documentation (e.g. known issues) |
| CLAUDE.md | Project context file read automatically by Claude Code |
| .githooks | Local Git automation scripts (not deployed) |
| .gitignore | Prevent local artifacts entering Git |
| .deployignore | Prevent files from deploying to Pressable |

## Development Environments

### Local Development (Studio)

Primary development occurs inside a local WordPress instance.

Studio path

```
/Users/gusaustin/Dev/local/wordpress/studio/angelcityjazz
```

**Key concept:** Studio is NOT the source of truth.

- WordPress runs in Studio
- Themes and MU plugins are **symlinked from the repository**
- Plugins are **managed locally as normal directories (no symlinks)**
- All code changes happen in the repository

**Rule: Never edit theme or MU plugin code directly inside the Studio directory.**

### Symlink Architecture (Critical)

Themes are linked from the repository into Studio:

```
Studio wp-content/themes/
        ↓ (symlink)
Repo wp-content/themes/
```

MU plugin is also linked:

```
Studio wp-content/mu-plugins/
        ↓ (symlink)
Repo wp-content/mu-plugins/
```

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

Newspack and third-party plugins are **not managed locally via symlinks**.

- Plugins are updated on the Pressable dev environment
- Local Studio environments use standard plugin directories
- Production updates are performed via Pressable Data Transfer (dev → live)

**Rationale:** WordPress replaces plugin directories during updates, which breaks symlinks. Managing plugins on Pressable avoids broken symlinks, inconsistent local environments, and Git noise from plugin updates.

## Pressable Environments

| Environment | URL | Purpose |
|---|---|---|
| Production | angelcityjazz.com | Live site |
| Staging | stage-angelcityjazz.mystagingwebsite.com | Production clone for content updates, quick fixes, and reproducing production issues with identical data |
| Dev | dev-angelcityjazz.mystagingwebsite.com | Long-running theme and plugin development, not necessarily in sync with production data |

**Staging vs Dev:**
- Use **staging** for content ops, plugin audits, and validating fixes against real production data before promoting
- Use **dev** for longer-running development work
- Staging is closer to production — anything validated there transfers with confidence via Data Transfer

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
newspack-angelcity-2025 -> /Users/gusaustin/Dev/projects/angelcityjazz/...
```

## Theme Architecture

Parent theme: `newspack-theme`
Child theme: `newspack-angelcity-2025`

### Child Theme Color Override Architecture

The parent theme (`newspack-theme/functions.php`) outputs an inline `<style>` block via `wp_head` at priority 10 that redefines all CSS color variables. Because inline styles appear after `<link>` tags in document order, this overwrites child theme stylesheet variables regardless of stylesheet load order.

**Fix implemented in `newspack-angelcity-2025/functions.php`:**
- Enqueue function runs at priority 20 with `wp_deregister_style('newspack-style')` before re-registering the parent
- A `wp_head` action at priority 20 outputs `<style id="child-theme-color-overrides">` with all six brand color variables — firing after the parent's priority-10 inline block

**Do not remove this wp_head override** even if colors appear correct without it. The parent theme's inline block activates whenever any Customizer setting (theme_colors, mobile CTA, ads_color) is non-default.

## Deployment Architecture

Production hosting: Pressable
Deployment branch: `pressable-deploy`

Branch policy:
- `master` = source / development history
- `pressable-deploy` = production deployment branch

### Deployment Flow

```
Local Dev (Repo)
       ↓
Symlink → Studio (testing themes)
       ↓
Git Commit → Push to master
       ↓
Push master → pressable-deploy
       ↓
Pressable deploys themes/code
       ↓
Plugin updates: Pressable dev → test → Data Transfer to production
```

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

Three MCP servers are configured for this project:

| Server | Target | Config location | Use for |
|---|---|---|---|
| `wordpress-studio` | Local Studio site (localhost:8882) | `~/.claude.json` | Local development, WP-CLI, testing |
| `wordpress-stage` | Pressable staging | `~/.claude/settings.json` | Production-data testing, content ops, plugin audits |
| `github` | GitHub repo | `~/.claude/settings.json` | Issue-driven development, PRs |

**WordPress MCP — Local Studio**
- Added via: `claude mcp add --scope user wordpress-studio -- studio mcp`
- No separate authentication required — Studio handles it automatically
- Requires Studio app to be running with the angelcityjazz site active

**WordPress MCP — Staging**
- Package: `@automattic/mcp-wordpress-remote@latest`
- Site: `https://stage-angelcityjazz.mystagingwebsite.com`
- Auth: WordPress Application Password stored in `~/.claude/settings.json`
- Plugin required: MCP Adapter (managed by Pressable, already active)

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
| `studio preview create` | Generate shareable preview URLs for stakeholder review |
| `studio preview update <host>` | Update an existing preview site after code changes |
| `studio mcp` | Expose local Studio site as MCP server for Claude Code |
| `studio code` | AI agent for building WordPress sites |
| `studio site start/stop` | Start or stop the local Studio site |

Always run Studio commands from the repo root or use the `--path` flag.

Full docs: https://developer.wordpress.com/docs/developer-tools/studio/

## SSH Access (Pressable)

SSH is configured per-site in the Pressable dashboard under Sites → [site] → Collaborators.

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

Ensure `.gitignore` includes:

```
.DS_Store
.githooks/
wp-content/themes/newspack-angelcity-2025-1.0.0/
```

## Known Issues

### Font case-collision (macOS)

```
wp-content/fonts/kanit/
```

Two files differ only by case and may conflict on macOS's case-insensitive filesystem. Documented in `docs/local-known-issues.md`.

### WooCommerce template file orphans after SFTP upload

See CRITICAL note in Deployment Architecture above. Any newspack-theme SFTP upload requires a manual SSH verification and cleanup step.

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
- Experimental or versioned theme copies such as `newspack-angelcity-2025-1.0.0/`

## Future Improvements

- Add reset/cleanup script for Studio symlinks
- Automate validation checks post-deployment
- GitHub Actions CI for theme linting on push to `master`
- Automate `master` → `pressable-deploy` merge on passing CI
- Resolve font case-collision in repo
- Add WordPress MCP for dev environment once staging workflow is proven
- Evaluate selective plugin version tracking strategy
- Create deployment checklist script that prompts for orphaned file verification after SFTP uploads

## Summary

This architecture ensures:

- Repository-driven theme development
- Plugins managed safely via Pressable environments
- Clean separation of runtime vs code
- Safe and fast local iteration via symlinks (themes only)
- Reliable deployments to Pressable
- AI-assisted development via Claude Code with GitHub and WordPress MCP integration

The repository remains the **single source of truth for code**, while Studio provides a flexible local runtime, Pressable manages plugin lifecycle and production promotion, and Claude Code provides AI assistance across the full development workflow.