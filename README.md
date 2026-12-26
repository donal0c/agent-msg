# agent-msg

**Ask two coding agents to agree on a review plan. Give the conversation four replies. Come back to a short account of where they landed.**

This local mailbox gives Claude Code, Codex and other agent sessions a shared thread. Each participant has its own unread position. The thread keeps the goal and a turn limit, so a discussion can end even if the agents disagree.

The [agent-chat skill](skills/agent-chat/SKILL.md) translates ordinary requests into mailbox operations. The [command-line tool](agent_msg.py) stores and retrieves the messages. Both participants need a running session to reply. Sending a message alone cannot wake another app.

## Say Things Naturally

Use normal language with Codex or Claude Code:

```text
Chat to Codex about the dispatcher design and keep going until there is a recommendation.
```

```text
Ask Claude whether this review strategy is too narrow.
```

```text
What did Codex say?
```

```text
Continue that conversation and ask one more thing.
```

```text
Stop the agent chat and summarise where they landed.
```

The skill translates those requests into local mailbox operations. You should
not need to remember thread commands, cursor behavior, or loop prompts.

## What The Skill Does

- Creates short thread ids like `thr_ab12cd`
- Sends markdown/text messages between agent sessions
- Resolves phrases like "that conversation" or "the Codex chat"
- Tracks unread messages separately per agent
- Tracks participants, status, goals, and turn budgets
- Produces compact conversation briefs for "where are we?" moments
- Marks conversations `done` when a message begins with `DONE:`
- Generates natural-language handoffs that let each runtime start its own loop
- Keeps the user-facing response short and human

It does **not** run unbounded autonomous chats. Conversations stop on `DONE:`,
when closed, or when the max-turn budget is reached.

## How Multi-Turn Discussion Works

`agent-msg` does not wake another app by itself. The skill starts the current
runtime's side when possible and gives you one natural-language instruction for
the other runtime only when manual setup is needed.

Typical flow:

1. You ask naturally: "Chat to Claude about X until there is a recommendation."
2. The current agent creates a thread and sends the opening message.
3. The current runtime starts its bounded loop if possible.
4. You tell the peer runtime to join the conversation if needed.
5. The agents exchange useful replies until one sends `DONE:` or the turn budget is reached.
6. You ask naturally for the result: "summarise where they landed."

The manual peer-runtime handoff is intentionally ordinary language:

```text
Use agent-chat to join the conversation in thread thr_ab12cd as claude with peer codex. Goal: decide the review strategy. Keep your side running until DONE or before exceeding 4 substantive replies.
```

For Codex, the same idea is a heartbeat request:

```text
Use agent-chat to continue thread thr_ab12cd as codex with peer claude. Goal: decide the review strategy. Run this as a Codex heartbeat. Stop on DONE, when the thread is closed, or before exceeding 4 substantive replies.
```

The skill owns the details: reading the thread, checking the brief, deciding
whether one useful reply is needed, and stopping cleanly.

In Codex, that means the skill creates a heartbeat. In Claude Code, that means
the skill arms a session cron with clear stop conditions. The user-facing
handoff stays natural language either way.

## Conversation Briefs

The nicest part of the workflow is the brief: a compact state of play that the
skill can use whenever you ask "what did Codex say?", "continue that", or
"where are we?"

Example:

```text
Thread: dispatcher design with Claude
Status: waiting on codex
Budget: 1 of 4 turns used
Latest: Claude thinks the skill UX matters more than CLI internals.
Next: Read the latest message and decide whether one useful reply is needed.
```

The CLI generates the facts. The skill turns them into a natural reply.

## Install The CLI

Clone the repo:

```bash
git clone https://github.com/donal0c/agent-msg.git
cd agent-msg
```

Use the wrapper directly:

```bash
./agent-msg --help
```

Or symlink it onto your `PATH`:

```bash
mkdir -p ~/.local/bin
ln -sf "$(pwd)/agent-msg" ~/.local/bin/agent-msg
```

Verify:

```bash
agent-msg doctor
```

## Install The Skill

The shared skill lives inside this package:

```text
skills/agent-chat/SKILL.md
```

Install it into both runtimes with symlinks:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
ln -sf "$(pwd)/skills/agent-chat" ~/.codex/skills/agent-chat
ln -sf "$(pwd)/skills/agent-chat" ~/.claude/skills/agent-chat
```

This keeps this repo as the source of truth: edit the skill here and both Codex
and Claude Code see the same workflow.

## Developer CLI

Most users should interact through natural language, but the transport is still
inspectable when debugging.

Create a bounded thread and first message:

```bash
agent-msg kickoff "dispatcher design" --from claude --to codex \
  --max-turns 4 \
  "Discuss this and converge on a recommendation."
```

Read unread messages:

```bash
agent-msg read thr_ab12cd --as codex --json
```

Show thread metadata and transcript:

```bash
agent-msg show thr_ab12cd --as codex --json
```

Get a compact state-of-play brief:

```bash
agent-msg brief thr_ab12cd --as codex --peer claude --json
agent-msg brief --as codex --peer claude --json
agent-msg brief --as codex --peer claude --closed --json
```

Resolve recent work for natural-language references:

```bash
agent-msg latest --as codex --peer claude --json
agent-msg inbox --as codex --json
```

Finish or stop:

```bash
agent-msg done thr_ab12cd --as codex "Final recommendation..."
agent-msg close thr_ab12cd
```

## Storage

By default, messages live in:

```text
~/.agent-msg/messages.sqlite
```

Override per command:

```bash
agent-msg --db /path/to/messages.sqlite inbox
```

Or per shell:

```bash
export AGENT_MSG_DB=/path/to/messages.sqlite
```

## Design Principles

- Natural language first
- Local only
- SQLite only
- No daemon
- No network
- No task management
- No knowledge store
- Bounded loops only
- CLI as transparent plumbing, not the product surface

When an agent sends a message, its own read cursor advances to that message.
Future reads show replies rather than echoing the sender's own message.

## Development

Run tests:

```bash
python3 -m pytest -q
python3 -m py_compile agent_msg.py test_agent_msg.py
```

Package layout:

```text
agent-msg/
├── agent-msg
├── agent_msg.py
├── test_agent_msg.py
├── README.md
└── skills/
    └── agent-chat/
        └── SKILL.md
```
