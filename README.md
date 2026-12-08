# Harborth's Conjecture & Bipartite Crossing Numbers: Research Program Hub

**Author:** Thomas Schulze  
**Hub Repository:** [`schulzee/harborth-research`](https://github.com/schulzee/harborth-research)  
**Last Updated:** 2026-12-08

This repository is the master front door, scoreboard, dependency map, and compiled preprint archive (`papers/`) for our standalone, machine-checkable research program on **Harborth's conjecture** (1971) for complete tripartite crossing numbers $\mathrm{cr}(K_{l,m,n}) = H(l,m,n)$ and its structural coupling to **Zarankiewicz's conjecture** $\mathrm{cr}(K_{m,n}) = Z(m,n)$.

> **Important Epistemic & AI-Provenance Notice:**
> **Both Harborth's conjecture (for general $l \ge 3$) and Zarankiewicz's conjecture (in published peer-reviewed literature for $\min(m,n) \ge 7$ beyond Woodall's finite horizon) remain OPEN.**
> All theorems, Lean 4 formalizations, exact integer SDP/LP certificates, SAT/LRAT proofs, pure-Python standard-library verification suites, and manuscripts across this program were produced with substantial assistance from automated AI mathematical reasoning systems. Throughout this hub, `[2-ref]` denotes independent verification by two distinct AI referee model families, `[1-ref]` denotes audit by one independent AI referee model, and `[unref]` denotes an exploratory or un-audited diagnostic. **None of the papers or verification suites in this series have yet undergone human peer review.** Independent human verification is strongly encouraged.

---

## 1. Master Research Scoreboard

For complete tripartite graphs $K_{l,m,n}$, Harborth's formula is

$$H(l,m,n) = z(l)z(m) + z(m)z(n) + z(n)z(l) + z(l)\left\lfloor \frac{mn}{2} \right\rfloor + z(m)\left\lfloor \frac{nl}{2} \right\rfloor + z(n)\left\lfloor \frac{lm}{2} \right\rfloor, \quad z(k) := \left\lfloor \frac{k}{2} \right\rfloor \left\lfloor \frac{k-1}{2} \right\rfloor.$$

All decimal lower bounds below are **strictly truncated (rounded down)** from certified exact rational fractions.

| Research Track | Headline Verified Result | Dependencies | Audit Level | Primary Repository |
|---|---|---|---|---|
| **Asymptotic Balanced $K_{n,n,n}$ (Flag Algebras)** | General topological $\liminf \mathrm{cr}(K_{n,n,n})/H(n,n,n)$: **`> 0.9562824061`** (Pure), **`> 0.9588895695`** (Balogh et al. `0.96936`), **`> 0.9661213341`** ($+G_1$ Zarankiewicz); $m=8$ bipartite $\gamma_8^{\mathrm{v2}}(0) > 0.9580923811$; exact stability refutations (Thms. 1.6–1.8) | Pure / Balogh / $+G_1$ Zarankiewicz (labeled explicitly) | `[2-ref]` | [`harborth-knnn-flag`](https://github.com/schulzee/harborth-knnn-flag) (`v3.1.0`) |
| **Asymptotic $K_{l,m,n}$ (Zero-Flag / Pure-Math)** | Zero-computer pure-math bounds (mod. Schaefer–Štefankovič 2026): $\liminf \mathrm{iocr}/H \ge 389/500 = \mathbf{0.778000}$ ($> 7/9$) and $\liminf \mathrm{cr}/H \ge 427{,}001/540{,}000 > \mathbf{0.7907425}$. *(Workspace zero-flag follow-ups reach **`> 0.860269`** balanced / **`>= 0.860268`** all-aspect-ratio uniform mod. ordinary Zarankiewicz [`[2-ref]`], and **`> 0.876198`** $\mathrm{cr}$ / **`> 0.863080`** $\mathrm{iocr}$ mod. $\gamma_{\mathrm{iocr}} = 1$ [`[1-ref]`].)* | Stated bipartite Zarankiewicz / `[SS]` 2026 assumptions | `[2-ref]` / `[1-ref]` | [`harborth-knnn-pure`](https://github.com/schulzee/harborth-knnn-pure) (`v2.0.0`) |
| **Complete Infinite Family $K_{3,3,n}$** | **Unconditional classical $\mathrm{cr}(K_{3,3,n}) = H(3,3,n)$ for ALL $n \ge 1$** (zero SAT; plus conditional $\mathrm{iocr}(K_{3,3,n}) = H(3,3,n)$) | **Unconditional classical** (Kleitman 1970 + Tutte 1970 only; ZERO `[SS]`) | `[2-ref]` | [`harborth-k33n`](https://github.com/schulzee/harborth-k33n) (`v1.1.1`) |
| **Unconditional Woodall Horizon $K_{4,4,4..10}$ + Peeling & Collapse** | **Unconditional classical $\mathrm{cr}(K_{4,4,n}) = H(4,4,n)$ for all $n \le 10$**: `60, 92, 124, 168, 212, 268, 324`; General Reversed-Pair Peeling ($\forall K_{l,m,n}$, Lean 4.33.1); Even-Part Horizon Collapse (Lean 4.33.1); $D_8 - 6J$ non-copositivity ($461/77 < 6$) | **Unconditional classical** (Kleitman 1970 + Woodall 1993 + Tutte; ZERO `[SS]`, ZERO `atlas6`) | `[1-ref]` + Lean 4.33.1 | [`harborth-k444-k446`](https://github.com/schulzee/harborth-k444-k446) (`v1.0.0`) & [`harborth-k44n-woodall-horizon`](https://github.com/schulzee/harborth-k44n-woodall-horizon) (`v1.0.0`) |
| **All-$n$ $K_{2,5,n}$ Zarankiewicz Bridge, Woodall Horizons $K_{2,5,1..10}$ & $K_{3,4,1..10}$, $K_{3,5,5}=92$, Zero-Gap Even $K_{4,4,2r}$, & Level-3 $K_{7,n}$** | **All-$n$ ($n \ge 1$, zero gap) Zarankiewicz-to-Harborth bridge for $K_{2,5,n}$** (`45,056` classes, `1,970` `lrat-check`); **unconditional classical** $\mathrm{cr}(K_{2,5,5..10}) = 56..220$, $\mathrm{cr}(K_{3,4,4..10}) = 40..232$, **$\mathrm{cr}(K_{3,5,5}) = \overline{\mathrm{cr}}(K_{3,5,5}) = 92$**; zero-gap even $K_{4,4,2r}$ (`AllEvenGapCollapse.lean`); `75.3 KB` pure-stdlib Level-3 $K_{7,n}/K_{8,n}$ ($\ge 0.977664\,Z$ asymptotically, attributing stronger Dobre–Vera 2015 `4.4060`) | **Unconditional classical** for finite horizons & $K_{3,5,5}$ (ZERO `[SS]`, ZERO `atlas6`); $K_{2,5,n}$ all-$n$ bridge conditional on $K_{7,k}$ Zarankiewicz | `[1-ref]` + Lean 4.33.1 | [`harborth-k25n-k34n-k355`](https://github.com/schulzee/harborth-k25n-k34n-k355) (`v1.0.0`) |
| **Unbalanced $\mathbb{F}_2$ Polynomial Detectors (Conjecture D)** | All-$N \ge 5$ at $e_2 \le 2$ (Lean 4.33.1 kernel-verified over $\mathbb{F}_2(w)$ and $\mathbb{Q}(w)$), all $e_2 \le 4$ through $N = 21$, and complete $N \le 15$ & $N = 17$ closure (zero SAT) | Pure algebraic core unconditional; $\mathrm{iocr}$ corollaries mod. `[SS]` Lem. 2.1 | `[1-ref]` + Lean 4.33.1 | [`harborth-conjd`](https://github.com/schulzee/harborth-conjd) (`v4.0.0`) |
| **Structural Barriers & Negative-Results Atlas** | **7 audited barrier categories** (`6` pure-stdlib verifiers, `27` sections, zero floats / NumPy / NetworkX): stability & 3-cut rigidity refutations, $m=7$ flag plateau, single-grid & coupled 3-axis / $\mathbb{F}_2$ & $\mathbb{Q}$ strong-isotropy barriers, surgery/rerouting/peeling walls, $K_{4,4,7}$/$K_{4,5,5}$/deletion LP walls, quadratic $k$-edge non-existence vs. 8 exact 2-page witnesses ($K_{8,8,8}=1{,}584$), and **Category VII** exact 3-body spherical ($K_{3,7}: 31/7 < 9/2$, $K_{3,8}: 59{,}959/10{,}018 < 6$, `846/846` Euler $V-E+F=2$) & all-finite-$k$ two-sided $\mathbb{F}_2$ Zarankiewicz copositivity barriers ($Q_k^{\mathbb{F}_2}(y^*) \le \frac{9}{2} - \frac{3}{100}(\frac{3}{4})^{k-2} < \frac{9}{2}$ $\forall k \ge 2$) | **Unconditional** (pure-Python stdlib + Euler $V-E+F=2$ + built-in LRAT) | `[1-ref]` (core barriers) / `[unref]` (diagnostics) | [`harborth-barrier-atlas`](https://github.com/schulzee/harborth-barrier-atlas) (`v2.0.0`) |

---

## 2. Complete Repository & Zenodo Archive Directory

All eight standalone release repositories carry self-contained `paper/`, `verifiers/`, `SHA256SUMS`, and reproducible verification runners (zero proprietary software required):

| # | Repository | Latest Release | Zenodo DOI | Compiled Paper in `papers/` | Scope |
|---|---|---|---|---|---|
| 1 | [`schulzee/harborth-barrier-atlas`](https://github.com/schulzee/harborth-barrier-atlas) | [`v2.0.0`](https://github.com/schulzee/harborth-barrier-atlas/releases/tag/v2.0.0) | — | [`papers/paper_barrier_atlas.pdf`](papers/paper_barrier_atlas.pdf) | **Start here.** Master synthesis + 7 barrier categories (incl. Category VII $K_{7,n}/K_{8,n}$ 3-body spherical & all-finite-$k$ $\mathbb{F}_2$ copositivity barriers). |
| 2 | [`schulzee/harborth-k25n-k34n-k355`](https://github.com/schulzee/harborth-k25n-k34n-k355) | [`v1.0.0`](https://github.com/schulzee/harborth-k25n-k34n-k355/releases/tag/v1.0.0) | — | [`papers/paper_k25n_k34n_k355.pdf`](papers/paper_k25n_k34n_k355.pdf) | All-$n$ ($n \ge 1$, zero gap) $K_{2,5,n}$ Zarankiewicz-to-Harborth bridge (`1,970` `lrat-check`), unconditional classical $\mathrm{cr}(K_{2,5,1..10})$, $\mathrm{cr}(K_{3,4,1..10})$, $\mathrm{cr}(K_{3,5,5}) = \overline{\mathrm{cr}}(K_{3,5,5}) = 92$, zero-gap even $K_{4,4,2r}$ (`AllEvenGapCollapse.lean`), & `75.3 KB` pure-stdlib Level-3 $K_{7,n}/K_{8,n}$ cert. |
| 3 | [`schulzee/harborth-k33n`](https://github.com/schulzee/harborth-k33n) | [`v1.1.1`](https://github.com/schulzee/harborth-k33n/releases/tag/v1.1.1) | [`10.5281/zenodo.24724222`](https://doi.org/10.5281/zenodo.24724222) | [`papers/paper_k33n.pdf`](papers/paper_k33n.pdf) | Unconditional classical $\mathrm{cr}(K_{3,3,n}) = H(3,3,n)$ for all $n \ge 1$ (zero SAT, `[2-ref]`). |
| 4 | [`schulzee/harborth-knnn-flag`](https://github.com/schulzee/harborth-knnn-flag) | [`v3.1.0`](https://github.com/schulzee/harborth-knnn-flag/releases/tag/v3.1.0) | [`10.5281/zenodo.24775987`](https://doi.org/10.5281/zenodo.24775987) | [`papers/paper_knnn_flag.pdf`](papers/paper_knnn_flag.pdf) | General topological $m=7$ tripartite & $m=8$ bipartite flag-algebra bounds (`> 0.9563` / `> 0.9589` / `> 0.9661`) + stability refutations (`[2-ref]`). |
| 5 | [`schulzee/harborth-k444-k446`](https://github.com/schulzee/harborth-k444-k446) | [`v1.0.0`](https://github.com/schulzee/harborth-k444-k446/releases/tag/v1.0.0) | — | [`papers/paper_k444_k446.pdf`](papers/paper_k444_k446.pdf) | Unconditional classical $\mathrm{cr}(K_{4,4,4})=60$, $\mathrm{cr}(K_{4,4,5})=92$, $\mathrm{cr}(K_{4,4,6})=124$ (`9,098` `lrat-check` proofs, `F1–F11`). |
| 6 | [`schulzee/harborth-k44n-woodall-horizon`](https://github.com/schulzee/harborth-k44n-woodall-horizon) | [`v1.0.0`](https://github.com/schulzee/harborth-k44n-woodall-horizon/releases/tag/v1.0.0) | [`10.5281/zenodo.24944585`](https://doi.org/10.5281/zenodo.24944585) | [`papers/paper_k44n_woodall_horizon.pdf`](papers/paper_k44n_woodall_horizon.pdf) | Unconditional classical $\mathrm{cr}(K_{4,4,7..10}) = 168, 212, 268, 324$, General Reversed-Pair Peeling, Even-Part Horizon Collapse (Lean 4.33.1), & $D_8 - 6J$ non-copositivity. |
| 7 | [`schulzee/harborth-conjd`](https://github.com/schulzee/harborth-conjd) | [`v4.0.0`](https://github.com/schulzee/harborth-conjd/releases/tag/v4.0.0) | [`10.5281/zenodo.24775759`](https://doi.org/10.5281/zenodo.24775759) | [`papers/paper_conjd.pdf`](papers/paper_conjd.pdf) | Unbalanced $\mathbb{F}_2$ edge-chain polynomial detectors (Conjecture D): all $N \ge 5$ at $e_2 \le 2$, $e_2 \le 4$ through $N=21$, full $N \le 15$ & $N=17$ + Lean 4.33.1 core. |
| 8 | [`schulzee/harborth-knnn-pure`](https://github.com/schulzee/harborth-knnn-pure) | [`v2.0.0`](https://github.com/schulzee/harborth-knnn-pure/releases/tag/v2.0.0) | [`10.5281/zenodo.24777722`](https://doi.org/10.5281/zenodo.24777722) | [`papers/paper_knnn_pure.pdf`](papers/paper_knnn_pure.pdf) | Zero-computer pure-math bounds breaking $7/9$ (`389/500 = 0.7780` $\mathrm{iocr}$, `> 0.7907` $\mathrm{cr}$ mod. `[SS]` 2026) + local-interleaving Hankel & coupled 3-axis analysis. |

See [`papers/INDEX.md`](papers/INDEX.md) for quick summaries of all eight archived PDFs.

---

## 3. Logical Dependency Architecture (Zero `[SS]` on All Unconditional Releases)

Every unconditional classical theorem in this program relies **strictly** on published classical theorems (Kleitman 1970, Woodall 1993, Tutte 1970 / Wu odd-crossing parity, Jordan Curve Theorem) together with our self-contained Lean 4 / pure-Python / `lrat-check` verifiers — with **zero dependence** on late-2026 unrefereed Zarankiewicz preprints (`[SS]`) and **zero dependence** on any 6-vertex flag atlas (`atlas6`) for finite crossing-number proofs. Conditional bounds are segregated into their own explicitly labeled branches.

```mermaid
flowchart TD
    subgraph Classical["Published Classical Foundations (Zero Unrefereed Preprints)"]
        K70["Kleitman (1970): cr(K_{m,n}) = Z(m,n) for min(m,n) <= 6"]
        W93["Woodall (1993): cr(K_{7,7}) = 81, cr(K_{7,9}) = 144 -> K_{8,10} = 240"]
        T70["Tutte (1970) / Wu & JCT: Odd-Crossing Parity & Spherical Embeddings"]
        B26["Balogh et al. (2026): cr(K_{n,n}) >= 0.96936 Z(n,n)"]
    end

    subgraph Structural["Self-Contained Structural Engines (Lean 4.33.1 & Pure Stdlib)"]
        P124["General Reversed-Pair Peeling (All K_{l,m,n}, Lean 4)"]
        E129["Even-Part Horizon & Zero-Gap Collapse (Lean 4)"]
    end

    subgraph Unconditional["Unconditional Classical Releases (ZERO [SS] Dependence)"]
        R_K33N["harborth-k33n (v1.1.1): All-n cr(K_{3,3,n}) = H(3,3,n)"]
        R_K446["harborth-k444-k446 (v1.0.0): cr(K_{4,4,4..6}) = 60, 92, 124"]
        R_K44N["harborth-k44n-woodall-horizon (v1.0.0): cr(K_{4,4,7..10}) = 168..324"]
        R_UP8["harborth-k25n-k34n-k355 (v1.0.0): cr(K_{2,5,1..10}), cr(K_{3,4,1..10}), cr(K_{3,5,5}) = 92, Level-3 K_{7,n}"]
        R_FLAG_P["harborth-knnn-flag (v3.1.0, Pure & Balogh): > 0.9563 / > 0.9589"]
        R_ATLAS["harborth-barrier-atlas (v2.0.0): 7 Proved Barrier Categories"]
    end

    subgraph Conditional["Explicitly Conditional Branches (Mod. Zarankiewicz / [SS] 2026)"]
        Z_ASSUMP["Conditional Input: Global Zarankiewicz / [SS] (2026)"]
        R_FLAG_Z["harborth-knnn-flag (v3.1.0, +G_1): > 0.966121"]
        R_PURE["harborth-knnn-pure (v2.0.0): Pure-Math > 0.7780 iocr / > 0.7907 cr"]
        R_CONJD["harborth-conjd (v4.0.0): Unbalanced Detectors (Pure Core + Conditional iocr)"]
        R_BRIDGE["harborth-k25n-k34n-k355 (v1.0.0): All-n K_{2,5,n} Zarankiewicz Bridge"]
    end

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

Every file in this hub repository (including all eight archived manuscripts in `papers/`) is covered by [`SHA256SUMS`](SHA256SUMS):

```bash
shasum -a 256 -c SHA256SUMS
```

To independently verify the theorems, certificates, and proofs of any individual track, follow the standalone verification instructions in the corresponding repository listed in Section 2 (for example, `python3 -B -O run_all_barrier_atlas.py` in `harborth-barrier-atlas` runs all 6 pure-stdlib verifiers / 27 sections in ~20–45 s with zero external dependencies).

---

## 5. Citation & License

- **Citation:** See [`CITATION.cff`](CITATION.cff) for this hub repository, and each individual repository's `CITATION.cff` / Zenodo DOI for specific theorems and datasets.
- **License:** MIT License for repository metadata and code; manuscripts under `papers/` are additionally available under CC BY 4.0. See [`LICENSE`](LICENSE).
