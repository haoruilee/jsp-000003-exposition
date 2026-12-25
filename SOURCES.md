# Primary Source Ledger · JSP-000003 Exposition

All fetches performed on **2026-12-25 UTC** from public URLs only, without bypassing any access control or anti-bot gate.

## Pinned commits & tags

| Repository | Ref / SHA | Date / note |
| --- | --- | --- |
| `openai/math` | `25d68c071b4859f800ddbe07a3d51f37830104d2` (`HEAD`, PR #10) | `2026-12-20T01:19:35Z` — *Add December 19 mathematics manuscripts and Lean formalizations* (actual BSD release; matches Sutherland's verification). |
| `openai/math` | `0a7d702ba75db81ba09de7600adeefcd637588c1` (PR #8) | `2026-12-12T17:28:30Z` — *Add December 12 mathematics manuscripts and Lean formalizations* (no BSD/family-386 files present; checked and confirmed 404). |
| `TheJustinSunPrize/awards` | `f6ef7124a8569d2549c2614c6cf64e8da9b32d5e` (`HEAD`) | Confirmed via `git ls-remote`. |
| `google-deepmind/formal-conjectures` | `6d4b1f312c615f635929deee443bc13ca01d6110` | Latest change to `FormalConjectures/Millennium/BSD.lean` cited by Sutherland (2026-12-15). |
| `leanprover-community/mathlib4` | `d13f23b723b8a846827a245b89c10fc7d3f11612` (tag `v4.34.1`) | Confirmed in `lean/lakefile.lean` L100 and Sutherland's `recheck-bsd/timeline.txt`. |
| Lean toolchain | `leanprover/lean4:v4.34.1` | Confirmed in `lean/lean-toolchain`. |

## Key fetched URLs and HTTP statuses

### `TheJustinSunPrize/awards`

| URL | Status | Bytes | Notes |
| --- | ---: | ---: | --- |
| `https://raw.githubusercontent.com/TheJustinSunPrize/awards/main/problems/catalog-0001-0100.md` | 200 | 111,912 | `JSP-000003`: `Open`, `Lean proof: No`, linked to MathDB #315850. |
| `https://raw.githubusercontent.com/TheJustinSunPrize/awards/main/mathdb-pilot.md` | 404 | 14 | Wrong path; actual file is under `problems/mathdb-pilot.md`. |
| `https://raw.githubusercontent.com/TheJustinSunPrize/awards/main/problems/mathdb-pilot.md` | 200 | 10,060 | `JSP-000003` row present; Solution, Lean, Exposition columns all blank. |
| `https://raw.githubusercontent.com/TheJustinSunPrize/awards/main/problems/catalog-1001-1022.md` | 200 | 149,846 | Checked `JSP-001043` (Sha finiteness for elliptic curves, MathDB #355259). |
| `https://raw.githubusercontent.com/TheJustinSunPrize/awards/main/docs/award-process-mathdb.md` | 200 | 15,285 | Confirmed 50/30/20 split, cutoff rules, Lean gate, and `thejustinsunprize@hejustinsun.com`. |
| `https://raw.githubusercontent.com/TheJustinSunPrize/awards/main/docs/attribution.md` | 200 | 9,396 | Confirmed identity/attribution rules. |
| `https://raw.githubusercontent.com/TheJustinSunPrize/awards/main/docs/verification.md` | 200 | 7,403 | Verification policy. |
| `https://raw.githubusercontent.com/TheJustinSunPrize/awards/main/awards/README.md` | 200 | 3,676 | No `JSP-000003` award record. |
| `https://raw.githubusercontent.com/TheJustinSunPrize/awards/main/candidates/README.md` | 200 | 5,039 | No `JSP-000003` candidate record. |
| `https://api.github.com/search/issues?q=repo:TheJustinSunPrize/awards+JSP-000003` | 200 | 10,364 | 1 hit: closed unmerged PR #3455 (`2026-09-22`–`2026-10-22`), **mislabeled** (actually Erdős Problem #3, `plby/lean-proofs`). |
| `https://api.github.com/search/issues?q=repo:TheJustinSunPrize/awards+315850` | 200 | 101 | 0 hits. |
| `https://api.github.com/search/issues?q=repo:TheJustinSunPrize/awards+Birch` | 200 | 9,769 | 1 hit: unrelated open issue #436 (Riemann–Roch). |
| `https://api.github.com/repos/TheJustinSunPrize/awards/pulls/3455` | 200 | 26,204 | Confirmed closed, `merged: False`, references `ErdosProblems/Erdos3.lean`. |

### `openai/math` at `0a7d702ba75db81ba09de7600adeefcd637588c1` (Dec 12, 2026 — superseded)

| Path | Status | Notes |
| --- | ---: | --- |
| `lean/docs/386.md` | 404 | Did not exist on Dec 12. |
| `lean/OAI/NumberTheory/BSD.lean` | 404 | Did not exist on Dec 12. |
| `lean/OAI/NumberTheory/BSD/Assembly.lean` | 404 | Did not exist on Dec 12. |
| `preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026` | 404 | Did not exist on Dec 12. |
| `README.md`, `LICENSE` | 200 | Confirmed Apache License 2.0 and AI-generation statement. |

### `openai/math` at `25d68c071b4859f800ddbe07a3d51f37830104d2` (Dec 19, 2026 edition — actual BSD release)

| Path | Status | Bytes | Notes |
| --- | ---: | ---: | --- |
| `history.md` | 200 | 14,599 | Family-386 announcement entry for Dec 19, 2026. |
| `lean/docs/386.md` | 200 | 3,415 | Initial parallel fetch hit transient Varnish 503; succeeded 200 on sequential retry. |
| `lean/lean-toolchain` | 200 | 25 | `leanprover/lean4:v4.34.1`. |
| `lean/lakefile.lean` | 200 | 18,322 | Note: `lakefile.toml` does not exist; repo uses `lakefile.lean`. |
| `lean/ComparatorChallenges/BSD.lean` & `.json` | 200 | 1,782 / 287 | Exact weak-BSD challenge statement and config. |
| `lean/ComparatorChallenges/ShaFiniteness.lean` & `.json` | 200 | 2,842 / 349 | Exact $\Sha(E/\mathbb{Q})$ finiteness challenge. |
| `lean/ComparatorChallenges/ShaAV.lean` & `.json` | 200 | 4,670 / 315 | Exact $\Sha(A/K)$ finiteness challenge. |
| `lean/ComparatorChallenges/FunctionFieldBSD.lean` & `.json` | 200 | 26,739 / 379 | Full BSD over global function fields. |
| `lean/ComparatorChallenges/TateDivisorsSurface.lean` & `.json` | 200 | 13,388 / 468 | Tate conjecture for divisors ($\dim \le 2$, $\mathbb{F}_q$). |
| `lean/OAI/NumberTheory/BSD.lean` | 200 | 1,164 | Top-level assembly. |
| `lean/OAI/NumberTheory/BSD/Assembly.lean` | 200 | 520 | `of_bounds`. |
| `lean/OAI/NumberTheory/BSD/Statement.lean` | 200 | 1,186 | `MainStatement`, `Lower`. |
| `lean/OAI/NumberTheory/BSD/WeakBSD.lean` | 200 | 4,174 | Proves `WeierstrassCurve.Affine.Rat.weakBSD`. |
| `lean/OAI/NumberTheory/BSD/RADCOM.lean` | 200 | 991 | Lower bound entry points. |
| `lean/OAI/NumberTheory/BSD/RADCOM/ShortBridge.lean` | 200 | 2,952 | Short Weierstrass reduction & independence transfer. |
| `lean/OAI/NumberTheory/BSD/RADCOM/Join/Part24.lean` | 200 | 10,152 | Wiring of `Join.LowerShort`, `Join.Lower`, `Join.MainStatement`. |
| `lean/OAI/NumberTheory/BSD/C16/EPS.lean` | 200 | 1,539 | Exact-order assertion bridge. |
| `lean/OAI/NumberTheory/EllipticRank.lean` | 200 | 401 | `upper`. |
| `lean/OAI/NumberTheory/EllipticRank/Statement.lean` | 200 | 1,949 | `Upper`, `IsLFunction`. |
| `lean/OAI/NumberTheory/EllipticRank/Main.lean` | 200 | 701 | `arithmetic`. |
| `lean/OAI/NumberTheory/EllipticRank/UpperOfArithmetic.lean` | 200 | 884 | `upper_of_arithmetic`. |
| `lean/OAI/NumberTheory/RankCircuits/LT/Coda.lean` | 200 | 323 | `modularity`. |
| `lean/OAI/NumberTheory/ShaFiniteness.lean` & `Comparator.lean` | 200 | 2,129 / 5,451 | $\Sha(E/\mathbb{Q})$ proof & continuous-cohomology bridge. |
| `preprints/On-the-Birch-...-December-19-2026/README.md` | 200 | 2,172 | Preprint metadata & BibTeX. |
| `preprints/On-the-Birch-...-December-19-2026/build/main.tex` | 200 | 3,634,790 | Full LaTeX source (62,370 lines; chapters, sketch, bibliography inspected). |
| `preprints/On-the-Birch-...-December-19-2026/paper.pdf` | 200 | 4,767,165 | 896 pages; SHA-256 `3f159abc3488649cae83cd96397c596d8ed66684a8a33dc85411d2880c05e465`. |
| Companion Dec 19 preprint `README.md`s (Sha, RH, Tate) | 200 | 2,242 / 2,386 / 2,381 | Verified companion scopes. |
| `preprints/Exact-Birch-Swinnerton-Dyer-Formula-from-Low-Selmer-Corank-October-7-2026/README.md` | 200 | 958 | Verified October 7, 2026 low-Selmer-corank edition. |

### External verification & standards

| URL | Status | Effective URL / bytes | Notes |
| --- | ---: | --- | --- |
| `https://math.mit.edu/~drew/openai-bsd` | 301 → 200 | `https://math.mit.edu/~drew/openai-bsd/` (70,733 B) | Last updated `2026-12-24 04:33 UTC`; 48/48 checks pass (2026-12-20 & 2026-12-24). |
| `https://math.mit.edu/~drew/openai-bsd/exports/SHA256SUMS` | 200 | 2,126 B | Verified BSD/ShaFiniteness/ShaAV hashes. |
| `https://math.mit.edu/~drew/openai-bsd/record/recheck-bsd/BSD-comparator/log` | 200 | 1,567 B | `exit=0`, `35:54.93` elapsed, max RSS `13,229,824` KB. |
| `https://math.mit.edu/~drew/openai-bsd/record/recheck-erh/EllipticRH-comparator/log` | 200 | 1,588 B | `exit=0`, `37:01.02` elapsed. |
| `https://math.mit.edu/~drew/openai-bsd/record/recheck-operator/zones.txt` | 200 | 488 B | Verified `us-east-1f` and `us-east-1b` (`r8a.12xlarge`). |
| `https://math.mit.edu/~drew/openai-bsd/record/recheck-bsd/timeline.txt` | 200 | 2,595 B | Confirmed `4 of the commit's 247304 files` and Mathlib `d13f23b7`. |
| `https://math.mit.edu/~drew/openai-bsd/record/statement/WeakBSD-expansion.out` | 200 | 2,713 B | `rfl` equivalence proof & `pp.all` elaboration. |
| `https://math.mit.edu/~drew/openai-bsd/record/statement/formal-conjectures-Millennium-BSD.lean` | 200 | 9,412 B | Exact comparison against Formal Conjectures. |
| `https://raw.githubusercontent.com/google-deepmind/formal-conjectures/6d4b1f312c615f635929deee443bc13ca01d6110/FormalConjectures/Millennium/BSD.lean` | 200 | 9,412 B | Matched Sutherland's copy. |
| `https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/` | 200 | 207,501 B | Status: `Active`. |
| `https://www.claymath.org/wp-content/uploads/2022/05/birchswin.pdf` | 200 | 142,908 B | Andrew Wiles's official Clay problem description (note minor bibliographic typo in Clay PDF: lists Wiles 1995 *Ann. of Math.* as vol. 142 rather than vol. 141). |
| `https://mathdb.com/p/315850/birch-and-swinnerton-dyer-conjecture` | **403** | 5,228 B | **Cloudflare challenge (`cf-mitigated: challenge`, `<title>Just a moment...</title>`). Not bypassed.** |

## Anomalies & incomplete checks

1. **Blocked access — MathDB #315850:** Direct automated inspection returned HTTP `403` with Cloudflare challenge headers. The problem statement on the live MathDB page could not be re-read programmatically; `@haoruilee` should confirm it visually in a browser before submitting.
2. **GitHub REST API rate limit:** Unauthenticated `api.github.com` returned HTTP `403` during late directory-listing calls (`build/`, `RADCOM/`, `EllipticRank/`). Core Lean files were retrieved cleanly via `raw.githubusercontent.com`, and `HEAD` SHAs were verified via `git ls-remote`.
3. **Commit mismatch in initial brief:** `0a7d702b` (Dec 12) lacked all BSD files; corrected to `25d68c071b48` (Dec 19 edition).
4. **Transient 503s resolved:** Initial parallel `raw.githubusercontent.com` bursts hit Varnish `503 Backend.max_conn reached`; sequential retries succeeded with HTTP `200` on every cited file.
5. **Unverified line-by-line internals:** Individual internal proof files inside `C02/`–`C16/` and the body of the 896-page `paper.pdf` beyond Chapters 1–2, abstract, chapter TOC, bibliography, and Chapter 16 intros were not audited line by line; `EXPOSITION.md` flags this explicitly.
