---
name: weekly-review
description: "Review how work went since the last review, on any day and as often as the owner likes: the numbers, outside news that matters to them, whether the last change helped, one thing to improve next, up to three outcomes for next week, and at most one change to their check-ins. Use when the owner says weekly review, review my week, how did my week go, review again, what changed since my last review, or plan next week, or when the weekly review task runs. For one day use start-day or end-day."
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

Call `voice_profile` for `learning` and `rhythm_plan` for `saved`. Read `rhythm/plan` and the last two week records with `memory_search` and `read`. Say in six lines or fewer:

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

**When suggested replies get worse:** if more than a third were changed or not used, and there were at least five, look at what the owner changed in `voice_profile`. Propose one rule that would have prevented most of it with `owner_ask`, `change` with slug `voice/rules` and the full rules as `newText`, show it with a before and after, and record the answer with `owner_answer`. Then test it with `voice_check`. This takes the place of the one change in step 5.

## Decisions, when there is something to settle

`decisions` in `review` holds what is due. Skip this when its lists are empty. Settle at most one principle and one rule in a review, one question at a time.

- **`withoutPrinciple`:** decisions that no principle explains yet. Read them, five at a time. When three or more share a reason, propose one principle in the owner's own words, such as "We protect cash before margin", and name the decisions behind it. After a yes, save it with `memory_save`: path `principles/` plus a short name, kind rule, the principle as `title`, one line `- decisions/...` for each decision in `bodyMd`, and `replaces` owner_said. After a no, save the same with `state` retired, so it is not proposed again. If they say it better, use their words. When the reasons differ, say nothing.
- **`rulesSetAside`:** rules the owner set aside three times or more since they last settled them. Say how often, and ask whether the rule should change: `owner_ask` with a `topic` that starts with `review_`, and `change` (its `path` as `slug`, its `savedText`, the `newText` those times point to, likely `reasons`), its `sourceMsgId`, and your recommendation. Then `owner_answer` with their pick, and why when it changes. Keeping the rule starts the count again.
- **`withoutReason`:** decisions saved without a reason that nobody asked about. For the first, `owner_ask` with `whyOf` and up to three likely reasons, then `owner_answer`. Never guess one.

## What may be wrong in memory, when there is something to show

`memory` in `review` holds up to three things the server found with plain rules, the ones used most in what the owner sends first. `found` is how many there are in all. Skip this when `candidates` is empty, and do not mention it.

1. The server only compares words and dates, so judge first: read the memories in `paths` with `memory_search` and `read`. Something that is no real problem, such as two items that only share a name, needs no discussion. Name those together in one line, say they look fine, and after a yes treat them as step 4 says. Otherwise they take a place in the next review too.
2. Ask about the rest one at a time: show the lines, say why it came up in one sentence, and recommend the `fix`. `keep` is the memory confirmed last, a hint and not proof of which is right.
3. Save only after an answer, with `memory_save` and `replaces` owner_said:
   - **Two values for one thing:** the right line stays in one place and goes out of the other. When both are right, write what sets them apart, such as lunch and dinner.
   - **Said twice or nearly the same:** keep one. For whole memories, save everything that still holds in the one that stays, with `replacesPath` for the other: that one is retired, not deleted.
   - **Not confirmed for 90 days and used since:** ask whether these lines still hold, all in one question.
   - **The day to look again has come:** say what they decided and why, and ask whether it still holds. Save the answer as a new decision with `replacesPath`, the reason they give now and a later day.
   - **A link to nothing:** point it to the memory that took the place, or take the link out.
   - **A draft older than 14 days:** show it and ask whether it is right, wrong or can be forgotten.
4. "It is right as it is": one `memory_save` with every path in `paths` and `replaces` owner_said, and nothing else. It then stays away for 90 days. This also confirms drafts in those memories, so show those lines first. It counts for the whole memory: when `alsoHere` names other findings in it, settle those first.

If they would rather not now, change nothing: it comes back next time. In a scheduled run where nobody answers, list them in one line each and change nothing.

## 3. "What took more of your time than it should have?"

If the record shows a repeat, offer it as the first option. Agree one thing only:

- the change, small enough to do in the next week without extra tools,
- how they will know it worked, as something you can see in the record,
- the date to look again, usually the next review.

If the last change is being adjusted, that is the one thing. Do not add a second.

## 4. "What must be true by the end of next week?"

Up to three outcomes in all. If some from an earlier review are still open for the same week, show those first and ask only whether to keep, swap or add. Offer candidates from the top of `day_plan`, which already follows the owner's own order, and news that needs a step from them. If a principle in `day_plan` decides between two candidates, recommend that one and name it. If `rhythm/about-me` says what they aim for or which work they would rather not take, use it to choose the candidates. Save each as a `commitment_set` with `owedBy` as `owner` and the end of the last working day as `dueAt`; use the chat id as `targetRef`, or `owner` when it belongs to no chat. If an open promise already covers it, keep that one and do not add a second. Move or close what is overdue, as in the start-day skill.

If they name more than three, ask which three. The rest stay in the list without being chosen.

## 5. At most one change to the check-ins

Often nothing needs to change: say so and finish. To add, move or drop a check-in, follow "When the rhythm changes" in the rhythm skill.

Make at most one such change in any 7 days, however many reviews there are; the week's record shows the last one.

## Finish

Save the plan and the week's record with `memory_save`, both in one call. When the week already has a review, add this one under its own date and time and keep the earlier one. It holds the time covered, the numbers, the decision on the last change, the new improvement, next week's outcomes, the news you told them and any change to the check-ins. If no topic brought anything they used in four weeks, ask which to swap. Read each first and keep what is there. Then call `memory_save` with `saveWhenDone` in `memories`, exactly as you got it: the next review starts there. Do this only when the review is finished. If the owner never answered, save nothing, so the next one covers this time too.

Close in under 60 words: the one improvement, the outcomes, and when the next check-in is. Then, if the learn-me skill says one is due, offer its one short choice about how they work.
