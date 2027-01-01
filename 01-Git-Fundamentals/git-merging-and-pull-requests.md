# Day 3 – Git Code Merging & Pull Requests

## 1. What is Code Merging?

Code merging is the process of combining changes from one branch into another branch.

In Git, developers often work on separate branches to develop different features. Once the work is complete, these changes can be merged into the main branch.

**Example:**

- `main` – contains the main project code.
- `feature-login` – contains code for a new login feature.

After completing the login feature, we can merge `feature-login` into `main`.

## 2. Ways to Merge Code

There are two common ways to merge code:

1. Using Git commands.
2. Using GitHub Pull Requests.

---

## 3. Way 1 – Merging Using Git Commands

Git provides commands such as `git diff` and `git merge` to compare and merge changes between branches.

### A. git diff

The `git diff` command is used to compare changes between files, commits and branches.

**Syntax:**

```bash
git diff <branch-name>
```

This compares the current working tree with the specified branch.

To compare two branches directly:

```bash
git diff main feature-login
```

**Why use git diff?**

- To check what changes have been made.
- To compare code before merging.
- To identify differences between branches.

### B. git merge

The `git merge` command is used to combine changes from one branch into the current branch.

**Syntax:**

```bash
git merge <branch-name>
```

**Example:**

Suppose we have two branches:

- `main`
- `feature-login`

To merge `feature-login` into `main`:

**Step 1: Switch to the main branch.**

```bash
git switch main
```

**Step 2: Merge the feature branch.**

```bash
git merge feature-login
```

Git will combine the changes from `feature-login` into `main`.

**Important:** The branch you are currently on is the branch that receives the changes.

### Complete Workflow

```bash
git branch
git switch main
git diff main feature-login
git merge feature-login
git status
```

First, check the available branches, switch to the target branch, compare changes, merge the feature branch and check the repository status.

---

## 4. Types of Git Merge

Git commonly performs merging in two ways:

### A. Fast-Forward Merge

A fast-forward merge happens when the target branch has no new commits since the feature branch was created.

Git simply moves the target branch pointer forward to the latest commit of the feature branch.

**Example:**

```text
A---B---C  main
         \
          D---E  feature-login
```

If `main` has not received any new commits after the feature branch was created, Git can move `main` forward to commit E.

**Command:**

```bash
git switch main
git merge feature-login
```

**Key Point:** No new merge commit is required in a fast-forward merge.

### B. Three-Way Merge

A three-way merge happens when both branches have new commits after they diverged from a common ancestor.

Git uses three points to combine changes:

1. Common ancestor commit.
2. Latest commit of the current branch.
3. Latest commit of the branch being merged.

**Example:**

```text
        C---D  main
       /
A---B
       \
        E---F  feature-login
```

Here, both branches have their own commits after commit B.

Git combines the changes and generally creates a new merge commit.

**Command:**

```bash
git switch main
git merge feature-login
```

**Key Point:** A three-way merge creates a merge commit when Git cannot perform a fast-forward merge.

---

## 5. Merge Conflicts

### What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes from different branches.

This commonly happens when two branches modify the same part of a file differently.

**Example:**

Suppose:

- The `main` branch changes a line to `Hello World`.
- The `feature-login` branch changes the same line to `Hello Developer`.

Git may not know which version should be kept, so it reports a merge conflict.

### How to Resolve a Merge Conflict

**Step 1: Start the merge.**

```bash
git merge feature-login
```

**Step 2: Check the conflicted files.**

```bash
git status
```

**Step 3: Open the conflicted file.**

Git may show conflict markers like:

```text
<<<<<<< HEAD
Hello World
=======
Hello Developer
>>>>>>> feature-login
```

- `<<<<<<< HEAD` – starts the current branch's changes.
- `=======` – separates the two versions.
- `>>>>>>> feature-login` – marks the incoming branch's changes.

**Step 4: Edit the file.**

Choose the correct changes or combine both versions as needed. Remove all conflict markers.

**Step 5: Stage the resolved file.**

```bash
git add filename
```

**Step 6: Complete the merge.**

```bash
git commit
```

Git may open an editor with a default merge commit message. Save and close it to complete the merge.

