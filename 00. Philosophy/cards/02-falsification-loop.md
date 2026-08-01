---
id: card.falsification-loop
kind: recognition-card
parents: [philosophy.cards.index, philosophy.loop]
siblings: [card.observation-before-labels]
---

# Card — Falsification Loop

## Overview

Turn a candidate model into a prediction and attempt to break it with the smallest legal case.

## Motivation

Fast rejection is more valuable than slow attachment to a wrong approach.

## Recognition Philosophy

The model that survives targeted counterexamples earns a proof attempt.

## Mental Models

Be an adversary to your own first idea.

## Recognition Questions

What must be true if this model is right? What legal instance makes that claim hardest?

## Recognition Keywords

`counterexample`, `boundary`, `witness`, `violate`, `survive`.

## Mathematical Interpretation

Falsification tests whether a model’s necessary consequence contradicts the specification.

## Visual Intuition

```text
hypothesis → prediction → smallest adversary → reject or prove
```

## ASCII Diagrams

```text
greedy claim → exchange test → failed exchange → reject greediness
```

## Mermaid Diagrams

```mermaid
flowchart TD
  H[Hypothesis] --> P[Prediction]
  P --> T[Test case]
  T -->|fails| O[Observe again]
  T -->|survives| R[Proof route]
```

## Flowcharts

Prefer minimal adversaries: empty, singleton, tie, duplicate, crossing, disconnected, and boundary-value cases.

## Decision Trees

```text
Prediction contradicted?
├─ yes → discard model
└─ no  → identify proof certificate
```

## Recognition Examples

Before binary search, try to make feasibility true at a value and false at a larger value.

## Counterexamples

Random testing alone is weak because it may never hit the predicate’s boundary.

## Common Mistakes

Changing the model after each failure without recording the failed assumption.

## Transformation Patterns

Restate an approach as an implication with an observable conclusion.

## Proof Patterns

After survival, prove the implication’s universal form.

## Algorithms Emerging

Selection is authorized only after the required property survives and can be proved.

## Data Structures Emerging

Test whether the model’s operations are truly the operations a data structure must support.

## Recognition Cards

Sibling: [Observation Before Labels](01-observation-before-labels.md).

## Problem DNA

[From Sentence to Model](../problem-dna/01-from-sentence-to-model.md).

## Comparison Tables

| Test | Purpose |
|---|---|
| tie | exposes unstable choices |
| boundary | exposes off-by-one assumptions |
| crossing | exposes invalid interval nesting |

## Connections

[Recognition Loop](../04-the-recognition-loop.md).

## Practice Problems

LeetCode 875; Codeforces 1029C; CSES *Array Division*; AtCoder ABC 174 E; ICPC binary-search-on-answer archives.

## Exercises

Write one adversarial test for a greedy and a binary-search hypothesis.

## Summary

Falsification converts intuition into a claim worth proving or discarding.

## Further Reading

[Anti-Patterns](../05-anti-patterns.md).

## Navigation

**Parent:** [Cards](README.md) · **Previous:** [Observation Card](01-observation-before-labels.md)
