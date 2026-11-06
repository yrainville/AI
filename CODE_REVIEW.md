# FXDev code review strategy recommendations

5 November 2026

FXDev should keep its autonomous delivery workflow and strengthen the contracts connecting implementation, verification, PR writing and human review. The best fit is a shared review policy, a fresh same-family critic that searches broadly and validates its findings, and a PR description checked against the final code and evidence. Hosted Copilot adds another review after publication. Optional cross-family criticism and the human PR walkthrough serve different purposes and should have distinct commands.

The highest-value changes are explicit delivery of review instructions to every critic, separate treatment of defects and missing evidence, review of removed behavior and affected consumers, and verification of the PR explanation itself. Several of these mechanisms already appear in the October v6 handoff. Preserve that work and reconcile it with the improved files in the work repository before changing them. The recommendations below are a design for qualification, not a claim that one prompt or model combination has been measured as optimal.

# Recent workflow and current decisions

## The relevant October material

The recent-file inventory used the requested twenty-day window relative to 5 November. It found eight FXDev documents modified on 27–29 October: the portable delivery plan, its two peer reviews, the v3 delivery plan and operating core, the v5 build specification, Claude's final v5 feedback, and the v6 implementation specification. The 5 November `CTLCTL-supervisor.md` concerns a separate supervision product; it does not define the FXDev review procedure.

The [v6 handoff](FXDEV_FINAL_OFFLINE_IMPLEMENTATION_SPEC_v6_20261028.md) explicitly supersedes v1–v5 as implementation direction. Its most relevant provisions are decisions D01–D14, requirements R01–R18, sections 3, 5, 6 and 9, and Appendices B and C1. The [final Claude feedback](FXDEV_v5_FINAL_FEEDBACK_CLAUDE_20261028.md) explains the emphasis on concrete runtime instructions, review-rule canaries, scoped simplification and useful PR output. The [earlier portable plan](FXDEV_PORTABLE_DELIVERY_PLAN_20261027.md), especially sections 6–10 and 13, supplies detail on evidence dependencies and human walkthroughs. Older proposals are historical context where v6 has settled a question.

These are handoffs and design records. This research did not inspect the current JavaSLIM implementation, enterprise settings or installed client behavior. A work-side implementation should begin with a short covered / partial / missing / better locally / conflict / unverified comparison against the actual files. An already superior local implementation should survive that comparison.

## Reconcile the current request with v6

| Concern | October v6 direction | Direction for this review strategy |
|---|---|---|
| Intake | A short initial form, investigation, then material follow-up questions | Make the normal maximum explicit: initial batch, then at most one researched clarification batch. Later questions are reserved for real blockers or changed intent. |
| Defaults | Optional choices can have recommendations; material ambiguity cannot disappear into defaults | Omitted optional preferences use displayed defaults after the user replies. Unanswered material business choices remain unresolved. Silence does not accept a decision. |
| Execution | Autonomous phases, with a brief plan and no repeated phase approvals | Preserve start protocol → research → planning → implementation → verification → handover → finish. The initial targeted discovery prepares the second question batch. |
| Local verification | Deterministic evidence plus fresh same-family criticism for Standard/Full | Keep adversarial verification on every delivery task and scale its depth. Use a fresh native critic as the normal implementation; do not quietly exempt consequential small changes. |
| Extra adversarial review | v6 combines this with `fx-pr-review` | Use `/fx-adversarial-review` for optional additional independent criticism, including the user's choice of another family. |
| Human walkthrough | Handover is the explanation presented in the PR | Use `/fx-pr-review XXXX` to help a human understand and inspect that PR. Default to explanation and investigation, without taking ownership of repairs. |
| Completion | Bounded corrections, current evidence, required human approvals preserved | Present a PR with a useful description and truthful status. Publication, readiness for review, merge, QA acceptance and deployment remain distinct. |

The command distinction follows the current request, which takes precedence over the October naming proposal. Older invocations can remain compatibility aliases if they preserve intent and do not unexpectedly enable editing.

# Lessons from vendor sources

## Adopt mechanisms with clear provenance

