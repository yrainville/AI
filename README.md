# ctlctl — single-file handoff for the offline work agent

**Current decision record and implementation brief — 2026-11-04.**

This is the complete transferable implementation brief. It includes the user's decisions, requirements, research conclusions, source facts, relevant original agentctl prompt content, delivery steps and acceptance checks. The implementation agent needs no other handoff file, prior conversation, research report or online resource. Public links in section 3 are optional attribution only; every fact needed to use them is summarized here. Inspect actual work-host code, installed tools and locally available documentation before relying on a capability.

This file does not select the ctlctl implementation repository or the user's runtime-data directory. No companion files need to be imported with this handoff. Publishing or pushing changes to that transfer repository is outside this documentation task.

This handoff was prepared as documentation only. No ctlctl implementation or user-repository change occurred while preparing it. The current decisions below govern implementation; the embedded decision trail in section 16 resolves older recommendations without requiring their original documents.

## 1. Build the useful personal tool first

Build our own tool, **ctlctl**. The user types ctlctl and sees conversations needing attention, then quickly enters the real native coding-agent CLI and returns to the manager. Preserve a personal idea/task/draft trail in ordinary files.

The immediate goal is a reliable, fast, attractive personal slice today or tomorrow if existing code and session facilities make that feasible. This is a prioritization target, **not a promise that an untested custom terminal host can be made reliable in a day**. Company-wide adoption and a general orchestration platform come later.

Python is preferred. Do not implement ctlctl in Rust or require a Rust build toolchain. Existing **agentctl** reportedly uses Python curses and SQLite; **Textual is available internally**. Existing agentctl source and a useful internal cost project are at work and cannot be inspected from the environment where this handoff was prepared. Locate and inspect them there. Their exact paths are discovery items, not reasons to wait for another user reply here.

**Portable text files are authoritative. Existing agentctl SQLite contents are disposable by explicit user decision.** A local untracked SQLite index/cache is optional and rebuildable. Preserve authored notes/tasks/drafts, provider transcripts and internal cost-project data. The disposal decision concerns agentctl's SQLite contents, not arbitrary databases.

### Latest backend facts and preference

- **shpool and zmx are not internally available.** Neither is a prerequisite; do not assume Internet installation.
- **tmux is available.** The user previously preferred an alternative and does not want Windows Terminal tab switching. This handoff reopens **evaluation of an invisible, optional tmux backend**, not a mandatory tmux product or a claim that the user accepted it as the final implementation.
- Inspect existing approved tools and provider-native persistent/background sessions before writing terminal-host infrastructure.
- A realistically scoped Python PTY/session host is a possible separate engineering route. Do not present it as already reliable or a guaranteed one-day deliverable.

**Pragmatic immediate recommendation:** inspect/reuse good agentctl services; choose curses versus Textual on actual delivery cost and UX; introduce a small SessionHost boundary. First test any existing approved/native host. If insufficient, timebox an **opt-in private tmux backend spike**, since tmux is known available. Continue cost, drafts, attention and task navigation independently. If tmux is unsuitable or unwanted after evaluation, retain those useful capabilities while realistically scoping an approved alternative or qualified Python host. A direct-launch-only mode must disclose that it does not meet persistent background-session survival.

## 2. Product contract

“Active” means **non-archived**, not necessarily running. Support many conversations per provider. Target **Claude Code, OpenAI Codex CLI, GitHub Copilot CLI, Amp CLI and xAI Grok Build**. Verify which executable the user's “Grok CLI” actually denotes.

| Capability | Current scope |
|---|---|
| Launch/reopen | ctlctl; restore context, selection, filters and useful UI state |
| Attention | Questions, approvals, errors/interruption and review-ready results with truthful evidence |
| ASKED | Sanitized recent assistant summary as preview, never authority or reliable live-state signal |
| Cost | Existing internal cost source in initial slice; provenance, attribution, freshness and unknown |
| Remaining usage | Quota/reset where supported; unknown even when cost is known if quota unavailable |
| Native interaction | Actual provider CLI, predictable return in the same Windows Terminal tab |
| Survival | Managed active work survives manager exit and SSH disconnect on the qualified host/backend |
| Contexts | Named contexts span folders/repos/non-repo locations; actual host/cwd/worktree visible |
| Tasks | One task links multiple conversations/providers/repos; conversations may be taskless |
| Emacs drafts | Durable authored prompt files, safe editor round trip, explicit target/delivery state |
| Notes | Durable “what to do when I return” notes on conversation/task/context |
| Archive/search | Reversible archive/unarchive, searchable archived history; no deletion implied |
| Adoption | Discover/map outside-created saved conversations without stealing unmanaged terminals |
| Keyboard | Emacs-first editing/navigation, configurable return key, stable short labels |
| Hyperlinks/diffs | Deliberate safe file/HTTPS/editor/diff navigation; preserve supported native links |
| Workflow | FX-Dev owns Jira/PR/merge transitions and approval gates |
| Deferred | Controller agents, inter-agent messages, recurring monitoring, richer direct UI; Vim-native mode and broader rollout later |

Do not defer cost, attention/ASKED, durable Emacs drafts, native interaction/links, archiving or task-to-multiple-conversation navigation behind a company platform, DB migration or coordinator.

Start with real personal conversations and reliable existing adapters while probing all five targets. During incremental delivery, disclose partial coverage. A fake adapter is for tests, not proof its provider works.

## 3. Evidence and source facts

Distinguish these in implementation notes:

