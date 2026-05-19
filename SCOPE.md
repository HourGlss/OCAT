# OCAT Scope

OCAT is built for authorized assessment of repositories that can be cloned,
built, started, or inspected inside a disposable x86 Linux lab.

## In Scope

- Linux/x86 repository assessment where the project can be built locally,
  containerized, or started with documented commands.
- Docker, Docker Compose, container image, runtime, volume, capability,
  namespace, socket, and host-mount review.
- Basic Kubernetes and deployment manifest review when those files are present.
- Source, config, dependency, image, and CI review for clear evidence of security
  impact.
- Package/source provenance review, including source-package, vendor, and
  bounded changelog/backport and build-flag context when available from the lab
  target.
- Runtime validation in an isolated target VM.
- Bounded HTTP workflow replay checks in disposable labs when replay templates
  are retained and state-changing replay is explicitly authorized.
- Bounded protocol, UI, file-import, harness, and kernel/module replay checks
  when a reconstructable configured adapter uses an authorized `local_process`
  or `target_command` driver and the run policy permits the attempted action.
- Parser/native-boundary triage for protocol parsers, desktop/file importers,
  codec or archive handlers, generated native code, runtime extensions, and
  driver or kernel boundaries, with debugger/tracer follow-up recorded behind
  explicit policy.
- Adapter-neutral action evidence for exercised HTTP, CLI, protocol, desktop,
  file, queue, harness, tracing, or kernel/module interactions when a matching
  lab adapter or configured adapter spec exists.
- Network/service discovery from a controlled tooling VM.
- Kali tooling and Metasploit planning for lab-owned services, with passive and
  light-active commands bounded by policy and higher-risk tools recorded as
  rejected or deferred unless explicit authorization is present.
- Reproducible reporting with evidence paths, command output, findings,
  mitigations, and limitations.
- Manual build/start overrides for projects that do not follow a common
  container layout.

## Conditionally In Scope

- Non-containerized Linux services, if the run provides reliable build and start
  commands plus any required test data.
- Native extensions and bundled binaries, if the analysis environment has the
  right architecture, symbols or debug context, and tooling.
- Web applications that can run without external production dependencies.
- Projects that need databases, queues, object storage, or identity providers,
  if disposable local substitutes or test credentials are supplied.
- Stateful web workflows, including login, form submission, uploads, CSRF checks,
  and role comparisons, when the run supplies local test accounts and explicitly
  allows any state-changing probes that are needed.
- Supply-chain and CI findings, when the evidence is visible in repository
  manifests, lockfiles, workflow files, container definitions, release scripts,
  or build logs.

## Out of Scope

- Physical devices or attacks requiring physical access.
- PLCs, industrial controllers, automotive ECUs, avionics, medical devices, RF,
  CAN, JTAG, SWD, USB device attacks, BLE, NFC, smart cards, or other hardware
  interfaces not represented in the lab.
- Firmware extraction from devices, hardware fault injection, side channels, or
  chip-off work.
- Mobile device testing that requires real iOS or Android hardware, baseband
  access, secure element access, or app-store/private ecosystem services.
- Cloud-provider control planes, IAM escalation, managed Kubernetes, serverless
  runtimes, SaaS tenancy, and production cloud integrations unless a disposable
  local or test cloud environment is explicitly provided.
- Windows domain, Active Directory, enterprise endpoint, macOS, or mixed-OS
  enterprise scenarios unless dedicated templates and tools are added.
- Large-scale denial of service, stress testing, bot simulation, or bandwidth
  exhaustion.
- Social engineering, phishing, physical intrusion, credential theft against
  real users, or testing outside an explicit authorization boundary.
- GPU/TPU/accelerator-specific attacks unless the lab has matching hardware and
  drivers.
- HSM, TPM, Secure Enclave, smartcard, hardware-backed key, or attestation
  attacks without the relevant devices.
- Paid, licensed, proprietary, or organization-private scanners, datasets,
  symbols, or feeds unless they are deliberately integrated into the lab.

## Important Limitations

OCAT can cover a broad swath of application repositories, especially projects
that already build on Linux or ship container definitions. It is weakest when
the exploit path depends on unavailable hardware, external production services,
specialized protocols, real-world identity systems, or domain-specific
environments that are not present in the lab.

The default graph is container-first. Application-specific exploit generation is
possible only to the extent that the graph has the right build context, runtime
state, instrumentation, test credentials, and framework-specific tooling.

Different domains should have different graphs. A PLC, ECU, radio, cloud IAM
environment, browser exploitation lab, mobile app lab, and ordinary web service
lab require different infrastructure, safety gates, evidence models, and tool
adapters.

## Safety Boundary

Every run should be treated as authorized lab work only:

- Use fresh disposable target VMs.
- Record an authorization ID, authorized operator, and authorization scope
  before execution.
- Keep supplied target VMIDs inside the disposable lab target range and outside
  template, tooling, or control VMIDs.
- Keep production networks and credentials out of the target.
- Preserve evidence without publishing private artifacts.
- Publish only sanitized public markdown; internal reports and artifacts remain
  the place for IPs, private paths, credentials, payloads, and command output.
- Fail closed when authorization, scope, or environment health is unclear.
