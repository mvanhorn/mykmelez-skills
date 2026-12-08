---
name: cross-review
description: >-
  Cross-model consultation and review across Codex CLI, Claude Code, and Antigravity CLI. Use when
  the user asks for another model's perspective or review, or when an independent frontier opinion
  on a design, root-cause diagnosis, plan, or code change is worth a 1–3 minute peer CLI call.
license: MIT
---

# Cross-Model Consultation & Review

Consult one or both peer coding-agent CLIs (`codex` for OpenAI Codex CLI, `claude` for Claude Code, `agy` for Google Antigravity CLI) in non-interactive, non-mutating mode.

## Purpose and judgment

Each peer CLI starts a fresh, context-free session against the local repository and sends the prompt and any inspected file/diff context to that CLI's configured model provider, typically taking 1–3 minutes to answer (longer at `max` effort). Exercise your own judgment on:

- **When to reach for a peer:** Whenever an independent frontier perspective meaningfully improves confidence — weighing competing designs, stress-testing a plan, diagnosing a subtle bug, or reviewing a code change — or whenever the user asks.
- **Which peer(s) to call:** Call one peer or both peers in parallel, skipping the CLI that is running your current session.
- **What to ask:** Frame the prompt around the specific question, invariant, or risk you want pressure-tested rather than a canned checklist. Because the peer has no conversation history, include the relevant context, file paths, or diff range directly in the prompt, and state explicitly that the consultation is read-only (no file, git, or external-service mutations).

## Prerequisites and disclosure

- Honor any repository, organization, or user policy restricting external model providers; never send secrets or credentials, and keep the prompt and scope limited to the review question.
- Check that the target CLI binary (`codex`, `claude`, or `agy`) is on `PATH` with `command -v`. If a requested CLI is missing or unauthenticated, fail cleanly and report the missing prerequisite rather than working around it.
- Run every peer CLI command **outside the sandbox** (escalated/host execution) when sandboxing restricts OS keychain credentials, local state directories, or network access, and `cd` into the target checkout/worktree first so relative paths and git commands inspect the right tree.
- Pass prompts containing backticks, `$`, or quotes safely (for example via `"$(cat <<'EOF' ... EOF)"` with a single-quoted delimiter) so the shell never expands code spans, and close stdin with `</dev/null` so non-interactive CLIs never wait on an open pipe.
- Before invoking a peer CLI, state in one line which provider/CLI route you are calling and what scope it will inspect.

## Non-mutating CLI mechanics

Enforcement differs across CLIs: `codex -s read-only` enforces an OS-level read-only filesystem sandbox, whereas `claude` and `agy` keep read-only shell access available for `git diff` / `git log` while disabling file-edit tools (`claude`) or running in plan mode (`agy`) plus explicit read-only system/prompt instructions.

### OpenAI Codex CLI (`codex`)

- **Open-ended design, diagnosis, or targeted review prompt:**
  ```bash
  cd <target-dir> && codex exec --ephemeral -s read-only "<prompt>" </dev/null
  ```
- **Built-in git diff review (when you want a pure diff audit with no custom prompt):**
  ```bash
  cd <target-dir> && codex -s read-only review --base origin/<default-branch> </dev/null
  # or for uncommitted working-tree changes:
  cd <target-dir> && codex -s read-only review --uncommitted </dev/null
  ```
  *(Note: `codex review` does not allow combining `--base` or `--uncommitted` with a custom `[PROMPT]` argument; use `codex exec --ephemeral -s read-only "<prompt>" </dev/null` whenever you want to pass custom instructions alongside a diff or file scope.)*

### Claude Code (`claude`)

```bash
cd <target-dir> && claude -p --no-session-persistence --disallowedTools "Edit,Write,NotebookEdit" --append-system-prompt "Read-only peer consultation: inspect files and read-only git state only. Never create, modify, or delete files, mutate git state, or write to external services." --permission-mode dontAsk --effort high "<prompt>" </dev/null
```
*(When shell access is unnecessary — for example when any diff is already inlined in the prompt — replace `--disallowedTools "Edit,Write,NotebookEdit"` with `--tools "Read,Grep,Glob"` to disable shell and external tools completely. Use `--effort high` for 1–3 minute turnaround or `--effort max` for deep architectural/invariant audits, which can take 5–10+ minutes. `claude -p` buffers stdout until the turn completes, so wait for process exit rather than assuming silence means a hang. Avoid `--permission-mode plan` in `-p` mode because it triggers Claude's `~/.claude/plans/*.md` file-writing workflow.)*

### Google Antigravity CLI (`agy`)

```bash
cd <target-dir> && agy --mode plan --effort high -p "<prompt>" </dev/null
```
*(In `agy`, `-p` takes the prompt string directly as its flag argument, so keep `-p "<prompt>"` at the end after `--mode` and `--effort`. Note that `--mode plan` is instruction-enforced rather than an OS sandbox, so keep the explicit read-only instruction in `<prompt>`. Use `--effort high` or `--effort max` based on question complexity.)*

## Evaluating peer responses

Treat a peer model's output as an independent colleague's hypothesis, not ground truth: verify its claims against the codebase and tests before adopting them, and note where models agree or diverge when reporting back.
