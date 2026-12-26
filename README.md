# Company Search

Find a company by its name, old name or company number, even if you spell it slightly wrong. The data is a list of 600 made-up companies.

**Live page:** https://snehagupta7725.github.io/company-search/

## What it does

- Finds misspelt names
- Searches old names and says when a result matched one
- Takes a full or partial company number
- Filters by state and status
- Warns when companies have near-identical names
- Suggests what to try when nothing matches

## Spelling mistakes allowed

| Word length | Mistakes usually allowed |
| --- | --- |
| 1 to 3 letters | 0 |
| 4 to 6 letters | 1 |
| 7 letters or more | 2 |

Two swapped letters count as one mistake.

## How it works

```mermaid
flowchart TD
    A["Type a search"] --> B{"Looks like a company number?"}
    B -->|Yes| C["Compare with company numbers"]
    B -->|No| D["Ignore Private and Limited"]
    D --> E["Compare with current and old names"]
    C --> F["Apply state and status filters"]
    E --> F
    F --> G{"Any results?"}
    G -->|Yes| H["Show best matches first"]
    G -->|No| I["Suggest what to try"]
```

## Run it on your computer

Double-clicking `index.html` will not load the data. In the project folder, run:

```
python -m http.server 8000
```

Then open http://localhost:8000

## Limitations

- Very short words must be typed correctly.
- Searching only "Private Limited" finds nothing.
- The data is made up and does not describe real companies.
