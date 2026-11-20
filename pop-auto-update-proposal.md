# POP Auto-Update Proposal

## Instructions for the implementing agent (read first)

This proposal is the requirements for adding auto-update to the Product Owner Plugin (POP). Implement it on a feature branch of the Neuro repo's product-owner plugin, in three steps, and **stop for the user's approval after each step**.

Put all working documents in the branch itself, in a `docs/pop-auto-update/` folder, so the plan, findings and code travel together and reviewers can see why each change was made. Do not create a separate requirements document; this proposal is the requirements.

### Step 1: Findings (discovery only, no code)

- Investigate open items 1–8 (see "Open items" at the end of this file) against the real repo.
- Write `docs/pop-auto-update/findings.md`. For each open item, record:
  - what you found
  - evidence (file paths, command output)
  - a recommended decision
- Stop and wait for the user to review and decide.
- Once the user has decided, record the decisions back in this proposal so it stays the single statement of what is being built.

### Step 2: Tech spec (short and concrete)

- After the user has approved the decisions, write `docs/pop-auto-update/tech-spec.md`. Cover:
  - the exact files to add or change, with paths
  - the `pop-check` interface: how it is called and exactly what it returns for each status (up to date, updated, check failed, update failed, partial update)
  - where the "checked" marker lives and what it contains
  - the release file fields
  - the artifact stamp format
  - how stage skills check the marker
- Keep it to a few pages. Do not repeat the proposal; turn its general wording into specifics for this repo.
- Stop and wait for the user's approval.

### Step 3: Task list, then implementation

- Write `docs/pop-auto-update/tasks.md` as a checklist, in this build order:
  1. `pop-check` core: version compare, update, verify, release notes, all failure cases
  2. `/pop` prompt: run `pop-check` and act on its result
  3. Marker and stage gating
  4. Release side: release file changes, release check, maintainer release skill
  5. Artifact version stamps
  6. Impact check on resume, with regenerate and patch
- Each task must be small enough to finish and test in one sitting and have a "done when" check (e.g. "run `pop-check` with the repo unreachable → returns check failed, marker written").
- Implement one task at a time, commit each one separately, and tick it off in `tasks.md`.
- Slices 1–3 deliver working auto-update. Slices 4–6 (impact handling) are the largest and riskiest; deliver them as a separate pull request (or branch) so auto-update can ship without waiting for them.

### Rules throughout

- Never reset or force-push shared branches (see "Revert, not reset").
- If anything in the repo contradicts this proposal, stop and ask rather than choosing.
- Do not make decisions on open items yourself; recommend, and let the user decide.

## Goal

Keep every product owner on the latest version of the Product Owner Plugin (POP), and tell them clearly in chat what changed in each release.

## Summary of the design

- **Single entry point:** POs start Neuro with `/pop`. That command owns the version check, the update, the release notes, and then the startup menu (long route / short route).
- **When the check runs:** only at startup, meaning the first `/pop` in a new chat. No background polling and no mid-session updates.
- **Mandatory updates:** if the installed version differs from the repo's version (newer or older), POP updates automatically rather than asking. A skip flag exists for testers.
- **Rollback by revert:** a broken release is backed out by reverting its commits on main. POs pick up the reverted files on their next `/pop`.
- **Release notes in chat:** after updating, POP prints what changed for every version between the PO's old version and the latest, with clickable Jira links.
- **No update state to manage:** a new chat has nothing in flight, so there is nothing to save or resume.

## Startup flow

1. PO types `/pop` in a new chat.
2. POP reads the local version from the plugin manifest.
3. POP fetches the latest version from the repo (one small request).
4. **Versions match:** print "POP x.y, up to date", write the "checked" marker, and show the startup menu.
5. **Versions differ:**
   1. Run the update command through the terminal tool.
   2. Read the release file entries between the old and new versions.
   3. Print the release notes with Jira links.
   4. Note any skills with format changes; the impact on saved work is checked when the PO resumes it (see "Resuming saved work").
   5. Write the "checked" marker.
   6. Make sure the PO's next step runs on the new files. The chat already holds the old `/pop` instructions, so it cannot simply continue. To test on the VDI:
      - if re-running `/pop` in the same chat loads the new files, `/pop` reloads itself so the PO doesn't have to
      - if not, POP tells the PO to start a new chat (or reload the VS Code window) and run `/pop`
