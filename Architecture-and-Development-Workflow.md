# Overview

This document describes the development architecture and workflow used for the Angel City Jazz WordPress codebase.

The goals of this workflow are:

• Maintain a clean and predictable deployment pipeline  
• Separate **local development artifacts** from production code  
• Ensure reliable **Pressable deployments**  
• Support safe development of **Newspack themes and plugins**  
• Keep the Git repository focused on deployable code only

---

# Repository Architecture

Primary repository

https://github.com/OpenProducer/angelcityjazz

Local repository path

```
/Users/gusaustin/Sites/Github/angelcityjazz
```

Local Studio environment

```
/Users/gusaustin/Studio/angelcityjazz
```

The Git repository acts as the **source of truth for deployable code**.

The Studio environment runs WordPress locally using the repository files.

---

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
├── .gitignore
├── .deployignore
└── .githooks
```

Directory responsibilities

| Directory | Purpose |
|---|---|
| wp-content/plugins | WordPress plugins tracked in Git |
| wp-content/themes | Newspack parent and child themes |
| .githooks | Local Git automation scripts (not deployed) |
| .gitignore | Prevent local artifacts entering Git |
| .deployignore | Prevent files from deploying to Pressable |

---

# Development Environments

## Local Development (Studio)

Primary development occurs inside a local WordPress instance.

Example path

```
/Users/gusaustin/Studio/angelcityjazz
```

Studio runs the site using the Git repository as the codebase.

This allows safe development without affecting production.

Typical workflow:

1. Launch the site inside Studio.
2. Make code changes in the repository directory.
3. Refresh the local site to test changes.

Local development should always be completed and tested in Studio before committing code.

---

## Local Environment Setup

If setting up a new development environment:

1. Clone the repository

```
git clone git@github.com:OpenProducer/angelcityjazz.git
```

2. Place the repository in

```
/Users/<username>/Sites/Github/
```

3. Configure Studio to use the repository directory as the WordPress site root.

Example structure

```
Studio
└── angelcityjazz
    └── wp-content
        ├── plugins
        └── themes
```

Once connected, Studio will run WordPress using the repository codebase.

---

## Repository Working Copy

Git working copy

```
/Users/gusaustin/Sites/Github/angelcityjazz
```

All code changes are committed and pushed from this location.

---

# Theme Architecture

## Standard Newspack Theme Structure

Newspack themes follow the convention:

```
wp-content/themes/newspack-*
```

Examples

```
newspack-theme
newspack-angelcity-2025
```

The parent theme is:

```
newspack-theme
```

Child themes extend the parent theme.

---

# Local Development Themes

Some themes are used only for development or testing.

Example

```
newspack-angelcity-2025-1.0.0
```

These themes are intentionally excluded from Git and deployment.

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

This allows experimentation without polluting the repository or deploy pipeline.

---

# Deployment Architecture

Production hosting

Pressable

Deployment branch

```
pressable-deploy
```

Pressable automatically deploys changes pushed to this branch.

Only **tested and production-ready code** should be pushed here.

Deployment flow

```
Local Development
       ↓
Git Commit
       ↓
Push to pressable-deploy
       ↓
Pressable automatic deploy
```

Pressable then updates the production site using the contents of the repository.

---

# Development Workflow

## Standard Development Cycle

1. Edit code locally
2. Test changes in Studio
3. Commit changes to Git
4. Push to GitHub
5. Pressable deploys automatically

Example

```
cd ~/Sites/Github/angelcityjazz

git add .
git commit -m "Update theme styles"
git push
```

All changes should be verified locally before pushing.

---

# Repository Hygiene

## Removing macOS Metadata Files

macOS generates `.DS_Store` files which must never be committed.

Clean them using

```
find . -name ".DS_Store" -print -delete
```

Ensure `.gitignore` includes

```
.DS_Store
```

---

# Git Hooks

Local Git automation scripts are stored in

```
.githooks
```

These may include

• commit message checks  
• local development helpers  
• deployment safety checks  

This directory is intentionally ignored by Git.

---

# Verification Procedures

To verify repository integrity

```
git status
```

Expected result

```
On branch pressable-deploy
Your branch is up to date with 'origin/pressable-deploy'.

nothing to commit, working tree clean
```

This indicates the repository is clean and synchronized.

---

# Commit Best Practices

Use clear commit messages.

Examples

```
Update WooCommerce styling
Fix event archive layout
Improve mobile navigation
Adjust festival branding styles
```

Avoid committing

• temporary files  
• development-only themes  
• OS-generated files  

---

# Dependency Warnings

GitHub may report vulnerabilities originating from vendor libraries within plugins.

Example

```
vendor/googleads/googleads-php-lib
```

These dependencies are maintained by the plugin authors and typically do not require direct action unless maintaining the plugin itself.

---

# Future Improvements

Potential improvements to this architecture include

• centralized Newspack theme development with symlinks  
• automated repository validation checks  
• CI testing for theme changes  
• dependency scanning and update automation  

---

# Summary

This architecture ensures

• predictable deployments  
• safe theme and plugin development  
• a clean Git repository  
• separation of local experimentation from production code

The repository remains the authoritative source for production deployments while allowing flexible local development.