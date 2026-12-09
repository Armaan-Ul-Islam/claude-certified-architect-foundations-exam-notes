---
type: "domain"
number: 5
weight: 15
aliases:
  - "Domain 5"
  - "Context Management & Reliability"
---
# Domain 5: Context Management & Reliability

**15% of the exam.** A primary domain in [[Scenario-1-Customer-Support|Scenario 1]], [[Scenario-2-Code-Generation|Scenario 2]], [[Scenario-3-Multi-Agent-Research|Scenario 3]], [[Scenario-6-Structured-Extraction|Scenario 6]].

## 5.1 Manage conversation context to preserve critical information across long interactions
- [[Agentic-Loop-Message-Cycle|Agentic Loop: The Message Cycle]]
- [[Claude-API-Accessing-Claude#Multi-Turn Conversations|Multi-Turn Conversations (Claude API course)]]: the API keeps no memory, so every request resends the whole history
- [[Inference-Next-Token-Prediction#^attention-dilution|Why long inputs get uneven attention (background)]]
- [[Context-Dilution|Context Dilution]]: lost in the middle, and trimming tool results

## 5.2 Design effective escalation and ambiguity resolution patterns
- [[Confidence-Calibration#^exam-tip|Confidence Calibration & Human Review]]: self-reported confidence is no escalation signal

## 5.3 Implement error propagation strategies across multi-agent systems
- *No notes yet.*

## 5.4 Manage context effectively in large codebase exploration
- [[Grep]]
- [[Claude-Technologies-Reference#Claude Code configuration|Explore subagent and /compact (reference)]]
- [[Context-Dilution|Context Dilution]]: context degradation in a long session

## 5.5 Design human review workflows and confidence calibration
- [[Confidence-Calibration|Confidence Calibration & Human Review]]: calibrated scores, stratified sampling
- [[JSON-Schema-for-Structured-Extraction|JSON Schema for Structured Extraction]]

## 5.6 Preserve information provenance and handle uncertainty in multi-source synthesis
- [[Preserving-Attribution|Passing Information Between Agents & Preserving Attribution]]
- [[Claude-API-Features-of-Claude#Citations|Citations (Claude API course)]]: the API ties each claim to its document, page and cited text
