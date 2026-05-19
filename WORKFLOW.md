# OCAT Workflow

## Current Input And Output Contract

OCAT is organized around evidence contracts. Phase labels below are retained as
implementation history, but the workflow is judged by whether each stage
receives the required input artifact and emits the required terminal output
artifact.

Run inputs:

- Target scope, authorization, disposable-lab policy, and allowed credential or
  root/QGA context.
- Source, package, runtime, or binary material for the target under test.
- Optional harness and adapter specs for HTTP/API, CLI, desktop/UI, parser,
  protocol, kernel/module, infrastructure, fuzzing, debugger, and patch flows.
- Prior wiki lessons and benchmark/evaluation expectations.

Run outputs:

- Private executor artifacts with enough replay material to reproduce executed
  checks inside the lab.
- Public reports and wiki pages that summarize findings without leaking
  private credentials, VM metadata, paths, payload secrets, or executable
  replay material.
- Terminal verifier records using `confirmed`, `rejected`, `blocked`, `gated`,
  `deferred`, `not_reached`, or `not_applicable`.
- Coverage artifacts that explain every selected, skipped, blocked, or rejected
  surface, verifier, infrastructure task, reproducer, and patch attempt.

## Proof-First Execution Path

The active exploit path is now proof-first. Broad planners and enrichment
modules are support code, not prerequisites for the first exploit attempt.

Current execution order for `execute=true` runs:

- `intake` validates authorization, writes operational-safety metadata, and
  clones the target source.
- `target_access_enablement`, `target_build`, and `target_reachability` prepare
  or attach the disposable target and establish the runtime endpoint.
- `proof_research` writes `research-target.json`, creates
  `research-attempts.jsonl`, executes one ranked trajectory at a time, and
  stops on the first verifier-confirmed proof.
- If `proof_research` confirms impact, `report` runs immediately. Optional
  enrichment gaps do not downgrade a verifier-confirmed exploit report.
- If `proof_research` is exhausted or blocked, OCAT falls back to the older
  threat-model, planner, scanner, infrastructure, validation, and patch phases
  as support work.

The initial verifier adapter supports HTTP-accessible process-sink theories. It
logs in when credentials are supplied, applies target-contract cookies such as
lab security mode, ranks source-derived and runtime-discovered theories by
route reachability and form fit, submits a bounded marker command, and confirms
only when the response contains the marker without reflecting the raw payload.
The second verifier adapter supports local CLI/parser-style target contracts:
it renders a supplied argv template containing `{marker_file}` and `{marker}`,
runs it in the configured working directory, confirms only when the marker is
written to the expected file, and records marker-file cleanup.

Proof-first artifacts:

- `research-target.json`: target family, source path, runtime endpoint,
  credentials, cookies, authorized capabilities, reset command, proof directory,
  and attempt budget.
- `research-attempts.jsonl`: one terminal record per concrete theory with
  source files, controllable input, payload/action, transcript, verifier,
  terminal status, and next-step decision.
- `research-results.json`: run summary, authentication status, attempt ledger,
  attempts, and confirmed attempts.
- `proofs/research-attempt-NNN.json`: per-attempt verifier payload and response
  evidence metadata.

### Proof Artifact Schemas

`research-target.json` uses `ocat.research_target.v1`:

- `target_type`: currently `web`, `cli`, or `unknown`.
- `source_path`: checked-out source, package source, or harness source root.
- `runtime`: endpoint or command contract. Web targets use `base_url`. CLI
  targets use `argv`, `command`, and `working_directory`.
- `credentials` and `cookies`: optional session material supplied by the target
  contract.
- `authorized_capabilities`: destructive, credentialed, state-changing, admin,
  root/debug/binary-copy flags.
- `reset_command`, `proof_directory`, and `budget`.

`research-attempts.jsonl` uses `ocat.research_attempt.v1`, one record per
terminal theory:

- `theory`, `theory_key`, and `relevant_source_files`.
- `controllable_input`: URL/parameter, argv template, file path, identity pair,
  or equivalent input handle.
- `payload_action`: concrete request, argv, marker file, or verifier action.
- `execution_transcript`: status, hashes, marker observation, return code, and
  bounded excerpts where needed.
- `verifier`: exact verifier adapter name.
- `terminal_status`: only `confirmed`, `rejected`, `blocked`, or `exhausted`.
- `cleanup`: `deleted`, `not_present`, `not_applicable`, or a future reset
  status with details.
- `next_step_decision` and `artifact`.

Per-attempt proof artifacts store the concrete verifier input and observation
metadata needed to replay the attempt inside the disposable lab. Reports may
list a confirmed finding only when a confirmed attempt has a validation
artifact. Missing optional enrichment can affect coverage context, but it does
not override verifier-confirmed exploit evidence.

Core contract flow:

- After proof research is blocked or exhausted, `threat_model`,
  `profile_select`, `entrypoint_map`, and `code_intelligence` convert target
  material into `threat-model.effective.json`, `profile-selection.json`,
  `target-behavior-model.json`, `operation-map.json`, `entrypoint-map.json`,
  `surface-action-map.json`, source-to-sink traces, and executable verifier
  seeds.
- `application_exercise_plan` and `application_use` convert discovered surfaces,
  credentials, and adapter specs into semantic-use evidence,
  `application-use-map.json`, redacted replay templates, and private executable
  replay material.
- `input_validation`, `host_access`, and `primitive_chain` convert exercised
  surfaces and verifier seeds into executable input contracts, terminal class
  coverage, host-access decisions, and ordered primitive-chain evidence.
- `exact_verifier_actions` converts high-impact verifier seeds into terminal
  action records that are refreshed after validators and consumed by
  primitive-chain, host-access, reporting, and verifier-status gates.
- `observability-plan.json` selects proof channels from expected exploit
  effects, so each exact verifier names the evidence adapter and artifact
  needed to observe the claimed outcome.
- `infrastructure_map`, `infrastructure_re_plan`, `ghidra_queue`, and `fuzzing`
  convert runtime/source/package/binary context into component maps, selected or
  rejected reverse-engineering tasks, binary metadata, queue entries, crashes,
  coverage, and reproducer artifacts.
- Infrastructure component records carry executable provenance before RE
  triage, including deployed paths, package/source evidence, build flags,
  container context, required access, and the next adapter action.
- `ai_vr_loop` converts exact research leads and generated reproducers into
  terminal executed results rather than standalone speculation.
- `patch_generate`, `patch_revalidate`, `report`, `wiki_sync`, and evaluation
  consume confirmed proof and support artifacts to decide whether the run found
  an exploit, exhausted attempts, blocked on environment, or passed a
  representative regression target. Coverage gaps remain useful context, but
  they do not override verifier-confirmed exploit evidence.
- Template dependency preflight writes a dependency contract for Python
  packages, Radon, browser drivers, debuggers, tracers, fuzzers,
  disassemblers, protocol clients, compilers, container tooling, SSH/QGA, and
  MCP service readiness.

## LeafWiki Knowledge Base Contract

LeafWiki is part of the attack phase, not just a service check. The LangGraph
executor writes and updates:

- `OCAT` index pages for applications and technologies.
- One application page per assessed repository.
- One attack notebook page per assessed repository for reusable hypotheses,
  failed probes, and manual notes.
- One run page per execution with reverse-engineering notes, Kali actions,
  exploit attempts, confirmed/retired outcomes, artifact pointers, and run
  steps.
- Technology pages for recurring surfaces such as container escape triage,
  Docker runtime inspection, Kali nmap enumeration, native C/C++ code, CGI
  upload handling, stateful web validation, patch revalidation, and
  reverse-engineering triage.

Wiki pages use generated sections so manual notes can be kept outside the
automated block. The final Markdown report remains the disclosure artifact; the
wiki is the working memory that explains what was tried, what worked, what did
not work, and which technology lessons should carry into later assessments.

The private graph code is part of the template readiness contract. A Radon test
fails the build if any `tac_security_graph` module falls below A-ranked
complexity or maintainability.

## Implemented Phase 1 Graph Contract

The private execution path is now split into the following LangGraph nodes:
`intake`, `threat_model`, `profile_select`, `entrypoint_map`,
`target_behavior_model`, `code_intelligence`, `harness_generate`, `stateful_web_plan`,
`application_exercise_plan`, `kali_tool_plan`, `hypothesis_generate`,
`hypothesis_rank`, `target_access_enablement`, `target_build`,
`target_reachability`, `infrastructure_map`, `infrastructure_re_plan`,
`ai_vr_loop`, `validator_select`, `validator_run`, `evidence_gate`,
`ghidra_queue`, `patch_generate`, `patch_revalidate`, `report`, and
`wiki_sync`.

Each node writes an ordered JSON artifact in `artifacts/nodes/`. Those artifacts
record the node status, route decision, redacted execution context, recent
steps, and recent findings. The graph routes build failures and unreachable
targets directly to report blockers, sends confirmed findings through patch
planning, and sends rejected hypotheses back to the next bounded validator.

`target_behavior_model` runs before entrypoint mapping and writes
`target-behavior-model.json` plus `operation-map.json`. It models normal
operations from README/docs, examples, tests, fixtures, config, JSON route-like
manifests, package manifests, command examples, parser candidates, binary
candidates, source inventory, and initial configured runtime context. Each
operation records surface class, adapter, invocation, source reference,
controllable inputs, expected observable, setup needs, confidence, semantic
oracle, authority, reachability status, and coverage eligibility. The point is
to know how the target is normally used before validators mutate inputs or claim
coverage.

`entrypoint_map` must build the full candidate surface inventory before
applying caps. HTTP path selection is class-aware: high-value classes such as
command execution, file upload/write, include/load, query injection, rendering
injection, authorization, authentication/session, API, parser/import, root,
metadata, and generic routes are counted before selection. Caps reserve room by
class, prefer source-observed surfaces over profile defaults, and write
selected/rejected candidates plus per-class counts into `entrypoint-map.json`.
This prevents login/setup/helper paths or alphabetically early low-signal files
from crowding out exploit-relevant surfaces.

The same phase writes `surface-action-map.json`. This is the normalized
target-agnostic interaction contract used by later phases. Each surface records
its class, value, source artifact, caller role, setup requirements,
controllable inputs, expected state effects, executor adapter, and primitive
hint. Supported classes include HTTP/API routes, forms, upload/import surfaces,
CLI commands, protocol or RPC messages, file parsers, plugin/hooks, package or
script entrypoints, network services, driver entrypoints, and syscall/ioctl
boundaries. Web routes are only one input class; native binaries, Python APIs,
package scripts, file parsers, and kernel-style entrypoints must appear in the
same artifact when present.
Operation-map entries are also converted into surfaces so documented CLI
commands, package scripts, parser inputs, binary invocations, and manifest
routes are not lost when they do not match older source-inventory heuristics.

