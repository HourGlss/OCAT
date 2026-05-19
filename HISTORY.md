# OCAT History

This is a sanitized history of the OCAT lab build. It omits private hostnames,
IP addresses, usernames, passwords, token names, key paths, VM IDs, and local
filesystem details.

## Starting Point

The project began as a local virtualization lab intended to test software
repositories in a repeatable, isolated environment. The original target was a
graph-driven workflow that could accept a repository, create lab infrastructure,
run security tests, and write a final report.

Early planning separated the system into a control VM, a disposable target VM,
a persistent security tooling VM, a wiki or knowledge store, and an evidence
workspace. The initial Mermaid diagram described the intended orchestration, but
the first implementation was only a readiness and preflight graph.

## Infrastructure Built

The control VM was prepared with the services needed to run an autonomous
assessment graph:

- SSH and guest-agent support for remote management.
- Docker and Compose for local services.
- A LangGraph development service.
- A local wiki service for narrative notes and run documentation.
- A headless reverse-engineering service exposed only on loopback.
- Client configuration for the security tooling VM.
- Health checks and installation reports.

The target VM template was prepared as a disposable Linux host for container and
host-boundary testing. It included a container runtime, monitoring hooks, system
logging, and baseline hardening suitable for repeated clone-and-test cycles.

The tooling VM was prepared as a persistent security tool host. It exposed a
local health endpoint through a tunnel from the control VM and provided standard
network and web reconnaissance tools for lab-only testing.

## Problems Fixed

Several failures were found and corrected during the build:

- The headless reverse-engineering container restarted continuously because it
  tried to bind to all interfaces without an auth token. The lab changed it to a
  loopback-only binding.
- The security tooling health checks originally did not prove that the remote
  tool server was reachable through the expected tunnel. Verification was
  expanded to check the tunnel and remote health endpoint.
- The initial setup docs assumed the remote tooling server and SSH trust were
  already configured. The process was updated to make those dependencies
  explicit.
- The first graph only verified readiness. It did not clone repositories, create
  targets, build workloads, run checks, or write reports. An execution node was
  added after the readiness phases.
- The target template did not behave exactly as its early notes claimed. The
  graph now discovers the usable target account at runtime and has a fallback
  login path for disposable clones.
- Remote Docker commands needed noninteractive privilege handling. The graph was
  updated to handle this during automated target builds.

## Graph Implementation

The graph now has two modes:

- Readiness mode verifies authorization, local services, tooling health,
  template visibility, storage visibility, and graph/catalog consistency.
- Execution mode runs only when explicitly requested. It clones a repository,
  creates a disposable target VM, waits for guest health, copies the repository
  to the target, attempts a container-first build, runs static and runtime
  checks, runs a tooling-VM network scan, and writes a single Markdown report.

The report includes:

- Repository URL and commit.
- Target VM metadata.
- Run steps and whether they passed.
- Findings with severity, evidence, and recommendations.
- Artifact paths for raw logs and runtime data.
- Coverage notes and limitations.

## Phase 6 Harnessing Added

The private graph was extended with a `harness_generate` execution node and a
`fuzzing` validator. The node creates bounded harness tasks for C/C++ sources
with `main` entrypoints and parser-like Python or Ruby files. The validator runs
those tasks on the disposable target, uses ASAN/UBSAN for native builds where
possible, stores compile/runtime logs, minimized crashing inputs, reproducer
commands, coverage metadata when present, copied target fuzz artifacts, and
Ghidra follow-up tasks for native crash sites.

## Phase 6A Ghidra Queue Added

The private graph now runs `ghidra_queue` after evidence classification. It
merges scoped checked-in binaries, target-built binary inventory, and native
fuzz crash follow-up tasks into `ghidra-tasks.json`, then writes
`ghidra-results.json` with service availability, import status, reviewed
functions or string/symbol hints, decompiler-snippet slots, and analyst-readable
conclusions. The node deliberately converts reverse-engineering context into
queued or rejected hypotheses, not confirmed findings.

A later phpBB regression exposed a defect where Phase 16 infrastructure RE
selected infrastructure binaries, but `ghidra_queue` ignored
`infrastructure-re-plan.json` and therefore processed zero infrastructure RE
tasks. The queue now consumes infrastructure RE tasks selected for Ghidra,
allows approved absolute infrastructure paths such as `/usr/bin`, `/usr/sbin`,
`/lib`, `/lib/modules`, and `/opt`, records remote-only items as pending live
copy, and rejects unrelated absolute paths with explicit scope evidence.

## Phase 7 Stateful Web Validation Added

The private graph now runs `stateful_web_plan` before hypothesis generation and
adds a `stateful_web` validator to the bounded validator loop. The validator
performs session-preserving HTTP crawling with browser-adapter detection,
records form and CSRF inventories, compares unauthenticated and configured
test-account role access, writes upload and authorization artifacts, and keeps
state-changing submissions behind the explicit `allow_stateful_web_writes`
policy.

## Phase 12 Application Exercise Planning Added

The private graph now runs `application_exercise_plan` after stateful web
planning and before Kali tool planning. It writes `application-use-plan.json`
with generic user journeys for web, API, CLI, protocol, queue, file,
plugin/extension, and desktop/TUI-style surfaces. Each journey records required
roles, prerequisite setup, benign baseline actions, malicious input classes,
state-changing risk, rollback guidance, and expected evidence artifacts.

The planner separates setup-admin actions from attacker reachability and marks
state-changing or admin setup journeys as blocked when the run policy does not
authorize them. Runtime-only evidence such as HAR-like traces and screenshots is
left to the Phase 13 application-use validator, and should be captured only for
exploit proof, state mutation proof, or important blockers.

## Phase 13 Application Use Runtime Added

The private graph now includes an `application_use` validator in the bounded
validator loop. It consumes `application-use-plan.json`, executes planned web or
API journeys through Playwright probes or HTTP form submission, records missing
credentials and missing non-web adapters as concrete blockers, and writes
`application-use-map.json`, `application-use-rollback.json`, and private
transcripts under `artifacts/application-use/`.

