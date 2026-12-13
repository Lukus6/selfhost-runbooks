# FreeScout — a shared support inbox the team owns, no per-seat bill

FreeScout is a free, self-hosted help desk and shared inbox in the shape of Help Scout or Zendesk: connect a support mailbox, and the whole team works one inbox together — assign conversations, leave internal notes, see when a teammate is already replying, send auto-replies, and keep unlimited agents, tickets and mailboxes. The README lists 33 languages and channels beyond email (WhatsApp, Telegram, Facebook, Slack, live chat) through modules. It runs on PHP/MySQL, light enough for ordinary shared hosting.

- Source: https://github.com/freescout-help-desk/freescout, 4,709 stars, AGPL-3.0, checked 2026-12-13
- License note: AGPL-3.0. Installing it on a client's own server for a fee is fine; if we modify the code and offer it as a service, the modifications must be open-sourced under AGPL. Official paid modules exist — never bundle or resell them; the client buys modules under their own name if they want them.

## Status: NOT YET TESTED — handbook from the repo README, 2026-12-13

No install has been run yet. The checks below are the gate before this is priced. Do not sell it until one real mailbox has run the full loop: customer writes in, gets assigned, gets answered, auto-reply fires.

## Why this one matters now

Small exporters and cross-border sellers already pay per seat for Zendesk/Help Scout/Freshdesk, or worse, share one mailbox password and step on each other. A support inbox is the rare self-hosted tool whose buyer already has a budget line — the pitch is not "free software", it is "stop paying per person, keep the customer history on your own server". It also sits next to our existing lines: the office stack gets its customer-facing piece, and an exporter client gets inquiry handling that does not depend on one person's phone. The honest boundary: mail deliverability still depends on the client's own mailbox and SMTP limits; FreeScout organises the work, it does not fix a bad sending reputation.

## What to check on a real install (before this becomes a paid service)

1. Install (Docker or PHP/MySQL) and connect a test mailbox over IMAP/SMTP: how long from start to first ticket, idle RAM?
2. Full loop: inbound mail becomes a conversation, assign it, internal note, reply from the shared address, auto-reply on a second inbound.
3. Collision detection: two agents open the same conversation — does the warning show?
4. Canned responses and workflows: build three templates a seller would use (price quote, shipping time, after-sales) and time it.
5. Spam and limits: send a burst, watch SMTP throttling and spam-folder behaviour; write down what the client's mailbox provider allows.
6. Backup and restore: dump the database and files, restore on a fresh box, confirm conversations and attachments survive.
7. Module boundary: list which channels are free core vs paid modules today, so quotes never promise a paid module as included.

## If this becomes a paid setup

- Buyer: small exporters, cross-border sellers, independent shops with 2-10 people answering customer mail.
- Sell: install + mailbox wiring + templates + 30-minute training, then yearly upkeep. Price not set until the first real install; the test price to validate willingness is a one-off setup fee well under a year of per-seat SaaS for the same team.
