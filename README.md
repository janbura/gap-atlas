# gap-atlas

> Where is the gap?

A Claude plugin for academic literature review. It helps you collect the papers on a topic, find what the research is missing, and explore the result on an interactive map. It runs in the normal chat of Claude Desktop and on claude.ai.

**Status: early development.** Both skills are first drafts. Collecting papers has been tried in Claude Desktop. Finding gaps has not been tried there yet.

## How it works

1. **Collect** (`retrieve`). You tell Claude your topic and what counts as relevant. Claude builds the search and opens a private page that loads every matching paper.
2. **Check.** The page shows the papers as a map, a list and a coverage table, and says what the search may have missed. You accept the papers or change the search.
3. **Sort** (`find-gaps`). You agree on themes and rules with Claude, and the page sorts the papers. You can change every decision.
4. **Find gaps.** Claude reads the key papers, proposes gaps, and searches for papers that already fill them. Each gap appears on the map with quotes from the papers and the searches behind it.

A gap has one of four labels: an untested combination, a limitation that many papers repeat, results that contradict each other, or two areas that do not cite each other. A search that finds nothing does not prove that nothing exists, so check the evidence before you build on a gap.

## What you need

- A paid Claude plan. Pages that use connectors are not available on the Free plan. Sorting the papers uses your own plan.
- A free [OpenAlex](https://openalex.org) account, connected under **Customize > Connectors**.

Two more connectors are optional:

| Connector | What it adds | Good to know |
|---|---|---|
| [Lacuna](https://lacuna.tiptreesystems.com) | Other names for your topic, ideas for gaps, and the text of many papers | Machine learning and AI only. No account. Its summaries are written by a language model, so gap-atlas uses them only as hints |
| [alphaXiv](https://www.alphaxiv.org) | New preprints, and reading key papers by page | Needs an account. Personal, non-commercial use only |

## Install

In Claude, open **Customize > Plugins > Add > Add marketplace** and enter `janbura/gap-atlas`.

## Your data

Your papers, notes and gaps are saved in your own private page on claude.ai, not in this plugin. The plugin never asks for an API key. OpenAlex, Lacuna and alphaXiv receive the searches that you and Claude make with them.

gap-atlas is an independent project and is not affiliated with OpenAlex, Lacuna, alphaXiv or Anthropic.

## License

[MIT](LICENSE)
