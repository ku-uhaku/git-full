# Git Tutorial Guide

Complete step-by-step guide for Git fundamentals.

---

## Setting Up Git

### Install Git

Download and install Git from the official website for your operating system:
- **Windows:** https://git-scm.com/download/win
- **macOS:** `brew install git` or download from https://git-scm.com/download/mac
- **Linux:** `sudo apt-get install git` (Debian/Ubuntu) or `sudo yum install git` (Fedora)

### Configure Git

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## Git Commits to Commit

### Create Directory and Initial File

```bash
# Create work directory structure
mkdir -p work/hello
cd work/hello

# Create hello.sh with initial content
echo 'echo "Hello, World"' > hello.sh
```

### Initialize Git Repository

```bash
git init
```

### Check Status

```bash
git status
```

Output shows untracked file. Add and commit it:

```bash
git add hello.sh
git commit -m "Initial commit"
```

### Update hello.sh to Accept Arguments

```bash
# Change content
cat <<EOF > hello.sh
#!/bin/bash
echo "Hello, \$1"
EOF
```

### Stage and Commit Changes

```bash
git add hello.sh
git commit -m "Add parameter support"

# Verify working tree is clean
git status
```

### Add Comments and Default Value

```bash
# Modify hello.sh
cat <<EOF > hello.sh
#!/bin/bash
# Default is "World"
name=\${1:-"World"}
echo "Hello, \$name"
EOF
```

### Stage Changes Interactively

```bash
# Stage only the comment line (line 3)
git add -p hello.sh
```

When prompted:
- Press `s` to split the hunk
- Press `y` for the comment line (line 3)
- Press `n` for lines 4-5

### Commit the Comment

```bash
git commit -m "Add comment"
```

### Commit Remaining Changes

```bash
# Stage and commit lines 4-5
git add hello.sh
git commit -m "Add default value"
```

---

## History

### Show History

```bash
git log
```

### One-Line History

```bash
git log --oneline
```

### Controlled Entries

```bash
# Last 2 entries
git log -n 2

# Commits within last 5 minutes
git log --since="5 minutes ago"
```

### Personalized Format

```bash
git log --pretty=format:'* %h %ad | %s%d [%an]' --date=short
```

---

## Check it Out

### Restore First Snapshot

```bash
# Checkout first commit
git checkout $(git rev-list --max-parents=0 HEAD)

# Print content
cat hello.sh
```

### Restore Second Recent Snapshot

```bash
# Checkout second most recent
git checkout HEAD~1

# Print content
cat hello.sh
```

### Return to Latest Version

```bash
# Return to main branch
git checkout main
```

---

## TAG Me

### Tag Current Version

```bash
git tag v1
```

### Tag Previous Version

```bash
git tag v1-beta HEAD~1
```

### Navigate Between Tagged Versions

```bash
# Move to v1-beta
git checkout v1-beta

# Move to v1
git checkout v1
```

### List All Tags

```bash
git tag
```

---

## Changed Your Mind?

### Reverting Changes (Unstaged)

```bash
# Modify file with unwanted comment
cat <<EOL > hello.sh
#!/bin/bash
# This is a bad comment. We want to revert it.
name=\${1:-"World"}
echo "Hello, \$name"
EOL

# Revert to original state
git checkout -- hello.sh
```

### Staging and Cleaning

```bash
# Introduce unwanted changes
cat <<EOL > hello.sh
#!/bin/bash
# This is an unwanted but staged comment
name=\${1:-"World"}
echo "Hello, \$name"
EOL

# Stage the changes
git add hello.sh

# Clean staging area
git reset HEAD hello.sh

# Discard changes
git checkout -- hello.sh
```

### Committing and Reverting

```bash
# Add unwanted changes
cat <<EOL > hello.sh
#!/bin/bash
# This is an unwanted but committed change
name=\${1:-"World"}
echo "Hello, \$name"
EOL

# Stage and commit
git add hello.sh
git commit -m "Unwanted commit"

# Revert the commit
git revert HEAD --no-edit
```

### Tagging and Removing Commits

```bash
# Tag current commit as oops
git tag oops

# Remove commits after v1
git reset --hard v1

# Verify HEAD points to v1
git log --oneline
```

### Displaying Logs with Deleted Commits

