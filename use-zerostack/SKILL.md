---
name: use-zerostack
description: >
  Delegate coding tasks to zerostack, a lightweight CLI coding agent. Use this skill
  whenever the user types any of these slash commands: /zs:code, /zs:ask, /zs:plan,
  /zs:review, /zs:parallel, /zs:orchestrate. Also trigger when the user says things
  like "run zerostack", "delegate to zs", "use zs to ...", or mentions zerostack by
  name as the executor of a task. Each command maps to a specific zerostack invocation
  mode — always consult this skill to get the exact CLI call right.
---

# Zerostack Skill

Zerostack (`zerostack`) is a lightweight CLI coding agent. This skill maps slash
commands to the correct `zerostack` invocations.

**Key rule:** every non-interactive (non-TUI) call **must** use `-p <message>` to
print the response and exit. Without `-p`, zerostack launches its interactive TUI.

---

## Command Reference

### `/zs:code <task>`

Run zerostack in **code** mode: load the `code` named prompt and pass the user's
task as the message.

```bash
zerostack -p --load-prompt code "<task>"
```

Use when the user wants zerostack to implement, write, or fix code.

---

### `/zs:ask <question>`

Run zerostack in **ask** mode: load the `ask` named prompt for a question/answer
interaction without writing files.

```bash
zerostack -p --load-prompt ask "<question>"
```

Use when the user wants a quick answer or explanation from zerostack without
modifying the codebase.

---

### `/zs:plan <task>`

Run zerostack in **plan** mode: load the `plan` named prompt so zerostack produces
a written plan rather than executing changes.

```bash
zerostack -p --load-prompt plan "<task>"
```

Use when the user wants a step-by-step plan or architecture proposal before
committing to any code changes.

---

### `/zs:review [custom message] <target>`

Run zerostack in **review** mode: load the `review` named prompt. If the user
provides a custom message (e.g. "focus on security"), append it to the prompt
argument so zerostack knows what to focus on.

Without custom message:
```bash
zerostack -p --load-prompt review "<target>"
```

With custom message:
```bash
zerostack -p --load-prompt review "<target> — <custom message>"
```

Use when the user wants zerostack to review code, a diff, a PR, or a file.
The custom message lets the user steer the review focus (security, performance,
readability, etc.).

---

### `/zs:parallel <task>`

Run zerostack in **parallel** mode: uses the `--parallel` flag which automatically
creates a git worktree with a timestamp name and auto-merges on exit. Load the
`code` prompt as the execution mode.

```bash
zerostack -p --load-prompt code --parallel "<task>"
```

Use when the user wants to run a coding task in an isolated worktree branch so it
doesn't interfere with the current working tree. Good for experimental changes or
running multiple tasks simultaneously.

---

### `/zs:orchestrate <complex task>`

Run zerostack in **orchestrate** mode: load the `orchestrator` named prompt. This
mode is designed for complex tasks where zerostack will spin up and coordinate
multiple sub-agents internally.

```bash
zerostack -p --load-prompt orchestrator "<complex task>"
```

Use when the task is large, multi-faceted, or requires parallel sub-agent
coordination (e.g. "refactor the entire auth module and update all tests and docs").

---

## Installation

If `zerostack` isn't installed, you must first determine if Homebrew is installed.

If Homebrew is installed, you can obtain zerostack by running: ```
brew tap gi-dellav/tap
brew trust gi-dellav/tap   # required for Homebrew 6.0.0+
brew install zerostack
```

If Homebrew isn't installed, you can obtain zerostack by running: ```
curl -fsSL https://raw.githubusercontent.com/gi-dellav/zerostack/main/install.sh | bash
```

---

## Execution Notes

1. **Always use `-p`** for non-TUI delegation so output is printed and returned.
2. **Message construction**: take the user's text after the slash command as
   `<task>` / `<question>` / `<target>` verbatim. Do not paraphrase.
3. **`--load-prompt` selects the mode**: `code`, `ask`, `plan`, `review`,
   `orchestrator` are named prompts that configure zerostack's persona/toolset for
   that mode.
4. **`--parallel` implies worktree isolation**: it creates a branch, runs the
   task, and auto-merges — no extra flags needed for that workflow.
5. **Present the command** to the user before running it (or run it and show the
   invocation), so they can confirm or adjust flags (e.g. `--accept-all`,
   `--model`, `--max-agent-turns`).
6. **Optional flags** the user may want to add (mention if relevant):
   - `--accept-all` — auto-accept all file operations inside the working directory
   - `--yolo` — allow all operations except destructive bash
   - `--model <name>` — override the model
   - `--max-agent-turns <n>` — cap the number of agent turns
   - `--no-context-files` — skip AGENTS.md / ARCHITECTURE.md loading. Also
     suppresses the "No ARCHITECTURE.md found ... Create one? [y/N]" line that
     otherwise prints into the `-p` output when none exists.
7. **A provider must be configured**: these commands rely on zerostack's default
   provider and its API key (config or env). If none is set up, the call fails
   with a "No API key found" error. Add `--provider <name>` (and an env key like
   `ANTHROPIC_API_KEY`, or `--api-key`) when the default is not what you want.

---

## Quick-Reference Table

| Command          | Prompt loaded  | Extra flags   | Typical use                          |
|------------------|---------------|---------------|--------------------------------------|
| `/zs:code`       | `code`        | —             | Implement / fix code                 |
| `/zs:ask`        | `ask`         | —             | Answer a question, no file writes    |
| `/zs:plan`       | `plan`        | —             | Produce a plan before coding         |
| `/zs:review`     | `review`      | —             | Review code / diff / PR              |
| `/zs:parallel`   | `code`        | `--parallel`  | Isolated worktree coding task        |
| `/zs:orchestrate`| `orchestrator` | —             | Multi-sub-agent complex task         |
