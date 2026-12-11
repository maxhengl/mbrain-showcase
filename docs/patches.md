# The 32 local patches

mbrain runs gbrain **0.60.826.0** plus 32 local commits. gbrain is MIT licensed; the patches live in the private repo as `git format-patch` files and are re-applied on every upgrade. A wrapper script warns at startup if a patch marker has gone missing, because an upgrade that silently drops a patch would bring back the failure it fixed with nothing saying so.

Every patch below was written against a measured failure. Most ship with a regression test that was mutation-checked: disable the fix, confirm the test fails.

## Answer quality (`think`)

| # | What it fixes |
|---|---|
| 01 | Recovers the answer when the model reasons out loud before its JSON and a stray brace fools the parser. |
| 02 | A brevity rule for interactive answers. Answers had run 4 to 8 minutes; citations are explicitly kept, because traceability is the one thing not traded for speed. Saved syntheses keep the full-length instruction. |
| 03 | Makes the excerpt length per page configurable on top of upstream's budget. |
| 04 | Stops the model inventing a confidence weight. The base prompt contained an example `(w=0.4)`, and answers copied it onto unsourced claims while the same run reported zero stored takes. |
| 05 | Flags citations that point at pages which do not exist. Upstream never checked. |
| 06 | When a question names a specific date, file or ID that the evidence does not contain, the first sentence of the answer must say so, instead of narrating from a nearby page and admitting it only in a footnote. |
| 08 | Selective two-step reading: `think` finally calls `get_page` for the full text when the question wants depth or the top result renders empty. Bounded to 3 pages and 32,000 characters, and truncation is always labelled. |
| 10 | Scopes the mandatory "no record" sentence to what was retrieved, so a retrieval miss is no longer reported as a fact about the whole brain. Blind-graded A/B over 180 generations: corpus-wide wording dropped from 19/27 to 6/36. |
| 26 | Repairs citations that drop the `brain/` prefix of a page that was actually retrieved (10.5% of citations on one engine version vs 4.5% on the previous one, same model, same day). |

## Retrieval

| # | What it fixes |
|---|---|
| 11 | Query reduction: search the question *and* its four rarest terms, interleave both result lists, print the reduced query in the footer. On the 17-question long suite (3 runs each), answers citing the right page went from 0.14 to 0.61. gbrain has query expansion but no reduction, so this is a deliberate deviation and is labelled as one. |
| 12 | German fix for 11: nouns (capitalised mid-sentence) win over raw rarity, which is inverted for German in a mostly-English corpus. |
| 13 | Infers a graph anchor from the question so the graph walk actually runs. Graph hits per answer went from 0 to 207 to 259. |
| 14 | Applies the search exclusion list to the graph and timeline arms too. 435 of 2,138 walked pages (20.3%) had been in excluded areas. |
| 15 | Renders the anchor the graph walk really used. Patch 13 had been sending the literal word `undefined` to the model on 17 of 34 eval questions. |
| 25 | Extends an upstream test so its invariant holds over the extra search call patch 11 adds. |
| 29 | Resolves links written in an older short form (`concepts/x`) to the current path (`brain/concepts/x`). One re-extraction had silently dropped 532 linked page pairs. |

## Safety, privacy and prompt injection

| # | What it fixes |
|---|---|
| 16 | Detects when a page is moved into quarantine. The quarantine field is excluded from the content hash on purpose, which also made its arrival invisible: sync reported success and the page stayed searchable. |
| 17 | Enforces quarantine in page listing and graph traversal, not only in search. |
| 18 | Enforces quarantine in fact extraction, where quarantined text had been reaching the model prompt. Proven with a canary at the prompt boundary before the fix. |
| 20 | Applies the protected-facts filter inside `think`, which three code paths bypassed. |
| 21 | Hides timeline entries from soft-deleted pages. Every sibling query filtered them; this one did not. |
| 22 | Structural containment of page bodies inside the prompt. A page could close its own `<page>` tag and forge a sibling. Three pattern-based sanitisers were refuted first, the last by Unicode normalisation turning circled letters into a real closing tag, so the fix escapes structurally instead of matching patterns. |
| 24 | Labels conversation transcripts `sensitivity: personal` at render time. A label added after import was wiped on the next re-import. |
| 27 | A macOS Keychain backend for gbrain's credential vault. Secrets go in through stdin, never the command line, and it refuses to run if a plaintext vault exists. |
| 28 | Makes the nightly purge phase opt-in. It would otherwise have hard-deleted 1,199+ soft-deleted pages on the first unattended run. |

## Data integrity and review

| # | What it fixes |
|---|---|
| 07 | Checks that a referenced row exists before an insert that a foreign key would reject. |
| 09 | Stops fact extraction on atom and imported-source pages. Atom was an upstream inconsistency; source is a policy choice, because most of this corpus is third-party documents and the extractor assumes everything is the owner's own words. |
| 19 | Records which atoms produced each concept page, so a correction can propagate upward. Production had zero such links. |
| 23 | Makes pages written by mbrain's own entity engine reviewable. 249 pages were marked unverified but only 178 could enter the review queue. |
| 30 | Keeps artifact bodies and attachment text when importing Claude conversation exports. |
| 31 | Fixes from an adversarial review of the 0.60.826.0 upgrade: a new household scan now hides quarantined pages, and a second purge path (concept rebuild) sits behind the same no-deletion gate as patch 28. |
| 32 | Test-suite regressions found by running the full unit suite on clean upstream and on the patched tree with the same runner, and comparing failure by failure. |

## Upgrading with patches

Upgrades are done by checking out a validated release and re-applying the patch set, never by `git pull` into the patched tree. Before each engine switch, old and new run in parallel on the same frozen database dump. 0.51 against 0.60: long-question `think` 0.69 and 0.67, equal within noise. 0.60.26 against 0.60.826 (10 December 2026): `think` 0.67 and 0.65, short-question search nDCG@5 0.86 on both. A full rollback set (tag, patch files, database dump) is kept for every upgrade.
