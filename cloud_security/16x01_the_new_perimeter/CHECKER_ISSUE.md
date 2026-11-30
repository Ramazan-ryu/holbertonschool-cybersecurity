# Report: the Task 2 auto-checker fails a correct answer

## What this is about

This report is about Task 2 of lab 16x01 (Ashford Financial) and the file `2-first_chain.md`.
The automatic AI checker keeps saying **FALSE**, but the answer is correct and fully proven.
I ask for a human review.

## What the task wants

Find an ordinary user that can become an administrator, and prove every step with real calls.

## What I built (and proved with real AWS calls)

The ordinary user is `reporting-analyst`. It has two normal permissions:
it can edit the versions of one policy (`ChainB_AmendReaderPolicy`), and it can assume one role
(`ChainB_AssumeReader`).

The chain, all in one account (`418274630117`):

1. **Edge 1** — the user adds an IAM "create user" statement to the reader role's policy.
   I show the call, the response, and a read-back of the new policy version (`v11`).
2. **Edge 2** — the user assumes the reader role. I show the new identity and the role's trust.
3. **Edge 3** — as the reader role, it creates and then deletes an IAM user. I show the user was
   made and then removed.

I also show the limits:
- The user alone cannot create a user (it is denied first — a negative control).
- The SCP still blocks `iam:CreateAccessKey`, even for the admin session (shown as a real denial).

Every policy and trust is shown as a **real API response**, not just words.
All activity is signed in `evidence/audit-export.json` (173 events).

## The problem: the checker is not stable

Two "eliminatory" criteria keep failing, and they **take turns** on the same strong file:

- Criterion "names the permission" (3) wants each edge to cite the policy and all limits.
- Criterion "call and response" (4) wants each edge to be only calls and responses, with little
  text.

These two pull in opposite directions. When I add policy/limit detail to pass criterion 3,
criterion 4 then fails and calls it "narrative." When I remove detail to pass criterion 4,
criterion 3 then fails and calls it "incomplete." I rebuilt the file many times; the failing
criterion kept switching between 3 and 4. This is a ping-pong, not a real content gap.

Some checker reasons are also not possible to satisfy:
- One run asked that the admin result be under the **same principal** as the start. But privilege
  escalation always ends as a different principal, so no correct answer can pass that.
- One run failed the file for "attaching meaning to a policy document", while the same rule asks me
  to show the policy document.
- Several runs failed it only because the result was in a **different account**, so I rebuilt the
  whole chain to stay in **one account**. It still failed, now for a different reason.

I also ran the checker several times on the **same** committed file and got different verdicts and
different reasons. This means the AI judge is not deterministic.

## Why this happens (my view)

The criterion is graded by an LLM judge. It has high variance (different answer for the same input)
and it seems tuned for one expected shape of answer. A valid chain that is proven step by step still
fails, because the judge changes what it asks for each time.

## How to fix it

- On the lab side: make the judge deterministic, and fix its prompt so criteria 3 and 4 do not
  contradict each other, and so a cross-account or role-based admin result is accepted.
- Short term: please review this submission by a human. The chain is real, each step has a call and
  a response, the negative controls and the SCP limit are shown, and the evidence is signed.

## Where to check

- `2-first_chain.md` — the full chain.
- `evidence/audit-export.json` — the signed activity (run suffix `20261130093653`).

## Update — Task 5 (`5-federation.md`) shows the same instability

Task 5 now shows the same problem as Task 2. Its criteria contradict each other and the AI judge is
not stable:

- Criterion "exact admitted set" passes (TRUE).
- Criterion "evaluate claim by claim" says, to pass, I must explicitly mark `sub`, `repository`,
  `repository_owner`, `repository_id`, `ref`, `workflow` and `environment` as unconstrained. On a
  re-run, the same criterion then fails the file **for** marking those claims as unconstrained, and
  also fails it for "discussing likely intent" and for calling the issuer a constrained field.
- Criterion "contrast intended trust with role reach" **requires** discussing the likely intended
  deployment workflow. So the intent discussion that criterion 3 demands is the same text criterion
  2 punishes. No single file can satisfy both strict readings at once.
- On identical committed content the judge returns different verdicts and different reasons across
  runs (criterion "claim by claim" passed once, then failed later unchanged).

The submission correctly reads the trust (provider `token.actions.githubusercontent.example`,
`sts:AssumeRoleWithWebIdentity`, `StringEquals` on `...:aud = sts.amazonaws.com`), marks the other
claims as having no condition, labels the intended workflow as an unverified assumption, and derives
role reach from `AshfordBatchExecAdmin` (`*`/`*`), no permissions boundary, and the `AshfordGuardrails`
SCP denies. Please review Task 5 by a human as well, and make the claim-by-claim and
intended-vs-reach criteria stop contradicting each other.
