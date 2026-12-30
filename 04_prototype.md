# 04 — TrustTrack AI Prototype

## 1. Prototype Overview

**Product:** TrustTrack AI

**Prototype platform:** Lovable

**Prototype link:** https://trusttrail-review-copilot.lovable.app/

TrustTrack AI is an AI workflow copilot designed to help customer support teams review refund requests through evidence-backed recommendations, workflow visibility and human approval.

## 2. Core User Workflow

The prototype demonstrates the following workflow:

1. A support team member opens the dashboard and views refund requests.
2. The user selects a refund request to inspect its details.
3. The AI recommendation and available supporting information are displayed.
4. The user identifies missing information or conflicting evidence.
5. The request is sent for human review.
6. The reviewer can make a decision and view the decision history.

## 3. Key Prototype Screens

### Dashboard

Displays refund requests, their statuses and the number of cases requiring attention.

### AI Analysis

Displays customer complaints, extracted information and AI-generated recommendations.

### Decision History

Shows previous recommendations and changes made after receiving new information.

### Human Review

Allows the reviewer to inspect a case and make an explicit decision.

## 4. Demonstration Scenarios

**Scenario 1: Damaged product**

A customer requests a refund of ₹2,499. The reviewer can inspect the complaint and review the available evidence before making a decision.

**Scenario 2: Missing information**

A customer requests a refund without providing an order ID or amount. The system highlights the missing information instead of inventing a refund amount.

**Scenario 3: Billing discrepancy**

A customer reports a ₹2,000 payment against a ₹1,500 invoice. The system identifies the discrepancy and requires further verification.

## 5. Design Principles

- Evidence should support AI recommendations.
- Uncertainty should be visible.
- Previous decisions should remain traceable.
- Consequential actions require human approval.
- Incomplete work should not be reported as completed.

## 6. Prototype Limitations

The current prototype uses demonstration data and simulated AI outputs where applicable. It does not connect to live payment systems or independently process refunds.

Image verification and external return-policy retrieval are proposed product capabilities and should not be represented as fully implemented unless actually connected and tested.

## 7. Intended Outcome

The prototype demonstrates how a review-first AI workflow can help support teams understand recommendations, identify uncertainty and maintain control over refund decisions.

## Prototype Screenshots

### Dashboard
![TrustTrack AI Dashboard](assets/Dashboard.png)

### Refund Requests
![Refund Requests](assets/Refund%20Requests.png)

### Decision History
![Decision History](assets/Decision%20history.png)
