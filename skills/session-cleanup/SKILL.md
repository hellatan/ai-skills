---
name: session-cleanup
description: >-
  Use at the end of a work session to decide whether it is safe to close or archive the conversation. Trigger when the user says "can I archive this", "safe to archive?", "safe to close this out", "anything else before I archive this", "session cleanup", or invokes /session-cleanup. Runs a pre-archive checklist — is the stated work actually verified done, is the git state clean, is a retrospective warranted, are there durable learnings worth saving — then reports a definitive verdict and offers one action per gap. Reports and offers; it does not act without an explicit go. A recurring failure it exists to catch: retro notes or learnings dumped into chat to feel "durable" but never written anywhere that survives the archive.
---

# Session Cleanup

A pre-archive checklist for the end of a work session. It answers one question —
**is it safe to close this conversation?** — by checking the work against
evidence rather than against what was asserted, then reports a verdict and offers
to close each gap it finds.

This skill **reports and offers**. It never commits, pushes, writes files, or
deletes anything on its own — every action waits for the user's explicit go, and
irreversible actions stay gated even then.

## How to run it

Work the four phases below in order. For each, state the finding plainly (a gap,
or "clean"), and where there is a gap, offer the specific action that would close
it. Do not batch the offers into a wall of prompts — surface each phase's result
as you go.

Then end with the **verdict** (see below). Nothing else after the verdict.

### 1. Work actually done

Cross-check every "done" claim made this session against evidence *in the
session* — a command that actually ran with confirmed output, a test that passed,
a change observed in the running app. The failure this catches is
**asserted-but-unverified**: "the fix works" when nothing ever exercised it,
"tests pass" when they were never run, "it's deployed" with no probe of the live
target.

- For each claimed outcome, name the evidence. If there is none, that is a gap.
- Offer to run the missing verification now (run the test, hit the endpoint, open
  the app) rather than carrying the claim into the archive unproven.

### 2. Git hygiene

Report the real git state — never from memory:

