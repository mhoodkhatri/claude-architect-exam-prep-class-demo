# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-14

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow, you still have to shape it. Three building-block patterns cover most production pipelines: chaining steps in sequence, routing inputs to specialised handlers, and running independent work in parallel. Knowing which pattern fits which problem lets you trade latency, cost and accuracy deliberately, and the exam often describes a scenario and asks you to pick the pattern.

## Core concepts

### Prompt chaining

A task is decomposed into a **fixed sequence of steps**, where each Claude call processes the output of the previous one. Between steps you can insert **gates**: deterministic code checks that validate the intermediate result before continuing.

- **Use when** the task splits cleanly into subtasks and you want higher accuracy by making each call easier, at the price of more latency.
- Typical examples: draft marketing copy, then translate it; write an outline, check it against criteria, then write the document.
- **Benefits**: each prompt is short and focused, each stage can be tested and evaluated on its own, and a gate can stop bad output early instead of passing it downstream.
- **Cost**: total latency is the sum of the steps, and an early error propagates unless a gate catches it.

### Routing

A first step **classifies the input** and directs it to a specialised follow-up: a different prompt, tool set, or even a different model.

- **Use when** the inputs fall into distinct categories that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- Typical examples: customer-support tickets split into refund, technical issue and general question; easy questions sent to a small, cheap model and hard ones to a larger model.
- **Benefits**: each handler's prompt is optimised for one category, so improving one path does not degrade the others. It is also a cost lever.
- **Cost**: misrouting sends the input to the wrong specialist. Include a sensible default or fallback route, and evaluate the router separately.

### Parallelisation

Several LLM calls run **at the same time**, and their outputs are combined by code. There are two variants:

- **Sectioning**: split a task into independent subtasks that run concurrently. Example: one call screens a user message for policy violations while another answers it; or separate calls each review a different aspect of a document.
- **Voting**: run the **same task multiple times** and aggregate (majority, union, threshold) for higher confidence. Example: several independent reviews of code for vulnerabilities, flagging if any or a quorum finds an issue.

- **Use when** subtasks are independent (so speed improves) or when you need multiple perspectives for confidence.
- **Benefits**: lower wall-clock latency than a chain, and focused attention per call.
- **Cost**: more total tokens (voting multiplies cost), plus a need to handle partial failures and aggregate results.

### Choosing between them

| Situation | Pattern |
|---|---|
| Steps depend on each other's output, in a known order | Chaining |
| Input type determines which handling is best | Routing |
| Subtasks do not depend on each other and latency matters | Parallelisation (sectioning) |
| One high-stakes judgement needs more confidence | Parallelisation (voting) |

The key test for parallelisation is **dependency**: if step B needs the output of step A, they cannot run concurrently and you have a chain.

### Combining patterns

The patterns compose. A router can send a ticket to a chain; a chain step can fan out in parallel and merge. All of these remain **workflows**: your code, not the model, decides the control flow. The next lessons cover patterns where the model itself decides how to delegate (orchestrator-worker).

### Practical guidance

- Make each step's input and output format explicit (often structured JSON) so code can gate and route reliably.
- Keep deterministic checks in code rather than asking the model to validate arithmetic or schemas.
- Evaluate each stage separately; a pipeline is only as good as its weakest stage.
- Set timeouts and retries per step, and decide what happens if one parallel branch fails.

## Example

A support-ticket system that combines all three patterns:

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # Routing: classify first, with a fallback route
    category = await claude(ROUTER_PROMPT, ticket)   # "billing" | "technical" | "other"
    if category not in HANDLERS:
        category = "other"

    # Parallelisation (sectioning): independent checks run concurrently
    sentiment, pii_flag, draft = await asyncio.gather(
        claude(SENTIMENT_PROMPT, ticket),
        claude(PII_PROMPT, ticket),
        claude(HANDLERS[category], ticket),
    )

    # Gate: deterministic code decides whether to continue
    if pii_flag == "yes":
        return escalate_to_human(ticket, reason="contains PII")

    # Prompt chaining: refine the draft using earlier outputs
    final = await claude(POLISH_PROMPT, draft, tone=sentiment)
    return final
```

Routing picks the specialist prompt, sectioning runs three independent calls at once, a code gate stops risky cases, and a final chained call polishes the result. Every branch is decided by code, so this is a workflow.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If a step needs another's output, it belongs in a chain, not in a concurrent group.
- **Confusing sectioning with voting.** Sectioning runs different subtasks; voting runs the same task repeatedly to gain confidence.
- **Routing without a fallback or router evaluation.** An unclassifiable or misclassified input needs a default path, and the classifier needs its own test set.
- **Long chains with no gates.** An early mistake silently flows through every later step; add validation between stages.
- **Using these patterns when one call suffices.** Each added call costs latency and money; justify the decomposition with measured gains.

## Check yourself

1. Which pattern fits a task whose steps must run in a fixed order, each using the previous output?
2. Name the two variants of parallelisation and how they differ.
3. Why might you route easy queries to a smaller model?
4. What is a gate in a prompt chain?
5. Your pipeline runs a content-safety check and a draft-answer call that do not depend on each other. How do you reduce latency, and who controls this flow?

<details><summary>Answers</summary>

1. Prompt chaining.
2. Sectioning splits a task into different independent subtasks run concurrently; voting runs the same task several times and aggregates results for confidence.
3. It lowers cost and latency for inputs that do not need a larger model, while hard inputs still get the more capable one. Routing makes this possible by classifying first.
4. A programmatic check between steps that validates the intermediate output and can stop or redirect the pipeline before later steps run.
5. Run the two calls concurrently (sectioning) and combine the results in code. Your code controls the flow, so it is still a workflow rather than an agent.

</details>

## Key takeaways

- Chaining: fixed sequence with gates; trades latency for accuracy and testability.
- Routing: classify, then dispatch to a specialised handler; always provide a fallback and evaluate the router.
- Parallelisation: sectioning for independent subtasks, voting for confidence; only valid when work is independent.
- The patterns compose, and all remain workflows because code controls the flow.
