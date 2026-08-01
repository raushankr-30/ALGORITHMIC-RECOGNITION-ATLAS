---
id: engine.cheat-sheet
kind: reference
parents: [recognition-engine.index]
---

# Recognition Engine Cheat Sheet

## Overview

A contest-ready protocol for moving from statement to proof-ready model.

## Motivation

The checklist protects recognition quality when time is scarce.

## Recognition Philosophy

Signals first; methods last.

## Mental Models

Sensor → modeler → adversary → prover.

## Recognition Questions

What is explicit? What changes? What object explains it? What breaks it? What proves it?

## Recognition Keywords

`operation`, `quantifier`, `relation`, `state`, `counterexample`, `certificate`.

## Mathematical Interpretation

Extract `S`, `T`, `R`, and `P`: states, transitions, relations, and predicate/objective.

## Visual Intuition

```text
inventory → ledger → adversary → contract → consequence
```

## ASCII Diagrams

```text
1 min facts | 3 min models | 5 min proof route or pivot
```

## Mermaid Diagrams

```mermaid
flowchart LR
  I[Inventory] --> H[Hypotheses] --> F[Falsify] --> M[Model] --> P[Proof]
```

## Flowcharts

If you cannot name the theorem needed by your method, return to the inventory.

## Decision Trees

```text
Model survives a hostile case?
├─ yes → prove it
└─ no  → record failure and replace it
```

## Recognition Examples

Static range sum: aggregation plus no updates; dynamic range sum: same aggregate plus mutable, online state.

## Counterexamples

Large `n` alone does not specify a model or structure.

## Common Mistakes

Keyword matching, untested hypotheses, and proofless commitment.

## Transformation Patterns

Story → entities/relations; verbs → transitions; timing → information constraints.

## Proof Patterns

Invariant, exchange, induction, cut, bijection, potential.

## Algorithms Emerging

Derive, do not guess.

## Data Structures Emerging

Match exact operations, not fashionable tools.

## Recognition Cards

[Signal Inventory](cards/01-signal-inventory.md) · [Hypothesis Ledger](cards/02-hypothesis-ledger.md) · [Falsification Budget](cards/03-falsification-budget.md)

## Problem DNA

[Range Query: Static or Dynamic?](problem-dna/01-range-query-static-or-dynamic.md)

## Comparison Tables

| Stage | Output |
|---|---|
| Inventory | facts |
| Ledger | models + tests |
| Selection | model contract |

## Connections

Use alongside Phase 0 philosophy and every later structure phase.

## Practice Problems

Perform a five-minute engine run before solving one problem from each platform.

## Exercises

Write your own model-contract template from memory.

## Summary

Observe, hypothesize, falsify, prove, then derive.

## Further Reading

[Phase landing page](README.md) · [Model Selection](03-model-selection.md)

## Navigation

**Parent:** [Recognition Engine](README.md) · **Previous:** [Time Control](04-time-control.md) · **Next phase:** `02. Mathematical Structures`
