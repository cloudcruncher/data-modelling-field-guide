# Data modelling field guide

An interactive, single-page guide to data modelling for data engineers, with every idea shown through a banking or finance example.

**Read it:** https://cloudcruncher.github.io/data-modelling-field-guide/

## What it covers

- Foundations: conceptual, logical and physical models, keys, money-handling rules, normalisation step by step
- Kimball dimensional modelling: four fact types, additivity, conformed dimensions, the bus matrix, role-playing, junk dimensions, mini-dimensions, bridges
- Slowly changing dimensions (types 0 to 7), with a simulator
- Data Vault 2.0: hubs, links, satellites, hashdiff, PIT tables, with a loader you step through
- Bitemporal history: valid time and system time, with sliders and a plot
- Ledgers, event sourcing, CDC and activity schema
- Wide tables (OBT), document stores, time series and feature tables, with the same query compared across models
- Lakehouse medallion layers, data mesh, data contracts and the semantic layer
- Graph models for AML rings and beneficial ownership
- Modelling for AI agents: semantic layers, governed tools, versioned document chunks, agent audit and memory tables
- A worked financial crime case at a made-up UK wealth manager: a lakehouse table catalogue, one client followed step by step through bronze, silver, a graph projection, gold and the consume layer (entity resolution, bitemporal PEP discovery, alert accumulating snapshot, SAR event log), and an investigator copilot with governed MCP tools, an agent audit trace, a tipping-off test and an evaluation set
- A model chooser, finance use-case map, comparison bars and flashcards

## Run locally

It is one self-contained `index.html` with no build step. Open it in a browser, or serve it:

```sh
python3 -m http.server 8000
```

## Accuracy

Before publishing, the content was reviewed for technical accuracy by two AI models (Claude Opus and Claude Sonnet), and their findings were fixed. Scores and recommendations are opinion based on common practice. All names, figures and records are made-up examples.

Corrections are welcome: open an issue or a pull request.
