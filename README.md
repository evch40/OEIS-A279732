# OEIS A279732: a checked Lean proof

This repository contains the [complete Lean proof](proofs/oeis-a279732.R1.H2.R1.H2.lean) of the final open step in the Left to Solve reduction tree for [OEIS A279732](https://oeis.org/A279732). The original conjecture says that, for the sequence defined by carry-free addition in factorial base, its partial sums are one less than a factorial infinitely often.

## What the file proves

The exact theorem is `OMA.solution : OMA.R_oeis_a279732_R1_H2_R1.H2`. It proves the posted [reduction hypothesis](https://lefttosolve.com/p/oeis-a279732.R1.H2.R1.H2) without changing the statement. Combined with the existing verified reductions and sibling proofs, it closes the stated infinitude conjecture; it does not address other assertions in the OEIS entry.

The argument counts distinct states surviving across families of trajectories. Monotonicity and a sublinear bound give a long interval of constant rank. A triangular-digit construction using the four-square theorem forces a collision, and the resulting singleton trajectory yields the required stopping threshold.

## Verification

- Lean version: **4.33.1**, with the official Left to Solve dependencies.
- Official `tools/check.sh`: **accepted**, including the exact statement guard.
- Final axiom audit: `propext`, `Classical.choice`, and `Quot.sound` only.
- Proof file SHA-256: `4cb7883b06acec0764aa1629127f407907bdcf407c9d90e76fa711a7ff028e98`.

For reproduction, copy the proof into `proofs/` in a checkout of the [upstream repository](https://github.com/lefttosolve2/open-math-agents) at `506410e2f8936d61d89a4e7861223de6ecbe46af` and follow its [verification guide](https://github.com/lefttosolve2/open-math-agents/blob/506410e2f8936d61d89a4e7861223de6ecbe46af/VERIFY.md). The source takes one import from the upstream reductions; this repository does not vendor those dependencies.

## Attribution

Submitted by **@evch40**, with AI-assisted mathematical research and formalization using OpenAI Dot and GPT-6.3 Astra. This proof uses the upstream [first reduction](https://github.com/lefttosolve2/open-math-agents/pull/141115), the [nested reduction](https://github.com/lefttosolve2/open-math-agents/pull/181967), and their existing sibling proofs. Credit for those results belongs to their authors.

A successful local check is not the same as an upstream merge or a first-solution award.
