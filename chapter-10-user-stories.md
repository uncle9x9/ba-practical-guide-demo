# Chapter 10 | Willow & Tide Returns and Exchanges: User Stories and Acceptance Criteria
[繁體中文](./chapter-10-user-stories.zh-Hant.md)

> **Fictional training demonstration, not real-company policy.** This document uses [README.md](./README.md) as its baseline. The original case and Exercise Pack mentioned in the README have not been independently verified, and no formal BRD exists. Demonstration assumptions and rules that require confirmation are not approved requirements.
>
> Chapter 11 validation draft: [chapter-11-validation-uat.md](./chapter-11-validation-uat.md).

The following demonstrates how to write User Stories and Acceptance Criteria. The README identifies this case as fictional training material; the case and Exercise Pack mentioned therein have not been independently verified. The following does not represent real-company policy.

**Labels:** "[README Basis]" is explicitly documented in the draft; "[Demonstration Assumption]" is a temporary system or record design made to make validation scenarios concrete and is not a confirmed rule.

## User Story 1: Create an Application for Human Evaluation

**User Story**  
As a returns or exchanges applicant, I need to submit a request for a single brand and a single order, so that subsequent personnel can evaluate it according to the conditions listed in the draft.

### Acceptance Criteria

**AC1.1**

- **Given** the applicant starts a return or exchange request,
- **When** the application record is created,
- **Then** the record includes one brand, one order, and the application type (return or exchange).

**Basis:** [README Basis] The draft process requires the collection of one-brand, one-order data and the application type.  
**Assumption:** The system stores these three items as fields; field names and validation methods have not been defined.

**AC1.2**

- **Given** the application has been created,
- **When** personnel conduct the eligibility assessment,
- **Then** the assessment screen presents the conditions listed in the draft: within 14 calendar days after delivery, the item has not been used and retains its original tags, and it is not final-sale.

**Basis:** [README Basis] These are the Policy v0.3 conditions in the draft, and eligibility assessment is handled by personnel.  
**Assumption:** The screen can display the conditions for personnel reference; this does not mean the draft policy has been verified or that the system will automatically approve or reject the application.

**AC1.3**

- **Given** application information is insufficient or eligibility is unclear,
- **When** personnel review the application,
- **Then** the application remains pending human processing and is not automatically assigned a rejection outcome.

**Basis:** [README Basis] Unclear cases are referred to human review; the draft explicitly states that an outcome of rejection must not be inferred from ineligibility or unclear information.  
**Assumption:** The demonstration system uses a "Pending Human Processing" status; the actual status name has not yet been determined.

## User Story 2: Handle Return Inspection and Refund Decisions

**User Story**  
As an operations employee in the returns process, I need to follow known restrictions on inspection and release and preserve Finance's authority over the refund decision, to avoid the system making decisions for processes that have not been confirmed.

### Acceptance Criteria

**AC2.1**

- **Given** the return has not completed warehouse inspection,
- **When** someone attempts to execute release,
- **Then** the system does not permit the release and indicates that inspection has not been completed.

**Basis:** [README Basis] Warehouse inspection must occur before release.  
**Assumption:** The system can recognize the "Inspection Completed" status and block an operation that does not meet the requirement; the method of recording the status has not been determined.

**AC2.2**

- **Given** the refund decision has not been recorded,
- **When** the returns process displays the refund decision status,
- **Then** it displays that Finance is responsible for the decision and does not allow the system to automatically populate a refund decision.

**Basis:** [README Basis] Finance is responsible for the refund decision.  
**Assumption:** The demonstration interface displays the decision owner and a not-yet-decided status; Finance's actual permissions, record format, and subsequent process are to be confirmed.

**AC2.3**

- **Given** the inspection, release, and refund decision statuses may differ,
- **When** the system displays or updates these statuses,
- **Then** it does not set a refund decision dependency relative to inspection or release on its own.

**Basis:** [README Basis] The timing of the Finance decision relative to inspection and release has not yet been confirmed.  
**Assumption:** The demonstration process does not add unconfirmed automatic sequencing or blocking rules.

## User Story 3: Handle Exchange Inventory Information

**User Story**  
As an exchange applicant, I need to know that an inventory query result is only a current snapshot, so that I do not mistake displayed availability for an item that has been reserved.

### Acceptance Criteria

**AC3.1**

- **Given** an exchange application is checking inventory,
- **When** the system obtains an inventory snapshot,
- **Then** it presents the result as an inventory snapshot and does not mark it as reserved or guaranteed for exchange.

**Basis:** [README Basis] The draft explicitly states that a snapshot is not a reservation and that displayed availability does not guarantee availability.  
**Assumption:** The interface includes clear explanatory text; the exact wording of the explanation has not been confirmed.

**AC3.2**

- **Given** the snapshot shows inventory,
- **When** the system presents the query result,
- **Then** it also explains that availability is not guaranteed and routes subsequent steps to human processing instead of automatically confirming the exchange.

**Basis:** [README Basis] Availability still does not guarantee fulfillment, and the subsequent exchange confirmation process has not been determined.  
**Assumption:** "Route to human processing" is represented by a pending status; the responsible role and notification method have not been confirmed.

**AC3.3**

- **Given** the snapshot shows no inventory,
- **When** the system presents the query result,
- **Then** it does not independently select an alternative and leaves subsequent handling for human confirmation.

**Basis:** [README Basis] The fallback when no inventory is available has not been decided.  
**Assumption:** The demonstration process does not automatically cancel the application, change the item, or convert the request to a refund.

## Exception Scenarios

- **Delivery date, item condition, tags, or final-sale information cannot be confirmed:** Refer it to human review; do not infer approval or rejection. **[README Basis]**
- **The inventory snapshot shows availability, but actual availability is unclear:** Do not treat the snapshot as a reservation and do not confirm the exchange. **[README Basis]**
- **The inventory snapshot shows no availability:** The fallback has not been decided; do not independently choose a disposition. **[README Basis]**
- **Records required for the refund process, release, or human review are incomplete:** Preserve the undecided status first; do not infer deadlines, approvers, or status sequencing. **[Demonstration Assumption; handling method to be confirmed]**

## Open Questions

1. Has the scope and wording of Policy v0.3 been confirmed? How should the start and end dates for "within 14 calendar days after delivery" be calculated?
2. Who is responsible for the preliminary eligibility assessment? Who approves exceptions? How is delivery date, unused item condition, original tags, and final-sale status proven?
3. What is the exact meaning of "release" in this process, and who performs it and how is the handoff carried out?
4. What is the relative timing of inspection completion, release, and the Finance refund decision? The current draft **does not define** its dependencies or sequence.
5. What is the source and update frequency of the inventory snapshot? Is there a reservation or hold? If so, what are the rules and time limits?
6. What is the exchange fallback when no inventory is available, the exchange confirmation process, and the responsible role?
7. What are the refund method, amount rules, timing, shipping-cost responsibility, and refund-related notifications?
8. What audit records, notifications, and escalation paths are required for applications, inspections, and Finance decisions?
