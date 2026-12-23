---
layout: page
title: "Git Cheatsheet"
description: "Everyday Git commands, grouped by what you're trying to do."
permalink: /git-cheatsheet
---

Git keeps the history of your files, so you can work with others, or with your past self, without losing anything. It's just as useful for configs as it is for code.

I'd add a joke here, but I'm afraid you might not `git` it. ☕

**Jump to:** [Set up](#set-up) · [Daily work](#daily-work) · [Branches](#branches) · [Remotes](#remotes) · [Undo](#undo) · [Look around](#look-around) · [Sign commits](#sign-your-commits)

## Set up

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main

git init coffee-app                                    # new repository
git clone https://github.com/username/coffee-app.git   # existing one
```

## Daily work

| Goal | Command |
| :--- | :--- |
| See what changed | `git status` |
| Review unstaged changes | `git diff` |
| Review staged changes | `git diff --staged` |
| Stage one file | `git add beans.txt` |
| Stage part of a file | `git add -p` |
| Stage everything | `git add .` |
| Commit what's staged | `git commit -m "Add new roast"` |
| Stage tracked files and commit | `git commit -am "Update roast"` |

## Branches

| Goal | Command |
| :--- | :--- |
| List branches | `git branch` |
| Create and switch | `git switch -c new-latte` |
| Switch | `git switch main` |
| Merge into the current branch | `git merge new-latte` |
| Replay your work on top of `main` | `git rebase main` |
| Delete a merged branch | `git branch -d new-latte` |

## Remotes

| Goal | Command |
| :--- | :--- |
| List remotes | `git remote -v` |
| Add a remote | `git remote add origin <url>` |
| Download without merging | `git fetch origin` |
| Download and merge | `git pull` |
| First push of a branch | `git push -u origin new-latte` |
| Later pushes | `git push` |

## Undo

| Goal | Command |
| :--- | :--- |
| Unstage a file, keep the edits | `git restore --staged beans.txt` |
| Fix the last commit | `git commit --amend` |
| Undo a commit with a new one | `git revert <commit>` |
| Undo the last commit, keep the changes | `git reset --soft HEAD~1` |
| Set work aside, then bring it back | `git stash`, `git stash pop` |

**These throw work away:**

| Goal | Command |
| :--- | :--- |
| Discard edits to one file | `git restore beans.txt` |
| Discard all uncommitted changes to tracked files | `git reset --hard HEAD` |
| Go back to a commit and drop everything after it | `git reset --hard <commit>` |

Lost a commit? `git reflog` usually still has it. Avoid amending or rebasing commits that others have already pulled.

## Look around

| Goal | Command |
| :--- | :--- |
| Short history | `git log --oneline --graph` |
| What a commit changed | `git show <commit>` |
| Who last changed each line | `git blame beans.txt` |
| Search the code | `git grep "espresso"` |

## Sign your commits

You can sign with the SSH key you already use:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

Then add the same key to GitHub again as a **signing key**.

## Reference

- [Git documentation](https://git-scm.com/docs)
- [Signing commits on GitHub](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits)
