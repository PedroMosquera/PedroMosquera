# Pedro Mosquera

Senior software engineer in Barcelona. I've built web products for about fifteen years, and the last few have been in observability: log analytics, data visualization, and a chat assistant that answers questions about telemetry. I work on bluebox.ai now.

I spend most of the day working with coding agents, so most of my side projects are tools for the problems that causes: agent config that drifts between repos, usage limits that run out mid-task, and not knowing what's installed on my own machine.

Outside work I skydive, which explains the odd repo about winds aloft and landing patterns.

Some people know me as Alejandro. Same person.

## My CV runs over SSH

```
ssh pedromosquera.com
```

It's a terminal UI written in Go. No keys, no shell. The web version at [pedromosquera.com](https://pedromosquera.com) has an agent that answers from the CV and nothing else. Paste a job description into it and it tells you where I fit and where I don't.

## Side projects

[tokenjar](https://github.com/PedroMosquera/tokenjar) is a macOS menu bar app that shows how much of each AI plan's limit you have left and whether you'll run out before it resets. It covers Claude, Codex, GitHub Copilot, OpenCode, Antigravity and Kimi Code. I wrote it because I didn't want a third-party app holding my AI logins, so it asks each provider's own CLI for the numbers.

[squadai](https://github.com/PedroMosquera/squadai) keeps one agent config in `.squadai/project.json` and writes the native files for Claude Code, Cursor, Codex, Copilot, OpenCode, Windsurf and Pi. Its GitHub Action fails a PR when the committed files drift from that declaration, a token ends up in an MCP file, or a hook runs an unpinned package.

[mac-telemetry-audit](https://github.com/PedroMosquera/mac-telemetry-audit) is a read-only Bash script that lists what is monitoring or phoning home from your Mac: launch agents, MDM profiles, EDR and network extensions, browser telemetry settings.

[promptgate](https://github.com/PedroMosquera/promptgate) is a hands-on interview exercise. A Go LLM gateway, a Python scoring service and a React console all read the same set of agent session traces. The model is mocked, so it runs offline with no API key.

[brainbridge](https://github.com/PedroMosquera/brainbridge) sets up an Obsidian vault or a plain markdown folder as shared notes for Claude Code, OpenCode and Cursor, and wires each tool to it.

## Elsewhere

[pedromosquera.com](https://pedromosquera.com) · [LinkedIn](https://www.linkedin.com/in/pedromosquerat) · or SSH in and find the `Coffee?` section.
