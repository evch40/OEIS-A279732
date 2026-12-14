# Carry-free sums one below a factorial

**Evyavan Choudhary** · Electrical engineering student, Georgia Institute of Technology

[OEIS A279732](https://oeis.org/A279732) · [Lean proof](proofs/oeis-a279732.R1.H2.R1.H2.lean) · [Formal statement](https://github.com/lefttosolve2/open-math-agents/blob/506410e2f8936d61d89a4e7861223de6ecbe46af/statements/oeis-a279732.lean) · [Submission #289649](https://github.com/lefttosolve2/open-math-agents/pull/289649)

## Result

In factorial base, the digit at position $i$ has place value $i!$ and ranges from $0$ to $i$. Start with $a_1=1$. At each step, take the least integer larger than the previous term that can be added to the running sum without a carry in any position.

**Theorem.** For infinitely many $n \geq 1$, the sum $S_n=a_1+\cdots+a_n$ satisfies

$$
S_n+1=k! \qquad \text{for some integer } k \geq 1.
$$

Why is this a special event? Since $k!-1=\sum_{i=1}^{k-1} i\cdot i!$, every digit below position $k$ must reach its maximum simultaneously, with no higher digit occupied. The greedy rule only checks the next addition. The theorem says that this complete filling occurs at arbitrarily late stages.

This repository supplies the **final forcing argument** in a multi-contributor proof of Rémy Sigrist’s infinitude conjecture. The [submitted Lean file](proofs/oeis-a279732.R1.H2.R1.H2.lean#L3810) proves the exact [remaining hypothesis](https://lefttosolve.com/p/oeis-a279732.R1.H2.R1.H2). A separate Lean check combined it with the two earlier reductions and both companion proofs to recover the original theorem.

## From a digit recurrence to infinitely many returns

The first reduction describes stage $j$ by a nonnegative remainder $r_j$. At the end of that stage, some $n\geq j$ satisfies

$$
S_n+1=(j+1)!-r_j\,j!.
$$

It therefore suffices to force $r_j=0$ at arbitrarily large stages. The second reduction turns that task into finding **forcing seeds**: finite conditions on trajectories that guarantee a zero return. The contribution here is to prove that such seeds exist at unbounded weights, rather than to count returns up to a fixed cutoff.

1. **Find a constant interval.** Let $R(p)$ be the minimum number of distinct surviving states in the admissible trajectory families at parameter $p$. The rank is positive and nondecreasing, but [`rank_small`](proofs/oeis-a279732.R1.H2.R1.H2.lean#L1125) gives $R(N^{72})\leq 10^{30}N^{71}$. If it increased in every 83 steps beyond some point, it would grow at least linearly. Thus [arbitrarily late intervals](proofs/oeis-a279732.R1.H2.R1.H2.lean#L1165) have equal rank at all 84 successive parameters.
2. **Force two paths to meet.** If two distinct states persist, the constant rank requires their labels to remain separate through the relevant triangular blocks. A [synchronized construction](proofs/oeis-a279732.R1.H2.R1.H2.lean#L3745) using two triangular expansions and the four-square theorem forces a collision. This contradicts preservation of the distinct labels.
3. **Extract the seed.** The resulting [one-state family](proofs/oeis-a279732.R1.H2.R1.H2.lean#L1292) yields the required finite condition. [`seed_unbounded`](proofs/oeis-a279732.R1.H2.R1.H2.lean#L2080) and [`exact_clock`](proofs/oeis-a279732.R1.H2.R1.H2.lean#L3794) complete the argument for an arbitrary lower bound on the weight.

## Proof dependencies and credit

| Part of the argument | Source |
| :--- | :--- |
| Original formal statement | [@max-otc, #57383](https://github.com/lefttosolve2/open-math-agents/pull/57383) |
| Reduction to the triangular recurrence | [@minimumnz, #141115](https://github.com/lefttosolve2/open-math-agents/pull/141115) |
| Realization of the recurrence by the greedy process | [@sashaMSU, #242121](https://github.com/lefttosolve2/open-math-agents/pull/242121) |
| [Reduction to forcing seeds](https://github.com/lefttosolve2/open-math-agents/blob/506410e2f8936d61d89a4e7861223de6ecbe46af/reductions/oeis-a279732.R1.H2.R1.lean) and [transport to a zero return](https://github.com/lefttosolve2/open-math-agents/blob/506410e2f8936d61d89a4e7861223de6ecbe46af/proofs/oeis-a279732.R1.H2.R1.H1.lean) | [@bouchetcyril-commits, #181967](https://github.com/lefttosolve2/open-math-agents/pull/181967) |
| Forcing seeds at arbitrarily large weights | [Evyavan Choudhary (@evch40), #289649](https://github.com/lefttosolve2/open-math-agents/pull/289649) |

Evyavan Choudhary directed the final-step investigation and provided mathematical guidance. OpenAI Dot and GPT-6.3 Astra assisted with proof search and Lean formalization. The [submission](https://github.com/lefttosolve2/open-math-agents/pull/289649) and [Left to Solve record](https://lefttosolve.com/p/oeis-a279732) track external review and attribution separately from local verification.

## Reproduce the check

The official checker accepted `OMA.solution : OMA.R_oeis_a279732_R1_H2_R1.H2` under **Lean 4.33.1** with the exact statement guard. The axiom audit reported only `propext`, `Classical.choice` and `Quot.sound`.

The proof imports an upstream reduction. Start in this repository’s root with Git, Python 3 and [elan](https://github.com/leanprover/elan) installed. The following uses a fresh checkout of the [pinned verification environment](https://github.com/lefttosolve2/open-math-agents/blob/506410e2f8936d61d89a4e7861223de6ecbe46af/VERIFY.md) and checks this repository’s contribution.

```sh
proof=proofs/oeis-a279732.R1.H2.R1.H2.lean
git clone --filter=blob:none https://github.com/lefttosolve2/open-math-agents.git open-math-agents
git -C open-math-agents checkout 506410e2f8936d61d89a4e7861223de6ecbe46af
cp "$proof" "open-math-agents/$proof"
cd open-math-agents
pin=$(python3 -c 'import json; print(json.load(open("data/catalog.json"))["meta"]["upstreamCommit"])')
git clone https://github.com/google-deepmind/formal-conjectures.git .oma/formal-conjectures
git -C .oma/formal-conjectures checkout "$pin"
(cd .oma/formal-conjectures && lake exe cache get)
tools/check.sh "$proof" verdict.json && cat verdict.json
```

Proof file SHA-256: `4cb7883b06acec0764aa1629127f407907bdcf407c9d90e76fa711a7ff028e98`.
