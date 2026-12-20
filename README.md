# Willow & Tide returns/exchanges — BA/SA review draft
[繁體中文](./README.zh-Hant.md) · [Chapter 10: User Stories / AC](./chapter-10-user-stories.md) · [Chapter 11: Validation / UAT](./chapter-11-validation-uat.md)

> **Fictional training case only. This is not a real company policy.** This draft uses only the supplied case facts and does not resolve open policy or process decisions. The cited source materials have not been independently reviewed; see the source hints below for human verification.

## Proposed flow

```mermaid
flowchart TD
    A([Customer starts request]) --> B[Capture one-brand, one-order details<br/>Request type: return or exchange]
    B --> C[Human review of eligibility<br/>Policy v0.3: within 14 calendar days of delivery;<br/>unused with original tags; final-sale excluded]
    C --> D{Eligible under stated criteria?}

    D -- No / unclear --> E[Human review and disposition<br/>Handling and customer communication: open]
    D -- Yes --> F{Request type?}

    F -- Return --> R[Return handling<br/>Inspection and refund-decision ordering: open]
    R --> G[Warehouse inspection<br/>Must occur before release]
    G --> I[Release step<br/>Meaning and handoff: verify]
    R --> H[Finance owns refund decision<br/>Timing relative to inspection/release: verify]
    H --> Q[Refund process and rules: open]

    F -- Exchange --> J[Check stock snapshot]
    J --> K[Snapshot is not a reservation]
    K --> L{Stock shown?}
    L -- Yes --> M[Availability is not guaranteed<br/>Hold duration and reservation process: open]
    L -- No --> N[Out-of-stock fallback: open]
    M --> O[Human review / next step<br/>Exchange confirmation process: open]
    N --> O

    E --> P([Unresolved cases stay with human reviewers])
    I --> P
    Q --> P
    O --> P
```

## BA/SA evidence and review checklist

### Evidence to verify

- [ ] Check the policy wording and scope against **Willow & Tide Case Study, pp. 1–4**.
- [ ] Review **Exercise Pack T1-L12, T1-L26–36, T3-L01, T3-L16–21, and T3-L29**.
- [ ] Confirm the constraints separately: warehouse inspection must precede release, and Finance owns refund decisions. Verify the handoff and relative ordering; the Finance decision's timing relative to inspection and release remains open.
- [ ] Clarify what “release” means in this workflow and what evidence records inspection and Finance’s decision.

### Unresolved decisions / questions

- [ ] Who makes the initial eligibility decision, and who approves exceptions?
- [ ] How are delivery date, unused condition, original tags, and final-sale status evidenced?
- [ ] What is the stock snapshot’s source and freshness? Is there a reservation or hold, and for how long?
- [ ] What should happen when exchange stock is unavailable?
- [ ] Who pays shipping, and what are the refund timing, method, and rules?
- [ ] What customer notifications, audit records, and escalation paths are required?
- [ ] What is the process for an ineligible or unclear request? Do not infer a denial or other outcome from this draft.

Eligibility and availability are separate checks. A stock snapshot does not reserve inventory. The diagram does not assign decision-making authority to AI or the portal; unresolved cases and decisions require human review.
