# NG-BOSS: BSS

> The commercial plane of the NextGen BSS&OSS organizing framework.

Product, customer and billing capabilities for telecom operators, aligned to TM Forum Open APIs.

This repository is one of the two capability planes of the
**[NextGen BSS&OSS](https://github.com/NG-BOSS)** organisation. Its sibling is
[`NG-BOSS/oss`](https://github.com/NG-BOSS/oss).

| | |
|---|---|
| Plane | **BSS** — Business Support Systems |
| Sibling plane | [`NG-BOSS/oss`](https://github.com/NG-BOSS/oss) |
| Standards target | TM Forum Open APIs (RESTful Open API family) |
| Licence | Apache License 2.0 — see [LICENSE](LICENSE) |
| Status | Scaffold. No implementation content yet. |

## Scope

| Capability | TM Forum Open API |
|---|---|
| Product catalog and offering qualification | `TMF620` — Product Catalog |
| Product configuration and offering qualification | `TMF679` — Product Offering Qualification |
| Product configuration | `TMF760` — Product Configuration |
| Product ordering | `TMF622` — Product Ordering |
| Shopping cart | `TMF663` — Shopping_Cart |
| Quote | `TMF648` — Quote |
| Sales | `TMF699` — Sales |
| Customer management | `TMF629` — Customer |
| Customer 360 | `TMF717` — Customer360 |
| Customer billing | `TMF678` — Customer_Bill |
| Partner billing | `TMF741` — Partner_Bill |
| Account management | `TMF666` — Account |
| Party and party role | `TMF632` — Party |
| Party role | `TMF669` — Party_Role |
| Party interaction | `TMF683` — Party_Interaction |
| User role and permission | `TMF672` — User_Role_Permission |
| Agreement management | `TMF651` — Agreement |
| Onboarding | `TMF650` — Onboarding |
| Appointment | `TMF646` — Appointment |
| Geographic address | `TMF673` — Geographic_Address |
| Payment method | `TMF670` — Payment_Method |
| Promotion | `TMF671` — Promotion |
| Loyalty | `TMF658` — Loyalty |
| Prepay balance | `TMF654` — PrepayBalance |
| Product usage | `TMF635` — Product_Usage |
| Usage consumption | `TMF677` — Usage_Consumption |
| Product usage catalog | `TMF767` — Product_Usage_Catalog |
| CDR transactions | `TMF735` — CDR_Transactions |
| Dunning | `TMF728` — Dunning |
| Fraud management | `TMF770` — Fraud_Management |
| Cost management | `TMF764` — Cost_Management |
| Revenue sharing algorithms | `TMF736` — Revenue_Sharing_Algorithms |
| Revenue sharing reports | `TMF737` — Revenue_Sharing_Reports |
| Revenue sharing models | `TMF738` — Revenue_Sharing_Models |
| Service quality management | `TMF657` — Service_Quality_Management |
| Wholesale carrier ethernet product ordering | `TMF935` — Wholesale_Carrier_Ethernet |
| Private optimized binding | `TMF759` — Private_Optimized_Binding |

## Cross-cutting capabilities

These are shared by both planes and are declared once, in this organisation's
governance record, rather than duplicated into either plane's scope:

| Cross-cutting capability | TM Forum Open API |
|---|---|
| Event and notification bus | `TMF688` — Event |
| Privacy | `TMF644` — Privacy |
| Policy management | `TMF723` — Policy_Management |
| Risk management | `TMF696` — Risk_Management |
| Digital identity | `TMF720` — Digital_Identity |
| Federated ID | `TMF691` — Federated_ID |
| Document | `TMF667` — Document |
| Communication | `TMF681` — Communication |
| AI management | `TMF915` — AI_Management |
| Intent | `TMF921` — Intent |
| Partner management | `TMF668` — Partnership |
| Entity catalog | `TMF662` — Entity_Catalog |

## Relationship to the sibling plane

BSS owns the *commercial* transaction: what is sold, to whom, at what price, and what is owed. It does not own network configuration, inventory of live resources, or alarm handling — those are OSS. The boundary is the order: BSS originates and settles it, OSS fulfils it.

- **BSS provides to oss:** Product, offer, order and customer state to [NG-BOSS/oss](https://github.com/NG-BOSS/oss) — the commercial intent that operational fulfilment acts on.
- **BSS consumes from oss:** Service activation, resource fulfilment and operational state from [NG-BOSS/oss](https://github.com/NG-BOSS/oss) — for example a confirmed service order on the OSS side is what permits a BSS order to be fulfilled and invoiced.

The two repositories are siblings. Neither is a parent of the other, and neither
depends on the other's repository layout — the contract between them is the
TM Forum Open API surface, not a shared codebase.

## Standards reference

The API identifiers in the scope tables above are the authoritative TM Forum
Open API identifiers, transcribed from the published inventory in
[`tmforum-rand/OAS_Open_API_And_Data_Model`](https://github.com/tmforum-rand/OAS_Open_API_And_Data_Model)
(read 2026-11-21).

**This repository does not carry TM Forum specification content.** API schemas,
examples and conformance test kits remain upstream under their own licence and
are referenced, not reproduced. What belongs here is the implementation, the
configuration, and the evidence that this organisation's build conforms.

## Repository layout

```
.
├── README.md          — this file: scope, boundary, standards reference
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
