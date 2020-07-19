# Git Cheat Sheet

## Setup

1. Config git.

```bash
git config --global user.username "MY_NAME"
git config --global user.email "MY_NAME@example.com"
```

2. Config remote for a repo.

```bash
git remote add origin <git-url> # hereby, we use origin as the name of remote repo
```

## Basic

1. Add files or directories from `Working Directory` to `Staging Area`.

```bash
git add <file/dir>
```

2. Add files or directories from `Staging Area` to `Local Repo`.

```bash
git commit -m "COMMIT MESSAGE"
```

3. Show repo status.

```bash
git status
```

4. Show commit info.

```bash
git log
```

5. Switch branch.

```bash
git checkout <branch>
git checkout -b <new-branch> # create a new branch and switch
```

6. Merge a certain branch to current branch. **Note that with `fast-forward`, git will simply move the `HEAD` pointer of your current branch to the `HEAD` of another branch.**

```bash
git merge <another-branch> # merge another branch to current branch.
git merge --no-ff -m "commit message" <another-branch> # merge disallowing fast-forward 
```

7. Push current local branch to remote.

```bash
git push -u <remote-name> <local-branch> # run for the first time to bind the upstream
git push # push according to the binding
```

6. Discard changes in `Working Directory`. Note staged changes will not be discard.

```bash
git checkout -- <file/dir>
```

6. Discard staged changes.

```bash
git reset HEAD <file/dir>
```

7. Stop tracking.

```bash
git rm <file/dir>
```

1. **[DANGER]** Go to a certain version by moving the `HEAD` pointer to the corresponding commit.

```bash
git reset --hard HEAD^ # last version
git reset --hard HEAD~10 # the 10th last version
```

## Branch

1. Show local branches and current branch.

```bash
git branch
```

2. Delete local branch.

```bash
git branch -d <branch>
```

## Log

1. Show commit info, and make the output concise.

```bash
git log --pretty=oneline
```

2. Show logs in graph view.

```bash
git log --graph --pretty=oneline --abbrev-commit
```

## Diff

1. Show unstaged updates.

```bash
git diff <file/dir>
```

2. Show uncommitted updated.

```bash
git diff -- HEAD <file/dir>
```

## Stash

TODO

## Reflog

1. Show reference logs of current repo. Very useful when you what to check out the changes of `HEAD`.

```bash
git reflog
```