6. **Repo unreachable:** start normally on the current version, write the marker with "check failed" recorded, and show the PO one line such as "Couldn't check for updates, running 2.3". A failed check never blocks a PO from working.
7. **PO declines the update command:** POP says once, "POP needs to update before you can continue," and does not write the marker. The stage skills stay locked until the update is allowed to run.
8. **Update download fails (e.g. network drops mid-update):** git downloads everything before changing any files, so a failed download leaves the PO on a complete, working old version. POP never blocks work in this case. It shows:
   > Update to 2.5 didn't complete (connection dropped). You're still on 2.4, which is safe to use.
   > **A.** Retry now
   > **B.** Continue on 2.4
   - **Retry:** runs the update again; if it fails again, the same two options are shown.
   - **Continue:** POP writes the marker with "update failed" recorded and the PO works normally on 2.4. The marker expires within about a day, so the update is offered again on the next check.
9. **Update only partly applied (e.g. a file locked mid-update):** git downloads first, then replaces files on disk one by one. If a file is locked (on Windows, by VS Code or antivirus holding it open), git stops partway and does not undo the files it already replaced. The plugin is left as an untested mix of versions, while the version file may already show the new version. POP handles this by detect, retry once, then block:
   1. **Detect:** after every update, `pop-check` runs `git status` to compare the contents of every file on disk with the commit just pulled. A locked file still has its old contents, so it doesn't match and is flagged. This compares file contents, not skill version numbers.
   2. **Retry once:** if anything doesn't match, wait a few seconds and run the update again. Most locks are brief, so this usually completes the update without the PO noticing.
   3. **Block:** if files still don't match, POP shows:
      > Your POP update didn't finish, and your plugin files are in a mixed state.
      > Close and reopen VS Code, then run `/pop`.
      > If this keeps happening, contact the Neuro team.

      No marker is written, so stage skills stay locked until a later `/pop` completes the update. Restarting VS Code releases the lock.

   Unlike step 8, this blocks work: the PO is not on a complete, known-good version, so carrying on risks wrong output, and the fix (restarting VS Code) takes a minute.

### The check script (`pop-check`)

The version check and update run as one small script shipped inside the plugin, not as steps the model follows. Anything with one right answer goes in the script; anything needing judgement stays with the model.

| The script does | The model does |
|---|---|
| Read the installed version and fetch the repo version | Present the result to the PO |
| Compare them, run the update, and verify every file matches (retry once) | Show the startup menu |
| Pull release notes for the versions in between | Handle the PO declining the command |
| Build Jira links from the Jira key field | AI impact check, regenerate and patch on resume |
| Write the marker | |

The script returns a short structured result (status, from/to versions, notes with Jira links), and the `/pop` prompt shrinks to "run `pop-check`, then act on its status." The script can be run and tested without a chat, and a session-start hook can call the same script if hooks are allowed (open item 2).

Runtime to be decided on the VDI: Python if every PO machine has it, otherwise PowerShell (always present on Windows).

### The "checked" marker

Stage skills can be invoked without going through `/pop`, so each stage skill checks a local marker before running. The marker records the version checked and when the check happened.

- `/pop` writes it in every branch: versions match, update ran, or repo unreachable.
- A stage skill runs only if the marker exists, is less than about a day old, and its version equals the installed version.
- Otherwise the skill stops and tells the PO to run `/pop`. The stage skill never contacts the repo or updates anything itself.

A PO can therefore be up to a day behind a new release. Shorten the window if that lag is too long.

## Components to build

