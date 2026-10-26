# Git Fundamentals: Quick Reference Guide

Welcome to the Git reference wiki. This guide covers initial setup, tracking changes, fixing errors, and navigating your repository history.

---

## 1. Configuration and Initialization

Before tracking files, configure your identity so Git can associate your name and email with your commits.

| Objective | Command | Description |
| :--- | :--- | :--- |
| **Set Username** | `git config --global user.name "Your Name"` | Configures the global author name. |
| **Set Email** | `git config --global user.email "email@example.com"` | Configures the global author email. |
| **Create Repository** | `git init` | Initializes the current folder as a Git repository. |

---

## 2. Tracking and Saving Changes

Files in your project move through three main areas: the **Working Directory**, the **Staging Area**, and the **Repository** (commits).

| Objective | Command | Description |
| :--- | :--- | :--- |
| **Check Status** | `git status` | Shows modified, untracked, or staged files ready for commit. |
| **Stage Files** | `git add .` <br> *or* <br> `git add -A` | Adds all new, modified, or deleted files to the staging area. |
| **Specific Commit** | `git commit index.html -m "message"` | Saves a specific version of a file with a descriptive message. |
| **Quick Commit** | `git commit -a -m "message"` <br> *or* <br> `git commit -am "msg"` | Shortcut to automatically stage and commit modified/deleted files in one step. |
| **View History** | `git log` <br> *or* <br> `git log --oneline` | Displays a chronological list of all commits and their unique SHA-1 hashes. |
| **View Differences** | `git diff` | Shows lines of code added (+) or removed (-) compared to the last commit. |

> [!TIP]
> **Using a `.gitignore` file**
> Creating a file named `.gitignore` in your root directory tells Git to ignore specific patterns (e.g., temporary files, logs, or system backups), preventing them from being accidentally tracked.

---

## 3. Correcting Errors and Recovering Files

### Modifying the Last Commit
If you notice a small typo right after making a commit, you can fix it and inject it into that same commit without generating a new entry in your history.

* **Command:** `git commit --amend --no-edit`
* **Effect:** Replaces the last commit with your newly saved structural change while keeping the commit message exactly the same.

### Scenario A: Restoring a file deleted via system command (`rm`)
If a file is accidentally deleted from the terminal using standard system tools like `rm file`, a copy still safely exists in Git's database.

* **Command:** `git checkout -- index.html`
* **Effect:** Git extracts the last saved version and recreates it in your working directory.

### Scenario B: Restoring a file removed via Git (`git rm`)
If a file is removed using `git rm`, Git stops tracking it, and a standard checkout alone will not work.

* **Procedure:**
  1. `git reset HEAD index.html` *(Resets the tracking of the file back to the latest main commit)*
  2. `git checkout -- index.html` *(Physically restores the file to the folder)*

### Scenario C: Undoing an incorrect modification already committed
If you make destructive changes (e.g., accidentally wiping out your entire CSS stylesheet) and commit them, your latest saved state is broken.

* **Command:** `git reset --hard HEAD~1`
* **Effect:** Forcibly rolls back (`--hard`) the repository to the version immediately preceding it (`HEAD~1`), wiping out the broken commit and restoring your healthy files.

---

## 4. Undoing Older Changes and Navigating History

When you need to return to a clean state after making multiple subsequent commits that introduced unwanted changes, you can safely navigate backwards.

### Single Undo (`git revert`)
The command `git revert HEAD --no-edit` creates a **new commit** that does the exact opposite of the target commit. This removes the unwanted changes while leaving a clear, public record of the operation in the project history.

### Returning to a specific state in the past
To jump back multiple steps and restore the entire project to an older working state:

1. Find the hash of the target old commit using `git log`.
2. Run `git checkout <hash-code> .` *(Note the trailing dot, which applies this to the entire repository).*
3. The files will revert to that old state in your working directory.
4. Run a new `git commit -m "message"` to solidify this restoration in the official history line.
