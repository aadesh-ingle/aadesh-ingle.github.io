# Stop Being the Thing Inside the Loop

Date: June 10, 2026
Tags: #agents, #production, #llm
Canonical: https://aadesh-ingle.github.io/blog/stop-being-the-thing-inside-the-loop/

If you've ever spent an afternoon pasting failing test output into a chat window, watching a model patch a file, re-running the suite, and pasting the next traceback back in, you already know what an agent loop is. You were the loop. You held the goal in your head, decided whether the last attempt helped, and knew when to call it quits.

That manual habit is fine while you're still figuring out what "done" looks like. The trouble starts when teams try to automate it and end up shipping something that reduces to this:

```python
while True:
    ask_the_model_again()
```

People call a cron job that prompts a model an "agent loop." They use the same phrase for a retry wrapper, or a chat session calling tools until the model announces it's finished. Those systems have completely different state models and failure modes, even though they share a label.

## How the word got overloaded

The phrase has shifted meaning almost every year since 2022:

```text
2022  ReAct        reason -> tool -> observe, one model, one cycle
2023  AutoGPT      goal-seeking, famous for spinning in place
2025  ralph        same prompt repeated over durable files
2026  /goal        productized loop, a validator decides done
now   orchestration  supervisor loops scheduling worker loops
```

ReAct put a think-act-observe cycle inside a single model run. AutoGPT wrapped a goal around repeated calls and showed everyone how easily a model can burn tokens while making zero headway. The ralph pattern leaned on durable files on disk so progress could accumulate across fresh prompts. Newer setups add independent validators and supervisor loops that dispatch specialized workers.

The real divide in that timeline is who gets to declare victory. As Ann Pastushko laid out when comparing [ReAct loops and state machines](https://annpastushko.substack.com/p/react-vs-state-machines-bounding), an inner loop where the model controls its own exit has a very different blast radius from a system where an external check decides whether the run is done.

## Moving the controller out of your head

Once you want a loop to run unattended, you have to take the job you were doing by hand and hand it to plain code.

You start by writing down the intent and the stop rule up front: finish when the tests pass, when the PR is open, or when you hit thirty iterations. A small controller in regular code owns the schedule, tracks the budget, and decides whether to run another tick. Inside each tick, the agent session does the messy work of reading the issue, editing files, running tools, or touching GitHub, Slack, and the database. Then a feedback gate (tests, a linter, a metric, a separate validator model, or a human) checks the result.

```python
while not done:
    action  = agent(state)          # model decides what to do
    result  = execute(action)       # tools do it
    verdict = evaluate(result)      # tests/lint/validator judge it
    state   = update(state, result, verdict)
    done    = verdict.satisfied or limits.exceeded
```

That `evaluate` line is the hinge. Because the verdict gets written back into `state`, iteration twelve can react to what failed in iteration eleven. Skip that step and you're just running the same prompt over and over hoping for a luckier sample.

I wrote earlier about [moving negotiation policy out of the prompt and into code](/blog/evals-are-the-operating-system/). The same boundary holds here. Let the model propose edits and call tools; let tests, policy checks, or an independent validator decide if the work passed.

The context window is also a terrible database. Iteration 27 finds a bug, iteration 28 patches it, and iteration 29 shows the tests are still red. If that history only lives inside a chat transcript, a crash, context compaction, browser refresh, or delayed human approval wipes it out. The intent, the artifacts on disk (diffs, traces, eval outputs, screenshots), the recorded verdicts, the budget counters, and the final stop reason all have to live outside the model. Storing checkpoints and audit trails in real files or tables (using the [production database patterns](https://www.cockroachlabs.com/blog/agent-loops-production-database-patterns/) Cockroach Labs documented for agent loops) is what lets a run pause via something like [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) and pick back up cleanly hours later.

## Caps, exits, and what actually matters

Cron can trigger a tick on a schedule, sure, but firing the same static prompt every hour still lacks state and a stop condition. Before letting any loop run near real accounts or real money, I put hard limits outside the model.

First, a strict iteration cap: thirty steps, then stop, with no appeals. Second, no-progress detection. If the diff hasn't moved and the failing test count is identical for N iterations in a row, the agent is stuck. AutoGPT taught everyone that lesson in 2023 and teams are still paying tuition on it. Third, a token and dollar ceiling per run alongside wall-clock limits. A five-dollar task should never turn into a five-hundred-dollar invoice because a strict validator kept replying "try again."

Every exit should land in an explicit, controller-assigned bucket so you can audit what happened without guessing from a truncated transcript:

| Case | Signal | What happens next |
| --- | --- | --- |
| **Satisfied** | The external gate passes: tests, validator, metric, or approval. | Commit, publish, notify, or hand back the finished artifact. |
| **No progress** | Same failing test, unchanged diff, repeated tool call, or semantically identical plan. | Stop and return the trace instead of asking the model to try harder. |
| **Budget exceeded** | Iteration, token, dollar, wall-clock, or tool-call cap tripped. | Kill the run and preserve state for review. |
| **Irreversible action** | The next step sends email, charges money, deletes data, or changes production state. | Pause for approval before executing the side effect. |

Once you strip away the hype, the whole architecture fits on a napkin:

```text
loop = schedule
     + model decision
     + tools
     + feedback
     + durable state
     + hard limits
```

The controller itself is usually around a hundred lines of boring code. You'll probably rewrite or swap that scheduling layer before long. What actually lasts is the library of tested capabilities underneath it: reliable search, clean file edits, fast test runners, safe database queries, and clear PR tooling. Elaborate multi-agent diagrams don't rescue flaky tools.