| Component | Purpose |
|---|---|
| Version file in the repo | Single source of truth for the version POs should be on. After a rollback it says the earlier version again. Whether this stays a separate file or is the repo's manifest is open item 8 |
| Release file (extend the existing one) | Per changed skill: new version, Jira key, change type, migration note, supporting diff. Format decided after reviewing the existing file |
| Maintainer release skill | Drafts the release file entries and diffs before release, for human review |
| Release check | Fails a release if a skill changed without a version bump, or a format change has no migration note |
| Artifact version stamp | Each saved artifact records the producing skill(s) and their versions |
| Impact check on resume | Compares stamped and installed skill versions; if different, AI assesses impact and offers regenerate / patch / continue |
| `pop-check` script | Deterministic version check, update, release-notes slicing, Jira links and marker. Returns a structured result |
| `/pop` prompt file | Runs `pop-check`, presents its result, then shows the startup menu |
| "Checked" marker | Records version and time of the last `/pop` check. Stage skills refuse to run if it is missing, older than about a day, or doesn't match the installed version |
| Skip flag | Lets testers bypass the update. Not used for rollbacks (see "Rolling back a broken release") |

## Rolling back a broken release

Keep it simple: main is always the version POs should be on. To roll back, put main back to the previous version's files, and POs pick it up on their next `/pop`. No version tags are needed.

**Example:** 2.5 ships and breaks the epic stage. Some POs have already updated to 2.5.

1. The team **reverts** the 2.5 commits on main and pushes as normal. Main's files, including the version file, are back to 2.4.
2. A PO on 2.5 runs `/pop`. The installed version (2.5) differs from the repo's (2.4), so POP pulls main and the PO gets the 2.4 files.
3. A PO still on 2.4 runs `/pop`. The versions match, so nothing happens.
4. POs who skip `/pop` are sent to it by the stage skills once their marker is a day old.
5. The fix ships later as a new version (2.6), so there is never doubt about which "2.5" a machine has.

### Revert, not reset

Both end on the 2.4 files; the difference is what happens to the history.

```
Before:   A ── B ── C              (B = 2.4, C = 2.5, broken)

Revert:   A ── B ── C ── D         D undoes C; files are the same as B
Reset:    A ── B                   C is erased; needs a force-push
```

- **Revert = undo by adding.** Git takes the diff of what C changed and applies it in reverse as a new commit D. Edits are put back, files C added are deleted, files C deleted are restored. History moves forward, so a PO who already pulled C simply pulls D as a normal update.
- **Reset = undo by deleting.** Main is rewound and C is erased, which requires a force-push. A PO who already pulled C has history the repo no longer has, so their pull either fails or merges the broken changes back in.

**Rule:** revert every commit that went into the broken release, then push normally. Never reset or force-push main. If 2.5 was several commits, reverting only the last one does not get back to 2.4.

### Requirements

- `/pop` updates when versions **differ**, not only when the repo is newer. Otherwise it would see 2.4 as older and leave the PO on 2.5.
- The release notes get a line explaining the withdrawal (e.g. "2.5 withdrawn: epic stage crash"), so POs see why their version went back.
- PO saved work lives outside the plugin folder (open item 1), so pulling different plugin files doesn't touch it.
- **Artifacts made on the withdrawn version:** after the revert, an artifact may be stamped with a newer skill version than the one installed (e.g. epic 1.5 stamp, epic 1.4 installed). The impact check warns: "This was made on a version that was withdrawn; you may want to regenerate it," then offers the usual regenerate / patch / continue options.

## Release notes format

Each entry carries a Jira key and a summary. POP builds the link by prepending the Jira base URL to the key, so link building is deterministic and needs no free-text parsing.

Example chat output:

