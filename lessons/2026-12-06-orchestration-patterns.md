# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-06

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you decide a task suits a workflow (previous lesson), you need building blocks to assemble it. Prompt chaining, routing and parallelisation are the three core patterns, and most production Claude pipelines are combinations of them. The exam tests whether you can match a described task to the right pattern and spot when a pattern is misapplied.

## Core concepts

### Prompt chaining

A task is decomposed into a **fixed sequence of steps**, where each LLM call processes the output of the previous one. Between steps you can insert programmatic **gates**: code checks that validate the intermediate result before continuing.

- **Use when** the task cleanly splits into subtasks and you want to trade latency for accuracy by making each call easier.
- **Typical examples**: write marketing copy, then translate it; draft an outline, check the outline against criteria, then write the document.
- **Why it helps**: each step has a narrow prompt, so it is easier to write, test and debug. Errors are caught early by gates rather than surfacing at the end.
- **Cost**: latency adds up, since steps run one after another.

### Routing

An input is **classified first**, then sent to a specialised downstream prompt, tool set or model. This separates concerns so that optimising for one input type does not harm another.

- **Use when** inputs fall into distinct categories that need different handling, and classification can be done accurately (by an LLM or a traditional classifier).
- **Typical examples**: customer support queries split into refund, technical issue and general question; easy questions go to a small, fast model (such as Haiku) and hard ones to a larger model.
- **Why it helps**: specialised prompts are shorter and sharper, and you can match cost to difficulty.
- **Risk**: a wrong classification sends the input down the wrong path. Include a fallback or "other" route, and evaluate the router on its own.

### Parallelisation

Independent work runs **at the same time**, and results are aggregated by code. It has two common variants:

- **Sectioning**: split a task into independent subtasks that run concurrently. Example: review one pull request for security, performance and style with three separate prompts, then merge the reports.
- **Voting**: run the **same task several times** and combine outputs for higher confidence. Example: three independent reviews of code for vulnerabilities, flagging if any (or a majority) report an issue.

- **Use when** subtasks do not depend on each other (speed gain), or when multiple perspectives raise confidence.
- **Why it helps**: wall-clock latency approaches that of the slowest branch, and each call can focus on one aspect.
- **Cost**: total tokens go up; you are buying speed or confidence with spend.

### How to choose

| Signal in the task | Pattern |
|---|---|
| Steps depend on previous outputs, order is fixed | Prompt chaining |
| Different input types need different handling | Routing |
| Subtasks are independent and latency matters | Parallelisation (sectioning) |
| One high-stakes judgement needs more confidence | Parallelisation (voting) |

The deciding question for parallelisation versus chaining is **dependency**: if step B needs step A's output, they must be chained; if not, they can run in parallel.

### Combining patterns

Patterns compose. A common design: route the request by type, run a chain for each route, and inside one stage fan out to parallel calls. Keep each piece simple and measurable. Add complexity only when evaluation shows it improves results.

## Example

A support-ticket system: route, then chain, with a parallel check.

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # Routing: classify first
    category = await call_claude(ROUTER_PROMPT, ticket)   # "billing" | "technical" | "other"
    if category not in ROUTES:
        category = "other"                                # fallback route

    # Prompt chaining: draft -> gate -> polish
    draft = await call_claude(ROUTES[category].draft_prompt, ticket)
    if len(draft) < 50 or "TODO" in draft:                # programmatic gate
        return escalate_to_human(ticket, draft)

    # Parallelisation (sectioning): independent checks run concurrently
    tone, policy, pii = await asyncio.gather(
        call_claude(TONE_CHECK, draft),
        call_claude(POLICY_CHECK, draft),
        call_claude(PII_CHECK, draft),
    )
    if not all(r == "pass" for r in (tone, policy, pii)):
        return escalate_to_human(ticket, draft)

    return await call_claude(POLISH_PROMPT, draft)        # final chain step
```

Routing picks the path, the chain builds the reply with a gate, and the three checks are independent so they run in parallel.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If the second call needs the first call's output, it cannot run concurrently; that is a chain.
- **Routing without a fallback.** An unexpected category or misclassification should hit a default route or a human, not crash or guess.
- **Skipping gates in a chain.** Without validation between steps, an early error is silently amplified by every later step.
- **Confusing voting with sectioning.** Sectioning splits *different* subtasks; voting repeats the *same* task for confidence.
- **Assuming parallel is cheaper.** It reduces latency, not cost; total tokens usually rise.

## Check yourself

1. What is the key difference between prompt chaining and parallelisation?
2. What is a "gate" in a prompt chain, and why use one?
3. A system sends easy FAQs to Haiku and complex disputes to a larger model. Which pattern is this?
4. Distinguish sectioning from voting with one example each.
5. Why should a router have a fallback route?

<details><summary>Answers</summary>

1. Chaining runs steps sequentially, each depending on the previous output; parallelisation runs independent calls concurrently and aggregates the results.
2. A programmatic check between steps that validates the intermediate output so errors are caught early rather than compounding.
3. Routing: classify the input, then send it to a model or prompt suited to its difficulty or type.
4. Sectioning: security, performance and style reviews of one PR run as separate parallel prompts. Voting: run the same vulnerability review three times and flag if a majority (or any) report an issue.
5. Classification can be wrong or an input can match no category; a fallback (default route or human escalation) keeps the system safe and predictable.

</details>

## Key takeaways

- Chaining: fixed sequence with gates, trading latency for accuracy.
- Routing: classify first, then specialise; always include a fallback.
- Parallelisation: sectioning for independent subtasks, voting for confidence; it buys speed or certainty with extra tokens.
- Choose by dependency and input variety, and combine patterns only when evaluation justifies it.
