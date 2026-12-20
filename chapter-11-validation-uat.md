# Chapter 11 | Requirements Validation & UAT Demonstration Draft
[繁體中文](./chapter-11-validation-uat.zh-Hant.md)

> **Fictional training example, not real company policy.** This document uses [README.md](./README.md) and [Chapter 10 User Stories / AC](./chapter-10-user-stories.md) as inputs. The original case and Exercise Pack mentioned in the README have not been independently verified; there is no formal BRD. Demonstration assumptions and rules awaiting confirmation are not approved requirements. **UAT-01 through UAT-10 have not been executed; no test has passed and no one has signed off.**

**Basis and limitations:** This draft uses [README.md](./README.md) and the three Story / ACs generated in the preceding chapter. The README describes a fictional training case; the case and Exercise Pack have not been independently verified. No formal BRD, original case or actual system specification was supplied. The following is not a verified source, formal requirement, system test result, sign-off or real company policy.

**Labels:** “README basis” means content explicit in the draft; “demonstration assumption” means temporary system behaviour or recording used for the exercise and still requiring confirmation. **All cases are unexecuted.**

## 1) Gaps, contradictions and untestable items for BA, SA and QA

| Topic | BA to confirm | SA to confirm | QA to confirm | Current impact |
|---|---|---|---|---|
| Policy v0.3 applicability | How are the 14 calendar days counted; are boundaries inclusive; have the conditions been approved? | Sources and fallback values for delivery date, item condition, tags and final-sale status | Boundary-date tests with definite pass/fail outcomes cannot yet be designed | README lists conditions only; the source is unverified and boundary cases await decision |
| Eligibility and exceptions | Who assesses eligibility and approves exceptions? How are ineligible and unclear cases handled respectively? | How are roles, statuses and human-review records represented? | Expected outcomes for missing data, unmet conditions and disputed conditions | README directs unclear cases to human review but does not define a rejection disposition |
| Application scope | Actual one-brand, one-order restriction; whether nonconforming requests are rejected, split or handled otherwise | How multi-brand / multi-order data is entered or validated | No pass criteria can be fixed for multi-brand / multi-order input | The draft describes the scope; input validation is a demonstration assumption, not confirmed |
| Inspection, release and Finance | Business meaning and handoff for “release”; relationship between refund decisions and other steps | How inspection and Finance decisions are recorded; any status dependencies | Only “inspection precedes release” can be checked; other ordering cannot be determined | README states inspection precedes release and Finance owns refunds; other timing is unresolved |
| Inventory snapshot and reservation | Source and freshness of snapshot; whether reservation / hold exists, its duration and exchange-confirmation process | How snapshot is shown and what data supports availability decisions | Cannot test reservation or freshness rules; do not treat snapshot as reservation | README says snapshot is not a reservation; stock is not guaranteed and the no-stock fallback is unresolved |
| UAT execution conditions | Test data and UAT scope | Test environment, available functions and operator roles | Test accounts, data, defect records and pass criteria | No formal BRD, system, environment or executable setup supplied; this table is a draft only |

## 2) UAT test cases

> “Expected results” are proposed observation points. Items marked as awaiting confirmation must not be used to infer a system pass or failure.

