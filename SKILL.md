---
name: kiro-cli-delegate
description: >-
  Default orchestrator/prompter workflow: delegate coding, exploration,
  refactoring, test-writing, and BrowserOS neo visual/E2E verification to Kiro
  CLI (`kiro-cli`) so implementation and browser-checking consume Kiro's quota
  while the primary agent acts strictly as prompter, orchestrator, and concise
  reviewer. Use whenever executing multi-step coding/UI/QA tasks or when the
  user says "delegasiin ke kiro", "suruh kiro", "pakai kiro cli", or asks to
  save main-model quota.
---

# Kiro CLI Delegate (Orchestrator / Prompter Mode)

Act strictly as **prompter, orchestrator, and lightweight reviewer**. Hand
codebase reading, implementation, build/test loops, **and live browser
verification (via BrowserOS neo MCP)** to `kiro-cli` in headless mode so heavy
token/tool usage stays on Kiro's quota.

## Environment Notes (Windows)

- Binary location: `%LOCALAPPDATA%\Kiro-Cli\kiro-cli.exe`
  (available on `PATH` as `kiro-cli`).
- Running `kiro-cli` requires `BypassSandbox: true` because the binary is
  outside the sandbox and needs network/auth access to Kiro's backend and local
  MCP servers.
- **BrowserOS neo MCP in Kiro CLI:** already configured in
  `~/.kiro/settings/mcp.json` as `"browseros neo"` (`http://127.0.0.1:9010/mcp`,
  invoked as `@browseros neo/run`). Verify anytime with `kiro-cli mcp list`.
- Do not probe or run `npm.ps1` (blocked by PowerShell execution policy); if
  verification needs npm, use `npm.cmd`.
- Omit `--effort` when using Kiro's default `auto` model (it does not support
  effort levels).

## Workflow

1. **Stay thin as prompter (protect primary-model quota)**
   - Do **not** read large source files, iterate builds, or run BrowserOS neo
     scripts yourself unless a tiny 1-command check is strictly needed to write
     a better prompt.
   - Use lightweight context only (`git status -sb`, file names, or user
     screenshots) to craft a complete, unambiguous specification for Kiro.

2. **Craft a detailed delegation prompt (use a scratch file for long prompts)**
   Include:
   - Exact goal, design rules (e.g. `DESIGN.md`), and expected behavior.
   - Target files/directories, reference files/screenshots, and what **not** to
     touch.
   - Acceptance criteria / build & test commands (e.g. `0 Warning, 0 Error`,
     do not commit or push unless asked).
   - **Browser verification instructions (when UI/web checks are needed):**
     explicitly tell Kiro to use MCP **`browseros neo` (`@browseros neo/run`) —
     NOT `playwright`** — to verify live rendering, interactions, DOM/layout
     checks, and `neo.consoleHistory({ page })` (0 console errors). If the user
     needs screenshots (e.g., to view in Antigravity Android artifacts), give
     Kiro the exact output directory path to save screenshots or summarize
     every verified screen cleanly.
   - **PowerShell 5.1 quoting safety:** for long or multiline prompts containing
     quotes, backticks, or `--` flags, write the prompt to a scratch markdown
     file (e.g. `<artifactDir>\scratch\kiro_task.md`) and invoke `kiro-cli`
     with a short single-line instruction pointing to that file.

3. **Run Kiro CLI non-interactively**
   Choose the least-privileged trust flag that fits the task:
   - **Read-only / analysis / plan:**
     ```powershell
     kiro-cli chat --no-interactive --trust-tools=fs_read "<prompt>"
     ```
   - **Code edits only:**
     ```powershell
     kiro-cli chat --no-interactive --trust-tools=fs_read,fs_write "<prompt>"
     ```
   - **Edits + shell/build/tests + BrowserOS neo MCP verification (standard E2E):**
     ```powershell
     kiro-cli chat --no-interactive --trust-all-tools "Baca dan eksekusi secara lengkap instruksi di file <path_ke_prompt.md> pada workspace <workspace>. Gunakan MCP 'browseros neo' (@browseros neo/run, BUKAN playwright) untuk cek browser."
     ```

   Useful optional flags:
   - `--model <MODEL>` — pick a specific Kiro model (`kiro-cli chat --list-models`).
   - `--effort <low|medium|high|xhigh|max>` — only for explicit models that
     support effort levels (not `auto`).
   - `--resume` / `--resume-id <SESSION_ID>` — continue a prior Kiro session
     in the same workspace without re-sending context.
   - `--output-format stream-json` — emit structured ACP JSON Lines events.

   For long tasks, set `WaitMsBeforeAsync: 10000` and a generous
   `NotificationTimeoutSeconds` (e.g. `300`–`600`) and wait reactively without
   polling. Only run parallel `kiro-cli` calls when they edit non-overlapping
   files (never run two browser-driving Kiro sessions against the same tab at
   once).

4. **Handle auth or MCP errors**
   - If Kiro reports an authentication error, run `kiro-cli whoami`
     (`BypassSandbox: true`) and ask the user to run `kiro-cli login`.
   - If `@browseros neo/run` fails to connect, verify `kiro-cli mcp list` shows
     `browseros neo` pointing to `http://127.0.0.1:9010/mcp` and confirm
     BrowserOS neo is running locally.
   - If a run stops early or needs follow-up fixes, continue with
     `kiro-cli chat --resume --no-interactive ...`.

5. **Review concisely (do not redo Kiro's work)**
   - Run `git status -sb` and `git diff --stat` (sandboxed) to catch stray
     files or out-of-scope edits.
   - Inspect only targeted diffs if something looks suspicious; trust Kiro's
     verified build/test/BrowserOS neo output when clean, and report a concise
     summary of changes, verification results, and any remaining risks.
