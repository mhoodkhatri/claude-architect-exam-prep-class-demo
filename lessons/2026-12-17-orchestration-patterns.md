# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-17

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you decide a task suits a workflow (see the previous lesson), you still need to choose its shape. Three building blocks cover most production pipelines: prompt chaining, routing and parallelisation. Knowing which one fits a task lets you cut latency, control cost and keep each step testable, and the exam often presents a scenario and asks you to pick the right pattern.

## Core concepts

### Prompt chaining

A task is split into a **fixed sequence of steps**, where each Claude call consumes the output of the previous one. Between steps you can add programmatic **gates**: code that checks the intermediate result and stops, retries or escalates if it is wrong.

Use it when:
- The task decomposes cleanly into subtasks (draft, then critique, then translate).
- A single prompt is doing too much and accuracy suffers.
- You are willing to trade **latency for accuracy**, because each call is simpler and easier to get right.

Strengths: each step has a narrow prompt, can be evaluated separately, and failures are easy to locate. Weakness: total latency is the sum of all steps, and an early error propagates unless a gate catches it.

### Routing

A **classifier step** inspects the input and sends it to one of several specialised paths, each with its own prompt, tools or even model.

Use it when:
- Inputs fall into **distinct categories** that need different handling (billing question, technical bug, refund request).
- A single prompt covering every category would be long and would perform worse on each.
- You want to **match model to difficulty**: send easy queries to a small, fast model and hard ones to a more capable model, controlling cost.

The router can be an LLM call, a cheap classifier, or plain code (keyword or metadata rules). Prefer deterministic code when the category is already known from the data. Always include a **fallback route** for inputs that match nothing, such as a general handler or a human queue.

### Parallelisation

Independent work runs **at the same time**, and results are aggregated by code. It has two common variants:

- **Sectioning**: split a task into independent subtasks and run them concurrently (review each file of a pull request, summarise each document in a batch, run separate checks such as safety screening alongside answer generation).
- **Voting**: run the **same task several times** and compare outputs to raise confidence (several independent reviews of code for vulnerabilities, with a flag raised if any or a majority agree).

Use it when subtasks do not depend on one another, when you need speed, or when multiple perspectives improve reliability. Strengths: lower wall-clock latency than a chain. Costs: more total tokens, rate-limit pressure, and the need for an aggregation step.

### Choosing between them

| Situation | Pattern |
|---|---|
| Steps depend on each other in order | Chaining |
| Different input types need different handling | Routing |
| Independent subtasks, or need for consensus | Parallelisation |
| A step's output must be verified before continuing | Chaining with a gate |

### Combining patterns

They compose. A support system may **route** a ticket by category, run a **chain** (look up the account, draft a reply, check tone) on the chosen path, and **parallelise** a policy check alongside the draft. Keep each pattern simple and add the next only when evaluation shows a need.

### Design guidance that applies to all three

- Pass **structured intermediate data** (JSON with a defined schema) between steps rather than free text, so code can validate it.
- Put **validation in code** where possible: schema checks, arithmetic, permission rules.
- Set **timeouts, retries and a defined failure path** for each step.
- Evaluate each stage on its own test set, not just the end result.

## Example

A pipeline for incoming customer emails that combines all three patterns:

```python
import asyncio

async def handle_email(email: str) -> dict:
    # Routing: cheap classifier decides the path
    category = await call_claude(ROUTER_PROMPT, email, model="small-fast-model")
    if category not in HANDLERS:
        return escalate_to_human(email, reason="unrecognised category")

    # Parallelisation (sectioning): independent checks run together
    facts, safety = await asyncio.gather(
        call_claude(EXTRACT_FACTS_PROMPT, email),
        call_claude(SAFETY_SCREEN_PROMPT, email),
    )
    if safety["flagged"]:
        return escalate_to_human(email, reason="safety screen")

    # Prompt chaining: draft, then gate, then polish
    draft = await call_claude(HANDLERS[category], facts)
    if not passes_policy_check(draft):          # deterministic gate in code
        return escalate_to_human(email, reason="policy check failed")
    return await call_claude(TONE_PROMPT, draft)
```

The router keeps prompts specialised, the parallel stage cuts latency because the two calls are independent, and the chain with a gate catches bad drafts before they reach the customer.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If step B needs step A's output, they cannot run concurrently; that is a chain.
- **Routing with no fallback.** An unexpected input type with no default path fails silently or lands in the wrong handler.
- **Using an LLM router where code would do.** If a field already identifies the category, a deterministic rule is cheaper, faster and fully predictable.
- **Confusing sectioning with voting.** Sectioning splits *different* subtasks; voting repeats the *same* task for confidence.
- **Chaining without gates.** Errors from an early step flow downstream and are amplified; validate intermediate outputs.

## Check yourself

1. Which pattern fits a task made of ordered steps where each uses the previous output, and what do you add to catch early errors?
2. A help desk receives billing questions, bug reports and refund requests that each need a different prompt and tools. Which pattern?
3. What is the difference between sectioning and voting?
4. Name two costs of parallelisation compared with a single call.
5. Why might you route easy queries to a smaller model?

<details><summary>Answers</summary>

1. Prompt chaining; add programmatic gates (validation checks) between steps so bad intermediate output is stopped, retried or escalated.
2. Routing: classify the input, then send it to a specialised prompt/tool path, with a fallback route for unmatched inputs.
3. Sectioning runs different, independent subtasks concurrently; voting runs the same task multiple times and compares results to increase confidence.
4. Any two of: more total tokens and cost; greater rate-limit pressure; an extra aggregation step; more complex error handling.
5. It lowers cost and latency for simple inputs while reserving the more capable (more expensive) model for hard ones.

</details>

## Key takeaways

- Chaining: ordered, dependent steps, with gates between them; trades latency for accuracy.
- Routing: classify, then specialise; always provide a fallback and prefer code over an LLM when the category is known.
- Parallelisation: sectioning for independent subtasks, voting for confidence; faster but costs more tokens.
- The patterns compose, so start simple and add structure only when evaluation shows it helps.
