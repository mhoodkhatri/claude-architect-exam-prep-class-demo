# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-11-29

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow, you still have to shape it. Three building blocks cover most production pipelines: chaining steps, routing inputs to the right handler, and running independent work in parallel. Knowing which one fits a scenario is a staple of exam questions and of real cost, latency and quality trade-offs.

## Core concepts

### Prompt chaining

Break a task into a **sequence of LLM calls**, where each call's output feeds the next. Between steps you can add programmatic **gates**: code that checks the intermediate result and stops, retries or reroutes if it is wrong.

Use it when:
- The task decomposes cleanly into fixed subtasks (outline, then check outline, then write the document).
- You want to trade **latency for accuracy**: each call is simpler, so each is easier to get right.
- You want to inspect or validate intermediate output (a schema check, a length check, a policy check).

Why it helps: a focused prompt with one job outperforms one giant prompt with many jobs, and a gate catches errors early instead of letting them compound downstream.

### Routing

Classify the input first, then send it to a **specialised follow-up** path: a different prompt, tool set, or even a different model. This is separation of concerns: each handler is tuned for one category, and optimising for one category does not hurt another.

Use it when:
- Inputs fall into **distinct categories** that need different handling (billing question vs technical bug vs refund request).
- A classifier can sort them accurately, either an LLM call or traditional code or a trained model.
- You want to **control cost**: send easy queries to a small, fast model (such as Haiku) and hard ones to a more capable model.

Design points:
- Include a **fallback or "other" route**, often to a human or a general handler, for low-confidence or unrecognised inputs.
- The router is a single point of failure, so evaluate its accuracy on its own.
- Routing chooses **one path** per input. It does not combine results.

### Parallelisation

Run multiple LLM calls **at the same time** and combine results in code. It has two variants:

- **Sectioning**: split a task into **independent subtasks** that run concurrently (review a document for security, style and performance with three separate prompts; or run the guardrail check alongside the main answer).
- **Voting**: run the **same task several times** to get diverse outputs or a consensus (several reviews of code for vulnerabilities, flagging if any or a majority finds an issue). Useful when you need higher confidence or want to tune a false-positive/false-negative balance.

Use it when:
- Subtasks are truly **independent** (no one needs another's output), so you gain speed.
- Multiple perspectives raise confidence on high-stakes judgements.
- Separate focused calls beat one call juggling many concerns.

Parallelisation cuts **wall-clock latency**, not total cost. You pay for every call, and voting multiplies cost.

### Choosing between them

| Situation | Pattern |
|---|---|
| Steps depend on the previous output | Chaining |
| Different input types need different handling | Routing |
| Independent subtasks, or need several opinions | Parallelisation |
| Subtasks are not known ahead of time | None of these: see orchestrator-workers (next lesson) |

### Combining patterns

They compose. A support system might **route** a ticket by type, run a **chain** (draft, check, polish) inside each route, and **parallelise** a safety check beside the draft step. Keep each component simple and testable.

### Gates and failure handling

In a chain, define what happens when a gate fails: retry with feedback, fall back to a default, or escalate to a human. In parallel runs, decide how to handle partial failure: wait for all, accept a quorum, or time out. Make these decisions in code.

## Example

A pipeline that answers customer emails:

```python
import asyncio

async def handle_email(email: str) -> str:
    # ROUTING: classify first, using a small cheap model
    category = await call_claude(ROUTER_PROMPT, email, model="haiku")
    if category not in HANDLERS:
        return escalate_to_human(email)              # fallback route

    # PARALLELISATION (sectioning): draft and safety check are independent
    draft, safety = await asyncio.gather(
        call_claude(HANDLERS[category], email),
        call_claude(SAFETY_PROMPT, email),
    )
    if safety.strip() != "OK":
        return escalate_to_human(email)

    # PROMPT CHAINING with a gate: polish the draft, then verify in code
    final = await call_claude(POLISH_PROMPT, draft)
    if len(final) > 2000 or "refund approved" in final.lower():
        return escalate_to_human(email)              # gate failed
    return final
```

All three patterns appear, each doing a distinct job.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If step B needs step A's output, it is a chain, not a parallel job.
- **Assuming parallelisation saves money.** It saves time; cost stays the same or rises (especially with voting).
- **No fallback route.** A router with no "other" path forces misclassified inputs into the wrong handler.
- **Chaining without gates.** An early error flows through every later step and is hard to trace.
- **Using an agent for a known decomposition.** If you can name the subtasks in advance, these patterns are cheaper and more predictable.

## Check yourself

1. What is the purpose of a gate in a prompt chain?
2. A support system has billing, technical and account queries, each needing different tools and prompts. Which pattern?
3. Distinguish sectioning from voting.
4. Does parallelisation reduce total token cost? Explain.
5. Why include an "other" category in a router?

<details><summary>Answers</summary>

1. A gate is a programmatic check on an intermediate output that lets you stop, retry or reroute before errors propagate to later steps.
2. Routing: classify the query, then send it to a specialised handler with its own prompt and tools.
3. Sectioning splits a task into different independent subtasks run concurrently; voting runs the same task multiple times and aggregates the results for confidence.
4. No. It reduces wall-clock latency, but every call is still paid for, and voting increases total cost.
5. It gives low-confidence or unrecognised inputs a safe fallback (a general handler or a human) instead of forcing them into a wrong specialised route.

</details>

## Key takeaways

- Chaining: sequential steps with gates, trading latency for accuracy.
- Routing: classify, then dispatch to specialised handlers, and keep a fallback.
- Parallelisation: sectioning for independent subtasks, voting for confidence; it saves time, not cost.
- The patterns compose, and all assume you can define the steps ahead of time.
