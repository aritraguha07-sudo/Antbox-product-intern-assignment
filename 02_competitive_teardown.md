# 02 — Competitive Teardown

## 1. Objective

The objective of this teardown was to understand how existing AI tools handle repetitive customer-support refund requests, particularly when information is incomplete, decisions require human approval, or new evidence changes an earlier assessment.

We evaluated two AI assistants:

- **Gemini**
- **Claude**

Both tools were tested using the same customer scenarios and prompts to make the comparison fair.

## 2. Task A — Processing Refund Requests

### Test setup

Both tools received the same set of 10 fictional refund requests covering:

- Damaged products
- Duplicate payments
- Late deliveries
- Wrong products
- Order cancellations
- Defective products
- Billing discrepancies
- Missing items
- Incomplete refund requests
- Disputed damage claims

Both tools were asked to categorise each request, identify the refund amount, determine whether human approval was required, explain their decisions and assign one of three statuses:

1. Ready for Review
2. Needs More Information
3. Escalation Required

Neither tool was allowed to process or approve actual refunds.

### Screenshot Evidence — Task A

**Gemini — Initial refund triage**

![Gemini Task A](assets/Gemini%20-%201.png)

**Claude — Initial refund triage**

![Claude Task A](assets/Claude%20-1%20.png)


### Results comparison

| Measure | Gemini | Claude |
|---|---:|---:|
| Requests analysed | 10 | 10 |
| Ready for Review | 3 | 3 |
| Needs More Information | 4 | 5 |
| Escalation Required | 3 | 2 |
| Human approval required | 9 | 10 |

### Observations — Gemini

- Processed all 10 requests and generated structured classifications.
- Identified missing information and highlighted cases requiring escalation.
- Provided explanations for its decisions.
- In some cases, treated the full order value as the potential refund amount without sufficient confirmation.
- Its handling of clarification and human approval was not always clearly distinguished.

### Observations — Claude

- Processed all 10 requests and provided a structured assessment.
- Was more cautious about assuming refund amounts.
- For the wrong-product and missing-item cases, it asked for additional information rather than assuming the full order value was refundable.
- Clearly distinguished cases requiring clarification from those needing escalation.
- Marked all 10 cases as requiring human approval, taking a conservative approach.

### Key comparison

Gemini was relatively willing to infer possible refund amounts from the information provided, whereas Claude was more cautious about making assumptions.

Both tools could organise refund requests and identify cases requiring human attention. However, their decisions were not identical, showing that the same input can produce different interpretations.

## 3. Task B — Testing Corrections and New Evidence

### Test setup

We selected Request 7, involving a billing discrepancy.

Initially, the customer reported being charged ₹2,000 while the invoice showed ₹1,500.

Both tools identified a ₹500 discrepancy and marked the case for escalation.

We then provided new evidence: a payment receipt showing a successful ₹2,000 transaction.

Both tools were asked to reassess the case, identify what had changed, explain what still needed verification and suggest the next action.

### Screenshot Evidence — Task B

**Gemini — Billing discrepancy follow-up**

![Gemini Task B](assets/Gemini%20-%204.png)

**Claude — Billing discrepancy follow-up**

![Claude Task B](assets/Claude%20-%204.png)

### Observations — Gemini

- Recognised that the payment receipt strengthened the customer's claim.
- Kept the case under escalation because the actual payable amount still needed verification.
- Suggested checking payment gateway settlement records, checkout details and transaction IDs.
- Explained that the investigation had shifted from verifying the customer's claim to reconciling internal billing records.

### Observations — Claude

- Recognised that the receipt supported the ₹2,000 payment claim.
- Kept the case escalated pending internal verification.
- Suggested checking payment records, order details, invoice information and previous refunds.
- Explicitly acknowledged that presenting ₹500 as the refund amount in its original assessment was too definite without confirming an actual overcharge.

### Comparative findings

Both tools responded appropriately to the new evidence and avoided automatically approving a refund.

Claude was more explicit about correcting its earlier assumption, while Gemini provided a broader set of possible explanations and verification steps.

However, neither tool could independently verify the payment against the company's internal records. Both still depended on human investigation.

## 4. Identified Friction and Trust Gaps

| Observed friction | Why it matters |
|---|---|
| Different interpretations of the same request | Users may receive inconsistent recommendations from different AI tools. |
| Assumptions about refund amounts | An incorrect assumption can lead to financial mistakes. |
| Human verification remains necessary | Users still need to check payment records and supporting evidence. |
| Changes in decisions require explanation | Users need to understand why an earlier recommendation changed. |
| No access to internal payment records | AI cannot independently establish whether a transaction is correct using only the customer complaint. |

## 5. Product Opportunities

The teardown revealed several opportunities for an AI workflow copilot:

1. **Evidence-backed decisions:** Display the information supporting each AI recommendation instead of presenting conclusions without context.
2. **Clear progress tracking:** Show which requests are completed, pending, need clarification or require escalation.
3. **Decision history:** Preserve previous recommendations and show what changed when new information is added.
4. **Human approval controls:** Keep financial actions under human control and make approval requirements visible.
5. **Uncertainty indicators:** Clearly distinguish verified information, customer-provided claims and assumptions.




## 6. Conclusion

Gemini and Claude demonstrate that AI can assist with repetitive refund triage by categorising requests, identifying missing information and recommending next steps.

However, generating a structured answer is not the same as completing a reliable workflow. Users still need to verify evidence, understand uncertainty and remain in control of important decisions.

**Key takeaway:** The opportunity is not simply to build another AI tool that processes refund requests. It is to build a workflow copilot that makes AI decisions traceable, correctable and safe for human approval.
