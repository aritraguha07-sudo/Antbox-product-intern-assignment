# 01 — User Research

## 1. Research Objective

The objective of this research was to understand why people lose trust in AI tools while using them for repetitive tasks, professional workflows and decision-making.

The research focused on AI accuracy, verification, transparency, incomplete work and human oversight.

## 2. Research Methodology

- Method: Qualitative research through professional perspectives and interview responses.
- Participants: Professionals from Product & Revenue Operations, CRO & Experimentation, and Trustworthy Generative AI.
- Focus areas: AI usage, common mistakes, verification practices, trust factors and possible improvements.

**Research limitation:** P1 and P3 provided direct responses. P2's contribution is based on publicly available professional information and LinkedIn content; an interview response was not received. P2's inferred perspective is therefore treated as supplementary context, not primary interview evidence.

## 3. Participant Profiles

### P1 — Product & Revenue Operations Professional

Formerly associated with Pibit.ai. Experienced in using AI for KPI tracking, market research, reporting, CRM analysis, prospecting and repetitive operational workflows.

### P2 — Senior CRO & Experimentation Manager

Has over six years of experience managing conversion optimisation and experimentation across 100+ D2C and e-commerce brands. Her professional work includes experimentation roadmaps, A/B testing, behavioural research, analytics and statistical validation.

*Source: Public professional profile and LinkedIn content. No direct interview response received.*

### P3 — Senior Research Scientist (Trustworthy and Secure Generative AI)

Holds a PhD in Machine Learning and has over ten years of experience across applied research and production systems. Specialises in agentic AI, LLM security, explainability, NLP and evaluation of generative AI systems.

## 4. Research Findings

### P1 — Product & Revenue Operations

**AI usage:**

Uses AI for KPI tracking, market research, detailed reporting, business model analysis, CRM analysis, prospecting and repetitive operational workflows.

**Key findings:**

- Incorrect and misleading AI results are common.
- AI agents may claim that work is complete even when only part of the task has been performed.
- Monitoring tool usage and tracking each step are important for identifying mistakes.
- Automation should be introduced gradually after understanding and testing the process.

**Real example:**

The participant described an instance where an AI agent was asked to find employee counts for a list of companies in a Google Sheet. It processed only one or two entries but reported the task as completed. The same issue occurred again after correction.

**Verbatim quotes:**

> "Misleading or incorrect results are very common."

> "It's very important to verify every step."

> "There is no trusting on the AI tool you always have to monitor it."

> "Never try to automate everything in a day."

### P3 — Senior Research Scientist

**AI usage:**

Uses AI assistants for coding through an IDE and for summarising and querying large documents.

**Key findings:**

- AI systems can sound convincing even when their answers contain significant errors.
- Incorrect AI behaviour can have substantial financial consequences.
- Carefully reading explanations and verifying references are important.
- Unapproved actions and excessive access permissions reduce trust.
- Better evaluation metrics, telemetry and logging can improve reliability.

**Real example:**

The participant described a caching issue that could have saved approximately $40,000 in token costs if it had been identified earlier.

**Verbatim quotes:**

> "The illusion of correctness by sounding smart."

> "Unapproved actions are a major red flag."

> "Trust but verify."

### P2 — CRO & Experimentation: Supplementary Public-Profile Observation

Based on her publicly available professional information, her work involves:

- Experimentation roadmaps and hypothesis development.
- A/B testing and conversion optimisation.
- Analysing customer behaviour through session recordings and user research.
- Statistical validation, including sample sizing and significance.
- Identifying validity threats such as seasonality, novelty effects and sample ratio mismatch.

**Potential research implications:**

- AI-generated recommendations need to be checked against actual customer behaviour.
- Recommendations should be supported by reliable data and valid experimentation.
- Statistical context and uncertainty should be visible.
- AI should support professional judgement rather than replace it.

These are research directions inferred from her professional work, not confirmed personal experiences or interview quotations.

## 5. Cross-Participant Insights

| Research theme | Supporting perspective |
|---|---|
| AI can produce convincing but incorrect outputs | P1, P3 |
| AI completion claims need verification | P1 |
| Evidence and references matter | P1, P3 |
| Unapproved actions create trust concerns | P3 |
| AI recommendations need reliable data and validation | P2 public professional context |
| Monitoring and visibility are important | P1, P3 |

## 6. Assumptions Challenged

| Initial assumption | What the research suggests |
|---|---|
| A confident AI response indicates a reliable result. | AI can sound convincing while making mistakes. |
| Automating a task means the task is completed. | AI may report completion even when parts of the workflow remain unfinished. |

## 7. Key Pain Points Identified

1. **False completion:** AI can report successful completion despite missing steps.
2. **Overconfidence:** Convincing explanations can hide incorrect information.
3. **Verification burden:** Users have to independently inspect outputs, evidence and references.
4. **Lack of visibility:** Users need to understand what the AI actually did.
5. **Uncontrolled actions:** AI should not perform consequential actions without permission.

## 8. Product Opportunities for TrustTrack AI

The research suggests five opportunities:

1. **Evidence-backed recommendations:** Show the information supporting each AI recommendation.
2. **Progress visibility:** Clearly distinguish completed, pending and failed workflow steps.
3. **Decision history:** Preserve earlier recommendations and show what changes when new evidence arrives.
4. **Human approval:** Require explicit approval before consequential actions.
5. **Uncertainty handling:** Request clarification or escalate cases instead of inventing missing information.

## 9. Research Conclusion

The research indicates that the challenge with AI-assisted workflows is not simply generating an answer or recommendation. Users also need to establish whether the result is accurate, whether the task was actually completed and whether the AI acted within the permissions given to it.

These findings informed the direction of TrustTrack AI: a review-first workflow copilot focused on evidence, visibility, traceability and human control.

## 10. How Research Shaped My Product Decisions
One important learning from this research was that AI trust is not determined by how confidently a tool presents its answers. It depends on whether users can verify the information, understand the actions performed and identify what remains uncertain.
This influenced three decisions in TrustTrack AI:
- I chose an evidence-first approach so recommendations are supported by available information rather than generated from customer claims alone.
- I introduced visible workflow progress and decision history so users can identify incomplete work and understand changes in AI recommendations.
- I retained human approval for consequential decisions rather than allowing AI to independently execute them.

My design approach is therefore to use AI for initial analysis and verification, while keeping users in control when evidence is insufficient or a decision carries financial consequences.
