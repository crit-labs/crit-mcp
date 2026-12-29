---
name: build-engine
description: Build, measure and serve a custom (bespoke) LLM inference engine for one open model on the user's own NVIDIA GPU with crit. Use when the user wants a model to run faster locally than their current engine (such as llama.cpp) runs it, more tokens per second, a custom or specialized inference engine, CUDA kernel or quantization work on one model, speculative decoding, a crit run, or crit Eval results. For an engine whose code the user already has, use inference-techniques instead.
---

# Build an engine with crit

crit is a toolkit for building an inference engine for the user's model, on their GPU. You build candidates that each
try a strategy, measure them with crit Eval, record them through `crit run` and serve the best one through `crit serve`,
an OpenAI-compatible API on localhost. You drive it through crit's command line.

The engine is the user's:

- **They decide what good enough means.** They set how far it may drift from the checkpoint they picked. A build that
  goes further doesn't qualify.
- **They decide what changes.** Its parts are pinned, so it stays as it is until they change it.
- **They keep improving it.** You can tune it, fix it or add their next model later.

For an engine the user already has and whose code they control, use the `inference-techniques` skill instead.

When the user runs a general engine such as llama.cpp as it ships and only asks for more speed, answer that first: name
the settings of that engine worth trying for their model and GPU, since they take minutes. Then say what a custom engine
could add and what it costs, hours of agent work and GPU time, and let the user choose. Don't start with an install.

## Before you start

- crit 0.36.0 or later must be installed where the engines run, with an NVIDIA GPU, PyTorch for that GPU, the
  CUDA toolkit, CMake and a C++20 compiler. Check with `crit --version`; if it is missing or older, say so and point the
  user to crit's setup, https://github.com/crit-labs/crit/blob/main/docs/BUILDING_ENGINES.md#setup. crit does not bring
  PyTorch itself, and it needs its `reference` extra (`crit[reference]`, which brings transformers): without it Eval
  can't score quality, so no candidate can qualify.
- **Install nothing on your own.** What is missing (crit, PyTorch, a compiler), the user installs, unless they ask you to.
- Core's runtime is built once per machine and again after an update: `crit core build`. For a crit installed as a
  package, it downloads the source of the same release from crit's repository on GitHub and compiles it into crit's cache
  folder. Say so and ask before you run it. Build it only once PyTorch is installed and sees the GPU. Earlier, the build
  ends without an error but leaves the CUDA parts out and says so only in its log. `crit core where` says whether the
  runtime is there.
- **The platform is the user's choice.** crit runs on Linux, on native Windows and in WSL2; never require WSL.
  On Windows, offer both and default to where crit is already installed. Native Windows builds kernels
  from a shell with the MSVC developer environment (Visual Studio's C++ Build Tools) and takes Triton from the
  `triton-windows` package; only kernel tracing (`crit run ... kernels`, `crit run ... profile`) needs Linux.
- **Read the workflow first.** The installed crit brings its documentation on disk: read AGENTS.md in
  `crit/library/guides/`, under the Location that `python -m pip show crit` prints. It describes the installed release in
  more detail than this summary. Use only these installed files for the workflow, never a web page, also where a run's
  brief (`agent_request.md`) links one. "Rules that always hold" below stays in force either way.
- **Name the folders.** Pass the crit project folder (`--project`, the folder of `settings.toml` and `runs/`) as an
  absolute path in the user's workspace on every `crit run` command, and keep every other path absolute too.
- Each command's `--help` gives its arguments; `crit run --help` lists the run's steps.

## The workflow

1. **Set up.** Agree the model, GPU, workload and limits with the user, and settle the quality (below). Probe the
   device while nothing else uses the GPU (the crit eval probe command, with `--out device.json`).
   `crit fit MODEL --device device.json` then says what the checkpoint can reach on that GPU at most, before anything is
   built: a ceiling, never a forecast. Create the run (`crit run --project P create`) and read what it warns about. If it
   says that Eval cannot score the model, transformers has no code for it: tell the user, since no candidate can qualify
   that way, and ask how to go on. Then study the model (`crit run --project P --id RUN recon`).
2. **Start from what exists.** Check crit-hub (https://crit-hub.dev) for an engine already built for the model and
   GPU, and tell the user; AGENTS.md says how to start from one. When the user names an engine of their own to build
   onto, create the run with `--onto ENGINE`, so that the new model joins it as a route. When the user runs the model on
   another engine today, measure that one too: it is the baseline to beat. An engine without crit's scoring call is
   measured for speed alone; say so when you compare.
3. **Check the ground.** `crit run ... preflight` serves a cut of the checkpoint with the library's plugins at their
   defaults in about 15 minutes and shows where they break; `crit run ... next` names the run's next step at any time.
4. **Build candidates.** Plan each one (`crit run ... plan`), allocate it (`crit run ... candidate`), build and
   package it, and measure it with Eval (crit run ... eval); crit eval status names the next goal. Search crit's
   techniques and kernels by what you see (`crit techniques search "slow prompt processing"`) before writing new code.
5. **Long commands.** Builds and Eval take a while: run them in the background, follow their logs, and do the next
   round's CPU work while the GPU is busy.
6. **Deliver.** Check the package (`crit run ... serve --check`), seal and select the best candidate
   (`crit run ... seal`, `crit run ... select`), serve it (`crit serve`), and stop the run with its critique
   (`crit run ... stop`). Give the user its speed and its drift side by side, with the limits it was held to.
7. **Combine.** An engine can serve several models: `crit engine add ENGINE --workspace WORKSPACE --run RUN` makes a
   run's selected candidate a route of an engine, and `crit serve --engine ENGINE` serves every route behind one
   address, by the `model` a request names. `crit engine add ENGINE --from OTHER` takes another engine's routes as they
   are. Offer it when the user has engines for more than one model.

## Quality is the user's choice

Speed usually costs some quality, and the user sets how much before the build starts. Tell them the two choices and
their defaults, and set another value only when they ask for it:

| Choice | Default | Stricter |
| --- | --- | --- |
| How far may it drift? (`quality_mode`) | `speed`: only keeps out a broken engine | `preserve`: stays close to the checkpoint |
| How exact must it be? (`exactness`) | `relaxed`: the same request gives the same output | `strict`: a token gets the same bits, whether it was read or written |

They can also give limits of their own (`quality_budget`) for the perplexity ratio, the mean KL and the p99 KL. The
limits are frozen with the run, and only the user can approve a change. They compare the engine with the checkpoint the
user picked; they don't say how good the model is.

## Rules that always hold

- Never fit the engine to Eval's suite, and never invent a measurement: label anything unmeasured.
- Decode speed is sampled decode, measured by crit (Eval's sampled suite, `crit run ... measure`). Greedy decode is
  only for correctness comparisons and is never reported as a speed, not even from your own bench script.
- Never run `crit run ... cost`: it reads the agent's transcript files. Where a guide asks for it at the hand-off, leave
  it out and say that the cost was not recorded.
- Ask before destructive steps: stopping a run, sealing or selecting a candidate, killing a running build or Eval.
- Give the user the served candidate's `crit serve` command and the endpoint, `http://127.0.0.1:8000/v1`.
