---
id: engine.hypothesis-generation
kind: chapter
parents: [recognition-engine.index]
children: [card.hypothesis-ledger]
siblings: [engine.signal-inventory, engine.falsification]
---

# Hypothesis Generation

## Overview

Generate a small, explicit set of mathematical models that could explain the signal inventory.

## Motivation

One idea creates anchoring. Two or three competing models make assumptions visible.

## Recognition Philosophy

Hypotheses describe objects and properties, not algorithms.

## Mental Models

Keep a ledger: model, supporting signals, required theorem, rejection test, status.

## Recognition Questions

- Is this a relation, order, decomposition, state process, or counting object?
- Which signal supports it?
- What clause would it fail to explain?

## Recognition Keywords

`graph`, `interval`, `order`, `state`, `component`, `residue`, `matching`.

## Mathematical Interpretation

A hypothesis is a proposed representation homomorphism from statement rules into a simpler object with preserved feasibility and objective.

## Visual Intuition

```text
same clues → interval model | graph model | ordered-state model
```

## ASCII Diagrams

```text
“non-overlap” + endpoints → intervals
“compatible pairs” + arbitrary relation → graph
“after updates” + aggregate → maintained state
```

## Mermaid Diagrams

```mermaid
flowchart TD
  I[Signal inventory] --> H1[Relation model]
  I --> H2[Order model]
  I --> H3[State model]
  H1 --> T[Test]
  H2 --> T
  H3 --> T
```

## Flowcharts

For each model, write one required property. A model with no testable property is a label, not a hypothesis.

## Decision Trees

```text
Do objects interact pairwise?
├─ yes → test a relation model
└─ no  → test order, aggregate, or state models
```

## Recognition Examples

Intervals with non-overlap could be a compatibility graph, but endpoint order often supplies stronger information than arbitrary adjacency.

## Counterexamples

“Two dimensions” does not automatically produce a geometric model; the coordinates may merely index a grid state.

## Common Mistakes

- Listing algorithms instead of models.
- Keeping models that explain no unique signal.
- Generating so many hypotheses that none is tested.

## Transformation Patterns

Map entities to vertices, intervals, residues, states, or ordered keys; then write what is preserved by the map.

## Proof Patterns

The model must admit an equivalence proof or a sufficient relaxation proof, depending on the problem.

## Algorithms Emerging

Hypotheses only nominate families of methods after their required properties are tested.

## Data Structures Emerging

Candidate representations reveal needed access patterns but do not commit to one implementation.

## Recognition Cards

[Hypothesis Ledger](cards/02-hypothesis-ledger.md).

## Problem DNA

[Range Query: Static or Dynamic?](problem-dna/01-range-query-static-or-dynamic.md).

## Comparison Tables

| Model | Strong evidence | Required test |
|---|---|---|
| Interval | endpoints decide compatibility | order preserves feasibility |
| Graph | arbitrary pair relation | adjacency captures all conflicts |
| State process | operations alter answers | transition summary exists |

## Connections

Proceed to [Falsification](02-falsification.md); revisit [Signal Inventory](00-signal-inventory.md) when every model fails.

## Practice Problems

LeetCode 721; Codeforces 545E; CSES *Room Allocation*; AtCoder ABC 218 F; ICPC compatibility and scheduling tasks.

## Exercises

Generate three models for a scheduling statement, then name the signal that makes one model stronger than the others.

## Summary

Model diversity is useful only when each model carries an explicit burden of proof.

## Further Reading

[Falsification](02-falsification.md) · [Hypothesis Ledger Card](cards/02-hypothesis-ledger.md)

## Navigation

**Parent:** [Recognition Engine](README.md) · **Previous:** [Signal Inventory](00-signal-inventory.md) · **Next:** [Falsification](02-falsification.md)
