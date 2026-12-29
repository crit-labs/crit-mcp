---
name: inference-techniques
description: Make an existing LLM inference engine faster, or fit a larger model on its GPU, with crit's library of 41 inference techniques and CUDA kernels. Use when the user has an engine whose code they control (their own, or a fork) and decode or tokens per second is slow, the first token takes long, the KV cache or a mixture of experts does not fit in VRAM, speculative decoding gains little, or they are writing quantization, attention, sampling or offloading code.
---

# Improve an inference engine

A library of techniques and GPU kernels that make LLM inference faster or make a larger model fit. Each page explains
one of them so that it can be ported into any engine. The pages need no crit installation.

## First: which engine is it?

Ask which engine, model and GPU the user runs, what is slow or does not fit, and whether they control the engine's
code.

- **Their own engine, or a fork they maintain:** go on below.
- **A general engine they run as it ships, such as llama.cpp:** don't port a page into it. Such an engine has its own
  versions of many of these techniques, and a patch would leave the user with a fork to maintain. Say so, and look at
  the engine's own settings first. If that is not enough, offer a custom engine for the model with the `build-engine`
  skill, with the current engine as the baseline to beat.
- **No engine yet, only a model and a GPU:** use the `build-engine` skill.

## The loop

1. **Measure first.** Get decode speed, prompt speed and time to first token on the user's GPU, model and workload, and
   a profiler trace of one decode step and one prompt. Turn the server's prompt cache off while you measure, or prompt
   speed reads too high.
2. **Find the page.** Open [index.md](index.md) and start from the table "By symptom". Open the pages that match best,
   and only those. Never name a technique to the user before you have read its page: the index alone does not say when it
   fails to help. A technique's share of the measured time bounds what it can gain: speeding up a tenth of a step gains
   at most a tenth.
3. **Check that it applies.** Read the page's "When it helps" and "When it does not" against what you measured. Tell the
   user which page you picked, why, and what it asks of their engine, before you change code. The pages are files of
   this plugin, so their paths open nothing for the user: say what the page says, and link the technique's own code on
   GitHub, which the page's section "Port it to your engine" links.
4. **Port one technique at a time.** Follow the page's "Port it to your engine": what the engine supplies, and the rules
   to preserve. Breaking such a rule often changes the output without an error. Port the reference and its tests first,
   and put the change behind a switch.
5. **Measure again, the same way.** Keep the change only if the number it was meant for rises by more than the spread
   between runs, nothing else the user cares about falls, and the output is still right. Otherwise take it out and say
   so.

## Checking the output

A faster engine can be a worse one: rounding too coarsely, a wrong mask or a skipped expert all look like a gain in
speed. How much quality a change may cost is the user's choice: ask before you change arithmetic. Then compare the
engine's log-probabilities on fixed texts with those of the unchanged engine or the original checkpoint. Say plainly
when only speed was checked.

## Measuring with crit

With crit 0.36.0 or later installed, crit Eval measures any engine behind an OpenAI-compatible server, with no crit
engine and no crit run, and compares two results. The installed guide `docs/IMPROVING_ENGINES.md` gives the commands, the
server settings and how to add the quality check. It lies in `crit/library/guides/` under the Location that
`python -m pip show crit` prints. Without crit, use the user's own benchmark, the same way before and after.

## Rules that always hold

- The numbers on a page hold for the GPU, model and conditions named beside them, in most cases one RTX 5090. Never
  promise them for the user's machine. Many pages say that nothing was measured.
- Never report a speed you did not measure.
- The linked code is under the Apache License 2.0. Keep its notice in every file you copy.
