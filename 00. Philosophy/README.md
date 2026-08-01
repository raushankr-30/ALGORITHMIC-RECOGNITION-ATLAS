---
id: philosophy.index
kind: landing-page
parents: [atlas.root]
children: [philosophy.manifesto, philosophy.observe, philosophy.loop, philosophy.anti-patterns, philosophy.cheat-sheet]
siblings: [foundations.index]
---

# Phase 0 — Philosophy

> **Recognition precedes selection.** This phase builds the habit of identifying the mathematical object hidden in a problem statement before naming an algorithm.

## Overview

The Atlas begins with epistemology: what a solver is entitled to infer from a statement, what still needs testing, and when an algorithm is merely a consequence of a stronger model.

## Motivation

Memorized techniques fail on unfamiliar wording. A structural model survives wording, platform, and implementation language.

## Recognition Philosophy

Treat every statement as evidence about an unseen object. Ask what must be true, not which familiar label appears first.

## Mental Models

| Model | Use |
|---|---|
| Detective | Gather clues before accusing a structure. |
| Scientist | State a model, then try to break it. |
| Cartographer | Draw relations before traversing them. |

## Recognition Questions

1. What changes and what is preserved?
2. Which quantities are bounded, ordered, or unique?
3. What is the smallest exact model that explains every clause?

## Recognition Keywords

`preserve`, `minimum`, `exactly once`, `contiguous`, `independent`, `replace`, `for every`, `at most`.

## Mathematical Interpretation

Problem language specifies a set of admissible states and a target predicate. Solving begins by compressing that specification into structure.

## Visual Intuition

```text
statement ──► evidence ──► model ──► proof obligation ──► method
             do not skip this edge
```

## ASCII Diagrams

```text
Words:      “choose disjoint pairs”
Object:     matching candidate
Question:   does every condition respect matching structure?
```

## Mermaid Diagrams

```mermaid
flowchart LR
  S[Statement] --> E[Evidence inventory]
  E --> H[Structural hypothesis]
  H --> F{Falsified?}
  F -- yes --> E
  F -- no --> P[Proof route]
  P --> A[Algorithm]
```

## Flowcharts

Use the loop above whenever a technique comes to mind before the object is clear: return to evidence and name the assumption that suggested it.

## Decision Trees

```text
Can you name an invariant? ─ yes → test it on examples
                         └ no  → list changes, bounds, and symmetries
```

## Recognition Examples

“A segment may be reversed once” is first evidence of an equivalence relation induced by reversal; it is not yet evidence for a particular sorting algorithm.

## Counterexamples

“Sorted” does not automatically imply two pointers. If choices are global or deletion changes feasibility, order alone is insufficient.

## Common Mistakes

- Searching a mental algorithm catalog before recording facts.
- Treating sample behavior as a proof of the intended model.
- Calling an observation an invariant before checking all operations.

## Transformation Patterns

Translate prose into sets, relations, orders, graphs, intervals, or state transitions. Retain only distinctions that affect feasibility or value.

## Proof Patterns

Each hypothesis must produce a proof obligation: preservation, exchange, reachability, counting, or contradiction.

## Algorithms Emerging

Algorithms are deferred until the model explains the constraints. A tree model may later expose traversal; an interval model may expose sweep order.

## Data Structures Emerging

Data structures represent the chosen model: adjacency lists for relations, prefix aggregates for cumulative quantities, ordered sets for active boundaries.

## Recognition Cards

Read [Observation Before Labels](cards/01-observation-before-labels.md) and [Falsification Loop](cards/02-falsification-loop.md).

## Problem DNA

Read [From Sentence to Model](problem-dna/01-from-sentence-to-model.md).

## Comparison Tables

| Weak question | Strong question |
|---|---|
| “Is this DP?” | “What state distinction cannot be discarded?” |
| “Can I use greedy?” | “What exchange preserves feasibility?” |

## Connections

This phase feeds [The Recognition Loop](04-the-recognition-loop.md) and the next phase, `01. Foundations`.

## Practice Problems

Classify, without solving: LeetCode 56 *Merge Intervals*; Codeforces 1154E *Two Teams*; CSES *Restaurant Customers*; AtCoder ABC 256 D *Union of Interval*.

## Exercises

For each listed problem, write three observations, one candidate object, and one falsification test before reading an editorial.

## Summary

Recognition is disciplined model selection. The algorithm is downstream.

## Further Reading

[Manifesto](00-the-atlas-manifesto.md) · [Observation Before Search](01-observation-before-search.md) · [Recognition Loop](04-the-recognition-loop.md)

## Navigation

**Parent:** Atlas root · **Children:** all phase pages · **Next:** [Manifesto](00-the-atlas-manifesto.md) · **Sibling phase:** `01. Foundations`
