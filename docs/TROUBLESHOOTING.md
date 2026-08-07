# Troubleshooting

Start with `./portable/diagnose.sh` — it checks the interpreter, permissions, the database,
the profile and live reachability of every enabled source, then prints a problem list.

---

**`Python 3.9 or newer is required`**
`brew install python3`, or point at a specific interpreter:
`echo 'RADAR_PYTHON=/opt/homebrew/bin/python3' >> ~/.opportunity-radar/.env`

**`Address already in use` when starting the dashboard**
Something else holds port 8787. Use another: `./portable/serve.sh --port 8899`, or set
`RADAR_WEB_PORT` in `.env`. Find the culprit with `lsof -nP -iTCP:8787 -sTCP:LISTEN`.

**The dashboard says "No scan yet"**
Nothing has been collected. Run `./portable/run.sh`.

**The brief is empty — "nothing cleared the review threshold"**
Usually correct behaviour: nothing matched you well enough. If it happens every day:
- your `skills.strong` may be too narrow, or too generic to match anything specific;
- `rates.min_fixed_price_usd` may be above what these markets pay;
- `RADAR_QUERIES` may not use the words clients actually use;
- lower `RADAR_THRESHOLD_REVIEW` temporarily to see what is just below the line.

After any profile change: `python3 -m radar rescore`.

**The brief is full of irrelevant work**
Add terms to `skills.avoid`, and make `skills.strong` more specific — multi-word phrases, not
single words. `budget` matches a film production brief; `budget vs actual` does not. Then
re-score.

**Scores did not change after I edited my profile**
Scores are stored, not computed on page load. Run `python3 -m radar rescore`.

**A source shows FAILED**
Look at the Sources page or `~/.opportunity-radar/logs/radar.log` for the reason.
- `robots.txt disallows` — intentional, that source will not be read.
- `HTTP 403/410` — the site changed or blocks the request. Nothing to fix locally.
- `HTTPError`/timeout — usually transient; the next run retries.
The run always completes with whatever other sources returned.

**All sources fail at once**
Almost always local networking. Check with:
`curl -sI https://remoteok.com/api | head -1`

**Freelancer returns fewer results than expected**
It returns the most recent active projects matching each query. Add terms to `RADAR_QUERIES`
or raise `RADAR_MAX_ITEMS_PER_QUERY`.

**PeoplePerHour returns nothing**
Its markup changed. The collector uses HTML pattern matching, which is inherently more fragile
than an API — this is expected maintenance, and it is why the failure is isolated.
Fix the patterns in `radar/collectors/peopleperhour.py`.

**The nightly job did not run**
```bash
./portable/scheduler_status.sh
```
- Not loaded → `./portable/scheduler_install.sh`
- Loaded but nothing happened → the Mac was asleep or off. launchd runs the job at next wake;
  a powered-off machine misses that slot.
- Check `~/.opportunity-radar/logs/scheduler.err.log`.

**`launchctl load` fails with "Operation not permitted"**
Grant your terminal Full Disk Access (System Settings → Privacy & Security), or install the
plist manually — `scheduler_install.sh` prints its path.

**`database is locked`**
A scan and the dashboard wrote at the same moment. WAL mode plus a 30s timeout normally
handles it; if it persists, stop the dashboard during scans.

**Duplicates in the list**
Report it. Deduplication is by `internal_id` (platform + external id) and by content
fingerprint across platforms, and there are tests for both. See existing cross-platform
matches with:
```bash
python3 -c "from radar import db,dedupe; c=db.connect(); db.init(c); print(dedupe.find_existing_duplicates(c))"
```

**I want to start over**
```bash
rm ~/.opportunity-radar/radar.sqlite3
python3 -m radar init
```
Your profile and `.env` are kept.

**Verify fails on `portability-check`**
Runtime code contains an absolute user path or something that looks like a credential. The
output names the file and line. Move it into `config.py` (env var + default) or into `.env`.
