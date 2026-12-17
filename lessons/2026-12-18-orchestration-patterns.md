# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-18

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you decide a fixed workflow fits the task, you still have to choose its shape. Three patterns cover most production pipelines: prompt chaining, routing and parallelisation. Picking the right one controls accuracy, latency and cost, and the exam tests whether you can map a scenario to the correct pattern.

## Core concepts

### Prompt chaining

Decompose a task into a **sequence of steps**, where each LLM call processes the output of the previous one. Between steps you can add programmatic **gates**: code checks that verify the intermediate result before continuing.

- Use it when the task splits cleanly into fixed subtasks.
- It trades latency for accuracy: each call is easier than one giant call.
- Gates catch errors early, so a bad step 2 does not corrupt steps 3 to 5.
- Typical examples: draft marketing copy, then translate it; write an outline, check it against criteria, then write the document.

Each link in the chain should have a narrow job, a clear input and output format, and its own tests.

### Routing

Classify the input, then **direct it to a specialised follow-up** prompt, model or tool. This separates concerns so you can optimise each branch without hurting the others.

- Use it when inputs fall into distinct categories that need different handling.
- The classifier can be an LLM call (for fuzzy categories) or plain code (for obvious ones such as file type).
- Route easy, common queries to a smaller, cheaper, faster model and hard ones to a more capable model. This is a major cost lever.
- Always define a **fallback branch** for unclassifiable input, such as a human queue or a general-purpose handler.
- Typical examples: customer support triage (refund, technical issue, general question), model selection by difficulty.

Routing quality is bounded by classification accuracy. Evaluate the router on its own labelled set.

### Parallelisation

Run multiple LLM calls **at the same time** and combine the results in code. It has two main variants:

- **Sectioning**: split a task into **independent subtasks** that run concurrently. Example: one call checks a response for policy violations while another generates it; or different calls review different files.
- **Voting**: run the **same task several times** to get diverse outputs or higher confidence. Example: three reviewers each judge whether code is vulnerable, and you flag it if any (or a majority) says yes.

Use it when subtasks are truly independent, so you gain speed, or when you need multiple perspectives for confidence. Separate calls with a focused prompt each usually outperform one call asked to handle many concerns at once.

Costs: parallelism reduces latency but **does not reduce token cost**; voting multiplies it. You also need an aggregation rule and a plan for partial failures (if one of five calls errors, do you retry, skip or fail?).

### Choosing among them

| Situation | Pattern |
|---|---|
| Fixed ordered steps, each depends on the last | Chaining |
| Different input types need different handling | Routing |
| Independent subtasks, or need several opinions | Parallelisation |

They compose. A support system might route a ticket, run a chain for refunds, and parallelise a fraud check alongside the reply draft.

### What they have in common

All three are **workflows**: your code controls the flow. The model never decides what happens next, which keeps them predictable and testable. When the subtasks cannot be known in advance, you move to orchestrator-worker designs, covered in the next lesson.

## Example

A pipeline for incoming support emails that combines all three patterns.

```python
import asyncio

async def handle_ticket(text: str) -> dict:
    # Routing: classify, with a fallback
    category = await call_claude(ROUTER_PROMPT, text, model="small")  # refund | bug | question | other
    if category not in HANDLERS:
        return escalate_to_human(text, reason="unclassified")

    # Parallelisation (sectioning): independent checks run together
    draft, safety, sentiment = await asyncio.gather(
        HANDLERS[category](text),                 # chain lives inside the handler
        call_claude(POLICY_CHECK_PROMPT, text),
        call_claude(SENTIMENT_PROMPT, text, model="small"),
    )
    if safety["violation"]:
        return escalate_to_human(text, reason="policy")
    return {"reply": draft, "priority": sentiment["priority"]}

async def refund_handler(text: str) -> str:
    # Prompt chaining with a gate
    facts = await call_claude(EXTRACT_ORDER_PROMPT, text)
    if not order_exists(facts["order_id"]):       # deterministic gate
        return await call_claude(ASK_FOR_ORDER_ID_PROMPT, text)
    return await call_claude(WRITE_REFUND_REPLY_PROMPT, facts)
```

Routing sends cheap traffic to a small model, the chain validates before writing, and the sectioned checks add no extra latency.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If step B needs A's output, it is a chain, not a parallel job.
- **Assuming parallelisation saves money.** It saves wall-clock time; voting increases cost.
- **Routing with no fallback**, so misclassified or unusual inputs get handled by the wrong specialist.
- **Skipping gates in a chain**, letting an early error propagate silently through later steps.
- **Confusing routing with an agent.** In routing, code follows a fixed branch after classification; the model does not loop or choose tools freely.

## Check yourself

1. Which pattern fits "extract data, validate it, then write a summary"?
2. Name the two variants of parallelisation and give one use for each.
3. Why add a gate between steps of a chain?
4. How does routing reduce cost?
5. Does parallelisation reduce token usage? Explain.

<details><summary>Answers</summary>

1. Prompt chaining, with a validation gate after extraction.
2. Sectioning (independent subtasks run concurrently, such as a guardrail check beside response generation) and voting (the same task run several times for diverse outputs or confidence, such as multiple vulnerability reviews).
3. A gate verifies the intermediate output so errors are caught early instead of propagating through later steps.
4. Simple, common inputs go to a smaller, cheaper model, and only hard ones go to the expensive model; each branch can also use a shorter, specialised prompt.
5. No. It lowers latency by running calls concurrently, but total tokens stay the same, and voting increases them.

</details>

## Key takeaways

- Chaining: fixed sequential steps, with gates, trading latency for accuracy.
- Routing: classify, then specialise; include a fallback and use it to send easy work to cheaper models.
- Parallelisation: sectioning for independent subtasks, voting for confidence; it cuts latency, not cost.
- All three are code-controlled workflows and combine freely in real systems.
