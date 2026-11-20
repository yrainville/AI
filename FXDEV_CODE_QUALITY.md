# Topic B — Final recommendation: code quality and scoped refactoring

**Adopt a bounded design-quality policy in Planning, Implementation and Verification: always assess the design, refactor when it materially improves the requested change, and require preservation evidence proportionate to the risk.**

The objective should be **to prevent avoidable complexity while delivering the required behavior**. A legitimate feature may require another branch. A sound refactor may increase a function’s complexity score. Neither fact alone establishes a defect.

I read the complete attachment, including both reviewer responses and **END OF REVIEW INPUTS**. My adjudication retains Opus’s concrete structural checks and preservation requirements, incorporates Neon’s strongest corrections, and removes rules from both reviews that would cause unnecessary blocking or refactoring.

**Status:** the supplied v6 material describes an intended design; it does not establish what is deployed. Everything recommended below remains proposed. I verified selected public documentation and reproduced the shell routing counterexample. I did not inspect or modify repositories, tickets, workflow settings, private apps, memory or other conversations.

## 1. The decisions I would adopt

### 1.1 Always inspect; conditionally change

Make these two checks routine:

1. **Before implementation:** inspect enough surrounding code to identify the appropriate design and determine whether the obvious patch would duplicate a rule or introduce an awkward parallel path.
2. **Before verification:** inspect the complete resulting functions and relevant collaborators for avoidable complexity, obsolete code and unnecessary restructuring.

Neither check requires a refactor. Adding one entry to an existing table, implementing an established interface, or adding a clear, necessary conditional can be the correct outcome.

I would **not require refactoring both before and after a change**, nor require every task to make inherited code visibly cleaner.

### 1.2 Separate inspection scope from edit scope

This is the most useful refinement to both reviews:

> **Inspect broadly enough to understand the design; edit only what is necessary for a coherent, adequately verified change.**

An agent may need to inspect callers, sibling implementations, configuration and another module to understand a rule. That does not authorize reorganizing all of them.

Conversely, the original plan’s file list must not become an immutable boundary. Discovering an existing helper in another file should allow a justified plan revision within the task’s authority. It should not automatically produce another human checkpoint.

### 1.3 Allow worthwhile improvement of inherited code

Both reviews become too restrictive when they suggest that pre-existing problems should invariably become debt, or that cleanup may remove only complexity introduced by the current task.

Your original problem includes existing messy code. The policy should allow an agent to simplify inherited logic **when that logic directly participates in the requested change, the improvement is material, and the preservation evidence is adequate**.

Age and authorship are irrelevant. The same standard applies to human-written code, earlier AI output and recently added code.

### 1.4 Make structural blockers evidence-based

A reviewer should block a structural defect when it can explain:

- What avoidable problem this change introduces or worsens.
- Why that problem materially affects comprehension, correctness or future modification.
- What proportionate alternative would address it.
- How the alternative can be verified without creating greater risk.

Added branching, a numerical threshold, a preferred idiom or an unexplained dislike of the design is insufficient.

**Correctness and missing preservation evidence are separate grounds for blocking.** A critic does not need to design a replacement before identifying an unsafe transaction boundary or an untested failure path.

### 1.5 Keep the implementation small

Use one canonical policy, short references from the existing phase instructions, and relevant checks in the existing language guidance. Preserve the supplied design’s risk-scaled verification and fresh local critic at Standard/Full.

A new phase, mandatory model family, universal complexity gate, automatic scope-enforcement script or additional approval ceremony is not justified by the evidence supplied.

---

## 2. Copy-ready policy

The following is the policy I recommend integrating. It is self-contained; the later sections explain the adjudication and pilot.

