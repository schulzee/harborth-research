# Harborth's Conjecture & Bipartite Crossing Numbers: Research Program Hub

**Author:** Thomas Schulze  
**Hub Repository:** [`schulzee/harborth-research`](https://github.com/schulzee/harborth-research)  
**Release:** `v2.3.2` (`2026-12-15`)

This repository is the master front door, scoreboard, dependency map, and compiled preprint archive (`papers/`) for our standalone, machine-checkable research program on **Harborth's conjecture** (1971) for complete tripartite crossing numbers $\mathrm{cr}(K_{l,m,n}) = H(l,m,n)$ and its structural coupling to **Zarankiewicz's conjecture** $\mathrm{cr}(K_{m,n}) = Z(m,n)$.

> **Important Epistemic & AI-Provenance Notice:**
> **Harborth's conjecture for general $l \ge 5$ remains OPEN** (the smallest open complete tripartite graph beyond our AI-audited preprints is $K_{6,7,7}$ on 20 vertices; general $K_{5,2d,2h+1}$ for $d \ge 6$ and general $K_{5,2b,2c}$ remain open; and Zarankiewicz's conjecture remains open in published peer-reviewed literature for $\min(m,n) \ge 7$ beyond Woodall's finite horizon).
> All theorems, Lean 4 formalizations, exact integer SDP/LP certificates, SAT/LRAT proofs, pure-Python standard-library verification suites, and manuscripts across this program were produced with substantial assistance from automated AI mathematical reasoning systems. Throughout this hub, `[2-ref]` denotes independent verification by two distinct AI referee model families, `[1-ref]` denotes audit by one independent AI referee model, and `[unref]` denotes an exploratory or un-audited diagnostic. **None of the papers or verification suites in this series have yet undergone human peer review.** Independent human verification is strongly encouraged.

---

## 1. Master Research Scoreboard

For complete tripartite graphs $K_{l,m,n}$, Harborth's formula is

$$H(l,m,n) = z(l)z(m) + z(m)z(n) + z(n)z(l) + z(l)\left\lfloor \frac{mn}{2} \right\rfloor + z(m)\left\lfloor \frac{nl}{2} \right\rfloor + z(n)\left\lfloor \frac{lm}{2} \right\rfloor, \quad z(k) := \left\lfloor \frac{k}{2} \right\rfloor \left\lfloor \frac{k-1}{2} \right\rfloor.$$

All decimal lower bounds below are **strictly truncated (rounded down)** from certified exact rational fractions.

| Research Track | Headline Verified Result | Dependencies | Audit Level | Primary Repository |
|---|---|---|---|---|
| **ALL $K_{3,m,n}$, ALL $K_{4,m,n}$, All-Odd $K_{5,2a+1,2b+1}$, Five-Row Families, & $K_{6,6,6} = 432$** | **100% self-contained, computer-free 33-page proof** via characteristic-$2$ exterior squares & Condition~I reduction (Thm. 1.1): **$\mathrm{cr}(K_{3,m,n}) = \overline{\mathrm{cr}}(K_{3,m,n}) = H(3,m,n)$** and **$\mathrm{cr}(K_{4,m,n}) = \overline{\mathrm{cr}}(K_{4,m,n}) = H(4,m,n)$** for **ALL $m, n \ge 1$**, **ALL-ODD $K_{5,2a+1,2b+1}$** ($\forall a,b \ge 0$), **$K_{5,2d,2h+1}$** ($1 \le d \le 5, h \ge 1$), **$K_{5,2b,2c}$** ($1 \le b,c \le 5$), **balanced $K_{6,6,6} = 432$** (Cor. 1.5), and **all-$d$ convex $K_{5,2d,2h+1}$** — covering every $K_{l,m,n}$ with $\le 19$ vertices ($K_{6,7,7}$ is the unique smallest open graph). *(Workspace `[1-ref]` follow-ups through 2026-12-15 [`515` audited milestones] also establish: **100% computer-free, zero-`[SS26]` exact finite even-even Zarankiewicz $\mathrm{cr}(K_{2a,2b}) = \overline{\mathrm{cr}}(K_{2a,2b}) = Z(2a,2b)$ ($\forall a,b \ge 1$, independent of `[SS26]`)**; **exact finite all-$(r_1,r_2,r_3)$ Harborth $\mathrm{cr}_{S^2}(D) \ge H(2r_1,2r_2,2r_3)$ for every mixed-bisecting geodesic $S^2$ drawing**; all $K_{5,m,n}$ and $K_{6,6,n}$; **100% computer-free zero-flag balanced $\liminf \mathrm{cr}(K_{n,n,n})/H \ge 67{,}550{,}299/73{,}541{,}970 = 0.918527$**; **self-contained zero-`[SS26]` arbitrary-drawing balanced $\liminf \mathrm{iocr}(K_{N,N,N})/H \ge 24{,}140{,}215{,}783/26{,}509{,}601{,}250 = 0.910621 > 91/100$** [and 4-line $967/1{,}062 = 0.910546$], **uniform all-aspect-ratio $\inf_{(\alpha,\beta,\gamma)\in\mathbb{R}_{>0}^3} \liminf \mathrm{iocr}/H \ge 24{,}249{,}776/26{,}686{,}125 = 0.908703$**, and **arbitrary-drawing low-mixed Harborth for $M_{\mathrm{iocr}}(D_N) \le 1{,}957/20{,}000\, N^4 = 0.09785\, N^4$** [$26.09\%$ of $M_{\mathrm{Harb}}$]; plus active $S_{\mathrm{Glue}}$ / twin-cloning / dual-Harborth machinery up to $K_{20,20,20}$.)* | **Self-contained classical lower bound** (published straight-line upper bounds; zero computers; zero unrefereed external preprints; ordinary $\mathrm{cr}/\overline{\mathrm{cr}}$ on good drawings in `v1.0.2`; workspace `[1-ref]` `#400`–`#447` lift even-part families & asymptotic bounds to arbitrary-drawing $\mathrm{iocr}$) | `[1-ref]` | [`harborth-k3mn-k4mn`](https://github.com/schulzee/harborth-k3mn-k4mn) (`v1.0.2`, DOI `10.5281/zenodo.25142837`) |
| **Complete Two-Parameter Family $K_{2,m,n}$ & Classical Zarankiewicz** | **100% self-contained computer-free lower-bound proof** of classical & rectilinear $\mathrm{cr}(K_{2,m,n}) = \overline{\mathrm{cr}}(K_{2,m,n}) = H(2,m,n)$ for **all $m, n \ge 1$**, plus independent self-contained classical Zarankiewicz re-derivation $\mathrm{cr}(K_{m,n}) = \overline{\mathrm{cr}}(K_{m,n}) = Z(m,n)$ (no priority claim over OpenAI 2026 or `[SS26]` §9), $K_{1,m,n}$, $K_{1,1,m,n}$ (mod `arXiv:2201.09465`), short combinatorial rectilinear bridge, and stronger $\mathrm{iocr}(K_{2,m,n}) = H(2,m,n)$ (mod `[SS26]`) | **Self-contained classical lower bound** (published straight-line upper bounds; zero unrefereed external preprints; $\mathrm{iocr}$ mod `[SS26]`) | `[1-ref]` + Lean 4.33.1 | [`harborth-k2mn`](https://github.com/schulzee/harborth-k2mn) (`v2.0.0`, DOI `10.5281/zenodo.24972789`) |
| **Complete Infinite Family $K_{3,3,n}$** | **Unconditional classical $\mathrm{cr}(K_{3,3,n}) = H(3,3,n)$ for ALL $n \ge 1$** (zero SAT; plus conditional $\mathrm{iocr}(K_{3,3,n}) = H(3,3,n)$) | **Unconditional classical** (Kleitman 1970 + Tutte 1970 only; ZERO `[SS26]`) | `[2-ref]` | [`harborth-k33n`](https://github.com/schulzee/harborth-k33n) (`v1.1.1`, DOI `10.5281/zenodo.24724222`) |
| **Both $S = 7$ Infinite Families ($K_{2,5,n}$ & $K_{3,4,n}$), Woodall Horizons $K_{2,5,1..10}$ & $K_{3,4,1..10}$, $K_{3,5,5}=92$, Even $K_{4,4,2r}$, & Level-3 $K_{7,n}$** | **Both** non-trivial $S = 7$ infinite families ($K_{2,5,n}$ and $K_{3,4,n}$, all $n \ge 1$, zero finite gap) reduced cleanly to $K_{7,n}$ Zarankiewicz (`1,970` + `13,605` `lrat-check`, Odd-Parity PSD Bonus Theorem); **unconditional classical** $\mathrm{cr}(K_{2,5,1..10})$, $\mathrm{cr}(K_{3,4,1..10})$, $\mathrm{cr}(K_{3,5,5}) = \overline{\mathrm{cr}}(K_{3,5,5}) = 92$; zero-gap even $K_{4,4,2r}$ (`AllEvenGapCollapse.lean`); `75.3 KB` pure-stdlib Level-3 $K_{7,n}/K_{8,n}$ cert | **Unconditional classical** for finite horizons & $K_{3,5,5}$ (ZERO `[SS26]`, ZERO `atlas6`); infinite bridges conditional on $K_{7,k}$ Zarankiewicz | `[1-ref]` + Lean 4.33.1 | [`harborth-k25n-k34n-k355`](https://github.com/schulzee/harborth-k25n-k34n-k355) (`v2.0.0`) |
| **4th Woodall Horizon $K_{2,6,1..10}$, Zero-Gap Even $K_{2,6,2r}$, Exact $\rho_A \le 1$ on $K_{2,4,2c}$, 3-Axis All-Even Reduction, & Antipodal Shellability** | **Complete 4th unconditional classical Woodall horizon** $\mathrm{cr}(K_{2,6,6..10}) = 108, 150, 192, 246, 300$ (`238` `lrat-check`, `383` `int64` BM, `309` Farkas duals) + zero-gap even $K_{2,6,2r}$ collapse; unconditional exact $\rho_A \le 1$ on all $K_{2,4,2c}$ ($c \ge 1$) + universal weighted peeling; Lean 4.33.1 3-Axis All-Even Reduction & Antipodally-Shellable Harborth/Zarankiewicz (Kuratowski only) + Felsner-type $K_{3,3,3}/K_{3,3,4}$ obstructions | **Unconditional classical** (ZERO `[SS26]`, ZERO `atlas6`; even $K_{2,6,2r}$ bridge conditional on $K_{8,k}$ Zarankiewicz) | `[1-ref]` + Lean 4.33.1 | [`harborth-k26n-k24n-bridges`](https://github.com/schulzee/harborth-k26n-k24n-bridges) (`main` live) |
| **Unconditional Woodall Horizon $K_{4,4,4..10}$ + Peeling & Collapse** | **Unconditional classical $\mathrm{cr}(K_{4,4,n}) = H(4,4,n)$ for all $n \le 10$**: `60, 92, 124, 168, 212, 268, 324`; General Reversed-Pair Peeling ($\forall K_{l,m,n}$, Lean 4.33.1); Even-Part Horizon Collapse (Lean 4.33.1); $D_8 - 6J$ non-copositivity ($461/77 < 6$) | **Unconditional classical** (Kleitman 1970 + Woodall 1993 + Tutte; ZERO `[SS26]`, ZERO `atlas6`) | `[1-ref]` + Lean 4.33.1 | [`harborth-k444-k446`](https://github.com/schulzee/harborth-k444-k446) (`v1.0.0`) & [`harborth-k44n-woodall-horizon`](https://github.com/schulzee/harborth-k44n-woodall-horizon) (`v1.0.0`) |
| **Asymptotic Balanced $K_{n,n,n}$ (Flag Algebras)** | General topological $\liminf \mathrm{cr}(K_{n,n,n})/H(n,n,n)$: **`> 0.9562824061`** (Pure), **`> 0.9588895695`** (Balogh et al. `0.96936`), **`> 0.9661213341`** ($+G_1$ Zarankiewicz); $m=8$ bipartite $\gamma_8^{\mathrm{v2}}(0) > 0.9580923811$; exact stability refutations (Thms. 1.6–1.8) | Pure / Balogh / $+G_1$ Zarankiewicz (labeled explicitly) | `[2-ref]` | [`harborth-knnn-flag`](https://github.com/schulzee/harborth-knnn-flag) (`v3.1.0`, DOI `10.5281/zenodo.24775987`) |
| **Asymptotic $K_{l,m,n}$ (Zero-Flag / Pure Math)** | Zero-computer pure-math bounds (mod. `[SS26]`): $\liminf \mathrm{iocr}/H \ge 389/500 = \mathbf{0.778000}$ ($> 7/9$) and $\liminf \mathrm{cr}/H \ge 427{,}001/540{,}000 > \mathbf{0.7907425}$. *(Workspace zero-flag follow-ups reach **`> 0.860269`** balanced / **`>= 0.860268`** uniform mod. ordinary Zarankiewicz [`[2-ref]`], and **`> 0.876198`** $\mathrm{cr}$ / **`> 0.863080`** $\mathrm{iocr}$ mod. $\gamma_{\mathrm{iocr}} = 1$ [`[1-ref]`].)* | Stated bipartite Zarankiewicz / `[SS26]` assumptions | `[2-ref]` / `[1-ref]` | [`harborth-knnn-pure`](https://github.com/schulzee/harborth-knnn-pure) (`v2.0.0`, DOI `10.5281/zenodo.24777722`) |
| **Unbalanced Polynomial Detectors (Conjecture D)** | Universal transitive local detector over every field & all-box classical $\mathrm{cr}(K_{l,m,N}) \ge \dim S(l,m,N)$ to infinity; arbitrary-tournament all $N \ge 5$ at $e_2 \le 2$ (Lean 4.33.1), all $e_2 \le 4$ through $N = 21$, complete $N \le 15$ & $N = 17$, Universal Zero-Bulk $(e_2+3)$ pole coalescing, pure-math arbitrary-quotient 3-module blowups $Q[M_1,\dots,M_{2m}]$ at $e_2 = 3$ ($\forall m \ge 2$), AND **first-ever unconditional all $e_2 \ge 1$ infinite-family resolution** ($e_2 = 1, 2, 3, \dots \to \infty$, arbitrary $(e_2+3)$ tournament $M_0$, unipotent-pencil $Q$ incl. $T_{2^k}$) (25 zero-SAT verifiers) | Pure algebraic core & classical $\mathrm{cr}$ self-contained; $\mathrm{iocr}$ corollaries mod. `[SS26]` Lem. 2.1 | `[1-ref]` + Lean 4.33.1 | [`harborth-conjd`](https://github.com/schulzee/harborth-conjd) (`v6.0.0`, DOI `10.5281/zenodo.24775759`) |
| **Structural Barriers & Negative-Results Atlas** | **10 audited barrier categories (`[1-ref]`, 10 pure-stdlib verifiers / 45 sections in `17.81s`, zero floats/NumPy/NetworkX):** Categories I–IX plus **Category X** (exact universal `4/9` Tutte–Wu dual-check fractional packing ceiling, algebraic rigidity of universally-isotropic $\widehat{S}$ & Kernel Localization refutation, Harborth 1976 crossing-parity non-invariance & `+0` parity-deletion ILP ceiling, and Three-Hole Compression reverse-inequality blowup `29 > 25` & `28 > 25` + optimal nonzero surplus transfer $\sum E = \sum F > 0$) | **Unconditional** (pure-Python stdlib + Euler $V-E+F=2$ + built-in LRAT) | `[1-ref]` (all 10 categories) | [`harborth-barrier-atlas`](https://github.com/schulzee/harborth-barrier-atlas) (`v5.0.0`) |

### Immediate Conditional Consequences of OpenAI's (Unrefereed) Zarankiewicz Claim

Independently of our self-contained classical re-derivation in `harborth-k2mn` Corollary 4.1, assuming OpenAI's (currently unrefereed) 2026 bipartite Zarankiewicz theorem $\mathrm{cr}(K_{m,n}) = Z(m,n)$ for all $m,n \ge 1$ immediately implies:
1. **$K_{1,m,n}$ for all $m, n \ge 1$** (Ho 2008; Yang–Wang 2021);
2. **$K_{1,1,m,n}$ for all $m, n \ge 1$** — even–even from Zarankiewicz alone, and whenever at least one of $m,n$ is odd via Yang–Lu–Chen–Yang (`arXiv:2201.09465`, Cor. 3) combined with our $K_{2,m,n}$ theorem (`harborth-k2mn`);
3. **Our all $n$ ($n \ge 1$, zero finite gap) $K_{2,5,n}$ and $K_{3,4,n}$ bridges** in `harborth-k25n-k34n-k355` (`v2.0.0`), making $K_{3,4,n}$ a second $l = 3$ infinite Harborth family alongside unconditional $K_{3,3,n}$;
4. **Our $m=7$ tripartite / $m=8$ bipartite flag-algebra bound $\liminf \mathrm{cr}(K_{n,n,n})/H(n,n,n) > 0.9661213341$** in `harborth-knnn-flag` (`v3.1.0`), conditioned on $K_{n,2n}$ Zarankiewicz.

---

## 2. Complete Repository & Zenodo Archive Directory

All **eleven** standalone release repositories carry self-contained `paper/`, `verifiers/`, `SHA256SUMS`, and reproducible verification runners (zero proprietary software required):

| # | Repository | Latest Release | Zenodo DOI | Compiled Paper in `papers/` | Scope |
|---|---|---|---|---|---|
| 1 | [`schulzee/harborth-k3mn-k4mn`](https://github.com/schulzee/harborth-k3mn-k4mn) | [`v1.0.2`](https://github.com/schulzee/harborth-k3mn-k4mn/releases/tag/v1.0.2) | [`10.5281/zenodo.25142837`](https://doi.org/10.5281/zenodo.25142837) | [`papers/paper_k3mn_k4mn.pdf`](papers/paper_k3mn_k4mn.pdf) | **NEW HEADLINE (33 pp., computer-free).** Self-contained proof of Condition~I reduction for all $K_{l,m,n}$, **ALL $K_{3,m,n}$ & $K_{1,m,n}$**, **ALL $K_{4,m,n}$ & all-odd $K_{5,2a+1,2b+1}$**, **$K_{5,2..10,2h+1}$**, **balanced $K_{6,6,6}=432$** (Cor. 1.5), and **all-$d$ convex $K_{5,2d,2h+1}$** (with self-contained Appendix A for $K_{2,m,n}$). |
| 2 | [`schulzee/harborth-barrier-atlas`](https://github.com/schulzee/harborth-barrier-atlas) | [`v5.0.0`](https://github.com/schulzee/harborth-barrier-atlas/releases/tag/v5.0.0) | — | [`papers/paper_barrier_atlas.pdf`](papers/paper_barrier_atlas.pdf) | **32 pp.** Master synthesis + all **10 proved barrier categories** (`10` pure-stdlib verifiers / `45` sections in `17.81s`). |
| 3 | [`schulzee/harborth-k2mn`](https://github.com/schulzee/harborth-k2mn) | [`v2.0.0`](https://github.com/schulzee/harborth-k2mn/releases/tag/v2.0.0) | [`10.5281/zenodo.24972789`](https://doi.org/10.5281/zenodo.24972789) | [`papers/paper_k2mn.pdf`](papers/paper_k2mn.pdf) | **16 pp. pure math.** Self-contained classical & rectilinear lower-bound proof of $\mathrm{cr}(K_{2,m,n}) = H(2,m,n)$ ($\forall m,n \ge 1$), classical Zarankiewicz $\mathrm{cr}(K_{m,n}) = Z(m,n)$, $K_{1,m,n}$, $K_{1,1,m,n}$, combinatorial rectilinear bridge, and $\mathrm{iocr}$ mod `[SS26]`. |
| 4 | [`schulzee/harborth-k25n-k34n-k355`](https://github.com/schulzee/harborth-k25n-k34n-k355) | [`v2.0.0`](https://github.com/schulzee/harborth-k25n-k34n-k355/releases/tag/v2.0.0) | — | [`papers/paper_k25n_k34n_k355.pdf`](papers/paper_k25n_k34n_k355.pdf) | **19 pp.** **Both** $S = 7$ Zarankiewicz-to-Harborth bridges ($K_{2,5,n}$ & $K_{3,4,n}$, all $n \ge 1$, zero gap), unconditional $\mathrm{cr}(K_{2,5,1..10})$, $\mathrm{cr}(K_{3,4,1..10})$, $\mathrm{cr}(K_{3,5,5}) = 92$, zero-gap even $K_{4,4,2r}$ (Lean 4), & Level-3 $K_{7,n}/K_{8,n}$ cert. |
| 5 | [`schulzee/harborth-k26n-k24n-bridges`](https://github.com/schulzee/harborth-k26n-k24n-bridges) | `main` (`v1.0.0` ready) | — | [`papers/paper_k26n_k24n_bridges.pdf`](papers/paper_k26n_k24n_bridges.pdf) | **9 pp.** Complete 4th unconditional Woodall horizon $\mathrm{cr}(K_{2,6,1..10})$, zero-gap even $K_{2,6,2r}$, unconditional exact $\rho_A \le 1$ on all $K_{2,4,2c}$ & universal weighted peeling, Lean 4 3-Axis All-Even Reduction & Antipodal Shellability (Kuratowski only) + Felsner-type obstructions. |
| 6 | [`schulzee/harborth-k33n`](https://github.com/schulzee/harborth-k33n) | [`v1.1.1`](https://github.com/schulzee/harborth-k33n/releases/tag/v1.1.1) | [`10.5281/zenodo.24724222`](https://doi.org/10.5281/zenodo.24724222) | [`papers/paper_k33n.pdf`](papers/paper_k33n.pdf) | Unconditional classical $\mathrm{cr}(K_{3,3,n}) = H(3,3,n)$ for all $n \ge 1$ (zero SAT, `[2-ref]`). |
| 7 | [`schulzee/harborth-knnn-flag`](https://github.com/schulzee/harborth-knnn-flag) | [`v3.1.0`](https://github.com/schulzee/harborth-knnn-flag/releases/tag/v3.1.0) | [`10.5281/zenodo.24775987`](https://doi.org/10.5281/zenodo.24775987) | [`papers/paper_knnn_flag.pdf`](papers/paper_knnn_flag.pdf) | General topological $m=7$ tripartite & $m=8$ bipartite flag-algebra bounds (`> 0.9563` / `> 0.9589` / `> 0.9661`) + stability refutations (`[2-ref]`). |
| 8 | [`schulzee/harborth-k444-k446`](https://github.com/schulzee/harborth-k444-k446) | [`v1.0.0`](https://github.com/schulzee/harborth-k444-k446/releases/tag/v1.0.0) | — | [`papers/paper_k444_k446.pdf`](papers/paper_k444_k446.pdf) | Unconditional classical $\mathrm{cr}(K_{4,4,4})=60$, $\mathrm{cr}(K_{4,4,5})=92$, $\mathrm{cr}(K_{4,4,6})=124$ (`9,098` `lrat-check` proofs, `F1–F11`). |
| 9 | [`schulzee/harborth-k44n-woodall-horizon`](https://github.com/schulzee/harborth-k44n-woodall-horizon) | [`v1.0.0`](https://github.com/schulzee/harborth-k44n-woodall-horizon/releases/tag/v1.0.0) | [`10.5281/zenodo.24944585`](https://doi.org/10.5281/zenodo.24944585) | [`papers/paper_k44n_woodall_horizon.pdf`](papers/paper_k44n_woodall_horizon.pdf) | Unconditional classical $\mathrm{cr}(K_{4,4,7..10}) = 168, 212, 268, 324$, General Reversed-Pair Peeling, Even-Part Horizon Collapse (Lean 4.33.1), & $D_8 - 6J$ non-copositivity. |
| 10 | [`schulzee/harborth-conjd`](https://github.com/schulzee/harborth-conjd) | [`v6.0.0`](https://github.com/schulzee/harborth-conjd/releases/tag/v6.0.0) | [`10.5281/zenodo.24775759`](https://doi.org/10.5281/zenodo.24775759) | [`papers/paper_conjd.pdf`](papers/paper_conjd.pdf) | **79 pp.** Unbalanced polynomial detectors (Conjecture D): universal transitive detector & classical $\mathrm{cr}$ closure to infinity, all $e_2 \le 2$ ($N \ge 5$), $e_2 \le 4$ ($N \le 21$), Zero-Bulk $(e_2+3)$ pole coalescing, arbitrary-quotient $e_2=3$ blowups $Q[M_1,\dots,M_{2m}]$, **first-ever all $e_2 \ge 1$ infinite-family resolution**, & 25 zero-SAT verifiers. |
| 11 | [`schulzee/harborth-knnn-pure`](https://github.com/schulzee/harborth-knnn-pure) | [`v2.0.0`](https://github.com/schulzee/harborth-knnn-pure/releases/tag/v2.0.0) | [`10.5281/zenodo.24777722`](https://doi.org/10.5281/zenodo.24777722) | [`papers/paper_knnn_pure.pdf`](papers/paper_knnn_pure.pdf) | Zero-computer pure-math bounds breaking $7/9$ (`389/500 = 0.7780` $\mathrm{iocr}$, `> 0.7907` $\mathrm{cr}$ mod. `[SS26]`) + local-interleaving Hankel & coupled 3-axis analysis. |

See [`papers/INDEX.md`](papers/INDEX.md) for quick summaries of all eleven archived PDFs.

---

## 3. Logical Dependency Architecture (Zero `[SS26]` on All Unconditional Releases)

Every unconditional classical theorem in this program relies **strictly** on published classical theorems (Kleitman 1970, Woodall 1993, Tutte 1970 / Wu odd-crossing parity, Jordan Curve Theorem) together with our self-contained Lean 4 / pure-Python / `lrat-check` verifiers — with **zero dependence** on unrefereed 2026 Zarankiewicz preprints (`[SS26]`) and **zero dependence** on any 6-vertex flag atlas (`atlas6`) for finite crossing-number proofs. Conditional bounds are segregated into their own explicitly labeled branches.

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
        R_K3K4["harborth-k3mn-k4mn (v1.0.2): ALL K_{3,m,n}, ALL K_{4,m,n}, All-Odd K_{5,2a+1,2b+1}, K_{5,2..10,2h+1}, K_{6,6,6}=432"]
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

Every file in this hub repository (including all eleven archived manuscripts in `papers/`) is covered by [`SHA256SUMS`](SHA256SUMS):

```bash
shasum -a 256 -c SHA256SUMS
```

To independently verify the theorems, certificates, and proofs of any individual track, follow the standalone verification instructions in the corresponding repository listed in Section 2 (for example, `python3 -B -O -W error run_all_barrier_atlas.py` in `harborth-barrier-atlas` runs all 10 pure-stdlib verifiers / 45 sections in `~18 s` with zero external dependencies).

---

## 5. Citation & License

- **Citation:** See [`CITATION.cff`](CITATION.cff) for this hub repository, and each individual repository's `CITATION.cff` / Zenodo DOI for specific theorems and datasets.
- **License:** MIT License for repository metadata and code; manuscripts under `papers/` are additionally available under CC BY 4.0. See [`LICENSE`](LICENSE).
