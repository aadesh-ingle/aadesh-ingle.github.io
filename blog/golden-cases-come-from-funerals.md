# Golden Cases Come From Funerals

Date: June 7, 2026
Tags: #evals, #production, #engineering
Canonical: https://aadesh-ingle.github.io/blog/golden-cases-come-from-funerals/

People sometimes ask where our eval test cases come from, usually expecting a named framework or a tidy sampling rubric. The honest answer is much less glamorous: almost all of our golden cases started as production failures.

One came from an agent that agreed to a rate it should've rejected. Another preserves the exact phrasing that caused a tool call to misfire. A third exists because an extraction step once swapped two similarly named cities. Each case holds onto the messy input that actually broke us.

Cases you invent before launch mostly reflect what your team already knows to worry about. You write tests for the edge cases you talked through in design review, and the system passes them. Then real traffic shows up with half-finished context, stale records, awkward phrasing, and strange interactions between two components that worked fine when tested apart. Those failures map the real blind spots in how you thought the workflow behaved.

Every production incident, user complaint, and human reviewer correction is a labeled example you already paid for. Letting it evaporate into a Slack thread after the hotfix goes out is a waste. Turning it into an executable test keeps that exact shape from blindsiding you again after the next prompt tweak or model upgrade.

## What goes into the PR

Whenever we diagnose a production bug, the regression case goes into the same pull request as the fix. We name the case after the failure class so it's easy to search later, then save the real input (redacted for PII, but leaving the typos, formatting quirks, and awkward wording intact). If you clean the text up while turning it into a fixture, you end up turning a real bug into an easy toy example.

The assertion specifies the product behavior that has to survive future model swaps: refuse the rate, escalate to a human, extract the right city, call the right update tool, or ask a clarifying question. Deterministic checks handle everything objective first; a judge rubric only steps in for genuinely subjective qualities like tone or helpfulness.

We also attach a short note with the incident date, an owner, and one sentence explaining what broke. Without that breadcrumb, six months later somebody doing test cleanup will look at a weird-looking fixture, have no idea why it exists, and delete it. And we keep those cases across architecture rewrites. You might throw out the old implementation, and the same messy ambiguities in your customer's data will still be there.

One habit I wish we'd started earlier is saving the full trace shape along with the message text. If a failure involved retrieval, keep the retrieved context. If a tool misfired, keep the tool arguments. If timing triggered the bug, keep the timestamps. Saving only the final user message often leaves you testing the wrong layer of the stack.

We still write designed coverage and synthetic tests before shipping new features. Production cases supply what synthetic ones miss: the exact mix of phrasing, stale state, and interacting components that actually reached a user once. We run that whole history against every model migration we do.
