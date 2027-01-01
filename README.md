# sudo-ai-git

![sudo-ai-git profile banner](README-banner.png)


**I build AI that has to prove itself — formal proofs, verified pipelines, and tooling that refuses to ship a claim it can't back.**

`verify → remember → recompile → consensus` · deterministic where I can, audited everywhere I can't, never fabricated.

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
| Live token-cost proxy | cut **74%** off a real DeepSeek call (live endpoint) | [mcp-token-saver](https://github.com/sudo-ai-git/mcp-token-saver) |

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

A family of deterministic, no-LLM-in-the-critical-path tools, all E2E-tested and one-command installable:

| category | repo | what it does |
|---|---|---|
| **⚡ flagship** | [`mcp-token-saver`](https://github.com/sudo-ai-git/mcp-token-saver) | request-path token proxy + analyzer — cut **74%** off a live DeepSeek call (live: `mcp-token-saver-proxy.fly.dev`) |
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

**Fresh data product:** [`token-analytics`](https://github.com/sudo-ai-git/token-analytics) — reproducible JSON reports on real agent token cost (our own stack: 962 req/day, 289K tok/req, 99.22% cache-hit, $29/mo reclaimable cache-miss tail).


---

## 🗂️ Full catalog (50 repos)

**Formal / verified research (Lean 4 + exact math):**
`koppa-pkg` (Lean4 formal framework, 5/5 panel proofs) · `hecke-kl` (exact Coxeter/Hecke/KL, 50,656 pairs, 0 mismatches) · `svl` (self-verifying language, WASM + Z3) · `redsigma` (smart-contract language with z3 proofs) · `hebrew-231-gate-phi-spiral-analysis` (Tanakh 231-gate study, 22,675 verses) · `gate231` (231-gate toolkit) · `tanakh-vre-guard` (cross-language TS/Py/Rs 231-gate/VRE) · `proof-of-delivery` (on-chain escrow, delivery-verified) · `sic-xe-assembler` (SIC/XE assembler/simulator) · `3d-cavity-solver` (validated 3D Maxwell cavity solver) · `kyber-keygen-demo` (from-scratch ML-KEM) · `hybrid-quantum-ecdsa` (quantum-syndrome + ECDSA provenance) · `threat-pattern-registry` (canonical threat-pattern taxonomy)

**Dev-trust / MCP tooling (deterministic, no-LLM):**
`mcp-token-saver` · `mcp-verify-claim` · `mcp-skill-sec` · `mcp-benchmark-hygiene` · `mcp-secret-scrub` · `mcp-auth-audit` · `mcp-schema-lint` · `mcp-security-suite` · `agent-sec-mcp` · `harness-audit` · `cov-shield` · `env-precedence-check` · `ci-diff-audit` · `mcp-redis` (upstream fork) · plus `token-analytics`, `hol-guard-aws-preflight`, `agent-infra-builds`, `marketplace`

**Applied / systems:**
`hybrid-agi-vre` (AGPL core: gated self-recompilation + swarm consensus) · `deeperthawt` (AGPL+commercial verifiable reasoning API) · `ple-submission` (model-free delivery gate) · `photonic-compute` (photonic primitives + triage engine) · `mimir` (quantum error-mitigation meta-verifier) · `jobflow-tracker` (freelance ledger + MCP) · `agensi-cli-demo` (tamper-evident skill installer) · `agent-skills` (security-clean SKILL.md set) · `gr-Ai-` (specs site) · `crypto-strategy` / `ultimate-crypto-strategy` (VoltVolt, honest disclosure) · `kalshi-backtest` / `kalshi-trading-bot-cli` (prediction markets) · `vulcanbench-results` / `vulcanbench-findings` / `fast-agent-bench-results` (benchmark forensics) · `steel-browser-helper` · `math-coded` (placeholder) · `sudo-ai-git` (this profile)

---

### 🧰 Stack

`Python` · `Lean 4` · `Rust` · `NumPy` · `Hermes Agent` · `MCP` · `WASM` · `deterministic audit` · `formal verification` · `gematria` · `gated recompilation` · `swarm consensus`

---

### 💼 Custom builds — production agent-infra, fixed price

I build production MCP servers and agent-verification layers at fixed price, milestone-billed **($8K–$50K)**. Full scope table + engagement path: **[`agensi-builds`](https://github.com/sudo-ai-git/agensi-builds)**.

---

*Known limits, stated up front: masoretic accents are a later vocalization tradition (n=6 poetic books); no learned weights anywhere on verification paths; the SVL gate catches change, not wrongness. Where I can't verify something, I say so — that's the job.*

The method is open. **Knowledge should be free — the verification should be rigorous.**