---
type: "concept"
domain: "[[Domain-3-Claude-Code-Configuration]]"
tasks:
  - "3.6"
tags:
  - "claude-code"
aliases:
  - "Claude Code Headless Mode"
  - "claude -p"
  - "Claude Code Headless example"
confident: false
---
# Claude Code Headless Mode

`claude -p` runs Claude Code without the interactive screen: it runs the prompt, prints the result and exits. This is how a CI pipeline uses it ([[Scenario-5-Claude-Code-in-CI|Scenario 5]]).

![Claude Code headless example](../assets/Claude-Code-Headless-Example.png)

> [!tip] Exam tip
> A CI job that hangs waiting for input needs `-p` (`--print`). `CLAUDE_HEADLESS=true` and `--batch` don't exist, and `< /dev/null` isn't the fix ([[Domain-3-Claude-Code-Configuration#3.6 Integrate Claude Code into CI/CD pipelines|Task 3.6]]).

^exam-tip

## Related
- [[Claude-Technologies-Reference#Claude Code CLI|Claude Code CLI flags (reference)]]
