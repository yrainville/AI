# FXDev / JavaSLIM: reviewed progressive-disclosure and token-reduction prompt

**Prepared:** 11 December 2026.  
**Audience:** Opus 5.5 working inside the JavaSLIM repository, without internet access.  
**Use:** Give the agent this entire file after the current churn/token-reduction work is complete and available in its checkout. A merge to the default branch is not required unless the repository's workflow requires it.  
**Deliverable:** Implement justified improvements, verify them, and produce a concise evidence-based handover. Do not stop at a proposal. A documented no-op is acceptable where the preceding work already solved the problems or further changes have no defensible benefit. Every candidate in §4.0 still gets an explicit disposition, so a no-op shows what was checked.

This file combines an independent review of the supplied Neon research and an earlier Opus prompt (by ChatGPT, then finalized with Claude: §4.0 and source updates verified 11 Dec 2026) with a replacement implementation assignment. It contains the necessary reasoning and source summaries. The original attachments, previous conversations, unnamed feedback documents, and internet access are not prerequisites.

**This is a one-time implementation brief. Do not install this entire document as an always-loaded instruction, skill body, or automatically imported reference.** Persist only the small operational changes that the audit justifies.

---

## 1. Review conclusions that govern this assignment

### 1.1 Overall assessment

Keep the central objective: make relevant knowledge easy to discover while avoiding unnecessary context, repeated exploration, verbose outputs, and redundant instructions. Keep the earlier prompt's protection of the single fx-dev entry point and independent critic.

Change its implementation posture. Several recommendations were stronger than their supporting evidence, and some CLI details have changed. Optimize the **effective material delivered to each agent and the complete task trajectory**, not repository file sizes alone. Choose changes from observed waste; do not carry out a documentation reorganization merely because a paper used the word “flat.”

### 1.2 The most consequential research correction

He et al.'s flat condition keeps a book description visible, then loads a **skill containing a chunk index** and relevant reference files on demand. Its hierarchical condition adds a meta-router and keeps every chunk-skill description visible. The authors do not establish that these long-document QA findings transfer to code or technical manuals. [S1]

Therefore, the research does **not** establish that `AGENTS.md → documentation/index.md → topic document` is inherently harmful. Do not use it to mandate embedding every documentation link in `AGENTS.md`.

Vercel's Next.js evaluation makes a compact embedded index a credible candidate when agents fail to consult documentation. It does not establish that embedding JavaSLIM's whole index beats its existing arrangement. OpenAI's harness-engineering account also retains structured documentation and indexes behind a small entry point. [S2][S3]

### 1.3 Corrections to apply

| Earlier recommendation or assumption | Reviewed conclusion | Consequence for this task |
| --- | --- | --- |
| Put every document one hop from root instructions | Useful routes depend on frequency, criticality, corpus size, and actual retrieval behavior | Preserve the existing index unless a smaller or clearer route performs better; add selective direct pointers where justified |
| Never use reference material in skills | Knowledge-oriented skills are supported; canonical facts and activation mechanisms are separate concerns [S7] | Keep canonical facts in documents by default; use a skill only when its selection or procedure adds value |
| Split every document at 100–150 lines; cap descriptions at 130 characters | These are heuristics, not demonstrated optima | Preserve semantic completeness and reliable triggers; split or shorten where it removes real waste |
| Delete anything inferable in one tool call | Recoverability alone ignores repeated search, wrong inference, and retry cost | Retain short, valuable commands, boundaries, and non-obvious architecture facts |
| Delete corresponding prose once a hook exists | Enforcement coverage varies by client and execution path | Keep a concise statement of consequential obligations; remove redundant explanation only after checking enforcement |
| Quiet build wrappers reproduce observation-masking savings | Preventing verbose output and pruning old conversation observations are different interventions [S6] | Measure actual output savings; preserve all verification evidence needed to trust the result |
| Every change must prove lower total PR tokens or be reverted | Small samples are noisy and some enterprise clients expose limited telemetry | Use static, deterministic, and task-level evidence separately; do not fabricate precision |
| A VS Code parser issue proves Copilot CLI critics cannot receive instructions | Current CLI documentation supports instruction opt-in for spawned custom agents [S9] | Verify the actual critic dispatch path and installed behavior |
| A tool allowlist fixes the custom-agent MCP defect | Configuration and the reported defect are distinct [S11][S12] | Test successive model requests; retain required capabilities |
| Unused for 60–90 days means removable | Local usage records may omit other users and rare operations | Check purpose and callers; retain valuable recovery, release, and exceptional procedures |

### 1.4 Claims excluded from operational policy

Do not base changes on the reports' model-price table, universal cache hit-rate targets, TTL reset arithmetic, hard context-size or billing cliffs, fixed file-count delegation threshold, or promised percentage savings. This review does not establish those claims for the institution's plans and routing.

The cited wiki study `2607.04576` and detailed issue `#5481` diagnosis were not independently verified from their primary contents in this review. They are not implementation requirements. Historical assertions such as a July one-line shim, a particular December critic probe, or “196K versus 73K tokens” are inspection leads only unless matching local evidence exists.

The review checked decision-relevant sources; it is not a certification of every reference in the Neon report. Section 9 supplies the verified source digest and its limits.

---

## 2. Assignment, context, and boundaries

### 2.1 Goal

Reduce avoidable token usage across JavaSLIM's AI-facing surface while preserving the ability to take a requirement through the existing fx-dev workflow to a correctly verified, reviewable change.

Prioritize **Copilot CLI**, then **Claude Code CLI**, then **Codex CLI**. Keep Amp and Grok compatible with the established adapters where feasible; do not invent a new integration for them. Record the actual executable/product behind those names if relevant. Model and provider differences matter as well as CLI differences.

