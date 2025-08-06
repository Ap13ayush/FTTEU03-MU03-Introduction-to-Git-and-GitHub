# FTTEU03-MU03: Introduction to Git and GitHub

This repository demonstrates practical implementation of Git and GitHub concepts through hands-on exercises.

## Table of Contents

1. [Section 1: Setting Up Git](#section-1-setting-up-git)
2. [Section 2: Making Your First Commit](#section-2-making-your-first-commit)
3. [Section 3: Working with Remote Repositories](#section-3-working-with-remote-repositories)
4. [Section 5: Basic Branching](#section-5-basic-branching)
5. [Section 6: Git Status and Logs](#section-6-git-status-and-logs)
6. [Section 7: Staging and Unstaging](#section-7-staging-and-unstaging)
7. [Section 8: Creating Public and Private Repositories](#section-8-creating-public-and-private-repositories)
8. [Section 9: Resolving Common Issues](#section-9-resolving-common-issues)
9. [Section 10: Practice Collaboration](#section-10-practice-collaboration)

## Section 1: Setting Up Git

### 1.1 Git Installation & Configuration

**Commands used to set up username and email:**
```bash
git config --global user.name "Ayush patel"
git config --global user.email "lovebygod01@gmail.com"
```

**Where to check Git configuration settings:**
```bash
git config --list --global
git config --global user.name
git config --global user.email
```

### 1.2 Repository Initialization

**Command to initialize the repository:**
```bash
git init
git branch -m main  # Rename default branch to main
```

**What the .git folder contains:**
- `objects/`: Git object database (commits, trees, blobs)
- `refs/`: Branch and tag references
- `HEAD`: Current branch reference
- `config`: Repository-specific configuration
- `index`: Staging area information
- `hooks/`: Git hook scripts

---

*This README will be updated as we progress through each section of the exercises.*
