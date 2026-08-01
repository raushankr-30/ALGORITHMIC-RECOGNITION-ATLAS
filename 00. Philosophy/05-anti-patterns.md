---
id: philosophy.anti-patterns
kind: chapter
parents: [philosophy.index]
siblings: [philosophy.loop]
---

# Anti-Patterns: When Recognition Fails

## Overview

This chapter names recurring failures that turn evidence into unjustified technique selection.

## Motivation

Failure has a taxonomy. Naming it makes recovery mechanical rather than emotional.

## Recognition Philosophy

The first plausible model is a candidate, never a conclusion.

## Mental Models

Treat confidence as a budget. Spend it only on claims supported by the specification.

## Recognition Questions

- Which claim am I assuming rather than deriving?
- What clause does my model leave unexplained?
- What tiny counterexample would embarrass this approach?

## Recognition Keywords

`overfit`, `analogy`, `sample`, `constraint`, `proof gap`, `false positive`.

## Mathematical Interpretation

An anti-pattern is an invalid implication: familiar cue `C` does not logically entail model `M`.

## Visual Intuition

```text
cue ──x──► algorithm
cue ──► model ──► proof ──► algorithm
```

## ASCII Diagrams

```text
“array” ─x→ two pointers
“ordered feasible boundary” → two pointers may be testable
```

## Mermaid Diagrams

```mermaid
flowchart TD
  C[Familiar cue] --> A[Premature algorithm]
  A --> X[Unexplained constraint]
  X --> O[Return to observations]
```

## Flowcharts

When stuck, stop optimizing the current method. Write the exact theorem the method would require; if it is false or unproved, restart at evidence.

## Decision Trees

```text
Can you state the required theorem?
├─ yes → prove or falsify it
└─ no  → the technique is being used by association
```

## Recognition Examples

Seeing a tree and immediately choosing DFS ignores whether the task concerns path aggregation, dynamic updates, matching, or a global extremal property.

## Counterexamples

A monotone-looking predicate may not be binary-searchable if feasibility at one value does not imply feasibility at larger values.

## Common Mistakes

- Keyword matching.
- Constraint worship.
- Sample overfitting.
- Coding to discover the model.
- Calling an intuition a proof.

## Transformation Patterns

Replace a technique claim with its necessary structural claim: “binary search” becomes “feasibility is monotone.”

## Proof Patterns

Use counterexamples to reject invalid implications; use explicit lemmas to repair valid ones.

## Algorithms Emerging

An algorithm re-enters consideration only after its necessary theorem is present.

## Data Structures Emerging

Likewise, a segment tree is justified by required range operations, not by array size alone.

## Recognition Cards

[Falsification Loop](cards/02-falsification-loop.md).

## Problem DNA

[From Sentence to Model](problem-dna/01-from-sentence-to-model.md).

## Comparison Tables

| Anti-pattern | Repair |
|---|---|
| “It looks like DP” | Define irreducible state information |
| “Constraints suggest it” | Identify the required operation set |
| “Samples work” | Construct an adversarial boundary |

## Connections

This is the diagnostic companion to [The Recognition Loop](04-the-recognition-loop.md).

## Practice Problems

LeetCode 33 *Search in Rotated Sorted Array*; Codeforces 363B *Fence*; CSES *Array Division*; AtCoder ABC 174 E *Logs*.

## Exercises

For each problem, write one tempting but unsupported technique and the theorem needed to support it.

## Summary

Recognize failure by its missing implication, then return to the last sound observation.

## Further Reading

[Evidence Hierarchy](02-evidence-hierarchy.md) · [Recognition Loop](04-the-recognition-loop.md)

## Navigation

**Parent:** [Phase 0](README.md) · **Previous:** [Recognition Loop](04-the-recognition-loop.md) · **Next:** [Cheat Sheet](99-philosophy-cheat-sheet.md)
