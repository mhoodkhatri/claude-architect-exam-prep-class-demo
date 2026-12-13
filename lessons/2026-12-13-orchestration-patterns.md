# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-13

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow, you need building blocks to compose it. Prompt chaining, routing and parallelisation are the three foundational patterns, and most production Claude pipelines are combinations of them. The exam expects you to pick the right pattern from a task description and to explain the trade-off it makes.

## Core concepts

### Prompt chaining

A task is decomposed into a **fixed sequence of steps**. Each call processes the output of the previous one. Between steps you can insert **programmatic gates**: code that checks the intermediate result and stops, retries or reroutes if it is wrong.

- Best when the task splits cleanly into subtasks and you want **higher accuracy by making each call simpler**, accepting extra latency.
- Examples: outline, then check the outline, then write the document; draft marketing copy, then translate it.
- Gates catch errors early, before they propagate down the chain.
- Each stage can be tested and tuned independently.

### Routing

An initial step **classifies the input** and directs it to a specialised downstream path (a different prompt, tool set, or model).

- Best when there are **distinct categories** that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- Without routing, optimising for one input type tends to hurt others, and one prompt becomes bloated with special cases.
- Examples: sending refund, technical and billing questions to different prompts; sending easy questions to a small, cheap model (Haiku-class) and hard ones to a larger model.
- The router must have a sensible **fallback** (an "other" or "unclear" route, often to a human or a general handler).

### Parallelisation

Several LLM calls run **at the same time**, and their outputs are aggregated by code. Two variants:

- **Sectioning**: split a task into **independent subtasks** run concurrently (for example, one call screens content for policy violations while another answers the user's question; or each document in a batch is summarised separately).
- **Voting**: run the **same task several times** to get diverse outputs or higher confidence (for example, three independent reviews of code for vulnerabilities, flagging if any or a majority object).

Use it for **speed** (independent pieces finish together) or **confidence** (multiple perspectives). It only works when the pieces really are independent: if call B needs call A's output, that is a chain, not a parallel step.

### Choosing between them

| Situation | Pattern |
|---|---|
| Steps depend on each other in order | Prompt chaining |
| Input types need different handling | Routing |
| Independent subtasks, or need several opinions | Parallelisation |

### Combining patterns

They compose. A support system might route a ticket by category, run a chain (draft, policy check, tone edit) on the chosen path, and in parallel run a separate guardrail call on the draft. All of this is still a **workflow**: your code owns the control flow, as covered in the previous lesson.

### Trade-offs to reason about

- **Latency**: chains add latency per step; parallel calls cut wall-clock time but not total token cost.
- **Cost**: voting multiplies cost by the number of runs; routing to a smaller model reduces it.
- **Accuracy**: chains and gates improve it by narrowing each call's job; voting improves confidence.
- **Error handling**: decide what a failed gate, a low-confidence route, or a failed parallel branch does (retry, fallback, human review).

## Example

A claims-intake pipeline combining all three:

```python
import asyncio

async def handle_claim(text: str) -> dict:
    # Routing: classify first
    kind = await call_claude(ROUTER_PROMPT, text)     # "auto" | "home" | "health" | "unclear"
    if kind == "unclear":
        return route_to_human(text)

    # Parallelisation (sectioning): independent checks run together
    fields, fraud_flag = await asyncio.gather(
        call_claude(EXTRACT_PROMPTS[kind], text),
        call_claude(FRAUD_SCREEN_PROMPT, text),
    )

    # Prompt chaining with a gate
    if not required_fields_present(fields):           # deterministic gate in code
        return route_to_human(text, reason="missing fields")
    summary = await call_claude(SUMMARY_PROMPT, fields)
    return {"kind": kind, "fields": fields, "fraud": fraud_flag, "summary": summary}
```

The router keeps each prompt specialised, the two independent checks run concurrently, and the gate stops bad data before the summary step. The control flow is entirely in code.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If one call needs another's output, it must be a chain.
- **Routing with no fallback.** Misclassified or ambiguous inputs need an "unclear" path, not a forced guess.
- **Skipping gates in a chain.** Without validation between steps, an early error is silently amplified by every later call.
- **Confusing sectioning with voting.** Sectioning splits *different* subtasks; voting repeats the *same* task for confidence.
- **Calling these patterns "agents".** They are workflows: predefined code paths, not the model deciding its own steps.

## Check yourself

1. Which pattern fits "draft a report, verify it against a checklist, then reformat it"?
2. What problem does routing solve that a single large prompt handles poorly?
3. Distinguish sectioning from voting.
4. Why can parallelisation reduce latency but not total cost?
5. What should a router do with an input it cannot confidently classify?

<details><summary>Answers</summary>

1. Prompt chaining, ideally with a programmatic gate after the verification step.
2. It lets each category get a specialised prompt, tools or model, so optimising for one input type does not degrade the others and the prompt avoids special-case bloat.
3. Sectioning runs different independent subtasks concurrently; voting runs the same task multiple times and aggregates results for confidence.
4. Calls run at the same time, so wall-clock time falls, but every call still consumes its own tokens, so total cost is the same or higher.
5. Send it to a fallback route, such as a general handler or human review, rather than forcing a guess.

</details>

## Key takeaways

- Chaining: fixed sequential steps with gates, trading latency for accuracy.
- Routing: classify, then specialise; always include a fallback.
- Parallelisation: sectioning for independent subtasks, voting for confidence; only for truly independent work.
- The patterns combine freely and are all workflows, with control flow in your code.
