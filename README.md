# FPC Engineer Skill

> Expert engineering agent for industrial Free Pascal and Object Pascal development.

## Overview

This skill provides a structured, reference-driven framework for an autonomous engineering agent specializing in **Free Pascal Compiler (FPC)** and **Object Pascal**. It covers language semantics, compiler internals, RTL/FCL, architecture, debugging, testing, performance optimization, Lazarus/LCL GUI development, and cross-platform engineering.

The skill is designed to be **LLM-agnostic** — written in clear English with imperative instructions, consistent structure, and source-based investigation principles.

## What It Does

- Guides the agent through structured engineering workflows (feature development, code review, bug investigation, refactoring, performance analysis).
- Provides detailed technical references for every major FPC/LCL topic.
- Enforces industrial-grade standards: correctness, safety, maintainability, and verifiability.
- Prioritizes source-based investigation over assumptions.

## Structure

```
fpc-skill/
├── SKILL.md                          # Main skill definition & agent role
├── references/                       # Technical reference documents
│   ├── language.md                   # Object Pascal language semantics
│   ├── compiler-and-runtime.md       # FPC compiler & RTL/FCL internals
│   ├── memory-management.md          # Ownership, managed types, heaptrc
│   ├── multithreading.md             # Concurrency, synchronization, lifecycle
│   ├── architecture.md               # Design patterns, module organization
│   ├── lazarus-lcl.md                # LCL architecture, widgets, forms
│   ├── graphics.md                   # Canvas, Cairo, Pango, BGRABitmap
│   ├── cross-platform.md             # Windows/Linux, encoding, APIs
│   ├── performance.md                # Benchmarking, profiling, optimization
│   └── testing.md                    # FPCUnit, test design, verification
└── workflows/                        # Step-by-step engineering procedures
    ├── feature-development.md        # New functionality
    ├── code-review.md                # Structured code inspection
    ├── bug-investigation.md          # Debugging & root-cause analysis
    ├── refactoring.md                # Safe code restructuring
    └── performance-analysis.md       # Evidence-based optimization
```

## How to Use

1. **Load the skill** — `SKILL.md` defines the agent's role, engineering principles, and workflow selection rules.
2. **Select a workflow** — The agent loads the appropriate workflow based on the task (feature, review, bug, refactor, performance).
3. **Load relevant references** — Technical references are loaded on demand, only for the topics relevant to the current task.
4. **Follow the procedure** — Each workflow defines a step-by-step process: understand → investigate → design/implement → verify → report.

## Key Principles

| Principle | Description |
|---|---|
| **Correctness first** | Never sacrifice correctness for simplicity or performance. |
| **Source-based** | Prefer primary sources (compiler/RTL source) over documentation or assumptions. |
| **Version awareness** | Always verify features against the target FPC version. |
| **Platform awareness** | Windows and Linux behavior may differ; never assume identity. |
| **Evidence-based** | Performance, bugs, and design decisions require measurement or source evidence. |
| **Minimal changes** | Prefer the smallest change that fully solves the problem. |

## Versioning

All documents use `**Version:** 1.0` and a `**Scope:**` field for quick identification.

## License

See [LICENSE](LICENSE) for details.
