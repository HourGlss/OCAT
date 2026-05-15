# OCAT Workflow

```mermaid
flowchart TD

    START["START: Repository Input"]
    AUTH{"Authorization and Scope Gate"}
    STOP["STOP: Ask for Missing Authorization or Scope"]
    RUNID["Create Run Record"]

    START --> AUTH
    AUTH -->|unclear| STOP
    AUTH -->|authorized| RUNID

    subgraph template["Template Readiness"]
        direction TB
        TEMPLATEBAKE["Ubuntu Control Template Bake or Rebuild"]
        GRAPHAPP["LangGraph App Contract"]
        TEMPLATECLEAN["Template Cleanup Gate"]
        TEMPLATEGATE{"Template Verified?"}
        TEMPLATEBAKE --> GRAPHAPP --> TEMPLATECLEAN --> TEMPLATEGATE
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
        WIKI["Local Knowledge Store"]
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
    PFGATE -->|yes| INTAKE["Project Intake"]

    subgraph mcp["Tool and Knowledge Routing"]
        direction TB
        MCP["MCP and Knowledge Resources"]
        MCPROUTER["Tool Router"]
        GHIDRATOOL["Reverse-Engineering Tools"]
        KALITOOL["Network and Web Tools"]
        WIKITOOL["Knowledge Store Tools"]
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

    INTAKE --> BUILDPLAN["Build and Deployment Plan"]
    BUILDPLAN --> SURFACE["Attack Surface Inventory"]
    SURFACE --> SRC["Source Review"]
    SURFACE --> DEPS["Dependency and Supply-Chain Review"]
    SURFACE --> CONFIG["Config and Deployment Review"]
    SURFACE --> BIN["Binary Review When Needed"]
    SURFACE --> HIST["History and Patch Review"]

    SRC --> MODEL["Threat Model and Weakness Map"]
    DEPS --> MODEL
    CONFIG --> MODEL
    BIN --> MODEL
    HIST --> MODEL

    MODEL --> TARGETBUILD["Build Target on Disposable Clone"]
    TARGETBUILD --> SNAP1["Clean Snapshot or Baseline Point"]
    SNAP1 --> BASELINE["Baseline Behavior"]
    BASELINE --> READY{"Target Ready and Reproducible?"}
    READY -->|no| ENVDEBUG["Environment Debug Loop"]
    ENVDEBUG --> TARGETBUILD
    READY -->|yes| HYP["Hypothesis Backlog"]

    HYP --> PRIORITY["Prioritize"]
    PRIORITY --> POC["Craft Minimal PoC"]
    POC --> EXEC["Execute in Lab"]
    EXEC --> IMPACTGATE{"Security Impact Proven?"}

    IMPACTGATE -->|no| REFINE["Refine or Retire"]
    REFINE --> HYP
    IMPACTGATE -->|partial| MOREVAL["More Validation"]
    MOREVAL --> EXEC
    IMPACTGATE -->|yes| REPRO["Reproducibility Pass"]

    REPRO --> CONTAINERESC{"Container Escape or Host Impact?"}
    CONTAINERESC -->|yes| HOSTPROOF["Host-Impact Proof"]
    CONTAINERESC -->|no| APPPROOF["Application Impact Proof"]

    HOSTPROOF --> ROOTCAUSE["Root Cause Analysis"]
    APPPROOF --> ROOTCAUSE
    ROOTCAUSE --> FIX["Fix and Mitigation Research"]
    FIX --> WRITE["Report Draft"]
    WRITE --> FINALGATE{"Final Quality Gate"}
    FINALGATE -->|no| HYP
    FINALGATE -->|yes| DELIVER["END: Deliverables"]

    EXEC -.-> EVIDENCE
    WRITE -.-> EVIDENCE
    WRITE -.-> WIKI

    NONBRITTLE["Non-Brittleness Requirements"]
    POLICIES["Resolved Run Policies"]
    STORAGECHECK["Storage Check Result"]

    TEMPLATEBAKE -.-> NONBRITTLE
    RUNID -.-> NONBRITTLE
    PREFLIGHT -.-> NONBRITTLE
    EXEC -.-> NONBRITTLE
    FINALGATE -.-> NONBRITTLE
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

    class AUTH,TEMPLATEGATE,PFGATE,READY,IMPACTGATE,CONTAINERESC,FINALGATE gate;
    class STOP stop;
    class PVE,UBUNTUTPL,FEDORATPL,KALIVM,EVIDSTORE,NET infra;
    class UBUNTU,LG,WIKI,GHIDRA,KALICLIENT,REPORTJSON,EVIDENCE control;
    class TARGET,APPHOST,RUNTIME,MON target;
    class KALI,KALIMCP,KALITOOLS,MCP,MCPROUTER,GHIDRATOOL,KALITOOL,WIKITOOL,RESEARCH tools;
    class BUILDPLAN,SURFACE,SRC,DEPS,CONFIG,BIN,HIST,MODEL,TARGETBUILD,SNAP1,BASELINE,ENVDEBUG analysis;
    class HYP,PRIORITY,POC,EXEC,REFINE,MOREVAL,REPRO,HOSTPROOF,APPPROOF,ROOTCAUSE exploit;
    class FIX,WRITE,DELIVER report;
    class TEMPLATEBAKE,GRAPHAPP,TEMPLATECLEAN,PREFLIGHT,PF1,PF2,PF3,PF4,PF5,REPAIR,NONBRITTLE,POLICIES,STORAGECHECK ops;
```
