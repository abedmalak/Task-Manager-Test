# Git Repository Setup - Complete! ✅

## What We've Done

### 1. Created Two Git Repositories

#### **Tasks Repository** (Parent)
- **Location:** `C:\Users\User\OneDrive\Downloads\Uni\Project - Software Validation\Tasks`
- **Branch:** main
- **Status:** ✅ All changes committed

#### **flask-todo-app Repository** (Subproject)
- **Location:** `C:\Users\User\OneDrive\Downloads\Uni\Project - Software Validation\Tasks\flask-todo-app`
- **Branch:** master
- **Status:** ✅ All V&V work committed

---

## 📦 What's Been Committed

### In Tasks Repository:
```
✅ .gitignore (proper Python/testing exclusions)
✅ flask-todo-app/ (submodule reference)
✅ requirements_reference.md
```

**Latest Commit:**
```
df80549 Add V&V project with comprehensive test suite and documentation
```

### In flask-todo-app Repository:
```
✅ All V&V test files (tests/*.py)
✅ All documentation (8 guides)
✅ Test artifacts (coverage.xml, junit.xml, ui_after_add.png)
✅ Source code (app.py, domain_contracts.py, conftest.py, Makefile)
✅ HTML coverage report (htmlcov/)
✅ Updated .gitignore

❌ Excluded from git:
   .venv/ (virtual environment)
   .pytest_cache/ (test cache)
   .coverage (coverage data file)
   *.pyc (compiled Python)
   todo.db (test database)
```

**Latest Commit:**
```
02995ec Add comprehensive V&V documentation and submission guides
```

---

## 📊 Repository Status

### Check Status Anytime:

```bash
# Tasks repository
cd "C:\Users\User\OneDrive\Downloads\Uni\Project - Software Validation\Tasks"
git status

# flask-todo-app repository
cd flask-todo-app
git status
```

### View Commit History:

```bash
# Tasks repository
cd "C:\Users\User\OneDrive\Downloads\Uni\Project - Software Validation\Tasks"
git log --oneline --graph -10

# flask-todo-app repository
cd flask-todo-app
git log --oneline --graph -10
```

---

## 🚀 Next Steps with Git

### Option 1: Push to GitHub (Recommended)

If you want to back up your work to GitHub:

#### **For Tasks Repository:**

1. **Create a new GitHub repository:**
   - Go to https://github.com/new
   - Repository name: `sen4013-vnv-project` (or your choice)
   - Description: "Software Verification & Validation project for SEN4013"
   - Keep it **Private** (contains your work)
   - Don't initialize with README (we already have content)

2. **Push your local repository:**
   ```bash
   cd "C:\Users\User\OneDrive\Downloads\Uni\Project - Software Validation\Tasks"

   # Add remote (replace YOUR_USERNAME with your GitHub username)
   git remote add origin https://github.com/YOUR_USERNAME/sen4013-vnv-project.git

   # Push to GitHub
   git push -u origin main
   ```

#### **For flask-todo-app Repository:**

1. **Create another GitHub repository:**
   - Repository name: `flask-todo-vnv` (or your choice)
   - Description: "Flask Todo app with comprehensive V&V test suite"
   - Private

2. **Push the subproject:**
   ```bash
   cd flask-todo-app

   # Add remote
   git remote add origin https://github.com/YOUR_USERNAME/flask-todo-vnv.git

   # Push to GitHub
   git push -u origin master
   ```

---

### Option 2: Just Keep Local (Backup Recommended)

If you don't want to use GitHub, make sure to backup your work:

```bash
# Create a backup ZIP with git history
cd "C:\Users\User\OneDrive\Downloads\Uni\Project - Software Validation"
7z a -tzip Tasks_Backup_with_Git.zip Tasks/.git Tasks/*

# Or copy the entire Tasks folder to another location
xcopy Tasks "D:\Backups\Tasks" /E /I /H
```

---

## 🔄 Making Future Changes

### After Editing Files:

```bash
# 1. Check what changed
cd flask-todo-app
git status

# 2. Add changes
git add -A

# 3. Commit with message
git commit -m "Your descriptive message here"

# 4. If using GitHub, push
git push
```

### Example: After Completing REPORT.md

```bash
cd flask-todo-app

# Add your changes
git add REPORT.md screenshots/

# Commit
git commit -m "Complete REPORT.md with team names, dates, and screenshots"

# Push to GitHub (if set up)
git push
```

---

## 📝 Common Git Commands

### Check Status
```bash
git status              # See what files have changed
git status --short      # Compact view
```

### View History
```bash
git log                 # Full commit history
git log --oneline       # Compact history
git log --graph         # Visual graph
git log --oneline --graph -10  # Last 10 commits with graph
```

### Undo Changes (Before Commit)
```bash
git restore FILENAME    # Undo changes to a file
git restore .           # Undo all changes
```

### View Differences
```bash
git diff                # See what changed
git diff FILENAME       # Changes in specific file
```

### Create New Branch (Advanced)
```bash
git checkout -b feature-name    # Create and switch to new branch
git checkout main               # Switch back to main
git merge feature-name          # Merge branch into main
```

---

## ✅ What's Protected by Git

Your git repositories now track:
- ✅ All source code
- ✅ All test files
- ✅ All documentation
- ✅ Test artifacts (screenshots, reports)
- ✅ Configuration files (Makefile, conftest.py)
- ✅ Project structure

**Not tracked (intentionally):**
- ❌ Virtual environment (.venv/)
- ❌ Compiled Python files (*.pyc)
- ❌ Test databases (todo.db)
- ❌ Cache files (.pytest_cache/, __pycache__/)
- ❌ IDE settings (.vscode/, .idea/)

This keeps your repository clean and fast!

---

## 🆘 If Something Goes Wrong

### Accidentally Deleted a File?
```bash
git restore FILENAME    # Restore from last commit
```

### Want to Go Back to Previous Version?
```bash
git log --oneline       # Find commit hash
git checkout HASH       # View that version
git checkout main       # Go back to latest
```

### Messed Up and Want to Start Over?
```bash
# ⚠️ Warning: This discards ALL uncommitted changes!
git reset --hard HEAD
```

### Want to See What You Changed?
```bash
git diff                # Show all changes
git diff --cached       # Show staged changes
```

---

## 📚 Learn More About Git

- **Official Docs:** https://git-scm.com/doc
- **GitHub Guides:** https://guides.github.com/
- **Interactive Tutorial:** https://learngitbranching.js.org/
- **Cheat Sheet:** https://training.github.com/downloads/github-git-cheat-sheet/

---

## 🎯 Summary

**Your repositories are now set up and all work is committed!**

```
Tasks/
├── .git/ ✅ (git repository)
├── .gitignore ✅ (proper exclusions)
└── flask-todo-app/
    ├── .git/ ✅ (git repository)
    ├── .gitignore ✅ (proper exclusions)
    ├── tests/ ✅ (committed)
    ├── artifacts/ ✅ (committed)
    ├── documentation/ ✅ (8 guides committed)
    └── .venv/ ❌ (excluded from git - correct!)
```

**Benefits:**
- ✅ Full version history
- ✅ Can undo changes anytime
- ✅ Can push to GitHub for backup
- ✅ Can share with team members
- ✅ Professional project management

**Next steps:**
1. (Optional) Push to GitHub for backup
2. Continue with your V&V project submission
3. Use git to track any future changes

---

**You're all set with git! 🎉**

Questions about git? Check the "Common Git Commands" section above or the official docs.
