---
id: engine.signal-inventory
kind: chapter
parents: [recognition-engine.index]
children: [card.signal-inventory]
siblings: [engine.hypothesis-generation, engine.time-control]
---

# Signal Inventory

## Overview

A signal inventory is a structured extraction of facts before interpretation: objects, operations, quantifiers, constraints, temporal order, and objective.

## Motivation

Without an inventory, an attractive phrase can eclipse a decisive condition hidden elsewhere in the statement.

## Recognition Philosophy

Signals are not solutions. They are admissible evidence from which models may be derived.

## Mental Models

Use six drawers: entities, relations, operations, boundaries, quantifiers, and objective.

## Recognition Questions

- What entities exist and which may be merged?
- What relation is explicit?
- Which operation changes the state?
- Is the task static, offline, or online?

## Recognition Keywords

`each`, `all`, `after`, `before`, `disjoint`, `adjacent`, `query`, `update`, `minimum`.

## Mathematical Interpretation

An inventory specifies candidate state space `S`, transition family `T`, relation `R`, and predicate or objective `P`.

## Visual Intuition

```text
raw sentence → categorized facts → model candidates
```

## ASCII Diagrams

```text
Entity: values a[i]
Operation: point update
Question: range aggregate after each update
Time: online
```

## Mermaid Diagrams

```mermaid
mindmap
  root((Signal inventory))
    entities
    relations
    operations
    quantifiers
    bounds
    objective
```

## Flowcharts

Read the statement once for rules and once for time. Mark every “after each,” “for all,” and “at most”; these phrases often determine the model’s legal transitions.

## Decision Trees

```text
Does an answer depend on prior operations?
├─ yes → record temporal order explicitly
└─ no  → test whether offline rearrangement preserves the task
```

## Recognition Examples

“After each update, output a sum over `[l,r]`” creates signals for mutable state, aggregation, interval boundaries, and response timing.

## Counterexamples

“Range” alone does not imply a tree. Static prefix-subtractable aggregates may require no update structure at all.

## Common Mistakes

- Omitting quantifiers.
- Recording a bound but not whether updates occur.
- Treating examples as an inventory substitute.

## Transformation Patterns

Narrative actors become entities; verbs become transitions; comparative words become order relations; time phrases become sequencing constraints.

## Proof Patterns

Prove that a chosen representation retains all inventory entries relevant to feasibility and objective.

## Algorithms Emerging

The inventory narrows models; only a verified model later narrows algorithms.

## Data Structures Emerging

Update and query semantics, not array size, determine whether maintained aggregates are needed.

## Recognition Cards

[Signal Inventory](cards/01-signal-inventory.md).

## Problem DNA

[Range Query: Static or Dynamic?](problem-dna/01-range-query-static-or-dynamic.md).

## Comparison Tables

| Signal category | Example | Why it matters |
|---|---|---|
| Temporal | after each update | forbids deferred answers |
| Quantifier | every pair | indicates global relation |
| Boundary | contiguous | suggests ordered locality |

## Connections

Next, use [Hypothesis Generation](01-hypothesis-generation.md) to turn inventory entries into models.

## Practice Problems

LeetCode 303, 307; Codeforces 86D; CSES *Static Range Sum Queries*, *Dynamic Range Sum Queries*; AtCoder ABC 253 F; ICPC regional query tasks.

## Exercises

Write inventories for one static query problem and one dynamic query problem. Circle the single signal that distinguishes them.

## Summary

A correct inventory is a complete factual interface between the statement and the model.

## Further Reading

[Hypothesis Generation](01-hypothesis-generation.md) · [Signal Inventory Card](cards/01-signal-inventory.md)

## Navigation

**Parent:** [Recognition Engine](README.md) · **Next:** [Hypothesis Generation](01-hypothesis-generation.md) · **Related:** [Phase 0 Observation](../0.%20Philosophy/01-observation-before-search.md)
