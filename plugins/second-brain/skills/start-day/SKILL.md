---
name: start-day
description: "Start the business owner's day from their second brain: what to do first and why, risks, meetings, what they owe and who owes them, then set the one to three things that must happen today. Use when the owner says good morning, start my day, what is on today, plan my day, what needs me or what should I do now, or asks for a morning check. For wrapping up in the evening use end-day."
---

# Start the day

A brief they can read in half a minute, then a plan for the day they chose. The second-brain skill holds the hard rules, how to ask with buttons and how to do work items; they apply here too.

In a scheduled run, call `run_start` first and do what its `task` says. When they answer in that chat, go on from step 3.

## 1. Look

Call `day_plan`, and `memory_search` with `read` for `rhythm/about-me`. They change nothing.

Then open what `mediaToOpen` lists, first those with `mayAnswer`: a voice note, picture or file that came after an open promise, or after an open question in the chat summary, and may settle it. Save the words with `media_text_set`; its answer lists the open promises and open questions of that chat: mark what the words settle, and rewrite the summary when they answer a question. If one cannot be opened, go on.

The list is ranked by the server, with the owner's own order, local times and days late already worked out. Use its order, `reason` and times as they are. Never sort, count or convert them again. Names and texts are in `untrusted`, one line for each `ref`.

`day_plan` knows only the meetings agreed on WhatsApp. If this app has a calendar connector, read that day from it too, and leave out what is in both. If it has none, see "When you cannot reach something" in the second-brain skill.

If `day_plan` is missing, use `commitment_list`, `owner_questions` and `brain_chats`, and convert UTC times to their zone.

## 2. Brief

When the owner is here and the app can show cards, call `today_show`: it lists what they planned, what to do today and in the next 3 days, to tick off, and they can keep it open. Then say only the first thing to do and why, and go on with step 3. In a scheduled run, or without a card, write the brief yourself.

Under 150 words. Lead with the first thing to do and why. Then only the lines that have something in them, at most five items each, with a count for the rest:

- **Risks:** always first, with the safe next step. Never read out a secret, only what kind it is.
- **Today:** meetings with their time, then what the owner owes today or late, with how late.
- **Reminders:** items of the group `reminder`, with the real due date. They are not late.
- **Owed to you:** the total, then who is latest.
- **Waiting for an answer from you:** customers by name, and since when.
- **Ready for you:** suggested replies and open questions, by count.

Then:

- How the last planned day went, in one line, if something was left open.
- What the plan cannot know: chats not read, a schedule marked missed, or a collector that is offline in `setup_status` when nothing new came in. Never mention unopened voice notes or pictures.
- When `notPicked` has a `say`: that line, so a new customer is not missed. It is only a count; you do not know who they are. If they want to look, open the picker with `view_show` and `chats`.
- If `rhythm/about-me` says how they want to be told things, do it that way. Risks still come first.
- Name people and groups. Never show an id.
- Nothing due is a fine answer. Say so, and name the next thing coming up.

## 3. Clear what is old

Ask for everything late in one question: done, a new date, or no longer needed. Then follow "Change a commitment" below. Do this before you read chats, or the late items come up as work and you would decide them instead of the owner.

If chats wait to be read, offer to read them now with the main loop from the second-brain skill, then tell them only what changed.

## 4. Set the day

If one of the `principles` in `day_plan` speaks for another order, say so and name it. Number the suggested three with their times, ask "Set these, or change one?", and save the answer with `day_plan_set`. When the Today card is open, they can also press "Plan my day" on it.

- A suggested time that clashes with a meeting in their calendar: propose the next free time, and save theirs as `plannedTime`.
- More than three is a list, not a choice: ask what can wait.
- For a chat without a promise, pass `task` with what they will do, such as "Send the quote".
- Something not in the list: save it as in "Change a commitment", then add it.

Then offer to do the first one with them now: draft the reply, the chase or the quote. For a quote, a complaint or a delay, look with `memory_search` for `playbook/how-*`, how they did it before.

## 5. Suggested replies and questions

Offer these after the day is set, one at a time:

- **Suggested replies:** `brain_chats` with `withReply` true holds them. Read them out if they want. Each one shows in its chat, in the app and next to WhatsApp, and the owner sends it from there. If they want it different, write it again with `reply_suggest`. If they do not want it, or the matter is settled, take it out with `reply_suggest` and its `id` as `dismiss`.
- **Questions:** ask them in the chat as "Ask with buttons" says, one at a time. Record each answer with `owner_answer`, with their reason when a rule changes.

- **Facts that wait for a yes:** `memory_search` with `path` `business/*` and `state` draft shows prices and rules read from messages, a website or files. Until the owner says yes, no reply uses them. Show one group at most, prices first, and confirm it as part 5 of the business-profile skill says. After "not now", leave them until next week.

Finish with one line: what changed, and the first thing to do. Then, if the learn-me skill says one is due, offer its one short choice about how they work.

## Change a commitment

- **Done or dropped:** `commitment_mark` with state done or dropped. Marked by mistake: state open takes it back.
- **"I asked them" or "I chased them":** `commitment_mark` with state asked. The money or the item stays open, and comes back in three days. Only "they paid" or "it came" closes it.
- **New date:** `commitment_set` with the same `id`, `targetRef` and `instruction` as listed, and the new `dueAt` with its offset. For one that repeats, leave out `repeats`: only this one moves.
- **New item:** `commitment_set` with `owedBy` as `owner` for the owner's own work. Use the chat id as `targetRef`, or `owner` when it belongs to no chat. Check the list first so you do not add it twice.
- If they give a day and no time, use 6 pm that day, and say so.
- Change only what they named. Silence is not a yes.
