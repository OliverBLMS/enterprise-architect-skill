# AI Governance — Working Detail

Regulation moves faster than this file. Verify dates and obligations against the current legal text before asserting them, and say this is not legal advice. Points marked *(inference)* are synthesis, not source mandate.

---

## Ask first: is AI in scope, and under which regime?

EU market exposure or EU-use output? Provider or deployer? Does the use touch a high-risk domain (credit scoring, life/health insurance pricing, employment, education, essential services, biometrics, critical infrastructure)? The answers change the architecture.

## EU AI Act — four tiers decide the obligations

| Tier | Meaning |
|---|---|
| **Prohibited** | Out of scope entirely — not a "bad use case" |
| **High-risk** | Listed domains; full requirements |
| **Transparency** | Disclosure duties |
| **General-purpose models** | Provider duties; extra for systemic-risk models |

High-risk requirements: risk management, data governance, technical documentation (including architecture and third-party components), logging, transparency, human oversight, robustness and cybersecurity. Regulated financial firms may fold some into existing governance. **Role shift:** rebranding, substantially modifying, or repurposing a general-purpose system into a high-risk use can make you the provider — make "are we repurposing?" an architecture-review question *(inference)*.

## NIST AI RMF — a voluntary lifecycle for managing AI risk

**Govern** (cross-cutting: inventory, decommissioning, third-party risk) → **Map** (ends in a go/no-go) → **Measure** → **Manage** (consider a non-AI alternative; supersede or deactivate). Manage AI risk inside enterprise risk management. Trustworthiness is only as strong as its weakest characteristic; trade-offs are normal (interpretability vs. privacy, accuracy vs. interpretability). Compare a current profile with a target profile for gap analysis *(inference)*.

## Oversight is a design property, not a policy statement

Minimum design: autonomy level and escalation triggers; a named, trained oversight owner; stop/override that reaches a safe state, with a manual fallback; logged overrides *(inference)*. Humans in the loop is not the question — which loop, and where.

## Keep an AI system register

Purpose, risk tier, role, model + version + access mode + supplier, data provenance, oversight owner, known issues, assessment status, approval, decommissioning plan *(inference)*.

## Third-party and concentration risk

Approved providers, SLAs, incident-notification clauses, rehearsed incident plans, fallback including manual processing. A single foundation-model dependency is concentration risk *(inference)*; run one control framework with ICT risk, not an AI silo beside it *(inference)*.

## Prioritise use cases: Would → Should → Could

**Would** (business value) → **Should** (governance, regulation, trust) → **Could** (technical feasibility) — technology last. This is capability-first applied to AI. Balance quick wins with foundations; avoid value traps and resource drains.

## Prerequisites before agents, in order

Governance and trust → data → process mapping (map before you automate) → AI infrastructure → workforce → measurement. Without them: agent sprawl, automating a broken process, deploy-first-govern-later.
