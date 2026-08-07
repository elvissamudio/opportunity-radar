# Product positioning

*Copy for a future commercial listing. No price is set yet. Every claim here must stay true of
the shipping product — if a feature is removed, this file changes with it.*

## One-line pitch

**Opportunity Radar shows you the few freelance and consulting opportunities actually worth your
time, and explains why.**

## Short description (≤300 characters)

Local-first opportunity intelligence. It scans freelance, contract and consulting sources, filters
out the noise, and ranks what is left by what it pays per hour of *your* time — with the reasoning
shown. Runs on your computer. AI optional. English and Spanish.

## Long description

A job board is optimised to show you everything. That is the wrong objective when your scarcest
resource is your own attention.

Opportunity Radar runs on your own computer, checks the sources you enable, and does the reading
for you. Each morning it leaves a single page: how many candidates it looked at, how many survived
filtering, and the few worth opening — each with the reason it is there, what you could
realistically invoice, how many hours of your own time it needs, and what that works out to per
hour.

The ranking is built on one number: **expected value per hour of your own time**, counting the
hours spent on bids that lose. It prices what you would actually charge rather than the client's
ceiling, subtracts the platform's cut and any delegated cost, and refuses to score a commission-only
posting or a salaried job listing as though it were a project fee.

Every figure is tagged **observed**, **estimated** or **assumed**, so you always know which numbers
are facts and which are the model's opinion.

Nothing leaves your computer except the requests to the sources you turned on. There is no account,
no cloud, no telemetry. AI is optional and off by default — with no provider configured, everything
above still works.

## Key benefits

1. **Get your morning back.** Read one page instead of four hundred postings.
2. **Rank by what you actually earn per hour**, not by headline budget.
3. **See the reasoning.** Every score shows its components, its gates and its preference effects.
4. **Know what is a fact.** Observed / estimated / assumed, on every number.
5. **Tell it what you want.** Hard constraints eliminate; soft preferences re-rank and say so.
6. **Keep your data.** One SQLite file on your machine. Back it up, move it, delete it.
7. **No AI required.** Optional, bring-your-own-key, local models preferred.
8. **Works in English and Spanish**, including the explanations.

## Feature list

- Automatic scanning of five sources; on-demand **Scan Now** with live per-source progress
- Deduplication within and across platforms
- Expected-value ranking with a fully documented money model
- Compensation-basis detection: fixed, hourly, salary, commission, unknown
- Capability profile shared across BusinessCore apps; editable preferences per install
- Morning Brief with candidate/actionable/rejected funnel and local-time context
- Provenance tagging on every figure
- Pipeline tracking: applied → interview → won / lost / withdrawn / no response, with hours and revenue
- Backup, restore, start-fresh, and a support report with no secrets in it
- Phone access over your own Wi-Fi, off by default
- Bilingual interface, first-run wizard, source compliance matrix

## Ideal customer

- Freelancers and small consultancies who bid for project work
- Operators whose time is the constraint, not their skill
- People who already win work but waste hours finding it
- Bilingual EN/ES operators, particularly in Latin America
- Anyone who wants their pipeline data on their own machine

## Who it is *not* for

- People looking for a full-time salaried job — it deliberately does not rank those as project work
- Anyone wanting an auto-apply bot; it prepares the decision, you write the proposal
- Recruiters sourcing candidates — this is the other side of the market
- Teams needing shared multi-user access today (see [EDITIONS.md](EDITIONS.md))
- Anyone expecting guaranteed income. It improves how you choose; it does not win work for you.

## The comparison

| A traditional job board | Opportunity Radar |
|---|---|
| "Here are 500 jobs." | "Here are the 3 most worth your time today." |
| Sorted by recency or relevance | Ranked by expected value per hour of *your* time |
| The budget is the headline | What you could realistically invoice, after fees |
| No idea why anything is ranked where it is | Every component, gate and preference effect shown |
| Your data on their servers | One SQLite file on your computer |

*No comparison is drawn against any named competitor, and none is implied.*

## AI, stated precisely

AI is **optional and off by default**. With no provider configured you get scanning, deduplication,
filtering, scoring, preferences, the Morning Brief, pipeline and history — the whole core product.

If you add your own key (OpenAI, Anthropic, Gemini, Ollama or LM Studio), it is used only for
enhancements. Your key stays on your computer; local runtimes are preferred so text does not leave
the machine unless you choose that. We never ship our own key and never charge you for tokens.

## Privacy, stated precisely

Opportunity Radar is local-first. Your database, profile and preferences live on your computer.
There is no account, no telemetry and no analytics.

It is **not** true that "nothing ever leaves your computer": scanning makes requests to the job
sources you enable, and if you configure an AI provider, content you send to it is governed by that
provider. Both are things you turn on. See [PRIVACY.md](portable/PRIVACY.md).

## System requirements

macOS 11+ or Linux · Python 3.9+ · ~50 MB disk · no GPU, no server, no subscription.

## FAQ

**Does it apply to jobs for me?** No. It decides what is worth your attention and explains why.

**Do I need an OpenAI key?** No. The whole core product runs with no AI at all.

**Where is my data?** `~/.opportunity-radar/`, on your machine. Back it up or delete it whenever
you like.

**Does it work in Spanish?** Yes, including the scoring explanations.

**Can I use it from my phone?** On your own Wi-Fi, if you enable it. There is no password, so it is
local-network access, not internet access.

**Why did it show me nothing today?** Because nothing cleared the bar. That is a real answer. If
your own rules caused it, the brief says so and links to them.

**Why isn't [site] included?** Some sites' terms prohibit automated access. Rather than build a
scraper anyway, those are reclassified so you hand listings over manually. See
[SOURCE_POLICY.md](SOURCE_POLICY.md).

**Will it make me money?** Unknown, and anyone who tells you otherwise is guessing. It improves how
you choose what to bid on. Whether that converts is measured on your own Pipeline page.
