# Day Planner - Claude Instructions

## Project Overview

A conversational day planner implemented as a Claude Code plugin. Helps users plan their day, track progress, and maintain accountability.

## Command

**Single entry point:** `/day-planner [command|request]`

| Usage | Behavior |
|-------|----------|
| `/day-planner` | Smart default: suggests mode based on plan state |
| `/day-planner plan` | Direct to planning mode |
| `/day-planner check-in` | Direct to check-in mode |
| `/day-planner status` | Direct to status view |
| `/day-planner <natural language>` | Infers mode or asks if unclear |

**Routing logic:**
- Explicit command (plan/check-in/status) → go directly
- Natural language → infer intent or ask
- No argument → check context and suggest (always offer alternatives)

## Data Storage

- **Location**: `.day-planner/logs/YYYY-MM-DD.json`
- **Schema**: `schemas/daily-plan.schema.json`
- One file per day, kept for historical review
- Directory is gitignored (personal data)

## Key Behaviors

### During Planning (`/day-planner:plan`)
1. Check for yesterday's incomplete tasks first
2. Collect all tasks quickly before adding details
3. Keep user focused - don't let them elaborate prematurely
4. After all tasks listed, collect details for each
5. Present summary and confirm before marking planning complete

### During Check-ins (`/day-planner:check-in`)
1. Show current status overview
2. Ask what's been worked on
3. **When task is completed, ALWAYS collect**:
   - Time started
   - Time completed
   - Time spent
   - Blockers (or 'none')
   - Proof of work (link/filepath)
4. Update JSON file after changes

### Status View (`/day-planner:status`)
- Read-only display of current plan
- Group by status and priority
- Show time summaries
- Suggest check-in for updates

## File Operations

- Always validate JSON before writing
- Update `updatedAt` timestamp on every change
- Generate UUIDs for new task IDs
- Preserve existing data when updating

## Technical Details

See `PROJECT.md` for:
- Full requirements and design decisions
- Complete data schemas
- Conversation history from initial planning
- Installation instructions
