# Wardrive Sync (Home Assistant add-on)

Receives the **Sync to a URL** backups that RocketGod's [Wardrive Go](https://github.com/RocketGod-git/wardrive-go) sends, and
loads them into PostgreSQL as a change history. You can then see how a device changed over time: renames, MAC rotation, moves.
With PostGIS it also groups surveillance gear, such as Flock cameras, by location.

This is a separate project, not part of Wardrive Go.

## How it works

1. The phone sends a zip to `POST /wardrive` with a bearer token of at least 32 characters.
2. The add-on writes it to disk and answers at once, so receiving never waits on the database.
3. A worker loads it into PostgreSQL. Repeat uploads are dropped, and a device gets a new row only when something changed.

A few details:

- **API keys:** Wardrive Go's `prefs.json` holds WiGLE and WDGWars keys. It never goes into the database or the archived
  zips. It is on disk until an upload has been processed, and stays in one that couldn't be loaded (`quarantine/`).
- **Uploads are checked:** size, file count and compression ratio are capped, and an address that sends ten bad tokens in ten
  minutes is refused for a while.
- **No open ports:** the add-on publishes none. [DOCS.md](wardrive_sync/DOCS.md) shows how to reach it through a Cloudflare
  tunnel with firewall rules in front.

## Install

You need the PostgreSQL + TimescaleDB add-on and, to reach it from outside, the Cloudflared add-on. Setup for both is in
[DOCS.md](wardrive_sync/DOCS.md).

In Home Assistant: **Settings → Add-ons → Add-on Store → ⋮ → Repositories**, add
`https://github.com/Aediliss/ha-wardrive-sync`, then install **Wardrive Sync**.

[`queries.sql`](wardrive_sync/queries.sql) has example queries.

## Status

Version 0.1.0, an early release with no automated tests yet.
