This page expands on the [Deployment Architecture](Architecture-and-Development-Workflow#deployment-architecture) section of the main workflow doc. It documents the current environment structure, the tooling used to sync content between them, and the gotchas discovered while building that tooling. This supersedes the older "Plugin Management Strategy" description of a single dev → live Data Transfer flow — the current setup has three distinct Pressable-hosted environments plus local.
 
## Overview
 
| Environment | Domain | Pressable Site ID | Branch | Auto-deploys from |
| --- | --- | --- | --- | --- |
| Production | angelcityjazz.com | 1353287 | `pressable-production` | GitHub push to `pressable-production` |
| Stage | stage-angelcityjazz.mystagingwebsite.com | 1637453 | `pressable-stage` | GitHub push to `pressable-stage` |
| Dev | dev-angelcityjazz.mystagingwebsite.com | 1355206 | `pressable-dev` | GitHub push to `pressable-dev` |
| Local | localhost:8882 (WordPress Studio) | n/a | whatever is checked out in the working repo | manual (Studio symlinks theme code directly) |
 
`master` is the source-of-truth branch and does not auto-deploy anywhere. All three Pressable branches should periodically be merged back into `master` (and vice versa) — see [Known Gotchas](#known-gotchas).
 
WordPress root on all Pressable environments: `/srv/htdocs`
Production/stage table prefix: `_MTG_` (not `wp_` — see [Known Gotchas](#known-gotchas))
 
SSH:
```
Stage:       ssh -i ~/.ssh/id_ed25519_pressable scb7739600a622221@ssh.pressable.com
Production:  ssh -i ~/.ssh/id_ed25519_pressable c8687c7647eef5486@ssh.pressable.com
```
 
## Environment Purpose & Known Discrepancies
 
### Production
- Purpose: live site
- Known discrepancies: none currently known
### Dev
- Purpose: clone of production, synced on a regular basis; staging area for new content/changes copied over from stage; auto-deploy target for theme fixes and improvements
- Known discrepancies: none currently known
### Stage
- Purpose: **not** a mirror or clone of production — dedicated workspace for creating, testing, and evaluating new posts/pages, layout changes, and configuration. Database/content stays independent, but theme code IS kept in sync with dev/production via the normal branch pipeline (see [Content Sync Tooling](#content-sync-tooling)).
- Known discrepancies (as of 2026-07-08):
  - 5 pages exist only on stage, not on production: `/tickets/`, `/venues/`, `/tickets-order/`, `/tickets-checkout/`, `/bluewhale/`
  - Page ID 19096 diverged from production: stage has "Jazz Refractions Schedule" (`/jazzrefractionsschedule/`, modified 2026-06-30), production has "Jazz Refractions" (`/jazz-refractions/`, modified 2026-07-07)
## Deploy Order
 
Local → Dev → Production, same as always:
 
1. Edit and test theme code locally (Studio, symlinked to the repo working copy)
2. Commit, push to `pressable-dev` → auto-deploys, verify live on dev, Rocco reviews design-facing changes
3. Cherry-pick the approved commit(s) to `pressable-production`, push → auto-deploys
4. Periodically merge back into `master` (and `pressable-dev`) so branches don't silently drift apart
**CSS/JS cache-busting reminder:** every change to `style.css` requires bumping the `Version:` header, or Cloudflare/Jetpack Boost will keep serving the old file to visitors regardless of what's deployed. This only matters on Pressable-hosted environments (stage/dev/production) — local has no CDN in front of it, so iterate freely there without bumping anything.
 
### What git deploys (and what it doesn't)

Pushing a `pressable-*` branch deploys **theme code only**. Plugins are managed per-environment through the dashboards, and MU plugins are uploaded by hand.

MU plugins are tracked in the repo but **not deployed by git to any Pressable site**. Pressable's GitHub Integration syncs the themes directory only (with "delete theme files not in repository" on), so `.deployignore` not listing `mu-plugins/` has no effect. MU plugins reach Pressable only by manual upload. As of 2026-12-17, production's `wp-content/mu-plugins/` holds only `acj-printful-order-processing.php` (matches the repo), `pressable-cache-management` (Pressable's own) and `sso.php`. `woocommerce-performance-optimizations.php` is local only: it's active in Studio via symlink and is not on production.

## Content Sync Tooling
 
Content (database + uploads) and code (theme/plugin files) are separate sync problems and use different tools. Neither is automatic — both are deliberate, run-on-demand operations.
 
### Production → Local
 
Script: `scripts/sync-pull-production.sh` (repo root, PULL ONLY — no push-back path exists or is planned)
 
What it does:
- `wp db export` on production, downloads the dump via scp (a choice, not a constraint: rsync works on Pressable, see [Known Gotchas](#known-gotchas))
- Imports into local Studio via `studio import` (see [Known Gotchas](#known-gotchas) — `wp db import` doesn't work locally)
- Reconciles table prefix (`wp config set table_prefix _MTG_`, **without** `--raw` — see gotchas)
- Runs `wp search-replace` to swap `angelcityjazz.com` → `localhost:8882` across all serialized data
- Mirrors `wp-content/uploads` via `lftp mirror --delete --only-newer --parallel=4` (plain `sftp get -r` was tried first and killed after 4.5+ hours without finishing — too slow for ~38K files / ~6GB)
- Excludes `users`/`usermeta` by default (`--include-users` to opt in) so local admin login and real customer PII both stay untouched
- Takes an automatic local backup (SQLite `.backup` + `wp-config.php` copy) before any destructive step, and prints the restore command on any failure
### Production → Dev
 
Done via Pressable's `sync_sites` (Pressable MCP tool, backed by their Cross-Site Restore API — same account only, target site must be under 99GB). Not built as a custom script since Pressable's own tooling covers this case directly. Run on a regular basis to keep dev current, per dev's purpose as a production clone (see [Environment Purpose & Known Discrepancies](#environment-purpose--known-discrepancies)).
 
Process:
1. Fresh on-demand DB backup of dev (safety net before overwrite)
2. `sync_sites(from_site_id=production, to_site_id=dev, database=true)`
3. Verify: page loads, admin login, post counts
**Filesystem sync is intentionally NOT part of this flow.** A filesystem-level Cross-Site Restore would overwrite dev's deployed theme/plugin code with production's, undoing the git-branch separation between environments. It would also just fail outright for dev — its filesystem backup is ~108.8GB, over the 99GB cross-site limit. If uploads need to be brought current on dev, that should be a separate, uploads-only mirror (same `lftp mirror --delete --only-newer` approach as the local pull script), not a bundled filesystem restore.
 
**Stage is not synced from production as routine practice — this applies to content/database only.** Since stage is a dedicated, non-mirrored workspace for original content and layout work (not a clone), overwriting its database from production would destroy whatever's in progress there. If a production → stage sync is ever needed, treat it as an exception requiring an explicit content inventory first, not a routine operation.

**Theme code is a separate concern and IS kept current on stage.** Stage still receives the same commits as dev/production via the normal branch pipeline (push/cherry-pick to `pressable-stage`, same as `pressable-dev` and `pressable-production`) — only its database is excluded from routine syncing. Skipping a code deploy to stage would leave anyone building layout/content there testing against stale CSS.
 
**Content loss risk (if ever syncing into stage):** this is a full database overwrite, not a merge. There's no table-level sync available on Pressable, so anything unique to the destination needs to be manually ported first or it's gone once the sync runs (recoverable from the pre-sync on-demand backup, but only if you catch it in time — see [Backup Quota](#backup-quota)).
 
## Known Gotchas
 
#### Local Studio uses SQLite, not MySQL
 
No `mysql`/`mysqldump` binary exists locally, so `wp db import` and `wp db query` fail silently (exit 255, no error text). Use `studio import` instead for imports. `wp search-replace` works fine locally because it goes through `$wpdb` (PHP-level), which the SQLite integration plugin intercepts — the failure is specific to commands that shell out to a `mysql` binary.
 
#### `wp config set table_prefix` — never use `--raw`
 
`--raw` writes the value as a bare PHP token (`$table_prefix = _MTG_;`) instead of a quoted string (`$table_prefix = '_MTG_';`), which is a PHP fatal error (undefined constant) and takes the site down. Always quote it normally.
 
#### Yoast reindexing is blocked on stage/dev
 
`wp yoast index --reindex` refuses to run when `WP_ENVIRONMENT_TYPE` isn't `production` — both stage and dev hardcode it to `staging` in `wp-config.php`. Workaround: `DELETE FROM` the three Yoast indexable tables directly; indexables regenerate lazily as pages are visited afterward. No further action needed once cleared.
 
#### `sync_sites` already rewrites URLs during restore
 
Confirmed directly (0 replacements needed on a follow-up `search-replace` run): Pressable's Cross-Site Restore pipeline does its own domain substitution as part of the restore. This is *different* from a Data Transfer between two arbitrary sites where you'd expect to need a manual `search-replace` step — worth re-verifying if Pressable changes this behavior, but as of this writing it's automatic. Keeping an explicit `search-replace` step afterward as a no-op safety net doesn't hurt.
 
#### `sync_sites` backup quota and concurrency limits
 
Each `sync_sites` call creates its own on-demand backup of both source and destination, and Pressable caps on-demand backups at 3 per site (filesystem) and 3 per site (database). Running several syncs in one session can hit that cap and require manual deletion of an old backup before retrying. Also, only one transfer per *source* site can run at a time — a second sync from the same source has to wait for the first to finish.
 
#### Maintenance mode only affects the sync destination
 
During a Cross-Site Restore, the *destination* site enters maintenance mode for the duration — never the source. Syncing production → stage/dev never puts production into maintenance mode or measurably affects its performance (the operation is a lightweight backup read on the production side, not a write).
 
#### Cross-origin stylesheets can't be inspected via `sheet.cssRules`
 
The Mailchimp embed CSS is loaded from `cdn-images.mailchimp.com`. Standard CORS restrictions mean `document.styleSheets` iteration silently returns nothing for it rather than throwing — if a layout bug traces back to Mailchimp's own CSS (e.g. `.mc-field-group { width: 96% }` with no centering), it has to be diagnosed via computed styles / bounding rects on the rendered elements, not by reading the source stylesheet directly.
 
#### `rsync` is not actually blocked on Pressable

The "Pressable blocks rsync" constraint was an inherited, never-independently-verified assumption from early in this project — it drove the choice of SFTP/`lftp` over `rsync` for every sync script built this session. Directly tested (read from production, write to dev, both over SSH-tunneled rsync): both succeeded. Confirmed for production↔dev specifically; **not yet confirmed for stage**, so don't assume it holds there without testing. Given this, `rsync -avz --delete` may be a simpler and faster choice than `lftp mirror` for future uploads-sync work — worth revisiting, not urgent to redo what's already working.

#### Local plugin parity with production needs `--copy-links`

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

#### Piping confirmation input into scripts with earlier SSH calls can silently fail

A script that prompts for interactive confirmation (e.g. `echo "y" | script.sh`) can have that input silently consumed by an earlier `ssh` subprocess in the same script, if that subprocess shares the same stdin pipe — the confirmation prompt then never receives its answer and the script aborts as if declined, with no clear error pointing at the real cause. Fix: redirect `</dev/null` on any SSH calls that happen before an interactive prompt, so they can't consume input meant for later in the script.

## Backup Quota
 
Pressable limits on-demand backups to 3 filesystem + 3 database per site. They auto-expire (30 days for the newest, 7 days for older ones once a newer one exists), but during active sync work it's easy to hit the cap mid-session. If a sync workflow becomes routine, it's worth checking/clearing old on-demand backups proactively rather than hitting the limit mid-operation.
 
## Open Items / Future Improvements
 
- No scriptable Cloudflare cache purge currently exists (checked: not in the Pressable MCP tool list, no `wp cloudflare`/`wp nginx` CLI plugin installed). Cache purges after a production deploy currently rely on Cloudflare picking up the new `?ver=` query string on its own, which has worked so far but isn't a guaranteed mechanism.
- Dev now has an uploads-only sync script: `scripts/sync-uploads-push-dev.sh` (on `master`) pushes local Studio's `wp-content/uploads` to dev with `lftp mirror --reverse --delete --only-newer`, after a confirmation prompt. Typical flow: refresh local uploads from production with `sync-pull-production.sh`, then push to dev. Stage still has no uploads sync script.
 