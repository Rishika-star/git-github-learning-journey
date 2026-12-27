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

## 2. What is the .git Folder?

The `.git` folder stores important information required by Git to manage a repository.

It contains information about commits, branches, configuration, and repository history.

**Note:** The `.git` folder is hidden by default. Avoid deleting or modifying it manually.

## 3. What is a Remote Repository?

A remote repository is a version of our project hosted on a platform like GitHub.

It allows developers to store their code online, share it, and collaborate with others.

## 4. Connecting a Local Repository to GitHub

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

## 5. Rename the Current Branch

```bash
git branch -M main
```

Renames the current branch to `main`. The `-M` option forces the rename if necessary.

## 6. Push Changes to GitHub

```bash
git push origin main
```

Uploads local commits from the `main` branch to the remote repository named `origin`.

**Remember:** A remote connection links our local repository to GitHub, while `git push` uploads our committed changes.