**Important:** If you want to cancel an in-progress merge before completing it, you can use:

```bash
git merge --abort
```

---

## 6. Way 2 – Merging Using GitHub Pull Request (PR)

### What is a Pull Request?

A Pull Request (PR) is a feature of GitHub that allows developers to propose changes from one branch to another branch.

It allows team members to review, discuss and approve changes before merging them.

**In simple words:** A Pull Request is a request to merge your code changes into another branch.

### Why are Pull Requests used?

- To review code before merging.
- To discuss proposed changes.
- To collaborate with other developers.
- To maintain code quality.
- To avoid directly making every change to the main branch.

### Steps to Create a Pull Request

**Step 1: Create a new branch.**

```bash
git switch -c feature-login
```

**Step 2: Make changes to your project files.**

For example, create or update a login page.

**Step 3: Stage and commit the changes.**

```bash
git add .
git commit -m "Add login feature"
```

**Step 4: Push the branch to GitHub.**

```bash
git push -u origin feature-login
```

**Step 5: Open your repository on GitHub.**

GitHub may show a notification to create a Pull Request for your recently pushed branch.

**Step 6: Click on "Compare & pull request".**

Select:

- **Base branch:** `main` – the branch that will receive the changes.
- **Compare branch:** `feature-login` – the branch containing your changes.

**Step 7: Add a title and description.**

Explain what changes you have made and why.

**Step 8: Click "Create pull request".**

Your Pull Request is now created.

**Step 9: Review the changes.**

Other collaborators can review the code, comment and suggest improvements.

**Step 10: Merge the Pull Request.**

After the required reviews and checks are completed, click **Merge pull request** and confirm the merge.

Your changes are now merged into the base branch.

---

## 7. Pull Request Lifecycle

A Pull Request generally follows these stages:

### 1. Open

A developer creates a Pull Request to propose changes from one branch to another.

### 2. Review

Team members examine the code and may leave comments or request changes.

### 3. Approve

A reviewer can approve the Pull Request if the changes look good.

**Note:** Approval is not mandatory for every repository. It may be required depending on the repository's branch protection rules.

### 4. Merge

Once the required reviews and checks are complete, the Pull Request can be merged into the base branch.

### 5. Close

After merging, GitHub marks the Pull Request as closed.

A Pull Request can also be closed without merging if the proposed changes are no longer needed.

**Workflow:**

```text
Open PR
   ↓
Review Changes
   ↓
Approval (if required)
   ↓
Merge PR
   ↓
PR Closed
```

---

## 8. Git Merge vs GitHub Pull Request

| Git Merge | Pull Request |
|---|---|
| Git command | GitHub collaboration feature |
| Merges changes between branches | Proposes changes for merging |
| Can be performed locally | Created on GitHub |
| Does not require a code review | Supports code reviews |
| Command: `git merge` | GitHub's Create Pull Request option |

**Remember:** A Pull Request is not itself a Git merge command. It is a process for proposing and reviewing changes, and it can ultimately result in a merge.

---

## 9. Important Git Commands

| Command | Purpose |
|---|---|
| `git diff` | Compare changes |
| `git diff main feature-login` | Compare two branches |
| `git merge branch-name` | Merge another branch into the current branch |
| `git switch main` | Switch to the main branch |
| `git switch -c branch-name` | Create and switch to a new branch |
| `git status` | Check repository status |
| `git add filename` | Stage a resolved file |
| `git merge --abort` | Abort an ongoing merge |
| `git push -u origin branch-name` | Push a branch and set upstream tracking |

---

## 10. Key Takeaways

- Code merging combines changes from different branches.
- `git diff` helps compare changes before merging.
- `git merge` combines another branch into the current branch.
- Fast-forward merge moves the branch pointer forward without creating a merge commit.
- Three-way merge uses a common ancestor and both branch tips to combine changes.
- Merge conflicts occur when Git cannot automatically combine changes.
- Pull Requests allow developers to propose and review changes.
- A PR can be reviewed and approved before merging.
- Always check which branch you are currently on before running `git merge`.

**Learning in progress – Keep practicing! 🚀**