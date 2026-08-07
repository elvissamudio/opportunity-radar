# Privacy

*What this software knows about you, where it keeps it, and who else can see it.*

Short version: **everything stays on your computer.** There is no account, no cloud service,
no telemetry, and no analytics. Nobody — including the people who wrote this — can see your
data, your profile, or what you applied to.

## What is stored, and where

Everything lives in one directory, per user, under your home folder:

```
~/.opportunity-radar/            (or $RADAR_HOME, or $XDG_DATA_HOME/opportunity-radar)
├── radar.sqlite3                the database: opportunities, runs, your outcomes
├── preferences.json             what you asked the radar to prioritise
├── profiles/default.json        overrides for this install only
├── logs/                        run logs, rotated, kept 21 days by default
├── .env                         YOUR API KEYS, if you added any
└── scan.lock                    an empty file used to stop two scans overlapping
```

Your capability profile — skills, rates, country, languages — is stored **once** outside this
app so every BusinessCore tool can read the same answer:

```
~/.businesscore/profile.json     (or $BUSINESSCORE_HOME/profile.json)
```

Delete those two directories and nothing about you remains. `./portable/uninstall.sh` does it
for you and asks first.

## What leaves your computer

Only outbound requests to the job sources themselves, and only for sources you enabled:

| What is sent | To whom | Why |
|---|---|---|
| An HTTP GET with a search term | The job boards in `RADAR_SOURCES` | To read public listings |
| A `User-Agent` identifying this tool | Same | So the site can identify and rate-limit us |
| Nothing else | — | — |

**Not sent, ever:** your profile, your rates, your skills, your preferences, your outcomes,
your revenue, your name, or anything you typed into Add Opportunity.

There is no phone-home, no crash reporting, no update check, and no usage counter. You can
confirm this by reading `radar/util.py` — every outbound request in the product goes through
one function, `fetch()`, and every URL it is given comes from a collector or from a link you
pasted yourself.

## AI providers

The radar works completely with **no AI configured**, and that is the default. Scanning,
scoring, filtering, the Morning Brief, preferences and the pipeline are all local computation.

If you choose to add a provider key to `.env`, then — and only then — features marked
AI_ENHANCED become available, and using one of them sends the text of that opportunity to
that provider. That is a decision you make per install, and the Config page always shows
which provider is active. Local runtimes (Ollama, LM Studio) are preferred over cloud ones
precisely so the text does not leave the machine.

If you never set a key, no opportunity text ever reaches any model.

## Credentials

API keys live only in `.env`, never in the profile, never in the database, and never in a
log. `python3 -m radar portability-check` scans the whole source tree for hardcoded
credentials and absolute user paths and fails if it finds any; it runs as part of the test
suite too.

If you back up your radar directory, remember that `.env` goes with it.

## Network exposure

By default the dashboard binds to `127.0.0.1` — only your own computer can reach it.

Setting `RADAR_WEB_HOST=0.0.0.0` opens it to your local network so you can read the brief on
your phone. There is no login, so anyone on that network can read your dashboard. That is an
acceptable trade on a home WiFi and a bad idea on café WiFi.

**Never expose it to the internet.** It has no authentication because it was never designed
to need any.

## What the job sources see

The same thing any visitor sees: requests from your IP address for public pages, identifying
themselves honestly as this tool. The radar honours `robots.txt` (RFC 9309), waits between
requests, and never signs in as you, bypasses a paywall, or scrapes anything a logged-out
visitor could not read.

Sources needing a login are marked ASSISTED or MANUAL and are never contacted automatically —
you copy those in by hand, from your own browser session.

## Data you can export or delete

The database is a plain SQLite file. Any SQLite tool can read, export or edit it.

- Export: `sqlite3 ~/.opportunity-radar/radar.sqlite3 .dump > backup.sql`
- Delete one opportunity: delete the row; nothing else references it
- Delete everything: `./portable/uninstall.sh`, or just remove the directory

There is no soft delete, no archive, and no copy anywhere else.
