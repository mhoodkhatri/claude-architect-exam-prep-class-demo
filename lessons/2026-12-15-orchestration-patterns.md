# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-15

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow, you still have to choose its shape. Three patterns cover most production pipelines: chaining steps in sequence, routing inputs to specialised handlers, and running independent work in parallel. Picking the right one controls accuracy, latency and cost, and the exam expects you to match a scenario to the pattern that fits it.

## Core concepts

### Prompt chaining

Break a task into a **sequence of steps**, where each Claude call processes the output of the previous one. Between steps you can insert programmatic **gates**: code that checks the intermediate result and stops, retries or reroutes if it fails.

- **Use when** the task decomposes cleanly into fixed subtasks, and you want to trade some latency for higher accuracy because each call is simpler.
- **Typical examples**: write an outline, check it against criteria, then write the document; generate copy, then translate it; extract data, validate it, then summarise it.
- **Why it works**: a focused prompt with one job is easier for the model to follow and easier for you to test than one giant prompt doing everything.
- **The gate is the key feature**: a cheap deterministic check (schema validation, length limit, a required field) between steps catches errors early, before they propagate down the chain.

### Routing

**Classify the input first, then send it to a specialised follow-up** prompt, model or tool chain. The classifier can be an LLM call or a conventional classifier.

- **Use when** inputs fall into distinct categories that need different handling, and one general prompt would compromise on all of them.
- **Typical examples**: a support queue routing to billing, technical or refund flows; sending easy questions to a small, fast model and hard ones to a larger model to control cost.
- **Benefits**: separation of concerns. Each branch has a tailored prompt, tools and examples, and you can improve one branch without regressing the others.
- **Requirement**: classification must be reasonably accurate. A misroute sends the input down the wrong specialised path, so include a fallback or "other" route and evaluate the router on its own.

### Parallelisation

Run multiple LLM calls **at the same time** and aggregate the results programmatically. It has two main variants:

- **Sectioning**: split a task into **independent subtasks** that run concurrently. Example: one call checks a document for policy violations while another summarises it; or a long report is processed section by section.
- **Voting**: run the **same task several times** to get diverse outputs or higher confidence. Example: three independent reviews of a code change for vulnerabilities, flagging if any (or a majority) report a problem.

- **Use when** subtasks are independent (so parallel speed-up is real) or when multiple perspectives raise confidence.
- **Benefit**: lower wall-clock latency (sectioning) or higher reliability (voting). Cost is the sum of all calls, so parallelism does not make work cheaper.
- **Key property**: the branches must not depend on each other. If call B needs call A's output, that is a chain, not parallelisation.

### Choosing between them

| Situation | Pattern |
|---|---|
| Steps depend on previous results, order is fixed | Chaining |
| Different input types need different handling | Routing |
| Independent subtasks, or you want consensus | Parallelisation |

### Combining patterns

They compose. A common design is **route, then chain**: classify a request, then run the matching multi-step chain, with independent checks run in parallel at the end. All three are still workflows: your code defines the paths. If the number of subtasks cannot be known in advance, move to the orchestrator-worker pattern (next lesson).

### Practical notes

- Keep each step's output format explicit (structured output) so the next stage can parse it reliably.
- Log intermediate outputs. Chains are easy to debug only if you can see each hand-off.
- Evaluate stages separately as well as end to end.
- Handle partial failure in parallel runs: decide whether one failed branch fails the whole job or is retried alone.

## Example

A support system for a software company combines all three patterns.

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # ROUTING: classify first
    category = (await call_claude(ROUTER_PROMPT, ticket)).strip()   # billing | bug | other

    if category == "bug":
        # CHAINING with a gate
        repro = await call_claude(EXTRACT_REPRO_PROMPT, ticket)
        if not has_required_fields(repro):                          # deterministic gate
            return await call_claude(ASK_FOR_DETAILS_PROMPT, ticket)

        # PARALLELISATION (sectioning): independent analyses
        severity, dupes = await asyncio.gather(
            call_claude(SEVERITY_PROMPT, repro),
            call_claude(DUPLICATE_CHECK_PROMPT, repro),
        )
        return await call_claude(REPLY_PROMPT, f"{repro}\n{severity}\n{dupes}")

    if category == "billing":
        return await call_claude(BILLING_PROMPT, ticket)

    return await call_claude(GENERAL_PROMPT, ticket)                # fallback route
```

The router isolates categories, the chain enforces order with a gate, and severity and duplicate checks run concurrently because neither needs the other's output.

## Common mistakes / exam traps

- **Calling a dependent sequence "parallel"**. If step B needs A's output, they cannot run concurrently; that is chaining.
- **Assuming parallelisation reduces cost**. It reduces latency (sectioning) or raises confidence (voting); total token cost goes up or stays the same.
- **Routing without a fallback route**. Unclassifiable or ambiguous inputs need a default path or human escalation.
- **Skipping gates in a chain**. Without validation between steps, an early error silently corrupts every later step.
- **Using an agent when a pattern fits**. If the paths are known, these workflow patterns are cheaper and more predictable than an autonomous loop.

## Check yourself

1. What is the purpose of a gate in a prompt chain?
2. Name two benefits of routing easy and hard queries to different models.
3. What is the difference between sectioning and voting?
4. A task has three subtasks where each needs the previous result. Which pattern applies?
5. Does running five independent calls in parallel lower total token cost? Explain.

<details><summary>Answers</summary>

1. A gate is a programmatic check between steps that verifies the intermediate output and stops, retries or reroutes before errors propagate.
2. Cost savings (small models handle easy queries cheaply) and lower latency for those queries, plus better quality on hard ones; each branch can also be tuned independently.
3. Sectioning splits a task into different independent subtasks run concurrently; voting runs the same task multiple times to gain diverse outputs or confidence.
4. Prompt chaining, because each step depends on the previous output.
5. No. Total tokens are the same or higher; parallelism reduces wall-clock latency, or increases reliability when used for voting.

</details>

## Key takeaways

- Chaining: fixed sequential steps, with gates to catch errors early.
- Routing: classify, then dispatch to specialised handlers, with a fallback route.
- Parallelisation: sectioning for independent subtasks, voting for confidence; it improves latency or reliability, not cost.
- The patterns combine, and all remain workflows because your code controls the flow.