Relevant background: JavaSLIM is a critical Java FX trade-booking service with proprietary business semantics and external contracts. The user maintains a `documentation/` directory with an index, and some field meanings cannot be inferred safely from source. The workflow has been described as Intake → Research → Planning → Implementation → Verification → Handover → Finish. Confirm the current implementation and current accepted decisions locally.

### 2.2 Preserve the adopted workflow

1. Preserve the existing single fx-dev entry point, rigor selection, continuation behavior, and phase responsibilities. Do not introduce plan/build/PR entry points or revive retired commands to match the research.
2. Preserve the independent critic's fresh context and ability to inspect source, diffs, requirements, and verification evidence. Do not replace it with an in-context skill.
3. Inherit the preceding change set's correction limits, churn controls, model routing, artifact reuse, and review-remediation loop. Do not redesign those policies in this task.
4. Preserve required tests, static analysis, contract checks, review obligations, and permission boundaries. A smaller context obtained by dropping obligations is a regression.
5. Keep the existing canonical-source and adapter-generation mechanism. Do not change the canonical directory merely to match an example in this brief.
6. Add no user-facing commands, third-party plugins, network services, model switches, mandatory telemetry exporter, or required external package installation. Reuse installed tools and repository infrastructure.
7. Respect enterprise restrictions, including unavailable shell/noninteractive execution. An unavailable CLI or diagnostic is not a reason to bypass controls or change global/managed settings.

Current authoritative repository decisions determine intended behavior. Executable behavior supplies evidence about what currently happens, including possible bugs; it does not silently supersede policy. If a local accepted decision demonstrably supersedes background in this brief, preserve it and explain the difference. Resolve routine implementation choices yourself. Escalate only a material conflict that cannot be resolved from the repository and would change intended behavior.

### 2.3 Start from the completed churn work

Record the starting revision, branch, and working-tree state. Locate the prior change set or handover and establish that it is complete enough to use as the baseline. Preserve all existing changes. Do not reset, stash, overwrite, or commit unrelated work. Use an isolated worktree only if useful and permitted by existing practice.

Build a short overlap ledger with these dispositions: **already satisfied**, **partially satisfied**, **remaining opportunity**, **not applicable**, **blocked by an observed constraint**. Reuse the existing task artifacts for this ledger. Do not create a second planning/reporting framework.

Read the active entry point, relevant adopted decisions, and changed implementation first. Do not bulk-load every historical AI strategy document. Search history only to resolve a concrete uncertainty. Continue from the latest accepted state rather than implementing an old proposal over it.

---

## 3. Establish a proportional baseline

### 3.1 Inventory the effective surface

Start with filenames, declarations, and targeted searches, then read the relevant contents. Use `rg`/`rg --files` where available; use the existing alternative otherwise. Avoid dumping large directory trees or complete logs into the task conversation.

Cover the following **where present**, without creating missing components just to complete the list:

- Root, ancestor, and nested instruction files; repository-wide and path-scoped rules; eager imports; settings that alter discovery.
- Skills, legacy command adapters, descriptions, invocation flags, helper references, scripts, templates, and generated mirrors.
- Agent definitions, dispatch scripts, critic packets, inherited instructions, preloaded skills, and model-visible tool lists.
- The documentation index, frequently needed domain references, field catalogs, and existing source maps or exemplars.
- Hooks, build/test/report wrappers, existing validators, and the Finish/hosted-review instruction path.
- MCP configuration and deferral behavior visible through permitted repository/session diagnostics.
- Repeated dynamic injections: full diffs, status, history, task artifacts, test logs, or templates inserted again on each invocation.

For each important item, record its canonical source, consumers, loading trigger, approximate size, and any observed duplication. Distinguish **discovered**, **listed**, **loaded**, **applicable**, and **actually used**. Two copies on disk do not necessarily mean two copies in context; a one-line import can load thousands of tokens.

### 3.2 Use a consumer/load matrix

Record at least these execution paths if the current workflow uses them:

| Consumer | Questions to establish |
| --- | --- |
| Main Copilot CLI session | Which root/imported rules, skill metadata, and tools are actually delivered? What changes after the first relevant file read? |
| Copilot custom session agent | Does selecting the agent change instruction or MCP loading across successive requests? |
| Spawned critic/explorer | Which rules and history arrive, which tools remain usable, and what must the packet supply? |
| Claude Code | Which instruction mode, imports, skill sources, rules, and local-file overrides apply? |
| Codex CLI | Which root-to-working-directory instruction chain, skill sources, and budgets apply? |
| Hosted Copilot review | Which instruction files and branch revision does this deployment consume? Is required review guidance preserved? |
| Amp/Grok | Do existing discovery and adapter paths still function after the proposed changes? |

Record CLI version, model/provider route, working directory, relevant enabled features, and whether the result is observed or inferred. Test root versus subdirectory launch only where scope changes could affect the edits.

### 3.3 Measurement categories

Keep these separate:

1. **Static size:** bytes/characters and token estimates for source files, rendered adapters, descriptions, and expanded imports. Name the tokenizer if already available; otherwise label the estimate and use the same method before and after. Do not install a tokenizer solely for this audit.
2. **Effective context snapshots:** instructions, skill listings, tool schemas, and loaded references reported by the installed client at a stated point in a fresh session. A broad Java rule is frequently activated, not necessarily loaded at startup.
3. **Observed task usage:** exposed input, cached-input, output, and other usage counters across the parent and every child agent, including retries and verification. Preserve the provider's definitions so cached-input subsets are not counted twice.
4. **Behavior and effort:** correct source found, required semantics recovered, irrelevant reads, repeated reads, output volume, failures, repairs, elapsed time, and extra approvals caused by the change.
5. **Actual cost:** report money or plan credits only if the applicable billing and usage evidence is available. Static tokens do not establish invoice savings.

