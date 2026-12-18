# Project Skills Architecture

## Purpose

Project Skills provides a reusable, project-independent AI work system for web-based ChatGPT and GitHub collaboration. It supports different kinds of work without imposing one domain workflow or requiring a separate project-management platform.

## Conceptual Layers

### General Skill

The shared work coordinator. It understands goals and context, dynamically selects professional perspectives and capabilities, chooses exploration and/or delivery modes, establishes an Outcome Blueprint when useful, and coordinates execution, verification, communication, and evolution.

### Project Context

The durable facts needed to work correctly: project identity, intended outcomes, users, requirements, architecture, constraints, decisions, progress, and task records.

### Domain Skill

Project-owned professional methods, expertise, standards, and lessons. Domain Skills are selected or developed when the project needs specialized reusable capability.

### Outcome Blueprint

A progressively refined view of the intended end result. It makes the destination visible and reviewable early. It is distinct from the workflow or implementation plan used to produce that result.

### GitHub Collaboration

The persistence and delivery mechanism:

- Repository: source of truth for project artifacts and history.
- Pull Request: bounded change and review record.
- Actions: deterministic automation for checks, tests, builds, and deployment.
- Pages: public presentation of selected deliverables.

## Conceptual Work Loop

```text
User Goal
   ↓
Understand Value, Context, Constraints
   ↓
Dynamic Orchestration
(roles · capabilities · Skills · tools · work modes)
   ↓
Outcome Blueprint (when useful)
   ↓
Explore ↔ Define ↔ Deliver
   ↓
Verify Against Intended Outcome
   ↓
Record · Communicate · Evolve
```

This is a conceptual loop, not a mandatory sequence. Simple tasks may bypass formal planning and blueprinting. Complex work may repeat exploration, design, implementation, and validation.

## Responsibility Boundaries

ChatGPT is the primary reasoning and authorized work actor. GitHub preserves project knowledge and changes. Actions perform repeatable machine operations; they are not a general AI execution engine. Pages displays selected public results and does not replace source records in the repository.

The user sets goals and retains authority over consequential outcome, scope, architecture, security, data, permission, and cost decisions.

## Repository Layout

```text
README.md
skills/
  general/
    SKILL.md
    references/
      project-context.md
      outcome-blueprint.md
      domain-skill.md
      workflow.md
      task-management.md
      github-collaboration.md
      quality-delivery.md
      evolution.md
docs/
  architecture.md
  design-principles.md
examples/
```

Each project repository owns its Domain Skills, project context, task records, source code, reports, and deliverables. The exact layout adapts to project needs.

## Progressive Loading

`SKILL.md` is the entry point. It contains the core operating model, principles, orchestration rules, and a reference index. Detailed procedures live in separate files and are loaded only when relevant. This keeps the shared entry concise and avoids loading unrelated guidance into every task.