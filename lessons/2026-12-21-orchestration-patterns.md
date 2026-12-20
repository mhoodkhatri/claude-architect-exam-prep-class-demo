# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-21

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow, you still need to choose its shape. Prompt chaining, routing and parallelisation are the three building blocks that cover most production pipelines, and each one trades latency, cost and accuracy differently. The exam tests whether you can match a task's structure to the right pattern and spot when a pattern is misapplied.

## Core concepts

### Prompt chaining

A task is split into a **fixed sequence of steps**, where each Claude call processes the output of the previous one. Between steps you can insert **programmatic gates**: code that checks the intermediate result and stops, retries or reroutes if it fails.

- Use it when the task decomposes cleanly into subtasks and you want **higher accuracy by making each call easier**, accepting more latency.
- Typical examples: draft marketing copy, then translate it; write an outline, check it against criteria, then write the document.
- The gate is the key feature. Validating after step 2 catches errors before steps 3 and 4 spend tokens on bad input.
- Each stage can be prompted, tested and evaluated on its own.

### Routing

An initial step **classifies the input** and sends it to a specialised downstream path (a different prompt, tool set or even a different model).

- Use it when the input falls into **distinct categories** that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- Typical examples: customer support triage (refund, technical issue, general question); sending easy questions to a small, fast model and hard ones to a larger model to control cost.
- Benefit: separation of concerns. Each branch has a focused prompt, instead of one prompt full of special cases that hurt each other when you optimise.
- Risk: a **misrouted input** goes down the wrong path. Include a fallback or "unknown" route and measure classifier accuracy.

### Parallelisation

Several calls run **at the same time** and their outputs are aggregated by code. It has two main variations:

- **Sectioning**: break a task into **independent subtasks** that run concurrently (for example, one call screens a user query for policy violations while another answers it; or each section of a long report is analysed separately).
- **Voting**: run the **same task multiple times** to get diverse outputs, then take a majority or require agreement (for example, several independent reviews of code for vulnerabilities, flagging if any finds an issue).

Use it when subtasks are independent and you want **speed**, or when you need **multiple perspectives or higher confidence**. Cost is the sum of all calls; latency is roughly that of the slowest call.

### Choosing between them

| Task shape | Pattern |
|---|---|
| Steps depend on each other, in a known order | Chaining |
| Inputs differ in kind and need different handling | Routing |
| Independent pieces, or need several opinions | Parallelisation |

Dependency is the deciding factor. If step B needs step A's output, you cannot parallelise them. If the pieces are independent, chaining them wastes latency.

### Combining patterns

They compose. A support system might route a ticket to a category, then run a chain (draft, policy check, rewrite) on that branch, while a parallel guardrail call screens the draft for sensitive content. All of this is still a workflow: your code owns the flow.

### Implementation notes

- Keep the **glue in ordinary code**. Gates, aggregation and retries should be deterministic where possible.
- Pass **structured output** (JSON) between stages so downstream code can parse it reliably.
- Run parallel calls concurrently (async or threads), not in a loop, or you lose the benefit.
- Set per-stage timeouts and decide what happens when one parallel branch fails (fail all, or continue with partial results).

## Example

A support pipeline that routes, then chains, with a parallel guardrail:

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # Routing: classify first
    category = await call_claude(ROUTER_PROMPT, ticket)   # "billing" | "technical" | "other"
    if category not in HANDLERS:
        return escalate_to_human(ticket, reason="unrouted")

    # Parallelisation (sectioning): draft and screen the ticket at the same time
    draft_task = call_claude(HANDLERS[category], ticket)
    screen_task = call_claude(PII_SCREEN_PROMPT, ticket)
    draft, screen = await asyncio.gather(draft_task, screen_task)

    if screen.strip() == "FLAGGED":
        return escalate_to_human(ticket, reason="sensitive content")

    # Prompt chaining with a gate: check the draft, then polish it
    verdict = await call_claude(POLICY_CHECK_PROMPT, draft)
    if verdict.strip() != "OK":
        return escalate_to_human(ticket, reason=verdict)
    return await call_claude(TONE_PROMPT, draft)
```

Routing selects the handler, `asyncio.gather` runs independent calls concurrently, and the policy check is a gate in the chain.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If one call needs another's output, it is a chain, not a parallel job.
- **Routing with no fallback.** An unrecognised or ambiguous input must have a defined path (a default handler or a human), or it will be forced into the wrong category.
- **Chaining without gates.** A chain with no validation between steps just passes errors along and compounds them.
- **Assuming voting is free.** Voting multiplies cost by the number of runs; use it where confidence justifies it.
- **Confusing these patterns with agents.** All three have code-defined flow. If the model decides the next step, you have moved to an agent or orchestrator–worker design.

## Check yourself

1. What is the purpose of a gate in a prompt chain?
2. Name two reasons to use routing instead of one general prompt.
3. What is the difference between sectioning and voting?
4. A pipeline translates a document, then summarises the translation. Can the two steps be parallelised? Why or why not?
5. In the routing pattern, what should happen to an input the classifier cannot categorise?

<details><summary>Answers</summary>

1. A gate is a programmatic check on an intermediate result that lets you stop, retry or reroute before later steps build on bad output.
2. Any two of: inputs fall into distinct categories needing different handling; specialised prompts are easier to optimise without harming other cases; cheaper models can handle easy categories; branches can use different tools.
3. Sectioning splits a task into different independent subtasks run concurrently; voting runs the same task several times and aggregates the results for confidence.
4. No. The summary depends on the translation's output, so the steps are sequential (a chain).
5. It should go to a defined fallback, such as a default handler or human escalation, rather than being forced into a wrong category.

</details>

## Key takeaways

- Chaining: fixed sequence with gates, trading latency for accuracy.
- Routing: classify, then send to a specialised path; always include a fallback.
- Parallelisation: sectioning for independent subtasks, voting for confidence; cost adds up, latency does not.
- Dependency between steps decides the pattern, and the patterns can be combined while the flow stays in your code.
