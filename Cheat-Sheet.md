# Git Cheat Sheet

## Setup

```bash
git config --global user.username "MY_NAME"
git config --global user.email "MY_NAME@example.com"
```

## Basic

1. Add files or directories from `Working Directory` to `Staging Area`.

```bash
git add <file/dir>
```

1. Add files or directories from `Staging Area` to `Local Repo`.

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

5. Discard changes in `Working Directory`. Note staged changes will not be discard.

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

8. **[DANGER]** Go back to a certain version by moving the `HEAD` pointer to the corresponding commit.

```bash
git reset --hard HEAD^ # last version
git reset --hard HEAD~10 # the 10th last version
```

## Log

1. Show commit info, and make the output concise.

```bash
git log --pretty=oneline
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

## Reflog

1. Show reference logs of current repo. Very useful when you what to check out the changes of `HEAD`.

```bash
git reflog
```
