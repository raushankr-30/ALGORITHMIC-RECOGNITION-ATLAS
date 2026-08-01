---
id: dna.from-sentence-to-model
kind: problem-dna
parents: [philosophy.dna.index]
related_cards: [card.observation-before-labels, card.falsification-loop]
---

# Problem DNA — From Sentence to Model

## Overview

This forensic example uses interval scheduling as a recognition exercise: the goal is to expose why endpoint order is the decisive object before a method is selected.

## Motivation

Many readers remember “sort by finishing time” without knowing which statement facts make that order defensible.

## Recognition Philosophy

The phrase “choose a maximum number of non-overlapping activities” is evidence of a compatibility relation over intervals, not a command to use greediness.

## Mental Models

Each activity is an interval; compatibility is a non-overlap relation; a solution is a compatible subset.

## Recognition Questions

- Is compatibility determined entirely by endpoints?
- Does taking an earlier finishing activity leave every later choice available?
- Can any optimal solution exchange its first choice for the earliest finish?

## Recognition Keywords

`start`, `finish`, `non-overlapping`, `maximum number`, `compatible`.

## Mathematical Interpretation

Represent activity `i` as `[s_i, f_i)`. A set is feasible when selected intervals are pairwise disjoint. The earliest-finish exchange claim is the central theorem.

## Visual Intuition

```text
earlier finish leaves a larger suffix of time available
```

## ASCII Diagrams

```text
A: [---]
B: [-----]
          C: [--]

Choosing A rather than B cannot block C when A finishes no later than B.
```

## Mermaid Diagrams

```mermaid
flowchart TD
  W[Non-overlap wording] --> I[Intervals]
  I --> E[Earliest endpoint candidate]
  E --> X[Exchange claim]
  X --> G[Greedy consequence]
```

## Flowcharts

Extract endpoints → sort candidates by finish time → test exchange → select the first compatible interval only after the exchange theorem is established.

## Decision Trees

```text
Does an earlier finish preserve all later compatibility?
├─ yes → exchange-based greedy is plausible
└─ no  → seek weighted or global structure
```

## Recognition Examples

The same evidence appears in CSES *Movie Festival*, LeetCode 435 *Non-overlapping Intervals*, AtCoder ABC 103 D, and many ICPC scheduling tasks.

## Counterexamples

With interval weights, earliest finish need not maximize total value; the same surface object now has a different objective and requires a different consequence.

## Common Mistakes

- Confusing maximum count with maximum total weight.
- Using closed intervals when the statement permits endpoint touching.
- Claiming earliest start is equivalent to earliest finish.

## Transformation Patterns

Narrative appointments become half-open intervals. “Can attend both” becomes endpoint compatibility. “Maximum number” becomes cardinality optimization.

## Proof Patterns

Let `A` be an earliest-finishing interval and `O` an optimal solution whose first interval is `B`. Since `f_A ≤ f_B`, replacing `B` with `A` preserves compatibility with every later interval of `O`. Thus an optimum begins with `A`; recurse on the remaining suffix.

## Algorithms Emerging

Sort by finish time and greedily keep each interval whose start is at least the finish of the last chosen interval.

## Data Structures Emerging

For the static unweighted case, a sorted array and one boundary variable suffice. Dynamic variants require a different model before selecting a structure.

## Recognition Cards

[Observation Before Labels](../cards/01-observation-before-labels.md) identifies endpoint evidence; [Falsification Loop](../cards/02-falsification-loop.md) rejects the weighted overgeneralization.

## Problem DNA

This page is the phase’s canonical DNA example.

## Comparison Tables

| Variant | Objective | Recognition consequence |
|---|---|---|
| Unweighted | maximum count | exchange greedy |
| Weighted | maximum value | ordered optimization state |
| Online | irrevocable choice | adversarial/competitive model |

## Connections

This links [Observation](../01-observation-before-search.md), [Recognition Loop](../04-the-recognition-loop.md), and later interval-structure chapters.

## Practice Problems

**Easy:** LeetCode 252 *Meeting Rooms*; CSES *Movie Festival*.  
**Medium:** LeetCode 435; Codeforces 1029C; AtCoder ABC 103 D.  
**Advanced:** weighted interval scheduling variants from ICPC regional archives.

## Exercises

1. Prove why earliest start fails.
2. Construct the smallest weighted counterexample.
3. State the exact endpoint convention required by a given problem.

## Summary

The greedy algorithm is not the lesson. The lesson is that endpoint order plus an exchange argument makes greediness inevitable for the unweighted objective.

## Further Reading

[The Recognition Loop](../04-the-recognition-loop.md) · [Anti-Patterns](../05-anti-patterns.md)

## Navigation

**Parent:** [Problem DNA](README.md) · **Related cards:** [Observation](../cards/01-observation-before-labels.md), [Falsification](../cards/02-falsification-loop.md) · **Next phase:** `01. Foundations`
