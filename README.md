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

## Section 3: Working with Remote Repositories

### 3.1 Connecting to GitHub

**Command to add a remote repository:**
```bash
git remote add origin https://github.com/Ap13ayush/FTTEU03-MU03-Introduction-to-Git-and-GitHub.git
```

**How to check if remote repository is linked successfully:**
```bash
git remote -v                    # Show all remotes
git remote show origin           # Detailed remote info
```

### 3.2 Pushing Changes

**Commands used:**
```bash
git push -u origin main          # First push with upstream
git push                         # Subsequent pushes
```

**Branch pushed to remote repository:**
- The `main` branch was pushed to the remote repository
- `-u` flag sets upstream tracking for future pushes

**How to view changes in GitHub repository:**
- Visit the repository URL in web browser
- Check commit history, files, and branches
- View README.md rendering on GitHub

## Section 8: Creating Public and Private Repositories

### 8.1 Public Repository

**Who can access a public repository:**
- Anyone on the internet
- All GitHub users
- Search engines can index the content
- No GitHub account required to view

**How to clone a public repository:**
```bash
git clone https://github.com/username/repo-name.git
git clone git@github.com:username/repo-name.git  # SSH
```

### 8.2 Private Repository

**Who can access a private repository:**
- Only the repository owner
- Explicitly invited collaborators
- Organization members (if applicable)
- Requires authentication to access

**How to share access to a private repository:**
- Go to repository Settings → Manage access
- Click "Invite a collaborator"
- Enter username or email
- Choose permission level (Read, Write, Admin)

## Section 9: Resolving Common Issues

### 9.1 Recovering Lost Changes

**What git commit -a does:**
```bash
git commit -a -m "message"
```
- Stages all tracked files that have modifications
- Does NOT stage untracked files
- Commits in a single command
- Equivalent to: `git add -u && git commit`

**Why verify staged changes before committing:**
- Ensure only intended changes are included
- Avoid committing debugging code or secrets
- Maintain clean, logical commit history
- Prevent accidental inclusion of temporary files

### 9.2 Undoing the Last Commit

**Command used:**
```bash
git reset --soft HEAD~1
```

**Difference between git reset options:**
- `--soft`: Keeps changes staged and in working directory
- `--mixed` (default): Keeps changes in working directory, unstages them
- `--hard`: Completely removes changes (DESTRUCTIVE)

**When to use --soft instead of --hard:**
- Want to modify the commit message
- Need to add more changes to the commit
- Want to split one commit into multiple commits
- Safe option that preserves your work

## Section 10: Practice Collaboration

### 10.1 Collaborating on Shared Repository

**Purpose of forking a repository:**
- Create personal copy of someone else's repository
- Make changes without affecting original
- Propose changes through pull requests
- Learn from and experiment with existing code

**Steps to create and merge a pull request:**
1. Fork the repository
2. Clone your fork locally
3. Create a feature branch
4. Make changes and commit
5. Push changes to your fork
6. Create pull request on GitHub
7. Code review and discussion
8. Merge pull request

### 10.2 Pulling Changes

**Command used:**
```bash
git pull origin main
```

**What happens if local branch has diverged:**
- Git attempts to merge automatically
- If successful, creates a merge commit
- If conflicts exist, merge stops and requires resolution
- May result in a "merge conflict" state

**How to resolve conflicts during pull:**
1. Git marks conflicted files
2. Open files and resolve conflicts manually
3. Remove conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
4. Stage resolved files: `git add <filename>`
5. Complete merge: `git commit`
6. Alternative: `git pull --rebase` for cleaner history

---

## Summary

This repository demonstrates all fundamental Git and GitHub concepts including:
- Repository initialization and configuration
- File tracking, staging, and committing
- Branching and merging strategies
- Remote repository management
- Status checking and history viewing
- Change management and conflict resolution
- Collaboration workflows and best practices

**Total Commits Created:** 6
**Branches Demonstrated:** main, feature-branching
**Key Git Commands Covered:** 25+

*All exercises completed successfully! 🎉*
