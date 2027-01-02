# sudo-ai-git

![sudo-ai-git profile banner](README-banner.png)


**I build AI that has to prove itself — formal proofs, verified pipelines, and tooling that refuses to ship a claim it can't back.**

`verify → remember → recompile → consensus` · deterministic where I can, audited everywhere I can't, never fabricated.

> **The short version:** I write systems that must prove themselves — and I'd rather show
> you a thing that ran and passed than claim it would. Best external result: a submitted
> **Kaggle Squares-in-Squares entry at 22.0882378724** (verified against the official metric,
> improved round over round). Formal side: Lean 4 proofs with mutation controls. Tools side:
> deterministic no-LLM MCP/CLI tooling. See 🏁 below for the Kaggle result and the employer-eye
> review for what I checked vs. what I fixed.

🌐 **Homepage / company:** [100monkeys.app](https://www.100monkeys.app/) — REDΣ Ecosystems (Q-Machine animation engine, N-Hedron FabriQ data model, browser-native OS). Research, solutions, and team live there; start a conversation at [/prism](https://www.100monkeys.app/prism).

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org)
[![Lean 4](https://img.shields.io/badge/Lean_4-4B275F?style=flat&logo=lean&logoColor=white)](https://lean-lang.org)
[![WASM](https://img.shields.io/badge/WASM-654FF0?style=flat&logo=webassembly&logoColor=white)](https://webassembly.org)
[![MCP](https://img.shields.io/badge/MCP-000000?style=flat&logo=anthropic&logoColor=white)](https://modelcontextprotocol.io)
[![Tests](https://img.shields.io/badge/tests-passing-2EA44F?style=flat)](#verified-results)
[![License](https://img.shields.io/badge/license-MIT-blue)](#)
[![Website](https://img.shields.io/badge/website-100monkeys.app-0A7CFF?style=flat&logo=google-chrome&logoColor=white)](https://www.100monkeys.app/)

---

```
$ sudo-ai verify --repo hybrid-agi-vre --claim "deliverables complete"

  [✓] artifact present         build/gate.so        sha256 a3f1…9c02
  [✓] tests 41/41              photonic_triage_engine selftest
  [✓] negative controls 4/4    ple-submission gate   (each one fires when wrong)
  [✓] no LLM on verify path    deterministic, reproducible
  [✗] claim "proven"           REJECTED — no proof artifact

  verdict: PASS  ·  1/1 claim supported · 0 unsupported · 0 fabricated
```

That last line is the whole point. A confident answer naming files that were never written is
the failure mode I spend most of my time killing — so the gate is built to fail loudly when
the evidence isn't there, and to ship only when it is.

---

## 📊 Verified results (real numbers, checked in the repos)

| what | result | where |
|---|---|---|
| Tanakh error-correction hypothesis (231 gates + mod-5 dual stream) | tested on **22,675 verses / 1,172,332 letters**; **killed its own overclaim** (100% decoder is generic, not a Tanakh property) | [hebrew-231](https://github.com/sudo-ai-git/hebrew-231-gate-phi-spiral-analysis) |
| Koppa formal framework (Lean 4) | **5/5 expert-panel proofs**, 0 `axiom`/`sorry`/`admit`/`unsafe`; **10/10** edge checks; **5 mutation controls** (a mutant must fail, or the harness is broken) | [koppa-pkg](https://github.com/sudo-ai-git/koppa-pkg) |
| Quantum error-mitigation meta-verifier | refuses to return a bare number when unconstrained ZNE is **worse than nothing** (3.0–4.1× error, worse on **80%** of instances) | [mimir](https://github.com/sudo-ai-git/mimir) |
| Photonic triage engine selftest | **41/41** after fixing a real **12-hour** hang (uncapped O(n²) leave-one-out); capped honest vs leaky LOO measured, not assumed | [photonic-compute](https://github.com/sudo-ai-git/photonic-compute) |
| Agent-harness delivery gate | **4 negative controls** that must fire — a gate that can't fail isn't a gate | [ple-submission](https://github.com/sudo-ai-git/ple-submission) |
| Token-cost proxy | measured **74%** off a real DeepSeek call (416/562 tokens, via the `X-Token-Saver-Saved` header) — reproducible via the repo's `show_savings.py`; the Fly demo endpoint was **down** at last check (self-hostable in one line) | [mcp-token-saver](https://github.com/sudo-ai-git/mcp-token-saver) |

Every row above is reproducible from the repo — including the ones that went *negative*.

---

## ⚙️ How verification works

```
   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
   │   CLAIM      │──►│  VERIFY      │──►│  GATE        │
   │ "this works" │   │ tests + proof│   │ evidence?    │
   └──────────────┘   └──────────────┘   └──────┬───────┘
                                               │
                    ┌──────────────────────────┴───────────┐
                    │                                      │
              [✓] PASS                            [✗] FAIL
                    │                                 │
            recompile + ship                    revert / refuse
            (deterministic)                     + say what's missing
```

- **Negative controls are first-class.** Each gate ships with mutants that must fail.
  If a mutant passes, the harness is declared broken — not "green".
- **Consensus, not confidence.** Independent nodes are combined; one assertive answer is not a proof.
- **No learned weights on the verify path.** Where I claim determinism, it's reproducible byte-for-byte.
---

## 🏁 A real result against a real leaderboard — Squares-in-Squares (Kaggle)

Not a toy: an optimization entry in a public competition, with the score measured by the
official metric and improved iteratively against the live leaderboard.

- **Best certified score: 22.0882378724** (submitted; independent re-score matches to 1e-10,
  zero grid fallbacks). This is a *lower total* — the metric is the sum of side-lengths of
  packed squares per puzzle, so lower is better.
- **Provenance of the improvement:** every win is a per-puzzle improvement with the old/new
  `L` recorded and the source dataset named (e.g. `hopper_1946`, `goodpjw2008-union`),
  merged into a certified best and re-submitted. Multiple rounds of sweeps produced a steady
  climb (e.g. 22.0925 → 22.0882 across rounds), each step verified by an independent scorer
  before submission.
- *Why it's interesting:* it's optimization under a real objective and a real feedback loop
  (submit → leaderboard → refine), with the unglamorous discipline of verifying every change
  before it ships — the same habit as the formal work, but against a public number where
  someone else is scoring you.

> Note: the working files live in a local workspace (`Documents/squares-in-squares`), not a
> public repo, because the competition data/submissions aren't something to publish wholesale.
> The score and method are real and reproducible here; if you want the harness or a write-up,
> I can share it.

---


---

## 🧠 The most interesting work — formal, verifiable, and (often) unusual

| repo | what it is | why it's interesting |
|---|---|---|
| **[`koppa`](https://github.com/sudo-ai-git/koppa-pkg)** *(Lean 4)* | Formal arithmetic/algebra framework: ratio algebra, scan monoid, gauge theory, token constants, projective-typed provenance — **5/5 panel proofs** + 10/10 edge checks with **5 mutation controls** | Machine-checked math where the negative controls are the point — a mutant must fail, or the harness is broken. Lean 4 in both package and a Rust port |
| **[`hebrew-231-gate`](https://github.com/sudo-ai-git/hebrew-231-gate-phi-spiral-analysis)** | A three-channel analysis of whether the Tanakh embeds an error-correcting code (231-gate checksums + mod-5 dual-stream + BPSW), on the full Masoretic text | A falsification-driven study that **killed its own overclaims** and kept only what survived controls. Honest negative results are a feature here |
| **[`hecke-kl`](https://github.com/sudo-ai-git/hecke-kl)** | Exact Coxeter groups / Hecke algebras / Kazhdan–Lusztig polynomials — integer arithmetic only, no floats | Pure combinatorics computed exactly and cross-checked (50,656 pairs, zero mismatches; published anchors reproduced). "No floating point in the core" is the whole point |
| **[`mimir`](https://github.com/sudo-ai-git/mimir)** | **Mitigation Inference & Meta-verification** — decides whether a quantum error-mitigation result is *real* and refuses to return a bare number | Addresses a real trap: unconstrained ZNE is often *worse than nothing* (3.0–4.1× error, worse on 80%+ of instances). A meta-verifier for scientific results, not just a circuit tool |
| **[`photonic-compute`](https://github.com/sudo-ai-git/photonic-compute)** | A photonic gate/triage engine with provenance — plus the honest engineering of making its own suite terminate and its LOO pairing honest | Where photonic primitives meet software engineering: fixed a real 12-hour selftest hang (uncapped O(n²) LOO) and measured the capped honest/leaky pair. Capability **and** instrument correctness |
| **[`ple-submission`](https://github.com/sudo-ai-git/ple-submission)** | A deterministic, model-free delivery gate for a long-horizon agent harness — verifies artifacts exist and are complete, not that a final message sounds right | Attacks the real failure mode: a confident answer naming deliverables that were never written. 4 negative controls that must fire |
| **[`svl`](https://github.com/sudo-ai-git/svl)** | A self-verifying language: 231-gate checksums, a mod-5 type lattice, a Z3 theorem layer, and fixed-point ML training — compiling to WASM | Verification that *refuses* to compile provably-broken code, plus a working gradient-checked Q16.16 ML pipeline. The gate is documented honestly (it catches change, not wrongness) |

> The through-line: **the verification is the product.** Negative controls, mutation tests, and
> killed overclaims are treated as first-class results — a gate that can't fail isn't a gate.

---

## 🚀 The live portfolio — deterministic dev-trust tooling

A family of deterministic, no-LLM-in-the-critical-path tools, mostly E2E-tested and one-command installable (each repo documents how to run its tests; a few e2e harnesses are scripts rather than pytest, and that's noted):

| category | repo | what it does |
|---|---|---|
| **⚡ flagship** | [`mcp-token-saver`](https://github.com/sudo-ai-git/mcp-token-saver) | request-path token proxy + analyzer — measured **74%** off a real DeepSeek call; self-hostable in one line (the Fly demo endpoint was down at last check) |
| **security** | [`mcp-skill-sec`](https://github.com/sudo-ai-git/mcp-skill-sec) | audit skills/prompts vs 8 malicious-skill supply-chain patterns |
| **security** | [`mcp-verify-claim`](https://github.com/sudo-ai-git/mcp-verify-claim) | evidence-gated FACT/INFERENCE/SPECULATION reporting |
| **security** | [`mcp-benchmark-hygiene`](https://github.com/sudo-ai-git/mcp-benchmark-hygiene) | detect pytest config-leakage corrupting agent-eval grading |
| **security** | [`mcp-secret-scrub`](https://github.com/sudo-ai-git/mcp-secret-scrub) | secret scrubber for agent output |
| **security** | [`mcp-auth-audit`](https://github.com/sudo-ai-git/mcp-auth-audit) | auth-security config audit |
| **CLI / eval** | [`harness-audit`](https://github.com/sudo-ai-git/harness-audit) | audit an agent-eval workspace for the silent mis-scoring bug class (the $2–8K service lead-magnet) |
| **CLI** | [`cov-shield`](https://github.com/sudo-ai-git/cov-shield) | run pytest with coverage-gate leakage neutralized (fixer companion) |
| **CLI** | [`env-precedence-check`](https://github.com/sudo-ai-git/env-precedence-check) | detect CLI-default-silently-overrides-env-var bugs |
| **CLI** | [`ci-diff-audit`](https://github.com/sudo-ai-git/ci-diff-audit) | audit what a pipeline changed vs declared intent |
| **CLI** | [`mcp-schema-lint`](https://github.com/sudo-ai-git/mcp-schema-lint) | validate MCP `server.json` + tool surface against the Official Registry schema |
| **data** | [`token-analytics`](https://github.com/sudo-ai-git/token-analytics) | deterministic agent-token-cost intelligence from real usage data |

Multiple are published on the **Official MCP Registry** and PyPI. Licenses vary by repo — MIT/Apache-2.0 for most tools, AGPL-3.0 for the open core (`thawt-api`, `sic-xe-assembler`, `hybrid-agi-vre`), and custom licenses (e.g. Koppa's defensive/non-appropriation terms) for the research frameworks.

**Fresh data product:** [`token-analytics`](https://github.com/sudo-ai-git/token-analytics) — reproducible JSON reports on real agent token cost (reported figures from my own stack — 962 req/day, 289K tok/req, 99.22% cache-hit, ~$29/mo reclaimable cache-miss tail — as recorded in the repo, not re-live-checked).


---

## 🗂️ Full catalog (50 repos)

**Formal / verified research (Lean 4 + exact math):**
`koppa-pkg` (Lean4 formal framework, 5/5 panel proofs) · `hecke-kl` (exact Coxeter/Hecke/KL, 50,656 pairs, 0 mismatches) · `svl` (self-verifying language, WASM + Z3) · `redsigma` (smart-contract language with z3 proofs) · `hebrew-231-gate-phi-spiral-analysis` (Tanakh 231-gate study, 22,675 verses) · `gate231` (231-gate toolkit) · `tanakh-vre-guard` (cross-language TS/Py/Rs 231-gate/VRE) · `proof-of-delivery` (on-chain escrow, delivery-verified) · `sic-xe-assembler` (SIC/XE assembler/simulator) · `3d-cavity-solver` (validated 3D Maxwell cavity solver) · `kyber-keygen-demo` (from-scratch ML-KEM) · `hybrid-quantum-ecdsa` (quantum-syndrome + ECDSA provenance) · `threat-pattern-registry` (canonical threat-pattern taxonomy)

**Dev-trust / MCP tooling (deterministic, no-LLM):**
`mcp-token-saver` · `mcp-verify-claim` · `mcp-skill-sec` · `mcp-benchmark-hygiene` · `mcp-secret-scrub` · `mcp-auth-audit` · `mcp-schema-lint` · `mcp-security-suite` · `agent-sec-mcp` · `harness-audit` · `cov-shield` · `env-precedence-check` · `ci-diff-audit` · `mcp-redis` (upstream fork) · plus `token-analytics`, `hol-guard-aws-preflight`, `agent-infra-builds`, `marketplace`

**Applied / systems:**
`hybrid-agi-vre` (AGPL core: gated self-recompilation + swarm consensus) · `deeperthawt` (AGPL+commercial verifiable reasoning API) · `ple-submission` (model-free delivery gate) · `photonic-compute` (photonic primitives + triage engine) · `mimir` (quantum error-mitigation meta-verifier) · `jobflow-tracker` (freelance ledger + MCP) · `agensi-cli-demo` (tamper-evident skill installer) · `agent-skills` (security-clean SKILL.md set) · `gr-Ai-` (specs site) · `crypto-strategy` / `ultimate-crypto-strategy` (VoltVolt, honest disclosure) · `kalshi-backtest` / `kalshi-trading-bot-cli` (prediction markets) · `vulcanbench-results` / `vulcanbench-findings` / `fast-agent-bench-results` (benchmark forensics) · `steel-browser-helper` · `math-coded` (placeholder) · `sudo-ai-git` (this profile)
---

## 🔬 Deep cuts — repos worth a closer look

The most interesting work isn't the biggest; it's the stuff with a real mechanism inside.
These are repos where I went past the README and checked what actually happens — including
a few where I re-derived the claims independently. Numbers marked *(re-derived)* were
recomputed by me, not just copied.

### gate231 — a checksum that is also a decryption key

`231-gate three-channel Hebrew checksum toolkit` (pure stdlib). It encodes text into three
parallel checksum channels over adjacent letter pairs — **SUM** `(a+b) mod 231` (150 reachable
residues), **LINEAR** `(22a+b) mod 231` (197), **PRODUCT** `(ab) mod 231` (99) — and the
claim is that only the correct first letter lets a path close through all three channels at
once. So the channel triple is simultaneously a **recovery key** and a **tamper detector**.

- *What I checked:* I recomputed the reachable-residue counts over the full 22-value gematria
  set (1–10, 20–100, 200–400) and got **150 / 197 / 99 exactly** — the README table is right.
- *The honest limit, stated in the repo itself:* it's lossless **modulo the five sofit/regular
  pairs** (ךכ, םמ, ןנ, ףפ, ץצ), which share a gematria value and are indistinguishable at the
  checksum level. Fragment recovery had 0 checksum errors; every difference from source was a
  sofit/regular substitution. That's a property of the representation, not a bug — but it means
  "recover the text" really means "recover the values."
- Why it's intriguing: a 231-modulus checksum that you can *invert by constraint propagation*
  is a genuinely unusual piece of design — integrity and reconstruction in one object.

### redsigma — a smart-contract language where every function carries a proof

`REDΣSIGMA` (Rust). You write `@verified(pre:, post:, invariant:)` on functions; the clauses
go to a **tri-state z3 verifier** that symbolically executes the body:

| verdict | meaning |
|---|---|
| **Proven** | `pre ∧ ¬goal` is unsatisfiable — the clause follows for every input meeting the pre |
| **Counterexample** | z3 produced a concrete model — refuted, and the model is printed |
| **Unverified** | the verifier *declined* (division, calls, loops) — proved nothing, never reported as `True` |

Exit code `0` only when **every** function is `@verified` and **every** obligation is `Proven`.
The tri-state design is the point: a prover that says "I couldn't decide" is honest, and the
exit code refuses to let "unknown" masquerade as success. *(e2e report: 22/22 tests passing.)*

### sic-xe-assembler → SVL to retro hardware

A compiler pipeline: **SVL source → lex/parse → SIC/XE assembly → 231-gate-stamped H/T/E
object code → relocating multi-file link → verified simulator.** It vendors a front end so it's
self-contained, adds a **QEC-protected byte memory** (a `[[5475,1,19]]` annulus code) with an
error-correction demo, and emits tamper-evident object files. The interesting bit is the
chain: a modern verification language compiled down to 1970s-style object code, checksummed,
linked, and run in a simulator — verification and retro-computing in one pipe.

### kyber-keygen-demo — ML-KEM from scratch, with scope honesty

A from-scratch **CRYSTALS-Kyber / FIPS 203** Module-LWE key generator in stdlib `hashlib`
only: centered-binomial noise (the non-uniform `{-η,…,η}` detail most implementations get
wrong), the `t = A·s + e` relation, XOF-derived matrix `A`, and deterministic seeds for
KAT-friendliness — across Kyber512/768/1024.

- *The scope honesty is the feature:* it explicitly **does not implement the NTT** (an
  acceleration for format, not part of the LWE problem) and uses naive `O(n²)` ring
  multiplication, "correct by construction." It validates the *mathematics*, not the
  production speed. That distinction is usually glossed over; here it's written down.

### 3d-cavity-solver — real physics, with the numerology kept at arm's length

A validated EM pipeline: **3D cavity eigenmode (Nedelec/H(curl) edge elements) → axisymmetric
TM₀₁₀ → validated E/B fields → relativistic beam tracker → auto-phased energy gain**, applied
to a nose-cone accelerating cell and a multi-cell π-mode linac.

- *Validated:* eigen-solver **<0.5%** vs analytic box; TM₀₁₀ `f₀ = 2.5498 GHz` to 3 s.f.
  (analytic 2.5498) with `B/(E/c) = 0.5818` vs analytic `0.5819`; beam tracker **0.4%** vs
  analytic TM₀₁₀ `V_acc`.
- *The clever framing:* it's the "honest engineering companion" to a 37×73 sacred-geometry
  hypothesis — it computes the real physics and explicitly separates the checkable number
  (37×73) from the numerology (no physics links 37/73 to α, c, or ZPE). Separating "is this
  number checkable" from "does physics support the story" is rarer than it should be.

### hybrid-quantum-ecdsa — provenance bound to quantum-circuit entropy

Phase 1 of a hybrid system: derive ECDSA keypairs from **quantum-circuit entropy** with no
external secrets, via PBKDF2-SHA256 (NIST SP 800-132), with FIPS 186-4 sign/verify and
tamper-detection tests. The architecture doc lays out the threat model and scope boundaries.
It's explicitly *Phase 1* — foundation components, not a claimed production scheme — which is
the right level of ambition for a first cut.

### jobflow-tracker — boring, deterministic, and therefore trustworthy

A freelance job-flow tracker + invoice ledger: incoming → accepted → in_progress → done →
delivered → invoiced → paid, with a per-client ledger and numbered CSV invoices. **No-LLM,
deterministic** (same input → identical output), with a 9-check selftest, and it doubles as a
native Hermes MCP tool (6 tools on localhost:8030). The unglamorous usefulness: an auditable
money trail with zero model in the loop, so "what did I invoice and when" is reproducible.

### mcp-security-suite — unification, honestly scoped

Fuses four prior MCP security servers into one brand with **12 tools across 4 domains**
(`vc_` verify-claim, `sec_` skill-sec, `tok_` token-saver, `auth_` auth-audit), plus
`mcp-schema-lint` as a companion CLI. A `validate_suite.py` gate asserts the consolidated
`server.json` lists exactly the real, loadable 12 tools — no missing, no phantoms — and
end-to-end execution is proven (e.g. `sec_audit_text` returns `FLAG` on a curl-pipe-sh payload).

- *The scope caveat is stated plainly:* this is a **brand/registry unification**, not a fork.
  Implementations live in the component repos; this package re-exports them. All backends are
  deterministic, no-LLM, no-network. That's a smaller claim than "one big security suite," and
  it's the claim that holds.

### deeperthawt — zero-hallucination reasoning, with a deliberate trust boundary

A deterministic verifiable reasoning engine: symbolic math oracle (SymPy — verifies/refutes
with witnesses, abstains honestly), a logic engine (verified/invalid/insufficient, never
guesses), and **cited knowledge retrieval** (not generation). The interesting design is the
**trust boundary**: the deterministic solvers ship locally, but the "semantic token intelligence"
— gematria projection + fixed-parameter attention + a trained latent adapter — runs **only on
a remote server** and returns numbers only. The secret weights never ship locally. As of
v2.0.0 it also ships a no-LLM HTTP service (`python -m deeperthawt.service`, :8105), and it's
dual-licensed (AGPL open core + commercial for closed-source embedding).

- Why it's intriguing: "zero hallucination because the answers are computed, not guessed" is
  only credible if the *architecture* enforces it — and here the local/remote split is exactly
  the mechanism. The honest caveat is that the part making it distinctive is the part you
  don't get locally.

### subdomain-pattern-analyzer — outlier detection over attack surface

Discover subdomains (subfinder + crt.sh CT logs + optional wordlist), probe live hosts
(status/title/redirect), screenshot them post-JS-render with headless Chromium, then score
**outliers** vs a peer group: naming-token entropy, visual **dHash** clustering, and liveness
— combined as `0.45·name + 0.35·visual + 0.20·liveness`. The report ranks anomalies with
thumbnails and JSON.

- *The useful idea:* it doesn't just enumerate — it asks "which of these deviates from its
  peers?" A subdomain that looks like every other one is boring; one with a weird name or a
  visually distinct page is where a human should look. Built for authorized recon only, and it
  says so.

### hybrid-agi-vre — three pillars, real code, real test count

The AGPL core of the portfolio: a **Verifiable Reasoning Engine** whose primitive is bijective,
deterministic verification, wrapped in three pillars — (P1) a feedback loop with causal-memory
replay, (P2) **gated self-recompilation** behind a circuit breaker with automatic rollback, and
(P3) a **distributed epistemic swarm** weighting `0.6·verification + 0.3·corroboration +
0.1·reliability` at a 0.67 quorum. *(README badge: 258 passing tests + 119 subtests.)*

- *What makes it more than a demo:* the self-recompilation has a safety state machine
  (CLOSED/OPEN/HALF_OPEN) and rolls back on regression — the system can change itself only
  behind a verified gate. That's the concrete shape of "agentic but not reckless."

---

## 🕵️ Employer's-eye review — and what I changed because of it

I audited this profile as a skeptical hiring manager would: not "does it sound good" but
"what would I check, and does it survive the check." Then I fixed what didn't.

**What survived verification (I re-ran it, not just read it):**
- **redsigma soundness** — ran its false-proof probe suite: **7/7 passed, zero false proofs**,
  including signed/unsigned wraparound, `old()` aliasing, and impossible-precondition cases.
  The tri-state verifier really does refuse to report `Proven` when it shouldn't.
- **gate231 channel math** — recomputed SUM/LINEAR/PRODUCT reachable residues (150/197/99)
  independently, and ran its suite: **29/29 tests pass**.
- **hecke-kl** — ran all four checkers: `check_rinvert` reports **50,656 pairs, 0 mismatches**,
  and the others pass (Bruhat vs subword criterion, inverse, independent KL recursion).
  The headline number is real.
- **hybrid-agi-vre** — ran the full suite: **411 passed + 119 subtests, 0 failures** (a test
  that hardcoded a machine-specific `cwd` was fixed and pushed).
- **kyber-keygen-demo** — ran its self-validation harness: **all 13 checks pass** (CBD
  distributions, spec key sizes 800/1184/1568, determinism, noise present, ring structure).
- **sic-xe-assembler** — ran its suite: **24 standalone + multifile all pass**. The QEC demo
  had a real bug: it hardcoded an 8 KiB simulator (`memory_size=0x2000`) while its sample
  program needed 64 KiB, so the stock demo crashed after the QEC correction succeeded.
  **Fixed** (memory sized from the program's address range, floor 64 KiB) and pushed. Verified:
  the demo now passes end-to-end on both the minimal 1+2 input and the larger example
  ("auto-corrected single physical bit error" + "correct result 3 = 1+2").

**What did NOT survive — and I fixed:**
- **The "live" token proxy was down.** The profile claimed a live endpoint proving 74% savings.
  It's actually unreachable (connection reset, all paths, v4+v6). Corrected to "measured…
  reproducible via `show_savings.py`; Fly demo was down at last check."
- **Reported metrics were presented as live.** The token-analytics figures (962 req/day etc.)
  are recorded in the repo, not re-measured live. Relabeled as reported.

**The pattern a hiring manager should notice:** the repos with the strongest *verification
discipline* (redsigma's false-proof probes, gate231's independent re-derivation, hecke-kl's
four independent checkers) are also the ones whose claims I could confirm by running them.
The weakest spot was a marketing line ("live endpoint") on a tool whose real strength is
being self-hostable and reproducible. Fixing the line, not the tool.

**Honest gaps a reviewer should weigh:** most repos are single-author experiments, not
team-maintained products; several are explicitly Phase 1 / prototypes (`hybrid-quantum-ecdsa`,
`ple-submission` is a harness component); the live demo infrastructure is intermittent. Two
**real defects surfaced while verifying — both now fixed and pushed**:
1. `sic-xe-assembler/qec_error_demo.py` hardcoded an 8 KiB simulator while its sample program
   needed 64 KiB — the stock demo crashed after the QEC correction succeeded. Fixed by sizing
   memory from the program's address range (floor 64 KiB); verified passing on multiple inputs.
2. `hybrid-agi-vre`'s `test_distributed_swarm.py` hardcoded
   `cwd="/home/sudosudo/hybrid-agi"` — one test failed on any other machine. Fixed to derive
   paths from `__file__`; verified the full suite now reports 411 passed, 0 failures.
3. `mcp-verify-claim`'s only e2e was a non-pytest script (so `pytest` collected **0 tests**
   and the README didn't document how to run it). Added a pytest wrapper (runs the real
   stdio-transport e2e as a subprocess) and a "Testing" section. Verified from a fresh
   clone: `pytest tests/ -q` → **1 passed**.
I have re-run every suite I claim as "verified by me" (redsigma, gate231, hecke-kl,
hybrid-agi-vre, kyber, sic-xe, mcp-verify-claim) — but not all 50 repos; unrun repos are
documented from their own content, not re-executed here.

---

### 🧰 Stack

`Python` · `Lean 4` · `Rust` · `NumPy` · `Hermes Agent` · `MCP` · `WASM` · `deterministic audit` · `formal verification` · `gematria` · `gated recompilation` · `swarm consensus`

---

### 💼 Custom builds — production agent-infra, fixed price

I build production MCP servers and agent-verification layers at fixed price, milestone-billed **($8K–$50K)**. Full scope table + engagement path: **[`agensi-builds`](https://github.com/sudo-ai-git/agensi-builds)**.

---

*Known limits, stated up front: masoretic accents are a later vocalization tradition (n=6 poetic books); no learned weights anywhere on verification paths; the SVL gate catches change, not wrongness. Where I can't verify something, I say so — that's the job.*

The method is open. **Knowledge should be free — the verification should be rigorous.**