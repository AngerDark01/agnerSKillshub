---
name: independent-rewrite-review
description: "Independently audit substantial code changes such as optimizations, refactors, algorithm rewrites, concurrency/lifecycle changes, and legacy cleanup against the approved design, implementation plan, user requirements, and clean-break rules."
---

# Independent Rewrite Review

Use this skill only when the user explicitly requests an independent review,
or when the current task explicitly requires one. Do not trigger this skill
automatically merely because a change is substantial. When triggered, it is a
release gate for that requested review.

When this skill is triggered, the implementing agent is never the sole
approver. The coordinator must create a fresh independent review subagent for
each requested review cycle. After any material fix within that cycle, perform
a new independent pass; do not reuse a verdict from the pre-fix revision. The
reviewer is read-only and must not modify production code.

The coordinator MUST dispatch the reviewer with model `gpt-6.1-sol` and
reasoning effort `medium`. `gpt-6-astra` is prohibited for this review skill.
After a material correction, the replacement reviewer must use the same model
and effort; a prior model's verdict cannot be carried forward.

Before reviewing, obtain the complete review package:

- applicable project `AGENTS.md` and this skill;
- approved design document(s) and implementation plan;
- the user's final confirmed requirements and explicit exceptions;
- the durable checkpoint and `ITERATION_LOG.md` entry;
- exact commit/diff under review;
- explicit list of retired algorithms, interfaces, workers, DTOs, flags,
  fallbacks, UI actions, files, and tests;
- known runtime evidence, with offline-only and real-world evidence separated.

Do not infer acceptance criteria from the implementation. The approved design,
plan, and final user requirements are authoritative. Read the source and the
surrounding call chain, not only the diff or passing tests.

Perform all checks below and cite file/symbol evidence:

1. Trace the real UI/event entry through every function, callback, worker,
   queue, state owner, transform, and output boundary.
2. Verify the new component has one owner, one public contract, and one
   production path. Search negatively for every retired symbol, import,
   export, UI action, worker, DTO, alias, flag, fallback, and test seam.
   "Currently unreachable" is not "physically removed."
3. Manually simulate normal startup; zero/one/two data sources; partial,
   invalid, stale, ambiguous, and out-of-order observations; cancellation;
   repeated start; process restart; worker exit; stale result; queue pressure;
   recovery; handover; and shutdown.
4. Check process/thread/timer/queue/lease ownership and generation fencing.
   Confirm no duplicate reads, silent semantic loss, cross-generation writes,
   old/new worker competition, or lifecycle deadlock.
5. Check design-specific invariants. For localization, verify memory identity
   ownership, vision/memory precedence, one shared transform calculation,
   candidate filtering, and timestamp/version/generation rules. For follow,
   verify prediction/vision/memory ordering, unchanged approved movement and
   output parameters, and explicit recovery exits.
6. Classify evidence as source reasoning, deterministic test, replay, or real
   game/Host/input evidence. Missing required real-world evidence is
   `UNVERIFIED`, never an implicit pass.

Write the verdict into the task checkpoint as a table or equivalent record:

| Criterion | Verdict | Evidence | Blocking action |
| --- | --- | --- | --- |

Use only `PASS`, `FAIL`, or `UNVERIFIED`. Any required `FAIL` or unresolved
required `UNVERIFIED` blocks completion and becomes a concrete implementation
task. The implementing agent cannot waive, reinterpret, or self-approve it.
Completion requires all required criteria to be `PASS`, no retired surface in
the new data flow, no unresolved blocking lifecycle transition, and explicit
remaining real-world limits.

For the detailed reusable checklist and evidence requirements, read
[references/review_protocol.md](references/review_protocol.md).
