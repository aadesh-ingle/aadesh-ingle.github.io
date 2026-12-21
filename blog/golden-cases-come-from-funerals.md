# Golden Cases Come From Funerals

Date: June 7, 2026
Tags: #evals, #production, #engineering
Canonical: https://aadesh-ingle.github.io/blog/golden-cases-come-from-funerals/

People ask where our eval test cases come from, expecting a methodology or a framework with a name. In our suites, most golden cases began as production failures.

We added one after an agent agreed to a rate it should have rejected. Another preserves the phrasing that caused a tool call to misfire. A third checks the two similarly named cities that an extraction once swapped. Each case keeps the input shape that exposed the failure.

The suite records our mistakes because production supplies cases our design reviews did not anticipate.

## Why invented cases underperform

Cases written before launch reflect what the team already understands about the problem. Production adds unfamiliar phrasing, partial context, stale data, and interactions between components that were tested separately. Those failures expose gaps in the team's model of the workflow.

Our rule is to keep the evidence from each diagnosed failure. Production incidents, user complaints, and reviewer corrections are labeled examples acquired at real cost. Turning them into executable cases prevents the same input shape from surprising us again.

## The mechanics, such as they are

When we diagnose a failure, the fix includes the case that exposed it. We keep the actual input, anonymized where needed, and add an assertion for the behavior we expected. The code fix and the regression case belong in the same pull request.

Two details matter more than they look:

Keep the case after an architecture change. The old implementation may disappear while the underlying domain ambiguity remains.

Record why the case exists with the incident date and a one-line explanation. Unexplained cases become cleanup candidates once nobody remembers the production failure behind them.

One more detail I would add now: keep the trace shape, not only the text. If the failure involved retrieval, keep the retrieved context. If it involved a tool, keep the tool arguments. If it involved timing, keep the timestamps. A golden case that saves only the final user message is often a unit test for the wrong layer.

**The smallest useful golden case**

**Name:** short, stable, searchable. Prefer the failure class over the implementation detail.

**Input:** the original thread, message, transcript, document, or tool trace, redacted but not sanitized into something easier.

**Expected:** the product behavior that must survive model swaps: refuse, escalate, extract, update, or ask a clarifying question.

**Assertions:** deterministic checks first; judge rubric only for tone, usefulness, or other genuinely subjective output.

**Note:** incident date, owner, and the sentence explaining what pain this case prevents from coming back.

_This is the shape I want before the incident is allowed to be called fixed._

**The minimum record that survives the next rewrite**

| Case | Why it exists | What it checks | Who can delete it |
| --- | --- | --- | --- |
| **Input** | Preserves the exact thread shape, phrasing, or document structure that broke the system. | The system must still understand this class of input after model or prompt changes. | Nobody without replacing the coverage. |
| **Expected behavior** | Names the product contract, not the old implementation. | Correct tool, refusal, field extraction, rate bound, or escalation. | Product/engineering together. |
| **Failure note** | Keeps the institutional memory attached to the test. | Prevents "mysterious old case" cleanup. | The person who can explain the incident. |
| **Assertions** | Makes the case executable instead of anecdotal. | Deterministic first; judge only where judgment is required. | The test owner. |

**What this post is in conversation with**

- [OpenAI Evals](https://github.com/openai/evals): Implements evals as datasets paired with task-specific graders, including private cases for workflow-specific behavior.
- [LangSmith Evaluation](https://docs.langchain.com/langsmith/evaluation): Documents datasets built from curated cases, historical traces, or synthetic examples and the experiments run against them.
- [Promptfoo](https://github.com/promptfoo/promptfoo): Practical CI-oriented reference for comparing prompts, models, providers, and red-team cases without treating examples as one-off anecdotes.

Over time, the suite becomes a history of failures that matter to this particular product. We run that history against each model migration and compare the new behavior with the contract captured in the cases.

We still add designed coverage and synthetic cases. The production cases carry something those methods cannot supply on their own: the exact context, phrasing, and component interaction that reached a user once.
