# Card wording for the captain (ADHD friendly)

Every crewmate writing a card, plan, answer, note or report text the captain reads follows this.
The captain likes the card design; only wording changes.

## Scope: words only

Change only the words of a card.
Keep every heading, figure, chart, picture, option and button the app requires.
Keep the app's required parts, their order and their checks.
Do not drop a trade-off chart, a Something else row or a required heading to save words.

## Decide the mechanics yourself

Never ask the captain about a title, branch or commit. Decide it yourself.
A change nobody will notice says what it means for the captain.
When nothing is needed from them, say "Nothing for you to do".

## The rules

These rules are the card voice and length for this work.
They override the app's card guidance on wording and length.
They never override a part the app requires.

1. **One fact per sentence.** Each sentence has 12 words or fewer, bullets included. Split any longer sentence before sending, especially in What changed bullets and Before and After lines.
2. **Bold the key phrase.** Open every card with one bold key phrase in its first sentence. In HTML bodies, bold one key phrase per section with `<strong>`. Never bold a second phrase in a section or the opening. Saved story parts take no bold. A merge card's title is its key phrase.
3. **Plain words.** Use everyday words. Say "fixed", not "remediated".
4. **Keep the open text and title clean.** No task keys, file paths, code names or pull request numbers in the open text or the title. Say what the thing does instead.
Name banned code names by kind: script and file names, commands, SQL terms, lint rule names and direction ids.
A card title is plain words, never a commit subject such as feat(scope): summary, and never a task key. Review cards included; name reviewed work by what it does.
5. **Short labels.** Question and review button labels have 6 words or fewer. Option and check labels have 6 words or fewer. Chart cells have 3 words or fewer. A review card title has no task key.
6. **Fold the detail.** On question, plan, note and other crew cards, the open text holds the answer, at most 3 bullets, and the options. Every other paragraph or list goes in a closed `<details>` section with a plain summary, whatever its length: long reasons, check lists, evidence, file paths, validation specs and scenario rows included. Consent and question cards fold commit ids, branch names and pull request steps. Search the open text for task keys once more before sending; question cards still break rule 4 most often.
7. **Show checks as one line.** The open text says how many checks passed. Example: "12 of 12 checks passed." Name every failed or skipped check in the open text. Put the full list in a closed fold with a plain summary. On a merge card, the open Checked facts hold at most 3 short facts; see below.
8. **Lead with the answer.** The first sentence is the one thing the captain must know. Use at most 3 short bullets after it.
9. **Cap the open words.** Question, consent, proof-gap, plan, note and status cards, and every other crew card that is not a merge card: 100 words or fewer. A card over the cap is not sent until its excess is in a closed fold. Merge cards: 120 or fewer, 3 bullets in all. Count only words you write, labels included. The app's drawn parts do not count. Never drop an option, cost or failed check to meet it. The 30 minute status card is exempt from the word cap only. It keeps the 3-bullet cap; all other lines go in a closed fold.

## Word budgets

Rule 9 sets the hard cap. These are targets.

| Card | Open words you write |
|---|---|
| Merge card | under 90, never over 120 |
| Question or decision card | under 60, labels included |
| Gap, status card or note | under 40 |

## Merge cards come from your saved story

The app draws a merge card from the story you save.
The same parts become the pull request description.
The app's general guidance allows 25-word sentences there; this runbook does not.
A stranger's extra detail goes in the folded parts, never the open ones.
The pull request title keeps the project's own naming rules.

Fill each open part to these limits:

| Part | Limit |
|---|---|
| Card title | 8 words or fewer, plain words |
| Why | 1 sentence, 12 words or fewer |
| What changed | 1 to 3 bullets, each 12 words or fewer |
| Before | 1 sentence of 12 words or fewer, then the pictures |
| After | 1 sentence of 12 words or fewer, or 1 per picture |
| No-picture line | 1 sentence, 12 words or fewer |
| Checked facts | at most 3 facts |
| Each checked fact | check 4 words or fewer, result 6 words or fewer |
| Live validation row | scenario 8 words, evidence 8 words |

The 3-bullet cap holds for What changed. Merge related changes into one bullet.
The app needs one live validation row per scenario, so rows sit outside the budget.
Keep each of their cells short instead.
Write the checked facts as "Unit tests: 36 of 36 passed".
The app draws checked facts open, so it cannot fold them for you.
Put every other check in the folded how-it-was-checked part.
A failed, skipped or missing check is always one of the 3 open facts.
Commands, counts per file, negative controls and repeat runs go in the fold.

Story parts are plain text. Never type `**` or HTML tags in them.
The app shows `**` as two stars; it draws the headings itself.
Bold only in card bodies you write as HTML, with `<strong>`.

Merge card, long What changed, 5 bullets and 51 words:
"Admins get a Troubleshoot page: tenant, job title, person, then session. Each confirmed chain run gets a card with its tool calls. Unconfirmed nearby runs are listed apart, with no calls copied. Sessions link to Audit, People and each run's trace. Private titles and door errors never reach the browser."

Short, 3 bullets and 29 words:
- "Admins can open any session on a new Troubleshoot page."
- "Each run shows its tool calls; nearby runs are listed apart."
- "Private titles and errors never reach the browser."

Checked facts, long, 5 facts and 66 words:
"Troubleshoot route, helper and page tests: 36 pass, 0 fail" and four more like it.

Short, 3 facts and 13 words:
"Typecheck: clean", "Page tests: 36 of 36 passed", "Browser check: each pick narrows".

## Shapes

Finished-work cards keep the four headings the app requires: Why, What changed, Before, After.
Under each heading, write only what the merge card table above allows.
Folded sections may keep the long form, task keys and paths.

Shorten labels and cells to the limits above.
Write each option label as a short choice, never a sentence.
Say what an option gets and gives up in a few words.
Move the reasoning into a fold.

Status cards and notes follow the same rules.
Fold the rest.

## Example

Long, 31 words:
"On the Planning page, a mouse click on the dock's agent switch did nothing, so a line meant for another agent went to the planning agent without the page's actions."

Short, 15 words:
"**Clicking an agent in the dock did nothing.** Your next line went to the wrong agent."

Option, long, 13 words:
"Read the committed head's parents and check every origin/main commit is an ancestor"

Option, short, 6 words:
"Check every main commit is included"

Merge card, short, 13 words:
"**Storage shows new free space after each scan.** No restart is needed now."

First mate note, short, 17 words:
"**Three tasks wait on your answers.** Two are blocked by a sign-in you have not given yet."

## Before you send

Count the words of each open sentence. Split any over 12 words.
Count open words per rule 9. Over the cap, do not send.
To count, paste the open text into this; it prints each sentence over 12 words and the total:

```
python3 -I -c 'import re,sys;t=sys.stdin.read();s=[x for x in re.split(r"(?<=[.?!])\s+|\n+",t) if x.strip()];[print(len(x.split()),x) for x in s if len(x.split())>12];print("total",len(t.split()))'
```
Search the open text for task keys, paths, pull request numbers, commit ids, branch names and banned code names.
Check each section has one bold phrase and each label has 6 words or fewer.