The runtime keeps evidence focused: transcript lines are retained only for
state mutation proof or important blockers, public reports summarize workflow
counts and blockers, and a reachable stateful application with no completed
journey is treated as an application-use coverage failure.

Application-use runtime now distinguishes transport completion from semantic
success. Workflow records include `semantic_status`, `semantic_success`, and
`semantic_evidence`, and a returned request, command, UI action, or harness
call does not count as completed unless a target-appropriate semantic outcome is
observed. The current runtime records statuses such as `surface_reachable`,
`state_changed`, `file_submission_accepted`, `auth_not_established`,
`submitted_no_semantic_success`, `command_completed`, and
`command_marker_not_observed`.

Application-use runtime now also preserves redacted replay templates for
proof-bearing supported interactions. HTTP/API form submissions and configured
command adapters write `application-use-replay-templates.json`, link replay
template IDs from completed workflows, redact credential-like fields and
arguments, and keep safety metadata with each template. Input-validation
workflow-abuse checks recognize those template IDs and defer replay execution
when the replay adapter is pending, instead of reporting missing captured
request bodies.

Input-validation replay execution has since expanded for reconstructable HTTP
templates. When state-changing replay is authorized, workflow replay,
duplicate-submit, and multi-template step-reordering checks can execute through
the session-preserving HTTP client. Token-reuse stays deferred when token
material was redacted, and cross-user tampering remains gated until
role-isolated replay support exists.

Native adapter support now covers reconstructable protocol, UI, file-import,
harness, and kernel/module templates through configured `local_process` or
`target_command` drivers. Application-use records and input-validation replay
records use the same adapter-neutral action evidence as HTTP workflows instead
of collapsing native usage into a generic command result.

Application-use workflow records now also include `action_evidence` using the
`ocat.action_evidence.v1` schema. The record keeps adapter, input surface, role
or caller context, baseline action, attempted action, semantic outcome, state
delta, replay availability, evidence path, and rollback status in a common
shape across web, Playwright, configured command, and blocked non-web journeys.

## Phase 14 Input Validation Matrix Added

The private graph now includes an `input_validation` validator in the bounded
validator loop. It consumes `application-use-map.json`, `web-forms.json`,
`web-crawl.json`, `entrypoint-map.json`, and JSON OpenAPI or Swagger specs,
then writes `input-validation-plan.json` and `input-validation-map.json`.

The validator submits bounded lab-safe invalid values to executable HTTP forms
when run policy allows state-changing writes. Higher-risk command,
deserialization, and server-execution classes are gated unless
`allow_destructive=true`; SSRF checks require a lab-owned callback endpoint.
Every check now ends as `tested`, `blocked`, `deferred`, `gated`, or
`not_applicable`, which lets reports distinguish exercised input coverage from
policy blockers, budget deferral, safety gates, or irrelevant surfaces. A
regression found during phpBB review showed that raw plan-order execution spent
the budget on low-value search parameters; the runtime now prioritizes
application-use, state-changing, upload, hidden-field, stored-rendering, and
modeled sink-driven checks before lower-value GET/search inputs.

Input-validation check records now use the same `ocat.action_evidence.v1`
schema as application-use workflows. Tested, blocked, deferred, gated, and
not-applicable checks retain normalized action evidence so supported and future
protocol, CLI, UI, file, harness, tracing, or kernel/module adapters can
satisfy the same proof contract.

Workflow-abuse planning now includes bounded concurrency, lock/order inversion,
authorization-boundary, and rollback-failure candidates. The runtime executes
only the safe reconstructable cases and records the rest as gated or deferred
with the missing authorization, replay evidence, role isolation, or oracle
called out explicitly.

## Phase 15 Infrastructure Component Mapping Added

The private graph now runs `infrastructure_map` after target reachability and
before validator selection. It writes `infrastructure-component-map.json` from
target-access capabilities, Kali service evidence, source manifests, existing
container inspect data, and a bounded SSH/sudo remote fingerprint when target
SSH is configured.

The component map records operating system, kernel, web server, language
runtime, app framework, database or client libraries, reverse proxy, container
runtime or image, exposed admin tools, network services, config metadata, and
kernel module or driver evidence when available. Config handling is
metadata-only by default, package/source/config provenance is preferred before
live binary copying, and missing live access is recorded as a blocker instead
of hidden coverage loss.

## Phase 16 Infrastructure RE Triage Added

The private graph now runs `infrastructure_re_plan` after infrastructure
component mapping and before validator selection. It writes
`infrastructure-re-plan.json`, `binary-re-artifact-map.json`, and scoped
`binary-re/<task>.json` artifacts.

The triage selects only reachable infrastructure binaries, modules, native
parser packages, kernel or driver artifacts, and checked-in binary/blob
candidates. Configs, frameworks, generic packages, and unrelated components are
recorded as rejected decisions with reasons. Local metadata extraction is
limited to repository or artifact-scoped files and records hash, type,
architecture, loader, linked libraries, hardening, symbols, strings of
interest, package/version context, and follow-up questions. `ldd`, GDB, and
live target copies remain behind explicit safety and relevance rules, and
reverse-engineering output is treated as hypothesis context rather than exploit
proof.

Phase 16 now also records an `adapter_execution` ledger for each selected RE
task. The ledger maps selected adapters to local results, package/source
provenance, Ghidra queue handoff, reserved debugger use, pending live-copy
needs, or scoped rejection. Kernel modules can select package/source,
`modinfo`, `readelf`, and string analysis without assuming a web stack, and
checked-in desktop/native package artifacts such as AppImage-style bundles are
treated as binary candidates that drive local adapter records.

Phase 16 provenance now keeps source-package pointers, vendor identity, and
bounded local changelog lines from RPM or dpkg targets when available. The
binary RE metadata marks security/backport changelog signals as context for
version-only CVE research, not as exploit proof.

The same provenance path now preserves build-flag records when RPM, dpkg, or
source/package metadata exposes them. Artifacts that cannot collect build flags
still carry an explicit `not_collected` status so copied binaries,
package-managed binaries, language runtimes, and kernel/module tasks share one
metadata shape.

