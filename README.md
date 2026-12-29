<div align="center">

<h1 align="center">
  <img src="https://raw.githubusercontent.com/crit-labs/.github/main/brand/logo.png" width="88" alt="crit logo" /><br />
  crit-mcp
</h1>

### Own your inference engine.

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

**[`crit`](https://github.com/crit-labs/crit) is an agentic toolkit for building an inference engine for your model, on
your GPU.** This is its plugin for Claude Code and Codex.

- **You decide what good enough means.** Set how far it may drift from the checkpoint you picked. A build that goes
  further doesn't qualify. [How quality works](https://github.com/crit-labs/crit#quality).
- **You decide what changes.** Its parts are pinned, so it stays as it is until you change it.
- **You keep improving it.** Have your agent tune it, fix it or add your next model.

What it reaches, and what it costs: [case studies](https://github.com/crit-labs/crit#case-studies).

## Two skills

- **Build a custom engine** (`build-engine`). For your model on your NVIDIA GPU, the agent profiles the hardware, tunes
  CUDA kernels, tries quantization, speculative decoding and KV-cache techniques, measures every candidate's speed and
  quality with crit Eval, and serves the best one through an OpenAI-compatible API on localhost. It needs crit
  installed.
- **Improve an engine you already have** (`inference-techniques`). A library of 41 inference techniques and CUDA
  kernels, found by symptom: the model does not fit, decode is slow, the first token takes long. Each page says when a
  technique helps, when it does not, how to port it and what was measured. It is for engines whose code you control, and
  the pages need no crit installation.

If you run a general engine such as llama.cpp as it ships, try its own settings first. If that is not enough, the first
skill builds a custom engine, with your current one as the baseline to beat.

## Install

1. To build engines, install crit 0.36.0 or later with its `reference` extra where they run, as
   [crit's setup](https://github.com/crit-labs/crit/blob/main/docs/BUILDING_ENGINES.md#setup) describes. You do this step
   yourself: the plugin installs nothing. crit needs an NVIDIA GPU, PyTorch, the CUDA toolkit, CMake, a C++20 compiler
   and Python 3.11+. On Windows, crit runs natively (with Visual Studio's C++ Build Tools for the kernels and the
   `triton-windows` package for Triton) or in WSL2; where you choose WSL2, run your agent inside WSL too. The technique
   library works without this step.
2. Add the plugin:
   - **Claude Code:** `/plugin marketplace add crit-labs/crit-mcp`, then `/plugin install crit@crit-labs`
   - **Codex:** `codex plugin marketplace add crit-labs/crit-mcp`, then install `crit` from it

## Try it

- "Build me a fast engine for Qwen3.8-27B on this GPU, and serve the best candidate."
- "Build an engine for Qwen3.8-27B with quality mode preserve and exactness strict."
- "Prompt processing in my own inference engine is slow. Find the technique that fixes it and port it."
- "My mixture-of-experts model does not fit in 24 GB. What can my engine do about it?"
- "Install the crit-hub engine OWNER/NAME, serve it, and check that it is healthy."
- "Put the engines you built for my two models into one, so that both are served from the same address."

## What it runs and reaches

The technique library is text: reading it runs nothing. To build and measure, the agent runs crit's commands on your
machine, through its shell. crit's commands build and run native code (candidates' builds, `crit serve`, crit Eval's
kernels and probes) and keep their records under the run root.

| Where | When |
| --- | --- |
| The local filesystem | Every command: run records, logs, checkpoints and the folders a call names |
| `127.0.0.1` | `crit serve` and the commands that measure or ask a local crit serve |
| huggingface.co | `crit fit` reads a checkpoint's config and headers; `crit pull` downloads an engine's checkpoint or prebuilt artifact; crit Eval downloads its reference package when the data is missing |
| github.com | Only during crit's setup, which you run yourself: it fetches the source of Core's runtime at the installed release and compiles it |
| crit-hub.dev and the engine's git repository | `crit pull` reads crit-hub's index and the engine's card, and fetches its source at the card's commit, which it builds and runs locally |

## Privacy

crit collects no data and sends nothing to crit-labs: no telemetry, analytics or accounts. The downloads above
send the requests any download does (your address and the file asked for) to those hosts, under their own privacy
policies. Everything the commands write stays in folders on your machine, for as long as you keep it. The skill
never runs `crit run ... cost`, the one command that reads an agent's transcript files. The full terms are in
[crit's privacy section](https://github.com/crit-labs/crit/blob/main/mcp/README.md#privacy).

## Support

Report problems in [crit's issues](https://github.com/crit-labs/crit/issues). Licensed under Apache-2.0.
