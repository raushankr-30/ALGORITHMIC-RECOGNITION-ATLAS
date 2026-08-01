---
id: card.hypothesis-ledger
kind: recognition-card
parents: [engine.cards.index, engine.hypothesis-generation]
siblings: [card.signal-inventory, card.falsification-budget]
---

# Card — Hypothesis Ledger

## Overview

Write competing models with their evidence, theorem, test, and status.

## Motivation

A ledger prevents a familiar idea from becoming invisible dogma.

## Recognition Philosophy

Every model owes a test.

## Mental Models

Model | support | required property | hostile test | status.

## Recognition Questions

What fact supports this? What would reject it?

## Recognition Keywords

`model`, `support`, `prediction`, `reject`, `survive`.

## Mathematical Interpretation

Each row is a conditional representation claim.

## Visual Intuition

```text
facts → several models → tests
```

## ASCII Diagrams

```text
interval | endpoints | exchange | weighted case | pending
```

## Mermaid Diagrams

```mermaid
flowchart TD
  I[Inventory] --> L[Ledger] --> T[Test] --> S[Status]
```

## Flowcharts

Delete a row when a legal counterexample defeats its required property.

## Decision Trees

```text
Testable prediction? no → refine; yes → attack
```

## Recognition Examples

Static and dynamic range-query models differ on whether deferred answers are legal.

## Counterexamples

“Looks like a graph” is not a ledger row without preserved relation semantics.

## Common Mistakes

Listing algorithms instead of objects.

## Transformation Patterns

Convert labels into model contracts.

## Proof Patterns

The required theorem column selects the proof route.

## Algorithms Emerging

Only from a surviving row.

## Data Structures Emerging

Only from required model operations.

## Recognition Cards

[Falsification Budget](03-falsification-budget.md).

## Problem DNA

[Range Query DNA](../problem-dna/01-range-query-static-or-dynamic.md).

## Comparison Tables

| Thought | Ledger form |
|---|---|
| “use greedy” | exchange property required |

## Connections

[Hypothesis Generation](../01-hypothesis-generation.md).

## Practice Problems

Codeforces 86D; AtCoder ABC 253 F.

## Exercises

Build a three-row ledger for any interval problem.

## Summary

Visible hypotheses are testable hypotheses.

## Further Reading

[Falsification](../02-falsification.md).

## Navigation

**Parent:** [Cards](README.md) · **Previous:** [Signal Inventory](01-signal-inventory.md) · **Next:** [Falsification Budget](03-falsification-budget.md)
