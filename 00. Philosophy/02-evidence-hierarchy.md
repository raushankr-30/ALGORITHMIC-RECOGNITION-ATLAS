---
id: philosophy.evidence
kind: chapter
parents: [philosophy.index, philosophy.observe]
children: [philosophy.loop]
siblings: [philosophy.anti-patterns]
---

# Evidence Hierarchy

## Overview

Not all clues deserve equal confidence. This chapter ranks evidence so a solver knows what may support a model and what must be verified.

## Motivation

Samples and familiar wording are useful, but universal quantifiers and legal operations carry more authority.

## Recognition Philosophy

Weight explicit rules above examples; weight a proved consequence above an attractive analogy.

## Mental Models

Think in evidentiary layers: specification, derived fact, sample behavior, stylistic hint, and intuition.

## Recognition Questions

- Is this fact universal or accidental?
- Does it follow from the statement or only from a sample?
- Which legal move could refute it?

## Recognition Keywords

`for every`, `if and only if`, `must`, `may`, `guaranteed`, `example`, `notice`.

## Mathematical Interpretation

An explicit rule constrains all admissible instances. A sample constrains one instance. The difference determines whether induction or counterexample search is needed.

## Visual Intuition

```text
specification > derived lemma > sample > naming convention > instinct
```

## ASCII Diagrams

```text
High confidence:   “array is a permutation”
Low confidence:    “the sample happens to be nearly sorted”
```

## Mermaid Diagrams

```mermaid
flowchart BT
  I[Intuition] --> N[Naming hint]
  N --> S[Sample behavior]
  S --> L[Derived lemma]
  L --> R[Explicit rule]
```

## Flowcharts

When a candidate technique rests on a weak clue, seek a statement-level fact that would independently justify it. If none exists, hold it as a hypothesis only.

## Decision Trees

```text
Does the statement quantify the claim?
├─ yes → use as a premise
└─ no  → test it; do not build a proof on it
```

## Recognition Examples

An input promised to be a permutation gives uniqueness globally; sample distinctness does not.

## Counterexamples

The word “optimal” does not certify a greedy choice. It describes the target, not the exchange property.

## Common Mistakes

- Promoting an example pattern to an invariant.
- Treating a constraint range as an exact editorial hint.
- Forgetting that a derived observation needs a proof.

## Transformation Patterns

Rewrite claims with their scope: `for all states`, `exists a witness`, `in this sample`, or `under this hypothesis`.

## Proof Patterns

Strong evidence is a premise; medium evidence becomes a lemma; weak evidence becomes a test case or heuristic.

## Algorithms Emerging

Confidence determines commitment. Use high-confidence structure to narrow choices; reserve low-confidence clues for prioritizing experiments.

## Data Structures Emerging

An update/query guarantee is high-confidence evidence for required operations; sample frequency is not.

## Recognition Cards

[Falsification Loop](cards/02-falsification-loop.md).

## Problem DNA

[From Sentence to Model](problem-dna/01-from-sentence-to-model.md).

## Comparison Tables

| Evidence | Status | Proper use |
|---|---|---|
| Legal operation | premise | derive invariants |
| Constraint bound | filter | reject runtimes |
| Sample pattern | probe | seek counterexample |

## Connections

Evidence ranking feeds [The Recognition Loop](04-the-recognition-loop.md) and prevents the errors cataloged in [Anti-Patterns](05-anti-patterns.md).

## Practice Problems

LeetCode 128 *Longest Consecutive Sequence*; Codeforces 1209D *Cow and Snacks*; CSES *Apartments*; AtCoder ABC 217 D *Cutting Woods*.

## Exercises

For each problem, classify five clues as premise, lemma candidate, sample observation, or intuition.

## Summary

Sound recognition begins by knowing what the statement actually warrants.

## Further Reading

[Observation Before Search](01-observation-before-search.md) · [Recognition Loop](04-the-recognition-loop.md)

## Navigation

**Parent:** [Phase 0](README.md) · **Previous:** [Observation](01-observation-before-search.md) · **Next:** [Recognition Loop](04-the-recognition-loop.md)
