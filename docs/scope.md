# BSS capability scope

The scope of the **BSS** plane (`Business Support Systems`) of the
[NextGen BSS&OSS](https://github.com/NG-BOSS)** organisation.

This file is the authoritative scope statement for this plane. The table in
[README.md](../README.md) is a rendering of it; where the two are read
together this file governs.

## Capability scope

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

Declared once for the organisation, shared by both planes. Listed here for
reference; the organisation's governance record is where these are owned.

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

## Boundary with the oss plane

BSS owns the *commercial* transaction: what is sold, to whom, at what price, and what is owed. It does not own network configuration, inventory of live resources, or alarm handling — those are OSS. The boundary is the order: BSS originates and settles it, OSS fulfils it.

- **BSS provides to oss:** Product, offer, order and customer state to [NG-BOSS/oss](https://github.com/NG-BOSS/oss) — the commercial intent that operational fulfilment acts on.
- **BSS consumes from oss:** Service activation, resource fulfilment and operational state from [NG-BOSS/oss](https://github.com/NG-BOSS/oss) — for example a confirmed service order on the OSS side is what permits a BSS order to be fulfilled and invoiced.

## Traceability

Each capability above maps to exactly one TM Forum Open API identifier. The
identifier set was transcribed from
[`tmforum-rand/OAS_Open_API_And_Data_Model`](https://github.com/tmforum-rand/OAS_Open_API_And_Data_Model)
on 2026-11-21.

Where a capability has no corresponding Open API identifier, it is a gap in
this scope rather than an omission from it, and should be raised as an issue
rather than implemented against an invented identifier.

### Known upstream anomalies

- `TMF935` (Wholesale Carrier Ethernet Product Ordering Management) is published upstream in **two** directories — `TMF935_Wholesale_Carrier_Ethernet_v5.0` and `TMF935_Wholesale_Carrier_Ethernet_Proper_v5.0` — both declaring `tmfId: TMF935`. The `Proper` variant carries an additional `TMF935_Dcs_Wholesale_Carrier_Ethernet_Proper.rules.yaml` alongside the non-`Proper` file. This repository scopes the capability once, under the non-`Proper` directory name. The duplicate is an upstream packaging question for the TM Forum community tooling org, not something this organisation resolves unilaterally.

## Change control

Amendments to this scope are pull requests against `main` and must state the
reason in the change description. The scope table is a contract between the
two planes and with any consumer of this organisation, so amending it is a
deliberate act.
