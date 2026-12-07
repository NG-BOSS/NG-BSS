# NG-BOSS: BSS

> The commercial plane of the NextGen BSS&OSS organizing framework.

Product, customer and billing capabilities for telecom operators, defined by this organisation's own next-generation specification.

This repository is one of the two capability planes of the
**[NextGen BSS&OSS](https://github.com/NG-BOSS)** organisation. Its sibling is
[`NG-BOSS/oss`](https://github.com/NG-BOSS/oss).

| | |
|---|
| Plane | **BSS** — Business Support Systems |
| Sibling plane | [`NG-BOSS/oss`](https://github.com/NG-BOSS/oss) |
| Standards target | This organisation's own specification — [`NG-BOSS/specification`](https://github.com/NG-BOSS/specification) |
| Licence | Apache License 2.0 — see [LICENSE](LICENSE) |
| Status | Scaffold. No implementation content yet. |

## Scope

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

These are shared by both planes and are declared once, in this organisation's
governance record, rather than duplicated into either plane's scope:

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

## Relationship to the sibling plane

BSS owns the *commercial* transaction: what is sold, to whom, at what price, and what is owed. It does not own network configuration, inventory of live resources, or alarm handling — those are OSS. The boundary is the order: BSS originates and settles it, OSS fulfils it.

- **BSS provides to oss:** Product, offer, order and customer state to [NG-BOSS/oss](https://github.com/NG-BOSS/oss) — the commercial intent that operational fulfilment acts on.
- **BSS consumes from oss:** Service activation, resource fulfilment and operational state from [NG-BOSS/oss](https://github.com/NG-BOSS/oss) — for example a confirmed service order on the OSS side is what permits a BSS order to be fulfilled and invoiced.

The two repositories are siblings. Neither is a parent of the other, and neither
depends on the other's repository layout — the contract between them is the
interface contract defined in
[`NG-BOSS/specification`](https://github.com/NG-BOSS/specification), not a
shared codebase.

## Standards position

This organisation grounds its next-generation BSS/OSS expectations in its own
specification, [`NG-BOSS/specification`](https://github.com/NG-BOSS/specification).
It does not reference, transcribe or vendor any legacy industry-forum API
catalogue, schema, example payload or conformance kit. References to other
standards bodies (3GPP, ITU, ETSI, IETF, MEF, GSMA, O-RAN, ISO) are acceptable
as evidence. What belongs here is the implementation, the configuration, and
the evidence that this organisation's build conforms to its own specification.

## Repository layout

```
.
├── README.md          — this file: scope, boundary, standards position
├── CONTRIBUTING.md    — how to propose a change here
├── LICENSE            — Apache License 2.0
├── .gitignore
└── docs/
    └── scope.md       — the capability scope table, with rationale
```

## Status

This repository was created as the BSS plane of `NG-BOSS` on 2026-11-21. It
currently holds scope and governance scaffolding only. There is no
implementation, no schema registry, and no CI gate yet — those are subsequent
decisions, not assumptions.

The intent of the organisation, and the gap it addresses, is recorded in the
organisation's governance record rather than here.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Contributions are made by pull
request against `main`.

## Licence

Apache License 2.0. See [LICENSE](LICENSE).