```bash
# Show reflog with deleted commits
git reflog
```

The commit tagged `oops` will be visible in the reflog.

### Cleaning Unreferenced Commits

```bash
# Expire reflog entries
git reflog expire --expire=now --all

# Garbage collect
git gc --prune=now

# Verify deleted commits are gone
git reflog
```

### Author Information

```bash
# Add author comment
cat <<EOL > hello.sh
#!/bin/bash
# Default is World
# Author: Jim Weirich
name=\${1:-"World"}
echo "Hello, \$name"
EOL

git add hello.sh
git commit -m "Add author comment"
```

### Update Last Commit (Amend)

```bash
# Add email to author comment
cat <<EOL > hello.sh
#!/bin/bash
# Default is World
# Author: Jim Weirich (jim@example.com)
name=\${1:-"World"}
echo "Hello, \$name"
EOL

# Amend last commit
git add hello.sh
git commit --amend --no-edit
```

---

## Move It

### Move hello.sh to lib/

```bash
# Create lib directory and move file
mkdir lib
git mv hello.sh lib/hello.sh
git commit -m "Move hello.sh to lib"
```

### Create Makefile

```bash
# Create Makefile in root directory
cat <<EOL > Makefile
TARGET="lib/hello.sh"
run:
	bash \${TARGET}
EOL

git add Makefile
git commit -m "Add Makefile"
```

---

## Blobs, Trees and Commits

### Explore .git/ Directory

```bash
# Navigate and list contents
ls -la .git/

# Key components:
# objects/  - Git objects (blobs, trees, commits)
# config    - Repository configuration
# refs/     - References (branches, tags)
# HEAD      - Current branch pointer
```

