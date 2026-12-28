# Git Branches

## 1. What is a Git Branch?

A branch in Git is a separate line of development that allows us to work on new features or changes without directly affecting the main project.

In simple words, a branch is like a separate workspace where we can make changes independently.

## 2. Why Do We Use Branches?

- To work on new features without affecting the main code.
- To fix bugs separately.
- To allow multiple developers to work on different tasks.
- To keep the main project stable.

## 3. What is the Main Branch?

The `main` branch is the primary branch of a Git repository. It usually contains the main version of the project.

Developers can create other branches from the main branch to work on different features or tasks.

## 4. Master vs Main Branch

Both `master` and `main` are branch names used for the primary branch of a repository.

- `master` was traditionally used as the default branch name.
- `main` is now commonly used as the default branch name.
- Both serve the same purpose. There is no functional difference between them.
- The branch name can be changed according to project requirements.

### Rename the Current Branch

```bash
git branch -M main
```

Renames the current branch to `main`. The `-M` option forces the rename if necessary.

## 5. Types of Branches

### Local Branch

A local branch exists in our local Git repository and is used for development on our computer.

### Remote-Tracking Branch

A remote-tracking branch represents the state of a branch on a remote repository, such as GitHub, as last fetched by Git.

## 6. Git Branch Commands

### 1. List Local Branches

```bash
git branch
```

Displays all local branches in the repository.

The current branch is marked with an asterisk (`*`).

### 2. List All Branches

```bash
git branch -a
```

Displays all local and remote-tracking branches.

### 3. List Remote-Tracking Branches

```bash
git branch -r
```

Displays only remote-tracking branches.

### 4. Create a New Branch

```bash
git branch branch-name
```

Creates a new branch without switching to it.

Example:

```bash
git branch feature-login
```

### 5. Switch to Another Branch

```bash
git checkout branch-name
```

Switches from the current branch to an existing branch.

Example:

```bash
git checkout feature-login
```

**Modern Alternative:**

```bash
git switch branch-name
```

Switches to an existing branch.

### 6. Create and Switch to a New Branch

```bash
git checkout -b branch-name
```

Creates a new branch and automatically switches to it.

Example:

```bash
git checkout -b feature-login
```

**Modern Alternative:**

```bash
git switch -c branch-name
```

Creates a new branch and switches to it.

### 7. Rename a Branch

```bash
git branch -M new-name
```

Renames the current branch to the specified name. The `-M` option forces the rename if necessary.

Example:

```bash
git branch -M main
```

### 8. Delete a Branch

```bash
git branch -d branch-name
```

Deletes a local branch if Git considers it safely merged.

Example:

```bash
git branch -d feature-login
```

## 7. Practical Example

Suppose we are developing a website and want to add a login feature.

Instead of making changes directly in the `main` branch, we can create a separate branch.

**Step 1: Check existing branches**

```bash
git branch
```

**Step 2: Create a new branch and switch to it**

```bash
git checkout -b feature-login
```

**Step 3: Check the current branch**

```bash
git branch
```

The `feature-login` branch will have an asterisk (`*`) next to it, showing that it is the current branch.

Now, we can work on the login feature separately without directly changing the `main` branch.

## 8. Important Points

- A repository can have multiple branches.
- The `main` branch is usually the primary branch.
- `master` and `main` are simply different branch names.
- Creating a branch does not automatically switch to it.
- `git checkout -b` creates and switches to a new branch.
- `git switch -c` is a modern alternative for creating and switching branches.
- `git branch -d` deletes a local branch if it is safely merged.
- Local branches exist in our local repository.
- Remote-tracking branches represent branches on a remote repository.
- Creating a local branch does not automatically upload it to GitHub.
- Branches help developers work on different features independently.

## Key Takeaway

**Git branches allow us to work on different features or changes independently without directly affecting the main project.**