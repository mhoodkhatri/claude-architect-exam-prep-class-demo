# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-03

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow, you still have to shape it. Three building blocks cover most production pipelines: chaining steps in sequence, routing inputs to specialised handlers, and running independent work in parallel. Knowing which one fits a requirement (accuracy, cost, latency, confidence) is a core exam skill.

## Core concepts

### Prompt chaining

A task is decomposed into a **fixed sequence of steps**, where each LLM call processes the output of the previous one. Between steps you can insert programmatic **gates**: code checks that validate intermediate output and stop or redirect the pipeline if something is wrong.

- **Use when**: the task cleanly splits into subtasks, and you want higher accuracy by making each call easier, at the price of extra latency.
- **Why it works**: a focused prompt with one job is easier for the model to follow than one giant prompt doing everything.
- **Typical examples**: write an outline, check it against criteria, then write the document; generate copy, then translate it; extract data, validate it, then summarise it.
- **Gates matter**: a cheap deterministic check after step 1 (schema valid? required fields present?) prevents wasting later calls on bad input.

### Routing

An initial step **classifies the input** and sends it to a **specialised downstream path**: a different prompt, tool set, or even a different model. This is a separation of concerns, so each handler's prompt can be tuned for one category without hurting the others.

- **Use when**: there are distinct categories that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- **Typical examples**: customer support triage (billing, technical, refund, general); sending easy questions to a small, fast model and hard ones to a larger model to control cost; choosing which specialist subprompt handles a document type.
- **Design points**: include a fallback route for "other/unclear" and consider routing low-confidence cases to a human. A router that is wrong sends the input down the wrong path entirely, so measure router accuracy on its own.

### Parallelisation

LLM calls that do not depend on each other run **simultaneously**, and their outputs are aggregated by code. It has two main variants:

- **Sectioning**: split a task into independent subtasks run in parallel. Example: one call answers the user while another screens the same input for policy problems; or each section of a long report is analysed concurrently. Benefit: **speed**, and focus (each call attends to one aspect).
- **Voting**: run the **same task several times** (possibly with different prompts) and combine results by majority or threshold. Example: several independent reviews of a code change for vulnerabilities, flagging if any or most agree. Benefit: **confidence** on high-stakes judgments, at higher cost.

Parallelisation requires true independence. If step B needs step A's output, that is a chain, not a parallel job.

### Choosing between them

| Need | Pattern |
|---|---|
| Steps depend on each other, accuracy per step matters | Chaining |
| Inputs fall into distinct categories needing different handling | Routing |
| Independent subtasks, want lower wall-clock time | Parallelisation (sectioning) |
| High-stakes decision, want more confidence | Parallelisation (voting) |

### Combining patterns

They compose. A realistic system routes the request, runs a chain inside the chosen branch, and fans out parallel checks at one step. All remain **workflows**: your code, not the model, controls the flow. The next lessons move to patterns where the model decides how to split work.

### Trade-offs to keep in mind

- Chaining adds **latency** (calls in series) but improves per-step quality.
- Parallelisation reduces latency but not total token cost; voting multiplies cost.
- Routing adds one extra call but can cut cost overall by using cheaper models for easy cases.
- Every stage should be independently evaluable.

## Example

A support system for a software product:

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # Routing: classify first (cheap, fast model)
    category = await call_claude(ROUTER_PROMPT, ticket, model="small")
    if category not in HANDLERS:
        return escalate_to_human(ticket, reason="unclear category")

    # Parallelisation (sectioning): independent work runs together
    draft_task = call_claude(HANDLERS[category], ticket)        # specialised prompt
    safety_task = call_claude(PII_CHECK_PROMPT, ticket)         # guardrail on the input
    draft, safety = await asyncio.gather(draft_task, safety_task)
    if safety.flagged:
        return escalate_to_human(ticket, reason="PII detected")

    # Prompt chaining: second step refines the first, with a code gate between
    if not draft_has_required_sections(draft):                  # deterministic gate
        draft = await call_claude(FIX_FORMAT_PROMPT, draft)
    return await call_claude(TONE_PROMPT, draft)                # final polish
```

Routing picks the path, sectioning saves time, and the chain with a gate protects quality. No step lets the model choose the overall flow.

## Common mistakes / exam traps

- **Parallelising dependent steps**. If one call needs another's output, it must be chained; forcing parallelism produces incorrect results.
- **Confusing sectioning with voting**. Sectioning splits *different* subtasks for speed; voting repeats the *same* task for confidence.
- **Routing without a fallback**. Unclassifiable or low-confidence inputs need a default or human-escalation path.
- **Skipping gates in a chain**. Passing unvalidated output to the next step lets early errors compound.
- **Calling a router or chain an "agent"**. All three patterns here are workflows with predefined control flow.

## Check yourself

1. Which pattern would you use to send simple FAQ questions to a small model and complex ones to a larger model?
2. What is the purpose of a gate in a prompt chain?
3. What is the difference between sectioning and voting?
4. A task has three steps and each needs the previous step's result. Can you parallelise it?
5. Name one risk of adding a router at the front of a pipeline.

<details><summary>Answers</summary>

1. Routing: classify the question's difficulty or type, then dispatch to the appropriate model or prompt.
2. A programmatic check between steps that validates intermediate output so errors are caught early, before later calls run on bad input.
3. Sectioning runs different independent subtasks at once for speed; voting runs the same task multiple times and combines results for higher confidence.
4. No. The steps depend on each other, so it is a prompt chain and must run in sequence.
5. Misclassification sends the input to the wrong handler, and it adds an extra call of latency and cost; mitigate with a fallback or human-escalation route and by evaluating the router on its own.

</details>

## Key takeaways

- Chaining: fixed sequence of focused steps with optional code gates; trades latency for accuracy.
- Routing: classify, then dispatch to specialised handlers; always provide a fallback.
- Parallelisation: sectioning for speed on independent subtasks, voting for confidence on the same task.
- These patterns compose and remain workflows, because your code controls the flow.
