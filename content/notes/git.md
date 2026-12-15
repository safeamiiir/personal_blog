---
external: false
draft: false
title: 🔀 Git
description: List of Git related stuff I need to remember.
# TODO: Automate date update when you modify
date: 2026-12-15
---

A quick note to myself: a list of useful (or easily forgettable) Git commands.

### Frequent Commands

1. Undo latest commit
   - `git reset --soft HEAD~1`

2. How to protect a branch? [[Ref](https://github.com/orgs/community/discussions/54969#discussioncomment-6361231)]
   - Enable "do not allow bypassing the above settings"
   - Enable "required status checks" and making sure there's at least 1 required status check
   - Enable "allow specified
   - actors to bypass required pull requests" and specifying the admins
3. Rename a local branch [[Ref](https://www.digitalocean.com/community/cheatsheets/how-to-use-git-a-reference-guide)]
   - `git branch -m current-branch-name new-branch-name`
4. Check out a PR from a fork on an open-source repo [[Ref](https://stackoverflow.com/questions/62432498/how-do-i-checkout-a-pr-from-a-fork)]
   - Fetch it from the main repo using the PR ref. For PR `123`, fetch `pull/123/head`:
     ```bash
     git fetch origin pull/123/head:my_new_branch
     git checkout my_new_branch
     ```
   - Or, easier, with the [GitHub CLI](https://github.com/cli/cli):
     ```bash
     gh pr checkout 123
     ```

     {% details %}
     {% summary %}⚠️ `gh` asks for a default repo when there are multiple remotes{% /summary %}

     If the repo has more than one GitHub remote (e.g. `origin` plus a contributor's fork), `gh` can't tell which repo PR `123` belongs to and fails with _"No default remote repository has been set"_.

     - Pass the repo on each command with `--repo` (or `-R`):
       ```bash
       gh pr checkout 123 --repo OWNER/REPO
       ```
     - Or set a default once for this clone (stored in the local git config only):
       ```bash
       gh repo set-default OWNER/REPO
       gh repo set-default --view   # show the current default
       gh repo set-default --unset  # clear it
       ```

     Note: `gh pr checkout` doesn't add remotes itself. An extra remote named after a fork owner usually comes from VS Code's GitHub Pull Requests extension or a manual `git remote add`.
     {% /details %}

### General

Code Review guide:

- [Brief, but legit](https://github.blog/developer-skills/github/how-to-write-the-perfect-pull-request/) which was [Inspired by](https://github.com/thoughtbot/guides/tree/main/code-review)

### My git weak points

Tags:

- If you remove tags on GitHub, the ones on your local stays! regardless of what `git fetch ...` you do you still have to run:

  `git tag -l | xargs git tag -d`

  Just `git fetch --prune --tags` didn't do it.

### GitHub Markdown

- Toggle
  ```
  <details>
  <summary>SUMMARY</summary>
  CONTENT
  </details>
  ```
- Note, Tip, Important, ...

  ```
  > [!NOTE]
  > Useful information that users should know, even when skimming content.

  > ![TIP]
  > Helpful advice for doing things better or more easily.

  > ![IMPORTANT]
  > Key information users need to know to achieve their goal.

  > ![WARNING]
  > Urgent info that needs immediate user attention to avoid problems.

  > ![CAUTION]
  > Advises about risks or negative outcomes of certain actions.
  ```
