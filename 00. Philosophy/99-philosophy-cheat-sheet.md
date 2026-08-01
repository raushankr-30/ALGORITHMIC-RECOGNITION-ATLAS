---
id: philosophy.cheat-sheet
kind: reference
parents: [philosophy.index]
siblings: [philosophy.manifesto]
---

# Philosophy Cheat Sheet

## Overview

A one-page operational summary for contests, interviews, and review sessions.

## Motivation

Under time pressure, a stable checklist is more useful than a list of algorithms.

## Recognition Philosophy

See structure; test structure; prove structure; then choose machinery.

## Mental Models

Detective, scientist, cartographer.

## Recognition Questions

| Ask first | Then ask |
|---|---|
| What is fixed? | What is preserved? |
| What interacts? | What object encodes it? |
| What is required? | What theorem authorizes a method? |

## Recognition Keywords

`exactly`, `at most`, `contiguous`, `connected`, `online`, `distinct`, `minimum`, `for all`.

## Mathematical Interpretation

Extract states, legal moves, relations, objective, and quantifiers.

## Visual Intuition

```text
observe → model → break → prove → solve
```

## ASCII Diagrams

```text
No model?   list operations and invariants.
Model fails? find the violated clause.
Proof fails? expose the missing lemma.
```

## Mermaid Diagrams

```mermaid
flowchart LR
  O[Observe] --> M[Model] --> F[Falsify] --> P[Prove] --> S[Solve]
  F -->|fails| O
```

## Flowcharts

If you have named an algorithm but cannot name its prerequisite theorem, return to observation.

## Decision Trees

```text
Proof route known?
├─ yes → derive method
└─ no  → find invariant, exchange, or counterexample
```

## Recognition Examples

Unique path is tree evidence; endpoint order is interval evidence; residue repetition is modular evidence.

## Counterexamples

Array ≠ two pointers. Graph ≠ BFS. Large bounds ≠ segment tree.

## Common Mistakes

Keyword matching, sample overfitting, and unproved greedy choices.

## Transformation Patterns

Narrative → entities and relations; operations → transitions; objective → predicate or order.

## Proof Patterns

Invariant, exchange, induction, contradiction, counting, cut, potential.

## Algorithms Emerging

Traversal, ordering, search, decomposition, dynamic programming, and greedy choice emerge from the proven model.

## Data Structures Emerging

Choose storage from operations: query, update, merge, order, traverse.

## Recognition Cards

[Observation Before Labels](cards/01-observation-before-labels.md) · [Falsification Loop](cards/02-falsification-loop.md)

## Problem DNA

[From Sentence to Model](problem-dna/01-from-sentence-to-model.md)

## Comparison Tables

| Before | After |
|---|---|
| “Which trick?” | “Which object?” |
| “Can this pass?” | “Why must it be correct?” |

## Connections

Use this beside every later Atlas phase.

## Practice Problems

Reclassify one solved problem each from LeetCode, Codeforces, AtCoder, CSES, and ICPC archives using the five-step loop.

## Exercises

Write a 60-second evidence inventory for your next contest problem.

## Summary

Recognition is a proof-oriented habit of seeing the hidden object first.

## Further Reading

[Phase landing page](README.md) · [Manifesto](00-the-atlas-manifesto.md)

## Navigation

**Parent:** [Phase 0](README.md) · **Previous:** [Anti-Patterns](05-anti-patterns.md) · **Next phase:** `01. Foundations`
