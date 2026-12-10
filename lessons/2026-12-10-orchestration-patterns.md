# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-10

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow rather than an autonomous agent, you still have to choose its shape. Three patterns cover most production pipelines: chaining, routing and parallelisation. Picking the right one controls accuracy, latency and cost, and the exam often describes a scenario and asks which pattern fits.

## Core concepts

### Prompt chaining

A task is decomposed into a **fixed sequence of steps**, where each LLM call processes the output of the previous one. Between steps you can insert programmatic **gates**: code that checks the intermediate result and stops, retries or reroutes if it fails.

Use it when:
- The task cleanly splits into subtasks (outline, then draft, then translate).
- You want higher accuracy by making each call simpler, trading some latency for it.
- An intermediate output can be validated cheaply (schema check, length check, a regex, a total that must add up).

Strength: each stage has a focused prompt and can be tested and tuned alone. Weakness: latency adds up, and an early error propagates unless a gate catches it.

### Routing

An input is **classified first**, then sent to a specialised downstream path: a different prompt, a different tool set, or even a different model. This is separation of concerns: each handler is optimised for one category without hurting the others.

Use it when:
- Inputs fall into distinct categories that need different handling (billing vs technical vs refund requests).
- One prompt trying to serve every category becomes bloated and inconsistent.
- You want cost control: easy queries go to a small, fast model (such as Haiku) and hard ones to a larger model.

Key design points: the classifier can be an LLM call or ordinary code (keywords, metadata, a trained classifier). Always include a **fallback route** for low-confidence or unknown inputs, such as a general handler or a human. Evaluate the router on its own, because a misroute makes every downstream step wrong.

### Parallelisation

Multiple LLM calls run **at the same time**, and code aggregates the results. It has two main variants:

- **Sectioning**: split a task into **independent subtasks** that run concurrently. Example: one call checks a document for policy violations while another summarises it; or each of ten files is reviewed separately.
- **Voting**: run the **same task several times** (often with different prompts or settings) and combine the outputs by majority or by taking the most cautious answer. Useful for high-stakes judgements such as flagging vulnerable code or content moderation, where one sample is not trustworthy enough.

Use it when subtasks are independent and you want speed, or when you want several perspectives for confidence. Cost scales with the number of calls, and you need a clear aggregation rule (merge, majority, any-flag-wins) and a plan for when one branch fails or times out.

### Choosing between them

| Situation | Pattern |
|---|---|
| Step B needs the output of step A | Chaining |
| Different input types need different handling | Routing |
| Subtasks are independent and latency matters | Parallelisation (sectioning) |
| One answer needs higher confidence | Parallelisation (voting) |

### They compose

Real pipelines combine them: route a ticket to a category, then run a chain for that category, whose review step fans out in parallel across several checks. Keep each pattern simple, and add complexity only when evaluations show a gain.

### What these patterns are not

In all three, **your code controls the flow**. The model does not decide to add a step or loop indefinitely. That is why they are workflows and share a workflow's predictability, testability and bounded cost.

## Example

A support system that routes, then chains, with parallel safety checks:

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # Routing: classify, with a fallback
    category = await call_claude(ROUTER_PROMPT, ticket, model="haiku")
    if category not in HANDLERS:
        return escalate_to_human(ticket, reason="unrecognised category")

    # Chaining: draft, then gate, then polish
    draft = await call_claude(HANDLERS[category], ticket)
    if not passes_format_gate(draft):                 # programmatic gate
        draft = await call_claude(RETRY_PROMPT, draft)

    # Parallelisation (sectioning): independent checks run together
    tone, policy, pii = await asyncio.gather(
        call_claude(TONE_CHECK, draft),
        call_claude(POLICY_CHECK, draft),
        call_claude(PII_CHECK, draft),
    )
    if any(r.flagged for r in (tone, policy, pii)):    # any-flag-wins aggregation
        return escalate_to_human(ticket, draft=draft)
    return draft
```

Routing keeps cheap queries cheap, the chain lets each prompt do one job, and the parallel checks add no extra latency beyond the slowest check.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If step B needs step A's output, it is a chain, not sectioning.
- **No fallback route.** A router with no "unknown" path forces odd inputs into the wrong handler.
- **Confusing sectioning with voting.** Sectioning splits *different* subtasks; voting repeats the *same* task for confidence.
- **Chaining without gates.** Errors compound silently; add cheap programmatic checks between steps.
- **Using an agent where one of these patterns suffices.** If the sequence or categories are known, code-controlled flow is cheaper and more predictable.

## Check yourself

1. Which pattern fits "draft a report, then translate it, then check formatting"?
2. Why might a router send some queries to a smaller model?
3. What is the difference between sectioning and voting?
4. What is a gate in a prompt chain?
5. Name two things you must define when you parallelise calls.

<details><summary>Answers</summary>

1. Prompt chaining: each step depends on the previous output, with optional gates such as the formatting check.
2. Easy, common queries do not need a large model, so routing them to a smaller, faster one cuts cost and latency while hard queries still get the stronger model.
3. Sectioning runs different independent subtasks at once; voting runs the same task multiple times and combines the results for higher confidence.
4. A programmatic check between steps (validation, threshold, schema test) that decides whether to proceed, retry or reroute.
5. An aggregation rule (merge, majority, any-flag-wins) and handling for failed or timed-out branches.

</details>

## Key takeaways

- Chaining: sequential, dependent steps with gates. Routing: classify, then specialise. Parallelisation: concurrent independent subtasks (sectioning) or repeated runs (voting).
- All three keep control flow in your code, so they are workflows, not agents.
- Always give a router a fallback, and evaluate it separately.
- Patterns compose; add complexity only when measurements justify it.
