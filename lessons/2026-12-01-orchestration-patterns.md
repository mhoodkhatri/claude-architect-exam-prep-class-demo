# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-01

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided that a workflow beats an agent for a task, you need building blocks to assemble it. Prompt chaining, routing and parallelisation are the three foundational patterns, and most production Claude systems are combinations of them. The exam expects you to pick the right pattern from a task description and to explain the trade-off it makes.

## Core concepts

### Prompt chaining

A task is decomposed into a **fixed sequence of steps**, where each LLM call processes the output of the previous one. Between steps you can add **gates**: programmatic checks that validate the intermediate result before continuing.

- **Use when** the task cleanly splits into subtasks and you want higher accuracy by making each call easier.
- **Trade-off**: you accept extra latency (calls run one after another) in exchange for focus and reliability per step.
- **Examples**: write an outline, check it against criteria, then write the document from the outline; generate marketing copy, then translate it.
- **Benefits of gates**: a bad intermediate result stops the chain early instead of flowing into later steps and compounding errors.

### Routing

An input is **classified first**, then sent to a specialised downstream prompt, tool set or model. This is separation of concerns: each handler can be tuned for one category without hurting the others.

- **Use when** there are distinct categories that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- **Examples**: triage customer queries into refund, technical support and general questions; send easy questions to a small, cheap model (such as Haiku) and hard ones to a larger model, balancing cost and quality.
- **Key risk**: a misroute sends the input to the wrong specialist. Include a fallback or "other" route, and evaluate the router on its own.

### Parallelisation

Several LLM calls run **at the same time** and their outputs are aggregated by code. There are two variations:

- **Sectioning**: split a task into **independent subtasks** that run in parallel. Example: one call answers the user while another screens the input for policy violations; or each file in a review is analysed separately.
- **Voting**: run the **same task several times** to get diverse outputs and combine them (majority vote, or any-flag-raises) for higher confidence. Example: several independent reviews of code for vulnerabilities.

- **Use when** subtasks are independent and you want speed, or when multiple perspectives raise confidence.
- **Trade-off**: lower latency than sequential calls, but cost is the sum of all calls (voting multiplies cost).

### Choosing between them

| Pattern | Shape | Optimises | Requires |
|---|---|---|---|
| Chaining | A → B → C | Accuracy per step | Task decomposes into ordered steps |
| Routing | Classify → one of N handlers | Specialisation, cost | Distinct, classifiable categories |
| Parallelisation | Fan out → aggregate | Latency or confidence | Independent subtasks or repeated attempts |

### Combining patterns

These patterns compose. A support system might **route** a ticket, run a **chain** (draft, check policy, polish) in the matching branch, and use **parallel** sectioning to run a safety screen alongside the draft. All of these remain workflows because code, not the model, controls the flow.

### Design guidance

- Make each step's input and output explicit (ideally structured, such as JSON), so stages are testable on their own.
- Put deterministic checks in code, not in another model call.
- Keep a single-call baseline and add structure only when it measurably helps.
- Handle failure per stage: retry, fall back or route to a human.

## Example

A customer-support pipeline combining all three patterns:

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # Routing: classify first
    category = await call_claude(ROUTER_PROMPT, ticket)  # "billing" | "technical" | "other"
    handler_prompt = HANDLERS.get(category, HANDLERS["other"])  # fallback route

    # Parallelisation (sectioning): draft and safety screen run concurrently
    draft, screen = await asyncio.gather(
        call_claude(handler_prompt, ticket),
        call_claude(SAFETY_SCREEN_PROMPT, ticket),
    )
    if screen.strip() != "OK":
        return escalate_to_human(ticket, reason=screen)

    # Prompt chaining with a gate: critique, then polish
    critique = await call_claude(CRITIQUE_PROMPT, draft)
    if "POLICY_VIOLATION" in critique:        # gate: deterministic check in code
        return escalate_to_human(ticket, reason=critique)
    return await call_claude(POLISH_PROMPT, draft + "\n" + critique)
```

Routing keeps each handler prompt small; parallel sectioning hides the latency of the safety screen; the chain with a gate stops a bad draft from being polished and sent.

## Common mistakes / exam traps

- **Chaining when steps are independent.** If subtasks do not depend on each other, run them in parallel; sequencing them only adds latency.
- **Confusing sectioning with voting.** Sectioning splits different subtasks; voting repeats the same task for confidence.
- **Routing with no fallback.** An unclassifiable or misclassified input needs an "other" route or escalation, not a forced guess.
- **Skipping gates in a chain.** Without intermediate validation, an early error silently propagates through every later step.
- **Calling any of these an "agent".** All three are workflows with predefined code paths; the model does not choose the flow.

## Check yourself

1. Which pattern would you use to send simple questions to a small model and complex ones to a larger model?
2. What is a gate in prompt chaining, and why use one?
3. What is the difference between sectioning and voting?
4. What is the main cost of prompt chaining, and what does it buy you?
5. Is a system that routes, chains and parallelises an agent? Explain.

<details><summary>Answers</summary>

1. Routing: classify the input's difficulty first, then dispatch to the appropriate model or prompt.
2. A gate is a programmatic check on an intermediate output between steps. It stops the chain early on a bad result so errors do not compound.
3. Sectioning runs different independent subtasks in parallel; voting runs the same task multiple times and aggregates the results for confidence.
4. Added latency, because calls run sequentially. It buys higher accuracy and easier debugging, since each call handles a simpler subtask.
5. No. It is a workflow: predefined code paths control the flow, even though several patterns are combined.

</details>

## Key takeaways

- Chaining trades latency for accuracy; add gates to catch errors between steps.
- Routing specialises handlers and controls cost, but needs an accurate classifier and a fallback route.
- Parallelisation reduces latency (sectioning) or raises confidence (voting) at the price of more total calls.
- The patterns compose, and the result is still a workflow because your code controls the flow.