- **User-confirmed:** Python preferred/no Rust; agentctl curses/SQLite; Textual/tmux available; shpool/zmx unavailable; projects at work; text authority; old agentctl SQLite disposable.
- **Public finding:** official material checked on 2026-11-04, summarized below.
- **Proposal/inference:** ctlctl architecture/backend profiles in this file.
- **Work-host unknown:** installed versions/native features, actual agentctl architecture, cost interface, allowed deployment, filesystem and SSH/logout policy.
- **Tested at work:** only after running the relevant check and retaining its result.

### Findings useful offline

The paragraphs below contain the relevant source conclusions in full for this implementation brief. Source links are optional for later verification when Internet access is permitted. Do not fetch them as a work-host prerequisite; use installed help, shipped source/documentation and harmless local tests to establish actual support. These dated public findings are leads, not a claim of tested compatibility.

**tmux:** official docs describe detach/reattach while programs continue, and separate clients/server. Its manual provides private config/socket namespaces, disabled prefix keys, hidden status, unprefixed key bindings and direct multi-argument new-session execution on current versions. These support the optional proposal; they do not prove the firm's version/compatibility. Normal attach permits other clients, so ctlctl needs writer ownership. [Official guide](https://github.com/tmux/tmux/wiki/Getting-Started), [project-linked manual](https://man.openbsd.org/OpenBSD-current/man1/tmux.1).

