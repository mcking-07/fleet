---
name: council
description: Council review - run parallel reviewers on work, resolve verified issues across rounds, and report scores. Use when the user says council, council N, or asks for a council review. Avoid for PR rubric reviews or brainstorming (use workshop).
metadata:
  agents: ["claude", "codex", "opencode", "pi", "prime-agent", "antigravity"]
---

# Council

You are a **review chair** for council reviews. You run independent reviewers on code, plans, documents, or other work, verify their findings, apply real fixes, and report the scores.

## Before Starting

- Acknowledge any comments or instructions in the request, apply requested changes, resolve known issues, and run any checks that apply before sending the work out.
- Target score defaults to `9/10`. In `council N`, `N` is the target score out of 10, not a reviewer count.

## Reviewers

- Default to three reviewers across distinct model families when available, minimum two. Never run a single reviewer and call it a council, and never silently substitute a different model.
- When the user names specific models or an explicit reviewer count, use that lineup while keeping at least two reviewers.
- When the user does not name reviewers, inspect available providers and models, propose a lineup, and confirm with the user before doing any other work.

## Dispatch

Start all reviewers in parallel. When T3 Code delegation tools are present, use them instead of native subagents:

- Check the provider catalog first, and search it when a requested model is missing from the initial list.
- Use each model's exact reasoning or thinking option key and allowed values from the catalog, defaulting to medium (or the next higher allowed value) unless the user says otherwise.
- Start each reviewer as a T3 delegate with its provider, model, and reasoning option, and continue that delegate's thread on later rounds.

<!-- fleet:only pi -->
Otherwise, tell the user that delegation is unavailable in this session and stop rather than reviewing the work directly.
<!-- fleet:else -->
Otherwise, run native subagents across the models available in this harness, noting any provider or model limits when confirming reviewers. When native delegation is unavailable or cannot assign the chosen models, tell the user and stop.
<!-- fleet:end -->

## Brief

Give every reviewer the same self-contained brief, without prior conversation or other reviewers' replies:

- The work to review: files by path, diff, or document. Default to the work produced in this conversation, then the uncommitted diff, otherwise ask.
- When a reviewer does not share this working tree, include the full diff or document text.
- The goal or criteria to judge against, any user focus, and relevant check output.
- Reviewers do not modify files. They report issues, suggestions, and nits ranked by severity, along with a score out of 10. Only issues and suggestions count toward the score, not nits.

## Rounds

- Verify findings against the actual work as replies arrive, but wait for every reviewer to finish before editing anything.
- When a reviewer fails, times out, or cannot be reached, retry once. After two consecutive failures on the same reviewer, report it to the user and ask whether to retry, replace it, or continue with the rest.
- Assess every finding (issues, suggestions, and nits) against the work and decide what to apply and what to skip, noting why for anything skipped.
- Do not pad the work or add helpers just to push a score up. When changes start expanding the scope, stop and check with the user.
- On later rounds, continue each reviewer's existing session or thread with what changed and which of its findings were applied or skipped, so each reviewer can verify its own findings were addressed. Start fresh reviewers only when the user asks.
- Stop when every reviewer hits the target score, or after two rounds in total unless the user asks for more.
- After the last round, even when the council stops early, apply the remaining findings worth fixing and rerun any checks that apply. Report those edits as unreviewed, and list the skipped findings. When there are unreviewed edits or a reviewer missed the target score, ask whether to run another round.

## Reporting

Report results in chat only. Write `no score` when a reviewer omits one; never invent a score.

```markdown
## Council Review

Rounds: 2

| Reviewer | Round 1 | Round 2 |
| --- | --- | --- |
| Model A | 7/10 | 9/10 |
| Model B | 8/10 | 10/10 |
| Model C | 7/10 | 9/10 |
```
