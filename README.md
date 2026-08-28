**I build verifiable AI.**

Truth is a consensus — not one model's assertion. `hybrid-agi-vre` is a
reasoning engine that wraps language models so every inference step is
*checked* before it's committed:

- **deterministic verification** — same input, same signature, every time;
- **gated self-improvement** — patches its own code behind a tested circuit
  breaker and rollback;
- **distributed consensus** — contested claims are settled by a weighted vote
  of independent nodes, not one confident answer.

```
verify → remember → recompile → consensus
```

The tokenizer is a formal computational primitive grounded in 3,000-year-old
text — used as *math*, not mysticism. No learned weights on the verification
path. Reproducible forever.

---

**[hybrid-agi-vre](https://github.com/sudo-ai-git/hybrid-agi-vre)** — AGPL-3.0.
Runnable package, installable Hermes plugin (12 tools + `/pillars-audit`),
174 tests green.

`Python · NumPy · Hermes Agent · deterministic gematria · gated recompilation · swarm consensus`

The method is AGPL-3.0. **Knowledge should be free.**

---

## Agent infrastructure (MIT, deterministic, no-LLM)

Practical MCP servers you can drop into any agent today — each deterministic,
no hidden LLM calls, no external API, MIT-licensed:

| server | does |
|---|---|
| [`mcp-skill-sec`](https://github.com/sudo-ai-git/mcp-skill-sec) | audits agent skills / prompts against 8 supply-chain attack patterns (prompt-injection, exfil, hardcoded secrets, `curl \| sh`, priv-esc…) |
| [`mcp-verify-claim`](https://github.com/sudo-ai-git/mcp-verify-claim) | forces evidence-gated, honestly-tiered claim reporting (FACT / INFERENCE / SPECULATION / UNVERIFIED) |
| [`mcp-benchmark-hygiene`](https://github.com/sudo-ai-git/mcp-benchmark-hygiene) | detect pytest config-leakage that silently corrupts agent-benchmark / function grading |
| [`harness-audit`](https://github.com/sudo-ai-git/harness-audit) | zero-dependency CLI audit of an agent-eval/CI grading workspace for the silent mis-scoring bug class |

The MCP servers serve over stdio *and* Streamable HTTP, and pass the Official MCP
Registry schema. Each is shipped with an end-to-end test that drives the real
MCP transport; the CLI audit is zero-dependency and unit-tested.

### Benchmark forensics

[`vulcanbench-findings`](https://github.com/sudo-ai-git/vulcanbench-findings) —
a documented, reproduced finding: a repo-root `pytest-cov` leak made a public
agent-benchmark's declarative grader mis-score every functionally-passing task
as `0.0`. Filed upstream. The write-up is the reusable lesson: a harness must
never export its own test hygiene as a scoring criterion.

---

Everything here is built and verified the same way — **what you see is what
ran.** I don't publish a number I haven't re-run.