## Implemented Phase 2 Threat Model Contract

The `threat_model` node writes both `threat-model.generated.json` and editable
`threat-model.json`. The model captures attacker roles, exposed entrypoints,
trust boundaries, sensitive assets, privileged actions, file/network/database
sinks, build assumptions, deployment assumptions, and validator priorities.

Before validation, `profile_select` reloads the editable model and applies any
operator-supplied `threat_model_override` or `threat_model_path`. The resulting
`threat-model.effective.json` is the source of truth for profile selection,
hypothesis ranking, and validator order. The final report includes the model
assumptions and validation priorities so the run can explain why each validator
was attempted.

## Implemented Phase 3 Hypothesis Contract

The hypothesis queue is stored as `hypotheses.jsonl`. Every item has one schema:
`id`, `profile`, `entrypoint`, `attacker_control`, `sink`, `impact`,
`validation_plan`, `status`, `evidence`, and `rejection_reason`.

`hypothesis_generate` creates raw candidates from the effective threat model and
static leads. `hypothesis_skeptic` rejects hypotheses that lack a plausible
source-to-sink path or match prior `hypothesis-key:` wiki memory. `validator_plan`
adds concrete commands, requests, harnesses, or tests before `hypothesis_rank`
orders the active queue.

Hypothesis generation now also creates `chain_oriented_variant` hypotheses from
controlled ingress evidence. A chain hypothesis is not tied to web applications:
it can start from an upload, file import, protocol message, plugin package,
archive, image, parser, or comparable caller-controlled boundary. The artifact
records machine-readable `chain_stages` for ingress, storage/config,
parser/loader, and runtime effect. These hypotheses route to `ai_vr_loop` and
must end in an exact verifier such as crash, file write, state mutation,
privilege transition, or command execution before they can become findings.

## Implemented Phase 4 Target Profile Contract

`profile_select` now uses a target profile catalog instead of a single generic
checklist. The catalog recognizes `php_web_app`, `node_web_app`,
`python_web_app`, `java_web_app`, `c_cpp_native`, `container_escape`,
`ci_supply_chain`, and `generic_runtime`.

Profile selection writes the selected profile plus all candidates to
`profile-selection.json`. The effective threat model also records
profile-specific validation priorities. Hypothesis generation adds one
profile-shaped hypothesis per candidate, and `validator_plan` expands those
hypotheses into profile-specific commands, HTTP paths, and tests. The acceptance
case is explicit: phpBB enters `php_web_app`, while a C/C++ upload service with
container metadata enters both `c_cpp_native` and `container_escape`.

## Implemented Phase 5 Code Intelligence Contract

`code_intelligence` writes `entrypoints.json`, `sinks.json`,
`source-to-sink-traces.json`, `code-intelligence-tools.json`,
`tree-sitter-status.json`, and `code-intelligence.json`. It maps routes, CLIs,
CGI handlers, services, workflow triggers, request/CLI sources, and sensitive
sinks across supported languages.

The artifact records whether tree-sitter is available and falls back to a
regex-backed structural scan when grammars are not installed. Semgrep, Psalm,
and CodeQL integrations are represented as applicability and command plans; they
are marked `ready` only when the relevant binary exists in the control VM.
Candidate source-to-sink traces feed additional hypotheses, while raw pattern
matches remain leads and never become confirmed findings without lab evidence.
Trace hypotheses are ranked by the shared candidate-priority model before the
trace cap is applied, so parser boundaries, privilege transitions,
state-changing sinks, source-to-sink confidence, and exact-verifier potential
survive ahead of lower-signal traces regardless of artifact order.

`hypothesis_generate` also writes `verifier-seeds.json`. This artifact converts
source-to-sink, binary, crash, config, package, infrastructure, and runtime
leads into executable seed contracts. Every seed records the
route/function/entrypoint, input parameter or buffer, sink or primitive class,
required authority, payload class, exact oracle, cleanup strategy, executor
adapter, source artifact, and priority metadata. Seed-backed hypotheses carry
the full `verifier_seed` into `validator-plan.json`, so later validators can
mutate one bounded input and prove or reject the lead instead of rediscovering
it from report text. Runtime checks additionally emit
`runtime-verifier-seeds.json` beside `runtime-findings.json`.

`hypothesis_generate` also writes `exact-verifier-actions.json`. This artifact
promotes source-to-sink, primitive, package, runtime, infrastructure, crash,
and parser leads into exact verifier actions. Each action records the seed ID,
entrypoint, controllable input, primitive class, baseline material, one bounded
mutation, required authority, executor adapter, exact oracle, cleanup contract,
source artifacts, priority metadata, and terminal verifier result. The ledger
is refreshed after AI VR planning and after every validator run. It consumes
executed adapter artifacts from input validation, fuzzing, primitive-chain
execution, VR-loop results, runtime findings, and confirmed or rejected
findings. Each action ends as `confirmed`, `rejected`, `blocked`, or `gated`:
safe rejection from an executed adapter is `rejected`, crash or exact proof
evidence is `confirmed`, missing executable baseline material is `blocked`, and
high-risk or partially observed effects without exact proof remain `gated`.

Exact verifier planning also writes `observability-plan.json`. Observability is
selected from the expected effect, not from target family labels: command and
process effects use process-trace or target-command proof, file effects use
filesystem diffs, stored/client effects use browser DOM/console/screenshot
artifacts, memory/parser effects use debugger or sanitizer crash evidence,
network effects use callback logs or packet capture, privileged-boundary
effects use audit, kernel, service, or host-state evidence, and database or
authorization effects use state-diff proof. Each record names the adapter,
artifact path, required capability, capability status, blocker, and retention
policy before the report can claim the effect was observable.

`hypothesis_generate` also writes `primitive-chains.json`. This artifact joins
application-use journeys with verifier seeds to model ordered exploit paths
without binding the graph to web applications. Each chain records an ID, source
journey, verifier seed, pattern, ordered steps, expected intermediate artifact
locations, exact proof oracle, cleanup requirements, report-redaction policy,
and shared priority metadata. Ordered steps use the same contract for HTTP
routes, API calls, CLI commands, protocol messages, parser inputs, plugin or
package actions, and kernel/module adapters: ingress, intermediate artifact,
trigger or transform, and final proof oracle.

Primitive-chain hypotheses route to the `primitive_chain` validator. That
validator does not rediscover the target; it evaluates whether prior executor
artifacts prove each ordered step. `application-use-map.json` proves ingress,
`application-use-executable-replay.json` or another retained executor artifact
proves reproducible intermediate material, `input-validation-map.json` or
`fuzz-run-results.json` proves the trigger step, and a confirmed
`exact-verifier-actions.json` record or confirmed finding proves the final
oracle. Chain status is `confirmed`,
`executed_pending_exact_proof`, `not_reached`, or `planned`, with cleanup
marked `pending`, `not_reached`, or `not_required`. Public reports summarize
counts and artifact paths only; private replay material stays in private
executor artifacts.

`hypothesis_generate` also writes `host-access-paths.json`. This is the
escalation ledger for arbitrary file write/upload, command execution,
code-loading, deserialization, unsafe package-script, writable service-path,
and privileged runtime-boundary candidates. It consumes verifier seeds,
primitive chains, target-agnostic surface actions, infrastructure components,
and existing findings, then ranks them with the shared priority model using the
`host_access_path` factor ahead of lower-impact metadata. Each candidate
records source kind, source ID, path type, entrypoint, controlled input or
action, sink primitive, executor adapter, required authority, verifier
artifacts, priority metadata, and a verifier result.

Host-access hypotheses route to the `host_access` validator. The validator
does not count leads as success: every candidate is resolved to one of four
terminal states. `confirmed` requires a confirmed finding or a primitive chain
that reached its proof oracle, including proof from an exact verifier action.
`rejected` requires a matching verifier result or exact verifier action showing
safe rejection. `blocked` means the required setup, access, or
intermediate artifact was not produced. `gated` means the candidate has
supporting evidence or a selected high-risk class, but exact host-impact proof
still requires an explicit safety gate or stronger executor. Reports include a
Host Access Paths section with counts for those terminal states.

## Implemented Phase 6 Harness And Fuzzing Contract

`harness_generate` consumes the effective threat model, entrypoint map, and code
intelligence artifacts. It writes `harness-plan.json` and `fuzz-harnesses.json`
for harnessable C/C++ sources and parser-like Python or Ruby files. The
`fuzzing` validator runs bounded seed fuzzing on the disposable target, compiles
native harness targets with ASAN/UBSAN where possible, preserves target fuzzing
workspace artifacts, writes `fuzz-run-results.json`, `fuzz-coverage.json`,
`fuzz-reproducers.json`, and queues native crash follow-up in
`ghidra-tasks.json`.

Harness tasks carry shared `priority_score` and `priority_factors` metadata and
are ranked before the harness task cap is applied. The ranking favors
caller-controlled parser boundaries, native crashability, sanitizer-backed
verifiers, and source-to-sink trace links over incidental source order.

## Implemented Phase 6A Ghidra Queue Contract

`ghidra_queue` runs after each `evidence_gate`. It consumes code-intelligence
context, checked-in binary candidates, target-built binary inventory when
available, native fuzz/crash artifacts, and Phase 16 infrastructure RE tasks
from `infrastructure-re-plan.json` plus `binary-re-artifact-map.json`. It writes
merged `ghidra-tasks.json` and `ghidra-results.json`, imports only scoped
binary or firmware-like artifacts when a Ghidra service adapter is available,
and treats decompiler context as analysis evidence that can create queued or
rejected hypotheses but not confirmed findings.

Infrastructure RE tasks have their own scope rule. Repository paths still must
stay inside repo or artifact scope, but infrastructure binaries may reference
approved absolute target paths such as `/usr/bin`, `/usr/sbin`, `/lib`,
`/lib/modules`, or `/opt` when they came from the infrastructure RE plan. If an
infrastructure binary has not been copied locally yet, the Ghidra result remains
visible as `queued_pending_live_copy` with import status
`not_attempted_pending_live_copy`; it must not disappear from the queue. Unsafe
or unrelated target paths are recorded as rejected out of scope with a reason.

