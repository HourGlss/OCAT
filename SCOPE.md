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
- Runtime validation in an isolated target VM.
- Network/service discovery from a controlled tooling VM.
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
- Keep production networks and credentials out of the target.
- Preserve evidence without publishing private artifacts.
- Fail closed when authorization, scope, or environment health is unclear.
