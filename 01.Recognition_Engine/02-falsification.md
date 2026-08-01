---
id: engine.falsification
kind: chapter
parents: [recognition-engine.index]
children: [card.falsification-budget]
siblings: [engine.hypothesis-generation, engine.model-selection]
---

# Falsification Protocol

## Overview

Falsification attacks a model’s necessary consequences with minimal legal counterexamples.

## Motivation

The fastest route to a correct model is often proving the first attractive model wrong.

## Recognition Philosophy

Do not ask whether an idea feels familiar; ask what it predicts and whether the specification permits a violation.

## Mental Models

Maintain an adversarial test suite: empty, singleton, tie, duplicate, extreme, crossing, disconnected, and reversible-operation cases.

## Recognition Questions

- What must hold under this model?
- Which smallest legal input strains that claim?
- Did the failure invalidate the model or only an implementation detail?

## Recognition Keywords

`counterexample`, `boundary`, `tie`, `crossing`, `adversarial`, `necessary`.

## Mathematical Interpretation

If model `M` implies property `Q`, one legal instance with `¬Q` rejects `M` as a complete explanation.

## Visual Intuition

```text
claim → smallest hostile instance → reject / prove
```

## ASCII Diagrams

```text
claim: feasibility is monotone
test: feasible(x), infeasible(y), x < y
result: model rejected if this is legal
```

## Mermaid Diagrams

```mermaid
flowchart LR
  H[Hypothesis] --> C[Required consequence]
  C --> A[Adversarial instance]
  A -->|contradiction| R[Reject]
  A -->|survives| P[Prove]
```

## Flowcharts

Test representation assumptions before testing complexity. A fast implementation of a false model remains false.

## Decision Trees

```text
Did the counterexample violate an explicit rule?
├─ yes → reject the model
└─ no  → correct the test, not the model
```

## Recognition Examples

For a greedy choice, construct an optimal solution that begins differently and attempt a feasibility-preserving exchange.

## Counterexamples

A property observed in sorted samples is not monotonicity unless it follows for all legal inputs.

## Common Mistakes

- Testing only random large cases.
- Repairing a failed model with ad hoc exceptions.
- Forgetting endpoint conventions.

## Transformation Patterns

Turn every candidate method into a theorem-shaped statement with a negatable conclusion.

## Proof Patterns

Survival changes the task from counterexample search to universal proof: invariant, exchange, induction, or contradiction.

## Algorithms Emerging

Only surviving properties authorize algorithm families such as binary search or greedy ordering.

## Data Structures Emerging

Test whether a proposed summary is sufficient under every update; a single non-composable update rejects it.

## Recognition Cards

[Falsification Budget](cards/03-falsification-budget.md).

## Problem DNA

[Range Query: Static or Dynamic?](problem-dna/01-range-query-static-or-dynamic.md).

## Comparison Tables

| Candidate | Required property | Minimal test |
|---|---|---|
| Binary search | monotone predicate | inversion pair |
| Greedy | exchange | competing optimal prefix |
| Prefix summary | composability | update/query boundary |

## Connections

Use [Model Selection](03-model-selection.md) after a model survives; use [Hypothesis Generation](01-hypothesis-generation.md) when all fail.

## Practice Problems

LeetCode 875; Codeforces 1114C; CSES *Array Division*; AtCoder ABC 174 E; ICPC parametric-search tasks.

## Exercises

Construct a three-element counterexample to an unjustified greedy order, then write the exchange property that would repair it.

## Summary

Falsification makes recognition accountable: every model either fails a legal instance or earns a proof attempt.

## Further Reading

[Model Selection](03-model-selection.md) · [Phase 0 Anti-Patterns](../0.%20Philosophy/05-anti-patterns.md)

## Navigation

**Parent:** [Recognition Engine](README.md) · **Previous:** [Hypothesis Generation](01-hypothesis-generation.md) · **Next:** [Model Selection](03-model-selection.md)