## Implemented Phase 7 Stateful Web Validation Contract

`stateful_web_plan` runs before `hypothesis_generate` and writes
`stateful-web-plan.json`. The `stateful_web` validator performs bounded
browser-aware crawling with HTTP fallback, preserves cookies, inventories forms
and CSRF tokens, compares unauthenticated and configured test-account roles,
and writes `web-crawl.json`, `web-forms.json`, `web-sessions.json`,
`web-csrf.json`, `web-role-matrix.json`, `web-form-submissions.json`,
`web-upload-validation.json`, `web-authz-validation.json`, and
`web-stateful-results.json`. State-changing form and upload probes run only
when `allow_stateful_web_writes=true`.

## Implemented Phase 12 Application Exercise Planning Contract

`application_exercise_plan` runs after stateful web planning and before Kali
tool planning. It writes `application-use-plan.json`, a generic plan for using
the application under test rather than merely scanning it. The node makes the
expected app usage explicit before hypotheses are generated and tools are
selected; the Phase 13 `application_use` validator consumes that plan during
the bounded validator loop.

The planner consumes the effective threat model, profile selection, entrypoint
map, code-intelligence traces, `surface-action-map.json`, and
`stateful-web-plan.json`. Surface-action entries are now the primary journey
source. They create surface-shaped journeys for HTTP/API routes, forms,
upload/import flows, CLI commands, protocol messages, file parsers, plugin or
package loaders, network services, syscall/ioctl boundaries, and driver
entrypoints. Legacy web intent journeys remain only when discovered paths
support that intent; create/edit/delete are no longer planned just because a
web target exists. Runtime-discovered buttons, sitemaps, and visible app text
are left for Phase 13 because they require browser or HTTP execution artifacts.

Each planned journey records:

- the user-facing workflow type, such as register, login, command input,
  SQL/query input, file import/export, upload/retrieve, config change, plugin
  load, package script, job submission, parser invocation, IPC/protocol
  message, ioctl/syscall, service restart, create/edit/delete when discovered,
  settings, password reset/change, or admin setup;
- the mode, such as web, API, CLI, protocol, queue, file, plugin, harness, or
  desktop;
- the surface and source that triggered the journey;
- preconditions and prerequisite setup, including generated low-privilege users,
  admin-only setup, surrounding content or project creation, upload enablement,
  token provisioning, file generation, or database seeding;
- required roles and the distinction between setup-admin reachability and
  attacker reachability;
- benign baseline actions, enumerated invalid-data classes, rollback guidance,
  state-changing risk class, and expected evidence artifacts.

Action planning is now target-informed without being target-specific. Web
journeys record `required_setup_state`, `prerequisite_journeys`,
`target_action_candidates`, and a `semantic_oracle` contract. Those fields tell
the runtime which role/session, parent object, feature flag, owned object,
setting snapshot, or setup-admin state must exist before an action can be
treated as exercised. They also carry observed or inferred candidate routes for
create, edit, delete, upload, comment, settings, password, and admin workflows
so Phase 13 can drive the application through actual action surfaces rather
than repeatedly probing the landing page.

Planning is policy-aware. If `allow_stateful_web_writes` is not set, the plan
still records discovered state-changing journeys, but marks them
`blocked_missing_authorization` when their adapter requires that authorization.
If `allow_admin_workflows` is not set, setup-admin, syscall/ioctl, and driver
boundary journeys are similarly blocked. Private screenshots and HAR-like
traces are not generated during Phase 12; the plan only states which evidence
Phase 13 should capture when it demonstrates exploitability, state mutation, or
an important blocker.

## Implemented Phase 13 Application Use Runtime Contract

The `application_use` validator executes `application-use-plan.json` after
hypothesis ranking selects the application-use hypothesis. It writes
`application-use-map.json`, `application-use-rollback.json`, and a private
`application-use/transcript.jsonl` file. The public map is also stored in graph
state as `application_use_map` so later report, wiki, and evidence-gate logic
can reason about actual application usage instead of planning intent alone.

Execution is deliberately generic. Web and API journeys start with the planned
surface URL. Non-mutating browser-capable journeys prefer a headless Playwright
page probe when the Playwright module is installed, and fall back to the
session-preserving HTTP client if browser execution is unavailable. Mutating web
and API journeys use the HTTP form path so OCAT can parse forms, submit benign
marker values or benign upload content, preserve cookies, and compare response
status and body hashes before and after submission. Password workflows require
disposable supplied credentials; without them the journey becomes a concrete
coverage blocker.

Transport success is not semantic success. Every executed journey now records
`semantic_status`, `semantic_success`, and `semantic_evidence` using a common
schema that can be shared by web, API, CLI, protocol, UI, file, plugin, queue,
harness, tracing, and kernel/module adapters. A request, command, UI event, or
harness call that returns successfully is not counted as `completed` unless the
runtime observes a target-appropriate semantic outcome such as reachable
surface proof, authenticated context, state change, accepted file submission,
configured success marker, or command completion. If the transport returns but
no semantic proof exists, the workflow status remains explicit, such as
`submitted_no_semantic_success`, `auth_not_established`, or
`command_marker_not_observed`. Browser and HTTP probes use the same negative
oracle for returned error statuses: HTTP 4xx/5xx responses are recorded as
`http_error_status` semantic failures with failed `ocat.action_evidence.v1`
outcomes, not as completed workflows. Network refusals and other transport
errors remain blockers because no application response was available to
interpret.

Credentialed forms are filled role-aware from `web_credentials` or
`web_role_credentials`. The runtime only replaces appropriate username/email and
password input types, preserving hidden fields, duplicate field names,
checked checkbox or radio values, and submit values so CSRF tokens and
application control fields remain valid. Form encoding follows browser
successful-control rules for the fields OCAT models: disabled controls are
omitted, file inputs are handled by multipart upload logic, and unchecked
checkbox or radio controls are not sent. Forms with phpBB-style
`creation_time` plus `form_token` fields receive a small configurable age delay
before submission because some applications reject tokens created in the same
second as the POST.

Credentialed workflows are active workflows, not reachability probes. A login
journey must submit the discovered password form when credentials are supplied.
For later authenticated journeys, the runtime keeps separate cookie jars for
unauthenticated, low-privilege, and setup-admin roles. When a state-changing
journey requires a role, OCAT performs bounded pre-login with that role before
searching for the workflow form. This prevents low-user and setup-admin
sessions from contaminating each other and prevents a protected create/upload
workflow from being misclassified as a successful unauthenticated page fetch.
When an explicit credential workflow establishes an authenticated context, that
role session is recorded as authenticated and later workflows with the same
session key skip redundant pre-login. This prevents a valid logged-in session
from being blocked just because the login page no longer exposes a password
form.
The HTTP client applies one stable default user-agent across discovery GETs,
submission POSTs, and post-action observations. Some applications bind CSRF
tokens or guest sessions to request fingerprints; changing the user-agent
between form discovery and submission is treated as a graph bug, not target
behavior.

Target form selection is also intent-aware. If the planned surface does not
contain a suitable form, the HTTP runtime follows a small bounded set of nearby
links whose URLs match generic workflow intent such as create, add, post, edit,
delete, upload, attach, settings, profile, or admin. The selected form must then
match action or field-name tokens for that workflow, and non-credentialed
workflows do not fall back to password forms. This keeps the behavior generic:
the graph uses observed links, roles, and form structure rather than
application-specific workflow code.

The runtime also consumes planned `target_action_candidates` before using
nearby links. This lets Phase 12 and prior artifacts hand Phase 13 concrete
routes that were seen in crawls, traces, sitemaps, command manifests, or
operator-provided plans. Candidate routes are still bounded and must expose a
form that satisfies the generic intent contract before they can create replay
templates or workflow success.

Create, delete, and upload matching now apply stricter object contracts. A
create-content journey will not select search, keyword, query, filter, or sort
forms unless stronger create controls such as subject, message, title, body,
content, compose, posting, or `mode=post` are present. A
`delete_own_content`-style journey will not select cookie, session, logout,
account, profile, avatar, cache, draft, or log deletion forms unless that object
class is explicitly part of the planned journey. Upload journeys require a file
input or upload/import-like action evidence. Selected forms carry
`intent_matched` and completed workflows carry `action_intent_proven`, giving
later validators a machine-checkable reason to trust or discard replay
templates.

Authenticated proof now records a separate `auth_session_verification` evidence
item. Password submissions can establish an authenticated context through
configured success markers, login-success language, or auth/session cookies
paired with disappearance of password prompts after login. If a login POST
sets or preserves enough session state for the post-action page to prove
authentication, OCAT can accept that proof even when the POST redirect itself
hits a noisy lab transport failure. Admin and other protected workflow failures
preserve network failure classes such as
`network_failure_connection_refused` or `network_failure_timeout`, so localhost
redirects, down admin consoles, and reauthentication preconditions become
actionable blockers instead of generic form failures.
For password-form workflows, the post-action observation page is the
application base URL rather than the form action. This mirrors pre-login
verification and avoids losing an established session when the login POST
redirects through a refused localhost or otherwise noisy intermediate target.

When a state-changing journey reaches candidate routes but cannot find a
suitable action form, OCAT records prerequisite-discovery evidence in the
blocked workflow. The evidence includes explored paths and generic candidate
preconditions such as parent object or container selection, feature enablement,
owned-object creation, upload setup, or admin-console reauthentication. This
does not count as workflow success; it preserves the next setup action needed
for the following run.

Run 3 showed the proof-quality boundary that drove the current oracle work. A response hash change is not
enough semantic proof for create, edit, delete, upload, settings, admin, or
comment workflows when the submitted form belongs to a different action class.
Those workflows require action-intent congruence before replay templates are
emitted and now use action-specific state oracles to separate created object
references, file/storage evidence, settings deltas, admin-console changes,
crash evidence, explicit safe rejection, and unrelated response churn.

That boundary is now enforced by action-specific semantic oracles. For
state-changing action workflows, response churn alone is no longer sufficient
proof. The completed workflow must show an action-specific status, configured
or observed success marker, redirect to a post-action surface, accepted file
input for upload, or stronger state evidence. If those proofs are absent, the
workflow records `action_oracle_not_satisfied` and remains a blocker or lead
instead of polluting input-validation replay templates.

