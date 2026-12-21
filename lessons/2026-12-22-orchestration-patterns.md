# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-22

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you decide a fixed workflow fits your task (previous lesson), you still have to choose its shape. Three building blocks cover most production pipelines: chaining steps in sequence, routing inputs to specialised handlers, and running independent work in parallel. Picking the right one controls accuracy, latency and cost, and the exam tests whether you can match the pattern to the task.

## Core concepts

### Prompt chaining

Decompose a task into a **sequence of LLM calls**, where each call processes the output of the previous one. Your code can add **gates** between steps: programmatic checks that decide whether to continue, retry or stop.

- **Trade-off**: you accept more latency (several calls) in exchange for higher accuracy, because each call has an easier, narrower job.
- **Use when** the task splits cleanly into fixed subtasks: draft then translate, outline then check the outline then write the document, extract then validate then summarise.
- **Gates** are the key feature. Validating a JSON outline in code before spending tokens on the full draft catches errors early and cheaply.
- **Pass only what the next step needs.** Chaining is also a way to keep each prompt short and focused.

### Routing

Classify the input first, then send it to a **specialised prompt, model or tool path**. It enables separation of concerns: each downstream handler is tuned for one category and is not diluted by instructions for the others.

- **Use when** inputs fall into distinct categories that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- **Typical uses**: customer support triage (refund, technical, billing, general), or sending easy questions to a small, fast model and hard ones to a larger model to optimise cost and latency.
- **Design points**: include a sensible default or "other" route, consider a confidence threshold that sends low-confidence cases to a human or a general handler, and evaluate the router on its own because its errors propagate to every downstream step.
- Without routing, optimising for one input type tends to hurt performance on the others.

### Parallelisation

Run LLM calls **at the same time** and combine the results in code. It has two flavours:

- **Sectioning**: split a task into **independent subtasks** that run concurrently. Example: one call answers the user while another screens the input for policy violations; or each document in a batch is summarised separately.
- **Voting**: run the **same task several times** and aggregate (majority vote, or any-flag-wins) for higher confidence. Example: several independent reviews of code for vulnerabilities, or multiple prompts judging whether content is inappropriate, with a threshold.

Use parallelisation when subtasks are genuinely independent and you want speed, or when you need multiple perspectives for confidence. Each call can also have a dedicated prompt, which often beats one prompt trying to handle every aspect at once.

- **Latency** is roughly that of the slowest call, not the sum.
- **Cost** is the sum, and voting multiplies it by the number of votes.
- You must handle **partial failure**: decide whether one failed branch fails the whole job or is retried or skipped.

### Combining the patterns

The patterns compose. A support system might route a ticket, then run a chain (look up account, draft reply, check tone) for the chosen category, with a parallel guardrail check running alongside the draft. Keep each pattern simple and measurable on its own.

### Choosing quickly

| If the task... | Use |
|---|---|
| has ordered steps where each needs the previous output | Chaining |
| has distinct input categories needing different handling | Routing |
| has independent parts, or needs several opinions | Parallelisation |

## Example

A support pipeline that routes, then chains, with a parallel guardrail:

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # Routing: classify first, with a safe default
    label = await call_claude(ROUTER_PROMPT, ticket)  # "billing" | "technical" | "other"
    prompt = HANDLERS.get(label, HANDLERS["other"])

    # Parallelisation (sectioning): draft and safety screen at the same time
    draft, screen = await asyncio.gather(
        call_claude(prompt, ticket),
        call_claude(SCREEN_PROMPT, ticket),
    )
    if screen.strip() != "OK":
        return escalate_to_human(ticket, reason=screen)

    # Prompt chaining with a gate: review the draft, then check it in code
    reviewed = await call_claude(REVIEW_PROMPT, draft)
    if len(reviewed) > MAX_REPLY_CHARS:  # programmatic gate
        reviewed = await call_claude(SHORTEN_PROMPT, reviewed)
    return reviewed
```

Routing keeps each handler prompt focused, the gather call keeps latency near that of one call, and the chain adds a quality step with a deterministic gate.

## Common mistakes / exam traps

- **Chaining independent steps** that could run in parallel, adding latency for no benefit.
- **Parallelising dependent steps.** If step B needs step A's output, it is a chain, not a parallel job.
- **Routing without a fallback.** An unexpected label should hit a default handler or a human, not crash the pipeline.
- **Confusing sectioning with voting.** Sectioning splits *different* subtasks; voting repeats the *same* task for confidence.
- **Using an LLM for a gate that code can check** (length, schema validity, required fields). Gates should be deterministic where possible.

## Check yourself

1. What is the main trade-off of prompt chaining, and what is a gate?
2. A support inbox receives refunds, bug reports and sales questions, each needing different instructions. Which pattern fits?
3. Name the two forms of parallelisation and give a use for each.
4. Why should you evaluate a router separately from the handlers behind it?
5. Three independent document summaries must be produced as fast as possible. Chain or parallelise, and what is the latency roughly?

<details><summary>Answers</summary>

1. Chaining trades extra latency for higher accuracy, since each call has a simpler job. A gate is a programmatic check between steps that decides whether to proceed, retry or stop.
2. Routing: classify each message and send it to a handler specialised for that category, with a default route for unclear cases.
3. Sectioning (independent subtasks at once, e.g. answering the user while a guardrail screens the input) and voting (the same task run several times and aggregated, e.g. multiple vulnerability reviews of the same code).
4. Router errors propagate: a misrouted input gets the wrong handler no matter how good it is. Testing it alone isolates the source of failures.
5. Parallelise, because the summaries are independent. Latency is roughly that of the slowest single call, while cost is the sum of all three.

</details>

## Key takeaways

- Chaining: sequential steps with gates, trading latency for accuracy.
- Routing: classify then specialise, always with a fallback route.
- Parallelisation: sectioning for independent subtasks, voting for confidence; latency is the slowest call, cost is the sum.
- The patterns compose, and each stage should be testable on its own.
