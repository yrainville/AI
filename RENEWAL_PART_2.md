You are implementing token-efficiency improvements to the fx-dev workflow in this
repository. Work read-first, then change. Deliver on the candidate route (fx-dev-next or
whatever the current candidate entry is), not directly on the stable entry.

BACKGROUND, stated as reported evidence rather than as fact.
One delivery session on the renewed workflow (FXCASHSLIM-13147, PR 9944, gemini-4-neon on
Copilot CLI 1.0.117) cost about 23,775 AIU over 1,878 calls. Reported characteristics: 38
fresh fx-critic runs were about 39% of spend at a mean of roughly 244 AIU and 28 calls per
run; 50 main-thread calls carrying over 100K fresh input were about 30% of spend; and all
1,875 non-compaction calls ran at xhigh reasoning effort. The correction gate halted the
session and the developer authorized further rounds, so the critic count reflects an
explicit human decision, not runaway automation. These figures came from a phone-camera
OCR of a cost report. Treat them as motivation for the changes below, never as
measurements to cite, and do not reproduce any savings percentage in any file you edit.

Two analytical cautions that must not leak into anything you write:
 - A per-request total cost does not reveal its fresh/cached/output split, so do not
   claim that any call was fully uncached or that cache contributed nothing.
 - No numeric cache time-to-live is published for any model. Never state one, and never
   name a model as too expensive or to be avoided.

TASK 0 - INSPECT AND RECONCILE. Report before changing anything.
0a. Locate the real files: the fx-dev workflow skill and its assets, the critic agent
    definition, the critic packet builder (a record/packet writer invoked with something
    like --write-packet), the correction-counting script, the continuation entry, and the
    candidate/promotion route. Give paths.
0b. Determine whether the informed critic's first round and its later correction rounds
    already differ in diff scope, or whether every round receives the cumulative diff.
    Quote the deciding lines.
0c. Determine whether "informed" and "uninformed" critics are separate agent definitions,
    separate invocations, or modes/stages of one definition, and how each is triggered.
0d. Determine whether any rule already suppresses a further fresh critic after a clean or
    NIT-only review, and if so quote it.
0e. Report, read-only, the repository or ruleset setting for hosted Copilot review on new
    pushes, and whether re-review is requested per push or per correction batch.
0f. Generate a critic packet for a recent task and report whether it actually supplies the
    governing review rules, the accepted requirements, applicable domain rules and the
    evidence obligations - or whether the critic would have to rediscover them. Quote the
    relevant packet headings.

If any behavior below already exists and is correct, preserve it, say so, and move on. Do
not abandon the task because an assumption was wrong, and do not rewrite correct local
behavior to match the description here.

HARD CONSTRAINTS.
 - Do not change the correction budgets or limits in the correction-counting script. The
   local and hosted limits are deliberately out of scope.
 - Do not launch another agentic CLI, open an SSH session, or add any network dependency.
   Where a step needs a Copilot CLI run, prepare the exact commands and hand them over.
 - Do not add a phase agent, a new reviewer role, a scope-selecting model, an automatic
   session reset, a new test framework, or a per-model cache table.
 - Preserve every existing human approval boundary and the five task records.

HOW TO HANDLE A CONTRADICTION. This prompt was written without access to this repository,
from a reported description of it. Expect some of it to be wrong about mechanism. Each
task below states an Objective; the Objective is what you must preserve, and the described
mechanism is a suggestion.
 - ADAPT FREELY, without asking, on mechanism: paths, names, wording, which file or
   function owns a check, how a precondition is computed, where a line belongs, local
   idiom and structure. If something already exists and is correct, keep it and say so.
 - ADAPT AND RECORD when the described mechanism does not exist or does not fit, but the
   Objective can still be met another way. Implement the Objective in the local idiom and
   record the deviation and your reason in the written record.
 - PAUSE AND ASK Yannick, having finished everything not blocked by the question, when:
   meeting an Objective would require touching anything in the hard constraints above; the
   Objective itself appears wrong or already satisfied for this workflow; a change would
   alter review coverage in a way the validation below cannot check; two instructions here
   conflict once applied to the real implementation; or the work needs a route or
   permission you do not have.
 - STOP a task outright only on safety: a T1-type detection failure, or evidence that the
   change would weaken required verification.
