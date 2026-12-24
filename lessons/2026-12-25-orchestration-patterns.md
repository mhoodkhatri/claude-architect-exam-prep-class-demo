# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-25

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow, you still need to pick its shape. Three patterns cover most production pipelines: chain steps in sequence, route inputs to specialised handlers, or run independent work in parallel. Choosing the wrong one wastes tokens, adds latency or lowers accuracy, and the exam tests whether you can match the pattern to the task.

## Core concepts

### Prompt chaining

A task is split into a **fixed sequence of LLM calls**, where each call processes the output of the previous one. Between steps you can add **programmatic gates**: code that checks the intermediate result and stops, retries or reroutes if it fails.

Use it when the task decomposes cleanly into subtasks and you want **higher accuracy by making each call simpler**, accepting extra latency. Typical examples:
- Write marketing copy, then translate it.
- Draft an outline, check it against criteria (the gate), then write the document from the outline.
- Extract data, validate it in code, then summarise it.

Benefits: each step has a focused prompt, is easy to debug and can be evaluated on its own. Cost: latency grows with the number of steps, and an early error propagates unless a gate catches it.

### Routing

An input is **classified first**, then sent to a **specialised prompt, model or tool path**. This is separation of concerns: each handler can be tuned for one category without hurting the others.

Use it when:
- Inputs fall into **distinct categories** that need different handling.
- A classifier (an LLM call or a traditional model) can assign categories accurately.

Typical examples:
- Customer support: refund, technical issue, general question each get their own prompt, tools and policies.
- **Cost routing**: easy queries go to a small, fast model (such as Haiku) and hard ones to a larger model.
- Sending requests to different knowledge bases.

Design points: include a sensible **fallback or "other" route**, and measure classifier accuracy separately, since a misroute sends the input down the wrong path no matter how good the handler is.

### Parallelisation

Independent LLM calls run **at the same time**, and their outputs are aggregated by code. There are two main variants:

- **Sectioning**: split a task into **independent subtasks** and run them concurrently. Example: one call screens a user message for policy violations while another answers it; or several calls each review a different file or aspect of a document.
- **Voting**: run the **same task several times** (possibly with different prompts) and combine the results for higher confidence. Example: multiple reviewers check code for vulnerabilities and you flag anything that a threshold of them agree on.

Use it when subtasks do not depend on each other and you want **speed**, or when you need **multiple perspectives** for confidence. Cost: total token usage rises, and you must handle partial failures (one branch times out) and rate limits.

### How to choose

| Situation | Pattern |
|---|---|
| Step B needs the output of step A | Chaining |
| Different input types need different handling | Routing |
| Subtasks are independent and latency matters | Parallelisation (sectioning) |
| One decision needs high confidence | Parallelisation (voting) |

### Composing patterns

These are building blocks. A support system might route a ticket, then chain a draft and a policy check for that route, while sectioning runs sentiment and PII checks in parallel. Keep the control flow in code, because that is what makes these workflows rather than agents.

## Example

A pipeline that handles incoming support emails: route, then run guardrails in parallel with drafting, then gate.

```python
import asyncio

async def handle_email(email: str) -> dict:
    # Routing: classify first
    category = await call_claude(ROUTER_PROMPT, email)   # "billing" | "technical" | "other"
    handler_prompt = HANDLERS.get(category, HANDLERS["other"])  # fallback route

    # Parallelisation (sectioning): independent calls at once
    draft, pii_flag = await asyncio.gather(
        call_claude(handler_prompt, email),
        call_claude(PII_CHECK_PROMPT, email),
    )

    # Chaining with a programmatic gate
    if pii_flag == "yes":
        return escalate_to_human(email, reason="contains PII")
    return await call_claude(TONE_REVIEW_PROMPT, draft)  # final chained step
```

Each stage has its own prompt and can be tested separately, and the sequence and branches are decided by code, not by the model.

## Common mistakes / exam traps

- **Chaining independent steps.** If two calls do not depend on each other, run them in parallel; sequencing them only adds latency.
- **Routing without a fallback.** Unexpected inputs need a default route or a human escalation.
- **Parallelising dependent work.** If step B needs step A's result, it is chaining, not sectioning.
- **Confusing sectioning with voting.** Sectioning splits *different* subtasks; voting repeats the *same* task for confidence.
- **No gates between chained steps.** Without a programmatic check, an early error flows silently through the rest of the chain.

## Check yourself

1. What is a "gate" in prompt chaining?
2. A support system sends simple FAQs to a small model and complex cases to a large one. Which pattern is this?
3. What is the difference between sectioning and voting?
4. Name one cost of parallelisation.
5. Why does a router need a fallback route?

<details><summary>Answers</summary>

1. A programmatic check between steps that validates the intermediate output and decides whether to continue, retry or stop.
2. Routing (specifically cost-based routing to different models).
3. Sectioning runs different independent subtasks concurrently; voting runs the same task multiple times and aggregates results for confidence.
4. Higher total token usage, plus handling of partial failures and rate limits across concurrent calls.
5. Because inputs can fall outside the defined categories or be misclassified; a default route or human escalation prevents them going to the wrong handler.

</details>

## Key takeaways

- Chaining trades latency for accuracy by making each call simpler; add gates between steps.
- Routing separates concerns by classifying first, then using a specialised handler, with a fallback.
- Parallelisation speeds up independent work (sectioning) or raises confidence (voting).
- Combine the patterns in code to build predictable workflows.
