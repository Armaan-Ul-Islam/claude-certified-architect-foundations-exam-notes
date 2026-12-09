---
type: "domain"
number: 4
weight: 20
aliases:
  - "Domain 4"
  - "Prompt Engineering & Structured Output"
---
# Domain 4: Prompt Engineering & Structured Output

**20% of the exam.** A primary domain in [[Scenario-5-Claude-Code-in-CI|Scenario 5]], [[Scenario-6-Structured-Extraction|Scenario 6]].

## 4.1 Design prompts with explicit criteria to improve precision and reduce false positives
- [[Claude-API-Prompt-Evaluation-and-Engineering#Prompt Engineering|Prompt Engineering (Claude API course)]]: clear, direct and specific prompts

## 4.2 Apply few-shot prompting to improve output consistency and quality
- *No notes yet.*

## 4.3 Enforce structured output using tool use and JSON schemas
- [[JSON-Schema-for-Structured-Extraction|JSON Schema for Structured Extraction]]
- [[Tool-Choice|Tool Choice]]
- [[Claude-Technologies-Reference#Request fields|tools and tool_choice request fields (reference)]]

## 4.4 Implement validation, retry, and feedback loops for extraction quality
- [[JSON-Schema-for-Structured-Extraction|JSON Schema for Structured Extraction]]
- [[Claude-API-Agents-and-Workflows#Evaluator-optimizer|Evaluator-optimizer (Claude API course)]]: the grader's feedback goes into the next attempt

## 4.5 Design efficient batch processing strategies
- [[Message-Batches-API|Message Batches API]]
- [[Claude-Technologies-Reference#Message Batches API ★|Message Batches API facts (reference)]]
- [[Claude-API-RAG#Chunking|Chunking (Claude API course)]]: splitting a document too big for the context

## 4.6 Design multi-instance and multi-pass review architectures
- [[Claude-API-Features-of-Claude#Extended thinking|Extended thinking (Claude API course)]]: no substitute for an independent review instance
- [[Inference-Next-Token-Prediction#^exam-tip|Attention dilution (background)]]: per-file passes plus an integration pass
- [[Context-Dilution|Context Dilution]]: attention dilution next to its two neighbours
- [[Claude-API-Agents-and-Workflows#Evaluator-optimizer|Evaluator-optimizer (Claude API course)]]: a separate grader call, not self-review