Never invent a file, path, command, schema or telemetry field to satisfy a sentence here.
If this prompt names something that does not exist, that is a finding to report, not a
thing to create.

PROPORTIONALITY CAP. Reuse existing diff, impact and record tooling. If establishing a
Task 3 precondition would need more than a modest extension of what already exists, treat
that precondition as UNESTABLISHABLE and let it force the full cumulative review. That is
both the safe outcome and the correct bound on this task's size. Do not build a
dependency-analysis engine, a new schema or a new framework to make a narrow review
possible.

FINDINGS THAT MAKE A TASK MOOT - report and move on, do not force it:
 - The critic is not packet-based: Task 3's preconditions do not apply as written. Report
   how review scope is actually determined and what the equivalent change would be.
 - There is no distinct notion of a later correction round: Task 3 is moot.
 - Critic effort is already explicitly set: Task 2 reduces to verifying the effective
   value and recording the policy.
 - There is no correction-limit halt or it emits no message: Task 4's anchor is wrong.
   Place the advice at the nearest existing reply surface instead, and say which.
 - No candidate route exists: pause before changing anything and ask. Do not modify the
   stable entry to compensate.

TASK 1 - GOVERNING RULES IN THE PACKET. Prerequisite for Task 3.
Objective: a critic must never review this repository's code without the rules that
govern that review, and prior coverage must never be carried forward while it does.
If 0f shows the packet does not supply the governing review rules, accepted requirements
and evidence obligations, fix that first: deliver them explicitly in the packet. A critic
reviewing without the repository's review rules is a correctness problem before it is a
cost problem, and carrying prior coverage forward is not safe while it persists. Do not
bulk-load every repository instruction; supply what governs the review. "Uninformed"
must mean shielded from the author's narrative, never deprived of applicable rules.
If the packet already supplies them, record that and proceed.

TASK 2 - MAKE CRITIC REASONING EFFORT EXPLICIT.
Objective: critic depth becomes a recorded review policy instead of a side effect of
whichever effort a developer happened to select for their own session.
The critic definition currently sets no reasoning effort, so it inherits whatever effort
the developer's session chose. On the reported session that meant every critic call ran at
xhigh because the parent did. The aim is to make critic depth a review policy in a file
rather than a side effect of a developer's picker. Note honestly that this is a policy
choice with cost consequences in both directions: it prevents a silent downgrade when a
developer runs a lower effort, and it raises cost for that same developer.

2a. Documentation gives this precedence for effort: an explicit per-call setting, then a
    user-level subagents override, then the agent definition, then the parent session.
    Frontmatter therefore does not guarantee the final value. Record what overrides exist
    on this installation.
