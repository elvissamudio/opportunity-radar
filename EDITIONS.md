# Editions — architecture notes

*Forward-looking notes only. **Nothing here is implemented, no billing exists, and no feature is
artificially restricted today.** Everything currently in the product is available to everyone who
has it.*

The purpose of this document is to check that the architecture does not *prevent* these packagings
later — not to build them now.

## RADAR CORE — what ships today

Single user, one machine, no AI required.

Scanning · deduplication · filtering · expected-value scoring · capability profile · preferences ·
Morning Brief · Opportunities · pipeline · history · sources · backup/restore · bilingual UI.

This is the product. Everything below only ever *adds*.

## RADAR PRO — optional AI enhancement (not built)

Bring your own key. Candidate features:

- Semantic matching beyond keyword phrases
- Better extraction from pasted listings
- Draft proposals and application checklists
- Plain-language explanation of requirements and risks

**Architecture check — passes.** `radar/ai.py` already separates `CORE` from `AI_ENHANCED`,
`requires_ai()` degrades to a no-op rather than an error, provider detection touches no network,
and a test fails if any runtime module imports an AI SDK. Adding Pro features means adding
`AI_ENHANCED` functions; it does not mean restructuring anything.

## RADAR TEAM — multiple people (not built, not started)

Several profiles, assignment, shared pipeline, per-person conversion analytics, optional sync.

**Architecture check — mostly passes, with one honest gap.**

Passes:
- The capability profile is already a separate, swappable file, and `BUSINESSCORE_HOME` /
  `RADAR_HOME` already isolate one install from another. Two profiles ranking the same candidate
  data differently has been tested end-to-end.
- Preferences are per-install and separate from capability.
- SQLite migrations are additive; a `profile_id` column would be a v3 migration, not a rewrite.
- The web layer is stateless apart from a language cookie.

Gap:
- `user_state` is keyed on `internal_id` alone, so outcomes are per-opportunity, not
  per-person. Team would need `(internal_id, profile_id)`. That is a schema change, and it is
  cheaper to do before there is a lot of outcome data than after.
- There is no authentication of any kind. LAN mode has no password. Team implies multi-user
  access, which implies auth, which is a genuine piece of work — not a flag.

## Coupling audit

| Could it be coupled to… | Status |
|---|---|
| One user | Mostly no — profile, preferences and home directory are all swappable. `user_state` is the exception. |
| One machine | No. Paths are derived; a backup moves cleanly. Verified in an isolated environment. |
| One AI provider | No. Six providers behind one interface, none required. |
| One configuration | No. Every setting resolves env → `.env` → documented default. |
| One language | No. Every user-facing string goes through the translator, including scoring explanations. |

## Deliberately not decided

Pricing, packaging boundaries and whether Team is worth building at all. Those are decisions for
after the product has real outcome data behind it — which is the point of the next phase, not this
one.
