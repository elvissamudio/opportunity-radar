# Source policy

*How Opportunity Radar decides whether it may read a source automatically, and what it does
when it may not. Last audited **2026-08-06** against v0.3.1-rc1.*

## The rule

> **Publicly viewable is not the same as authorised for automated commercial extraction.**

`robots.txt` is a crawler convention. A site's Terms of Use are the thing a customer agrees
to. They can disagree with each other, and when they do, this product follows the terms.

That is not caution for its own sake. This tool is meant to be sold. Shipping a paying
customer a connector that violates a site's terms hands them the liability, on our
recommendation, without telling them. So a source that cannot be read automatically is not
dropped — it is reclassified, and the hand-off workflow is made good enough to use.

## What each label means

| Level | Meaning | Human effort |
|---|---|---|
| **AUTO** | Official API or feed, no credentials. Runs unattended forever. | none |
| **CONNECTED** | The customer supplies their own API key once, then it runs unattended. | one-time |
| **ASSISTED** | A feed exists and the customer is signed in to it; they hand items over. | per item |
| **MANUAL** | Nothing pollable — by technology or by terms — but a pasted listing is still a real opportunity. | per item |
| **UNAVAILABLE** | Investigated and rejected. Kept in the registry with the reason. | none |

Everything that reaches the database is normalised, deduplicated and scored identically. An
opportunity pasted in by hand is not a second-class citizen; it simply arrived differently.

## Evidence classes used below

- **OBSERVED** — we fetched it and saw it, on the date given.
- **ESTIMATED** — our judgement, from observed facts.
- **ASSUMED** — we could not verify it and are saying so.

**No statement here is legal advice, and none of it is a legal conclusion.** Where terms were
read, what is recorded is what the published text says. Where they could not be read, that is
recorded too. Before selling into a new market, have a lawyer review the sources you enable.

---

## Matrix

| Source | Access | Automation | API / feed | robots.txt | Attribution | Credentials | Published restriction found | How the product handles it | Data quality | Verified |
|---|---|---|---|---|---|---|---|---|---|---|
| **Freelancer.com** | Official API | AUTO | yes, public | 200, permits | not required | no | none found in materials reviewed | Scanned nightly | High — real bid counts, budgets, currency | 2026-08-06 |
| **PeoplePerHour** | Public HTML | AUTO | no | 200, permits the paths used | not required | no | none found in materials reviewed | Scanned nightly, politeness delay | Medium — proposal counts, budgets | 2026-08-06 |
| **Remote OK** | Official API | AUTO | yes, public | 200, permits | **required** — followable link back | no | attribution condition | Scanned nightly; attribution rendered in the dashboard footer | Medium — mostly employment | 2026-08-06 |
| **We Work Remotely** | Official RSS | AUTO | yes, 6 category feeds | 200, `Allow: /` | **requested** | no | published for redistribution | Scanned nightly; attribution rendered | Medium — mostly employment | 2026-08-06 |
| **Hacker News** | Official Algolia API | AUTO | yes, public | 200, permits | not required | no | none found | Scanned nightly | Low volume, high value — direct clients | 2026-08-06 |
| **Upwork** | Official API | CONNECTED | yes, key required | disallows `/nx/`, `/jobs/rss` | per their terms | **customer's own** | API not offered for commercial redistribution; scraping paths disallowed | Ships disabled. Customer adds their own `UPWORK_CLIENT_ID` / `UPWORK_CLIENT_SECRET`. **We never distribute a shared credential.** | High if enabled | 2026-08-05 |
| **Workana** | Login / JS-rendered | ASSISTED | no | 200, permits `/jobs` | — | no | — (technical blocker, not a terms blocker) | Paste URL or text into Add Opportunity | High for LATAM Spanish market | 2026-08-05 |
| **Contra** | JS-rendered | ASSISTED | no | 200 | — | no | — (technical blocker) | Paste into Add Opportunity | Medium | 2026-08-05 |
| **LinkedIn** | — | MANUAL | no | restrictive | — | no | terms prohibit scraping; aggressive anti-automation | Paste into Add Opportunity | High but unreachable automatically | 2026-08-05 |
| **Fiverr (buyer requests)** | — | MANUAL | no | — | — | no | seller listings are the wrong side of the market | Paste a buyer request only | Low | 2026-08-05 |
| **Konzerta (Panama)** | Public HTML | **MANUAL** | none found; `/api/candidates/jobs` → 403 | **200, permits** (5 sitemaps published) | — | no | **YES — terms prohibit automated navigation. See below.** | Paste into Add Opportunity | High for Panama, mostly employment | 2026-08-06 |
| **Remotive** | Public API | UNAVAILABLE | yes, but broken | **`Disallow: /api/*`** | required | no | no redistribution to job platforms; ~4 requests/day | Rejected — see below | Very low (31 stale rows) | 2026-08-06 |
| **Jobicy** | Public API | UNAVAILABLE | yes, good | **`Disallow: /api/`** (RSS path clean) | required | no | no redistribution; max 1 poll/hour | Rejected — see below | Good API, wrong content | 2026-08-06 |

---

## Konzerta — the case worth reading

**Classification: MANUAL.** This is the source where the easy answer and the right answer
differ, so the evidence is recorded in full.

**OBSERVED, 2026-08-06:**

- `https://www.konzerta.com/robots.txt` → **HTTP 200**. It disallows only a handful of
  pagination and query-parameter patterns (`/*recientes=true`, `/*?localidades=*`, …) and
  **permits the job listing paths**. It publishes five sitemaps, including
  `sitemap_avisos_bum.xml` — 520 KB of live job URLs.