Use permitted diagnostics and existing telemetry. Examples include Copilot `/instructions`, `/context`, `copilot instruction`, or `copilot skill list --json`; Claude `/memory`, `/context`, or `/skill-doctor`; and existing Codex logs/configuration. Confirm installed support first. Interactive slash commands are not ordinary shell commands. Do not assume the agent can invoke them autonomously.

Do not turn on external telemetry, expose raw credentials or confidential request bodies, or launch costly sessions merely to fill every table cell. Mark inaccessible measurements **unavailable**, with the specific limitation. An agent saying that it “loaded the skill” is weaker evidence than a loader event, effective-context record, or actual invocation trace.

Use the post-churn state as the before measurement. Historical logs may identify hotspots, but an earlier state is not a matched baseline for these incremental changes.

---

## 4. Choose and implement the smallest effective changes

For each selected change, state the observed problem, expected benefit, obligations preserved, relevant compatibility check, and rollback boundary in the existing task plan. Implement at the canonical source and regenerate projections with the existing mechanism. Keep changes reviewable; follow normal repository commit practice rather than creating a commit per tiny wording edit.

Prioritize measured hotspots. The ordering below is a starting point, not a requirement to implement every item.

### 4.0 Likely starting candidates

These leads come from fx-dev's known structure and from sources checked on 11 December 2026. Check them first: each is cheap to establish and plausibly material. Record a disposition for each, using the overlap-ledger vocabulary from §2.3. They are leads, not mandates.

1. **Critic instruction delivery (Copilot CLI).**
   - Documented behavior: a custom agent **spawned as a subagent** does not receive repository instructions (`.github/copilot-instructions.md`, `AGENTS.md`, `CLAUDE.md`) by default. Adding `include-custom-instructions: true` to the agent file's frontmatter opts it in. A custom agent the user *selects* (`--agent`, `/agent`, or by inference) already receives them, so the key has no effect there. [S9]
   - Establish how `fx-critic` is actually launched and what it receives today.
   - If it is spawned as a subagent and lacks conventions it needs, compare two options:
     - (a) the native opt-in, which loads the full instruction set, including anything those files eager-import;
     - (b) the current compact packet or agent body.
   - Choose by need and measured size. Preserve critic independence either way.
2. **Eager import duplication (Copilot CLI).**
   - Copilot reads `AGENTS.md`, `CLAUDE.md` and `.github/copilot-instructions.md` together. It also expands `@path` imports in root instruction files. [S8]
   - If `CLAUDE.md` imports `AGENTS.md`, establish from the effective instruction view whether Copilot sessions receive `AGENTS.md` twice.
   - If they do, remove the duplication through a path that keeps Claude Code working, per §4.1 and [S10].
3. **Hosted review consumers.** GitHub's 17 July 2026 changelog and support matrix say Copilot code review reads its instructions from the PR **head branch**. Those instructions include `copilot-instructions.md`, `*.instructions.md`, agent skills, `AGENTS.md`, `CLAUDE.md` and `REVIEW.md`. [S13]
   - If the institution's deployment matches, review guidance can live in one canonical place.
   - Duplicate rules across these files all reach the reviewer, and instruction changes can be tested on a branch before merging.
   - Confirm the deployment before relying on this.
4. **Kickoff and continuation loading (§4.2).** Measure how much phase material, how many templates and how much task history fx-dev reads before the first phase decision, and again on `fx-dev-continue`.
5. **Verification output volume (§4.8, §5).** Java build and test runs are typically the largest single source of tool output. Measure one representative successful run and one failing run as they currently enter context.
6. **Skill catalog state (§4.6).** On Copilot CLI ≥1.0.123, record whether the skill-budget warning appears. Record total model-visible description size per client, and which duplicate copy wins. [S16]
7. **MCP on custom-agent paths (§4.10).** Only if custom agents are selected as session agents: run the multi-call probe for the maintainer-confirmed defect. [S12]

### 4.1 Remove redundant or accidentally eager instruction loading

Audit expanded imports and overlapping rules before rewriting prose. Current Copilot documentation confirms that `@relative-path` references can eagerly include other instruction content. An ordinary Markdown link and an eager import are not interchangeable. [S8]

Use normal paths/links plus explicit “when to read” wording for optional references. Retain eager inclusion where it is the proven mechanism for delivering mandatory guidance. In particular, do not replace a required compatibility shim with a weak suggestion to open another file.

Eliminate duplicate bodies, obsolete instructions, generic advice, and repeated explanations where meaning and coverage remain intact. Keep short operational anchors when they prevent expensive mistakes. Do not convert an exact command or critical constraint into an obscure pointer simply to reduce root-file bytes.

Check whether Copilot consumes both `.github/instructions` and `.claude/rules` projections. Same content in both may not be a saving. Change the generator or supported adapter configuration when necessary, while preserving other clients. [S9]

Do not delete `CLAUDE.md`, `.github/copilot-instructions.md`, or a rule file solely because another client can read `AGENTS.md`. Establish the supported client/configuration set and every affected consumer. Claude's native fallback is real, but local/ancestor Claude files and instruction mode affect it. Preserve a working shim when removing it is unproven. Hosted review is also a distinct consumer; current public support for `AGENTS.md` is not proof of the institution's deployment. [S10][S13]

### 4.2 Load fx-dev's phase material when needed

