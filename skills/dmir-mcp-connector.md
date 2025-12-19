# Skill: DMIR-MCP-Connector

## Overview

Tích hợp MCP (Model Context Protocol) servers với D-M-I-R analysis system.

## Installed MCP Servers (7 Total)

| MCP Server | Type | D-M-I-R Application |
|------------|------|---------------------|
| **Brave Search** | External | Industry research, benchmarks |
| **Airtable** | Database | Track projects, metrics, lessons |
| **GitHub** | Repository | Version control, issues |
| **Memory** | Persistent | Cross-project learnings |
| **Filesystem** | Local | Shared-context files |
| **Sequential-thinking** | Reasoning | Multi-step analysis |
| **Obsidian** | Visualization | Graph view, CLDs |

## MCP Phase Matrix

```
            │Brave│Airtable│GitHub│Memory│FS │Seq-T│Obsidian│
────────────┼─────┼────────┼──────┼──────┼───┼─────┼────────┤
Step 0      │ ★★★ │   ★    │  ★   │  ★★  │ ★ │ ★★  │   ★    │
D Phase     │ ★★  │   ★★   │  ★   │  ★★★ │★★ │ ★★★ │  ★★★   │
M Phase     │ ★★  │   ★★★  │  ★   │  ★★  │★★ │ ★★★ │  ★★★   │
I Phase     │ ★★  │   ★★★  │  ★★  │  ★★  │★★ │ ★★  │   ★★   │
R Phase     │ ★   │   ★★   │  ★★★ │  ★★★ │★★ │ ★★  │  ★★★   │

★★★ = Primary    ★★ = Secondary    ★ = Support
```

## Integrated Workflow

```
STEP 0: INITIALIZATION
├── Memory: Load user context, past learnings
├── Airtable: Create project record
├── Brave: External research
└── Filesystem: Initialize shared-context files

STEP 1: D PHASE
├── Sequential-thinking: EC analysis, archetype matching
├── Brave: Industry examples
├── Memory: Recall similar patterns
├── Airtable: Log archetype observation
└── Filesystem: Update current-analysis.md

STEP 2: M PHASE
├── Sequential-thinking: Constraint identification
├── Brave: Benchmark data
├── Airtable: Create metrics records
└── Filesystem: Update system-model.md

STEP 3: I PHASE
├── Sequential-thinking: Leverage cascade design
├── Brave: Case studies
├── Airtable: Log interventions
├── GitHub: Create issues for actions
└── Filesystem: Update intervention-log.md

STEP 4: R PHASE
├── Sequential-thinking: Paradigm challenge
├── Memory: Store new insights
├── Airtable: Log lessons learned
├── GitHub: Commit analysis, tag release
└── Filesystem: Update lessons-learned.md
```

## Quick Reference Commands

| Command | MCP Server | Action |
|---------|------------|--------|
| `/research [topic]` | Brave | External research |
| `/track [project]` | Airtable | Create/update project |
| `/recall [pattern]` | Memory | Get past learnings |
| `/think [problem]` | Sequential | Step-by-step analysis |
| `/commit` | GitHub | Version control |
| `/graph` | Obsidian | Visualize system |
