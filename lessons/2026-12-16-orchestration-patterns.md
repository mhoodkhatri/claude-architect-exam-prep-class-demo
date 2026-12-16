# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-16

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow (see the previous lesson), you still have to decide how to wire the calls together. Three patterns cover most production pipelines: chaining, routing and parallelisation. Knowing which one fits a task, and what each one costs you, is a staple of architecture questions on the exam.

## Core concepts

### Prompt chaining

Break a task into a **fixed sequence of steps**. Each call consumes the output of the previous one. Between steps you can insert **programmatic gates**: code that checks the intermediate result and stops, retries or reroutes if it is wrong.

- Use it when a task decomposes cleanly into subtasks and you want **accuracy over latency**. Each call is simpler, so each is more reliable.
- Typical shapes: outline → check outline → write document; draft → translate; extract → validate → summarise.
- Gates are the key feature. A cheap deterministic check (does the JSON parse? do the totals add up?) between steps catches errors before they propagate.
- Cost: latency is the **sum** of all steps, and an error early in the chain affects everything after it unless a gate catches it.

### Routing

A first step **classifies the input** and sends it to a specialised follow-up path: a different prompt, tool set, or even a different model.

- Use it when inputs fall into **distinct categories** that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- Typical shapes: support triage (billing, technical, refund), sending easy questions to a small, cheap model and hard ones to a larger model, choosing a domain-specific prompt.
- Benefit: each specialised prompt stays short and focused, instead of one prompt full of special cases that hurt each other. You can also optimise cost by matching model size to difficulty.
- Cost: the router is a **single point of failure**. A misclassification sends the input down the wrong path, so evaluate the router on its own and provide a sensible default or "unsure" route (often a human or a general handler).

### Parallelisation

Run multiple LLM calls **at the same time** and combine the results in code. Two main variations:

- **Sectioning**: split the task into **independent subtasks** and run them concurrently. Example: one call answers the user while another screens the request for policy problems; or each section of a long report is analysed separately.
- **Voting**: run the **same task several times** (possibly with different prompts) to get diverse outputs, then aggregate by majority or threshold. Example: several reviewers independently flag a code change as vulnerable; flag it if any or most agree.

Use it when subtasks are truly independent (so you gain **speed**) or when you need **higher confidence** from multiple perspectives. Splitting concerns also helps: a model focused on one aspect usually does it better than one juggling several.

Cost: voting multiplies token spend, and aggregation logic (majority, any-flag, average) is yours to design. Parallel calls do not help when step B needs the output of step A; that is a chain.

### Choosing between them

| Situation | Pattern |
|---|---|
| Steps depend on each other in order | Chaining |
| Different input types need different handling | Routing |
| Independent subtasks, or need several opinions | Parallelisation |

They compose: a router can send a request into one of several chains, and one chain step can fan out in parallel and merge.

### Shared design principles

- Keep each step's prompt **narrow** and its output **structured** so the next step (or code) can parse it.
- Put **deterministic checks in code**, not in a model call.
- **Evaluate each stage separately** and measure whether the added complexity beats a single call.
- Plan **failure handling per stage**: retry, fall back, or escalate to a human.

## Example

A support system for a software company:

```python
import asyncio

def handle_ticket(ticket: str) -> str:
    # ROUTING: classify first, with an explicit fallback
    label = call_claude(ROUTER_PROMPT, ticket)           # "billing" | "technical" | "other"
    handler = HANDLERS.get(label, handle_other)          # default path if unsure
    return handler(ticket)

def handle_technical(ticket: str) -> str:
    # CHAINING with a gate
    diagnosis = call_claude(DIAGNOSE_PROMPT, ticket)
    if not looks_valid(diagnosis):                       # deterministic gate
        return escalate_to_human(ticket, diagnosis)
    return call_claude(REPLY_PROMPT, diagnosis)

async def review_reply(reply: str) -> bool:
    # PARALLELISATION (sectioning): independent checks run concurrently
    tone, policy, accuracy = await asyncio.gather(
        acall_claude(TONE_CHECK, reply),
        acall_claude(POLICY_CHECK, reply),
        acall_claude(FACT_CHECK, reply),
    )
    return all([tone.ok, policy.ok, accuracy.ok])
```

Routing sends the ticket to the right handler, chaining produces a reply with a gate in the middle, and parallel checks review it with latency of the slowest check rather than the sum.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If one call needs another's output, it is a chain, not a parallel job.
- **Routing without a fallback.** An unclassified or low-confidence input needs a default or human route.
- **No gates in a chain.** Without checks between steps, one bad intermediate output silently corrupts the final answer.
- **Confusing sectioning with voting.** Sectioning splits *different* subtasks; voting repeats the *same* task for confidence.
- **Using a pattern when a single call would do.** Each added call raises cost and failure points; justify it with measurements.

## Check yourself

1. What is the purpose of a "gate" in a prompt chain?
2. A system sends simple FAQ questions to a small model and complex ones to a large model. Which pattern is this?
3. Distinguish sectioning from voting.
4. Why should a router be evaluated separately from the handlers it feeds?
5. A task needs an outline, then a document written from the outline. Can the two calls run in parallel?

<details><summary>Answers</summary>

1. A programmatic check between steps that verifies the intermediate output and stops, retries or reroutes before errors propagate.
2. Routing: a classification step selects the path (and model) based on input difficulty or category.
3. Sectioning runs different independent subtasks concurrently; voting runs the same task multiple times and aggregates the results for confidence.
4. A router misclassification sends inputs down the wrong path regardless of how good the handlers are, so its accuracy bounds the whole system and must be measured on its own.
5. No. The document depends on the outline, so this is a chain; parallelising would require the outline first.

</details>

## Key takeaways

- Chaining: fixed sequence with gates, trading latency for accuracy.
- Routing: classify, then specialise; always provide a fallback route.
- Parallelisation: sectioning for independent subtasks and speed, voting for confidence.
- Patterns compose, and each stage should be narrow, structured and evaluated separately.
