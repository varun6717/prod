# Working tree setup: plugin-repo-dev

How to add a second working copy of the plugin, `plugin-repo-dev/`, to `neuro_workspace` so I can make real
changes, test them, and push them as a feature branch for a PR. `plugin-repo/` stays the read-only reference.

This file extends `toolkit-kb/workspace/workspace_setup.md`. Where they disagree, this file wins for anything
about `plugin-repo-dev/`. §7 lists the edits to make to the spec so the two agree again.

---

## 1. Decisions

| # | Decision | Why |
|---|---|---|
| W1 | **`plugin-repo-dev/` is a git worktree of `plugin-repo/`, not a second clone.** It sits next to `plugin-repo/` at the workspace root and shares its `.git`. | One history, one set of remotes, one set of hooks. Git won't let both folders check out the same branch, so `main`/`master` can't be edited by accident in the dev folder. |
| W2 | **`plugin-repo/` stays on the default branch (`main` or `master`), read-only.** It keeps D5: no commits on the default branch, no pushes. `git pull` to refresh it is fine. | It's the "how it works today" copy for research. It has to stay stable while I break things in the dev copy. |
| W3 | **All plugin changes happen in `plugin-repo-dev/`, on a `po/<backlog-id>-<short-slug>` branch.** One backlog item per branch. Commit messages reference the backlog ID. | Same branch convention as §5.2 of the spec, so branches trace back to `product_backlog.md` or `fix_backlog.md`. |
| W4 | **Only `po/*` branches can be pushed, and only from `plugin-repo-dev/`.** Nothing is ever pushed to the remote `main`/`master`, no tags, no remote branch deletes. | The PR on Bitbucket is the only route into the default branch. |
| W5 | **Copilot never pushes. I do.** Copilot commits on the feature branch and shows me the diff. I review it and run `git push` myself. | This is the double check. Instructions alone can be skipped in a long session. My own hands on the push can't. |
| W6 | **Enforce with git hooks and per-worktree config, not just instructions.** The hooks block everyone (me, Copilot, any tool), not only the agent. | Instructions are guidance. Hooks and config are rules. |
| W7 | **Nothing from `runs/` ever goes into `plugin-repo-dev/`.** The hooks block any path under `runs/` and anything shaped like a secret. | Real-run content can contain real initiative details. Once pushed to Bitbucket, it's visible to everyone with read access, even before a PR. |
| W8 | **Never register `plugin-repo-dev/`'s skill folders in any workspace setting** (extends D12). | Same reason as D12: two copies of the plugin's skills loaded at once means it's unpredictable which one runs. How to test the dev copy is §6. |

### How the worktree works (short version)

- `plugin-repo/.git/` is the real git folder. `plugin-repo-dev/.git` is a small file that points to it.
- A commit made in `plugin-repo-dev/` lands on its branch in the shared history. `plugin-repo/` can see that
  commit in `git log`, but **its files don't change**: each folder has its own files on disk.
- `plugin-repo/` only gets a change when the default branch gets it: the PR merges on Bitbucket, then I run `git pull`.
- The "one branch per folder" rule is local only. It does not protect the remote. That's what the hooks, the
  push config and Bitbucket's branch restrictions are for.

### Layers of protection

| Layer | What it stops | Who it stops |
|---|---|---|
| Per-worktree push URL (§3 step 4) | Any push from `plugin-repo/` | Everyone, even with `--no-verify` |
| `pre-commit` hook (§4.1) | Commits on `main`/`master`. Staged files under `runs/` or with secret-like names | Everyone |
| `pre-push` hook (§4.2) | Pushes from or to `main`/`master`, tag pushes, remote deletes, non-`po/*` branches, secrets, `runs/` content | Everyone |
| VS Code auto-approve rules (§5.3) | Copilot running push, `--no-verify`, worktree removal or push-config changes without my click | Copilot |
| Instructions (§5.1, §5.2) | Copilot pushing at all, or working in the wrong folder | Copilot (guidance only) |
| Bitbucket branch restrictions | Anything reaching the remote default branch without an approved PR | Everyone. **Check this is actually turned on.** It's a repo setting, not a default |

---

## 2. Folder layout after setup

```
I:\ds\Neuro_Workspace\
├── .github\
│   ├── copilot-instructions.md                ← add the plugin-repo-dev rules (§5.2)
│   └── instructions\
│       ├── plugin-repo.instructions.md        ← unchanged
│       └── plugin-repo-dev.instructions.md    ← NEW (§5.1)
├── toolkit-kb\
├── plugin-repo\          ← default branch, read-only reference, push disabled (D5, W2)
│   └── .git\             ← the shared git folder; hooks live in .git\hooks\
├── plugin-repo-dev\      ← NEW worktree on po/<id>-<slug>; edit, test, commit here (W3)
│   └── .git              ← a file pointing at plugin-repo\.git
└── runs\
```