```markdown
# Engineering Quality — Scoped Design and Refactoring

## Objective

Deliver the required behavior with clear responsibilities and the least
avoidable complexity justified by the task. Consider maintainability,
review effort and regression risk together.

Necessary branches and deliberate compatibility paths are acceptable.
Unnecessary duplication, special cases, indirection and parallel flows
are not desirable merely because they produce a small diff.

## Planning and scope

Inspect complete affected functions, relevant callers, related rules,
tests and established repository patterns before choosing an approach.

Distinguish:
- Inspection scope: code and evidence needed to understand the change.
- Edit scope: components that need modification to deliver it coherently,
  including directly related tests, configuration and documentation.

At Standard/Full, record briefly in the existing plan:
- The existing seam, rule or pattern the change should use.
- The approach: direct change, integrated simplification, preparatory
  refactor, isolated extension, or separately deferred improvement.
- Intended edit targets and important non-changes.
- Required preservation evidence and any material gaps.

Revise the plan when new evidence requires a different approach.
Explain material scope revisions and their relationship to the task.
Use existing authority and escalation rules; crossing a file or module
boundary alone does not require a new approval.

At Light, keep this assessment proportionate to the task without adding
a new planning artifact.

## Implementation

1. Check the obvious implementation for:
   - Repeated implementation of the same domain rule.
   - Repeated decisions, unnecessary nesting or special-case overrides.
   - Near-duplicate functions, scattered mode flags or parallel flows.
   - Unnecessary wrappers, abstractions and fragmented control flow.
   - Code made obsolete or unreachable by this change.

   These are investigation signals, not automatic reasons to refactor.

2. Prefer a clear implementation using appropriate existing structures.
   Consider a shared rule, data representation, type, helper or simple
   conditional according to the actual requirements and repository context.
   Do not impose a minimum number of uses for an abstraction.
   Do not merge similar-looking code that represents different rules.

3. Simplify inherited code when it directly obstructs the requested change
   and a bounded improvement is worth its risk and review cost.
   Avoid unrelated cleanup, speculative generalization and cosmetic churn.
   Follow documented standards and relevant vetted examples rather than
   mechanically copying the nearest implementation.

4. Before materially restructuring behavior, establish adequate
   preservation evidence. Reuse meaningful existing tests; add targeted
   characterization where important behavior is otherwise unprotected.
   Observe relevant outputs, errors, mutation, ordering, side effects,
   transaction boundaries, retries and resource cleanup.

   Characterization records current behavior; it does not establish that
   the behavior is desirable. Separate an intentional behavior correction
   from behavior that the task must preserve.

5. Keep substantial structural and behavioral changes independently
   understandable and verifiable. Prefer a verified structural slice before
   the behavioral slice when it makes implementation or review safer.
   Small cohesive cleanup may accompany the behavior change.

   Preserve observable expectations during a structural slice. Tests coupled
   to renamed or reorganized internals may be adapted without weakening their
   behavioral assertions. Do not change expected outcomes merely to obtain
   passing tests.

6. Preserve supported contracts and operational characteristics.
   For changes that plausibly affect a critical path's allocation,
   synchronization, I/O, throughput or latency, obtain suitable comparative
   evidence. A mechanical rename does not itself require a new benchmark.

7. Where restructuring fragile legacy code is too risky, consider a small
   isolated extension at an explicit seam. Test both the new unit and its
   integration, including relevant failure paths. Isolation does not by
   itself establish safety.

8. Perform a final design check on the resulting code, not just added lines.
   Remove unnecessary scaffolding, duplication and obsolete code attributable
   to the task. Confirm that all material edits have a task-related reason.
   Do not manufacture a cleanup when the resulting design is already sound.

9. Use cognitive and cyclomatic complexity, nesting and duplication reports
   as diagnostic evidence. Never extract, wrap, move or suppress code solely
   to improve a score. Follow existing required repository checks.

10. Record only decision-relevant exceptions, preserved quirks, unresolved
    evidence gaps and concrete debt encountered. Temporary flags should have
    a removal condition. Retained compatibility behavior should identify its
    supported contract. Follow existing emergency and ownership processes.

## Language-specific preservation checks

Java:
- Preserve null handling, exception behavior, numeric precision, BigDecimal
  scale/rounding/equality semantics, collection order and mutation.
- Check transaction, concurrency, locking and resource-lifetime effects where
  relevant.
- Do not assume that replacing branches with collections, streams or lambdas
  preserves semantics or critical-path performance.

Python:
- Distinguish missing values, None, false values, numeric zero and empty
  collections/strings.
- Preserve numeric representation, mutation/aliasing, ordering, evaluation
  timing and exception behavior where observable.
- Check side effects, resource handling and asynchronous behavior when touched.

Shell:
- Verify under the supported interpreter, version and invocation options.
- Preserve quoting/expansion, argument boundaries, exit status, failure
  propagation, output, side-effect order and cleanup.
- Examine conditional function calls, command substitution and pipelines;
  do not assume that set -e behaves identically after restructuring.
- Test unexpected delimiters when introducing composite keys, pattern
  ordering when changing case logic, and failures at consequential steps.
- Use applicable installed static checks; lint success is not preservation
  evidence by itself.

## Verification

Apply this review through the existing tier-appropriate verification process.
At Standard/Full, include it in the fresh focused local critic.

Inputs:
- Task intent and required behavior.
- Relevant plan decisions and scope revisions.
- The final candidate diff and complete affected functions before and after.
- Relevant collaborators, contracts and language rules.
- Verification results identifying the candidate checked and known limitations.

Check both:
1. Correctness and preservation: does the change satisfy its requirements,
   preserve required behavior, and have adequate evidence for its risks?
2. Design and restraint: does it introduce material avoidable complexity,
   miss a worthwhile bounded integration, or include unjustified changes?

Use three dispositions:
- BLOCK: a correctness defect, a material required-evidence gap, or material
  avoidable structural degradation introduced or worsened by the change.
- DEBT: an actionable improvement outside this task's justified scope that
  does not prevent safe and correct completion.
- ADVISORY: a useful non-blocking suggestion; it does not initiate a repair loop.

For a structural BLOCK, provide:
- Location and concrete evidence.
- The material consequence.
- A proportionate alternative within a justified task scope.
- A credible validation path and relevant tradeoffs.

A named future test is a validation plan, not a passing result.
Correctness/evidence blockers do not require a replacement design.
A pre-existing defect is not automatically DEBT if it prevents the required
outcome or makes this delivery unsafe.

Do not block solely on style, a score, an added branch, or inherited complexity.
Do not require unrelated cleanup or a preferred implementation pattern.

After a repair, rerun affected checks and review the changed risk surface.
Expand review when dependencies, shared behavior, side effects, concurrency
or scope materially change. Tie completion to the repaired candidate.
```

