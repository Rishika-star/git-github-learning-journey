# Git Initialization and Remote Repository

## 1. What is Git Init?

`git init` is a Git command used to initialize a new Git repository in a folder.

It allows Git to start tracking changes in that project.

### Command

```bash
git init
```

### What Happens After git init?

- Git initializes the current folder as a repository.
- A hidden `.git` folder is created.
- Git can now track changes in the project.

## 2. Creating a Local Repository

Before initializing Git, we can create a new project folder.

### Step 1: Create a Folder

```bash
mkdir localrepo
```

Creates a new folder named `localrepo`.

### Step 2: Move into the Folder

```bash
cd localrepo
```

Moves into the newly created folder.

### Step 3: Initialize Git

```bash
git init
```

Initializes the folder as a Git repository.

### Step 4: View Hidden Files

```bash
ls -a
```

Displays all files and folders, including hidden ones.

After running this command, we can see the `.git` folder.

## 3. What is the .git Folder?

The `.git` folder stores important information required by Git to manage a repository.

It contains information about commits, branches, configuration, and repository history.

**Note:** The `.git` folder is hidden by default. Avoid deleting or modifying it manually.

## 4. Tracking Files in a Local Repository

After creating files inside the repository, we can use Git commands to track and save our changes.

### Check Repository Status

```bash
git status
```

Displays the current state of files in the working directory and staging area.

### Add Files to the Staging Area

```bash
git add .
```

Adds all changes in the current directory to the staging area.

### Commit Changes

```bash
git commit -m "Initial commit"
```

Saves the staged changes as a commit in the local Git repository.

**Remember:** A commit saves changes locally. It does not automatically upload them to GitHub.

## 5. What is a Remote Repository?

A remote repository is a version of our project hosted on a platform like GitHub.

It allows developers to store their code online, share it, and collaborate with others.

### Local Repository vs Remote Repository

| Local Repository | Remote Repository |
|---|---|
| Exists on our computer. | Hosted on platforms like GitHub. |
| Stores commits locally. | Stores commits online. |
| Used for local development. | Used for sharing and collaboration. |

## 6. Connecting a Local Repository to GitHub

After creating a repository on GitHub, we can connect our local repository to it.

### Add a Remote Repository

```bash
git remote add origin <repository-url>
```

Connects our local Git repository to a remote repository.

**Meaning of Each Word:**

| Word | Meaning |
|---|---|
| `git` | Runs a Git command. |
| `remote` | Refers to a remote repository. |
| `add` | Adds a new remote connection. |
| `origin` | Common default name for the remote repository. |
| `repository-url` | URL of the remote GitHub repository. |

### List Remote Names

```bash
git remote
```

Displays the names of configured remote repositories.

### Verify Remote URLs

```bash
git remote -v
```

Displays the configured remote repository URLs for fetching and pushing.

## 7. Rename the Current Branch

```bash
git branch -M main
```

Renames the current branch to `main`. The `-M` option forces the rename if necessary.

## 8. Push Changes to GitHub

### Basic Push Command

```bash
git push origin main
```

Uploads local commits from the `main` branch to the remote repository named `origin`.

### Push with Upstream Tracking

```bash
git push -u origin main
```

Uploads the local `main` branch to the remote repository and sets an upstream tracking relationship.

**What does `-u` mean?**

The `-u` option sets the upstream branch. It connects our local branch with its corresponding remote branch.

After setting the upstream branch, we can usually use:

```bash
git push
```

and

```bash
git pull
```

without specifying the remote