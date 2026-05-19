# OCAT

OCAT is an orchestration pattern for running authorized security assessments
against software repositories in a disposable local lab.

The design assumes a control VM, a disposable Linux target VM, optional security
tooling VM, and a report/evidence workspace. A graph-based orchestrator verifies
the lab, clones the repository, builds or starts the target when possible, runs
container-first and application-oriented checks, and writes a reproducible
Markdown report.

This repository intentionally contains documentation only. The implementation,
credentials, private infrastructure details, run artifacts, and lab-specific
scripts are not public.

The private LangGraph implementation is quality-gated with Radon: every module
must retain A-ranked cyclomatic complexity and maintainability before the
control template is considered ready.

The current execution path is proof-first. After intake, the graph prepares or
attaches the disposable target, checks reachability, and runs `proof_research`
before the older planning and enrichment phases. `proof_research` writes a
target contract, an attempt ledger, result summary, and per-attempt proof
artifacts. Confirmed findings require verifier evidence; support phases such
as scanners, source inventory, infrastructure RE, Ghidra, and code intelligence
may propose or enrich theories but cannot substitute for proof.

The proof core currently supports web and CLI-style targets. Web targets use
credentialed HTTP sessions and response/body marker verification. CLI targets
use argv templates with `{marker_file}` and `{marker}` placeholders to prove
filesystem effects in a harness or target workspace, then record cleanup status
for the marker file.

The current private graph is decomposed into inspectable execution nodes:
intake, target access enablement, target build, reachability, proof research,
threat modeling, profile selection, entrypoint mapping, code intelligence,
Phase 6 harness generation, Phase 7 stateful web planning, Phase 7A Kali tool
planning, hypothesis generation/ranking, infrastructure component mapping,
infrastructure reverse-engineering triage, AI vulnerability research loop
planning, validator loop, evidence gate, Phase 8 patch revalidation, report,
and wiki sync. Each node writes a redacted JSON artifact under the run
workspace so a failed or partial run can be reviewed without reading one large
executor log.

The threat model is now a first-class run artifact. Each execution writes
`threat-model.json` with attacker roles, entrypoints, trust boundaries,
sensitive assets, privileged actions, sinks, assumptions, and validator
priorities. Operators can edit that model or provide an override before
validation; the effective model drives hypothesis ranking and appears in the
final report.

The hypothesis queue is also explicit. Runs write `hypotheses.jsonl`, apply a
skeptic pass that rejects missing source-to-sink paths and duplicate wiki-memory
work, then create validator plans with commands, requests, harnesses, or tests
before ranking the active queue.

The target profile layer now selects repository-specific profiles before the
validator loop. The private graph recognizes PHP/phpBB, Node, Python, Java,
C/C++, container escape, and CI/supply-chain profiles. Those profiles add
profile-specific priorities, hypotheses, and validation plans so phpBB, native
upload services, and containerized targets do not all receive the same generic
checklist.

The code-intelligence layer now writes explicit `entrypoints.json`,
`sinks.json`, and `source-to-sink-traces.json` artifacts. It records tree-sitter
availability, emits Semgrep/Psalm/CodeQL command plans for applicable profiles,
and treats pattern matches as leads until the lab captures validation evidence.
Trace-derived hypotheses are ranked with the shared candidate-priority model
before trace limits are applied.

Phase 6 harness generation is now part of the private execution graph. The
`harness_generate` node creates bounded fuzz tasks for harnessable C/C++ sources
and parser-like Python or Ruby files, and the `fuzzing` validator runs those
tasks on the disposable target with sanitizer settings where possible. Runs now
write `harness-plan.json`, `fuzz-harnesses.json`, `fuzz-run-results.json`,
`fuzz-coverage.json`, `fuzz-reproducers.json`, and `ghidra-tasks.json`; crashes
are confirmed only when a preserved input and reproducer artifact exist. Harness
tasks include priority metadata so parser boundaries, sanitizer-backed native
targets, and source-to-sink-linked harnesses survive task caps.

