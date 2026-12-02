# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-02

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow rather than an agent, you still have to choose how to wire the calls together. Three patterns cover most production pipelines: prompt chaining, routing and parallelisation. Picking the right one controls accuracy, latency and cost, and the exam often describes a scenario and asks which pattern fits.

## Core concepts

### Prompt chaining

Prompt chaining splits a task into a **fixed sequence of steps**, where each Claude call processes the output of the previous one. Code between steps can add **gates**: programmatic checks that stop the chain, retry or route to a human if an intermediate result is bad.

Use it when:
- The task decomposes cleanly into ordered subtasks (outline, then check, then draft).
- You are willing to trade **latency for accuracy**, because each call has an easier, narrower job.
- You want to validate intermediate output before spending more tokens.

Typical examples: generate marketing copy, then translate it; write a document outline, verify it against criteria, then write the document.

### Routing

Routing **classifies an input and sends it to a specialised handler**: a different prompt, tool set, or even a different model. It separates concerns so that optimising for one input type does not degrade another.

Use it when:
- Inputs fall into **distinct categories** that are better handled separately (billing question, technical fault, refund request).
- A classifier can be accurate, whether that is an LLM call or a conventional model or rules.
- You want **cost control**: send easy queries to a small, fast model (such as Haiku) and hard ones to a larger model.

The router is the critical component. A misrouted request gets the wrong specialist, so evaluate the classifier on its own and give it an "other / unclear" path that goes to a general handler or a human.

### Parallelisation

Parallelisation runs several LLM calls **at the same time** and combines the results with code. It has two main variants:

- **Sectioning**: split a task into **independent subtasks** that run concurrently (for example, review a pull request for security, style and performance in three separate calls, or run the answer generation and a guardrail check side by side).
- **Voting**: run the **same task several times** and aggregate (majority vote, or any-flag-blocks) to get higher confidence, such as several independent prompts judging whether code is vulnerable.

Use it when:
- Subtasks do not depend on each other, so concurrency reduces **wall-clock latency**.
- Several focused calls beat one call juggling many concerns.
- You need multiple perspectives or higher confidence for a high-stakes decision.

Cost note: parallel calls do not reduce token cost; voting multiplies it. The benefit is speed and focus.

### How to choose

| Situation | Pattern |
|---|---|
| Steps depend on the previous output, in fixed order | Chaining |
| Different input types need different handling | Routing |
| Independent subtasks, or you want consensus | Parallelisation |

### Combining patterns

These are building blocks. A support system might route a ticket by type, then run a chain for each route, with a parallel guardrail check on every response. Keep each piece simple and independently testable.

### Gates and failure handling

In every pattern, the code between calls is where reliability comes from: validate schemas, check totals, enforce length, and decide what happens on failure (retry once, fall back, escalate). Do not hand these checks to the model when code can do them deterministically.

## Example

A support assistant that combines all three patterns:

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # Routing: classify, then dispatch to a specialised prompt
    category = await call_claude(ROUTER_PROMPT, ticket, model="haiku")
    if category not in HANDLERS:
        return escalate_to_human(ticket, reason="unclear category")
    handler_prompt = HANDLERS[category]

    # Prompt chaining: draft, then check against policy, with a gate
    draft = await call_claude(handler_prompt, ticket)
    review = await call_claude(POLICY_CHECK_PROMPT, draft)
    if "FAIL" in review:
        draft = await call_claude(REVISE_PROMPT, draft + "\n" + review)

    # Parallelisation (sectioning): independent guardrail checks run together
    pii, tone = await asyncio.gather(
        call_claude(PII_CHECK_PROMPT, draft),
        call_claude(TONE_CHECK_PROMPT, draft),
    )
    if "FAIL" in (pii, tone):
        return escalate_to_human(ticket, reason="guardrail failed")
    return draft
```

Routing keeps prompts specialised and cheap, the chain improves quality with a gate, and the parallel checks add safety without adding serial latency.

## Common mistakes / exam traps

- **Using chaining when subtasks are independent.** If step B does not need step A's output, run them in parallel to cut latency.
- **Using parallelisation when steps depend on each other.** Concurrency cannot help a task that must wait for a prior result.
- **Routing without a fallback.** A router with no "unclear" path forces bad guesses; add an escalation route.
- **Assuming parallel means cheaper.** It reduces wall-clock time, not tokens; voting increases cost.
- **Confusing the variants of parallelisation.** Sectioning splits *different* subtasks; voting repeats the *same* task for confidence.

## Check yourself

1. Which pattern fits a task where each step needs the previous step's output, in a fixed order?
2. Why might you route simple queries to a smaller model?
3. What is the difference between sectioning and voting?
4. Where do gates belong in a prompt chain, and what do they do?
5. A request must be checked for security, style and performance issues, none of which depend on the others. Which pattern and variant?

<details><summary>Answers</summary>

1. Prompt chaining.
2. Routing lets easy inputs go to a cheaper, faster model while hard inputs go to a more capable one, reducing cost and latency without hurting quality.
3. Sectioning runs different independent subtasks concurrently; voting runs the same task multiple times and aggregates the results for confidence.
4. Between steps, in code. They validate an intermediate result and decide whether to continue, retry, fall back or escalate.
5. Parallelisation, sectioning variant: three independent checks run concurrently.

</details>

## Key takeaways

- Chaining: ordered steps with gates, trading latency for accuracy.
- Routing: classify, then dispatch to specialised handlers; always provide an unclear/escalation path.
- Parallelisation: sectioning for independent subtasks, voting for confidence; it saves time, not tokens.
- Combine the patterns as building blocks, and keep validation in deterministic code between calls.
