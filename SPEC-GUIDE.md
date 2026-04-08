# PDH Spec System

A guided process for producing spec documents that PDH can implement autonomously. The spec is the single input to PDH's `/init` command. Its quality directly determines how well autonomous implementation goes.

## Why Specs Fail

Most specs fail for one of three reasons:

1. **Ambiguity.** The spec says "the user can manage their account" but doesn't define what "manage" means. The implementing agent makes a guess. The guess is wrong. Work gets redone.

2. **Missing edges.** The spec describes the happy path but not what happens when things break. The implementing agent either ignores error handling or invents its own approach, which may not match intent.

3. **Undecided architecture.** The spec says "build a web app" but doesn't specify the stack, the data model, or the integration points. The implementing agent picks a stack. It may be a fine stack, but it wasn't the one you wanted, and now the whole project is built on it.

Every ambiguity in a spec is a decision the autonomous implementor makes alone. The spec system exists to make those decisions explicit before implementation starts.

## What a Good PDH Spec Looks Like

A good spec for autonomous implementation has these properties:

- **Each capability has a clear definition of "done."** Not "user can log in" but "user can log in with email/password, receives a JWT, invalid credentials return a 401 with a generic error message."

- **Technical decisions are made.** Stack, data model, auth strategy, API patterns - these are decided in the spec, not left to the implementor.

- **Error paths are specified.** For every capability, the spec says what happens when the input is bad, the service is down, or the user doesn't have permission.

- **Scope has a fence.** The spec says what's explicitly out of scope. This prevents the implementor from gold-plating or building features that weren't asked for.

- **It's concise.** A 25-page PRD is too much context. A good PDH spec is 3-8 pages. Dense, specific, no filler.

## The Spec Sections

### 1. Vision
What are we building and why? 2-3 sentences. This orients every decision downstream.

### 2. Users
Who uses this? What are they trying to accomplish? This isn't marketing personas - it's functional user types and their goals. Example: "Admin users manage tenant settings and user access. End users create and share documents."

### 3. Capabilities
What the system does, organized by feature area. Each capability should be specific and testable. Bad: "Users can manage documents." Good: "Users can create, rename, duplicate, and delete documents. Documents have a title (required, max 200 chars), body (markdown), and created/updated timestamps."

### 4. Technical Design
The architecture decisions that the implementor needs to follow:
- Stack (languages, frameworks, databases, infrastructure)
- Data model (entities, relationships, key fields)
- API design (REST/GraphQL, auth mechanism, key endpoints)
- Integrations (third-party services, APIs, auth providers)
- Project structure (monorepo vs separate services, directory layout)

If you don't have opinions on some of these, say "implementor's choice" explicitly. That's better than silence, because it tells the implementor they have latitude.

### 5. Interface
What the user interacts with:
- For web/mobile: key screens, navigation structure, layout approach
- For CLI: commands, flags, output format
- For API: endpoint design, request/response shapes
- For libraries: public API surface, method signatures

You don't need mockups. You need enough specificity that the implementor builds the right screens/commands/endpoints.

### 6. Constraints
Non-functional requirements that affect implementation:
- Performance (response times, throughput, data volumes)
- Security (auth, encryption, input validation, rate limiting)
- Accessibility (WCAG level, screen reader support)
- Browser/platform support
- Deployment target (Vercel, Docker, bare metal, etc.)

Only include constraints you actually care about. Omitted constraints are implementor's choice.

### 7. Edge Cases and Error Handling
For each major capability, what happens when:
- Input is invalid
- A dependent service is unavailable
- The user doesn't have permission
- Data doesn't exist
- Concurrent operations conflict

You don't need to enumerate every possible failure. Focus on the ones where the wrong behavior would be a problem.

### 8. Out of Scope
What this project explicitly does NOT include. This is a fence that prevents scope creep during autonomous implementation. Examples: "No mobile app. No real-time collaboration. No payment processing. No admin dashboard in v1."

### 9. Acceptance Criteria
Per-capability definition of "done." These map directly to what PDH's evaluator checks against. Each criterion should be binary - it either passes or it doesn't.

## Using the Spec Command

Run `/spec` in Claude Code to walk through these sections interactively. The command asks focused questions for each section, drafts the spec based on your answers, and runs a completeness review at the end.

You can also write the spec manually using the template (`spec-template.md`) and skip the guided process entirely.

## Completeness Review

Before handing the spec to PDH's `/init`, the spec system checks for common gaps:

- Does every capability have acceptance criteria?
- Is the tech stack specified (or explicitly marked as implementor's choice)?
- Is the data model defined?
- Are auth/authorization requirements clear?
- Are error handling strategies specified for critical paths?
- Is there an Out of Scope section?
- Are there any capabilities that reference undefined concepts?

Gaps aren't blockers - they're warnings. You can proceed with gaps if you're comfortable with the implementor making those decisions. But you should know the gaps exist.
