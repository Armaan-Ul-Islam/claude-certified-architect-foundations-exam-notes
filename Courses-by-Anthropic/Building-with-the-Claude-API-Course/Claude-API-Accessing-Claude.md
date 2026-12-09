---
type: "reference"
tags:
  - "api"
  - "client-sdk"
  - "python"
  - "claude-api-course"
aliases:
  - "Accessing Claude with the API"
  - "Claude API basics"
---
# Accessing Claude with the API

[[Building-with-the-Claude-API-Course-Overview|All chapters]] · [[Claude-API-Prompt-Evaluation-and-Engineering|Prompt Evaluation and Engineering]] →

<br>

## Accessing the API
---

What happens inside the model at each stage, step by step and with interactive diagrams: [[Inference-Next-Token-Prediction|Inference: How Claude Predicts the Next Token]].

![Your app sends a request to your server, whose Anthropic SDK calls the Anthropic API, and the response comes back the same way](../../assets/Accessing-the-API-Overview.png)

![Request fields: API key, model, messages, max tokens](../../assets/Accessing-the-API-Request-Fields.png)

![Tokenization splits the input into tokens](../../assets/Accessing-the-API-Tokenization.png)

![Contextualization relates each token's embedding to the others](../../assets/Accessing-the-API-Contextualization.png)

![Generation: the output layer gives each possible next token a probability](../../assets/Accessing-the-API-Generation.png)

![Generation stops at max tokens, a stop sequence or an end-of-sequence token](../../assets/Accessing-the-API-Stop-Conditions.png)

![Response fields: message, usage, stop reason](../../assets/Accessing-the-API-Response-Fields.png)

> [!not-in-exam] Not in the exam: tokenization and model internals

<br>

## Setup
---

Install the SDK and `python-dotenv` (in a notebook cell):

```python
%pip install anthropic
%pip install python-dotenv
```

Put your key in a `.env` file, and keep that file out of git:

```bash
ANTHROPIC_API_KEY="your-api-key-here"
```

Load it into the environment, where the SDK looks for the key:

```python
from dotenv import load_dotenv
load_dotenv()
```

Create the client, which reads that key, and choose a model:

```python
from anthropic import Anthropic

client = Anthropic()
model = "claude-opus-5-5"
```

> [!not-in-exam] Not in the exam: authentication and API keys

<br>

## Making Your First Request
---

```python
message = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=[
        {
            "role": "user",
            "content": "What is quantum computing? Answer in one sentence"
        }
    ]
)
```

- `max_tokens`: a hard cap on the reply, not a length hint ([[Agentic-Loop-Message-Cycle#^max-tokens-cutoff|why]]).
- `messages`: the conversation so far, here a single `user` message ([[User-vs-Assistant-Messages|roles]]).
- Returns one assistant message: `content`, `stop_reason`, `usage` ([[Claude-Technologies-Reference#Response fields|response fields]]).

On the exam: the reply's `stop_reason` (`tool_use` or `end_turn`) decides whether an agentic loop continues ([[Domain-1-Agentic-Architecture#1.1 Design and implement agentic loops for autonomous task execution|Task 1.1]]).

<br>

## Extracting the Response
---

`message.content` is a list of [[Claude-Technologies-Reference#Content blocks|content blocks]], and with [[Claude-API-Features-of-Claude#Extended thinking|extended thinking]] the first can be a `thinking` block. Two ways to get the text:

```python
message.content[0].text  # By order: breaks if a thinking block comes first
next(block.text for block in message.content if block.type == "text")  # By type
```

On the exam: text in a reply doesn't mean the agent is done; the loop goes by `stop_reason` ([[Domain-1-Agentic-Architecture#1.1 Design and implement agentic loops for autonomous task execution|Task 1.1]], [[Agentic-Loop-Anti-Patterns|Agentic Loop Anti-Patterns]]).

<br>

## Multi-Turn Conversations
---

The API keeps no memory between calls, so every call sends the whole history ([[Agentic-Loop-Message-Cycle|why]]). Helpers that build the list and send it:

```python
def add_user_message(messages, text):
    user_message = {"role": "user", "content": text}
    messages.append(user_message)

def add_assistant_message(messages, text):
    assistant_message = {"role": "assistant", "content": text}
    messages.append(assistant_message)

def chat(messages):
    message = client.messages.create(
        model=model,
        max_tokens=1000,
        messages=messages,
    )
    return next(block.text for block in message.content if block.type == "text")
```

A follow-up question that relies on the first answer:

```python
messages = []  # Start with an empty message list
add_user_message(messages, "Define quantum computing in one sentence")  # Add the initial user question
answer = chat(messages)  # Get Claude's response
add_assistant_message(messages, answer)  # Add Claude's response to the conversation history
add_user_message(messages, "Write another sentence")  # Add a follow-up question
final_answer = chat(messages)  # Get the follow-up response with full context
```

A basic chat loop on the same helpers (runs until you stop it):

```python
while True:
    user_input = input("> ")  # Get user input
    print(">", user_input)
    add_user_message(messages, user_input)  # Add user input to the list of messages
    answer = chat(messages)  # Call Claude with the 'chat' function
    add_assistant_message(messages, answer)  # Add generated text to the list of messages
    print(answer)  # Print the generated text
```

On the exam: every request carries the complete history, tool results included ([[Domain-5-Context-Management#5.1 Manage conversation context to preserve critical information across long interactions|Task 5.1]], [[Domain-1-Agentic-Architecture#1.1 Design and implement agentic loops for autonomous task execution|Task 1.1]]).

<br>

## System Prompts
---

`system` is a top-level field, not a message ([[Claude-Technologies-Reference#Request fields|request fields]]). The `chat` helper with a system prompt:

```python
def chat(messages):
    system = """
    You are a patient math tutor.
    Do not directly answer a student's questions.
    Guide them to a solution step by step.
    """
    message = client.messages.create(
        model=model,
        max_tokens=1000,
        messages=messages,
        system=system,
    )
    return next(block.text for block in message.content if block.type == "text")
```

On the exam: a system prompt is guidance, not a guarantee, so a step that must happen is enforced in code ([[Domain-1-Agentic-Architecture#1.4 Implement multi-step workflows with enforcement and handoff patterns|Task 1.4]], [[Deterministic-Compliance|Deterministic Compliance]]). Its wording can also skew tool selection ([[Domain-2-Tool-Design-and-MCP#2.1 Design effective tool interfaces with clear descriptions and boundaries|Task 2.1]]).


## Temperature
---

> [!not-in-exam] Not in the exam: temperature

`temperature` (0 to 1) changes how likely each next token is to be picked: low gives predictable output, high makes varied output more likely, never guaranteed ([[Inference-Next-Token-Prediction#Picking the next token|how the pick works]]).

![Claude gives each possible next token a selection probability](../../assets/Temperature-Next-Token-Probabilities.png)

![Low temperature gives more deterministic output, high temperature more random output](../../assets/Temperature-Low-vs-High.png)

![Temperature ranges: low for facts, code and extraction; medium for summaries and teaching; high for brainstorming and creative writing](../../assets/Temperature-Ranges.png)

Set it as a request field:

```python
params = {
    "model": model,
    "max_tokens": 1000,
    "messages": messages,
    "temperature": temperature
}
```

Newer models, including `claude-opus-5-5` above, reject `temperature` with a 400 error. It still works on older models such as Claude Sonnet 4.6 with an older SDK.

For consistent output, the exam's answer is few-shot examples ([[Domain-4-Prompt-Engineering#4.2 Apply few-shot prompting to improve output consistency and quality|Task 4.2]]).

<br>

## Response Streaming
---

> [!not-in-exam] Not in the exam: streaming

Streaming sends the reply in pieces as it's generated, so the user sees text right away.

![With streaming, Claude sends the reply as a series of events within a single request](../../assets/Response-Streaming-Events.png)

```python
with client.messages.stream(
    model=model,
    max_tokens=1000,
    messages=messages
) as stream:
    for text in stream.text_stream:
        print(text, end="")
        
    final_message = stream.get_final_message()  # Get the complete message for database storage
```


<br>

## Stop Sequences
---

> [!not-in-exam] Not in the exam: stop sequences and prefills

`stop_sequences` ends the reply as soon as Claude writes one of the listed strings. The response then has `stop_reason: "stop_sequence"`.

![Prefilling the assistant message with a JSON code fence and stopping at the closing fence returns only the JSON](../../assets/Stop-Sequences-JSON-Prefill.png)

The slide also prefills the assistant message to start the JSON. Current models, including `claude-opus-5-5`, reject a prefill with a 400 error, so for JSON use tool use with a schema ([[JSON-Schema-for-Structured-Extraction|JSON Schema for Structured Extraction]]).

The exam's route to reliable JSON is that same tool use with a schema ([[Domain-4-Prompt-Engineering#4.3 Enforce structured output using tool use and JSON schemas|Task 4.3]]).
