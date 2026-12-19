# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-20

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

The previous lesson said to prefer fixed workflows when the steps are known. Three patterns cover most of those workflows: prompt chaining, routing and parallelisation. Knowing which one fits a task lets you build systems that are cheaper, faster and easier to test than a general agent. The exam often describes a scenario and asks you to pick the right pattern.

## Core concepts

### Prompt chaining

A task is split into a **sequence of steps**. Each Claude call processes the output of the previous one, and your code can insert **gates**: programmatic checks between steps that stop, retry or reroute if something is wrong.

Use it when the task decomposes cleanly into fixed subtasks and you want higher accuracy by making each call easier, accepting more latency.

Typical chains:
- Draft marketing copy, then translate it.
- Write an outline, check the outline against criteria (gate), then write the document from the outline.
- Extract data, validate it in code (gate), then summarise it.

Why it works: each call has a narrow focus, so prompts are simpler and each stage can be evaluated on its own. The gate catches errors early, before they propagate into later steps.

### Routing

An input is **classified**, then sent to a specialised handler (a prompt, a model, a tool set or a whole sub-workflow). This separates concerns so one prompt does not have to serve every case, and optimising for one input type does not hurt another.

Use it when there are **distinct categories** that are better handled separately and classification can be done accurately (by an LLM or by a traditional classifier or rules).

Typical uses:
- Customer support: refund, technical issue, general question each get their own prompt and tools.
- Cost control: send easy, common questions to a smaller, faster model and hard ones to a more capable model.
- Safety: route sensitive requests to a stricter handler or a human.

Key design points: include a sensible **fallback route** for unclear inputs, and evaluate the router itself, because a misrouted request is wrong however good the handler is.

### Parallelisation

Several calls run **at the same time**, and code aggregates the results. It has two main variants:

- **Sectioning**: split a task into **independent subtasks** and run them concurrently. Example: one call screens a user message for policy violations while another answers it; or review a long document section by section.
- **Voting**: run the **same task several times** to get diverse outputs or higher confidence. Example: three independent reviews of code for vulnerabilities, flagging if any (or a majority) finds one.

Use it when subtasks are independent and you want speed, or when you need multiple perspectives for confidence. Tasks with many aspects often do better when each aspect gets its own focused call rather than one overloaded prompt.

Limits: the subtasks must not depend on each other's output (otherwise it is a chain), and cost scales with the number of calls. Handle partial failure explicitly: decide what happens if one of five parallel calls errors.

### Choosing between them

| Situation | Pattern |
|---|---|
| Step B needs the output of step A | Prompt chaining |
| Different input types need different handling | Routing |
| Independent pieces can be done at once | Parallelisation (sectioning) |
| Need confidence or diverse opinions on one task | Parallelisation (voting) |

### Combining patterns

They compose. A support system might route a ticket to a category, run a chain within that category, and parallelise a guardrail check alongside the answer. Keep each pattern's role clear so you can test it separately.

## Example

A claims-processing pipeline combining all three:

```python
import asyncio

async def handle_claim(text: str) -> dict:
    kind = await classify(text)                      # ROUTING: auto / home / health / unknown
    if kind == "unknown":
        return route_to_human(text)                  # fallback route

    # PARALLELISATION (sectioning): independent checks run together
    fraud, coverage = await asyncio.gather(
        check_fraud_signals(text),
        check_policy_coverage(text, kind),
    )

    # PROMPT CHAINING with a gate
    facts = await extract_facts(text, kind)          # step 1
    if not valid_schema(facts):                      # gate in code
        return route_to_human(text, reason="bad extraction")
    return await draft_decision(facts, fraud, coverage)  # step 2 uses earlier outputs
```

Routing picks the handler, two independent checks run concurrently, and a chain with a code gate produces the decision. Nothing here needs the model to decide the control flow.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If a call needs another's output, it must be a chain; running it in parallel gives wrong or empty inputs.
- **No gates in a chain.** Without checks between steps, an early error flows silently into every later step.
- **Routing without a fallback or router evaluation.** Ambiguous inputs get forced into a wrong category, and nobody measures the classifier.
- **Confusing sectioning with voting.** Sectioning splits *different* subtasks; voting repeats the *same* task for confidence.
- **Using an agent where one of these patterns fits.** If the categories or steps are known, use a pattern; reserve agents for open-ended paths.

## Check yourself

1. What is a "gate" in a prompt chain, and why add one?
2. A support bot must handle billing, technical and account questions with different tools. Which pattern?
3. You must check a long contract for five unrelated risk types. Which pattern and variant?
4. What is the difference between sectioning and voting?
5. Name two things to design for in a routing system besides the handlers.

<details><summary>Answers</summary>

1. A programmatic check between steps (for example schema validation or a criteria check) that stops, retries or reroutes on failure, so errors are caught before they propagate.
2. Routing: classify the question and send it to a specialised handler with its own prompt and tools.
3. Parallelisation, sectioning: each risk type is an independent subtask, so run focused calls concurrently and aggregate.
4. Sectioning splits a task into different independent subtasks; voting runs the same task multiple times to gain confidence or diversity.
5. A fallback route for unclear inputs, and evaluation of the router's classification accuracy (also cost and latency trade-offs, such as sending easy cases to a smaller model).

</details>

## Key takeaways

- Chaining: sequential steps with gates; trade latency for accuracy.
- Routing: classify, then specialise; always have a fallback and test the classifier.
- Parallelisation: sectioning for independent subtasks, voting for confidence.
- Patterns combine, and all of them keep control flow in your code rather than the model's.