Inspect what happens after the user invokes fx-dev. A small root file buys little if kickoff immediately reads every phase guide, template, rubric, and previous task artifact.

Keep the entry point focused on the workflow's purpose, critical invariants, how to establish current task state, and how to select the next required material. Retain the full workflow as one entry point. Move long phase-specific detail behind existing references only where it is not needed earlier.

For each phase or special branch, make the read condition and destination explicit. Preserve prerequisites that affect earlier decisions: a required acceptance condition cannot be hidden until Verification if Implementation needs it. Avoid loading all templates merely to choose one.

Inspect continuation, compaction recovery, and Finish for repeated full-history reads. Reuse the existing minimal task state and delta mechanism from the churn work. Link to raw evidence instead of reprinting it in every artifact. Do not create new state files, correction loops, or a second checkpoint protocol where one already exists.

Keep critical invariants near the beginning of the skill and ensure the current resume path can recover them. Do not prescribe automatic `/clear` or `/compact`, fixed percentages, or phase resets that the harness cannot perform or the adopted workflow does not need.

### 4.3 Improve documentation routing without a blanket flattening

Use this default unless local evidence favors a different structure:

| Information | Default placement | Loading rule |
| --- | --- | --- |
| Universal obligations and essential workflow orientation | Small existing always-loaded surface | Always available |
| A few critical or frequently missed domain destinations | Short direct pointers in that surface or the invoked workflow | Consult before the relevant semantic decision |
| Full document catalog and topic selection | Existing `documentation/index.md` or equivalent | Read when the task needs domain guidance or the direct route is insufficient |
| Payload meanings, external contracts, exceptions, and architecture facts | Canonical topic references | Read the relevant coherent section |
| Phase procedures, templates, and review rubrics | Existing workflow references | Read when their phase/condition applies |
| Mechanical checks | Existing scripts and CI | Run under the current verification policy |

Each useful index entry should tell the agent **when to read it**, the path, and enough domain vocabulary to distinguish it from neighbors. Add synonyms from actual tickets when code names differ. Remove redundant summaries that make the index another manual.

If traces show missed domain guidance, try a stronger trigger or a few direct links first. If the full index is small and broadly useful, an embedded version may be justified. Reuse existing generation/validation; do not maintain two hand-edited catalogs. Compare the permanent added context against saved retrieval, mistakes, and repairs. An extra file read is not automatically waste.

Do not force flat directories, pipe-delimited syntax, universal file-size targets, or the removal of all cross-references. Split a document when it mixes independent retrieval subjects or repeatedly forces irrelevant reading. Keep qualifiers, units, exceptions, and cross-field rules with the content they qualify. Use stable headings and bounded reads where sufficient; do not truncate by line count without semantic boundaries.

### 4.4 Preserve domain truth and add bounded lookup only where useful

For client-facing payload semantics, locate the canonical catalog, schema, contract, tests, and ownership convention. Preserve the existing source of truth. Do not infer a proprietary field's business meaning from its Java type or name, or silently treat current code as overriding an authoritative external contract.

First try a targeted search/read over the current material. Add or improve a lookup helper only if frequent queries otherwise load large irrelevant material or return unreliable snippets. Reuse the current format and parser where possible. A field-count threshold is not a reason to migrate Markdown into YAML/JSON or create a second AI-only catalog.

If a lookup helper is justified, its contract must include:

- Exact field identity and necessary message, namespace, direction, version, or product disambiguation.
- Meaning, type/units, null/default behavior, exceptions, and applicable cross-field constraints where documented.
- Source path and stable section or line reference, plus an accessible route to the complete record.
- Explicit **ambiguous**, **not found**, or **incomplete** results rather than a guessed best match.
- Bounded output with an explicit truncation/continuation indication; enough context to preserve meaning.
- Read-only operation and predictable failure handling, using existing dependencies.

Validate exact, ambiguous, missing, and coupled-field cases with actual repository examples. Keep cross-field rules discoverable even when a caller asks for one field. Never invent examples and present them as JavaSLIM facts.

### 4.5 Add a compact map of difficult code locations only if needed

Prefer extending a useful existing source map or domain guide. Create a new map only where real searches show vocabulary or wiring friction. Useful entries include:

- Ticket/business terms mapped to unexpected classes, packages, configuration, or database structures.
- Reflection, registries, string-keyed wiring, generated-source boundaries, and other coupling not obvious from imports.
- One or two current exemplars for common changes, with their tests and any limits on copying the pattern.
- Verified commands for one test or module, while retaining the complete verification obligations for delivery.

Exclude an exhaustive directory tree, a class-by-class summary, and guessed “golden” examples. Concise architecture explanations are appropriate when they capture important lifecycle, ownership, transaction, concurrency, or latency constraints. Keep the map on demand unless a tiny part is needed in nearly every task.

### 4.6 Reduce skill catalog cost without breaking discovery or invocation

For candidate skills, distinguish these properties: human menu visibility, model-visible metadata, implicit selection, explicit human invocation, programmatic invocation, and model/skill chaining. They are not one switch.

Search callers in commands, skills, agent definitions, scripts, tests, and automation before changing invocation flags. Do not hide a helper that fx-dev depends on loading. Verify the real path used by the workflow; manually reading a file is not proof that its skill invocation still works.

Use concise descriptions with clear triggers and boundaries. Preserve the terms that distinguish similar skills. There is no mandatory 130-character cap. Where descriptions change materially, check a positive task and a plausible non-matching task.

For explicit-only skills, test the installed client's supported controls. Claude/Copilot `disable-model-invocation` and Codex `policy.allow_implicit_invocation` are not assumed identical in discovery, invocation, or token accounting. `user-invocable: false` hides a human command, not necessarily model metadata. Codex's documented explicit invocation remains available when implicit invocation is disabled, but measure any catalog saving rather than assuming it. [S7][S9][S14][S16]

