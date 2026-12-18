# Project Skills

A reusable, project-independent AI work system for web-based ChatGPT and GitHub collaboration.

Project Skills helps ChatGPT organize work around user goals rather than a fixed process. It dynamically selects professional perspectives, capabilities, methods, tools, and work modes; makes expected outcomes visible early when useful; and coordinates execution, verification, and continuous improvement.

## Core Model

**User goal + project context → dynamic orchestration → outcome blueprint (when useful) → exploration and/or delivery → verification → evolution.**

- **General Skill** defines cross-project work principles and orchestration methods.
- **Project context** preserves project facts, decisions, constraints, and progress.
- **Domain Skills** provide specialized professional methods and belong to their respective project repositories.
- **GitHub** provides durable storage, change management, automation, and publication.

## General Skill

The entry point is [skills/general/SKILL.md](skills/general/SKILL.md). It is intentionally concise and loads detailed guidance progressively.

Key references:

- [Project context](skills/general/references/project-context.md)
- [Outcome Blueprint](skills/general/references/outcome-blueprint.md)
- [Domain Skill management](skills/general/references/domain-skill.md)
- [Workflow selection and dynamic orchestration](skills/general/references/workflow.md)
- [Task management](skills/general/references/task-management.md)
- [GitHub collaboration](skills/general/references/github-collaboration.md)
- [Quality and delivery](skills/general/references/quality-delivery.md)
- [Evolution](skills/general/references/evolution.md)

## Architecture and Principles

- [Architecture overview](docs/architecture.md)
- [Design principles](docs/design-principles.md)

## Project Adoption

A project using this system should keep its own project context, task records, Domain Skills, source code, and deliverables in its repository. The shared repository provides the General Skill; it does not centralize every project's professional knowledge.

Start with the entry Skill and adopt only the references and mechanisms that add value. Simple tasks should remain simple; substantial work should make its intended outcome visible and maintain enough durable context for continuity.