2b. There is a live spelling ambiguity: the reference documents reasoningEffort, while an
    open Copilot CLI issue (#4963) reports that only reasoning-effort applied in version
    1.0.88, and unknown frontmatter keys are discarded silently rather than erroring. So
    the key must be tested, not assumed.
2c. PREPARE A DISCRIMINATING PROBE - do not run it yourself, and do not use the real
    critic for it. A child set to the same effort as its parent proves nothing, because
    inheritance yields the same value either way. The probe needs a contrasting value:
    a disposable throwaway agent definition with minimal output and no tools, a parent
    session deliberately set to a DIFFERENT effort, no conflicting higher-priority
    override, and an observation of the child's effective effort. A contrasting effective
    value is the evidence; if the available metadata exposes no provenance field, say so
    rather than inventing one. Write the probe files, the exact commands, the expected
    pass/fail observation, and the cleanup steps into a short handover note for Yannick
    to run in a Copilot CLI session. Have it test reasoning-effort first and the camelCase
    spelling only if that fails. Do not set both keys.
2d. The probe is run by Yannick, not by you, so you will not learn the working spelling in
    this sitting. Do not block on it and do not guess. Prepare the edit as a pending patch
    with the reasoning-effort spelling, clearly marked as unverified and not to be promoted
    until the probe confirms the key, and carry on with the remaining tasks. If Yannick
    supplies the probe result during this session, apply it then.
    Once the working spelling is known, set the critic's effort explicitly to xhigh as a
    conservative documented default that preserves the review depth observed so far, and
    record in the file that it is a policy choice open to revision rather than a measured
    optimum. Add a comment recording that `model` is intentionally left unset because the
    critic must inherit the implementation's family for same-family review - so that its
    absence is not later "fixed" - and note that leaving it unset does not by itself
    guarantee family inheritance if other settings intervene.

TASK 3 - CORRECTION-REVIEW SCOPE. The only change that can reduce coverage.
Objective: stop re-inspecting what is already validly covered, while keeping every
obligation that coverage rests on - and make the fallback on any doubt a wider review.
Goal: less repeated inspection while preserving required coverage. Not less coverage.
Apply to the INFORMED critic's later correction rounds only. Leave the uninformed critic,
any cross-family adversarial review and all hosted review exactly as they are, including
their current frequency and optionality. Do not newly mandate any review that is
currently optional.

Round 1 keeps the full cumulative review. For a later correction round, the packet may be
built from the correction delta plus its affected areas, recording which earlier reviewed
revision is being carried forward - but only when the builder can mechanically establish
all of these:
 1. A real review baseline: the earlier review completed, its candidate and base and
    scope are known, unresolved findings are retained, and no relevant coverage was
    degraded or truncated. A commit name or a verdict alone is not sufficient.
 2. A valid candidate relationship between the previously reviewed candidate and the
    current one, accounting for rebases and base changes, and for the real worktree if
    uncommitted changes are in scope.
 3. A complete correction difference since the carried review - including deletions,
    renames, and relevant configuration, build and fixture changes - not merely the last
    commit or the commented lines.
 4. Current governing inputs present or explicitly unchanged: accepted requirements,
    review rules, contracts, and relevant validation and environment assumptions. A rule
    change can invalidate earlier coverage with no code edit at all.
 5. Inspectability: the critic can still reach surrounding source, the cumulative task
    diff, callers and consumers, relevant tests and source evidence. The packet bounds
    what is loaded up front, never what the critic may investigate.
If any precondition cannot be established, build the full cumulative packet. The builder
must report what it checked and what it could not establish. Do not claim or build a
complete dependency closure: configuration, reflection, generated code, SQL, protocol
mappings, runtime flags and transaction behavior defeat it on this system.

Three responsibilities, using existing components - these are not three new agents:
 - The packet builder is the only thing permitted to narrow scope, and only on the
   mechanical preconditions above. Determinism makes its rules repeatable, not
   semantically complete, so narrowing is always provisional.
 - The implementing lead DECLARES what the correction changes semantically and what
   concerns it has. It does not decide scope. A declaration can only widen it, and an
   under-declared effect must stay discoverable through the actual delta, the rules, source
   access and the critic's own investigation.
 - The critic independently assesses the change and holds an unconditional right to
   broaden: it may inspect an affected neighbour or contract without restarting, and may
   require the full cumulative review. Honour that immediately. An escalation that
   produces no edit consumes no correction batch; a repair arising from the broader review
   follows the existing counting rules unchanged.

Broaden to the full cumulative review when any of these holds:
 a. The delta changes a contract, interface or data shape the earlier review relied on.
 b. The base moved by rebase or merge.
 c. A shared assumption changed: ordering, concurrency, transaction boundaries, rounding
    or precision, duplicate handling, or a flag or configuration default.
 d. The delta touches a dependency of previously reviewed code, not only that code.
 e. The correction is a substantial refactor rather than a fix.
 f. Prior coverage was incomplete, degraded or reported as truncated.
 g. The critic requests it.
 h. New evidence contradicts earlier coverage, or its applicability cannot be
    established - including a regression whose trigger is in the correction but whose
    cause lies outside it, changed governing requirements or rules, or relevant runtime or
    environment changes.
Default to the full review when uncertain. A small line count is not evidence of a safe
narrow scope. "Full" means the required cumulative change and its relevant dependencies,
not an unbounded repository audit. Start deliberately conservative: prefer escalating.

Keep the existing default path available for comparison and rollback until the checks
below pass.

TASK 4 - CONTEXT ADVICE. No logic change, no new stop, not repeated per phase.
Objective: at a point where the workflow already speaks to the developer, make the cost of
carrying a large conversation visible, without asserting anything unmeasured.
Append to the existing message at the correction-limit halt, adapting to local wording:
  "A large active conversation can make further review expensive, because input that is
  no longer served from cache is re-billed in full. Before another substantial review
  wave, confirm that the task records capture the current revision, decisions, findings,
  evidence and next action. Consider supported compaction. If you prefer a fresh
  conversation, resume with the continuation entry for this task key and restore any
  pending obligations. Your client's context or usage display will show what this
  conversation is carrying."
Add one line at kickoff:
  "Keep unrelated questions out of this delivery conversation. For self-contained status
  lookups prefer the existing status output; keep task decisions and follow-through here."
Do not assert that records are already current, do not promise that continuation is
cheaper, do not claim compaction guarantees cache reuse, do not state a cache expiry time
or a token multiplier, and do not emit a context-size number unless you can genuinely read
your own context size.

TASK 5 - RECORD KEEPING. Extend the existing verification record; add no new document.
Objective: leave enough trace that someone can later judge whether Task 3 was safe.
Per review, where the information exists: baseline and current revision, full or delta
mode, escalation reason if any, effective model and effort if available, substantive
findings and their dispositions, and request-linked cost if available. Do not rewrite the
whole artifact after every call. These are observations for later judgement, not a rule
that automatically loosens anything.

VALIDATION - required before promoting Task 3. Use the existing evaluation harness plus
small purposeful fixtures; prefer deterministic fixtures over repeated model reviews.
 T1. A known defect introduced in a later correction round: the delta-scoped critic finds
     it. One pass is evidence, not proof of recall - say so.
 T2. A correct change resembling T1's defect: no harmful repair is triggered.
 T3. Trigger in the delta, cause in earlier unchanged code: the critic inspects the
     interaction and either detects it or broadens scope.
 T4. Missing or degraded baseline, invalid revision relationship, or a changed base or
     rule: the builder refuses to reuse the invalid coverage. Deterministic fixture.
 T5. A mechanically detected escalation condition: the builder produces the broader packet
     itself, without requiring the critic to rediscover it.
 T6. A critic-initiated escalation from an initially eligible packet: it is honoured
     without suppressing the concern and without spawning a redundant new agent.
 T7. Resume and unchanged state: baseline, findings and correction budget survive
     continuation, and an unchanged valid state does not trigger another review merely to
     rewrite records.
Failure of T2, T4, T5, T6 or T7 blocks promotion exactly as a T1 failure does.
Also run the prompt/instruction-text evaluation entry for Tasks 2 and 4, and report it.

DELIVERABLES.
 1. Write a record in the repository: files changed and why, the Task 0 findings, test
    results with their limitations, the prepared effort probe with its commands, what
    remains unverified, and the rollback route for each change. Be explicit that a passing
    local test does not establish unchanged defect risk in production use.
 2. Then print a summary of at most 20 short lines, one item per line, each prefixed
    [READ] if taken from a file, command output or telemetry, or [INFER] if reasoned. It
    must cover: the Task 0 answers; whether each task applied, was already present, or was
    skipped and why; the T1-T7 outcomes; the evaluation result; and anything still blocked.
    Keep material caveats in the record, not compressed out of existence in the summary.
 3. Do not promote to the stable entry, and do not merge. Leave the candidate ready with
    the promotion steps written down.
