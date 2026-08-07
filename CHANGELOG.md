# Changelog

All notable changes to Opportunity Radar. The full engineering detail for each release lives in
[portable/CHANGELOG.md](portable/CHANGELOG.md).

## 0.3.1-rc1 — 2026-08-06 — release candidate

Commercialisation and portability. No new scoring features; this release turns a working
internal tool into something a stranger can install, run and trust.

### Fixed — found by testing the product as a new customer

- **A translation placeholder named `lang` collided with the translator's own argument and made
  every source in a scan fail.** It only triggered when a customer set a language preference, so
  it was invisible on the developer's machine and fatal on a new install. The renderer now
  applies parameters as data, and a test renders every placeholder in every language.
- **The shipped example profile was the developer's real one** — Panama, their rates, their
  construction speciality. A new customer inherited it silently. The example is now a neutral,
  clearly-labelled fictional profile, the real one moved to a test fixture, and `doctor` reports
  a non-zero exit until you replace it with your own.
- **Search queries were hardcoded to the first user's trade.** A bookkeeper's install searched
  job boards for "quantity takeoff". Queries are now derived from your own capability profile
  unless you pin `RADAR_QUERIES` yourself.
- **"0 actionable" was a dead end.** When everything is filtered out, the brief now says how many
  were rejected *by your own rules* and links straight to the rejected view and your preferences.
- **Database indexes could abort an upgrade** on an unusually old database. They are built after
  the migration now, one at a time, and a failed index costs an index rather than the upgrade.

### Added

- **Start / stop / status** (`portable/app.sh`) and a double-clickable **Opportunity Radar.app**
  for macOS. No Terminal window stays open. `status` reports the dashboard, LAN exposure and the
  scheduler separately, because stopping the dashboard does not stop scheduled scanning.
- **Backup, restore and start-fresh**, from the dashboard or the CLI. Backups exclude `.env`.
  Restore backs up the current state first. Reset deletes only named files inside the radar's own
  home, and only after you type `DELETE MY DATA`.
- **Support diagnostic report** — versions, paths, schema, source health, scheduler state,
  recent errors. Contains no API keys, no passwords and no opportunity text.
- **Reproducible release build** (`./build_release.sh`) producing `dist/*.zip` plus `SHA256SUMS`.
  It refuses to build if a credential-shaped string, an absolute user path or any user data is
  found in the staged tree.
- **Brand identity** — original radar-sweep mark, wordmark, app icon, favicon and social preview.
- **Konzerta (Panama)** added as a MANUAL source with the evidence recorded, and
  **`SOURCE_POLICY.md`**: a full compliance matrix separating what was observed from what was
  estimated or assumed.
- Product README, static product website, marketing copy, editions roadmap, licence notice and a
  draft EULA clearly marked as needing legal review.

### Changed

- `risk` and the money notes are now bilingual like every other explanation; no generated English
  prose remains in the Spanish interface.
- Version is a single source of truth: UI, CLI, diagnostics, installer and release archive all
  read `config.VERSION`.

### Tests

182 passing (was 178), including regressions for every bug above.

## 0.3.0 — 2026-08-06

Operational hardening.

- **Corrected the economic model.** Expected value was `win_probability × the client's budget
  midpoint × margin`, and margin was ~1.0 for a solo operator — so EV was effectively
  `win_probability × whatever the client typed`. A $10–$100,000 commission listing ranked first
  on the dashboard. EV is now `win probability × (what we could invoice − platform fee − team
  cost)`, and salaried, commission-only and placeholder-range listings get no EV at all.
- **Scan Now** — on-demand scanning with live per-source progress, a cross-process lock, and
  honest partial-failure reporting.
- **Candidates vs actionable opportunities** — the brief reports both separately and the
  Opportunities page defaults to what is worth attention.
- **Editable preferences** — hard constraints that eliminate, soft preferences that re-rank, each
  explaining itself on the opportunity.
- **Provenance** — every figure tagged OBSERVED, ESTIMATED or ASSUMED.
- **Local time everywhere** — stored in UTC, displayed in your timezone; the greeting follows
  your clock rather than the server's.
- First-run wizard, outcome capture for real learning, responsive pass, schema v2 migration.

## 0.2.0 — 2026-08-05

Source expansion; five automation levels; assisted ingestion; bilingual interface; shared
capability profile. See [portable/CHANGELOG.md](portable/CHANGELOG.md).