Parser/native-boundary metadata now covers protocol message parsers,
desktop/file importers, codec/archive handlers, generated native code, runtime
extensions, and driver or kernel boundaries. Selected RE tasks also carry
policy-aware debugger/tracer adapter records, including GDB, strace, and
ltrace, so authorized target-debug access becomes a pending reproducible
follow-up and missing authorization remains a visible policy gate.

## Phase 16A AI Vulnerability Research Loop Added

The private graph now runs `ai_vr_loop` after infrastructure RE triage and
before validator selection. It writes `vr_loop_plan.json` and
`vr_loop_results.json`.

The planner selects high-value candidates from ranked hypotheses,
input-validation evidence, infrastructure RE tasks, fuzz/crash artifacts, and
Ghidra context. Each loop records a concrete vulnerability theory, target
component and provenance, reachable journey or protocol path, setup state,
exact verifier condition, debugger/harness/tool requirements, sample budget,
stop condition, three independent trajectories, variant-analysis sources, and
available observability. Results keep failed trajectory summaries concise and
preserve raw artifacts only for promising failures, crashes, exploit proofs, or
blockers. The proof gate refuses exploit confirmation unless the run has a
human-readable reproduction artifact plus exact verifier evidence.

## Shared Candidate Priority Added

BUG-002 exposed the broader failure mode behind budget truncation: separate
stages ranked candidates with local rules or raw artifact order. OCAT now has a
shared target-neutral priority model for validation, fuzzing, tracing,
infrastructure RE, hypothesis ranking, and VR loop selection. The model scores
parser boundaries, privilege transitions, state mutation, crashability,
source-to-sink traces, attacker or caller control, reachable impact, and exact
verifier availability, while preserving lower-signal metadata as context.

The affected artifacts now carry `priority_score` and `priority_factors` where
the stage emits selected work. Trace hypotheses, harness tasks, input
validation checks, infrastructure RE tasks, and VR loop candidates are ranked
before their respective caps are applied, so high-value work is deferred only
after stronger candidates have actually been selected.

## Evidence Strength Ranking Added

BUG-005 exposed a second ranking problem: weak static matches and version-only
leads could still compete with target-specific evidence after shared candidate
priority was applied. Hypotheses and VR-loop candidates now carry
`evidence_strength` metadata and score adjustments.

Weak leads remain visible for analyst review, but active research slots prefer
concrete source-to-sink traces, semantic action success, crash or sanitizer
signals, exact verifier availability, confirmed blocked behavior, and
quality-gate follow-up work. This keeps generic lead collection separate from
proof-oriented vulnerability research.

## Phase 17 Graph Integration And Evidence Gates Added

The private graph now enforces final evidence coverage through
`coverage_gates.py`. Final report and execution-outcome generation downgrade a
reachable run to `partial/failing` when required application-use,
input-validation, infrastructure-map, infrastructure-RE, binary-RE, or
vulnerability-research-loop evidence is missing.

Coverage gates now score evidence quality as well as artifact presence.
Application-use coverage fails when semantic failures are recorded or no
semantic success exists. Input-validation coverage fails when checks exist but
none were executed. Infrastructure RE can report `metadata_only` as a weaker
quality state so metadata triage is not confused with copied/local binary
analysis.

Coverage scoring now also checks infrastructure RE execution depth and VR loop
proof shape. Metadata-only or pending RE no longer clears full coverage unless
package/source provenance, local analysis, or adapter results support it. VR
loop coverage requires exact verifier fields, independent trajectories, result
records, and either a reproducer/confirmed verifier result or confirmed blocked
behavior. Shallow VR results now report statuses such as
`weak_verifier_shape`, `no_results`, and `no_reproduction_artifact`.

Coverage gaps also feed evidence-derived hypotheses. Application-use and
input-validation gaps can enter the validator loop, while infrastructure-map,
infrastructure-RE, and VR-loop entries stay visible as graph-node evidence
states instead of being misrouted through generic runtime validators.
Quality-failing artifacts now create targeted follow-up hypotheses, so weak RE
or VR coverage gets routed back to the appropriate graph capability instead of
competing as a generic weak lead.

Coverage gates now also enforce adapter-neutral action evidence. A
semantic-success application-use workflow or tested input-validation check no
longer clears coverage unless the proof-bearing record includes
`ocat.action_evidence.v1` fields for adapter, surface, caller context, baseline
action, attempted or invalid action, semantic outcome, state delta, replay
availability, evidence path, and cleanup status.
Operational safety now records explicit risk classes for application state
changes, admin setup, bounded or high-risk input validation, metadata RE, live
binary copy, root collection, debugger-backed RE, and packet capture.

## Phase 7A Kali Tool Planner Added

The private graph now runs `kali_tool_plan` before hypothesis generation. It
builds a Kali tool inventory from the planner catalog and provided availability
signals, normalizes target services into `kali-service-map.json`, records
selected commands in `kali-tool-plan.json`, writes rejected or deferred
candidates to `kali-rejected-tools.jsonl`, and stores safe Metasploit search or
check candidates in `metasploit-candidates.json`. The `kali` validator consumes
that plan and writes structured `kali-run-results.jsonl` lines instead of
running a single hardcoded nmap command.

## Phase 8 Patch Revalidation Added

The private graph now turns confirmed findings into minimal patch candidates
when an automated source replacement is available. `patch_generate` writes
`patch-plan.json`, `patch-diffs.json`, and private diff files under
`patches/`; `patch_revalidate` applies candidates in isolated copied worktrees,
runs the original proof before and after patching, writes
`patch-revalidation.json`, and marks a finding `patched` only when the original
proof fails after the fix.

## Phase 9 Wiki Attack Memory Added

The private graph now loads prior LeafWiki application and technology notes
before generating hypotheses. It writes `wiki-memory.json`, extracts reusable
lessons and `hypothesis-key:` entries, links hypotheses to the relevant wiki
page, records prior lessons in the report and run page, and creates a generated
per-application `attack-notebook` page. Failed probes now link back to
technology pages so firewall, redirect, installer false-positive, and similar
lessons carry into later runs without overwriting manual notes.

