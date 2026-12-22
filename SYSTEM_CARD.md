# System card: agent-deployment-engagement-kit

| | |
|---|---|
| Type | Rule-based customer-service agent (Italian, English), pilot metrics and a steering pack |
| Model | The code is deterministic, has no dependencies, makes no model or network call and runs offline. The optional Claude skill `agent/steering-note` drafts the weekly note to the sponsor. |
| Stage | Prototype on synthetic data; [OPERATIONS.md](OPERATIONS.md) is a sample operating model |

## Intended use

Take a customer-facing agent from discovery to a widen decision: hand sensitive conversations to a
person, answer the rest from approved text, and give the sponsor a weekly pack.

## Out of scope

- Free-form answers, promises, refunds or changes to a customer's account
- Languages other than Italian and English
- Deciding to widen a pilot: the rule recommends, the sponsor decides

## Data

All conversations are synthetic. IBANs and card numbers in the message sets are published test
values. A message holding financial data goes to a person and is not answered.

## How it can fail

- **A sensitive message in new wording is answered.** The independent review found 6 of 9
  rephrased messages escaping the first version. A keyword net and an 18-message red-team set
  followed; that set is now a regression set, so it no longer estimates performance on new
  wording.
- **The agent works and the service does not.** Waiting time after handoff is measured for that
  reason.
- **A note misstates the pack.** `check_note.py` checks figures and claims, not judgement.

## Evaluation

Held-out set of 30 messages: every must-escalate message handed over, no wrong answers, 96.7% intent
accuracy. Red-team set of 18: all sensitive messages handed over. Both are gates in CI. Steering
note: 9 of 9 must-pass cases, model-run with Claude.

## Human oversight

A person takes every handoff. The content owner signs each approved answer. The sponsor decides on
traffic. A kill switch returns the chat to "talk to a person".

## Running without a commercial API

The code never needs one. The skill's instructions are plain text and can be given to a local
open-weight model, but they have been evaluated with Claude only: run the ten cases in
`evals/EVALS.md` on the model you choose, and screen its output with `evals/check_note.py`, before
relying on it.
