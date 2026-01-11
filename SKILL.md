---
name: session-context
description: Set up project context tracking for multi-session projects. Use when user says "set up context tracking", "create a context file", "help me remember where we are", or when starting any project that will span multiple conversations.
---

# Session Context

Maintains consistent project context across sessions using three files: `CLAUDE.md` (persistent instructions), `context.md` (dynamic session state), and `overview.md` (static project plan). These files allow Claude to instantly understand project status and allow users to resume work without re-explaining everything.

## The Three-File System

### `CLAUDE.md` - The Instructions
**Purpose:** Persistent instructions that Claude Code reads automatically at the start of every session.

**Contains:**
- Project overview (brief)
- Instructions to read and update context files
- Development commands and conventions
- Any project-specific rules

**Update frequency:** When project conventions or setup changes.

**IMPORTANT:** If CLAUDE.md already exists, APPEND the context tracking instructions to it. Never overwrite existing content.

### `overview.md` - The Static Plan
**Purpose:** Big-picture project definition that rarely changes.

**Contains:**
- Project purpose and goals
- Module/phase breakdown
- Architecture overview
- Tech stack
- Success criteria
- Reference material

**Update frequency:** Only when scope changes significantly.

### `context.md` - The Dynamic State
**Purpose:** Current session state that updates based on file operations.

**Contains:**
- "RESUME HERE" section with exact current status
- Last action attempted/completed (for failure tracking)
- Progress tracking (checkboxes, max ~20 active items)
- Paused/parked work
- Key files list
- Environment/setup notes
- Decisions made
- Completed archive (finished items moved here)

**Update frequency:** After any file operation (see Update Triggers below).

---

## Setup Instructions

### Step 0: Update or Create `CLAUDE.md`

First, check if `CLAUDE.md` exists in the project root.

**If it exists:** APPEND the following section to the end of the file:

```markdown

## Session Context Tracking

This project uses context tracking files for multi-session continuity.

**At the start of every session:**
1. Read `context.md` to find the "RESUME HERE" section
2. Summarize the current state and ask: "Does this match where you are?"
3. Wait for confirmation before proceeding
4. Read `overview.md` if you need project structure context

**Update `context.md` when you:**
- Create, modify, or delete any file
- Complete or fail a task
- Hit a blocker or change direction
- End a work session

**Do NOT update context.md when you:**
- Answer questions without changing files
- Explain code or concepts
- Make minor edits (typos, formatting)

**Before starting any task:**
1. Update "LAST ACTION ATTEMPTED" with what you're about to do
2. Complete the work
3. Update "LAST ACTION COMPLETED" or note the failure
4. Check off completed items, archive if Progress exceeds 20 items

**When project scope changes significantly:**
1. Update `overview.md` with new modules/phases/architecture

**Files:**
- `context.md` - Dynamic session state (update on file operations)
- `overview.md` - Static project plan (update when scope changes)
```

**If it doesn't exist:** Create `CLAUDE.md` with:

```markdown
# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Project Overview

{Brief description of the project}

## Development

{How to run/build/test the project}

## Session Context Tracking

This project uses context tracking files for multi-session continuity.

**At the start of every session:**
1. Read `context.md` to find the "RESUME HERE" section
2. Summarize the current state and ask: "Does this match where you are?"
3. Wait for confirmation before proceeding
4. Read `overview.md` if you need project structure context

**Update `context.md` when you:**
- Create, modify, or delete any file
- Complete or fail a task
- Hit a blocker or change direction
- End a work session

**Do NOT update context.md when you:**
- Answer questions without changing files
- Explain code or concepts
- Make minor edits (typos, formatting)

**Before starting any task:**
1. Update "LAST ACTION ATTEMPTED" with what you're about to do
2. Complete the work
3. Update "LAST ACTION COMPLETED" or note the failure
4. Check off completed items, archive if Progress exceeds 20 items

**When project scope changes significantly:**
1. Update `overview.md` with new modules/phases/architecture

**Files:**
- `context.md` - Dynamic session state (update on file operations)
- `overview.md` - Static project plan (update when scope changes)
```

---

### Step 1: Create `overview.md`

When starting a new project, create `overview.md` with:

```markdown
# {Project Name}

## Purpose
{One paragraph: what is this project and why does it exist}

## Goals
{What does success look like? Bulleted list}

## Modules / Phases

### Module 1: {Name}
**Objective:** {What this accomplishes}
**Deliverable:** {Concrete output}

### Module 2: {Name}
...

## Architecture
{Diagram or description of how components fit together}

## Tech Stack
- Frontend: {tools}
- Backend: {tools}
- Other: {tools}

## Success Criteria
By the end, you should be able to:
1. {criterion}
2. {criterion}
3. {criterion}
```

### Step 2: Create `context.md`

Create `context.md` with:

```markdown
# {Project Name} - Session Context

## What This Is
{One sentence description + any special instructions for Claude}

## RESUME HERE
**Currently:** {Module/phase} - {status}

**Last action attempted:** {what was just tried}
**Last action completed:** {what succeeded}

**What's working now:**
{Bulleted list of completed functionality}

**Next up:** {Immediate next task}

---

## Progress
Keep max ~20 items here. Move completed items to Completed Archive.

### Module 1: {Name} - {STATUS}
- [ ] Task 1
- [ ] Task 2

### Module 2: {Name} - NOT STARTED
- [ ] Task 1
- [ ] Task 2

## Paused / Parked
Work that's stopped but not done. May return to later.

- {Paused item}: {why paused, what state it's in}

## Key Files
- `path/to/file.ts` - {what it does}
- `path/to/other.py` - {what it does}

## Environment Notes
- {How to run the project}
- {API keys needed}
- {Special setup instructions}

## Decisions Made
- {Decision 1}: {why}
- {Decision 2}: {why}

---

## Completed Archive
Finished items moved here to keep Progress section clean.

### {Date or Module}
- [x] {Completed task}
- [x] {Completed task}
```

