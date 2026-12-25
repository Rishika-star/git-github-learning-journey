# Git Installation and Configuration

## 1. Check Git Installation

```bash
git --version
```

Displays the installed Git version.

## 2. Configure Git Username

```bash
git config --global user.name "Your Name"
```

Sets the username used in your Git commits.

## 3. Configure Git Email

```bash
git config --global user.email "your-email@example.com"
```

Sets the email address associated with your commits.

## 4. Verify Configuration

```bash
git config --global --list
```

Displays your global Git configuration.

## Important Note

Git username and email are commit details. They are not necessarily the same as your GitHub login credentials.

## Git Username & Email vs GitHub Username

Git username and GitHub username are two different things.

**1. Git Username and Email**

Git uses these details to identify who made a commit.

Example:
```bash
git config --global user.name "Ranjan"
git config --global user.email "rishika@gmail.com"
```

When we create a commit, Git saves these details as the commit author's name and email.

**2. GitHub Username**

This is the username of our GitHub account, which identifies our profile on GitHub.

Example: `rishi123`

**3. Key Difference**

- Git username tells us who made the commit.
- GitHub username identifies our GitHub account.
- Both usernames can be different. They do not need to be the same.
- Changing the Git username does not change the GitHub username.

**Important:** Git uses the configured email address to associate commits with a GitHub account. For this association, the email should be added and verified on GitHub.