# CasaOS — an old computer becomes the family's cloud, one web page

CasaOS is a home-server dashboard: install it on an old PC, a Raspberry Pi or a mini-PC, and one web page manages files and disks and installs Docker apps (Nextcloud, Home Assistant, Jellyfin, AdGuard and more) from an app store, no command line. The README names ZimaBoard, Intel NUC, Raspberry Pi and old computers, with a one-line install.

- Source: https://github.com/IceWhaleTech/CasaOS, 37,857 stars, Apache-2.0, checked 2026-12-13
- License note: Apache-2.0, commercial installs are fine. Keep the licence notice with any redistributed copy.

## Status: NOT YET TESTED — handbook from the repo README, 2026-12-13

No install has been run yet. Known risk to verify first: release pace has slowed (latest formal release v0.4.15, 2024-12-19, per search results 2026-12-13) while the team focuses on ZimaOS. Say that out loud to any buyer; the checks below decide whether it is a product or only a demo.

## Why this one matters now

Most households think a home NAS means buying a Synology for thousands; an old laptop plus free software does the photo/video/file job, and the only missing piece is someone to set it up. That is exactly our shape: a one-time install fee, the data stays in the buyer's home, and it is an entry product that later carries Nextcloud, backups and monitoring upkeep. The boundary is support cost: home hardware, home networks and "the disk died" calls can eat the margin, so backup responsibility must be written down before money changes hands.

## What to check on a real install (before this becomes a paid service)

1. Install on a spare machine or VM and time it: start to first login, then install two apps (files/photos and one more) from the store.
2. Phone access: reach files and photos from a phone on home Wi-Fi, then decide the remote-access answer (Tailscale is already in the stack) and test it.
3. Disk handling: add a second disk, confirm how storage pools and failures are surfaced; pull the disk and see what the UI says.
4. Backup: set an automatic backup of the important folder to an external disk, restore one file, time both.
5. Update path: check what upgrading CasaOS itself looks like today, given the slowed release pace.
6. Handover test: can a non-technical person add a user and find a photo without help? Note every place they get stuck — that is the training script.

## If this becomes a paid setup

- Buyer: households with an idle old computer who want photos/files at home without a branded NAS bill; small studios are the stretch buyer.
- Sell: remote install + disk setup + two apps + phone access + backup rule written down. Price not set until the first real install and the maintenance-pace question has an honest answer.