## Phase 10 Evaluation Suite Added

The private graph repository now includes `langgraph_app/benchmarks/corpus.json`
with eight benchmark target contracts and expected outcomes. The evaluator
scores supplied run records into `evaluation-results.json` and
`evaluation-summary.json`, tracking true positives, false positives, false
negatives, blockers, missing targets, and average time-to-proof. Template
promotion checks now require a passing evaluation summary when
`template_promotion=true`.

## Phase 18 Evaluation Targets Added

The benchmark corpus now uses `ocat.evaluation_corpus.v2` with sixteen target
contracts. Eight new targets focus on coverage quality: clean forum/CMS
application use, vulnerable CRUD stored-content and IDOR flows, upload-heavy
safe validation, reverse-proxy plus backend infrastructure mapping, native
image-processing through uploads, clean Apache/PHP infrastructure RE,
AI VR independent trajectories, and target-access root/QGA live evidence.

The evaluator now scores `coverage_requirements` in addition to confirmed
finding IDs. Template promotion fails when the summary is stale, lacks Phase 18
coverage metrics, has coverage failures, or includes public report text that
leaks configured private markers such as cookies, paths, VM metadata, payloads,
or copied config snippets.

Evaluation now also tracks representative target-family coverage. The corpus
declares native/kernel-module, CLI/protocol, desktop/UI or file-import,
PHP/runtime-backed, and Python/runtime-backed families; targets carry family
tags; and summaries report covered families plus any family gaps. Template
promotion fails when representative family gaps remain, preventing one target
family from standing in for the full process-capability rerun set.

Evaluation artifact generation now also writes
`representative-rerun-comparison.json`. The artifact groups benchmark results
by required representative family and records passing, failing, blocked, and
missing targets plus gap reasons so PVE reruns can be compared directly against
the process backlog.

## Phase 11 Operational Safety Added

The private graph now records authorization metadata and operational safety
policy before repository cloning. Execution requires an authorization ID,
authorized operator, and authorization scope, blocks protected or out-of-range
VMIDs, and applies explicit safeguards for destructive, credentialed,
state-changing, fuzzing, and admin workflows. Report generation now writes both
the internal evidence report and a sanitized `public-report.md` that redacts
private paths, IP addresses, lab VM metadata, secret-like values, and payload or
command lines by default.

Existing-target reruns now support attaching to an already-running disposable
Fedora VM with `reuse_existing_target=true`, preserving the deployed app while
continuing through the validator loop. Kali tools can also run through the
Proxmox guest agent when SSH key transport is not configured.

PVE credential discovery now includes the repository-root `.env` file in
addition to explicit state, process environment, `langgraph_app/.env`, and
`/etc/tac-langgraph/*.env`. This restores local PVE access for workspace-root
checkouts without exposing token values in reports.

## Phase 11A Target Access Enablement Added

The private graph now plans and verifies target access capabilities before
claiming deeper runtime or infrastructure coverage. It writes
`target-access-capabilities.json` with root, QGA, SSH, sudo, package,
container-runtime, debugger, ptrace, packet-capture, binary-copy, and
config-metadata capability status.

For disposable lab targets, the verifier can preserve existing SSH access,
authorize the configured lab key through QGA, or enable temporary password SSH
through QGA when needed. It records package and binary-copy access from the live
target and treats missing required root or binary-copy access as a coverage
blocker instead of silently degrading the assessment.

## Process-Capability Backlog Captured

The TODO backlog was rewritten around target-neutral process failures instead
of phpBB-specific symptoms. The backlog now requires OCAT to ingest source,
runtime, interaction, authority, observation, and research evidence for web
apps, native services, kernels/modules, CLIs, protocol daemons, desktop apps,
package stacks, and mixed infrastructure.

BUG-001 fixed selected work that did not reach execution. Selected
infrastructure RE work now feeds Ghidra when appropriate or records an
`adapter_execution` ledger with local adapter results, package/source
provenance, pending live-copy needs, target-access blockers, or scoped
rejection. Kernel/module candidates can drive package/source, `modinfo`,
`readelf`, and string-analysis paths after authorized copy; checked-in desktop
and native package artifacts such as AppImage-style bundles, distro packages,
snaps, Python native extensions, shared libraries, and protocol daemon binaries
can also drive RE adapter records.

BUG-002 fixed execution budgets that previously ran artifact-order checks
before high-value checks. Input validation, fuzzing, tracing, infrastructure
RE, generated hypotheses, and VR-loop candidates now use shared
`candidate_priority` scoring before caps are applied. The priority factors are
target-neutral: reachability, attacker or caller control, privilege boundary,
parser/native boundary, state mutation, crashability, source-to-sink
confidence, and exact-verifier availability. Budget skips are recorded as
`deferred`, not target blockers.

BUG-003 fixed transport completion masquerading as semantic success.
Application-use records now carry `semantic_status`, `semantic_success`, and
`semantic_evidence`; successful HTTP requests, commands, UI actions, or
harness calls do not count as completed unless OCAT observes target-specific
proof such as authentication, state change, accepted file submission, command
marker output, protocol transition, parser reachability, or harness sink
reachability. Missing proof remains visible through statuses such as
`submitted_no_semantic_success`, `auth_not_established`, and
`command_marker_not_observed`.

BUG-004 fixed planned abuse paths that lacked replayable evidence. OCAT now
retains redacted replay templates for supported HTTP/API form submissions,
configured command adapters, and configured protocol/UI/file/harness/kernel
adapter specs. Input validation consumes those templates for workflow-abuse
checks, executes bounded HTTP replay, duplicate-submit, and step-reordering
when authorized, and can execute reconstructable native replay through
`local_process` or `target_command` drivers. Token reuse, cross-user replay,
privilege transitions, destructive actions, kernel-instability cases, and
persistent target changes remain gated or deferred when the evidence or policy
is not strong enough.

BUG-005 fixed weak leads competing with evidence-backed research. Hypotheses
and VR-loop candidates now carry `evidence_strength`; static matches,
framework scaffolding, generic package facts, and version-only CVE hints remain
reviewable context but are penalized behind concrete source-to-sink traces,
semantic action success, fuzz or sanitizer signals, exact verifiers, confirmed
blocked behavior, and quality-gate follow-up work.

