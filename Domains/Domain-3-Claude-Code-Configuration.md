---
type: "domain"
number: 3
weight: 20
aliases:
  - "Domain 3"
  - "Claude Code Configuration & Workflows"
---
# Domain 3: Claude Code Configuration & Workflows

**20% of the exam.** A primary domain in [[Scenario-2-Code-Generation|Scenario 2]], [[Scenario-4-Developer-Productivity|Scenario 4]], [[Scenario-5-Claude-Code-in-CI|Scenario 5]].

## 3.1 Configure CLAUDE.md files with appropriate hierarchy, scoping, and modular organization
- [[Claude-Code-Config-Precedence|Claude Code Config Precedence]]: where each CLAUDE.md, settings and MCP file goes, and which one wins
- [[Claude-Technologies-Reference#Claude Code configuration|CLAUDE.md levels, CLAUDE.local.md and @imports (reference)]]

## 3.2 Create and configure custom slash commands and skills
- [[Claude-Technologies-Reference#Claude Code configuration|Slash commands and skills (reference)]]

## 3.3 Apply path-specific rules for conditional convention loading
- [[Glob]]
- [[Claude-Technologies-Reference#Claude Code configuration|.claude/rules with paths (reference)]]

## 3.4 Determine when to use plan mode vs direct execution
- [[Claude-Technologies-Reference#Claude Code configuration|Plan mode and the Explore subagent (reference)]]

## 3.5 Apply iterative refinement techniques for progressive improvement
- *No notes yet.*

## 3.6 Integrate Claude Code into CI/CD pipelines
- [[Claude-Code-Headless-Mode|Claude Code Headless Mode]]
- [[Claude-Technologies-Reference#Claude Code CLI|Claude Code CLI flags (reference)]]
- [[Claude-API-Agents-and-Workflows#Evaluator-optimizer|Evaluator-optimizer (Claude API course)]]: an independent instance reviews, not the session that wrote the code