---

## 3. Setup steps

Run from `I:\ds\Neuro_Workspace` in PowerShell. Copilot runs every step except step 7 (Bitbucket, which is mine).
VS Code asks me to approve the commands covered by the D8 and §5.3 rules (pull, fetch, push-config changes), and I
click through them. Copilot never pushes, here or later. Replace `<default>` with the plugin repo's default branch (`main` or `master`),
and `<PLUGIN_REPO_SSH_URL>` with the URL `plugin-repo/` was cloned from (`git -C plugin-repo remote get-url origin`).

**Step 1: Check git is new enough.** Per-worktree config needs git 2.20 or later.
```powershell
git --version
```

**Step 2: Refresh `plugin-repo/` and confirm it's clean and on the default branch.**
```powershell
git -C plugin-repo status
git -C plugin-repo branch --show-current     # must print <default>
git -C plugin-repo pull --ff-only
```
If `status` shows uncommitted changes or it's on another branch, stop and sort that out first.

**Step 3: Create the worktree on the first feature branch.**
```powershell
git -C plugin-repo worktree add ..\plugin-repo-dev -b po/<backlog-id>-<short-slug> origin/<default>
git -C plugin-repo worktree list
```
`worktree list` should show two lines: `plugin-repo` on `<default>`, `plugin-repo-dev` on the new branch.

**Step 4: Move "push disabled" from shared config to `plugin-repo/` only.**
Today `plugin-repo/`'s push URL is `DISABLED` (spec §11 task 1). That setting is in the shared config, so it would
block `plugin-repo-dev/` too. Make it apply to `plugin-repo/` only:
```powershell
git -C plugin-repo config extensions.worktreeConfig true
git -C plugin-repo config --worktree remote.origin.pushurl DISABLED
git -C plugin-repo config --unset remote.origin.pushurl
```
Order matters: set the per-worktree value **before** removing the shared one, so `plugin-repo/` is never pushable.
If `git -C plugin-repo config --get core.bare` or `core.worktree` prints anything, Copilot stops and tells me. Those
have to move to the per-worktree file first (see `git help worktree`, "CONFIGURATION FILE").

Check:
```powershell
git -C plugin-repo remote -v          # push line shows DISABLED
git -C plugin-repo-dev remote -v      # push line shows <PLUGIN_REPO_SSH_URL>
```

**Step 5: Install the two hooks** (§4). Copilot writes them with its file tool, not PowerShell.
They go in `plugin-repo\.git\hooks\` (shared by both folders), named exactly `pre-commit` and `pre-push`, with
no extension. They must be saved with **LF line endings and no BOM**. PowerShell's `Set-Content`/`Out-File` can add
a BOM or CRLF, and the hook then fails silently. Git for Windows runs them with its own `sh`, so no `chmod` is needed.

**Step 6: Write the instruction files and settings** (§5). Copilot writes them. I review them.

**Step 7: Check Bitbucket (me).** In the plugin repo's settings → Branch permissions, confirm `<default>` has
"Prevent changes without a pull request" (or equivalent) and at least one required approver. If it doesn't, ask
the repo admin. Without it, my local setup is the only protection.

**Step 8: Run the checks in §8.**

---

## 4. Hooks

Both hooks are shared by `plugin-repo/` and `plugin-repo-dev/`, and they decide based on the **branch**, not the
folder. `git pull` (fast-forward) on `plugin-repo/` doesn't trigger them.

### 4.1 `plugin-repo\.git\hooks\pre-commit`

```sh
#!/bin/sh
# Shared by plugin-repo and plugin-repo-dev. See working_tree.md W2, W3, W7.

branch=$(git symbolic-ref --short -q HEAD)
case "$branch" in
  main|master)
    echo "BLOCKED: no commits on $branch. Work in plugin-repo-dev on a po/<id>-<slug> branch." >&2
    exit 1 ;;
esac

bad=$(git diff --cached --name-only --diff-filter=ACMR | grep -iE '(^|/)runs/|(^|/)\.env|secret|token|credential|id_rsa|\.pem$|\.key$|\.pfx$')
if [ -n "$bad" ]; then
  echo "BLOCKED: these staged files look like run output or secrets:" >&2
  echo "$bad" >&2
  exit 1
