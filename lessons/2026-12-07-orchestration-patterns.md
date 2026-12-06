# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-07

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow, you need building blocks to assemble it. Prompt chaining, routing and parallelisation are the three foundational patterns, and most production Claude pipelines are combinations of them. The exam expects you to match a pattern to the shape of a problem and to know the trade-off each one makes between latency, cost and accuracy.

## Core concepts

### Prompt chaining

A task is decomposed into a **sequence of steps**, where each LLM call processes the output of the previous one. Between steps you can insert programmatic **gates**: code checks that verify the intermediate result before continuing.

- **Use when** the task cleanly breaks into fixed subtasks and you want higher accuracy by making each call simpler, trading some latency for it.
- **Typical shapes**: draft, then critique against criteria, then rewrite; outline, then validate the outline, then write the document; extract, then validate, then transform.
- **Why it helps**: a focused prompt with one job is easier to write, test and debug than one giant prompt doing everything. Gates catch errors early instead of letting them propagate.
- **Cost**: latency is the sum of all steps, and an early error can still poison later steps if there is no gate.

### Routing

An input is **classified**, then sent to a **specialised follow-up** path (a different prompt, tool set, or even a different model). Routing is a separation of concerns: each downstream prompt is tuned for one category without hurting the others.

- **Use when** inputs fall into distinct categories that are better handled separately, and classification can be done accurately (by an LLM or by a traditional classifier or rules).
- **Typical shapes**: customer support triage (refund, technical, billing, general), sending easy questions to a small, fast model and hard ones to a larger model, choosing a different tool set per intent.
- **Design points**: include a fallback route for "other" or low-confidence inputs; the classifier is itself a failure point, so evaluate it on its own test set.
- **Why it helps**: cost and latency optimisation (cheap model for simple cases) and quality (specialised prompts).

### Parallelisation

Independent LLM calls run **at the same time**, and their outputs are aggregated by code. It has two variants:

- **Sectioning**: split a task into independent subtasks run in parallel. Example: one call answers the user while another screens the same input for policy violations; or each section of a long report is analysed separately.
- **Voting**: run the **same task several times** to get diverse outputs, then compare or aggregate. Example: several independent reviews of code for vulnerabilities, flagged only if enough agree; multiple classifiers on borderline content with an adjustable threshold.

Use it when subtasks are genuinely independent (so speed improves) or when you need higher confidence from multiple perspectives. Cost rises with the number of calls, but wall-clock latency is roughly that of the slowest call, not the sum.

### Choosing between them

| Question | Pattern |
|---|---|
| Are the steps sequential, each depending on the last? | Chaining |
| Do inputs fall into different categories needing different handling? | Routing |
| Are there independent subtasks, or do you need several opinions? | Parallelisation |

The key discriminator is **dependency**. If step B needs the output of step A, you cannot parallelise them; chain them. If they do not depend on each other, parallelise them to cut latency.

### Combining patterns

Patterns compose. A support system might **route** a ticket by category, then run a **chain** (look up the order, draft a reply, check tone against policy) in the chosen branch, with a **parallel** guardrail call screening the draft at the same time. All of this is still a workflow: your code controls the flow.

### Implementation notes

- Keep each step's input and output **structured** (for example JSON validated against a schema) so gates and aggregation in code are reliable.
- Do deterministic checks in code, not in the model.
- Evaluate each stage separately; a pipeline is only as good as its weakest stage.
- Use async calls or a thread pool for parallel branches, and decide in advance how to handle one branch failing (retry, skip, or fail the whole request).

## Example

A support pipeline that routes, chains and runs a parallel guardrail:

```python
import asyncio

ROUTES = {"billing": BILLING_PROMPT, "technical": TECH_PROMPT, "other": GENERAL_PROMPT}

async def handle_ticket(ticket: str) -> str:
    # Routing: cheap model classifies into a fixed label set
    label = (await call_claude(CLASSIFY_PROMPT, ticket, model="small")).strip()
    prompt = ROUTES.get(label, ROUTES["other"])        # fallback route

    # Chaining: draft, then gate, then polish
    draft = await call_claude(prompt, ticket, model="large")
    if len(draft) > 2000:                               # programmatic gate
        draft = await call_claude(SHORTEN_PROMPT, draft)

    # Parallelisation (sectioning): independent checks run together
    tone_ok, policy_ok = await asyncio.gather(
        call_claude(TONE_CHECK_PROMPT, draft),
        call_claude(POLICY_CHECK_PROMPT, draft),
    )
    if "FAIL" in (tone_ok + policy_ok):
        return escalate_to_human(ticket, draft)
    return draft
```

Routing keeps the expensive model for tickets that need it, the chain makes each step simple, and the two checks do not depend on each other so they run concurrently.

## Common mistakes / exam traps

- **Chaining independent steps** that could run in parallel, adding latency for no reason.
- **Parallelising dependent steps**. If step B needs A's output, parallelism is impossible; the exam often hides this dependency in the scenario.
- **Routing without a fallback** for unrecognised or low-confidence inputs, so odd tickets are misrouted.
- **Confusing sectioning with voting**: sectioning splits different subtasks; voting repeats the same task for confidence.
- **Skipping gates in a chain**, so one bad intermediate output silently corrupts every later step.

## Check yourself

1. What is the main trade-off of prompt chaining?
2. A support system sends simple FAQs to a small model and complex issues to a large one. Which pattern is this?
3. What are the two variants of parallelisation, and how do they differ?
4. A workflow needs to translate a document, then summarise the translation. Can you parallelise these two steps? Why or why not?
5. Why should a routing design include a fallback route?

<details><summary>Answers</summary>

1. It trades extra latency (several sequential calls) for higher accuracy, because each call is simpler and gates can verify intermediate results.
2. Routing: inputs are classified and sent to a specialised path (here, different models).
3. Sectioning runs different independent subtasks at once; voting runs the same task multiple times and aggregates the outputs for confidence.
4. No. The summary depends on the translation's output, so the steps are sequential and should be chained.
5. The classifier can meet inputs that fit no category or that it is unsure about; a fallback (general path or human review) prevents misrouting and silent failures.

</details>

## Key takeaways

- Chaining handles sequential dependent steps; routing handles distinct input categories; parallelisation handles independent subtasks or multiple opinions.
- Dependency between steps is the main discriminator between chaining and parallelisation.
- Gates in a chain and fallbacks in a router stop errors propagating.
- These patterns compose, and the result is still a workflow because your code controls the flow.