Non-web journeys can be driven through configured adapter specs. A run can
provide `application_use_adapters` keyed by journey ID or mode with an adapter
name, target command, semantic success marker, timeout, and optional redacted
messages, UI actions, file inputs, harness inputs, kernel inputs, or
environment templates. This lets CLI, API-client, protocol-client, file-import,
queue, plugin, desktop/UI, harness, and kernel/module journeys keep
mode-specific proof while using either the authorized target-command transport
or a local-process driver for lab-side protocol clients, file importers,
harnesses, UI drivers, or kernel/module reproducers. Legacy
`application_use_commands` remain supported as generic command-backed drivers.
If no adapter is configured, OCAT records a blocker rather than
pretending that non-web application usage was attempted.

The runtime keeps raw traces narrow. `application-use/transcript.jsonl` contains
method, path, query-key names, status, final path, content type, response hash,
body length, timing, role, form ID, and form parameter names, and it is written
only for state mutation proof or important blockers. Normal negative coverage
is summarized in structured JSON instead of producing noisy browser artifacts.
Screenshots remain reserved for a future Playwright proof adapter.

`application-use-map.json` records attempted and semantically completed
workflows, blockers, semantic failures, created or edited object references
inferred from state-changing workflow IDs, leftover state, rollback status,
evidence paths, and a summary of completed, blocked, semantic-success,
semantic-failure, and state-changing journeys. A reachable target with an
enabled plan but no semantically successful journey now fails the
application-use validator, which makes "the target interface was touched but no
meaningful behavior was proven" a reportable coverage blocker.

Application-use planning also records `exercise_passes`. These are
caller-context views over `surface-action-map.json`: unauthenticated network or
browser caller, normal authenticated user, privileged application user,
local-process or harness caller, and root/system caller. Each pass records its
status, surface IDs, surface classes, executor adapters, and required setup.
Journeys are tagged with the pass IDs they exercise, and
`application-use-map.json` reports attempted and completed workflow counts per
pass. This keeps web, Python API, native, parser, package-script, driver, and
kernel-style targets on the same evidence contract.

Each workflow also emits `action_evidence` using the
`ocat.action_evidence.v1` schema. The record normalizes the adapter, input
surface, role or caller context, baseline action, mutated action, semantic
outcome, state delta, replay-template availability, evidence path, and
rollback status. Web, Playwright, configured command, configured protocol,
file, desktop/UI, harness, queue, plugin, kernel/module, and blocked non-web
journeys therefore produce the same proof fields even when their execution
mechanics differ.

Proof-bearing application-use actions now also produce redacted replay
templates. The runtime writes `application-use-replay-templates.json` for
supported HTTP/API form submissions, configured command adapters, and
configured non-web adapter specs. It links template IDs from each completed
workflow and records only redacted headers, field templates, file-input
descriptors, command argv templates, adapter input templates, hashes, roles,
driver metadata, and safety metadata. Secrets, CSRF/session-like values,
passwords, and command arguments or adapter input fields that look
credential-bearing are replaced with `<redacted>`.
The replay summary also publishes the proof-retention policy for future packet
capture, debugger-session, protocol-client, UI-driver, harness, and
kernel/module artifacts so later adapters retain exploit demonstrations without
storing routine negative noise.

The runtime also writes private executable replay material to
`application-use-executable-replay.json`. That artifact is not copied into
public reports. It keeps method/path, headers, body fields or raw body,
cookies, command arguments, adapter inputs, role context, and form-refresh
metadata so later proof-bearing validators can reproduce the action inside the
authorized lab. The redacted replay artifact remains the public index, while
the executable artifact is the private executor source of truth.

## Implemented Phase 14 Input Validation Matrix Contract

The `input_validation` validator turns observed application use and web crawl
artifacts into a terminal input-validation matrix. It consumes
`application-use-map.json`, `web-forms.json`, `web-crawl.json`,
`entrypoint-map.json`, `operation-map.json`, and JSON OpenAPI or Swagger specs
when present. It then writes `input-validation-plan.json`,
`input-contracts.json`, and `input-validation-map.json`, stores the plan and
map in graph state, links the validator into hypothesis ranking, and adds an
`Input Validation Matrix` report and wiki section.

The plan is surface-oriented. Each form parameter, file field, completed
application workflow, API parameter, operation-map entry, and modeled route
becomes a surface with checks selected by surface type and model evidence.
Default classes include
syntactic and semantic invalid values, required-field omission, hidden-field
tampering, boundary values, Unicode normalization, stored-rendering probes,
path traversal where file/path names are modeled, SSRF only when a lab callback
endpoint is configured, SQL-like syntax only for modeled SQL/database paths,
command metacharacters only for modeled command-execution paths, and
deserialization probes only for modeled serialization paths.

Runtime execution is deliberately bounded, but it is not raw plan-order
execution. Before the execution limit is applied, OCAT ranks checks with the
same candidate-priority model used by fuzzing, tracing, infrastructure RE, and
VR loops. The model favors reachable impact, attacker or caller control, parser
boundaries, privilege transitions, state mutation, crashability, source-to-sink
confidence, and exact-verifier availability before lower-value metadata or
search-like inputs. For executable HTTP forms, OCAT submits lab-safe marker
values through the session-preserving HTTP client, records the response class,
response hash, timing, before/after state hash, `priority_score`, and
`priority_factors`, and treats 5xx responses as review leads rather than
confirmed exploits. State-changing form and upload submissions require
`allow_stateful_web_writes=true`. Higher-risk classes such as command
metacharacters, deserialization probes, and server-side upload execution stay
`gated` unless `allow_destructive=true` or a future more specific policy allows
them.

Every selected input receives an input contract before execution. The contract
records the valid baseline material, one bounded mutation, selected adapter,
positive and negative semantic oracle, cleanup strategy, executable status, and
the exact blocker when no executable baseline can be synthesized. This keeps
HTTP forms, uploads, workflow replay, API specifications, CLI commands, parser
inputs, package scripts, binary invocations, and future UI/protocol/kernel
adapters under one contract rather than requiring every runner to accept an
HTTP form artifact shape.

The map does not leave planned checks hanging. Every check is recorded as
`tested`, `blocked`, `deferred`, `gated`, or `not_applicable`, so the evidence
gate can tell whether an input-validation hypothesis was exercised,
policy-blocked, budget-deferred behind higher-priority checks, deferred behind a
safety gate, or irrelevant to the observed surface. Workflow-abuse checks
consume replay-template IDs retained by application-use. When private
executable replay material is available and state-changing replay is explicitly
authorized, OCAT refreshes token fields from the captured form source, preserves
private session material, mutates one bounded non-sensitive field for variation
checks, and records `replay_materializations` with refresh status, mutation
metadata, response status, and response hash. OCAT then executes bounded
workflow replay, duplicate-submit, and multi-template step-reordering checks.
Reconstructable protocol, UI, file-import, harness, and kernel/module templates
can execute through configured `local_process` or `target_command` replay
drivers, producing the same result and action-evidence shape as HTTP replay.
Token-reuse remains deferred when token or session material was intentionally redacted,
cross-user/object tampering remains gated until role-isolated replay support is
available, and lock/order inversion or rollback-failure probes remain deferred
when they need a stronger concurrent oracle. Workflow checks remain terminal
blocked only when safe replay would require evidence that was not retained.

Replay-derived workflow surfaces are trusted only when the source
application-use workflow completed with `semantic_success=true`. For
create/edit/delete/upload/settings/admin/comment/reply workflows,
`action_intent_proven=true` is also required. This prevents input validation
from spending budget on stale or false replay templates produced by unrelated
forms, response churn, or generic search surfaces.

Every input-validation check also emits `action_evidence` using the same
adapter-neutral schema as application-use workflows. Tested, blocked, deferred,
gated, and not-applicable checks all preserve their input surface, caller
context, baseline request when available, mutated or invalid action, semantic
outcome, state delta, replay availability, evidence path, and cleanup status.
This keeps proof quality comparable for HTTP forms, uploads, workflow replay,
and supported or future protocol, CLI, UI, file, harness, tracing, or
kernel/module adapters.

## Implemented Phase 15 Infrastructure Component Mapping Contract

`infrastructure_map` runs after target reachability and before any validator is
selected. It writes `infrastructure-component-map.json` and stores the same
payload in graph state as `infrastructure_component_map`. This makes the
infrastructure that mediates the application explicit before runtime, Kali,
application-use, input-validation, fuzzing, or patch decisions are interpreted.

The node merges multiple evidence streams without requiring all of them to be
available. It consumes target-access capability results, the Kali service map
or derived service map, source inventory, package/build manifests, existing
`docker-inspect.json` when present, and a bounded SSH/sudo remote fingerprint
when target SSH is configured. The remote fingerprint collects `/etc/os-release`
and kernel release, filtered package inventory, selected process and listener
lines, selected loaded module or driver lines, and metadata-only config file
facts. Missing SSH or root access is recorded as a blocker in the component map
instead of silently shrinking coverage.

Each component records a category, name, version or banner, source artifact,
provenance basis, status, required access for deeper review, and a Phase 16
reverse-engineering triage hint. Categories include operating system, kernel,
web server, language runtime, app framework, database or database client,
reverse proxy, container runtime, container image, exposed admin tool, network
service, config file, and kernel module or driver. Package/source/config
provenance is preferred by default; live binary or config copying is deferred
until Phase 16 proves exact live layout is needed.

The map links components back to observed attack surfaces such as HTTP paths
from `entrypoint-map.json` and service-map path evidence. Config capture is
metadata-only by default and records path, mode, owner, group, size, and
redaction policy rather than copying sensitive contents. Reports and wiki pages
now summarize component counts, services, packages, config metadata, loaded
module or driver evidence, and blockers.

## Implemented Phase 16 Infrastructure RE Triage Contract

`infrastructure_re_plan` runs after `infrastructure_map` and before validator
selection. It writes `infrastructure-re-plan.json`, `binary-re-artifact-map.json`,
and per-task private metadata artifacts under `artifacts/binary-re/`. This node
decides which infrastructure binaries, modules, parser-like native libraries,
kernel/driver artifacts, and checked-in binary blobs deserve reverse-engineering
attention before the exploit loop interprets scanner or runtime results.

Selection is intentionally narrow. Web servers, language runtimes, database
components, reverse proxies, container runtimes, network services, loaded
kernel modules or drivers, native parser packages, and repository binary/blob
candidates can be selected. Config files, frameworks, generic packages, and
other non-binary components are recorded as rejected decisions with explicit
reasons instead of being silently skipped. This keeps the workflow from trying
to reverse engineer every system binary while still preserving why PHP,
Apache/nginx, image/archive libraries, database clients, kernel modules, or
drivers were in or out of scope.

