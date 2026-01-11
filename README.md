# Session Context

A Claude Code skill that maintains consistent project context across sessions using a three-file system.

## What It Does

When working on multi-session projects, Claude can lose track of where you left off. This skill solves that by creating structured context files that Claude reads automatically at the start of each session.

## The Three-File System

| File | Purpose | Update Frequency |
|------|---------|------------------|
| `CLAUDE.md` | Persistent instructions Claude reads automatically | When project conventions change |
| `overview.md` | Static project plan and architecture | When scope changes significantly |
| `context.md` | Dynamic session state with "RESUME HERE" section | After any file operation |

## Usage

Invoke the skill when starting a new multi-session project:

```
/session-context
```

Or describe what you need:
- "Set up context tracking"
- "Create a context file"
- "Help me remember where we are"

## How It Works

### Session Start
1. Claude reads `CLAUDE.md` automatically
2. Reads `context.md` to find the "RESUME HERE" section
3. Summarizes current state and asks for confirmation
4. Proceeds from exactly where you left off

### During Work
Claude updates `context.md` after:
- Creating, modifying, or deleting files
- Completing or failing tasks
- Hitting blockers or changing direction

### Session End
Context is saved with:
- Current status in "RESUME HERE"
- Last action attempted/completed
- Progress checkboxes updated
- Any blockers or paused work noted

## Installation

Copy the `SKILL.md` file to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/session-context
cp SKILL.md ~/.claude/skills/session-context/
```

## Benefits

- Instant session resumption with verification
- Visible partial failures (attempted vs completed)
- No context rot (archive system keeps things clean)
- Non-linear progress tracking (paused/parked items)
- Works across unlimited conversations
- No re-explaining project state

## License

MIT