| ID | Related Story / AC | Preconditions | Steps | Expected result | Basis / assumption | Status |
|---|---|---|---|---|---|---|
| UAT-01 | Story 1 / AC1.1 | A test applicant can create requests; one brand, one order and request-type data exist | Create a return request, then an exchange request; examine both records | Each record shows one brand, one order and the correct request type | **README basis:** Collect one-brand, one-order data and type. **Demonstration assumption:** The system only records these fields | Not executed |
| UAT-02 | Story 1 / AC1.2 | A request was delivered seven calendar days ago; test data indicates an unused item with original tags, not final-sale | Open the eligibility assessment screen | Show the three draft conditions and the 14-day condition for human assessment; do not automatically approve because data fits | **README basis:** Conditions and human eligibility assessment. **Demonstration assumption:** The system displays fields only, not validate the policy's authenticity | Not executed |
| UAT-03 | Story 1 / AC1.3 | The request lacks a delivery date or the item condition is unclear | Staff open and assess the request | Show insufficient information / pending human processing; do not automatically infer approval or rejection | **README basis:** Unclear cases go to human review; rejection is not inferred. **Demonstration assumption:** The system has a pending status | Not executed |
| UAT-04 | Story 1 / AC1.1; scope awaiting confirmation | Input involves multiple brands or orders | Try to create a request and observe how the system handles it | **Expected result awaits BA / SA confirmation:** README does not say whether to reject, split or save; no one outcome may be assumed correct | **README basis:** The process describes one-brand, one-order. **Demonstration assumption:** Input validation is undecided | Not executed (rule awaiting confirmation) |
| UAT-05 | Story 2 / AC2.1 | Return case has no completed warehouse inspection | Attempt release | Release is not permitted before inspection completes; indicate that inspection is incomplete | **README basis:** Inspection precedes release. **Demonstration assumption:** The system can block the operation and show the reason | Not executed |
| UAT-06 | Story 2 / AC2.2, AC2.3 | Inspection, release and refund decision states for a return case can be viewed | View refund decision authority and workflow states; try to determine their relationship with inspection and release | Clearly identify Finance as responsible for refund decisions; do not infer the relative ordering of refund decisions and inspection or release from this scenario | **README basis:** Finance owns refund decisions, but relative timing is unresolved. **Demonstration assumption:** The screen can display authority | Not executed |
| UAT-07 | Story 3 / AC3.1, AC3.2 | An exchange case's snapshot shows stock | Query and view the result and subsequent status | The result is not marked as reserved or guaranteed for fulfilment; the exchange is not automatically confirmed | **README basis:** A snapshot is not a reservation, stock is not guaranteed and the confirmation process is unresolved. **Demonstration assumption:** Show a pending-human-processing status | Not executed |
| UAT-08 | Story 3 / AC3.1, AC3.2; freshness awaiting confirmation | Test data supplies a snapshot marked stale | Use that snapshot to inspect the exchange result | Do not show the snapshot as a reservation or guaranteed fulfilment; how stale data is flagged and whether it blocks later processing **await confirmation** | **README basis:** A snapshot does not guarantee fulfilment. **Demonstration assumption:** Test data can mark a snapshot stale; freshness rules are not defined | Not executed (rule awaiting confirmation) |
| UAT-09 | Story 3 / AC3.3 | An exchange case's snapshot shows no stock | Query and view the system's subsequent handling | Do not automatically cancel, change to a refund or choose another stockout fallback; later handling awaits confirmation | **README basis:** The stockout fallback is unresolved. **Demonstration assumption:** The system does not automatically choose a disposition | Not executed |
| UAT-10 | Story 1 / AC1.2; date boundary awaiting confirmation | Test delivery date falls on the “14th calendar day” boundary | Perform eligibility assessment and record the screen result | **Do not infer that either result is compliant or non-compliant.** Confirm boundary calculation first, then decide a testable expected result | **README basis:** Within 14 calendar days is mentioned. **Awaiting confirmation:** Calculation and whether the boundary day is inclusive | Not executed (rule awaiting confirmation) |

## 3) Requirements traceability summary

| Requirement / source | Related Story / AC | UAT coverage | Not covered or awaiting confirmation |
|---|---|---|---|
| Collect one brand, one order and request type | Story 1 / AC1.1 | UAT-01, UAT-04 | Handling of multiple brands / orders is undecided |
| Policy v0.3 eligibility conditions and human assessment | Story 1 / AC1.2, AC1.3 | UAT-02, UAT-03, UAT-10 | Formal policy source, evidence, boundary calculation and decision roles unconfirmed |
| Warehouse inspection must precede release | Story 2 / AC2.1 | UAT-05 | Definition, handoff and recordkeeping for “release” unconfirmed |
| Finance owns refund decisions | Story 2 / AC2.2, AC2.3 | UAT-06 | Timing, refund method, rules and schedule unresolved; refund amount or outcome not tested |
| Snapshot is not a reservation; stock is not guaranteed | Story 3 / AC3.1, AC3.2 | UAT-07, UAT-08 | Snapshot source and freshness, reservation / hold rules unresolved |
| Handling when no stock is available | Story 3 / AC3.3 | UAT-09 | Fallback and exchange confirmation process unresolved |
| Notifications, audit records, shipping and escalation | Not defined in these stories | None | README lists them as open; no traceable AC or determinable UAT case yet |

## 4) Peer review checklist

- [ ] Can each acceptance criterion be traced to explicit README content, or is it clearly marked as a demonstration assumption?
- [ ] Does the draft avoid presenting fictional training material as a formal BRD, verified case, real company policy or approved requirement?
- [ ] Are “unresolved” and “ineligible / rejected” separated, without deciding for the human reviewer?
- [ ] Does it avoid describing an inventory snapshot as a reservation or guaranteed fulfilment?
- [ ] Has it avoided deciding the 14-day boundary, approver, release definition, refund decision timing or refund rules on its own?
- [ ] Does each determinable case have sufficient preconditions and observable results? Are cases awaiting confirmation clearly marked?
- [ ] Are test data, roles, environment and defect-recording methods to be confirmed separately rather than assumed here?
- [ ] Are all cases still marked “not executed”, without implying any test passed or anyone signed off?
