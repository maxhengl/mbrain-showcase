# Failures that looked like success

The prime directive is that a confident wrong answer is worse than no answer. Most of what that means in practice is learning to distrust green output. These are real incidents from running mbrain between August and December 2026.

## The sync that reported 599 changes and wrote nothing

gbrain's sync prints a count of files git saw change. It does not print what reached the database. A run showing `~599 modified` next to `0 chunks created` is what a fully hash-matched no-op looks like. Separately, five frontmatter keys (including `quarantine`) are stripped before the content hash, so editing only those keys is a genuine no-op. That is how 83 quarantine markers sat on disk while the database held zero of them.

**Rule that came out of it:** verify on the database plane. Read the field back with `get`; a green sync is not evidence.

## The migration that dropped the config

Moving from an embedded database to local Postgres copied every page byte-for-byte, and that part was verified. It also silently left behind the database-side configuration. Three casualties surfaced one at a time: a deliberately disabled reranker came back on, and an exclusion that keeps imported sources out of the orphan count disappeared, so the same orphan command reported 2,712 instead of 1,486 without a single page changing.

**Rule:** when you migrate, diff the configuration as well as the content.

## The spend cap that switched itself off

gbrain's budget meter looks up each model in a price table. A model missing from the table is allowed through at an estimated cost of zero, with one warning to stderr, and the cap is bypassed for that call and every call after it. The model mbrain routes background work to is exactly such a model.

**Rule:** the real ceiling lives at the provider account, and `--dry-run` is not free either: on some commands it still makes paid calls and writes rows.

## Five confident diagnoses, all wrong

On long questions, only 0.14 of answers cited the right page, while search on short questions scored nDCG@5 0.80. Before the real cause was found, five plausible explanations were each measured and each moved nothing:

1. "The reranker is the fix." It could not be: the target pages were missing from the candidate pool entirely, and a reranker only reorders what it is given.
2. "Hub concept pages bury the sources." Suppressing them: 2/17 to 2/17. Suppressing the entire synthesis layer: 3/17.
3. "About 2,000 chunks are unembedded." They belonged to soft-deleted pages. Live coverage was 100%; the health check counted deleted rows.
4. "The graph arm is dead." True, and irrelevant: nothing invoked it.
5. "Namespace drift made a page invisible." The page ranked third for a well-formed query.

The actual cause: prepending question framing ("What did I learn from…") removes a document that otherwise ranks first. The fix was query reduction (patch 11).

**Rule:** a diagnosis is a hypothesis until a number moves.

## The reranker that was on three times

The reranker was configured `enabled=true` three times, returned well-formed results, and produced output byte-identical to the no-reranker baseline, because production code catches every error and returns the unreranked list. The first counter written to catch this was itself broken: it matched a stale event from another week and reported "no new failures" while every call returned HTTP 500.

**Rule:** production may fail open for availability. A benchmark must fail closed. Count executions from outside the thing under test, give the counter a positive control in the same run, and abort on `enabled && calls == 0`.

## The nightly job that died silently

`launchd` fired the nightly job and it exited instantly with code 126. The error went to a log file nothing read, and the main log simply stopped growing. A missing line is not a signal anyone watches for. The job now writes a heartbeat line first, and its absence is checked.

## The commit that did not exist

A session reporting a fix to the verification rules cited a commit hash from memory. The hash did not exist. Another session caught it by running `git show`.

**Rule:** copy identifiers from tool output, never recall them. A hash, a file path or a line number typed from memory looks exactly like one that was checked.

## What actually catches errors

Across one day of auditing, six confident wrong claims were caught. None were caught by re-reading, by being careful, or by a rule. Every one was caught when a *different* session opened the primary source. The cheapest version is one question: "which file did you open, and what line?"
