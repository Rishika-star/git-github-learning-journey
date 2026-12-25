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

## 3. Change Directory

```bash
cd folder-name
```
Moves into the specified folder.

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
| `origin` | Default name of the remote repository. |
| `main` | Name of the branch we want to push. |

**In Simple Words:**  
`git push origin main` means uploading the commits from our local `main` branch to the remote repository named `origin`.