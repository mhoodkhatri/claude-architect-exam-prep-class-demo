# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-23

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you decide a task suits a workflow, you need to know which workflow shape fits. Prompt chaining, routing and parallelisation are the three basic building blocks that most production Claude pipelines are assembled from. The exam tests whether you can match a task's structure to the right pattern and spot when a pattern is misapplied.

## Core concepts

### Prompt chaining

A task is decomposed into a **fixed sequence** of steps. Each LLM call processes the output of the previous one. Between steps you can insert programmatic **gates**: code checks that validate intermediate output and stop or redirect the pipeline if something is wrong.

- **Use when** the task cleanly splits into subtasks and you want higher accuracy by making each call simpler, trading some latency for it.
- **Typical examples**: write an outline, check it against criteria, then write the document; extract data, validate it, then translate or summarise it.
- **Why it works**: each call has a narrower job, so prompts are shorter and easier to tune, and each stage can be evaluated on its own.
- **Gate design**: gates should be deterministic where possible (schema validation, length limits, arithmetic) and only use an LLM check when the criterion is genuinely fuzzy.

### Routing

An input is **classified**, then sent to a specialised downstream path: a different prompt, tool set, model or workflow. This separates concerns, so tuning one category does not degrade another.

- **Use when** the input falls into distinct categories that are better handled separately, and classification can be done accurately (by an LLM or by a traditional classifier or rules).
- **Typical examples**: customer support triage (refund, technical, billing, general); sending easy questions to a small, cheap model and hard ones to a larger model.
- **Design points**: include a fallback route for "unknown" or low-confidence inputs (often a human or a general-purpose handler). Keep the router's job small: classify, do not solve.
- **Failure mode**: a misrouted input goes down the wrong path with confidence, so measure router accuracy separately.

### Parallelisation

Independent work is run **at the same time**, and the outputs are combined programmatically. It has two main variants:

- **Sectioning**: split a task into independent subtasks and run them concurrently. Example: one call checks a response for policy violations while another generates the answer; or each document in a batch is summarised in parallel.
- **Voting**: run the **same** task several times (possibly with different prompts or models) and aggregate the results, for higher confidence. Example: several independent reviews of code for vulnerabilities, flagging if any (or a majority) find an issue; thresholds let you tune false positives against false negatives.

- **Use when** subtasks are independent and speed matters, or when multiple perspectives raise confidence.
- **Constraint**: parallel branches must truly be independent. If branch B needs branch A's output, that is a chain, not parallelisation.
- **Costs**: parallelisation reduces latency, not total tokens. Voting increases cost by the number of votes.

### Choosing between them

| Task shape | Pattern |
|---|---|
| Steps depend on each other in a known order | Prompt chaining |
| Different input types need different handling | Routing |
| Independent subtasks, or need confidence through redundancy | Parallelisation |

### Combining patterns

They compose. A support system might **route** a ticket by category, run a **chain** (draft, check, polish) inside the billing route, and **parallelise** a guardrail check alongside the draft. All of these still have code controlling the flow, so they remain workflows in the sense of the previous lesson.

### Operational concerns

- Pass **structured data** between steps (JSON validated against a schema) rather than free text, so a stage cannot silently corrupt the next.
- Handle **partial failure** in parallel branches: decide whether one failed branch fails the whole job, is retried, or is skipped.
- Put **timeouts and retries** around each call, not just the whole pipeline.

## Example

A pipeline for incoming support emails that combines all three patterns.

```python
import asyncio

async def handle_ticket(text: str) -> str:
    # ROUTING: cheap classifier decides the path
    category = await classify(text)          # "billing" | "technical" | "other"
    if category not in HANDLERS:
        return escalate_to_human(text)       # fallback route

    # PARALLELISATION (sectioning): draft and guardrail run concurrently
    draft_task = asyncio.create_task(HANDLERS[category](text))
    safety_task = asyncio.create_task(check_for_pii_or_abuse(text))
    draft, safety = await asyncio.gather(draft_task, safety_task)

    if not safety.ok:
        return escalate_to_human(text, reason=safety.reason)

    # PROMPT CHAINING with a gate: polish, then validate in code
    final = await polish_tone(draft)
    if len(final) > 1500 or "refund" in final.lower() and not text_mentions_refund(text):
        return escalate_to_human(text, reason="gate failed")
    return final
```

The router keeps each handler focused, the independent safety check costs no extra latency, and the chain's gate is deterministic code rather than another model call.

## Common mistakes / exam traps

- **Calling a dependent task "parallel"**. If step B needs A's output, it is a chain; only independent work can run concurrently.
- **Routing without a fallback**. Ambiguous or out-of-scope inputs need a default path, otherwise they get forced into the wrong category.
- **Chaining without gates**. An early error then propagates through every later step. Validate between stages.
- **Expecting parallelisation to cut cost**. It reduces wall-clock time; voting in particular multiplies token spend.
- **Using an LLM for a check that code can do**. Schema, length and arithmetic gates should be deterministic.

## Check yourself

1. What is a "gate" in a prompt chain, and what should it ideally be implemented with?
2. Which pattern would you use to send simple FAQs to a small model and complex disputes to a large one?
3. What is the difference between sectioning and voting?
4. Does parallelisation reduce total token usage? Explain.
5. Why do you need a fallback route in a router?

<details><summary>Answers</summary>

1. A gate is a programmatic check between chain steps that validates intermediate output and stops or redirects the pipeline on failure. Ideally it is deterministic code (schema, length, arithmetic), using an LLM only for fuzzy criteria.
2. Routing: classify the input, then dispatch to the appropriate model or handler.
3. Sectioning splits a task into different independent subtasks run concurrently; voting runs the same task multiple times and aggregates results for confidence.
4. No. It reduces latency by running work concurrently, but the total tokens are the same, and voting increases them.
5. Inputs that are ambiguous, low-confidence or out of scope would otherwise be forced into a wrong category; a fallback (general handler or human) handles them safely.

</details>

## Key takeaways

- Chaining: fixed sequential steps with gates between them; trades latency for accuracy.
- Routing: classify, then dispatch to a specialised path; always include a fallback.
- Parallelisation: sectioning for independent subtasks, voting for confidence; it saves time, not tokens.
- The patterns compose, and all remain workflows because code controls the flow.
- Prefer deterministic checks and structured hand-offs between stages.
