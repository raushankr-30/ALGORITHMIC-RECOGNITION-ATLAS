---
id: philosophy.loop
kind: chapter
parents: [philosophy.index, philosophy.evidence]
children: [card.falsification-loop]
siblings: [philosophy.anti-patterns]
---

# The Recognition Loop

## Overview

The recognition loop is a repeatable protocol: observe, model, falsify, prove, select, implement, and reflect.

## Motivation

Strong solvers recover quickly because they replace unsupported models instead of defending them.

## Recognition Philosophy

A hypothesis is valuable when it makes a risky prediction that the statement can test.

## Mental Models

Use a scientific loop rather than a linear pipeline: falsification can return you to observation at any point.

## Recognition Questions

- What prediction follows if this model is correct?
- What smallest instance would disprove it?
- What proof obligation remains after it survives?

## Recognition Keywords

`hypothesis`, `witness`, `counterexample`, `invariant`, `exchange`, `state`, `certificate`.

## Mathematical Interpretation

The loop searches a representation class. Falsification prunes representations whose consequences conflict with the formal specification.

## Visual Intuition

```text
observe → hypothesize → try to break → prove → derive method
                  ↑                         │
                  └───── contradiction ─────┘
```

## ASCII Diagrams

```text
[facts] → [interval model] → [fails crossing case]
       ↘ [partial-order model] → [explains all cases]
```

## Mermaid Diagrams

```mermaid
stateDiagram-v2
  [*] --> Observe
  Observe --> Hypothesize
  Hypothesize --> Falsify
  Falsify --> Observe: contradiction
  Falsify --> Prove: survives
  Prove --> Select
  Select --> Implement
  Implement --> Reflect
```

## Flowcharts

Set a short falsification budget before coding: construct a boundary case, apply every operation, and compare the predicted behavior with the rule.

## Decision Trees

```text
Does the model give a testable consequence?
├─ no → it is too vague; refine it
└─ yes → search for the smallest violating instance
```

## Recognition Examples

For a proposed greedy order, ask whether the first choice can be exchanged with an optimal solution’s first choice without loss.

## Counterexamples

Passing random tests does not falsify a wrong model; it may simply miss the model’s boundary condition.

## Common Mistakes

- Treating failure as evidence to patch the same model indefinitely.
- Testing only large random cases rather than minimal adversarial cases.
- Selecting an algorithm before articulating the surviving claim.

## Transformation Patterns

Turn an approach into a claim with a failure condition: “If this is a laminar family, crossings cannot occur.” Then search for crossings.

## Proof Patterns

After a hypothesis survives, choose a certificate: invariant, exchange, induction, cut, potential, or bijection.

## Algorithms Emerging

Method selection occurs only after the model has a proof route. This converts pattern matching into justified derivation.

## Data Structures Emerging

Choose a representation after the needed operations are explicit: maintain, query, merge, order, or traverse.

## Recognition Cards

[Falsification Loop](cards/02-falsification-loop.md) is the compact operational form.

## Problem DNA

[From Sentence to Model](problem-dna/01-from-sentence-to-model.md) records the loop on a concrete interval problem.

## Comparison Tables

| Behavior | Weak response | Loop response |
|---|---|---|
| Example fails | patch code | identify violated prediction |
| Proof stalls | assert intuition | locate missing lemma |

## Connections

[Evidence Hierarchy](02-evidence-hierarchy.md) assigns confidence; [Anti-Patterns](05-anti-patterns.md) lists failure modes.

## Practice Problems

LeetCode 435 *Non-overlapping Intervals*; Codeforces 1029C *Maximal Intersection*; CSES *Movie Festival*; AtCoder ABC 103 D *Islands War*.

## Exercises

For one interval problem, propose two models, write a disproof test for each, and state why the surviving model is sufficient.

## Summary

Recognition is iterative model selection governed by counterexamples and proof obligations.

## Further Reading

[Falsification Card](cards/02-falsification-loop.md) · [Anti-Patterns](05-anti-patterns.md)

## Navigation

**Parent:** [Phase 0](README.md) · **Previous:** [Evidence Hierarchy](02-evidence-hierarchy.md) · **Next:** [Anti-Patterns](05-anti-patterns.md)
