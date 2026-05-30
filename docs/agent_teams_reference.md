# Agent Teams — Master Reference Guide

> Source: https://code.claude.com/docs/en/agent-teams  
> Purpose: Operational reference for building effective agent teams inside the WAT framework.

---

## Table of Contents

1. [What Agent Teams Are](#1-what-agent-teams-are)
2. [Agent Teams vs Subagents](#2-agent-teams-vs-subagents)
3. [Enabling Agent Teams](#3-enabling-agent-teams)
4. [Architecture](#4-architecture)
5. [Starting a Team](#5-starting-a-team)
6. [Controlling a Team](#6-controlling-a-team)
7. [Best Practices](#7-best-practices)
8. [Hooks for Quality Gates](#8-hooks-for-quality-gates)
9. [Use Case Playbooks](#9-use-case-playbooks)
10. [Troubleshooting](#10-troubleshooting)
11. [Known Limitations](#11-known-limitations)
12. [Quick Decision Guide](#12-quick-decision-guide)

---

## 1. What Agent Teams Are

Agent teams let you coordinate multiple Claude Code instances working together:

- **Lead**: the main session that creates the team, spawns teammates, assigns tasks, and synthesizes results.
- **Teammates**: independent Claude Code instances, each with their own context window, working on assigned tasks.
- **Shared task list**: a centralized work queue teammates claim and update.
- **Mailbox**: direct messaging between any two agents — teammates can talk to each other without going through the lead.

Unlike subagents (which only report back to the caller), teammates can message each other directly and self-coordinate. You can also interact with individual teammates without going through the lead.

**Minimum version required:** Claude Code v2.1.32+. Check with `claude --version`.

---

## 2. Agent Teams vs Subagents

| Dimension | Subagents | Agent Teams |
|---|---|---|
| Context | Own context; results return to caller | Own context; fully independent |
| Communication | Report back to main agent only | Teammates message each other directly |
| Coordination | Main agent manages all work | Shared task list + self-coordination |
| Best for | Focused tasks where only the result matters | Complex work requiring discussion and collaboration |
| Token cost | Lower — results summarized back | Higher — each teammate is a full Claude instance |

**Rule of thumb:**
- Use **subagents** when workers don't need to talk to each other.
- Use **agent teams** when teammates need to share findings, challenge each other, or coordinate on their own.

---

## 3. Enabling Agent Teams

Agent teams are **disabled by default**. Enable via `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

Or set the environment variable directly in your shell.

---

## 4. Architecture

### Components

| Component | Role |
|---|---|
| Team lead | Main session — creates team, spawns teammates, coordinates |
| Teammates | Separate Claude instances doing the actual work |
| Task list | Shared work queue with pending / in-progress / completed states |
| Mailbox | Async messaging between agents |

### Storage locations (auto-managed, do not edit by hand)

- **Team config**: `~/.claude/teams/{team-name}/config.json`
- **Task list**: `~/.claude/tasks/{team-name}/`

The team config contains a `members` array with each teammate's name, agent ID, and agent type. Teammates can read this to discover each other.

> **Important:** the team config is overwritten on every state update. Do not pre-author or hand-edit it. Use subagent definitions for reusable roles instead.

### Context each teammate receives at spawn

- CLAUDE.md from the working directory
- MCP servers and skills from project/user settings
- The spawn prompt from the lead

The lead's conversation history does **not** carry over to teammates.

### Task dependency model

Tasks can declare dependencies on other tasks. A pending task with unresolved dependencies cannot be claimed until blockers complete. Dependencies unblock automatically — no manual intervention needed.

### Task claiming

File locking prevents race conditions when multiple teammates try to claim the same task simultaneously.

---

## 5. Starting a Team

After enabling, describe the task and structure in natural language:

```
I'm designing a CLI tool that helps developers track TODO comments across
their codebase. Create an agent team to explore this from different angles:
one teammate on UX, one on technical architecture, one playing devil's advocate.
```

Claude creates the team, spawns teammates, and coordinates work. You do not need to specify the exact structure — Claude decides unless you instruct otherwise.

### How teams get started

1. **You request a team** — explicitly ask Claude to create one.
2. **Claude proposes a team** — if it determines parallel work adds value, it suggests one and waits for your confirmation.

Claude will never create a team without your approval.

---

## 6. Controlling a Team

### Display modes

| Mode | How it works | Requirement |
|---|---|---|
| **in-process** | All teammates in your main terminal; Shift+Down to cycle | Any terminal |
| **split panes** | Each teammate in its own pane; click to interact | tmux or iTerm2 |

Default is `"auto"`: split panes if already in tmux, in-process otherwise.

Override in `~/.claude/settings.json`:
```json
{ "teammateMode": "in-process" }
```

Or per-session:
```bash
claude --teammate-mode in-process
```

> Split-pane mode is **not** supported in VS Code integrated terminal, Windows Terminal, or Ghostty.

### Keyboard shortcuts (in-process mode)

| Key | Action |
|---|---|
| Shift+Down | Cycle to next teammate (wraps back to lead after last) |
| Enter | View a teammate's session |
| Escape | Interrupt a teammate's current turn |
| Ctrl+T | Toggle the task list |

### Specifying teammates and models

```
Create a team with 4 teammates to refactor these modules in parallel.
Use Sonnet for each teammate.
```

Teammates do not inherit the lead's `/model` selection by default. To change the default teammate model, set **Default teammate model** in `/config`, or choose **Default (leader's model)** to mirror the lead.

### Require plan approval before implementation

```
Spawn an architect teammate to refactor the authentication module.
Require plan approval before they make any changes.
```

Flow:
1. Teammate works in read-only plan mode.
2. Sends a plan approval request to the lead.
3. Lead approves (implementation begins) or rejects with feedback.
4. On rejection, teammate revises and resubmits.

Influence the lead's approval criteria in your prompt:
- "Only approve plans that include test coverage."
- "Reject plans that modify the database schema."

### Assigning tasks

- **Lead assigns explicitly**: tell the lead which task to give which teammate.
- **Self-claim**: after finishing a task, a teammate picks up the next unassigned, unblocked task automatically.

### Shutting down teammates

```
Ask the researcher teammate to shut down
```

The lead sends a shutdown request. The teammate approves (exits gracefully) or rejects with an explanation. Shutdown can be slow — teammates finish their current request or tool call first.

### Cleaning up the team

```
Clean up the team
```

Always use the **lead** to run cleanup. Cleanup fails if any teammates are still running — shut them down first. Teammates should never run cleanup themselves.

### Using subagent definitions for reusable teammate roles

Reference any subagent type by name when spawning:

```
Spawn a teammate using the security-reviewer agent type to audit the auth module.
```

The teammate honors that definition's `tools` allowlist and `model`, and the definition body is appended to the system prompt. Team coordination tools (`SendMessage`, task tools) are always available even when `tools` restricts other tools.

> **Note:** `skills` and `mcpServers` frontmatter in a subagent definition are ignored when running as a teammate. Those load from project/user settings.

### Permissions

All teammates start with the lead's permission settings. If the lead uses `--dangerously-skip-permissions`, all teammates do too. You can change individual teammate modes after spawning, but not at spawn time.

---

## 7. Best Practices

### Team composition

| Team size | When to use |
|---|---|
| 3–5 teammates | Most workflows — best balance of parallelism and coordination |
| 5+ teammates | Only when work genuinely benefits from that much parallel exploration |

- 5–6 tasks per teammate keeps everyone productive without excessive context switching.
- More teammates = more tokens + more coordination overhead. Scale up only when the payoff is clear.

### Task sizing

| Task size | Problem |
|---|---|
| Too small | Coordination overhead exceeds the benefit |
| Too large | Teammates work too long without check-ins; wasted effort risk goes up |
| Just right | Self-contained unit with a clear deliverable (a function, a test file, a review) |

If the lead isn't creating enough tasks, ask it to split the work into smaller pieces.

### Context in spawn prompts

Teammates don't inherit the lead's conversation history. Include all task-specific details explicitly:

```
Spawn a security reviewer teammate with the prompt: "Review the authentication module
at src/auth/ for security vulnerabilities. Focus on token handling, session
management, and input validation. The app uses JWT tokens stored in
httpOnly cookies. Report any issues with severity ratings."
```

### File conflict prevention

Two teammates editing the same file leads to overwrites. Partition work so each teammate owns a distinct set of files.

### Steering during work

- Check in on teammate progress regularly.
- Redirect approaches that aren't working early.
- If the lead starts doing work itself instead of waiting for teammates: `"Wait for your teammates to complete their tasks before proceeding."`

### Reduce permission prompts

Pre-approve common operations in your permission settings before spawning teammates to minimize interruptions during a run.

### Starting point for new users

Begin with research/review tasks (PR review, library investigation, bug investigation) before attempting parallel implementation. These show the value of teams without the coordination challenges of parallel code changes.

---

## 8. Hooks for Quality Gates

Use hooks to enforce rules at key team lifecycle events:

| Hook | When it fires | How to block |
|---|---|---|
| `TeammateIdle` | Teammate is about to go idle | Exit code 2 → send feedback, keep teammate working |
| `TaskCreated` | Task is being created | Exit code 2 → prevent creation, send feedback |
| `TaskCompleted` | Task is being marked complete | Exit code 2 → prevent completion, send feedback |

Configure in `settings.json` under `hooks`. See the hooks documentation for full schema.

---

## 9. Use Case Playbooks

### Parallel code review

Split review criteria into independent domains so each gets thorough attention simultaneously:

```
Create an agent team to review PR #142. Spawn three reviewers:
- One focused on security implications
- One checking performance impact
- One validating test coverage
Have them each review and report findings.
```

### Debugging with competing hypotheses

Make teammates explicitly adversarial — each investigates its own theory AND tries to disprove others:

```
Users report the app exits after one message instead of staying connected.
Spawn 5 agent teammates to investigate different hypotheses. Have them talk to
each other to try to disprove each other's theories, like a scientific debate.
Update the findings doc with whatever consensus emerges.
```

Why this works: sequential investigation suffers from anchoring. A theory that survives peer challenge is more likely to be the actual root cause.

### New modules or features

Teammates each own a separate piece of the feature without stepping on each other.

### Cross-layer coordination

Changes spanning frontend, backend, and tests — each owned by a different teammate.

---

## 10. Troubleshooting

| Problem | Fix |
|---|---|
| Teammates not appearing | In in-process mode, press Shift+Down to find them. Check that the task was complex enough to warrant a team. For split panes, verify tmux is installed (`which tmux`). |
| Too many permission prompts | Pre-approve common operations in permission settings before spawning teammates. |
| Teammate stopped on error | Use Shift+Down to check their output, then give them additional instructions or spawn a replacement. |
| Lead shuts down before work is done | Tell it to keep going. |
| Task stuck / won't unblock | Check if the work is actually done and update status manually, or tell the lead to nudge the teammate. |
| Orphaned tmux sessions | `tmux ls` → `tmux kill-session -t <session-name>` |

---

## 11. Known Limitations

| Limitation | Detail |
|---|---|
| No session resumption with in-process teammates | `/resume` and `/rewind` don't restore in-process teammates. Tell the lead to spawn new ones after resuming. |
| Task status can lag | Teammates sometimes fail to mark tasks complete, blocking dependents. Update manually or nudge via the lead. |
| Slow shutdown | Teammates finish current request/tool call before exiting. |
| One team at a time | A lead can only manage one team. Clean up before creating a new one. |
| No nested teams | Teammates cannot spawn their own teams or teammates. Only the lead can. |
| Lead is fixed | The session that creates the team is the lead for its lifetime. Leadership cannot be transferred. |
| Permissions set at spawn | All teammates start with the lead's permission mode. Cannot set per-teammate modes at spawn time (can change after). |
| Split panes limited | Not supported in VS Code integrated terminal, Windows Terminal, or Ghostty. |

---

## 12. Quick Decision Guide

```
Task at hand
│
├── Sequential steps or many dependencies?
│   └── → Single session
│
├── Independent tasks, no inter-worker communication needed?
│   └── → Subagents
│
└── Independent tasks + workers benefit from talking to each other?
    └── → Agent team
        │
        ├── 3–5 teammates for most work
        ├── Give each teammate a distinct file domain
        ├── Load all context into spawn prompts
        ├── Use plan approval for risky or complex changes
        └── Start with review/research before attempting parallel implementation
```

### Token cost reminder

Agent teams use significantly more tokens than a single session — costs scale with the number of active teammates. Reserve them for tasks where parallel exploration genuinely adds value.

---

*Last updated: 2026-05-30. Source: https://code.claude.com/docs/en/agent-teams*
