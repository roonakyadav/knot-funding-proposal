# Knot — reliability and release-readiness grant proposal

**Applicant:** Ronak Yadav ([@roonakyadav](https://github.com/roonakyadav))  
**Project:** [axonel/knot](https://github.com/axonel/knot)  
**Request:** INR 75,000, three months, part-time  
**Status:** Proposed, not funded

## Purpose
Knot is an Electron desktop developer workspace for project and session management, local agent orchestration, and safe process control. It is useful only when its execution state, remote connections, and diagnostic records are trustworthy. This proposal funds focused maintenance and engineering rather than new visual features. The work will improve reproducibility, safe failure handling, and release confidence for developers who run local tools.

## Scope and milestones
| Month | Milestone | Evidence |
| --- | --- | --- |
| 1 | Establish a reproducible Linux build and packaging baseline; audit dependency lockfile and CI; confirm the ISC license declared in package.json and add the appropriate license notice with repository-owner agreement. | Public baseline issue/checklist, validated build logs, proposed fixes and documentation. |
| 2 | Improve process lifecycle, connection-state reconciliation, and credential-redacted diagnostics. Add deterministic regression tests for failed startup, duplicate launches, interrupted tasks, and log sanitization. | Reviewed changes, passing targeted tests, documented reproduction steps. |
| 3 | Address remaining CI and packaging regressions; validate Linux AppImage installation and startup; document safe integration and known limitations, with a contributor handoff and public progress report. | CI evidence, reproducible package-validation notes, release candidate if gates pass; public report and issue backlog. |

## Budget
| Item | INR |
| --- | ---: |
| Part-time contributor development and testing (3 months × INR 25,000) | 75,000 |
| Total | 75,000 |

Funds support developer time for implementation, testing, review, documentation, and release validation. The milestones are proposals and will be adjusted if upstream requirements or review feedback change. No claim is made that funding has been approved or that a release is already ready.

## Public accountability
I will work openly through the project repository, with public issues, commits or pull requests, reproducible checks and monthly progress summaries. All funded code will follow the project license; the existing package declares ISC, and formal license-file verification is part of the first milestone. I will retain explicit approval boundaries for agent execution and avoid exposing credentials or private user data in test fixtures and logs.

This is my individual funding request; it is not a request made on behalf of every contributor or an assertion of sponsorship by FOSS United.
