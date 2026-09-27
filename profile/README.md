# MetaCortex Dynamics

**Governance infrastructure for autonomous systems.**

We build deterministic governance layers for AI agent architectures — structural authority separation that is enforced by design, not by behavioral constraints.

---

### The problem

Autonomous AI agents propose actions, evaluate those actions, and execute them through the same computational pathway. When proposal, decision, and execution share a substrate, there is no structural mechanism to prevent unauthorized behavior. Behavioral guardrails — system prompts, RLHF, sandboxing — can be circumvented by the same process they are intended to constrain.

### Our approach

**PROPOSE ≠ DECIDE ≠ PROMOTE.** We separate these authorities into distinct components where the decision layer is deterministic, auditable, and independent of the AI model. Every state transition is witnessed. The system fails closed — failures produce denial, never unauthorized approval.

This is not a wrapper. It is a governance architecture.

---

### Open source

#### Agent governance

- **[governance-guard](https://github.com/MetaCortex-Dynamics/governance-guard)** · TypeScript — Structural authority separation for [OpenClaw](https://github.com/moltbot/moltbot) agents. PROPOSE ≠ DECIDE ≠ PROMOTE: deterministic policy evaluation, hash-chained audit trails, fail-closed semantics.
- **[verdict4](https://github.com/MetaCortex-Dynamics/verdict4)** · Python — Four-value evaluation for agentic AI loops. Replace pass/fail with NO / YES / MAYBE / IFF. → [Essay](https://metacortexdynamics.substack.com/p/your-loop-has-two-states-it-needs) · [Technical note (QICT-NOTE-001)](https://doi.org/10.5281/zenodo.22309225)
- **[governed-agent-memory](https://github.com/MetaCortex-Dynamics/governed-agent-memory)** · Python · *scaffold* — Governed persistent memory for agents on CockroachDB with vector indexing, four-valued evaluation, human decisions, and typed append-only effects. Planned build; no capabilities implemented yet.

#### Governed models

- **[Axiom](https://github.com/MetaCortex-Dynamics/Axiom)** · Python — A Governed Language Model (GLM). 12.9M parameters; runs on a phone. Every output is structurally witnessed, traceable, and committed through phased governance — governance is the architecture, not a filter.

#### Formal foundations

- **[mal-fabric](https://github.com/MetaCortex-Dynamics/mal-fabric)** · Python — Canonical static semantics, governed admission, and synchronous execution for a MaL-native software-FPGA fabric. Reference kernel and conformance evidence; releases archived on Zenodo.
- **[agreement-walk-calculus](https://github.com/MetaCortex-Dynamics/agreement-walk-calculus)** · Lean / Coq / Agda — A proof-carrying transition calculus for the Agreement Walk with four terminal verdicts, independently formalized across three proof kernels.

### Research

Papers, technical notes, and essays on Mathematics-as-Language (MaL), governed computation, and agent governance.

📝 **[MetaCortex Dynamics on Substack](https://metacortexdynamics.substack.com)**
🔬 **[ORCID 0009-0004-8164-2159](https://orcid.org/0009-0004-8164-2159)** — Devon A. Generally, Principal Investigator

### Work with us

We provide governance architecture consulting for organizations deploying autonomous AI agents in production.

📧 **contact@metacortex-dynamics.com**
🌐 **[metacortex-dynamics.com](https://metacortex-dynamics.com)**

---

<sub>© 2026 MetaCortex Dynamics LLC</sub>
