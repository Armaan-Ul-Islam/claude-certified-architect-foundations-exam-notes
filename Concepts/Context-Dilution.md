---
type: "concept"
domain: "[[Domain-5-Context-Management]]"
tasks:
  - "5.1"
  - "5.4"
  - "4.6"
tags:
  - "llm-basics"
aliases:
  - "Context dilution"
  - "Attention dilution"
  - "Lost in the middle"
  - "Context degradation"
confident: false
---
# Context Dilution: When More Context Makes Claude Worse (Tasks 5.1, 5.4)

> The "lost in the middle" effect: models reliably process information at the beginning and end of long inputs but may omit findings from middle sections

"Context dilution" isn't the guide's term. The guide names three effects of a context that holds too much, each with its own fix:

| Effect                                           | What you see                                                                  | Fix                                                                                                                                                                                                        |
| ------------------------------------------------ | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Attention dilution**: too much in one pass     | Deep feedback on some files, shallow on others, contradictory findings        | Focused passes: one per file, then an integration pass ([[Domain-4-Prompt-Engineering#4.6 Design multi-instance and multi-pass review architectures\|Task 4.6]])                                           |
| **Lost in the middle**: position in a long input | The start and end are used, findings in the middle are dropped                | A key-findings summary first, details under explicit section headers ([[Domain-5-Context-Management#5.1 Manage conversation context to preserve critical information across long interactions\|Task 5.1]]) |
| **Context degradation**: a long session          | Inconsistent answers, "typical patterns" instead of the classes found earlier | Scratchpad files, subagents for verbose exploration, `/compact` ([[Domain-5-Context-Management#5.4 Manage context effectively in large codebase exploration\|Task 5.4]])                                   |

Tool results feed all three: an order lookup returns 40+ fields when 5 matter, so trim each result to the relevant fields before it piles up.

Why it happens: attention is shared across everything in the context ([[Inference-Next-Token-Prediction#^attention-dilution|how attention works]]).

On the exam: a model with a bigger context window is the wrong answer to all three ([[Inference-Next-Token-Prediction#^exam-tip|exam tip]]).

## Related
- [[Task-Decomposition|Decomposition]]: splitting a review into per-file passes
- [[Claude-Technologies-Reference#Claude Code configuration|/compact and the Explore subagent (reference)]]
