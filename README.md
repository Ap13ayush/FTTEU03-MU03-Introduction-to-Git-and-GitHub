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

## Section 2: Making Your First Commit

### 2.1 Tracking Files

**Commands used to stage and commit the file:**
```bash
git add README.md
git commit -m "Initial commit: Add README with Git fundamentals documentation"
```

**Difference between staging and committing:**
- **Staging**: Prepares files for commit by adding them to the staging area (index)
- **Committing**: Saves the staged changes to the local repository with a commit message

### 2.2 Modifying Files

**How to check repository status after modifying files:**
```bash
git status
```

**Writing meaningful commit messages:**
- Use present tense ("Add feature" not "Added feature")
- Keep first line under 50 characters
- Use imperative mood
- Be descriptive but concise
- Example: "Add user authentication system"

## Section 5: Basic Branching

### 5.1 Creating a Branch

**Commands used:**
```bash
git branch feature-branching
git checkout feature-branching
```

**Purpose of creating branches in Git:**
- Isolate feature development from main codebase
- Enable parallel development
- Allow experimentation without affecting stable code
- Facilitate code review and collaboration

**How to list all branches in a repository:**
```bash
git branch --list
git branch -a  # includes remote branches
```

### 5.2 Merging Branches

**Command to merge branches:**
```bash
git checkout main
git merge feature-branching
```

**What happens if there are no conflicts during merge:**
- Git performs a "fast-forward" merge if possible
- Changes are automatically integrated
- No merge commit is created for fast-forward merges
- Working directory is updated with merged changes

## Section 6: Git Status and Logs

### 6.1 Checking Repository Status

**Command used:**
```bash
git status
```

**Information displayed by git status:**
- Current branch name
- Staging area status (files ready to commit)
- Working directory status (modified files)
- Untracked files
- Ahead/behind status compared to remote branch

**How to identify untracked files:**
- Listed under "Untracked files:" section in `git status`
- Shown in red color (if color is enabled)
- Files that Git is not currently tracking

### 6.2 Viewing Commit History

**Commands used:**
```bash
git log                    # Detailed commit history
git log --oneline         # Concise one-line format
git log --graph           # Visual branch representation
git log -n 5              # Show last 5 commits
```

**Details shown in commit history:**
- Commit hash (SHA-1)
- Author name and email
- Commit timestamp
- Commit message
- Branch information

**Concise version of commit history:**
- Use `git log --oneline` for short format
- Shows abbreviated hash and commit message only
- Example: `a7424ad Add Section 5: Basic Branching documentation`

## Section 7: Staging and Unstaging

### 7.1 Unstaging Changes

**Commands used:**
```bash
git add test-file.txt      # Stage the file
git reset test-file.txt    # Unstage the file
```

**Command to unstage files:**
- `git reset <filename>` - Unstage specific file
- `git reset` - Unstage all staged files
- `git restore --staged <filename>` - Modern alternative

**How to verify file is no longer staged:**
```bash
git status
```
- File moves from "Changes to be committed" section
- Back to "Untracked files" or "Changes not staged for commit"

### 7.2 Discarding Changes

**Command used:**
```bash
git checkout -- <filename>
# Or modern alternative:
git restore <filename>
```

**What happens when using git checkout to discard changes:**
- Reverts file to last committed state
- All local modifications are permanently lost
- File contents are restored from HEAD commit

**Can this command be undone:**
- **NO** - This command cannot be undone
- Local changes are permanently lost
- Always ensure you don't need the changes before discarding
- Consider stashing (`git stash`) instead if you might need changes later

---

*This README will be updated as we progress through each section of the exercises.*