- Uncommitted changes and untracked files (`git status`).
- **Scaffolding the session itself created**: symlinks or copies placed to make a
  worktree runnable (a `.venv` or `node_modules` symlinked from the main checkout, a
  copied `.env`), and temporary edits made for the same reason (a config entry in a
  tracked file, or in a file outside the repo). Each one is a **gap, never a note**,
  and it holds the verdict at `⛔` until it is removed or the user explicitly chooses
  to keep it (for example, because they will keep working in the worktree). "Harmless
  because it goes when the worktree is removed" does not count: the worktree may be
  kept. Find candidates with checks that do not rely on memory, aimed at the worktree
  by path (the shell's working directory can drift):
  `git -C <worktree> status --ignored --porcelain` (gitignored copies do not show in
  a plain `git status`), and, for symlinks,
  `find <worktree> \( -name .git -o -name node_modules -o -name .venv \) -type d -prune -o -type l -print`
  (the prune skips real dependency directories full of their own links, while a
  symlinked `node_modules` or `.venv` is still listed). Work out from the session's
  actions which of them it made, and ask the user about any you cannot place.
  Then offer to remove each one, **without touching what it points to**:
  - A symlink: confirm it with `test -L <path>`, then `rm <path>`, with no `-r` and no
    trailing slash. `rm -rf <link>/` follows the link and deletes the main checkout's
    directory, which other worktrees share.
  - A copied directory or file: confirm that it sits under this worktree's path and is
    not a symlink, then delete it.
  - A temporary edit: read `git diff <file>` first. Use `git checkout -- <file>` only
    when the temporary edit is the file's only change, because it discards every
    uncommitted change in the file. Otherwise remove just those lines by hand, as
    you would outside the repo.
- Unpushed commits (`git log @{u}..HEAD`, or note there is no upstream).
- Live PR state, checked now, not recalled — a PR's draft/merged/CI status
  changes out of band, so query it (e.g. `gh pr view`) rather than trusting an
  earlier claim in this conversation.
- Leftover worktrees and stale local branches whose work is already integrated.

**Offer to close each gap by running the fix yourself — do not just hand over a
command for the user to run.** The user invoked this to get to a clean state, not
to collect a to-do list. When there is a leftover worktree or a local branch whose
work is already merged, offer to remove the worktree and delete the merged local
branch for them, then do it on their go. A command block they must copy into their
own terminal is the fallback for when you genuinely cannot run it (wrong cwd, a
tool refuses), not the default.

Three hard limits on what you run:

- **Never remove the worktree the current session is running in.** A worktree is a
  real directory backing this conversation, not just a branch label — removing your
  own working directory saws off the branch you are sitting on (git refuses to
  delete the current working tree, and if forced the session's cwd vanishes
  mid-run). Check first: is the leftover worktree the one this session is in? If it
  is a *different* one, remove it directly. If it is *this* session's own worktree,
  do not remove it inline. Instead, **always emit the exact, copy-pasteable command
  for the user to run from the main checkout after they archive this session** —
  deferring without the command means the cleanup never happens and the user has to
  come back and ask for it. **Offer only to *copy* this command — never offer to run
  it in this session, and never run it.** Running it is the exact trap this limit
  exists to prevent (it deletes the live session's own directory). The "offer to run
  the fix yourself" stance above applies **only to a *different*, non-current
  worktree**; for this session's own worktree the command is hand-off-only. Fill in
  the real paths and branch names.

  **Emit this as a bash-tagged, MULTI-LINE `git -C` block — one command per line, no
  `cd`.** In Claude Code a ```bash fence colorizes the command and gives it a copy
  button, but a *single* `&&`-chained command *also* gets a **Run** button, and
  offering that run affordance is exactly what the copy-only rule forbids — clicking
  Run would execute it in this live session's shell, deleting the worktree out from
  under it. Splitting into multiple independent `git -C <main-checkout>` lines keeps
  the color and copy button but drops the Run button (the client's Run affordance
  only targets a single runnable command), and it's safer than `cd … && …` (no
  dependence on the `cd` succeeding first). Do **not** collapse it to one
  `cd … && …` line (gets a Run button) and do **not** use a plain/untagged fence
  (loses color). The Run button is client-added, so this behavior is
  client-dependent.

  ```bash
  git -C <main-checkout> worktree remove --force <worktree-path>
  git -C <main-checkout> branch -D <current-branch> <any-other-merged-stale-branches>
  ```

  Notes on the command:
  - `--force` covers a worktree with uncommitted or untracked changes (git refuses a
    plain `remove` then) — keep it, it is safe. It does **not** by itself remove a
    *locked* worktree: git requires `-f -f` (force twice) or a prior
    `git worktree unlock <worktree-path>`. Worktrees are not normally locked, so the
    single `--force` shown is right; only reach for `-f -f`/`unlock` if a `remove`
    actually reports the tree is locked.
  - Include in the `git branch -D` list only branches whose work is already
    integrated (see the merged-branch check above) — the current branch plus any
    other stale merged locals. Leave genuinely-unmerged branches out.
  - Add a one-line warning: run it **after** archiving, from **outside** this
    worktree (the main checkout), and it must **not** touch any other live session's
    worktree.
  - Remote-branch deletion stays a **separate** hand-off — never fold a
    `git push origin --delete` into this command (see the remote-branch limit below).

  Place this command in (or right beside) the verdict close so it is the last thing
  the user sees. Prefer the session's own worktree-exit mechanism if one exists, but
  emit the command regardless — do not leave the removal as a vague "hand it off."
- **Follow the project's and the user's own git-workflow conventions** — don't
  invent your own. Those rules live in the project's canonical `AGENTS.md` (or
  compatible `CLAUDE.md` adapter) and, if the agent
  has one, the user's global memory: how branches are pushed, which pushes are
  allowed, how local vs. remote branches are cleaned up, when cleanup includes
  pruning. Read those first and defer to them; when a convention is unstated, ask.
- **Remote-branch deletion is the exception** — never delete a remote branch
  automatically. Verify it is safe to delete, then hand the user the exact
  `git push origin --delete <branch>` command to run themselves, unless their own
  conventions say otherwise. Local worktree removal and local branch deletion you
  may run on their go; a remote branch you only ever hand off.

For the **integration decision itself** — merge now, open a PR, or keep the branch
going — defer to `superpowers:finishing-a-development-branch`; invoke it rather
than duplicating that judgment here. The mechanical cleanup above (remove worktree,
delete an already-merged local branch) is what this skill offers to run once that
decision is settled.

### 3. Retro warranted?

Quick test: did anything bite this session — a surprise, rework, a blown estimate,
a repeated correction, scope creep? If yes, a retro is worth it; if the work
matched the plan and nothing bit, skip it and say so. `task-retrospective` owns the
authoritative "When to run this" criteria — defer to it rather than maintaining a
parallel list here.

When one is warranted, offer to invoke `task-retrospective` (in this repo:
`skills/task-retrospective/SKILL.md`), which owns the retro format and the
"force the failure signal" discipline. Do not write a retro inline — hand off.

**If real work is unfinished, a handoff is the other half.** A retro captures
what went wrong for the same reader; it does not tell a *different* reader how to
resume. When Phase 1 leaves work in flight and the conversation is about to be
archived anyway, offer `handoff-doc` (`skills/handoff-doc/SKILL.md`) alongside
the retro. Both, one, or neither can be warranted. The same durability rule
applies: a handoff printed into chat is not a handoff.

**Chat is not durable.** Printing retro notes into the conversation does not save
them — they are lost the moment the session is archived, which is the exact thing
this skill guards against. A retro counts as done only when it is written to a file
(or the user's chosen retro store) that outlives the conversation. If the user
declines to save it, that is their call — but do not let "I put the notes in chat"
stand in for a saved retro.

**A written retro is not enough — its action items must be filed.** A retro
produces follow-up action items, and the retro file itself is not a tracker: it
sits in the retro directory unread, so an action item that exists only as a
checkbox in that doc (or as a line in this chat) is already lost. This is the exact
"parked, not this session's work" wave-off that loses tracked work — naming an open
item and moving on **is** the loss mechanism, not a resolution of it.

This check only applies once a retro has actually been written this session — an
unsaved or undecided retro is the `⏸` case above, and its action items ride with
that decision, not as a separate `⛔`. But when a retro exists, enumerate its open
action items explicitly — list them, don't summarize the count — and check that
each is in one of the three resolved states `task-retrospective` requires
(**filed** in a durable tracker with a reference, **in flight**, or consciously
**dropped**); it owns that discipline in
`skills/task-retrospective/SKILL.md`, "Filing action items".

An open action item in none of those states is an **unfiled item**, and it is a
hard blocker (see the verdict). Offer to file each unfiled item now — into the
user's durable tracker, establishing one first if none exists yet
(`task-retrospective` owns that first-run setup step) — rather than carrying it into
the archive as a checkbox nobody will see again. This phase enforces that the filing
happened; a "filed" that was only asserted, never written, does not count.

### 4. Durable learnings

Surface anything learned this session that is non-obvious and worth keeping past
the conversation — a gotcha, a convention, a footgun, a corrected assumption. For
each, offer the lightest home that fits:

- A note in the user's memory, if the agent keeps one (follow the user's own
  memory conventions — do not save what the repo already records).
- A line in the project's canonical `AGENTS.md` living-doc section, if the repo has that
  convention and the lesson is repo-specific.
- A filed issue/chip for a follow-up that belongs to the repo.

Confirm before writing into a repo or into memory. Don't duplicate a fact the
codebase or git history already captures.

Same rule as the retro: a learning "captured" only by being mentioned in chat is
not captured — it dies with the conversation. If it is worth keeping, it goes into
a file or memory that survives the archive, or it is consciously let go. Chat is
not a store.

## The verdict

Close with a definitive line, scoped **only to the work in this conversation**.
There are three possible states:

- `⛔ Not yet` — a hard blocker: work claimed done but unverified, a dirty/unpushed
  git state (Phases 1–2), scaffolding the session created that is neither removed
  nor explicitly kept by the user (Phase 2; gitignored copies count, though
  `git status` looks clean), **or an open retro action item that is not filed anywhere
  durable** (Phase 3). Name the blocker(s). The action-item block lifts the moment
  every open item is filed or consciously dropped (rationale below).
- `⏸ Your call to make` — Phases 1–2 are clean, but a warranted
  retro or a durable learning genuinely worth keeping past the archive is **unsaved
  and undecided**. Name each pending item and the two ways to resolve it: save it,
  or consciously let it go. Not a hard block — but not a clean green either.
- `✅ Safe to archive` — Phases 1–2 are clean, **every open retro action item has
  been filed or consciously dropped**, AND every warranted retro / identified
  learning has been either **saved** or **consciously released** by the user.

**The distinction that makes this work: "declined" is not "undecided."**

- A retro or learning the user *explicitly chose not to save* is resolved. It does
  not block; note it in one line and let `✅` stand. A retro is not an outlined
  task — never hold the archive hostage to one the user has waved off. But
  "released" means the user accepts the item is lost — **leaving the notes sitting
  in chat is not a release** (see Phase 3): chat does not survive the archive, so
  "I'll just keep it in the thread" is an unsaved-and-undecided item (`⏸`), not a
  conscious drop.
- A retro or learning that is warranted/identified but that the user *has not yet
  ruled on* is **unresolved**. Do not print `✅` over it — that greenlights an
  archive which destroys the exact durable content this skill exists to protect
  (see "Chat is not durable" above). Surface it as `⏸ Your call to make` and make the
  user own the save-or-drop decision before the clean close.

Phase 3 has one `⛔` case and one `⏸` case, and the line between them is
*concreteness*. An **open retro action item that is unfiled** is a `⛔` blocker: the
follow-up is already identified, filing it is cheap, and leaving it unfiled loses
tracked work — so it blocks like unverified work until filed or consciously
dropped. A **warranted-but-unsaved retro, or an identified learning, that the user
has not yet ruled on** is softer: it holds the verdict at `⏸` until they decide,
because they may reasonably decline it. So Phase 4 (and an undecided Phase 3 retro
or learning) never produces `⛔`; only an unfiled, already-existing action item does
— alongside the Phase 1–2 blockers. In every case the gate lifts on a conscious
decision (file it or drop it), not on the follow-up work being completed.

**One thing does belong right at the close:** if Phase 2 found that this session's
own worktree is the leftover to remove, the copy-pasteable multi-line
`git -C <main-checkout>` block from Phase 2 (one command per line, never a single
`cd … && …` line, which gets a Run button) goes here — the last thing the user
sees — with its one-line warning (run it after archiving, from outside the
worktree, never touching another live session's worktree). That is the cleanup they cannot run inline, so it must ship
with the verdict, not get deferred into a vague hand-off. This is the only command
the verdict carries; it is not license to append other to-dos.

The verdict is a yes or a no about *this session's outlined work*, and it stops
there. Do **not** append adjacent improvements, newly noticed drift, or other
things the user could start — even framed as optional, that reopens the thread and
denies the close the user asked for. If something genuinely out of scope is worth
raising, it is a separate question for after the archive, not part of the verdict.

## Keep it lean

This is a gate, not a report. Terse findings, one line per phase where things are
clean. The user invoked this to get to a decision — get them there.
