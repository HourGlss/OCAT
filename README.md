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

## Documents

- [Scope](SCOPE.md): what OCAT is intended to cover and what is out of scope.
- [Workflow](WORKFLOW.md): a vertical Mermaid chart of the assessment flow.
- [History](HISTORY.md): a sanitized build history of the lab and graph.

## Default Assessment Priority

1. Container escape and host-impact paths.
2. Application vulnerabilities reachable inside the disposable lab.
3. Obvious dependency, image, CI, and supply-chain findings when evidence is
   strong.

OCAT is not a universal exploitation engine. It is a structured harness for
safe, repeatable testing where the target can be built or run in a local virtual
environment.
