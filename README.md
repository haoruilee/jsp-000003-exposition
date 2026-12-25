# JSP-000003 Exposition · Birch–Swinnerton-Dyer Conjecture (MathDB #315850)

Staged local **Exposition (20% MathDB pilot track)** package for **JSP-000003 · Birch–Swinnerton-Dyer conjecture (BSD)** ([MathDB #315850](https://mathdb.com/p/315850/birch-and-swinnerton-dyer-conjecture)) in [The Justin Sun Prize](https://github.com/TheJustinSunPrize/awards).

## Headline findings

- **Exact scope proved in `openai/math`:** **Weak BSD over $\mathbb{Q}$** — for every elliptic curve $E/\mathbb{Q}$, its Hasse–Weil $L$-series admits a meromorphic continuation to $\mathbb{C}$ whose order of vanishing at $s = 1$ equals $\operatorname{rank} E(\mathbb{Q})$ (`WeierstrassCurve.Affine.Rat.weakBSD`). The **strong/refined BSD leading-coefficient formula over $\mathbb{Q}$ remains open and unformalized**, though companion family-386 results establish finiteness of $\Sha$ for all abelian varieties over number fields and the **full** BSD formula over global function fields.
- **Critical commit pin correction:** Commit `0a7d702ba75db81ba09de7600adeefcd637588c1` is OpenAI's **December 12, 2026** update (PR #8) and does *not* contain the BSD files or preprint. The BSD release and Andrew Sutherland's verification pin **`25d68c071b4859f800ddbe07a3d51f37830104d2`** (**December 19, 2026 edition**, merged `2026-12-20T01:19:35Z`, PR #10).
- **Independent formal verification:** On **2026-12-20** and again under stricter AWS machine-isolation rules on **2026-12-24**, Andrew Sutherland (MIT), with Claude Code, verified all **6 challenges × 8 checks = 48/48 exit 0** against Lean v4.34.1 / Mathlib `d13f23b7` exports using only standard axioms (`propext`, `Classical.choice`, `Quot.sound`). Formal verification confirms the Lean proofs, *not* human line-by-line peer review of the 896-page manuscript (`paper.pdf`).
- **Prize-record status:** As of `TheJustinSunPrize/awards` commit `f6ef7124a8569d2549c2614c6cf64e8da9b32d5e`, `JSP-000003` is listed as **Open**, `Lean proof: No`, with all three MathDB pilot columns blank. Clay Mathematics Institute also still lists BSD as **Active**.

## Contents

| File | Purpose |
| --- | --- |
| [EXPOSITION.md](EXPOSITION.md) | Committee-grade, Lean-aligned mathematical exposition: history, weak vs strong BSD and Clay scope, proof architecture mapped to Lean modules, companion family-386 results, Sutherland verification record & caveats, AI disclosure, and verified bibliography. |
| [SOURCES.md](SOURCES.md) | Primary-source retrieval ledger with pinned commit SHAs, HTTP status codes, redirects, byte sizes, SHA-256 digests, anomalies, and access blocks. |
| [MATHDB_SUBMISSION_PACKET.md](MATHDB_SUBMISSION_PACKET.md) | Ready-to-submit English + Chinese packet for `@haoruilee` via MathDB #315850, pinned to immutable release `v1.0.0` (`5afa22062a5fa6708d02e524f2ed9400a6d0d1b3`, `2026-12-25T01:35:27Z`). |
| [LICENSE](LICENSE) | Dual license: CC BY 4.0 for original exposition prose and Apache-2.0 for quoted Lean/Formal Conjectures/OpenAI excerpts, with AI disclosure. |

## Manual release and submission checklist

1. Review [EXPOSITION.md](EXPOSITION.md) and confirm contributor details (`@haoruilee`).
2. Published release [`v1.0.0`](https://github.com/haoruilee/jsp-000003-exposition/releases/tag/v1.0.0) (`immutable: true`, commit `5afa22062a5fa6708d02e524f2ed9400a6d0d1b3`, `2026-12-25T01:35:27Z`).
3. Confirm release metadata in [MATHDB_SUBMISSION_PACKET.md](MATHDB_SUBMISSION_PACKET.md) matches `v1.0.0` (`immutable: true`).
4. Submit manually in a browser via [MathDB #315850](https://mathdb.com/p/315850/birch-and-swinnerton-dyer-conjecture) (automated `curl` hits a Cloudflare `403` challenge; do not bypass it). Official prize-team coordination email: `thejustinsunprize@hejustinsun.com`.
5. Keep private identity, contact, and payment information strictly out of public GitHub issues and MathDB pages.

## Disclosure

This exposition package is AI-assisted (drafting, primary-source fetching, verification checking, and citation auditing) prepared for `@haoruilee`. It claims neither original mathematical proof authorship nor Lean formalization authorship.
