# Day Planner - Technical Documentation

## Overview

A conversational day planner implemented as a Claude Code plugin. Helps users plan their day by collecting tasks/goals, adding details, and tracking progress throughout the day.

## Requirements

### Initial Conversation (2026-01-22)

**User Request:**
> I'm making a day planner to help me plan my time each day. I want this to be conversational, based on a claude skill. The skill will be called plan-day and it must have a way to store tasks/goals and a way to present them at the end of a planning session plus throughout the day as tasks are completed and goals are achieved. That skill must keep me on track by pushing me to list all my tasks/goals for the day without going into too much detail on any one. After all tasks/goals are set go through and add notes to each one. Then throughout the day solicit updates on tasks/goal status and updates the notes and status of each task/goal. The user (me) must give additional info when a task is complete.

### Clarifying Questions & Answers

**Storage & Persistence:**
- Q: Where should daily plans be stored?
- A: A hidden `.day-planner/logs/` directory in this project with date-stamped JSON files. Keep all previous days for later review (e.g., to review incomplete tasks/goals from yesterday during planning). The `.day-planner` directory is gitignored.

**Task Structure:**
- Q: Beyond title, notes, and status, should tasks have priority levels, time blocks/estimates, categories/tags?
- A: Yes to all.

**Workflow:**
- Q: How to trigger check-ins throughout the day?
- A: `/day-planner:check-in` for starting check-ins, `/day-planner:status` for checking all statuses.

**Completion Info:**
- Q: What "additional info" should be required when completing a task?
- A: Record time submitted (automatic), ask for: time started, time completed, time spent, blockers, proofOfWork (link or filepath to something showing the result of the work).

**Skill Scope:**
- Q: Single skill or separate commands?
- A: Single `/day-planner` command with smart routing. Accepts explicit commands (plan, check-in, status) or natural language input. Infers intent when possible, asks when unclear.

**Plugin Structure:**
- Q: How should the plugin be structured?
- A: As a standard Claude Code plugin with `.claude-plugin/plugin.json` manifest, installable via `claude plugins install`.

## Functional Requirements

### Planning Phase (Morning)

1. **Task Collection**: Push user to list all tasks/goals quickly without detail
2. **Review Previous Day**: Show incomplete tasks from yesterday for consideration
3. **Detail Phase**: After all tasks listed, go through each and add:
   - Notes
   - Priority (high/medium/low)
   - Time estimate
   - Time block (optional)
   - Category/tags
4. **Present Summary**: Show complete plan at end of planning session

### During the Day

1. **Check-in** (`/day-planner:check-in`):
   - Solicit updates on task/goal status
   - Update notes and status
   - Ask what's being worked on

2. **Status** (`/day-planner:status`):
   - Display current state of all tasks/goals
   - Show completed, in-progress, and pending items

### Task Completion

When a task is marked complete, collect:
- Time submitted (automatic - when user reports completion)
- Time started (ask user)
- Time completed (ask user)
- Time spent (ask user)
- Blockers encountered (ask user)
- Proof of work (link or filepath showing result)

## Data Model

### Task/Goal Schema

```json
{
  "id": "uuid",
  "title": "string",
  "notes": "string",
  "status": "pending | in-progress | completed | deferred",
  "priority": "high | medium | low",
  "timeEstimate": "string (e.g., '30m', '2h')",
  "timeBlock": "string (e.g., '09:00-10:00') | null",
  "category": "string",
  "tags": ["string"],
  "createdAt": "ISO8601 timestamp",
  "updatedAt": "ISO8601 timestamp",
  "completion": {
    "submittedAt": "ISO8601 timestamp",
    "startedAt": "ISO8601 timestamp | user-provided",
    "completedAt": "ISO8601 timestamp | user-provided",
    "timeSpent": "string",
    "blockers": "string",
    "proofOfWork": "string (link or filepath)"
  }
}
```

### Daily Plan Schema

```json
{
  "date": "YYYY-MM-DD",
  "createdAt": "ISO8601 timestamp",
  "updatedAt": "ISO8601 timestamp",
  "planningComplete": false,
  "tasks": [Task],
  "notes": "string (general day notes)"
}
```

## File Structure

```
day-planner/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest
├── skills/
│   └── day-planner/
│       └── SKILL.md         # Main skill with all modes
├── schemas/
│   └── daily-plan.schema.json
├── .day-planner/            # Gitignored data directory
│   └── logs/
│       └── YYYY-MM-DD.json  # Daily plan files
├── .gitignore
├── CLAUDE.md                # Claude instructions
├── README.md                # User documentation
└── PROJECT.md               # This file
```

## Command

**Single entry point:** `/day-planner [command|request]`

| Usage | Behavior |
|-------|----------|
| `/day-planner` | Smart default based on plan state |
| `/day-planner plan` | Direct to planning mode |
| `/day-planner check-in` | Direct to check-in mode |
| `/day-planner status` | Direct to status view |
| `/day-planner <text>` | Infer mode or ask if unclear |

## Design Decisions

1. **Single smart command**: Better UX than remembering multiple commands:
   - Explicit arguments bypass inference (plan, check-in, status)
   - Natural language input is interpreted
   - Smart defaults based on plan state
   - Always offers redirect options

2. **Plugin architecture**: Standard Claude Code plugin format enables:
   - Installation via `claude plugins install`
   - Proper namespacing (`day-planner:skill-name`)
   - Clean separation from project code

3. **Hidden data directory**: `.day-planner/` keeps personal planning data:
   - Out of version control (gitignored)
   - Separate from source code
   - Easy to back up independently

4. **JSON storage**: Easy to parse, query, and version control

5. **Date-stamped files**: Simple to find, natural archiving

6. **Proof of work**: Encourages accountability and creates audit trail

7. **Previous day review**: Helps catch dropped tasks and maintain continuity

## Installation

```bash
# From the plugin directory
claude plugins install /path/to/day-planner

# Or if published
claude plugins install day-planner
```

Then enable in settings:
```json
{
  "enabledPlugins": {
    "day-planner@local": true
  }
}
```
