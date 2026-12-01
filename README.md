# Ghostfiche

A microfiche reader for your browser. Type a family name and a town, and it
finds that person in newspapers from a hundred years ago, even when the scan
misspelled the name.

Built for the Kiroween 2026 hackathon, in the Resurrection category.

## Status

In progress. Nothing here runs yet.

## Why

Old local newspapers are scanned and public, but the scanned text is full of
mistakes. A normal search misses names that were read wrong, so people tracing
their family history try every spelling by hand. Ghostfiche does that matching
for them and shows the result on the real page.

## Planned layout

```
.kiro/                 steering, specs and hooks
apps/web/              the reader and the search form
apps/api/              the search endpoint
packages/mcp-server/   the same search, as MCP tools
scripts/ingest/        downloads pages and builds the index
data/                  pages, word positions and summaries
```

## Data

Newspaper pages come from the Internet Archive. We use issues from 1918, which
are in the public domain in the United States.

## Running it

Steps will be added here once there is something to run.

## License

MIT. See [LICENSE](LICENSE).
