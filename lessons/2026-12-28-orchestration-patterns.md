# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-28

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

The previous lesson said to prefer workflows when the steps are known. This lesson covers the three workflow building blocks you will use most: prompt chaining, routing and parallelisation. Nearly every production Claude pipeline is some combination of them, and the exam expects you to pick the right one from a task description and to explain the trade-off it makes between accuracy, latency and cost.

## Core concepts

### Prompt chaining

A task is split into a **fixed sequence of steps**. Each LLM call processes the output of the previous one. Between steps you can add **gates**: programmatic checks (schema validation, length limits, a regex, a small classifier call) that stop the chain or divert it if the intermediate result is bad.

- **Use when** the task decomposes cleanly into subtasks and you want higher accuracy by making each call easier.
- **Trade-off**: you spend extra latency (calls run one after another) to get a simpler, more focused prompt at each stage.
- **Typical shapes**: outline then draft then edit; extract then validate then summarise; write code then review it; generate in English then translate.

Why it works: a focused prompt with one job is easier for the model to follow and easier for you to test than one giant prompt that does everything.

### Routing

An initial step **classifies the input** and sends it to a specialised downstream path: a different prompt, a different tool set, or a different model.

- **Use when** there are distinct categories that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- **Benefits**: separation of concerns, so you can tune one prompt per category without hurting others. It also optimises cost: send easy queries to a small, fast model (such as Haiku) and hard ones to a larger model.
- **Typical shapes**: customer support (refund, technical issue, general question); difficulty-based model selection; routing to the right domain expert prompt.
- **Design point**: include a sensible fallback or "other" route, and log the router's decisions so you can measure its accuracy. A wrong route usually fails silently.

### Parallelisation

Several LLM calls run **at the same time**, and their outputs are combined by code. Two variants:

1. **Sectioning**: split a task into **independent subtasks** and run them concurrently. Example: one call answers the user while another screens the input for policy violations; or each document in a batch is analysed separately.
2. **Voting**: run the **same task several times** (often with different prompts or temperatures) and aggregate, for example by majority vote or by requiring all to agree. Example: several reviewers check code for vulnerabilities; flag if any one finds an issue.

- **Use when** subtasks are independent (speed), or when you need multiple perspectives or higher confidence (accuracy).
- **Trade-off**: lower latency than doing the same work sequentially, but the same or higher total token cost. Voting multiplies cost deliberately.
- **Requirement**: the subtasks must not depend on each other's output. If B needs A's result, that is a chain, not parallel work.

### Choosing between them

| Situation | Pattern |
|---|---|
| Fixed ordered steps, each building on the last | Chaining |
| Different kinds of input need different handling | Routing |
| Independent pieces of work, or you want several opinions | Parallelisation |

### Combining patterns

They compose. A support system might **route** a ticket by category, run a **chain** (draft reply, then policy check) for the chosen category, and **parallelise** a guardrail screen alongside the draft. All of this is still a workflow: your code owns the control flow.

### Practical engineering notes

- Pass structured data (JSON) between steps so downstream code can validate it.
- Keep gates deterministic wherever possible.
- Each stage should be evaluated on its own test set, which is a major advantage over a single monolithic prompt.
- Set timeouts and handle partial failure in parallel branches (decide up front whether one failed branch fails the whole job).

## Example

A support pipeline that routes, then chains, with a parallel guardrail.

```python
import asyncio

async def handle_ticket(text: str) -> str:
    # Routing: cheap model classifies the ticket
    category = await call_claude(ROUTER_PROMPT, text, model="haiku")
    if category not in HANDLERS:
        category = "general"                      # fallback route

    # Parallelisation (sectioning): draft and safety screen run together
    draft_task = asyncio.create_task(chain_for(category, text))
    screen_task = asyncio.create_task(call_claude(SCREEN_PROMPT, text, model="haiku"))
    draft, screen = await asyncio.gather(draft_task, screen_task)

    if screen.strip() == "UNSAFE":
        return escalate_to_human(text)
    return draft

async def chain_for(category: str, text: str) -> str:
    # Prompt chaining with a gate
    facts = await call_claude(HANDLERS[category].extract_prompt, text)
    if not valid_json(facts):                     # gate: deterministic check
        return escalate_to_human(text)
    return await call_claude(HANDLERS[category].reply_prompt, facts)
```

Here routing picks the path, the chain makes each prompt simple and gated, and sectioning keeps latency close to that of the slower branch rather than the sum of both.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If step B needs A's output, running them concurrently is impossible; that is chaining.
- **Using an agent for what is really a router.** If the categories are known and few, a classifier plus fixed paths is cheaper and more predictable.
- **No fallback route.** Unclassifiable inputs get sent to the wrong specialist. Always include a default or human-escalation path.
- **Confusing sectioning with voting.** Sectioning splits *different* subtasks for speed; voting repeats the *same* task for confidence.
- **Assuming parallel means cheaper.** It reduces latency, not tokens. Voting increases cost.

## Check yourself

1. What is a "gate" in a prompt chain, and why add one?
2. A system sends simple FAQ questions to a small model and complex ones to a larger model. Which pattern is this?
3. Distinguish sectioning from voting.
4. Why does parallelisation reduce latency but not necessarily cost?
5. A task needs summarise, then translate the summary, then format it as a report. Which pattern, and could you parallelise it?

<details><summary>Answers</summary>

1. A programmatic check between steps (validation, length check, small classifier) that verifies the intermediate output and stops or diverts the chain if it fails. It catches errors early instead of passing bad data downstream.
2. Routing: an initial classification step directs inputs to different handling, here chosen by difficulty to optimise cost.
3. Sectioning splits a task into different independent subtasks run concurrently; voting runs the same task multiple times and aggregates the results for higher confidence.
4. Calls run at the same time, so wall-clock time is about that of the slowest call, but every call still consumes tokens, so total cost is the same or higher (voting is higher).
5. Prompt chaining, because each step depends on the previous output. It cannot be parallelised (unless you have many documents, in which case each document's chain can run in parallel with the others).

</details>

## Key takeaways

- Chaining trades latency for accuracy by giving each call one focused job, with gates between steps.
- Routing separates concerns and optimises cost by sending each input to a specialised path or model; always include a fallback.
- Parallelisation has two forms: sectioning (independent subtasks, for speed) and voting (repeat for confidence).
- These patterns compose, and all remain workflows because code controls the flow.