BUG-006 fixed coverage gates that trusted artifact presence too much.
Application-use coverage can fail for no semantic success, input validation can
fail for no tested checks, infrastructure RE can fail for metadata-only
coverage without provenance or adapter depth, and VR-loop coverage requires an
exact verifier shape plus reproducer or confirmed-blocked result quality.
Weak coverage now creates targeted follow-up hypotheses instead of letting the
final report imply completed validation.

BUG-007 and IMP-002 standardized adapter-neutral action evidence. The
`ocat.action_evidence.v1` schema now records adapter, input surface, role or
caller context, baseline action, attempted or invalid action, semantic outcome,
state delta, replay-template availability, evidence path, blockers, cleanup,
and rollback status for application-use workflows and input-validation checks.
Coverage gates reject proof-bearing application-use and tested
input-validation records that lack this evidence.

IMP-003 added package/source provenance and backport awareness. Infrastructure
RE metadata preserves exact binary identity, hashes, symbols, strings, linked
libraries, hardening context, source-package pointers, vendor identity,
bounded changelog/backport evidence, build-flag records, and selected adapter
context. Version-only CVE matching remains a weak lead until reachability and
provenance support it.

IMP-004 expanded parser and native boundary handling. OCAT now detects
parser/native-boundary signals for source files, upload/file surfaces,
infrastructure components, checked-in binaries, native extensions, packages,
shared libraries, kernel/module candidates, protocol message parsers, desktop
file importers, codec or archive handlers, generated native code, drivers, and
runtime extension paths. Selected parser/native tasks can route into RE,
fuzzing, Ghidra, or adapter-execution queues. Debugger/tracer records for GDB,
strace, and ltrace are policy-aware: with target debug access they become
pending reproducible follow-up, otherwise they remain explicit policy gates.

IMP-005 added state-machine and race-oriented planning. Workflow-abuse
planning now includes executable replay, step reordering, duplicate submit,
token reuse, bounded concurrency, lock/order inversion, race probes,
authorization-boundary replay, and rollback-failure candidates. OCAT executes
only the bounded reconstructable cases and records missing role isolation,
unsafe privilege transitions, missing concurrent oracles, redacted token
material, or destructive risk as gates or deferrals.

IMP-006 added proof-oriented evidence retention. Application-use transcripts
and replay templates are retained only for proof-bearing actions, state
mutation proof, important blockers, or promising failures. VR-loop raw
artifacts are retained only for promising failures, crashes, exploit proof, or
blockers. Routine negative attempts are summarized as structured records. The
same retention model is now declared for future packet captures,
debugger-session logs, protocol-client traces, UI-driver traces, harness
artifacts, and kernel/module artifacts.

The remaining TODO work is representative rerun coverage. PVE credentialed
access has been restored through repo-root `.env` discovery without publishing
secret values, but native/kernel-module, CLI/protocol, desktop/UI or
file-import, PHP/runtime-backed, and Python/runtime-backed targets still need
to be rerun and compared through `representative-rerun-comparison.json`.

## Configured Non-Web Adapter Proof Added

Application-use runtime now accepts `application_use_adapters` keyed by journey
ID or mode. These specs let protocol, CLI, file-import, desktop/UI, harness,
queue, plugin, and kernel/module journeys retain mode-specific semantic
evidence and redacted replay templates while using the authorized target-command
transport or a local-process lab driver. Legacy `application_use_commands`
continue to work as generic command-backed drivers. Replay summaries now also
publish retention policy for future packet-capture, debugger-session,
protocol-client, UI-driver, harness, and kernel/module artifacts.

## phpBB Regression Rerun Completed

The updated graph was redeployed to the Ubuntu control VM and run against the
existing Fedora phpBB lab target without redeploying the app. Old phpBB run
directories and reports were removed first. Disposable normal and admin phpBB
accounts were provisioned for setup and application-use coverage.

The run `phpbb-vm1102-regression-20260517-160100` completed with no run
blockers. It produced application-use, input-validation, infrastructure-map,
infrastructure-RE, binary-RE, AI VR loop, Kali, and final report artifacts. The
application-use runtime completed all planned generic workflows, including
content creation/edit/delete, upload, profile/settings, admin setup, search,
login, and CLI flow.

No phpBB data-manipulation exploit, user-level RCE, root RCE, or host escape
was confirmed. The rerun did expose two workflow improvements that were fixed:
credentialed password forms now submit supplied role credentials instead of
marker values, and form-control fields such as hidden tokens, checkboxes, and
submit values are preserved. The workflow also records that semantic success
checks for authenticated sessions and created objects need to become stronger
than response-hash state-change checks alone.

## Fedora phpBB Exploit-Hunt Cycles

Four follow-up exploit-hunt cycles were run from the Ubuntu control VM against
the existing Fedora phpBB target on VM1102. None confirmed phpBB data
manipulation, user-level RCE, root RCE, or host escape.

Run 1 stopped too early because application-use semantic failures were treated
as validator-routing blockers. That bug prevented input validation from
running. The graph was changed so validator-quality failures remain final
coverage blockers without stopping later validators.

Run 2 verified that routing fix: input validation ran and run blockers were
empty. The run still showed shallow application-use coverage, metadata-only
infrastructure RE, mostly skipped Kali tool actions, and VR loops without
runnable reproducers.

Run 3 added role-specific sessions, credentialed pre-login, and nearby
link-based form discovery. It improved mechanics but exposed a proof-quality
bug: create/edit/delete/upload workflows completed by submitting search forms
and treating response-hash changes as state changes.

Run 4 deployed a stricter form-intent oracle. It removed the false search-form
replay templates and turned create/edit/upload into blockers instead of false
proof. The next app-use gap is object-type-aware intent matching and generic
prerequisite setup: the graph can reach candidate routes such as
`posting.php?mode=post&f=...`, but it does not yet prove the role/session and
surrounding object state needed to expose the intended forms.

