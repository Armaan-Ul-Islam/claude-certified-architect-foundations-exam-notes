---
type: "concept"
domain: "[[Domain-5-Context-Management]]"
tasks:
  - "5.5"
  - "5.2"
tags:
  - "api"
aliases:
  - "Calibrated confidence"
  - "Confidence calibration"
  - "Stratified sampling"
  - "Stratified random sampling"
  - "Human review routing"
confident: false
---
# Confidence Calibration & Human Review (Task 5.5)

> Field-level confidence scores calibrated using labeled validation sets for routing review attention

Reviewers can't check every extraction, so a confidence score decides which ones they see. The score only helps once it is calibrated.

- **Calibrated confidence:** the score matches reality. Of the fields scored 90%, about 90% are right. A model's raw self-reported score isn't calibrated: it can be confidently wrong.
- **How to calibrate:** run a labeled validation set (documents whose right answers are known), compare each score with the real accuracy, and set the review threshold from that. Score each field, not the whole document.
- **Stratified random sampling:** split the high-confidence extractions into groups (strata) by document type and field, and review a random sample from each. It measures the error rate that automation would hide and catches new error patterns. A plain random sample would mostly draw the commonest document type.
- **Aggregate accuracy hides weak spots:** 97% overall can hide 99% on invoices and 70% on handwritten receipts. Check accuracy per document type and field before reducing human review.

| Extraction | Goes to |
|---|---|
| Low confidence, or an ambiguous or contradictory source | Human review |
| High confidence | Automation, with a stratified sample still reviewed |

> [!tip] Exam tip
> Confidence scores are right for routing **extractions**, once calibrated on labeled data. They are the wrong answer for deciding when a support agent **escalates**: self-reported confidence and sentiment don't track case complexity ([[Domain-5-Context-Management#5.2 Design effective escalation and ambiguity resolution patterns|Task 5.2]]). There the fix is explicit escalation criteria with few-shot examples.

^exam-tip

## Related
- [[JSON-Schema-for-Structured-Extraction|JSON Schema for Structured Extraction]]
- [[Scenario-6-Structured-Extraction|Scenario 6]]: where human review routing shows up
