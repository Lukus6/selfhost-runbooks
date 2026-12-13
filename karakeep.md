# Karakeep — a bookmark library with AI tags that cannot be shut down on you

Karakeep (formerly Hoarder) is a self-hosted bookmark and read-later library: save links, notes, images and PDFs, and it fetches titles and covers, auto-tags and summarises with AI (a local Ollama model works), full-text and semantic search, OCR on images, and full-page archiving so dead links keep their content. Browser extensions and iOS/Android apps exist. The README positions it openly as the replacement for Pocket, which Mozilla shut down.

- Source: https://github.com/karakeep-app/karakeep, 31,216 stars, AGPL-3.0, checked 2026-12-13
- License note: AGPL-3.0. Paid installs on a client's own server are fine; modified code offered as a service must be open-sourced. There is an official paid cloud — never present an install as the official service.

## Status: NOT YET TESTED — handbook from the repo README, 2026-12-13

No install has been run yet. The checks below are the gate before pricing, and the demand test matters as much as the install: personal users are famously unwilling to pay for bookmark tools.

## Why this one matters now

Pocket's shutdown left a real group of people holding exports and looking for a home, and "your library lives on your server, nobody can switch it off" is the same insurance argument as the rest of our stack — a platform closing is no longer hypothetical. Karakeep also pairs with the notes service (C): notes are what you write, Karakeep is what you collect, and local-model auto-tagging keeps the AI cost story inside the local-AI line. The honest boundary: free browser bookmarks are good enough for most people, so this is an add-on and a content hook first, a standalone product only if inquiries prove otherwise.

## What to check on a real install (before this becomes a paid service)

1. Docker install and first save: how long from start to first bookmark with cover and tags, idle RAM?
2. Import: bring in a Pocket/Chrome export of a few hundred links; count failures and time it.
3. AI tagging with a local Ollama model: tag quality on 50 real links, time per link, and what happens with no model configured.
4. Search: full-text and semantic search on the imported set; archive a page, kill the original URL in a test, confirm the archive reads.
5. Apps and extension: save from phone and browser, confirm sync and offline behaviour.
6. Backup and export: dump everything, restore on a fresh box, and confirm a plain export exists that another tool could read.

## If this becomes a paid setup

- Buyer: researchers, creators and heavy collectors burned by Pocket; existing NAS/home-server clients as an add-on.
- Sell: install + import + AI tagging wired to their local model. Price not set until the first real install and a demand test (tutorial post, count inquiries for a week) says people will pay.