## TODO Bug-Fix Pass

The unchecked TODO bug backlog was converted into local fixes across the graph.
Application-use now records explicit `action_intent_proven` workflow fields,
rejects unrelated delete-cookie/session/account/cache/profile forms for content
delete journeys, records auth-session verification evidence after password
submissions, classifies connection-refused and timeout failures as network
blockers, and preserves prerequisite-discovery evidence when candidate routes
do not expose the intended form.

Input validation now imports replay-derived workflow surfaces only when their
source application-use workflow completed with `semantic_success=true`; action
workflows also require `action_intent_proven=true`. This prevents stale replay
templates from unrelated forms from consuming validation budget.

VR loops now write executable shell reproducer templates under
`artifacts/vr-reproducers/` and link them from `vr_loop_results.json` as
pending exact-verifier artifacts. Infrastructure RE can live-copy scoped remote
binaries through configured SSH when binary-copy policy and SSH material are
available, then feed the copied artifact into local binary metadata analysis.
Kali planning now has bounded auto-runnable commands for more safe HTTP checks,
safe Metasploit auxiliary search, and opt-in single-account Hydra probes using
environment placeholders for credentials.

Validation for this pass ran full local unit discovery with 135 passing tests,
the Radon quality unittest, and `radon cc langgraph_app\tac_security_graph -s -n B`
with no B-or-worse cyclomatic-complexity output.

## TODO Process-Improvement Pass

The remaining TODO improvements were converted into target-agnostic graph
capability, except for the operational rerun item that still requires two more
Fedora/phpBB cycles or an earlier confirmed exploit.

Application-use planning now records prerequisite and oracle contracts for web
journeys: required setup state, prerequisite journeys, target action
candidates, and semantic oracle expectations. The Phase 13 runtime consumes
those candidate routes during bounded form discovery, which gives the graph a
generic way to move from "reachable surface" to "actual user or caller action"
without hard-coding a specific application.

Action-specific semantic oracles now guard state-changing web workflows.
Create, edit, delete, upload, settings, admin, comment, and reply workflows no
longer complete from response hash churn alone. They require action-specific
status, success marker, redirect, accepted file input, or stronger state
evidence; otherwise the workflow records `action_oracle_not_satisfied` and
does not feed replay templates into input validation.

Hypothesis generation now emits `chain_oriented_variant` hypotheses when a
controlled ingress can plausibly cross storage/config, parser/loader, and
runtime-effect stages. VR loops now seed each independent trajectory with a
prior-bug mechanic, record the runner artifact path, and name the verification
artifacts needed for exact proof.

The wiki attack notebook now carries generated `Graph Weaknesses` and
`Research Seeds` sections. Coverage blockers, failed validator steps, VR loop
theories, and chain-stage hypotheses are preserved in reusable notebook memory
instead of living only on a single run page.

Validation for this pass ran full local unit discovery with 138 passing tests,
the Radon quality unittest, and `radon cc langgraph_app\tac_security_graph -s -n B`
with no B-or-worse cyclomatic-complexity output.

## Fedora phpBB Cycle 5

The process-improvement graph was deployed to Ubuntu VM1101 and verified in the
VM with 138 passing unit tests plus Radon A-only complexity. The graph was then
run against the existing Fedora VM1102 phpBB service without redeployment.
Fresh disposable low-privilege and setup-admin phpBB users were seeded before
the run.

Run `phpbb-fedora-cycle5-20260518-0005` did not confirm phpBB data
manipulation, user-level RCE, root RCE, or host escape. It did confirm a graph
bug: phpBB login forms include duplicate hidden field names, and OCAT collapsed
those fields into a dict before POSTing. The resulting request invalidated
phpBB's form-token flow, which kept authenticated create/upload/edit/delete
workflows blocked.

The duplicate-field bug was fixed locally. URL-encoded form submissions now
preserve duplicate field order, credential filling updates matching username
and password fields without collapsing hidden duplicates, and password-form
semantics can accept an authenticated post-action page even when the POST
redirect itself hits noisy lab transport failure.

## Fedora phpBB Cycle 6

The duplicate-field credential fix was deployed to Ubuntu VM1101 and verified
inside the LangGraph virtualenv with focused application-use tests, Radon
quality, and an A-only cyclomatic-complexity check. Run
`phpbb-fedora-cycle6-20260518-0006` then reused the same Fedora VM1102 phpBB
service and fresh disposable phpBB user/admin accounts.

Run 6 again produced no confirmed exploit. Application-use attempted nine
workflows but only the non-authenticated reachable-surface path completed; the
credentialed login and profile/settings paths still failed with
`auth_not_established`, so authenticated create, edit, delete, upload, and
admin workflows stayed blocked.

Manual reproduction found the next graph bug. OCAT now preserved duplicate
hidden fields, but it still submitted unchecked checkbox controls as blank
fields. Browsers do not send unchecked checkbox or radio controls, so this was
not a faithful form submission. The parser and encoders now retain checked and
disabled state, omit disabled controls, and include checkbox or radio controls
only when checked. Tests cover duplicate hidden fields, omitted unchecked
controls, retained checked controls, and redacted credential replay templates.

## Fedora phpBB Cycle 7

The successful-control encoder fix was deployed to VM1101 and verified with
focused application-use tests plus Radon A-only complexity. Run
`phpbb-fedora-cycle7-20260518-0007` used fresh disposable phpBB accounts on the
same Fedora VM1102 target. A first launch as `xyf` produced a false target
access blocker because that user could not read the PVE token, so the run was
relaunched through VM1101's root/QGA channel.

The root-launched run restored target access evidence: SSH, sudo, QGA, and
binary-copy capability were available. It still found no confirmed exploit and
application-use remained blocked at login/profile coverage.

Target-side debugging found the next session-fidelity bug. OCAT used Python's
default user-agent for form discovery GETs and `OCAT-stateful-web/1.0` for form
submission POSTs. phpBB binds guest form tokens to the active anonymous
session, and the user-agent change caused phpBB to create a new session on
POST, invalidating the CSRF token. `StatefulWebClient` now applies a stable
default user-agent to every request, with tests asserting that credentialed GET
and POST requests use the same value.

