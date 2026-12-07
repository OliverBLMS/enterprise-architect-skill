# Data Architecture — Working Detail

Evidence note: drawn mainly from one practitioner source plus supporting articles. Use as a lens; label contested or inferred points as such.

---

## Data problems are usually ownership and definition problems, not tooling

Locate the problem first: who owns it, which definition applies, which source is authoritative. Tooling follows.

## Derive domains from capabilities, and respect the golden source

- Bounded contexts for data come from business capability instances, not from system boundaries.
- Capture data only from its golden source; never redistribute data you don't own.
- **New meaning means new ownership.** Filtering or renaming doesn't create new data; a semantic transformation does, and its output needs an owner.
- A shared application serving several owners yields one data product per owner.

## Pick the topology to the maturity — centralise first, federate later

| Maturity / context | Starting topology |
|---|---|
| Low maturity | Centralised |
| Regulated firms and public bodies | Governed (hub-and-spoke) |
| Capable domain teams | Partially or fully federated |

Topologies are mixed in practice and the first choice is rarely the last. Say so, and say why not fully federated.

## Mesh and fabric are complementary layers, not rival religions

Mesh: domain ownership, data as a product, self-serve platform, federated governance. Fabric: a metadata-driven layer (catalogue, lineage, marketplace). Team shape: domain teams are stream-aligned, the data platform team is a platform team, enabling teams hold master data, security and ML.

## A data product is a logical entity, not a bundle

It points to physical, read-optimised datasets in the provider's language, without raw data, and without conforming to one consumer.

## Scope master data before choosing tooling

Fast-moving data isn't mastered; stable data that truly matters might be. Keep master attributes in the tens, not hundreds. Local data is never mastered. Styles: registry first (no impact on golden sources), coexistence as the ambitious goal, centralised only with a reason. Master data corrects facts; curation creates meaning — govern them separately.

## Governance: owners, contracts, trust boundaries

Data owner is not application owner. Contracts have a technical half and a business half. Trust resets at domain boundaries. Few core principles, strictly held; measure progress in business-value terms.

## Share definitions only where terms are contested

Keep meaning local to a context; agree one shared definition only for contested cross-domain terms, anchored in the conceptual/logical model, with metrics defined once. A canonical supermodel for everything is the unification trap.

## Anti-patterns

Master-everything; one central warehouse for all; a semantic layer over loose definitions ("the wrong numbers, faster"); mesh-versus-fabric turf wars; bundling data, code and metadata so metadata is copied per copy.
