---
id: card.observation-before-labels
kind: recognition-card
parents: [philosophy.cards.index, philosophy.observe]
siblings: [card.falsification-loop]
---

# Card — Observation Before Labels

## Overview

Record literal facts before naming a technique.

## Motivation

Labels cause anchoring; facts retain alternatives.

## Recognition Philosophy

An observation is evidence. A technique is a conclusion.

## Mental Models

Use a two-column notebook: “stated” and “inferred.”

## Recognition Questions

What is explicitly guaranteed? What changes? What is quantified?

## Recognition Keywords

`exactly`, `at most`, `after each`, `distinct`, `connected`.

## Mathematical Interpretation

Translate rules into predicates on states and transitions.

## Visual Intuition

```text
facts first; labels later
```

## ASCII Diagrams

```text
stated: adjacent swaps
inferred: local permutation operation
```

## Mermaid Diagrams

```mermaid
flowchart LR
  F[Facts] --> M[Model] --> A[Algorithm]
```

## Flowcharts

If a label appears in your notes, require one fact that supports it.

## Decision Trees

```text
Is it explicit? yes → premise; no → hypothesis
```

## Recognition Examples

“One contiguous segment” is an observation; “sliding window” is not.

## Counterexamples

Contiguity may still require global optimization rather than a window.

## Common Mistakes

Writing “DP” where “choices depend on earlier choices” was meant.

## Transformation Patterns

Narrative nouns become entities; verbs become operations; quantifiers become constraints.

## Proof Patterns

Prove each inferred property from explicit facts.

## Algorithms Emerging

Only a verified model may nominate a method.

## Data Structures Emerging

Choose storage after operations are known.

## Recognition Cards

Sibling: [Falsification Loop](02-falsification-loop.md).

## Problem DNA

[From Sentence to Model](../problem-dna/01-from-sentence-to-model.md).

## Comparison Tables

| Fact | Label |
|---|---|
| range queries | segment tree? |
| unique path | DFS? |

## Connections

[Observation chapter](../01-observation-before-search.md).

## Practice Problems

LeetCode 56; Codeforces 363B; CSES *Movie Festival*; AtCoder ABC 256 D; ICPC regional interval scheduling archives.

## Exercises

Rewrite five algorithm labels as statement-level observations.

## Summary

Facts survive; labels must earn their place.

## Further Reading

[Evidence Hierarchy](../02-evidence-hierarchy.md).

## Navigation

**Parent:** [Cards](README.md) · **Next:** [Falsification Loop](02-falsification-loop.md)