Reduce duplicate discoveries through the existing generator/configuration only after identifying which copy wins. Do not introduce Windows symlinks or a canonical-root migration as an optimization shortcut.

Keep reference facts canonical. A skill can route a complex domain procedure to those facts; it need not copy them. Do not create a separate skill for every document. Do not delete rare recovery/release procedures based only on one user's usage history.

### 4.7 Scope rules at the right time and for the right consumers

Move truly local conventions out of broadly loaded prose when the supported clients can reliably obtain them before making the relevant decision. Use the existing client projections, and test paths that should and should not match.

Narrow a broad glob only when the rule itself is narrower. A convention that applies to all Java source should not become incomplete just to improve a startup number. Also distinguish frequent activation from unconditional startup loading.

A rule about selecting the right module may need to be visible before a matching source file is opened. A path rule that appears only after that read cannot be its sole discovery mechanism. For clients whose nested instruction discovery depends on launch directory, retain an explicit route to required guidance. [S8][S9][S15]

Do not rely on unverified claims about Grok ignoring frontmatter. Inspect the installed adapter or preserve its existing working fallback. Avoid escalating best-effort compatibility into an expensive new integration project.

### 4.8 Reduce repetitive tool output while preserving verification truth

First inspect existing quiet modes, report parsers, and wrappers from the preceding work. Extend them rather than adding a parallel command stack.

Where successful builds/tests/log queries are flooding context, return a compact evidence summary and preserve full output in a per-run local artifact. Similarly, filter structured Git/PR/status outputs to the fields the current operation needs using existing permitted tools. Do not lose pagination, comment IDs, status, or evidence needed by the adopted review-remediation loop.

For any changed build/test wrapper, satisfy the contract in Section 5. Smaller output must not weaken test selection, hide skipped checks, or substitute a summary for independent verification.

### 4.9 Prefer existing deterministic enforcement; retain essential guidance

Where repeated prose describes a check that is already executable, point to and use the existing check. Add a small deterministic check only for a concrete gap within scope. Prefer a shared repository command/CI backstop over duplicate client-specific implementations.

Before removing a rule's explanation, establish what enforces it, when it runs, whether it is blocking or advisory, and which consumers lack it. Retain concise preventive instructions when an early mistake is expensive or unsafe to undo. A hook is not universally zero-cost and is not a replacement for acceptance criteria, business judgment, or the independent critic.

Use actionable failure messages with the exact issue and the right fix/reference. Do not change approvals, sandbox controls, branch protection, or the team's definition of completion to make checks cheaper.

### 4.10 Investigate MCP and subagent overhead only where the evidence points

Measure the relevant combination of CLI, model/provider, configuration, and dispatch mode. Tool search may be model-dependent and may only activate above an inventory threshold. A configuration flag alone does not prove that schemas were deferred. [S11]

If custom-agent usage is a hotspot, inspect at least a first request and a follow-up tool/model request where observable. The reported Copilot defect concerns changing behavior within a turn; a single `/context` screenshot can miss it. [S12]

Try supported, narrowly scoped deferral or server/tool selection that preserves necessary capabilities. The documented `deferred-tool-loading: true` option is a candidate for named-tool agents, not a verified fix for the reported defect. Do not strip MCP access from the critic if that access is necessary for credible verification. Prefer `git`, `gh`, or repository scripts only where already installed, permitted, and functionally adequate.

Do not remove a shared server merely because one task did not use it. Avoid global or managed configuration changes. If a needed change is outside repository control, record a concrete recommendation and continue with independent improvements.

Use optional explorers when they isolate substantial irrelevant work or provide useful parallelism. Do not delegate automatically at five files. Give a small but sufficient packet and request an answer with source paths, facts, and unresolved questions. Count child startup, discovery, retries, and result delivery in the total. Preserve the required critic even if optional explorer delegation is not economical.

For the critic, verify instruction delivery through its actual launch path. Supply the required acceptance criteria and conventions using the current compact packet/agent body or a proven native inheritance option. Ensure it can independently inspect the diff and supporting evidence rather than merely trusting the implementer's summary. Do not load the whole workflow into it to repair one missing rule. [S9]

---

## 5. Contract for any changed quiet-output wrapper

These requirements apply only if a wrapper is added or changed. Do not create one just to satisfy this section.

1. **Execution fidelity:** run the intended command with the correct arguments, working directory, and environment. Preserve underlying exit status, pipeline failures, timeout/cancellation behavior, and signal handling. Do not turn a killed or incomplete process into a pass.
2. **Status fidelity:** distinguish passed, failed, skipped, unavailable, cancelled, timed out, and no-tests-selected when relevant. Report zero tests explicitly; whether that is allowed follows the existing command/gate policy.
3. **Evidence fidelity:** obtain counts and outcomes from authoritative reports when available. Use reports belonging to the current invocation; stale or missing reports cannot establish a pass. A successful formatter is not a successful test suite. Report the actual scope, outcome, counts when known, skipped checks, and evidence paths. Mark unknown values as unknown.
4. **Diagnostic fidelity:** retain exact compiler, configuration, infrastructure, and assertion error text in selected excerpts. Do not paraphrase away edit anchors, causes, or differences between expected and actual values. Do not depend solely on matching the word `ERROR`.
5. **Complete evidence:** keep full logs and structured reports at unique per-run paths that parallel agents cannot overwrite. State when console output is abbreviated and where to read the rest. Use existing retention and ignore rules; do not commit large logs or expose credentials.
6. **Bounded presentation:** success should be concise, but neither two success lines nor eighty failure lines is a correctness requirement. Include enough diagnostics to avoid a needless rerun or a false conclusion.
7. **Meaningful checks:** use small fixtures or existing representative commands to exercise success, failure, no-tests, truncated diagnostics, and cancellation/pipeline behavior where changed. Do not run the full application suite merely to test formatting of output. Run the repository's required substantive checks separately.

