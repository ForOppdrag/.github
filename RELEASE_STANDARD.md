# Oppdrag Software Release Standard (OSRS) — v1.0

Effective 2026-12-09. Maintainer-approved mandatory delivery policy.

## Scope and mandatory gate

Every new or materially updated eligible open-source Oppdrag.tech software project MUST achieve and retain OpenSSF Best Practices Passing before official delivery or production release. The project's own badge must show Passing; an in-progress badge, a Scorecard score, or a badge belonging to another repository is insufficient. Development branches, draft PRs and pre-release validation builds may exist before the gate is satisfied. Existing public projects must be brought into compliance before their next official delivery.

For proprietary, customer-confidential or otherwise ineligible projects, apply the equivalent applicable security and quality controls internally and document the reason for badge ineligibility; never publish confidential source or claim an OpenSSF badge not earned. No exception for eligible open-source delivery without explicit written approval changing this policy.

## Delivery acceptance checklist

- Define requirements, scope, license, maintainers and software architecture.
- Document installation, interfaces, limitations, contribution process and security reporting, including confidential reporting and initial response within 14 days.
- Maintain version control, semantic release tags and human-readable release notes.
- Run automated functional and regression tests, relevant static and dynamic analysis, dependency checks and secret scanning; record scope and coverage honestly.
- Review confirmed findings; remediate exploitable medium or higher severity issues in a timely manner and prioritize critical vulnerabilities. No release with known unresolved critical vulnerabilities.
- Register the repository in OpenSSF Best Practices, complete the Passing questionnaire using verifiable evidence, obtain Passing and display the dynamic badge.
- Record project identifier, assessment date, exact release candidate commit, test run URLs, remaining limitations and maintainer acceptance in the release evidence.
- Recheck badge status and current candidate controls before each official delivery. If status is lost, block delivery until restored.

## Enforcement

The project maintainer owns release approval. The badge is a necessary but not sufficient release gate; it is a project self-assessment, not independent certification. A repository-specific policy may add stricter requirements, not waive this gate. A CI workflow should fail closed if the badge status cannot be verified; the release workflow and required checks must be configured per repository. Manual publication and deployment paths must also be controlled. Do not equate installing a workflow with enforcing a branch ruleset.

## Reference implementation

Pilot: https://github.com/ForOppdrag/oppdrag-llm-calculator
OpenSSF project: https://www.bestpractices.dev/en/projects/17866
Passing achieved 2026-12-09.

## Continuous improvement

OpenSSF Scorecard, OSPS Baseline, Silver and Gold are complementary improvement targets, not substitutes for Passing. Do not invent independent reviews or attestations. Maintain evidence and reassess on substantial changes.
