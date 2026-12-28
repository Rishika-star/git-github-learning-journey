# Basic Git Commands

## 1. Check Git Version

```bash
git --version
```

Displays the installed Git version.

## 2. Clone a Repository

```bash
git clone <repository-url>
```

Downloads a remote repository to our local computer.

It also creates a local copy of the repository with its files and Git history.

## 3. Change Directory

```bash
cd folder-name
```

Moves into the specified folder.

Example:

```bash
cd my-project
```

## 4. List Files

```bash
ls
```

Displays files and folders in the current directory.

```bash
ls -a
```

Displays all files, including hidden files.

## 5. Check Repository Status

```bash
git status
```

Shows the current state of files in the repository.

It helps us identify untracked, modified, and staged files.

## 6. Add Changes to Staging Area

```bash
git add filename
```

Adds a specific file to the staging area.

```bash
git add .
```

Adds changes from the current directory to the staging area.

## 7. Commit Changes

```bash
git commit -m "Your commit message"
```

Saves the staged changes as a commit in Git history.

The `-m` option allows us to provide a commit message directly in the command.

## 8. Push Changes

```bash
git push origin main
```

Uploads local commits from the `main` branch to the remote repository named `origin`.

### Meaning of Each Word

| Word | Meaning |
|---|---|
| `git` | Runs a Git command. |
| `push` | Uploads local commits to a remote repository. |
| `origin` | Common default name of the remote repository. |
| `main` | Name of the branch we want to push. |

**In Simple Words:**

`git push origin main` means uploading the commits from our local `main` branch to the remote repository named `origin`.

## 9. Push with Upstream Tracking

```bash
git push -u origin main
```

Uploads the local `main` branch to the remote repository and sets an upstream tracking relationship.

### What is Upstream Tracking?

Upstream tracking connects a local branch with its corresponding remote branch.

After setting the upstream branch, Git remembers which remote branch our local branch is connected to.

This allows us to use simpler commands:

```bash
git push
```

Uploads new local commits to the configured remote branch.

```bash
git pull
```

Fetches and integrates changes from the configured remote branch.

**Important:** We usually need to specify the remote and branch the first time. After setting upstream tracking, Git can use that saved relationship for future push and pull commands.

## 10. Basic Git Workflow

When working with an existing GitHub repository, we generally follow these steps:

**Step 1: Clone the repository**

```bash
git clone <repository-url>
```

Downloads the repository to our computer.

**Step 2: Move into the project folder**

```bash
cd folder-name
```

**Step 3: Make changes**

Create new files or modify existing files.

**Step 4: Check the status**

```bash
git status
```

**Step 5: Add changes**

```bash
git add .
```

**Step 6: Commit changes**

```bash
git commit -m "Describe your changes"
```

**Step 7: Push changes to GitHub**

```bash
git push origin main
```

Uploads the committed changes to GitHub.

### Workflow Summary

**Clone → Make Changes → Add → Commit → Push**

## Important Points

- `git clone` downloads a remote repository to our computer.
- `git status` shows the current state of files.
- `git add` moves changes to the staging area.
- `git commit` saves staged changes locally.
- `git push` uploads committed changes to a remote repository.
- `git push -u origin main` also sets upstream tracking.
- `git pull` fetches and integrates changes from the remote branch.
- A commit is saved locally; pushing is required to upload it to GitHub.

## Key Takeaway

**Git commands help us manage changes locally and synchronize our work with remote repositories like GitHub.**