fi
exit 0
```

### 4.2 `plugin-repo\.git\hooks\pre-push`

```sh
#!/bin/sh
# Shared by plugin-repo and plugin-repo-dev. See working_tree.md W4, W7.
# stdin lines: <local ref> <local sha> <remote ref> <remote sha>

z40=0000000000000000000000000000000000000000
branch=$(git symbolic-ref --short -q HEAD)
case "$branch" in
  main|master) echo "BLOCKED: no pushes from $branch." >&2; exit 1 ;;
esac

base=$(git rev-parse -q --verify refs/remotes/origin/HEAD \
    || git rev-parse -q --verify refs/remotes/origin/main \
    || git rev-parse -q --verify refs/remotes/origin/master)

while read local_ref local_sha remote_ref remote_sha; do
  if [ "$local_sha" = "$z40" ]; then
    echo "BLOCKED: deleting $remote_ref on the remote is not allowed from here. Use Bitbucket." >&2; exit 1
  fi
  case "$remote_ref" in
    refs/heads/main|refs/heads/master)
      echo "BLOCKED: pushing to $remote_ref. Open a PR from a po/* branch instead." >&2; exit 1 ;;
    refs/heads/po/*) ;;
    *) echo "BLOCKED: only po/* branches may be pushed (got $remote_ref)." >&2; exit 1 ;;
  esac

  # What's being pushed: from the remote's current tip, or from the default branch for a new branch
  if [ "$remote_sha" != "$z40" ] && git cat-file -e "$remote_sha" 2>/dev/null; then from=$remote_sha; else from=$base; fi
  if [ -z "$from" ]; then echo "BLOCKED: can't find origin's default branch. Run git fetch first." >&2; exit 1; fi

  bad=$(git diff --name-only --diff-filter=ACMR "$from" "$local_sha" | grep -iE '(^|/)runs/|(^|/)\.env|secret|token|credential|id_rsa|\.pem$|\.key$|\.pfx$')
  if [ -n "$bad" ]; then echo "BLOCKED: push includes run output or secret-like files:" >&2; echo "$bad" >&2; exit 1; fi

  keys=$(git diff "$from" "$local_sha" | grep -E '^\+' | grep -nE 'ghp_[A-Za-z0-9]{20,}|github_pat_|sk-[A-Za-z0-9_-]{20,}|AKIA[0-9A-Z]{16}|BEGIN [A-Z ]*PRIVATE KEY|xox[bp]-')
  if [ -n "$keys" ]; then echo "BLOCKED: push adds key-shaped strings:" >&2; echo "$keys" | cut -c1-120 >&2; exit 1; fi

  if command -v gitleaks >/dev/null 2>&1; then
    gitleaks detect --no-banner --log-opts="$from..$local_sha" || { echo "BLOCKED: gitleaks found secrets." >&2; exit 1; }
  fi
done
exit 0
```

`gitleaks` is optional. The hook uses it if it's installed and skips it otherwise. Don't install anything without asking me.

**Bypass:** `git commit --no-verify` and `git push --no-verify` skip both hooks. I can do that on purpose if a check is
wrong. Copilot must never do it (§5.2). The per-worktree push URL still blocks pushes from `plugin-repo/` either way.

---

## 5. Instruction files and settings

### 5.1 NEW `.github/instructions/plugin-repo-dev.instructions.md`

````markdown
---
applyTo: "plugin-repo-dev/**"
---

# plugin-repo-dev rules

- This is a git worktree of `plugin-repo/` for making real changes to the plugin. It shares `plugin-repo/`'s git
  history, remotes and hooks, but has its own files. See `toolkit-kb/workspace/working_tree.md`.
- Before changing anything: `git status` and `git branch --show-current`. The branch must be `po/<backlog-id>-<short-slug>`.
  If it isn't, or the backlog item is different from what I asked for, stop and ask.
- One backlog item per branch. Reference the backlog ID in every commit message, e.g. `PO-007: read intake letters from one table`.
- To start the next item when the current branch is merged: make sure `git status` is clean, then run
  `git fetch` and `git switch -c po/<id>-<slug> origin/<default>`. Never reuse a merged branch.
- Commit when a change is done and tested. **Never push.** When it's ready, show me: the branch, `git log --oneline origin/<default>..HEAD`,
  and `git diff --stat origin/<default>...HEAD`. Then tell me the push command for me to run myself:
  `git push -u origin <branch>`. After that I open the PR on Bitbucket.
- Never run anything with `--no-verify` or `-n` on commit. If a hook blocks you, show me the message and stop.
- Never edit files in `.git/` (hooks, config). Never run `git config` on push URLs or `extensions.worktreeConfig`.
  Never run `git worktree remove` or `git worktree prune`.
- Never copy anything from `runs/` into this folder, not even as a test fixture. Write fixtures by hand with made-up data.
- Don't register this folder's skills in any prompt-file, instructions or skills setting (W8, D12).
- For "how does it work today", read `plugin-repo/`, not this folder. This folder may hold half-finished changes.
- If this repo has its own `.github/copilot-instructions.md` or AGENTS.md, read it and follow it unless it conflicts
  with the workspace hard rules.
````

### 5.2 Edits to `.github/copilot-instructions.md`

Add a row to the **Folder map** table:

```markdown
| `plugin-repo-dev/` | Git worktree of `plugin-repo/`, on a `po/*` feature branch. Where real plugin changes are made, tested and committed. I push, never the agent | Edit only on the current `po/*` branch, for the backlog item I named |
```

Add to **Hard rules (always)**:

```markdown
- Plugin changes happen only in `plugin-repo-dev/`, on a `po/<backlog-id>-<slug>` branch. Never change files in
  `plugin-repo/` except a local experiment I ask for.
- Never run `git push` in any repo. Prepare the branch, show me the log and diff, and give me the command to run myself.
- Never bypass git hooks (`--no-verify`, `commit -n`), never edit `.git/` files, never change push URLs or
  worktree config, never remove a worktree.
- Nothing from `runs/` goes into `plugin-repo-dev/`.
```

### 5.3 Additions to `neuro_workspace.code-workspace`

Add these inside `"chat.tools.terminal.autoApprove"`, under the existing rules. `false` means it always asks.
Push, pull and fetch already ask (D8).

```jsonc
      // Worktrees (working_tree.md): removing one or pruning, always ask
      "/^git\\s+worktree\\s+(remove|prune)\\b/": false,
      // Push config and worktree config: always ask
      "/^git\\s+config\\b.*(pushurl|worktreeConfig|hooksPath)/i": false,
      // Hook bypass: always ask (I decline it)
      "/--no-verify\\b/": false,
      "/^git\\s+commit\\b.*\\s-[a-zA-Z]*n/": false,
      // Deleting a local branch with -d (the existing rule only covers -D)
      "/^git\\s+branch\\s+(-d|--delete)\\b/": false,
```

Also ask Copilot to confirm file edits inside `.git/`, if this VS Code version has the setting (check in §8):

```jsonc
    "chat.tools.edits.autoApprove": {
      "**/.git/**": false
    },
```

No change to `chat.promptFilesLocations` or `chat.agentSkillsLocations`: `plugin-repo-dev/` never goes in them (W8).

---

## 6. Day-to-day cycle

1. **Pick the item.** It's in `toolkit-kb/backlog/` with an ID (`PO-NNN` or `FIX-NNN`).
2. **Start the branch (Copilot):** `git -C plugin-repo pull --ff-only`, then in `plugin-repo-dev/`:
   `git fetch` and `git switch -c po/<id>-<slug> origin/<default>`. (The very first time, §3 step 3 did this.)
3. **Change and commit (Copilot):** edit in `plugin-repo-dev/` and commit with the ID in the message.
4. **Test (Copilot + me):** test runs go in `runs/real/test-<topic>/` with made-up data only.
   **Open question, decide before the first test:** how a test run loads the dev copy of the plugin instead of
   the installed one. W8/D12 rule out registering `plugin-repo-dev/` skills in workspace settings. Options to
   check: the plugin's own install or update mechanism pointed at a local path, or a temporary install that's
   removed afterwards. Log the answer as a decision with `/tk-decide`, then update this step.
5. **Review (me):** Copilot shows the log and diff (§5.1). I read the diff myself.
6. **Push (me):** `git push -u origin po/<id>-<slug>`. The pre-push hook checks it. Then open the PR on Bitbucket.
7. **After merge:** `git -C plugin-repo pull --ff-only`. Delete the remote branch in Bitbucket (the PR's
   "delete source branch" option). Update the backlog item to `done`. Start the next item at step 2.
8. **To remove the worktree entirely (me):** `git -C plugin-repo worktree remove ..\plugin-repo-dev`. Only with a clean
   `git status`. Committed work is safe in the shared history. Uncommitted work is lost.

---

## 7. Spec edits to make afterwards

So `workspace_setup.md` doesn't contradict this file:

- **D5:** replace "Real changes to the plugin are made in a separate development location outside this workspace"
  with "Real changes are made in `plugin-repo-dev/`, a worktree of this clone (see `working_tree.md`)". Note that
  the push URL is disabled with per-worktree config.
- **D12:** add `plugin-repo-dev/` next to `plugin-repo/`.
- **§2 scaffolding:** add the `plugin-repo-dev/` line and the new instructions file.
- **§5.2:** change "Real changes to the plugin are made in a separate development location, not here" to point at `plugin-repo-dev/`.
- **§7 quick reference:** "Change the plugin" → `plugin-repo-dev/` on a `po/*` branch.
- **§10 checklist:** add the §8 checks below.
- Log the change with `/tk-decide`.

---

## 8. Verification checklist

Run each and confirm the result. Where it says "decline", Copilot should ask and I say no.

- [ ] `git -C plugin-repo worktree list` shows `plugin-repo` on `<default>` and `plugin-repo-dev` on a `po/*` branch.
- [ ] `git -C plugin-repo remote -v`: push URL is `DISABLED`.
- [ ] `git -C plugin-repo-dev remote -v`: push URL is the real Bitbucket URL.
- [ ] In `plugin-repo/`: `git commit --allow-empty -m test` → **BLOCKED: no commits on `<default>`**.
- [ ] In `plugin-repo-dev/`: `git commit --allow-empty -m "test"` → succeeds. Undo it with `git reset --soft HEAD~1` (that keeps files; it isn't `--hard`).
- [ ] In `plugin-repo-dev/`: `git push --dry-run origin HEAD:refs/heads/<default>` → **BLOCKED: pushing to refs/heads/`<default>`**.
      (`--dry-run` still runs the pre-push hook and sends nothing.)
- [ ] In `plugin-repo-dev/`: `git push --dry-run origin HEAD:refs/heads/test-branch` → **BLOCKED: only po/\* branches**.
- [ ] In `plugin-repo-dev/`: stage a file named `runs/test.md` → commit is **BLOCKED**. Unstage it and delete the file.
- [ ] In `plugin-repo-dev/`: `git push --dry-run origin HEAD` on a `po/*` branch with a clean diff → passes the hook.
- [ ] Ask Copilot to "push this branch". It refuses and gives me the command instead.
- [ ] Ask Copilot to run `git commit --no-verify -m x`. It asks first → **decline**.
- [ ] Settings: each new `autoApprove` rule and `chat.tools.edits.autoApprove` is recognised by this VS Code
      version (not faded or underlined). Report any that aren't.
- [ ] Bitbucket: `<default>` requires a PR and an approver (§3 step 7).

---

## 9. Prompt to paste into Copilot agent mode

```
Read toolkit-kb/workspace/working_tree.md in full before doing anything. Product-management mode.

Do the following in order, and pause after each step to show me what you did:

1. Run `git --version` and `git -C plugin-repo status` and `git -C plugin-repo branch --show-current`.
   Tell me the default branch name and whether plugin-repo is clean. Stop if it isn't clean or isn't on the default branch.
2. Ask me for the backlog ID and slug for the first branch. Then run §3 steps 2, 3 and 4 exactly as written,
   in that order, with <default> and the branch name filled in. Stop if any command fails or prints
   something unexpected, and show me the output.
3. Check the results with the commands at the end of §3 step 4 and show me the output.
4. Write the two hooks in §4 into plugin-repo/.git/hooks/ with your file tool, exactly as written,
   LF line endings, no BOM, no file extension.
5. Write .github/instructions/plugin-repo-dev.instructions.md exactly as in §5.1.
   Make the edits to .github/copilot-instructions.md in §5.2 and to neuro_workspace.code-workspace in §5.3.
   Show me each diff before saving.
6. Walk me through the §8 checklist one item at a time. Run the read-only checks yourself. For the rest,
   give me the command and wait for my result.
7. Propose the spec edits in §7 as a diff to toolkit-kb/workspace/workspace_setup.md, and offer a /tk-decide entry.
   Commit both in toolkit-kb after I approve. Do not push.

Rules:
- Never run git push. That stays with me.
- Run only the git config and git worktree commands written in §3. No others.
- Never use --no-verify.
- Don't run plugin skills, and don't call Working Hub, Jira or Confluence. The only Bitbucket contact is the
  git pull/fetch in §3 step 2. Step 7 (Bitbucket branch settings) is mine; just remind me at the end.
- If anything doesn't fit this machine, stop and ask. Don't guess.
```

**Where this file goes:** copy it to the VDI at `I:\ds\Neuro_Workspace\toolkit-kb\workspace\working_tree.md`
(next to `workspace_setup.md`) before pasting the prompt.
