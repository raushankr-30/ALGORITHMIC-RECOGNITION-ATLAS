---
id: dna.range-query-static-or-dynamic
kind: problem-dna
parents: [engine.dna.index]
related_cards: [card.signal-inventory, card.hypothesis-ledger, card.falsification-budget]
---

# Problem DNA — Range Query: Static or Dynamic?

## Overview

This DNA isolates one decisive recognition distinction: whether a range aggregate is queried over fixed data or must reflect prior updates.

## Motivation

The phrase “range sum” tempts a data-structure label. The timing and update clauses determine the actual model.

## Recognition Philosophy

The query type is not enough. Information flow—whether past mutations alter future answers—is the structural signal.

## Mental Models

Static model: one immutable sequence and many queries. Dynamic model: a sequence state transformed by updates between queries.

## Recognition Questions

- Are values ever modified?
- Must a query observe every prior modification?
- Is the aggregate composable over adjacent segments?

## Recognition Keywords

`update`, `set`, `add`, `after each query`, `online`, `sum`, `range`.

## Mathematical Interpretation

For a static array, `sum(l,r)=P[r]-P[l-1]` where `P` is a fixed prefix aggregate. For a dynamic array, a representation must support a sequence of state transitions and range aggregates.

## Visual Intuition

```text
static:  a ──► fixed prefix table ──► answers
dynamic: a0 → a1 → a2 → ...       ──► time-indexed answers
```

## ASCII Diagrams

```text
static:  [2 5 1 4]  query(2,4) = 10
dynamic: set(3,7) → [2 5 7 4] → query(2,4) = 16
```

## Mermaid Diagrams

```mermaid
flowchart TD
  Q[Range aggregate] --> U{Updates before answers?}
  U -->|no| P[Fixed prefix representation]
  U -->|yes| M[Maintained aggregate representation]
  M --> C[Prove composability and update effect]
```

## Flowcharts

Inventory timing first. If no operation changes values, test a fixed aggregate identity. If updates occur, test whether the aggregate can be maintained over a partitioned representation.

## Decision Trees

```text
Must answer reflect prior update?
├─ no → static/offline model may be sufficient
└─ yes → mutable online state is required
```

## Recognition Examples

LeetCode 303 and CSES *Static Range Sum Queries* expose the static branch. LeetCode 307 and CSES *Dynamic Range Sum Queries* expose the dynamic branch.

## Counterexamples

Using a fixed prefix table after a point update returns stale values. This is not a performance issue; it rejects the static representation.

## Common Mistakes

- Seeing “range sum” and selecting a segment tree before recording updates.
- Using prefix sums for mutable state without accounting for rebuild cost.
- Ignoring whether answers may be reordered offline.

## Transformation Patterns

Convert each operation into a state transition. Convert a range query into a composable aggregate over a partition of the sequence.

## Proof Patterns

Static: prove prefix subtraction identity. Dynamic: prove that each maintained node equals the aggregate of its represented interval and that updates preserve this invariant.

## Algorithms Emerging

Static aggregation exposes preprocessing plus constant-time answers. Dynamic aggregation exposes maintained range aggregation; the exact implementation follows constraints and operation type.

## Data Structures Emerging

Immutable prefix array for static sums. A mutable aggregate tree or equivalent structure for online updates, only after the maintenance invariant is specified.

## Recognition Cards

[Signal Inventory](../cards/01-signal-inventory.md) captures timing; [Hypothesis Ledger](../cards/02-hypothesis-ledger.md) distinguishes models; [Falsification Budget](../cards/03-falsification-budget.md) uses stale-prefix input as the rejection test.

## Problem DNA

This page is the canonical phase example for operation-driven model selection.

## Comparison Tables

| Property | Static | Dynamic |
|---|---|---|
| State | fixed | mutable over time |
| Core proof | prefix identity | maintenance invariant |
| Representation | one prefix table | maintained partition aggregate |

## Connections

[Signal Inventory](../00-signal-inventory.md) → [Hypothesis Generation](../01-hypothesis-generation.md) → [Model Selection](../03-model-selection.md).

## Practice Problems

**Easy:** LeetCode 303; CSES *Static Range Sum Queries*.  
**Medium:** LeetCode 307; CSES *Dynamic Range Sum Queries*; AtCoder ABC 253 F.  
**Advanced:** Codeforces 86D; ICPC regional mixed update/query tasks.

## Exercises

1. Identify an aggregate that cannot be recovered by prefix subtraction.
2. Give an update sequence that falsifies a static representation.
3. State the invariant for a maintained range aggregate.

## Summary

“Range query” is surface language. Update semantics and answer timing determine whether the hidden object is fixed information or evolving state.

## Further Reading

[Falsification Protocol](../02-falsification.md) · [Time Control](../04-time-control.md)

## Navigation

**Parent:** [Problem DNA](README.md) · **Related cards:** [Inventory](../cards/01-signal-inventory.md), [Ledger](../cards/02-hypothesis-ledger.md), [Falsification](../cards/03-falsification-budget.md) · **Next phase:** `02. Mathematical Structures`