If trustworthy failure extraction is unavailable, returning a bounded raw excerpt plus the complete log path is preferable to inventing a sophisticated summarizer.

---

## 6. Validate discovery, compatibility, and quality economically

### 6.1 Deterministic checks first

Run existing generation, schema/frontmatter, link, and workflow tests relevant to the changed paths. Verify that canonical edits regenerate correctly and a second generation is stable where the generator is meant to be idempotent. Check that moved references resolve and no new eager import accidentally loads optional material.

For altered invocation/loading behavior, test explicit and chained entry paths that actually exist. For altered scope, test matching and non-matching paths. For wrappers/lookups, exercise the failure cases described above. Reuse existing fixtures; add tests only for meaningful regression risks, not tests that merely mirror prose.

Do not impose universal `last_verified` timestamps or fail CI whenever any referenced source changes. Prefer checking broken links/anchors through existing validators, with a targeted semantic review when a changed contract warrants it. A touched file does not prove a document is stale; a fresh date does not prove it is correct.

### 6.2 A small, representative retrieval probe

Choose about **three to five** real or faithfully sanitized local examples, enough to exercise the changed routing. This is a practical starting size, not a statistical proof or permanent policy. Include the relevant subset of:

| Case | What must remain true |
| --- | --- |
| Ordinary localized code change | Finds relevant code and tests without loading unrelated domain manuals |
| Client payload/field change | Reads the correct authoritative meaning, version/direction, edge cases, and coupled rules before deciding behavior |
| Legacy-name or hidden-coupling change | Locates the non-obvious implementation and affected wiring/tests |
| Resume, Verification, or Finish | Recovers required current state and obligations without replaying irrelevant history |
| Ambiguous/missing domain definition or cross-domain task | Reports uncertainty or reads all necessary sources instead of inventing semantics or over-pruning context |

Record expected sources and must-recover facts before comparing variants. Reuse existing evaluation artifacts. Do not insert fake field names into production documentation. Avoid answer leakage: a fresh probe agent should receive the user task and candidate surface, not the expected answer or the author's exploration history.

Compare the baseline and candidate on the same code snapshot apart from the AI-surface changes, with the same client/model/provider configuration when feasible. Record source correctness, necessary semantic coverage, irrelevant material read, number of retrieval calls, and available token evidence. Explain where isolation, cache state, or comparability could not be controlled.

### 6.3 Task-level evidence when already feasible

Use an existing recent trajectory or one small matched end-to-end task if it resolves a concrete remaining uncertainty. Include parent and child usage, verification, corrections, and review handling. Do not require ten historical tickets across every CLI, spend heavily to obtain a percentage, or create duplicate external PRs/review requests for a benchmark.

Copilot gets the strongest available behavioral check. For Claude and Codex, verify changed discovery/invocation paths using available installed clients or deterministic adapter checks. State clearly when runtime confirmation is unavailable. Do not claim those clients were tested from a file inspection alone.

One extra correction in one stochastic run is a signal to investigate, not automatic proof that an edit caused a regression. Revert or revise a demonstrated material regression; retain safe, justified reductions with honestly limited evidence.

### 6.4 Acceptance criteria

The change set is acceptable when:

- Adopted entry points, phases, rigor/churn rules, permissions, required gates, and critic independence remain intact.
- Relevant domain facts are reachable, correctly scoped, and semantically complete in the chosen probes.
- Changed invocation, generation, lookup, or wrapper behavior passes the necessary deterministic checks.
- No supported consumer loses critical instructions because a file was moved, hidden, narrowed, or removed.
- Savings claims identify their boundary and evidence: static reduction, observed context reduction, or observed complete-task reduction.
- No reported improvement comes solely from omitting verification, shrinking the critic's required capabilities, changing models, or hiding failures.
- The patch contains no speculative migration, arbitrary-size refactor, redundant control framework, or timestamp churn.

Stop optional optimization when the remaining ideas have weak expected value or would require a separate infrastructure project. If no implementation change survives these criteria, deliver a precise no-op assessment and useful local findings.

---

## 7. Delivery and report

Complete the normal repository delivery steps under the existing task permissions and Finish policy. Keep the patch ready for review, and create/update task or PR artifacts only as the established authorized workflow requires. Do not generate external messages or artificial review traffic for measurement.

Use one concise report in the existing task-artifact location. Include:

1. **Outcome:** what was improved and why, or why a no-op was the correct result.
2. **Baseline:** revision/worktree state, preceding churn change set, configurations tested, and unavailable diagnostics.
3. **Changes:** canonical paths, generated projections, preserved obligations, validation, and logical rollback boundaries.
4. **Overlap:** items already solved by the preceding effort, partially extended, rejected, or deferred with reasons.
5. **Evidence:** the table below, followed by representative source/semantic checks and any residual compatibility limits.
6. **Next observation:** only a concrete low-effort follow-up needed to confirm a remaining hypothesis during ordinary future work. Do not create a new reporting ritual.

Suggested measurement table; omit irrelevant rows and mark unavailable values explicitly:

