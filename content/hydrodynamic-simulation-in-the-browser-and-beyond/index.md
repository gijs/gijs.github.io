---
title: "Hydrodynamic simulation in the browser (and beyond)"
date: 2026-12-17T10:00:00+02:00
draft: false
---

Every hydrologist knows what it takes to model and run a simulation: It involves QGIS for the model schematisation, uploading it to the cloud, waiting in a queue for it to run, ordering postprocessing, and finally downloading the results. 

As a UX designer, I'm on a quest to explore how modeling and simulation could be made more interactive and accessible. My goal was to create a web-based version of our existing Rana HCC engine that allows users to run simulations directly in their browsers, without the need for complex software installations or cloud-based processing.

## Fortran in the browser

The engine is written in Fortran. Fortran is a language well suited to numerical computing, but it's not supported in web browsers. However, for some time now there is a technology called WebAssembly (WASM) that allows code written in languages like C, C++, and Rust to run in the browser. This means that Fortran code can be compiled into WebAssembly and run it directly in the browser. But... it took a lot of effort to get the Fortran code to compile into WebAssembly. The codebase is large and complex, and it required significant modifications to make it compatible.

I can't tell the entire story here because it involves details that are confidential to our company, but what matters is that with a couple of tweaks, I was able to bake a `.wasm` file that can be loaded into a web page and run in the browser. This opens up a world of possibilities for interactive hydrodynamic simulations that can be run directly in the browser, without the need for complex software installations or cloud-based processing.

The cool thing is that now, the engine that runs in the browser is the same engine that runs on our servers. This means that users can run simulations in their browsers and then, if they want to, they can run the same simulation on our servers for more complex scenarios or larger datasets.

## Does it compute the same results?

That's the first question any modeler would ask and rightly so. The answer is that I don't know. On a test model, the difference between native and WASM was negligible.

## How fast?

Single-threaded, in the browser, with a timestep of 1s:

| model | nodes | speed |
|---|---:|---:|
| Small (w/ sewer system) | 5,428 | ~70× real time |
| Medium | 13,279 | ~50× real time |
| Large | 40,147 | ~15× real time |
| Largest | 87,648 | ~2× real time |

For the largest model, the bottleneck is downloading the 186 MB `tables.h5`, not the computation.


## A short loop: edit while it runs

Similar to what our company did with 3Di/HCC Live, we can edit the model while it runs.

The map shows depth **per DEM pixel**, not per computational cell. The core computes one water level per cell, and a WebGL shader subtracts the terrain per pixel. That is the subgrid idea that sets 3Di/HCC Live apart, now drawn live at 0.5 m resolution.

## From water levels to impact

A max water depth map is not an answer. Policymakers want to know *how many houses get wet*.

The app records waterlevels every 30 seconds and computes, per pixel, the **maximum depth**,
**arrival time** and **duration** of flooding. You can play the simulation back while it is still
running. It also fetches **BAG buildings** and **NWB roads** from PDOK and samples them on the DEM: a 1 m ring around each facade, and a point every metre along each road. The result is a running count of buildings above a threshold (15 cm by default) and kilometres of impassable road (30 cm).


## Demo
A video to demonstrate the result:

{{< rawhtml >}}
<video controls playsinline style="width:100%;border-radius:8px;margin:1.5rem 0;">
  <source src="demo.mp4" type="video/mp4">
</video>
{{< /rawhtml >}}


## Scenarios: fork the whole simulation

Then the question every modeler really wants answered: *what difference does this measure make?*

In the browser, the full state of a simulation is one block of wasm memory. Which can be copied. Halfway through a storm, you press *Fork*. Scenario B is a bit-for-bit copy of A, including every water level, every running control and the mass balance so far. Then you close a culvert or raise a street in B only, and run both side by side in lockstep.

Forking takes about 20 milliseconds on Large and about 150 ms on Largest (870 MB of state). The copy continues bit-identically: if you give A and B the same inputs, they stay exactly equal. 

## Then the surprise: an AI agent as a modeller

Around this time I came across [Sculta](https://github.com/wrong-nebula/sculta), a Blender-inspired WebAssembly module that makes 3D modelling easier for large language models. That raised an obvious question: *can we do the same for hydrodynamics?*

The ingredients were already there. The model runs locally, it is fast enough, it can be forked, and it reports facts rather than files. So I created an **MCP server** (Model Context Protocol, the
standard way to give an AI assistant tools). It has seven tools:

| tool | what it does |
|---|---|
| `load_model` | load a model |
| `find` | look things up *by meaning*: "the culvert on the Larikslaan", "the busiest structure" |
| `act` | rain, structure settings, a breach, terrain edits |
| `run` | compute, with several scenarios in parallel |
| `observe` | facts: mass balance, flooded buildings with addresses, impassable roads per street, warnings |
| `scenario` | fork, checkpoint, rollback, compare |
| `render` | a map image the model can look at |

Design choices that made the difference:

- **Selection by meaning, not by ID.** An LLM doesn't know that culvert 1,137 is the one on the
  Larikslaan. If a selection is ambiguous, the server refuses and lists the candidates, rather than
  guessing.
- **Facts, not arrays.** `observe` doesn't return 40,000 water levels. It says something like "212
  buildings above 15 cm (+38 since the last observe), the worst ones on …", along with a mass-balance
  check.
- **Honesty built in.** Every observation carries its warnings: placeholder boundary conditions, not
  validated against production. The server instructions tell the agent to repeat them.

You can then ask Claude something like:

> Load xxxxxxxx, let it rain 80 mm/h for 30 minutes and compute to 20 minutes. Which buildings get
> the most water at the facade? Then fork a scenario B where you close the busiest culvert, run both
> to 35 minutes, compare them and show the difference on a map around the worst-hit building.

The agent works through that in a dozen tool calls and comes back with a comparison, addresses and a
map.

I don't think this replaces the modeller. What it changes is who can ask a what-if question, and how quickly. An adviser at a client's table, or a policy officer who wants to know "and what if we do nothing?"


![full chat](full-chat.png)