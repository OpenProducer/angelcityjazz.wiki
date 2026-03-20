# Overview

This document describes the development architecture and workflow used for the Angel City Jazz WordPress codebase.

The goals of this workflow are:

• Maintain a clean and predictable deployment pipeline  
• Separate **local development artifacts** from production code  
• Ensure reliable **Pressable deployments**  
• Support safe development of **Newspack themes and custom code**  
• Keep the Git repository focused on deployable code only  

# Repository Architecture

Primary repository

https://github.com/OpenProducer/angelcityjazz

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

# WordPress Structure

Repository layout

```
angelcityjazz
├── wp-content
│   ├── plugins
│   └── themes
│       ├── newspack-theme
│       ├── newspack-angelcity-2025
│       └── (local dev themes ignored)
├── scripts
│   └── local
│       └── link-studio-code.sh
├── docs
├── .gitignore
├── .deployignore
└── .githooks
```

Directory responsibilities

| Directory | Purpose |
|---|---|
| wp-content/plugins | Plugin code tracked in Git (not used for local runtime updates) |
| wp-content/themes | Newspack parent and child themes |
| scripts/local | Local environment setup scripts (symlink automation) |
| docs | Internal documentation (e.g. known issues) |
| .githooks | Local Git automation scripts (not deployed) |
| .gitignore | Prevent local artifacts entering Git |
| .deployignore | Prevent files from deploying to Pressable |

# Development Environments

## Local Development (Studio)

Primary development occurs inside a local WordPress instance.

Studio path

```
/Users/gusaustin/Dev/local/wordpress/studio/angelcityjazz
```

### Key concept

Studio is **NOT the source of truth**.

Instead:

• WordPress runs in Studio  
• Themes and MU plugins are **symlinked from the repository**  
• Plugins are **managed locally as normal directories (no symlinks)**  
• All code changes happen in the repository  

### Rule

**Never edit theme or MU plugin code directly inside the Studio directory.**

## Symlink Architecture (Critical)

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

Example

```
/Studio/.../themes/newspack-theme
→ /Dev/projects/angelcityjazz/wp-content/themes/newspack-theme
```

### Important

Plugins are **NOT symlinked**.

```
Studio wp-content/plugins/ = real directories (local runtime)
```

### Benefits

• Single source of truth for theme and custom code  
• No duplication for actively developed code  
• Avoids WordPress overwriting symlinks during plugin updates  
• Clean separation of runtime vs code  

# Plugin Management Strategy

Newspack and third-party plugins are **not managed locally via symlinks**.

Instead:

• Plugins are updated on the Pressable dev environment:  
  https://dev-angelcityjazz.mystagingwebsite.com/wp-admin/plugins.php  

• Local Studio environments use standard plugin directories and do not attempt to mirror plugin versions  

• Production updates are performed via Pressable Data Transfer (dev → live)  

### Rationale

WordPress replaces plugin directories during updates, which breaks symlinks.

Managing plugins on Pressable avoids:

• broken symlinks  
• inconsistent local environments  
• Git noise from plugin updates  

# Local Environment Setup

## 1. Clone the repository

```
cd /Users/gusaustin/Dev/projects

git clone git@github.com:OpenProducer/angelcityjazz.git
```

## 2. Ensure Studio site exists

```
/Users/gusaustin/Dev/local/wordpress/studio/angelcityjazz
```

## 3. Run symlink setup script

From the repository:

```
cd /Users/gusaustin/Dev/projects/angelcityjazz

bash scripts/local/link-studio-code.sh
```

## 4. Expected behavior

First run:

• Existing Studio theme directories are backed up  
• Symlinks are created for themes and MU plugin  
• Plugins are left untouched  

Example:

```
newspack-theme.bak-20260319172033
newspack-theme -> /Dev/projects/.../newspack-theme
```

Subsequent runs:

```
Already linked...
Plugins intentionally unmanaged locally
Done.
```

## 5. Verification

### Themes

```
ls -l /Users/gusaustin/Dev/local/wordpress/studio/angelcityjazz/wp-content/themes
```

