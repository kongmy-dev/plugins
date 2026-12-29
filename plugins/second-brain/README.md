# Second Brain

Connects your own AI assistant to your business second brain, and teaches it how to work there.

What it holds:

- A skill, `second-brain`, with the working instructions.
- A skill, `onboarding`, that guides you one step at a time with a card in the chat: allow what it needs once, connect WhatsApp, choose which chats sync, read them, learn how you write and test it on replies you really sent, create the schedules in your app, and plan your first day from everything still open. To start, open a new chat and say “Set up my second brain”.
- Two skills for your working rhythm. `rhythm` works out your days and hours from your messages, lets you correct them, and schedules a start of day and a weekly review; `weekly-review` looks back on the week, picks one thing to improve, and adds a check-in only when your record shows a need. Say “Set up my rhythm”.
- Two skills for every day, `start-day` and `end-day`. Say “Start my day” for what comes first and why, with one to three things to set for the day, “Show me today” for a card you can keep open or pin, and “End my day” to tick off what is done and move what is not.
- A skill, `learn-me`, that gets to know how you work a little at a time. It reads your record first, then offers three ways with a recommendation, three times a week at most. After a job is done it writes down how you did it. Say “What do you know about me?” or “Stop asking” at any time.
- A skill, `business-profile`, that learns the business itself. It drafts what you sell, your prices, people, suppliers and rules from your messages, then adds whatever you share: a website, price lists, files, a Google Drive folder, old notes. Every fact keeps its source and is used with customers only after your yes. Your assistant reads the files; they are not uploaded to your second brain. Say “Learn my business”.
- The connector address of the server you downloaded it from. You sign in there with your own email and code; no password or key is in this file.

What it does: your assistant reads new WhatsApp messages that you chose to sync, saves facts, rules, decisions with their reason and promises, chases what is due and drafts replies. It flags exposed passwords, signs of a break-in, payment fraud and business risks, and once a week looks up outside news on topics you choose. It cannot send messages. Suggested replies show in the chat they belong to, and you send them yourself.

What it sends: when a tool runs, your assistant's provider sees the business data that the tool returns, and sends what it saves back to your second brain server. When it looks up news, it sends only the topics you agreed to its own web search. Nothing goes anywhere else.

To install it, open Setup in the Second Brain app and follow the steps for your assistant.

## New versions

- **Claude:** they normally arrive by themselves; start a new chat to use one. If yours has not arrived, open Customize, then Plugins, choose Check for updates on the marketplace you installed this from, and turn on Sync automatically.
- **ChatGPT and Gemini:** nothing to do. The one skill you add there, `single-skill/SKILL.md` in this folder, reads the newest instructions from your second brain each time.
- **ChatGPT desktop app, with this plugin installed:** restart the app. If yours has not arrived, open Settings, then Plugins, then Marketplace, and choose Upgrade.
- **A plugin added from a file:** download the file again from Setup and replace the old one.