Phase 6A adds a scoped Ghidra queue after evidence classification. The
`ghidra_queue` node merges checked-in binary candidates, target-built binary
inventory, and native fuzz crash follow-up tasks, then writes
`ghidra-tasks.json` and `ghidra-results.json`. Ghidra conclusions become queued
or rejected `HYP-GHIDRA-*` analysis items; they never become confirmed findings
without separate runtime proof.

Phase 7 adds stateful web validation. The `stateful_web_plan` node writes
`stateful-web-plan.json`, and the `stateful_web` validator preserves cookies,
records form inventory and CSRF tokens, compares unauthenticated and configured
role access, stores upload and authorization probe artifacts, and gates
state-changing submissions behind `allow_stateful_web_writes=true`.

Phase 12 adds application exercise planning. The `application_exercise_plan`
node writes `application-use-plan.json` with role-aware user journeys,
prerequisite setup, benign baseline actions, malicious input classes, rollback
guidance, and expected evidence artifacts. It plans web, API, CLI, protocol,
queue, file, plugin, and desktop/TUI-style workflows from generic app signals so
future runs cannot skip the step of actually using the application.

Phase 13 adds application-use runtime validation. The `application_use`
validator executes `application-use-plan.json`, prefers Playwright for
non-mutating browser probes when available, uses HTTP form submission for
mutating web/API journeys, supports configured non-web adapter specs through an
authorized target-command driver or lab-side `local_process` driver, and writes
`application-use-map.json`, `application-use-rollback.json`, and private
state-mutation or blocker transcripts under `artifacts/application-use/`.
Runtime records distinguish transport completion from semantic success with
`semantic_status`, `semantic_success`, and `semantic_evidence` fields. Returned
HTTP/browser 4xx and 5xx responses are semantic failures, while network
transport failures remain blockers.
Proof-bearing HTTP/API form submissions, configured command adapters, and
configured CLI/protocol/file/UI/harness/kernel adapter specs now also write
redacted replay templates to `application-use-replay-templates.json` and link
template IDs from completed workflows.
Application-use workflows also carry `ocat.action_evidence.v1` records with the
adapter, input surface, role or caller context, baseline action, attempted
action, semantic outcome, state delta, replay availability, evidence path, and
rollback status.
Replay summaries also declare proof-retention modes for future packet capture,
debugger sessions, protocol clients, UI drivers, harnesses, and kernel/module
artifacts so exploit demonstrations are retained without flooding reports with
routine negatives.

Phase 14 adds input-validation matrix validation. The `input_validation`
validator consumes application-use, form, crawl, route, operation-map, and JSON
API-spec artifacts, writes `input-validation-plan.json`,
`input-contracts.json`, and `input-validation-map.json`, submits bounded
lab-safe invalid values where policy allows, prioritizes
state-changing, upload, workflow, exact-verifier, parser-boundary,
privilege-boundary, crashability, and modeled sink-driven checks before
low-value search or metadata-like inputs, and records each surface as tested,
blocked, deferred, gated, or not applicable.
Each selected input gets a contract with baseline material, one mutation,
adapter, oracle, cleanup strategy, executable status, and a blocker when the
baseline cannot yet be synthesized.
Workflow-abuse checks consume those replay-template links. Reconstructable HTTP
templates can now execute bounded replay, duplicate-submit, and multi-template
step-reordering checks when state-changing replay is authorized. Reconstructable
protocol/UI/file/harness/kernel templates can execute through configured
`local_process` or `target_command` replay drivers; token-reuse, cross-user,
lock/order, and rollback-failure candidates remain gated or deferred when their
evidence, authorization, or oracle is not strong enough.
Input-validation checks emit the same `ocat.action_evidence.v1` structure, so
HTTP forms, uploads, workflow replay, and future non-web adapters share one
proof-quality contract.

Exact verifier actions promote high-impact verifier seeds into terminal action
records. `exact-verifier-actions.json` records each source-to-sink, primitive,
runtime, infrastructure, crash, package, or parser lead with baseline material,
one bounded mutation, required authority, adapter, exact oracle, cleanup, and a
terminal result. The ledger is refreshed after validators and feeds
primitive-chain, host-access, report, and verifier-status evidence. Actions end
as `confirmed`, `rejected`, `blocked`, or `gated` from executed adapter
artifacts or precise blockers rather than report text.

