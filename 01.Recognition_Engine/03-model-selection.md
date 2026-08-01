---
id: engine.model-selection
kind: chapter
parents: [recognition-engine.index]
siblings: [engine.falsification, engine.time-control]
---

# Model Selection and Proof Routing

## Overview

Select the smallest surviving model that explains every rule and state the proof certificate that makes its consequence legitimate.

## Motivation

Several models may fit samples. The best model exposes the strongest provable property with the least irrelevant state.

## Recognition Philosophy

Choose models by explanatory completeness and proofability, not by implementation familiarity.

## Mental Models

Use a model contract: representation, preserved facts, discarded facts, target claim, certificate.

## Recognition Questions

- Does it explain every explicit rule?
- What information does it discard, and is that safe?
- Which certificate proves the target claim?

## Recognition Keywords

`invariant`, `exchange`, `induction`, `cut`, `bijection`, `potential`, `sufficient`.

## Mathematical Interpretation

Selection seeks a sufficient representation: it preserves all information relevant to feasibility and objective while simplifying transitions or order.

## Visual Intuition

```text
many candidates → few survivors → proof-ready contract → consequence
```

## ASCII Diagrams

```text
interval model: endpoints + compatibility
certificate: exchange
consequence: earliest-finish greedy
```

## Mermaid Diagrams

```mermaid
flowchart TD
  M[Surviving model] --> C{Certificate available?}
  C -->|yes| S[Select model]
  C -->|no| R[Refine representation]
  S --> A[Derive method]
```

## Flowcharts

If a model explains facts but offers no proof route, retain it as an observation aid and search for a more structured representation.

## Decision Trees

```text
Is the target local under the model?
├─ yes → seek invariant or exchange
└─ no  → seek decomposition, state, or counting certificate
```

## Recognition Examples

Tree structure plus a path-dependent objective may select a rooted decomposition model rather than an undirected traversal label.

## Counterexamples

The most detailed model is not always best; carrying irrelevant identities can obscure a small sufficient state.

## Common Mistakes

- Choosing a model because it is easy to code.
- Forgetting to check reverse representability.
- Calling a model sufficient without a proof.

## Transformation Patterns

Compress equivalent histories, orient symmetric relations, or replace values with ranks only after proving target preservation.

## Proof Patterns

Route by claim: preservation → invariant; replaceability → exchange; recursive substructure → induction; separation → cut; counting equality → bijection.

## Algorithms Emerging

The certificate determines the method family, such as greedy after exchange or dynamic programming after optimal substructure.

## Data Structures Emerging

Storage follows the selected model’s sufficient state and required transitions.

## Recognition Cards

[Hypothesis Ledger](cards/02-hypothesis-ledger.md).

## Problem DNA

[Range Query: Static or Dynamic?](problem-dna/01-range-query-static-or-dynamic.md).

## Comparison Tables

| Selection criterion | Good model | Bad model |
|---|---|---|
| Coverage | explains every clause | ignores exceptions |
| State | sufficient and small | convenient but lossy |
| Proof | certificate available | intuition only |

## Connections

[Falsification](02-falsification.md) produces survivors; [Time Control](04-time-control.md) protects the process under contest pressure.

## Practice Problems

LeetCode 55; Codeforces 1154E; CSES *Tree Diameter*; AtCoder DP C; ICPC proof-oriented greedy and DP tasks.

## Exercises

For a solved DP problem, identify the smallest state and prove why removing one coordinate loses necessary information.

## Summary

Select a model only when it is complete, economical, and connected to a proof certificate.

## Further Reading

[Time Control](04-time-control.md) · [Falsification](02-falsification.md)

## Navigation

**Parent:** [Recognition Engine](README.md) · **Previous:** [Falsification](02-falsification.md) · **Next:** [Time Control](04-time-control.md)
