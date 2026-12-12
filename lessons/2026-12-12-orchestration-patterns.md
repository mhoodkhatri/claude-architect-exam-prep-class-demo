# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-12

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow, you still have to shape it. Three building blocks cover most production pipelines: chaining steps in sequence, routing inputs to specialised handlers, and running independent work in parallel. Knowing which one fits a requirement (accuracy, cost, latency) is a frequent exam theme and a daily design decision.

## Core concepts

### Prompt chaining

A task is split into a **fixed sequence of steps**, where each LLM call processes the output of the previous one. Code between the steps can add **gates**: programmatic checks that stop or redirect the pipeline if an intermediate result is wrong.

- Use it when the task decomposes cleanly into subtasks (outline, check outline, write draft; or extract, validate, summarise).
- The trade is **latency for accuracy**: each call is simpler and easier to get right, but you pay for several sequential calls.
- Gates are the key feature. Checking a result in code (schema valid? totals add up?) before the next step stops errors compounding down the chain.
- Each step's output format matters. Pass structured data (JSON or XML-tagged sections) between steps so the next prompt parses it reliably.

### Routing

A **classification step** sends the input to one of several specialised follow-up paths, prompts or models.

- Use it when inputs fall into **distinct categories** that need different handling: refund request vs technical fault vs sales enquiry.
- Benefits: each downstream prompt can be narrow and well tuned, so optimising for one category does not hurt another.
- **Cost routing**: send easy queries to a small, fast model and hard ones to a more capable model.
- The router can be an LLM call, a cheap classifier, or plain code rules. Use the simplest that is accurate enough.
- Always define a **fallback route** (a default handler or a human) for inputs that fit no category or have low classification confidence. The router is a single point of failure, so evaluate it on its own test set.

### Parallelisation

Independent LLM calls run **at the same time**, and code aggregates the results. There are two variants:

- **Sectioning**: split a task into independent subtasks and run them concurrently, for example checking a document for compliance, tone and factual accuracy as three separate calls. Each call has a focused prompt, and total latency is that of the slowest call.
- **Voting**: run the **same task several times** and compare the outputs to raise confidence, for example three independent reviews of code for vulnerabilities, flagging if any (or a majority) report an issue. Useful when a single answer may be unreliable and the stakes justify the extra cost.

Parallelisation requires that the subtasks do **not depend on each other's output**. If call B needs call A's result, that is a chain, not a parallel step.

### Choosing between them

| Situation | Pattern |
|---|---|
| Steps depend on earlier results | Chaining |
| Distinct input types need different handling | Routing |
| Independent checks, or need speed | Parallelisation (sectioning) |
| Need higher confidence in one judgement | Parallelisation (voting) |

### Combining them

These are composable. A common shape: **route** the request, run a **chain** on the chosen path, and inside one chain step **fan out** parallel checks. Because your code controls the flow, you can test and measure each piece.

### Practical considerations

- **Error handling per step**: decide in advance what happens on failure (retry, fallback, escalate).
- **Concurrency limits**: parallel calls count against rate limits, so cap concurrency and handle 429s with backoff.
- **Aggregation logic belongs in code** where possible (majority vote, any-flag-wins), not in another prompt.
- **Cost**: parallel and voting patterns multiply calls. Latency improves; cost does not.

## Example

A support system for a software company: route, then chain, with parallel checks on the final answer.

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # Routing: classify into a known set, with a fallback
    category = await call_claude(ROUTER_PROMPT, ticket, model="small-fast-model")
    if category not in {"billing", "technical", "account"}:
        return escalate_to_human(ticket, reason="unclassified")

    # Chain: each step uses the previous output
    facts = await call_claude(EXTRACT_PROMPTS[category], ticket)
    if not valid_json(facts):                       # gate: stop bad data early
        return escalate_to_human(ticket, reason="extraction failed")
    draft = await call_claude(DRAFT_PROMPTS[category], facts)

    # Parallelisation (sectioning): independent checks run concurrently
    tone, policy, accuracy = await asyncio.gather(
        call_claude(TONE_CHECK, draft),
        call_claude(POLICY_CHECK, draft),
        call_claude(ACCURACY_CHECK, draft, facts),
    )
    if any(r.startswith("FAIL") for r in (tone, policy, accuracy)):
        return escalate_to_human(ticket, reason="review failed")
    return draft
```

Routing keeps prompts specialised, the gate catches errors cheaply, and the three checks add roughly the latency of one.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If one call needs another's output, it must be a chain. Parallel only works for independent subtasks.
- **No fallback route.** A router with no default sends odd inputs to the wrong handler; always handle "none of the above" and low confidence.
- **Confusing sectioning and voting.** Sectioning splits *different* subtasks; voting repeats the *same* task for confidence.
- **Skipping gates in a chain.** Without intermediate checks, an early error silently corrupts every later step.
- **Assuming parallel means cheaper.** It reduces wall-clock latency, but the number of calls (and cost) stays the same or grows.

## Check yourself

1. What is the main trade-off of prompt chaining, and what feature limits error propagation?
2. When is routing the right pattern, and what must every router include?
3. Distinguish sectioning from voting.
4. A pipeline runs summarise, then translate the summary. Can these be parallelised? Why?
5. How can routing reduce cost without lowering quality on hard requests?

<details><summary>Answers</summary>

1. It trades extra latency (more sequential calls) for higher accuracy from simpler steps; programmatic gates between steps catch bad intermediate output before it propagates.
2. When inputs fall into distinct categories needing different handling. Every router needs a fallback route (default handler or human) for unclassifiable or low-confidence inputs.
3. Sectioning runs different independent subtasks concurrently; voting runs the same task multiple times and aggregates the outputs for confidence.
4. No. Translation depends on the summary's output, so it is a chain, not an independent parallel task.
5. Route simple queries to a smaller, cheaper model and reserve the more capable model for hard queries.

</details>

## Key takeaways

- Chaining: fixed sequence with gates; trades latency for accuracy.
- Routing: classify, then dispatch to specialised handlers; always include a fallback.
- Parallelisation: sectioning for independent subtasks, voting for confidence; only for independent work.
- Patterns compose, and aggregation and gating logic should live in code.
