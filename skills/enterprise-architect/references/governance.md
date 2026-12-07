# Governance — Working Detail

Governance exists to let teams build better, not to let architecture say no more effectively. Every mechanism below is a default to calibrate, not a benchmark.

---

## Proportional review beats uniform review

Triage every decision at intake (same day), then give it the weight it deserves:

| Tier | What qualifies | Process |
|---|---|---|
| **1 — Full review** | New platform or technology standard; spans several domains; deviates from a principle; major investment | Review board; ADR recorded |
| **2 — Light review** | Within existing standards and approved platforms | Async review, short SLA, ADR |
| **3 — No review** | Implementation inside an approved design | Team self-certifies |

Cap Tier 1 items per session so the board stays a decision body, not a queue.

## Three forums, three jobs

| Forum | Job | Rhythm |
|---|---|---|
| **Strategic board** (executive chair) | Major investments, principles and standards approval | Quarterly |
| **Review board** (chief architect chair, 5–8 members incl. a business voice) | Initiative reviews, standards enforcement, conflicts, debt oversight | Fortnightly |
| **Design forum** (peer-led) | Design conversation and pattern sharing — **not** an approval body | Weekly |

Formal boards are essential in some organisations and counter-productive in others. Choose by maturity and speed need: a heavyweight board in a low-maturity organisation fails; embedded governance (below) is the alternative.

## Minimum viable governance embeds control instead of centralising it

Three control points: initiative, development request, release. At the request gate the team self-evaluates a short list (sponsor, funding, resources, architecture compliance, security, approved suppliers, standard process). All yes → proceed. Any no → escalate. Architecture is one criterion, not the whole gate. Scale the rigour with risk.

## Fast-track keeps the gate from becoming the bottleneck

Lightweight template (minutes, not days) → response SLA (e.g. 4 business hours) → no response means the team proceeds with the risk acknowledged → reviewed in the next cycle.

## A time-bound exception register makes deviation visible

```
Exception: [standard deviated from]
Justification: [business reason]   Risk: [assessed]
Mitigation: [plan, with expiry date]   Approver: [named]
On expiry: escalate to the next body — never silently renew
```

A deviation is itself an ADR. Frequent bypass of one standard is a signal to review the standard.

## A hard gate beats a longer checklist

- Mandatory preconditions at intake; incomplete submissions are **returned, not conditionally approved**.
- Fixed-answer attestation and verifiable evidence (a link, not an assertion).
- Make the compliant path the easy path (paved roads, approved pattern libraries).
- Every field collected must trace to a downstream use; otherwise drop it.
- Link review to the funding gate and a compliance checkpoint — review alone lets non-compliant projects proceed. Review early (initiation, after solution design), never after design lock.

## Lifecycle classification gives technology standards an exception model

| Class | Meaning | Selecting it needs |
|---|---|---|
| **Proposed** | Under evaluation | Explicit approval; accepts reclassification risk |
| **Preferred** | Standard choice | No justification |
| **Supported** | Non-preferred, in use | Justification recorded as an ADR |
| **Unacceptable** | Phase out | Blocked for new use; mandated exit, urgency expressed as debt |

Fit it to pace layer: Standard-layer capabilities take Preferred only; Differentiating may take Supported; Innovative may take Proposed. Standardisation matures in steps — commodity technology first, then products and platforms, then reference architectures and patterns. Don't start at the top.

## Eight pitfalls — each has a corrective

| Pitfall | Corrective |
|---|---|
| Governance as bottleneck | Fast-track; delegate Tier 2/3 |
| Over-documentation | Just-enough artifacts, sized to risk |
| One-size-fits-all | Tier by decision; lighter touch for mature teams |
| Ivory tower | Embed architects in teams; join planning and reviews |
| Compliance over enablement | Measure value delivered; paved roads |
| Static model | Review the model on a cycle as scale changes |
| Metrics misalignment | Measure outcomes, not reviews held |
| Tool obsession | Fix process and culture before tooling |

## Measure the practice, not just the teams

Track: strategic vs. tactical decision share (aim well above half strategic), standards deviations and exception trend, decisions overruled, debt incurred per decision, and team feedback on whether architects enable or block. Synthesise decisions every few months to see the pattern.

## Match governance to maturity

How the business sees IT (cost factor → asset → partner → enabler) sets realistic scope: inventory and standardisation first, then governance forums and the business dialogue, then strategy contribution. Diagnose the stage; don't skip it.
