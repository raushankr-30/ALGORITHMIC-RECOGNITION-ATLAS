---
id: card.signal-inventory
kind: recognition-card
parents: [engine.cards.index, engine.signal-inventory]
siblings: [card.hypothesis-ledger]
---

# Card — Signal Inventory

## Overview

Extract facts under six headings before interpreting them.

## Motivation

Categorization exposes missing evidence.

## Recognition Philosophy

Facts before labels.

## Mental Models

Entities, relations, operations, quantifiers, bounds, objective.

## Recognition Questions

What exists? What changes? What is required?

## Recognition Keywords

`after`, `every`, `at most`, `disjoint`, `minimum`.

## Mathematical Interpretation

Record candidate `S`, `T`, `R`, `P`.

## Visual Intuition

```text
sentence → categorized facts
```

## ASCII Diagrams

```text
update | query | online | aggregate
```

## Mermaid Diagrams

```mermaid
flowchart LR
  W[Words] --> F[Facts] --> H[Hypotheses]
```

## Flowcharts

If a category is empty, verify that it is genuinely absent.

## Decision Trees

```text
Explicit? yes → fact; no → hypothesis
```

## Recognition Examples

Range queries plus updates are temporal and operational signals.

## Counterexamples

An array mention alone says nothing about updates.

## Common Mistakes

Writing “segment tree” in the fact column.

## Transformation Patterns

Nouns → entities; verbs → transitions.

## Proof Patterns

Prove the representation retains relevant facts.

## Algorithms Emerging

None until a model survives.

## Data Structures Emerging

Only from required operations.

## Recognition Cards

[Hypothesis Ledger](02-hypothesis-ledger.md).

## Problem DNA

[Range Query DNA](../problem-dna/01-range-query-static-or-dynamic.md).

## Comparison Tables

| Fact | Interpretation |
|---|---|
| after update | mutable online state |

## Connections

[Signal Inventory chapter](../00-signal-inventory.md).

## Practice Problems

LeetCode 303/307; CSES static/dynamic range sums.

## Exercises

Inventory an unsolved problem in sixty seconds.

## Summary

Categorize before concluding.

## Further Reading

[Hypothesis Generation](../01-hypothesis-generation.md).

## Navigation

**Parent:** [Cards](README.md) · **Next:** [Hypothesis Ledger](02-hypothesis-ledger.md)
