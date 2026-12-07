# Portfolio & Debt — Working Detail

Evidence note: this guidance rests on a small number of practitioner sources. Treat thresholds as defaults, scoring weights as the client's to set, and items marked *(inference)* as pattern, not fact.

---

## Rationalise in six steps, piloting on one business unit

1. **Ready** — named portfolio owner, executive buy-in, business case, scope to one unit first.
2. **Inventory** — owner questionnaires validated against operational sources (configuration database, discovery tooling), plus an onboarding gate.
3. **Assess** — business value and technical fit; map dependencies; flag duplication.
4. **Cost** — in ranges (see below).
5. **Score** — share scores with owners *before* finalising; surprises create resistance.
6. **Place and plan** — placement quadrant, then migration and change plan.

## Placement is a value × fit quadrant, mainly a communication tool

| | High technical fit | Low technical fit |
|---|---|---|
| **High value** | **Reward** (invest) | **Refresh** (migrate) |
| **Low value** | **Review** (tolerate) | **Remove** (eliminate) |

No universal thresholds; bubble size can show cost per user. Limits: it scores each application in isolation, owners overrate their own, and it can't tell consolidation from decommissioning without a capability map. "Tolerate" is fine for a Standard-layer capability and alarming for a Differentiating one.

## Count cost in three tiers, in ranges

- **Direct** — licence, hosting, support.
- **Indirect** — integration upkeep, security and compliance overhead, upgrades, training.
- **Transition** — migration, parallel running, reskilling, data migration, supplier management.

The approximation matters more than the precise figure. Show the migration bubble: cost peaks during parallel running before it falls.

## An inventory is an operational capability, not a project deliverable

It decays within a year or two unless: a named owner exists before project close; nothing reaches production unregistered; the register hooks into change, architecture and budget cycles; and discovery tooling backstops it *(inference)*. Core attributes: identity, business value, technical fit, dependencies, cost, status. A bare list is not an inventory.

## Dependency count measures migration complexity, not value *(inference)*

Map dependencies before scoring. Separate genuine from incidental. For highly connected applications, reduce dependencies first.

## Debt exists only against a better scenario

1. Compare at least two scenarios — one scenario is an assertion.
2. Name the category (reliability, security, maintainability, operability, portability, usability, future options).
3. Quantify cost per year and principal; tag likelihood (certain / very likely / likely / unlikely).
4. Net value = business value − (cost + principal + interest + risk). Deliberate, planned debt can be good debt.

```
Debt: [title]   Scenario A (today) vs. B (target)
Category: [..]   Cost/yr: [range]   Principal: [range]
Likelihood: [tier]   Owner: [name]   Backlog: [team's own]
```

Lifecycle: discover → log on the owning team's backlog (not a separate architecture backlog) → plan → execute → report. Start with one or two verifiable items; debt used as a threat destroys credibility.

## Fund by risk-differentiated pots, not one hurdle rate

Three sub-portfolios: **discovery** (what might we invest in?), **project** (stage-gated: go / cancel / hold / recycle, with stop-loss triggers), **asset** (the installed base). Run, grow and transform spend need different hurdle rates; one uniform rate starves transformation. A post-implementation review that holds sponsors to promised benefits keeps business cases honest.
