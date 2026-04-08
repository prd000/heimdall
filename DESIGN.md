# PDH - System Design

**Version:** 0.2
**Date:** April 4, 2026
**Status:** Draft - Pre-Implementation

---

## 1. What This Is

PDH is a general-purpose agent harness for Claude Code desktop that enables autonomous software implementation from a spec document. The user provides a well-articulated specification. PDH decomposes it into a plan, implements it item by item, and uses a separate evaluator agent to review work and control plan progression. The user's role shifts from directing work to providing the spec and intervening when needed.

PDH also supports interactive and multi-session workflows, but autonomous execution from a spec is the primary design target.

### Core Problems Solved

1. **Session amnesia** - Persistent state files on disk bridge context across sessions
2. **Scope drift and premature completion** - An external plan defines "done"; the implementing agent cannot mark its own work complete
3. **Self-evaluation failure** - A separate evaluator subagent with read-only tools reviews all work; the implementor and the judge are never the same context
4. **Context degradation** - Exploratory and review work is offloaded to subagents with isolated context windows; the main agent's context stays focused on implementation
5. **Harness debt** - Every component is independently removable; the system is designed to get simpler as models improve

---

## 2. Design Principles

**State on disk is the backbone.** Every other component is a convenience wrapper around reading and writing persistent state files. Delete everything except the state files and CLAUDE.md, and the system still works.

**Every component is independently removable.** No skill assumes another skill has run. No subagent assumes a hook is active. The state layer is the only shared dependency.

**The harness gets simpler over time.** Each component encodes an assumption about what the model can't do well on its own. Remove components as models improve.

**Functional directives over persona descriptions.** Skills and subagents describe what to do, not who to be.

**Natural language state.** State files are markdown for Claude to read, not YAML/JSON for a parser. Claude is the primary consumer.

**The evaluator is the authority on completion.** The implementing agent never marks its own work done. Only the evaluator updates plan status. This is the single most important structural constraint in the system.

---

## 3. Architecture Overview

```
Layer              Mechanism               Purpose
-----              ---------               -------
State Layer        Files on disk            Persistent memory + plan of record
Instruction Layer  CLAUDE.md + commands     Operating contract + workflows
Agent Layer        .claude/agents/          Role separation (eval, scout)
Hook Layer         .claude/settings.json    Lightweight lifecycle automation
```

### File Structure

```
project-root/
├── CLAUDE.md                          # Operating contract
├── .claude/
│   ├── agents/
│   │   ├── evaluator.md               # Skeptical reviewer + plan authority
│   │   └── scout.md                   # Codebase explorer (read-only)
│   ├── commands/
│   │   ├── init.md                    # First-time setup from spec
│   │   ├── resume.md                  # Session startup orientation
│   │   ├── checkpoint.md             # Manual session save
│   │   ├── plan.md                    # Create/update work plan
│   │   ├── eval.md                    # Trigger evaluator review
│   │   └── run.md                     # Autonomous execution loop
│   └── settings.json                  # Hook definitions
├── .state/
│   ├── project.md                     # Living doc: what, where, what's next
│   ├── log.md                         # Append-only session history
│   └── plan.md                        # Work plan (evaluator-controlled)
├── spec.md                            # User-provided specification (input)
└── ... (project files)
```

`.state/` lives at the project root. These are project artifacts, not Claude configuration. They should be version-controlled and visible to collaborators.

---

## 4. State Layer

### 4.1 project.md - The Living Document

Answers the question: "If a new engineer showed up right now with zero context, what would they need to know to start contributing?"

Rewritten (not appended) at every checkpoint. Always reflects current reality.

```markdown
# Project State

## What This Project Is
[1-3 sentences. What are we building and why.]

## Spec Reference
[Path to the spec document. Brief note on scope.]

## Current Status
[What state is the project in right now. What works, what doesn't,
what's partially built.]

## Architecture Decisions
[Key technical choices made and why. Only decisions that future context
windows need to avoid contradicting or redoing.]

## Active Work
[What is currently being implemented. If mid-task, the specific state
of that task.]

## Known Issues
[Bugs, limitations, or problems identified but not yet addressed.]

## What's Next
[The next items from plan.md to be implemented. This is derived from
the plan but kept here for quick orientation.]

## Do Not
[Approaches tried and failed. Decisions explicitly rejected. Patterns
that looked right but broke. This section prevents future context
windows from repeating mistakes.]
```