Expected:

```
newspack-theme -> /Users/gusaustin/Dev/projects/angelcityjazz/...
newspack-angelcity-2025 -> /Users/gusaustin/Dev/projects/angelcityjazz/...
```

### Plugins

```
ls -l /Users/gusaustin/Dev/local/wordpress/studio/angelcityjazz/wp-content/plugins
```

Expected:

```
newspack-* (normal directories, NOT symlinks)
```

## 6. Live edit test

Edit a file in the repository:

```
/Dev/projects/angelcityjazz/wp-content/themes/newspack-angelcity-2025/style.css
```

Refresh Studio → changes should appear immediately.

# Repository Working Copy

Git working copy

```
/Users/gusaustin/Dev/projects/angelcityjazz
```

All code changes are committed and pushed from this location.

**Never edit theme or MU plugin code directly inside Studio.**

# Theme Architecture

## Standard Newspack Theme Structure

```
wp-content/themes/newspack-*
```

Examples

```
newspack-theme
newspack-angelcity-2025
```

Parent theme

```
newspack-theme
```

Child themes extend the parent theme.

# Local Development Themes

Example

```
newspack-angelcity-2025-1.0.0
```

Ignored in Git and deployment.

.gitignore

```
.githooks/
.DS_Store
wp-content/themes/newspack-angelcity-2025-1.0.0/
```

.deployignore

```
wp-content/themes/newspack-angelcity-2025-1.0.0/
```

# Deployment Architecture

Production hosting

Pressable

Deployment branch

```
pressable-deploy
```

### Branch policy

• `main` (or equivalent) = source / development history  
• `pressable-deploy` = production deployment branch  

Pressable deploys directly from `pressable-deploy`.

## Deployment flow

```
Local Dev (Repo)
       ↓
Symlink → Studio (testing themes)
       ↓
Git Commit
       ↓
Push to pressable-deploy
       ↓
Pressable deploy (themes / code)
       ↓
Plugin updates handled via Pressable dev + Data Transfer
```

### Rule

Only **tested, production-ready code** should be pushed to `pressable-deploy`.

# Development Workflow

## Standard Development Cycle

### Theme / Code Changes

1. Edit code in repository  
2. Refresh Studio (symlinked environment)  
3. Verify functionality  
4. Commit changes  
5. Push to GitHub  
6. Deploy via Pressable  

### Plugin Updates

1. Update plugins on Pressable dev  
2. Test on dev environment  
3. Promote via Data Transfer to production  

Example

```
cd /Users/gusaustin/Dev/projects/angelcityjazz

git add .
git commit -m "Update theme styles"
git push
```

# Repository Hygiene

## Remove macOS metadata

```
find . -name ".DS_Store" -print -delete
```

Ensure `.gitignore` includes

```
.DS_Store
```

# Git Hooks

Location

```
.githooks
```

Used for

• commit validation  
• local automation  
• deployment safeguards  

# Verification Procedures

```
git status
```

Expected

```
nothing to commit, working tree clean
```

# Known Local Issues

## Case-sensitive font collision (macOS)

```
wp-content/fonts/kanit/
```

Two files differ only by case and may conflict on macOS.

Documented in:

```
docs/local-known-issues.md
```

# Commit Best Practices

Examples

```
Update WooCommerce styling
Fix event archive layout
Improve mobile navigation
Adjust festival branding styles
```

Avoid committing

• local backups (`*.bak-*`)  
• OS files  
• experimental themes  

# Future Improvements

• Add reset/cleanup script for Studio  
• Automate validation checks  
• CI for theme testing  
• Resolve font case-collision in repo  
• Optional: evaluate selective plugin version tracking strategy  

# Summary

This architecture ensures

• repository-driven theme development  
• plugins managed safely via Pressable environments  
• clean separation of runtime vs code  
• safe and fast local iteration via symlinks (themes only)  
• reliable deployments to Pressable  

The repository remains the **single source of truth for code**, while Studio provides a flexible local runtime, and Pressable manages plugin lifecycle and production promotion.