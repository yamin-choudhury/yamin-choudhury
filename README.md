## Yamin Choudhury

Applied AI and forward deployed engineer based in the UK. I build end-to-end Python systems that put language and vision models into messy operational work, and I make them measurable, bounded and auditable before anyone has to trust them.

### Selected work

| Repo | What it shows |
|---|---|
| [agent-gateway](https://github.com/yamin-choudhury/agent-gateway) | A default-deny tool gateway for LLM agents: policy as data, leases, judge separation and a fail-closed, hash-chained audit log, served over MCP, with an adversarial scenario suite. |
| [vlm-consensus](https://github.com/yamin-choudhury/vlm-consensus) | Vision-model inspection that knows when it might be wrong: a photo-quality gate, multi-run consensus, a cheap-to-strong verifier cascade and calibrated routing to human review, with an ablation eval. |
| [grounded-extract](https://github.com/yamin-choudhury/grounded-extract) | Document extraction that only records what it can quote: verbatim grounding, value re-derivation, cross-field invariants and an append-only review queue. |
| [walkforward-lab](https://github.com/yamin-choudhury/walkforward-lab) | Leakage-safe validation for time-series models: purged walk-forward CV, a future-independence harness, bootstrap intervals, the deflated Sharpe ratio and PBO. |

Each repo runs its demo and full test suite offline with no API key, and its README output is checked against a live run in CI.

### How I work

- Start from the operational problem and the people who own the decision.
- Agree up front how we will know it works, then build the eval before the feature.
- Put hard boundaries and an audit trail around anything a model can do.
- Write down the trade-offs and what would break at scale.
