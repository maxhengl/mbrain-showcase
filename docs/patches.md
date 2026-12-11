# The 32 patches

mbrain runs gbrain 0.60.826.0 plus 32 small patches of my own. gbrain is MIT licensed. The patches live in my private repo and get put back on top after every gbrain update. When mbrain starts, a small script checks that every patch is still there, because an update that quietly drops one would bring the old bug back without anyone noticing.

Every patch fixes something we actually saw go wrong. Most come with a test, and we checked that the test fails when the fix is switched off.

## Answers

| # | What it fixes |
|---|---|
| 01 | Gets the answer back when the model thinks out loud before writing it and a stray bracket confuses the parser. |
| 02 | Keeps live answers short. They used to take 4 to 8 minutes. Citations stay, because being able to trace an answer is the one thing I won't trade for speed. Saved summary pages still get the long version. |
| 03 | Lets me set how much of each page goes into the answer prompt. |
| 04 | Stops the model making up a confidence score. gbrain's prompt had an example `(w=0.4)`, and answers copied it onto claims with no source, while the same run said there were zero stored scores. |
| 05 | Flags citations to pages that don't exist. gbrain never checked. |
| 06 | If a question names a specific date, file or number that isn't in what was found, the first sentence of the answer has to say so, instead of telling a story from a nearby page and only admitting it at the bottom. |
| 08 | Reads the whole page when the question wants depth or the top result is empty. Capped at 3 pages and 32,000 characters, and it always says when it cut something. |
| 10 | Makes "no record exists" only cover what was actually found, so a missed search doesn't turn into a claim about the whole brain. In a blind test over 180 answers, the too-broad wording went from 19/27 to 6/36. |
| 26 | Fixes citations that drop the `brain/` at the start of a page that really was found. That happened in 10.5% of citations on one version vs 4.5% on the one before, same model, same day. |

## Search

| # | What it fixes |
|---|---|
| 11 | Searches the question and also its four rarest words, mixes both lists and prints the short version under the answer. In August, on the 17 long test questions it was built on (3 runs each), answers citing the right page went from 0.14 to 0.61. Re-tested in December: about 0.6 on those 17 and about 0.8 on 25 fresh, more specific ones. gbrain doesn't do this, so it's a deliberate change and marked as one. |
| 12 | The German fix for 11: nouns (capital letter mid-sentence) win over pure rarity, which works backwards for German in a mostly English brain. |
| 13 | Guesses which page the question is about, so the link search actually runs. Link hits per answer went from 0 to 207-259. |
| 14 | Applies the search exclusions to the link and timeline searches too. 435 of 2,138 pages it walked through (20.3%) were in areas that should have been excluded. |
| 15 | Shows the model the page the link search really started from. Patch 13 had been sending it the word `undefined` on 17 of 34 test questions. |
| 25 | Updates a gbrain test so it still holds with the extra search from patch 11. |
| 29 | Fixes links written the old short way (`concepts/x`) so they find the current page (`brain/concepts/x`). One rebuild had quietly dropped 532 linked page pairs. |

## Safety, privacy and prompt injection

| # | What it fixes |
|---|---|
| 16 | Notices when a page is moved into quarantine. The quarantine field is left out of the change check on purpose, which also made it invisible when it was added: sync said success and the page stayed searchable. |
| 17 | Makes page lists and link searches respect quarantine too, not just normal search. |
| 18 | Makes fact extraction respect quarantine. Quarantined text had been reaching the model. We proved it with a test marker before fixing it. |
| 20 | Applies the protected-facts filter inside the answer engine, which three code paths skipped. |
| 21 | Hides timeline entries from deleted pages. Every similar query already did; this one didn't. |
| 22 | Stops a page from breaking out of its slot in the prompt. A page could close its own `<page>` tag and fake a second page. Three filters that looked for bad patterns were all beaten first, the last one by special Unicode letters that turn into a real closing tag after normalisation. So the fix escapes the text by structure instead of hunting for patterns. |
| 24 | Marks conversation transcripts as `sensitivity: personal` when they're created. A label added afterwards got wiped on the next import. |
| 27 | Stores gbrain's keys in the macOS Keychain. Keys go in through stdin, never the command line, and it refuses to run if a plain-text key file exists. |
| 28 | Makes the nightly cleanup step opt-in. It would have permanently deleted 1,199+ soft-deleted pages the first time it ran on its own. |
| 31 | Fixes from a hard review of the December update: a new household scan now hides quarantined pages, and a second cleanup path sits behind the same no-delete switch as patch 28. |

## Data and review

| # | What it fixes |
|---|---|
| 07 | Checks that a row exists before inserting something that points at it, instead of crashing. |
| 09 | Stops fact extraction on small fact pages and imported sources. The first was a gbrain inconsistency. The second is my choice: most of my brain is other people's documents, and the extractor assumes everything is my own words. |
| 19 | Records which small fact pages a summary page was built from, so a correction can travel upward. Before, there were zero of these links. |
| 23 | Makes pages from mbrain's own page builder reviewable. 249 pages were marked unverified but only 178 could actually get into the review list. |
| 30 | Keeps attachments and artifact text when importing Claude conversation exports. |
| 32 | Fixes test failures found by running gbrain's full test suite on the clean version and on my patched one, with the same setup, and comparing them one by one. |

## Updating gbrain

I update by checking out a tested release and putting the patches back on top, never by pulling into the patched code. Before every switch, the old and new version run side by side on the same frozen copy of the database. 0.51 vs 0.60: long-question answers scored 0.69 and 0.67, the same within noise. 0.60.26 vs 0.60.826 (10 December 2026): 0.67 and 0.65, and short-question search 0.86 on both. There's a full way back for every update: a git tag, the patch files and a database backup.
