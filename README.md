# Parallel AI Agents Orchestration System

A system for running multiple Claude Code agents in parallel using git worktrees and tmux sessions.

**Features:**
- Run 2-3 Claude Code agents simultaneously per repository
- Git worktrees for efficient isolation (~10-50MB per agent vs 1GB+ clones)
- Persistent tmux sessions for observable agent processes
- Simple bash scripts for complete lifecycle management

---

## Quick Start (5 minutes)

### TL;DR

```bash
# Open a REGULAR terminal (not Claude Code)

# Spawn an agent
agent-spawn ~/Desktop/drivetrain/drive feature/my-feature "My task description"

# List running agents
agent-list

# Attach to see what it's doing
agent-attach <session-id>

# Detach (keep agent running)
# Press: Ctrl+b then d

# Kill when done
agent-kill <session-id>
```

### Your First Agent

**1. Open a Regular Terminal**

**Important:** Don't spawn from within Claude Code. Open Terminal.app or iTerm2.

**2. Spawn Your First Agent**

```bash
agent-spawn ~/Desktop/drivetrain/drive feature/test "Testing the agent system"
```

You'll see:
```
✓ Agent spawned successfully!

  Session ID:    drive-agent-1708534821
  Repo:          drive
  Branch:        feature/test
  Worktree:      ~/.agents/worktrees/drive/agent-1
  Agent Number:  1
  Task:          Testing the agent system
```

**3. Attach and Give It a Task**

```bash
agent-attach drive-agent-1708534821
```

Inside the agent session, give it work:
```
Please analyze this codebase and create a summary
```

**4. Detach**

Press: `Ctrl+b` then `d`

The agent keeps working in the background!

**5. Open Workspace in Cursor (Optional)**

```bash
agent-open drive-agent-1708534821
```

Watch the agent's work in real-time, make edits, or review code.

**6. Clean Up When Done**

```bash
agent-kill drive-agent-1708534821
```

---

## Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `agent-spawn` | Create new agent | `<repo> [branch] [task] [--from=base]` |
| `agent-list` | List all agents | `-v` for verbose |
| `agent-attach` | Connect to agent | `<session-id>` |
| `agent-kill` | Stop agent | `<session-id> [--force]` |
| `agent-open` | Open in Cursor | `<session-id>` |
| `agent-gh-resolve` | Fetch PR comments | `<pr-number> [session-id]` |

All commands have `--help`:
```bash
agent-spawn --help
agent-list --help
# etc.
```

---

## Common Workflows

### Running Multiple Agents

```bash
# Spawn 3 agents for different tasks
agent-spawn ~/project feature/auth "Implement OAuth"
agent-spawn ~/project feature/api "REST API"
agent-spawn ~/project fix/bug-123 "Fix bug #123"

# List them all
agent-list

# Each one works independently!
```

### Parallel Sprint Work

```bash
# Monday morning - spawn agents for sprint tickets (from develop)
agent-spawn ~/project feature/ticket-101 "User authentication" --from=develop
agent-spawn ~/project feature/ticket-102 "Search functionality" --from=develop
agent-spawn ~/project feature/ticket-103 "Dashboard redesign" --from=develop

# Throughout the week - check progress
agent-list -v

# As they finish - clean up and merge
agent-kill <session-id>
```

### Branching Strategy

```bash
# Create feature from main
agent-spawn ~/project feature/new-feature "Add feature" --from=main

# Create hotfix from production
agent-spawn ~/project hotfix/critical-bug "Fix prod bug" --from=production

# Create from specific commit/tag
agent-spawn ~/project feature/experiment "Try new approach" --from=v2.0.0
```

### Working Alongside an Agent

```bash
# Spawn agent
agent-spawn ~/project feature/refactor

# Attach and give task
agent-attach <session-id>
# "Please refactor the authentication module"
# Ctrl+b d (detach)

# Open same workspace in Cursor
agent-open <session-id>

# Now you can:
# - See the agent's changes in real-time
# - Make your own edits
# - Review code together
```

---

## tmux Basics

When attached to an agent:

| Action | Keys |
|--------|------|
| Detach (keep running) | `Ctrl+b` then `d` |
| Scroll mode | `Ctrl+b` then `[` |
| Exit scroll mode | `q` |
| Clear screen | `Ctrl+L` |

**Mouse scrolling is enabled** - just scroll naturally with trackpad!

---

## Architecture

### Directory Structure

```
~/.agents/
├── bin/                    # Commands (in PATH)
│   ├── agent-spawn
│   ├── agent-list
│   ├── agent-attach
│   ├── agent-kill
│   └── agent-open
├── metadata/               # Agent state
│   ├── archive/            # Completed agents
│   └── <session-id>.json   # Active metadata
├── worktrees/              # Agent workspaces
│   └── <repo-name>/
│       ├── agent-1/
│       └── agent-2/
└── logs/                   # Session logs
    ├── archive/            # Completed logs
    └── <session-id>.log    # Active logs
```

### How It Works

**Git Worktrees:**
- Each agent gets its own isolated workspace
- 10-50MB per agent vs 1GB+ for full clones
- All worktrees share one `.git` directory
- Clean separation, atomic cleanup

**tmux Sessions:**
- Persistent - survive terminal disconnects
- Observable - attach anytime to see progress
- Scriptable - easy to list, create, kill
- Native - no daemon required

**Metadata Tracking:**
- JSON files track each agent's state
- Archived on completion
- Logs captured automatically

---

## Troubleshooting

### Agent won't start: "Cannot be launched inside another Claude Code session"

You're spawning from within Claude Code. Open a **regular terminal** instead.

### "Session not found" when attaching

Session may have crashed. Check:
```bash
agent-list                        # Active agents
ls ~/.agents/logs/archive/        # Archived logs
```

### Worktree cleanup issues

```bash
cd <repo-path>
git worktree list
git worktree remove <worktree-path> --force
```

### Finding old agent work

```bash
# List archived agents
ls ~/.agents/metadata/archive/

# View specific agent's log
cat ~/.agents/logs/archive/<session-id>.log
```

---

## Future Enhancements

Planned for future phases:

1. **Event-Based Notifications**
   - Automatic macOS notifications when agents need attention
   - Event-driven monitoring (not polling)
   - Detect permission prompts, errors, completions

2. **Cost Tracking**
   - Parse Claude Code JSONL for token usage
   - Set budget limits per agent
   - Alert when approaching budget

3. **Advanced Monitoring**
   - Web dashboard showing all agents
   - Real-time log streaming
   - Agent health checks

4. **Orchestrator Agent**
   - Parent agent that spawns/manages child agents
   - Assigns tasks from queue
   - Handles inter-agent dependencies

---

## Technical Details

See [`plan/IMPLEMENTATION_PLAN.md`](plan/IMPLEMENTATION_PLAN.md) for:
- Architecture decisions
- Component design
- Metadata schemas
- Implementation history
- Testing verification

---

**Version:** 1.0.0
**Status:** Production Ready ✓
