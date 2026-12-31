# gap-atlas

> Where is the gap?

A Claude plugin for academic literature review. It helps you collect the papers on a topic, find what the research is missing, and explore the result on an interactive map. It runs in the normal chat of Claude Desktop and on claude.ai.

**Status: early development.** Collecting papers is a first draft. Finding gaps is not built yet.

## How it will work

1. You tell Claude your topic and what counts as relevant.
2. Claude builds the search and opens a private page with a map of the papers.
3. You check the map and accept the papers or change the search.
4. Claude looks for gaps, tests each one with new searches and adds them to the map.

## What you need

- A paid Claude plan. Pages that use connectors are not available on the Free plan.
- A free [OpenAlex](https://openalex.org) account, connected under **Customize > Connectors**.

## Install

In Claude, open **Customize > Plugins > Add > Add marketplace** and enter `janbura/gap-atlas`.

gap-atlas is an independent project and is not affiliated with OpenAlex or Anthropic.

## License

[MIT](LICENSE)
