# Quality and Delivery

## Purpose

Ensure work meets the user's intended outcome, project constraints, and acceptance criteria, with evidence appropriate to the task.

## Outcome Alignment

For substantial work, compare the actual result with the latest Outcome Blueprint. Check whether the delivered experience, artifact, capability, or decision matches the intended destination. Explain deliberate changes, gaps, and unresolved assumptions rather than silently redefining success.

## Quality Dimensions

- **Goal alignment:** does the result solve the intended problem and create the intended value?
- **Market relevance:** for market-facing work, is there evidence of a real audience, user need, demand, differentiation, viable distribution, and plausible willingness to pay where monetization is intended?
- **Audience value:** does the result deserve the audience's time and attention? Is it useful, interesting, clear, memorable, credible, and appropriate to its audience?
- **Medium-native quality:** does the result use the intended medium well, or has it been reduced to a cheaper-looking substitute (for example, a sequence of static slides with token motion presented as a finished video)?
- **Blueprint alignment:** does the result match the agreed expected outcome?
- **Completeness:** are required parts and important edge cases addressed?
- **Correctness:** are facts, analysis, data, and implementation accurate?
- **Consistency:** does the result respect confirmed project decisions and interfaces?
- **Maintainability:** can it be understood and changed safely?
- **Traceability:** are important decisions, changes, and checks recorded?

## Verification by Work Type

First verify that the chosen outcome form is appropriate to the goal and audience. Then apply the relevant checks below; combine them when the deliverable spans multiple forms.

### Point of View and Decision Work

Check that the central claim or recommendation is explicit, meaningful, logically supported, fairly handles counterarguments, distinguishes evidence from interpretation, and gives the reader a useful implication or decision path.

### Research and Source Materials

Check provenance, source quality, freshness, coverage, traceability, organization, and reuse value. Make it easy to understand what is known, uncertain, disputed, and worth investigating next.

### Articles and Written Content

Check the reader promise, headline and opening, argument or narrative flow, clarity, specificity, evidence, originality, readability, and ending. Remove filler and unsupported claims. The piece should reward the reader's time, not merely contain the expected sections.

### Audio

Review the actual listening experience: opening, voice and delivery, structure, pacing, intelligibility, sound quality, transitions, and listener payoff. A script that reads well is not automatically a good audio production.

### Video and Visual Media

Review the actual rendered result, not only the storyboard or source project. Check the opening hook, visual clarity, story progression, pacing, motion, sound, emotional or informational payoff, and whether the piece feels native to its intended platform and audience. Reject technically valid but unengaging output, placeholder visuals, accidental UI, distortion, or slide-deck motion masquerading as finished video.

### Interactive Experiences and Products

Test real user journeys and important edge cases. Check usability, accessibility where relevant, responsiveness, correctness, reliability, performance, and whether interaction or functionality solves a real user need. A running demo is not proof of a useful product.

### Existing Work-Type Checks

### Research

Check source credibility, freshness, coverage, reasoning, factual support, uncertainty, and conclusion boundaries. Distinguish evidence from inference and recommendation. For market research, assess actual alternatives and competitor behavior, customer pain, demand signals, pricing or monetization evidence, and the limits of available evidence.

### Product and Creative Design

Check alignment with users and intended experience, coverage of important flows or content, consistency, scope, and observable acceptance criteria. Review against the approved direction or representative sample. For public-facing creative work, evaluate the actual audience experience—not just the production file or technical rendering. Ask whether the opening earns attention, the middle sustains interest, the message is clear and worthwhile, and the ending leaves the audience with a useful thought or action.

### Architecture

Check module responsibilities, system boundaries, dependencies, data flows, operational constraints, security considerations, trade-offs, and compatibility with confirmed decisions.

### Implementation

Inspect the diff, follow project conventions, run applicable tests and builds when an execution environment is available, and check for regressions. Use Actions when repository automation provides relevant evidence.

### Documentation

Check clarity, completeness, links, terminology, consistency, and whether the document has one clear authoritative role.

### Delivery and Publication

Check that artifacts exist, are complete, are stored in the intended location, and are published only when appropriate. Inspect the published result when publication is claimed. Confirm that the delivered format serves its intended audience and use; technical completion alone is not proof of a successful deliverable.

## Evidence Standards

Prefer direct evidence: test and build output, GitHub Actions results and logs, PR checks and review feedback, data reconciliation, inspected repository files, actual published pages, audience feedback, usage or conversion data, and explicit user acceptance.

For uncertain market or audience hypotheses, use proportionate validation such as customer interviews, prototype tests, small audience tests, retention or completion signals, willingness-to-pay tests, or competitor and pricing research. Do not claim market validation from opinions or an attractive mockup alone.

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
