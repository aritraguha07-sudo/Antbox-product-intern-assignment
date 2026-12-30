# 05 — Metrics and Experiment

## 1. North Star Metric

**Verified Resolution Rate**

The percentage of submitted refund requests that reach a valid, human-reviewed resolution with the required supporting information recorded.

Formula:

Verified Resolution Rate = (Verified and resolved requests / Total submitted requests) × 100

This metric focuses on reliable outcomes rather than simply counting AI-generated recommendations.

## 2. Activation Metric

**First Verified Review Rate**

Percentage of newly onboarded users who successfully submit a refund request, inspect its supporting information and complete their first human review within their first session.

Target: At least 70% of new users complete their first verified review within 2 minutes of onboarding.

## 3. Retention Metric

**Week 3 Retained Team Rate**

Percentage of teams that remain active during Week 3 and complete at least one verified refund review during that week.

Initial target: At least 40% of activated teams remain active in Week 3.

## 4. AI Guardrail Metrics

### Guardrail 1: Unsupported Recommendation Rate

Percentage of AI recommendations containing unsupported refund amounts or claims that cannot be traced to available evidence.

Target: Below 2%.

### Guardrail 2: Unapproved Action Rate

Percentage of consequential financial actions executed without the required human approval.

Target: 0%.

## 5. Shadow Mode to Assisted Review Experiment

### Objective

Determine whether TrustTrack AI can produce sufficiently reliable recommendations before allowing support teams to use those recommendations in an assisted review workflow.

### Stage 1: Shadow Mode

Duration: 1 week.

- AI analyses refund requests without making decisions or executing actions.
- Human reviewers independently assess the same cases.
- AI recommendations are compared against human assessments.
- Unsupported claims, incorrect amounts and missing information are recorded.

### Stage 2: Assisted Review

Duration: 2 weeks, if the entry criteria are met.

- AI recommendations become visible to support reviewers.
- Human reviewers retain approval authority.
- Corrections and disagreements are recorded.
- Workflow completion and user feedback are monitored.

### Ship-or-Kill Rule

**Move to Assisted Review only if:**

- At least 95% of recommendations contain no unsupported factual claims.
- At least 90% of required information is correctly identified.
- No consequential action is executed without human approval.
- Reviewers can access the evidence supporting each recommendation.

**Continue Shadow Mode** if the thresholds are not met.

**Pause the experiment and investigate** if an unapproved financial action occurs or repeated unsupported refund recommendations are detected.

### Final Decision

The product should move towards greater automation only when evidence quality, recommendation reliability and human control have been demonstrated.

Trust should be measured through reliable workflow outcomes, not AI confidence alone.
