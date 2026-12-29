# Git and GitHub Actions

Practicing Git commands on Amazon Linux EC2 and pushing to GitHub.

## Basic Commands

| Command | Use |
| --- | --- |
| `git init` | Create a new Git repository |
| `git status` | Check file status |
| `git add <file>` | Stage a file |
| `git add .` | Stage all files |
| `git commit -m "message"` | Save staged changes |
| `git log --oneline` | View commit history |
| `git log --oneline --graph --all` | View history as a graph |
| `git diff` | See unstaged changes |

## Undo Commands

| Command | Use |
| --- | --- |
| `git restore <file>` | Discard changes in a file |
| `git restore --staged <file>` | Unstage a file |
| `git reset --soft HEAD~1` | Undo last commit, keep changes staged |
| `git reset --hard HEAD~1` | Undo last commit, delete changes |
| `git revert <commit>` | Undo a commit with a new commit |

## Branch Commands

| Command | Use |
| --- | --- |
| `git branch` | List branches |
| `git branch <name>` | Create a branch |
| `git switch <name>` | Switch to a branch |
| `git switch -c <name>` | Create and switch to a branch |
| `git branch -d <name>` | Delete a branch |
| `git branch -M main` | Rename current branch to main |

## Merge, Rebase and Cherry-pick

| Command | Use |
| --- | --- |
| `git merge <branch>` | Merge a branch into current branch |
| `git rebase <branch>` | Replay commits on top of another branch |
| `git rebase --continue` | Continue after fixing conflicts |
| `git rebase --abort` | Cancel rebase |
| `git cherry-pick <commit>` | Copy one commit to current branch |

Rebase keeps history linear. In my practice, `fourth commit` was replayed on top of `third commit`, so its hash changed and the merge was fast-forward.

## Remote Commands

| Command | Use |
| --- | --- |
| `git remote add origin <url>` | Connect local repo to GitHub |
| `git remote -v` | View remote URL |
| `git push -u origin main` | Push and set upstream |
| `git push` | Push changes |
| `git pull` | Pull latest changes |
| `git clone <url>` | Clone a repository |
| `git fetch` | Download changes without merging |

## Config

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

## Practice Screenshots

### Git log and branches
![Git log](01-git-log-branches.png.jpeg)

### Rebase and fast-forward merge
![Rebase](02-git-rebase-fast-forward.png.jpeg)

### Merge conflict
![Merge conflict](03-git-merge-conflict.png.jpeg)








































































































































































