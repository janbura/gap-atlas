# Records of a review page

Every record is one document in the stored data of the page's artifact. The page shows a change at once, without publishing it again.

Read a record before you change it: writing replaces the whole record, and needs the version that you read. Leave out a field that you do not know. The examples below show the form only: never copy their content.

## Records that you write

### `plan/main`

```json
{
  "include": ["The paper removes knowledge or data from a multimodal model", "The paper measures how well such removal works"],
  "exclude": ["The paper only studies text models"],
  "themes": [
    { "id": "t1", "name": "Benchmarks", "about": "Datasets and measures. A paper that also has a method goes here when the benchmark is its main point" },
    { "id": "t2", "name": "Methods", "about": "New ways to remove something from a model" }
  ],
  "tags": [
    { "id": "target", "name": "What is removed", "values": ["identity", "concept", "copyrighted text"] },
    { "id": "check", "name": "How it is checked", "values": ["utility", "attack", "relearning"] }
  ]
}
```

- `include` and `themes` are required. There are at most 8 themes, 3 lists in `tags`, and 12 values in a list.
- An `id` has only letters, digits and hyphens. Keep the ids when you rename a theme.
- A new name keeps the notes. Every other change makes the page sort all papers again.

### `added/main`

```json
{ "papers": [{ "title": "Full title of the paper", "id": "2501.01234", "url": "https://arxiv.org/abs/2501.01234", "year": 2025 }] }
```

- `title` is always needed. `id` is an arXiv number, a DOI or an OpenAlex id, and `url` starts with `https://`.
- The record holds the whole list, so add to what is already there.
- The page gives these papers the ids that OpenAlex uses. A paper that OpenAlex does not have is shown as such.

### `gaps/<id>`

```json
{
  "order": 1,
  "label": "untested_combination",
  "status": "not_found",
  "date": "2026-01-31",
  "title": "One sentence that says what is missing",
  "description": "Two or three sentences: what exists, what is missing, and where the line is.",
  "why": "Who needs the answer, and why it is not obvious.",
  "themes": ["t1", "t2"],
  "cell": { "row": "Benchmarks", "column": "relearning" },
  "evidence": [
    { "paper": "W123", "says": "What this paper shows for the gap, in your words", "quote": "The exact sentence", "where": "abstract" },
    { "paper": "W456", "says": "...", "quote": "The exact sentence", "where": "page 7", "source": "alphaXiv" }
  ],
  "searches": [
    {
      "tool": "OpenAlex", "date": "2026-01-31", "words": ["first wording", "second wording"], "found": 143,
      "closest": [{ "paper": "W789", "title": "Title of the closest paper", "why": "It tests the method, but only on text" }]
    }
  ],
  "confidence": "Medium. Two searches found nothing, but the topic is new. Reading the two surveys in full would raise it.",
  "study": "One or two sentences about a study that would fill the gap."
}
```

- `label` is one of `untested_combination`, `repeated_limitation`, `contradiction`, `disconnected_areas`.
- `status` is one of `not_found`, `unclear`, `bridged`. `date` is the day of the last test. `order` is the place in the list, and 1 is the strongest.
- `themes` has one or two ids from the plan. The map draws the gap between them, or at the edge of the only one.
- `cell` is only for a gap that comes from a table. `row` and `column` are the exact names in `digest/main`.
- In `evidence`, `paper` is the id of a saved paper. The page refuses evidence from other papers. `where` is `abstract` or a page number, and `source` is the tool that gave you the page.
- In `searches`, list every search you did, also those of earlier tests. For a look at the newest citing papers, `tool` is for example "OpenAlex, papers that cite W123" and `words` is empty. `closest` may name papers that are not saved: give their `title`.
- For `disconnected_areas`, write the two numbers in `description`, from the latest `digest/main`.

## Records that the page writes

| Record | What it holds |
|---|---|
| `review/main` | Topic, query, the papers that were named, and the `summary` of the last search |
| `digest/main` | Counts, the tables, the citations between themes, and the name of each theme's record |
| `digest/<theme>` | The kept and unsure papers of one theme: id, title, year, `cited_here`, `finding`, `limitation` and the values of each list. Papers without a theme are in `digest/none` |
| `papers/part-001` and on | Everything about each paper, 40 per record. These are large: read one only when you need a detail |

`limitation` is a sentence from the abstract that the page has checked. `finding` and the values of the lists were written by Claude from the abstract: check them before you rely on them.

## When you cannot write records

Put the same content in the JSON inside `<script id="review">` of the page, as `"plan": { ... }` or `"gaps": [{ "id": "g1", ... }]`, and publish the page as a new version of the same artifact. The saved papers and notes stay. The page uses these only when the records do not exist.