## Fedora phpBB Cycle 8

The stable user-agent patch was deployed to VM1101 and verified with focused
application-use tests plus Radon A-only complexity. The temporary phpBB debug
endpoint used during Run 7 analysis was removed before execution. Run
`phpbb-fedora-cycle8-20260518-0008` used fresh disposable phpBB user/admin
accounts, and manual preflight verified that direct login established an
authenticated session.

Run 8 still found no confirmed exploit. It did show that the form-token and
credential bugs were fixed, but the explicit login workflow still failed its
own semantic proof. The login POST established session state while redirecting
through a refused lab-local target; the runtime then observed the form action
again instead of the application base page, so it missed the authenticated
root page that pre-login already uses.

Password-form workflows now verify the application base URL after submission.
A regression test covers a login POST that sets an auth cookie and then
redirects to a refused local target, while the post-action base page proves the
authenticated context.

## Fedora phpBB Cycle 9

The post-login base-page observation fix was deployed and verified on VM1101.
Run `phpbb-fedora-cycle9-20260518-0009` reused the Fedora VM1102 phpBB service
with fresh disposable credentials.

Run 9 did not confirm an exploit, but it removed the application-use coverage
blocker. The `login_logout` workflow completed with
`authenticated_context_established`, and the final run blocker list no longer
included application-use coverage. The remaining final blocker was the AI VR
loop coverage issue.

The next app-use bug was session bookkeeping. After explicit login succeeded,
the runtime did not mark the role session as authenticated for later workflows.
Create, edit, delete, upload, search, and profile/settings journeys reused the
same logged-in cookie jar but tried to perform pre-login again; because the app
was already logged in, the login page no longer exposed a password form and the
journeys blocked. Successful credential workflows now mark their role session
authenticated so later journeys proceed to their actual surfaces.

## Fedora phpBB Cycle 10 And Pause

The authenticated-session reuse fix was deployed and verified on VM1101. Run
`phpbb-fedora-cycle10-20260518-0010` reused the Fedora VM1102 phpBB service
with fresh disposable credentials.

Run 10 did not confirm an exploit. It did improve application-use execution:
three workflows completed, semantic failures dropped to zero, and the final run
blocker list no longer contained application-use coverage. The only final
coverage blocker was VR-loop proof execution.

The run also exposed the next false-positive boundary. `create_content`
completed by submitting `/search.php` with only `add_keywords`, so search
response churn was still able to masquerade as create proof. The local graph now
rejects search, keyword, query, filter, and sort forms for create workflows
unless stronger create controls such as subject, message, title, body, content,
compose, posting, or `mode=post` are present. Focused tests and Radon A-only
complexity passed for that local fix, but no new phpBB cycle was launched after
the operator paused the loop to pivot to a known-vulnerable target.

The run was closed cleanly: no phpBB runner remains active on VM1101, and the
temporary phpBB debug endpoint is absent from VM1102.

## Validation

Current private validation for the native replay and parser-boundary pass ran
the full unit discovery with 122 passing tests, the Radon quality unittest, a
`radon cc ... -n B` complexity check with no B-or-worse functions, and a
repo-root `.env` PVE `/version` credential sanity check without printing
secret values.

Validation included unit tests for the action catalog, graph smoke behavior, and
container-escape static scanning. A full smoke run against a small public
containerized repository completed end to end:

- Repository cloned.
- Disposable target created.
- Repository copied to the target.
- Docker image built and started.
- Runtime container inspection completed.
- Tooling-VM network scan completed.
- Markdown report written.

## Cleanup Decision

The implementation code, setup scripts, templates, credentials, and lab-specific
details are private. The public OCAT repository contains only sanitized Markdown
documents: scope, workflow, and history.

The working directory was cleaned so public documentation is centralized, while
the private implementation remains local and on the control VM.

## DVWA Known-Vulnerable Baseline

The assessment pivoted from phpBB to a known-vulnerable DVWA target without
using online exploit references for the first graph passes. Fedora VM1103 was
cloned from template VM9000 and Ubuntu control VM1104 was cloned from template
VM9001. DVWA was cloned from `https://github.com/digininja/DVWA`, started on
the Fedora target through Docker Compose on port 8080, initialized through
`setup.php`, and verified with the default lab login at low security. VM1104
received the current graph, passed the deployed regression/Radon checks, and
LeafWiki was verified unauthenticated with `authDisabled=true` and
`publicAccess=true`.

Run `dvwa-fedora-cycle1-20260518-0001` found no confirmed exploit because the
validator queue stopped after the no-op generic `application_probes` validator.
The run never reached stateful web, application-use, input-validation, runtime,
or Kali validation. This was fixed as a generalized queue-control bug: the
"no validation probes ran yet" outcome no longer terminates the loop while
validators remain.

Run `dvwa-fedora-cycle2-20260518-0002` exercised the full validator queue but
still found no confirmed exploit. It exposed several non-target-specific graph
bugs: generic PHP route planning was biased toward phpBB defaults, stateful role
login reused CSRF forms from a different crawler session, and runtime Docker
inspection parsed truncated SSH output as JSON.

The graph was updated so generic PHP route planning derives HTTP paths from
source files before profile defaults, stateful role login refetches the login
form in the same client session, Docker inspect output is copied as a full
target artifact, and target-access fact discovery falls back to SSH when QGA
tool discovery misses binaries visible to the normal target environment. Focused
tests and Radon A-only complexity passed locally and on VM1104.

Run `dvwa-fedora-cycle3-20260518-0003` improved coverage but still confirmed no
exploit. The graph planned 32 source-derived HTTP paths, stateful web crawled
62 pages and found 14 forms, runtime checks completed, and application-use
completed 7 of 12 workflows with 2 state-changing completions. The remaining
blocking gap is verifier execution: input validation planned 102 checks but
tested 0 because available surfaces were route-only or redacted replay
templates, and AI VR loop reproducers were emitted but not executed to exact
verifier evidence.

## Fresh DVWA Three-Run Regression