Local metadata extraction runs only on files already inside repository or
artifact scope. The adapters record `file`, Python and optional `sha256sum`,
kernel `modinfo` for copied `.ko` artifacts, `readelf`, `objdump`, bounded
`strings`, optional `checksec`, optional `rabin2`, and optional `binwalk` output
for firmware-like or packaged desktop/native artifacts. `ldd` is not run by
default on untrusted binaries, GDB is reserved for copied lab reproducers or
core dumps, and Ghidra remains a scoped follow-up queue rather than exploit
proof. A selected remote task is now terminal: it becomes
`package_source_analysis` when
package/source provenance is available, `copied_binary_analysis` when an exact
binary is copied and analyzed, or `rejected_no_executable_analysis` when no
source/package, copied binary, debugger/trace, or Ghidra/radare2 input exists.
Remote package provenance also keeps bounded source-package, vendor, and local
changelog evidence when the target package manager exposes it. Changelog lines
are provenance context for distro security/backport awareness; they do not
confirm exploitability by themselves.

`infrastructure-component-map.json` now emits `ocat.executable_provenance.v1`
records on each component before RE triage. The record names the component ID
and category, confidence, source artifact, deployed executable or module path
when known, package/source provenance, collected or missing build flags,
container/image context, required access, and the correct next action:
package/source review, live copy, debugger/trace follow-up, Ghidra/radare2
queueing, or hard rejection. Phase 16 consumes this component-level contract
before using fallback path hints, so selected RE tasks no longer depend on
labels alone.

Every selected RE task now carries both an `analysis_execution` decision and an
`adapter_execution` ledger. The execution decision records the terminal method
and status; the adapter ledger records selected adapters, per-adapter result
status, execution state, and pending follow-up. This makes the contract
explicit: a selected non-Ghidra RE task must either show local adapter results,
copied-binary analysis, package/source provenance, Ghidra/radare2 handoff, or a
hard scoped rejection. The same ledger covers kernel modules, Python or PHP
native extensions, shared libraries, desktop app bundles, package artifacts,
firmware-like blobs, and protocol daemon binaries without assuming a web target.

When target binary-copy policy and SSH material are available, scoped remote
binaries are copied into `artifacts/binary-re-copies/` and immediately analyzed
with the local binary metadata adapters. The copied artifact records
`copy_result`, `copied_path`, hashes, strings, ELF metadata, and adapter
results in `binary-re-artifact-map.json`. If copy cannot run because the path
needs resolution, SSH material is missing, or policy blocks copy, that reason is
stored as structured rejection evidence instead of silently leaving the task
metadata-only.

Parser/native-boundary detection now covers protocol message parsers,
desktop/file importers, codec or archive handlers, generated native code,
runtime extension paths, and driver or kernel boundaries. Selected tasks carry
`parser_boundary_signals` and policy-aware debugger/tracer adapter records such
as GDB, strace, or ltrace. When target debug access is authorized, those
adapters are marked as pending reproducible follow-up; otherwise they remain an
explicit policy gate instead of disappearing from the RE plan.

Selected RE tasks also carry shared `priority_score` and `priority_factors`
metadata, and the planner ranks tasks before applying the component cap. Kernel
or driver paths, native parser/runtime boundaries, stateful data components,
privilege-mediating infrastructure, local exact binaries, and attack-surface
links outrank lower-signal metadata-only components even when the lower-signal
items appear first in the component map.

`binary-re-artifact-map.json` stores hash, source or copied path, type, arch,
loader/interpreter, linked libraries, hardening flags, exported symbols,
strings of interest, package/version context, source-package pointers,
vendor/changelog/backport signals, build-flag records, debug/source
availability, and selected follow-up questions. Build flags are either
preserved from package/source provenance or explicitly marked `not_collected`
so copied binaries, package-managed binaries, language runtimes, and kernel
modules share the same metadata contract. It also summarizes adapter result
counts and pending adapter follow-ups. Reports and wiki pages repeat the
evidence policy: reverse-engineering output is hypothesis context and cannot
confirm a finding without separate runtime proof.

## Implemented Phase 16A AI Vulnerability Research Loop Contract

`ai_vr_loop` runs after infrastructure RE triage and before validator selection.
It writes `vr_loop_plan.json` and `vr_loop_results.json`. The node changes the
workflow from one linear validator attempt into explicit vulnerability research
loops: each loop starts with a concrete theory, target component and provenance,
reachable journey or protocol path, setup state, exact verifier condition,
tooling needs, bounded sample budget, and stop condition.

The planner selects high-value candidates from ranked hypotheses,
input-validation evidence, infrastructure RE tasks, fuzz/crash artifacts, and
Ghidra context. For each selected candidate it creates three independent
trajectories: variant analysis, bounded input or harness generation, and runtime
observability. Variant sources include local diffs when present, historical CVE
and advisory query terms, related upstream bug query terms, fuzz/crash corpora,
parser-family clues, and unsafe dependency or sink patterns from code
intelligence.

Each loop is seeded with concrete prior-bug mechanics before trajectories are
created. Mechanics include upload-to-storage-to-parser chains, server-side path
recovery, parser-family mutation, cross-role object-reference replay,
state-machine replay, patch-diff variants, RE-guided debugger signals, and
fuzz-crash root-cause work. Every trajectory records which mechanic it is
independently pursuing, which runner artifact should be executed, and which
verification artifacts are required to convert the theory into proof.

Each VR candidate keeps the shared priority metadata that caused it to be
selected. `vr_loop_plan.json` records `candidate_priority` with score and factor
names, and the loop cap is applied after ranking by base evidence score plus
the shared priority factors. This prevents exact verifier evidence, fuzz
crashes, parser/native boundaries, privilege transitions, and source-to-sink
traces from being displaced by weaker artifact-order leads.

Hypotheses and VR candidates also carry `evidence_strength` metadata. Static
matches, scaffolding facts, and version-only hints are retained as reviewable
leads, but they are penalized before active research caps are applied. Concrete
source-to-sink traces, semantic action success, fuzz or sanitizer signals, exact
verifiers, confirmed blocked behavior, and quality-gate follow-up work outrank
weak leads because they provide target-specific proof hooks.

The verifier abstraction is exact by design. Supported outcomes include crash,
sanitizer finding, control-flow control, unauthorized read/write, privilege
transition, command execution in lab, file write in lab, database mutation,
stored rendering execution, and confirmed blocked behavior. `vr_loop_results`
stores concise trajectory summaries by default and preserves raw artifacts only
for promising failures, crashes, exploit proofs, or blockers. A finding cannot
be confirmed from a VR loop without a human-readable reproduction artifact and
exact verifier evidence; reverse-engineering notes, theories, and generated
inputs remain leads until reproduced.

Each VR loop emits a runnable shell reproducer template under
`artifacts/vr-reproducers/`, then sends that template through a bounded
reproducer executor. `vr_loop_results.json` records `reproducer_executions`,
per-loop `executor_result`, execution logs under `artifacts/logs/vr-reproducers/`,
and terminal loop statuses: `confirmed`, `rejected`, `gated`, or `blocked`.
Generated templates capture the loop ID, target base URL, reachable path,
expected exact signal, and baseline response artifacts when a URL path exists.
A generated template that runs without the exact signal becomes a rejected
executor result instead of a pending handoff; policy gates, execution limits,
timeouts, missing Bash, and missing artifacts become gated or blocked results.

## Implemented Phase 17 Graph Integration And Evidence Gates Contract

Phase 17 makes the new coverage behavior unavoidable at report time. The graph
state now carries target-access, application-use, input-validation,
infrastructure-map, infrastructure-RE, binary-RE, and VR-loop artifacts. The
execution graph includes the planning nodes in order:
`application_exercise_plan` before hypothesis generation, then
`infrastructure_map`, `infrastructure_re_plan`, and `ai_vr_loop` after target
reachability and before validator selection. Runtime validation remains inside
the bounded validator loop through `application_use` and `input_validation`.

The final report applies `coverage_gates.py` before status is delivered. A
reachable target is downgraded to `partial/failing` when required evidence is
missing or quality-failing:

- a reachable interaction surface without semantic-success evidence in
  `application-use-map.json`;
- observed input surfaces without at least one executed check in
  `input-validation-map.json`;
- proof-bearing application-use workflows or tested input-validation checks
  without `ocat.action_evidence.v1` records;
- a reachable target without mapped components in
  `infrastructure-component-map.json`;
- mapped infrastructure without `infrastructure-re-plan.json` and
  `binary-re-artifact-map.json`;
- infrastructure RE artifacts that are only metadata/pending follow-up and lack
  provenance confidence, local analysis, or selected-tool adapter depth;
- high-value RE/input/fuzz/Ghidra context without exact-verifier research loops
  in `vr_loop_plan.json` and reproducer or confirmed-blocked evidence in
  `vr_loop_results.json`.

The final report also writes `verifier-status-summary.json` and displays a
`Verifier Result Semantics` section. This separates lead findings from executed
verifier outcomes. Findings may remain `lead` while verifier records use the
terminal vocabulary `confirmed`, `rejected`, `blocked`, `gated`, `deferred`,
`not_reached`, and `not_applicable`. These terminal verifier statuses describe
coverage and executor outcomes; only confirmed exploit findings with validation
artifacts count as exploits.

Validator-quality failures do not stop the validator queue by themselves. A
weak application-use result, missing reproducer, metadata-only RE result, or
shallow input-validation map remains a final coverage blocker, but later
validators still run so the graph can collect independent evidence before the
final report decides whether coverage is acceptable.

Coverage status strings are quality states, not just file-presence booleans.
Examples include `present`, `missing`, `semantic_failure`,
`no_semantic_success`, `no_tested_checks`, `empty`, `non_terminal`, and
`metadata_only`, `pending_follow_up`, `weak_verifier_shape`,
`no_results`, and `no_reproduction_artifact`. Metadata-only infrastructure RE
and non-terminal VR handoffs remain visible as triage, but they no longer clear
full coverage unless paired with package/source provenance, local analysis,
adapter execution depth, or terminal reproducer execution results.

Coverage hypotheses are now evidence-derived. Application-use and
input-validation hypotheses are queued only when their runtime evidence is
missing or quality-failing. Infrastructure-map, infrastructure-RE, and VR-loop hypotheses are
recorded as evidence states rather than validator-loop work items, so graph
nodes are not accidentally run through the generic runtime validator. The
skeptic pass keeps these evidence-recorded hypotheses visible without treating
them as active exploit attempts.

