# BSS capability scope

The scope of the **BSS** plane (`Business Support Systems`) of the
[NextGen BSS&OSS](https://github.com/NG-BOSS)** organisation.

This file is the authoritative scope statement for this plane. The table in
[README.md](../README.md) is a rendering of it; where the two are read
together this file governs.

## Capability scope

| Capability |
|---|
| Product catalog and offering qualification |
| Product configuration and offering qualification |
| Product configuration |
| Product ordering |
| Shopping cart |
| Quote |
| Sales |
| Customer management |
| Customer 360 |
| Customer billing |
| Partner billing |
| Account management |
| Party and party role |
| Party role |
| Party interaction |
| User role and permission |
| Agreement management |
| Onboarding |
| Appointment |
| Geographic address |
| Payment method |
| Promotion |
| Loyalty |
| Prepay balance |
| Product usage |
| Usage consumption |
| Product usage catalog |
| CDR transactions |
| Dunning |
| Fraud management |
| Cost management |
| Revenue sharing algorithms |
| Revenue sharing reports |
| Revenue sharing models |
| Service quality management |
| Wholesale carrier ethernet product ordering |
| Private optimized binding |

## Cross-cutting capabilities

Declared once for the organisation, shared by both planes. Listed here for
reference; the organisation's governance record is where these are owned.

| Cross-cutting capability |
|---|
| Event and notification bus |
| Privacy |
| Policy management |
| Risk management |
| Digital identity |
| Federated ID |
| Document |
| Communication |
| AI management |
| Intent |
| Partner management |
| Entity catalog |

## Boundary with the oss plane

BSS owns the *commercial* transaction: what is sold, to whom, at what price, and what is owed. It does not own network configuration, inventory of live resources, or alarm handling — those are OSS. The boundary is the order: BSS originates and settles it, OSS fulfils it.

- **BSS provides to oss:** Product, offer, order and customer state to [NG-BOSS/oss](https://github.com/NG-BOSS/oss) — the commercial intent that operational fulfilment acts on.
- **BSS consumes from oss:** Service activation, resource fulfilment and operational state from [NG-BOSS/oss](https://github.com/NG-BOSS/oss) — for example a confirmed service order on the OSS side is what permits a BSS order to be fulfilled and invoiced.

## Traceability

Each capability above is traced to the requirements of this organisation's own
specification, [`NG-BOSS/specification`](https://github.com/NG-BOSS/specification).
No external legacy API identifier set is referenced or transcribed.

Where a capability has no corresponding definition in the specification, it is
a gap in this scope rather than an omission from it, and should be raised as
an issue rather than implemented against an invented identifier.

## Change control

Amendments to this scope are pull requests against `main` and must state the
reason in the change description. The scope table is a contract between the
two planes and with any consumer of this organisation, so amending it is a
deliberate act.
