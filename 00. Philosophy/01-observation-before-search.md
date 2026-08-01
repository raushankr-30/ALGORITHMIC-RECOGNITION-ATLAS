---
id: philosophy.observe
kind: chapter
parents: [philosophy.index, philosophy.manifesto]
children: [philosophy.evidence]
siblings: [philosophy.loop]
---

# Observation Before Search

## Overview

Observation is the deliberate extraction of constraints, relations, operations, and asymmetries before a solution search begins.

## Motivation

Premature search turns one clue into a commitment. Observation keeps competing models alive until evidence distinguishes them.

## Recognition Philosophy

Record facts in statement language first; interpret them second. This prevents a favorite technique from rewriting the evidence.

## Mental Models

Use a laboratory notebook: facts are separate from hypotheses, and hypotheses are separate from conclusions.

## Recognition Questions

- What can change?
- What cannot change?
- Which entities interact directly?
- Which constraints are local, global, or temporal?

## Recognition Keywords

`after each query`, `adjacent`, `all pairs`, `non-overlapping`, `exactly k`, `online`, `static`.

## Mathematical Interpretation

Observations define candidate predicates over states. An invariant is not a guess; it is a predicate preserved by every legal operation.

## Visual Intuition

```text
fact: “only adjacent swaps” → relation: local transpositions → test: which quantities change predictably?
```

## ASCII Diagrams

```text
Facts       Hypotheses             Excluded
adjacent    permutation process    arbitrary reorder
one swap    local inversion delta  global sort in one move
```

## Mermaid Diagrams

```mermaid
flowchart TD
  F[Literal facts] --> G[Group by: operations, bounds, relations]
  G --> H[Candidate structures]
  H --> T[Test against every clause]
```

## Flowcharts

Read constraints twice: once for size and once for semantics. A small bound may permit brute force, but it may also reveal the intended state dimension.

## Decision Trees

```text
Is an operation specified?
├─ yes → ask what it preserves and what it changes
└─ no  → ask what a valid final object must satisfy
```

## Recognition Examples

“Queries arrive online” is evidence that future information cannot influence earlier answers; it changes the admissible model, not merely runtime.

## Counterexamples

Large `n` is not evidence for a single technique. It eliminates some complexities but does not prove a data-structure choice.

## Common Mistakes

- Combining a fact with an inference in one note.
- Ignoring negative constraints such as “cannot reuse.”
- Reading examples as the whole specification.

## Transformation Patterns

Sort observations into operation, object, objective, boundary, and quantifier. Convert each category into a mathematical statement.

## Proof Patterns

For each asserted invariant, verify the base state and every legal transition.

## Algorithms Emerging

Only tested observations may nominate search, greediness, decomposition, or dynamic state.

## Data Structures Emerging

Repeated local updates may nominate an aggregate structure; static global relations may nominate preprocessing. The evidence comes first.

## Recognition Cards

[Observation Before Labels](cards/01-observation-before-labels.md).

## Problem DNA

[From Sentence to Model](problem-dna/01-from-sentence-to-model.md).

## Comparison Tables

| Statement fact | Premature label | Better observation |
|---|---|---|
| intervals | “use sweep line” | endpoints induce an order |
| tree | “use DFS” | unique simple path exists |

## Connections

[Evidence Hierarchy](02-evidence-hierarchy.md) ranks observations; [Recognition Loop](04-the-recognition-loop.md) turns them into decisions.

## Practice Problems

LeetCode 238 *Product of Array Except Self*; Codeforces 339D *Xenia and Bit Operations*; CSES *Static Range Sum Queries*; AtCoder ABC 212 D *Querying Multiset*.

## Exercises

Choose one problem and create a five-column evidence table: literal fact, mathematical form, possible model, test, status.

## Summary

Observation is not passive reading. It is the first proof-producing act.

## Further Reading

[Evidence Hierarchy](02-evidence-hierarchy.md) · [Falsification Loop](cards/02-falsification-loop.md)

## Navigation

**Parent:** [Phase 0](README.md) · **Previous:** [Manifesto](00-the-atlas-manifesto.md) · **Next:** [Evidence Hierarchy](02-evidence-hierarchy.md)
