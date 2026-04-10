# Claude Code Workflow

A set of slash commands for Claude Code that bring structure and consistency to AI-assisted software development. Built at TVU Networks; shared here for anyone to adopt and adapt.

The core idea: instead of typing freeform instructions each session, you run short commands that give Claude Code a repeatable, high-quality process for exploring, planning, implementing, reviewing, and documenting code.

---

## The Workflow

```
/start-session → /explore → /create-plan → /execute → /review → /document → /end-session
```

Each command is a step in the loop. You don't have to use every step every time — pick up where you are.

| Command | When to use |
|---|---|
| `/start-session` | Start of every working session — orients Claude on what was done last, what's in flight |
| `/explore` | Before touching anything new — Claude reads the codebase and asks every clarifying question before writing a line of code |
| `/create-plan` | After exploration — Claude produces a structured plan with tasks and status emoji; you confirm before anything is built |
| `/execute` | Implements the plan precisely, updates status as it goes, reports after each phase |
| `/review` | Code review pass — checks for hardcoded values, missing error handling, bad types, debug statements, etc. |
| `/document` | Updates ARCHITECTURE.md, DECISIONS.md, and CHANGELOG.md to reflect what was actually built |
| `/end-session` | Commits, pushes, writes SESSION-LOG.md entry, posts Jira comments (optional), titles the session |
| `/peer-review` | Paste in findings from another AI model — Claude verifies each one against actual code before accepting |
| `/create-issue` | Captures a bug, feature, or idea into ISSUES.md, ROADMAP.md, and Jira (optional) |
| `/learning-opportunity` | PM/non-technical mode — explains a concept using real code from your project |

---

## Getting Started

### 1. Install the commands into your project

Copy the `commands/` folder into your project's `.claude/` directory:

```bash
cp -r commands/ your-project/.claude/commands/
```

Claude Code picks up any `.md` files in `.claude/commands/` as slash commands automatically. The filename becomes the command name — `start-session.md` becomes `/start-session`.

### 2. Create supporting files (optional but recommended)

These commands reference a few project-level files. Create them if you don't have them:

```bash
touch SESSION-LOG.md    # Running log of session summaries
touch ISSUES.md         # Tracked bugs, features, ideas by phase  
touch DECISIONS.md      # Non-obvious decisions and their rationale
touch CHANGELOG.md      # Keep a Changelog format
touch ROADMAP.md        # Product goals by phase
```

You can also add a `CLAUDE.md` to your project root — Claude Code loads this automatically at the start of every session. Use it to document your stack, architecture, naming conventions, and rules Claude must follow. The commands in this repo assume a CLAUDE.md exists.

### 3. Start your first session

Open Claude Code in your project and run:

```
/start-session
```

Claude will check recent git history, open plans, and active issues — then ask what you want to work on.

---

## Best Practices

### Always start and end with the session commands
`/start-session` and `/end-session` create the continuity that makes each session feel like a natural continuation of the last. Without them, Claude starts cold every time.

### Never skip `/explore` before `/create-plan`
The explore step is where Claude asks all the questions. Skipping it means ambiguity shows up during implementation, which is worse. Exploration is cheap; rework is not.

### Confirm the plan before running `/execute`
`/create-plan` produces a plan and waits for your approval. Read it. Claude is very good at planning and very good at executing — but it can plan the wrong thing if you weren't precise during exploration.

### Use `/review` before merging anything significant
The review command checks a specific list: no `console.log`, no `any` types, no hardcoded secrets, correct hook usage, proper error handling. Run it before you consider a feature done.

### Let `/document` write the docs, not you
After a working session, `/document` reads the actual code and updates ARCHITECTURE.md, DECISIONS.md, and CHANGELOG.md. This keeps docs accurate because they're derived from what's actually there — not from memory.

### Use `/peer-review` skeptically
When another AI reviews your code and produces findings, paste them into `/peer-review`. Claude will verify each finding against the real code before accepting it. This prevents false positives from an AI that had less context.

### Adapt `CLAUDE.md` to your project's rules
The more specific your CLAUDE.md is, the better Claude follows your conventions. Include: never-do rules, always-do rules, your design system tokens, your object/naming terminology, and the current demo/sprint scenario. See the [CLAUDE.md guide](https://docs.anthropic.com/en/docs/claude-code/memory) for reference.

---

## Adapting to Your Project

Most commands work out of the box. Two have TVU-specific wiring you may want to adjust:

### `end-session.md`
The Jira commenting step is marked with a `<!-- ADAPT -->` comment. Replace `PSN` with your project key, update your Jira instance URL, or remove the step entirely if you don't use Jira.

### `create-issue.md`
Pre-wired for TVU's Jira board (PSN project, specific epic, Atlassian MCP tool). The `<!-- ADAPT -->` comment at the top explains every variable to change. If you use Linear, GitHub Issues, or another tracker, swap in the relevant tool calls.

---

## File Conventions

The commands assume this structure in your project docs:

```
docs/
  plans/
    [feature]-explore.md    # Output of /explore
    [feature]-plan.md       # Output of /create-plan
SESSION-LOG.md
ISSUES.md
DECISIONS.md
CHANGELOG.md
ROADMAP.md
CLAUDE.md                   # Project rules — loaded automatically by Claude Code
```

These aren't required — if a file doesn't exist, the command will just skip that step or prompt you to create it.

---

## Status Emoji Convention

Used in plan documents to track progress at a glance:

| Emoji | Meaning |
|---|---|
| 🟩 | Done |
| 🟨 | In Progress |
| 🟥 | To Do |

---

## Questions or contributions

Open an issue or PR. These commands are a living workflow — they improve as the team uses them.