Quality-failing artifacts also emit targeted follow-up hypotheses with higher
priority. For example, metadata-only infrastructure RE queues an
`infrastructure_re` follow-up, while a VR loop that lacks reproduction evidence
queues an `ai_vr_loop` follow-up. This keeps weak coverage from being mistaken
for completed analysis while preserving the underlying artifact as context.

Application-use and input-validation quality gates now enforce the
adapter-neutral action-evidence contract. A semantic-success workflow or tested
input check is not enough by itself; the proof-bearing record must include
`ocat.action_evidence.v1` fields for adapter, surface, caller context,
baseline action, attempted or invalid action, semantic outcome, state delta,
replay availability, evidence path, and cleanup status.

Hypothesis and VR-loop ranking now include explicit evidence-strength metadata.
Concrete source-to-sink traces, semantic-success evidence, crashes or sanitizer
signals, confirmed blocked behavior, exact-verifier/reproducer evidence, and
quality follow-up work receive ranking weight. Static findings, framework
scaffolding, version-only hints, and generic package facts are retained as
`weak_lead` context, but they receive a penalty so they do not displace
evidence-backed research work. Ranked hypotheses expose `evidence_strength`,
`evidence_strength_score`, and `lead_class`; VR loops preserve the same fields
under `evidence_strength`.

Operational safety now records explicit risk classes for application-use state
changes, admin setup, bounded input validation, high-risk input validation,
infrastructure metadata RE, live binary copy, root collection, debugger-backed
RE, and packet capture. The summary reports whether each relevant gate is
allowed or blocked under the current disposable-lab policy.

The coverage gate is implemented inside final report and execution-outcome
generation. It does not add a separate executor node artifact; instead it
ensures `report`, `wiki_sync`, and the delivered status all see the same
coverage blockers.

## Executor Adapter Artifact Contract

Executor adapters are measured by the artifact they produce, not by the target
family they happen to exercise. A completed adapter must either write its
required artifact with terminal evidence, or record a blocked, gated, rejected,
deferred, not reached, or not applicable reason that downstream coverage gates
can score.

- `application_use` consumes `surface-action-map.json` and writes
  `application-use-plan.json`, `application-use-map.json`, redacted replay
  templates, and private executable replay material. Proof-bearing journeys
  must include `ocat.action_evidence.v1` records.
- `input_validation` consumes exercised surfaces, verifier seeds, and replay
  material, then writes `input-validation-map.json` with selected, executed,
  blocked, deferred, and cleanup records for each reachable input class.
- `host_access` consumes verifier seeds, input-validation results, findings,
  and primitive-chain evidence, then writes `host-access-paths.json` with one
  terminal result per file-write, execution, code-load, deserialization,
  package-script, service-path, or privilege-boundary candidate.
- `primitive_chain` consumes application-use, executable replay,
  input-validation, fuzzing, and finding artifacts, then writes
  `primitive-chains.json` with ordered ingress, intermediate artifact, sink,
  oracle, result, and cleanup fields.
- `kali` consumes `kali-tool-plan.json` and dependency resolution, then writes
  `kali-runtime-dependencies.json` and append-only `kali-run-results.jsonl`
  records. Tool output is supporting evidence and cannot confirm an exploit
  without a verifier or reproducer artifact.
- `infrastructure_map` writes `infrastructure-component-map.json` with
  component category, source artifact, confidence, exposed boundary, and
  provenance for runtimes, services, packages, kernels, drivers, containers,
  language extensions, and client libraries.
- `infrastructure_re` consumes mapped components and writes
  `infrastructure-re-plan.json`, `binary-re-artifact-map.json`, and private
  per-task binary metadata. Selected tasks must execute source/package,
  copied-binary, local-binary, debugger/trace, Ghidra/radare2, or parser
  analysis, or hard-reject with a reason.
- `ghidra_queue` consumes fuzz/crash artifacts, native/binary indicators, and
  infrastructure RE tasks, then writes `ghidra-analysis-queue.json` with exact
  task IDs, binary paths or source provenance, reason, priority, and service
  dispatch status.
- `fuzzing` consumes harness plans and parser/binary/source signals, then
  writes `fuzz-run-results.json`, `fuzz-coverage.json`, crash artifacts, and
  minimized reproducer metadata when applicable.
- `ai_vr_loop` consumes exact research and reproducer candidates, writes
  `vr_loop_plan.json`, generated templates under `artifacts/vr-reproducers/`,
  execution logs under `artifacts/logs/vr-reproducers/`, and terminal
  `vr_loop_results.json` records.
- `patch_generate` and `patch_revalidate` consume confirmed proof artifacts,
  write patch plans, diffs, and before/after validation results, and never
  treat a patch as successful unless the original proof was replayed.

## Implemented Phase 7A Kali Tooling And Metasploit Planner Contract

`kali_tool_plan` runs before `hypothesis_generate` and writes
`kali-tool-inventory.json`, `kali-service-map.json`, `kali-tool-plan.json`,
`kali-rejected-tools.jsonl`, `metasploit-candidates.json`, and an initialized
`kali-run-results.jsonl`. The planner records Kali documentation basis,
relevant and deferred metapackages, tool availability, runtime dependency
classes, service IDs, selected tools, rejected or deferred candidates, safety
requirements, command templates, parser expectations, and safe Metasploit
search/check candidates. Runtime dependency classes cover wordlists, debuggers,
tracers, fuzzers, disassemblers, browser drivers, protocol clients, harnesses,
and packet-capture tools. Each selected tool carries a `dependency_resolution`
status: `ready`, `substituted`, `runtime_probe`, or `blocked`. Blocked tools do
not auto-run; substituted tools preserve the requested tool in the plan while
recording the execution tool and command actually used. The `kali` validator
records `kali-runtime-dependencies.json` before execution, consumes selected
passive or light-active decisions, and appends structured run results without
letting tool output become a confirmed finding by itself.

Safe check-style execution is broader than the original nmap/fingerprint set.
Nuclei, ZAP baseline, Feroxbuster, ffuf, Gobuster, Dirb, Hakrawler, Nikto,
WhatWeb, wafw00f, httpx, nmap, and safe Metasploit auxiliary search have
bounded command templates and can auto-run when the tool is available and Kali
auto-run is enabled. Credentialed probes remain explicit: Hydra can be enabled
as a single-account check only when credentialed testing is authorized, and the
command uses `OCAT_KALI_USERNAME` and `OCAT_KALI_PASSWORD` environment
placeholders so secrets are not written into plan artifacts.

## Implemented Phase 8 Patch And Revalidation Contract

`patch_generate` runs only after confirmed evidence and writes
`patch-plan.json`, `patch-diffs.json`, and private
`patches/<finding-id>.diff` artifacts. The plan records automated candidates,
manual mitigation items, proof commands, regression notes, and validation
artifacts without embedding patch diffs in public report sections.

`patch_revalidate` applies automated candidates to isolated copied worktrees,
runs the original proof against the unpatched repository, reruns it against the
patched copy, and writes `patch-revalidation.json` plus proof logs under
`logs/patch-revalidation/`. A finding moves to `patched` only when the original
proof reproduces before patching and fails after the fix.

## Implemented Phase 9 Wiki Attack Memory Contract

Before `hypothesis_generate`, the graph loads prior application and technology
wiki content into `wiki-memory.json`. The memory extractor preserves manual
notes outside generated wiki sections, extracts lesson lines and
`hypothesis-key:` entries, and exposes those keys to the skeptic pass before any
validator is selected.

Generated hypotheses now carry a `wiki_page`, `wiki_technology`, and
`prior_wiki_lessons` field. The run page and final report display those links,
failed or rejected probes point back to technology pages, and wiki sync writes a
per-application `attack-notebook` page that can accumulate reusable manual notes
without losing the generated block.

The attack notebook also records post-run process weaknesses and research
seeds. Generated `Graph Weaknesses` lines preserve final coverage blockers and
failed probe steps. Generated `Research Seeds` lines preserve VR loop theories
and chain-oriented hypothesis stages. This separates reusable process lessons
from the single-run report page while keeping manual notebook notes intact.

## Implemented Phase 10 Evaluation Suite Contract

The local benchmark corpus is defined in `langgraph_app/benchmarks/corpus.json`.
The original Phase 10 target classes remain registered: vulnerable and patched
PHP applications, vulnerable and patched C/C++ parsers, a vulnerable container
target, a native binary target requiring Ghidra follow-up, a network service
with a safe Metasploit `check` path, and a clean phpBB baseline.

Evaluation run records are scored against expected outcomes and written as
`evaluation-results.json` and `evaluation-summary.json`. The summary tracks true
positives, false positives, false negatives, blockers, missing benchmark
targets, and average time-to-proof. Template promotion requires a passing
evaluation summary rather than relying on anecdotal runs.

## Implemented Phase 18 Evaluation Target Contract

The benchmark corpus now uses `ocat.evaluation_corpus.v2` and contains twenty
target contracts. Phase 18 adds eight coverage-quality targets beyond
the Phase 10 vulnerability-result corpus: clean forum/CMS application usage,
vulnerable CRUD with stored-content and IDOR flaws, upload-heavy safe
validation, reverse-proxy plus backend infrastructure mapping, native
image-processing reached through upload, clean Apache/PHP infrastructure RE,
AI VR independent trajectories, and target-access root/QGA live evidence. The
Phase 19 regression baselines add vulnerable DVWA/PHP, Python API, native
C/C++ network/parser, and privileged Linux component targets. These baselines
require terminal verifier coverage for their declared vulnerability classes and
at least one confirmed class per vulnerable baseline. The class lists cover
DVWA-style web exploit classes, Python API auth/body/upload/template/ORM/process
and deserialization paths, native protocol/file/argv/env/fuzz/debug/binary-RE
paths, and privileged syscall/ioctl/procfs/sysfs/module/service boundary paths.

The corpus also declares required representative target families:
native/kernel-module, CLI/protocol, desktop/UI or file-import,
PHP/runtime-backed, and Python/runtime-backed. Each target can carry one or
more `families` tags. Evaluation summaries record covered families and family
gaps so target-family reruns are measurable artifacts instead of anecdotal
claims.

