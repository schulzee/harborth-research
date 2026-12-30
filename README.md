# Harborth's Conjecture & Bipartite Crossing Numbers: Research Program Hub

**Author:** Thomas Schulze  
**Hub Repository:** [`schulzee/harborth-research`](https://github.com/schulzee/harborth-research)  
**Release:** `v2.3.2` (published archive; metadata & frontier summary synced `2026-12-25`)

This repository is the master front door, scoreboard, dependency map, and compiled preprint archive (`papers/`) for our standalone, machine-checkable research program on **Harborth's conjecture** (1971) for complete tripartite crossing numbers $\mathrm{cr}(K_{l,m,n}) = H(l,m,n)$ and its structural coupling to **Zarankiewicz's conjecture** $\mathrm{cr}(K_{m,n}) = Z(m,n)$.

> **Important Epistemic & AI-Provenance Notice:**
> **New (2026-12-29): a proof of Harborth's formula for ALL $l,m,n \ge 1$**, for the ordinary, the rectilinear and the independent odd crossing number, in [`harborth-klmn`](https://github.com/schulzee/harborth-klmn) ([doi:10.5281/zenodo.25761030](https://doi.org/10.5281/zenodo.25761030), [hexagon:2612.11402](https://hexagonmath.org/abs/2612.11402)). All three values are **formally verified in Lean 4** (standard axioms only). Version 1.1.0 (2026-12-30) also gives exact credit for the methods of OpenAI and of Schaefer and Štefankovič that the proof uses. Two blind automated referees accepted the paper; no human mathematician has refereed the paper or the Lean definitions yet. The rest of this page describes the earlier work; statements there that call the general conjecture open are out of date.
> **Earlier papers.** Published with complete proofs (computer-free, no Zarankiewicz input, ordinary and rectilinear $\mathrm{cr} = \overline{\mathrm{cr}} = H$, **NOT** $\mathrm{iocr}$): every $K_{l,m,n}$ with a part of size at most four and further cases in [`harborth-k3mn-k4mn`](https://github.com/schulzee/harborth-k3mn-k4mn); every $K_{l,m,n}$ with a part of size **five, six or seven**, $K_{8,8..12,n}$ for all $n$, $K_{9,9..11,n}$ and $K_{10,10,n}$ for odd $n$, and $K_{10,10,10} = 4200$ in [`harborth-k5mn-k6mn-k7mn`](https://github.com/schulzee/harborth-k5mn-k6mn-k7mn) (**new, 2026-12-25**). In order of the number of vertices, the first graph not covered by these two papers is $K_{9,9,12}$. Zarankiewicz's conjecture was proved by OpenAI in 2026 ([`openai/math`](https://github.com/openai/math), with a Lean 4 formalization); we do not use it in these two papers.
> All theorems, Lean 4 formalizations, exact integer SDP/LP certificates, SAT/LRAT proofs, pure-Python standard-library verification suites, and manuscripts across this program were produced with substantial assistance from automated AI mathematical reasoning systems. Throughout this hub, `[2-ref]` denotes independent blind verification by two distinct AI referee model families, `[1-ref]` denotes audit by one independent AI referee model, and `[unref]` denotes an exploratory or un-audited diagnostic. **`[2-ref]` automated AI review remains strictly distinct from independent human peer review; none of the papers or verification suites in this series have yet undergone human peer review.** Independent human verification is strongly encouraged.

---

## 1. Master Research Scoreboard

For complete tripartite graphs $K_{l,m,n}$, Harborth's formula is

$$H(l,m,n) = z(l)z(m) + z(m)z(n) + z(n)z(l) + z(l)\left\lfloor \frac{mn}{2} \right\rfloor + z(m)\left\lfloor \frac{nl}{2} \right\rfloor + z(n)\left\lfloor \frac{lm}{2} \right\rfloor, \quad z(k) := \left\lfloor \frac{k}{2} \right\rfloor \left\lfloor \frac{k-1}{2} \right\rfloor.$$

All decimal lower bounds below are **strictly truncated (rounded down)** from certified exact rational fractions.

| Research Track | Headline Verified Result | Dependencies | Audit Level | Primary Repository |
|---|---|---|---|---|
| **ALL $K_{l,m,n}$ (new)** | **$\mathrm{cr}(K_{l,m,n}) = \overline{\mathrm{cr}}(K_{l,m,n}) = \mathrm{iocr}(K_{l,m,n}) = H(l,m,n)$ for all $l,m,n \ge 1$**: complete algebraic proof (83 pp.), and a Lean 4 proof for all three values | **Self-contained** (no known crossing number as input) | `[2-ref]` + Lean 4.33.1; human review pending | [`harborth-klmn`](https://github.com/schulzee/harborth-klmn) (`v1.1.0`, DOI `10.5281/zenodo.25761030`) |
| **ALL $K_{3,m,n}$, ALL $K_{4,m,n}$, All-Odd $K_{5,2a+1,2b+1}$, Five-Row Families, & $K_{6,6,6} = 432$** | **100% self-contained, computer-free 35-page proof** via characteristic-$2$ exterior squares & Condition~I reduction (Thm. 1.1): **$\mathrm{cr}(K_{3,m,n}) = \overline{\mathrm{cr}}(K_{3,m,n}) = H(3,m,n)$** and **$\mathrm{cr}(K_{4,m,n}) = \overline{\mathrm{cr}}(K_{4,m,n}) = H(4,m,n)$** for **ALL $m, n \ge 1$**, **ALL-ODD $K_{5,2a+1,2b+1}$** ($\forall a,b \ge 0$), **$K_{5,2d,2h+1}$** ($1 \le d \le 5, h \ge 1$), **$K_{5,2b,2c}$** ($1 \le b,c \le 5$), **balanced $K_{6,6,6} = 432$** (Cor. 1.5), and **all-$d$ convex $K_{5,2d,2h+1}$** — covering every $K_{l,m,n}$ with $\le 19$ vertices in `v1.0.2`. *(Subsequent `[2-ref]` advances summarized below extend exact ordinary & rectilinear $\mathrm{cr} = \overline{\mathrm{cr}} = H$ through all $K_{5..7,m,n}$, $K_{8,8..10,n}$, $K_{9,9,2h+1}$, and all-size convex drawings, moving the unique smallest open graph to $K_{9,9,10}$ on $28$ vertices.)* | **Self-contained classical lower bound** (published straight-line upper bounds; zero computers; zero unrefereed external preprints; ordinary $\mathrm{cr}/\overline{\mathrm{cr}}$ on good drawings, not $\mathrm{iocr}$) | `[2-ref]` | [`harborth-k3mn-k4mn`](https://github.com/schulzee/harborth-k3mn-k4mn) (`v1.0.4`, DOI `10.5281/zenodo.25142836`) |
| **Complete Two-Parameter Family $K_{2,m,n}$ & Classical Zarankiewicz** | **100% self-contained computer-free lower-bound proof** of classical & rectilinear $\mathrm{cr}(K_{2,m,n}) = \overline{\mathrm{cr}}(K_{2,m,n}) = H(2,m,n)$ for **all $m, n \ge 1$**, plus independent self-contained classical Zarankiewicz re-derivation $\mathrm{cr}(K_{m,n}) = \overline{\mathrm{cr}}(K_{m,n}) = Z(m,n)$ (no priority claim over OpenAI 2026 or `[SS26]` §9), $K_{1,m,n}$, $K_{1,1,m,n}$ (mod `arXiv:2201.09465`), short combinatorial rectilinear bridge, and stronger $\mathrm{iocr}(K_{2,m,n}) = H(2,m,n)$ (mod `[SS26]`) | **Self-contained classical lower bound** (published straight-line upper bounds; zero unrefereed external preprints; $\mathrm{iocr}$ mod `[SS26]`) | `[1-ref]` + Lean 4.33.1 | [`harborth-k2mn`](https://github.com/schulzee/harborth-k2mn) (`v2.0.0`, DOI `10.5281/zenodo.24972788`) |
| **Complete Infinite Family $K_{3,3,n}$** | **Unconditional classical $\mathrm{cr}(K_{3,3,n}) = H(3,3,n)$ for ALL $n \ge 1$** (zero SAT; plus conditional $\mathrm{iocr}(K_{3,3,n}) = H(3,3,n)$) | **Unconditional classical** (Kleitman 1970 + Tutte 1970 only; ZERO `[SS26]`) | `[2-ref]` | [`harborth-k33n`](https://github.com/schulzee/harborth-k33n) (`v1.1.1`, DOI `10.5281/zenodo.24724221`) |
| **Both $S = 7$ Infinite Families ($K_{2,5,n}$ & $K_{3,4,n}$), Woodall Horizons $K_{2,5,1..10}$ & $K_{3,4,1..10}$, $K_{3,5,5}=92$, Even $K_{4,4,2r}$, & Level-3 $K_{7,n}$** | **Both** non-trivial $S = 7$ infinite families ($K_{2,5,n}$ and $K_{3,4,n}$, all $n \ge 1$, zero finite gap) reduced cleanly to $K_{7,n}$ Zarankiewicz (`1,970` + `13,605` `lrat-check`, Odd-Parity PSD Bonus Theorem); **unconditional classical** $\mathrm{cr}(K_{2,5,1..10})$, $\mathrm{cr}(K_{3,4,1..10})$, $\mathrm{cr}(K_{3,5,5}) = \overline{\mathrm{cr}}(K_{3,5,5}) = 92$; zero-gap even $K_{4,4,2r}$ (`AllEvenGapCollapse.lean`); `75.3 KB` pure-stdlib Level-3 $K_{7,n}/K_{8,n}$ cert | **Unconditional classical** for finite horizons & $K_{3,5,5}$ (ZERO `[SS26]`, ZERO `atlas6`); infinite bridges conditional on $K_{7,k}$ Zarankiewicz | `[1-ref]` + Lean 4.33.1 | [`harborth-k25n-k34n-k355`](https://github.com/schulzee/harborth-k25n-k34n-k355) (`v2.0.0`) |
| **4th Woodall Horizon $K_{2,6,1..10}$, Zero-Gap Even $K_{2,6,2r}$, Exact $\rho_A \le 1$ on $K_{2,4,2c}$, 3-Axis All-Even Reduction, & Antipodal Shellability** | **Complete 4th unconditional classical Woodall horizon** $\mathrm{cr}(K_{2,6,6..10}) = 108, 150, 192, 246, 300$ (`238` `lrat-check`, `383` `int64` BM, `309` Farkas duals) + zero-gap even $K_{2,6,2r}$ collapse; unconditional exact $\rho_A \le 1$ on all $K_{2,4,2c}$ ($c \ge 1$) + universal weighted peeling; Lean 4.33.1 3-Axis All-Even Reduction & Antipodally-Shellable Harborth/Zarankiewicz (Kuratowski only) + Felsner-type $K_{3,3,3}/K_{3,3,4}$ obstructions | **Unconditional classical** (ZERO `[SS26]`, ZERO `atlas6`; even $K_{2,6,2r}$ bridge conditional on $K_{8,k}$ Zarankiewicz) | `[1-ref]` + Lean 4.33.1 | [`harborth-k26n-k24n-bridges`](https://github.com/schulzee/harborth-k26n-k24n-bridges) (`main` live) |
| **Unconditional Woodall Horizon $K_{4,4,4..10}$ + Peeling & Collapse** | **Unconditional classical $\mathrm{cr}(K_{4,4,n}) = H(4,4,n)$ for all $n \le 10$**: `60, 92, 124, 168, 212, 268, 324`; General Reversed-Pair Peeling ($\forall K_{l,m,n}$, Lean 4.33.1); Even-Part Horizon Collapse (Lean 4.33.1); $D_8 - 6J$ non-copositivity ($461/77 < 6$) | **Unconditional classical** (Kleitman 1970 + Woodall 1993 + Tutte; ZERO `[SS26]`, ZERO `atlas6`) | `[1-ref]` + Lean 4.33.1 | [`harborth-k444-k446`](https://github.com/schulzee/harborth-k444-k446) (`v1.0.0`) & [`harborth-k44n-woodall-horizon`](https://github.com/schulzee/harborth-k44n-woodall-horizon) (`v1.0.0`) |
| **Asymptotic Balanced $K_{n,n,n}$ (Flag Algebras)** | General topological $\liminf \mathrm{cr}(K_{n,n,n})/H(n,n,n)$: **`> 0.9562824061`** (Pure), **`> 0.9588895695`** (Balogh et al. `0.96936`), **`> 0.9661213341`** ($+G_1$ Zarankiewicz); $m=8$ bipartite $\gamma_8^{\mathrm{v2}}(0) > 0.9580923811$; exact stability refutations (Thms. 1.6–1.8) | Pure / Balogh / $+G_1$ Zarankiewicz (labeled explicitly) | `[2-ref]` | [`harborth-knnn-flag`](https://github.com/schulzee/harborth-knnn-flag) (`v3.1.0`, DOI `10.5281/zenodo.24775986`) |
| **Asymptotic $K_{l,m,n}$ (Zero-Flag / Pure Math)** | Zero-computer pure-math bounds (mod. `[SS26]`): $\liminf \mathrm{iocr}/H \ge 389/500 = \mathbf{0.778000}$ ($> 7/9$) and $\liminf \mathrm{cr}/H \ge 427{,}001/540{,}000 > \mathbf{0.7907425}$. *(Superseded by subsequent `[2-ref]` zero-flag bounds summarized below reaching $> 0.92796835$ computer-free / $> 0.93428980$ computer-certified good $\mathrm{cr}$ and $0.929741$ unconditional uniform $\mathrm{iocr}$.)* | Stated bipartite Zarankiewicz / `[SS26]` assumptions | `[2-ref]` / `[1-ref]` | [`harborth-knnn-pure`](https://github.com/schulzee/harborth-knnn-pure) (`v2.0.0`, DOI `10.5281/zenodo.24777721`) |
| **Unbalanced Polynomial Detectors (Conjecture D)** | Universal transitive local detector over every field & all-box classical $\mathrm{cr}(K_{l,m,N}) \ge \dim S(l,m,N)$ to infinity; arbitrary-tournament all $N \ge 5$ at $e_2 \le 2$ (Lean 4.33.1), all $e_2 \le 4$ through $N = 21$, complete $N \le 15$ & $N = 17$, Universal Zero-Bulk $(e_2+3)$ pole coalescing, pure-math arbitrary-quotient 3-module blowups $Q[M_1,\dots,M_{2m}]$ at $e_2 = 3$ ($\forall m \ge 2$), AND **first-ever unconditional all $e_2 \ge 1$ infinite-family resolution** ($e_2 = 1, 2, 3, \dots \to \infty$, arbitrary $(e_2+3)$ tournament $M_0$, unipotent-pencil $Q$ incl. $T_{2^k}$) (25 zero-SAT verifiers) | Pure algebraic core & classical $\mathrm{cr}$ self-contained; $\mathrm{iocr}$ corollaries mod. `[SS26]` Lem. 2.1 | `[1-ref]` + Lean 4.33.1 | [`harborth-conjd`](https://github.com/schulzee/harborth-conjd) (`v6.0.0`, DOI `10.5281/zenodo.24775758`) |
| **Structural Barriers & Negative-Results Atlas** | **10 audited barrier categories (`[1-ref]`, 10 pure-stdlib verifiers / 45 sections in `17.81s`, zero floats/NumPy/NetworkX):** Categories I–IX plus **Category X** (exact universal `4/9` Tutte–Wu dual-check fractional packing ceiling, algebraic rigidity of universally-isotropic $\widehat{S}$ & Kernel Localization refutation, Harborth 1976 crossing-parity non-invariance & `+0` parity-deletion ILP ceiling, and Three-Hole Compression reverse-inequality blowup `29 > 25` & `28 > 25` + optimal nonzero surplus transfer $\sum E = \sum F > 0$) | **Unconditional** (pure-Python stdlib + Euler $V-E+F=2$ + built-in LRAT) | `[1-ref]` (all 10 categories) | [`harborth-barrier-atlas`](https://github.com/schulzee/harborth-barrier-atlas) (`v5.0.0`) |

### Immediate Conditional Consequences of OpenAI's (Unrefereed) Zarankiewicz Claim

Independently of our self-contained classical re-derivation in `harborth-k2mn` Corollary 4.1, assuming OpenAI's (currently unrefereed) 2026 bipartite Zarankiewicz theorem $\mathrm{cr}(K_{m,n}) = Z(m,n)$ for all $m,n \ge 1$ immediately implies:
1. **$K_{1,m,n}$ for all $m, n \ge 1$** (Ho 2008; Yang–Wang 2021);
2. **$K_{1,1,m,n}$ for all $m, n \ge 1$** — even–even from Zarankiewicz alone, and whenever at least one of $m,n$ is odd via Yang–Lu–Chen–Yang (`arXiv:2201.09465`, Cor. 3) combined with our $K_{2,m,n}$ theorem (`harborth-k2mn`);
3. **Our all $n$ ($n \ge 1$, zero finite gap) $K_{2,5,n}$ and $K_{3,4,n}$ bridges** in `harborth-k25n-k34n-k355` (`v2.0.0`), making $K_{3,4,n}$ a second $l = 3$ infinite Harborth family alongside unconditional $K_{3,3,n}$;
4. **Our $m=7$ tripartite / $m=8$ bipartite flag-algebra bound $\liminf \mathrm{cr}(K_{n,n,n})/H(n,n,n) > 0.9661213341$** in `harborth-knnn-flag` (`v3.1.0`), conditioned on $K_{n,2n}$ Zarankiewicz.

---

## Subsequent [2-ref] Program Advances (2026-12-22, Pending Standalone Packaging & Human Peer Review)

Since the first eleven standalone releases archived in `papers/`, the following milestones have each passed `[2-ref]` independent blind audit by two distinct AI referee model families (`0 FATAL, 0 MAJOR`). **They remain distinct from independent human peer review and do not yet carry standalone GitHub release tags or Zenodo DOIs.** Throughout, ordinary topological $\mathrm{cr}$ and rectilinear $\overline{\mathrm{cr}}$ (good drawings) are strictly distinguished from arbitrary-drawing $\mathrm{iocr}$, and unconditional / zero-Zarankiewicz theorems are strictly separated from conditional inputs.

- **Exact Families (Ordinary $\mathrm{cr} = \overline{\mathrm{cr}} = H$ ONLY, NOT $\mathrm{iocr}$; Computer-Free, Zero Zarankiewicz):**
  - **Now published** in [`harborth-k5mn-k6mn-k7mn`](https://github.com/schulzee/harborth-k5mn-k6mn-k7mn): all $K_{5,m,n}$, $K_{6,m,n}$, $K_{7,m,n}$, $K_{8,8..12,n}$, $K_{9,9..11,2h+1}$, $K_{10,10,2h+1}$ and $K_{10,10,10}$.
  - Not yet packaged: a 25-page manuscript with arbitrary non-transitive $\mathbb{F}_2$-tournament detectors and **all-size 1-page (convex) Harborth** for every $K_{l,m,n}$.
- **Computer-Free Zero-Zarankiewicz Asymptotic & Zero-Error Finite Good-Drawing Bounds ($\mathrm{cr}/\overline{\mathrm{cr}}$, NOT $\mathrm{iocr}$):**
  - Asymmetric pure-$C$ $\epsilon$-degeneration yields balanced $\mathrm{cr}(K_{2r_0,2r_0,2r_0}) > 0.92796835\,H - O(r_0^3)$ (exact rational $957{,}822{,}165{,}815{,}291 / 1{,}032{,}171{,}152{,}000{,}000\,H - O(r_0^3)$), unconditional discharge of single-axis hypothesis `(H_c)` ($c = 59/64$), and self-contained even bipartite Zarankiewicz $\mathrm{cr}(K_{2a,2b}) = \overline{\mathrm{cr}}(K_{2a,2b}) = Z(2a,2b)$.
  - Unified pure-$C$ + twin-clone Hermite Gap degeneration gives the **zero-error finite bound** $\mathrm{cr}(K_{2r_0,2r_0,2r_0}) > (44{,}025{,}973 / 48{,}046{,}875)\,H > 0.9163129\,H$ for every $r_0 \ge 2$.
- **Exact-Rational Computer-Certified (Zero Flag-Algebra SDP) Good-Drawing $\mathrm{cr}/H$:**
  - Balanced $\mathrm{cr}(K_{n,n,n})/H > 0.93428980$ (conditional on `(CP),(EZ),(TC),(CS),(VW)`; Dirac witness $0.93450585$).
  - Uniform all-aspect-ratio & all-8-parity (plus zero-error finite all-even) bound $\mathrm{cr}/H > 0.934051208133489438$ ($934{,}051{,}208{,}133{,}489{,}438 / 10^{18}$, uniquely minimized at balance; conditional on even-even Zarankiewicz `(EZ)`).
- **Arbitrary-Drawing Independent Odd Crossing Number $\mathrm{iocr}/H$:**
  - **Unconditional (zero Zarankiewicz, zero good-drawing assumption, zero flag-algebra SDP):** uniform all-aspect-ratio & all-8-parity $\mathrm{iocr}/H \ge 929{,}741 / 1{,}000{,}000 = 0.929741$ (fused; balanced $> 0.92974418$) and $\ge 461{,}889 / 500{,}000 = 0.923778$ (pure), with unconditional split-hitting floors $p_{(2,2)} \ge 31{,}361 / 51{,}200 = 0.61251953125$, $p_{(3,3)} > 0.77882016$, and $p_{(4,4)} > 0.86480552$.
  - **Conditional on cluster-pole input `(CP)` (explicitly disclosing that `(CP)` across all $3 \le q \le s \le p$ with uniform $O((q+s+p)^3)$ error logically implies asymptotic $\mathrm{iocr}$ Zarankiewicz and exact `(EZ)` via twin-cloning):** balanced $\mathrm{iocr}/H > 0.93004265$ (fused; $> 0.92414187$ pure) and uniform all-aspect & all-8-parity $\mathrm{iocr}/H \ge 465{,}019 / 500{,}000 = 0.930038$ (fused; $0.924139$ pure).
- **Exact Characteristic-$2$ Condition I & Simultaneous Jet Toolkits (Ordinary/Rectilinear ONLY, Zero Zarankiewicz):**
  - Universal computer-free $L = 1$ exclusion across all $a,d \ge 2, h \ge 1$; mixed-sector simultaneous paired-contact jet elimination and all-size 4-ray mixed-sector closure ($d_2 = 0$); self-contained `AB`/`AC`/`BC` $g = 0$ families ($3/16$ balanced leading coefficient); four all-$h$ spoke-independent $264 \times 264$ $L = 2$ extension closures on $K_{9,10,2h+1}$; and zero-concurrency bent-polyline Harborth-optimal certificates on $K_{9,9,10}$ ($w = 3136$).
- **Characteristic-$0$ / $\mathrm{char} \ne 2$ Mixed-Contact, Square-Zero Face Algebra, & Global All-8-Parity Signed Factorization (Ordinary/Rectilinear ONLY, Zero Zarankiewicz):**
  - Exact zero-deficit ordered mixed-contact formula `(M)` on `EEE`/`OOO`; shift-invariant face-operator algebra terminating at square-zero $N_f^2 = 0$ with unconditional rank-$1$ and rank-$2$ exclusion on $\ker R$; global $\mathrm{char}\,K \ne 2$ all-8-parity good-drawing signed factorization $X_P^t \Delta X_Q = -R^t Y$ across `EEE`/`OOO`/`OOE`/`OEE` with exact parity-specific kernel bounds; and explicit rank-$4$ and tensor-rank-$6$ $\ker R$ obstructions.
- **Paired-Laurent `[C; t^3 B]` & Closed-Form `[t^{-2}]B` Saturation Calculus (Ordinary/Rectilinear Condition I ONLY, Zero Zarankiewicz):**
  - Exact closed-form all-$(a,d)$ $[t^{-2}]B$ master formula on balanced axis switch/reflection orbits; Ping-Pong / $\Psi_N$-Swap / reverse-induction reduction with computer-free saturation bases ($a=2, d=2, (3,3), (3,4)$); and symbolic triple-crossing-free $R = 6565$ circle obstructions ($\mathrm{rank}_{\mathrm{gen}}(B) = 15/39$, $d_0 = 9$, $d_1 = 1 > 0$ in the mirror chart while full $\mathrm{rank}(C) = 49/49$).
- **All-8-Parity Clone Bridge & Fiber-Moment Barriers:**
  - Exact all-8-parity twin-clone bridge with universal gap bound $\delta < N^2/16$ (and exact $\delta = 0$ and quadratic-loss criteria); unconditional fiber-moment barriers proving $c_{\mathrm{sym}}^* \ge 2.4130175$ (relaxed 3-branch inequality) and $c_{\mathrm{ret}} \ge c_{\mathrm{ret}}^y \ge 7/3$ (retained-$r_{\mathrm{sym}}$ 3-line functional), isolating the remaining open interval $[7/3, 2.4926]$.

---

## 2. Complete Repository & Zenodo Archive Directory

All **thirteen** standalone repositories carry `paper/` and `SHA256SUMS`. The first eleven also carry `verifiers/`; number 12 is computer-free and has no verifier; number 13 carries a Lean 4 project:

| # | Repository | Latest Release | Zenodo DOI | Compiled Paper in `papers/` | Scope |
|---|---|---|---|---|---|
| 1 | [`schulzee/harborth-k3mn-k4mn`](https://github.com/schulzee/harborth-k3mn-k4mn) | [`v1.0.4`](https://github.com/schulzee/harborth-k3mn-k4mn/releases/tag/v1.0.4) | [`10.5281/zenodo.25142836`](https://doi.org/10.5281/zenodo.25142836) | [`papers/paper_k3mn_k4mn.pdf`](papers/paper_k3mn_k4mn.pdf) | **NEW HEADLINE (35 pp., computer-free).** Self-contained proof of Condition~I reduction for all $K_{l,m,n}$, **ALL $K_{3,m,n}$ & $K_{1,m,n}$**, **ALL $K_{4,m,n}$ & all-odd $K_{5,2a+1,2b+1}$**, **$K_{5,2..10,2h+1}$**, **balanced $K_{6,6,6}=432$** (Cor. 1.5), and **all-$d$ convex $K_{5,2d,2h+1}$** (with self-contained Appendix A for $K_{2,m,n}$). |
| 2 | [`schulzee/harborth-barrier-atlas`](https://github.com/schulzee/harborth-barrier-atlas) | [`v5.0.0`](https://github.com/schulzee/harborth-barrier-atlas/releases/tag/v5.0.0) | — | [`papers/paper_barrier_atlas.pdf`](papers/paper_barrier_atlas.pdf) | **32 pp.** Master synthesis + all **10 proved barrier categories** (`10` pure-stdlib verifiers / `45` sections in `17.81s`). |
| 3 | [`schulzee/harborth-k2mn`](https://github.com/schulzee/harborth-k2mn) | [`v2.0.0`](https://github.com/schulzee/harborth-k2mn/releases/tag/v2.0.0) | [`10.5281/zenodo.24972788`](https://doi.org/10.5281/zenodo.24972788) | [`papers/paper_k2mn.pdf`](papers/paper_k2mn.pdf) | **16 pp. pure math.** Self-contained classical & rectilinear lower-bound proof of $\mathrm{cr}(K_{2,m,n}) = H(2,m,n)$ ($\forall m,n \ge 1$), classical Zarankiewicz $\mathrm{cr}(K_{m,n}) = Z(m,n)$, $K_{1,m,n}$, $K_{1,1,m,n}$, combinatorial rectilinear bridge, and $\mathrm{iocr}$ mod `[SS26]`. |
| 4 | [`schulzee/harborth-k25n-k34n-k355`](https://github.com/schulzee/harborth-k25n-k34n-k355) | [`v2.0.0`](https://github.com/schulzee/harborth-k25n-k34n-k355/releases/tag/v2.0.0) | — | [`papers/paper_k25n_k34n_k355.pdf`](papers/paper_k25n_k34n_k355.pdf) | **19 pp.** **Both** $S = 7$ Zarankiewicz-to-Harborth bridges ($K_{2,5,n}$ & $K_{3,4,n}$, all $n \ge 1$, zero gap), unconditional $\mathrm{cr}(K_{2,5,1..10})$, $\mathrm{cr}(K_{3,4,1..10})$, $\mathrm{cr}(K_{3,5,5}) = 92$, zero-gap even $K_{4,4,2r}$ (Lean 4), & Level-3 $K_{7,n}/K_{8,n}$ cert. |
| 5 | [`schulzee/harborth-k26n-k24n-bridges`](https://github.com/schulzee/harborth-k26n-k24n-bridges) | `main` (`v1.0.0` ready) | — | [`papers/paper_k26n_k24n_bridges.pdf`](papers/paper_k26n_k24n_bridges.pdf) | **9 pp.** Complete 4th unconditional Woodall horizon $\mathrm{cr}(K_{2,6,1..10})$, zero-gap even $K_{2,6,2r}$, unconditional exact $\rho_A \le 1$ on all $K_{2,4,2c}$ & universal weighted peeling, Lean 4 3-Axis All-Even Reduction & Antipodal Shellability (Kuratowski only) + Felsner-type obstructions. |
| 6 | [`schulzee/harborth-k33n`](https://github.com/schulzee/harborth-k33n) | [`v1.1.1`](https://github.com/schulzee/harborth-k33n/releases/tag/v1.1.1) | [`10.5281/zenodo.24724221`](https://doi.org/10.5281/zenodo.24724221) | [`papers/paper_k33n.pdf`](papers/paper_k33n.pdf) | Unconditional classical $\mathrm{cr}(K_{3,3,n}) = H(3,3,n)$ for all $n \ge 1$ (zero SAT, `[2-ref]`). |
| 7 | [`schulzee/harborth-knnn-flag`](https://github.com/schulzee/harborth-knnn-flag) | [`v3.1.0`](https://github.com/schulzee/harborth-knnn-flag/releases/tag/v3.1.0) | [`10.5281/zenodo.24775986`](https://doi.org/10.5281/zenodo.24775986) | [`papers/paper_knnn_flag.pdf`](papers/paper_knnn_flag.pdf) | General topological $m=7$ tripartite & $m=8$ bipartite flag-algebra bounds (`> 0.9563` / `> 0.9589` / `> 0.9661`) + stability refutations (`[2-ref]`). |
| 8 | [`schulzee/harborth-k444-k446`](https://github.com/schulzee/harborth-k444-k446) | [`v1.0.0`](https://github.com/schulzee/harborth-k444-k446/releases/tag/v1.0.0) | — | [`papers/paper_k444_k446.pdf`](papers/paper_k444_k446.pdf) | Unconditional classical $\mathrm{cr}(K_{4,4,4})=60$, $\mathrm{cr}(K_{4,4,5})=92$, $\mathrm{cr}(K_{4,4,6})=124$ (`9,098` `lrat-check` proofs, `F1–F11`). |
| 9 | [`schulzee/harborth-k44n-woodall-horizon`](https://github.com/schulzee/harborth-k44n-woodall-horizon) | [`v1.0.0`](https://github.com/schulzee/harborth-k44n-woodall-horizon/releases/tag/v1.0.0) | [`10.5281/zenodo.24944584`](https://doi.org/10.5281/zenodo.24944584) | [`papers/paper_k44n_woodall_horizon.pdf`](papers/paper_k44n_woodall_horizon.pdf) | Unconditional classical $\mathrm{cr}(K_{4,4,7..10}) = 168, 212, 268, 324$, General Reversed-Pair Peeling, Even-Part Horizon Collapse (Lean 4.33.1), & $D_8 - 6J$ non-copositivity. |
| 10 | [`schulzee/harborth-conjd`](https://github.com/schulzee/harborth-conjd) | [`v6.0.0`](https://github.com/schulzee/harborth-conjd/releases/tag/v6.0.0) | [`10.5281/zenodo.24775758`](https://doi.org/10.5281/zenodo.24775758) | [`papers/paper_conjd.pdf`](papers/paper_conjd.pdf) | **79 pp.** Unbalanced polynomial detectors (Conjecture D): universal transitive detector & classical $\mathrm{cr}$ closure to infinity, all $e_2 \le 2$ ($N \ge 5$), $e_2 \le 4$ ($N \le 21$), Zero-Bulk $(e_2+3)$ pole coalescing, arbitrary-quotient $e_2=3$ blowups $Q[M_1,\dots,M_{2m}]$, **first-ever all $e_2 \ge 1$ infinite-family resolution**, & 25 zero-SAT verifiers. |
| 11 | [`schulzee/harborth-knnn-pure`](https://github.com/schulzee/harborth-knnn-pure) | [`v2.0.0`](https://github.com/schulzee/harborth-knnn-pure/releases/tag/v2.0.0) | [`10.5281/zenodo.24777721`](https://doi.org/10.5281/zenodo.24777721) | [`papers/paper_knnn_pure.pdf`](papers/paper_knnn_pure.pdf) | Zero-computer pure-math bounds breaking $7/9$ (`389/500 = 0.7780` $\mathrm{iocr}$, `> 0.7907` $\mathrm{cr}$ mod. `[SS26]`) + local-interleaving Hankel & coupled 3-axis analysis. |
| 12 | [`schulzee/harborth-k5mn-k6mn-k7mn`](https://github.com/schulzee/harborth-k5mn-k6mn-k7mn) | [`v1.1.0`](https://github.com/schulzee/harborth-k5mn-k6mn-k7mn/releases/tag/v1.1.0) | [`10.5281/zenodo.25621296`](https://doi.org/10.5281/zenodo.25621296) | [`papers/paper_k567mn.pdf`](papers/paper_k567mn.pdf) | **NEW (58 pp., computer-free; v1.1.0 has a detailed proof of Section 8).** $\mathrm{cr} = \overline{\mathrm{cr}} = H$ for every $K_{l,m,n}$ with a part of size **5, 6 or 7**, for $K_{8,8..12,n}$ (all $n$), $K_{9,9..11,n}$ and $K_{10,10,n}$ ($n$ odd), and $K_{10,10,10} = 4200$. Builds on row 1. Automated AI review by two model families; human review pending. |
| 13 | [`schulzee/harborth-klmn`](https://github.com/schulzee/harborth-klmn) | [`v1.1.0`](https://github.com/schulzee/harborth-klmn/releases/tag/v1.1.0) | [`10.5281/zenodo.25761030`](https://doi.org/10.5281/zenodo.25761030) | [`papers/paper_klmn.pdf`](papers/paper_klmn.pdf) | **NEW HEADLINE (83 pp. + Lean 4).** Also on Hexagon: [hexagon:2612.11402](https://hexagonmath.org/abs/2612.11402). Harborth's formula for **every** $K_{l,m,n}$. Automated AI review by two model families; formula verified in Lean 4; human review pending. |
| Lean | [`schulzee/harborth-lean`](https://github.com/schulzee/harborth-lean) | [`v1.0.0`](https://github.com/schulzee/harborth-lean/releases/tag/v1.0.0) | — | Software supplement | Shared Lean 4 proofs for minimum part through seven, the conditional reduction and selected results from the twelve papers. See the repository for exact scope and partial coverage. |

See [`papers/INDEX.md`](papers/INDEX.md) for quick summaries of all twelve archived PDFs.

---

## 3. Logical Dependency Architecture (Zero `[SS26]` on All Unconditional Releases)

Every unconditional classical theorem in this program relies **strictly** on published classical theorems (Kleitman 1970, Woodall 1993, Tutte 1970 / Wu odd-crossing parity, Jordan Curve Theorem) together with our self-contained Lean 4 / pure-Python / `lrat-check` verifiers — with **zero dependence** on unrefereed 2026 Zarankiewicz preprints (`[SS26]`) and **zero dependence** on any 6-vertex flag atlas (`atlas6`) for finite crossing-number proofs. Conditional bounds are segregated into their own explicitly labeled branches. *(The flowchart below depicts the eleven published standalone releases archived in `papers/`; subsequent `[2-ref]` unpackaged advances extending the frontier to $K_{9,9,10}$ are summarized in the section above and await standalone packaging and human peer review.)*

```mermaid
flowchart TD
    subgraph Classical["Published Classical Foundations (Zero Unrefereed Preprints)"]
        K70["Kleitman (1970): cr(K_{m,n}) = Z(m,n) for min(m,n) <= 6"]
        W93["Woodall (1993): cr(K_{7,7}) = 81, cr(K_{7,9}) = 144 -> K_{8,10} = 240"]
        T70["Tutte (1970) / Wu & JCT: Odd-Crossing Parity & Spherical Embeddings"]
        B26["Balogh et al. (2026): cr(K_{n,n}) >= 0.96936 Z(n,n)"]
    end

    subgraph Structural["Self-Contained Structural Engines (Lean 4.33.1 & Pure Stdlib)"]
        P124["General Reversed-Pair Peeling & 3-Axis All-Even Reduction (Lean 4)"]
        E129["Even-Part Horizon & Zero-Gap Collapse + Antipodal Shellability (Lean 4)"]
        TR157["Universal Transitive Local Detector (Lean 4, All Fields)"]
    end

    subgraph Unconditional["Unconditional / Self-Contained Classical Releases (ZERO [SS26])"]
        R_K3K4["harborth-k3mn-k4mn (v1.0.4): ALL K_{3,m,n}, ALL K_{4,m,n}, All-Odd K_{5,2a+1,2b+1}, K_{5,2..10,2h+1}, K_{6,6,6}=432"]
        R_K2MN["harborth-k2mn (v2.0.0): Self-Contained cr(K_{2,m,n})=H & cr(K_{m,n})=Z"]
        R_K33N["harborth-k33n (v1.1.1): All-n cr(K_{3,3,n}) = H(3,3,n)"]
        R_K446["harborth-k444-k446 (v1.0.0): cr(K_{4,4,4..6}) = 60, 92, 124"]
        R_K44N["harborth-k44n-woodall-horizon (v1.0.0): cr(K_{4,4,7..10}) = 168..324"]
        R_UP8["harborth-k25n-k34n-k355 (v2.0.0): K_{2,5,1..10}, K_{3,4,1..10}, K_{3,5,5}=92"]
        R_UP10["harborth-k26n-k24n-bridges (v1.0.0): K_{2,6,1..10}, rho_A<=1 K_{2,4,2c}"]
        R_FLAG_P["harborth-knnn-flag (v3.1.0, Pure & Balogh): > 0.9563 / > 0.9589"]
        R_ATLAS["harborth-barrier-atlas (v5.0.0): 10 Proved Barrier Categories (45 secs)"]
    end

    subgraph Conditional["Explicitly Conditional Branches (Mod. Zarankiewicz / [SS26])"]
        Z_ASSUMP["Conditional Input: Global Zarankiewicz / [SS26]"]
        R_FLAG_Z["harborth-knnn-flag (v3.1.0, +G_1): > 0.966121"]
        R_PURE["harborth-knnn-pure (v2.0.0): Pure-Math > 0.7780 iocr / > 0.7907 cr"]
        R_CONJD["harborth-conjd (v6.0.0): Unbalanced Detectors (All-e_2 Infinite Families + Pure Core)"]
        R_BRIDGE["harborth-k25n-k34n-k355 (v2.0.0): All-n K_{2,5,n} & K_{3,4,n} Bridges"]
    end

    T70 --> TR157
    TR157 --> R_K3K4
    TR157 --> R_K2MN
    TR157 --> R_CONJD
    K70 --> R_K33N
    T70 --> R_K33N
    K70 --> R_K446
    T70 --> R_K446
    K70 --> P124
    T70 --> P124
    R_K446 --> R_K44N
    W93 --> R_K44N
    P124 --> R_K44N
    E129 --> R_K44N
    K70 --> R_UP8
    W93 --> R_UP8
    T70 --> R_UP8
    P124 --> R_UP8
    E129 --> R_UP8
    K70 --> R_UP10
    W93 --> R_UP10
    P124 --> R_UP10
    E129 --> R_UP10
    T70 --> R_FLAG_P
    B26 --> R_FLAG_P
    T70 --> R_ATLAS
    W93 --> R_ATLAS
    Z_ASSUMP --> R_FLAG_Z
    R_FLAG_P --> R_FLAG_Z
    Z_ASSUMP --> R_PURE
    Z_ASSUMP --> R_CONJD
    Z_ASSUMP --> R_BRIDGE
    R_UP8 --> R_BRIDGE
```

---

## 4. Integrity Verification

Every file in this hub repository (including all twelve archived manuscripts in `papers/`) is covered by [`SHA256SUMS`](SHA256SUMS):

```bash
shasum -a 256 -c SHA256SUMS
```

To independently verify the theorems, certificates, and proofs of any individual track, follow the standalone verification instructions in the corresponding repository listed in Section 2 (for example, `python3 -B -O -W error run_all_barrier_atlas.py` in `harborth-barrier-atlas` runs all 10 pure-stdlib verifiers / 45 sections in `~18 s` with zero external dependencies).

---

## 5. Citation & License

- **Citation:** See [`CITATION.cff`](CITATION.cff) for this hub repository, and each individual repository's `CITATION.cff` / Zenodo DOI for specific theorems and datasets.
- **License:** MIT License for repository metadata and code; manuscripts under `papers/` are additionally available under CC BY 4.0. See [`LICENSE`](LICENSE).
