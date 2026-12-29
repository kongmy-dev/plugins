---
name: weekly-review
description: "Review how work went since the last review, on any day and as often as the owner likes: the numbers, outside news that matters to them, whether the last change helped, one thing to improve next, up to three outcomes for next week, and at most one change to their check-ins or one new data table. Use when the owner says weekly review, review my week, how did my week go, review again, what changed since my last review, or plan next week, or when the weekly review task runs. For one day use start-day or end-day."
---

# Weekly review

Fifteen minutes, five steps, one improvement. The review is about how the work runs, not a verdict on the owner. The rhythm skill says where the plan and the week's record live and when a check-in changes; the second-brain skill holds the hard rules.

In a scheduled run, call `run_start` first and do what its `task` says: give step 1, ask the question in step 2, or in step 3 on the first review, and stop. When they answer in that chat, go on from there.

Use plain words, and ask one question at a time.

## The time it covers

A review covers the time since the last finished one, whether that was this morning or six weeks ago. Never refuse or put one off because of the day, or because one was just done. The usual day is only when the schedule starts it.

- In a scheduled run the `task` gives the times. Otherwise call `rhythm_plan`: `review` has `from`, `until`, the time `before` to compare with, and `saveWhenDone`. Never work them out yourself, and use the first ones you got for the whole review.
- When no review was finished before, it covers the last 7 days.
- Open with the time it covers, such as "Since your last review on Friday at 5 pm".
- **Little is new:** say so in one line, show what is still open, and ask whether to change an outcome or stop there. Skip any step with nothing to say. If they stop there, finish as below.
- **Several weeks:** cover all of it, and give the numbers per week when that makes them easier to compare.

## 1. The numbers, and the news

Read these as "Reading the record" in the rhythm skill shows, for the time this review covers and the time `before`:

- `promises`: `closed_at` gte `from` and lt `until`, so nothing is counted in two reviews.
- `day_picks`: `day` gte the day of `from` and before today. Give today's apart, as so far; the next review counts them.
- `day_plan` for what is open now.

Call `voice_profile` for `learning` and `rhythm_plan` for `saved`. Read `rhythm/plan` and the last two week records with `notes_search`. Say in six lines or fewer:

- Things picked for a day, and how many were done that day.
- Their own promises: on time, moved, late, dropped, still overdue.
- Money owed to them now, and who is latest.
- How many of the outcomes set at the last review were reached, and which are not due yet.
- Suggested replies: used as they were, used after a change, not used. This shows whether the brain is learning how they write.
- What got in the way more than once, and any schedule that did not run.

Give the number and what it was in the time before, if the record has it. If the record is thin, say so. Never fill a gap with a guess.

Then the news: look up the `News topics` in the plan, as "News to watch" in the rhythm skill says, and add at most three lines. If the plan has no topics and does not say they chose none, propose three at the end of the review, once, and save the answer either way.

If no schedule is saved, do this review anyway, then offer the rhythm skill to set one up.

## 2. "Did the last change help?"

Read the improvement from the plan and how they said they would know. Show what the numbers say, then ask: keep it, adjust it, or drop it. Settle this before anything new. On the first review there is nothing to judge, so skip it. When the change has had less than a working week, say it is too early to tell, keep it, and go to step 4: a new one now would hide whether this one works.

**When suggested replies get worse:** if more than a third were changed or not used, and there were at least five, look at what the owner changed in `voice_profile`. Propose one rule that would have prevented most of it with `voice_rules_propose`, show it with a before and after, and record the answer with `owner_answer`. Then test it with `voice_check`. This takes the place of the one change in step 5.

## 3. "What took more of your time than it should have?"

If the record shows a repeat, offer it as the first option. Agree one thing only:

- the change, small enough to do in the next week without extra tools,
- how they will know it worked, as something you can see in the record,
- the date to look again, usually the next review.

If the last change is being adjusted, that is the one thing. Do not add a second.

## 4. "What must be true by the end of next week?"

Up to three outcomes in all. If some from an earlier review are still open for the same week, show those first and ask only whether to keep, swap or add. Offer candidates from the top of `day_plan`, which already follows the owner's own order, and news that needs a step from them. If `rhythm/about-me` says what they aim for or which work they would rather not take, use it to choose the candidates. Save each as a `commitment_set` with `owedBy` as `owner` and the end of the last working day as `dueAt`; use the chat id as `targetRef`, or `owner` when it belongs to no chat. If an open promise already covers it, keep that one and do not add a second. Move or close what is overdue, as in the start-day skill.

If they name more than three, ask which three. The rest stay in the list without being chosen.

## 5. At most one change to the system

Look at both, and offer the one with the stronger evidence. Often it is neither: say so and finish.

**A check-in** to add, move or drop: follow "When the rhythm changes" in the rhythm skill.

**A list of sales**, only when `query_summary` has a `tableIdea`: the messages show that they sell over WhatsApp. Offer it as its `whatToDo` says, and never otherwise.

**A table** for something they keep writing down. Offer it only when all of these are true:

- The same kind of fact, with the same three or more details, appears in at least five entries over two weeks or more. Look through `notes_search`, a few words at a time.
- The owner has a question a list would answer, such as "which quotes are still open and for how much?"
- No table in `query_summary` holds it already. If one does, add a column there.

Then:

1. Show the table with five real entries filled in, in plain words, and ask if the columns are right. Create nothing before a yes.
2. `define_table`, private, with a `description` that says what one row is and what belongs in it: your own later runs use that line to decide what to save. Money is whole sen in a column ending in `_sen`. Dates are text such as 2026-01-05.
3. Save each entry with `record_save`, and the note's slug or the message id as `sourceRef`. Leave a detail empty when the entry does not state it.
4. Check with `records_query`: the count and two rows against their notes.
5. Add one line to each source note saying the list now lives in that table. Keep the rest of the note.
6. Tell the owner they can see and edit it in the app, under Records. New messages fill it from now on.

A table that worked for two weeks can get a `watch_set`, so rows that need the owner show up on Today. That counts as the one change for that review. Make at most one such change in any 7 days, however many reviews there are; the week's record shows the last one.

Promises, messages and suggested replies keep their fixed shape: reminders depend on it. A table sits beside them and can hold the chat id. If nobody has asked a table anything for four weeks, ask whether to stop filling it.

## Finish

Save the plan and the week's record with `capture_add`. When the week already has a review, add this one under its own date and time and keep the earlier one. It holds the time covered, the numbers, the decision on the last change, the new improvement, next week's outcomes, the news you told them and any system change. If no topic brought anything they used in four weeks, ask which to swap. Read each note first and keep what is there. Then call `capture_add` with `saveWhenDone` exactly as you got it: the next review starts there. Do this only when the review is finished. If the owner never answered, save nothing, so the next one covers this time too.

Close in under 60 words: the one improvement, the outcomes, and when the next check-in is. Then, if the learn-me skill says one is due, offer its one short choice about how they work.