**Purpose of each:**
- **objects/**: Stores all content (files, directories, commits) as objects
- **config**: Repository settings and configurations
- **refs/**: Branch and tag references
- **HEAD**: Points to current branch or commit

### Find Latest Object Hash

```bash
# Get latest commit hash
git log -1 --pretty=format:%H

# Show object type
git cat-file -t HEAD

# Show object content
git cat-file -p HEAD
```

### Dump Directory Tree

```bash
# Dump tree referenced by commit
git ls-tree HEAD

# Dump lib/ directory contents
git ls-tree HEAD lib/

# Show hello.sh file content
git cat-file -p HEAD:lib/hello.sh
```

---

## Branching

### Create and Switch to New Branch

```bash
# Create and checkout greet branch
git checkout -b greet
```

### Create greeter.sh

```bash
# Create greeter.sh in lib/
cat <<EOL > lib/greeter.sh
#!/bin/bash

Greeter() {
    who="\$1"
    echo "Hello, \$who"
}
EOL

git add lib/greeter.sh
git commit -m "Add greeter function"
```

### Update lib/hello.sh

```bash
cat <<EOL > lib/hello.sh
#!/bin/bash

source lib/greeter.sh

name="\$1"
if [ -z "\$name" ]; then
    name="World"
fi

Greeter "\$name"
EOL

git add lib/hello.sh
git commit -m "Update hello.sh to use greeter"
```

### Update Makefile

```bash
cat <<EOL > Makefile
# Ensure it runs the updated lib/hello.sh file
TARGET="lib/hello.sh"
run:
	bash \${TARGET}
EOL

git add Makefile
git commit -m "Update Makefile comment"
```

### Switch to Main and Compare

```bash
# Switch to main
git checkout main

# Compare branches
git diff main greet -- Makefile
git diff main greet -- lib/hello.sh
git diff main greet -- lib/greeter.sh
```

### Create README.md

```bash
cat <<EOL > README.md
This is the Hello World example from the git project.
EOL

git add README.md
git commit -m "Add README"
```

### Draw Commit Tree

```bash
# Visual commit tree with all branches
git log --graph --all --oneline --decorate
```

---

## Conflicts, Merging and Rebasing

### Merge Main into Greet

```bash
# Switch to greet branch
git checkout greet

# Merge main into greet (no conflict yet)
git merge main
```

### Create Conflict on Main

```bash
# Switch to main branch
git checkout main

# Modify lib/hello.sh
cat <<EOL > lib/hello.sh
#!/bin/bash

echo "What's your name"
read my_name

echo "Hello, \$my_name"
EOL

git add lib/hello.sh
git commit -m "Add interactive mode"
```

### Merge Main into Greet (Conflict)

```bash
# Switch to greet
git checkout greet

# Attempt merge - creates conflict
git merge main
```

**Conflict occurs!** Resolve manually:

```bash
# Accept changes from main branch
# Edit lib/hello.sh to keep main's version

# After resolving
git add lib/hello.sh
git commit -m "Merge main into greet"
```

### Rebase Greet Branch

```bash
# Go back before the merge
git reset --hard HEAD~1

# Rebase greet on top of main
git rebase main
```

If conflicts occur during rebase:

```bash
# Resolve conflicts, then
git add lib/hello.sh
git rebase --continue
```

### Merge Greet into Main

```bash
# Switch to main
git checkout main

# Merge greet into main
git merge greet
```

### Understanding Fast-Forwarding and Differences

**Fast-Forward Merge:**
- Occurs when target branch hasn't diverged from source branch
- Git simply moves the branch pointer forward
- No merge commit created
- Linear history maintained

**Merge vs Rebase:**

**Merge:**
- Creates a merge commit
- Preserves complete history
- Shows when branches were merged
- Non-linear history
- Command: `git merge <branch>`

**Rebase:**
- Replays commits on top of another branch
- Creates linear history
- Rewrites commit history
- Cleaner, straight-line history
- Command: `git rebase <branch>`

**When to use:**
- **Merge**: Public branches, preserving history
- **Rebase**: Private branches, cleaning up before merge

---

## Local and Remote Repositories

### Clone Repository

```bash
# Navigate to work directory
cd work

# Clone hello repository
git clone hello cloned_hello
```

### Show Logs for Cloned Repository

```bash
cd cloned_hello
git log --oneline
```

### Display Remote Repository Information

```bash
# Show remote name
git remote

# Show detailed remote information
git remote show origin
```

### List All Branches

```bash
# List all local and remote branches
git branch -a
```

### Update Original Repository

```bash
# Navigate to original repository
cd ../hello

# Update README.md
cat <<EOL > README.md
This is the Hello World example from the git project.
(changed in the original)
EOL

git add README.md
git commit -m "Update README in original"
```

### Fetch Changes in Cloned Repository

```bash
# Navigate to cloned repository
cd ../cloned_hello

# Fetch changes from remote
git fetch origin

# Display logs including fetched commits
git log --all --oneline
```

### Merge Remote Changes

```bash
# Merge remote main into local main
git merge origin/main
```

### Add Local Greet Branch Tracking Remote

```bash
# Create local greet branch tracking origin/greet
git checkout -b greet origin/greet
```

### Add Remote and Push Branches

```bash
# Add remote (example: shared bare repo)
git remote add shared ../hello.git

# Push main branch
git push shared main

# Push greet branch
git push shared greet
```

### Audit Question Answer

**Question:** What is the single git command equivalent to fetch + merge?

**Answer:** `git pull`

```bash
# Instead of:
# git fetch origin
# git merge origin/main

# Use:
    git pull origin main
```

---

## Bare Repositories

### What is a Bare Repository?

A **bare repository** is a Git repository that:
- Contains **only** Git data (no working directory)
- Has no files checked out
- Cannot be used to edit files directly
- Used as a central repository for collaboration

**Why needed?**
- Acts as central shared repository
- Prevents conflicts from working directory changes
- Standard for remote repositories (like GitHub)
- Enables multiple developers to push/pull

### Create Bare Repository

```bash
# Navigate to work directory
cd work

# Create bare repository from hello
git clone --bare hello hello.git
```

### Add Bare Repository as Remote

```bash
# Navigate to original repository
cd hello

# Add bare repo as remote
git remote add shared ../hello.git
```

### Update and Push to Shared Repository

```bash
# Update README.md
cat <<EOL > README.md
This is the Hello World example from the git project.
(Changed in the original and pushed to shared)
EOL

git add README.md
git commit -m "Update README for shared repo"

# Push to shared repository
git push shared main
git push shared greet
```

### Pull Changes in Cloned Repository

```bash
# Navigate to cloned repository
cd ../cloned_hello

# Add shared remote
git remote add shared ../hello.git

# Pull changes from shared
git pull shared main
```

---