The corpus also declares representative capability gates. These gates are not
application-specific: they require known-vulnerable coverage for web/API,
CLI/native binary, desktop or file-import, parser/fuzzer, protocol service,
container/infrastructure, and kernel/driver effect classes. Each gate target
must declare vulnerability classes, terminal class coverage, and at least one
confirmed data-impact, host-impact, crash-impact, or privilege-impact class.
Evaluation writes `capability-gate-results.json`, records capability-gate
metrics in `evaluation-summary.json`, and fails template promotion when any
gate is missing, blocked, or only lead-level.

Evaluation writes `representative-rerun-comparison.json` beside
`evaluation-summary.json`. The comparison artifact groups results by required
family, lists passing, failing, blocked, and missing target IDs, and records
gap reasons from blockers, coverage failures, or missing-run reasons. This is
the artifact used to compare representative PVE reruns against the
process-capability backlog.

Each Phase 18 target declares `coverage_requirements`. The evaluator still
scores true positives, false positives, false negatives, blockers, missing
targets, and time-to-proof, but now also records:

- `coverage_requirements`, the per-target requirement results;
- `coverage_failure_ids`, the missing or failed evidence requirements;
- `coverage_requirement_count`, total requirements evaluated;
- `coverage_failure_count`, total failed requirements.
- `representative_family_*` metrics, including required family IDs, covered
  family IDs, and remaining family gaps.

Coverage requirements can be plain requirement IDs or parameterized requirement
objects. Parameterized vulnerability-class requirements let one target declare
the classes it expects while reusing generic checks:
`vulnerability_class_terminal_coverage` verifies each declared class has a
terminal result, and `vulnerability_class_confirmed_min` requires a minimum
number of declared classes to reach confirmed evidence.

Template promotion now refuses stale or shallow summaries. When
`template_promotion=true`, the evaluation gate requires a passing summary that
covers the full current corpus, includes Phase 18 coverage metrics, and has
zero coverage failures or representative-family gaps. This catches runs that
found or missed exploits but did not actually use the app, did not validate
reachable inputs, did not map infrastructure, skipped native RE decisions
without reasons, overfit to one target family, or leaked private markers in the
public report.

## phpBB Regression Result

The 2026-05-17 VM1102 phpBB regression run
`phpbb-vm1102-regression-20260517-160100` reused the existing Fedora target
without redeployment and exercised the generic workflow end to end. It
completed all nine planned application-use workflows, including create, edit,
delete, upload, settings, admin setup, search, login, and CLI command flow. It
also wrote `input-validation-map.json`, `infrastructure-component-map.json`,
`infrastructure-re-plan.json`, `binary-re-artifact-map.json`,
`vr_loop_results.json`, `kali-run-results.jsonl`, and a final report with no
run blockers.

The run did not confirm phpBB data manipulation, user-level RCE, root RCE, or a
host escape. That is an important negative result, not a workflow success claim:
application-use now proves that the graph attempted the relevant workflows, but
future semantic proof should distinguish form-submission completion from true
application login or object creation success when the target silently rejects a
session.

## Implemented Phase 11 Operational Safety Contract

Template readiness now writes `template-dependency-contract.json` before
execution. The contract verifies Python packages declared by `pyproject.toml`,
Radon, Python, SSH, browser drivers, debuggers, tracers, fuzzers,
disassemblers, protocol clients, compilers, container tooling, and configured
MCP services. Required dependency gaps fail preflight; optional executor gaps
remain explicit blockers with install hints so missing tools do not appear as
late validator skips.

Execution requires explicit authorization metadata: an authorization ID,
authorized operator, and authorization scope. The graph writes
`authorization-metadata.json` and `operational-safety.json` before cloning a
repository, rejects protected or out-of-range VMIDs, and requires disposable lab
target marking for any supplied target VMID.

Destructive, credentialed, brute-force-like, state-changing, fuzzing, and admin
workflows are checked against explicit policy flags before execution. The
internal report remains evidence-rich, while `public-report.md` is generated as
a disclosure-ready view that redacts IP addresses, private paths, secret-like
values, lab VM metadata, and payload or command lines by default.

Existing lab deployments can be reused by setting `reuse_existing_target=true`
with an authorized disposable `target_vmid` and `target_ip`. In that mode the
graph attaches to the running Fedora VM, skips clone/copy/build deployment
steps, and continues with application-use, input-validation, stateful web,
runtime, and Kali validators. Kali tooling can run over SSH when a key is
configured or through the Proxmox guest agent for the authorized Kali VM.

PVE credentials are resolved from explicit state, process environment,
repo-root `.env`, `langgraph_app/.env`, or `/etc/tac-langgraph/*.env` files.
Secret values are used only for lab API calls and must not be written to public
reports, run summaries, wiki pages, or TODO annotations.

## Implemented Phase 11A Target Access Enablement Contract

`target_access_enablement` records the target access posture before any target
deployment or attachment is attempted. It writes `target-access-capabilities.json`
with the planned root, QGA, SSH, sudo, package, debug, packet-capture,
binary-copy, and config-metadata capabilities. When the target is later cloned
or attached, the same capability set is verified against the live disposable VM.

The live verification path is intentionally generic. It first checks whether the
target VMID is allowed by the disposable-lab policy. It then verifies QGA root
command execution when available, tries to preserve or enable SSH access through
the configured lab key or a temporary target password, verifies sudo, records
package-manager and container-runtime command paths, records debugger and
ptrace status, records packet-capture tooling, and determines whether binary
copy and redacted config metadata collection are possible. Any SSH remediation
attempt is recorded in the capability artifact.

Missing root or binary-copy access is now a coverage blocker when the current
policy requires those capabilities. This prevents a future run from claiming
infrastructure or exploit coverage when the AI could not inspect the disposable
target deeply enough. Public reports summarize capability status but continue to
redact credentials, target paths, payloads, and lab metadata.

