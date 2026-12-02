# Git Beyond the Basics — Notes


---

## Mental model

- A commit is a snapshot of the whole tree, plus metadata and a pointer to its parent(s). Diffs are worked out when you ask for them.
- A commit ID is a hash of the content and the parents. "Rewriting history" really means creating new commits and moving labels to them.
- A branch is just a movable label. `HEAD` marks where you are, and a detached HEAD is harmless.
- File state lives in three places: the **working directory**, the **index** (staging area) and **HEAD**.
- Committed work is very hard to lose. Uncommitted work is easy to lose.

## Daily basics

```sh
git status
git diff                 # working dir vs index
git add -p               # stage hunk by hunk (review as you go)
git diff --staged        # index vs HEAD
git commit
git log --oneline --graph
git push
```

Use `switch` / `restore` instead of the overloaded `checkout`:

| Old | New |
|---|---|
| `git checkout main` | `git switch main` |
| `git checkout -b feature` | `git switch -c feature` |
| `git checkout -` | `git switch -` |
| `git checkout -- file` | `git restore file` |
| `git reset HEAD file` | `git restore --staged file` |

## Recommended global config

```sh
git config --global init.defaultBranch main
git config --global pull.ff only               # no surprise merge commits on pull
git config --global push.autoSetupRemote true
git config --global fetch.prune true           # drop deleted remote branches
git config --global merge.conflictStyle zdiff3 # show the common ancestor in conflicts
git config --global diff.algorithm histogram
git config --global rerere.enabled true        # remember conflict resolutions
git config --global rebase.autoSquash true
git config --global rebase.updateRefs true     # move stacked branches during rebase
git config --global branch.sort -committerdate # recent branches first
```

**Separate identities per directory:** in `~/.gitconfig`, an `includeIf "gitdir:~/work/"` block can load a work-specific config with a different name, email or signing key. Keep the trailing slash.

## Merge vs rebase

- **Merge** keeps history as it happened. **Rebase** replays commits onto a new base for a linear history.
- Rule of thumb: rebase what's still private, merge what's shared. Stop rewriting a branch once others build on it.
- When you do have to force-push, use the safe form:

```sh
git push --force-with-lease --force-if-includes
git config --global alias.pushf "push --force-with-lease --force-if-includes"
```

- **rerere** replays your earlier conflict resolutions when the same conflict comes back, which helps with repeated rebases. Still review the result before staging it.

## Recovering from mistakes

### Reflog

The reflog records every move of `HEAD` and of each branch.

```sh
git reflog
git reset --hard HEAD@{6}      # go back to an earlier HEAD position
git reset --hard cli@{1}       # branch 'cli' as it was before its last move
```

- Prefer the branch reflog (`branch@{1}`) to `ORIG_HEAD`, which other commands overwrite.
- **Undoing a stacked rebase:** each branch that moved needs restoring separately:

```sh
git reset --hard cli@{1}
git branch -f parser parser@{1}
```

- Limits: entries expire (90 days by default, 30 for unreachable commits). Changes that were never committed and then lost to `reset --hard` or `restore` **are not** in the reflog.

### The three resets

| Mode | Moves HEAD | Resets index | Resets working files |
|---|---|---|---|
| `--soft` | ✓ | | |
| `--mixed` (default) | ✓ | ✓ | |
| `--hard` | ✓ | ✓ | ✓ |

```sh
git reset --soft HEAD~3   # squash the last 3 commits into one new commit
git revert <commit>       # undo a commit that's already pushed
```

## Cleaning up before you share

### Fixup commits + autosquash

```sh
git add -p
git commit --fixup=":/^parser: parse sections"   # target a commit by message search
git rebase -i main                               # autosquash folds fixups in
git commit --fixup=amend:<commit>                # also replace that commit's message
git commit --squash=<commit>                     # keep both messages
```

### Stacked branches

```sh
git rebase -i --update-refs main
```

Other local branches in the range move along too. Branches checked out in another worktree are skipped.

### Compare two versions of a branch

```sh
git range-diff main cli@{1} cli
```

This compares the patch series commit by commit, which is far more useful than a plain diff after a rebase.

## Cherry-picking

```sh
git cherry -v release-1.0 main     # which commits on main aren't in release-1.0 yet
git switch release-1.0
git cherry-pick -x 75f6c7c         # -x records the source commit in the message
```

- Always use `-x` for backports.
- `git cherry` compares patches, so it spots changes that were already picked.

Ranges and conflicts:

```sh
git cherry-pick A..B      # excludes A
git cherry-pick A^..B     # includes A
git cherry-pick --continue | --skip | --abort
```

