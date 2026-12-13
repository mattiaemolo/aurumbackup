<p align="center">
  <img src="assets/social.png" alt="AurumBackup — Discord Backup and Restore banner" width="100%">
</p>

# AurumBackup — Discord Backup and Restore

Discord server backups with a restore planner, rollback and a web dashboard.

| Status | Year | Role |
|---|---|---|
| In development | 2026 | Developer |

## About

AurumBackup saves a Discord server into archive files: roles, channels, categories, emojis, settings, bans, threads, webhooks and message history. Backups can run on a cron schedule. A retention policy keeps the newest backups, one per day, week and month, and removes the rest.

Restoring goes through a planner first. It compares the live server with the backup in merge, missing or mirror mode and lists permission conflicts. Only then does the executor run, and it has a rollback step if something fails.

The code is my own reimplementation. The feature list was inspired by an existing closed-source backup bot, and the dashboard is a separate web app for managing the backups of each server.

## Highlights

- Backs up roles, channels, categories, emojis, settings, bans, threads and webhooks
- Restore planner with merge, missing and mirror modes and permission-conflict checks
- Executor with rollback when a restore step fails
- Retention by last N, day, week and month, with a storage size cap
- Web dashboard and activity log for each server

## Stack

- Languages: JavaScript, EJS
- Tools: discord.js 14, Express, EJS, node:test, adm-zip

## Previews

![AurumBackup preview](previews/cover.webp)

## Notes

The source code is private. This repository is a showcase: a description, the feature list, the stack and screenshots.

---

More projects on the [GitHub profile](https://github.com/mattiaemolo).