- `https://www.konzerta.com/api/candidates/jobs` → **HTTP 403**.
- The public terms pages are client-side rendered; `terminos-y-condiciones.html` returns a
  React shell with 56 characters of text.
- `https://www.konzerta.com/empresas/terminosyCondiciones` → **HTTP 200, server-rendered,
  28,769 characters**. Among the prohibited conduct:

  > "El uso o intento de uso de cualquier máquina, software, herramienta, agente u otro
  > mecanismo para navegar o buscar en este Sitio Web que sean distintos a las herramientas
  > de búsqueda provistos por KONZERTA en este Sitio Web."

  *(Using or attempting to use any machine, software, tool, agent or other mechanism to
  navigate or search this website, other than the search tools provided by KONZERTA.)*

  And on the content itself:

  > "El uso, adaptación, modificación, supresión, reproducción y/o comercialización no
  > autorizada del Contenido puede encontrarse penado por la legislación vigente."

**So: a crawler would work, and the published terms say not to build one.** robots.txt is
permissive and technically nothing stands in the way. That is precisely the situation the
rule at the top of this document exists for.

**ESTIMATED:** Konzerta is the highest-value Panama source available to this product —
Panama's main employment board, in the market where a LATAM operator has the strongest
position. Losing automated access costs real coverage.

**ASSUMED:** we could not read the candidate-side terms page (client-rendered) and are
treating the employer-side terms as representative of the site's position. We did not
contact Konzerta to ask for an authorised feed.

**Handling.** Konzerta is a first-class MANUAL source. Browse it yourself, then paste the URL
or the listing text into **Add Opportunity** — the radar extracts title, budget, currency,
type and posting age, deduplicates it against everything else, and scores it identically. The
hand-off is the workflow, not a consolation prize.

**Recommendation.** Do not build a Konzerta scraper. If Panama coverage becomes commercially
important, the correct next step is to **ask Jobint/Bumeran for an authorised feed or
partner API** — that is a conversation, not an engineering task. Should one be granted, this
becomes a single new collector file and a one-line registry change.

## The wider Jobint / Bumeran ecosystem

Konzerta is part of a group that also operates **Bumeran** (Argentina, Mexico, Peru, Chile,
Venezuela), **Laborum** and **Multitrabajos**. **OBSERVED:** they share the same platform —
`bumeran.com.ar/terminos-y-condiciones.html` is the same client-rendered React shell, and
Konzerta's sitemaps carry a `_bum` suffix.

**ESTIMATED:** one authorised integration with the group would plausibly unlock several
Latin American markets at once, and one prohibited scraper would violate several sets of
terms at once. That symmetry is the reason to treat this as a partnership question rather
than a scraping question.

**Not audited individually:** Bumeran, Laborum and Multitrabajos were not separately verified.
Do not assume this document covers them.

## Other LATAM sources — research only, not implemented

| Source | What we OBSERVED | Status |
|---|---|---|
| **Computrabajo (PA)** | `robots.txt` → **HTTP 403** even with a normal browser user-agent. Cloudflare-fronted. | **Not audited further.** A 403 on robots.txt means we could not read their crawler policy at all, so we cannot claim it permits anything. Not implemented. |
| **Encuentra24** | Not audited. | Unknown. Classified nowhere; do not enable. |
| **Tecoloco** | Not audited. | Unknown. Classified nowhere; do not enable. |

These were deliberately left unfinished rather than guessed at. Source count is not the
metric — a source that adds candidates without adding actionable opportunities makes the
product worse, because the customer pays attention tax on noise the radar exists to remove.

## Why Remotive and Jobicy were rejected

Both are free, both work, and both were still rejected — on content, not on engineering.

- **Remotive:** the public API returns the same **31 jobs** regardless of parameters (six
  requests, byte-identical payloads) while the site advertises 125,401 and sells a private
  API from $5k/month. Listings 4 days–4 weeks stale. `robots.txt` disallows `/api/*`.
- **Jobicy:** genuinely well-built — real filters, numeric salary fields, same-day freshness.
  But in a 100-job sample: **93 full-time, 7 part-time, 0 contract, 0 freelance**, and the
  freelance-filtered RSS feed returns zero items. `robots.txt` disallows `/api/`.

Since v0.3.0 the radar refuses to score an annual salary as a project fee. Every listing from
either board would be collected, normalised, scored and then rejected — pure candidate volume
with no increase in actionable opportunities.

## Attribution obligations we actually honour

Remote OK and We Work Remotely both ask for a followable link back. These are rendered in the
dashboard footer on every page, in the README, and on the product website. **They are not
removed from marketing screenshots to make them look cleaner** — the attribution is a
condition of use, not decoration.

## Re-auditing

Terms change. Re-run this audit before any commercial release, and whenever a source starts
failing in a way that looks like a block rather than an outage. The checks are:

1. `curl -A "OpportunityRadar/<version>" https://<host>/robots.txt` — read it with *our*
   user-agent, never Python's default (that mistake once excluded two legitimate sources).
2. Fetch the published terms and search for: `robot`, `spider`, `scrap`, `automat`,
   `software`, `agente`, `máquina`, `herramienta`, `comercial`.
3. Look for an official API, feed or partner programme before concluding anything.
4. Record the date and the HTTP status. Undated compliance research is worthless.