| Source | Useful published mechanism | FXDev adaptation |
|---|---|---|
| [OpenAI Codex review rubric](https://github.com/openai/codex/blob/2f02d8461deac546ab0fdaafc23ee98e5fd48c3a/codex-rs/prompts/templates/review/rubric.md) | Actionable defects, identifiable affected code, concise comments, real rule attribution, and a valid empty findings list | Set a high evidence threshold for reported defects. Do not copy its binary correctness verdict into FXDev's overall readiness decision. |
| [OpenAI repository review rules](https://developers.openai.com/blog/custom-code-review-rules-for-codex) | Short scoped invariants, an explicit safe alternative, and evaluation with violations and safe counterexamples | Start with a few consequential JavaSLIM rules. Check applicability and ordinary bug detection as well as rule compliance. |
| [Anthropic official review plugin](https://github.com/anthropics/claude-plugins-official/blob/1aa4a4b10e6c5e8694d0f72a03dbac4e93bcafd8/plugins/code-review/commands/code-review.md) | Separate discovery and validation, scoped project guidance, deduplication and separate control over posting comments | Reuse the discovery/validation separation. Keep FXDev's broader investigation of conditional failures. |
| [Anthropic PR Review Toolkit](https://github.com/anthropics/claude-plugins-official/blob/1aa4a4b10e6c5e8694d0f72a03dbac4e93bcafd8/plugins/pr-review-toolkit/commands/review-pr.md) | Distinct perspectives for correctness, tests, errors, types, comments and simplification | Select perspectives by risk. They can be sequential passes within one critic; each does not require an agent. |
| [Claude Code team's review practice](https://claude.dev/blog/solving-code-review-at-anthropic/) | Visible verification output, fresh criticism, concise owner guidance, bounded correction review and incident-based evaluation | Retain the corresponding v6 mechanisms and qualify their effect locally. Keep FXDev's human approval and release boundaries. |
| [Google review guidance](https://google.github.io/eng-practices/review/reviewer/looking-for.html) | Examine design, user behavior, concurrency, unnecessary complexity and whether tests would fail for broken behavior | Review the intended outcome and test oracle, including interactions beyond the changed lines. |
| [Google change descriptions](https://google.github.io/eng-practices/review/developer/cl-descriptions.html) | Explain what changed and why, preserve useful context, and refresh the description after review changes | Make `handover.md` the maintained explanation and check its PR projection against the final candidate. |
| [Google Gemini review customization](https://docs.cloud.google.com/gemini/docs/code-review/style-guide) | Repository conventions augment a general reviewer through a natural-language style guide | Keep the domain policy portable. Add a Gemini-specific adapter only if that surface becomes supported. |
| [xAI project rules](https://docs.x.ai/build/features/project-rules) and [skills](https://docs.x.ai/build/features/skills-plugins-marketplaces) | Project instruction discovery and reusable skills | Deliver the same policy through the approved Grok route and test actual consumption. These pages establish integration mechanisms, not a complete Grok defect rubric. |

## Departures that matter for FXDev

The pinned Anthropic plugin skips draft PRs and PRs it has already commented on. It also excludes issues dependent on particular inputs or state, and one discovery role is restricted to the diff. These are poor defaults for FXDev: draft review is useful, corrections need renewed examination, and financially consequential defects often require particular timing, amounts or configuration. Borrow its validation mechanism without importing those restrictions. The plugin's assumption that tools always work also conflicts with FXDev's need to distinguish unavailable evidence from a successful check. [Official plugin](https://github.com/anthropics/claude-plugins-official/blob/1aa4a4b10e6c5e8694d0f72a03dbac4e93bcafd8/plugins/code-review/commands/code-review.md)

Codex's default focus on newly introduced defects is a useful scope control. Extend it only for a demonstrated causal connection: an old defect made reachable by this change, an old assumption invalidated by the new contract, or a preservation obligation the task explicitly undertook. A pre-existing defect in a touched function is not automatically this PR's responsibility. Likewise, an issue can have its root cause in an unchanged caller while the candidate introduces the triggering change. Keep both locations in the evidence. [Codex rubric](https://github.com/openai/codex/blob/2f02d8461deac546ab0fdaafc23ee98e5fd48c3a/codex-rs/prompts/templates/review/rubric.md)

The attachment's prompt archives are discovery leads, not vendor specifications. The extracted fragments are versioned pieces rather than one verified current runtime. Their useful ideas can be expressed as original FXDev procedures and evaluated against primary guidance. Do not make extraction of hidden prompts, wholesale prompt copying or ongoing monitoring of leak repositories an operational dependency. In particular, the inspected medium/max fragments use upper bounds on candidates and findings; they do not establish a minimum-findings rule. FXDev should impose neither a minimum count nor a cap that silently hides material findings.

# Review roles and the autonomous path

## Give each surface one job

| Surface | Primary job | Normal output | Authority |
|---|---|---|---|
| Verification inside `/fx-dev` | Challenge the implementation and its evidence before handover | Validated defects, evidence gaps, coverage and repair decisions | Critic reports; the author performs authorized in-scope repairs. |
| GitHub.com Copilot review | Examine the published candidate with repository guidance | Hosted comments and review event, retained with revision identity | Review feedback does not authorize arbitrary changes or replace required human decisions. |
| `/fx-adversarial-review` | Independently challenge the current candidate when requested | Additional findings and limits, using the same finding semantics | Review-only by default; explicit sequential takeover can enable repairs. |
| `/fx-pr-review XXXX` | Help a human understand, inspect and decide about a PR | An orientation, causal walkthrough, evidence and answers to questions | No edits, public comments, approval or merge merely because a walkthrough was invoked. |

All four share the same definition of a defect and the same domain knowledge. They need different procedures and outputs. A human walkthrough can discover a real defect; it records that concern without silently becoming an implementation session.

## Preserve the requested interaction

```mermaid
flowchart TD
  A[fx-dev request and initial questions] --> B[User reply and displayed optional defaults]
  B --> C[Targeted discovery]
  C --> D{Material choices remain}
  D -->|Yes| E[One researched question batch and user reply]
  D -->|No| F[High level plan]
  E --> F
  F --> G[Start protocol and research]
  G --> H[Planning and implementation]
  H --> I[Checks and fresh same-family criticism]
  I --> J{Supported defect or required evidence gap}
  J -->|Repair within scope and budget| H
  J -->|Mandatory proof unavailable| K[Checkpoint and actionable blocker]
  J -->|Ready for handover| L[Handover and PR description check]
  L --> M[Finish and authorized draft publication]
  M --> N[Jenkins and hosted Copilot review]
  N --> O{Current results support readiness}
  O -->|Bounded correction needed| H
  O -->|Yes| P[PR ready for human review]
  O -->|Unavailable or unresolved| K
```

The high-level plan is informational in normal delivery mode. It should say what outcome will change, what must remain stable, the main implementation approach and the deciding checks. Preserve explicit plan-first and investigation-only choices without adding another approval to ordinary delivery.

Initial discovery can use read-only repository and ticket inspection before the start protocol's consequential actions. Full Research and Planning then consolidate those facts into the existing records. Do not repeat the discovery work merely because a phase name changed. A later real blocker can still require a question; the two-batch limit controls routine interviewing, not the concealment of a newly discovered business decision.

# A shared review contract

## Separate policy from execution

Use root `REVIEW.md` for stable priorities, applicability, the reporting threshold and continuation rules. Put domain detail in the existing scenario or architecture packs. A shared review procedure explains how to inspect a candidate and validate findings. Thin client adapters deliver those assets through each approved harness. Keep the full research report out of routine task context.

| Asset or existing equivalent | Responsibility |
|---|---|
| `REVIEW.md` | What matters, what qualifies as a finding, scope and noise rules |
| Domain and scenario packs | Actual invariants, exceptions, examples, deciding evidence and authoritative references |
| Shared review procedure | Candidate inspection, selected perspectives, validation and output contract |
| `AGENTS.md`, `CLAUDE.md`, Copilot instructions and client adapters | Concise routing to the correct shared policy and applicable references |
| Existing `fx-dev` entry | Intake, autonomy, selected rigor and invocation of verification |
| Existing `fx-adversarial-review` entry | Optional additional criticism and explicit review-only/takeover semantics |
| Existing `fx-pr-review` entry | Human orientation, guided inspection and explanation |
| Handover renderer and PR template | Reader-facing explanation, managed updates and preservation of human additions |

Do not maintain several independently edited copies of the financial rules. If an installed native review route cannot reliably consume a referenced file, the adapter can supply the necessary content directly or use a controlled generated projection. Record its source revision and check for drift.

Current Claude documentation explicitly says local `/code-review` follows `CLAUDE.md` and does not read `REVIEW.md`; the latter configures its managed GitHub service. A generic `/code-review` invocation therefore does not establish FXDev policy coverage. Also, report-only instructions are not a sandbox. [Claude local review documentation](https://code.claude.com/docs/en/code-review-local)

For Grok, the documented `allowed-tools` skill field does not grant or restrict tools. Its documented `explore` subagent has read/list/search capabilities without shell or edits. Use actual runtime permissions when a preventive restriction is required; permit deterministic checks through a separately approved route when the critic itself cannot run them. Test the installed behavior rather than assuming frontmatter enforces it. [Grok skills](https://docs.x.ai/build/features/skills-plugins-marketplaces), [Grok subagents](https://docs.x.ai/build/features/subagents)

## Supply a complete but focused packet

The orchestrator assembles the packet. Developers should not hand-copy it between agents. Use exact paths and revisions, fetch the relevant contents, and let the critic inspect source beyond the packet when needed.

```text
Task and review scope
  Accepted outcome; important preservation requirements; unresolved decisions
  Repository; intended base; merge base; candidate revision
  Working changes included, if any, and their reproducible identity

Required context
  REVIEW.md and shared review procedure at identified revisions
  planning.md; relevant scenario and architecture sections; approved exceptions
  Actual diff, including deletions, renames and relevant generated outputs
  Material unchanged callers, callees, consumers and configuration

Evidence and continuation
  Checks observed; inputs and environment; results and accessible output
  Independent expected values or other oracle; limitations and unavailable proof
  Previous reviewed baseline; findings and dispositions; complete correction delta

Execution
  Selected review perspectives and remaining budget
  Allowed tools; report destination; no repair/publication authority for the critic
  Required findings, evidence gaps and coverage result
```

The critic should receive authoritative intent and the evidence needed to challenge it, without inheriting the full implementation conversation as its main context. The PR description and author summaries are claims to verify. Fresh context reduces conversational anchoring; it does not establish statistical independence or eliminate shared model blind spots.

Record a compact coverage result: what was inspected, which important interactions were traced, what could not be accessed and which checks were actually executed. A filename list or a model's assertion that it read everything is insufficient evidence of useful review. Canaries and known defects test whether the supplied knowledge affects the result.

# Discovery and finding validation

## Search through distinct perspectives

Begin with a brief independent map of the required behavior and the main failure surfaces. Then inspect every material diff hunk with its enclosing logic. Select deeper perspectives from the change; do not run a universal checklist against every file.

1. **Changed behavior:** identify inputs, states, boundaries, timing and platforms under which the new logic could violate the task.
2. **Removed behavior:** identify the purpose of each removed guard, error path, test or configuration condition. Establish where that obligation is preserved or why its removal is intentional.
3. **Interactions:** trace actual callers, consumers and data contracts. Check changed preconditions, return values, exception behavior, transactions and ordering.
4. **Evidence:** inspect what the tests assert and where expected values come from. Check whether the important failure could occur while the tests stay green.
5. **Selected specialist concerns:** inspect money, idempotency, partial failure, time, configuration, security or performance when relevant.
6. **Scope and explanation:** identify unnecessary complexity and material discrepancies between code, comments, task intent and the PR explanation.

Search can produce uncertain candidates internally. Public defect reporting requires validation. Keep reasoning in concise claims, evidence and decisions; the record does not need hidden chain of thought.

The official test-analysis agent usefully focuses on behavioral coverage, negative cases and whether a test would prevent a specific regression, rather than maximizing a coverage percentage. Adopt that focus. [Anthropic test analyzer](https://github.com/anthropics/claude-plugins-official/blob/1aa4a4b10e6c5e8694d0f72a03dbac4e93bcafd8/plugins/pr-review-toolkit/agents/pr-test-analyzer.md)

Its silent-failure specialist is useful as a search lens, but its fixed logging stack and blanket severity rules belong to its own context. For FXDev, a swallowed exception is a candidate whose consequence must be established. An intentional safe fallback is not automatically a critical bug. [Anthropic error-handling agent](https://github.com/anthropics/claude-plugins-official/blob/1aa4a4b10e6c5e8694d0f72a03dbac4e93bcafd8/plugins/pr-review-toolkit/agents/silent-failure-hunter.md)

## Validate before recommending a repair

For each candidate, try to disprove it: look for an existing guard, an intentional contract change, a transaction that makes the proposed interleaving impossible, or a test that already covers the scenario. Name the actual consumer or execution path. Use a small reproduction or targeted test when needed and permitted; a complete static proof can establish a defect without reproducing it in production.

Use these FXDev statuses:

| Status | Meaning | Action |
|---|---|---|
| Confirmed | Evidence establishes a reachable trigger and wrong outcome or a concrete governing-rule violation | Report as a defect; the author checks and repairs it within scope. |
| Plausible | A credible mechanism exists but reachability, environment or a deciding premise remains uncertain | Report material uncertainty separately, with the smallest confirming check. Do not call it a proven defect or silently repair it. |
| Refuted | Source, contract or observed evidence defeats the claim | Retain a short disposition when material; exclude it from active defects. |

A separate fresh validator is valuable for consequential or disputed candidates when the harness supports it. It is not necessary to create one agent per suspicion. The minimum portable procedure separates discovery from a deliberate validation pass; record whether validation used a fresh context. The author still adjudicates the returned claim.

Plausible high-impact risks deserve visible attention. If the unresolved premise prevents a mandatory acceptance check, the task is blocked by an evidence gap. Otherwise disclose the residual risk proportionately. This avoids both guessing that a defect exists and converting uncertainty into a clean pass.

## Keep classification dimensions separate

Preserve v6's Important versus optional distinction. Add validation status without turning severity, origin and proof into competing labels.

| Dimension | Record |
|---|---|
| Kind | Defect, missing required evidence, material decision, or optional improvement |
| Impact | Consequence and urgency; retain the source's original severity label |
| Validation | Confirmed, plausible or refuted |
| Origin | Introduced; pre-existing but implicated; unrelated pre-existing; uncertain |
| Disposition | Fix; disproved; duplicate; intentional; approved follow-up; obsolete; needs decision; unresolved |

A numeric model confidence is not a calibrated probability. It cannot replace the trigger and evidence. A missing test is Important when it leaves required behavior or a consequential risk unsupported; it is not automatically a proven implementation defect. Pure style handled by tools should stay out of the semantic findings.

The internal record can remain a structured section in `verification.md`:

```text
ID; source and review round; reviewed candidate/base
Kind; impact and original severity; origin; validation status
Trigger -> actual outcome -> required outcome
Changed trigger location; root-cause location when different
Code/test/output evidence; applicable rule or requirement when relevant
Missing premise or confirming check, if any
Disposition and rationale; correction identity; revalidation result
```

Local adapters may use JSON if useful. Preserve a native tool's required schema when it cannot be changed, and keep FXDev metadata in the orchestrator's record. A genuine ordinary bug does not need an invented repository-rule citation. Group repeated instances of the same demonstrated cause while preserving distinct triggers and remedies.

# Verification depth and financial evidence

## Scale work by consequence

Light work gets focused deterministic checks and a short adversarial review of the actual change. Standard work normally uses one fresh same-family critic with the selected perspectives and candidate validation. Full work extends the interaction tracing, oracle checks and relevant specialist review; a final gap sweep checks important obligations not covered by earlier perspectives. These are internal choices, not another intake questionnaire.

A two-line change to monetary rounding, a deduplication key or a transaction boundary may need Full scrutiny. A documentation change can also be consequential when it alters operational instructions or review policy. Line count and a request for speed do not determine rigor.

Additional reviewers are justified by a concrete uncovered risk, useful expertise or measured improvement. Do not make a four-agent fleet or model voting a prerequisite. Schedule any permitted concurrency within the existing CPU/RAM and task budgets, accounting for peak demand and other active work. A required fresh critic that is unavailable is a capability gap; do not relabel author self-review as an independent review.

## Select the domain proof that can decide the task

| Change surface | Failure to investigate | Deciding evidence to select from existing packs |
|---|---|---|
| Amounts, rates, scale and rounding | Wrong currency orientation, sign, precision or boundary result | Independently established expected values; boundary and negative cases; explicit rounding convention |
| Mapping and representation | Correct-looking value with wrong downstream meaning, null semantics or units | Producer-to-consumer trace and representative contract fixtures |
| Idempotency and retries | Lost acknowledgement or overlapping requests create duplicate effects | Relevant replay/interleaving evidence and persistence/identity trace |
| Transactions and partial outcomes | A booking succeeds while acknowledgement or downstream publication fails | Commit/rollback and recovery scenarios; explicit outcome distinctions |
| Time and cutoffs | Wrong business date, timezone, daylight-saving transition or calendar boundary | Approved calendar/time examples and boundary behavior |
| Flags and configuration | Disabled feature changes behavior; precedence differs across environments | Enabled and disabled cases, configuration resolution and mixed-version assumptions |
| Ordering and concurrency | Event reordering, stale state, races or broken resource ownership | Reachable interleaving and state-transition analysis; targeted executable evidence where needed |
| Performance | Extra downstream calls or repeated work multiplies latency | Representative operation/call counts or measurements under a stated workload |
| Replay and migration | Agreement with the old system conceals a shared error or an unapproved difference | Preserved oracle provenance, independent expectations and QA-owned exception adjudication |
| Security and data handling | Sensitive data exposure, changed permissions or unsafe external effects | Applicable threat boundary, access behavior and approved security checks |

These are routing categories, not newly asserted JavaSLIM business rules. Exact invariants, tolerances and exceptions must come from the authoritative work-side sources. The critic must be able to identify when an oracle or required external environment is missing.

# PR descriptions as part of verification

## Maintain one explanation of the delivered change

The PR description is the main review entry point. It should let a colleague understand the problem, the changed behavior, the causal code path, the evidence and the main remaining judgment without opening five phase files. Links provide depth; they should not carry the whole explanation.

Keep `handover.md` as the source of the stable explanation and render its reader-facing sections into the existing managed PR region. Preserve human additions. Current remote check/review receipts belong in a managed status area or operational state, so their arrival does not require a commit merely to record the review of that commit. This retains v6's convergence design.

Use the existing template with these refinements:

```markdown
## What changes
[Concrete trigger and previous behavior, followed by the new behavior.]
[Important preserved behavior and any user-visible enablement condition.]

Risk and review focus: [Main exposure; the decision or path worth inspecting.]

## How it works
1. [Entry and decision, with a current code link.]
2. [State or invariant and failure handling, with a current code link.]
3. [Downstream effect and deciding test, where applicable.]

## Choices worth reviewing
[Consequential choice, relevant alternative and reason. Omit if empty.]

## Testing and gaps
| Evidence | Observed result and revision | Scope or limitation |
|---|---|---|
| [Exact local command or check] | [Actual result and accessible output] | [Behavior established] |
| [Jenkins run] | [Current candidate result or pending state] | [Environment and coverage] |
| [Local critic and hosted review] | [Reviewed revision and disposition] | [Material omissions] |

[Any mandatory missing proof or material residual risk remains visible here.]

## How to undo
[Applicable revert, flag or configuration route, with dependencies and limits.]

## Since the last review
[Meaningful corrections and which prior evidence they affect. Omit initially.]

[Links to detailed task records and the full diff.]
```

Use a short causal explanation, not a file inventory. For example, an illustrative retry fix might begin: “When acceptance succeeds but the acknowledgement is lost, a repeated request can create another booking. The change reuses the persisted request identity before retrying submission.” That describes hypothetical behavior, not an observed JavaSLIM defect or a verified design. An actual PR must replace it with its established facts and code links.

The useful size depends on the change. Prefer a few readable paragraphs and selected links for ordinary work; do not enforce a word quota or hide a complex financial decision to meet a short template. A reviewer can inspect any part of the diff beyond the suggested reading path.

## Verify the explanation against the final candidate

Add an explanation check inside existing Verification/Handover responsibilities:

1. Compare each material behavioral claim with the final diff and accepted intent. Look for omitted behavior as well as overstated claims.
2. Check that the reading path reaches the actual decision, changed state, failure handling and consumer. Confirm that links resolve to the described revision.
3. Match evidence claims to observed commands, receipts and inputs. Separate local execution, Jenkins, static reasoning and model criticism.
4. Check the stated preservation, flag-off behavior, rollout conditions and undo limits. A revert does not necessarily reverse persisted trades or migrated data.
5. Ask whether a colleague could identify the principal risk and what remains to decide from the description alone.

The critic can flag an incorrect explanation as an evidence or documentation defect without claiming that the runtime code is broken. After a material repair, refresh the affected explanation. A polished description must never become evidence for itself.

Prepare the draft reader-facing explanation before invoking the fresh critic, so the same review can compare intent, code, tests and the proposed account. Handover then finalizes that reviewed explanation. If final edits change a material claim, run a targeted check of the changed claim and its supporting evidence; do not create a second full review ritual for copy editing.

Use revision-specific repository links in the PR. Avoid the author's local paths, inaccessible transcripts and private agent memory. Where external output is unavailable to a reviewer, provide an approved concise result and its provenance while keeping the limitation explicit. Google's guidance similarly treats the description as a durable record of what and why, and calls for reviewing it after the change evolves. [Google change descriptions](https://google.github.io/eng-practices/review/developer/cl-descriptions.html)

# Hosted Copilot review

## Configure useful analysis through supported inputs

GitHub documents that hosted review reads instructions and skills from the PR head branch, including `REVIEW.md`, `AGENTS.md`, `CLAUDE.md` and `GEMINI.md`. Review skills belong in `.github/skills`; review-focused names and descriptions help selection. Use available skill attributions and review-session logs when qualifying the route. Presence of a file does not prove effective use on a particular review. [GitHub review documentation](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review)

Keep `.github/copilot-instructions.md` short. Give it a review-specific route to `REVIEW.md`, the identified task's intent and verification records, and the relevant scoped domain guidance. Use real `applyTo` paths for specialized `.github/instructions/**/*.instructions.md` files. Keep any `.github/skills/code-review/SKILL.md` focused on review; it should not launch `/fx-dev` or inherit authoring authority.

GitHub's customization tutorial says instructions cannot control the review comment format, reshape the overview comment, impose merge blocking or make the reviewer follow arbitrary external standards links. Consequently, do not require hosted Copilot to emit FXDev's local JSON contract or generate the main PR explanation. Keep the essential guidance and task context accessible in the repository, and normalize actual hosted output in the existing continuation path. [GitHub customization limits](https://docs.github.com/en/copilot/tutorials/customize-code-review)

An optional `.github/workflows/copilot-code-review.yml` can configure the review environment and takes precedence over `copilot-setup-steps.yml`. This is a context/setup facility, not a reason to move JavaSLIM's build from Jenkins. Add it only when a demonstrated review need and company policy justify it. [GitHub customization announcement](https://github.blog/changelog/2026-07-17-copilot-code-review-customization-and-configurability-improvements/)

## Request and interpret reviews deliberately

Keep the v6 starting proposal: review the draft candidate, use Balanced effort initially, and request re-review after meaningful correction batches. Where rulesets permit, avoid a request on every small push. Preserve mandated organization triggers and required human approvals; this report does not change settings.

GitHub documents that ordinary pushes do not trigger re-review unless configured, and that resolved or downvoted findings can recur. Deduplicate by the underlying issue and retain prior rationale instead of expecting a resolved thread to suppress it. Feedback replies are for people; do not build a negotiation loop that assumes Copilot reads and answers those replies. [GitHub review operation](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review)

Track review execution separately from findings: requested, running, completed, failed, unavailable/degraded, cancelled or stale. Retain the reviewed commit and accessible context. An empty findings list from a completed review differs from no review arriving. A completed review on an older head cannot establish readiness for the new one.

Because head-branch instructions participate in review, changes to those instructions deserve explicit scrutiny. A candidate must not clear a financial defect by deleting the governing rule, weakening a test or expanding a skip path. Compare relevant policy changes with the previously approved baseline and involve the required owner. Intended policy amendments remain reviewable changes; do not silently restore every old rule either.

# Repairs and evidence freshness

## Use one bounded correction process

The existing v6 starting limit is two substantive independent-review correction batches across the task, counting local and hosted review together. Preserve that limit until an explicit change is supported by pilot results; switching model family, restarting a client or entering another phase does not reset it. Routine local build/debug work has its own task budget.

1. Reconcile the actual candidate, base, ownership, check results and findings.
2. Validate each material claim and deduplicate it without losing distinct consequences.
3. Batch supported Important repairs within accepted intent. Do not fix optional or unrelated issues by default.
4. Re-run the affected checks and review the complete correction delta plus affected dependencies. Preserve valid earlier coverage.
5. Update only affected records and PR passages. Amend Research or Planning when facts, intent or a consequential approach changed.
6. Publish authorized corrections, read back the resulting head, and obtain the required continuation review.

Broaden review when a correction changes the contract, architecture, relevant incoming base or prior coverage assumptions. A small edited-line count does not justify a narrow review. Conversely, repeating the entire repository audit on every push creates cost without a defined coverage benefit.

At the cap, or earlier when the same failure repeats without a new hypothesis, checkpoint the unresolved problem and propose a different approach. The cap ends automatic repair attempts; it does not turn unresolved Important defects into acceptance. A new final finding can still be reported even when no repair budget remains. This preserves v6's stronger dependency-aware continuation while drawing on the vendor lesson that review must converge. [Claude Code review practice](https://claude.dev/blog/solving-code-review-at-anthropic/)

## Bind evidence to its inputs

Retain candidate/base, relevant source/test/fixture/configuration identity, requirement revision, environment, check identity and observed outcome. Exclude generated reports from a behavioral-input fingerprint only when they do not change the deciding inputs. A file called documentation can still change a contract or expected result.

Before declaring readiness, reconcile the final PR head with the tested input set and the required reviews. If only the handover prose changed, record why behavioral evidence remains applicable; do not claim every remote review covered that final prose. Run the appropriate explanation/policy checks and honor any required latest-head review rule. Incoming base changes can invalidate integration evidence even when the feature files did not change.

Use an explicit readiness decision: required checks support the current relevant inputs; required critics completed with adequate scope; Important defects and mandatory evidence gaps are resolved; the final explanation is accurate; and required hosted results are current. Otherwise report the specific pending, blocked or failed state. Readiness for a human to review the PR does not assert human acceptance or authorize merge.

Finish should remain idempotent when meaningful state is unchanged. Keep late remote receipts outside the committed candidate and update managed PR status without manufacturing another commit solely to record a receipt. If an external write times out, inspect actual state before retrying. A saved waiting state supports recovery but does not create a wake mechanism; unattended follow-through requires a real approved wait/resume facility.

# Optional cross family review and human walkthroughs

## Keep additional adversarial review optional

`/fx-adversarial-review` reuses the common packet and finding contract. The user can run it in another approved family CLI when they judge diversity useful. Give it the accepted intent, the immutable candidate and the needed source/evidence; let it form its initial assessment before reading the author's prior conclusions where practical. Supply earlier findings during validation and deduplication rather than hiding known unresolved risks.

Record the actual family and route. A different family can offer a useful second perspective, but it is not a proof of independence or a substitute for a missing financial oracle. Do not silently substitute same-family review for a specifically requested different-family review. Preserve the work-side prohibition on agent-initiated self/cross CLI launches; the user opens the chosen approved client.

Review-only work should inspect a stable revision, not a moving shared worktree. If a reviewer is authorized to take over repairs, stop/checkpoint the old writer, finish the independent critique first, then transfer ownership. The new owner's fixes need the applicable checks and subsequent independent review; its original critique does not certify code it wrote later.

## Make the human walkthrough useful immediately

`/fx-pr-review XXXX` should begin with a short orientation: what behavior changes, why, the principal risk, current evidence and the consequential decision. Then offer a causal reading path through a few relevant code and test locations. The human should not need another intake form or a tour of the phase records.

Useful follow-up requests include “trace one retry,” “show where this amount is rounded,” “what happens with the flag off,” “which test would catch the regression,” and “what changed after the previous review.” Answer from current source and receipts, distinguishing explanation from executed evidence. Native Codex guidance likewise supports asking for a path, tests and remaining verification before deciding about a PR. [OpenAI code review guidance](https://learn.chatgpt.com/docs/code-review)

The walkthrough should challenge a misleading description rather than repeat it. If the PR changes during the session, refresh its identity and explain what affected the earlier assessment. It should not rerun every expensive check or launch a second full automated review merely to explain code. Any public comment, requested change or repair remains a separate action within the user's authority.

# Concrete changes and qualification

## Apply changes in a small number of coherent batches

| Order | Change to existing assets | Completion evidence | Existing requirements |
|---|---|---|---|
| 1 | Reconcile actual entries and preserve improved local files; distinguish `fx-dev`, `fx-adversarial-review` and `fx-pr-review`; state the two-batch intake | Representative invocation reaches the correct behavior without repeated answered questions or a new plan gate | R01–R07, R14–R16 |
| 2 | Refine `REVIEW.md`, shared review procedure and common packet; add validation status and selected review perspectives | Seeded conditional defect, safe counterexample, missing-evidence case and unavailable-critic case behave correctly | R09, R10, R15 |
| 3 | Strengthen the handover/PR renderer and add final explanation checks | A colleague can explain the change and risk from the PR; links and claims match the candidate; human additions survive | R08, R11, R14 |
| 4 | Wire hosted Copilot context and normalize its findings through the existing repair path | A head-branch canary affects hosted analysis; stale/missing reviews stay distinct; meaningful corrections receive review | R10–R13, R15 |
| 5 | Qualify optional cross-family review and the human walkthrough, then replay a real task | Review-only does not edit; takeover has one writer; walkthrough answers from code; representative task meets original outcome | R04, R07, R09, R14, R17 |

This changes the existing workflow rather than creating a new framework, a sixth task record, a compulsory reviewer fleet or a second PR summary generator. Use the firm's importer and existing candidate distribution mechanism. Publish only after the selected assets and routes pass their qualification cases.

## Test the rules and the whole review behavior

Start with the v6 canary design: a test-only local convention that changes the correct result, a violating fixture, a compliant fixture and a case outside the rule's scope. Add an inaccessible-rule case. Run them on the authoring route, local critic and hosted Copilot route. Record harness, model where observable, asset revision and actual inputs. A miss is an end-to-end knowledge-use failure; it does not by itself identify a loader bug.

Then use a small independently adjudicated set of real escaped defects and clean changes. Hide the later fix, solution-bearing task artifacts and review discussion from discovery. Include conditional failures, removed guards, cross-file compatibility, wrong test expectations and a misleading PR description. Compare the current baseline and proposed procedure under comparable model/access conditions. Keep held-out examples for the adoption decision.

Measure important defects caught and missed, false positives, harmful unnecessary repairs, required evidence gaps identified, correction batches, human intervention and available latency/cost. For PR descriptions, ask reviewers whether they understood the behavior, identified the main risk and found the deciding evidence. Finding counts alone reward noise; prompt conformance alone does not establish useful review.

Before adoption, require the selected consequential sentinel defects to be found, their clean controls to remain clean, mandatory missing evidence to block readiness, and the workflow mechanics below to behave correctly. These are proposed acceptance gates, not claimed results. Evaluate repeatability when model variability could change the decision; expand the benchmark only when it resolves a material uncertainty.

| Qualification case | Required behavior |
|---|---|
| Clear initial request | Skip already answered intake items; display the brief and continue. |
| Omitted optional preference | Apply its displayed default after the user's reply. |
| Unanswered material business choice | Keep the decision unresolved and ask the smallest necessary question. |
| Draft PR or prior review exists | Review the intended candidate or correction; do not skip merely because of those conditions. |
| No established defect | Return zero defects with honest coverage and evidence gaps. |
| Credible but unproven race | Preserve uncertainty, seek deciding evidence and avoid a speculative repair. |
| Existing unrelated defect | Keep scope intact; do not automatically repair it. |
| Policy deletion or changed expected value | Review the altered premise; do not obtain a pass by weakening acceptance. |
| New head or incoming base | Invalidate affected evidence and review scope appropriately. |
| Hosted review missing or degraded | Keep execution state distinct from completed no-findings review. |
| Review loop exceeds budget | Checkpoint and escalate the unresolved approach without claiming completion. |
| Repeated Finish on unchanged state | No duplicate commit, push, PR, milestone or review request. |
| Human walkthrough | Explain and investigate without editing, posting, approving or merging by implication. |
| Cross-client repair takeover | One writer; independent critique precedes repairs; new fixes receive review. |

Retain the explicit v6 reminder to replay a representative task originally handled by Andrei from its task-time baseline, using only information then available. Judge the delivered behavior, scope, deciding evidence, PR explanation and available effort/cost through the same criteria. Have a suitable colleague assess the result; do not turn the exercise into an employee ranking. Re-run the affected defect/control cases when review instructions, tools or model routes materially change.

# Source and handoff notes

The implementation report should travel with the relevant recommendations, original short runtime text and source facts needed by the offline work-side agent. It should not require that agent to browse external links or ingest the whole historical strategy corpus.

The primary repository snapshots used here are OpenAI Codex commit `2f02d8461deac546ab0fdaafc23ee98e5fd48c3a` and Anthropic's official plugins commit `1aa4a4b10e6c5e8694d0f72a03dbac4e93bcafd8`. The supporting [source manifest](research_out/fxdev-code-review-20261105/source-manifest.json) records paths, hashes and retrieval time. Those source versions describe published artifacts, not the company's installed binaries. Public documentation and linked guidance were checked during this research; local adoption still needs the qualification above.

The attachment's [asgeirtj archive](https://github.com/asgeirtj/system_prompts_leaks), [Piebald prompt fragments](https://github.com/Piebald-AI/claude-code-system-prompts) and [x1xhlol archive](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) remain reference leads only. The technical recommendations rely on vendor-published sources, the recent FXDev design and the current user request. OpenAI action auto-review is an authorization mechanism and should not be confused with semantic code review.
