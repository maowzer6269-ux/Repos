# Basic Git Commands Guide

Git is a distributed version control system that allows you to track changes in your code and collaborate with other developers. This guide covers the most essential Git commands to get you started.

---

## Table of Contents

1. [git init](#git-init)
2. [git clone](#git-clone)
3. [git status](#git-status)
4. [git add](#git-add)
5. [git commit](#git-commit)
6. [git push](#git-push)
7. [git pull](#git-pull)

---

## git init

### What it does
`git init` initializes a new Git repository in the current directory. It creates a hidden `.git` folder that contains all the version control information.

### When to use it
- When you want to start version control on an existing local project
- When creating a new project from scratch locally

### Syntax
```bash
git init
```

### Example
```bash
# Navigate to your project directory
cd my-project

# Initialize Git repository
git init

# Output:
# Initialized empty Git repository in /path/to/my-project/.git/
```

### What happens
- A `.git` directory is created in your project folder
- Git is now tracking this directory
- You can now use other Git commands

---

## git clone

### What it does
`git clone` creates a local copy of a remote repository on your computer. It downloads all the files, commit history, and branches.

### When to use it
- When you want to work on an existing project hosted on GitHub, GitLab, or another Git server
- When you want to contribute to an open-source project

### Syntax
```bash
git clone <repository-url>
git clone <repository-url> <directory-name>  # Clone into a specific directory
```

### Example
```bash
# Clone a repository with the default folder name
git clone https://github.com/maowzer6269-ux/Repos.git

# Clone into a specific directory
git clone https://github.com/maowzer6269-ux/Repos.git my-local-folder

# Output:
# Cloning into 'Repos'...
# remote: Counting objects: 100% (150/150), done.
# remote: Compressing objects: 100% (120/120), done.
# Receiving objects: 100% (150/150), 45 KiB | 2.50 MiB/s, done.
# Resolving deltas: 100% (50/50), done.
```

### What happens
- A new directory is created with the repository name
- All files and commit history are downloaded
- Your local repository is automatically connected to the remote repository
- You can start working on the code immediately

---

## git status

### What it does
`git status` shows the current state of your repository. It displays which files have been modified, staged, or are untracked.

### When to use it
- Before making a commit to see what changes exist
- To check if your working directory is clean
- To see which files need to be added or committed

### Syntax
```bash
git status
```

### Example
```bash
# Check repository status
git status

# Output:
# On branch main
# Your branch is up to date with 'origin/main'.
#
# Changes not staged for commit:
#   (use "git add <file>..." to stage)
#     modified:   README.md
#     modified:   src/app.js
#
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#     .env
#     config.json
#
# nothing added to commit but untracked files present (tracking with "git add")
```

### Understanding the output
- **Modified**: Files that have been changed but not staged
- **Staged**: Files ready to be committed
- **Untracked**: New files that Git hasn't tracked yet

---

## git add

### What it does
`git add` stages files for commit. It tells Git to include specific changes in the next commit.

### When to use it
- After making changes to files that you want to commit
- To selectively stage only certain files

### Syntax
```bash
git add <filename>              # Add a specific file
git add .                       # Add all modified files
git add *.js                    # Add all files with .js extension
git add -A                      # Add all changes (new, modified, deleted)
```

### Example
```bash
# Stage a single file
git add README.md

# Stage all Python files
git add *.py

# Stage all changes in the current directory
git add .

# Stage all changes in the entire repository
git add -A

# Verify staging with git status
git status

# Output:
# On branch main
# Changes to be committed:
#   (use "git restore --staged <file>..." to unstage)
#     modified:   README.md
#     new file:   config.json
```

### Tips
- Use `git add .` to stage all changes quickly
- Use `git add <specific-file>` for more control over what gets committed
- Check `git status` after adding to verify your staging

---

## git commit

### What it does
`git commit` saves your staged changes to the repository with a descriptive message. Each commit creates a snapshot of your code at that moment.

### When to use it
- After staging files with `git add`
- When you've completed a feature or fixed a bug
- Regularly to maintain a clear commit history

### Syntax
```bash
git commit -m "Your commit message"          # Simple commit
git commit -m "Title" -m "Description"      # Commit with detailed message
git commit -am "Message"                     # Stage and commit all changes
```

### Example
```bash
# Commit staged changes with a message
git commit -m "Add user authentication feature"

# Output:
# [main a1b2c3d] Add user authentication feature
#  2 files changed, 45 insertions(+), 10 deletions(-)
#  create mode 100644 src/auth.js

# Commit with a detailed message
git commit -m "Fix login bug" -m "Fixed issue where users couldn't log in with special characters in passwords"

# Stage and commit all changes (skip git add)
git commit -am "Update documentation"
```

### Commit message best practices
- Be clear and descriptive
- Use the present tense ("Add feature" not "Added feature")
- Keep the first line under 50 characters
- Reference issue numbers when relevant: "Fix #123"
- Avoid vague messages like "fix stuff" or "update"

### Example of good commit messages
```
✅ Good:
- "Add login form validation"
- "Fix bug in user registration process"
- "Update README with installation instructions"
- "Refactor database queries for performance"

❌ Bad:
- "fix"
- "updates"
- "work in progress"
- "asdfgh"
```

---

## git push

### What it does
`git push` uploads your local commits to a remote repository (like GitHub). It sends your committed changes to the server so others can access them.

### When to use it
- After committing changes that you want to share
- When you're ready to make your work available to your team
- Before ending your work session

### Syntax
```bash
git push                                    # Push to default branch
git push origin <branch-name>              # Push to specific branch
git push origin main                       # Push to main branch
git push -u origin <branch-name>           # Push and set upstream branch
```

### Example
```bash
# Push commits to the main branch
git push origin main

# Output:
# Enumerating objects: 3, done.
# Counting objects: 100% (3/3), done.
# Delta compression using up to 8 threads.
# Compressing objects: 100% (2/2), done.
# Writing objects: 100% (3/3), 301 bytes | 301.00 KiB/s, done.
# Total 3 (delta 1), reused 0 (delta 0)
# remote: Resolving deltas: 100% (1/1), done.
# To https://github.com/maowzer6269-ux/Repos.git
#    a1b2c3d..e4f5g6h  main -> main

# Push a new branch and set it as upstream
git push -u origin feature/new-feature

# Output:
# Total 0 (delta 0), reused 0 (delta 0)
# remote: Create a pull request for 'feature/new-feature' on GitHub by visiting:
# remote:      https://github.com/maowzer6269-ux/Repos/pull/new/feature/new-feature
# To https://github.com/maowzer6269-ux/Repos.git
#  * [new branch]      feature/new-feature -> feature/new-feature
# Branch 'feature/new-feature' set up to track remote branch 'feature/new-feature' from 'origin'.
```

### Prerequisites
- You must have committed changes with `git commit`
- You must have push access to the remote repository
- Your local branch must be connected to a remote branch

---

## git pull

### What it does
`git pull` fetches updates from the remote repository and merges them into your local branch. It keeps your local code up to date with the latest changes from your team.

### When to use it
- At the start of your workday to get latest changes
- Before pushing your changes (to avoid conflicts)
- When collaborating with other developers

### Syntax
```bash
git pull                           # Pull from default remote/branch
git pull origin <branch-name>     # Pull from specific branch
git pull origin main              # Pull from main branch
```

### Example
```bash
# Pull latest changes from main branch
git pull origin main

# Output:
# remote: Enumerating objects: 5, done.
# remote: Counting objects: 100% (5/5), done.
# remote: Compressing objects: 100% (2/2), done.
# remote: Unpacking objects: 100% (3/3), done.
# Unpacking objects: 100% (3/3), done.
# From https://github.com/maowzer6269-ux/Repos
#    a1b2c3d..x1y2z3  main       -> origin/main
# Updating a1b2c3d..x1y2z3
# Fast-forward
#  src/app.js | 20 ++++++++++++++++++++
#  1 file changed, 20 insertions(+)

# Pull with no changes needed
git pull origin main

# Output:
# From https://github.com/maowzer6269-ux/Repos
#  * branch            main       -> FETCH_HEAD
# Already up to date.
```

### What happens
- Git fetches new commits from the remote repository
- Git merges those changes into your current branch
- Your local files are updated with the latest code
- If there are conflicts, you'll need to resolve them

### Handling merge conflicts
If changes conflict:
```bash
# Git will mark conflicted files
# Edit the files to resolve conflicts manually
# Then stage and commit the resolution
git add <resolved-files>
git commit -m "Resolve merge conflicts"
```

---

## Typical Git Workflow

Here's how these commands work together in a typical development workflow:

```bash
# 1. Clone the repository (first time only)
git clone https://github.com/maowzer6269-ux/Repos.git
cd Repos

# 2. Get latest changes from team
git pull origin main

# 3. Make changes to your files (editing in your text editor)
# ... make edits to files ...

# 4. Check what you've changed
git status

# 5. Stage your changes
git add .

# 6. Commit your changes
git commit -m "Implement user profile feature"

# 7. Push to remote repository
git push origin main

# 8. Next day, pull latest changes before working
git pull origin main
```

---

## Quick Reference

| Command | Purpose |
|---------|---------|
| `git init` | Initialize a new repository |
| `git clone <url>` | Copy a remote repository locally |
| `git status` | Show current state of repository |
| `git add <file>` | Stage files for commit |
| `git commit -m "msg"` | Save staged changes with a message |
| `git push` | Upload commits to remote repository |
| `git pull` | Download and merge remote changes |

---

## Tips for Success

1. **Commit often**: Make small, logical commits rather than one giant commit
2. **Write good messages**: Future you will appreciate clear commit messages
3. **Pull before push**: Always pull latest changes before pushing to avoid conflicts
4. **Check status frequently**: Use `git status` to stay aware of changes
5. **Verify before pushing**: Review your changes before pushing to the team repository
6. **Create branches**: Use branches for features to keep main stable

---

## Additional Resources

- [Git Official Documentation](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com)
- [Git Branching Model](https://git-scm.com/book/en/v2/Git-Branching-Branch-Management)
