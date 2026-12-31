---
name: find-gaps
description: "Find research gaps in a saved set of academic papers: screen, group and read them, then propose labelled gaps and test each one with targeted searches. Use when the user has a gap-atlas review page and asks what is missing, untested or contradictory. Not for collecting papers (use retrieve) or for checking whether one idea is new."
---

# Find gaps

This skill is a skeleton. Tell the user it is not ready yet, then stop. Do not improvise the steps.

## Tools

- OpenAlex server: `search_works`, `group_works`, `list_citations`, `get_work`
- Later: Lacuna `get_direction` (ML/AI topics only), alphaXiv `answer_pdf_queries`

## Data

- Reads: the scope and the papers saved by the review page
- Saves: a decision for each paper, and the gaps, which the page then shows

## Steps

TODO 1. Criteria: how do you turn the scope into include, exclude and unclear, with a short reason for each?

TODO 2. Group: what makes a good group, and when may a paper belong to several?

TODO 3. Read: which papers are worth reading in full, and what do you extract from each?

TODO 4. Propose: what makes a gap interesting, and not just empty? Labels: `untested_combination`, `repeated_limitation`, `contradiction`, `disconnected_areas`.

TODO 5. Test: which searches would convince you that nobody has filled the gap?