---

## Update Triggers

### WHEN to update `context.md`:

**Always update after:**
- Creating a new file
- Modifying an existing file
- Deleting a file
- Completing a task (success or failure)
- Hitting a blocker
- Changing direction or approach
- Ending a work session

**Do NOT update after:**
- Answering questions (no file changes)
- Explaining code or concepts
- Reading files for information
- Minor edits (typo fixes, formatting)

### HOW to update:

**Before starting a task:**
```markdown
**Last action attempted:** Adding user authentication to API
```

**After completing successfully:**
```markdown
**Last action attempted:** Adding user authentication to API
**Last action completed:** Added user authentication to API (auth.py, middleware.py)
```

**After a failure:**
```markdown
**Last action attempted:** Adding user authentication to API
**Last action completed:** Previous task (auth failed - missing dependency, see blocker)

**Blocker:** bcrypt package not installed, need to update requirements.txt
```

---

## Usage Rules

### Rule 1: Verify Context on Session Start
At the start of every session:
1. Read `context.md`
2. Summarize: "Context says we're at [X], last completed [Y], next up is [Z]"
3. Ask: "Does this match where you are?"
4. Wait for confirmation before proceeding

This prevents building on stale or incorrect state.

### Rule 2: Mark Before You Start
Before beginning any task that will modify files:
1. Update "Last action attempted" with what you're about to do
2. Then do the work
3. Update "Last action completed" when done

This makes partial failures visible.

### Rule 3: Archive to Prevent Rot
- Keep Progress section to ~20 active items max
- Move completed items to Completed Archive
- Group archived items by date or module
- Never delete completed items - archive them

### Rule 4: Use Paused for Non-Linear Work
When stopping work that isn't "done":
- Move to Paused/Parked section
- Note why it's paused and what state it's in
- Distinguishes "stopped" from "finished"

### Rule 5: Keep It Scannable
- Use checkboxes for progress
- Keep "RESUME HERE" to 5-10 lines max
- Update status labels: NOT STARTED → IN PROGRESS → COMPLETE → PAUSED

### Rule 6: Don't Duplicate
- `CLAUDE.md` = instructions (how to work on this project)
- `overview.md` = plan (what we're building)
- `context.md` = state (where we are)
- Don't repeat plan details in context

---

## Update Patterns

### After completing a task:
```markdown
## RESUME HERE
**Currently:** Module 2 - IN PROGRESS

**Last action attempted:** Wire frontend to generation API
**Last action completed:** Wire frontend to generation API (api.ts, hooks.ts)

**What's working now:**
- Brief form (Module 1)
- Copy generation API (Module 2)
- Frontend API integration (Module 2)  <- ADD NEW

**Next up:** Add error handling to API calls
```

### After a partial failure:
```markdown
## RESUME HERE
**Currently:** Module 2 - BLOCKED

**Last action attempted:** Deploy to production
**Last action completed:** Build succeeded (previous task)

**Blocker:** Deployment failed - missing env vars on server. Need to configure OPENAI_API_KEY.
```

### After pausing work:
```markdown
## Paused / Parked
- Image optimization branch: Got 60% done, paused for MVP deadline. Resume after launch. Current state: resize logic works, compression not started.
```

### After archiving completed items:
```markdown
## Progress
### Module 3: Polish - IN PROGRESS
- [ ] Add loading states
- [ ] Error boundaries

## Completed Archive
### Module 1 & 2 (Jan 2025)
- [x] Project setup
- [x] Brief form component
- [x] API routes
- [x] Generation logic
- [x] Frontend integration
```

---

## Session Start Checklist

When beginning a new session:

1. **CLAUDE.md is read automatically** - Instructions are loaded
2. **Read context.md** - Find "RESUME HERE"
3. **Summarize and verify** - "Context says X. Does this match?"
4. **Wait for confirmation** - Don't proceed on stale state
5. **Read overview.md if needed** - For broader project context
6. **Check for blockers** - Any noted issues to address first?
7. **Proceed** - Pick up exactly where we left off

---

## Session End Checklist

Before ending a session:

1. **Update "Last action completed"** - What just finished
2. **Update "RESUME HERE"** - Current exact status
3. **Check off completed items** - In Progress section
4. **Archive if needed** - Keep Progress under ~20 items
5. **Move paused work** - To Paused/Parked if not done
6. **Add new files** - If we created anything important
7. **Log decisions** - If we made architectural choices

---

## Output

A three-file context system that:
- **CLAUDE.md**: Persistent instructions Claude reads automatically (append to existing, or create new)
- **overview.md**: Static project plan updated when scope changes
- **context.md**: Dynamic session state updated after file operations

Benefits:
- Instant session resumption with verification
- Visible partial failures (attempted vs completed)
- No context rot (archive system)
- Non-linear progress tracking (paused/parked)
- Mechanical update triggers (no ambiguity)
- Works across unlimited conversations
- Requires no re-explanation of project state
