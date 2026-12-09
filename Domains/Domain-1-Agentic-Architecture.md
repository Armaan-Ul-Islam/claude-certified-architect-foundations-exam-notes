---
type: "domain"
number: 1
weight: 27
aliases:
  - "Domain 1"
  - "Agentic Architecture & Orchestration"
---
# Domain 1: Agentic Architecture & Orchestration

**27% of the exam.** A primary domain in [[Scenario-1-Customer-Support|Scenario 1]], [[Scenario-3-Multi-Agent-Research|Scenario 3]], [[Scenario-4-Developer-Productivity|Scenario 4]].

## 1.1 Design and implement agentic loops for autonomous task execution
- [[Agentic-Loop-Message-Cycle|Agentic Loop: The Message Cycle]]
- [[Agentic-Loop-Anti-Patterns|Agentic Loop Anti-Patterns]]
- [[User-vs-Assistant-Messages|User vs Assistant Messages in Tool Calls]]
- [[Claude-API-Tool-Use|Tool Use with Claude (Claude API course)]]: tool calls and the stop_reason loop in Python code

## 1.2 Orchestrate multi-agent systems with coordinator-subagent patterns
- [[Task-Decomposition|Decomposition]]
- [[Claude-API-Agents-and-Workflows#Routing|Routing (Claude API course)]]: a first call picks the one path a query needs
- [[Agentic-Loop-Message-Cycle#Exam links|Agentic Loop: The Message Cycle]]: a subagent starts from an empty message list, so it inherits none of the coordinator's history

## 1.3 Configure subagent invocation, context passing, and spawning
- [[Passing-Context-to-Subagents|Synthesis Subagent & Passing Context to Subagents]]
- [[Preserving-Attribution|Passing Information Between Agents & Preserving Attribution]]
- [[Claude-API-Agents-and-Workflows#Parallelization|Parallelization (Claude API course)]]: split a task, run the parts in parallel, aggregate
- [[Claude-Technologies-Reference#Settings|Agent SDK settings (reference)]]: a coordinator needs `"Task"` in `allowedTools`
- [[Claude-Technologies-Reference#Agent SDK|AgentDefinition (reference)]]: one subagent's description, prompt and tools

## 1.4 Implement multi-step workflows with enforcement and handoff patterns
- [[Deterministic-Compliance|Deterministic Compliance]]
- [[Claude-API-Agents-and-Workflows#Steps in code or in prose|Steps in code or in prose (Agents and Workflows)]]: prose is followed most of the time, code every time

## 1.5 Apply Agent SDK hooks for tool call interception and data normalization
- [[Deterministic-Compliance|Deterministic Compliance]]
- [[Claude-Technologies-Reference#Hooks|Hooks (reference)]]

## 1.6 Design task decomposition strategies for complex workflows
- [[Task-Decomposition|Decomposition]]
- [[Claude-API-Agents-and-Workflows#Workflows and agents|Workflows and agents (Claude API course)]]: our code fixes the steps, or Claude picks them
- [[Claude-API-Agents-and-Workflows#Chaining|Chaining (Claude API course)]]: a second focused call in place of one long prompt

## 1.7 Manage session state, resumption, and forking
- [[Claude-Technologies-Reference#Settings|Agent SDK settings: resume and fork_session (reference)]]
- [[Claude-Technologies-Reference#Claude Code CLI|Claude Code CLI: --resume (reference)]]