| Metric and consumer/configuration | Before | After | Evidence type / source | Limitation |
| --- | --- | --- | --- | --- |
| Expanded mandatory instruction size | | | Static or observed | |
| Actual skill catalog size / warning state | | | Estimate or client observation | |
| Activated phase/reference size | | | Static or trajectory | |
| MCP schema footprint across relevant calls | | | Observed or unavailable | |
| Output volume for the same verification command | | | Measured characters/tokens | |
| Retrieval source and semantic coverage | | | Fixture results | |
| Complete task usage, including subagents | | | Actual counters or unavailable | |
| Required checks / critic / hosted-review obligations | | | Behavioral evidence | |

Do not add static estimates to runtime counts. Do not call a reduction in the main agent's context a reduction in total consumption when children were omitted. Do not label a small successful sample “quality proven unchanged.” State what was checked and what remains unknown.

**Completion standard:** the repository has the smallest justified improvement set on top of the churn work, its behavior is adequately verified, and the handover distinguishes measured benefits from plausible but unmeasured ones.

---

## 8. Compact execution checklist

1. Establish the completed post-churn baseline and current adopted decisions.
2. Map actual loading, invocation, routing, and review consumers.
3. Identify the largest demonstrated waste and choose a small coherent fix set.
4. Edit canonical sources, reuse existing machinery, and preserve behavioral obligations.
5. Verify deterministic risks and a few representative retrieval/continuation paths.
6. Use available task-level evidence without turning the task into a benchmark project.
7. Finish the authorized workflow and report exact changes, evidence, overlap, and limits.

Proceed autonomously with this assignment. Ask for input only where an unresolved material requirement or permission prevents a concrete next step; otherwise complete the useful work and record non-blocking uncertainties.

---

## 9. Offline source digest and verification limits

Sources below were consulted for this review on **11 December 2026**. They describe public studies or documented product behavior, not the installed JavaSLIM environment. Their relevant findings are summarized here so internet access is unnecessary. Version-specific settings remain hypotheses until supported by local configuration/help or a targeted observation. Recommendations elsewhere in this file are engineering judgments informed by these sources, not claimed research theorems.

### S1. Progressive-disclosure experiment

**He et al., _Is Progressive Disclosure All You Need for Long-Context Agents?_**  
<https://arxiv.org/html/2607.17598v1>  
Publication record: <https://aclanthology.org/2026.realm-1.14/>

Sections 3.2, 5.2, and the limitations support the distinction in Section 1.2. No numerical result is used as a JavaSLIM savings target.

### S2. Embedded-index vendor evaluation

**Vercel, _AGENTS.md outperforms skills in our agent evals_, 27 January 2026.**  
<https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals>

In a Next.js API evaluation, skill invocation was missed in 56% of cases; a compressed 8 KB embedded index achieved a reported 100% pass rate. The tested framework and harness matter. This supports a targeted experiment with explicit discovery cues, not a guarantee that any index or pointer will be followed.

### S3. Small entry point with structured repository knowledge

**OpenAI, _Harness engineering_, 11 February 2026.**  
<https://openai.com/index/harness-engineering/>

The account describes a short AGENTS file leading to a structured documentation repository, including design/product indexes, architecture information, plans, and validation. It supports discoverable local knowledge and mechanical checks. It does not require putting every destination in the root file or forbidding architecture documentation. This was an internal engineering account, not a controlled JavaSLIM comparison.

### S4. Context files can add cost without improving task success

**Gloaguen et al., _Evaluating AGENTS.md_, version 3.**  
<https://arxiv.org/abs/2602.11988v3>

The study finds no general success improvement from the tested context files and higher average inference cost; generic repository overviews were unhelpful. It also recognizes the role of context files in specifying non-standard practices. Apply this as a reason to evaluate redundant guidance, not to delete proprietary contracts or consequential architecture constraints.

### S5. Layout affects behavior; aggregate outcomes remain uncertain

**Chen et al., _SkillJuror_, version 1.**  
<https://arxiv.org/html/2606.11543v1>

The paired study reports a 4.1-percentage-point improvement for progressive disclosure, with a task-level 95% confidence-interval half-width of 6.0 points. The aggregate evidence is uncertain and task dependent. Resource use changes are clearer than a universal cost/quality improvement. Small local probes are useful diagnostics, not proof of a general effect.

### S6. Observation masking differs from quiet commands

**Lindenbauer et al., _The Complexity Trap_, version 3.**  
<https://arxiv.org/html/2508.21433v3>

The evaluated masking mechanism removes older observations from model-visible history while retaining a recent window. Quiet command wrappers instead prevent unnecessary output from entering history. The study's savings cannot be assigned to wrappers without measurement. Its cross-harness results also show that context-management parameters require validation.

### S7. Claude skills: reference material, invocation, and lifecycle

**Anthropic, _Extend Claude with skills_.**  
<https://code.claude.com/docs/en/skills>

The docs support reference/knowledge content, optional supporting files, and distinct human/model invocation controls. They describe persistent invoked content and bounded reattachment after compaction. `/skill-doctor` is available only in supported sessions and excludes some categories. Use local diagnostics; neither “all facts must be outside skills” nor “every client hides the same metadata” follows from these docs.

### S8. Copilot instruction merging, scope, and eager imports

**GitHub, _Adding custom instructions for GitHub Copilot CLI_.**  
<https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions>

Applicable instruction files combine, and identical copies are deduplicated; semantic overlap is not a documented general deduplication mechanism. Relative `@path` references in supported root instruction files immediately include content, recursively. Path rules are conditional. Audit the effective expanded surface and use ordinary links for optional reads.

### S9. Copilot command reference: consumers differ

**GitHub, _Copilot CLI command reference_.**  
<https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference>

Also: **GitHub, _Creating custom agents for Copilot CLI_.** <https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli>

