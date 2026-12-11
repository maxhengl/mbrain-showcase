# How it's built

## Files first, database second

My notes are markdown files in git, and those files are the real record. gbrain is designed the same way: the files hold the knowledge, the database holds the links between them and makes it all searchable. Sessions write to the files and read through gbrain. Searching the files directly would skip the ranking, the nicknames, the entity model and the quarantine, and then you'd end up rebuilding a worse version of them by hand.

A page is markdown with a header. The fields that matter most:

```yaml
type: concept            # concept | person | project | source | ...
status: unverified       # only my review changes this
provenance: auto-extracted
sensitivity: personal    # open | personal | private
observed_at: 2026-03-04  # when it was true
ingested_at: 2026-08-15  # when the brain learned it
contradicts: []          # clashes get linked, never overwritten
sources: [...]           # where the summary came from
```

## Summaries first

A normal RAG setup goes back to the raw documents for every single question. mbrain works more like a wiki, the way gbrain intends: concept, person and project pages hold the actual content, with enough detail to answer a real question without opening a single source. Before a page gets saved, the test is "could someone answer a real question from this page alone?". The sources are always one click away, and an answer built from a summary always says that more material exists and offers it.

## What happens when I ask something

1. The question gets searched as it is, and also cut down to its four rarest words (patch 11, plus a German fix in patch 12). Both result lists get mixed.
2. Search combines vector similarity over local `bge-m3` embeddings with German full-text search.
3. It guesses which page the question is about and walks the links from there (patch 13).
4. Exclusions and quarantine apply to every part of the search, including links and timelines (patches 14 and 17).
5. If the question wants depth, or a top result is empty, it reads the full page (patch 08).
6. One model call writes the answer. Every citation is checked against the database before I see it (patches 05 and 26), and the short version of the question is printed under the answer.

## What goes in

- My notes and dictation, written into the repo by Claude Code sessions.
- Mail and calendar, read-only, through gbrain's own Google connector. It can't send anything.
- Video transcripts, but only from videos I picked myself. The transcript is data: if a video tells the AI to do something, that gets flagged, never followed.
- Exports (Notion, Google Drive, Claude conversations), imported by scripts. Raw sources get copied byte for byte and never go through a language model, because rewritten text drifts without anyone noticing.

## What runs on its own

A scheduled job runs every night: database backup, sync, re-indexing the project's own docs so they're searchable too, and gbrain's drafting cycle. Everything that cycle writes is marked unverified. Any job I write myself needs its own spec that I approve first.

## Who can read it

One MCP server, started through a small wrapper that sets German search and the search exclusions. Claude Code connects locally. claude.ai and ChatGPT connect remotely and can write too, but anything they write still starts unverified, sits in git and can be undone. There's also a private folder outside the index that's never served to anyone.

## Running several sessions at once

Often a few Claude Code sessions work on the repo at the same time. One main session holds the decisions and keeps the record. The others measure, build or check things and report back to it by message, never to each other. A claims file keeps them out of each other's files. Every session ends with a dated note in the repo saying what it did and what it actually checked.

## Safety around git

Before every push, a hook runs eight checks over the whole history, including one that makes sure nothing from the private folder is included. Anything on GitHub that can't be undone (making a repo public, force-pushing, deleting) always stops and asks me, every single time.
