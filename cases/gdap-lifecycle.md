# GDAP export lifecycle

Created by Dewald. Anonymized reconstructed example, not a production incident record.

## Evidence boundary

This reconstruction uses only the bounded prior discussion and the explicitly supplied case summary. It contains no original logs or identifying details. Proposed checks are a reusable runbook, not assertions that those checks were performed in the original case.

## Symptom or review question

Administrative relationships needed expiry and privilege review.

## What the available summary establishes

Exports are the intended evidence source; no customer relationship state is published.

## Cause and confidence

Not an incident-cause claim.

## Reproducible investigation and validation

Complete export pagination, normalize timezone-qualified expiry, distinguish terminal states from active relationships and refresh before access decisions.

Record the collection context, hypothesis, expected result, actual observation and alternative explanations privately. Preserve failed and successful checks. Mark each intervention separately and compare equivalent before/after conditions. Do not promote a plausible explanation to a verified root cause without discriminating evidence.

## Publication and closure criteria

Use synthetic states to reproduce the analysis. Describe a case as resolved only when the specific symptoms were rechecked. Clearly state the observation window and remaining unknowns. Keep causes unconfirmed unless causal evidence exists; never reconstruct identifying details or production output for this portfolio.