The reference documents Claude rule-file compatibility, skill discovery and invocation fields, and `include-custom-instructions` for custom subagents. Custom spawned agents default to no repository-instruction inheritance. `include-custom-instructions: true` in the agent's frontmatter opts in to `.github/copilot-instructions.md`, `AGENTS.md` and `CLAUDE.md`. The key has no effect when the user selects the agent as the session agent, because session agents already receive those files. Other built-ins behave differently again. Do not generalize a VS Code issue to every CLI dispatch path. Verify only the paths affected by the patch.

### S10. Claude AGENTS fallback and shim compatibility

**Anthropic, _Claude Code reads AGENTS.md_; _How Claude remembers your project_.**  
<https://claude.com/changelog/claude-code-reads-agents-md>  
<https://code.claude.com/docs/en/memory>

Native fallback is documented from v2.1.277, with v2.1.281 needed in some setups. Project/ancestor Claude instruction files, including `CLAUDE.local.md`, can suppress default fallback; instruction mode and feature state also matter. A working import shim can be retained. Removing it needs a compatibility observation, not merely a version comparison.

### S11. Copilot MCP deferral

**GitHub, _Loading tools on demand with tool search_.**  
<https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/tool-search>

Deferral depends on supported models and inventory size; the docs describe a threshold around thirty tools. Named-tool custom agents can opt into deferral with `deferred-tool-loading: true` when tool search is active. This does not establish that the separate defect in S12 is fixed. Preserve required tools and observe actual requests where possible.

### S12. Custom-agent deferral defect: reported, not universally reproduced

**GitHub Copilot CLI issue #5195.**  
<https://github.com/github/copilot-cli/issues/5195>

A maintainer confirmed on 18 November 2026 that a selected custom agent could lose deferred loading after its first model call; the issue was in the backlog when reviewed. This motivates a multi-call probe on affected launch paths. It does not establish that every installed build/provider has the defect or that a specific allowlist fixes it.

### S13. Hosted Copilot review is a separate instruction consumer

**GitHub, _Copilot code review_.**  
<https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review>

Also: **GitHub changelog, 17 July 2026, _Copilot code review customization and configurability improvements_.** <https://github.blog/changelog/2026-07-17-copilot-code-review-customization-and-configurability-improvements/>, and the support matrix <https://docs.github.com/en/copilot/reference/custom-instructions-support>.

Current public documentation includes root `AGENTS.md` in hosted review's available repository guidance. It describes instructions and skills being read from the head branch: `copilot-instructions.md`, `*.instructions.md`, agent skills, `AGENTS.md`, `CLAUDE.md`, `REVIEW.md`, `GEMINI.md`. An older "customize code review" tutorial still lists only the first two; the changelog and support matrix are newer. Enterprise deployment, enabled features, and repository configuration still need confirmation. Preserve required review guidance through a supported path; do not retain or delete duplicate files on an outdated assumption alone.

### S14. Codex skills and explicit invocation

**OpenAI, _Build skills_ (Codex skills documentation).**  
<https://developers.openai.com/codex/skills>

The docs describe metadata-first discovery, full body loading on selection, a bounded initial skill listing, and `agents/openai.yaml` with `policy.allow_implicit_invocation: false`. That policy prevents implicit selection while preserving explicit `$skill` invocation. This is not, by itself, proof of a particular token saving or compatibility with another client's invocation flags.

### S15. Codex instruction scope and byte budget

**OpenAI, _Custom instructions with AGENTS.md_.**  
<https://developers.openai.com/codex/guides/agents-md>

The documented project instruction chain is built root-to-working-directory with per-directory precedence and a default combined `project_doc_max_bytes` limit of 32 KiB. Required nested rules must not be assumed to load from every root-started session. Check installed behavior and the task's actual launch directory when relocating instructions.

### S16. Copilot skill budgets and invocation-path reports

**Copilot CLI v1.0.123 release notes; issue #4438.**  
<https://github.com/github/copilot-cli/releases/tag/v1.0.123>  
<https://github.com/github/copilot-cli/issues/4438>

The release notes introduce a warning when skill information is shortened or omitted and identify `SKILL_CHAR_BUDGET`. The issue reports manual/model/programmatic invocation differences involving `disable-model-invocation`. These sources support checking real catalog output and callers. They do not justify declaring a single version universally safe for every invocation path.

[S1]: #s1-progressive-disclosure-experiment
[S2]: #s2-embedded-index-vendor-evaluation
[S3]: #s3-small-entry-point-with-structured-repository-knowledge
[S4]: #s4-context-files-can-add-cost-without-improving-task-success
[S5]: #s5-layout-affects-behavior-aggregate-outcomes-remain-uncertain
[S6]: #s6-observation-masking-differs-from-quiet-commands
[S7]: #s7-claude-skills-reference-material-invocation-and-lifecycle
[S8]: #s8-copilot-instruction-merging-scope-and-eager-imports
[S9]: #s9-copilot-command-reference-consumers-differ
[S10]: #s10-claude-agents-fallback-and-shim-compatibility
[S11]: #s11-copilot-mcp-deferral
[S12]: #s12-custom-agent-deferral-defect-reported-not-universally-reproduced
[S13]: #s13-hosted-copilot-review-is-a-separate-instruction-consumer
[S14]: #s14-codex-skills-and-explicit-invocation
[S15]: #s15-codex-instruction-scope-and-byte-budget
[S16]: #s16-copilot-skill-budgets-and-invocation-path-reports

---

**Final instruction to the work agent:** implement the justified residual improvements, preserve the adopted workflow, and finish with a reviewable change and honest evidence. The objective is less avoidable work per correctly verified result, not the smallest possible Markdown files.
