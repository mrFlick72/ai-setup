# Hexagonal architecture skill: design

Status: approved 2026-12-29

## Intent

Give coding agents, in any project, the owner's own interpretation of hexagonal architecture, so new code matches the style already used across their Go, Kotlin and Python services.

## Goals

- `SKILL.md` holds the rules shared by every service.
- Differences by language live in one reference file each, loaded only when needed.
- Folder layout is chosen by the scope of the application, not by its language.
- Usable by models other than Claude: plain Markdown, no tool-specific instructions.

## Non-goals

- Refactoring existing code unasked. The skill guides new code and flags violations.
- Teaching hexagonal architecture in general.
- Frontend code.

## Decisions

Decided by the owner:

- Common rules go in the main `SKILL.md`; differences come from language and application scope.
- An application with several domains separates them first, and each has its own inner hexagon.

Proposed from the existing code and approved by the owner:

- The domain never uses web, database or vendor types. The current user arrives through a port or as a parameter. The owner's own logging library is allowed.
- An endpoint may call a port directly for plain reads or CRUD with no rules. A rule, an ownership check or an event requires a use case.

## Approaches

1. **Shared `SKILL.md` plus a reference per language (chosen).** Loads only the relevant language.
2. One file with everything. Simplest, but loads Go details into Kotlin work.
3. One skill per language. Repeats the shared rules three times, which then drift.

## Verification

Run sample tasks (Go single-domain, Kotlin multi-domain, Python change to existing code) without the skill, then with it, and compare them against the rules.

## Left to the builder

Wording, the example, and which language details earn a place in the references.
