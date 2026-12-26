---
name: end-day
description: "End the business owner's day with their second brain: tick off what got done, move what did not, save promises made outside WhatsApp, read the day's new messages, and show what tomorrow starts with. Use when the owner says end my day, wrap up, close the day, that's it for today, or asks what is left or what is on tomorrow. For the morning brief use start-day."
---

# End the day

Leave nothing open that is finished, nothing overdue without a new date, and nothing important only in the owner's head. It should take them two minutes. The second-brain skill holds the hard rules and how to do work items; they apply here too.

This needs the owner. In a scheduled run they read it later: number what is still open today, ask the question in step 1, and stop. Change nothing. When they answer in that chat, go on from there.

Work out today in the owner's time zone. Tools return UTC times, so convert them. Use +08:00 unless the owner is somewhere else.

## 1. Tick off the day

Do this before you read new messages. Otherwise the due items come up as work, and you would decide them instead of the owner.

Call `commitment_list` with `dueBefore` set to the end of today, and `brain_chats` for the names. Number what is open, the owner's own promises first. Ask once, for the whole list: which are done, which move and to when, and which are no longer needed. Let them answer in a few words, such as "1 and 3 done, 2 Friday".

- **Done or dropped:** `commitment_close` with the outcome they gave.
- **Moved:** `commitment_set` with the same `id`, `targetRef`, `instruction` and `slaMinutes` as listed, and the new `dueAt` with its offset. Leaving out `slaMinutes` clears it.
- **Something a contact owes:** ask for the next date to check. A chase is drafted when that date comes, and waits for the owner's approval.
- If they give a day and no time, use 6 pm that day, and say so.
- Leave anything they did not mention as it is, and say it stays overdue. Silence is not a yes.

If nothing is due, say so and go on.

## 2. Empty their head

Ask one question: did they promise anything, or were they promised anything, today that is not in WhatsApp, such as in a call or a meeting?

- **A promise:** `commitment_set` with `owedBy` as `owner` for the owner's own, because it is saved as the contact's when left out. Use the chat id as `targetRef`, or `owner` when it belongs to no chat. Check the full list first so you do not add it twice.
- **A fact worth keeping,** such as a price or a rule: look with `notes_search`, then save it with `capture_add`. Keep what is still true in a note you update. If it differs from what is saved, ask whether it is a new rule or just this once, and change the saved line only for a new rule, with `replaces` set to `owner_said`.

## 3. Read the day's messages

If `coverage` shows chats waiting to be read, say how many and that it takes a few minutes, then run the main loop from the second-brain skill. Stop after ten items, or skip it when the owner wants to go.

If a follow-up item comes up for something the owner just left open, snooze it to tomorrow morning and say so. Do not close it for them.

If chats are left unread, say how many, and that tomorrow's list may miss something from them.

## 4. Tomorrow

Call `commitment_list` and `approvals_list`. Close in under 100 words:

- What was closed, moved and added, by count, and what the messages brought in. Count only what you saw change in this chat.
- What tomorrow starts with: anything still overdue, meetings, then the owner's promises due.
- Drafts that still wait, by count. They approve or deny them in the app, under Waiting for you.

If the owner has a plan at `rhythm/plan`, add today's line to the week's record with `capture_add`, in the form the rhythm skill gives: what was done, what moved, and what got in the way. Read the note with `notes_search` first and keep its lines.

Name people and groups from the chat summaries. Never show an id. If tomorrow is empty, say so and stop. Do not add work to fill it.

## 5. One thing to remember

If they finished a job today that will come again, follow "Save how a job was done" in the learn-me skill: you write down how they did it, and they pick what decided it. One question, only when that skill says one is due, and never when they want to go.
