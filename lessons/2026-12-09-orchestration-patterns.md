# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-09

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you decide a task suits a workflow rather than an autonomous agent, you still have to shape that workflow. Three patterns cover most production pipelines: prompt chaining, routing and parallelisation. Knowing which one fits, and what each costs in latency, accuracy and complexity, is a core architect skill and a frequent exam scenario.

## Core concepts

### Prompt chaining

Decompose a task into a **sequence of steps**, where each LLM call processes the output of the previous one. Between steps you can add programmatic **gates**: code that checks the intermediate result and stops, retries or reroutes if it is wrong.

- **Use when** the task splits cleanly into fixed subtasks and you want higher accuracy by making each call easier.
- **Trade-off**: you accept extra latency (calls run one after another) in exchange for focused prompts and checkable intermediate outputs.
- **Typical shapes**: write an outline, check it against criteria, then write the document; generate copy, then translate it; extract data, validate it, then summarise.

The gate is the key idea. A chain without checks between steps just propagates early errors. Put cheap deterministic validation (schema checks, length limits, totals) between calls wherever you can.

### Routing

Classify the input first, then send it to a **specialised follow-up** path: a different prompt, tool set, or even a different model.

- **Use when** inputs fall into distinct categories that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- **Benefits**: separation of concerns, so each prompt stays small and tuned; optimising one category cannot degrade another.
- **Cost optimisation**: send easy, high-volume requests to a smaller, cheaper model and hard ones to a more capable model.
- **Typical shapes**: customer support triage (refund, technical, billing, general), or a query router choosing between a FAQ lookup and a deep-research path.

Routing is only as good as its classifier. Include a fallback route for "unknown/other", often a human or a general handler, and evaluate the router on its own.

### Parallelisation

Run LLM calls **at the same time** and combine results in code. It has two variants:

- **Sectioning**: split a task into **independent subtasks** that run concurrently (for example, one call checks a document for policy violations while another answers the user's question, or each section of a long report is analysed separately).
- **Voting**: run the **same task multiple times** and aggregate (majority vote, or any-flag-wins) to raise confidence, for example several independent reviews of code for vulnerabilities.

- **Use when** subtasks are independent and you want speed, or when you need multiple perspectives for higher confidence.
- **Trade-off**: lower latency than a sequential chain, but higher total token cost, plus you need an aggregation step and a policy for partial failures.
- **Key requirement**: the branches must not depend on each other's output. If B needs A's result, that is a chain, not parallel work.

### Choosing between them

| Situation | Pattern |
|---|---|
| Fixed ordered steps, each building on the last | Chaining |
| Different input types need different handling | Routing |
| Independent subtasks, or you want redundancy | Parallelisation |

### Composing patterns

These are building blocks. A support system might **route** by ticket type, run a **chain** (draft, policy-check, polish) for refunds, and **parallelise** a safety screen alongside the draft. Keep each stage observable and individually testable. Add complexity only when evaluation shows it improves outcomes.

## Example

A support pipeline combining all three. Python with the Anthropic SDK pseudo-helpers:

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # ROUTING: cheap model classifies the ticket
    category = await call_claude(ROUTER_PROMPT, ticket, model="small")  # refund | technical | other
    if category not in {"refund", "technical"}:
        return escalate_to_human(ticket)                                # fallback route

    # PARALLELISATION (sectioning): safety screen runs alongside drafting
    screen_task = asyncio.create_task(call_claude(SAFETY_PROMPT, ticket, model="small"))
    draft_task = asyncio.create_task(call_claude(DRAFT_PROMPTS[category], ticket, model="large"))
    screen, draft = await asyncio.gather(screen_task, draft_task)
    if "UNSAFE" in screen:
        return escalate_to_human(ticket)

    # PROMPT CHAINING with a gate: critique, then revise
    if not policy_check(draft):                                         # deterministic gate in code
        draft = await call_claude(REVISE_PROMPT, draft)
    return draft
```

Routing keeps prompts specialised and cost down, parallel calls hide the safety screen's latency, and the chain's gate catches policy errors before the reply is sent.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If one call needs another's output, it must be a chain. Parallel branches must be independent.
- **Chains with no gates.** Without intermediate checks, a bad first step silently corrupts everything after it.
- **No fallback route.** A router that must pick a category will misroute edge cases; always provide an "other/unknown" path.
- **Using voting or sectioning to "save cost".** Parallelisation reduces latency (or raises confidence), but total tokens usually go up.
- **Confusing routing with orchestrator-workers.** In routing, code picks one predefined path; in orchestrator-workers (next lesson) the model decides dynamically what subtasks to create.

## Check yourself

1. What is a "gate" in a prompt chain, and why add one?
2. Give two benefits of routing.
3. What is the difference between sectioning and voting?
4. A task needs step B to use the output of step A. Can you parallelise them?
5. Which pattern lets you send simple queries to a small model and hard ones to a larger model?

<details><summary>Answers</summary>

1. A programmatic check between steps (schema validation, rule check, score threshold) that decides whether to continue, retry or stop. It stops early errors from propagating.
2. Any two of: specialised, tuned prompts per category; optimising one category does not hurt others; cost savings by using cheaper models for easy inputs; easier independent evaluation.
3. Sectioning splits a task into different independent subtasks run concurrently; voting runs the same task several times and aggregates the outputs for confidence.
4. No. A dependency makes it a sequential chain; parallelisation requires independent branches.
5. Routing: classify the input, then dispatch to the appropriate model and prompt.

</details>

## Key takeaways

- Chaining trades latency for accuracy by splitting a task into checked, focused steps.
- Routing classifies first and specialises after; always include a fallback route and evaluate the classifier.
- Parallelisation (sectioning or voting) cuts latency or raises confidence but needs independent branches and costs more tokens.
- Combine patterns as building blocks, adding complexity only when evaluations justify it.
