---
id: card.falsification-budget
kind: recognition-card
parents: [engine.cards.index, engine.falsification]
siblings: [card.hypothesis-ledger]
---

# Card — Falsification Budget

## Overview

Spend a fixed short interval trying to break a model before investing in implementation.

## Motivation

Counterexamples are cheaper than rewrites.

## Recognition Philosophy

An unchallenged model is unfinished work.

## Mental Models

Test empty, singleton, tie, duplicate, boundary, crossing, and reversal cases.

## Recognition Questions

What consequence must hold? What is its smallest hostile instance?

## Recognition Keywords

`boundary`, `tie`, `duplicate`, `crossing`, `witness`.

## Mathematical Interpretation

One legal contradiction rejects a universal model claim.

## Visual Intuition

```text
claim → adversary → reject / prove
```

## ASCII Diagrams

```text
monotone? test x < y with feasible(x), infeasible(y)
```

## Mermaid Diagrams

```mermaid
flowchart LR
  H[Hypothesis] --> A[Adversary] --> R[Reject or prove]
```

## Flowcharts

Time-box adversarial construction before coding.

## Decision Trees

```text
Contradiction? yes → log and replace; no → choose certificate
```

## Recognition Examples

Weighted intervals falsify earliest-finish as a universal value maximizer.

## Counterexamples

Random tests may miss every boundary.

## Common Mistakes

Patching a rejected hypothesis instead of restating it.

## Transformation Patterns

Write a method as a theorem-shaped implication.

## Proof Patterns

Survival demands a universal proof.

## Algorithms Emerging

Only after the necessary property survives.

## Data Structures Emerging

Only after summaries survive update tests.

## Recognition Cards

[Signal Inventory](01-signal-inventory.md) · [Hypothesis Ledger](02-hypothesis-ledger.md)

## Problem DNA

[Range Query DNA](../problem-dna/01-range-query-static-or-dynamic.md).

## Comparison Tables

| Test family | Exposes |
|---|---|
| tie | unstable choice |
| update | insufficient summary |

## Connections

[Falsification Protocol](../02-falsification.md).

## Practice Problems

LeetCode 875; CSES *Array Division*; AtCoder ABC 174 E.

## Exercises

Give one hostile input for a greedy hypothesis.

## Summary

Break the model before the model breaks your submission.

## Further Reading

[Model Selection](../03-model-selection.md).

## Navigation

**Parent:** [Cards](README.md) · **Previous:** [Hypothesis Ledger](02-hypothesis-ledger.md)