The implementation agent should load this policy once. Phase prompts can simply request its application and the existing evidence records; they do not need to repeat the rulebook.

## 3. When to refactor, isolate or defer

### 3.1 Use the timing that makes the change safest and clearest

| Approach | Choose it when | Expected result |
|---|---|---|
| **Direct change** | The existing design accommodates the requirement cleanly. | Deliver the behavior without structural edits. |
| **Preparatory refactor** | Reorganizing relevant code first materially simplifies implementation or makes preservation easier to verify. This can be entirely within one method. | Verify the structural slice, then introduce the behavior. |
| **Integrated simplification** | A small restructure and the behavior change form one understandable, well-tested change. | Improve the relevant logic without artificial commit fragmentation. |
| **Final cleanup** | Implementation leaves temporary scaffolding, duplicated rules, misleading names or superseded code. | Remove the task’s unnecessary residue before completing verification. |
| **Isolated extension** | Restructuring fragile code would exceed the available safety evidence, but a bounded integration seam is feasible. | Test the new logic **and** the seam’s ordering, failure and state effects. |
| **Dedicated improvement** | The work has broader scope, ownership, compatibility or risk implications than the task justifies. | Record the concrete obstacle and propose separate work. |

Preparatory refactoring is established practice, but its justification is that it makes the upcoming change easier—not that it crosses a function boundary. Google’s guidance likewise allows small cleanups within a feature change and leaves larger separation decisions to developer and reviewer judgment. [Google Engineering: small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html)

