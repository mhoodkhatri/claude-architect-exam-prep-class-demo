# Orchestration patterns: prompt chaining, routing, parallelisation

Date: 2026-11-30

Syllabus section: 1. Agentic architecture and orchestration

## Why it matters

Once you decide a fixed workflow fits your task, you need building blocks to assemble it. Prompt chaining, routing and parallelisation are the three core workflow patterns, and most production Claude systems are combinations of them. The exam expects you to pick the right pattern from a task description and to explain the trade-off it makes.

## Core concepts

### Prompt chaining

A task is decomposed into a **sequence of steps**, where each LLM call processes the output of the previous one. Between steps you can insert programmatic **gates**: code checks that verify intermediate output before continuing.

- **Use when** the task cleanly decomposes into fixed subtasks and you want higher accuracy by making each call simpler, trading away some latency.
- **Examples**: write marketing copy, then translate it; draft an outline, check it against criteria, then write the document.
- **Key benefit**: each step has a narrow prompt, so it is easier to write, test and debug. Gates catch errors early instead of letting them compound.

### Routing

An input is **classified**, then directed to a specialised follow-up prompt, tool or model. This allows separation of concerns and specialised prompts that do not interfere with each other.

- **Use when** there are distinct categories that are better handled separately, and classification can be done accurately (by an LLM or a traditional classifier).
- **Examples**: triage support tickets into billing, technical and refund flows; send easy questions to a small, cheap model (Haiku) and hard ones to a larger model.
- **Key benefit**: without routing, optimising the prompt for one input type can hurt the others. Routing also lets you control cost by matching model size to difficulty.
- **Risk**: the router is a single point of failure. Misclassification sends the input down the wrong path, so evaluate the classifier on its own and provide a fallback or "unsure" route to a human.

### Parallelisation

Multiple LLM calls run **simultaneously** and their outputs are aggregated by code. It has two main variations:

- **Sectioning**: break a task into **independent subtasks** run in parallel. Example: one call answers the user while another screens the input for policy violations; or separate calls review a document's security, style and performance.
- **Voting**: run the **same task several times** to get diverse outputs or higher confidence. Example: several prompts independently judge whether code contains a vulnerability, and you flag it if any (or a majority) agree.

- **Use when** subtasks are independent and can be split for speed, or when multiple perspectives raise confidence.
- **Key benefit**: lower wall-clock latency (sectioning) or higher reliability (voting). Each call can also focus on one consideration.
- **Cost**: total tokens go up, because you make more calls. Parallelism buys latency, not savings.

### Choosing between them

| Situation | Pattern |
|---|---|
| Step B needs the output of step A | Chaining |
| Different input types need different handling | Routing |
| Independent subtasks, want speed | Parallelisation (sectioning) |
| One high-stakes judgement, want confidence | Parallelisation (voting) |

The key test for parallelisation is **independence**: if call B needs call A's result, they cannot run in parallel and you have a chain.

### Combining patterns

Patterns compose. A realistic system routes a ticket, runs a chain for the chosen category, and fans out parallel checks inside one of the steps. Keep each pattern simple and measure whether added complexity improves results.

### What these patterns are not

In all three, **your code controls the flow**. The model never decides which step runs next, so these are workflows, not agents. Dynamic task decomposition by an LLM (orchestrator-worker) is a separate pattern covered later.

## Example

A support system for a software company:

```python
import asyncio

async def handle_ticket(ticket: str) -> str:
    # Routing: classify first
    category = await call_claude(ROUTER_PROMPT, ticket)   # "billing" | "bug" | "other"
    if category not in {"billing", "bug"}:
        return escalate_to_human(ticket, reason="unclassified")

    if category == "bug":
        # Parallelisation (sectioning): independent analyses at once
        repro, severity = await asyncio.gather(
            call_claude(REPRO_PROMPT, ticket),
            call_claude(SEVERITY_PROMPT, ticket),
        )
        # Prompt chaining: draft depends on both results
        draft = await call_claude(DRAFT_PROMPT, f"{ticket}\n{repro}\n{severity}")
    else:
        draft = await call_claude(BILLING_PROMPT, ticket)

    # Gate: deterministic check before sending
    if contains_pii(draft):
        return escalate_to_human(ticket, reason="pii in draft")
    return draft
```

Routing picks the path, `gather` runs independent calls concurrently, the draft step chains on their outputs, and a code gate guards the final result.

## Common mistakes / exam traps

- **Parallelising dependent steps.** If a step needs a previous output, it is a chain. Parallel calls must be independent.
- **Assuming parallelisation saves money.** It reduces latency (sectioning) or raises confidence (voting) but increases total token usage.
- **Routing without an escape hatch.** A router with no "unknown" category forces bad guesses; add a fallback or human route.
- **Confusing voting with sectioning.** Sectioning splits different subtasks; voting repeats the same task for diversity.
- **Calling a chain or router an agent.** If code fixes the control flow, it is a workflow, however many LLM calls it makes.

## Check yourself

1. Which pattern fits "translate the generated copy into French"? Why?
2. What is the purpose of a gate in a prompt chain?
3. Name two benefits of routing.
4. What is the difference between sectioning and voting?
5. A pipeline runs three review prompts concurrently over one pull request, each checking a different concern. Which pattern is it, and does it reduce cost?

<details><summary>Answers</summary>

1. Prompt chaining: the translation depends on the output of the copy-generation step, and each call stays simple.
2. A programmatic check on intermediate output that stops or redirects the pipeline early if it is wrong, so errors do not compound.
3. Any two of: specialised prompts that do not interfere; separation of concerns; cost control by sending easy inputs to cheaper models; easier per-category evaluation.
4. Sectioning runs different independent subtasks in parallel; voting runs the same task multiple times to get diverse outputs or higher confidence.
5. Parallelisation by sectioning. It lowers latency but does not reduce cost; total tokens are the same or higher.

</details>

## Key takeaways

- Chaining: sequential steps with optional gates, for tasks that decompose cleanly.
- Routing: classify, then specialise; give the router a fallback.
- Parallelisation: sectioning for speed, voting for confidence; subtasks must be independent.
- Patterns compose, and in all of them code, not the model, controls the flow.