VMs 1100 through 1105 were removed from PVE. Fedora VM1100 was cloned from the
Fedora template and Ubuntu VM1101 was cloned from the Ubuntu control template.
DVWA was deployed from `https://github.com/digininja/DVWA` on Fedora VM1100,
bound to `0.0.0.0:8080`, initialized through the setup workflow, and set to low
security with the default lab account.

The current graph was deployed to Ubuntu VM1101, old control-host run/report
artifacts were cleared, LeafWiki and `langgraph-dev` were verified active, and
the missing `radon` template dependency was installed into the graph venv before
the assessment cycles.

Runs `dvwa-fresh-cycle1-20260519-0735`,
`dvwa-fresh-cycle2-20260519-0735`, and
`dvwa-fresh-cycle3-20260519-0735` all completed with no confirmed exploit.
Each run produced the same blocker signature: input-validation evidence had no
executed checks, and infrastructure RE evidence remained pending follow-up.
The repeated artifact pattern was converted into the current TODO repair list.

## Generic Workflow Repair Pass

The current TODO pass started removing target-family assumptions from the
front of the graph. OCAT now builds `target-behavior-model.json` before
validation and reconciles those observations into `operation-map.json`, so
documentation, package manifests, parser inputs, route-like manifests, binary
candidates, and package scripts become executable operation records before
entrypoint and surface planning consume them.

The application-use runtime also tightened the semantic-success boundary. HTTP
and Playwright browser probes now treat returned 4xx/5xx responses as
`http_error_status` semantic failures with failed action-evidence outcomes.
Network refusals remain explicit blockers because no application response was
available to interpret.

Input validation now records executable-input contracts before runtime. The
graph writes `input-contracts.json`, embeds the same contracts in the plan and
map, and gives each check a contract ID. Contracts cover form fields, uploads,
workflow replay, API/route surfaces, and operation-map entries with baseline
material, bounded mutation, adapter, oracle, cleanup strategy, executable
status, and exact blocker when a mode-specific executor is still pending.

Verifier seeds now promote into `exact-verifier-actions.json`. The ledger
records exact action contracts for source-to-sink, primitive, runtime,
infrastructure, crash, package, and parser leads, then refreshes after
validators to classify each action as `confirmed`, `rejected`, `blocked`, or
`gated` from executed adapter artifacts or precise blockers. Primitive-chain
proof and host-access resolution consume this ledger so high-impact leads no
longer remain only as gated report text.

Exact verifier actions now also produce `observability-plan.json`. The plan
chooses proof channels by expected effect rather than target family, recording
process-trace, filesystem-diff, browser/UI, debugger/sanitizer,
callback/packet, database-state, authorization-state, package-log, or
kernel/service evidence adapters with capability status and blockers.

Infrastructure mapping now enriches components with
`ocat.executable_provenance.v1`. Component records include confidence, source
artifact, deployed executable or module path when known, package/source
provenance, build flags, container/image context, required access, and the next
RE action. Infrastructure RE planning consumes that contract before falling
back to older path and package hints.

Evaluation now includes representative capability gates. The benchmark corpus
declares gates for web/API, CLI/native binary, desktop/file import,
parser/fuzzer, protocol service, container/infrastructure, and kernel/driver
effect classes. `capability-gate-results.json` records whether each gate has a
passing known-vulnerable target with declared vulnerability classes, terminal
class coverage, and at least one confirmed impact class.

Template readiness now records `template-dependency-contract.json`. The
contract reads Python dependencies from `pyproject.toml`, checks required
Radon/Python/SSH readiness, checks optional browser/debugger/tracer/fuzzer/
disassembler/protocol/compiler/container/MCP tooling, and emits blockers plus
install hints before validator execution.

## Proof-First Research Core

The workflow pivoted from broad phase expansion to a proof-producing research
core. New modules in `tac_security_graph` define a target contract, web session
setup, source/runtime theory ranking, verifier-backed web command attempts, and
result/report integration.

The graph route changed so `execute=true` runs now clone source, prepare or
attach the target, check reachability, and run `proof_research` before the
older threat-model, planner, scanner, infrastructure, and validation phases.
When proof is confirmed, the graph reports immediately. If proof is exhausted
or blocked, the older phases still run as support.

The first verifier adapter proves HTTP-accessible process-sink impact by
logging in with supplied credentials, applying target-contract cookies, ranking
reachable source-derived theories, submitting a bounded marker command, and
confirming only when the marker appears without raw payload reflection. This
prevents reflected input from becoming a false command-execution finding.

DVWA was used as the first no-public-recipe harness. The local graph run
`dvwa-proof-first-graph-2` against Fedora VM1100 at `192.168.0.97:8080`
completed with one confirmed command-execution finding in one attempt. The
report is at `\opt\tac-langgraph\runs\dvwa-proof-first-graph-2\report.md`, and
the proof artifact is
`\opt\tac-langgraph\runs\dvwa-proof-first-graph-2\artifacts\proofs\research-attempt-001.json`.

Coverage gates were adjusted so missing optional enrichment artifacts no longer
downgrade verifier-confirmed exploit reports to partial/failing. They still
apply to no-proof runs.

Regression coverage now includes a vulnerable web fixture, a reflected-payload
safe fixture, and report-from-proof semantics. The full local suite passed with
`197` tests, and Radon remained rank `A` for all graph modules.

## Non-Web Proof Adapter Pass

The proof-first core now supports a `cli` target family in addition to `web`.
`research_target.json` records `runtime.argv`, `runtime.command`, and
`runtime.working_directory` for local CLI, parser, harness, or executable
targets.

The new CLI verifier renders argv templates containing `{marker_file}` and
`{marker}`, executes them without shell expansion, verifies that the target
wrote the marker to the expected file, hashes the process and filesystem
evidence, and deletes the marker file before recording cleanup status. The web
verifier also records explicit `not_applicable` cleanup for response-only
marker proofs.

Regression coverage now includes a vulnerable CLI filesystem fixture and a
safe CLI fixture that writes non-marker content. The safe fixture remains
rejected and produces no finding. The full local suite passed with `199` tests,
and Radon remained rank `A` for all graph modules.
