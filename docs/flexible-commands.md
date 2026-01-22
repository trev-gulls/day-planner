# Flexible Commands Pattern

A design pattern for Claude Code skills that provides intelligent routing based on user input.

## Overview

Instead of requiring users to remember multiple specific commands, a flexible command accepts various inputs and routes to the appropriate mode or skill. This improves UX while maintaining direct access for power users.

## Pattern Structure

```
/command [explicit-mode | natural-language | nothing]
```

### Input Handling

| Input Type | Behavior |
|------------|----------|
| Explicit mode | Go directly to that mode (Path A) |
| Natural language | Infer intent or ask if unclear (Path B) |
| No input | Use smart defaults based on context (Path B) |

### Path A: Direct Routing

When the user provides an explicit, recognized command:
- Skip inference
- Go directly to the designated mode
- No questions asked

Example:
```
/day-planner plan     → Planning mode
/day-planner status   → Status mode
```

### Path B: Infer or Present Choices

When input is ambiguous or absent:

1. **Try to infer** from natural language:
   - Map common phrases to modes
   - Look for keywords and intent signals

2. **Check context** for smart defaults:
   - What state is the data in?
   - What's the most likely next action?

3. **Ask if unclear**:
   - Present available options
   - Keep it brief and scannable
   - Always allow the user to choose differently

## Implementation Template

```markdown
# [Command Name]

**Invocation:** `/command [mode|request]`

## Routing

### Path A: Direct Mode

| Argument | Action |
|----------|--------|
| `mode1` | Go to **Mode 1** |
| `mode2` | Go to **Mode 2** |
| `mode3` | Go to **Mode 3** |

### Path B: Infer or Ask

**Natural language provided:**
- Keywords suggesting mode1 → **Mode 1**
- Keywords suggesting mode2 → **Mode 2**
- Unclear → Ask: "Would you like to: **mode1**, **mode2**, or **mode3**?"

**No argument provided:**
- [Context condition 1] → Suggest Mode 1
- [Context condition 2] → Suggest Mode 2
- [Default] → Ask user to choose

**Always offer redirect:** After any suggestion, let user choose differently.

---

## Mode 1

[Mode 1 instructions...]

---

## Mode 2

[Mode 2 instructions...]

---

## Mode 3

[Mode 3 instructions...]
```

## Inference Guidelines

### Keyword Mapping

Create a mental map of phrases to modes:

```
Mode: plan
- "add tasks", "plan my day", "what do I need to do"
- "start planning", "new tasks", "set up"

Mode: check-in
- "finished", "completed", "done with"
- "update", "progress", "working on"

Mode: status
- "show me", "what's left", "where am I"
- "view", "list", "see my tasks"
```

### Confidence Threshold

- **High confidence**: Single clear intent signal → Route directly
- **Medium confidence**: Multiple possible intents → Route to most likely, mention alternatives
- **Low confidence**: No clear signal → Present all options

### Context-Aware Defaults

Use application state to make smart suggestions:

```
If no data exists:
  → Suggest creation/setup mode

If data exists but incomplete:
  → Suggest continuation mode

If data is complete:
  → Ask what they want to do next
```

## User Experience Principles

1. **Minimize friction**: One command to remember
2. **Respect explicit intent**: Direct commands bypass inference
3. **Be helpful, not annoying**: Smart defaults reduce questions
4. **Always offer escape**: User can redirect at any point
5. **Fail gracefully**: When unsure, ask clearly

## Example Interaction Flows

### Flow 1: Direct Command
```
User: /day-planner status
Claude: [Shows status immediately, no questions]
```

### Flow 2: Natural Language
```
User: /day-planner I just finished the API refactor
Claude: [Infers check-in mode, collects completion info]
```

### Flow 3: Smart Default
```
User: /day-planner
Claude: "You have 3 tasks in progress. Ready to check in on your progress,
        or would you prefer to view status or add more tasks?"
```

### Flow 4: Unclear Intent
```
User: /day-planner stuff
Claude: "I'm not sure what you'd like to do. Would you like to:
        - **plan** — add or organize tasks
        - **check-in** — update progress
        - **status** — view your plan"
```

## Extending the Pattern

To add new modes:

1. Add to the explicit mode table
2. Add keyword mappings for inference
3. Add context conditions for smart defaults
4. Add the mode's instructions section
5. Update the "ask" prompt to include the new option
