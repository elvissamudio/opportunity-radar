# Second-computer test

> ## STATUS: ❌ NOT YET PHYSICALLY VERIFIED
>
> Opportunity Radar v0.3.1-rc1 has been tested in an **isolated environment** on the development
> machine — a separate `RADAR_HOME`, a separate `BUSINESSCORE_HOME`, no access to the developer's
> data, a fresh profile created through onboarding, and a real scan.
>
> **That is a strong simulation. It is not this test.** It shares the same operating system, the
> same Python installation, the same network and the same filesystem. Until the checklist below
> has been completed on a *different physical computer*, the product stays a release candidate.

## Why this matters commercially

Every remaining unknown is an environment difference the simulation cannot see: a machine with no
Python, an older macOS, Gatekeeper blocking an unsigned app, a different default browser, a
locked-down corporate profile. Those are exactly the failures a first paying customer would hit,
and they would hit them alone.

## Checklist

Run in order. Record the result of every line, including the ones that pass.

| # | Step | Expected | Result |
|---|---|---|---|
| 1 | Download the release zip onto the second computer | Checksum matches `SHA256SUMS` | ☐ |
| 2 | Unzip and run `./portable/install.sh` | Completes without error | ☐ |
| 3 | Note whether Python 3.9+ was already present | Record the version, or what was needed | ☐ |
| 4 | Double-click **Opportunity Radar.app** | Server starts, browser opens | ☐ |
| 5 | Record any macOS security prompt verbatim | Gatekeeper wording, and what unblocked it | ☐ |
| 6 | First launch shows the "still the shipped example" notice | Notice present, links to Set up | ☐ |
| 7 | Complete **Set up** with that person's real answers | Saves, rescores, notice disappears | ☐ |
| 8 | Configure **Preferences** | Saves and rescores immediately | ☐ |
| 9 | Press **SCAN NOW** | Per-source progress, honest summary | ☐ |
| 10 | Read the **Morning Brief** | Local time, correct greeting, funnel counts | ☐ |
| 11 | Open one opportunity | Economics, provenance badges, original link works | ☐ |
| 12 | Switch to **Español**, then back | Everything translated, choice remembered | ☐ |
| 13 | `./portable/app.sh stop`, then `start` | Data still there | ☐ |
| 14 | Restart the computer, launch again | Data still there | ☐ |
| 15 | Enable LAN (`RADAR_WEB_HOST=0.0.0.0`), open from a phone | Brief readable, tables scroll | ☐ |
| 16 | Disable LAN again | Loopback only | ☐ |
| 17 | **Data → Create a backup** | Zip written, no `.env` inside | ☐ |
| 18 | **Data → Start fresh** (type the phrase) | Safety backup taken, data cleared | ☐ |
| 19 | **Restore** the backup | Everything returns | ☐ |
| 20 | **Data → Support report** | No secrets in it | ☐ |
| 21 | `./portable/scheduler_install.sh`, then `scheduler_status.sh` | Agent loaded, times match the dashboard | ☐ |
| 22 | Leave it overnight | Scheduled scan ran; brief updated | ☐ |
| 23 | `./portable/uninstall.sh --purge` | Agent removed, data removed after confirming | ☐ |
| 24 | Reinstall | Clean first-run state again | ☐ |

## Things most likely to fail, and what to record

- **No Python.** Record exactly what the installer said and what fixed it. This is the single
  most likely blocker on a non-developer machine.
- **Gatekeeper / unsigned app.** The `.app` is not code-signed or notarised. Record the exact
  dialog and the steps that let it run. If this is bad, signing becomes a release blocker.
- **Port 8787 already taken.** `app.sh start` should refuse clearly rather than start a second
  server.
- **A different default browser.** `open` should still work.
- **Timezone.** Confirm the greeting and clock match the wall clock on that machine.

## Sign-off

Only when every line above is recorded may the version move from **release candidate** to
**limited beta**.

| | |
|---|---|
| Tester | |
| Computer / OS version | |
| Date | |
| Result | |
| Blockers found | |
