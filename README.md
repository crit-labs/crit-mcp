<div align="center">

<h1 align="center">
  <img src="https://raw.githubusercontent.com/crit-labs/.github/main/brand/logo.png" width="88" alt="crit logo" /><br />
  crit-mcp
</h1>

### crit as a plugin for Claude Code and Codex.

<p align="center">
  <a href="https://github.com/crit-labs/crit-mcp#install"><img src="https://raw.githubusercontent.com/crit-labs/.github/main/brand/button-docs.svg" alt="Docs" height="34" /></a>
  <a href="https://crit-hub.dev"><img src="https://raw.githubusercontent.com/crit-labs/.github/main/brand/button-website.svg" alt="Website" height="34" /></a>
  <a href="https://huggingface.co/crit-labs"><img src="https://raw.githubusercontent.com/crit-labs/.github/main/brand/button-huggingface.svg" alt="Hugging Face" height="34" /></a>
  <a href="https://github.com/crit-labs/crit-mcp/releases"><img src="https://raw.githubusercontent.com/crit-labs/.github/main/brand/button-releases.svg" alt="Releases" height="34" /></a>
  <a href="https://github.com/crit-labs/crit-mcp/blob/main/LICENSE.txt"><img src="https://raw.githubusercontent.com/crit-labs/.github/main/brand/button-license.svg" alt="License" height="34" /></a>
</p>

</div>

---

<br>
<br>
<br>

Make an open LLM run faster on your own GPU. With this plugin, your coding agent builds a bespoke inference engine
for one model on one NVIDIA GPU: it profiles the hardware, tunes CUDA kernels, tries quantization, speculative
decoding and KV-cache techniques, measures every candidate's speed and quality with crit Eval, and serves the best
one through an OpenAI-compatible API on localhost. Every engine crit builds is specialized to your model, your GPU
and your workload, instead of running a general engine as it ships.

The plugin is a thin package around [crit](https://github.com/crit-labs/crit): a skill with crit's engine-building
workflow, which the agent follows through crit's command line.

## Install

1. Install crit 0.17.2 or later where your engines run (an NVIDIA GPU with a CUDA toolkit, Python 3.11+), as
   [crit's quick start](https://github.com/crit-labs/crit#quick-start) describes. On Windows with engines in WSL,
   run your agent inside WSL.
2. Add the plugin:
   - **Claude Code:** `/plugin marketplace add crit-labs/crit-mcp`, then `/plugin install crit@crit-labs`
   - **Codex:** `codex plugin marketplace add crit-labs/crit-mcp`, then install `crit` from it

## Try it

- "Build me a fast engine for Qwen3.8-27B on this GPU, and serve the best candidate."
- "Find the inference techniques for a hybrid model's KV cache and show me how candidates use them."
- "Install the crit-hub engine OWNER/NAME, serve it, and check that it is healthy."
- "Run Eval on candidate-0003 and tell me which gates it fails and why."

## What it runs and reaches

The agent runs crit's commands on your machine, through its shell. crit's commands build and run native code
(candidates' builds, `crit serve`, crit Eval's kernels and probes) and keep their records under the run root.

| Where | When |
| --- | --- |
| The local filesystem | Every command: run records, logs, checkpoints and the folders a call names |
| `127.0.0.1` | `crit serve` and the commands that measure or ask a local crit serve |
| huggingface.co | `crit pull` downloads an engine's checkpoint or prebuilt artifact; crit Eval downloads its reference package when the data is missing |
| crit-hub.dev and the engine's git repository | `crit pull` reads crit-hub's index and the engine's card, and fetches its source at the card's commit, which it builds and runs locally |

## Privacy

crit collects no data and sends nothing to crit-labs: no telemetry, analytics or accounts. The downloads above
send the requests any download does (your address and the file asked for) to those hosts, under their own privacy
policies. Everything the commands write stays in folders on your machine, for as long as you keep it. The skill
never runs `crit run ... cost`, the one command that reads an agent's transcript files. The full terms are in
[crit's privacy section](https://github.com/crit-labs/crit/blob/main/mcp/README.md#privacy).

## Support

Report problems in [crit's issues](https://github.com/crit-labs/crit/issues). Licensed under Apache-2.0.
