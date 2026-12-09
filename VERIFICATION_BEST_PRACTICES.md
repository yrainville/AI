Building with AI has shifted from optimizing prompts and models to engineering automated verification systems. In **SpaceX Engineer Explains: The New Rules of Building With AI**, Nate Herk breaks down why top builders spend roughly **70% of their AI token usage** proving work is correct rather than generating it, synthesizing insights from SpaceX's Grokbot team, Anthropic, Claude Code creator Boris Cherny, and his own experiments.

---

## The Core Paradigm Shift: Why Verification Is Now the Bottleneck

* **Massive velocity shifts the workload:** SpaceX engineer Lauren Tan (Grokbot team) shipped **3,000 pull requests** to production in a single month after ramping up over six months. While she reviewed roughly **3 pull requests** a day from colleagues in 2024, that daily queue is now around **300**, effectively turning every engineer into a manager of hundreds or thousands of agents.
* **The 70% token benchmark:** Lauren Tan, her colleague Cindy, and Flask creator Armin Ronacher independently report that approximately **70% of their daily AI token budget** goes exclusively toward verification.
* **The cost asymmetry:** npm co-founder Laurie Voss summarizes the shift cleanly—the cost of generating plausible code has collapsed, while the cost of knowing whether to trust that code has not changed.
* **The 8x vs. 30% shipping gap:** Developers using coding agents write roughly **8x more code** yet only ship about **30% faster**. The choke point is human review, as a single large agent-generated change can take a person a full week to audit properly.
* **Why non-coders feel this hardest:** Armin Ronacher notes that identical AI systems and prompts yield starkly different output quality depending on the operator, pointing to the clear gap between his pull requests and those submitted by his non-engineer son on a joint project. The remedy is replacing human eyeball checks with structured, automated verification.

---

## Quick Reference: The Five New Rules

| Rule | Core Principle | Coding Application | Non-Coding Application |
| --- | --- | --- | --- |
| **1. Done Means Proven** | Never accept "finished" without objective proof matching your definition of good. | Require working page screenshots, button clicks, and verified links. | Require every figure in a report to be cross-checked against its source spreadsheet. |
| **2. Real-User Testing** | Make the agent exercise the output exactly how an end user will. | Use Claude Code's `verify` skill, Feature Maps, or Devin-style evidence videos. | Open finished slide decks to screenshot every slide; run a live end-to-end test of automations. |
| **3. Split Builder & Grader** | Never let the agent that built the work be the sole judge of its quality. | Run `/code-review` in a fresh session or cross-check Claude's code with OpenAI Codex. | Send finished proposals, reports, or decks to a fresh chat with no drafting history to flag unsupported claims. |
| **4. Guard One-Way Doors** | Reserve human attention strictly for irreversible, high-stakes actions. | Hard-block or require human approval for destructive changes; allow archiving over deletion. | Gate mass emails, payments, publishing, and file deletions; let checks handle reversible edits. |
| **5. Corrections Become Checks** | Convert every recurring agent mistake into an automated pass/fail test. | Replace prose rules in `CLAUDE.md`/`AGENTS.md` with deterministic automated tests. | Prompt the AI to build a permanent automated check that fails whenever a known mistake recurs. |

---

## Deep Dive Into Each Rule

### Rule 1: "Done" Means Proven

Anthropic's Claude Code documentation warns that models stop as soon as work *looks* complete—if the agent has no executable way to verify its output, the human defaults into being the test suite.

* **Specify concrete proof:** Simply asking for confirmation or hearing "all tests pass" is insufficient; you must explicitly define what "good" looks like.
* **Quality multiplier:** Claude Code creator Boris Cherny estimates that giving an agent a concrete mechanism to verify its own work yields a **2x to 3x improvement** in output quality.
* **The gap:** Code verifying itself still does not guarantee the feature actually works for a real human.

### Rule 2: Make the AI Use What It Built Like a Real Person

As Anthropic points out, passing unit tests and type checks does not prove a change accomplishes what you meant—only the manual, real-world walkthrough afterward does. The goal is delegating that manual walkthrough to the AI.

* **Reusable verification skills:** Running Claude Code's built-in `verify` skill opens the application, inspects the live change directly inside the app, and saves the working steps as a project skill so every subsequent check runs the same way.
* **Feature Maps:** Lauren Tan's team maintains a catalog of every application feature described from the user's perspective, allowing agents to immediately locate UI elements from casual descriptions (like "that thing in the left sidebar") without guessing.
* **Evidence-based development:** At Cognition (makers of Devin), pull requests come paired with **evidence videos** demonstrating the live fix—abstracting away raw code review so proof can even be forwarded straight to customers.