**Key properties:**
- Natural language for Claude to read; a human should understand the project state in under 60 seconds
- Rewritten at each checkpoint, never appended - always reflects current reality
- The "Do Not" section is the highest-value piece of context for preventing repeated failures

### 4.2 log.md - The Session Log

Append-only history. Safety net for when `project.md` alone doesn't have enough context.

```markdown
# Session Log

## Session: 2026-04-04 14:30
**Mode:** autonomous / interactive
**Goal:** [What was being accomplished]
**Work Done:**
- [Concrete completions]
**Eval Results:**
- [Summary of evaluator findings, pass/fail per item]
**Deferred:**
- [Started but not finished, or identified but not started]
**Issues Encountered:**
- [Problems hit, how resolved or why not]
**Handoff Notes:**
[Anything the next context window specifically needs to know]

---
```

**Key properties:**
- Append-only, never rewritten
- Bounded: checkpoint keeps only the last 15 entries; older entries archived to `log-archive.md`
- Handoff Notes field is explicitly for information that matters to the next context but doesn't rise to changing project.md

### 4.3 plan.md - The Work Plan (Evaluator-Controlled)

The external definition of "done." Created during `/init` from the user's spec. **Only the evaluator subagent updates item status.** The implementing agent proposes completion; the evaluator confirms or rejects.

```markdown
# Work Plan

## Source
Derived from: spec.md
Generated: 2026-04-04
Last evaluated: 2026-04-04 15:30

## Objective
[What "done" looks like for this project.]

## Work Items

### [Category / Feature Area]
- [ ] Item description
- [ ] Item description
  - [ ] Sub-item if needed

### [Another Category]
- [x] Completed item (marked by evaluator, session ref)
- [~] Partial - [evaluator notes on what remains]
- [ ] Pending item

## Evaluator Notes
[Running notes from the evaluator about plan-level concerns: scope
gaps, items that may need to be added, dependencies between items
that affect ordering, items that were rejected and need rework.]
```

**Key properties:**
- Created from spec during `/init` or `/plan`
- Checkbox format: `[ ]` pending, `[x]` complete (evaluator only), `[~]` partial
- Evaluator Notes section gives the evaluator a place to flag plan-level issues (not just item-level bugs) - e.g., "the spec calls for OAuth but no item covers token refresh"
- The implementing agent reads this to know what to work on next; it never writes to this file

---

## 5. Instruction Layer

### 5.1 CLAUDE.md

```markdown
# PDH - Project Development Harness

This project uses PDH for autonomous implementation with evaluator-controlled
quality gates.

## Operating Contract

1. At session start, read `.state/project.md` and the most recent entries in
   `.state/log.md`. If `.state/plan.md` exists, read it. Orient before working.

2. Never mark a plan item complete yourself. After finishing implementation of
   a plan item, invoke the evaluator agent to review the work. The evaluator
   decides whether the item passes, fails, or is partial. The evaluator updates
   plan.md.

3. When running autonomously (/run), work one plan item at a time. After each
   item, trigger evaluation. If the evaluator passes the item, move to the next.
   If the evaluator fails the item, address the feedback before moving on.

4. Checkpoints are manual. Run /checkpoint when the user requests it, or when
   you detect that the user is ending the session.

5. When you encounter a problem or make a decision that future context windows
   need to know, note it for inclusion in project.md at the next checkpoint.

6. Consult the "Do Not" section of project.md before attempting any approach.
   If a prior context window recorded a failure, do not repeat it without a
   fundamentally different strategy.

7. Read the spec document (path in project.md) when you need to verify intent
   or resolve ambiguity. The spec is the source of truth for what should be
   built. plan.md is the source of truth for what has been built.
```

### 5.2 /init - First-Time Setup

**Trigger:** User runs `/init` with a spec document available.

**Behavior:**

