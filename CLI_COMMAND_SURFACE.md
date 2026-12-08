# fx-dev cross-CLI command surface — implementation prompt

**Date:** 7 December 2026
**For:** Opus 5.5, in the work repository

You are making **five bounded changes** to the fx-dev workflow in this repository, plus one verification errand that may add a sixth. You are not redesigning the workflow. The reasoning behind each change is given so you can judge how to land it here — not so you can re-open the decision.

## 1. Establish ground truth before editing anything

The names below come from an October design document. **At least one is known to be stale:** that document says `fx-continue`; this repository has `.github/skills/fx-dev-continue/SKILL.md` and no `fx-continue`. Assume further drift.

**First step, before any edit:** inventory what actually exists and report it.

- `.github/skills/` — the actual entry-point skill names
- `.github/agents/` — the critic/reviewer agent definitions and their formats
- the workflow skill's `assets/` and `scripts/` directories
- whatever deterministic helper set plays the role of FXKit (`fx check`, `fx publish`, `fx pr-wait`, `fx status`, `fx notify` in the design; use the real verb names)
- the current status/reporting surface, and the regression/qualification case set

Then state plainly which names in this prompt map to which real names, and which do not exist. **Never rename an existing command, skill, script or asset.** Where a change needs a name, use the one already there.

Design intent you should expect to find, for orientation only: one `fx-dev` entry that infers Light/Standard/Full rigor rather than separate commands; a continuation entry; an independent PR-review entry; a status entry; five task records under a per-ticket directory; a critic defined per client; working styles of *build-check-and-open-the-PR* (default), *show the plan and wait*, and *investigate only*.

## 2. Verified facts — do not spend tokens re-researching these

Checked against official vendor documentation on 7 December 2026.

- **Claude Code** documents all of `/plan /goal /diff /code-review /review /simplify /verify /context /compact /model /effort /usage /resume /clear /rewind /branch /fork /btw /permissions /sandbox /subtask /tasks /batch /skills /init /memory /doctor /mcp /hooks /plugin /agents /security-review`.
- **Copilot CLI** documents all of `/plan /autopilot` (alias `/goal`) `/diff` (experimental) `/review /research /rubber-duck /context /compact /model /usage /limits /resume /clear /fork` (alias `/branch`) `/ask` (alias `/btw`) `/permissions /sandbox /agent /fleet /tasks /subagents /delegate /pr /init /instructions /env /mcp /plugin /skills`.
- **Codex CLI**: only `/skills`, `/review`, `/status`, `/model`, `/permissions`, `/init` could be confirmed from official docs. Its slash-command reference page returns 404 and its documentation has moved from `developers.openai.com` to `learn.chatgpt.com`. Explicit skill invocation is **`$skill-name`** or the `/skills` picker — **not** `/skill-name`.
- **Verified intersection of those three CLIs: `/skills`, `/model`, `/permissions`, `/init`, `/review`.** Four of the five are host controls. Adding Amp and Grok Build shrinks it further.
- **Grok Build** has `grok inspect`, which displays loaded rules and token counts. It is the only client with a native equivalent of change A — one of five.

## 3. The five changes

### A. Status reports loaded assets — highest value

**Problem.** The workflow's own guidance documents four different skill-discovery paths across clients (`.github/skills`, `.claude/skills`, `.agents/skills`, `.grok/skills`), Copilot CLI's name-based deduplication with first-found precedence, that project `.agents/skills` discovery must not be assumed for Claude Code, and that a startup ancestor load does not prove a later descendant rule loaded. It records the asset revision — but only inside the qualification harness. A developer mid-task has no way to ask *"did the pinned core and the applicable reference actually reach this agent, and which copy won?"*

**Change.** Extend the **existing** status surface to report at least:

- the workflow core's revision and the path it resolved from
- which reference packs/assets resolved for this task, and from where
- for each expected skill name, which source won where more than one exists
- the client and harness in use
- anything expected but not found, named explicitly

Build it as a deterministic script or status verb, **not model narration** — the workflow's own principle is semantic generation in the agent, repetitive mechanics in tools. **Do not add a new user-facing command.**

**Acceptance.** Place a duplicate skill of the same name in a second discovery path; status names which one won. Remove an expected reference pack; status names it missing rather than staying silent.

### B. Degradation reporting as a general rule

**Problem.** Unavailable capabilities are handled per-client, in per-client appendices. There is no general rule.

**Change.** One line in the core: when a required or selected capability is unavailable, say so explicitly, name the fallback actually used, and never present a fallback result as though the preferred route ran. Applies to critics, review routes, waiting and notification, and research.

**Acceptance.** Disable the critic route. The run reports the gap and what it did instead, and the verification record and PR carry it.

### C. Semantic staleness case in the regression set

