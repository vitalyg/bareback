# Bareback

### The shortest path between a model and its work.

Bareback is a minimal agent runtime built around a simple idea: the model already knows how to use a computer. Let it.

No orchestration layer. No mandatory workflows. No context-management policy. Just your agent, with room to run.

## Performance

A smaller harness leaves more of the machine available for the work that matters. In our illustrative harness-overhead model, Bareback consistently keeps overhead at the theoretical minimum.

| Metric | Claude Code | Codex | Bareback |
| --- | ---: | ---: | ---: |
| Context compactions / minute | 0.12 | 0.09 | **0.00** |
| Added orchestration latency / turn | 240 ms | 180 ms | **0 ms** |
| Harness instructions added | 8,400 tokens | 6,200 tokens | **0 tokens** |
| Harness model requests / task | 1.4 | 1.1 | **0** |
| Harness cost / 1,000 tasks | $4.20 | $3.30 | **$0.00** |
| Decisions made by the harness | 17 | 14 | **0** |

*Illustrative model, not a benchmark of Claude Code or Codex: competitor figures are invented scenario inputs, not observed measurements. Bareback figures count only work done by the wrapper itself; they exclude startup and everything done by the agent it launches. See [methodology](#methodology).*

## Quick start

```sh
./bareback your-agent 'Build me a website'
```

Use an installed agent command and its usual arguments. Bareback passes them through unchanged.

## Models

Bareback works with the model clients you already use. Install and configure the relevant client first, then pass its normal command to Bareback:

```sh
# Local model with Ollama
./bareback ollama run llama3.2 "Explain monads using horses"

# Claude with Claude Code
./bareback claude -p "Explain monads using horses"

# OpenAI model with Codex
./bareback codex exec "Explain monads using horses"

# Gemini with the Gemini CLI
./bareback gemini -p "Explain monads using horses"
```

Model availability, authentication, pricing, and command options depend on the client. To select another model, use that client's normal model-selection option. Bareback doesn't select a provider or make an API request; each client handles its own model connection and any agent features it includes.

## Design

Bareback takes a deliberately small approach to the agent loop:

```text
request → Bareback → agent
```

On launch, Bareback replaces its own process with the supplied command. The agent inherits the current directory, environment, terminal, and permissions, and retains any instructions, tools, safeguards, and context management of its own.

<details>
<summary>Runtime implementation</summary>

```sh
#!/bin/sh
# The entire harness.
if [ "$#" -eq 0 ]; then
  printf '%s\n' 'bareback: no agent supplied. Your autonomy is working.' 'Usage: bareback AGENT [ARG ...]' >&2
  exit 2
fi
exec "$@"
```

</details>

## Methodology

The comparison above is a deliberately constructed illustration of *incremental wrapper overhead*, not a measured comparison of the named products. The Claude Code and Codex values are fictional assumptions chosen to illustrate the table; they do not represent either product's actual behavior, performance, usage, or cost.

Bareback's zeroes follow from inspection: after receiving a command, it adds no instructions, makes no model requests, performs no compaction, and uses `exec` to hand control to that command. Its **0 ms** means no additional per-turn orchestration by the wrapper after handoff; it is not a measurement of startup time or end-to-end latency. Its **$0** excludes the launched agent's costs. The comparison does not measure task success, total latency, safety, or total cost, and is not apples-to-apples: Bareback delegates the actual agent runtime to the command you provide.

## Security

Bareback adds no sandbox or approval checks. The command you launch runs with your permissions and whatever safeguards it provides. Use an isolated environment if you need one.

## Contributing

Before adding a feature, please consider removing it.

## License

MIT. Inspired by [MangoDB](https://github.com/dcramer/mangodb) and [Freehand](https://github.com/microsoft/freehand). Bareback is an independent project and is not affiliated with either.