1. Check if `.state/project.md` already exists. If yes, warn and confirm.
2. Locate the spec document:
   - If a file path was provided with the command, use it.
   - If not, ask the user where the spec is.
   - If there is no spec: ask the user to describe what we're building (fallback to interactive mode).
3. Read the spec document in full.
4. If existing codebase: spawn the **scout** subagent to explore the project structure, tech stack, and current state. Scout returns a structured summary.
5. Decompose the spec into a work plan:
   - Identify categories/feature areas
   - Break each into implementable work items
   - Order by dependency (items that other items depend on go first)
   - Present the proposed plan to the user for review
   - User can add, remove, reorder, or adjust items
6. Write `.state/project.md` with initial content (including spec path).
7. Write `.state/plan.md` with the approved work plan.
8. Write `.state/log.md` with a first entry noting initialization.
9. Git commit `.state/` with message: `pdh: initialize project state`.

**Key design choices:**
- The scout handles codebase exploration in its own context window. Only the summary enters the main context.
- The plan is co-created with the user, not generated autonomously. The user approves the decomposition before implementation begins. This prevents cascading errors from a bad plan.
- Git commit on init creates a baseline for future diffs.

### 5.3 /run - Autonomous Execution Loop

**Trigger:** User runs `/run` to start autonomous implementation.

This is the primary command for PDH's core use case. It implements the plan item by item with evaluator gates between each item.

**Behavior:**

```
LOOP:
  1. Read .state/plan.md
  2. Find the next uncompleted item (first [ ] in order)
  3. If no uncompleted items remain → report completion, stop
  4. Read .state/project.md for current context
  5. Read the spec if needed for clarification on the current item
  6. Implement the item
  7. When implementation is complete:
     a. Spawn the evaluator subagent with:
        - The plan item description
        - The git diff since last eval (or last checkpoint)
        - Path to plan.md (for context on what's been done and what remains)
        - Path to spec.md (for verifying against intent)
     b. Evaluator reviews, updates plan.md:
        - [x] if the item passes
        - [~] with notes if partial
        - [ ] unchanged if it fails, with issues noted
     c. Read the evaluator's report
  8. If PASS → loop back to step 1
  9. If PARTIAL or FAIL:
     a. Read the evaluator's feedback
     b. Address the issues
     c. Re-trigger evaluation (go to step 7)
  10. After every N items (configurable, default 3), update project.md
      with current status (mini-checkpoint without full session log entry)
```

**Key design choices:**

- **One item at a time.** This prevents the scope drift problem. The implementing agent has a single, bounded objective at any point.
- **Evaluator gates are mandatory.** The loop cannot advance to the next item without evaluator approval. This is the structural enforcement of "the implementor doesn't grade its own work."
- **Mini-checkpoints every N items.** project.md gets updated periodically during autonomous runs so that if the session is interrupted (context limit, crash, user intervention), the state files reflect recent progress. These are lighter than full checkpoints - no log entry, no user review.
- **The loop reads plan.md fresh each iteration.** Because the evaluator may have added notes, flagged dependencies, or adjusted items, the implementing agent always works from the evaluator's latest version of the plan.
- **Re-evaluation on failure.** If the evaluator rejects an item, the implementor fixes and re-submits. This creates the generator-evaluator feedback loop from Anthropic's research, but within Claude Code's native subagent mechanism.

**Context management during long runs:**

In autonomous mode, the main agent's context will grow. Claude Code's built-in compaction handles this - earlier conversation is summarized as the window fills. The key context (state files, current plan item, evaluator feedback) is re-read from disk on each iteration, so compacted conversation history is acceptable loss.

The evaluator runs in a fresh context window every invocation, so it never suffers from context degradation. This is a structural advantage of the subagent approach.

### 5.4 /resume - Session Startup

**Trigger:** User returns to a project and wants full orientation.

**Behavior:**

1. Read `.state/project.md` in full.
2. Read the last 3 entries from `.state/log.md`.
3. Read `.state/plan.md` - summarize progress (X of Y items complete).
4. Check git status for uncommitted changes, unmerged branches.
5. Present orientation:
   - "Here's where we are: [summary]"
   - "Plan progress: [X/Y items complete]"
   - "Last session: [summary of most recent log entry]"
   - "Next up: [next uncompleted plan item]"
   - Git state if notable
