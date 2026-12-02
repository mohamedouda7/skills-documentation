# Introduce Yourself to Git

```bash
git config --global user.name "name"
```
> sets the user name.

```bash
git config --global user.email "<email>"
```
> sets the email.

```bash
git config --global user.name
```
> displays the user name.

```bash
git config --global user.email
```
> displays user email.

```bash
git config --list
```
> shows the configured name and email.

# Creating a New Repository

```bash
git init .
```
> creates a repository.

```bash
git add <file name>
```
> change the file from working directory to staging area.

# Git Stages

```bash
git add <file-name>
```
> add files into the staging area.

```bash
git commit -m "edit message"
```
> add changes to the local vcs.

```bash
git status
```
> shows current stage of repository.

```bash
git log
```
> shows the commits history.

```bash
git log --oneline
```
> shows the commit id and its comment.

```bash
git add -p <file-name>
```
> If both changes are in the same file, Press y to stage that chunk, n to skip it, and s to split a big chunk into smaller ones.

# Git Diff Commands

```bash
git diff
```
> compare changes of working directory with staging area.

```bash
git diff --staged
```
> compare changes of staging area with the local repository.

```bash
git diff HEAD
```
> compare changes of working directory with local repo.

# Clone a Repository from GitHub

```bash
git clone <URL or SSH key>
```
> clone a repository to the local repository.

# Push the Local Commit to GitHub

```bash
git push origin main
```
> push to GitHub repo (origin) in (main) branch.

# Pulling Commits from the Remote Repository

```bash
git pull origin main
```

```bash
git pull --rebase origin main
```
> it pulls the last commit and puts my update on top of it.

# Map Local Repository with Remote Repository - Git Remote Add

To check if the repository is mapped to a remote repository, check the config file by using:

```bash
cat .git/config
```

```bash
git remote add origin <ssh key or http link>
```
> to map a local repo on GitHub, first create a new repo on GitHub, then run this command.

```bash
git push origin main
```
> to push the local repo to the remote one.

# To See the Changes Made in a Commit

```bash
git show <commit ID or HEAD>
```
> show the changes made in a commit.

# To Know Who Made a Change to a Specific File

```bash
git annotate <file name>
```

# To Switch to a Specific Commit

```bash
git checkout <commit-hash>
```
> also used to switch between branches.

# To create a new branch

```bash
git branch <branch name>
```

# To delete a branch

```bash
git branch -D <branch name>
```
> d for safe deletion

# To switch between branches

```bash
git switch <branch name>
```

# To merge two branches 

```bash
git merge <branch name>
```

> you should be in the destination branch
