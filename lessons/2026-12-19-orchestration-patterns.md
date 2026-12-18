# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-19

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow, you still have to shape it. Three patterns cover most production pipelines: chaining steps in sequence, routing inputs to specialised handlers, and running independent work in parallel. Knowing which one fits a given task, and what each costs in latency, accuracy and complexity, is a core exam skill and the day-to-day work of designing Claude systems.

## Core concepts

### Prompt chaining

Break a task into a **fixed sequence of LLM calls**, where each call's output feeds the next. Between steps you can insert programmatic **gates**: deterministic checks that decide whether to continue, retry or stop.

- **Use when** the task decomposes cleanly into subtasks and you want each call to be simpler and more accurate, trading extra latency for quality.
- **Typical shapes**: draft, then critique, then rewrite; outline, then check the outline against criteria, then write the document; extract, then validate, then transform.
- **Why it works**: each prompt is shorter and focused on one job, so it is easier to write, test and debug. A failure is localised to a stage.
- **Gates matter**: a cheap code check (does the JSON parse, are the totals right, is the length within limits) after a step stops bad output flowing downstream and wasting later calls.

### Routing

Classify the input first, then **direct it to a specialised path**: a different prompt, tool set, or even a different model.

- **Use when** inputs fall into distinct categories that are better handled separately, and classification can be done accurately (by an LLM or by a traditional classifier or rules).
- **Examples**: customer support triage (refund, technical, billing), sending easy questions to a small, fast model and hard ones to a larger model, choosing a domain-specific prompt per document type.
- **Why it works**: one prompt trying to handle every category becomes bloated and conflicting. Specialised prompts can be optimised independently without hurting each other.
- **Risks**: a misclassification sends the input down the wrong path, so the router needs its own evaluation set, and you need a sensible **fallback or "other" route** (often a human or a general handler).

### Parallelisation

Run LLM calls **at the same time** and combine the results programmatically. There are two variants.

- **Sectioning**: split a task into **independent subtasks** and run them concurrently. Example: one call checks a response for policy violations while another generates the response, or separate calls review a codebase file by file.
- **Voting**: run the **same task multiple times** and aggregate (majority vote, union, or threshold) to raise confidence. Example: several independent reviews of a piece of code for vulnerabilities, flagging if any or a quorum finds one.

Use parallelisation when subtasks are truly independent (no step needs another's output), when speed matters, or when multiple perspectives improve confidence. Cost rises with the number of calls, but latency stays close to that of a single call.

### Choosing between them

| Pattern | Question it answers | Main benefit | Main cost |
|---|---|---|---|
| Chaining | Can the task be split into ordered steps? | Accuracy per step, debuggability | Added latency |
| Routing | Do inputs fall into distinct categories? | Specialisation, cost control | Misrouting risk |
| Parallelisation | Are subtasks independent, or do I need consensus? | Speed or confidence | More total calls, aggregation logic |

### Combining patterns

They compose. A realistic pipeline routes a ticket by category, runs a chain per category, and uses parallel sectioning inside one step. Keep each pattern's trigger in mind and add structure only where it earns its place; every extra stage adds failure modes.

### These are still workflows

All three are driven by **your code**. Claude fills in each call, but the control flow is predefined. This is what separates them from the autonomous agent and orchestrator-worker designs covered in later lessons, where the model decides the steps.

## Example

A support system for a software company: tickets arrive as free text.

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # ROUTING: classify first (small, fast model)
    category = await classify(ticket)   # "billing" | "technical" | "account" | "other"
    if category == "other":
        return escalate_to_human(ticket)

    # PARALLELISATION (sectioning): independent checks run together
    draft_task = asyncio.create_task(draft_reply(category, ticket))
    pii_task = asyncio.create_task(contains_pii(ticket))
    draft, has_pii = await asyncio.gather(draft_task, pii_task)

    if has_pii:
        draft = redact(draft)           # deterministic step, not an LLM guess

    # PROMPT CHAINING with a gate: critique, then revise
    review = await critique(draft, POLICY)
    if review.passes:
        return draft
    return await revise(draft, review.issues)
```

Routing picks a specialised prompt per category, sectioning saves wall-clock time because drafting and the PII check do not depend on each other, and the chain ends with a gated critique and revision. Each stage can be evaluated on its own.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If step B needs step A's output, they cannot run concurrently; that is a chain.
- **Routing without a fallback.** Inputs that fit no category need an explicit "other" path, and the router needs its own accuracy measurement.
- **Confusing sectioning with voting.** Sectioning splits *different* subtasks; voting repeats the *same* task for confidence.
- **Chaining with no gates.** Without validation between steps, an early error is silently amplified by every later call.
- **Calling these "agents".** Fixed code paths mean these are workflows. The model is not choosing the next step.

## Check yourself

1. Which pattern would you use to send simple FAQ questions to a small model and complex ones to a larger model?
2. What is a "gate" in a prompt chain, and why add one?
3. Distinguish sectioning from voting.
4. Why does parallelisation usually add cost but not much latency?
5. Are these three patterns agents? Explain.

<details><summary>Answers</summary>

1. Routing: classify the question's difficulty, then direct it to the appropriate model or prompt.
2. A programmatic check between steps (for example validating JSON or totals) that decides whether to continue, retry or stop. It prevents errors from propagating and wasting later calls.
3. Sectioning runs different, independent subtasks concurrently; voting runs the same task several times and aggregates the outputs for confidence.
4. Total calls increase, so cost goes up, but the calls run at the same time, so wall-clock time stays near that of the slowest single call.
5. No. They are workflows: your code defines the control flow, and the model only completes each predefined step.

</details>

## Key takeaways

- Chaining trades latency for accuracy by splitting a task into gated sequential steps.
- Routing sends each input to a specialised path; it needs its own evaluation and a fallback route.
- Parallelisation has two forms: sectioning (independent subtasks) and voting (repeat for confidence).
- Patterns compose, but add each one only when it solves a measured problem.
- All three are workflows, because code, not the model, controls the flow.