Exact verifier planning also writes `observability-plan.json`. Each verifier
selects its proof channel from the expected effect: process traces for command
execution, filesystem diffs for file effects, browser/UI artifacts for rendered
effects, debugger or sanitizer artifacts for crashes, packet/callback evidence
for network effects, and audit/kernel/service state for privileged-boundary
claims.

Phase 15 adds infrastructure component mapping. The `infrastructure_map` node
runs after target reachability and before validator selection, merges service,
package, process, container, source-manifest, config-metadata, module, and
target-access evidence, and writes `infrastructure-component-map.json` with
component-to-attack-surface links and blockers.
Mapped components now carry `ocat.executable_provenance.v1` records with source
artifact, confidence, deployed executable or module path when known,
package/source provenance, build flags, container/image context, required
access, and the next RE action.

Phase 16 adds infrastructure reverse-engineering triage. The
`infrastructure_re_plan` node runs after component mapping and before validator
selection, writes `infrastructure-re-plan.json`,
`binary-re-artifact-map.json`, and per-task `binary-re/<task>.json` artifacts,
and records why infrastructure binaries, modules, parser-like native packages,
kernel/driver artifacts, or checked-in binary blobs were selected or rejected.
Local metadata adapters run only on repo/artifact-scoped files, while live
target binaries remain metadata-only until exact layout is justified. Each task
also records an `adapter_execution` ledger so selected non-Ghidra tools,
kernel/module metadata, package/source provenance, desktop/native package
artifacts, and pending live-copy needs are visible. Package/source provenance
now carries source-package, vendor, changelog, and distro-backport context so
version-only CVE hints stay weak until package lineage supports them. Build
flags are preserved when package/source provenance exposes them and otherwise
recorded as not collected under the same artifact schema. RE tasks are ranked
with the same shared candidate-priority factors before the component cap is
applied.
Parser/native-boundary metadata now covers protocol parsers, desktop/file
importers, codec/archive handlers, generated native code, runtime extensions,
and driver or kernel boundaries. Selected tasks also record policy-aware
debugger/tracer adapters such as GDB, strace, or ltrace as authorized pending
follow-up or explicit policy gates.

Phase 16A adds AI vulnerability research loop planning. The `ai_vr_loop` node
runs after infrastructure RE triage and before validator selection, writes
`vr_loop_plan.json` and `vr_loop_results.json`, and turns high-value evidence
into bounded research loops with concrete theories, exact verifier outcomes,
variant sources, independent trajectories, observability needs, and a proof
gate requiring a human-readable reproduction artifact before confirmation. Each
loop records the priority factors that caused the candidate to survive ranking.
Candidates also record evidence strength, so concrete traces, semantic success,
crashes, exact verifiers, confirmed blocked behavior, and quality follow-ups
outrank static or version-only weak leads.

Phase 17 adds final evidence coverage gates. `coverage_gates.py` downgrades
reachable runs to `partial/failing` when expected application-use,
input-validation, infrastructure-map, infrastructure-RE, binary-RE, or
vulnerability-research-loop evidence is missing or quality-failing. Infrastructure
RE must now show provenance confidence, local analysis, or adapter execution
depth; VR loops must show exact verifier shape plus reproducer or
confirmed-blocked result quality. The graph derives targeted follow-up
hypotheses from weak evidence without running graph-only infrastructure steps
through the generic validator loop, and operational safety records explicit
application-use and infrastructure-RE risk classes.
Proof-bearing application-use workflows and tested input-validation checks must
also include `ocat.action_evidence.v1` records before coverage is accepted.

Phase 7A replaces the nmap-only Kali path with a planner. The `kali_tool_plan`
node writes tool inventory, service-map, selected-tool, rejected-tool,
Metasploit candidate, and run-result artifacts. The Kali validator now consumes
that plan for bounded passive or light-active commands, while credentialed,
state-changing, destructive, unavailable, or out-of-scope tools are recorded as
rejected or deferred decisions.

