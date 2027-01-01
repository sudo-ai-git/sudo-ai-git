# sudo-ai-git

**I build verifiable AI — engines, tools, and formal proofs where every claim is checked before it ships.**

Deterministic where I can, audited everywhere I can't, never fabricated. Tests green or it's not done. Truth is a consensus — not one model's assertion.

```
verify → remember → recompile → consensus
```

---

## 🧪 The most interesting work — formal, verifiable, and (often) unusual

These are the repos with the sharpest ideas: real proofs, measured results, or a genuinely novel
angle — each with its own verification story.

| repo | what it is | why it's interesting |
|---|---|---|
| **[`koppa`](https://github.com/sudo-ai-git/koppa-pkg)** *(Lean 4)* | A formal arithmetic/algebra framework: ratio algebra, scan monoid, gauge theory, token constants, and projective-typed provenance — 5 proof files verified by an **expert panel** (0 `axiom`/`sorry`/`admit`/`unsafe`), plus a 33-check edge suite with 5 firing mutation controls | Machine-checked math where the *negative controls are the point* — a mutant must fail, or the harness is broken. Lean4 in both the package and a Rust port |
| **[`hebrew-231-gate`](https://github.com/sudo-ai-git/hebrew-231-gate-phi-spiral-analysis)** | A three-channel analysis of whether the Tanakh embeds an error-correcting code (231-gate checksums + mod-5 dual-stream + BPSW), on the full Masoretic text | A falsification-driven study: it **killed its own overclaims** (100% decoder is generic, not a Tanakh property) and kept only what survived controls. Honest negative results are a feature here |
| **[`hecke-kl`](https://github.com/sudo-ai-git/hecke-kl)** | Exact Coxeter groups / Hecke algebras / Kazhdan–Lusztig polynomials — integer arithmetic only, no floats | Pure combinatorics computed exactly and cross-checked (50,656 pairs, zero mismatches; published anchors reproduced). The "no floating point in the core" constraint is the whole point |
| **[`mimir`](https://github.com/sudo-ai-git/mimir)** | **Mitigation Inference & Meta-verification** — decides whether a quantum error-mitigation result is *real* and refuses to return a bare number | Addresses a real trap: unconstrained ZNE is often *worse than nothing* (3.0–4.1× error, worse on 80%+ of instances). It's a meta-verifier for scientific results, not just a circuit tool |
| **[`photonic-compute`](https://github.com/sudo-ai-git/photonic-compute)** | A photonic gate/triage engine with provenance — plus the honest engineering of making its own suite terminate and its LOO pairing honest | Where photonic primitives meet software engineering: I fixed a real 12-hour selftest hang (uncapped O(n²) LOO) and measured the capped honest/leaky pair (1.0000/1.0000). Capability **and** instrument correctness |
| **[`ple-submission`](https://github.com/sudo-ai-git/ple-submission)** | A deterministic, model-free delivery gate for a long-horizon agent harness — it verifies that *artifacts exist and are complete*, not that a final message sounds right | Attacks the real failure mode: a confident answer naming deliverables that were never written. The gate has 4 negative controls that must fire |
| **[`svl`](https://github.com/sudo-ai-git/svl)** | A self-verifying language: 231-gate checksums, a mod-5 type lattice, a Z3 theorem layer, and fixed-point ML training — all compiling to WASM | Verification that *refuses* to compile provably-broken code, plus a working gradient-checked Q16.16 ML pipeline. The gate is documented honestly (it catches change, not wrongness) |

> The through-line: **the verification is the product.** Negative controls, mutation tests, and
> killed overclaims are treated as first-class results — a gate that can't fail isn't a gate.

---

## 🧠 The core engine — hybrid-agi-vre

[`hybrid-agi-vre`](https://github.com/sudo-ai-git/hybrid-agi-vre) wraps language models so every inference step is
*checked* before it's committed: deterministic verification, gated self-improvement behind a tested
circuit breaker + rollback, and distributed consensus of independent nodes (not one confident answer).
AGPL-3.0. Runnable package + installable Hermes plugin. Reproducible forever — no learned weights on
the verification path.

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

Multiple are published on the **Official MCP Registry** and PyPI. All **MIT** (except the AGPL core).

**Fresh data product:** [`token-analytics`](https://github.com/sudo-ai-git/token-analytics) — reproducible JSON reports on real agent token cost (our own stack: 962 req/day, 289K tok/req, 99.22% cache-hit, $29/mo reclaimable cache-miss tail).

---

### 💼 Custom builds — production agent-infra, fixed price

I build production MCP servers and agent-verification layers at fixed price, milestone-billed **($8K–$50K)**. Full scope table + engagement path: **[`agensi-builds`](https://github.com/sudo-ai-git/agensi-builds)**.

---

*Python · Lean 4 · NumPy · Hermes Agent · MCP · WASM · deterministic audit · formal verification · gematria · gated recompilation · swarm consensus*

The method is open. **Knowledge should be free — the verification should be rigorous.**
