# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-24

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you decide a fixed workflow fits your task, you still have to shape it. Three building blocks cover most production pipelines: chain steps in sequence, route inputs to specialised handlers, and run independent work in parallel. Knowing which one fits, and what each costs in latency, accuracy and complexity, is a core exam skill.

## Core concepts

### Prompt chaining

Break a task into a **sequence of LLM calls**, where each call processes the output of the previous one. You can add programmatic **gates** between steps: code that checks an intermediate result and stops, retries or reroutes if it is wrong.

- **Use when** the task decomposes cleanly into fixed subtasks, and you want higher accuracy by making each call easier.
- **Trade-off**: more total latency (calls run one after another) in exchange for focus and accuracy per step.
- **Typical shapes**: outline then write the document; draft then translate; extract then validate then summarise.
- **Gates matter**: a cheap deterministic check (schema valid? totals add up? length within limit?) between steps catches errors before they propagate downstream.

### Routing

A **classification step sends the input to one of several specialised paths**. The router can be an LLM call, a small classifier or plain code rules.

- **Use when** inputs fall into distinct categories that need different prompts, tools or models, and categories can be classified reliably.
- **Benefits**: separation of concerns. Each handler has a tight, optimised prompt instead of one prompt full of special cases. Optimising for one category does not hurt another.
- **Cost control**: route easy queries to a small, fast model (for example Haiku) and hard ones to a larger model. This is one of the most common routing uses.
- **Failure mode**: a misclassification sends the input down the wrong path. Include a sensible default or "unsure" route (often a human or a general handler), and evaluate the router on its own.

### Parallelisation

Run LLM calls **at the same time** and combine the results with code. Two variants:

1. **Sectioning**: split a task into **independent subtasks** that run concurrently. Example: one call checks a document for policy violations while another summarises it; or each section of a long report is analysed separately.
2. **Voting**: run the **same task several times** and aggregate (majority vote, or any-flag-wins). Example: three reviewers each judge whether code contains a vulnerability, flag if two agree.

- **Use when** subtasks are genuinely independent (so speed improves) or when you need multiple perspectives or higher confidence.
- **Trade-off**: lower latency than sequential, but higher token cost, and you need an aggregation rule.
- **Independence is the requirement**: if subtask B needs the output of A, it is a chain, not a parallel job.

### Choosing between them

| Situation | Pattern |
|---|---|
| Steps are ordered and each depends on the last | Chaining |
| Input type determines the handling | Routing |
| Independent pieces can be processed at once | Sectioning |
| Need confidence on a high-stakes judgement | Voting |

### Composing patterns

They combine freely. A support system might **route** a ticket by type, **chain** extract then draft then check inside the billing path, and **parallelise** a safety screen alongside the main answer. Each is still a fixed code path, so the whole thing remains a workflow, with every stage testable on its own.

### Implementation notes

- Keep intermediate outputs structured (JSON or tagged sections) so the next step and the gates can parse them reliably.
- Use async calls or a thread pool for parallel branches, and decide up front what happens if one branch fails or times out.
- Log each stage's input and output; pipelines are debugged stage by stage.

## Example

A customer-message pipeline that uses all three patterns:

```python
import asyncio

async def handle(message: str) -> str:
    # Routing: cheap model classifies the message
    category = await call_claude(ROUTER_PROMPT, message, model="small")
    if category not in {"billing", "technical", "other"}:
        return escalate_to_human(message)          # default route

    # Parallelisation (sectioning): independent checks run together
    answer_task = asyncio.create_task(draft_reply(category, message))
    safety_task = asyncio.create_task(
        call_claude(SAFETY_PROMPT, message, model="small")
    )
    draft, safety = await asyncio.gather(answer_task, safety_task)
    if safety.strip() != "SAFE":
        return escalate_to_human(message)

    return draft

async def draft_reply(category: str, message: str) -> str:
    # Prompt chaining with a gate
    facts = await call_claude(EXTRACT_PROMPTS[category], message)
    if not valid_json(facts):                      # gate
        raise ValueError("extraction failed")
    return await call_claude(WRITE_PROMPTS[category], facts)
```

The router picks a specialised chain, the safety check overlaps with drafting to save time, and the gate stops bad extractions before the writing step.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If one call needs another's output, it is a chain. Running it "in parallel" gives wrong or empty inputs.
- **Using an agent where routing suffices.** If the categories are known, a router plus fixed handlers is cheaper and more predictable than letting a model decide the path.
- **No fallback route.** A router with no "other/unsure" path forces ambiguous inputs into the wrong handler.
- **Skipping gates in a chain.** Without validation between steps, an early mistake silently corrupts every later step.
- **Confusing sectioning with voting.** Sectioning runs *different* subtasks at once; voting runs the *same* task repeatedly to gain confidence.

## Check yourself

1. What is the purpose of a gate in a prompt chain?
2. Why might you route simple queries to a smaller model?
3. What is the difference between sectioning and voting?
4. A task requires step B to use step A's output. Can you parallelise it? Why or why not?
5. Is a pipeline that combines routing, chaining and parallelisation a workflow or an agent?

<details><summary>Answers</summary>

1. A gate is a programmatic check between steps that verifies an intermediate result and stops, retries or reroutes on failure, preventing errors from propagating.
2. Easy queries do not need a larger model's capability, so a small model gives lower cost and latency with similar quality, and the large model is reserved for hard cases.
3. Sectioning splits a task into different independent subtasks run concurrently; voting runs the same task multiple times and aggregates the results for confidence.
4. No. B depends on A's output, so they must run sequentially as a chain. Parallelisation needs independent subtasks.
5. A workflow: all paths are predefined in code, even though several patterns are combined.

</details>

## Key takeaways

- Chaining trades latency for accuracy, with gates between steps to catch errors early.
- Routing separates concerns and controls cost; always provide a default or unsure path.
- Parallelisation has two forms, sectioning (independent subtasks) and voting (repeat for confidence), and needs truly independent work.
- The patterns compose, and the result is still a workflow if code controls the flow.
