# The one-loop flow of projectable Hořava gravity in 3+1 dimensions: all its fixed points, and its end at λ = 1

**Arhan Canli** (Quantavane). Preprint, version 1.0, 24 December 2026: [`paper/main.pdf`](paper/main.pdf). Not peer reviewed.

Hořava gravity gives up Lorentz invariance at very short distances so that gravity becomes a renormalizable quantum theory. A. O. Barvinsky, A. V. Kurov and S. M. Sibiryakov computed how its couplings change with the momentum scale, at one loop ([arXiv:2110.14688](https://arxiv.org/abs/2110.14688)), and studied this flow numerically ([arXiv:2310.07841](https://arxiv.org/abs/2310.07841), [arXiv:2411.13574](https://arxiv.org/abs/2411.13574)). This work takes their beta functions as printed and proves statements about them, with computer assistance.

## Results
**Theorem 1.** The published lists of fixed points are complete: eight points at λ = ∞ and five at finite λ in the unitary region (λ < 1/3 or λ > 1), all five with 0 < λ < 1/3. There is no fixed point at finite λ > 1.

**Theorem 2.** The flow is singular at λ = 1. In the variables u_s, v₁(λ−1)^(5/2), v₂(λ−1)^(3/2), v₃(λ−1) it extends to λ = 1 and has an attracting end point there. On an open set of trajectories, towards the infrared,
- u_s → 0.0021255…,
- v₁, v₂, v₃ grow like (λ−1)^(−5/2), (λ−1)^(−3/2), (λ−1)^(−1),
- the gravitational coupling G/√ν₅ grows like (λ−1)^(−0.27415…).

**Theorem 3.** No trajectory has u_s ~ C(λ−1)^(241/448) together with v_a ~ c_a/(λ−1), the leading-order law of the literature, as its limit λ → 1⁺.

**Theorem 4.** There is a trajectory at λ = ∞ from the asymptotically free fixed point A to the fixed point B. The trajectories that leave A close to it, with λ > 1 finite, end at the point of Theorem 2.

## How this relates to the published work
- The authors found all 13 fixed points numerically and gave strong numerical evidence that there are no others. Theorem 1 is a proof of this. They also found the trajectory from A to B and the trajectories next to it numerically. Theorem 4 proves that the first one exists and shows where those close to it end.
- The leading-order law is derived in Appendix C of arXiv:2411.13574 from the leading terms at λ = 1. Footnote 16 there says that this is not guaranteed, because subleading terms can be enhanced by the other couplings. This is what happens. Numerically, their formulas describe u_s and G/√ν₅ to about ten per cent down to λ−1 ≈ 10⁻⁶. G/√ν₅ has its minimum near λ−1 = 10⁻⁷ and grows below it.
- Everything the authors say about larger λ−1 is untouched, in particular the hierarchy between the Planck mass and the scale of Lorentz violation, which uses λ = 1.01.

## Limits
- **One loop.** Near λ = 1 the running becomes fast and the one-loop approximation fails, on every trajectory of Theorem 2. The end point is a property of the one-loop equations, not a prediction of the theory. The source also says that the theory becomes strongly coupled there.
- **Scales.** For the typical value G/√ν₅ ~ 10⁻²⁰ at λ = 1.01 the momentum has to fall by a factor of about exp(10¹⁸) before λ = 1 is reached. In an observable range of scales λ practically does not move.
- Projectable theory, pure gravity, marginal operators only. Relevant operators change the flow at low momenta.
- **Input.** The 3143 coefficients were read from the printed appendix of arXiv:2110.14688v1, twice, with separate programs. We could not compare them with the authors' Mathematica notebook.
- Theorem 4 rests on one interval program, read a second time and compared with a separate numerical integration. The computer parts of Theorems 1 and 2 were done in two ways each, except the derivation of the four equations behind Theorem 1 (`gen.py`).

We have not found an earlier proof of these statements. Section 8 of the paper lists where we searched and what we did not open.

## Programs
Python 3.12 with `python-flint` 0.9.0 and `numpy`, a C and a C++ compiler. Every program except `norm.c` ends with `RESULT ALL CHECKS PASSED` or with an error. `gen.py`, `norm.c`, `recon.py` and `prep.py` prepare the equations and the data for the others. Each of the others contains a control (a wrong input that must be refused, or a known case that must come out right). The workflow `.github/workflows/checks.yml` runs all of them. Details are in `programs/README.txt`.

| Program | What it does |
|---|---|
| `cert_q.py`, `endpoint_second.py` | the end point at λ = 1, two separate programs; the second also Theorem 3 |
| `gen.py`, `lift.py` | the fixed point equations; existence of the 13 points |
| `norm.c`, `recon.py`, `verify_elim.py` | the polynomials of degree 285 and 511 that contain all fixed points, and the proof that they are right |
| `count.py`, `unique.py` | the count of their zeros; exactly one solution at each |
| `prep.py`, `orbit.cpp`, `cert_end.py` | the trajectories from A to B and from B to the end point, interval arithmetic |
| `trajectory.py` | numerical: Table 1 and the numbers of Sections 3 and 4 |

## Status
Not peer reviewed, and nobody outside the project has checked it. The proofs have not been formalized in a proof assistant. AI tools were used for assistance in all parts of this work: finding and writing the proofs, the programs, the literature search, the internal checks and the text. The author takes responsibility for the content.

## Licence
Copyright (c) 2026 Arhan Canli (Quantavane). Text: CC BY 4.0 (`LICENSE`). Programs: MIT (`LICENSE-CODE`). The numbers in `programs/betas.txt` are those of Appendix A.2 of arXiv:2110.14688 and belong to the authors of that paper.
