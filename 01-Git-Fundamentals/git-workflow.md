# Git Workflow

## What is Git Workflow?

Git workflow describes how changes move through different stages, from editing files on our computer to uploading them to a remote GitHub repository.

## 1. Working Directory

This is where we create, edit, or delete files in our project.

## 2. Staging Area

When we use `git add`, selected changes are moved to the staging area. This means we are preparing them for the next commit.

```bash
git add .
```

## 3. Local Git Repository

When we use `git commit`, Git saves the staged changes as a snapshot in the local repository.

```bash
git commit -m "Add new changes"
```

## 4. GitHub Remote Repository

When we use `git push`, our local commits are uploaded to the remote GitHub repository.

```bash
git push origin main
```

## Workflow Summary

**Working Directory → Staging Area → Local Git Repository → GitHub Remote Repository**

```text
git add → git commit → git push
```

## Important Points

- `git add` prepares changes for a commit.
- `git commit` saves changes in the local Git repository.
- `git push` uploads local commits to the remote repository.
- A commit does not automatically upload changes to GitHub.