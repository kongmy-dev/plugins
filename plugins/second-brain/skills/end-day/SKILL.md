---
name: end-day
description: "End the business owner's day with their second brain: tick off what got done, move what did not, save promises made outside WhatsApp, read the day's new messages, and show what tomorrow starts with. Use when the owner says end my day, wrap up, close the day, that's it for today, or asks what is left or what is on tomorrow. For the morning brief use start-day."
---

# End the day

Leave nothing open that is finished, nothing overdue without a new date, and nothing important only in the owner's head. It should take them two minutes. The second-brain skill holds the hard rules and how to do work items; they apply here too.

This needs the owner. In a scheduled run, call `run_start` first and do what its `task` says. When they answer in that chat, go on from there.

## 1. Tick off the day

Do this before you read new messages. Otherwise the due items come up as work, and you would decide them instead of the owner.

Call `day_plan`. Use its order, local times and days late as they are. Number today's picks first, then whatever else the owner owed today or earlier, then money that was due. If they like to tick things off, `today_show` opens the Today card with the same list. Ask once, for the whole list: which are done, which move and to when, and which are no longer needed. Let them answer in a few words, such as "1 and 3 done, 2 Friday".

- **Done or dropped:** `commitment_mark` with state done or dropped, as they said.
- **Moved:** `commitment_set` with the same `id`, `targetRef` and `instruction` as listed, and the new `dueAt` with its offset. For one that repeats, leave out `repeats`: only this one moves.
- **Something a contact owes:** ask "Did they pay?" or "Did it come?". Yes closes it. "I asked, not yet" is `commitment_mark` with state asked: it stays open and comes back in three days, when a chase is suggested in that chat. A new date they promised is `commitment_set` with that `dueAt`.
- If they give a day and no time, use 6 pm that day, and say so.
- Leave anything they did not mention as it is, and say it stays overdue. Silence is not a yes.

If nothing is due, say so and go on.

## 2. Empty their head

Ask one question: did they promise anything, or were they promised anything, today that is not in WhatsApp, such as in a call or a meeting?

- **A promise:** `commitment_set` with `owedBy` as `owner` for the owner's own. Use the chat id as `targetRef`, or `owner` when it belongs to no chat. Check the full list first so you do not add it twice.
- **A fact worth keeping,** such as a price or a rule: look with `memory_search`, then save it with `memory_save`. Keep what is still true in one you update. If it differs from what is saved, ask whether it is a new rule or just this once, and why, as "New rule, or just this once" in the second-brain skill says.
- **A decision they made today,** such as a new supplier or no more rush jobs: save it as "Decisions" in the second-brain skill says, with the reason they gave. If they gave none, ask once with two or three likely ones, and take "no reason" for an answer.

## 3. Read the day's messages

If `coverage` shows chats waiting to be read, say how many and that it takes a few minutes, then run the main loop from the second-brain skill. Stop after ten items, or skip it when the owner wants to go.

If a follow-up item comes up for something the owner just left open, snooze it to tomorrow morning and say so. Do not close it for them.

If chats are left unread, say how many, and that tomorrow's list may miss something from them.

## 4. Tomorrow

Call `day_plan` with `day` as its `nextWorkingDay`. Close in under 100 words:

- What was closed, moved and added, by count. Count only what you saw change in this chat.
- What the next working day starts with: meetings, then the first three in the list with their reasons.
- Suggested replies not used yet, by count. They show in each chat, in the app and next to WhatsApp.

Then offer to set that day now: the suggested three as a numbered list with their times, saved with `day_plan_set` and the same `day`. "Leave it for the morning" is a good answer.

If something got in the way today, add one line to the week's record, in the form the rhythm skill gives. What was picked and done is already recorded.

Name people and groups. Never show an id. If the next day is empty, say so and stop. Do not add work to fill it.

## 5. One thing to remember

If they finished a job today that will come again, follow "Save how a job was done" in the learn-me skill: you write down how they did it, and they pick what decided it. One question, only when that skill says one is due, and never when they want to go.
