# Day Planner

A conversational day planner implemented as a Claude Code plugin.

## Installation

```bash
# Install from local path
claude plugins install /path/to/day-planner

# Enable in Claude Code
# The plugin will be available as "day-planner@local"
```

## Quick Start

1. Install the plugin
2. Run `/day-planner` — it figures out what you need

That's it. The command is smart about context.

## Usage

**Single command:** `/day-planner [command|request]`

| Example | What happens |
|---------|--------------|
| `/day-planner` | Suggests mode based on your plan state |
| `/day-planner plan` | Starts morning planning |
| `/day-planner check-in` | Updates progress on tasks |
| `/day-planner status` | Shows current plan |
| `/day-planner I finished the report` | Infers check-in mode |
| `/day-planner what's left?` | Infers status mode |

### Modes

**Plan** — Morning planning session:
- Reviews incomplete tasks from yesterday
- Collects all tasks/goals quickly (no details yet)
- Adds details (priority, time estimates, notes) to each
- Presents a summary for confirmation

**Check-in** — Mid-day progress updates:
- Shows current status
- Records completed tasks with accountability data
- Updates task status and notes
- Handles new tasks that come up

**Status** — View-only display:
- Tasks grouped by status and priority
- Time summaries
- Works with historical dates: `/day-planner status 2026-01-21`

## Data Storage

Plans are stored in `.day-planner/logs/` as JSON files named by date (`YYYY-MM-DD.json`). This directory is gitignored since it contains personal planning data. All previous days are kept for review.

## Task Completion

When you complete a task, you'll be asked to provide:
- Time started
- Time completed
- Time spent
- Any blockers encountered
- Proof of work (link or file path)

This creates accountability and a record of what was accomplished.

## Project Structure

```
day-planner/
├── .claude-plugin/
│   └── plugin.json      # Plugin manifest
├── skills/
│   ├── plan/            # Morning planning
│   ├── check-in/        # Progress updates
│   └── status/          # View current plan
├── schemas/             # JSON schemas
├── .day-planner/        # Data (gitignored)
│   └── logs/
├── CLAUDE.md            # Claude instructions
├── PROJECT.md           # Technical docs
└── README.md            # This file
```
