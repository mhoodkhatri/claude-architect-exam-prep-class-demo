# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-12-08

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you have decided a task suits a workflow, you still have to shape it. Three patterns cover most production pipelines: chain steps in sequence, route inputs to specialised handlers, or run independent work in parallel. Choosing the right one controls accuracy, latency and cost, and the exam often describes a scenario and asks which pattern fits.

## Core concepts

### Prompt chaining

Break a task into a **fixed sequence** of calls, where each call's output becomes the next call's input. Between steps you can insert **programmatic gates**: code that checks the intermediate result and stops, retries or escalates if it fails.

- **Use when** the task decomposes cleanly into subtasks and you want higher accuracy by making each call easier, at the cost of added latency.
- **Examples**: write an outline, check it against criteria, then write the document; draft marketing copy, then translate it.
- **Why it helps**: each step has a narrow prompt, so it is easier to write, test and debug. Gates catch errors early, before they propagate downstream.
- **Trade-off**: total latency is the sum of all steps. A failure early in the chain affects everything after it unless a gate catches it.

### Routing

Classify the input first, then send it to a **specialised follow-up** path: a different prompt, a different tool set or even a different model.

- **Use when** inputs fall into distinct categories that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- **Examples**: customer support triage (refund, technical issue, general question); sending easy questions to a small, fast model and hard ones to a larger model for cost control.
- **Why it helps**: separation of concerns. Optimising one prompt for refunds does not degrade the prompt for technical issues, and each branch can be evaluated on its own.
- **Trade-off**: the router is now a single point of failure. A misclassification sends the input down the wrong path, so give it an "other / unsure" route, and evaluate the router separately.

### Parallelisation

Run multiple LLM calls at the same time and combine the results in code. It has two main variants:

- **Sectioning**: split a task into **independent subtasks** that run concurrently. Example: one call checks a document for policy violations while another answers the user's question; or review a pull request for security, style and test coverage in three separate calls.
- **Voting**: run the **same task several times** and aggregate (majority vote, or any-flag-wins) to raise confidence. Example: three independent reviews of a piece of code for vulnerabilities, flagging if any finds an issue.

**Use when** subtasks are independent (so parallel speed-up is real) or when you need several perspectives for confidence. Each concern gets its own focused prompt, which usually beats one prompt juggling everything.

**Trade-off**: more total tokens (cost rises even as latency falls), and you need an aggregation rule.

### Choosing between them

| Situation | Pattern |
|---|---|
| Step B needs the output of step A | Chaining |
| Input type determines which handler is best | Routing |
| Subtasks do not depend on each other | Parallelisation (sectioning) |
| Need higher confidence on one judgement | Parallelisation (voting) |

### Combining patterns

They compose. A support system might **route** a ticket by category, run a **chain** (draft, then policy check gate, then polish) on the refund branch, and use **sectioning** to fetch account data and policy text concurrently inside one step.

### Shared principles

- All three are **workflows**: your code controls the flow, so behaviour stays predictable and testable.
- Keep **intermediate outputs structured** (JSON) so gates and aggregators can be plain code.
- Put checks that code can do reliably (schema validation, arithmetic) in gates, not in prompts.
- Evaluate each stage on its own as well as end to end.

## Example

A support pipeline combining all three patterns.

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # ROUTING: classify first, with an explicit escape hatch
    category = await call_claude(ROUTER_PROMPT, ticket)   # "refund" | "technical" | "other"
    if category == "other":
        return escalate_to_human(ticket)

    # PARALLELISATION (sectioning): independent lookups at the same time
    account, policy = await asyncio.gather(
        fetch_account(ticket),
        call_claude(POLICY_LOOKUP_PROMPT, ticket),
    )

    # PROMPT CHAINING: draft -> gate -> polish
    draft = await call_claude(DRAFT_PROMPT[category], ticket, account, policy)
    if not passes_policy_check(draft, policy):             # programmatic gate in code
        return escalate_to_human(ticket, draft=draft)
    return await call_claude(POLISH_PROMPT, draft)
```

The router isolates category-specific prompts, the gather call cuts latency because the lookups are independent, and the gate stops a bad draft before it reaches the customer.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If step B needs A's output, it is a chain, not a parallel job.
- **Routing with no fallback.** A router that must pick one of N labels will misroute ambiguous inputs; include an "other" path or human escalation.
- **Confusing sectioning with voting.** Sectioning runs *different* independent subtasks; voting runs the *same* task multiple times to aggregate.
- **Long chains with no gates.** Errors compound silently; add validation between steps.
- **Assuming parallel means cheaper.** It lowers latency, but total token cost is the same or higher (voting multiplies it).

## Check yourself

1. Which pattern fits "summarise a report, then translate the summary into French"?
2. What is the main risk of a routing step, and how do you mitigate it?
3. Distinguish sectioning from voting with one example each.
4. Why add a programmatic gate between chain steps?
5. A pipeline sends simple FAQs to a small model and complex cases to a large model. Which pattern is this, and what is the benefit?

<details><summary>Answers</summary>

1. Prompt chaining: the translation depends on the summary output.
2. Misclassification sends inputs down the wrong path. Mitigate with an "other/unsure" route or human escalation, and evaluate the router on its own test set.
3. Sectioning: one call checks policy while another answers the question (different independent subtasks). Voting: run the same vulnerability review three times and flag if any or most find an issue.
4. To catch bad intermediate output early (schema, criteria, arithmetic checks) so errors do not propagate, and to trigger a retry or escalation deterministically.
5. Routing. It matches difficulty to model size, cutting cost and latency on easy cases while keeping quality on hard ones.

</details>

## Key takeaways

- Chaining: sequential steps with gates, trading latency for accuracy.
- Routing: classify, then dispatch to specialised handlers; always provide a fallback.
- Parallelisation: sectioning for independent subtasks, voting for confidence; lower latency but not lower cost.
- The patterns are workflows and compose freely; evaluate each stage and the whole.
