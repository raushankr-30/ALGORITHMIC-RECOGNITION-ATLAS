---
id: recognition-engine.index
kind: landing-page
parents: [atlas.root]
children: [engine.signal-inventory, engine.hypothesis-generation, engine.falsification, engine.model-selection, engine.time-control, engine.cheat-sheet]
siblings: [philosophy.index, foundations.index]
---

# Phase 1 — Recognition Engine

## Overview

The Recognition Engine is the repeatable operating system between reading a statement and committing to a mathematical model. It receives evidence, proposes competing explanations, removes unsupported ones, and emits a proof obligation—not code.

## Motivation

Elite speed is not instant algorithm recall. It is a short, reliable sequence of observations and tests that reduces an unfamiliar statement to a small set of plausible structures.

## Recognition Philosophy

The engine is deliberately evidence-first: signal → hypothesis → falsification → model → proof route → algorithmic consequence.

## Mental Models

| Component | Role |
|---|---|
| Sensor | extracts literal statement facts |
| Hypothesis generator | proposes mathematical objects |
| Adversary | attacks assumptions with small cases |
| Proof router | asks which certificate can authorize a method |

## Recognition Questions

1. What facts constrain every valid instance?
2. Which representations explain those facts with the fewest assumptions?
3. What prediction can reject each representation?
4. Which surviving claim can be proved?

## Recognition Keywords

`operation`, `query`, `exactly`, `at most`, `connected`, `contiguous`, `online`, `minimum`, `distinct`, `for every`.

## Mathematical Interpretation

The engine searches a space of representations. Each representation maps the statement to states, relations, transitions, and an objective. Falsification removes representations inconsistent with the specification.

## Visual Intuition

```text
statement → signals → candidate objects → adversarial tests → proof-ready model
```

## ASCII Diagrams

```text
input: “after each update, answer a range query”
signals: updates + aggregate + online
models: maintained aggregate / offline transform
test: can offline ordering preserve answer time?
```

## Mermaid Diagrams

```mermaid
flowchart LR
  S[Statement] --> I[Signal inventory]
  I --> H[Hypothesis set]
  H --> F{Falsification}
  F -->|reject| I
  F -->|survive| P[Proof route]
  P --> M[Model contract]
```

## Flowcharts

Start with literal signals. If an algorithm name appears before a model contract, pause and ask which theorem would be required for that algorithm.

## Decision Trees

```text
Can the statement be represented by one object without losing a rule?
├─ yes → test the object’s consequences
└─ no  → separate objects, operations, and objective before combining them
```

## Recognition Examples

“Every two chosen items must be compatible” suggests a relation. Whether that relation is graph adjacency, interval non-overlap, or an order depends on its stated properties.

## Counterexamples

Large input bounds suggest a runtime filter, not a mathematical structure. A data structure cannot be inferred from `n` alone.

## Common Mistakes

- Collapsing observation and interpretation into one sentence.
- Testing a hypothesis only on samples.
- Treating an implementation strategy as evidence.

## Transformation Patterns

Convert stories into entities, relations, legal transitions, and target predicates. Preserve only distinctions that alter feasibility or value.

## Proof Patterns

Every selected model must name a certificate: invariant, exchange, induction, cut, counting argument, potential, or equivalence proof.

## Algorithms Emerging

Traversal, ordering, search, dynamic programming, and greedy selection are consequences of the selected model—not engine inputs.

## Data Structures Emerging

Representations emerge from required operations: membership, aggregation, ordering, connectivity, or state transition.

## Recognition Cards

[Signal Inventory](cards/01-signal-inventory.md) · [Hypothesis Ledger](cards/02-hypothesis-ledger.md) · [Falsification Budget](cards/03-falsification-budget.md)

## Problem DNA

[Range Query: Static or Dynamic?](problem-dna/01-range-query-static-or-dynamic.md)

## Comparison Tables

| Reflex | Engine behavior |
|---|---|
| “This resembles X” | Record the resemblance as one hypothesis |
| “This should pass” | State and test the necessary theorem |
| “Constraints are large” | Identify the actual required operations |

## Connections

This phase operationalizes [Phase 0 — Philosophy](../0.%20Philosophy/README.md) and prepares `02. Mathematical Structures`.

## Practice Problems

LeetCode 304 *Range Sum Query 2D*; Codeforces 86D *Powerful array*; AtCoder ABC 253 F; CSES *Dynamic Range Sum Queries*; ICPC regional range-query tasks.

## Exercises

For an unsolved problem, write a signal inventory, three models, and one rejection test per model before reading any solution.

## Summary

The Recognition Engine is a controlled model-selection process: it replaces algorithm guessing with explicit evidence, tests, and proof obligations.

## Further Reading

[Signal Inventory](00-signal-inventory.md) · [Hypothesis Generation](01-hypothesis-generation.md) · [Model Selection](03-model-selection.md)

## Navigation

**Parent:** Atlas root · **Previous phase:** [0. Philosophy](../0.%20Philosophy/README.md) · **Children:** all phase chapters · **Next phase:** `02. Mathematical Structures`
