---
type: "concept"
domain: "[[Domain-1-Agentic-Architecture]]"
tasks:
  - "1.3"
tags:
  - "agent-sdk"
aliases:
  - "Synthesis Subagent & Passing Context to Subagents"
  - "Synthesis subagent"
confident: false
---
# Synthesis Subagent & Passing Context to Subagents (Task 1.3)

> Including complete findings from prior agents directly in the subagent's prompt (e.g., passing web search results and document analysis outputs to the synthesis subagent)

Here, **synthesis** means *combining several sources into one coherent result*. The **synthesis subagent** is the agent that takes everyone else's findings and merges them into one result.

The quote comes from the guide's multi-agent research system ([[Scenario-3-Multi-Agent-Research|Scenario 3]]):

```
Coordinator
 ├── Web search subagent        → finds articles, facts
 ├── Document analysis subagent → extracts info from PDFs/docs
 ├── Synthesis subagent         → combines both into one set of findings
 └── Report subagent            → writes the final report
```


## What the guide's point is
Subagents **don't share memory** with the coordinator or with each other. Each one starts with a fresh context. So the synthesis subagent only knows what's written in its own prompt.

- ❌ **Wrong:** The prompt just says "Synthesize the research done on topic X." The synthesis subagent never saw that research, so it guesses or hallucinates.
- ✅ **Right:** The coordinator puts the **complete findings** into the prompt:
  ```
  Synthesize these findings on topic X:

  ## Web search results
  - Source A (url): claim 1, claim 2 ...
  ## Document analysis
  - Report.pdf p.4: figure Y ...
  ```

**On the exam:** context must be **passed explicitly** to subagents, because they don't inherit it ([[Domain-1-Agentic-Architecture#1.3 Configure subagent invocation, context passing, and spawning|Task 1.3]]).

## Related
- [[Preserving-Attribution|Passing Information Between Agents & Preserving Attribution]]
- [[Task-Decomposition|Decomposition]]
- [[Claude-Technologies-Reference#Settings|Agent SDK settings (reference)]]: a coordinator needs `"Task"` in `allowedTools` to spawn subagents
- [[Claude-API-Agents-and-Workflows#Parallelization|Parallelization (Claude API course)]]: several Task calls in one response run subagents in parallel