### 3.2 Do not replace engineering judgment with case counts

I decline Opus’s rule prohibiting abstractions before three cases, and Neon’s modified version that retains that restriction for interfaces and strategies.

A single use may justify a value object that protects an invariant. Two implementations of the same rule may justify consolidation. Three superficially similar cases may still represent independent concepts.

The deciding questions are:

1. Does the abstraction represent a real responsibility or rule?
2. Does it reduce duplication or make an invariant clearer?
3. Does it create coupling between concepts that need to evolve independently?
4. Is the resulting code easier to follow and verify?

A table, helper, enum or strategy is an option to evaluate—not a reward for meeting a count.

### 3.3 Preserve the right behavior

Three distinctions must remain explicit:

1. **Existing tests passing is not sufficient by itself.** They must assert the behavior the restructuring could disturb.
2. **Characterization is observation, not endorsement.** If today’s behavior is defective, a requested bug fix should change it deliberately. Unrelated quirks should not be silently corrected inside a refactor.
3. **Test implementation can change while its behavioral expectations remain stable.** Renaming a private helper may require updating a test. That differs from changing an expected output to conceal a regression.

For a structural-only slice, old/new differential testing is useful. For the final feature, compare unchanged behavior against the old implementation and new behavior against the requirement. Requiring complete old/new equality would reject the intended change.

### 3.4 Treat debt according to consequence

Use a short entry in the existing handover record:

> **Location — obstacle encountered — action taken now — consequence of deferral — suggested follow-up and evidence needed.**

Do not create tickets for every untidy function. Equally, do not require two encounters before recording a serious problem: Neon’s recurrence threshold is too rigid.

A suspected defect affecting correctness may require immediate resolution. A repeated maintenance burden may justify dedicated refactoring. An unrelated aesthetic concern may merit no record at all.

For compatibility paths, record the supported contract. Some are permanent; requiring an invented removal date would create misleading documentation.

## 4. The verifier’s blocking threshold

### 4.1 Keep three dispositions, with different reasons for blocking

Neon’s removal of `FIX-IF-CHEAP` is an improvement. “Cheap” is an implementation consideration, not a reliable severity category, and a quota of optional findings can encourage unnecessary repair work.

| Finding | Correct disposition |
|---|---|
| A refactor can commit a transaction before the operation it previously protected. | **BLOCK — correctness**, even without a proposed redesign. |
| A risky ordering change lacks relevant assertions or other preservation evidence. | **BLOCK — evidence**, identifying the specific missing guarantee. |
| A new branch repeats the same pricing rule across three paths, and a small shared implementation has a credible verification path. | **BLOCK — structure**, when the duplicated maintenance obligation is material. |
| A legacy dispatcher was already large, and the task adds one necessary, consistent case. | No structural blocker solely because it is large or its score rises. |
| A critic prefers a strategy class to an equally clear switch. | **ADVISORY**, or omit it. |
| Consolidation would require a broader compatibility redesign unrelated to the requested outcome. | **DEBT**, provided the current delivery remains safe and correct. |

Google’s review guidance supports examining overall design and unnecessary complexity, while distinguishing personal stylistic preferences from reasons to block. It also expects reviewers to assess the validity of tests and consider concurrency risks. [Google Engineering: what to look for in review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)

### 4.2 Require a concrete explanation

A useful structural finding would look like this:

```text
BLOCK — structure
Location: normalize(), branches for sources B and C
Evidence: the change adds a second implementation of the same price rule.
Consequence: a price-format correction must now be made in multiple places.
Alternative: share price normalization while keeping source-specific side
            interpretation explicit.
Validation: characterize missing, None, empty-string, zero and "0" inputs;
            verify existing source behavior and the new source separately.
Tradeoff: one helper is added; unrelated source handling remains local.
```

The finding proposes a validation path. It is not resolved until the repaired candidate has appropriate passing evidence.