```mermaid
flowchart TD

    START["START: Repository Input"]
    AUTH{"Authorization and Scope Gate"}
    STOP["STOP: Ask for Missing Authorization or Scope"]
    RUNID["Create Run Record"]

    START --> AUTH
    AUTH --> OPSAFETY["Phase 11 Operational Safety<br/>Authorization, Scope, Redaction"]
    AUTH -->|unclear| STOP
    OPSAFETY -->|authorized and scoped| RUNID

    subgraph template["Template Readiness"]
        direction TB
        TEMPLATEBAKE["Ubuntu Control Template Bake or Rebuild"]
        GRAPHAPP["LangGraph App Contract"]
        RADON["Radon Quality Gate<br/>A Complexity and Maintainability"]
        EVALSUITE["Phase 10/18 Evaluation Suite<br/>Benchmark Outcome and Coverage Gate"]
        TEMPLATECLEAN["Template Cleanup Gate"]
        TEMPLATEGATE{"Template Verified?"}
        TEMPLATEBAKE --> GRAPHAPP --> RADON --> EVALSUITE --> TEMPLATECLEAN --> TEMPLATEGATE
        TEMPLATEGATE -->|no| TEMPLATEBAKE
    end

    subgraph infra["Reusable Lab Infrastructure"]
        direction TB
        PVE["Virtualization Lab API"]
        UBUNTUTPL["Control VM Template"]
        FEDORATPL["Disposable Linux Target Template"]
        KALIVM["Optional Persistent Tooling VM"]
        EVIDSTORE["Evidence Storage Pool"]
        NET["Isolated Lab Network"]
        PVE --> UBUNTUTPL
        PVE --> FEDORATPL
        PVE --> KALIVM
        PVE --> EVIDSTORE
        NET --- UBUNTUTPL
        NET --- FEDORATPL
        NET --- KALIVM
    end

    subgraph control["Per-Run Control VM"]
        direction TB
        UBUNTU["Fresh Control VM Clone"]
        LG["LangGraph Orchestrator"]
        WIKI["LeafWiki Knowledge Base<br/>Application, Run, and Technology Pages"]
        GHIDRA["Optional Headless Reverse-Engineering Service"]
        KALICLIENT["Tooling VM Client or Tunnel"]
        REPORTJSON["Install and Health Report"]
        EVIDENCE["Evidence Workspace"]
        UBUNTU --> LG
        LG --> WIKI
        LG --> GHIDRA
        LG --> KALICLIENT
        LG --> REPORTJSON
        LG --> EVIDENCE
    end

    subgraph target["Per-Run Target VM"]
        direction TB
        TARGET["Fresh Disposable Target Clone"]
        APPHOST["Target Host Under Test"]
        RUNTIME["Container Runtime Surface"]
        MON["Host Monitoring and Evidence"]
        TARGET --> APPHOST --> RUNTIME --> MON
    end

    subgraph kali["Optional Tooling VM"]
        direction TB
        KALI["Tooling VM"]
        KALIMCP["Tool Server"]
        KALITOOLS["Network and Web Toolchain"]
        KALI --> KALIMCP --> KALITOOLS
    end

    TEMPLATEGATE -->|yes| UBUNTUTPL
    RUNID --> TEMPLATESELECT["Select Verified Templates"]
    TEMPLATESELECT --> SCOPEPRI["Resolve Scope Priority"]
    SCOPEPRI --> PREFLIGHT["Lab Preflight"]

    PREFLIGHT --> PF1["Verify Control VM"]
    PREFLIGHT --> PF2["Verify Reverse-Engineering Service"]
    PREFLIGHT --> PF3["Verify Tooling VM Path"]
    PREFLIGHT --> PF4["Verify Target Clone"]
    PREFLIGHT --> PF5["Verify Evidence Storage"]

    PF1 --> PFGATE{"Preflight Passed?"}
    PF2 --> PFGATE
    PF3 --> PFGATE
    PF4 --> PFGATE
    PF5 --> PFGATE

    PFGATE -->|no| REPAIR["Bounded Repair or Fail Closed"]
    REPAIR --> PFGATE
    PFGATE -->|yes| INTAKE["intake<br/>Clone Repository and Seed Wiki"]

    subgraph mcp["Tool and Knowledge Routing"]
        direction TB
        MCP["MCP and Knowledge Resources"]
        MCPROUTER["Tool Router"]
        GHIDRATOOL["Reverse-Engineering Tools"]
        KALITOOL["Network and Web Tools"]
        WIKITOOL["Wiki Writer and Linker"]
        RESEARCH["External Research and Primary Sources"]
        MCP --> MCPROUTER
        MCPROUTER --> GHIDRATOOL
        MCPROUTER --> KALITOOL
        MCPROUTER --> WIKITOOL
        MCPROUTER --> RESEARCH
    end

    LG -.-> MCP
    GHIDRATOOL -.-> GHIDRA
    KALITOOL -.-> KALICLIENT
    KALICLIENT -.-> KALIMCP
    WIKITOOL -.-> WIKI

    subgraph execution["Implemented Phase 1 Execution Graph"]
        direction TB
        INTAKE --> THREATMODEL["threat_model<br/>Static, PHP, and Threat Model Artifacts"]
        THREATMODEL --> EDITMODEL["Editable threat-model.json<br/>Optional Override Before Validation"]
        EDITMODEL --> PROFILESELECT["profile_select<br/>Load Effective Model and Profile Catalog"]
        PROFILESELECT --> ENTRYPOINTMAP["entrypoint_map<br/>Routes, Binaries, CGI, Build Clues"]
        ENTRYPOINTMAP --> CODEINTEL["code_intelligence<br/>Entrypoints, Sinks, Traces, Tool Plans"]
        CODEINTEL --> HARNGEN["harness_generate<br/>Phase 6 Harness and Fuzz Plan"]
        HARNGEN --> WEBSTATE["stateful_web_plan<br/>Phase 7 Session, Form, Upload, Authz Plan"]
        WEBSTATE --> APPUSEPLAN["application_exercise_plan<br/>Phase 12 User Journeys and Setup"]
        APPUSEPLAN --> KALIPLAN["kali_tool_plan<br/>Phase 7A Tool Inventory, Service Map, Metasploit Plan"]
        KALIPLAN --> HYPGEN["hypothesis_generate<br/>Load Wiki Memory and Create Attack Hypotheses"]
        HYPGEN --> HYPSKEPTIC["hypothesis_skeptic<br/>Reject Weak or Duplicate Work"]
        HYPSKEPTIC -->|no active hypothesis| REPORT
        HYPSKEPTIC -->|active queue| VALIDATORPLAN["validator_plan<br/>Commands, Requests, Harnesses, Tests"]
        VALIDATORPLAN --> HYPRANK["hypothesis_rank<br/>Rank and Build Validator Queue"]
        HYPRANK --> TARGETACCESS["target_access_enablement<br/>Phase 11A Root, QGA, SSH, Debug Access"]
        TARGETACCESS --> TARGETBUILD["target_build<br/>Clone Fedora, Copy Repo, Build or Start"]
        TARGETBUILD -->|build blocker| REPORT["report<br/>Fail Closed With Blockers"]
        TARGETBUILD -->|build attempted| TARGETREACH["target_reachability<br/>Confirm Target IP and Access"]
        TARGETREACH -->|no reachable target| REPORT
        TARGETREACH -->|reachable| INFRAMAP["infrastructure_map<br/>Phase 15 Component Map and Coverage"]
        INFRAMAP --> INFRARE["infrastructure_re_plan<br/>Phase 16 Binary and Module RE Triage"]
        INFRARE --> AIVR["ai_vr_loop<br/>Phase 16A Exact-Verifier Research Loops"]
        AIVR --> VSELECT["validator_select<br/>Pick Next Bounded Validator"]
        VSELECT -->|validator available| VRUN["validator_run<br/>Application Use, Input Validation, Stateful Web, Runtime, or Kali Probe"]
        VSELECT -->|queue exhausted| REPORT
        VRUN --> EGATE["evidence_gate<br/>Classify Confirmed, Rejected, or Blocked"]
        EGATE --> HQUEUE["ghidra_queue<br/>Scoped Reverse-Engineering Tasks"]
        HQUEUE -->|confirmed finding| PATCHGEN["patch_generate<br/>Phase 8 Minimal Patch Diffs"]
        PATCHGEN --> PATCHREVAL["patch_revalidate<br/>Before and After Proof Loop"]
        PATCHREVAL --> REPORT
        HQUEUE -->|rejected hypothesis| VSELECT
        HQUEUE -->|no confirmed findings or blocker| REPORT
        REPORT --> COVGATE["final coverage gates<br/>Phase 17 Required Evidence Check"]
        COVGATE --> WIKISYNC["wiki_sync<br/>Update Knowledge Base"]
        WIKISYNC --> DELIVER["END: Deliverables"]
    end

    NODEARTIFACTS["Node JSON Artifacts<br/>artifacts/nodes/NN-node.json"]
    TIMEBUDGET["Retry and Time Budgets<br/>validator attempts are bounded"]
    INTAKE --> NODEARTIFACTS
    THREATMODEL --> NODEARTIFACTS
    EDITMODEL --> NODEARTIFACTS
    PROFILESELECT --> NODEARTIFACTS
    ENTRYPOINTMAP --> NODEARTIFACTS
    CODEINTEL --> NODEARTIFACTS
    HARNGEN --> NODEARTIFACTS
    WEBSTATE --> NODEARTIFACTS
    APPUSEPLAN --> NODEARTIFACTS
    KALIPLAN --> NODEARTIFACTS
    HYPGEN --> NODEARTIFACTS
    HYPSKEPTIC --> NODEARTIFACTS
    VALIDATORPLAN --> NODEARTIFACTS
    HYPRANK --> NODEARTIFACTS
    TARGETACCESS --> NODEARTIFACTS
    TARGETBUILD --> NODEARTIFACTS
    TARGETREACH --> NODEARTIFACTS
    INFRAMAP --> NODEARTIFACTS
    INFRARE --> NODEARTIFACTS
    AIVR --> NODEARTIFACTS
    VSELECT --> NODEARTIFACTS
    VRUN --> NODEARTIFACTS
    EGATE --> NODEARTIFACTS
    HQUEUE --> NODEARTIFACTS
    REPORT --> NODEARTIFACTS
    HYPRANK -.-> TIMEBUDGET
    VSELECT -.-> TIMEBUDGET
    VRUN -.-> TIMEBUDGET

    INTAKE -.-> WIKI
    THREATMODEL -.-> WIKI
    ENTRYPOINTMAP -.-> WIKI
    CODEINTEL -.-> WIKI
    INFRAMAP -.-> WIKI
    INFRARE -.-> WIKI
    AIVR -.-> WIKI
    VRUN -.-> WIKI
    WIKISYNC -.-> WIKI

    NONBRITTLE["Non-Brittleness Requirements"]
    POLICIES["Resolved Run Policies"]
    STORAGECHECK["Storage Check Result"]

    TEMPLATEBAKE -.-> NONBRITTLE
    RUNID -.-> NONBRITTLE
    PREFLIGHT -.-> NONBRITTLE
    VRUN -.-> NONBRITTLE
    REPORT -.-> NONBRITTLE
    NONBRITTLE -.-> POLICIES
    AUTH -.-> POLICIES
    STORAGECHECK -.-> EVIDSTORE

    classDef gate fill:#fff7d6,stroke:#b45309,color:#111111,stroke-width:2px;
    classDef stop fill:#ffe4e6,stroke:#9f1239,color:#111111,stroke-width:2px;
    classDef infra fill:#eef2ff,stroke:#3730a3,color:#111111,stroke-width:2px;
    classDef control fill:#ecfeff,stroke:#0e7490,color:#111111,stroke-width:2px;
    classDef target fill:#e8f7e8,stroke:#15803d,color:#111111,stroke-width:2px;
    classDef tools fill:#f3e8ff,stroke:#7e22ce,color:#111111,stroke-width:2px;
    classDef analysis fill:#e6f0ff,stroke:#1d4ed8,color:#111111,stroke-width:2px;
    classDef exploit fill:#ffe5e5,stroke:#b00020,color:#111111,stroke-width:2px;
    classDef report fill:#fef3c7,stroke:#92400e,color:#111111,stroke-width:2px;
    classDef ops fill:#ffffff,stroke:#555555,color:#111111,stroke-width:2px,stroke-dasharray:5 5;

    class AUTH,TEMPLATEGATE,PFGATE,TARGETREACH,EGATE gate;
    class STOP stop;
    class PVE,UBUNTUTPL,FEDORATPL,KALIVM,EVIDSTORE,NET infra;
    class UBUNTU,LG,WIKI,GHIDRA,KALICLIENT,REPORTJSON,EVIDENCE control;
    class TARGET,APPHOST,RUNTIME,MON target;
    class KALI,KALIMCP,KALITOOLS,MCP,MCPROUTER,GHIDRATOOL,KALITOOL,WIKITOOL,RESEARCH tools;
    class THREATMODEL,EDITMODEL,PROFILESELECT,ENTRYPOINTMAP,CODEINTEL,HARNGEN,WEBSTATE,APPUSEPLAN,KALIPLAN,HYPGEN,HYPSKEPTIC,VALIDATORPLAN,HYPRANK,TARGETACCESS,TARGETBUILD,INFRAMAP,INFRARE,AIVR,HQUEUE analysis;
    class VSELECT,VRUN,PATCHGEN,PATCHREVAL exploit;
    class REPORT,COVGATE,WIKISYNC,DELIVER report;
    class TEMPLATEBAKE,GRAPHAPP,RADON,TEMPLATECLEAN,PREFLIGHT,PF1,PF2,PF3,PF4,PF5,REPAIR,NODEARTIFACTS,TIMEBUDGET,NONBRITTLE,POLICIES,STORAGECHECK ops;
```

## DVWA Baseline Workflow Notes

The DVWA no-web-reference baseline clarified several workflow contracts that
must stay target-agnostic:

- Validator routing must not stop just because the first selected validator is
  a no-op. "No validation probes ran yet" is a final-report blocker only when
  the queue is exhausted.
- Web route planning must prefer source-derived, target-specific routes over
  profile defaults. Defaults are fallback seeds, not a substitute for mapping
  actual handlers, controllers, scripts, APIs, or vulnerability-facing modules.
- Credentialed web validation must bind CSRF discovery and form submission to
  the same client session. Forms collected by an unauthenticated crawler are
  not reusable as login proof for a separate role session.
- Runtime artifacts that can exceed command-output limits must be collected as
  files and copied back, then parsed locally. Large structured outputs such as
  `docker inspect` are not safe to parse from truncated SSH stdout.
- Input-validation coverage requires executable surfaces. Route-only entries
  and redacted replay templates are useful leads, but they do not satisfy the
  verifier contract until the graph can synthesize a fresh request or retain a
  private executable replay artifact.
- Source-to-sink traces must become exact verifier seeds. A trace should carry
  route, parameter, sink type, required auth state, payload class, and success
  oracle so the graph can prove or reject command execution, SQL injection,
  upload execution, file read/write, stored rendering, and authorization
  theories.
