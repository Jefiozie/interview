---
name: interview-log
description: Log every question and answer of a developer interview session to the candidate's LOG.md. Use during any /grill-with-docs or /implement interview session in this repo, or when asked to log, record, or capture the interview.
---

Keep a complete, verbatim record of the interview so it can be discussed in person afterwards.

## Setup

1. Find the active session: the highest-numbered `sessions/candidate-NN/`. If none exists, run `./new-session.sh` first. Do not ask for or record a candidate's name.
2. Append to that session's `LOG.md`. Never rewrite or reorder earlier entries.

## When to log

Log immediately, before moving on, at each of these points:

- **After every grilling round**: one block per question (template below). Always log every question in full, even when the candidate accepts everything with "yes to all". Never collapse a round into a single line.
- **After every follow-up** you ask the candidate outside a numbered round.
- **Glossary terms and ADRs**: add a `Decision` line under the round that produced them, naming the term or ADR.
- **Implementation**: each TDD cycle (test written, passes, refactor) as a short `Implementation` entry, plus the commit hash if one is made.
- **Code review**: the findings, and which were fixed.

## Template

```
## Round N – <topic>
**Q<n> <title>** – question
- Recommended: …
- Candidate answer (verbatim): …
- Outcome: accepted | modified | rejected | unanswered
- Interviewer notes: …
```

Implementation and review entries:

```
## Implementation – <slice>
- Test: … → pass/fail
- Notes: …

## Review
- Finding: … → fixed / deferred
```

## Rules

- Candidate answers are verbatim, even when vague, wrong, or a plain "yes". For "yes on all", write that and expand it in brackets, for example "yes on all [accepts Q1–Q6 recommendations]".
- Always log the complete question text and the complete recommended answer, so the log stands alone without the chat.
- When one reply covers several questions, repeat the verbatim reply in every affected block and set Outcome per question. If the candidate deviates on one question, log that deviation in that question's block.
- Log the assistant's final design summary and the candidate's confirmation or corrections verbatim under a `## Design summary` heading. Include the full text of each glossary term and ADR created, not just its name.
- Accepting a recommendation is never a reason to skip logging: every part (questions, recommendations, answers, glossary, ADRs, implementation, review) is always logged.
- Leave "Interviewer notes" empty for the interviewer; never put your own judgement of the candidate there.
- Use `candidate-NN` only. Never write a real name in the log, glossary, ADRs or commit messages.
- Session files can still contain identifying or confidential information in verbatim answers. Keep them local and do not commit them.
- If a question was skipped or unanswered, log it with "Candidate answer: (none)".
- Don't commit unless the user asks.
