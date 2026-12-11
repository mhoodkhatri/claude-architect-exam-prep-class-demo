# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-11

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

The previous lesson said to prefer a workflow when the steps are known. This lesson covers the three workflow patterns you will use most often to build one. Real Claude systems are mostly compositions of these patterns, and the exam expects you to match a task's shape to the right pattern and to spot when a pattern is misapplied.

## Core concepts

### Pattern 1: Prompt chaining

A task is split into a **fixed sequence of steps**. Each Claude call processes the output of the previous one. Code between steps can add **gates**: deterministic checks that stop the chain or branch if something is wrong.

- **Use when**: the task decomposes cleanly into subtasks and you accept more latency in exchange for higher accuracy on each step.
- **Why it helps**: each call has a simpler, narrower job, so it is easier to prompt, test and debug than one giant prompt.
- **Typical examples**: write an outline, check it against criteria, then write the document; draft marketing copy, then translate it; extract data, validate it, then summarise it.
- **Key design point**: put cheap programmatic validation (schema checks, length limits, arithmetic) at the gates rather than asking the model to police itself.

### Pattern 2: Routing

An initial step **classifies the input** and sends it to a specialised downstream path, each with its own prompt, tools or even model.

- **Use when**: inputs fall into distinct categories that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- **Why it helps**: separation of concerns. Optimising one prompt for all categories tends to hurt some of them; specialised prompts avoid that.
- **Cost optimisation**: route easy, common queries to a smaller, faster model (such as Haiku) and hard or unusual ones to a more capable model.
- **Typical examples**: customer support triage (refund, technical, billing, general), choosing which specialist prompt handles a request.
- **Key design point**: include a fallback route for "other" or low-confidence classifications, often a human or a general handler. Routing quality caps system quality, so evaluate the router on its own.

### Pattern 3: Parallelisation

Multiple calls run **at the same time** and their outputs are aggregated by code. It has two variants:

- **Sectioning**: split a task into **independent subtasks** that run in parallel. Example: one call answers the user while another screens the request for policy violations; or several calls each review a different file or document section.
- **Voting**: run the **same task several times** and combine results for confidence. Example: three independent reviews of code for vulnerabilities, flagging if any (or a majority) report an issue; several judgments on whether content is inappropriate, with the vote threshold tuned to the cost of false positives versus false negatives.

- **Use when**: subtasks are genuinely independent (so speed improves), or you need multiple perspectives for higher confidence.
- **Key design point**: the subtasks must not depend on one another. If task B needs task A's output, that is a chain, not parallelisation. Aggregation (merge, majority, union) is done in code where possible.

### Choosing between them

| Task shape | Pattern |
|---|---|
| Ordered steps, each needs the previous result | Chaining |
| Different kinds of input need different handling | Routing |
| Independent pieces, or need several opinions | Parallelisation |

They compose. A common system routes a request, runs a chain on the chosen path, and parallelises a guardrail check alongside the main step.

### What they have in common

All three are **workflows**: your code owns the control flow. Each stage can be tested separately, cost is predictable, and behaviour is auditable. None requires the model to decide what to do next, which is what separates them from the agent patterns in later lessons.

## Example

A support system for a SaaS product combines all three patterns:

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # Routing: classify with a small, cheap model
    category = await call_claude(ROUTER_PROMPT, ticket, model="haiku")
    if category not in HANDLERS:
        return escalate_to_human(ticket, reason="unrecognised category")

    # Parallelisation (sectioning): draft and safety-screen at the same time
    draft, screen = await asyncio.gather(
        call_claude(HANDLERS[category], ticket),
        call_claude(PII_SCREEN_PROMPT, ticket),
    )
    if screen.strip() != "OK":
        return escalate_to_human(ticket, reason="screen flagged")

    # Prompt chaining: a second call refines the draft, with a code gate
    final = await call_claude(TONE_EDIT_PROMPT, draft)
    if len(final) > 1200:                       # deterministic gate
        final = await call_claude(SHORTEN_PROMPT, final)
    return final
```

Routing picks the specialised prompt, sectioning cuts latency by running the draft and screen concurrently, and chaining improves quality with a gated refinement step.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If one call needs another's output, they cannot run concurrently; that is a chain.
- **No fallback route.** A router that must pick a category will misroute edge cases. Always provide an "other" or escalation path.
- **Confusing sectioning with voting.** Sectioning runs different subtasks; voting runs the same task repeatedly to gain confidence.
- **Using one mega-prompt instead of a chain** when accuracy on each subtask matters, or conversely chaining a task a single call handles well (extra latency for no gain).
- **Asking the model to do what a gate can do.** Length checks, schema validation and arithmetic belong in code between steps.

## Check yourself

1. Which pattern fits "extract fields from a contract, validate them, then draft a summary"?
2. Why might a router send some queries to a smaller model?
3. What is the difference between sectioning and voting?
4. A team parallelises "generate an outline" and "write the sections from the outline". What is wrong?
5. What should a router do when classification confidence is low?

<details><summary>Answers</summary>

1. Prompt chaining: ordered steps where each uses the previous output, with a validation gate after extraction.
2. Easy, common queries do not need the most capable model, so a smaller one cuts cost and latency; hard queries go to a stronger model.
3. Sectioning splits a task into different independent subtasks run in parallel; voting runs the same task several times and aggregates the results for confidence.
4. The sections depend on the outline, so the steps are sequential. This is a chain, and running them in parallel would not work.
5. Send it to a fallback path such as a general handler or a human, rather than forcing a guess.

</details>

## Key takeaways

- Chaining: fixed sequence with gates. Routing: classify then specialise. Parallelisation: sectioning for independent subtasks, voting for confidence.
- All three keep control flow in code, so they are predictable, testable and auditable.
- Parallelise only independent work; give routers a fallback; put deterministic checks in gates.
- The patterns compose, and each stage should be evaluated on its own.
