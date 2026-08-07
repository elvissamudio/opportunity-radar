# User manual

*Written for someone who is not a programmer.*

## What this thing does

While you sleep it checks freelance marketplaces for work, throws away the noise, scores what
is left against **your** skills and rates, and leaves you a one-page brief for the morning.

It is not a job search engine. It is a filter. If it looks at 300 postings and shows you 4,
it is working correctly. An empty brief is a real answer, not a failure.

## Opening it

```bash
./portable/serve.sh
```

Then open <http://127.0.0.1:8787> in your browser. Press `Ctrl-C` in the terminal to stop it.
The dashboard is only reachable from your own computer.

## First run

The very first time you open it, the radar does not know what you can do, so everything
scores near zero and nothing looks actionable. The Morning Brief will say so and link you to
**Set up**. It asks four things — who you are, what you can do, what you charge, and how
established you are on the platforms — and then rescores everything.

Two minutes, once. Skip it and the tool cannot rank anything.

## Candidates and opportunities are not the same thing

This distinction is the whole product.

- A **candidate** is anything a source handed over. A night's scan produces hundreds.
- An **actionable opportunity** is one of the few that survived filtering.

The Morning Brief reports both, separately: *"421 candidates scanned · 9 actionable · 412
rejected automatically."* It will never tell you there are 421 opportunities.

The Opportunities page shows **actionable only** by default. Rejected candidates are kept —
nothing is deleted — and you can switch the view to `Rejected` or `All candidates` to audit
what was thrown away. Do that occasionally: it is how you catch the radar rejecting work you
actually wanted.

## The eight pages

**Morning Brief** — start here. The time where you are, when the radar last looked, a
**SCAN NOW** button, the candidate/actionable/rejected funnel, and the few things worth
opening first with the reason each one is there.

**Opportunities** — the actionable list, with filters: by action, by platform, by search text,
and six sort orders. "Least competition" and "EV / hour" are usually more useful than
"Budget". Switch the view to see rejected candidates.

**Preferences** — what you WANT. Separate from Config, which is what you CAN DO. See below.

**Pipeline** — what you applied to and what happened. This is where you record real outcomes.

**Add Opportunity** — for sites the radar cannot reach on its own. Paste a link, the job
text, or a whole job-alert email. See below.

**Sources** — which sites were checked, which worked, which failed and why, and at what
automation level. Also lists the sites this tool deliberately does *not* read, with the
reason.

**History** — one row per day and per run, so you can see whether the flow of work is getting
better or worse.

**Config** — every setting currently in effect and where it comes from.

## What the score means

A number from 0 to 100, then one of four labels:

| Label | Meaning |
|---|---|
| **APPLY NOW** | Worth writing a proposal today |
| **REVIEW TODAY** | Read it, then decide |
| **WATCH** | Real, but not worth your time right now |
| **IGNORE** | Filtered out — usually wrong skills, no budget, or a blocking requirement |

Three things drive it:

1. **Capability fit multiplies everything.** Work you cannot do scores near zero no matter how
   big the budget. A $13,000 film production job scores 10 for a construction estimator.
2. **Expected value per hour of your time** matters more than the headline budget. A $2,000
   job with 60 competitors can be worth less than a $300 job with 3.
3. **Your preferences** re-rank what is left, and say so in writing on the opportunity itself.

Open any opportunity to see the full breakdown: every component, its weight, its points, the
capability multiplier, the preference effect, and any gate that capped the score.

## What the money numbers mean

The important one is **EV per hour** — dollars earned per hour of *your own* time, counting
the hours you spend on the bids that lose. It is built like this:

```
what we could invoice   what you would realistically charge, never above the client's budget
− platform fee          Freelancer 10%, PeoplePerHour 20%, direct clients 0%
− team cost             only the hours you would actually delegate
= left for your hours
× win probability       = EXPECTED VALUE
÷ (proposal time + your delivery hours × win probability) = EV PER HOUR
```

Two consequences worth understanding:

- **The client's budget is a ceiling, not your revenue.** An $850 posting where you would bid
  $346 is worth 8.5% × $346 minus fees, not 8.5% × $850.
- **A number that is not a project fee gets no expected value at all.** Commission-only
  postings, salaried job listings and "$10 – $100,000" placeholder ranges are labelled as
  such and are not ranked as though they pay. This is deliberate: one ambiguous six-figure
  number used to outrank every real job on the board.

## Honesty about the numbers

