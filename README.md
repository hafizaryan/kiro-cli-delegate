# kiro-cli-delegate

An [Antigravity](https://antigravity.google) skill that delegates heavy coding tasks to [Kiro CLI](https://kiro.dev) running in headless mode.

Use Antigravity as your single harness and orchestrator. When a task is heavy, Antigravity hands it to Kiro CLI through the terminal, Kiro does the work with its own quota, and Antigravity reviews the result. You keep one interface, one set of MCP servers and skills, and two quotas working for you.

## Who this is for

You have both Antigravity and Kiro, and you would rather not switch between two apps. This skill teaches Antigravity when and how to delegate to Kiro CLI instead of doing everything itself.

## How it works

1. You work in Antigravity as usual.
2. You ask to delegate, for example "delegate this to Kiro".
3. Antigravity runs Kiro CLI non-interactively:

   ```bash
   kiro-cli chat --no-interactive "<task prompt>"
   ```

4. Tool permissions are granted in tiers, from read-only up to full trust, depending on the task.
5. Antigravity reads the output, reviews the changes, and reports back to you.

## Requirements

- Antigravity installed, with this skill added to your global skills folder.
- Kiro CLI installed and signed in.
- Both tools running on the same machine, since delegation happens through the local terminal.

## Status

The skill file (`SKILL.md`) is being prepared and will be added to this repository shortly.

## License

MIT. See [LICENSE](LICENSE).
