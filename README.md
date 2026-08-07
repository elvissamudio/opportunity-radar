<p align="center">
  <img src="brand/opportunity-radar-logo-1024.png" alt="Opportunity Radar" width="440">
</p>

<p align="center">
  <strong>Local-first opportunity intelligence.</strong><br>
  Scans hundreds of freelance, contract and consulting listings and shows you only the few
  worth your time — ranked by what they pay per hour of <em>your</em> time, with the reasoning shown.
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-0.3.1--rc1-16233f">
  <img alt="python" src="https://img.shields.io/badge/python-3.9%2B-16233f">
  <img alt="dependencies" src="https://img.shields.io/badge/dependencies-none-2f7d55">
  <img alt="ai" src="https://img.shields.io/badge/AI-optional-2f7d55">
  <img alt="languages" src="https://img.shields.io/badge/UI-EN%20%2F%20ES-16233f">
</p>

![Morning Brief](images/01-morning-brief.jpg)

*All screenshots use a labelled demo dataset, never real listings or real customer data.*

---

## The problem

Job boards are optimised to show you everything. A morning spent reading 400 postings to find
three worth bidding on is a morning you did not get paid for, and the three you picked were
chosen on a hunch.

## What Opportunity Radar does

It runs on your computer, checks the sources you enable, throws away the noise, and leaves you
a one-page brief:

> **421 candidates scanned · 9 actionable · 412 rejected automatically**

Then it shows the few that survived, each with the reason it is there, what you could realistically
invoice, how many hours of *your own* time it needs, and what that works out to per hour.

**It is a filter, not a search engine.** If it looks at 400 postings and shows you 4, it is
working correctly. An empty brief is a real answer.

## How the ranking works

The number that matters is **expected value per hour of your own time**, counting the hours you
spend on the bids you lose:

```
what we could invoice     what you would realistically charge — never above the client's budget
 − platform fee           Freelancer 10%, PeoplePerHour 20%, direct clients 0%
 − team cost              only the hours you would actually delegate
 = left for your hours
 × win probability        = EXPECTED VALUE
 ÷ (proposal time + your delivery hours × win probability) = EV PER HOUR
```

Two consequences worth understanding, because they are what makes the ranking trustworthy:

- **The client's budget is a ceiling, not your revenue.** An $850 posting where you would bid
  $354 is worth 8.5% × $354 minus fees — not 8.5% × $850.
- **A number that is not a project fee gets no expected value at all.** Commission-only
  postings, salaried job listings and `$10 – $100,000` placeholder ranges are labelled as such
  and are not ranked as though they pay. Before this rule existed, one ambiguous six-figure
  commission listing outranked every real job on the board.

**Capability fit multiplies the whole score rather than adding to it.** A big budget on work
you cannot do is worth nothing.

![Opportunity detail](images/03-opportunity-detail.jpg)

## Every number says where it came from

| Tag | Means |
|---|---|
| **OBSERVED** | The source published it — budget, proposal count, posting date, client spend |
| **ESTIMATED** | Derived by a documented formula — hours, win probability, expected value |
| **ASSUMED** | We had nothing and used a documented fallback — competition when unpublished, platform fee |

Only the first is a fact. The product will not present a guess as a measurement.

## Candidates vs opportunities

- A **candidate** is anything a source handed over. A night's scan produces hundreds.
- An **actionable opportunity** is one of the few that survived filtering.

The Opportunities page defaults to actionable. Nothing is deleted — switch the view to
`Rejected` or `All candidates` to audit what was thrown away, which is how you catch the radar
rejecting work you actually wanted.

![Opportunities](images/02-opportunities.jpg)

## Capabilities vs preferences

Two different questions, stored separately on purpose:

| Capability | Preference |
|---|---|
| "I know Excel." | "I want Excel work." |
| "I can do research." | "I prefer construction research." |
| "My team can absorb 30 hours." | "Nothing over 8 hours of my own time." |

**Hard constraints eliminate** — minimum budget, maximum hours of your time, no commission-only,
no salaried roles, banned keywords. Anything violating one leaves the actionable list *and says
which rule it broke*.

**Soft preferences re-rank** without hiding anything, and every effect is written onto the
opportunity itself. Nothing moves silently.

![Preferences](images/04-preferences.jpg)

## AI is optional, and that is a guarantee

With **no AI provider configured at all**, you get: scanning, deduplication, filtering, scoring,
preferences, the Morning Brief, the pipeline, history and source management. That is the product.

A provider — OpenAI, Anthropic, Gemini, Ollama or LM Studio — only ever *adds* to it. If you
configure one, your key stays on your computer and local runtimes are preferred over cloud ones
so opportunity text does not leave the machine unless you choose that.

There is a test in the suite that fails if any runtime module imports an AI SDK, so this cannot
regress by accident.

## Sources

