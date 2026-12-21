# Stop Being the Thing Inside the Loop

Date: June 10, 2026
Tags: #agents, #production, #llm
Canonical: https://aadesh-ingle.github.io/blog/stop-being-the-thing-inside-the-loop/

The term "agent loop" now covers several different systems: a cron job that prompts a model, a retry wrapper, or a model calling tools until it declares completion. Those designs have different state, stopping behavior, and failure modes despite sharing a name.

Most of those setups reduce to this:

```python
while True:
    ask_the_model_again()
```

A production loop needs a control system that reads state, chooses an action, executes it, and checks the result against an external condition. That verdict changes the next iteration and decides when the run stops.

## One word, five generations

The term has changed meaning several times since 2022.

```text
2022  ReAct        reason -> tool -> observe, one model, one cycle
2023  AutoGPT      goal-seeking, famous for spinning in place
2025  ralph        same prompt repeated over durable files
2026  /goal        productized loop, a validator decides done
now   orchestration  supervisor loops scheduling worker loops
```

ReAct introduced the think-act-observe cycle inside a model run. AutoGPT put a goal around repeated actions and exposed how easily an agent could continue without progressing. The ralph pattern emphasized durable files that accumulate work across repeated prompts. Newer product loops add external validators and supervisors that schedule specialized workers. The important change is that a validator, rather than the model generating the work, can decide whether the run is complete.

Using one term for these designs hides consequential differences.

## What a loop actually contains

A loop that can run unattended needs four parts.

The human writes the intent and stopping behavior up front: stop when tests pass, when the PR is open, or after thirty iterations.

The controller prompts the agent each tick. This is plain code, not a model. It owns the schedule, the budget, and the decision to continue.

The agent session does the work: reads the issue, edits the code, runs the tools, touches GitHub or Slack or the database.

The feedback gate checks the work. Tests, lint, a validator model, a metric, a human. The gate's verdict, not the agent's self-assessment, decides what happens next.

```python
while not done:
    action  = agent(state)          # model decides what to do
    result  = execute(action)       # tools do it
    verdict = evaluate(result)      # tests/lint/validator judge it
    state   = update(state, result, verdict)
    done    = verdict.satisfied or limits.exceeded
```

The `evaluate` step feeds a verdict back into state, so iteration twelve can respond to what happened in iteration eleven. Without it, the controller only repeats the prompt.

I wrote before about [moving negotiation policy out of the prompt and into code](/blog/evals-are-the-operating-system/). The same boundary applies here: a model produces work, while tests, policy code, or another independent check decide whether the work satisfies the task.

The loop also needs resumability across a crash, context compaction, browser refresh, or delayed human approval. Files, checkpoints, and recorded verdicts preserve progress outside the chat transcript.

**What has to survive outside the model**

1. **Intent** The goal, acceptance criteria, and explicit stop behavior. _Read every tick._
2. **Working artifacts** Files, diffs, traces, eval outputs, screenshots, or records the agent produced. _The system memory._
3. **Verdicts** Test results, lint output, judge scores, human approvals, and failed assertions. _Progress is measured here._
4. **Budget** Iterations, tokens, dollars, wall-clock, and tool-call count. _A loop without a meter is a billing bug._
5. **Stop reason** Satisfied, blocked, no progress, budget exceeded, or human intervention required. _Never let the model invent this._

## Scheduling and state

Cron can provide the schedule, but the loop body still has to read current state, choose an action, evaluate the result, and decide whether to continue. Firing the same static prompt every hour does not provide those controls.

The context window is also an unreliable state store. Iteration 27 may find a bug, iteration 28 may patch it, and iteration 29 may reveal that the tests still fail. That history needs to survive restarts and context compaction in files, task records, artifacts, or checkpoints.

## The three limits that make it production

Loops that run unattended near real money need three guardrails:

1. **An iteration cap.** Thirty steps, then stop, no appeals. Prevents the runaway.
2. **No-progress detection.** If the diff hasn't changed and the test count hasn't moved in N iterations, the loop is spinning, not working. Stop it. This is the AutoGPT lesson, paid for in 2023 and still being re-learned.
3. **A token and dollar ceiling.** A five dollar task should not be able to become a five hundred dollar bill because the gate kept saying "not yet." Track tokens, cost, and wall-clock per run, and kill at the ceiling.

These limits make unattended operation bounded and observable.

**A production loop exits for named reasons**

| Case | Signal | What happens next |
| --- | --- | --- |
| **Satisfied** | The external gate passes: tests, validator, metric, or approval. | Commit, publish, notify, or hand back the finished artifact. |
| **No progress** | Same failing test, unchanged diff, repeated tool call, or semantically identical plan. | Stop and return the trace. Do not ask the model to try harder. |
| **Budget exceeded** | Iteration, token, dollar, wall-clock, or tool-call cap tripped. | Kill the run and preserve state for review. |
| **Irreversible action** | The next step sends email, charges money, deletes data, or changes production state. | Pause for approval before the action, not after. |

**What this post is in conversation with**

- [ReAct vs. State machines](https://annpastushko.substack.com/p/react-vs-state-machines-bounding): Contrasts autonomous inner loops with explicit state and control graphs, including the different failure boundaries of each.
- [Why Agent Loops Fail in Production](https://www.cockroachlabs.com/blog/agent-loops-production-database-patterns/): Covers the database work behind unattended loops: checkpoints, transactions, audit trails, and bounded blast radius.
- [LangGraph](https://github.com/langchain-ai/langgraph): Reference implementation family for durable execution, human-in-the-loop interrupts, and stateful agents.
- [Running agents](https://developers.openai.com/api/docs/guides/agents/running-agents): Official OpenAI framing of the runner loop: tools, handoffs, approvals, and streaming build on top of the loop rather than replacing it.
- [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts): Shows how a loop can pause, persist its state, and resume after receiving external input.

## The loop is not the asset

The controller itself may be only a hundred lines of code. Its value comes from the capabilities available inside it: search, editing, tests, database queries, and pull requests.

```text
loop = schedule
     + model decision
     + tools
     + feedback
     + durable state
     + hard limits
```

An elaborate orchestration diagram does little if the workers lack reliable, tested capabilities. The scheduling layer can change while a library of named skills remains reusable across loops.

If you repeatedly paste test output into a chat, re-prompt after each failure, and decide when the task is finished, you are supplying the controller and feedback gate manually. That is reasonable while discovering what the checks should be. Once a check is stable, move it into the loop with durable state and an explicit stop condition.