Phase 8 closes the confirmed-finding loop with patch planning and proof
revalidation. The `patch_generate` node writes `patch-plan.json`,
`patch-diffs.json`, and private `patches/<finding-id>.diff` artifacts only for
confirmed findings. The `patch_revalidate` node applies candidates to isolated
copied worktrees, runs the original proof before and after the fix, writes
`patch-revalidation.json`, and marks a finding `patched` only when the proof
reproduces first and then fails after the patch.

Phase 9 turns LeafWiki into attack memory. Before `hypothesis_generate`, the
graph loads prior application and technology notes into `wiki-memory.json`,
extracts lessons and `hypothesis-key:` entries, links each hypothesis to a wiki
page, and carries prior lessons into validator planning. Wiki sync now also
writes a per-application `attack-notebook` page and links failed probes to the
technology page that explains the reusable lesson.

Phase 10 adds a benchmark evaluation suite. The local corpus in
`langgraph_app/benchmarks/corpus.json` defines vulnerable, patched, clean,
native, container, Ghidra-follow-up, and safe Metasploit-check targets with
expected outcomes. Evaluation runs write `evaluation-corpus.json`,
`evaluation-results.json`, and `evaluation-summary.json`; template promotion is
gated on a passing summary that tracks true positives, false positives, false
negatives, blockers, missing targets, and time-to-proof.
Evaluation also writes `capability-gate-results.json` for representative
known-vulnerable gates across web/API, CLI/native binary, desktop/file import,
parser/fuzzer, protocol service, container/infrastructure, and kernel/driver
effect classes.

Phase 18 expands the corpus to sixteen targets and scores coverage quality, not
just confirmed vulnerability IDs. New benchmark contracts require evidence of
real application use, CRUD/IDOR flows, upload validation, proxy/backend
infrastructure mapping, native upload RE queueing, clean Apache/PHP RE
decisions, independent AI VR trajectories, target root/QGA live evidence, and
public-report redaction. The corpus also declares representative target
families for native/kernel, CLI/protocol, desktop/UI or file-import,
PHP/runtime-backed, and Python/runtime-backed reruns. Evaluation summaries
report covered families and family gaps, and
`representative-rerun-comparison.json` lists the passing, failing, blocked, and
missing targets behind each family result. Template promotion now fails on
stale summaries, missing coverage metrics, coverage failures,
representative-family gaps, or public report leaks.

Phase 11 adds operational safety gates. Execution requires authorization
metadata, records `authorization-metadata.json` and `operational-safety.json`,
rejects protected or out-of-range VMIDs, and gates destructive, credentialed,
state-changing, fuzzing, and admin workflows behind explicit policy flags.
Internal reports remain evidence-rich; `public-report.md` is generated as a
sanitized disclosure view with private paths, IP addresses, secret-like values,
lab VM metadata, and payload commands redacted by default.

Template preflight now records `template-dependency-contract.json`. The
contract checks Python dependencies from `pyproject.toml`, Radon, browser,
debugger, tracer, fuzzer, disassembler, protocol, compiler, container, SSH, and
MCP readiness, with install hints for missing tools.

Phase 11A adds target access enablement. Runs now write
`target-access-capabilities.json` to record whether disposable targets expose
the root, QGA, SSH, sudo, package, debug, packet-capture, binary-copy, and
config-metadata channels needed for deeper attack and infrastructure analysis.
The graph can use controlled lab remediation to enable SSH through QGA, resolves
PVE credentials from state, environment, repo-root `.env`, app `.env`, or
`/etc/tac-langgraph/*.env`, and treats missing required root or binary-copy
access as a coverage blocker instead of hiding it behind weaker validation
output.

## Documents

- [Scope](SCOPE.md): what OCAT is intended to cover and what is out of scope.
- [Workflow](WORKFLOW.md): a vertical Mermaid chart of the assessment flow.
- [History](HISTORY.md): a sanitized build history of the lab and graph.
- [TODO](TODO.md): planned improvements toward a validation-first cyber
  reasoning workflow.

## Default Assessment Priority

1. Container escape and host-impact paths.
2. Application vulnerabilities reachable inside the disposable lab.
3. Obvious dependency, image, CI, and supply-chain findings when evidence is
   strong.

OCAT is not a universal exploitation engine. It is a structured harness for
safe, repeatable testing where the target can be built or run in a local virtual
environment.
