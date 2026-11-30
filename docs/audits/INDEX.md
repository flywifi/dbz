# Audit-obligation ledger

The regulatory-phase closing gate (`protocol-layer/quality-gates.md`) requires an
adversarial-audit document from any phase that changes regulatory-currency data
(`feed_registry.json`, `anticipated_updates.json`, `framework_changelog.json`, or regulatory
claims in `docs/`). **This ledger exists because the gate failed twice with no list to look
at** — phases 34 and 35 both shipped without their audits, and both misses were discovered by
later archaeology, not by inspection of any record. A phase that creates an obligation adds
its row here in the same change; an unfilled obligation is a visible **GAP** row, never a
silent absence.

Honest label: this remains procedural — no clean CI-evaluable hook exists without git-history
heuristics. The corrective is visibility, not automation.

| Phase | Regulatory writes (commits) | Audit owed? | Audit document | Status |
|---|---|---|---|---|
| 32 | CMMC absorption, HIPAA refresh, 76-record backfill (`c1f5f3b`, `1a8ca33`, `075dc74`, `670d9a2`) | YES | `phase-32-adversarial-audit.md` | satisfied |
| 33 | none (read-only audit of phase 32) | no | — (it is itself an audit) | n/a |
| 34 | three record repairs (`38b69f0`) + regulatory doc claims (`74f022a`) | YES | `phase-34-adversarial-audit.md` | **satisfied-late** (written by phase 35; the miss recorded as finding 34-B) |
| 35 | FedRAMP re-harvest (`55ffa93`), two overdue-record resolutions (`1b7b8f3`), 18 HIPAA FR verbatims (`3399a48`) | YES | `phase-35-adversarial-audit.md` | **satisfied-late** (written by phase 42, three phases after close) |
| 36 | none (read-only accuracy audit) | no | `phase-36-master-accuracy-audit.md` (it is itself an audit) | n/a |
| 37 | none of the three registries; BENCHMARK/STATE changes are accuracy claims, not regulatory-currency claims | no | — | n/a |
| 38 | none | no | — | n/a |
| 39 | none | no | — | n/a |
| 40 | none | no | — | n/a |
| 41 | none (tooling + docs) | no | — | n/a |
| 42 | five elapsed-window outcome checks in `anticipated_updates.json` (WS-2) | YES | `phase-35-adversarial-audit.md` (its scope line covers the 35+42 registry surface jointly) | satisfied |
| 43 | trigger/detection corrections in `anticipated_updates.json` (WS-5) | YES | `phase-43-adjudication.md` (its scope line covers the two adjudications and this phase's registry writes jointly) | satisfied |
| 44 | no regulatory-currency registry touched; `framework_vocab.json` labels + claims about 45 CFR Part 164's subpart structure | YES (voluntarily — the phase makes checkable claims about a regulation) | `phase-44-adjudication.md` | satisfied |
| 45 | horizon currency batch in `anticipated_updates.json` (2 closures, 1 reopening, 2 early signals, 1 new record), FedRAMP re-pin touching `source_manifest.json` + **the first `feed_registry.json` writes under the gate** (fedramp-20x + scf currency) | YES | `phase-45-adversarial-audit.md` | satisfied |
| 46 | SCF 2026.2 ingest: all three regulatory-currency registries written (feed `scf` artifact split closed; `au-scf` ingest record; **the first `framework_changelog.json` entry under the gate**, `chg-scf-2026.1.1-to-2026.2`) + `source_manifest.json` re-pin + vocab label change | YES | `phase-46-adversarial-audit.md` | satisfied |
| 47 | correction of the phase-46 `framework_changelog.json` entry (counts → id lists; 31 → 23 modified) + repoint of 22 dead NIST feed entries in `feed_registry.json` | YES | `phase-47-adversarial-audit.md` | satisfied |
| 48 | NIST Information Technology topic feed added to 18 identifier-keyed feeds in `feed_registry.json` | YES | `phase-48-adversarial-audit.md` | satisfied |
| 49 | NIST feed-directory + NCP crawl: new feed `nist-ncp`, three dead NIST links repaired, STIG-currency note in `feed_registry.json`; `horizon_count` claim coverage extended | YES | `phase-49-adversarial-audit.md` | satisfied |
| 50 | STIG refresh (October 2026 library) + November drift triage: 14 `feed_registry.json` feeds, `framework_changelog.json` entry `chg-disa-stig-library-2026-10`, `source_manifest.json` STIG re-pin, new canonical registry `host_policies.json` | YES | `phase-50-adversarial-audit.md` | satisfied |
| 51 | Weekly rotation + ATT&CK v20 + KEV: `feed_registry.json` feeds `mitre-attack` and `cisa-kev`, `framework_changelog.json` entry `chg-mitre-attack-v19.1-to-v20.0` (plus the provenance block owed by `chg-disa-stig-library-2026-10`), `source_manifest.json` entry `mitre-attack-enterprise`, new canonical registry `fetch_schedule.json`, `host_policies.json` host `eur-lex.europa.eu` | YES | `phase-51-adversarial-audit.md` | satisfied |
| 52 | Remediation of existing system problems: `feed_registry.json` (six host/URL feeds with `superseded_urls`, 18 gated `releases.atom` entries, 22 release/`rss_feed` rows settled from issuer statements, the gdpr manifest key), `framework_changelog.json` stubs `chg-scf-2026.2-to-2026.3`, `chg-owasp-llm-top10-2025-to-2026`, `chg-mitre-attack-v20.0-to-v20.1`, `source_manifest.json` entries for four EUR-Lex files and the OSCAL catalog, `host_policies.json` hosts `www.ilga.gov` (pinned intermediate) and `publications.europa.eu`, `fetch_schedule.json` (eurlex job, empty build load), and the blanked KEV/CFR/EDGAR/800-63B data | YES | `phase-52-adversarial-audit.md` | satisfied |
| 53 | SCF 2026.3 ingest: `source_manifest.json` (`scf-controls` re-pinned, new `scf-id-legacy-map`, `cprt-csf2-olir-graphs` `scf_id_space`, `scf-errata` note), `feed_registry.json` feed `scf`, `framework_changelog.json` entry `chg-scf-2026.2-to-2026.3` confirmed, `anticipated_updates.json` `au-scf`, `doc_claims.json` (`schema_version.context_patterns`), `fetch_schedule.json` (`nvd-7d` measured requests), and the SCF data (workbook 2026.3, legacy-id map) | YES | `phase-53-adversarial-audit.md` | satisfied |
| 54 | Upstream fingerprint: `source_manifest.json` (`upstream_check` on 22 sources), `fetch_schedule.json` (Monday measured requests), `feed_registry.json` (six links superseded on `nist-800-171`, `nist-csf`, `nist-sp-800-66`, `mitre-attack`) | YES | `phase-54-adversarial-audit.md` | satisfied |
| 55 | Upstream ingests: FedRAMP rules 2026.11.02.01 and schema, the SP 800-53 OSCAL catalog of 2026-10-22, eleven FedRAMP schemas; `source_manifest.json` (pins, six `upstream_check` methods), `feed_registry.json` (`fedramp-20x`, `fedramp-schemas`, `nist-800-53`), `framework_changelog.json` entries `chg-fedramp-rules-2026.09.13.02-to-2026.11.02.01` and `chg-nist-800-53-5.2.0-oscal-2026-10-22` | YES | `phase-55-adversarial-audit.md` | satisfied |
| 56 | Weekly refresh proposals merged (announcements feed, KEV 2026.11.18, ATT&CK v20.1): `feed_registry.json` (`mitre-attack`, `cisa-kev`), `source_manifest.json` (`mitre-attack-enterprise`), `framework_changelog.json` entry `chg-mitre-attack-v20.0-to-v20.1` confirmed | YES | `phase-56-adversarial-audit.md` | satisfied |
| 57 | HIPAA Privacy Rule 2026 final rule as a version: canonical data (eCFR 45 CFR 164 Subpart E as of 2026-11-18; the amendatory text of 91 FR 74848), `source_manifest.json` (two entries), `feed_registry.json` (`hipaa-privacy`), `anticipated_updates.json` (`au-hipaa-privacy-2026`), `framework_changelog.json` (`chg-hipaa-privacy-2026-final-rule`, `chg-hipaa-security-160103-ba-2026`), `framework_vocab.json` (one label) | YES | `phase-57-adversarial-audit.md` | satisfied |
| 58 | The eCFR check's verdict and the version-page generator: `anticipated_updates.json` (`au-hipaa-privacy-2026`: last checked, trigger, a dated note), `feed_registry.json` (`hipaa-privacy`: two dates), the eCFR section of `docs/hipaa-privacy-rule-2026-final-rule.md` | YES | `phase-58-adversarial-audit.md` | satisfied |

`feed_registry.json` was first touched under the gate by phase 45 and
`framework_changelog.json` by phase 46 (both covered by their audit rows above). No hidden
obligations exist beyond this table.