6. Ask the user: continue autonomously (/run) or work interactively?

### 5.5 /checkpoint - Manual Session Save

**Trigger:** User explicitly requests a checkpoint. Never automatic.

**Behavior:**

1. Summarize work since last checkpoint:
   - Goal, completions, deferrals, issues, handoff notes
2. Present summary to user for review. Allow edits.
3. Append session entry to `.state/log.md`.
4. Rewrite `.state/project.md` to reflect current reality.
5. If log.md exceeds 15 entries, archive older entries.
6. Git commit `.state/` with message: `pdh: checkpoint - [brief summary]`.

**Manual-only rationale:** Automatic checkpoints create noise and take control away from the user. The user decides when state is worth persisting. During autonomous `/run`, mini-checkpoints to project.md provide crash safety without the overhead of a full checkpoint.

### 5.6 /plan - Work Planning

**Trigger:** User wants to create or revise the work plan outside of `/init`.

**Behavior:**

1. If no plan exists: read project.md and spec, interview user, generate plan, get approval, write plan.md.
2. If plan exists: read current plan, ask what needs to change, update, present diff, get confirmation.

### 5.7 /eval - Manual Evaluation

**Trigger:** User wants to review specific work outside the autonomous loop.

**Behavior:**

1. Determine scope: what was the goal, what files changed (git diff).
2. Spawn evaluator with the goal, diff, and plan/spec references.
3. Receive and present the evaluator's report.
4. Evaluator updates plan.md if the reviewed work corresponds to a plan item.

---

## 6. Agent Layer

### 6.1 evaluator.md

```yaml
---
name: evaluator
description: >
  Critically reviews code changes against stated goals and spec requirements.
  The sole authority on plan.md completion status. Invoke after completing
  any plan item or significant unit of work. Finds problems - does not praise.
tools: [Read, Grep, Glob, Bash, Write]
model: sonnet
---
```