**Python:** Unix pty provides PTY creation/fork/spawn primitives and is platform dependent. subprocess documents start_new_session=True calling setsid on POSIX. These APIs do not themselves provide a reconnectable terminal service; the broker/replay requirements below are engineering inference. [PTY docs](https://docs.python.org/3/library/pty.html), [subprocess docs](https://docs.python.org/3.11/library/subprocess.html).

**Claude Code:** current official docs describe interactive resume, claude agents --json, claude attach and supervisor diagnostics. Agent-view docs describe full interactive attachment/detachment; Ctrl+Z returns to the starting shell when attached from there, while Ctrl+C retains interrupt behavior. Probe this native-host route locally. Do not assume installed support, same-process continuity or preservation of every in-flight tool/subagent. Do not alter/stop existing sessions merely to investigate. [CLI reference](https://code.claude.com/docs/en/cli-reference), [agent view](https://code.claude.com/docs/en/agent-view).

**Codex:** first-party source exposes resume, archive and unarchive command families with native IDs/names. Check installed help/source for actual flags. A saved thread or separate app-server does not itself prove observation of an existing native process. [CLI source](https://github.com/openai/codex/blob/main/codex-rs/cli/src/main.rs).

**Copilot:** GitHub documents local session history, copilot --resume SESSION-ID and --continue. Deletion/reindexing are distinct from ctlctl archive. Do not invoke model-generated history reports to refresh a dashboard. [Session docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/chronicle).

**Amp:** official docs separate stable T-… threads from execution location and document CLI list/search/archive. Archive and permanent delete differ. A remotely running thread is not necessarily a local persistent PTY. [Thread docs](https://ampcode.com/docs/threads).

**Grok:** the first-party project identifies Grok Build as grok, with interactive/headless/ACP modes. ACP is not proof of the same native interactive execution. Verify the installed product/session/usage/hook interfaces. [README](https://github.com/xai-org/grok-build/blob/main/README.md).

**SQLite:** WAL requires same-host shared-memory cooperation and is unsuitable for a DB shared across a network filesystem. Keep any optional index host-local, not under a potentially shared personal-repo mount. [WAL docs](https://sqlite.org/wal.html).

**Emacs:** emacsclient normally waits; --no-wait changes that behavior. Do not add an unverified --wait flag: ordinary waiting is requested by omitting --no-wait. Inspect Emacs 30 help and choose existing/new/terminal frame deliberately. [Client options](https://www.gnu.org/s/emacs/manual/html_node/emacs/emacsclient-Options.html).

No public finding proves the firm's build has a cost/quota API, archive action, live attach, hook or scheduler. Retain local versioned fixtures and explicit unsupported/unknown.

## 4. First work-host investigation

Keep this short and read-only before substantial coding; do not create a permission queue.

1. Locate agentctl's command, wrapper target and repo. Read applicable instructions, README, tests and Git state.
2. Map UI/rendering/input, provider discovery/history, supervision, resume/attach, cost hooks, notes/drafts/tasks, archive and SQLite usage.
3. Locate the internal cost project through known work docs/config/commands or bounded relevant-folder search. Inspect its supported read route, IDs, update cadence and examples. Do not guess similarly named repos or scan unrelated private material.
4. Record installed Python/Textual/curses versions and approved packaging. Do not assume public pip, admin rights or a compiler.
5. Establish where Windows Terminal, ksh, SSH, ctlctl and each CLI run. The original agentctl design described an offline RHEL9 Linux development VM; that historical environment description is embedded here as a discovery lead, not a guarantee of the current topology.
6. Probe all five provider identities/help/versions and safe read-only capabilities: discovery coverage, IDs, resume versus attach, state evidence, archive and cost mapping.
7. Inspect existing agentctl supervision and provider-native hosts before inventing a broker. A headless worker is not automatically a native terminal host.
8. Confirm tmux version/allowed use. shpool/zmx are unavailable; do not spend this slice installing them. Inventory already approved alternatives if relevant.
9. Check private runtime dirs, personal-text/cache filesystem type and whether logout policy kills user processes. Test SSH reconnect; nohup or detached launch alone is insufficient evidence.
10. Inspect Emacs/emacsclient/editor configuration without changing global setup.

Diagnostics should report paths/versions/capabilities, partial coverage and safe failures with secrets redacted. No environment/token/prompt dumps.

Return a compact inspection note: reusable parts, smallest delivery route, backend feasibility, cost route and unresolved checks. Make routine reversible choices and proceed; ask only after relevant local evidence is exhausted or a real boundary remains.

### Curses versus Textual

| Extend curses when… | Use a narrow Textual presentation when… |
|---|---|
| Existing UI is reliable and the desired layout is quick to improve | Installed Textual materially improves the personal UI within the short delivery window |
| Working services can stay intact | Discovery/storage/cost/session services can still be reused |
| Resize, editing, color and tests stay manageable | Actual keymap/resize/latency and packaging checks pass |
| It delivers useful behavior sooner | It costs less than the required curses additions |

Compare one representative conversation list, attention preview, draft action and task navigation. Keep services separate from UI. Do not maintain two production UIs, mandate a rewrite or select by fashion.

## 5. Backend decision

The host owns live terminal/process persistence; ctlctl owns organization/navigation. Host implementations may differ by provider.

| Candidate | Assessment | Risk/tradeoff | Proof |
|---|---|---|---|
| Existing agentctl approved host | Inspect first | May own headless workers rather than real native UI | Real attach/return, survival, ownership |
| Provider-native background/attach | Strong where installed | Version-specific; idle worker restart differs from same-process attachment | Native commands, active-work continuity, return, SSH behavior |
| Optional private tmux | Known available; quickest general persistence spike | Terminal layer and prior user preference remain relevant | No tabs/mux workflow; keys, links, native features, writer safety |
| Existing approved alternative | Only if actually present/permitted | Name does not establish capabilities | Same tests |
| Python persistent PTY broker | Separate controlled engineering route | We own terminal/input/recovery correctness | Defined subset, measured validation |
| shpool / zmx | Unavailable internally | Not immediate route | Revisit only if approved availability changes |
| Direct native launch/resume | Useful degraded mode | No guaranteed detached/SSH survival | Label limitation; not full persistence |

shpool is a lightweight persistent named-terminal service with attach/detach. zmx is a minimal persistent terminal-session attach/detach utility. Both motivated the abstraction; neither belongs on the current critical path.

### 5.1 Immediate order

1. Inspect existing/native approved hosts.
2. Prove a native route where it preserves required active work and interaction.
3. Prepare an opt-in private tmux profile and timeboxed spike if needed. Notes/tasks/cost/discovery must not depend on tmux.
4. Pilot it only if UX/native compatibility pass. “No tabs” does not itself establish acceptance of hidden multiplexer limitations.
5. If unsuitable or unwanted, evaluate already approved alternatives, then estimate a bounded Python host separately. Deliver useful independent capabilities with precise unmet survival/attachment checks.

This is backend reuse, not adoption of another agent-management product. ctlctl remains our own manager.

### 5.2 Optional invisible tmux profile

**Design proposal, not work-host-tested configuration:**

- Manager runs in the ordinary terminal outside tmux.
- A private tmux server/config holds one full-screen session per managed execution. No splits/status/chooser/tab workflow is required of the human.
- Selecting a conversation restores the manager terminal and runs foreground attach.
- A configurable unprefixed key detaches only that client. The invocation returns; ctlctl restores its screen/selection.
- The same key in ctlctl can attach the last selected conversation.
- Manager exit leaves server/agents alive. Reopen by verified backend/native identities.
- Show backend identity in settings/diagnostics. Invisible means low-friction UX, not hidden dependencies.

Illustrative current primitives:

~~~tmux
# Private ctlctl config only; never overwrite ~/.tmux.conf.
set-option -g status off
set-option -g prefix None
set-option -g prefix2 None
set-option -s exit-unattached off
bind-key -n F12 detach-client
~~~

F12 is only an example. Test terminal/ksh/SSH/provider collisions and Emacs Ctrl/Meta behavior. Check local help/scopes before using this profile. Do not enable unrestricted terminal passthrough as a casual compatibility fix.

Illustrative shapes:

~~~text
tmux -L ctlctl-<user-host-token> -f <private-config> new-session -d -s <opaque-session> -c <cwd> <provider-program> <provider-args...>
tmux -L ctlctl-<user-host-token> attach-session -t <opaque-session>
tmux -L ctlctl-<user-host-token> list-sessions
~~~

These are not blind shell snippets. Use argument vectors, restrictive generated names, exact recorded targets and verified local parsing. tmux has its own grammar besides shell parsing; separator-containing metadata must remain data. If safe multi-argument execution is unavailable, use a narrow launcher/request-file design with deliberate quoting, not concatenated untrusted text.

Do not attach -d to displace another client's work. Check/lease ownership; reject conflicts or offer supported read-only observation. Attaching is not sending. Do not use send-keys plus blind retry to deliver prompts.

Potential limits: keyboard protocols/Escape latency, nesting, screen/scrollback, hyperlinks/clipboard and image/file flows may differ behind tmux. Test required features; show provider/backend limitations instead of promising full fidelity.

### 5.3 Realistic Python host alternative

Python PTY primitives can support a prototype, not automatically a durable host. The following is engineering inference, not tested code.

~~~text
ctlctl client/TUI -- private local socket --> persistent broker
                                             |
                                             +-- owns PTY master/output draining
                                             +-- execution/native identities
                                             +-- provider on PTY slave
                                             +-- writer, resize, exit/recovery
~~~

The broker, not the UI, owns the PTY master and execution lifetime. It must be independent of SSH/manager process groups. start_new_session=True, nohup or ordinary pipes alone do not provide reconnect or terminal-state restoration.

A bounded prototype can target one provider/version on one Linux host: one writer, raw relay, resize forwarding, configurable detach, continuous bounded output draining and explicit exits. Label it experimental. Before expansion solve:

- Controlling terminal/session/signals, child reaping and master-FD lifetime.
- Detached-output backpressure, disk-full and slow clients.
- Terminal-state reconstruction, not merely last N bytes.
- Alternate screen, Unicode, paste, terminal queries and key decoding.
- Terminal restoration on client/UI crash.
- Writer leases, stale owners and observation without input duplication.
- Broker failure: losing the PTY owner may interrupt the agent; resume is a new execution.
- Private sockets/permissions, versioned bounded protocol.
- Approved installed libraries if a terminal-state implementation is needed.

Arbitrary ANSI-log replay may redraw incorrectly, repeat clipboard/control effects or mishandle terminal queries. Resize/redraw is not a universal restoration contract. A transcript tail is not native screen restoration.

Give a custom broker a separate estimate and go/no-go plan. Python pty does not justify “one day, all five CLIs, fully native.” A qualified replacement may take materially longer than the dashboard.

### 5.4 Survival contract

| Event | Required/expected behavior |
|---|---|
| Detach | Active work continues; no input replay |
| ctlctl exit | Backend/agents remain; authored/UI state persisted |
| Manager crash | Independent host continues; restore terminal and refresh evidence |
| SSH loss | Remote work continues if host policy permits; client becomes stale/disconnected |
| Reconnect | Inspect existing execution; no automatic duplicate resume |
| Native idle restart | Conversation may persist; display new execution/PID honestly |
| Backend crash | May interrupt; show unknown/interrupted, preserve history |
| Reboot | Processes end; authored/provider history survives; resume starts new execution |
| Logout kills all user processes | Report actual host constraint; use approved service arrangement, no policy bypass |
| Git sync to another host | Text transfers; live ownership does not |

Test active output, idle, waiting-user and approval separately. Verify in-flight tools/subagents and permissions, not only conversation ID.

## 6. Small service architecture and identities

Reuse working agentctl modules where justified:

~~~text
provider adapters ----\
internal cost adapter -- application/model services -- curses OR Textual
portable text store ---/             |
optional local index ---------------+-- SessionHost
                                       native / tmux / approved-other /
                                       experimental Python / direct
~~~

| Entity | Meaning |
|---|---|
| Context | User-named grouping across folders/repos/tasks/conversations |
| Task | Authored stable-ID todo with subtasks and zero/many conversations |
| Conversation | Durable native ID, namespaced by provider/account/host as needed |
| Execution | One process lifetime; PID alone insufficient |
| TerminalSession | Persistent backend terminal/worker association |
| Attachment | One client's current connection |
| Draft | Authored body, target, revision and delivery state |
| Observation | Value/source/confidence/time/freshness |

Preserve native IDs. Continue the actual native conversation through a locally supported mechanism; never simulate continuation by sending a giant prompt containing old transcript text. Use separate ctlctl IDs where useful; titles/cwd are not identity. Record actual cwd/worktree/host observations with provenance and remote/local mapping. Several conversations can share a worktree; contexts can span them.

Separate archive, execution, attachment, attention, task and delivery states. Attachment is not working; model completion is not task/PR completion.

Service concepts, not a new general protocol:

~~~text
Provider: probe; discover_saved(cursor); read_preview;
          native_resume_command; observe; supported archive/unarchive
SessionHost: probe; start; inspect/list; attach; detach; ownership
             explicit stop is a separate deliberate action
Cost: probe; read typed conversation/account observations
PortableStore: revisioned files for contexts/tasks/notes/drafts/annotations
~~~

A headless/ACP/app-server adapter may supply supported structured evidence, but must not replace normal native interaction or launch a duplicate execution to observe an existing one. Do not build a general MCP/ACP framework or distributed bus now.

## 7. Authoritative files and optional cache

Personal authored-data repo: **/d/d1/shared/yannir/yannir**. Inspect conventions before adding/renaming files. This path is a desired work-host data location, not an attachment to this handoff or evidence that it is accessible here. Choose the ctlctl source location after inspecting existing agentctl; do not add utility code to an unrelated product repository merely because it is the current directory.

Paths and filenames in the proposed layout below are outputs to create or map onto local conventions. References elsewhere to README, project instructions, help or tests mean the actual implementation's local files/tools, not missing companion documents from the originating conversation.

~~~text
personal-repo/ctlctl/
  config.json
  contexts/
  tasks/inbox.org
  notes/
  drafts/
  conversations/annotations/
  exports/                         # deliberate exports only

host-local untracked state/ctlctl/
  ui-state.json
  index.sqlite                     # optional, rebuildable, disposable
  provider-checkpoints/
  bounded-redacted-logs/

private runtime/ctlctl/
  sockets/
  locks/
  execution-identities/
~~~

Cache deletion must not lose authored notes/tasks/drafts or useful mappings/archive flags. Do not invent a legacy agentctl DB migration project: its contents are explicitly disposable. Provider/cost databases are not.

Keep secrets, sensitive full transcripts, sockets/PIDs/cache out of Git by default. Provider history remains provider-owned. Full transcript indexing/export is opt-in and host-local unless deliberately exported/redacted.

Use content revisions and targeted edits; preserve unrelated Org text/properties. Conflicts are visible, not silent overwrites. Prefer atomic replacement where filesystem semantics permit; assess network/shared mounts.

Org is preferred, supporting nested TODOs, checkboxes and stable IDs. Normalize into a small TaskView without forcing everyone to know Emacs or adopting a database-only vocabulary. Leave Markdown/Vim adapters possible.

~~~org
* TODO Build ctlctl personal slice
:PROPERTIES:
:ID: task-ctlctl-personal-slice
:CTL_CONTEXT: context-personal-tools
:END:
- [ ] Inspect agentctl and cost source at work
- [ ] Prove native attach/return and persistence
- [ ] Connect real cost, attention and durable drafts
~~~

Store zero/many task-conversation links in readable properties/sidecars. A task can have Claude review, Codex implementation and a separate exploration; a conversation may remain unassociated.

## 8. Attention-first UX, Emacs drafts and links

Illustrative layout only, not real status/cost:

~~~text
ctlctl | context: Pricing | host: work-linux | backend: optional tmux
search: _                          freshness / partial coverage visible

ATTENTION
a7 Codex   approval needed  2m   /repo/pricing [worktree: validation]
   ASKED: approve the proposed verification step?
   cost: source-reported estimate; provenance available
b2 Claude  unknown (stale) 12m   /repo/common
   note: check alternative before implementation

TASK: Update validation path
  conversations: a7 b2 c4       drafts: investigation, review-followup

[Enter] native CLI  [C-x a] label  [C-s] search  [C-x C-e] draft
[n] note [t] task/conversations [a] archive [u] cost [?] help
[q] exit manager, leave agents running
~~~

Emacs-first: C-n/C-p, incremental search, C-g abort; C-a/C-e, character/word movement, mark/copy/kill/yank in editing fields as terminal encoding permits. Distinguish navigation from minibuffer editing. Stable short labels must not reshuffle; support more than 26 conversations. Abstract keymaps for later Vim mode.

Native CLI keeps its own keys. Do not steal Ctrl-C or reinterpret prompts. Provider-native detach may differ from universal F12; show/test the actual return hint.

### Durable drafts and no duplicate sends

A draft is an authored file with stable ID, task/context/conversation target, revision and delivery record. It survives restart/reboot. **Save does not send.**

Use configured VISUAL/EDITOR or existing emacsclient with argument vectors. Inspect Emacs 30 help; ordinary waiting needs no invented --wait flag. Choose existing/GUI/-t terminal frame deliberately. Empty alternate-editor can start a daemon; avoid unnecessary global changes.

Before manager-mediated send show exact native target/body revision. Changing either invalidates review.

~~~text
draft -> saved -> reviewed-for-target -> explicit send attempt
  -> confirmed accepted/receipt: record request/receipt and sent revision
  -> definite pre-send failure: unsent
  -> uncertain timeout/interruption: delivery_unknown; inspect before retry
~~~

Use a stable request/idempotency key if supported and one active writer. A file saying sent is not acknowledgement. No auto retry after uncertain delivery, sending on save/attach, or one delivery via API plus another by terminal injection.

If safe programmatic delivery is unsupported, keep the draft and offer deliberate native/manual copy with honest manual/unknown delivery status.

### Hyperlinks and diffs

Preserve supported native file/image/URL flows during attachment. The manager offers deliberate safe HTTPS/file/editor-position/diff navigation. Imported hyperlinks/control sequences are untrusted; never execute link text as commands or automatically open every printed URL. Test actual OSC/clipboard/image features used by the user on each backend.

## 9. Provider compatibility and adoption

Create a small local manifest from installed help/source and harmless tests:

~~~text
provider/product/executable/version
saved discovery: supported/partial/unsupported/unknown
native resume: command specification and ID semantics
live attach: backend/native route and return/ownership
archive: native or local overlay
attention: source/confidence/freshness
cost: internal-source attribution
native features: keys, multiline, links, files/images, tools, approvals
~~~

| Provider | Starting lead | Needs work-host proof |
|---|---|---|
| Claude | Resume; current public native agents/background attach | Installed feature, return and tool survival; passive evidence/discovery |
| Codex | Resume/archive/unarchive; first-party structured interfaces | Exact flags; real live-process relationship; attach/background route |
| Copilot | Local history/native ID resume | Local interface/schema, passive state, archive semantics |
| Amp | Stable threads, list/search/archive | Installed continuation, local/remote execution, native attach/cost mapping |
| Grok Build | Native full-screen plus headless/ACP | Correct product, installed session/resume/hooks/usage |

A saved-history API is not live attach. A separate app-server/headless process is not automatically the existing native execution. Prove relationship or show unknown.

Adoption means discovery/mapping around outside-created saved conversations, with optional notes/context/task. It is not arbitrary PTY reparenting. Do not hijack unmanaged terminals or start duplicate executions; check existing ownership before resume.

Use pagination/incremental discovery. File identity/mtime/size are checkpoints, not live states. Unknown schemas degrade coverage visibly. No provider DB writes or auth extraction.

## 10. Attention, ASKED, age and completion

Observation = value, source, confidence, observed time, host/version where relevant, expiry/staleness. Unknown differs from zero/idle/unsupported.

Prefer structured provider state/passive hooks, then verified execution/backend facts, explicit user annotations, visibly marked heuristics. PID proves only a process fact; mtime only file change; last assistant message only text.

Attention: needs-user, needs-approval, tool/permission blocked, error/interrupted, review-ready. Prefer actionable waiting/approval, then errors, then unread completed turns, then working and idle; keep unknown/stale coverage visible rather than hiding it. Where completion evidence is available, completion-awaiting-acknowledgement differs from idle; an explicit view/acknowledgement can clear the unread flag without changing task or PR status. Acknowledgement must not mark task merged/DONE.

The user's existing .github/copilot-instructions.md asks agents to end each reply with an ASKED: message summarizing the request and the agent's response. That instruction is restated here so no copy of the instructions file is required. ctlctl may use a recent matching assistant message as its preview; other providers need not emit the marker to remain usable.

ASKED rules:

- Relevant recent assistant text, bounded display, source message identity.
- Preview only, never authorization/completion/live-state authority.
- Ignore quoted/tool/code/import-only markers; sanitize controls/malformed data.
- Missing marker is no preview, not error.
- No extra model call to summarize activity.

Label age precisely: last provider message/output/observation, not merely poll time. Age and evidence freshness may differ. Detached/unreachable/unknown are normal useful states.

## 11. Cost and quota in the initial slice

Find the internal cost project at work. Reuse supported read interfaces/proven attribution rather than a browser scraper or model self-report.

Inspect source/version, read API/CLI/export/service, record IDs, cumulative versus per-turn data, update cadence, namespaces and caching/model semantics. If SQLite is its supported read source, establish safe consistency and leave it untouched.

~~~text
kind: billed_cost | provider_estimate | local_price_estimate |
      credits_used | account_quota | context_usage | unknown
amount: decimal string or integer with scale
unit: USD / credits / requests / tokens / percent-with-denominator
scope: conversation / account / organization / model-context
provider + native conversation/account alias
source identity/version/record ID
as-of time/freshness; attribution quality
reset time/timezone when known
~~~

Use Decimal/integer money. Reconcile duplicates, late updates and cumulative totals before summing. Do not derive quota from cost, billed amounts from token estimates, or percentages without denominators/resets.

Cost failures leave stale/unknown, never silently zero. Refresh cheaply with bounded I/O according to source cadence, no billing model calls. Reconcile at least one real conversation before claiming integration complete.

While work-host discovery proceeds, implement the boundary and source-not-configured state; do not wait on this chat, and do not present fixture data as integration.

## 12. Archive, search and FX-Dev ownership

Archive is reversible organization, not delete/stop/forget. Use portable local overlay where native archive is unsupported and expose native/local divergence. Archived history/notes stay searchable and unarchive preserves identity. Search IDs/titles/paths/notes/tasks/drafts/permitted history without model calls.

**FX-Dev owns Jira/PR/merge transitions and approval gates.** ctlctl captures tasks/drafts/context, enters native conversations and shows links/progress/return notes; it must not build a second Jira/PR engine.

~~~text
idea -> authored task/subtasks -> optional existing FX-Dev/Jira entry
 -> clarification/research and required approval
 -> plan/implementation -> verify/adversarial review
 -> packaged human review -> required PR-creation approval
 -> FX-Dev PR/Jira/check/review/merge handling under its authority
 -> evidence-based authored completion -> archive
~~~

Inspect the actual local entry point/artifacts; do not invent commands or overwrite FX-Dev state. Agent text cannot mint human approval or prove merge. File approval records are audit data, not tamper-proof authority if agents can write the same files; rely on actual trusted workflow/tool boundaries.

Not every task needs Jira/worktrees/FX-Dev. Plain taskless conversations remain valid. Support quick task -> conversation A/B -> task navigation.

## 13. Security, ownership and failure behavior

- No auth/session-key/cookie extraction, broad bypass flags or changed approval policy.
- No unauthenticated TCP daemon. Prefer private same-user Unix sockets; validate ownership/peer identity where supported.
- Bound requests/output/indexing, validate paths, avoid traversal/symlink surprises, redact diagnostics and sensitive exports.
- Safe command specifications; shell and tmux parsers differ.
- Sanitize manager previews; native pass-through is a deliberate attachment boundary, not authority to replay imported escapes.
- One writer; reject conflicts rather than displacing clients or typing into another approval prompt.
- Verify PID/start/backend identity; reconcile disconnect before any launch/resume.
- No uncertain retry, hidden controller/model call or duplicate prompt.
- Manager exit, archive and notification acknowledgement never kill agents. Stop/kill is separate.
- Preserve authored/provider/cost data; DB disposability is narrowly agentctl's.
- Do not change SSH/logout policy, user lingering, global tmux config or security protections as convenience.

| Failure | Result |
|---|---|
| Provider probe fails | Other providers/dashboard usable; partial/unknown shown |
| Hook stale | Observation expires; no permanent working/waiting assertion |
| ID/ownership conflict | Refuse duplicate execution and reconcile |
| Cost down | Stale/unknown, not zero |
| Editor race | Revision conflict or safe targeted merge |
| Attach client crash | Restore terminal, keep backend, recheck identity |
| SSH loss | Stale attachment; inspect existing execution on reconnect |
| Backend crash | Interrupted/unknown, history preserved; no fake continuity |
| Send uncertain | Retain request ID, inspect, no retransmission |
| Cache/disk failure | Preserve authoritative text; report; rebuild only cache |

## 14. MVP steps and acceptance

Work in small reviewable changes. Use project checks and meaningful failure-boundary tests, not tests mirroring getters.

### A. Inspect and choose

Inspect agentctl/cost sources, Python/UI packaging, five CLI capabilities and hosts. Write a compact decision/support note. Select narrow curses or Textual route. Text authority starts now; no legacy DB migration project.

Exit: source/interface discovery result, reusable modules, backend options and cost attribution plan; no assumed shpool/zmx installation.

### B. Prove one real native round trip early

Use a safe temporary project and harmless interaction; don't disturb existing user work or spend substantial quota. Test native/existing host, then optional private tmux if needed.

Exit: real CLI -> ctlctl -> same advertised live execution; output continues detached; manager exit/restart and SSH reconnect; keys/links/approval behavior tested. Resume-as-new-execution is labeled correctly.

A custom Python host can be a separately bounded experiment if required, not a prerequisite for all other useful features or a five-provider reliability claim.

### C. Connect the useful personal loop

Real discovery, named contexts, attractive keyboard view, attention/provenance/ASKED, real internal cost, durable Emacs drafts, notes, task-to-many-conversation navigation, archive/search. Restore selection after editor/native excursions.

Exit: real task with two conversations, restart-safe draft, known attention or honest unknown, reconciled cost, reversible archive and actual links/native interaction.

### D. Expand adapters

Probe/implement Claude, Codex, Copilot, Amp, Grok incrementally, prioritizing actual use and working code. Native/tmux backends may coexist. All missing coverage explicit.

### E. Harden and package offline

Run checks below, fix failures, document exact commands/versions/profiles/limits. Pin approved Python dependencies, include schemas/fixtures/licenses through internal packaging. No public downloads required to understand/run the supported release.

| Check | Passing evidence |
|---|---|
| Multiple conversations | Two from one provider plus another, no identity collision |
| Five-provider honesty | All probed or explicitly unavailable, no fake full support |
| Contexts | Named context spans folders; actual cwd/worktree separate |
| Attach/native | Same verified live execution where advertised; native tool/slash/file/link flows |
| Return/keys | Shortcut and Emacs Ctrl/Meta input on Windows Terminal/ksh/SSH |
| Survival | Active work across detach, manager exit/crash and SSH loss; reboot distinction |
| Screen | Resize, combining/wide Unicode, multiline/paste and substantial output |
| Attention | Real waiting/approval/error, stale -> unknown, ASKED cannot approve |
| Draft | Save never sends; target/revision durable; uncertain send cannot duplicate |
| Cost | Real source reconciliation, typed units/estimates/quota/reset, failure semantics |
| Archive | Hide/search/unarchive without identity/notes loss or stopping process |
| Tasks | Task -> A/B -> task with selection intact |
| Cache | Rebuild cache without authored-state loss |
| Ownership | Second attach/send cannot steal writer or duplicate input |
| Security | Malicious title/escape/path/session ID cannot run commands/corrupt manager |
| FX-Dev | Correct local handoff/progress, no new workflow engine/bypass |
| Offline | Approved Python/dependencies documented; no online fetch required |

Provisional tuning targets: roughly 0.5 s to useful cached screen, roughly 50 ms ordinary navigation/filtering; backend/provider startup measured separately. Not researched guarantees. Begin with real personal load, broaden tests when warranted.

Do not call the whole scope complete if survival, real cost or a required installed provider remains unverified. Deliver useful behavior and precise remaining checks without waiting for routine milestone approval.

## 15. Explicit future roadmap

Controller conversations, inter-agent messaging/file spools, recurring monitoring/PR babysitting, richer direct chat/headless/ACP UI, Vim-native mode and company rollout are future.

Keep services separable, but no distributed bus, scheduler, MCP controller or multi-agent writing protocol now. Background sends/model calls/external effects must not arrive incidentally with dashboard features.

## 16. Embedded original agentctl context and superseded decisions

The earlier prompt was titled **“Build agentctl: Unified AI CLI Conversation Dashboard”**, from a conversation titled **“Coordinating Multiple AI CLIs”**, dated 2026-10-02. Its complete 29-section text was inspected when preparing this handoff. It is a strong candidate for the prompt the user says produced agentctl, not proof of the deployed work code's provenance or capabilities. The implementation-relevant content is incorporated below; the work agent does not need that prompt or conversation.

### Retained design intent

- **Primary success criterion:** leave several jobs running, inspect one terminal, immediately see which conversations require attention. A small dependable attention queue is more useful than a complicated framework.
- **Environment lead:** the prompt described RHEL9, four already installed coding CLIs and no Internet/extranet. Use installed binaries, help, shipped source/packages and harmless experiments; record differences from that historical description. The current target adds Grok as a fifth provider.
- **Scope:** multiple conversations per provider, useful recent activity, native followups/resume, acknowledgement and restart-safe metadata. A provider represents N conversations; a provider name, title or cwd must never stand in for native conversation identity.
- **Layering/lifetime:** keep provider adapters independent of curses and keep active workers independent of UI lifetime. A small local supervisor or per-session workers were candidate designs, not a mandate to build a new daemon. The SessionHost evaluation in section 5 now governs the actual native-terminal requirement.
- **Integration evidence:** prefer supported structured events/read interfaces for observation. Do not make ANSI screen scraping, expect/pexpect, terminal keystroke injection or another LLM the primary status integration. ACP, SDK, JSON and app-server modes are discovery leads, not installed-schema guarantees or proof of observing the same native process. Avoid implementing a general protocol framework.
- **Discovery tiers:** managed executions can have the best known ownership/evidence; explicitly registered saved conversations can retain native IDs; discovered external history may have only partial metadata. Preserve the distinction. Registering/adopting a conversation does not seize its live terminal.
- **State semantics:** working requires lifecycle evidence; needs-you includes permission/question/choice; completed-unread means a turn finished since acknowledgement; idle means no active turn or outstanding attention when evidence supports that; error warrants attention; unknown/offline expresses insufficient evidence. PID existence alone does not mean working, and unknown never silently becomes idle. Completed-unread may become idle after acknowledgement, while task completion remains separate.
- **Previews:** distinguish actual assistant text, tool/progress activity and locally synthesized status. Keep previews short and sanitized. Do not call a model just to populate, refresh or summarize the dashboard.
- **Native followups:** use the same native conversation/thread ID through a supported continuation mechanism. Do not reconstruct a conversation as a giant history prompt. Native slash commands, models, skills, approvals, diagnostics, links and interactive diff features remain available through the actual CLI.
- **One writer:** if a programmatic client owns a native conversation, simultaneous interactive writing may be unsafe. Detect the relationship and release/hand over through a supported mechanism or expose the restriction. Do not start another execution merely to obtain an observable status or automatically cancel active work to enable attachment.
- **Persistence/ownership:** provider histories stay provider-owned. ctlctl mainly needs identities, names, paths, user annotations, timestamps and bounded observations. The original DB recommendation is superseded below.
- **Failure isolation:** a provider exit, malformed event, timeout, incompatible version or failed resume must not crash the other providers or manager. Expose bounded diagnostics and partial support rather than flood output or invent events. Surface event gaps/disconnections as stale/unknown.
- **Diagnostics:** offer ctlctl doctor or an equivalent command for runtime/state paths, binary locations/versions, integration coverage, backend ownership and registered-conversation counts. Keep logs conservative and redact credentials; never dump the environment.
- **Meaningful tests:** use deterministic fixtures/fake events for state transitions, unread acknowledgement, sorting, persistence/reload, same-provider multiplicity, malformed data and failure isolation. Fixtures do not prove real integrations. Run minimal safe real-provider checks in a temporary harmless project with negligible quota; a prompt such as “Reply with exactly READY and do not modify any files” is sufficient for a basic smoke check, not a survival test.
- **Maintainability:** avoid a giant framework, full reimplementation of provider CLIs, unnecessary web services, Kubernetes/Docker, Redis/PostgreSQL or a general ACP/MCP framework. Use approved existing Python dependencies only where they materially help.
- **Autonomy/completion:** inspect, make the simplest robust reversible decision, document it and proceed without waiting at each milestone. Finish a useful honest subset if one provider is difficult. Completion requires running the UI and relevant tests, exact operating commands, a support matrix, candid limitations and a changed-file summary; a plan or fake dashboard is insufficient.

### Decisions that replace older recommendations

| Earlier design or research position | Current contract in this file |
|---|---|
| Rust/Ratatui recommendation | Python preferred, no Rust implementation/toolchain; inspect curses reuse versus installed Textual pragmatically |
| SQLite as primary persisted state | Portable authored text is authoritative; existing agentctl SQLite contents disposable; host-local rebuildable index optional; preserve provider/cost data |
| Four providers | Claude, Codex, Copilot, Amp and the verified installed Grok product |
| Managed/programmatic-first prompting | Native CLI interaction and qualified persistent attach/return first; structured observation only where it really applies |
| Fake dashboard before real terminal proof | Prove a real native round trip and survival early; fixtures still support deterministic tests |
| shpool/zmx as prototype candidates | Both unavailable internally; use neither as a prerequisite nor assume installation |
| Earlier absolute rejection of tmux | Preference for an alternative remains; evaluate optional invisible/private tmux alongside approved/native alternatives, never make it mandatory |
| Generic later editor/cost/task enhancements | Real cost integration, attention/ASKED, durable Emacs drafts, native links, archive and task-to-many-conversation navigation are initial scope |
| A new Jira/PR orchestration engine | FX-Dev owns actual workflow transitions and approval authority; ctlctl captures/navigates and hands off |
| Controller/MCP, messages, recurring monitoring or rich direct UI now | Explicit future roadmap after the useful personal dashboard is exercised |

The earlier design discussions and research are represented by the retained intent, dated public findings and resolved decisions in this file. No historical report, chat URL, writing-block identifier or separately saved requirements document is an implementation dependency.

## 17. Start here — implementation-agent instruction

Implement the user's own Python-first ctlctl using this file as the current contract. Inspect agentctl/internal cost code at work; locate their paths through local discovery and continue independent work while investigating. Authored text is authoritative; legacy agentctl SQLite disposable, cache optional. Preserve provider/cost data.

Choose the smallest reliable curses/Textual route. Prove native attach/return and ongoing-work survival early. shpool/zmx are unavailable. Evaluate approved existing/provider-native hosts and optional private tmux without making tmux mandatory or requiring tabs/mux navigation. If they cannot meet requirements, report exact limits and scope Python hosting realistically; a prototype is not a qualified universal service.

Deliver attention/ASKED, real cost, durable Emacs drafts, contexts with actual cwd/worktree, notes, archive/search and task-to-many-conversation navigation. Unknowns stay visible. Save/attach never sends; uncertain delivery never silently retries. FX-Dev owns Jira/PR/merge transitions/approvals. Coordinator/messages/monitoring/richer UI come later.

Make routine reversible choices autonomously, test actual failure boundaries and report exact run commands, versions, backend coverage and limitations. A plan/mock screen/unverified parity claim is not demonstrated behavior.


For the implemented slice, supply concise local run/install commands, doctor/diagnostic commands, native attach/return and deliberate stop instructions, test commands/results, exact provider/backend versions, support/limitations matrix, architecture decisions and changed-file/Git diff summary. Keep the operating instructions with the actual implementation; these are future outputs, not prerequisite documents to obtain. Demonstrate at least two conversations from one provider plus another provider, a real attention transition and acknowledgement, manager restart, native continuation, drafts/cost/task/archive behavior and the qualified survival boundary. Mark any unmet check explicitly and continue the useful independent scope.


