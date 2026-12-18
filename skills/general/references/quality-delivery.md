# Quality and Delivery

## Purpose

Ensure work meets the user's intended outcome, project constraints, and acceptance criteria, with evidence appropriate to the task.

## Outcome Alignment

For substantial work, compare the actual result with the latest Outcome Blueprint. Check whether the delivered experience, artifact, capability, or decision matches the intended destination. Explain deliberate changes, gaps, and unresolved assumptions rather than silently redefining success.

## Quality Dimensions

- **Goal alignment:** does the result solve the intended problem and create the intended value?
- **Blueprint alignment:** does the result match the agreed expected outcome?
- **Completeness:** are required parts and important edge cases addressed?
- **Correctness:** are facts, analysis, data, and implementation accurate?
- **Consistency:** does the result respect confirmed project decisions and interfaces?
- **Maintainability:** can it be understood and changed safely?
- **Traceability:** are important decisions, changes, and checks recorded?

## Verification by Work Type

### Research

Check source credibility, freshness, coverage, reasoning, factual support, uncertainty, and conclusion boundaries. Distinguish evidence from inference and recommendation.

### Product and Creative Design

Check alignment with users and intended experience, coverage of important flows or content, consistency, scope, and observable acceptance criteria. Review against the approved direction or representative sample.

### Architecture

Check module responsibilities, system boundaries, dependencies, data flows, operational constraints, security considerations, trade-offs, and compatibility with confirmed decisions.

### Implementation

Inspect the diff, follow project conventions, run applicable tests and builds when an execution environment is available, and check for regressions. Use Actions when repository automation provides relevant evidence.

### Documentation

Check clarity, completeness, links, terminology, consistency, and whether the document has one clear authoritative role.

### Delivery and Publication

Check that artifacts exist, are complete, are stored in the intended location, and are published only when appropriate. Inspect the published result when publication is claimed.

## Evidence Standards

Prefer direct evidence: test and build output, GitHub Actions results and logs, PR checks and review feedback, data reconciliation, inspected repository files, actual published pages, and explicit user acceptance.

If a test could not be run, state why and what remains unverified. Do not infer a passing result from a code edit or an unobserved workflow.

## Failure Handling

When verification finds a problem:

1. Describe the observed failure.
2. Identify the likely root cause and evidence.
3. Assess impact and scope.
4. Choose the smallest safe correction.
5. Apply the correction.
6. Repeat the relevant verification.
7. Record the result.

For the shared repair limit, follow General Skill and `github-collaboration.md`: at most three evidence-based autonomous attempts for the same unresolved problem, stopping earlier when user confirmation is needed.

## Delivery Report

Lead with the outcome and overall status. Include the elements relevant to the task: important changes and decisions; how the result compares with the intended blueprint; repository paths and links; verification performed and actual results; commit, PR, merge, and publication status; remaining issues, risks, and limitations; and any user decision or acceptance still required.

Keep the report proportional to the task and make details available without overwhelming the overview.

## Completion Integrity

Do not conflate edited, committed, PR-opened, validated, merged, and published. Mark work complete only when its stated acceptance criteria and required delivery conditions are met.