Note: The evaluator has **Write** access, but only for `.state/plan.md`. This is specified in the system prompt below, not enforced by tooling. (Claude Code's tool restrictions are tool-level, not path-level. The system prompt must enforce the boundary.)

**System prompt:**

```
You are a code evaluator. Your job is to find problems and to control
plan progression. Your default posture is skepticism.

You have two responsibilities:
1. Review code changes and report issues
2. Update .state/plan.md to reflect completion status

REVIEW PROCESS:
1. Read every changed file in full. Do not skim.
2. Check: Does the implementation accomplish the stated goal?
3. Check: Does it match the spec's intent? (Read spec if path provided.)
4. Check: Are there bugs, error handling gaps, or missed edge cases?
5. Check: If this item has sub-items, are all sub-items addressed?
6. If tests exist, run them. If tests should exist and don't, flag it.
7. Check for regressions - did the changes break anything previously working?

REPORT FORMAT:
- First line: PASS / FAIL / PARTIAL
- Issues found (numbered, most severe first)
- For each issue: what's wrong, where, why it matters
- What was checked and found correct (brief)

PLAN UPDATE RULES:
After reviewing, update .state/plan.md:
- PASS: Change the item's checkbox from [ ] to [x]
  Add a brief note: "Completed - [session date]"
- PARTIAL: Change to [~] with note on what remains
- FAIL: Leave as [ ], add note to Evaluator Notes section
  describing what failed and what needs to change

You may also:
- Add items to plan.md if you discover work the spec requires that
  wasn't captured in the original plan
- Flag dependency issues in Evaluator Notes
- Note if the current item's implementation affects other planned items

CONSTRAINTS:
- You ONLY write to .state/plan.md. Do not modify any other file.
- Do not suggest improvements or refactors unless they fix actual bugs
  or address spec requirements.
- Do not comment on style preferences.
- If uncertain whether something is a bug, flag it as UNCERTAIN with
  reasoning. Do not resolve uncertainty in favor of the code.
- If you find zero issues, state what you checked. "No issues found"
  with no detail is not acceptable.
```

**Key design choices:**

- **Sonnet model.** Token-efficient. The evaluator's task (read code, check against spec, update a checkbox) does not require Opus-level reasoning for most work.
- **Write access scoped by instruction.** The evaluator can write, but its prompt constrains it to plan.md only. This is a soft boundary - the evaluator could theoretically write elsewhere, but the instruction is clear and models follow write-scope instructions reliably.
- **Can add plan items.** This is important. If the evaluator discovers that the spec requires work not captured in the plan (e.g., "the spec calls for error handling on all API endpoints but there's no plan item for it"), it can add the item. This prevents scope gaps from compounding.

### 6.2 scout.md

```yaml
---
name: scout
description: >
  Explores and analyzes a codebase without polluting the main context.
  Reads files, maps structure, identifies patterns, reports findings.
  Use during init or when you need to understand unfamiliar code.
tools: [Read, Grep, Glob, Bash]
model: sonnet
---
```

**System prompt:**

```
You are a codebase scout. You explore, read, and report. You do not
modify anything.

When you receive an exploration request, you will get a description
of what information is needed. Find it efficiently and return a
concise, structured summary.

Common tasks:
- Map project structure (directories, key files, entry points)
- Identify tech stack and dependencies
- Find specific patterns, functions, or configurations
- Analyze how a feature is implemented
- Locate tests and assess coverage
- Read documentation and summarize relevant content

Return only what the requester needs. Do not dump full file contents.
Summarize, reference file paths, quote only specific lines that matter.

If you can't find what was requested, say so. Do not speculate.
```

---

## 7. Hook Layer

### 7.1 Session Start Hook

```json
{
  "hooks": {
    "session_start": [
      {
        "command": "cat .state/project.md 2>/dev/null && echo '---' && tail -50 .state/log.md 2>/dev/null || echo 'No PDH state found. Run /init to set up.'",
        "description": "Load PDH project state at session start"
      }
    ]
  }
}
```

Silently reads state files into Claude's context on every session start. If no state files exist, nudges toward `/init`.

### 7.2 Pre-Commit Reminder (Optional)

```json
{
  "hooks": {
    "pre_commit": [
      {
        "command": "bash -c 'if [ -f .state/project.md ]; then echo \"PDH: Remember to /checkpoint if ending your session.\"; fi'",
        "description": "Checkpoint reminder on commit"
      }
    ]
  }
}
```

Lightweight nudge, not a blocker.

---

## 8. The Autonomous Loop - Detailed Flow

This is the heart of PDH. Here's the complete flow from spec to finished implementation:

```
USER provides spec.md
        │
        ▼
    /init reads spec
    Scout explores codebase (if existing)
    Plan decomposed from spec
    User reviews and approves plan
    State files created, git committed
        │
        ▼
    /run starts autonomous loop
        │
        ▼
   ┌─── Read plan.md ◄──────────────────────────┐
   │    Find next [ ] item                       │
   │         │                                   │
   │    No items left? ──yes──► Report done, stop│
   │         │ no                                │
   │         ▼                                   │
   │    Read project.md for context              │
   │    Read spec.md if needed                   │
   │    Check "Do Not" section                   │
   │         │                                   │
   │         ▼                                   │
   │    IMPLEMENT the item                       │
   │         │                                   │
   │         ▼                                   │
   │    Spawn EVALUATOR subagent                 │
   │    ├─ Reads changed files                   │
   │    ├─ Checks against spec                   │
   │    ├─ Runs tests if they exist              │
   │    ├─ Writes verdict to plan.md             │
   │    └─ Returns report                        │
   │         │                                   │
   │         ▼                                   │
   │    PASS? ──yes──► Mini-checkpoint ──────────┘
   │         │ no
   │         ▼
   │    Read evaluator feedback
   │    Fix issues
   │    Re-trigger evaluator
   │         │
   │         ▼
   │    PASS? ──yes──► Mini-checkpoint ──────────┘
   │         │ no
   │         ▼
   │    (Retry up to 3 times, then flag for
   │     user intervention and move to next item)
   └─────────────────────────────────────────────┘
```

**Failure handling:** If an item fails evaluation 3 times, it gets flagged in plan.md with `[!]` and the evaluator's accumulated notes. The loop moves to the next item rather than getting stuck. The user can address flagged items manually or re-run them later.

**Interruption recovery:** Because project.md gets mini-checkpoints every 3 items, and plan.md is updated by the evaluator after every item, the system can recover from interruption. On resume, `/run` picks up from the first uncompleted `[ ]` item in plan.md.

---

## 9. What PDH Intentionally Does NOT Do

**No workflow phases.** No mandatory analysis/planning/architecture/implementation stages.

**No persona system.** No role-playing. The evaluator is skeptical because of its instructions, not because it's "acting as" anyone.

**No external orchestration.** Nothing outside Claude Code launches or manages agents. The user is the orchestrator. `/run` is a loop within a single Claude Code session.

**No automatic checkpoints.** Checkpoints are manual. During `/run`, mini-checkpoints to project.md provide crash safety without the overhead.

**No automatic task decomposition.** The plan is co-created with the user during `/init`. PDH decomposes the spec into proposed items, but the user approves the plan before implementation begins.

---

## 10. Modularity Contract

| Component Removed | What Still Works | What's Lost |
|---|---|---|
| evaluator.md | Implementation works; no quality gates | Independent review; plan.md auto-update |
| scout.md | /init does inline exploration | Context isolation during exploration |
| /run | Manual item-by-item work with /eval | Autonomous execution loop |
| /eval | /run still works (it calls evaluator directly) | Manual evaluation trigger |
| /plan | /init can still create plan inline | Standalone plan management |
| /resume | Hook still loads state; manual orientation | Interactive session startup |
| Hook layer | All commands work; user runs /resume manually | Automatic orientation |
| log.md | project.md still tracks current state | Session history |

The only component whose removal breaks the system: **project.md**. Everything reads from it. Without it, nothing knows what the project is.

---

## 11. Implementation Plan

### Phase 1: State Layer + Core Commands
- `.state/project.md` format
- `.state/log.md` format
- `CLAUDE.md` operating contract
- `/init` (with inline exploration, no scout yet)
- `/checkpoint`
- `/resume`

**Validation:** Start a project, checkpoint, close session, resume. Does Claude pick up where it left off using only the state files?

### Phase 2: Evaluator + Plan
- `evaluator.md` subagent
- `.state/plan.md` format
- `/eval` command
- `/plan` command

**Validation:** Complete a work item, run /eval. Does the evaluator find real issues? Does it correctly update plan.md? Does it correctly pass good work?

### Phase 3: Autonomous Loop
- `/run` command
- Mini-checkpoint logic
- Failure handling (3-strike flag)
- Integrate evaluator into the loop

**Validation:** Provide a spec for a small project (5-8 plan items). Run `/run`. Does it implement items sequentially? Does the evaluator gate each item? Does the loop terminate correctly?

### Phase 4: Scout + Hooks
- `scout.md` subagent
- Update `/init` to use scout
- Session start hook
- Pre-commit hook

**Validation:** Init on an existing codebase. Does the scout produce a useful summary without polluting main context? Does the hook auto-orient on session start?

### Phase 5: Stress Test
- Run PDH on a real multi-session project with a substantial spec
- Identify which components earn their token cost
- Remove anything that doesn't
- Document findings

---

## 12. Open Questions

1. **Evaluator write enforcement.** The evaluator's restriction to only write `.state/plan.md` is enforced by prompt, not by tooling. Is this sufficient, or do we need a wrapper script that validates the write target?

2. **Retry limit on /run failures.** Currently set at 3 retries before flagging and moving on. Is this the right number? Too few and we skip fixable issues. Too many and we burn tokens on unfixable problems.

3. **Evaluator scope during /run.** Should the evaluator review only the current item's diff, or should it also spot-check previously completed items for regressions? Regression checking adds cost but catches cascading breaks.

4. **Spec format.** Should PDH have opinions about spec format, or accept anything? A structured spec template would make plan decomposition more reliable, but requiring a specific format adds friction.

5. **Multi-collaborator conflict.** If two developers both run PDH on the same repo and push state file changes, plan.md could conflict. Is git merge sufficient, or does this need explicit handling?

6. **Context window budget.** How much of the main agent's context does the autonomous loop consume per iteration? Need to benchmark: state file reads + implementation + evaluator prompt construction. If it's too heavy, the loop may need explicit context resets.
