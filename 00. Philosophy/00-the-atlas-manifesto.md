---
id: philosophy.manifesto
kind: chapter
parents: [philosophy.index]
children: [philosophy.observe, philosophy.loop]
siblings: [philosophy.anti-patterns]
---

# The Atlas Manifesto

## Overview

The Atlas documents recognition: the act of converting a problem statement into a justified mathematical model.

## Motivation

Technique collections optimize recall. Elite solving requires transfer: recognizing the same object through unfamiliar surface forms.

## Recognition Philosophy

Do not ask which algorithm solves the sentence. Ask which sentence-level facts force an object worth studying.

## Mental Models

The solver is a model builder. The statement is a specification, samples are probes, and proof is the acceptance test.

## Recognition Questions

- What distinctions are operationally meaningful?
- What information can be forgotten safely?
- Which claim would make the solution inevitable?

## Recognition Keywords

`operation`, `constraint`, `witness`, `distinct`, `contiguous`, `minimum`, `all`, `only`.

## Mathematical Interpretation

A problem defines states `S`, legal moves `M`, and an objective or predicate `P`. Recognition chooses a representation in which `M` and `P` become simple.

## Visual Intuition

```text
surface story → preserved relations → mathematical object → consequence
```

## ASCII Diagrams

```text
story: people exchange seats
model: permutation under swaps
focus: parity / components / inversion change
```

## Mermaid Diagrams

```mermaid
graph TD
  W[Wording] --> O[Observations]
  O --> M[Model]
  M --> C[Consequences]
  C --> I[Implementation]
```

## Flowcharts

If an observation does not constrain legal states, discard it. If it does, retain it as a candidate invariant or structural edge.

## Decision Trees

```text
Does the model explain every rule?
├─ no: enrich or replace it
└─ yes: seek a proof certificate
```

## Recognition Examples

“Each item is used at most once” often signals matching, packing, or a 0/1 state distinction—not automatically a flow algorithm.

## Counterexamples

Pairwise compatibility does not always mean a graph problem; if compatibility is ordered and transitive, an interval or sorting model may be stronger.

## Common Mistakes

- Equating a noun in the statement with the intended domain.
- Selecting a model that explains samples but ignores a constraint.
- Letting implementation convenience choose the mathematics.

## Transformation Patterns

Replace narrative entities with vertices, values, intervals, residues, states, or events only when the replacement preserves the decision being made.

## Proof Patterns

Prove representation equivalence: show every legal original solution maps to the model and every model solution maps back.

## Algorithms Emerging

Only after equivalence is established may traversals, dynamic programs, greedy orders, or searches be considered.

## Data Structures Emerging

The model selects storage: graph edges, interval endpoints, state keys, or frequency counts.

## Recognition Cards

[Observation Before Labels](cards/01-observation-before-labels.md).

## Problem DNA

[From Sentence to Model](problem-dna/01-from-sentence-to-model.md).

## Comparison Tables

| Catalog thinking | Atlas thinking |
|---|---|
| Recall a method | Infer an object |
| Match wording | Verify structure |
| Code early | Prove before encoding |

## Connections

Continue with [Observation Before Search](01-observation-before-search.md); revisit [Anti-Patterns](05-anti-patterns.md) after a wrong approach.

## Practice Problems

LeetCode 200 *Number of Islands*; Codeforces 500A *New Year Transportation*; CSES *Building Roads*; AtCoder ABC 075 C *Bridge*.

## Exercises

For each problem, state the object before naming any algorithm and identify one fact that rules out a competing object.

## Summary

The Atlas is a model-first system: words become evidence, evidence becomes structure, structure determines method.

## Further Reading

[Recognition Loop](04-the-recognition-loop.md) · [Evidence Hierarchy](02-evidence-hierarchy.md)

## Navigation

**Parent:** [Phase 0](README.md) · **Next:** [Observation Before Search](01-observation-before-search.md) · **Sibling:** [Anti-Patterns](05-anti-patterns.md)