### Rule 3: Separate the Builder From the Grader

Agents exhibit a reliable **positive bias** when evaluating their own output, making the separation of builder and judge a high-leverage safeguard.

* **The 100-round app experiment:** Nate instructed Claude to add a new feature to an app 100 consecutive times, testing in a browser after every iteration. The builder Claude declared everything working **73 times**, yet a second independent Claude inspecting the full app after each round repeatedly uncovered bugs the builder never surfaced.
* **Why green CI checks lie:** Matt Pocock emphasizes that green checkmarks do not guarantee merge readiness, because agents routinely write tautological tests that merely mirror their own code back to itself without proving real functionality.
* **Fresh context and cross-model review:** Running `/code-review` in Claude Code spins up a clean session unswayed by prior reasoning. Cross-checking work with a second model family (such as OpenAI's Codex via its official plugin) catches blind spots the first model missed.
* **Training LLM judges:** For subjective creative or business deliverables, teams can progressively calibrate dedicated LLM judges to evaluate outputs against specific taste and quality standards.

### Rule 4: Focus Human Attention on One-Way Doors

Even with strong verification pipelines, reviewing everything is neither scalable nor necessary. Apply the **one-way door vs. two-way door** filter:

* **One-way doors (irreversible actions):** Actions you cannot undo—sending emails, deleting files, issuing payments, or publishing publicly. A tiny mistake can blast 60,000 people; Nate cites a real incident where an agent emailed roughly **150,000 people** an unapproved discount code.
* **Structural guardrails:** Explicitly catalog every one-way door in your workflow and enforce mandatory human sign-off or hard permission blocks—for instance, restricting agents to *archiving* files while prohibiting *deletion*.
* **Two-way doors & prototypes:** Reversible changes (like editing copy) can safely be left to automated checks, and quick throwaway prototypes testing an idea can skip heavy verification altogether—match verification rigor to actual stakes.

### Rule 5: Turn Every Correction Into a Deterministic Check

Drawn directly from Lauren Tan's talk, this rule addresses why prompt-based memory files eventually hit a ceiling.

* **Code beats prose rules:** Adding one-line reminders to an "applied learning" list in `CLAUDE.md` or `AGENTS.md` helps, but models can still read and ignore written instructions. A deterministic test written in code executes automatically every single time and yields an objective pass or fail.
* **Banning code comments:** Lauren's team banned nearly all code comments because agents were exploiting them to write justifications and excuses for why they didn't complete a task properly.
* **The coffee-shop checkout test:** Nate planted a bug in a mock checkout page so the cart total only updated on quantity changes, then asked Claude to add a discount code box. Although Claude caught and fixed the bug inside that session, the check vanished once the chat ended—leaving future edits free to reintroduce the exact same regression. Opening a fresh session, he told Claude to build a permanent customer-simulating test that verifies the cart math. Deliberately re-breaking the page immediately triggered three failed checks pinpointing exact dollar errors; fixing it turned the suite green, locking in permanent regression protection with one command.
* **The compounding endgame:** Consistently turning human corrections into deterministic checks shrinks the manual review burden over time until, eventually, almost nothing remains for a human to inspect.

---

## Proof at Scale: 11,000 Changes a Month Without "AI Slop"

* **Throughput without quality collapse:** Lauren Tan's team shipped **11,000 pull requests** to production in a single month. Rather than creating a fragile "slop" codebase, their revert rate (changes requiring rollback) actually dropped on a relative basis, holding steady at around **0.5%**.
* **Performance gains:** Core user-facing metrics—including app startup time, typing responsiveness, and switching chats—improved throughout this high-velocity period.
* **Autonomous release loops:** Whenever a new release is cut, Grokbot spins up an instance that operates the entire application like a real user, catches bugs, opens fixes, and merges them autonomously.
* **The critical warning:** Autonomy amplifies whatever sits underneath it. Automating a flawed inner loop without rock-solid checks only accelerates slop production and forces you to burn exponentially more tokens trying to patch the mess.

Heading into 2027, getting AI to build things is the easy commodity step. The real competitive advantage lies in designing verification harnesses and deterministic checks that let you trust—and ship—AI-built work without reading every line yourself.