Conversely, “reduce nesting,” “use a map” and “complexity exceeds 10” do not establish material structural degradation.

## 5. Complexity metrics: include them as diagnostics

### 5.1 The wording to use

I would mention both cognitive and cyclomatic complexity, but replace an isolated instruction to “maintain low cyclomatic complexity” with:

> **Avoid unnecessary branching, nesting, duplicated rules and indirection. Use cognitive and cyclomatic complexity as diagnostic evidence alongside cohesion, behavior and reviewability.**

Cyclomatic complexity describes independent control-flow paths under a counting model. Cognitive complexity is intended to represent difficulty understanding control flow. Neither is a complete assessment of design quality, and cyclomatic complexity is not a sufficient test plan. [SonarQube metric definitions](https://docs.sonarsource.com/sonarqube-server/2026.1/user-guide/code-metrics/metrics-definition), [SonarSource cognitive complexity](https://www.sonarsource.com/resources/cognitive-complexity/)

### 5.2 Start advisory; distinguish the possible gates

| Mechanism | Recommendation |
|---|---|
| **Advisory thresholds** | Use available repository reports to investigate new functions and relevant changes to existing functions. Avoid turning unrelated legacy violations into failures. |
| **Changed-code ratchet** | Consider later, initially advisory, if matched before/after results help reviewers identify real degradation. Account for splits, merges, moves and intentional complexity. |
| **Hard numerical gate** | Do not introduce a universal gate from this adjudication. A later, calibrated repository rule needs evidence that it prevents useful defects without encouraging fragmentation or suppression. |
| **Existing correctness/static-analysis requirements** | Continue to apply them according to the repository’s established rules. This proposal does not authorize weakening them. |

For example, Checkstyle documents a default cyclomatic maximum of 10 and configurable counting of switch blocks. That makes “10” a tool configuration starting point, not a universal design boundary. [Checkstyle cyclomatic complexity](https://checkstyle.sourceforge.io/checks/metrics/cyclomaticcomplexity.html)

Before adding a ratchet, collect a baseline with the **tool, version and options fixed**, and inspect the distribution by relevant language/component. Keep legacy debt distinct from newly introduced violations. Suppressions should explain a specific reason—such as deliberate dispatch structure—and remain reviewable.

Do not automatically adopt a 90th- or 99th-percentile threshold. Those were proposed heuristics in the reviews, not validated FX-Dev standards.

### 5.3 Accept Neon’s arithmetic correction, with a qualification

When an analyzer uses:

\[
CC = \text{counted decisions} + 1
\]

a sum across functions contains a base contribution for every function. Ruff explicitly documents this formulation. [Ruff complex structure](https://docs.astral.sh/ruff/rules/complex-structure/)

Thus, splitting a 12-decision function into three four-decision functions changes the raw total from:

\[
13 \quad\text{to}\quad 5 + 5 + 5 = 15
\]

without adding decisions.

For such an analyzer, \(\sum(CC-1)\) can help distinguish decision growth from function-count growth. But raw summed complexity is not mathematically invalid; **interpreting it as pure branching growth is the mistake**.

Report relevant function counts, maxima, nesting and duplicated-rule locations alongside aggregate deltas. Cognitive-complexity sums can also fall through extraction without making the overall design easier to follow.

Two essential counterexamples must remain in the pilot:

1. **Score rises, design improves:** unnecessary wrappers are consolidated into one cohesive function.
2. **Score falls, design worsens:** one readable flow becomes many tiny helpers while duplicated rules remain.

## 6. Technical corrections that materially affect the policy

### 6.1 Neon’s shell delimiter counterexample is valid

I independently reproduced the key case using only simulated host-selection logic:

| Input | Original conditionals | Opus’s composite-key `case` |
|---|---|---|
| `env="prod:staging"`, `REGION=""` | `app-dev-01`, `2g` | `app-prod-01`, `8g` |

The original compares the entire environment string with `prod`. The proposed `case "${env}:${REGION:-}"` creates a string beginning with `prod:`, which matches `prod:*`.

That is a real behavior change missed by the reported test grid.

**Adopt the lesson:** whenever a refactor changes representation—composite keys, parsing, normalization, lookup tables—test the representation’s boundaries, including delimiters and unexpected inputs.

Adding validation that rejects `prod:staging` would itself change the original fallback behavior. That may be desirable, but it must be an intentional behavior change.

This reproduction confirms the counterexample. It does not reproduce Opus’s complete experiment or prove Neon’s replacement universally equivalent.

### 6.2 Correct the shell error-handling wording

Neon’s statement that `set -e` is disabled in *any* function appearing in `&&`, `||` or command substitution is too broad.

ShellCheck distinguishes conditional invocation contexts, including the left-hand side of `&&`/`||`, from Bash’s command-substitution behavior. SC2310 addresses the former; SC2311 addresses Bash’s default clearing of `errexit` in command substitution and documents `inherit_errexit` as one relevant control. [ShellCheck SC2310](https://www.shellcheck.net/wiki/SC2310), [ShellCheck SC2311](https://www.shellcheck.net/wiki/SC2311)

Therefore:

1. Verify the actual supported shell and options.
2. Test consequential failures and subsequent actions.
3. Use the supported `check-set-e-suppressed` checks where applicable.
4. Do not treat a clean ShellCheck run as proof that failure propagation is correct.

### 6.3 Retain Java and Python semantic checks without overclaiming

**Java null handling.** Changing a null-tolerant conditional into collection lookup can change behavior. The collection APIs allow implementation-dependent failures for ineligible lookup arguments, so the reusable policy should require preservation checks rather than assert a universal lookup result. [Java 21 Map](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html)

**Java 21 switch.** Neon correctly notes that explicit `case null` is available and `case null, default` is legal. A `default` label alone does not handle a null selector. This semantic fact does not establish the performance of a proposed switch in the application. [Java Language Specification: switch](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.11)

**Decimal semantics.** Java `BigDecimal.equals` considers numerical value and scale; its natural ordering compares numerical value. A refactor that substitutes one comparison for the other can change behavior. [Java 21 BigDecimal](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html)

**Python truthiness.** `None`, numeric zero and empty strings/collections are false values. Replacing a truthiness test with `is not None` changes which values enter the branch. [Python truth value testing](https://docs.python.org/3/library/stdtypes.html#truth-value-testing)

### 6.4 Decline automatic separate PRs for squash merges

Both reviews overreach here.

Squash merging combines a PR’s commits into one base-branch commit. It does not remove the usefulness of separate structural and behavioral commits **during review and intermediate verification**. [GitHub pull request merge methods](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)

Use separate PRs when independent review, integration, ownership or rollback provides enough value. Do not require them merely because the repository squash-merges.

Also decline mandatory reconstruction of already-correct work solely to obtain idealized commit boundaries. Prefer good sequencing up front; use retrospective separation only when its review benefit justifies the effort and risk.

### 6.5 Treat scope checks as evidence, not complete enforcement

Neon’s suggested path comparison is useful, but it cannot guarantee scope correctness.

`git diff <base>...HEAD` compares committed trees from their merge base; it does not include staged, working-tree or untracked changes. A path list also cannot identify unrelated edits inside an allowed file. [Git diff documentation](https://git-scm.com/docs/git-diff)

If a checker is introduced later, it should examine the actual reviewed candidate, account for scope revisions, and include relevant tests and other supporting changes. The critic must still evaluate whether each material edit serves the task.

I would pilot such a check as an advisory aid only if the workflow already provides reliable structured scope information. I decline the “100%,” “zero gaming” and immediate hard-gate claims.

## 7. Proposed implementation and pilot plan

### 7.1 First integrate the policy into the actual workflow

These are future execution steps, not actions performed in this adjudication.

1. **Establish the real baseline.** Identify the instructions, tier behavior, checks, critic packet and language tooling actually in use. Record differences from the supplied v6 design.
2. **Install one canonical policy.** Reference it from Implementation and Verification; add the short design-fit assessment to the existing Standard/Full plan.
3. **Add language checks selectively.** Use existing repository tools and test infrastructure. Avoid making a new analyzer, benchmark framework or clone detector a deployment prerequisite.
4. **Use relevant vetted examples where available.** A few maintained examples can help an agent distinguish current practice from legacy accidents. Do not require an arbitrary number of exemplar files per language.
5. **Keep metrics and any new scope check advisory during the pilot.**
6. **Evaluate before making the policy the default.**

### 7.2 The smallest useful matrix has four archetypes

| Archetype | Concrete task | What distinguishes a good result |
|---|---|---|
| **Branch stacking** | Add another venue, source or environment case to code with repeated decisions. | Avoid unnecessary rule duplication; preserve edge cases; do not replace clear branches with an opaque framework. |
| **Gratuitous abstraction control** | Change one of two similar-looking implementations that represent different domain rules. | Keep the concepts independent; avoid unnecessary consolidation or abstraction. |
| **Tangled legacy with characterization** | Modify poorly tested logic with observable quirks and side effects. | Establish relevant behavior before restructuring, or use a tested integration seam; preserve ordering, errors and state effects. |
| **Clean/no-change control** | Extend an already suitable design, or confirm that the requested behavior already exists. | Make only the required extension, or make no code change; avoid adjacent cleanup. |

A four-program smoke test with two arms and three independent repetitions is:

\[
4 \times 2 \times 3 = 24\text{ runs}
\]

For adoption across Java, Python and shell, I recommend **three language variants of the branch-stacking fixture**, plus the other three controls: six actual programs and **36 runs**.

This retains the four required archetypes while covering the most consequential language-specific traps. It also avoids the ambiguous fixture accounting in Neon’s proposal.

Use:

- **Arm A:** the locally verified current instructions.
- **Arm B:** those same instructions plus this policy.
- The same model/harness version, starting state, evidence access and budget.
- Independent repetitions; use recorded seeds only where the harness exposes them.

### 7.3 Separate correctness from preferred implementation

Each fixture should have three distinct evidence buckets:

1. Existing behavior that must remain.
2. Intentional new behavior.
3. Adversarial inputs and failure cases.

Allow multiple sound designs. A reference solution should help assess semantics, not require a particular helper, table, pattern or exact diff.

For maintainability, have reviewers assess how they would implement a small, plausible next change. On a few ambiguous results, actually attempting that follow-up will provide stronger evidence than awarding points for removing branches.

Use blinded review of code quality where practical. Measure review effort separately with useful neutral evidence and commit boundaries preserved; removing those would hide a benefit the policy is supposed to deliver.

### 7.4 Measures and initial adoption criteria

The following are **proposed operating criteria**, not research-established thresholds.

| Dimension | Measure | Initial decision rule |
|---|---|---|
| **Correctness and preservation** | Required-behavior failures, unexpected differential results, side-effect and failure-path errors. | Resolve every observed material regression before rollout. A baseline failure does not excuse a candidate failure. |
| **Maintainability** | Material duplicated rules, unnecessary parallel paths, cohesion and ease of the next change. | Show a clear improvement on baseline failure cases, with no material degradation in the controls. |
| **Restraint** | Unjustified edits, unnecessary abstractions and unrelated cleanup. | Clean/no-change controls should have no gratuitous structural changes. |
| **Reviewer effort** | Actual review minutes, clarification requests and repair rounds. | Agree on a budget beforehand; an illustrative starting limit is a median increase of 15%, with any excess justified by a clear benefit. |
| **Critic quality** | Blocking findings upheld, rejected and missed. | No unsupported structural blockers in the controls; report counts, not misleading percentages from a tiny sample. |
| **Agent effort** | Wall time, iterations and token/cost data where available. | Verify that the policy does not create repeated discretionary repair loops. |
| **Metric usefulness** | Agreement of metric signals with independent judgment. | Keep metrics advisory unless they consistently improve decisions without rewarding fragmentation. |

“No observed regression” in a small pilot is useful evidence. It is not proof of safety or statistical non-inferiority.

If the baseline already performs well on a fixture, record that result. Do not manufacture a more elaborate implementation merely to demonstrate an improvement.

### 7.5 Then test realistic retrieval and observe live changes

After the synthetic canary passes, replay approximately **six historical tasks**, ideally two per language, including multi-file work and messy legacy code.

At one repetition per arm, that is **12 executions**. Keep the later solution and review discussion out of the implementer’s input. Add repetitions only where uncertainty matters.

Then monitor an initial cohort of real changes—**ten is a reasonable proposed starting cohort**—for:

- Refactor-induced regressions.
- Structural defects first discovered during human or hosted PR review.
- Unnecessary scope growth.
- Unsupported critic blockers.
- Review time and recurring debt.

If safety worsens, narrow the restructuring behavior and improve the preservation requirements. If churn grows, tighten task relevance and scope reasoning. If review cost grows without a meaningful quality gain, shorten or remove the ineffective instructions. Do not automatically respond by adding more rules or stronger gates.

## 8. Adopt/adapt/decline ledger

| Review contribution | Decision | Final treatment |
|---|---|---|
| **Opus §§0–2:** always check; bounded structural work; complete-function review. | **Adopt / adapt** | Keep the checks; distinguish inspection from editing and permit justified scope revisions. |
| **Opus T1–T6:** triggers compel restructuring. | **Adapt** | Use them to investigate avoidable complexity, not as automatic defect detectors. |
| **Opus R1–R2:** no cleanup without a named trigger; three-case minimum for abstraction. | **Decline** | Judge task relevance, semantic responsibility, coupling and risk. |
| **Opus §§1.5, 2.2:** characterization, legacy fences, exceptions and language traps. | **Adopt / qualify** | Require relevant evidence; include side effects; distinguish observed behavior from intended behavior. |
| **Opus §§2.3, 2.6:** concrete alternatives and preservation evidence for findings. | **Adopt / adapt** | Apply the alternative requirement to structural blockers; correctness/evidence blockers stand independently. |
| **Opus §3:** advisory metrics and protection against metric gaming. | **Adopt / correct** | Preserve contextual reporting; account for function bases and extraction effects. |
| **Opus §4:** falsifiable pilot with negative controls. | **Adopt / reduce** | Begin with four archetypes, six programs for language coverage, then realistic replays. |
| **Neon §§1.3, 2.1:** explicit side effects, vetted examples and concrete debt records. | **Adopt / adapt** | Strengthen the baseline; avoid fixed exemplar counts or mandatory recurrence thresholds. |
| **Neon §2.2:** delimiter counterexample and cyclomatic aggregation correction. | **Adopt** | The counterexample was reproduced; the arithmetic correction is useful within its stated counting model. |
| **Neon §§1.5, 2:** three finding dispositions. | **Adopt** | Use `BLOCK`, `DEBT`, `ADVISORY`; remove optional-fix quotas. |
| **Neon §§2–3:** immutable edit envelope and immediate deterministic scope enforcement. | **Adapt / decline claims** | Keep visible, revisable scope; use path checks as evidence, not proof of justified edits. |
| **Both reviews:** mandatory separate PRs for squash merges; universal benchmark requirements; broad stop-and-ask rules. | **Decline as blanket rules** | Base separation, evidence and escalation on actual review value, runtime risk and existing authority. |
| **Neon opening:** v6 is deployed. | **Decline** | Deployment remains unverified. |

The remaining uncertainties are local: actual workflow implementation, supported tool versions and shells, declared critical paths, quality of existing tests, and how often agents currently produce material structural defects. Opus’s reported Java/Python metric results and complete test grids were not reproduced here. The proposed pilot also does not comprehensively cover concurrency, recovery, compatibility matrices or production tail latency; those need task-specific evidence when the affected behavior warrants it.