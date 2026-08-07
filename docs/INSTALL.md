# Install

## What you need

- **macOS** (scheduling uses launchd). The application itself also runs on Linux; only the
  scheduler scripts are macOS-specific — see `ADMIN_GUIDE.md` for the cron equivalent.
- **Python 3.9 or newer.** Check with `python3 -V`. If missing: `brew install python3`.
- **Nothing else.** No pip packages, no virtualenv, no database server, no Node, no Docker.
  The whole application uses the Python standard library only. This is deliberate: it is what
  makes the tool installable on someone else's machine in under a minute.

## Install

```bash
git clone <repository-url> opportunity-radar     # or copy the folder
cd opportunity-radar

./portable/diagnose.sh          # 1. is this machine capable?
./portable/install.sh           # 2. install
# 3. edit your capability profile (see below) — this is the important step
./portable/verify.sh            # 4. prove it works
./portable/run.sh               # 5. first collection
./portable/serve.sh             # 6. open the dashboard
./portable/scheduler_install.sh # 7. let it work overnight
```

`install.sh` is safe to re-run. It never overwrites an existing `.env` or profile.

## What the installer does

1. Finds a Python 3.9+ interpreter (or fails with a clear message).
2. Detects the platform and warns if scheduling will not be available.
3. Confirms no third-party dependencies are needed.
4. Creates your data directory: `~/.opportunity-radar/` (database, logs, profile, config).
5. Copies `.env.example` → `~/.opportunity-radar/.env` **only if it does not already exist**.
6. Creates the SQLite database and your editable capability profile.
7. Runs an offline self-check.

Nothing is written outside your home directory and the application folder. No `sudo`. No
system-wide changes. No secrets are copied anywhere.

## Step 3 is the one that matters

Open `~/.opportunity-radar/profiles/default.json` and make it describe **you**:

- `location.country` / `country_code` / `region` — drives eligibility filtering.
- `skills.strong` — the phrases that mean "this is my work". **Prefer multi-word phrases.**
  A single generic word like `budget` will match a film production brief; `budget vs actual`
  will not.
- `skills.avoid` — work you do not want, at any price.
- `rates` — your floor, your public rate, and the effective hourly you are aiming for.
- `team` — used to estimate delivery cost and therefore margin.
- `constraints` — hard filters (max competing proposals, licence work, location locks).

Then re-score everything already collected:

```bash
python3 -m radar rescore
```

Scores are computed from your profile. Change the profile without re-scoring and the
dashboard will keep showing numbers from the old one.

## Configuration

Everything else lives in `~/.opportunity-radar/.env`. Every setting is documented in
`.env.example`. Common ones:

| Setting | Meaning |
|---|---|
| `RADAR_TIMEZONE` | Your timezone, used for the brief date and the schedule |
| `RADAR_WEB_PORT` | Dashboard port (default 8787) |
| `RADAR_SOURCES` | Which collectors run |
| `RADAR_QUERIES` | Search terms sent to sources that support querying |
| `RADAR_SCHEDULE` | Nightly run times, e.g. `02:00,05:30` |
| `RADAR_THRESHOLD_APPLY` | Score at which something becomes "APPLY NOW" |

Environment variables always beat the `.env` file, so you can override anything for a single
command without editing files.

## Moving it to another computer

```bash
# on the old machine
cp -R ~/.opportunity-radar /path/to/backup      # your data
# on the new machine
git clone <repository-url> opportunity-radar
cd opportunity-radar && ./portable/install.sh
cp -R /path/to/backup/. ~/.opportunity-radar/   # restore data (optional)
./portable/verify.sh
./portable/scheduler_install.sh
```

The database is a single SQLite file with no absolute paths inside it, so it moves cleanly.
To start fresh instead, skip the restore step.

## Installing it for somebody else

Nothing in the code refers to the original author, their machine or their skills. To hand
this to another person:

1. Give them the folder (or repository URL).
2. They run `./portable/install.sh`.
3. They edit **their** profile at `~/.opportunity-radar/profiles/default.json`.

That is the whole handover. Verify it yourself with `./portable/verify.sh`, which includes a
portability check that fails if any developer path, username or credential has crept into the
runtime code.

## Uninstall

```bash
./portable/uninstall.sh            # removes the scheduled agent, keeps your data
./portable/uninstall.sh --purge    # also deletes ~/.opportunity-radar (asks for confirmation)
rm -rf opportunity-radar           # remove the application itself
```

---

## Clean-install checklist

Run this on a machine that has never had the radar. Everything must pass without editing a
single file inside the repository.

| # | Step | Expected |
|---|---|---|
| 1 | `./portable/install.sh` | No errors. Creates `~/.opportunity-radar/` with `logs/` and `profiles/`. |
| 2 | `python3 -m radar portability-check` | "No hardcoded user paths or credentials found." |
| 3 | `python3 -m radar doctor --offline` | Reports the home, database, both profile paths, preferences, timezone, next scheduled scan, schema version and `AI: No AI configured - all core features work`. |
| 4 | `python3 tests/run_tests.py` | All tests pass. Uses a throwaway home; never touches real data. |
| 5 | `./portable/serve.sh` then open the dashboard | Morning Brief loads and says the radar does not know what you can do yet, linking to **Set up**. |
| 6 | Fill in **Set up** | Saves to `~/.businesscore/profile.json` and rescores. The warning disappears. |
| 7 | Press **SCAN NOW** | Per-source progress, then "N candidates scanned · N actionable · N rejected". |
| 8 | Open **Preferences**, change one value, save | "Preferences saved. Existing opportunities were rescored." |
| 9 | Open an opportunity | Economics section shows basis, billable amount, platform fee, EV, and OBSERVED / ESTIMATED / ASSUMED badges. |
| 10 | Switch the language to Español | Every page renders in Spanish; the choice survives a restart. |
| 11 | Open the dashboard on a phone (optional, needs `RADAR_WEB_HOST=0.0.0.0`) | Brief and detail pages readable; tables scroll rather than pushing the page sideways. |
| 12 | `./portable/scheduler_install.sh` then `./portable/scheduler_status.sh` | Agent loaded, times listed, matching the "next scheduled scan" the dashboard shows. |
| 13 | `./portable/uninstall.sh --purge` | Removes the agent and, after confirming, the data directory. |

### Simulating a clean install without a second computer

Point the two home directories somewhere empty. This is a strong local simulation — it proves
nothing is read from the developer's account — but it is **not** a real second-machine test,
because the Python installation and the OS are still shared.

```bash
export RADAR_HOME=/tmp/radar-clean
export BUSINESSCORE_HOME=/tmp/radar-clean-bc
python3 -m radar init
python3 -m radar doctor --offline
python3 -m radar serve --port 8799
```

Delete both directories afterwards to discard the simulated install.

## Upgrading

```bash
git pull                    # or replace the folder
./portable/update.sh
./portable/verify.sh
```

The database migrates itself on the next connection. Migrations are **additive only** — they
add columns and indexes, never drop or rename — so opportunities, runs and recorded outcomes
survive an upgrade untouched. New columns stay empty until the next scan or a manual
`python3 -m radar rescore`.

After upgrading to 0.3.0, run once:

```bash
python3 -m radar rescore
```

Scores from before 0.3.0 were produced by the older economic model. Rescoring rebuilds every
figure with the corrected one; nothing is deleted and your recorded outcomes are not touched.
