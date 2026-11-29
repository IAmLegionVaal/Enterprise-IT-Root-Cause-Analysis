# SQL and ODBC over VPN

Created by Dewald. Anonymized reconstructed example, not a production incident record.

## Evidence boundary

This reconstruction uses only the bounded prior discussion and the explicitly supplied case summary. It contains no original logs or identifying details. Proposed checks are a reusable runbook, not assertions that those checks were performed in the original case.

## Symptom or review question

SQL/ODBC connectivity required troubleshooting around a migration and VPN path.

## What the available summary establishes

No production connection trace or proven failure layer is available for publication.

## Cause and confidence

Unconfirmed. Bitness, DSN selection, DNS, port discovery, routing, TLS and authentication must be tested separately.

## Reproducible investigation and validation

Capture client/driver/DSN architecture; validate the actual instance port, then separately test approved SQL authentication and database access.

Record the collection context, hypothesis, expected result, actual observation and alternative explanations privately. Preserve failed and successful checks. Mark each intervention separately and compare equivalent before/after conditions. Do not promote a plausible explanation to a verified root cause without discriminating evidence.

## Publication and closure criteria

Use synthetic states to reproduce the analysis. Describe a case as resolved only when the specific symptoms were rechecked. Clearly state the observation window and remaining unknowns. Keep causes unconfirmed unless causal evidence exists; never reconstruct identifying details or production output for this portfolio.
