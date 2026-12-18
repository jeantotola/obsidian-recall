# Recall manual

How to use Recall day to day, and every setting. The [README](../README.md) explains what Recall is, how it is built and how to install it; [design.md](design.md) has the full rules, and [scheduling.md](scheduling.md) the scheduling algorithms.

## Commands

| Command | When | What it does |
| --- | --- | --- |
| `/integrate [n \| file]` | After studying | Plans where the inbox blocks go, then moves them into your pages with one diff and one commit per block (or, with [agent review](#agent-review), one commit per block the judges clear). With the quiz on, it ends with one question: which concepts go into review. |
| `/quiz` | Every day, with the quiz on | Asks about the concepts that are due. Answer in your own words. `/config` sets how many questions a day. |
| `/promote [page or topic]` | When you have time, with the quiz on | Adds concepts from notes you already have to the quiz, such as what you wrote before Recall. |
| `/maintenance` | Now and then, whenever the wiki changed | Adds to the index the concepts it doesn't have yet, from new pages and from pages you edited, and asks which of them go into the quiz. Then checks that your pages match the index, and reports what needs fixing. |
| `/setup` | Once | Configures the vault. `/maintenance` then indexes the pages you already have. |
| `/config [change]` | When your pace changes | Shows or changes whether the quiz is on, how many concepts you get per day, and whether `/integrate` is reviewed by you or by judge agents. You can also just ask for it in the conversation. |

Commands work by their short name when nothing else uses it; otherwise type `/recall:quiz` and so on. When you open a new session in the vault, Recall tells you which of them today calls for ([Welcome message](#welcome-message)).

### A day with Recall

1. **Study and write.** Add blocks at the end of `inbox.md`, each starting with a `##` heading of a few words. A date in the heading is fine. To ask something of `/integrate` about a passage, leave a [note](#notes-for-integrate) inside the block.
2. **Run `/integrate`.** It goes in three steps, and each one waits for your answer:
   - **The plan.** Claude groups the blocks by subject and shows where each group goes: an existing page, a new page or sections of one page. Inside a group, blocks follow a didactic order. Answer `ok` or adjust it.
   - **One diff per block.** Claude adds the block at its place in the plan, without rewriting what's already there, and shows you the git diff. Groups run from the newest to the oldest. Approve, ask for a change, skip the block (it stays in the inbox) or stop.
   - **What goes into the quiz.** A final list of the concepts it touched, each with a suggestion: review it, or just keep it on record. Answer `ok` or adjust.

   [The design](design.md#integrate) has the details.
3. **Tomorrow, run `/quiz`.** One question per due concept, asked from its page. When you miss something, Claude notes the idea you missed. It comes back at the end of the session and in that concept's next questions, until you get it right at least 3 days later.

`/integrate 3` processes only the three newest blocks; `/integrate path/to/old-diary.md` integrates another file block by block, the same way.

### Without the quiz

With `quiz` set to false (`/setup` asks; `/config` changes it), Recall keeps the inbox, the index and your pages in order and asks you nothing. `/integrate` and `/maintenance` skip their lists of concepts for the quiz, `/quiz` and `/promote` only say that the quiz is off, and the welcome message shows only the `/integrate` and `/maintenance` lines. The schedule stays as it was, and turning the quiz back on resumes it.

The quiz also tests your notes, and part of what it finds needs only a reading of the page: a page too thin to ask about one of its concepts, or a concept defined on the page of another subject. `/maintenance` checks both, with the quiz on or off. What only your answers can show, a concept you keep failing or an idea you keep missing, doesn't exist without the quiz.

### Agent review

By default you approve every diff. With `integrate_review` set to `agent` (ask `/config`), `/integrate` still asks you to approve the plan, and then commits each block without showing you its diff, once the block passes two kinds of check:

- **The script's checks**, which cost nothing: the index warnings, links that don't resolve or point to a heading that doesn't exist, and existing text that was rewritten or removed on a page the plan doesn't name.
- **Judge agents that only read.** `diff-judge` (Haiku, always) checks that your wording was kept and that any idea or fact of the model's own is in a callout, that the block landed where the plan says, that an error in your text was corrected only as the plan says, and that every rewrite or move is in the plan. `concept-judge` (Sonnet, only when the block adds a heading or an index concept) checks that each new concept sits on the page that owns it, isn't a duplicate, and is in the index. They return a verdict and never text; Claude reads it, revises once if it agrees, and the judges don't look again.

The manual mode is the default. The first time you run `/integrate`, it asks once whether to keep it, and your answer is saved. After that, while you stay manual, it reminds you now and then that the automatic mode exists: at the end of a run, once you have approved at least 10 blocks and 14 days have passed since your last answer. Answer "not now" and the next reminder waits twice as long (14, 28, then 41 days at most). Switch any time with `/config`.

A block that doesn't pass is set aside with the reason, the other blocks go on, and at the end you choose to look at the set-aside blocks now, with the usual diff, or later: they stay in the inbox, and the welcome message counts them. The final list of concepts for the quiz is still yours. Each commit message lists the verdicts, so `git log` is the audit and `git revert` undoes.

### Welcome message

A new session in the vault starts with a short status, shown directly by a `SessionStart` hook, so it costs no tokens:

```text
Recall: today 22 questions: 15 reviews, 7 new concepts
  /quiz        take today's quiz
  /integrate   2 blocks in the inbox: MLflow, Bayes nets
  /maintenance 6 pages changed since the last check (12 days ago)
```

It shows only what matters: what is left if you stopped mid-quiz, the score once the quiz is done, the next quiz when there is nothing to ask, and an interrupted session as the first line. An empty inbox drops the `/integrate` line. Questions you postponed are counted in the `/maintenance` line, but don't bring it up. That line appears only when the command is worth running: with 5 or more pages changed since their last check or not in the index yet, with any such page 14 days after the last check, with any such page when a page has a `{CLAUDE: ...}` note for `/maintenance`, or with an idea you keep missing or a leech. A changed page isn't a problem, only a reason to check. Pages not in the index are counted apart, as in `2 pages not in the index`. The message is in Portuguese when `language` contains "portugu" or starts with "pt", and in English otherwise. With the quiz off, it shows only the `/integrate` and `/maintenance` lines, and nothing when neither applies. It only reads the vault's files: it doesn't run git or write anything. Outside a vault with Recall set up, it prints nothing.

### Inbox format

```markdown
## 2026-10-27 — Eigenvalues of triangular matrices
The eigenvalues of a triangular matrix are its diagonal entries,
because det(A - λI) is the product of the (a_ii - λ).

## Bayes nets
A Bayes net is a directed acyclic graph of conditional dependencies.
```

A `#` or `##` heading opens a block, and deeper headings stay inside it. A `#` with no text of its own is only a title for the blocks under it: `/integrate` takes it as a hint and may propose removing it once they are gone. Text before any heading isn't integrated, and Recall tells you so. The heading level is configurable, and headings inside code blocks don't count. Recall never checks or indexes the inbox, so it can grow as large as you like.

#### The header

`/setup` writes a short header at the top of a new inbox, after the properties if the file has any: a folded callout that opens on an example of blocks and a note. In English:

```markdown
> [!info]- How to use this inbox
> ```markdown
> # Theme
> ## First subject
> Your text. {CLAUDE: a note for /integrate}
>
> ## Second subject
> More text.
> ```
> The note in braces is for /integrate and never goes into the page.
```

It is in Portuguese when `language` contains "portugu" or starts with "pt". The `##` follows `inbox_heading_level`, and with level 1 the example has no theme. The header is not text of yours: Recall doesn't report it as text outside blocks, doesn't take its example for blocks, and doesn't count the note in it. The 0.29.0 header, plain lines and a rule, is still recognized. The `inbox_header` setting records what you decided:

- `on`: `/setup` wrote the header. If it is gone, `/integrate` asks once whether to put it back. Deleting it on purpose and answering no turns the setting `off`.
- `off`: `/integrate` never asks, and the inbox is not touched.
- `unset` (the default of a vault set up before 0.29.0, or one whose inbox already existed): `/integrate` asks once, shows the header and writes it on a yes, as its own commit, `integrate: inbox header`.

`/config` turns it on or off. `srs.py inbox header` writes it into a session; it does nothing when the header is already there.

#### Notes for /integrate

A `{CLAUDE: ...}` inside a block is an instruction or a question for `/integrate`, in your own words, about the passage where it sits: "only the index", "keep this apart from the block above", "is this the same as X?". A note that should cover every block says so in its text.

- It shows up in the plan, under its group, with what will be done about it, and the plan ends with how many notes it covers. A doubt about a note is asked in the plan, and the plan is saved with `srs.py plan save` also in manual review, so the end of the run can read it again.
- A note is a request, not an approval: the plan still needs your ok, and a note that asks for a correction of your text only authorizes the exact change the plan shows.
- It never goes into a page. The guard denies a write to a page that carries one, and only the inbox and the rules files (`CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`) may hold the text.
- Don't delete it from the inbox during the run: that would change the id of its block. It leaves with the block, in the same commit.
- The block list of `/integrate` and `srs.py inbox list` count the notes of each block.

### Notes for /maintenance

A `{CLAUDE: ...}` can also go into a page, written in Obsidian, for the next `/maintenance`: something to keep in mind about the passage where it sits. For example, on a page whose two topics will one day need pages of their own, `{CLAUDE: when these two parts leave, keep the story of the page whole}`.

- Writing it changes the page, so the welcome message suggests `/maintenance` from that one page on, as one more page changed since the last check.
- There is no extra step and no extra approval. The model reads the page in full and takes the note into account in what the report proposes for that page, saying how. When nothing in the report touches the page, one line (N1, N2…) says what the note asks for and suggests removing it, keeping it for a later run, or turning it into an invisible `%% ... %%` comment next to the passage. You answer it with the rest of the report.
- The note leaves the page in the fix it shaped, or as you answered; without an answer it stays until the next `/maintenance`. A page with a note isn't sealed: `srs.py verify` refuses it until the note is gone.
- `/integrate` takes the note into account when a block goes into that page, says so in the plan, and leaves the note where it is. `/promote` waits for `/maintenance` on that page, and `/quiz` never asks about a note.
- The guard lets a write keep a note the page already has, and still denies one the page doesn't have, such as a note copied from the inbox.

### What gets committed

| Commit message | Made by |
| --- | --- |
| `vault: manual edits` | Any command, first, if you changed files in Obsidian since the last commit |
| `integrate: <block title>` | `/integrate`, after your approval of each block; with agent review, after the judges clear it, and the message body lists their verdicts |
| `integrate: corrections` | `/integrate`, for the corrections you approved in the plan or at the end |
| `integrate: queue N concepts` | `/integrate`, after the review question |
| `quiz: 17/20` | `/quiz`, at the end, with the typos you approved; other corrections get a commit of their own |
| `promote: N concepts` | `/promote` |
| `maintenance: N pages verified` | `/maintenance` (with `, M stale seals removed` when it removed seals and `, K seals completed` when it completed seals from before 0.26.0; with nothing to change it makes no commit) |
| `maintenance: index N pages` | `/maintenance`, after you approve each batch of new or edited pages (with `, folder map`, `, fix index links` or `, queue M concepts` when it holds them) |
| `setup: initialize Recall` | `/setup` |
| `config: new_per_day 5 -> 10` | `/config`, when a value changes |

Undo the last operation with `git revert HEAD`: content, index and schedule go back together.

If a session closes in the middle of a command, the next command shows what was left uncommitted and asks whether to keep or discard it. Discarding only touches the files Claude edited, and removes folders that end up empty after deleting files created in the session.

Files you edit in Obsidian while a session is open stay out of its diff and commit, and go in the next `vault: manual edits`. `srs.py adopt "<path>"` (or `--all`) adds them to the session. `/maintenance` does it on its own and says so, then reads your changes in the diff and looks for errors in them.

### New pages and /maintenance

You can create, edit, rename and move pages in Obsidian as you like. The next `/maintenance` brings the index and the folder map up to date before it audits anything, with one diff to approve:

- **New pages** get their entries from a Haiku agent, 20 pages per round. While there are more, it asks whether to index the next batch, go on to the audit or stop, so a large vault can be indexed over several days.
- **Edited pages** get the concepts they now explain and no page in the index has. The model of the session reads them, and pages over the size limit are included.
- **Renamed and moved pages** keep their entry: the script matches an entry that lost its page with the page that has the same text or the same file name, and only the link changes. Until that is settled, the page isn't indexed as new.
- **Pages with nothing to index** (a to-do list, a log) are left out until they change. To leave one out for good, add it to `exclude`.
- **New folders** get a row in the [folder map](#the-folder-map).

With the quiz on, the diff comes with the list of the concepts new in the index, with a suggestion for each group: review, or index only. One answer approves the diff and picks what enters the quiz; say none, and they stay in the index, where `/promote` finds them. The same list follows any later fix that adds a concept to the index. A concept that was already in the index isn't asked about: `/promote` is for those.

Answer `ok`, ask for a change, `skip` (the audit runs with the index as it was) or `stop`. When there is nothing to bring up to date, `/maintenance` goes straight to the audit.

### Fixing what /maintenance finds

The report gives each item an ID (Q for questions you postponed before, E for errors, F for failures, D for the script's checks, T, M and R for the auditor's notes, N for your [notes in pages](#notes-for-maintenance), G for gaps, L for leeches), so you can answer "F1 ok, E2 no, M1 later". The auditor's findings are leads: the model opens the page, and looks in the index's git history for concepts you removed, before showing you anything. What you answer decides the seal:

- **Corrected:** the page is sealed without another audit.
- **No**, to a failure: the page is sealed as it is, so the same question doesn't come back while the page stays as it is.
- **Later:** the page waits without a seal, and the question is shown again in the next run, without another audit, until the page changes.

Each batch of 20 pages is decided before the next one is audited, and you choose whether to go on. Before closing, it lists what was done, declined, postponed and left open. The script's tools behind the fixes:

| Command | What it does |
| --- | --- |
| `srs.py show "<Concept>" ...` | Where the concept is in the index, or when it was removed from it, and whether it is in the quiz, with its interval, lapses and gap: what removing it would lose |
| `srs.py merge "<duplicate>" "<owner>"` | Folds a scheduled duplicate into the concept that keeps it: an owner outside the quiz takes over the history, log included; a scheduled owner keeps its own |
| `srs.py remove "<Concept>" ...` | Takes concepts out of the quiz, all or none; they stay in the index |
| `srs.py verify "<page>" ...` | Seals pages with nothing pending; refuses a page that still has a `{CLAUDE: ...}` note |
| `srs.py reseal "<page>" ...` | Keeps the seal of pages the session only corrected; run before the commit |
| `srs.py open "<page>" "<question>"` | Keeps a question you postponed; `--close` drops it |
| `srs.py flag "<page>" --misplaced "<Concept>" --to "<where it belongs>"` | Flags a concept defined on the wrong page |
| `srs.py audit-batch ["<page>" ...]` | The next batch to audit, or the batch for the pages given |
| `srs.py index-batch` | Index entries without their page, and the next pages to index |
| `srs.py index-skip "<page>" ...` | Records pages with nothing to index, so they stay out of the batch until they change |
| `srs.py prune-seals` | Moves the seals of renamed pages; removes the seals and flags left by deleted or excluded pages, the flags of concepts that left the index and the open questions of pages that changed; completes the seals from before 0.26.0 with the hash of their sealed text |

Flags only show up in the `/maintenance` report and change nothing else. Each stays until its page is fixed and unflagged.

A seal doesn't mind changes a reader doesn't see (link targets behind a shown text, `%% comments %%`, spacing), and a renamed page keeps it. When a sealed page changes, the auditor gets the lines that changed since the seal and judges only those; with half the words changed or more, it audits the whole page.

### Errors in your pages

`/integrate`, `/maintenance` and `/promote` look for errors in the pages they read, and `/quiz`, to keep its pace, only takes note of the ones it happens to see. The model points out what is wrong, with the text it would put instead. You decide, and nothing you were doing stops for it: in `/integrate` corrections are items of the plan, in `/quiz` they wait for the end, in `/maintenance` they are in the report. A Haiku agent never proposes a correction, and a session on Haiku doesn't look for errors.

- **Wrong:** it is corrected everywhere it appears, index included.
- **Ambiguous:** a few words that you approve settle it.
- **Incomplete:** when what is missing misleads, or leaves nothing to ask in the quiz, a callout asks without answering. You resolve it when you study the subject; `/integrate` brings it up when a block answers it, and nothing else does.

  ```text
  > [!question] Incomplete
  > Do two processes share the offset after a fork?
  ```

- **Left as it is:** an exception, asked on its own after a "no", that leaves a comment next to the passage, hidden in reading view, so it isn't raised again: `%% checked: deliberate simplification %%`.
- **Not now:** it comes back as each command says.

When an error touches the idea a quiz question would ask about, or only shows up with your answer, nothing is recorded and the concept comes back tomorrow. Typos are one item; in the quiz, they go in the same commit as the score.

### Suggestions during /quiz

Claude Code can suggest your next reply in the input line, and during a quiz that suggestion can show the answer. So `/quiz` turns suggestions off in this vault by setting `promptSuggestionEnabled` to false in the vault's `.claude/settings.local.json`, and leaves it off. Recall never commits this file. Other projects keep their own setting.

- Claude Code reads this setting only when it starts. The first time, `/quiz` tells you that suggestions stay on in the current session: turn them off in `/config` (for every project), or restart Claude Code in the vault. From the next session on they are off.
- To have suggestions back in the vault, remove the key from that file.
- If `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION` is set to true, it overrides this setting, and `/quiz` tells you to turn it off where it is defined.

## The index

```markdown
## [[Eigendecomposition]]
- Eigenvectors
- Eigenvalues
- Reversibility (calculus) — integral and derivative as inverses
```

- One section per page, linked the way Obsidian links it.
- One concept per line. A short description (60 characters by default) only when the name alone is ambiguous.
- A page lists only the concepts it explains. Each concept has one owner page, and names are unique across the index.
- Concepts are glossary-sized: "Eigenvectors", not "Linear algebra".

## The folder map

With `new_page_placement` set to `folders`, `/integrate` picks a folder for each new page. Folder names alone often leave it guessing, so `/maintenance` drafts `folders.md`, a map of what each top-level folder takes:

```markdown
| Folder | What goes in | What doesn't, and where it goes |
| --- | --- | --- |
| Computer Science | How computing works: algorithms, data structures, networks | Tools and operations (Systems Engineering) |
| Systems Engineering | Building and running software: environments, containers, cloud | How the technology works inside (Computer Science) |

## Tie-breaks

- Computer Science or Systems Engineering? How it works, or how to use it.

## New folders

- New top-level folder: only when at least 3 pages that fit no folder are expected.
```

- One row per top-level folder, its name exactly as on disk in the first column. `/maintenance` reports rows without a folder.
- The map is yours: edit the scopes, the tie-breaks and the rules for new folders, including the 3-page minimum, whenever you like. `/integrate` reads the current file each time.
- When `/integrate` creates a top-level folder, it adds the folder's row to the map in the same diff.
- `/maintenance` drafts the rows that are missing, and renames a row whose folder was renamed, in the same diff as the index.

## Scheduling

Answers are pass or fail, plus retry when you turn it on (below). Each concept in the schedule has one date, the day from which it is due, and the script computes every date. Two algorithms are built in. `/setup` asks which one to use, and you can switch later in `.srs/config.json`.

| | `anki` (default) | `thirds` |
| --- | --- | --- |
| What it is | Anki's classic scheduler (SM-2) with Anki's default options | Recall's own rules |
| Pass in review | Interval × the concept's ease, 2.5 to start | Interval × 2.5 |
| Fail in review (a lapse) | Ease − 0.2, never below 1.3. After the next pass the interval restarts at 1 day | After the next pass the interval is a third of what it was |
| Another fail while relearning | Back the next day, no extra penalty | A third of that third, down to 1 day |
| Spread of intervals | Anki's fuzz: about ±1 day at 3 days, ±3 at 20, ±7 at 100 | ±5% and at least ±1 day, from 3 days on |
| Leech | 8 lapses | 10 lapses, counting fails while relearning |

Both share the rest:

- A new concept graduates on its first pass and comes back the next day; a fail brings it back the next day too.
- With no lapses, both give about 1, 3, 8, 20, 50, 125 and 313 days.
- A late review counts half the delay: a 10-day interval answered 10 days late grows from 15 days instead of 10.
- A failed concept comes back the next day. The same-day repeat in `/quiz` is practice and isn't recorded.
- A fail also records the idea you missed, called a gap. The concept's next questions test that idea until you pass it at least 3 days after the previous answer, and then the gap disappears. Gaps change what is asked, never the dates. `/maintenance` lists the ones that won't close.
- Retry, off by default (`/config` turns it on): after a wrong answer to an open question, `/quiz` says only that it is wrong and lets you try once more, without hints. Right on that try is a retry: no lapse and no step toward a leech, the interval stays the same (or drops to the days you set, `scheduling.retry.interval`), and the gap opens as on a fail. A wrong answer to a closed question, one whose few possible answers make "wrong" point to the other, is a fail. Retries don't count as passes in the score or in `srs.py stats`.
- A contested verdict is corrected with `srs.py amend "<Concept>" pass|fail|retry`, on the same study day only. The concept goes back to how it was before the answer and the answer is applied again with the new result; the next day, the answer is final.
- New content for a concept in review, or a correction of its core idea, brings it back the next day with a question on the new part, again after 40% of its interval, and then when the interval is over: on days 0, 4 and 10 for a 10-day interval. The first two passes keep the interval; the third question is a normal review. A fail is a normal lapse. Intervals of 1 to 3 days skip the middle question.
- A concept whose page turns out to have an error is put off to the next day without an answer (`srs.py defer`, or `srs.py amend "<Concept>" void` when it was already answered).
- Up to 20 concepts a day: learning, relearning and updated concepts first, then reviews (most overdue first), then new concepts, at most 5 a day and only if there is room: those from `/integrate` first, then those from `/maintenance` and `/promote`, in the order they were queued.
- A new concept waits until the next day. The study day starts at 4 a.m., so a late-night session counts as the same day.
- A new concept also waits while the concept on the line just above or below it in the index is in the day's list, so concepts written side by side don't start, and stay, on the same days. Its slot goes to the next new concept.
- Fuzz comes from the concept name and the day, so the same answers always give the same dates.

**Which one?** `anki` is the familiar baseline. With only pass and fail, though, an Anki ease can only go down, so a concept that lapsed a few times grows slowly for good: Anki's "ease hell". `thirds` has no ease. A lapse costs part of the interval once, and the concept then grows at the normal pace again.

**Make it yours.** Every number above is a parameter in `.srs/config.json` (see [Configuration](#configuration)); changes apply from the next answer. [scheduling.md](scheduling.md) has the exact formulas and shows how to add an algorithm of your own.

To check retention, run `python3 <plugin folder>/scripts/srs.py stats` in the vault. It splits the reviews of the last 30 days into young (interval under 21 days) and mature (21 days or more), each with its count, plus the combined rate; a group with fewer than 30 reviews shows "not enough data". Calibrate on mature retention once it has enough reviews, and on young retention until then. Aim for 85 to 90%. If you are far from it, adjust `interval_modifier` (anki) or `multiplier` (thirds).

## Configuration

`/setup` writes `.srs/config.json` in your vault. Use `/config`, or just ask, to change `quiz`, `scheduling.daily_limit`, `scheduling.new_per_day`, `scheduling.retry`, `integrate_review` and `inbox_header`; edit the file by hand for the rest.

| Key | Default | Meaning |
| --- | --- | --- |
| `language` | asked by `/setup` | Language Claude talks to you in |
| `concept_language` | `English` | Language of concept names and index descriptions |
| `paths.inbox` | `inbox.md` | Inbox page |
| `paths.index` | `index.md` | Index page |
| `paths.new_pages` | `wiki` | Fallback folder for new pages: where they go with `flat`, or when the vault has no thematic folders |
| `paths.folder_map` | `folders.md` | Folder map: what each top-level folder takes, used by `/integrate` with `folders` |
| `new_page_placement` | `folders` | `folders`: `/integrate` puts a new page in the existing folder whose topic fits best, or proposes a new folder in the vault's naming style. `flat`: every new page goes in `paths.new_pages` |
| `inbox_heading_level` | `2` | Headings of this level or higher open an inbox block |
| `inbox_header` | `unset` | The short header at the top of the inbox ([The header](#the-header)): `on`, `off`, or `unset` until `/integrate` asks. `/setup` sets `on` in an inbox it creates |
| `quiz` | `true` | The daily quiz. `false`: `/quiz` and `/promote` don't run and `/integrate` and `/maintenance` queue nothing; the schedule is kept as it was |
| `integrate_review_prompt` | see below | The one-time question and the reminders while `integrate_review` is `human`. `first_days` (`14`): wait after an answer; `max_days` (`41`): the longest wait, since each "not now" doubles it; `min_commits` (`10`): blocks approved since the last answer before a reminder. `asked`, `asked_head` and `wait_days` are kept by `srs.py config`: don't edit them |
| `integrate_review` | `human` | `human`: you approve each diff of `/integrate`. `agent`: you approve the plan, then the script's checks and the judge agents decide each block, and you supervise only the blocks they send back |
| `exclude` | `[]` | Patterns to ignore: `folder/`, `*.excalidraw.md`, `Daily/*.md` |
| `scheduling.algorithm` | `anki` | `anki` or `thirds` |
| `scheduling.daily_limit` | `20` | Concepts per day, reviews and new concepts together |
| `scheduling.new_per_day` | `5` | New concepts per day, in the slots reviews leave free. None enter on a day when due reviews exceed the daily limit |
| `scheduling.retry` | `{"enabled": false, "interval": "same"}` | A second try after a wrong answer to an open question (see [Scheduling](#scheduling)). `interval`: `"same"` keeps the interval after a retry; a number of days sets it, never above the current interval |
| `scheduling.day_starts_at` | `4` | Hour the study day starts |
| `scheduling.mature_interval` | `21` | Days of interval from which `srs.py stats` counts a review as mature |
| `scheduling.anki` | Anki's defaults | Parameters of `anki`, below |
| `scheduling.thirds` | Recall's defaults | Parameters of `thirds`, below |
| `limits.page_max_chars` | `6000` | Page size checked by `/maintenance` |
| `limits.description_max_chars` | `60` | Length of index descriptions |
| `limits.maintenance_batch` | `20` | Pages audited per `/maintenance` |
| `limits.setup_batch` | `20` | Pages indexed per round of `/maintenance` (the name comes from when `/setup` did it) |

Parameters of `anki`, under `scheduling.anki`. The defaults are Anki's own.

| Key | Default | Meaning |
| --- | --- | --- |
| `graduating_interval` | `1` | Days until the review after a new concept's first pass |
| `starting_ease` | `2.5` | Ease a concept starts with: what a pass multiplies the interval by |
| `ease_penalty` | `0.2` | Ease lost on each lapse. `0` keeps every concept at the starting ease |
| `minimum_ease` | `1.3` | Floor for the ease |
| `interval_modifier` | `1.0` | Scales every passing interval: below 1 for more reviews, above 1 for fewer |
| `hard_interval` | `1.2` | Anki's Hard multiplier. With pass and fail only, it just sets the minimum growth of a pass |
| `new_interval` | `0.0` | Share of the interval kept after a lapse (Anki's "New interval") |
| `minimum_interval` | `1` | Days, the floor for the interval after a lapse |
| `maximum_interval` | `36500` | Days |
| `fuzz` | `true` | Anki's spread of intervals |
| `leech_threshold` | `8` | Lapses that flag a leech |

Parameters of `thirds`, under `scheduling.thirds`:

| Key | Default | Meaning |
| --- | --- | --- |
| `multiplier` | `2.5` | Interval growth on a pass |
| `lapse_divisor` | `3` | Interval cut on a lapse, and again on each fail while relearning |
| `min_interval` | `1` | Days, the floor for any cut |
| `fuzz` | `0.05` | Spread of intervals, either way, and at least 1 day; `0` turns it off |
| `fuzz_min_interval` | `3` | Days; shorter intervals are never spread |
| `leech_threshold` | `10` | Lapses that flag a leech |

The quiz rules live in `.srs/quiz-rules.md`, as plain text you can edit. Recall always ignores the inbox, the index, the folder map, `CLAUDE.md` files and hidden folders such as `.obsidian/`, `.trash/`, `.claude/` and `.srs/`.

## Files in your vault

```text
your-vault/
├── inbox.md
├── index.md
├── folders.md            folder map
├── wiki/                 new pages
├── ...                   your pages, wherever they are
├── .gitignore            Recall adds .srs/session.json, .srs/review/ and Obsidian's workspace files
└── .srs/
    ├── config.json
    ├── quiz-rules.md
    ├── state.json        review schedule, flags and open questions
    ├── verified.json     seals
    ├── log.csv           one line per answer
    ├── review/           agent review: the plan, the judges' verdicts, blocks waiting for you (never committed)
    └── session.json      the command in progress (never committed)
```
