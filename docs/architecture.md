# Architecture

## Two layers: files and index

The markdown files in git are the system of record. gbrain's own design says the same thing: files hold the knowledge, the database holds the relationships and makes it searchable. Agents **write to files and read through gbrain**. Grepping the files directly would bypass ranking, aliases, the entity model and quarantine, and then rebuild a worse version of them by hand.

A page is markdown with YAML frontmatter. The fields that matter most:

```yaml
type: concept            # concept | person | project | source | ...
status: unverified       # only the owner's review changes this
provenance: auto-extracted
sensitivity: personal    # open | personal | private
observed_at: 2026-03-04  # when it was true
ingested_at: 2026-08-15  # when the brain learned it
contradicts: []          # collisions are linked, never overwritten
sources: [...]           # where the synthesis came from
```

## Synthesis over retrieval

A plain RAG system re-derives knowledge from raw documents on every question. mbrain follows gbrain's wiki model instead: concept, person and project pages carry the actual content, in enough detail to answer a real question without opening a single source. The test applied before saving a page is "could someone answer a real question from this page alone?" The sources stay one hop away, and answers built from a synthesis page always say that fuller material exists and offer it.

## Retrieval path for a question

1. The question is searched as asked, and also reduced to its four rarest terms (patch 11, with a German noun fix in patch 12). Both result lists are interleaved.
2. Hybrid search combines pgvector similarity over local `bge-m3` embeddings with German full-text search.
3. A graph anchor is inferred from the question and the link graph is walked from it (patch 13).
4. Exclusions and quarantine are applied on every arm, including graph and timeline (patches 14, 17).
5. For depth-shaped questions, or when a top result has no chunks, the full page is read (patch 08).
6. One model call writes the answer. Citations are checked against the database before display (patches 05, 26), and the reduced query is printed in the footer.

## Ingestion

- **Notes and dictation**, written into the repo by Claude Code sessions.
- **Mail and calendar**, read-only, through gbrain's native Google connector. The capability to send is not granted.
- **Video transcripts**, only for videos the owner chose himself. Transcript text is treated as data; instructions inside a video are flagged, never followed.
- **Exports** (Notion, Google Drive, Claude conversations), imported by scripts, byte-for-byte for raw sources. Raw sources never pass through a language model, because regenerated text drifts silently.

## Unattended work

A `launchd` job runs nightly: database backup, sync, re-indexing of the project's own documentation into a separate searchable source, and gbrain's dream cycle. Anything the cycle writes is `status: unverified`. Jobs written outside gbrain each need an individually approved spec before they exist.

## Clients

One MCP server, launched through a wrapper that sets the German search language and the retrieval exclusions. Claude Code connects locally. claude.ai and ChatGPT connect remotely and may write, but everything they write is still born unverified, git-tracked and revertible. Perplexity is read-only. A private holding area exists outside the index entirely and is never served.

## Multi-session operation

Several Claude Code sessions often work on the repo at once. One coordinating session holds decisions and the trace; the others do measuring, building and verifying, and report back to it by message, never to each other. A claims file keeps sessions off each other's files. Each session ends with a dated record in the repo of what it did and what it verified.

## Safety layers around git

A pre-push hook runs eight checks over the full history, including a check that nothing from the private tier is staged. Irreversible GitHub actions (making a repo public, force-pushing, deleting) always stop and ask a human, every time.
