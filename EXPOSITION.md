# The Birch–Swinnerton-Dyer Rank Conjecture over $\mathbb{Q}$: Mathematical Statement, Proof Architecture, and Lean Verification

**Exposition for:** **JSP-000003 · Birch–Swinnerton-Dyer conjecture (BSD)** ([MathDB #315850](https://mathdb.com/p/315850/birch-and-swinnerton-dyer-conjecture))  
**Track:** The Justin Sun Prize MathDB pilot — **Exposition (20% share)**  
**Primary Lean & preprint pin:** `openai/math` commit [`25d68c071b4859f800ddbe07a3d51f37830104d2`](https://github.com/openai/math/tree/25d68c071b4859f800ddbe07a3d51f37830104d2) (December 19, 2026 edition; merged `2026-12-20T01:19:35Z`, PR #10)  
**Catalog & pilot pin:** `TheJustinSunPrize/awards` commit [`f6ef7124a8569d2549c2614c6cf64e8da9b32d5e`](https://github.com/TheJustinSunPrize/awards/tree/f6ef7124a8569d2549c2614c6cf64e8da9b32d5e)  
**Verification reference:** [Andrew Sutherland (MIT), *Lean exports of OpenAI's proofs of weak BSD and related results*](https://math.mit.edu/~drew/openai-bsd/) (last updated `2026-12-24 04:33 UTC`)

> **Important scope distinction up front:** OpenAI's December 19, 2026 release proves and formalizes the **weak Birch–Swinnerton-Dyer conjecture (rank equality) over $\mathbb{Q}$**:
> $$\operatorname{rank} E(\mathbb{Q}) = \operatorname{ord}_{s=1} L(E, s)$$
> for every elliptic curve $E/\mathbb{Q}$, together with meromorphic continuation of $L(E, s)$ (in fact, entire continuation via modularity in the internal proof). It does **not** prove the **strong/refined BSD leading-coefficient formula over $\mathbb{Q}$**, which remains open and unformalized in general. By contrast, companion challenges in the same family prove the finiteness of the Tate–Shafarevich group $\Sha(A/K)$ for every abelian variety over every number field and the **full** BSD formula over global function fields.

---

## Summary matrix: what is proved, formalized, verified, and still open

| Statement | Scope | `openai/math` (`25d68c071b48`) manuscript | Lean formalization & theorem | Sutherland verification (`2026-12-20` & `2026-12-24`) |
| --- | --- | --- | --- | --- |
| **Weak BSD over $\mathbb{Q}$** | $\operatorname{rank} E(\mathbb{Q}) = \operatorname{ord}_{s=1} L(E,s)$ (Clay Millennium Prize statement, Wiles p. 2) | Proved (896 pp. `paper.pdf`) | Yes — `WeierstrassCurve.Affine.Rat.weakBSD` (`ComparatorChallenges/BSD.lean`) | **Pass (8/8 checks × 2 runs)** |
| **Strong / refined BSD over $\mathbb{Q}$** | Leading Taylor coefficient $L^{(r)}(E,1)/r! = \Omega\,\mathrm{Reg}\,|\Sha|\prod c_p / |E(\mathbb{Q})_{\mathrm{tors}}|^2$ | **Not proved** in general (earlier Oct 7, 2026 preprint treats Selmer corank $\le 1$ only) | **No** (`WeierstrassCurve.Affine.Rat.strongBSD` remains `sorry` in Formal Conjectures) | N/A |
| **Elliptic curve RH over $\mathbb{Q}$** | Every zero of every completed $\Lambda(E, s)$ has $\operatorname{Re}(s) = 1$ | Proved (symmetric-powers paper) | Yes — `OAI.NumberTheory.EllipticRank.arithmetic` (extracted as `EllipticRH.lean`) | **Pass (8/8 checks × 2 runs)** |
| **RH for $\operatorname{Sym}^m E$ ($m \ge 2$)** | All zeros of $\Lambda(\operatorname{Sym}^m E, s)$ have $\operatorname{Re}(s) = (m+1)/2$ | Claimed (symmetric-powers paper) | **No** (explicitly excluded by `lean/docs/386.md`) | Not covered |
| **Finiteness of $\Sha(E/\mathbb{Q})$** | $|\Sha(E/\mathbb{Q})| < \infty$ | Proved (Sha paper) | Yes — `WeierstrassCurve.Affine.Rat.finite_tateShafarevich` (`ShaFiniteness.lean`) | **Pass (8/8 checks × 2 runs)** |
| **Finiteness of $\Sha(A/K)$** | $|\Sha(A/K)| < \infty$ for abelian varieties over number fields | Proved (Sha paper) | Yes — `SAV.AbVar.finite_tateShafarevich` (`ShaAV.lean`) | **Pass (8/8 checks × 2 runs)** |
| **Full BSD + finite $\Sha$ over global function fields** | Rank, leading coefficient, and $|\Sha| < \infty$ (incl. $p$-primary part) | Proved (Tate-conjecture paper) | Yes — `OAI.ArithmeticGeometry.FunctionField.Comparator.birch_swinnerton_dyer` | **Pass (8/8 checks × 2 runs)** |
| **Tate conjecture for divisors ($\dim \le 2$, $\mathbb{F}_q$)** | $\mathbb{Q}_\ell$ and $\mathbb{Z}_\ell$ coefficients ($\ell \neq \operatorname{char}\mathbb{F}_q$) | Proved (dim $\le$ arbitrary in paper) | Yes — `tate_divisors_surface` & `tate_divisors_surface_integral` (dim $\le 2$ over $\mathbb{F}_q$ only) | **Pass (8/8 checks × 2 runs)** |

> **Commit pin note:** Commit [`0a7d702ba75db81ba09de7600adeefcd637588c1`](https://github.com/openai/math/commit/0a7d702ba75db81ba09de7600adeefcd637588c1) is OpenAI's **December 12, 2026** merge (PR #8) and contains none of the family-386 BSD files or preprints. All BSD Lean modules, documentation (`lean/docs/386.md`), and preprints in this exposition refer to commit [`25d68c071b4859f800ddbe07a3d51f37830104d2`](https://github.com/openai/math/commit/25d68c071b4859f800ddbe07a3d51f37830104d2) (December 19, 2026 edition, PR #10, committed `2026-12-20T01:19:35Z`).

---

## 1. Historical context

The Birch–Swinnerton-Dyer conjecture asks how the global algebraic structure of rational points on an elliptic curve $E/\mathbb{Q}$ is encoded in its local point counts modulo primes $p$.

1. **Finite generation of $E(\mathbb{Q})$ (1922–1929).** Mordell (1922) proved that for an elliptic curve $E/\mathbb{Q}$, the abelian group $E(\mathbb{Q})$ is finitely generated: $E(\mathbb{Q}) \simeq E(\mathbb{Q})_{\mathrm{tors}} \oplus \mathbb{Z}^r$ for a finite torsion subgroup and a nonnegative integer $r = \operatorname{rank} E(\mathbb{Q})$. Weil (1928 thesis; *Acta Math.* 1929) generalized this to abelian varieties over number fields.
2. **Numerical experiments and formulation (1963–1966).** Birch and Swinnerton-Dyer (*Notes on elliptic curves. I–II*, 1963, 1965) studied the growth of partial products $\prod_{p \le x,\, p \nmid N} (\#E(\mathbb{F}_p)/p)$ and formulated both the rank conjecture (relating $r$ to the order of vanishing of the Hasse–Weil $L$-function $L(E, s)$ at $s = 1$) and the refined leading-coefficient formula. Tate (1966, 1974) surveyed the conjecture, introduced its geometric function-field analogue, and formulated its structural context alongside $\Sha$.
3. **Complex multiplication and low analytic rank (1977–1991).** Coates and Wiles (1977) showed that for CM elliptic curves over $\mathbb{Q}$, $L(E, 1) \neq 0$ implies $E(\mathbb{Q})$ is finite; Rubin (1987) proved finiteness of $\Sha(E/\mathbb{Q})$ in the CM setting with $L(E, 1) \neq 0$. Gross and Zagier (1986) linked $L'(E/K, 1)$ over imaginary quadratic fields $K$ to canonical heights of Heegner points, and Kolyvagin (1989, 1990) constructed Euler systems bounding rank and $\Sha$. Together with quadratic-twist nonvanishing theorems (Bump–Friedberg–Hoffstein 1990; Murty–Murty 1991; Friedberg–Hoffstein 1995), these results established $\operatorname{rank} E(\mathbb{Q}) = \operatorname{ord}_{s=1} L(E, s)$ and finiteness of $\Sha(E/\mathbb{Q})$ whenever $\operatorname{ord}_{s=1} L(E, s) \le 1$.
4. **Modularity (1995–2001).** Wiles (1995) and Taylor–Wiles (1995) proved modularity of semistable elliptic curves over $\mathbb{Q}$; Breuil, Conrad, Diamond, and Taylor (2001) extended this to all elliptic curves over $\mathbb{Q}$. Modularity establishes Hasse's conjecture: $L(E, s)$ admits a holomorphic (entire) continuation to $\mathbb{C}$ and satisfies a functional equation for $\Lambda(E, s) = (\sqrt{N}/(2\pi))^s \Gamma(s) L(E, s)$ relating $s$ to $2 - s$ with root number $\epsilon = \pm 1$.
5. **Euler systems, parity, and statistical results (2004–2025).** Kato (2004) built an Euler system linking modular $L$-values to Selmer groups. T. and V. Dokchitser (2010, 2011) analyzed BSD quotients modulo squares and established parity results ($\operatorname{rank} E(\mathbb{Q}) \equiv \operatorname{ord}_{s=1} L(E, s) \pmod 2$ under finiteness of $2$- and $3$-primary $\Sha$ over $\mathbb{Q}(E[2])$). Bhargava, Skinner, and Zhang (2014) proved rank equality for a positive-density majority of elliptic curves over $\mathbb{Q}$ ordered by height. W. Zhang (2014) and Skinner (2020) proved converse theorems passing from algebraic rank or Selmer corank $1$ to $\operatorname{ord}_{s=1} L(E, s) = 1$ under local/Galois hypotheses. In analytic number theory, Mestre (1981–1982) and Bober (2013) used explicit formulas with triangular weights to probe analytic rank, while Sheth (2025) refined Goldfeld's relation between the original Euler-product asymptotic, rank equality, and the Riemann hypothesis for $L(E, s)$.
6. **Prior analytic-rank barrier.** For $\operatorname{ord}_{s=1} L(E, s) > 1$, both $L(E, 1)$ and $L'(E, 1)$ vanish, so $L'(E/K, 1) = 0$ for every quadratic twist $K/\mathbb{Q}$, blocking direct Gross–Zagier–Kolyvagin extraction of independent points.
7. **OpenAI releases and independent formal checks (October–December 2026).** OpenAI's October 7, 2026 preprints addressed Selmer corank $\le 1$ (including an exact BSD formula in coranks $0$ and $1$). On December 19, 2026 (merged December 20 UTC), OpenAI added **family 386** to `openai/math`, claiming weak BSD over $\mathbb{Q}$, finiteness of $\Sha$ for abelian varieties over number fields, RH for elliptic curves over $\mathbb{Q}$ and their symmetric powers, and the Tate conjecture for divisors in positive characteristic (with full BSD over global function fields). Andrew Sutherland (MIT), with Claude Code, exported and independently checked the six Lean targets on isolated AWS machines on December 20, 2026, and repeated all 48 checks on December 24, 2026 after deleting the build machines and switching AWS availability zones.

---

## 2. Weak BSD vs strong BSD, Clay scope, and formal statements

### 2.1 Mathematical formulations

Let $E/\mathbb{Q}$ be an elliptic curve of conductor $N$. For each prime $p$, define $a_p = p + 1 - \#E(\mathbb{F}_p)$ if $p \nmid N$, and $a_p = 1, -1, 0$ according as a minimal model of $E$ at $p$ has split multiplicative, nonsplit multiplicative, or additive reduction. For $\operatorname{Re}(s) > 3/2$, Hasse's bound $|a_p| \le 2\sqrt{p}$ ensures absolute convergence of the **complete Hasse–Weil Euler product**:
$$L(E, s) = \prod_{p \nmid N} (1 - a_p p^{-s} + p^{1-2s})^{-1} \prod_{p \mid N} (1 - a_p p^{-s})^{-1}.$$

- **Weak BSD (rank equality) over $\mathbb{Q}$:** $L(E, s)$ extends meromorphically (by modularity, holomorphically) to $\mathbb{C}$, and its order of vanishing at $s = 1$ equals the Mordell–Weil rank:
  $$\operatorname{ord}_{s=1} L(E, s) = \operatorname{rank} E(\mathbb{Q}).$$
  In the Taylor expansion $L(E, s) = \sum_{j \ge 0} c_j (s - 1)^j$, this asserts $c_j = 0$ for $0 \le j < r$ and $c_r \neq 0$, where $r = \operatorname{rank} E(\mathbb{Q})$.
- **Strong (refined) BSD over $\mathbb{Q}$:** Asserts weak BSD, finiteness of the Tate–Shafarevich group $\Sha(E/\mathbb{Q})$, and the exact value of the leading coefficient:
  $$\frac{L^{(r)}(E, 1)}{r!} = \frac{\Omega(E) \cdot \operatorname{Reg}(E) \cdot |\Sha(E/\mathbb{Q})| \cdot \prod_{p} c_p}{|E(\mathbb{Q})_{\mathrm{tors}}|^2},$$
  where $\Omega(E)$ is the real period (with connected-component multiplicity), $\operatorname{Reg}(E)$ is the Néron–Tate canonical height regulator, and $c_p$ are the local Tamagawa numbers. (Over a general number field $K$, the denominator includes $\sqrt{|\operatorname{disc}(K)|}$, as formalized in `FormalConjectures/Millennium/BSD.lean`'s `bsdQuotient`.)

### 2.2 What the Clay Millennium Prize Problem actually states

In Andrew Wiles's official Clay Mathematics Institute problem description ([`birchswin.pdf`](https://www.claymath.org/wp-content/uploads/2022/05/birchswin.pdf), p. 2), the **Millennium Prize Problem** itself is stated as:

> **Conjecture (Birch and Swinnerton-Dyer).** The Taylor expansion of $L(C, s)$ at $s = 1$ has the form $L(C, s) = c(s - 1)^r + \text{higher order terms}$ with $c \neq 0$ and $r = \operatorname{rank}(C(\mathbb{Q}))$.

Wiles defines the **incomplete** $L$-series omitting primes $p \mid 2\Delta$ (for a Weierstrass model $y^2 = x^3 + ax + b$ with $a, b \in \mathbb{Z}$ and discriminant $\Delta$), and places the **refined leading-coefficient formula** (together with the conjectured finiteness of $\Sha_C$) in **Remark 1** (p. 2).

Two technical points confirm equivalence of the order statement:
1. **Complete vs incomplete Euler product:** At every bad prime $p$, the reciprocal Euler factor at $s = 1$ is $1 - a_p/p \in \{1 - 1/p,\, 1 + 1/p,\, 1\}$, which is holomorphic and nonzero at $s = 1$. Hence omitting any finite set of Euler factors leaves $\operatorname{ord}_{s=1}$ unchanged.
2. **Meromorphic vs holomorphic continuation:** `HasMeromorphicContinuation` asks for a meromorphic function $L$ on $\mathbb{C}$ agreeing with `E.LSeries` on $\operatorname{Re}(s) > 3/2$. Two meromorphic functions on $\mathbb{C}$ agreeing on that half-plane agree off a discrete set, so `meromorphicOrderAt L 1` is independent of the choice of continuation. Moreover, OpenAI's proof internally constructs an **entire** (`Differentiable ℂ L`) continuation via modularity (`RankCircuits.LT.modularity`).

### 2.3 Verbatim Lean challenge statement (`ComparatorChallenges/BSD.lean`)

The formal challenge in [`lean/ComparatorChallenges/BSD.lean`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/ComparatorChallenges/BSD.lean) imports only `Mathlib` (at tag `v4.34.1`, commit `d13f23b723b8a846827a245b89c10fc7d3f11612`, Lean `v4.34.1`). It is copied from `google-deepmind/formal-conjectures` commit `6d4b1f312c615f635929deee443bc13ca01d6110` (`FormalConjectures/Millennium/BSD.lean` plus `HasMeromorphicContinuation` from `FormalConjectures/Wikipedia/HasseWeil.lean`), with `strongBSD`, API lemmas, and attributes removed.

```lean
namespace HasseWeil

variable {K : Type*} [Field K] [NumberField K]

/-- The $L$-series of `E` has the meromorphic continuation `L` if `L` is meromorphic on
$\mathbb{C}$ and agrees with `E.LSeries` on $\operatorname{Re} s > 3/2$, where the series
converges absolutely. -/
def HasMeromorphicContinuation (E : WeierstrassCurve K) (L : ℂ → ℂ) : Prop :=
  Meromorphic L ∧ ∀ s : ℂ, 3 / 2 < s.re → L s = E.LSeries s

end HasseWeil

namespace WeierstrassCurve.Affine

open HasseWeil

namespace NumberField

variable {K : Type*} [Field K] [NumberField K] [DecidableEq K] (E : Affine K)

/-- Weak BSD asserts that the L-series admits a meromorphic continuation
whose order at one equals the Mordell–Weil rank. -/
def WeakBSD : Prop :=
  ∃ L : ℂ → ℂ, HasMeromorphicContinuation E L ∧ meromorphicOrderAt L 1 = Module.finrank ℤ E.Point

end NumberField

namespace Rat

variable (E : Affine ℚ) [E.IsElliptic]

/-- The **weak Birch and Swinnerton-Dyer conjecture** over `ℚ`, a Clay Millennium Prize Problem. -/
theorem weakBSD : NumberField.WeakBSD E := by
  sorry

end Rat

end WeierstrassCurve.Affine
```

In Sutherland's independent check, unfolding `HasMeromorphicContinuation` and `WeakBSD` yields pure Mathlib constants (`WeierstrassCurve.LSeries`, `Meromorphic`, `meromorphicOrderAt`, `Module.finrank`, `WeierstrassCurve.Affine.Point`), and Lean accepts equality with the challenge statement by definitional equality (`rfl`):

```lean
def weakBSDStmt : Prop :=
  ∀ (E : WeierstrassCurve.Affine ℚ) [E.IsElliptic],
    ∃ L : ℂ → ℂ,
      (Meromorphic L ∧ ∀ s : ℂ, 3 / 2 < s.re → L s = WeierstrassCurve.LSeries E s) ∧
      meromorphicOrderAt L 1 = Module.finrank ℤ E.Point
```

Here `WeierstrassCurve.LFunction` (in Mathlib `v4.34.1`, `Mathlib/AlgebraicGeometry/EllipticCurve/LFunction.lean`) computes the Euler product over all primes using a minimal model over `p.adicCompletionIntegers K`, with `1 - a_p T + q T^2` at good reduction, `1 - T` at split multiplicative reduction, `1 + T` at nonsplit multiplicative reduction, and `1` at additive reduction. Note also that `ComparatorChallenges/BSD.lean` uses `WeierstrassCurve.Affine ℚ` with `[E.IsElliptic]`, covering every rational elliptic curve given by a general Weierstrass equation.

### 2.4 Alignment with `JSP-000003`

In `TheJustinSunPrize/awards` (`problems/catalog-0001-0100.md#JSP-000003`), the problem description reads verbatim:

> *"Does the rank of an elliptic curve's rational-point group equal the order of vanishing of its L-function at one? The strong form also predicts the leading coefficient."*

Thus `JSP-000003`'s core question and Wiles's Clay Millennium Prize statement both ask for **weak BSD over $\mathbb{Q}$**, while explicitly noting the stronger leading-coefficient conjecture as a further refinement.

---

## 3. Architecture of OpenAI's December 19, 2026 proof

OpenAI's main manuscript, [*On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over $\mathbb{Q}$*](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf) (896 pages, PDF SHA-256 `3f159abc3488649cae83cd96397c596d8ed66684a8a33dc85411d2880c05e465`), proves the two inequalities independently:

- **Theorem 1.1 (`thm:main`):** For every elliptic curve $E/\mathbb{Q}$, $\operatorname{rank} E(\mathbb{Q}) = \operatorname{ord}_{s=1} L(E, s)$.
- **Part I — Vanishing from points (`thm:rank-upper`, Ch. 2–7):** If $E(\mathbb{Q})$ contains $m$ points independent modulo torsion, then $c_j = 0$ for $0 \le j < m$, so $\operatorname{rank} E(\mathbb{Q}) \le \operatorname{ord}_{s=1} L(E, s)$.
- **Part II — Points from vanishing (`st:15.2`, Ch. 8–15):** If $c_j = 0$ for $0 \le j < m$, then $E(\mathbb{Q})$ contains $m$ points independent modulo torsion, so $\operatorname{ord}_{s=1} L(E, s) \le \operatorname{rank} E(\mathbb{Q})$.
- **Applications (Ch. 16):** Prime-power count without exceptional sets, quadratic twists and multiquadratic extensions, Selmer coranks (combining with finiteness of $\Sha$), congruent numbers via Tunnell's criterion, and the Mordell–Weil computation stopping rule (Stein).

Neither inequality uses finiteness of $\Sha$ (only the Chapter 16 Selmer-corank corollary invokes it). Both parts build on arithmetic tensor geometry, the companion symmetric-powers paper (`[I]`), and the companion $\Sha$-finiteness paper (`[II]`), with the extended Riemann hypothesis for Dedekind zeta functions entering through `[I]`.

### 3.1 Core organizing idea: synthetic intersection theory via restriction maps

Over a finite field $\mathbb{F}_p$, for a curve $C = E_{\mathbb{F}_p}$ and $A(p^j) = 1 + p^j - \#C(\mathbb{F}_{p^j})$, the quantity $-A(p^j)$ is the intersection number $(\Gamma_0 - H - V) \cdot (\Gamma_j - p^j H - V)$ on $C \times C$, where $\Gamma_j$ is the graph of $X = F^j Y$ and $H, V$ are fibers. That intersection count equals the codimension (total cokernel length) of joint evaluation maps $H^0(C, \mathcal{L}) \to \mathcal{L}_Y \oplus \mathcal{L}_{F^j Y}$.

To combine point counts across *many* primes — whose Frobenius graphs live on different surfaces — the proof replaces geometric intersections with **common quotients of two evaluation maps** from a single arithmetic *bundle of sections* indexed by continuous log-frequency $x = \log s$. Shifting $x$ by $j\log p$ inside an interval $I$ of length $L$ produces the triangular weight $|I \cap (I - j\log p)| = (L - j\log p)_+$, matching the explicit-formula sum:
$$T_L := -\frac{2}{L^2} \sum_{\substack{p \nmid N,\, j \ge 1 \\ p^j < e^L}} (L - j\log p) \frac{A(p^j)\log p}{p^j} = \operatorname{ord}_{s=1} L(E, s) + O_E(L^{-1}).$$

### 3.2 Part I: From rational points to central vanishing (Chapters 2–7)

Given $m = \operatorname{rank} E(\mathbb{Q}) > 0$ independent rational points:

1. **Canonical-height orthonormal basis & translated flags (Ch. 4–5).** Approximating an orthonormal basis $e_1, \dots, e_m$ of $E(\mathbb{Q}) \otimes \mathbb{R}$ (for the Néron–Tate canonical height pairing $\langle P, Q \rangle_{\widehat{h}} = \frac{1}{2}(\widehat{h}(P+Q) - \widehat{h}(P) - \widehat{h}(Q))$) by rational combinations over a common field of division points allows translating vanishing filtrations $F_Q^k = H^0(E, \mathcal{L}(-k[Q]))$ by length $t$ in each direction.
2. **Row-and-column height comparison (Ch. 3, Ch. 7).** Subdividing $I$ into short intervals (rows) and translation rounds (columns) forms a weighted height-decrease sum $W$. Using simultaneous interpolation and packing (from `[II]`) so a single system of flags serves both directions:
   - *Column upper bound:* Comparing local flags to restrictions of one global flag gives $W \le m + \mathcal{Q}$ to leading order, where $\mathcal{Q}$ records savings from common quotients across primes.
   - *Row lower bound:* Keeping an auxiliary copy of each flag with weight average $2/L$ over $I$ forces $W \ge 2m$ to leading order.
   - Combining yields $\liminf_{L \to \infty} \inf \mathcal{Q} \ge m$.
3. **Frobenius recurrence and trace-zero cancellation (Ch. 2, Ch. 6).** Writing $a_p = 2\sqrt{p}\cos\theta_p$, normalized velocity changes $U_i$ at frequencies $p^i s$ satisfy $U_{i+2} - 2\cos\theta_p\, U_{i+1} + U_i = 0$ with mean $0$ and variance $2$. For $a_p \neq 0$, this yields $\mathbb{E}[U_i U_{i+j}] = 2\cos(j\theta_p) = p^{-j/2} A(p^j)$. For $a_p = 0$, the sequence has period 4 ($A, B, -A, -B, \dots$), and averaging over subdivisions shifts the origin by one step to cancel adjacent products. Paired with the common-quotient length factor $(\log p)/p^{j/2}$ and factor $-\frac{1}{2}(2/L)^2$, the mean $\mathbb{E}[\mathcal{Q}]$ converges to $\lim_{L \to \infty} T_L = \operatorname{ord}_{s=1} L(E, s)$, proving $m \le \operatorname{ord}_{s=1} L(E, s)$.

Note that in Lean, `OAI.NumberTheory.EllipticRank.arithmetic` simultaneously delivers `RankBound E`, `EllipticRH E` (all zeros of every completed $\Lambda$ lie on $\operatorname{Re}(s) = 1$), and `Radial E` (a right-half-plane logarithmic-derivative lower bound).

### 3.3 Part II: From a central zero to rational points (Chapters 8–15)

Assuming $r = \operatorname{ord}_{s=1} L(E, s) > 0$:

1. **Order of vanishing as a quadratic dimension drop (Ch. 8–9).** Coupling two bundles of sections in a tensor product and attaching a unit-quaternion phase $\gamma$ (or circle normalizer in the CM case) allows varying a mixed degree $q$ while keeping fiber degrees $\mu, \nu$ fixed. As $L \to \infty$, the normalized dimension ("width") behaves like $w_1 w_2 - r|q|^2$.
2. **Constructing $r$ Frobenius-compatible orthonormal directions (Ch. 10–12).** Measuring cross terms across $n \ge 4r$ pairs gives a random real Gram matrix of rank at most $4r$ whose top $4r$ normalized eigenvalues satisfy $\mathbb{E}\sum_{i=1}^{4r} (\lambda_i - 1/4)^2 = O(1/n)$, forcing rank $4r$ with positive probability. Arranging two commuting quaternion actions and splitting $\mathbb{H} \otimes_{\mathbb{R}} \mathbb{H}^{\mathrm{op}} \simeq M_4(\mathbb{R})$ into four isometric summands yields $r$ orthonormal directions $e_1, \dots, e_r$ compatible with Frobenius.
3. **Near-return at a good prime $p$ (Ch. 13–14).** On translated dual families (where the slope formula replaces $w\|Z\|^2$ with $w\|Z - t_i e_i\|^2$), a packing theorem finds large integers $t_i$ whose action nearly returns to the origin at one good prime $p$, with comparison depth proportional to $R$ and $\min_i t_i^2 / R \to \infty$.
4. **Recovering points via diagonal Frobenius tests (Ch. 15).** Comparing widths $n$ and $\ell n$ at a second large prime $\ell$ against a third variable $Z$ turns the Frobenius relation into $u(Z) = u(Z)^\ell$, forcing $u(Z) \in \mathbb{F}_\ell$ and killing at least $98\%$ of the local length once the third width is large enough. Applying powers of a degree-$h$ binary form across finitely many large primes $\ell$ would force the slope to grow like $\sum_\ell (\log\ell)/\ell$ (divergent) unless multiplication fails to be injective in characteristic $0$. At the first kernel failure, a zero $P_i$ is pinned uniquely by Taylor functionals of depth $k$ with $2k < \deg \mathcal{L}$ (via Riemann–Roch).
5. **Rationality and independence modulo torsion (Ch. 15).** Varying $\ell$ with $P_i$ fixed forces at least $0.98\,d$ degree-one places over every sufficiently large $\ell$ for $d = [K:\mathbb{Q}]$, where $K$ is generated by either affine coordinate; if $d > 1$, this contradicts the $O_K(X)$ ideal-norm count, so $P_i \in E(\mathbb{Q})$. Finally, if $\sum_i v_i P_i = O$ with nonzero $v \in \mathbb{Z}^r$, pulling back a section of $\mathcal{O}_E(2[O])$ via $(z_i) \mapsto \sum_i v_i z_i$ yields $\sum_i t_i^2 v_i^2 \ll_r R \sum_i v_i^2$, contradicting $t_i^2/R$ arbitrarily large.

### 3.4 Exact Lean module mapping

Only files directly inspected at `openai/math@25d68c071b4859f800ddbe07a3d51f37830104d2` are cited for declaration-level details; directory numbering `C02`–`C16` in `lean/OAI/NumberTheory/BSD/` mirrors Chapters 2–16 of `paper.pdf`.

| Lean file (under `lean/`) | Key declaration(s) | Role in proof |
| --- | --- | --- |
| `ComparatorChallenges/BSD.lean` | `HasseWeil.HasMeromorphicContinuation`, `WeierstrassCurve.Affine.NumberField.WeakBSD`, `WeierstrassCurve.Affine.Rat.weakBSD` | Mathlib-only target statement (from Formal Conjectures `6d4b1f31`, proof `sorry`) |
| `ComparatorChallenges/BSD.json` | Challenge config | Pairs challenge module with solution module `OAI.NumberTheory.BSD.WeakBSD`, axioms `propext`, `Classical.choice`, `Quot.sound` |
| `OAI/NumberTheory/BSD/WeakBSD.lean` | `atlas_coeff`, `lSeries_eq`, `WeierstrassCurve.Affine.Rat.weakBSD` | Matches `RankCircuits.LT.modularity`'s Euler product to Mathlib's `WeierstrassCurve.LSeries`, instantiates `BSD.RADCOM.main`, converts `Module.rank` to `Module.finrank` and `analyticOrderAt` to `meromorphicOrderAt` |
| `OAI/NumberTheory/BSD.lean` | `independentPoints`, `rankLowerBound`, `main` | Public assembly combining `EllipticRank.upper` and `RADCOM.independent` via `Assembly.of_bounds` |
| `OAI/NumberTheory/BSD/Assembly.lean` | `of_bounds` | Proves `MainStatement` from `EllipticRank.Upper` and `BSD.Lower` via `le_antisymm` |
| `OAI/NumberTheory/BSD/Statement.lean` | `MainStatement`, `Lower` | Freezes exact rank-equality and lower-bound propositions |
| `OAI/NumberTheory/BSD/RADCOM.lean` | `main`, `lower`, `independent` | Connects `RADCOM.Join.MainStatement`, `Join.Lower`, and `Join.LowerShort` |
| `OAI/NumberTheory/BSD/RADCOM/ShortBridge.lean` | `reduce_short`, `torsion_indep`, `independent_of_short`, `lower_of_short` | Reduces arbitrary Weierstrass curve $E/\mathbb{Q}$ to short form $y^2 = x^3 + a_4 x + a_6$ and transfers $\mathbb{Z}$-linear independence |
| `OAI/NumberTheory/BSD/RADCOM/Join/Part24.lean` | `Join.LowerShort`, `Join.Lower`, `Join.MainStatement` | Top-level wiring of `RADCOM.Spine.lowerShort` from `C04`, `C06`–`C13`, `C15`, `Coh`, `Split.Spine`, etc. |
| `OAI/NumberTheory/BSD/C16/EPS.lean` | Exact-order independent-points assertion | Bridges exact-order assertion to all $m$ using finiteness from `EllipticRank` |
| `OAI/NumberTheory/EllipticRank.lean` | `upper` | Applies `upper_of_arithmetic` to `RankCircuits.LT.modularity.completion` and `arithmetic` |
| `OAI/NumberTheory/EllipticRank/Statement.lean` | `pointRank`, `localFactor`, `IsLFunction`, `Upper` | Mathlib-only specification of entire Hasse–Weil $L$-function and upper bound |
| `OAI/NumberTheory/EllipticRank/Main.lean` | `arithmetic` | Proves `RankCircuits.Arithmetic` (`RankBound ∧ EllipticRH ∧ Radial`) |
| `OAI/NumberTheory/EllipticRank/UpperOfArithmetic.lean` | `upper_of_arithmetic` | Derives `Upper` (uniqueness + nonvanishing for $\operatorname{Re} s > 3/2$ + rank upper bound) |
| `OAI/NumberTheory/RankCircuits/LT/Coda.lean` | `modularity` | Supplies `XL.Modularity` (existence of matching Euler product & completed functional equation) |
| `OAI/NumberTheory/BSD/C02/` … `C16/` | Chapter directories | Modular directory structure aligned by index with `paper.pdf` Ch. 2–16 (individual internal lemmas not audited line-by-line here) |

```mermaid
flowchart TD
    M["RankCircuits.LT.modularity\n(LT/Coda.lean)"] -->|"completion"| UOA["EllipticRank.upper_of_arithmetic\n(UpperOfArithmetic.lean)"]
    M -->|"Euler product match"| WB["BSD.WeakBSD.lSeries_eq\n(WeakBSD.lean)"]
    ER["EllipticRank.arithmetic\n(RankBound + EllipticRH + Radial)"] --> UOA
    ER -.->|"extracted challenge"| ERH["EllipticRH.lean\n(Sutherland 6th check)"]
    UOA --> UP["EllipticRank.upper\n(EllipticRank.lean)"]
    UP --> SB["RADCOM.ShortBridge\n(short model + torsion_indep)"]
    P24["RADCOM.Join.Part24\n(C04, C06-C13, C15, Split.Spine)"] --> SB
    SB --> RL["RADCOM.main / lower / independent\n(RADCOM.lean)"]
    UP --> ASM["BSD.Assembly.of_bounds\n(Assembly.lean)"]
    RL --> ASM
    ASM --> WB
    WB --> THM["WeierstrassCurve.Affine.Rat.weakBSD\n(ComparatorChallenges/BSD.lean)"]
```

---

## 4. Companion results in OpenAI family 386

OpenAI's December 19, 2026 release bundles four preprints under family 386. Beyond weak BSD over $\mathbb{Q}$, the scope document [`lean/docs/386.md`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/docs/386.md) maps five Comparator challenges (plus Sutherland's extracted sixth challenge):

1. **Finiteness of $\Sha(E/\mathbb{Q})$** (`ShaFiniteness.lean` → `WeierstrassCurve.Affine.Rat.finite_tateShafarevich`). `OAI/NumberTheory/ShaFiniteness.lean` proves `main` and `ShaFiniteness/Comparator.lean` bridges continuous Galois cohomology (`ContinuousCohomology.tateShafarevich`, defined over infinite and finite places of $\mathbb{Q}$) to `Sha E`.
2. **Finiteness of $\Sha(A/K)$ for abelian varieties over number fields** (`ShaAV.lean` → `SAV.AbVar.finite_tateShafarevich`). Uses finite descent for bounded-order classes plus filtration comparisons for multiples of a single class. Notably, this covers the full arbitrary-number-field abelian-variety setting — broader than `JSP-001043` ([MathDB #355259](https://mathdb.com/p/355259/shafarevich-tate-finiteness-conjecture-for-elliptic-curves)), which asks about elliptic curves over number fields.
   - `lean/docs/386.md` also notes that Lean proves for each prime $p$ that the $p$-primary Selmer corank equals the Mordell–Weil rank (combining rank equality with $\Sha$ finiteness).
3. **Elliptic curve Riemann hypothesis** (extracted by Sutherland from `OAI/NumberTheory/EllipticRank/Main.lean` as `EllipticRH.lean`). Every zero of every completion $\Lambda$ satisfying `HW.IsCompletion E L Λ` has $\operatorname{Re}(s) = 1$. **Not formalized:** the symmetric-powers extension $\operatorname{Sym}^m E$ ($m \ge 2$) claimed in the third preprint.
4. **Full BSD formula + finiteness of $\Sha$ over global function fields** (`FunctionFieldBSD.lean` → `OAI.ArithmeticGeometry.FunctionField.Comparator.birch_swinnerton_dyer`). Unlike the $\mathbb{Q}$ result, over global function fields Lean proves the **full** leading-coefficient formula (regulator via Néron–Tate height pairing on the dual abelian variety, Néron-model Lie-algebra Euler characteristic volume $q^{\chi}$, Tamagawa factors $\prod_v c_v$, torsion orders $|A_{\mathrm{tors}}|\,|D_{\mathrm{tors}}|$, and $|\Sha|$ including its $p$-primary part in characteristic $p$).
5. **Tate conjecture for divisors on surfaces over finite fields** (`TateDivisorsSurface.lean` → `tate_divisors_surface` and `tate_divisors_surface_integral`). Proved for smooth projective schemes of Krull dimension $\le 2$ over a finite field, with both $\mathbb{Q}_\ell$ and $\mathbb{Z}_\ell$ coefficients ($\ell \neq \operatorname{char} k$). **Not formalized:** the paper's extension to smooth proper varieties of arbitrary dimension over finitely generated fields of positive characteristic.

**Relation to the October 7, 2026 low-Selmer-corank preprint:** OpenAI's earlier preprint [*Exact Birch–Swinnerton-Dyer Formula from Low Selmer Corank*](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/Exact-Birch-Swinnerton-Dyer-Formula-from-Low-Selmer-Corank-October-7-2026/exact-bsd-low-selmer-corank.pdf) addresses the full BSD formula only when the $\ell$-primary Selmer corank is at most $1$ (and is outside family 386's verified Lean export run).

---

## 5. Independent formal verification record (Andrew Sutherland, MIT)

On **2026-12-20**, Andrew Sutherland (MIT), with Claude Code, built the four solution modules of `openai/math` at commit `25d68c071b4859f800ddbe07a3d51f37830104d2` on isolated AWS machines, exported self-contained `lean4export` (`v4.34.0`, format `3.1.0`) `.ndjson` declaration graphs, and checked each against independently built Mathlib-only challenge exports across **8 checks per challenge (48/48 exit 0)**.

On **2026-12-24**, all 48 checks were repeated under a stricter isolation protocol: fresh AWS `r8a.12xlarge` check machines in `us-east-1f` and `us-east-1b` started *only after* every build machine from December 20 had been deleted. All 48 passed again on byte-for-byte identical solution and challenge exports.

### 5.1 Proof scale (repository modules on top of Mathlib & Lean core)

| Solution module (challenges) | Modules | Lines | Code lines |
| --- | ---: | ---: | ---: |
| `OAI.NumberTheory.BSD.WeakBSD` (`BSD`, `EllipticRH`) | 14,694 | 2,088,968 | 1,623,746 |
| `OAI.NumberTheory.ShaFiniteness.Comparator` (`ShaFiniteness`) | 4,946 | 632,242 | 485,093 |
| `OAI.NumberTheory.ShaAV.Comparator` (`ShaAV`) | 5,493 | 694,620 | 531,495 |
| `OAI.AlgebraicGeometry.FunctionFieldBSD.Comparator` (`FunctionFieldBSD`, `TateDivisorsSurface`) | 3,585 | 736,815 | 558,412 |
| **All six combined (overlapping closures)** | **19,775** | **2,937,788** | **2,266,284** |

### 5.2 Export checksums (BSD & EllipticRH)

| Artifact | Compressed / Uncompressed | SHA-256 |
| --- | --- | --- |
| `BSD-solution.ndjson.zst` | 1,152 MB / 9.33 GB | `c2327151e29c760b517d08201c5c254d08d567b52db6d2eed7fefb0361396481` (uncompressed: `f66afb7644f13b6a445796484080d253efd4f4417edd397941f5989379419e7e`) |
| `BSD-challenge.ndjson.zst` | 36 MB / 278 MB | `a85a9f4a42badaa2f3c64eadf2e33788374a36e232bd9f61d573ffcb6980aef3` (uncompressed: `13da703ca49ddd72d4c15e900abb12a7814aae1aeb587e7a3aa1ab32c53cca3f`) |
| `EllipticRH-challenge.ndjson.zst` | 35 MB / 269 MB | `884644f0e3895c8fb0af56751603b2f95ce45d0bc1e9f2be3403e54c5abf5116` (uncompressed: `4bf8a48c3c983f943d71eda5096c063360512d3beea0b810b9bea50613245ef2`) |

### 5.3 Verification pipeline & checks

Each check machine received only the challenge file, its JSON config, toolchains, Mathlib (`d13f23b723b8a846827a245b89c10fc7d3f11612`), and `lean4export` (`076e8e57`), then had its network cut from outside and passwordless `sudo` removed. The 8 checks per challenge (all `exit 0` on both `2026-12-20` and `2026-12-24`) were:
1. `challenge-export` (`lean4export` v4.34.0 on Lean v4.34.1, empty stderr)
2. `comparator` (Lean v4.36.0; `recheck-bsd` log: `exit 0`, wall time 35m 54.93s, peak RSS ~13.2 GB)
3. `con-leche --compare` (Lean v4.37.0-rc2)
4. `con-ron --compare` (Lean v4.37.0-rc2)
5. `leanchecker-paranoid` (Lean v4.36.0)
6. `nanoda` (Lean v4.36.0)
7. `con-leche` (Lean v4.36.0)
8. `con-ron` (Lean v4.36.0)

In every challenge, the only axioms permitted and used are `propext`, `Classical.choice`, and `Quot.sound`.

### 5.4 Documented caveats & limitations

1. **Formal proof verification $\neq$ human peer review of `paper.pdf`.** Sutherland verified machine-checkable Lean exports, not the 896-page LaTeX manuscript prose, and OpenAI itself characterizes the collection as *"raw research data, rather than polished academic papers."*
2. **Build-time native code (`precompileModules`).** As configured in `lean/lakefile.lean`, nine modules under `OAI.NumberTheory.BSD.RADCOM.Chase` were compiled to native code and loaded during the *build* phase only. Check machines never received the repository's source or `.olean` files; they rechecked only declarative `.ndjson` exports from scratch.
3. **`lean4lean` incompatibility.** Lean v4.36's `lean4lean` refused all v4.34 exports due to export-format differences and was not used in the check suite.
4. **Operational retries during the December 20 run.** The first exports stopped when `lake env` warnings about patched packages hit stderr (re-run checking only `lean4export`'s stderr; `BSD` export came out byte-for-byte identical), and the first `ShaAV` spot instance was reclaimed by AWS and rebuilt cleanly on a fresh machine.
5. **Proof explorer status.** Sutherland's interactive proof explorer (covering 334,478 declarations, of which 272,048 occur in theorem proof terms) is explicitly documented as an *untrusted reading aid*, not part of the verification.
6. **Unformalized claims excluded.** RH for $\operatorname{Sym}^m E$ ($m \ge 2$) and the arbitrary-dimension Tate conjecture over finitely generated fields of positive characteristic are outside the Lean verification.

---

## 6. Alignment with JSP-000003, MathDB #315850, and pilot governance

| Record / source | Observed status (checked 2026-12-25 UTC) | Notes |
| --- | --- | --- |
| `TheJustinSunPrize/awards` `problems/catalog-0001-0100.md#JSP-000003` | `Current status: Open`, `Lean proof: No` | No public update reflecting OpenAI's December 19, 2026 release yet. |
| `TheJustinSunPrize/awards` `problems/mathdb-pilot.md#pilot-register` | Solution, Lean, and Exposition columns all **blank** | No publicly registered candidate or award for any track. |
| `TheJustinSunPrize/awards` PR/issue search | No active BSD claim/PR | Closed unmerged PR [#3455](https://github.com/TheJustinSunPrize/awards/pull/3455) (`JSP-000003: register Lean formalization`) was **mislabeled** — it referenced **Erdős Problem #3** (`plby/lean-proofs`). |
| Clay Mathematics Institute | `Active` | Official page still lists BSD as Active. |
| `mathdb.com/p/315850/birch-and-swinnerton-dyer-conjecture` | **HTTP 403 Cloudflare challenge** to automated `curl` | Not bypassed; manual browser inspection/submission is required. |

Under the [MathDB pilot rules](https://github.com/TheJustinSunPrize/awards/blob/f6ef7124a8569d2549c2614c6cf64e8da9b32d5e/docs/award-process-mathdb.md):
- **Exposition (20%)** is evaluated independently of Solution (50%) and Lean (30%), requires content review and a committee decision selecting the first satisfactory exposition, and does *not* automatically carry the post-2026-01-01 original-result cutoff applied to Solution and Lean.
- **Announcement and payment** for Exposition (and Solution) wait for verification or explicit adoption of a complete Lean formalization of the original problem by MathDB and the prize team. Catalog status or external verification links alone do not constitute MathDB adoption or an award decision.

---

## 7. AI authorship, tooling, and drafting disclosure

- **OpenAI release (`openai/math`):** Per `openai/math` `README.md`, the manuscripts and Lean formalizations were produced by an *"unnamed internal OpenAI model"*, using on average *"three hours of ChatGPT Pro thinking compute"* per result across ~4,000 posed problems.
- **Independent Lean verification:** Andrew Sutherland's verification page explicitly credits *"Andrew Sutherland (MIT), with Claude Code."*
- **This Exposition package:** Drafting, primary-source fetching, Lean-file alignment, citation verification, and formatting were **AI-assisted** and staged locally for `@haoruilee`. No claim is made to original mathematical discovery, Lean formalization authorship, or formal peer review of OpenAI's 896-page manuscript.

---

## 8. Verified bibliography

### Primary release & verification sources

1. OpenAI, *On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over $\mathbb{Q}$*, December 19, 2026 edition (`paper.pdf`, 896 pp., SHA-256 `3f159abc3488649cae83cd96397c596d8ed66684a8a33dc85411d2880c05e465`), in `openai/math` commit [`25d68c071b4859f800ddbe07a3d51f37830104d2`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf) (merged `2026-12-20T01:19:35Z`).
2. OpenAI, *Finiteness of Tate–Shafarevich groups of abelian varieties over number fields*, December 19, 2026 edition, [`paper.pdf`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/Finiteness-of-Tate-Shafarevich-groups-of-abelian-varieties-over-number-fields-December-19-2026/paper.pdf).
3. OpenAI, *The Riemann hypothesis for elliptic curves over $\mathbb{Q}$ and their symmetric powers*, December 19, 2026 edition, [`paper.pdf`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/paper.pdf).
4. OpenAI, *The Tate conjecture for divisors in positive characteristic*, December 19, 2026 edition, [`paper.pdf`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Tate-conjecture-for-divisors-in-positive-characteristic-December-19-2026/paper.pdf).
5. OpenAI, *Exact Birch–Swinnerton-Dyer Formula from Low Selmer Corank*, October 7, 2026 edition, [`exact-bsd-low-selmer-corank.pdf`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/Exact-Birch-Swinnerton-Dyer-Formula-from-Low-Selmer-Corank-October-7-2026/exact-bsd-low-selmer-corank.pdf).
6. OpenAI, Lean formalization scope doc [`lean/docs/386.md`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/docs/386.md) and Comparator challenges [`BSD.lean`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/ComparatorChallenges/BSD.lean), [`ShaFiniteness.lean`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/ComparatorChallenges/ShaFiniteness.lean), [`ShaAV.lean`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/ComparatorChallenges/ShaAV.lean), [`FunctionFieldBSD.lean`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/ComparatorChallenges/FunctionFieldBSD.lean), [`TateDivisorsSurface.lean`](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/ComparatorChallenges/TateDivisorsSurface.lean).
7. Andrew Sutherland (MIT), with Claude Code, *Lean exports of OpenAI's proofs of weak BSD and related results*, [https://math.mit.edu/~drew/openai-bsd/](https://math.mit.edu/~drew/openai-bsd/) (updated `2026-12-24 04:33 UTC`); [checksums](https://math.mit.edu/~drew/openai-bsd/exports/SHA256SUMS); [proof explorer](https://math.mit.edu/~drew/openai-bsd/explorer/index.html); [isolation procedure](https://math.mit.edu/~drew/abc-lean/procedure/index.html).
8. Formal Conjectures (`google-deepmind/formal-conjectures`), [`FormalConjectures/Millennium/BSD.lean`](https://github.com/google-deepmind/formal-conjectures/blob/6d4b1f312c615f635929deee443bc13ca01d6110/FormalConjectures/Millennium/BSD.lean) and [`FormalConjectures/Wikipedia/HasseWeil.lean`](https://github.com/google-deepmind/formal-conjectures/blob/6d4b1f312c615f635929deee443bc13ca01d6110/FormalConjectures/Wikipedia/HasseWeil.lean) at commit `6d4b1f312c615f635929deee443bc13ca01d6110`.
9. The Justin Sun Prize (`TheJustinSunPrize/awards` at `f6ef7124a8569d2549c2614c6cf64e8da9b32d5e`): [`problems/catalog-0001-0100.md#JSP-000003`](https://github.com/TheJustinSunPrize/awards/blob/f6ef7124a8569d2549c2614c6cf64e8da9b32d5e/problems/catalog-0001-0100.md#JSP-000003), [`problems/mathdb-pilot.md`](https://github.com/TheJustinSunPrize/awards/blob/f6ef7124a8569d2549c2614c6cf64e8da9b32d5e/problems/mathdb-pilot.md), [`docs/award-process-mathdb.md`](https://github.com/TheJustinSunPrize/awards/blob/f6ef7124a8569d2549c2614c6cf64e8da9b32d5e/docs/award-process-mathdb.md).
10. MathDB problem page: [https://mathdb.com/p/315850/birch-and-swinnerton-dyer-conjecture](https://mathdb.com/p/315850/birch-and-swinnerton-dyer-conjecture) (automated fetch returned HTTP 403 Cloudflare challenge).

### Classical & background references

11. A. Wiles, *The Birch and Swinnerton-Dyer conjecture*, Clay Mathematics Institute official problem description, [`birchswin.pdf`](https://www.claymath.org/wp-content/uploads/2022/05/birchswin.pdf); [Millennium Problem page](https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/).
12. L. J. Mordell, *On the rational solutions of the indeterminate equations of the third and fourth degrees*, Proc. Cambridge Philos. Soc. **21** (1922), 179–192.
13. A. Weil, *L'arithmétique sur les courbes algébriques*, Acta Math. **52** (1929), 281–315 ([DOI](https://doi.org/10.1007/BF02592688)).
14. B. J. Birch and H. P. F. Swinnerton-Dyer, *Notes on elliptic curves. I*, J. Reine Angew. Math. **212** (1963), 7–25 ([DOI](https://doi.org/10.1515/crll.1963.212.7)); *Notes on elliptic curves. II*, **218** (1965), 79–108 ([DOI](https://doi.org/10.1515/crll.1965.218.79)).
15. J. Tate, *On the conjectures of Birch and Swinnerton-Dyer and a geometric analog*, Séminaire Bourbaki **9**, Exp. 306 (1965/66), 415–440; *The arithmetic of elliptic curves*, Invent. Math. **23** (1974), 179–206 ([DOI](https://doi.org/10.1007/BF01389745)).
16. J. Coates and A. Wiles, *On the conjecture of Birch and Swinnerton-Dyer*, Invent. Math. **39** (1977), 223–251 ([DOI](https://doi.org/10.1007/BF01402975)).
17. J.-F. Mestre, *Courbes elliptiques et formules explicites*, Séminaire de théorie des nombres de Grenoble **10** (1981–1982), exp. 3, 1–10.
18. J. B. Tunnell, *A classical Diophantine problem and modular forms of weight $3/2$*, Invent. Math. **72** (1983), 323–334 ([DOI](https://doi.org/10.1007/BF01389327)).
19. B. H. Gross and D. B. Zagier, *Heegner points and derivatives of $L$-series*, Invent. Math. **84** (1986), 225–320 ([DOI](https://doi.org/10.1007/BF01388809)).
20. K. Rubin, *Tate–Shafarevich groups and $L$-functions of elliptic curves with complex multiplication*, Invent. Math. **89** (1987), 527–559 ([DOI](https://doi.org/10.1007/BF01388984)).
21. V. A. Kolyvagin, *Euler systems*, in *The Grothendieck Festschrift*, Vol. II, Progr. Math. 87, Birkhäuser (1990), 435–483 ([DOI](https://doi.org/10.1007/978-0-8176-4575-5_11)); *Finiteness of $E(\mathbb{Q})$ and $\Sha(E, \mathbb{Q})$ for a class of Weil curves*, Math. USSR Izv. **32** (1989), 523–541.
22. D. Bump, S. Friedberg, and J. Hoffstein, *Nonvanishing theorems for $L$-functions of modular forms and their derivatives*, Invent. Math. **102** (1990), 543–618 ([DOI](https://doi.org/10.1007/BF01233440)).
23. M. Ram Murty and V. Kumar Murty, *Mean values of derivatives of modular $L$-series*, Ann. of Math. (2) **133** (1991), 447–475 ([DOI](https://doi.org/10.2307/2944316)).
24. A. Wiles, *Modular elliptic curves and Fermat's last theorem*, Ann. of Math. (2) **141** (1995), 443–551; R. Taylor and A. Wiles, *Ring-theoretic properties of certain Hecke algebras*, Ann. of Math. (2) **141** (1995), 553–572.
25. S. Friedberg and J. Hoffstein, *Nonvanishing theorems for automorphic $L$-functions on $\mathrm{GL}(2)$*, Ann. of Math. (2) **142** (1995), 385–423 ([DOI](https://doi.org/10.2307/2118638)).
26. C. Breuil, B. Conrad, F. Diamond, and R. Taylor, *On the modularity of elliptic curves over $\mathbb{Q}$: wild $3$-adic exercises*, J. Amer. Math. Soc. **14** (2001), 843–939 ([DOI](https://doi.org/10.1090/S0894-0347-01-00370-8)).
27. K. Kato, *$p$-adic Hodge theory and values of zeta functions of modular forms*, Astérisque **295** (2004), 117–290.
28. T. Dokchitser and V. Dokchitser, *On the Birch–Swinnerton-Dyer quotients modulo squares*, Ann. of Math. (2) **172** (2010), 567–596; *Root numbers and parity of ranks of elliptic curves*, J. Reine Angew. Math. **658** (2011), 39–64 ([DOI](https://doi.org/10.1515/crelle.2011.060)).
29. J. W. Bober, *Conditionally bounding analytic ranks of elliptic curves*, Open Book Ser. **1** (2013), 135–144 ([DOI](https://doi.org/10.2140/obs.2013.1.135)).
30. W. Zhang, *Selmer groups and the indivisibility of Heegner points*, Camb. J. Math. **2** (2014), 191–253 ([DOI](https://doi.org/10.4310/CJM.2014.v2.n2.a2)).
31. M. Bhargava, C. Skinner, and W. Zhang, *A majority of elliptic curves over $\mathbb{Q}$ satisfy the Birch and Swinnerton-Dyer conjecture*, arXiv:[1407.1826v2](https://arxiv.org/abs/1407.1826v2) (2014).
32. C. Skinner, *A converse to a theorem of Gross, Zagier, and Kolyvagin*, Ann. of Math. (2) **191** (2020), 329–354 ([DOI](https://doi.org/10.4007/annals.2020.191.2.1)).
33. A. Sheth, *Euler product asymptotics for $L$-functions of elliptic curves*, Int. Math. Res. Not. (2025), no. 14, rnaf214 ([DOI](https://doi.org/10.1093/imrn/rnaf214); arXiv:[2312.05236v4](https://arxiv.org/abs/2312.05236v4)).
34. W. A. Stein, *The Birch and Swinnerton-Dyer Conjecture, a Computational Approach*, notes, §1.2, 3–5 ([PDF](https://www.wstein.org/books/bsd/bsd.pdf)).
