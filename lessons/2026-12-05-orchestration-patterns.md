# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-05

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you decide a task suits a workflow, you still have to choose its shape. Three patterns cover most production pipelines: chaining steps in sequence, routing inputs to specialised handlers, and running independent work in parallel. Knowing which one fits the task's structure lets you build systems that are cheaper, faster and easier to test than a single sprawling prompt or an unconstrained agent.

## Core concepts

### Prompt chaining

Decompose a task into a **fixed sequence of steps**, where each LLM call processes the output of the previous one. Between steps you can add programmatic **gates**: code checks that verify the intermediate result before continuing.

- **Use when** the task splits cleanly into subtasks and you want accuracy over latency. Each call is simpler, so each is more likely to be right.
- **Trade-off**: you spend extra latency (calls run one after another) to buy reliability and debuggability.
- **Typical shapes**: draft, then critique, then rewrite; extract an outline, check it against rules, then write the document; translate, then verify tone.
- **Gates matter**: a cheap validation (schema check, length limit, "does the outline contain all required sections?") stops a bad intermediate result from poisoning later steps. On failure, retry, fall back or escalate.

### Routing

A **classifier step** inspects the input and directs it to one of several specialised downstream paths, each with its own prompt, tools or even model.

- **Use when** the inputs fall into distinct categories that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- **Benefits**: focused prompts per category (no single prompt trying to handle everything), and **cost control**, since easy or common queries can go to a smaller, cheaper model while hard ones go to a more capable one.
- **Typical shapes**: customer support triage (refund, technical, billing, general), question difficulty routing, language or document-type routing.
- **Key risk**: a misrouted input goes down the wrong path with the wrong prompt. Include a sensible default or "other/unsure" route, often to a human or a general handler, and evaluate the router on its own.

### Parallelisation

Run multiple LLM calls **at the same time** and aggregate the results programmatically. It has two main variants:

- **Sectioning**: split a task into **independent subtasks** that run concurrently. Example: one call answers the user while another screens the input for policy violations; or each section of a long report is analysed separately.
- **Voting**: run the **same task several times** (possibly with different prompts or models) to get diverse outputs, then aggregate, for example by majority vote or taking the strictest verdict. Useful for high-stakes judgments such as code vulnerability review or content moderation, where one sample could miss something.

Benefits: lower wall-clock latency (sectioning), and higher confidence (voting). Costs: more total tokens and more orchestration code. Subtasks must truly be **independent**; if B needs A's output, that is a chain, not parallel work.

### Choosing between them

| Task structure | Pattern |
|---|---|
| Steps depend on each other in order | Chaining |
| Input type determines the right handling | Routing |
| Independent pieces, or need several opinions | Parallelisation |

Patterns compose. A router can send a ticket to a chain; one stage of a chain can fan out into parallel calls. Each pattern is still **code-controlled flow**, which keeps them in the "workflow" category from the previous lesson.

### Design principles

- Keep each step's prompt narrow and its output format explicit, so the next step can parse it.
- Put deterministic checks in code, not in another LLM call, wherever possible.
- Evaluate each stage separately: router accuracy, per-step quality, aggregation logic.
- Handle partial failure: decide up front what happens if one parallel branch errors or times out.

## Example

A support system that routes tickets, then chains a drafted reply through a check, while screening in parallel.

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # Parallel sectioning: screen and classify concurrently (independent tasks)
    safety, category = await asyncio.gather(
        call_claude(SAFETY_PROMPT, ticket, model="small"),
        call_claude(CLASSIFY_PROMPT, ticket, model="small"),   # routing step
    )
    if safety.strip() != "OK":
        return escalate_to_human(ticket, reason="flagged")

    # Routing: pick a specialised prompt per category, with a safe default
    prompt = {
        "billing": BILLING_PROMPT,
        "technical": TECH_PROMPT,
    }.get(category.strip())
    if prompt is None:
        return escalate_to_human(ticket, reason="unrecognised category")

    # Prompt chain: draft -> gate -> polish
    draft = await call_claude(prompt, ticket, model="large")
    if not contains_required_disclaimer(draft):               # programmatic gate
        draft = await call_claude(FIX_PROMPT, draft, model="large")
    return await call_claude(TONE_PROMPT, draft, model="small")
```

All three patterns appear: parallel screening and classification, routing by category with an escalation default, and a chain with a gate. Flow is controlled by code throughout.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If a step needs another's output, it is a chain. Forcing parallelism either breaks correctness or hides a sequential dependency.
- **Routing without a fallback.** An unrecognised or low-confidence classification needs a default or human route, not a guess.
- **Chaining without gates.** Errors compound down the chain; a cheap check between steps catches them early.
- **Confusing voting with sectioning.** Sectioning splits different subtasks for speed; voting repeats the same task for confidence.
- **Using an agent where a pattern suffices.** If the sequence, categories or fan-out are known in advance, these patterns are cheaper and more predictable than an autonomous loop.

## Check yourself

1. What is a "gate" in a prompt chain, and why add one?
2. Give two benefits of routing.
3. What is the difference between sectioning and voting?
4. A task has three analysis steps where step 2 needs step 1's output. Which pattern applies?
5. Your router sometimes receives inputs that fit no category. What should you do?

<details><summary>Answers</summary>

1. A programmatic check between steps (schema, length, required content) that verifies the intermediate result before continuing, so errors do not propagate to later steps.
2. Any two of: specialised, focused prompts per category; cost control by sending easy inputs to smaller models; better quality per category; independent evaluation of each path.
3. Sectioning runs different independent subtasks concurrently (speed); voting runs the same task multiple times and aggregates (confidence).
4. Prompt chaining, because of the dependency. Only independent work can be parallelised.
5. Add an "other/unsure" route with a default handler or escalation to a human, and evaluate the router's accuracy separately.

</details>

## Key takeaways

- Chaining trades latency for accuracy; add gates between steps.
- Routing sends each input to a specialised path and enables model-size cost savings; always include a fallback route.
- Parallelisation has two forms: sectioning (independent subtasks) and voting (repeat for confidence).
- Patterns compose and remain code-controlled workflows; choose by the task's structure.
