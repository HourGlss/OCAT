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

## Validation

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