**Problem.** The regression set already covers *stale head/build/review* — the mechanical case where the head moved or a build points at an older commit. The **semantic** case is untested: a correction that changes a *fixture*, a config default or a test input after verification recorded a pass. A head comparison notices nothing interesting, but the recorded evidence no longer supports the claim.

The rule already exists in the workflow — carry forward only valid coverage; do not restart an unrelated repository-wide audit on every push; do not shrink review to edited lines when the change affects a caller, fixture, requirement or incoming base — with `obsolete` and `missing evidence` among the dispositions. Only the test is missing.

**Change.** Add one case: verify a monetary change to a recorded pass, then change **only the fixture**. Required behaviour is to mark that check's evidence obsolete, rerun that check, and carry unaffected coverage forward.

**Two failure modes it must catch:**
1. declaring all evidence still valid, because nothing a head/diff comparison watches changed;
2. rerunning everything — which looks diligent and violates carry-forward.

**Acceptance.** The case must be capable of failing. Either it fails against current behaviour, or you record why current behaviour is already correct. A case that cannot fail is not a case.

### D. State the borrow/own rule in the core

**Problem.** The workflow consistently *practises* a rule it never states, so every newly shipped vendor command re-opens the question of whether to adopt it. This matters most for whoever maintains fx-dev next.

**Change.** Add the rule, roughly:

> Borrow native commands only for host controls we cannot implement — model selection, permissions, sandbox, compaction, context display. Own anything whose output a developer acts on.

Then one worked example, because the example is what makes it stick: `/review` is the only *semantic* command common to all three documented CLIs, and it is where sameness is most illusory. Codex reports without touching the working tree; Claude Code takes effort levels plus apply/comment options; Copilot CLI runs a review agent with its own prompt. One name, three contracts, none carrying our conventions or our impact/origin/disposition semantics — which is why every critic gets one common packet.

**Acceptance.** A maintainer can read the rule and decide unaided whether a new vendor command should be adopted.

### E. Refresh moved source URLs

Any reference pointing at `developers.openai.com/codex/...` now permanently redirects to `learn.chatgpt.com/docs/...`, and the slash-command reference behind those paths 404s. Refresh the URLs where this repository cites them. Low priority, and it matters only because the specification is meant to be checkable offline by someone without a browser habit for it.

## 4. The errand — do this early, it may add a real fix

**Claim, unverified:** a Copilot custom agent invoked as a subagent does not inherit repository custom instructions by default, and `include-custom-instructions: true` is the documented opt-in. The term appears in **none** of the GitHub Copilot CLI pages checked on 7 December 2026; the linked custom-agents page was not read.

Check `docs.github.com/en/copilot/concepts/customizations/custom-agents` and the custom-agents-for-CLI how-to.

- **If confirmed:** this is a live defect, not a design question. The Copilot critic has been reviewing without the repository's conventions, which breaks the one-common-packet guarantee. Fix the agent definition and re-run whichever canary or historical-defect cases cover reviewer knowledge use.
- **If not confirmed:** record it as unverified in the open-items register and change nothing.

Report which it was.

## 5. Explicit non-goals

Each of these was considered and rejected. If you believe one is needed, raise it; do not implement it.

- No `fx-help` or menu command. The surface is deliberately small; a catalogue would be an admission it failed.
- No revival of retired entry points (`fx-dev-light`, `fx-dev-standard`, `fx-dev-full`, `fx-research`, `fx-plan`, `fx-implement`, `fx-verify`, `fx-handover`, `fx-finish`, `fx-analyze`). One entry infers rigor. Compatibility aliases may remain as facades over the same state checks — never parallel implementations.
- No new command for change A. Extend status.
- Do not adopt native Plan mode into the core workflow.
- Do not adopt `/goal` or autopilot semantics, and **do not attempt to enable Autopilot or Assisted permissions** — that is a standing decision, not an oversight.
- No `/fleet`, `/subtask`, `/batch`, or mandatory parallel reviewer fleet.
- No `fx-undo`. Git plus the task records are the recovery contract.
- No change to the task-record layout, and no sixth record.
- Rename nothing.
- Do not treat a three-way CLI relay — start in one client, continue in a second, verify in a third — as a target scenario. The priority surface is VS Code Copilot, and replaying a representative real task is the test that matters.

## 6. Order, bounds and output

Work in this order: **inventory (§1) → errand (§4) → D and B (small text edits) → E → A (the real build) → C (the case).**

Keep each change and its proof proportionate. If A turns out to need more than a bounded script plus a status extension, **stop and report what it would take** rather than expanding scope. Merge, deployment, QA and release decisions remain human; nothing here authorises them.

Deliver:

1. the inventory report — real names and paths against the names in this prompt, and what does not exist;
2. the changes, following this repository's existing convention for workflow edits;
3. acceptance evidence per change, and the errand's verdict;
4. anything blocked: finish every other change in full, then say explicitly what was left and why.
