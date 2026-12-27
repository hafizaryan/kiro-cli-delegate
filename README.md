# kiro-cli-delegate

An [Antigravity](https://antigravity.google) skill that delegates coding, refactoring, codebase exploration, and test-writing tasks to [Kiro CLI](https://kiro.dev) in headless mode. You stay in one interface while Kiro handles heavy work on its own quota, and your main agent reviews the diff afterward.

## How it works

1. You ask the agent to delegate a task, for example "delegasiin ke kiro" or "delegate this to Kiro".
2. The main agent checks lightweight context such as `git status -sb` or file names instead of reading large source files itself.
3. It runs Kiro CLI non-interactively with the lowest trust level the task needs:
   - Read-only analysis or planning: `kiro-cli chat --no-interactive --trust-tools=fs_read "<prompt>"`
   - Code edits: `kiro-cli chat --no-interactive --trust-tools=fs_read,fs_write "<prompt>"`
   - Edits plus shell commands or tests: `kiro-cli chat --no-interactive --trust-all-tools "<prompt>"`
4. The main agent reviews `git status -sb`, `git diff --stat`, and the relevant diff, runs build or lint checks when needed, and summarizes the result.

Optional flags documented in [SKILL.md](SKILL.md) include `--model`, `--effort`, `--mode spec` (with `--v3`), `--resume` / `--resume-id`, and `--output-format stream-json`.

## Requirements

- Antigravity installed, with this skill in your global skills folder.
- Kiro CLI installed and signed in on the same machine (`kiro-cli whoami` / `kiro-cli login`).

## Installation

Clone this repository into your global skills directory.

On Windows (PowerShell):

```powershell
git clone https://github.com/hafizaryan/kiro-cli-delegate.git "$HOME\.gemini\config\skills\kiro-cli-delegate"
```

On macOS or Linux:

```bash
git clone https://github.com/hafizaryan/kiro-cli-delegate.git ~/.gemini/config/skills/kiro-cli-delegate
```

Restart your agent session or reload skills so the agent picks up `kiro-cli-delegate`.

### Windows notes

- Kiro CLI installs to `%LOCALAPPDATA%\Kiro-Cli\kiro-cli.exe` and is expected on `PATH` as `kiro-cli`.
- Run `kiro-cli` outside the sandbox (`BypassSandbox: true`) because the binary lives outside the workspace and needs network and auth access to Kiro's backend.
- Use `npm.cmd` instead of `npm.ps1` when running npm checks in PowerShell.

## License

MIT. See [LICENSE](LICENSE).
