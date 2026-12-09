---
type: "reference"
tags:
  - "api"
  - "workflows"
  - "agents"
  - "claude-api-course"
aliases:
  - "Agents and Workflows"
  - "Workflows and agents"
  - "Workflows vs agents"
  - "Evaluator-optimizer"
  - "Parallelization workflow"
  - "Chaining workflow"
  - "Routing workflow"
---
# Agents and Workflows

← [[Claude-API-Model-Context-Protocol|Model Context Protocol]] · [[Building-with-the-Claude-API-Course-Overview|All chapters]]

<br>

## Workflows and agents
---

![Workflows and agents: a workflow is a series of calls to Claude that solves a specific problem through a predetermined series of steps, used when you can picture the exact flow or the app's UX constrains users to a set of tasks; an agent gets a goal and a set of tools and works out how to complete the goal, used when you're not sure what task or task parameters you'll give Claude](../../assets/Workflows-and-Agents.png)

In a workflow our code decides the next step; in an agent Claude does.

![Workflows against agents: a workflow is a predefined series of calls to Claude for a known problem, where Claude focuses on one subtask at a time, generally with higher accuracy, and each exact step is far easier to evaluate and test, but it is far less flexible and needs the exact inputs to the flow; an agent gets a set of basic tools and is expected to plan how to use them, which allows more flexible UX and task completion, but with a lower successful task completion rate and more challenging instrumenting, testing and evaluating](../../assets/Workflows-vs-Agents-Benefits-and-Downsides.png)

Start with a workflow, and reach for an agent only when the task needs open-ended exploration.

On the exam: the same choice, as [[#Chaining|prompt chaining]] for predictable work against dynamic decomposition for open-ended work ([[Domain-1-Agentic-Architecture#1.6 Design task decomposition strategies for complex workflows|Task 1.6]], [[Task-Decomposition|Decomposition]]).

### Steps in code or in prose
The test is who picks the next step, not how the steps are written down.

|                     | Workflow                                                                         | Agent                                     |
| ------------------- | -------------------------------------------------------------------------------- | ----------------------------------------- |
| Steps live in       | code: a script or an app                                                         | prose: a prompt, `CLAUDE.md`, a skill     |
| Next step picked by | the code, which can branch on Claude's answer                                    | Claude, which can skip or reorder         |
| In Claude Code      | "use a workflow", or a script calling [[Claude-Code-Headless-Mode\|`claude -p`]] | the default, with or without listed steps |
| Exam guide's words  | fixed sequential pipeline, prompt chaining                                       | dynamic adaptive decomposition            |

Prose steps make an agent only when Claude runs in a loop with tools, as in Claude Code; without tools it's one plain call. The two also nest: a workflow step can itself be an agent, and a hook puts a code-enforced step around an agent.

On the exam: prose is followed most of the time and code every time, so a step that must always happen is enforced in code ([[Domain-1-Agentic-Architecture#1.4 Implement multi-step workflows with enforcement and handoff patterns|Task 1.4]], [[Deterministic-Compliance|Deterministic Compliance]]). Claude Code's "use a workflow" feature isn't in the exam guide.

<br>

## Evaluator-optimizer
---

![Workflow type, evaluator-optimizer: feed an image into Claude and ask it to describe the object, have Claude model the object with the CadQuery library, create a rendering, then ask Claude to grade the rendering against the original image and loop back to fix any issues until done; in general, input goes to a producer, whose submission a grader either accepts as the output or sends back with feedback](../../assets/Workflows-Evaluator-Optimizer.png)

One call produces, another grades, and the grader's feedback goes into the next attempt until it accepts.

On the exam: a second, independent instance reviews better than self-review ([[Domain-4-Prompt-Engineering#4.6 Design multi-instance and multi-pass review architectures|Task 4.6]]), and a retry carries the specific errors back ([[Domain-4-Prompt-Engineering#4.4 Implement validation, retry, and feedback loops for extraction quality|Task 4.4]]).

> [!tip] Exam tip
> "Ask Claude to double-check its answer in the same conversation" is a wrong answer: it still holds the reasoning that produced the mistake. The grader is a separate call that never sees the producer's reasoning.

^exam-tip

<br>

## Parallelization
---

The course's example picks the best material for a part from its image. One prompt holding every material's criteria gives Claude too much to weigh at once ([[Context-Dilution|attention dilution]]), so each material gets its own request, all sent together:

![Requests in parallel: the server sends Claude four user messages at once, each with the same image block and a text block holding one material's criteria, for metal, polymer, ceramic and composite](../../assets/Workflows-Parallel-Requests.png)

![Each material's criteria goes to its own Claude call, each call returns an analysis result, and one more Claude call turns the four results into the final material recommendation](../../assets/Workflows-Parallel-Results-Aggregated.png)

Each prompt can be tuned and evaluated alone, and one more material is one more request. In Python, send them together with `AsyncAnthropic` and `asyncio.gather`.

![Workflow type, parallelization: split a single task into sub-tasks, run them in parallel and aggregate the results; the sub-tasks don't need to be identical, each can have a specialized prompt and set of tools; a user task fans out to three parallelizable sub-tasks, which feed an aggregator](../../assets/Workflows-Parallelization.png)

On the exam: a coordinator spawns parallel subagents by emitting several Task tool calls in one response, not one per turn ([[Domain-1-Agentic-Architecture#1.3 Configure subagent invocation, context passing, and spawning|Task 1.3]], [[Scenario-3-Multi-Agent-Research|Scenario 3]]). A big review is split into per-file passes plus an integration pass for the same reason, one focused job per request ([[Domain-4-Prompt-Engineering#4.6 Design multi-instance and multi-pass review architectures|Task 4.6]]).

<br>

## Chaining
---

Chaining splits one big task into a sequence of calls, each doing one focused job on the previous call's output.

The long-prompt problem: the more constraints one prompt carries, the more of them Claude drops.

![The long-prompt problem: the server sends Claude one user message asking for a comprehensive article on a programming technique, followed by a long list of DO NOT constraints, the last three in bold: don't mention being an AI and write as a human expert technical writer, don't use emojis, don't use cliched or cringey writing](../../assets/Workflows-Chaining-Long-Prompt-Problem.png)

The chaining fix: a second call gets the draft and only the rules Claude tends to break, written as steps.

![The chaining fix: the long prompt gets back a response that violates many of its constraints, so the server sends a second user message, Revise the article provided below, with the article in article tags and three steps: remove any place where the text identifies the author as an AI, remove all emojis, and replace cringey writing with text a technical writer would write](../../assets/Workflows-Chaining-Solution.png)

On the exam: prompt chaining suits predictable multi-step work, such as a pass per file and then one cross-file pass ([[Domain-1-Agentic-Architecture#1.6 Design task decomposition strategies for complex workflows|Task 1.6]], [[Task-Decomposition|Decomposition]]).

<br>

## Routing
---

![Workflow type, routing: use an initial call to categorize the user query or task, then forward it to a dedicated pipeline for that category, which can be a workflow, a prompt or a set of tools; user input goes to a router, which sends it to only one of three paths](../../assets/Workflows-Routing.png)

The course's example writes a video script for a topic the user types: a first call labels the topic's category (educational, entertainment, …), and the prompt written for that category writes the script.

On the exam: the coordinator does the routing, picking which subagents a query needs instead of running the full pipeline every time ([[Domain-1-Agentic-Architecture#1.2 Orchestrate multi-agent systems with coordinator-subagent patterns|Task 1.2]]).

> [!tip] Exam tip
> A "routing classifier" or "routing layer" is a distractor in the guide's sample questions. Wrong tool picked: write better tool descriptions ([[Domain-2-Tool-Design-and-MCP#2.1 Design effective tool interfaces with clear descriptions and boundaries|Task 2.1]]). A step that must run first: enforce it in code ([[Domain-1-Agentic-Architecture#1.4 Implement multi-step workflows with enforcement and handoff patterns|Task 1.4]], [[Deterministic-Compliance|Deterministic Compliance]]).

^exam-tip-2
