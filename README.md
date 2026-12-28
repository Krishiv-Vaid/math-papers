# Math Papers

**My mathematics research, collected in one place: two finished preprints and the open problems I'm turning to next**

Krishiv Vaid · Mathematics, University of Waterloo

---

## Where things stand

I've spent my time so far on two problems, and each now has a preprint, with code and certificates in its own repository. Their findings are [summarized below](#findings-so-far). I'm about to begin work on the [four Erdős problems](#next-problems) also collected here.

| Project | Result | Status | Links |
|---|---|---|---|
| **Sorting Pairs in Bins** | Exact minimum number of moves in Winkler's sorting puzzle for every size through 39, and for infinitely many larger sizes | Preprint, 25 December 2026. Not peer-reviewed. | [Paper](https://hexagonmath.org/2612.07537v1) · [Zenodo](https://doi.org/10.5281/zenodo.25618125) · [Repository](https://github.com/Krishiv-Vaid/winkler-pairs) |
| **Log-concavity of the *q*-*m*-Narayana numbers** | Computer-assisted proof of a conjecture of Rodelet–Causse and Tevlin | Preprint, 25 December 2026. Not peer-reviewed. | [Paper](https://doi.org/10.5281/zenodo.25618139) · [Repository](https://github.com/Krishiv-Vaid/q-narayana-log-concavity) |
| **Erdős #647, #307, #850, #7** | None yet | Up next | [Next problems](#next-problems) |

## Findings so far

Neither paper has been peer-reviewed, independently verified or fully formalized. In the terms of the [table below](#on-ai-assisted-mathematics), both results are *claimed*.

### Sorting Pairs in Bins

*Exact Values Through 39 and a Recurrence for Odd Sizes* · [winkler-pairs](https://github.com/Krishiv-Vaid/winkler-pairs)

**Problem.** In Winkler's puzzle, $n$ bins in a row hold two identical cards each. A move exchanges one card between two adjacent bins. What is the minimum number of moves, $a(n)$, that reverses the row? This is OEIS sequence [A013927](https://oeis.org/A013927).

**Findings.**

- **Exact values.** For $n\ge 2$, if the odd part of $n-1$ is at most 37 and $n\ne 6$, then $a(n)=\lceil n(2n-1)/3\rceil$, which matches Winkler's lower bound. The exception is $a(6)=23$. With $a(1)=0$, this settles every size through 39 and infinitely many beyond.
- **First open case closed.** An earlier preprint by Strehler listed 24 bins as the first open size. The answer is 376 moves.
- **Recurrence.** For every $m\ge 2$, $a(2m-1)\le a(m)+(2m-1)(m-1)$, so the excess over the lower bound cannot grow when passing from $m$ to $2m-1$ bins.

**Method.** The recurrence rests on showing that some optimal solution begins with a complete sweep. It is combined with 19 explicit certificates and a finite exclusion at six bins. The programs check the finite cases; the general argument is written out in the paper.

**Still open.** The first size not covered is 40. Whether 6 is the only exception is unresolved, and the paper reduces that question to even sizes.

### Coefficientwise log-concavity of the *q*-*m*-Narayana numbers

[q-narayana-log-concavity](https://github.com/Krishiv-Vaid/q-narayana-log-concavity)

**Problem.** Rodelet–Causse and Tevlin conjectured that each row $N_0,N_1,\dots,N_{n-m}$ of the *q*-*m*-Narayana numbers, which are polynomials in $q$, is log-concave coefficient by coefficient.

**Findings.**

- **Main theorem.** For all $0\le m\le n$ and $1\le k<n-m$, the polynomial $N_k^2-N_{k-1}N_{k+1}$ has no negative coefficients.
- **A route to an algebraic proof.** The paper conjectures a polynomial inequality that would remove the analytic part of the proof, and verifies it through layer 80 (1,791,740 certificates). That is evidence, not a proof.

**Method.** Exact integer certificates handle the first 32 positions at either end of each row and the low-degree coefficients everywhere. Cauchy's formula on a deformed contour, with bounds checked in real ball arithmetic, handles the rest.

**Caveats.** The proof relies essentially on Theorem 1.1 of a recent [preprint by Qin](https://arxiv.org/abs/2611.38062), which these computations do not verify. Green has a separate [preprint](https://hexagonmath.org/2612.04778v1) presenting a proof of the same conjecture by a different approach.

**AI use.** OpenAI Codex was used on both projects, and ChatGPT on the Winkler one, for certificate searches, drafting, code and running checks. Each paper has its own statement of what was used and how.

## About

This repository documents independent research on open mathematical problems and conjectures, mostly in number theory and combinatorics. Every project is set up to support the full research workflow:

- **Mathematical theory:** precise statements, definitions, literature reviews and (eventually) original arguments.
- **AI-assisted research:** Claude Code and similar tools are used for literature search, exploration, drafting and proof-checking assistance. They do not replace human understanding or verification.
- **Computational experimentation:** exact-arithmetic experiments to test hypotheses and find patterns.
- **Formal verification:** Lean 4 and Mathlib, where formalization is feasible and worthwhile.
- **Original contributions:** new lemmas, partial results, improved bounds, counterexamples or complete resolutions, written up as papers that can be reviewed independently.

## Research philosophy

The goal is to work on questions that are actually unresolved and, where possible, to produce new results, not just to reproduce known mathematics.

Two rules apply throughout:

1. **Every mathematical claim must be backed by a rigorous argument or a precise reference.**
2. **Computational evidence is never presented as a proof of a general statement.** A finite search can establish a finite statement, such as "no solution exists in a given range", or it can exhibit an example. It cannot establish non-existence over an infinite search space.

### On AI-assisted mathematics

AI systems now contribute to research mathematics in real ways. They have also produced many convincing-looking but wrong "proofs". This repository keeps the following categories separate and never merges them:

| Category | Meaning |
|---|---|
| Claimed | Someone, human or AI, has announced a result. Nothing more is implied. |
| Partial advance | A verified result that makes progress without resolving the problem. |
| Independently verified | Checked by qualified people other than the authors, or machine-checked against a reviewed formal statement. |
| Accepted resolution | Published after peer review and/or recognized by the relevant authority (e.g. a problem curator or prize committee). |

For example, this repository makes **no** claim about the status of the Riemann Hypothesis or the Navier–Stokes existence and smoothness problem. The Clay Mathematics Institute ([claymath.org](https://www.claymath.org/millennium-problems/)) is the authority on whether a Millennium Prize Problem has been solved, and a press report or an AI transcript is not.

The curator of [erdosproblems.com](https://www.erdosproblems.com) has written about the effect of AI-generated proof claims on that site ([*Changes*, T. F. Bloom, 6 October 2026](https://www.erdosproblems.com/forum/thread/blog:9)). In line with that post, any write-up produced here will be written and understood by a human, will state its sources, and will say exactly how AI was used.

## Next problems

I'm about to begin work on these four. So far each has background notes only, plus a literature review for #647. There are no results yet.

| # | Problem | Name | Area | Source | Status (checked 2026-11-24) |
|---|---|---|---|---|---|
| 1 | [Erdős #647](01-erdos-647-divisor-count/) | Divisor-count inequality: is there $n>24$ with $\max_{m<n}(m+\tau(m))\le n+2$? | Elementary / analytic number theory | [erdosproblems.com/647](https://www.erdosproblems.com/647) | **Open.** No $n>24$ known. Unrefereed searches report none up to $10^{22}$. **First up.** |
| 2 | [Erdős #307](02-erdos-307-prime-reciprocals/) | Prime reciprocal sums: finite sets of primes $P,Q$ with $\left(\sum_{p\in P}1/p\right)\left(\sum_{q\in Q}1/q\right)=1$? | Number theory, unit fractions | [erdosproblems.com/307](https://www.erdosproblems.com/307) | **Open.** No example known. |
| 3 | [Erdős #850](03-erdos-850-erdos-woods/) | Erdős–Woods conjecture: distinct $x,y$ with $x+i, y+i$ having the same prime factors for $i=0,1,2$? | Number theory, primes | [erdosproblems.com/850](https://www.erdosproblems.com/850) | **Open.** A "no" answer would follow from an explicit form of the *abc* conjecture. |
| 4 | [Erdős #7](04-erdos-007-odd-covering-systems/) | Odd covering problem: is there a distinct covering system with all moduli odd? | Number theory, covering systems | [erdosproblems.com/7](https://www.erdosproblems.com/7) | **Open.** The squarefree case is impossible (Balister–Bollobás–Morris–Sahasrabudhe–Tiba, 2022). |

**How status was checked.** On 6 October 2026, erdosproblems.com stopped displaying problem statuses. Statuses above come from the community database [teorth/erdosproblems](https://github.com/teorth/erdosproblems), which lists all four problems as *verifiable*: open, but if the answer is "yes", a single finite example would prove it. Each status was then cross-checked against the remarks on the problem page and recent literature. The site warns that its records may be out of date, so statuses must be re-checked before any claim of novelty. Details and caveats are in each project's README.

## Repository layout

```
math-papers/
├── README.md                    ← this file
├── LICENSE                      ← MIT (code) + CC BY 4.0 (papers and documentation)
├── .gitignore
├── 01-erdos-647-divisor-count/  ← first up
│   ├── README.md
│   ├── paper/                   ← LaTeX paper (main.tex, references.bib)
│   ├── research/                ← problem background, literature review
│   ├── proof/                   ← human-readable mathematical arguments (empty for now)
│   ├── lean/                    ← Lean 4 / Mathlib formalization (empty for now)
│   └── experiments/             ← computational experiments (empty for now)
├── 02-erdos-307-prime-reciprocals/
│   ├── README.md
│   ├── research/problem-background.md
│   └── paper/
├── 03-erdos-850-erdos-woods/
│   ├── README.md
│   ├── research/problem-background.md
│   └── paper/
├── 04-erdos-007-odd-covering-systems/
│   ├── README.md
│   ├── research/problem-background.md
│   └── paper/
└── templates/
    ├── research-paper-template.tex
    ├── references-template.bib
    └── problem-template.md
```

The two finished papers live in their own repositories, [winkler-pairs](https://github.com/Krishiv-Vaid/winkler-pairs) and [q-narayana-log-concavity](https://github.com/Krishiv-Vaid/q-narayana-log-concavity), with their code and certificates.

To start a new project, copy `templates/problem-template.md` into a new `NN-short-name/README.md` and `templates/research-paper-template.tex` into `NN-short-name/paper/main.tex`.

## Research tools

- **[Claude Code](https://claude.com/claude-code):** AI-assisted literature search, exploration, drafting and code.
- **Python:** exact integer arithmetic (`int`, `fractions.Fraction`), `sympy`, `gmpy2`.
- **[SageMath](https://www.sagemath.org/):** number-theoretic computation, where appropriate.
- **[Lean 4](https://lean-lang.org/) and [Mathlib](https://leanprover-community.github.io/):** formal verification. Formal statements of all four Erdős problems already exist in [google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures/tree/main/FormalConjectures/ErdosProblems).
- **LaTeX:** papers (`amsart`, BibTeX). Build with `latexmk -pdf -outdir=build main.tex`.
- **Git and GitHub:** version control and history.

## Standards

Every document in this repository must label each claim as one of the following:

1. **Established result:** a classical theorem, with a textbook or primary reference.
2. **Previously published result:** with a full citation to the peer-reviewed source.
3. **Reported but unrefereed:** preprints, forum posts and repositories, marked as such and not relied on without checking.
4. **New conjecture:** stated as a conjecture and never phrased as a fact.
5. **Computational observation:** with the exact range, method and code needed to reproduce it, and never generalized beyond what was computed.
6. **Original proven result:** with a complete proof in `proof/` or `paper/`.
7. **Formalized and independently verified:** with a Lean proof (no `sorry`, no unexplained axioms), the exact formal statement used, and a record of independent review.

A conjecture is **not** considered solved because an AI model produced a convincing-looking argument. Anything that is uncertain is marked **unverified**.

## Citing the problems

Following the request of erdosproblems.com, cite the original sources of Erdős for each problem, and acknowledge the website as

> T. F. Bloom, *Erdős Problem #N*, https://www.erdosproblems.com/N, accessed YYYY-MM-DD.

## License

Code is released under the MIT License. Papers and documentation are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).
