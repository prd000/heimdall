# PDH

An autonomous implementation harness for Claude Code. Give it a spec, it builds the project.

## Setup

Copy these files into your project root:

```
your-project/
├── CLAUDE.md              ← copy from pdh/CLAUDE.md
├── .claude/
│   ├── agents/
│   │   ├── evaluator.md   ← copy from pdh/.claude/agents/
│   │   └── scout.md       ← copy from pdh/.claude/agents/
│   ├── commands/
│   │   ├── init.md        ← copy from pdh/.claude/commands/
│   │   ├── run.md
│   │   ├── checkpoint.md
│   │   ├── resume.md
│   │   ├── eval.md
│   │   └── plan.md
│   └── settings.json      ← copy from pdh/.claude/settings.json
└── spec.md                ← your project spec
```

If your project already has a `.claude/` directory or `CLAUDE.md`, merge the contents rather than overwriting.

## Usage

### First time

1. Write your spec document (`spec.md` or wherever you want it).
2. Open Claude Code in your project directory.
3. Run `/init` and point it at your spec.
4. Review and approve the generated plan.

### Autonomous implementation

Run `/run`. The harness will:
- Pick up the next uncompleted item from the plan
- Implement it
- Spawn the evaluator to review and update the plan
- Move to the next item
- At the end of each segment, run a segment-level review
- Repeat until the plan is complete

### Pause and resume

- `/checkpoint` to save state manually when you want to stop
- `/resume` when you come back to orient and pick up where you left off

### Manual evaluation

- `/eval` to review specific work outside the autonomous loop

## How It Works

PDH breaks your spec into **segments** (feature areas) containing **items** (individual tasks). During `/run`, each item is implemented and then reviewed by a separate evaluator subagent with its own context window. The evaluator is the sole authority on plan completion - the implementing agent never marks its own work done.

When all items in a segment are complete, the evaluator does a broader segment-level review checking integration across items. After 3 failed evaluations on a single item, it gets flagged `[!]` and skipped for manual intervention.

All state lives in `.state/` (project.md, plan.md, log.md) and is git-committed at checkpoints. If a session is interrupted, `/run` picks up from the first uncompleted item.

## Components

| File | Purpose |
|---|---|
| `CLAUDE.md` | Operating contract (4 rules) |
| `evaluator.md` | Subagent: reviews code, controls plan.md |
| `scout.md` | Subagent: explores codebase, reports findings |
| `/init` | First-time setup from spec |
| `/run` | Autonomous implementation loop |
| `/checkpoint` | Manual session save |
| `/resume` | Session orientation |
| `/eval` | Manual evaluation trigger |
| `/plan` | Create or update work plan |
| `settings.json` | Session start hook |

Every component except `project.md` is optional and independently removable.
