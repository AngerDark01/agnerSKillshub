# Review Evidence Checklist

## Clean-break surface

Record the new public entry, owner, input/output contract, and the exact
retired surface. Search the repository for retired names and concepts, not
only exact symbols. Check imports, exports, re-exports, hidden UI controls,
feature flags, aliases, fallback branches, compatibility wrappers, old DTOs,
old worker classes, and fixtures. If any retired surface participates in the
new flow, mark `FAIL`. If its status cannot be established, mark `UNVERIFIED`.

Git history is the rollback mechanism. “Kept for safety,” “kept for tests,”
and “not currently reachable” are not valid reasons to retain old code.

## End-to-end scenarios

For the actual user trigger, record every hop and manually reason through:

- successful initialization and steady state;
- no source, one source, two sources, extra candidates, and ambiguous data;
- failed capture, failed read, invalid transform, stale timestamp, stale
  generation, out-of-order result, and partial result;
- duplicate click, cancellation, restart, worker crash, queue full, timeout,
  recovery, handover, page hide, and shutdown.

At each boundary state the entering evidence, leaving evidence, owner, and
cleanup action. Do not accept a heartbeat or child tick as proof of a complete
closed-loop result.

## Algorithm-specific questions

Ask the design's exact questions. Examples for a map initialization rewrite:

- Does the memory scan happen once and return all currently observed players?
- Does each memory sample carry the authoritative identity?
- Does the first-frame stage consume those samples instead of reading again?
- Is a common transform solved once for the player pair rather than once per
  identity or assignment?
- Are extra visual candidates filtered before expensive geometry search?
- Does Follow consume the accepted context without re-entering initialization?

Examples for concurrent Follow:

- Is there one state owner for fusion and one generation fence?
- Are visual observations, predictions, targets, and receipts ordered by their
  own timestamps/versions?
- Can a full queue silently drop steering, neutral, failure, or duration
  semantics?
- Do recovery and restart have explicit exits and cannot leave an old worker
  operating beside a new one?
- Are approved movement/path/output parameters unchanged?

## Verdict rules

Every criterion gets one verdict and evidence. Required real-world behavior
that was not exercised is `UNVERIFIED`, even when all offline tests pass. A
`FAIL` must name the exact code boundary and the smallest corrective task. An
`UNVERIFIED` must name the missing evidence and the safe next verification.
The final report must separate blockers from limitations and must not claim
production readiness while a required criterion is not `PASS`.
