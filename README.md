# Tern OMP Team Skill

An on-demand OMP skill for discovering, grouping, and messaging existing OMP sessions in Tern on one host. It also covers copying or handing off a saved OMP session to a known host using OMP's native archive format. No MCP server, extension, daemon, or additional team registry is required.

## Install

Run from the project where you want to use the skill. Use `-g` to install it for your user instead.

```sh
bunx skills add /absolute/path/to/tern-omp-team-skill --agent universal --skill tern-omp-team
bunx skills list --agent universal
```

`universal` writes to `.agents/skills`, which OMP discovers. If OMP was already running, start a new OMP session to load the skill. Invoke it with `/skill:tern-omp-team` or ask OMP for a supported operation in natural language.

```sh
bunx skills remove tern-omp-team --agent universal
```

Use the same scope for removal as for installation. For a local checkout, rerun `skills add` to install its updated contents. The repository URL can replace the local path when the project is hosted on Git.

## Requirements

- A Tern pane and readable `tern ls --json`, `tern process`, and `tern move` for layout operations.
- OMP with cross-instance messaging enabled on each participating instance, and `jq` for the layout example. OMP Session Board is optional.
- OMP with `session pack`, `unpack`, `moved`, and `lease` on both hosts for saved-session transfer, plus an authorized transfer channel. Tested CLI versions: Tern 0.9.45 and OMP 19.4.9.

## Example requests

- “Find the other OMP sessions in this tab.”
- “Put the OMP conversations for ABC-123 in one tab beside this pane.”
- “Ask the OMP session ending in `7f40` for its current blocker.”
- “Hand off saved session `abc123` to the existing checkout on `build-box`.”

## Future research

- **Cross-host discovery and conversations:** determine how to list live and saved OMP sessions on authorized Tern remote hosts and exchange scoped messages with a verified recipient. Compare supported Tern window APIs and a target-host OMP, keeping live peer messaging separate from saved-session transfer.
- **Coordination beyond a live invocation:** investigate receiving and sending after the coordinator exits, queuing while a remote host is offline, and recovering task acceptance after a restart. Add transport and task state only if these requirements are needed; reuse Tern for layout and OMP for session storage.