> **POP updated: 2.1 → 2.3**
> - [PBI-4521](https://jira.example.com/browse/PBI-4521): Added short-route epic flow
> - [PBI-4530](https://jira.example.com/browse/PBI-4530): Tightened epic quality-check rules
>
> *[Next-step instruction, depending on the reload test in startup step 5.6]*

## Resuming saved work (impact check)

A PO may generate a solutions intent, close VS Code, and resume in a new chat after a release has shipped. If the skill that produced that work has changed, the saved artifact may no longer match what the new version expects. POP handles this in three parts.

### 1. Before release: a maintainer skill drafts the change notes

A maintainer-only skill (not shipped to POs) compares the previous release with the current code and drafts the release notes for the human to review. It:

- sorts each change into **format change** (the shape of a stage's output changed), **behaviour change** (same shape, different content, e.g. stricter rules) or **internal** (no visible effect)
- proposes Jira keys from commit messages and branch names, and flags any change it can't match to a ticket
- drafts a migration note for each format change, e.g. "Epics now require an Acceptance Criteria section"
- captures the relevant diff so it can ship with the release

A human reviews and edits the draft before release, including confirming or correcting every Jira key. A release check fails the release if a skill changed without a version bump, a format change has no migration note, or an entry is missing a Jira key in the right shape (e.g. `PBI-1234`). If a Jira API is reachable, the check can also confirm each ticket exists.

Jira keys are validated here, at release time, and not on the PO's machine. At runtime the script only reads keys that are already confirmed. An AI override at runtime would reintroduce guessed links and finds errors after release, when the PO can't fix them.

### 2. The release file

POP needs a release file that records, per changed skill: the skill and its new version, the Jira key, the type of change, the migration note, and the supporting diff. A release file already exists; the agent will review it on the VDI and decide how to extend it to carry this information.

### 3. On resume: AI impact check, then regenerate or patch

POP uses the existing versioning model: a family (plugin) version, plus per-skill versions that change only when that skill changes.

1. **Stamp:** each saved artifact records the skill (or skills) that produced it and their versions at the time.
2. **Cheap check, no AI:** when the PO resumes an artifact, POP compares the stamped skill version with the installed one. If they match, the skill hasn't changed and there is no impact, whatever the family version did.
3. **AI impact check:** if they differ, the AI reads the artifact against the migration notes and diffs for that skill's versions in between. The note gives the intent and the diff gives the evidence. If the two disagree, the AI reports the mismatch rather than picking one. It states:
   - whether the artifact is affected
   - which sections are affected
   - what needs to change
   - any later artifacts built on it that may also be affected
4. **PO chooses:**
   - **A. Regenerate:** reruns the stage on the new version. It warns that this replaces the artifact and keeps a backup.
   - **B. Patch:** shows the planned edits before applying them and keeps a backup. If the new format needs information the artifact doesn't have, it asks the PO rather than inventing it. If the change is too large to patch sensibly, it says so and recommends regenerating.
   - **C. Continue as is.**

Behaviour changes get a mention ("rules got stricter, consider re-checking") but no regenerate or patch prompt.

The check runs when an artifact is resumed, not across all artifacts on every update, so `/pop` startup stays fast.

## Advertising `/pop`

- The Neuro agent replies "Start with `/pop`" if a PO messages it without the command.
- A clear description in the Copilot command picker, such as "Start the Product Owner workflow."
- First line of the quick-start guide and the first thing shown in onboarding sessions.
- Listed in the plugin README and the PO landing page.

## Open items

1. **Where POP saves PO work today.** Drafts, questionnaire answers, and the working hub must live outside the plugin install folder so an update cannot overwrite them. Move them if they do not.
2. **Hooks and terminal approval in VS Code / Copilot Enterprise.** Investigate on the VDI:
   - **Hooks:** whether lifecycle hooks (e.g. session start) are available and enabled under enterprise policy. A session-start hook could run `pop-check` with no model involvement.
   - **When hooks fire:** whether session start fires per new chat or only per VS Code window. If per window, `/pop` still needs to run the check.
   - **Approval prompt:** whether `pop-check` can run without the PO approving it in the terminal. Routes to test: a hook (runs outside the chat), a VS Code auto-approve allow-list for that one command (confirm the setting exists in the VDI's VS Code version), or an IT-managed policy pushing that allow-list to every PO. If none works, approval stays and the decline handling (startup step 7) keeps stages locked.
   - **Script runtime:** whether Python is available on every PO machine, or whether `pop-check` should be PowerShell.
   - **Reload after update:** whether re-running `/pop` in the same chat loads the updated files, or whether a new chat / window reload is needed (startup step 5.6).
3. **Release file format.** A release notes file already exists, but its format is unknown (it may not be YAML or otherwise structured). Investigate on the VDI:
   - what format it is in today and how it is maintained
   - whether it can be made structured in place, or whether a structured file (e.g. YAML) needs to be added alongside it, with the readable notes generated from it so the two can't drift
   - that the result has dedicated fields per changed skill: skill name and new version, Jira key, change type, migration note and diff. `pop-check` reads these fields directly, so Jira links and impact checks only stay deterministic if the fields are structured, not free text.
4. **Skill-to-artifact mapping.** Confirm which skill versions each stage's output depends on. If a stage relies on shared skills (e.g. a common template or quality check), the artifact stamp must record those too, or a change to the shared skill will go undetected.
5. **Where format is defined.** Confirm whether each stage's output format lives in identifiable files (templates, output sections) or only inside skill prompts. The diff is only useful if it can be scoped to format-defining content.
6. **Action item: analyse how to handle local changes in the plugin folder.** No solution chosen yet; run this analysis on the VDI and decide.
   - **The risk:** a git pull refuses to update if a file in the plugin folder was changed on the PO's machine and the new release also changes that file. The update fails every time and the PO stays on the old version until someone fixes their folder. A related, quieter risk: a locally edited skill file that releases don't touch keeps running in its edited form while the version number looks current.
   - **Find out:**
     - where the plugin is installed on a PO machine, and whether it is a git clone (`git remote -v`, current branch)
     - on a machine where POP has been used, what `git status` in the plugin folder shows (modified or untracked files)
     - every place POP's prompts and skills write files (drafts, stage outputs, answers, working hub, logs, config, marker), and whether each is inside or outside the plugin folder (overlaps with open item 1)
   - **Options to evaluate:**
     - **Do nothing:** acceptable if nothing is written inside the plugin folder
     - **Detect and explain:** `pop-check` names the changed files and tells the PO who to contact, without changing anything
     - **Back up and overwrite:** `pop-check` copies changed files to a backup outside the plugin folder, then makes the folder match the repo
   - **Output:** findings, the recommended option with reasons, and any changes needed to `pop-check` or to where POP saves files.
7. **File locks during update.** Test on the VDI: run an update while VS Code has POP loaded (and with antivirus active as normal). Check whether any plugin files fail to replace, and whether a retry after a few seconds succeeds. This shows whether startup step 9 happens in practice or is only a safeguard.
8. **Open question: one version number or two.** Not decided; analyse on the VDI and determine.
   - **The issue:** the version lives in two places: the plugin manifest (what is installed) and the repo's version file (what POs should be on). They are edited separately at release time, so one can be bumped and the other forgotten.
     - Manifest bumped, version file forgotten: `/pop` sees no difference and nobody receives the release. No error is shown.
     - Version file bumped, manifest forgotten: `/pop` updates the PO, but the installed manifest still shows the old number, so every `/pop` updates again and the marker never matches.
   - **Option A: one number.** Drop the separate version file; `pop-check` compares the manifest in the repo with the manifest on the PO's machine. The two can't disagree, and rollback still works because a revert restores the old manifest too.
   - **Option B: keep both and check they match.** The release check fails a release if the manifest and version file differ. Keeps the current setup; catches the mistake rather than preventing it.
   - **Action item, check for dependencies:** on the VDI, confirm whether a separate version file exists today and whether anything other than POP reads it (scripts, pipelines, dashboards, docs, other tools). Search the repo and any build or release pipelines for references to it.
   - **Determination:** if nothing else depends on the version file, Option A is suggested. If something does, use Option B. Record the decision and update `pop-check` and the components table accordingly.

## Deferred (later lane)

- Updates at stage boundaries within a session.
