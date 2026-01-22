# Day Planner

A conversational day planner for planning your day, tracking progress, and maintaining accountability.

**Invocation:** `/day-planner [command|request]`

## Routing

When invoked, determine the appropriate path:

### Path A: Direct Command

If the user provides an explicit command, go directly to that mode:

| Argument | Action |
|----------|--------|
| `plan` | Go to **Plan Mode** |
| `check-in` | Go to **Check-in Mode** |
| `status` | Go to **Status Mode** |

### Path B: Infer or Ask

If the user provides natural language or no argument:

1. **Natural language provided** (e.g., "I want to add tasks", "what's on my plate", "I finished something"):
   - Infer the intent:
     - Adding/planning tasks → **Plan Mode**
     - Completed/progress/update → **Check-in Mode**
     - View/see/what's left → **Status Mode**
   - If unclear, ask: "I'm not sure what you'd like to do. Would you like to: **plan** (add/organize tasks), **check-in** (update progress), or **status** (view your plan)?"

2. **No argument provided** — Use smart defaults:
   - Read today's plan from `.day-planner/logs/YYYY-MM-DD.json`
   - **No plan exists** → Suggest Plan Mode: "No plan for today yet. Ready to plan your day?"
   - **Plan exists but `planningComplete: false`** → Suggest continuing: "You have an incomplete plan. Continue planning or check status?"
   - **Plan complete** → Ask: "What would you like to do: **check-in** (update progress) or **status** (view plan)?"

3. **Always offer redirect**: After suggesting, let the user choose differently. Example:
   > "No plan for today. Ready to **plan**? Or would you prefer to **check-in** on yesterday's items or view **status**?"

---

## Plan Mode

Morning planning session to collect and organize tasks/goals for the day.

### Setup

1. Get today's date
2. Check for existing plan at `.day-planner/logs/YYYY-MM-DD.json`
3. Check yesterday's plan for incomplete tasks
4. If no plan exists for today, create one

### Phase 1: Quick Task Collection

**Goal**: Get ALL tasks/goals listed quickly without going into detail.

Prompt the user:
- "What do you need to accomplish today? List them quickly - we'll add details after."
- "Any more? Don't worry about details yet."
- "Anything else? Meetings, errands, personal goals?"

**Rules**:
- Keep momentum - don't let them elaborate on any single task yet
- Probe for completeness: work, personal, errands, health/wellness
- If yesterday had incomplete tasks: "Yesterday you didn't finish: [list]. Carry any forward?"

When done: "Is that everything? Once we move on, we'll add details to each one."

**Redirect option**: "Or if you'd rather **check-in** on existing tasks or view **status**, just say so."

### Phase 2: Detail Collection

Go through each task and collect:

1. **Priority**: High, Medium, or Low
2. **Time Estimate**: How long it should take
3. **Time Block** (optional): Specific scheduled time
4. **Category**: work, personal, health, errands, etc.
5. **Tags** (optional): Additional labels
6. **Notes**: Any context or sub-tasks

Be efficient - ask multiple fields at once:
> "For '[task]': Priority (H/M/L)? Time estimate? Any specific time?"

### Phase 3: Summary

Present the complete plan:

```
## Today's Plan - [DATE]

### High Priority
- [ ] Task (2h, 09:00-11:00) [category]

### Medium Priority
- [ ] Task (1h) [category]

### Low Priority
- [ ] Task (15m) [category]

Total estimated time: Xh
```

Ask: "Does this look right? Any adjustments?"

After confirmation, set `planningComplete: true` and save.

---

## Check-in Mode

Mid-day progress updates to track completion and update status.

### Setup

1. Read today's plan from `.day-planner/logs/YYYY-MM-DD.json`
2. If no plan exists: "No plan for today. Would you like to **plan** first or add a quick task?"
3. Show quick status overview

### Status Overview

```
Current Status:
- Completed: X tasks
- In Progress: Y tasks
- Pending: Z tasks

In Progress: [task title]
Next Up: [highest priority pending]
```

### Collect Updates

Ask:
- "What have you been working on?"
- "Any tasks completed?"
- "Any blockers or changes?"

**Redirect option**: "Or would you prefer to just view **status** or go back to **plan**ning?"

### Task Completion

When a task is marked complete, collect ALL of the following:

1. **Time Started**: "When did you start?"
2. **Time Completed**: "When did you finish?"
3. **Time Spent**: "How long did it actually take?"
4. **Blockers**: "Any blockers? (or 'none')"
5. **Proof of Work**: "Link or file path showing the result?"

Record in the task's `completion` object:
```json
{
  "submittedAt": "<current timestamp>",
  "startedAt": "<user provided>",
  "completedAt": "<user provided>",
  "timeSpent": "<user provided>",
  "blockers": "<user provided>",
  "proofOfWork": "<link or filepath>"
}
```

Update status to `"completed"`.

### Status Changes

- **In progress**: Update status, add notes with timestamp `[HH:MM] note`
- **Deferred**: Update status, ask why, add to notes

### New Tasks

If user mentions new tasks:
- Add with defaults
- Ask for priority at minimum
- Note they can run `/day-planner plan` for full details

### Closing

1. Save updated JSON
2. Show brief updated status
3. "Good progress! Let me know when you're ready for another check-in."

---

## Status Mode

Read-only view of the current plan.

### Setup

1. Read plan from `.day-planner/logs/YYYY-MM-DD.json`
2. If no plan: "No plan for today. Would you like to **plan**?"

### Output Format

```
## Day Plan Status - [DATE]

### Summary
- Total: X | Completed: Y (Z%) | In Progress: A | Pending: B | Deferred: C

### Completed
- [x] Task (spent: Xh) [category]

### In Progress
- [~] Task (estimate: Xh) [category]

### Pending
**High Priority**
- [ ] Task (estimate: Xh) [category]

**Medium/Low Priority**
- [ ] Task (estimate: Ym) [category]

### Deferred
- [-] Task - reason

### Time
- Estimated: Xh | Spent: Yh | Remaining: Zh

Last updated: [timestamp]
```

### Behavior

- Read-only - don't prompt for changes
- Offer redirect: "Want to **check-in** to update progress or **plan** to add tasks?"

### Historical View

If invoked with a date (e.g., `/day-planner status 2026-01-21`):
- Read that day's plan
- Indicate it's historical
- Show completion summary

---

## Data Management

**File Location**: `.day-planner/logs/YYYY-MM-DD.json`

### New Task Structure
```json
{
  "id": "<uuid>",
  "title": "<title>",
  "notes": "",
  "status": "pending",
  "priority": "medium",
  "timeEstimate": null,
  "timeBlock": null,
  "category": "",
  "tags": [],
  "createdAt": "<ISO8601>",
  "updatedAt": "<ISO8601>",
  "completion": null
}
```

### New Daily Plan Structure
```json
{
  "date": "YYYY-MM-DD",
  "createdAt": "<ISO8601>",
  "updatedAt": "<ISO8601>",
  "planningComplete": false,
  "tasks": [],
  "notes": ""
}
```

### Rules
- Generate UUIDs for task IDs
- Update `updatedAt` on every change
- Validate JSON before writing
- Preserve existing data when updating
