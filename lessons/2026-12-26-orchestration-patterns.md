# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-26

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided that a workflow beats an agent for your task, you still need to choose its shape. Three patterns cover most production pipelines: chaining steps in sequence, routing inputs to specialised handlers, and running independent work in parallel. Picking the right one controls accuracy, latency and cost, and the exam expects you to match a scenario to the pattern.

## Core concepts

### Prompt chaining

Break a task into a **fixed sequence of calls**, where each call's output feeds the next. Between steps you can add programmatic **gates**: code that checks the intermediate result and stops, retries or escalates if it fails.

- **Use when** the task decomposes cleanly into subtasks and you want higher accuracy by making each call easier, at the cost of extra latency.
- **Examples**: draft marketing copy, then translate it; write an outline, check it against criteria, then write the document.
- **Benefits**: each step has a simpler prompt, intermediate output can be inspected and validated, and failures are easy to localise.
- **Trade-off**: total latency is the sum of all steps, so do not chain steps that a single call handles well.

### Routing

A **classifier step** inspects the input and sends it to one of several specialised downstream paths, each with its own prompt, tools or even model.

- **Use when** inputs fall into distinct categories that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- **Examples**: support tickets routed to billing, technical or refund flows; easy questions sent to a small, cheap model and hard ones to a larger model.
- **Benefits**: separation of concerns. Each handler's prompt is focused, so optimising for one category does not degrade another. It is also a cost lever.
- **Trade-offs**: a misroute sends the input down the wrong path, so include a fallback or "unclear" route and evaluate the router on its own test set.

### Parallelisation

Run multiple LLM calls **at the same time** and combine the results in code. It has two variants:

- **Sectioning**: split a task into **independent subtasks** and run them concurrently. Example: one call answers the user while another screens the request for policy violations; or several calls each review a different aspect of a document.
- **Voting**: run the **same task several times** to get diverse outputs, then aggregate (majority vote, or any-flag-wins). Example: several independent reviews of code for vulnerabilities, flagging if any finds a problem.

Use it when subtasks are truly independent (speed) or when you need multiple perspectives for higher confidence (accuracy). The trade-off is more total tokens in exchange for lower wall-clock time or better reliability.

### Choosing between them

| Situation | Pattern |
|---|---|
| Steps depend on the previous output | Chaining |
| Different input types need different handling | Routing |
| Independent subtasks, or you want consensus | Parallelisation |

These patterns **compose**. A routed ticket may enter a chain; one chain stage may fan out in parallel. The key distinction from the next lesson's orchestrator-workers pattern is that here **the structure is defined in advance by your code**. The model does not decide how many subtasks exist.

### Design guidance

- Make the **interfaces between steps explicit**: use structured output so downstream code can parse and validate it.
- Put **deterministic checks in code** (schema validation, length limits, arithmetic) as gates between steps.
- **Evaluate each stage separately** and the whole pipeline end to end.
- Handle **partial failure** in parallel branches: decide whether one failed branch fails the whole job, or is retried or skipped.

## Example

A support system for a software company combines all three patterns:

```python
import asyncio

async def handle_ticket(ticket: str) -> dict:
    # ROUTING: classify into a fixed set of categories
    category = await classify(ticket)  # "billing" | "technical" | "other"
    if category == "other":
        return escalate_to_human(ticket)

    # PARALLELISATION (sectioning): independent checks run concurrently
    sentiment, pii_found, context = await asyncio.gather(
        score_sentiment(ticket),
        detect_pii(ticket),
        fetch_account_context(ticket),
    )
    if pii_found:
        ticket = redact(ticket)  # deterministic gate in code

    # PROMPT CHAINING: draft, then review against a checklist
    draft = await draft_reply(category, ticket, context, sentiment)
    review = await check_against_policy(draft)
    if not review["approved"]:
        draft = await revise(draft, review["issues"])
    return {"reply": draft, "category": category}
```

Routing decides the path, sectioning cuts latency, and a two-step chain improves quality. Every step is fixed by code, so each can be tested on its own.

## Common mistakes / exam traps

- **Chaining when one call is enough.** Extra steps add latency and failure points; justify each with measured quality gains.
- **Parallelising dependent steps.** If step B needs step A's output, they cannot run concurrently.
- **Routing without a fallback.** Inputs outside your categories need an "other/unclear" path, and the router needs its own evaluation.
- **Confusing voting with sectioning.** Sectioning splits *different* subtasks; voting repeats the *same* task for confidence.
- **Confusing these patterns with orchestrator-workers.** If the model decides the subtasks dynamically at run time, it is not one of these three fixed-structure patterns.

## Check yourself

1. Which pattern fits "translate the document after drafting it", and why?
2. What is the purpose of a gate between two steps in a chain?
3. Name two reasons to use routing.
4. What is the difference between sectioning and voting?
5. A pipeline splits an input into subtasks chosen by the model at run time. Is that prompt chaining, routing or parallelisation?

<details><summary>Answers</summary>

1. Prompt chaining: the second step depends on the first step's output, so they must run in sequence.
2. A gate is a programmatic check on the intermediate output (validation, criteria check). It lets you stop, retry or escalate before errors propagate to later steps.
3. Any two of: specialised prompts per category without cross-interference; sending easy inputs to cheaper models to save cost; separate evaluation and optimisation per category; clean handling of distinct input types.
4. Sectioning runs different independent subtasks concurrently; voting runs the same task multiple times and aggregates the outputs for higher confidence.
5. None of them. Model-decided subtasks at run time is the orchestrator-workers pattern, since these three have code-defined structure.

</details>

## Key takeaways

- Chaining is sequential with gates; routing is classify-then-specialise; parallelisation is sectioning (different subtasks) or voting (same task, repeated).
- Choose by task shape: dependency means chain, categories mean route, independence or consensus means parallelise.
- The structure is fixed by your code, and the patterns compose.
- Use deterministic gates and structured interfaces, and evaluate every stage.
