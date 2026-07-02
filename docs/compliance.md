# SiloLedger Compliance Notes

**Last updated:** 2026-04-17 (me, 1:47am, do not ask why)
**Owner:** @rennick (that's me)
**Status:** DRAFT — do not send to auditors yet, Priya said wait for legal to sign off

---

## Overview

This document covers what we actually have to do to stay legal when farmers and elevators use SiloLedger to track grain movements. It is not comprehensive. I am not a lawyer. Do not use this as legal advice. We have a lawyer (Henrik, who is extremely slow) and he is reviewing the "real" version.

There are three regulatory regimes that matter for us:

1. USDA / FGIS (Federal Grain Inspection Service)
2. CFTC (when grain is used as a commodity basis instrument)
3. State weights-and-measures (every damn state is different, see below)

---

## 1. USDA / FGIS

### 1.1 Scale Ticket Requirements

Every grain movement we record has to map to a valid scale ticket. This is non-negotiable. Per 7 CFR Part 868 and the USDA grain standards, a compliant scale ticket must include:

- **Date and time** of weighing (not just date — *time*, which we were missing before CR-2291 was merged)
- **Scale ID** — the certified scale identifier, not our internal UUID. These are different. I keep getting this wrong.
- **Gross, tare, and net weights** — all three, in pounds OR metric tons but you have to pick one and stick to it per transaction
- **Commodity type** — must use official USDA grade/class designations (e.g., "Yellow Corn No. 2" not "corn" not "yellow corn" not whatever our farmers type in the UI freeform field — TODO: lock this down, see JIRA-8827)
- **Moisture content at time of weighing** — expressed as % wet basis
- **Operator signature or badge ID** — we store the user ID, need to verify this is legally sufficient in all states (it probably isn't in Nebraska, see section 3.4)

Scale tickets must be retained for **3 years minimum** under federal rules. Some states want 5 or 7 years. Our current retention policy is 3 years and we need to revisit. Asked Dmitri about the storage cost implications on March 14, still waiting.

### 1.2 FGIS Inspection Integration

If a licensed grain inspector issues an official FGIS certificate for a lot, that certificate number needs to be attached to our silo entry. We store this in the `fgis_cert_id` field on `GrainLot`. Right now this is a free text field and I hate it. It should be validated against the FGIS certificate number format (7 digits, optionally prefixed with the inspection point code).

We do NOT currently do any live API lookups against FGIS databases. This is a known gap. Henrik says we don't *have* to, but it would help farmers contest disputes. Backlogged in #441.

### 1.3 Official Inspection vs. Submitted Sample

There is a big legal difference between:
- An **official grade** — done by a licensed FGIS inspector, carries legal weight for contract settlement
- A **submitted sample grade** — done by the elevator, not legally binding for contract disputes

SiloLedger currently makes this distinction in the UI but I'm not sure we make it clear enough in the data model. `GrainLot.grade_type` should be an enum, not a boolean. TODO before v1.3.

---

## 2. CFTC Compliance

### 2.1 When This Applies

CFTC rules kick in when grain stored in a registered warehouse is used as delivery against a futures contract (mostly CME Group corn, soybean, wheat contracts). Most of our users are NOT in registered warehouses, but some are, and we need to handle this.

Registered warehouses must be licensed under the Warehouse Act (7 U.S.C. § 241 et seq.). If a user marks their facility as a licensed warehouse in SiloLedger, additional requirements apply automatically. We don't enforce this yet — it's just a flag. C'est un problème.

### 2.2 Warehouse Receipts

For CFTC-registered facilities, electronic warehouse receipts (EWRs) must be issued through a CFTC-approved provider. The big ones are:

- DTCC (GSD/EWR system)
- Intercontinental Exchange warehouse receipt systems

We do NOT generate EWRs. We should probably integrate with at least one of these. This is a big lift. Not in scope for v1 but we need to at least not *conflict* with their numbering. Our internal receipt numbers use a UUID which is fine.

### 2.3 Position Reporting

If any counterparty using SiloLedger crosses CFTC reporting thresholds (currently 250,000 bushels corn equivalent for spot-month), they have legal obligations to report positions. This is their problem, not ours, but we should probably add a warning in the UI. Added to sprint backlog but honestly who knows when we'll get to it.

### 2.4 Audit Trail — CFTC Specific

Per 17 CFR 1.31, records must be kept for **5 years**. First 2 years in "readily accessible" format. Our audit log table (`grain_audit_log`) is immutable (append-only, no DELETE permission for app user — see db/schema.sql line 847 for the constraint, that was painful to figure out). But "readily accessible" probably means queryable within some reasonable time. Our cold storage archival after 2 years might be a problem. Need to check with Henrik.

---

## 3. State Weights and Measures

This is where things get annoying. Every state has its own department and their own forms and none of them talk to each other.

### 3.1 General Requirements (Most States)

Most states require that commercial scales used to weigh grain for purchase/sale be:
- Licensed with the state weights & measures department
- Inspected annually (some states semi-annually)
- Sealed after inspection (a physical seal, which we can't verify remotely — we just store the "seal date" and trust the user, which is probably fine legally)

Scale calibration records should be attached to each certified scale in our system. We have a `ScaleCertification` model but it's not being populated in the mobile app yet. TODO: Kelsey was working on this.

### 3.2 Iowa

Iowa Department of Agriculture and Land Stewardship — Weights and Measures Bureau. They are actually quite reasonable to work with. Scale tickets need to include the Iowa license number of the scale. We have a `state_license_id` field. Good.

### 3.3 Illinois

Illinois Department of Agriculture. They want everything the USDA wants plus:
- The buyer's license number (Illinois Grain Code, 240 ILCS 40/)
- A statement of whether grain was received for storage or purchase at point of receipt

We do track `transaction_type` (STORAGE vs. PURCHASE) but it's not printed on scale ticket exports currently. Added issue #502.

### 3.4 Nebraska

Nebraska Bureau of Weights and Measures. They are the most annoying. They want:
- Physical signature or a digitally certified signature meeting Nebraska's e-signature statute (Neb. Rev. Stat. § 86-611 through 86-656)
- Our current "user_id as operator badge" approach is probably NOT sufficient here without additional certification
- I emailed their office in February. No response. Следующий шаг — снова написать им.

### 3.5 Kansas

Kansas Department of Agriculture. The Kansas Grain Warehouse Statutes (K.S.A. 34-223 et seq.) require that any warehouse storing grain for others maintain records showing lot-level ownership. This is literally the core feature of SiloLedger so we should be fine here. But the records need to be producible within 24 hours of an agency request. Our current report generation is... not always that fast for big facilities. See performance issue #388.

### 3.6 Minnesota

Minnesota Department of Commerce (not Agriculture, which confused me for an embarrassing amount of time). They have grain dealer licensing requirements under Minn. Stat. § 223. Our users who are grain dealers (as opposed to just farmers storing their own grain) need a license. Again, their problem, but we should probably have a checkbox in onboarding. Not done.

### 3.7 States We Haven't Researched Yet

- Ohio
- Indiana
- South Dakota
- North Dakota
- Missouri

These are all significant grain states and we have users in all of them. I know, I know.

---

## 4. Audit Trail Requirements (General)

This section is about what the audit trail needs to contain regardless of which regulator is looking.

### 4.1 What We Log

Every write operation to the following tables generates an immutable audit record:
- `grain_lots`
- `scale_tickets`
- `silo_assignments`
- `ownership_records`
- `warehouse_receipts`

Each audit record contains: `entity_type`, `entity_id`, `operation` (INSERT/UPDATE — no DELETEs allowed), `changed_by_user_id`, `changed_at` (UTC timestamp, microsecond precision), `before_state` (JSON), `after_state` (JSON), `session_id`, `ip_address`.

We do NOT log SELECT operations. This might be an issue if CFTC or USDA wants to know who looked at something. Haven't gotten a clear answer on whether read-access logging is required. Probably not for most use cases but for warehouse receipt queries... maybe?

### 4.2 Immutability Guarantees

The `grain_audit_log` table has a row-level security policy and a trigger that prevents UPDATE and DELETE. The database user the application runs as (`siloledgr_app`) does NOT have those privileges. A superuser could still delete records but we'd need to be audited ourselves to allow that, and the whole point is we don't allow it.

Additionally — and this was Dmitri's idea, actually a good one — we compute a SHA-256 chain hash over audit records. Each record includes the hash of the previous record. This is not blockchain, please do not call it blockchain, but it does let us detect if anyone has tampered with the log after the fact. Implementation in `audit/chain_verify.go`.

### 4.3 Retention and Archival

| Requirement source | Retention period | Accessible |
|---|---|---|
| USDA/FGIS | 3 years | Immediately |
| CFTC (17 CFR 1.31) | 5 years | 2yr hot, 3yr cold |
| Iowa | 3 years | Immediately |
| Illinois | 5 years | Not specified |
| Nebraska | 7 years | Immediately |
| Kansas | 5 years | Within 24 hours |

We are currently retaining everything for 3 years in hot storage and not archiving at all. This is a problem for Nebraska (7 years) and for CFTC (5 years). Dmitri is going to set up S3 Glacier archival but it's blocked on the IAM permissions discussion from March. See internal thread "re: AWS prod access" from March 14.

---

## 5. Open Issues / Things I'm Worried About

- [ ] Nebraska e-signature gap — need actual legal opinion, not just my reading of the statute
- [ ] FGIS certificate validation is still free-text, this will bite us (#441)
- [ ] Cold storage for CFTC 5-year retention not set up
- [ ] State research incomplete for OH, IN, SD, ND, MO
- [ ] Scale ticket export doesn't include `transaction_type` for Illinois (#502)
- [ ] GrainLot.grade_type should be enum not boolean (pre-v1.3 please)
- [ ] Read-access audit logging — do we need it? nobody knows
- [ ] Kansas 24-hour report generation SLA — performance issues on large facilities (#388)
- [ ] Priya needs to approve this doc before it goes to Henrik
- [ ] Henrik needs to approve before it goes anywhere else

---

## 6. References

- 7 CFR Part 868 — USDA grain standards and scale requirements
- 7 U.S.C. § 241 et seq. — United States Warehouse Act
- 17 CFR 1.31 — CFTC recordkeeping requirements
- Neb. Rev. Stat. § 86-611 through 86-656 — Nebraska Uniform Electronic Transactions Act
- K.S.A. 34-223 et seq. — Kansas Grain Warehouse Statutes
- 240 ILCS 40/ — Illinois Grain Code
- Minn. Stat. § 223 — Minnesota grain dealer licensing

---

*this doc lives in the repo because i got tired of it living in Notion where nobody could find it — rennick*