- Picking a merge commit needs `-m 1` to choose the parent.
- **Avoid** cherry-picking between branches that will later be merged, because you'll get duplicate changes. Instead, merge the shared fix first, or fix the oldest maintenance branch and merge forward.

## Worktrees

Worktrees are extra working directories that share one repository, so you can switch tasks without stashing.

```sh
git worktree add ../inigo-hotfix -b hotfix release-1.0
git worktree list
git worktree remove ../inigo-hotfix
git worktree prune
git worktree lock --reason "on usb disk" ../inigo-usb   # protect from prune
```

Reviewing a pull request in its own worktree:

```sh
git fetch origin pull/104/head:pr-104
git worktree add ../inigo-pr-104 pr-104
# or, detached:
git fetch origin pull/104/head
git worktree add --detach ../inigo-pr-104 FETCH_HEAD
```

| Shared across worktrees | Per worktree |
|---|---|
| Objects, refs, config, stashes, hooks | HEAD, index, working files, untracked/ignored files, rebase/bisect state |

- A branch can only be checked out in one worktree at a time.
- Per-worktree config needs `extensions.worktreeConfig`, then `git config --worktree`.
- The author's layout puts sibling directories next to the repo, named `repo-branch`.

## Searching history

```sh
git config blame.ignoreRevsFile .git-blame-ignore-revs  # skip reformatting commits
git blame -w            # ignore whitespace
git blame -C            # follow moved/copied lines
git log -S 'split("=", 1)' --oneline   # pickaxe: when did this string appear/disappear
git log -L :parse:parser.py            # history of one function
git bisect start main release-1.0      # bad, then good
git bisect run ../test-equals.sh
git bisect reset
```

`bisect run` exit codes: **0** = good, **125** = skip, **1–127** (except 125) = bad, **>127** = abort.

## Signing commits

**What a signature proves:** that the commit was made by someone holding the private key, and it covers the commit's history.
**What it doesn't prove:** that the code is correct or that the author field is true. Account takeover is a separate risk; use 2FA for that.

Formats: OpenPGP (default), SSH, X.509, chosen with `gpg.format`.

### SSH signing

```sh
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
mkdir -p ~/.config/git
echo "me@example.org $(cat ~/.ssh/id_ed25519.pub)" >> ~/.config/git/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.config/git/allowed_signers
git commit -S -m "signed"
git verify-commit HEAD
```

### OpenPGP on a smartcard (oct-git, no GnuPG)

```sh
git config --global gpg.program oct-git
git config --global user.signingkey <fingerprint>   # use the full fingerprint
oct-git --store-card-pin
gpgconf --kill scdaemon     # if GnuPG is holding the card
```

### Rewriting drops signatures

Rebased, amended and cherry-picked commits come out unsigned unless you ask:

```sh
git rebase -S main
git cherry-pick -S <commit>
git commit --amend -S
git config commit.gpgsign true   # or sign everything in this repo
git config tag.gpgsign true
```

### Checking signatures

```sh
git log --show-signature -1
git log --format='%h %G? %GS %s'   # %G? = status code, good for scripts
git tag -s v1.0 -m "Release 1.0" release-1.0
git verify-tag v1.0
```

`verify-commit` and `verify-tag` exit non-zero on failure.

## lazygit

lazygit is a terminal UI that covers the same ideas: staging, fixups, rebase, cherry-pick, worktrees, undo and bisect. Custom patches are a highlight. Its undo only covers commits, not uncommitted work. It calls the normal `git` binary, so your signing config still applies.

## Housekeeping

```sh
git maintenance start   # scheduled background maintenance
git maintenance stop
git gc                  # manual cleanup
```

## Not covered by the article

Submodules and subtrees, large files (LFS, partial clones, sparse checkout), whole-history rewrites (`git filter-repo`), hooks, and plumbing commands.

---

## Quick command card

```sh
git add -p
git restore --staged <file>
git push --force-with-lease --force-if-includes
git reflog
git reset --hard <branch>@{1}
git branch -f <other> <other>@{1}
git revert <commit>
git commit --fixup=<commit>
git rebase -i main
git rebase -i --update-refs main
git range-diff main <branch>@{1} <branch>
git cherry -v <upstream> <branch>
git cherry-pick -x <commit>
git worktree add ../repo-hotfix -b hotfix main
git fetch origin pull/<n>/head:pr-<n>
git worktree remove ../repo-hotfix
git log -S '<string>'
git bisect start <bad> <good>
git bisect run <script>
git commit -S
git rebase -S main
git log --format='%h %G? %s'
git tag -s v1.0 -m "Release 1.0"
```

## Further reading

- *Pro Git* (git-scm.com/book)
- Man pages: `git-worktree`, `git-cherry-pick`, `git-rebase`, `git-range-diff`, `git-bisect`
- lazygit and oct-git project documentation
