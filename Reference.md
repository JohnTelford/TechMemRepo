# References

## Mac keyboard Command Symbols

⌘ – Command key (often labeled “cmd” on the keyboard).
​
⌥ – Option key (also serves as Alt).

⌃ – Control key.

⇧ – Shift key.
​
⇪ – Caps Lock key.
​
fn – Function key (usually shown as “fn” text, not a symbol)

## Mac Keyboard Short Cuts

* [Mac Keyboard Short Cuts](https://support.apple.com/en-us/102650)

## Popular Keyboard Shot Cuts

* ⌃ ​⌘ Space  or fn E: Show the Character Viewer, from which you can choose emoji and other symbols.

* ⇧ ⌘ 5: take an entire screenshot.
  
* Control-F8 or Fn-Control-F8: Move focus to the status menu in the menu bar

* Option-Command-F5 Show the Accessibility Shortcuts panel.

## mkdocs-material

??? note
    mkdocs-material includes mkdocs.md: 

* [squidfunk Documentation](https://github.com/squidfunk/mkdocs-material/tree/master/docs/reference)

* [mkdocs-material docs](https://github.com/squidfunk/mkdocs-material/tree/master/docs/)

* [mkdocs-material plugins](https://github.com/squidfunk/mkdocs-material/tree/master/docs/plugins)

* [mkdocs-material setup](https://github.com/squidfunk/mkdocs-material/tree/master/docs/setup)

## Visual Studio Code

[Keyboard Shortcuts](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-macos.pdf)

## Git

[About Git](https://git-scm.com/about)

[Cheat Sheet](https://git-scm.com/cheat-sheet)

[Pro Git Book](https://git-scm.com/book/en/v2)

[Git Reference](List branches)



---

These `git`commands help manage code, handle branches, and synchronize with remote repositories:

* Start a new repo: `git init`
* Make a commit (and open text editor to write message): `git commit`
* Push the current branch to its remote "tracking branch": `git push`
* Fetch changes and then merge them into your current branch: `git pull`
* Bring a branch up to date with another branch (aka "fast-forward merge"): `git merge`
* `git rebase`
* List branches: `git branch`
* Look at a branch's history: `git log`

---

Creating a new repo from existing files:

* copy TehMemR repo`docs` to a new directory
* `cd` to new directory
* `git init`
* `git add .`
* `git commit -m "Initial commit"`

1. Create empty remote repo`
On your Git host (GitHub, GitLab, etc.):

Create a new repository, without adding a README, .gitignore, or license (or be ready to pull/merge later).
​

Copy the repo URL, e.g.:

`HTTPS: https://github.com/USER/REPO.git`​

2. Add the remote new local repo:

`bash`
`git remote add origin <new directory>`

## example:

`git remote add origin git@github.com:USER/REPO.git`

To verify:

`bash`
`git remote -v`

3. Push local commits to remote

Push your local main (or master) branch to the new remote:

`bash`

## if your main branch is named main:

`git branch -M main `        # ensure branch is main
`git push -u origin main`    # first push sets upstream

From now on you can just use: `git push`