Every figure on a detail page is tagged:

| Tag | Means |
|---|---|
| **observed** | The source published it — budget, proposal count, date posted, client spend |
| **estimated** | We derived it by a documented formula — hours, win probability, expected value |
| **assumed** | We had nothing and used a fallback — competition when none is published, platform fee |

Only the first is a fact. Treat estimates as a way to rank things, never as a promise. Verify
before you bid.

## Telling it what you want

**Preferences** is a different question from your capability profile:

| Capability (Config → profile) | Preference (Preferences page) |
|---|---|
| "I know Excel." | "I want Excel work." |
| "I can do research." | "I prefer construction research." |
| "My team can absorb 30 hours." | "Nothing over 8 hours of my own time." |

**Hard constraints eliminate.** Minimum budget, maximum hours of your time, maximum
competitors, no commission-only, no salaried jobs, no on-site, banned keywords. Anything that
violates one leaves the actionable list and says which rule it broke. Leave a number at `0`
to switch that rule off.

**Soft preferences re-rank** without hiding anything: preferred industries, skills, work
types, languages, fixed price, fast payout, delegable, AI-friendly. Every effect is written
on the opportunity — you will see *"Preference: industry you asked for: construction"* in its
reason list. Nothing moves silently.

Saving preferences rescores everything immediately, so you see the effect at once.

## Marking what you do

On any opportunity:

- **Mark reviewed** — you have looked at it.
- **Save** — keep it visible.
- **Applied** — records today's date.
- **Interview** — the client replied and wants to talk.
- **Ignore** — hide it, and stop it appearing in future briefs.
- **Record WON / LOST** — fill in the contract amount, your actual hours, revenue and platform
  fees first.

**Recording real outcomes is the most valuable thing you can do with this tool.** Once enough
rows exist, the Pipeline page compares what the model *predicted* against what you *actually*
earned. That is the number that tells you whether the scoring is worth trusting.

## Making it match you better

Edit `~/.opportunity-radar/profiles/default.json`, then run:

```bash
python3 -m radar rescore
```

If the brief is full of irrelevant work → add terms to `skills.avoid`, and make
`skills.strong` more specific (phrases, not single words).

If the brief is always empty → your `skills.strong` may be too narrow, your
`rates.min_fixed_price_usd` too high, or `RADAR_QUERIES` may not match how clients actually
word their postings.

## Running a scan yourself

```bash
./portable/run.sh                 # normal scan
./portable/run.sh --limit 10      # smaller and faster
python3 -m radar brief            # reprint the last brief in the terminal
```

## Checking the overnight job

```bash
./portable/scheduler_status.sh
```

Shows whether the agent is loaded, when it runs, and the last log lines.

## Did a source fail?

The Morning Brief shows a yellow warning listing which source failed and why, and the Sources
page has the detail. **One source failing never stops the others** — the run completes with
whatever worked.

## Adding opportunities by hand

Some sites cannot be read automatically: Workana and Contra need a signed-in browser, and
Upwork needs an approved API key. They are marked **ASSISTED** on the Sources page.

You do not have to analyse those jobs — you only have to introduce them. Open **Add
Opportunity** and use one of three tabs:

- **Link** — paste the job URL. The page is fetched only if `robots.txt` allows it; otherwise
  the URL alone is stored and you can fill in the rest.
- **Pasted text** — copy the job description straight from the site.
- **Job-alert email** — paste a whole alert email. Every job in it is extracted separately,
  checked against what you already have, and scored.

The radar works out the title, budget, currency, fixed or hourly, proposal count and how long
ago it was posted. Anything you type into the form wins over what it guessed. The result is
scored exactly like an automated find and appears in the same lists.

Pasting the same job twice does not create a duplicate.

## Reading it on your phone

By default the dashboard only answers on the computer running it. To open it from a phone on
the same WiFi, set this in `~/.opportunity-radar/.env`:

```
RADAR_WEB_HOST=0.0.0.0
```

Restart `./portable/serve.sh` and it prints both addresses; the Config page shows them too.

**Only do this on a network you trust.** There is no password. Never forward the port or
expose it to the internet.

## Changing the language

English and Spanish. Use the switch in the top-right corner — it is remembered. To set the
default for a fresh install, put `RADAR_LANG=es` in your `.env`.

## Stopping it

```bash
./portable/scheduler_remove.sh    # stop the nightly job, keep everything else
./portable/uninstall.sh           # same, plus tidy up
```
