# Computing Quintic Residue Symbols Without Factoring
## A Lean-verified implementation

This note describes a reference calculator for the quintic residue symbol in the ring of integers of Q(ζ₅). It accepts a numerator and denominator as four integer coordinates and returns an exponent from 0 to 4. The computation does not factor the denominator. Lean checks that the returned exponent agrees with the ideal-theoretic definition for every admissible input.

The factorization-free approach goes back to [Scheidler and Williams (1995), especially Algorithm 6.2](https://pages.cpsc.ucalgary.ca/~rscheidl/Papers/m5.pdf#page=13). The contribution here is an executable reference with an end-to-end correctness proof, together with exact test vectors and performance measurements for public inputs. This is a separate result from the Fifth42 near-miss proof.

### Specification

Let ζ be a primitive fifth root of unity, R = ℤ[ζ], and π = 1 − ζ. The input consists of two elements a and b of R, with b not divisible by π and no prime ideal dividing both a and b. This includes unit denominators. The intended value is the product of the quintic power-residue symbols at all prime ideals dividing (b), weighted by their multiplicities in that ideal. This factorization appears in the specification, not in the evaluator.

In Lean, `QuinticDescent.tag_correct` states that for every pair satisfying this contract, `tag a b` returns `tag j swaps` for some `j < 5`, and ζʲ equals the ideal quintic residue symbol. The theorem does not assume an input factorization, supply the normalization digits, or assume the run succeeds. It does not characterize every error on inputs outside the contract. In particular, a zero exponent on a composite denominator need not establish that the numerator is a fifth power modulo that denominator: individual prime-ideal contributions can cancel.

### Algorithm and proof

1. **Find a remainder.** The evaluator uses the four coefficients of a times the adjugate of b, with a fifth coefficient set to zero. Shifting all five coordinates together gives five rounding breakpoints. The returned remainder minimizes the norm over those candidates, retaining the first in a tie. Lean proves that at least one candidate satisfies N(remainder) ≤ (25/64) N(b). The proof averages squared differences of the shifted residues and then moves a suitable shift to a tested breakpoint. This bound controls the number of descent steps, not the total bit complexity.
2. **Normalize and swap.** Strip exact powers of π from the remainder and use base-five digits of the unit modulo π⁶ to obtain a primary associate. The proof links the digit finder to the ring of integers, proves it succeeds on every π-unit, and verifies the primary reciprocity swap using the global Hilbert product formula. The correction laws reduce to a small calculation at three prime ideals of norm 11; the proof lifts these calculations to arbitrary primary digit vectors.
3. **Keep an invariant.** The already accumulated power of ζ times the symbol of the remaining pair equals the original symbol. At each recursive call the denominator norm becomes less than half its previous value. Lean uses this inequality to show that the executable’s bit-length step budget suffices. At a unit denominator, the pending symbol is one.

The build used Lean 4.36.0, [NYLL at `30a1787`](https://github.com/n-yamaguchi-0729/NYLL/tree/30a178706c4828aa2c8e8d5c494c785be842af82), and [Mathlib at `fc4f59e`](https://github.com/leanprover-community/mathlib4/tree/fc4f59e577feb1a4956671bc04ac18aaaf8cd842). NYLL supplies the Hilbert product formula and the comparison with ideal power-residue symbols; the proof builds on those results. All 26 project modules rebuilt from source against the pinned compiled dependencies. The axiom audit for `tag_correct` reports `propext`, `Classical.choice`, and `Quot.sound` only.

### Public-input benchmarks

All 90 synthetic cases matched an independent GMP oracle that used the known prime factors and their residue maps. The sample contains ten composite denominators, with two split-prime factors each. The table shows the median of per-input medians over 16 ordinary numerators per row. The other ten cases were matched timing controls. Measurements were single-core on an AMD EPYC 9V74.

| Nominal denominator norm size | Compiled Lean | GMP descent | GMP with factors supplied |
| ---: | ---: | ---: | ---: |
| 512 bits | 50.83 ms | 8.94 ms | 0.017 ms |
| 1,024 bits | 107.9 ms | 19.84 ms | 0.100 ms |
| 2,048 bits | 274.4 ms | 60.64 ms | 0.649 ms |
| 3,072 bits | 512.1 ms | 127.7 ms | 2.156 ms |
| 4,096 bits | 859.6 ms | 237.1 ms | 4.971 ms |

The last column excludes factoring. In a separate paired run, a GMP variant that updated the remainder across rounding candidates and used a quartic norm formula reduced the 4,096-bit median from 242.8 ms to 130.8 ms. It matched the original on the final tag and swap count in all 90 cases, and matched the selected quotient, remainder and norm in 30,000 small exact comparisons. The Lean theorem covers the Lean evaluator, not either GMP port.

### Use and limitations

The tool’s immediate use is as a checked reference for public test vectors and for cross-checking other implementations. Correctness does not imply constant-time execution. For two numerators of matching coefficient sizes, against the same 4,086-bit denominator and with the same output tag, Lean took median times of 0.858 ms and 890.5 ms. Those runs used one and 659 descent steps. The comparison demonstrates timing dependence, not secret recovery or a practical attack on a protocol. The programs are for research on public inputs, not encryption, authentication, or secret-key processing.

### Reproduction status

The proof artifact starts at `QuinticCorrect.lean`, with the mathematical specification in `QuinticSpec.lean` and the evaluator in `QuinticDescent.lean`. Its `check-proof.sh` rebuilds the modules against the pinned dependencies. The two benchmark artifacts contain source, public input vectors, raw timing CSVs and scripts for reproducing the medians. This branch contains the note only; the proof and benchmark archives are separate. An independent rebuild and timing reproduction are still outstanding.

An OpenAI assistant was used to develop and check the formalization, build the benchmarks, and draft this note.
