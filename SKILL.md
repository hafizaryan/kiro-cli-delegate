---
name: kiro-cli-delegate
description: >-
  Delegate coding, refactoring, codebase exploration, or test-writing tasks to
  Kiro CLI (`kiro-cli`) so heavy work uses Kiro's quota while the main agent
  acts as orchestrator and reviewer. Use when the user says "delegasiin ke
  kiro", "suruh kiro", "pakai kiro cli", or asks to offload implementation
  work to Kiro.
---

# Kiro CLI Delegate

Orchestrate tasks by handing heavy reading, editing, and implementation work to
`kiro-cli` in headless mode, keeping the main agent's token usage light.

## Environment Notes (Windows)

- Binary location: `%LOCALAPPDATA%\Kiro-Cli\kiro-cli.exe`
  (available on `PATH` as `kiro-cli`).
- Running `kiro-cli` requires `BypassSandbox: true` because the binary is
  outside the sandbox and needs network/auth access to Kiro's backend.
- Do not probe or run `npm.ps1` (blocked by PowerShell execution policy); if
  verification needs npm, use `npm.cmd`.

## Workflow

1. **Minimize pre-reading (save quota)**
   - Do **not** read large source files yourself before delegating.
   - Only check lightweight context if needed (e.g. `git status -sb` or file
     names) to write a clear, scoped prompt for Kiro.

2. **Craft a focused delegation prompt**
   Include:
   - Exact goal and expected behavior.
   - Target files/directories (if known) and what **not** to touch.
   - Acceptance criteria / constraints (e.g. keep changes minimal, do not
     commit or push).

3. **Run Kiro CLI non-interactively**
   Choose the least-privileged trust flag that fits the task:
   - **Read-only / analysis / plan:**
     ```powershell
     kiro-cli chat --no-interactive --trust-tools=fs_read "<prompt>"
     ```
   - **Code edits (default for implementation):**
     ```powershell
     kiro-cli chat --no-interactive --trust-tools=fs_read,fs_write "<prompt>"
     ```
   - **Edits + shell/tests (only when Kiro needs to run commands):**
     ```powershell
     kiro-cli chat --no-interactive --trust-all-tools "<prompt>"
     ```

   Useful optional flags:
   - `--model <MODEL>` — pick a specific Kiro model (`kiro-cli chat --list-models`).
   - `--effort <low|medium|high|xhigh|max>` — tune reasoning effort.
   - `--mode spec` — use Kiro's spec mode on the V3 agent (`--v3`).
   - `--resume` / `--resume-id <SESSION_ID>` — continue a prior Kiro session
     in the same workspace without re-sending context.
   - `--output-format stream-json` — emit structured ACP JSON Lines events
     (implies `--no-interactive`).

   For long tasks, set a reasonable `WaitMsBeforeAsync` (e.g. `10000`) and
   `NotificationTimeoutSeconds` so the command runs cleanly in the background.
   For multiple independent slices, launch separate `kiro-cli` calls only when
   they touch non-overlapping files.

4. **Handle auth or execution errors**
   - If Kiro reports an authentication error, run `kiro-cli whoami` (with
     `BypassSandbox: true`) to inspect status and ask the user to run
     `kiro-cli login`.
   - If a run stops early or needs follow-up edits, continue with
     `kiro-cli chat --resume --no-interactive ...`.

5. **Review concisely**
   - Run `git status -sb` and `git diff --stat` (sandboxed) to see what Kiro
     changed.
   - Inspect only the relevant diff (`git diff`) rather than re-reading full
     files.
   - Run the project's build/lint/test check if appropriate (e.g.
     `npm.cmd run build` or `npm.cmd run lint`), and report a concise summary
     of Kiro's changes and verification results to the user.
