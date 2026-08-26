# Top 100 Claude Code Skills — CSV Dataset

Curated table of the **Top 100 Claude Code skills** (from [its-applied-ai.com](https://www.its-applied-ai.com/top-100-claude-code-skills)), extracted as clean CSV.

## Files

| File | Contents |
|---|---|
| [`prompt.csv`](prompt.csv) | Master table — 98 unique skills, **sorted by downloads (desc)**, duplicates removed |
| [`categories/`](categories/) | One CSV per category (17 files) |

## Schema

```
Name, Description, Install Command, Category, Downloads
```

## Example rows

| Name | Category | Downloads |
|---|---|---|
| `skill-creator` | development | 4,969 |
| `frontend-design` | creative-design | 3,120 |
| *(… 96 more, see prompt.csv)* | | |

## Category breakdown

| Category | Skills |
|---|---|
| development | 43 |
| business-marketing | 12 |
| creative-design | 12 |
| document-processing | 8 |
| enterprise-communication | 4 |
| *others* | 19 |

## Usage

```bash
# Master list, top installs first
head -20 prompt.csv

# Skills for a specific category
cat categories/development.csv
```

## Notes

- Source page is client-rendered; table extracted via headless browser (Playwright) to get live data.
- 2 duplicate listings in the source were removed (98 unique skills remain).
- `Copy` button artifacts were cleaned from install commands.

## Source

https://www.its-applied-ai.com/top-100-claude-code-skills
