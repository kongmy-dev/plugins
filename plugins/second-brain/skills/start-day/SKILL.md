---
name: start-day
description: "Start the business owner's day from their second brain: a short brief of what they owe today, who owes them, meetings, and the drafts and questions waiting for them, then settle it with them. Use when the owner says good morning, start my day, what is on today, plan my day or what needs me, or asks for a morning check. For wrapping up in the evening use end-day."
---

# Start the day

Give the owner a brief they can read in half a minute, then clear what needs their decision. The second-brain skill holds the hard rules and how to do work items; they apply here too.

In a scheduled run the owner reads this later. Give the brief, end with the question in step 4, and stop. Change nothing. When they answer in that chat, go on from step 3.

## 1. Look

These change nothing, so call them together: `commitment_list`, `approvals_list`, `owner_questions`, `brain_chats`, `whatsapp_status`, `notes_search` for `rhythm/`, for `rhythm/about-me` and for `playbook/priorities`, and `query_summary` for failed or flagged jobs.

Work out today in the owner's time zone. Tools return UTC times, so convert them first: a time late in the UTC day is already tomorrow in Malaysia. Use +08:00 unless the owner is somewhere else.

## 2. Brief

Lead with the one thing to do first and why. Then use only the headings that have something under them, at most five lines each, with a count for the rest:

- **Risks:** every open commitment that starts with "Risk: ", due or not, with the safe next step. Always first, and do not repeat it under another heading. Never read out a secret, only what kind it is.
- **Today:** meetings with their time, then what the owner owes today.
- **Overdue:** what the owner owes from earlier days, oldest first, with how late it is. Count from `firstDueAt` when the list has it: a scheduled run may have moved `dueAt` forward so it shows up again, and that does not make it on time.
- **Waiting on others:** what contacts owe and is due or late.
- **Needs your OK:** drafts and open questions, by count, with who each draft is for.

Pick the first thing in this order: a risk of a break-in or payment fraud, a meeting in the next two hours, an overdue promise to a customer, any other risk, a promise due today, a draft that waits for approval. When two are equal, the owner's own order in `playbook/priorities` decides, if they saved one.

- If `rhythm/about-me` says how they want to be told things or what to watch for them, do it that way. Risks still come first.
- Name people and groups from the chat summaries. Never show an id.
- A draft can go stale. If it is more than two days old, or a chat summary or closed commitment shows the matter is settled, say so and suggest they deny it in the app.
- Say what the brief cannot know. If `coverage` shows unread messages, give the number of chats and since when. If no collector is online, or WhatsApp is not ready on it, say new messages are not coming in.
- Nothing due is a fine answer. Say so in one line, and name the next thing coming up.

## 3. Settle

Offer these one at a time, and skip any that does not apply:

1. **Risks and overdue items:** ask for all of them in one question: done, a new date, or no longer needed. Then follow "Change a commitment" below. Do this before reading chats, or the overdue items come up as work and you would decide them instead of the owner.
2. **Unread chats:** offer to read them now with the main loop from the second-brain skill. Afterwards tell them only what changed in the brief.
3. **Drafts:** read them out if they want. They approve or deny in the app, under Waiting for you; you cannot do it for them.
4. **Open questions:** put each one to them as a choice, and record it with `owner_answer`. When a saved price or rule is in question, say what is saved and what is new, show the choices, and mark the recommended one with its reason.

If they add something for today, save it as in "Change a commitment".

## 4. Choose

Ask which one to three things matter most today, and which goes first. Offer candidates from the brief, those that serve the outcomes set for this week before the rest. More than three is a list, not a choice: ask what can wait.

If the owner has a plan at `rhythm/plan`, add today's line to the week's record, in the form the rhythm skill gives: what was chosen, how many of their own promises from the last working day were still open when you started, and what got in the way if they said. Read the note first and keep its lines. If there is no plan, offer once to set one up with the rhythm skill, and do not repeat it if they say no.

Finish with one line: what changed, and the first thing to do. Then, if the learn-me skill says one is due, offer its one short choice about how they work.

## Change a commitment

- **Done or dropped:** `commitment_close` with the outcome they gave.
- **New date:** `commitment_set` with the same `id`, `targetRef`, `instruction` and `slaMinutes` as listed, and the new `dueAt` with its offset. Leaving out `slaMinutes` clears it.
- **New item:** `commitment_set` with `owedBy` as `owner` for the owner's own work, because it is saved as the contact's when left out. Use the chat id as `targetRef`, or `owner` when it belongs to no chat. Check the list first so you do not add it twice.
- If they give a day and no time, use 6 pm that day, and say so.
- Change only what they named. Silence is not a yes.
