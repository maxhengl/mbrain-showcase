# Things that looked fine and weren't

The main rule is that a confident wrong answer is worse than no answer. In practice that mostly means learning not to trust green output. These all actually happened between August and December 2026.

## Sync said 599 changes and wrote nothing

gbrain's sync prints how many files git saw change. It doesn't print what actually reached the database. A run saying `~599 modified` next to `0 chunks created` is exactly what a sync looks like when nothing changed at all.

On top of that, five frontmatter fields (one of them `quarantine`) are left out of the content hash, so editing only those fields does nothing. That's how 83 quarantine markers were sitting in the files while the database had zero of them.

What I took from it: check the database, read the field back. A green sync proves nothing.

## The database move lost its settings

Moving from an embedded database to local Postgres copied every page byte for byte, and we checked that. What we didn't notice is that the settings stored in the database stayed behind. Three things broke one after another. A reranker I had turned off on purpose came back on. A setting that keeps imported sources out of the orphan count disappeared, so the same orphan command said 2,712 instead of 1,486 without a single page changing.

What I took from it: when you move a database, compare the settings too, not just the content.

## The spending cap turned itself off

gbrain's budget check looks up each model in a price table. If a model isn't in the table, it's let through at a cost of zero, with one warning, and the cap is off for that call and every call after. The model my background jobs use is exactly such a model.

What I took from it: the real spending limit has to sit at the provider account. Also, `--dry-run` isn't free - on some commands it still makes paid calls and writes to the database.

## Five confident diagnoses, all wrong

In August, on long questions only 0.14 of answers cited the right page, while search on short questions scored nDCG@5 0.80. Before we found the real cause, five explanations came up and every single one changed nothing when measured:

1. "The reranker will fix it." It couldn't: the right pages weren't even in the list, and a reranker only reorders what it gets.
2. "Big summary pages bury the sources." Hiding them: 2/17 to 2/17. Hiding all summaries: 3/17.
3. "About 2,000 chunks have no embeddings." They belonged to deleted pages. Live coverage was 100%, the health check was counting deleted rows.
4. "The graph search is dead." True, and irrelevant, because nothing used it.
5. "A namespace change made a page invisible." The page came up third for a normal question.

The real cause: putting question words in front ("What did I learn from...") pushes out a page that otherwise ranks first. The fix was searching a shorter version of the question as well (patch 11).

What I took from it: a diagnosis is a guess until a number moves.

## The reranker that was "on" three times

The reranker was set to `enabled=true` three times. Every time it returned normal-looking results, and every time they were byte for byte the same as without it, because the code catches every error and quietly returns the original list. The first counter we built to catch this was broken too: it read an old event from another week and said "no new failures" while every call was failing with HTTP 500.

What I took from it: the app can fall back quietly so it keeps working, but a benchmark can't. Count the calls from outside the thing you're testing, prove the counter works in the same run, and stop when something is on but never runs.

## The nightly job died and nobody noticed

The scheduler started the nightly job and it crashed right away with exit code 126. The error went into a log file nothing reads, and the main log just stopped growing. A missing line is not something anyone watches for. Now the job writes a "started" line first, and we check that it's there.

## The commit that didn't exist

A session reporting a fix to these very rules quoted a commit hash from memory. That commit didn't exist. Another session caught it by running `git show`.

What I took from it: copy hashes, paths and line numbers from real output, never from memory. One typed from memory looks exactly like one that was checked.

## What actually catches mistakes

In one day of checking, six confident wrong claims got caught. Not one was caught by re-reading, by being careful, or by a rule. Every single one was caught when a different session opened the actual source. The cheapest version of that is one question: "which file did you open, and which line?"