| Level | Meaning | Sources |
|---|---|---|
| **AUTO** | Official API or feed, runs unattended | Freelancer, PeoplePerHour, Remote OK, We Work Remotely, Hacker News |
| **CONNECTED** | You supply your own API key once | Upwork |
| **ASSISTED** | You are signed in and hand items over | Workana, Contra |
| **MANUAL** | Nothing pollable, but a pasted listing still counts | LinkedIn, Fiverr buyer requests, Konzerta (Panama) |
| **UNAVAILABLE** | Investigated and rejected, with the reason kept | Remotive, Jobicy |

Pasted opportunities are normalised, deduplicated and scored **identically** to automated ones.

> **Publicly viewable is not the same as authorised for automated commercial extraction.**
> Where a site's published terms prohibit automated navigation, Opportunity Radar does not build
> a scraper — it reclassifies the source and makes the hand-off good enough to use. See
> [SOURCE_POLICY.md](SOURCE_POLICY.md) for the full matrix, the evidence and the dates.

Job data comes from [Freelancer.com](https://www.freelancer.com),
[PeoplePerHour](https://www.peopleperhour.com), [Remote OK](https://remoteok.com),
[We Work Remotely](https://weworkremotely.com) and [Hacker News](https://news.ycombinator.com).
Remote OK and We Work Remotely require attribution, which the dashboard renders on every page.

![Sources](images/05-sources.jpg)

## Install

**Requirements:** macOS or Linux, Python 3.9+. No third-party packages, no build step, no
account, no internet connection except to reach the sources you enable.

```bash
unzip Opportunity-Radar-v0.3.1-rc1-macos-arm64.zip
cd Opportunity-Radar-v0.3.1-rc1-macos-arm64
./portable/install.sh
```

Then either double-click **Opportunity Radar.app**, or:

```bash
./portable/app.sh start      # starts the server and opens your browser
./portable/app.sh status     # running? on what port? is the scheduler installed?
./portable/app.sh stop
```

On first launch the dashboard tells you it does not know what you can do yet and links to
**Set up** — four questions, about two minutes. Until you complete it, the radar is ranking work
against a fictional example profile and says so on every page.

Then press **SCAN NOW**.

## Your phone

Off by default; the dashboard answers only on the computer running it. To read the brief from
your phone on the same Wi-Fi, put this in `~/.opportunity-radar/.env`:

```
RADAR_WEB_HOST=0.0.0.0
```

There is no password, so do this on a network you trust and never forward the port. This is
local-network access, not secure internet access.

## Your data

Everything lives in `~/.opportunity-radar/` — a single SQLite file, your profile, your
preferences. No account, no cloud, no telemetry, no usage counter.

- **Back up** → one zip, no API keys in it, safe to email
- **Restore** → takes a backup of the current state first
- **Start fresh** → deletes only named files inside the radar's own directory, and only after you
  type the confirmation phrase
- **Support report** → a text file with versions, paths and source health, containing no
  credentials and no opportunity text

All four from the **Data** page or the CLI. See [PRIVACY.md](docs/PRIVACY.md) for exactly
what is stored and what leaves the machine.

## System requirements

- macOS 11+ or Linux (Windows is untested; the scheduler scripts are macOS/launchd)
- Python 3.9 or newer
- ~50 MB disk for the application, plus your database
- No GPU, no server, no subscription

## Limitations — read these

- **Scores are estimates.** Hours, win probability and expected value are model output, not
  measurements. They are for ranking, not for promising.
- **Win probability is uncalibrated.** It has no real outcome data behind it yet. The Pipeline
  page compares predicted against actual once you record real results — until then, treat it as
  a ranking signal only.
- **This is a release candidate.** It has not yet been installed on a second physical computer.
  See [SECOND_COMPUTER_TEST.md](SECOND_COMPUTER_TEST.md).
- **Coverage is not the whole market.** Several relevant sources cannot be read automatically
  for good reasons, and those need you to paste listings in.
- **It does not apply for you.** It prepares the decision; you write the proposal.

## Documentation

| | |
|---|---|
| [User manual (English)](docs/USER_MANUAL.md) | [Manual de usuario (Español)](docs/MANUAL_USUARIO.md) |
| [Install & upgrade](docs/INSTALL.md) | [Troubleshooting](docs/TROUBLESHOOTING.md) |
| [Privacy](docs/PRIVACY.md) | [Source policy & compliance](SOURCE_POLICY.md) |
| [Architecture](docs/INSTALL.md) | [Admin guide](docs/INSTALL.md) |
| [Changelog](CHANGELOG.md) | [Editions roadmap](EDITIONS.md) |

## Version

**0.3.1-rc1** — release candidate. 182 tests passing.

## Licence

Copyright © 2026. All rights reserved. This is commercial software, not open source — see
[LICENSE-NOTICE.md](LICENSE-NOTICE.md).
