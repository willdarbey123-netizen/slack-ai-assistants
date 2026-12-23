# AI assistants in Slack that draft replies and wait for a yes

Two AI assistants I built and use every day in my own business. They do the reading and the typing. I make the decisions.

![A morning briefing and a new enquiry in Slack, with Send, Change and Not a lead buttons](images/slack-example.png)

## The problem

Messages were arriving in several places. Reading them all, working out what mattered and writing each reply took time every day, and it was easy to miss one.

## What they do

- **Morning briefing, starting at 09:30.** Checks my business inbox, the WhatsApp chats I have chosen and my invoices. Then it posts a short list: who needs a reply, what is owed and, on Mondays, what has not been billed yet. It can draft WhatsApp replies too.
- **Enquiry helper, every 15 minutes.** Checks for new website enquiries, posts them in Slack and drafts a reply. If the draft breaks one of my rules, it tells me to answer by hand.

## How a reply gets out

![Five steps: message arrives, AI reads and drafts, rules check the draft, I decide, it goes out](images/how-it-works.png)

## What keeps it safe

- Every reply they draft waits for a person to press Send. It can be changed or turned down first.
- The code checks each drafted enquiry reply for things like a £ price, the word "guarantee" or a UK phone number. If it finds one, there is no Send button. The AI cannot switch that check off.

## Where this could fit

Any business where enquiries arrive all day and someone has to read, sort and answer them.

**Built with:** Python, Slack (team chat) and Claude (the AI).

## About this page

This is a showcase. The code, the AI's instructions and the message wording are private. The pictures are drawn, not screenshots. The businesses and figures in them are made up.

© 2026 Practical Automation Limited. All rights reserved.
