# Card wording for the captain (ADHD friendly)

Use this for every card, note and status card you write for the captain, including the 30 minute status cards.
The captain likes the card design, flow and charts. Change the wording only.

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
2. **Bold the key phrase.** Open every card with one bold key phrase in its first sentence. Bold one key phrase per section, so a skim finds the point. Never bold a second phrase in a section or the opening.
3. **Plain words.** Use everyday words. Say "fixed", not "remediated".
4. **Keep the open text and title clean.** No task keys, file paths, code names or pull request numbers in the open text or the title. Say what the thing does instead.
Name banned code names by kind: script and file names, commands, SQL terms, lint rule names and direction ids.
A card title is plain words, never a commit subject such as feat(scope): summary, and never a task key. Review cards included; name reviewed work by what it does.
5. **Short labels.** Question and review button labels have 6 words or fewer. Option labels have 6 words or fewer. Chart cells have 3 words or fewer. A review card title has no task key.
6. **Fold the detail.** On question, plan, note and other crew cards, the open text holds the answer, at most 3 bullets, and the options. Every other paragraph or list goes in a closed `<details>` section with a plain summary, whatever its length: long reasons, check lists, evidence, file paths, validation specs and scenario rows included. Consent and question cards fold commit ids, branch names and pull request steps. Search the open text for task keys once more before sending; question cards still break rule 4 most often.
7. **Show checks as one line.** The open text says how many checks passed. Example: "12 of 12 checks passed." Name every failed or skipped check in the open text. Put the full list in a closed fold with a plain summary. The app's own Checked heading may stay.
8. **Lead with the answer.** The first sentence is the one thing the captain must know. Use at most 3 short bullets after it.
9. **Cap the open words.** Question, consent, proof-gap, plan, note and status cards, and every other crew card that is not a merge card: 100 words or fewer. A card over the cap is not sent until its excess is in a closed fold. Merge cards: 120 or fewer. Count only words you write. The app's drawn parts do not count. Never drop an option, cost or failed check to meet it. The 30 minute status card is exempt from the word cap only. It keeps the 3-bullet cap; all other lines go in a closed fold.

## Shapes

Finished-work cards keep the four headings the app requires: Why, What changed, Before, After.
Under each heading, write one to three short sentences. Each Before and After line is one sentence of 12 words or fewer.
Under After, add the one checks line. Fold the rest of the checks.
Folded sections may keep the long form, task keys and paths.

Shorten each label and cell to the limits above.
Say what an option gets and gives up in a few words.
Move the reasoning into a fold.

Status cards and notes follow the same rules, including the 3-bullet cap.
Say the one state first.
List at most 3 short bullets.
Fold the rest.

## Example

Long, 31 words:
"On the Planning page, a mouse click on the dock's agent switch did nothing, so a line meant for another agent went to the planning agent without the page's actions."

Short, 15 words:
"**Clicking an agent in the dock did nothing.** Your next line went to the wrong agent."

Merge card, short, 13 words:
"**Storage shows new free space after each scan.** No restart is needed now."

First mate note, short, 17 words:
"**Three tasks wait on your answers.** Two are blocked by a sign-in you have not given yet."

## Before you send

Count the words of each open sentence. Split any over 12 words.
Count the open words against rule 9. Move any excess into a closed fold.
Search the open text for task keys, paths, pull request numbers, commit ids, branch names and banned code names.
Check the title is plain words, not a commit subject.
Check each section has one bold phrase and each label has 6 words or fewer.
Confirm every part the app requires is still there.
