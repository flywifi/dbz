# Changelog

Format follows Keep a Changelog conventions; one entry per shipped phase. Versioning policy:
`CHANGE_MANAGEMENT.md`.

## [0.22.0] — 2026-11-30 (phase 58 — the eCFR check gives a verdict; the version page has its generator)

MINOR: a changed command, a new tool and a new drift-guard invariant. Audit:
`docs/audits/phase-58-adversarial-audit.md`.

- **Checked — the eCFR has not codified the 2026 Privacy final rule** (run of 2026-11-30; the eCFR is current to
  2026-11-25).
  - **Reading:** 0 of 141 amended paragraphs show the amended text; 141 still show the in-force text; 0 match
    neither.
  - **Confirmation from the codifier:** the eCFR's own notes on amendments it has not applied name instructions 4
    to 12 for nine sections, the same section for each instruction as our reading of the rule.
  - **Federal Register:** no correction to FR doc 2026-23429; effective date 2027-01-19; the Security Rule
    (RIN 0945-AA22) is still only the 2025 proposal.
- **Changed — `cfr_versions.py --verify-ecfr` gives a verdict and needs no date.** It reads the eCFR as of the
  date the eCFR says Title 45 is current to, compares every paragraph with both texts, and exits with:

  | Verdict | Exit | Meaning |
  |---|---:|---|
  | CODIFIED AS COMPUTED | 0 | every paragraph equals the computed amended text |
  | DIFFERS | 1 | at least one paragraph equals neither text; each is listed |
  | NOT YET CODIFIED / PARTLY CODIFIED | 2 | no disagreement; some amended paragraphs still show the in-force text |
  | no eCFR text for the date | 3 | a date was given that the eCFR is not current to, or the fetch failed |
- **Added — `tools/regulation_version_page.py`,** the generator of
  `docs/hipaa-privacy-rule-2026-final-rule.md`, with `--check`.
- **Added — `sync_check` invariant 18:** the committed page must equal regeneration from the build (18 invariants;
  the docstring also gains the line for invariant 17, missing until now).
- **Changed — the page,** in three places: a generated-file banner, the sentence on regenerating it, and the eCFR
  section (the dateless command, the verdict table, the horizon record's status and last-checked date).
- **Changed — registries:** horizon `au-hipaa-privacy-2026` (last checked, the trigger, a dated note with the
  run's figures) and feed `hipaa-privacy` (last checked, last verified).
- **Changed — the module's self-test,** 13 → 20 cases. The new ones read a hand-written amended section the way
  the eCFR check does, including the case where the eCFR words a renumbered paragraph as the Federal Register
  reprint does.

**Corrections of record.**
- **0.21.0 shipped `--verify-ecfr` without ever running it.** Nothing in the build or the gates calls it, and none
  of that phase's dry runs did. Given the date its own instructions name (2027-01-19) it stopped on an uncaught
  "HTTP Error 404"; given the eCFR's current date it printed "differing: 141" and 40 ids, with no way to tell an
  amendment not yet applied from one applied differently.
- **0.21.0 shipped the comparison page without its generator.** The page was written by that phase's scratch
  applier and told readers to regenerate it. No number on it was wrong: it was byte-identical to that generator's
  output from the current build.

## [0.21.0] — 2026-11-25 (phase 57 — the 2026 HIPAA Privacy Rule final rule as a version)

MINOR: a new framework version (a label, two tables, a query command, a gate) and a loader fix. Audit:
`docs/audits/phase-57-adversarial-audit.md`. Record: `docs/source-inventory.md` (Phase 57). The comparison:
`docs/hipaa-privacy-rule-2026-final-rule.md`.

- **Added — `HIPAA Privacy Rule (2026 Final Rule)`:** 45 CFR 164 Subpart E as amended by 91 FR 74848 (FR doc
  2026-23429, RIN 0945-AA00; effective 2027-01-19, compliance 2027-07-19), beside the in-force `HIPAA Privacy
  Rule`. The rule HHS finalized is the Privacy Rule; the Security Rule (RIN 0945-AA22) is still only the 2025
  proposal.
- **Added — both texts, paragraph by paragraph** (`regulation_paragraphs`: 1,040 in force, 1,094 amended; schema
  3.21), and their difference (`regulation_paragraph_diff`):

  | Status | Paragraphs |
  |---|---:|
  | unchanged | 913 |
  | renumbered | 5 |
  | changed | 98 |
  | under a changed lead-in | 15 |
  | held back | 1 |
  | removed | 2 |
  | dropped by the rewrite of 164.524 | 6 |
  | added | 62 |

  The amended text is computed from the pinned in-force eCFR text and the rule's amendatory instructions
  (`cross-mapping/engine/cfr_versions.py`). The eCFR's codification on 2027-01-19 checks it.
- **Added — the carry:** 5,869 of the 6,460 in-force master rows (90.9%) carry to the new label.
  - **The rule:** a row carries only where the provision's wording, its lead-ins and any Federal Register reprint
    are unchanged, matched by paragraph identity. Citation numbers can't be used: the rule removes
    164.520(c)(2)(ii) and reuses that number.
  - **Marking:** provenance `carried_transitive_unified` or `carried_consensus`; consensus votes are not copied.
  - **Not carried:** 591 rows stay blank.
  - **Counts:** master rows 97,704 → 103,573; frameworks 36 → 37; stored pairs 68 → 73. No existing row changes.
- **Added — `dbz_query.py cfr-version`,** a provision in both versions (`--section`, `--status`, `--summary`).
- **Added — `validate_spine` check 22:**
  - every carry is re-derived from the stored text;
  - no row pairs the two versions;
  - the 8 in-force citations absent from the in-force text are pinned.
- **Added — registry entries:**
  - feed `hipaa-privacy`;
  - horizon `au-hipaa-privacy-2026`, for the eCFR codification on 2027-01-19;
  - changelog entries `chg-hipaa-privacy-2026-final-rule` and `chg-hipaa-security-160103-ba-2026`. The rule
    excludes telecommunications relay providers from the business-associate definition, which narrows who the
    Security Rule reaches; no Security text or mapping changes.
- **Fixed — the changelog table.** `load_changelog` read key names the file does not use, so its entries loaded as
  one row with an empty id. It now loads all 35.
- **Changed — scenario 8** pins the horizon count at 78 (was 77).

## [0.20.1] — 2026-11-23 (phase 56 — the three weekly refresh proposals merged)

PATCH: data refreshes proposed by the weekly rotation, merged at the owner's request, and the
registry lines that describe them. Audit: `docs/audits/phase-56-adversarial-audit.md`.

- **Merged — Tuesday (2026-11-17):** one new Federal Register announcement (59 → 60).
- **Merged — Wednesday (2026-11-18):** CISA KEV catalogVersion 2026.11.04 → 2026.11.18
  (1,768 → 1,786 CVEs).
- **Merged — Thursday (2026-11-19):** ATT&CK v20.0 → v20.1. The technique table is unchanged in
  content (706 rows, same digest); the file's version stamps and review notes moved.
- **Registries:** `mitre-attack` is `current` at v20.1 and its changelog entry is confirmed;
  `cisa-kev` restates the catalog version; the ATT&CK manifest entry is re-pinned.
- **Not changed:** the 800-53 mapping for ATT&CK is still CTID's for ATT&CK 16.1.
- **Fixed — `announcement_monitor.deduplicate` raised `KeyError` on a Federal Register entry.**
  `fr_watcher` keys its entries by `feed_id` and writes no `entry_id`; the merged Tuesday proposal
  carried the first such entry and the rotation tests went red on it. The function now reads
  either key, as `build_db` already did. The red commit (`5b61e36`) was pushed before the fix:
  the rehearsal's exit status was hidden behind a pipe in the command that pushed it.

## [0.20.0] — 2026-11-23 (phase 55 — the upstream changes ingested; the fingerprint's false alarms fixed)

MINOR: two data refreshes that feed the build (FedRAMP rules, the SP 800-53 OSCAL catalog), one
re-pinned gate, and a third comparison method in the upstream fingerprint. Audit:
`docs/audits/phase-55-adversarial-audit.md`. Record: `docs/source-inventory.md` (Phase 55).

- **Fixed — the upstream fingerprint no longer reports a reordering as a change** (`json_unordered`),
  and a 600 s run budget stops a slow issuer from stalling the Monday check: a source not reached
  reads `check_failed`, never `same`. The two community CCI files and the four NIST CPRT exports use
  the new method.
- **Changed — FedRAMP consolidated rules 2026.09.13.02 → 2026.11.02.01** (and their schema).
  KSI→800-53 edges 373 → 558 (+191/−6) over 209 → 302 controls; 46 indicators; leaf rules 246 → 245
  (`FRC-CSX-MOT` removed, five changed). Only the three FedRAMP tables move.
- **Changed — the KSI carry-over gate.** The rules now cite High-baseline controls, so the
  Moderate-flagged share fell from 95.2% to 72.2% and the "≥90% Moderate" pin no longer described
  the dataset. The gate now holds what is stable: ≥95% of KSI-cited controls sit in a FedRAMP Rev 5
  baseline (measured 98.6% before, 99.0% after). The Moderate share is still reported.
- **Changed — NIST SP 800-53 OSCAL catalog: the issuer's file of 2026-10-22,** same release 5.2.0,
  committed verbatim (10,448,237 B; its sha256 is now the issuer's). NIST's errata: SA-15(13)'s
  statement (the earlier file repeated SA-15(12)'s text), SA-24's assessment objectives (b-6 to
  b-10 added), SI-2(7)'s objective labels. `assessment_objectives` 3,715 → 3,720; 13 overlap rows
  involving NIST CSF 2.0 move by at most 0.2 points; all four mapping verdict counts unchanged.
- **Changed — the eleven FedRAMP reporting schemas,** all edited in place by the issuer under
  their 2026-06-24 filenames. Not read by the build.
- **Fixed — the manifest checksum for the FedRAMP rules file,** which was not the committed file's.

**Corrections of record.**
- **0.19.0 said the fingerprint's first run found 18 changed sources, seven distinct changes.** Three
  rows were false alarms: the CSF 2.0 export and the two community CCI files held the same records
  in another order. True figure: 15 rows, five changes. Mechanism: the CCI files were registered
  for an ordered comparison although the committed copy is sorted, the NIST exports for a byte
  checksum although NIST keeps no stable order, and those rows were listed without being diffed.
- **Phase 50 saw five CSF 2.0 overlap values 0.1 lower on a fresh build and phase 52 attributed
  them to the unpinned upstream catalog.** They are the SA-24 objectives NIST added; with the
  catalog refreshed they are now the committed values.

**Not ingested:** the FedRAMP 2026 documentation corpus (291 files; it could not be fetched within
the host rules). Its drift row remains.

## [0.19.0] — 2026-11-23 (phase 54 — upstream fingerprint: drift the release check cannot see)

MINOR: a new report-only check in the Monday drift run and a new `source_manifest.json` field
(`upstream_check`). No framework data changes. Audit: `docs/audits/phase-54-adversarial-audit.md`.
Record: `docs/source-inventory.md` (Phase 54).

- **Added — `tools/upstream_fingerprint.py`.** For each manifest source with an `upstream_check`
  the issuer's file is fetched once (through fetchkit) and compared with the committed file itself
  (`sha256`, or `json_equal` for a wrapped copy). Rows are `same`, `changed` or `check_failed`; a
  body that is not the expected kind (an error or challenge page) is a failed check, never a
  change. 22 sources are covered; Monday adds 22 requests (raw.githubusercontent.com 6,
  www.fedramp.gov 11, csrc.nist.gov 4, one Microsoft CDN), inside every host's cap.
- **Changed — the drift report and issue carry `upstream_status` and one `upstream/<id>` row per
  source that is not `same`.** Selftest in the health workflow and the rehearsal.
- **Corrected in phase 55:** three of those rows were not changes. The CSF 2.0 CPRT export and both community CCI files hold the same records in another order; the true figure is 15 changed rows, five distinct changes.
- **Found by its first run: 18 of the 22 sources have changed at the issuer** (seven distinct
  changes) and nothing had reported them. None is ingested here; each is its own reviewed change.

| Source | Committed | At the issuer on 2026-11-23 |
|---|---|---|
| FedRAMP consolidated rules | `info.version` 2026.09.13.02 | 2026.11.02.01 (`last_updated` 2026-11-02) |
| FedRAMP consolidated rules schema | 27,506 B | 28,409 B, 13 differing paths |
| Eleven FedRAMP schemas (`…-schema-2026-06-24.json`) | retrieved 2026-07-10 | every one edited under the same dated filename (4 to 29 differing paths each) |
| FedRAMP 2026 documentation corpus | generated 2026-07-06 | generated 2026-11-03 |
| NIST SP 800-53 OSCAL catalog | release 5.2.0, last-modified 2026-05-11, OSCAL 1.2.2, 5.1 MB | release 5.2.0, last-modified 2026-10-22, OSCAL 1.2.3, 10.4 MB; the same 1,196 control ids |
| NIST CSF 2.0 CPRT export | sha256 `28ba53c5ea2f…` | `de36759d2f3f…`, same length (753,380 B) |
| Community CCI mapping (rev 4, rev 5) | harvested 2026-07-04 | same row counts (2,938 / 3,815), different rows |

- **Fixed — six dead registry links** (three on `nist-800-171`, one each on `nist-csf`,
  `nist-sp-800-66`, `mitre-attack`) moved to `superseded_urls` with status, reason and the
  replacement confirmed live.

**Corrections of record.**
- **The drift report said "real drift only" since 0.17.0.** That was true of release tags and false
  of files edited in place: the dispatch of 2026-11-22 listed one row (ATT&CK) on the same day the
  probe measured the seven changes above (five; see the phase-55 correction).
- **`source_manifest.json` pins a sha256 for `fedramp-consolidated-rules` that is not the committed
  file's** (pin `135707003f0a…`, file `64915d88e723…`). Left as found; it is re-pinned by the
  FedRAMP rules ingest.

## [0.18.0] — 2026-11-12 (phase 53 — SCF 2026.3 ingest)

MINOR: schema 3.19 → 3.20 (`scf_id_history`), a new query command (`dbz_query scf-legacy`) and a
data refresh that changes what SCF control ids mean. Audit:
`docs/audits/phase-53-adversarial-audit.md`. Record: `docs/source-inventory.md` (Phase 53).

- **Changed — SCF 2026.3 (2026-09-21, issuer label "Major") is the pinned workbook.** The release
  renumbered 1,457 controls and reused ids: of the 1,534 ids of 2026.2, **700 now name a different
  control**, 801 no longer exist and 33 are unchanged. The canonical label is `SCF 2026.3`;
  `SCF 2026.2` and `SCF 2026.1` stay aliases of the framework *name* and are not id spaces.
- **Added — the issuer's own old-id to new-id map** (`canonical-sources/scf/scf-id-legacy-map-2026.3.json`,
  from the workbook's `Legacy SCF #` column; its three statements in the workbook agree, 0
  contradictions), loaded as `scf_id_history` (1,614 rows: 1,591 controls, 1,534 legacy ids, 80 new)
  and queryable: `dbz_query scf-legacy GOV-01` answers that the 2026.2 control is now `GOV-02` and
  that `GOV-01` names a new control.
- **Fixed before it shipped — NIST's OLIR "CSF 2.0 to SCF" pairs are translated, never joined by
  id.** That set names SCF controls in the 2026.2 id space (186 ids: by id alone 51 are not 2026.3
  controls and 130 name a different control). A re-pin without translation was built to prove it:
  SCF's confirmed rows fell 63 → 16. `collect_csf2_olir_pairs` now translates through the legacy map
  (451 of 451 pairs, 0 dropped), refuses a map that does not start from the artifact's id space,
  and drops and counts anything it cannot translate.
- **Added — `validate_spine` check 8j (SCF id integrity):** every id under the SCF label must be a
  control of the pinned workbook. Red on the untranslated build (51 stray ids), green after. The
  SCF cross-source oracle compares through the legacy map (98.2 % of 765; raw ids would read
  47.0 %); `crosswalk_80053_master.json` is not edited (user decision).
- **Measured effect** (pre-ingest build → this build): 800-53 projection 1,117 → 1,161 edges over
  776 controls; fan-out witness 8,983 → 9,195; consensus-voter pairs 15,906 → 16,020; pairs
  180,413 → 180,739 (+326, all SCF's own rows); `confirmed` 23,540 → **23,551**, `corroborated`
  102,966 → 103,043, `reachable` 25,009 → 25,218, `weak` 28,898 → 28,927. Outside SCF, 73 of
  172,651 rows change verdict, all upward (CIS 40, SOC 2 17, CSA CCM 12, 800-172 r3 4).
- **Fixed — `tools/bump_schema.py` rewrites only a doc's current-version statement**
  (`doc_claims.json` `schema_version.context_patterns`), with a selftest in the health workflow;
  `count_truth` holds the version statement in every-occurrence mode.
- **Fixed — the weekly digest's NVD suggestion parses the loader's real output.**
- **Registries:** `feed_registry` scf `current`; `framework_changelog`
  `chg-scf-2026.2-to-2026.3` confirmed from the release notes (80 controls added, 23 merged away);
  `anticipated_updates` `au-scf`; `source_manifest` `scf-controls` re-pinned (release asset, full
  sha256), new `scf-id-legacy-map`, `cprt-csf2-olir-graphs` `scf_id_space`.

**Corrections of record.**
- **0.16.0 said the digest's NVD suggestion was "computed from the run".** It never was on a real
  run: `suggest` parsed stdout + stderr as one JSON value, the loader prints progress lines before
  its document, and the shipped test fed it a bare document. The first real Wednesday run
  (2026-11-11) printed "the run produced no parseable result". The test now uses the real shape.
- **0.17.0 corrected STATE's schema line by hand without finding the cause.** The cause was this
  tool: `bump_schema.py` replaced every occurrence of the old version, so the 3.18 → 3.19 bump
  (commit `e4a1d3f`) rewrote the phase-40 row's "Schema 3.18". After that correction the tool
  could no longer run at all (it aborted on STATE's four mentions).
- **`nvd-7d` `requests_measured` was 5** (a 9,676-CVE week); the 2026-11-11 week needed 8.
- **The phase-53 research figure "657 reused ids" was wrong** (it missed 43 ids taken by brand-new
  controls); the dry-run measured 700 before anything was written.

**Rollback** (rehearsed: the tree equals `c29c75c` and the rebuilt database has 0 table digests
differing from that commit's build):
```
git diff --no-renames --name-status c29c75c 4908877 | while IFS=$'\t' read -r st path; do
  case "$st" in A) git rm -q "$path";; *) git checkout -q c29c75c -- "$path";; esac; done
python3 cross-mapping/engine/build_db.py      # then the gate battery
```
It keeps schema 3.20 with an empty `scf_id_history` and both tool fixes.

## [0.17.0] — 2026-11-06 (phase 52 — remediation of existing system problems)

MINOR: a data-semantics change (every keyword-guessed NIST family/control link is blank), two
registry conventions (`superseded_urls`, `announcement_feeds[].enabled`), a hermetic build input
(the OSCAL catalog is committed) and two new drift-guard invariants. No new feature. Audit:
`docs/audits/phase-52-adversarial-audit.md`. Record: `docs/source-inventory.md` (Phase 52).

- **Fixed — the weekly rotation does nothing spurious.** `fr_watcher` and `announcement_monitor`
  write nothing when nothing is new and otherwise change only `entries` and `generated_at`; the
  shipped writer rewrote the file every Tuesday (dropping a human's `_note_hipaa_prune`), which
  would have opened a PR a week. The digest suggests only datasets with a rule (the "horizon-check —
  no suggestion rule" line is gone). `robots.txt` is retried on a 5xx or timeout (5 s, 10 s)
  before RFC 9309's complete disallow; one MITRE gateway 502 had cancelled the first scheduled
  ATT&CK check.
- **Fixed — hosts.** `www.ilga.gov` verifies through a sha-pinned Sectigo intermediate
  (`canonical-sources/tls/`, `host_policies.json` `enforced.tls_intermediates`; a tampered pin
  refuses before connecting, partial chains stay disabled). BIPA points at the page that answers
  200. CMMC's URLs are its DoD CIO location and the feed is `poll_exempt`: every DoD CIO host
  answers automated clients 403. cnssi-1253 and the two ASD feeds are `poll_exempt` with their
  measured reasons. Every superseded URL stays on record (`superseded_urls`: url, field, status,
  date, why it fails, where to go).
- **Changed — the 18 `releases.atom` announcement entries are gated, default off** (user decision):
  github.com's robots.txt disallows `/*.atom$`, and the same repositories are already read through
  the API. 16 refusals per run → 0, every other request unchanged.
- **Fixed — the drift issue shows real drift only.** Release rows honour `poll_exempt`, carry the
  API note that tells a release from the tags fallback, and keep `artifact_stale` when a pinned
  release only confirms the registry's version. The 15 rows that failed every run are settled from
  issuer statements: SCF 2026.3 (Major, 1,457 controls renumbered; `artifact_stale` + stub), the
  OWASP LLM Top 10 2026 (stub), ScubaGear v2.0.0, ATLAS v2026.10 and the OpenAPI spec 2.0.0 pinned,
  no-release and 404 repositories moved to landing polling, `rss_feed` rows given their issuer's
  own feed, nvd-cve `on_demand`. The dispatch surfaced one real drift the plan had not listed:
  **ATT&CK v20.1** (attack.mitre.org lists it as current; the committed artifact is v20.0, so the
  row reads `artifact_stale` until the Thursday slot proposes the ingest). GitHub API lookups per
  run 19 → 8.
- **Changed — no committed field claims a control mapping no issuer made** (user decision). The KEV,
  eCFR, EDGAR, NVD and EUR-Lex loaders write `nist_families: []` and their keyword/CWE tables are
  deleted; the SP 800-63B generator writes no control links, no `cci_provenance`, and no longer
  claims a fetch it never made (the committed file is the built-in Rev 3 section map). The
  committed KEV (1,768), CFR (34), EDGAR (85) and 800-63B (26) rows are rewritten with only those
  fields changed. `dbz_query --family` on these tables says why it matches nothing; the three
  skills and two evals describe the blank field.
- **Fixed — EUR-Lex.** The loader reads the Publications Office Cellar (EUR-Lex's documented reuse
  channel); the EUR-Lex HTML page answers automated clients with an AWS WAF challenge, which the
  old loader accepted as 0 articles and wrote. It fails closed (non-200, challenge page, non-XHTML,
  or fewer articles than the measured floor) and `build_db` reads its field names. GDPR 99, NIS2
  46, DORA 64, AI Act 113 articles committed and manifest-pinned; Tuesday job, 4 requests.
- **Changed — the build is hermetic.** The OSCAL 5.2.0 catalog the committed data was built from is
  committed (`canonical-sources/source_data/nist-800-53/NIST_SP-800-53_rev5_catalog.json`,
  sha-pinned). A fresh build reproduces `uncertainty_ledger.jsonl` exactly; the workflows and the
  rehearsal drop the warm-up fetch (build load 11 → 0); `standards_refresh --fetch` writes the
  committed path, so an upstream refresh is a reviewed diff.
- **Fixed — every network caller is governed or named exempt, and gated.** framework_crawler, the
  800-63B generator, edgar_loader (contact from `DBZ_SEC_CONTACT`; the name-bearing placeholder is
  gone) and cci_trackr_loader go through `fetchkit`; olir_crawler writes the manifest through
  `registry_io`; the duplicate `ingestion/kev_loader.py` is deleted. `sync_check` invariant 17
  (direct network calls outside fetchkit) and a widened invariant 14 (registry writes through a
  path constant), both proven red on the previous tree.
- **Fixed — honesty of the dead loaders and the docs.** CPRT's docstring records what each endpoint
  answers; dead imports removed; `fips --level`; NVD is report-only while FIPS, OLIR and CPRT
  cannot be scheduled; `actions/checkout@v6` in all four workflows (the other three actions keep
  their majors until a GitHub-owned page names a Node 24 one).
- **Corrected (records louder than the claims):** 0.16.0's "every hand-run loader is governed" was
  false (four callers and a duplicate loader); the guessed families were presented as "relevant"
  in three skills; the 800-63B file claimed a CPRT fetch it never made; phase 50's fresh/warm gap
  is attributed (an unpinned upstream input); STATE credited schema 3.19 with 3.18's content (**mechanism found in 0.18.0:**
  `bump_schema.py`'s replace-all rule, commit `e4a1d3f`) and
  still planned the "18 bridge gaps" phase 44 retracted; BENCHMARK's per-framework list carried
  figures the phase-46/50 refreshes had moved; the runbook said STIGs were excluded, counted a
  build load that no longer exists and listed EUR-Lex as 0 articles.
- **Measured at close:** dispatch 42227394107 — 233 requests to 94 hosts, 0 refusals; census
  230/10/6/65; `eurlex_articles` 322; `sync_check` 17 invariants; governed-loader tests 41.
- **Not done (each with its unblocking event):** SCF 2026.3 ingest, SP 800-63B-4 regeneration,
  ATT&CK v20.1 ingest (Thursday PR), issuer mappings for the blanked fields, the slot-time pin
  (2026-11-19+), the owner's PR setting, CMMC polling (DoD CIO 403).

## [0.16.1] — 2026-11-05 (phase 51 close-out — defect found by the first CI run)

PATCH. The first `health` run on 0.16.0 (run 41958122419) went red. Audit:
`docs/audits/phase-51-adversarial-audit.md`, Pass 3 and Pass 4.

- **Fixed — a health test imported pandas.** `test_attack_loader.py` imported `build_db` to check
  the ATT&CK parent link, and `build_db` imports pandas, which `health.yml` does not install. The
  test now loads the shipped `load_attack_data` from `build_db.py`'s source; that function needs
  only `json` and `Path`.
- **Fixed — the rehearsal could not see it.** `tools/ci_rehearsal.py` ran the health steps on the
  developer's interpreter, which has pandas, so C2–C7 rehearsed green and would have been red on
  CI. It now runs them under a throwaway package-free venv first on PATH, the runner's condition.
  It is proven red on the old test and green on the fix.
- **Corrected:** 0.16.0's audit said every commit was gated green. That was true of the local
  gate, not of CI.

## [0.16.0] — 2026-11-05 (phase 51 — weekly keep-current rotation in PR mode; ATT&CK v20; KEV)

MINOR: two new workflows, a new canonical registry (`fetch_schedule.json`), and a new ATT&CK mapping
source. Audit: `docs/audits/phase-51-adversarial-audit.md`. Record: `docs/source-inventory.md`
(Phase 51). Procedure: `docs/standards-refresh-runbook.md` § Weekly rotation.

- **Everything automatable runs weekly, spread over four weekdays, as pull requests.**
  - **The rotation.** `canonical-sources/fetch_schedule.json` is the schedule, and
    `tools/fetch_rotation.py` runs the slot that the fired cron names. A run GitHub starts hours
    late still runs its own slot.
    - **Monday:** the drift check (`standards-watch.yml`, monthly → weekly).
    - **Tuesday:** Federal Register + eCFR 45 CFR 164 subpart C / 32 CFR 170.
    - **Wednesday:** KEV, plus NVD report-only.
    - **Thursday:** ATT&CK and the STIG library, each only when the issuer published a newer
      version (`stig_harvest --auto-library`), plus `horizon_monitor --check` report-only.
  - **What reaches a pull request.** A change that is only a volatile stamp (`_as_of_date`,
    `fetched_at`, …) is reverted, and a report-only job never leaves a change.
  - **How the PR is made.** When a file changed, `weekly-refresh.yml` runs the battery on the
    refreshed tree and commits it to `auto/refresh-<slot>` under GitHub's noreply bot identity
    (`tools/rotation_commit.sh`, trailer-free). It then opens or updates one PR per slot and
    dispatches `health.yml` on it. The default branch is never pushed by the bot.
  - **Owner action:** enable *Allow GitHub Actions to create and approve pull requests*.
- **Report-only results wait for the next session.** One `weekly-digest` issue is edited in place,
  one section per slot. It carries "Suggested to commit at your next session", computed from the
  run. For NVD: 9,676 CVEs / 7.3 MB a week, so the suggestion is "not as weekly snapshots"
  (**corrected in 0.18.0:** that line was computed in a test, never on a real run; the parser
  could not read the loader's real output until phase 53). It
  also names a failed battery or PR step. `CLAUDE.md` tells every new session to read it first.
- **Not scheduled, with the measured reason:** EUR-Lex (0 articles extracted), FIPS (the CMVP API
  is unavailable and NIST has no machine listing), OLIR and CPRT (both endpoints 404).
- **Least GitHub traffic, measured rather than guessed.** Our 06:17 UTC cron started 3h20m–8h08m
  late on all five runs.
  - `schedule-probe.yml` (temporary) samples six candidate times a day.
  - `tools/schedule_delay.py` ranks them by median, then p90 queue delay, never :00 or :30.
  - The slots are pinned after 14 days (2026-11-19 or later) and the probe is deleted.
- **Every hand-run loader is governed.** *(Corrected in 0.17.0: four callers and a duplicate
  loader were not — see 0.17.0, "Corrected".)*
  - **Loaders:** eleven of them (kev, nvd, fr_watcher, ecfr, eurlex, fips_cmvp, olir, cprt,
    oscal_diff, attack_stix, horizon_monitor `--check`). Each replaces its own retry and sleep
    loop with `fetchkit.fetch()`, which retries 429/5xx only, never retries a refusal, and
    writes a per-run ledger.
  - **Host rules:** `host_policies.json` gains `eur-lex.europa.eu` (13 hosts).
  - **Census:** `fetch_census.py --check` now also gates each weekday's planned load and checks
    every slot's cron is in its workflow. Planned: 241 / 17 / 17 / 76 requests.
- **ATT&CK v20.0, with issuer mappings instead of keyword guesses.**
  - **Source:** MITRE's TAXII 2.1 server. It holds 706 live techniques (227 + 479), MITRE's
    stated counts.
  - **Mapping:** CTID Mappings Explorer, NIST 800-53 rev5 ↔ ATT&CK 16.1. It uses direct
    `mitigates` rows only, with control ids normalised.
  - **Result:** 454 techniques mapped to 109 controls, **252 left blank**, and 10 renamed since
    16.1 flagged for review.
  - **Build fix:** the build now reads the loader's parent field, so parent links go 0 → 479.
  - **Retired:** the old NIST v13 spreadsheet URL answers 404, and the keyword fallback is
    deleted.
  - **Same source for manual fetches:** `standards_refresh --fetch` reads the same source as the
    Thursday slot.
- **KEV refreshed** to catalogVersion 2026.11.04: 1,768 CVEs (137 added, 0 dropped). The verbatim
  file is exempt from the secret scan's email pattern by exact path, because CISA's mailing-list
  archive URLs name organisational list addresses.
- **Inactivity warning.** GitHub disables a public repository's schedules after 60 days without
  activity. The Monday check warns from 45 days, as a row in the drift issue.
- **New tests:** `test_governed_loaders.py`, `test_attack_loader.py`, `test_rotation.py`,
  `test_weekly_workflows.py` (the shipped PR and digest scripts under node, the bot commit
  script in a throwaway repository), and `test_schedule_delay.py`. All are in `health.yml` and
  `ci_rehearsal.py`.
- **Corrected of record:**
  - 0.15.0/0.15.1 "every monthly fetch goes through the governor" was not true for the
    workflow's OSCAL warm-up: 11 Range requests to raw.githubusercontent.com, invisible to a
    census that replayed only `--check`. It is governed and counted now.
  - The phase-50 changelog entry `chg-disa-stig-library-2026-10` gains the provenance block it
    shipped without.

## [0.15.1] — 2026-11-05 (phase 50 close-out — defects found by the first CI dispatch)

PATCH. The `standards-watch` dispatch on the 0.15.0 close-out (run 41936204283) read the first
live STIG verdict since July: library, NCP and trackr all `same`. Its run ledger also showed
two defects in 0.15.0's host-rule enforcement. Audit: `docs/audits/phase-50-adversarial-audit.md`,
Pass 4 item 5.

- **Fixed — robots.txt precedence.** fetchkit used the stdlib parser's first-match rule, while
  RFC 9309 §2.2.2 requires the most specific (longest) rule, with allow winning a tie. As a
  result it refused `www.ismap.go.jp/csm`, the only path ISMAP's robots allows and the
  `japan-ismap` landing since 0.15.0. fetchkit now evaluates robots itself (`RobotsRules`:
  longest match, `*`/`$`, group merging). The crawler uses the same verdict. It is pinned by
  the real ISMAP file and the RFC's precedence examples (`test_fetchkit.py`, 76 assertions).
  Re-swept over 64 registry and seed URLs on 16 hosts, exactly one verdict changed: that one.
- **Fixed — GitHub calls counted twice; census undercount.** The monthly path looked up every
  release feed in both `framework_monitor` and `standards_refresh`: 54 GitHub calls, against a
  census figure of 37. The monitor now takes `--skip-strategy github_release` there. The census
  answers every release lookup with "no releases", so each feed also costs its tags call: a
  true upper bound, red at 74 > 50 before the skip and green at 38 ≤ 50 after. The plan is
  **327 requests to 96 hosts**.
- **Fixed — `state_path=None` was not stateless.** `RateGovernor` and `FetchCache` treated `None`
  as "the shared `.fetch-cache` file". So the offline tests, the census and the release
  selftest inherited live breakers after a real run. The tests hit a `www.cisa.gov` cooldown
  (caught by the pre-push rehearsal), and the census quietly counted 304 instead of 327. Now
  `None` means no persisted state, and omitting the argument means the shared file.
- **Fixed — robots group boundaries** (found by a second dispatch, run 41940244303). A
  `Crawl-delay` line did not end a run of user-agent lines. So law.lis.virginia.gov's
  `GPTBot: Disallow: /` merged into its `*` group, and a registered statute page was refused.
  Now any group record ends the run, pinned by the real file.
- **Recorded — GitHub disallows its release feeds.** github.com's robots `*` group disallows
  `/*.atom$`, which the stdlib parser could not express. So the 18 `announcement_feeds`
  entries polling 16 distinct `…/releases.atom` URLs had broken GitHub's rules every month.
  Those requests are now refused, never sent. The release signal comes from the documented API.
  `github.com` is now in `host_policies.json` (12 hosts). Removing or replacing those 18
  entries is owed.
- **Corrected:** 0.15.0's "measured plan is 328 requests" understated GitHub use, as above.

## [0.15.0] — 2026-11-04 (phase 50 — STIGs in the monthly feed, host usage rules enforced)

MINOR: schema 3.18 → 3.19 (`stig_catalog.lifecycle`, `last_library`) and a new canonical
registry (`host_policies.json`). Audit: `docs/audits/phase-50-adversarial-audit.md`; record:
`docs/source-inventory.md` (Phase 50); procedure: `docs/standards-refresh-runbook.md`.

- **Every seed host's published usage rule is recorded and enforced.**
  `canonical-sources/host_policies.json` quotes each host's rule verbatim (or "none
  published", with the date checked). Examples: NCP "<200 requests/day, read the .meta
  first"; NVD 5 per 30 s; GitHub 60/h unauthenticated and 1,000/h with a token; eCFR
  "Accept-Encoding required". The fetchkit governor enforces it with per-host run caps,
  rolling windows, meta-first downloads, required headers and robots.txt under RFC 9309
  semantics (blank-line-safe, unlike the stdlib parser). Refusals are recorded per run.
- **Every monthly fetch goes through the governor.**
  - The announcement monitor used raw, unpaced requests: 172 per month for 94 URLs. It now
    makes one governed GET per distinct URL, and www.nist.gov goes 52 → 8.
  - `tools/fetch_census.py --check` (CI) fails the build if a monthly request bypasses the
    governor or exceeds a host's cap. The measured plan is 328 requests to 96 hosts.
  - The monthly workflow now passes its token to GitHub.
- **The monthly STIG check works.** Since July it could only say `check_failed`, for two
  reasons: it parsed only the last line of an indented report, and it kept only the last
  4,000 characters of output. It now uses three signals (DISA library quarter, NIST NCP,
  trackr), and the drift issue reports STIG, CCI and refusal status.
- **The STIG layer is refreshed to DISA's October 2026 library:** 407 benchmarks / 20,842
  rules / 539 CCIs.
  - The 20 benchmarks DISA dropped (RHEL 8, Windows Server 2019, …) are **kept and
    flagged**, not deleted. Five of them were refreshed to DISA's final release.
  - Per-title zips are sha-256 verified against NCP.
  - `--via-trackr` no longer crashes.
  - The trackr per-rule crawl is opt-in and host-capped.
- **November drift triaged at the issuer.**
  - Four version moves: OpenAPI 3.2.1, ATT&CK v20.0 (artifact stale, ingest owed), MCP
    2026-07-28, OSCAL 1.2.3.
  - The fedramp repo was repointed off an archived repository, and repositories with no
    releases now fall back to their tags.
  - Two landing pages that robots.txt forbids were repointed (texas-tdpsa, japan-ismap).
  - The NCP `.meta` poll was retired as noise.
  - Seven feeds were re-verified at origin. The health audit goes 72 → 100.
- **Smaller fixes.**
  - Four doc counts are now checked at every restatement; this is proven red on the phase-49
    stale lines.
  - The feed-staleness warning says what it means, and cron liveness is measured by
    `ci_status.py --workflow`.
  - The all-feeds `update_check` is bounded by `--max-seconds`, and feeds it does not reach
    are reported as unchecked.
- **Corrections of record.**
  - Phase 49's "trackr unreachable" was the check's label, not its cause
    (`docs/source-inventory.md`).
  - Phase 48's residual claimed fetchkit conditional GETs for announcements; the announcement
    monitor never used fetchkit (`docs/audits/phase-48-adversarial-audit.md`).

## [0.14.3] — 2026-11-04 (phase 49 — NIST feed directory and National Checklist Program crawled)

PATCH: registry refresh; no code change. Crawl record: `docs/source-inventory.md` (Phase 49);
audit: `docs/audits/phase-49-adversarial-audit.md`.

- **NIST feed directory (30 feeds) crawled; nothing new needed adding.** The two feeds already
  registered (Cybersecurity Insights, Information Technology topic) carry 32 and 24 relevant
  items; the other 28 add almost nothing (11 items, 6 of them event listings) or are not GRC.
  Each one's disposition is recorded in the inventory.
- **Three dead links repaired:** nist-ai-rmf, nist-sp-800-56a and nist-sp-800-57pt1 still
  polled the bare `/news-events/{news,events}/rss` paths, which return 404; they now use the
  directory's `/rss.xml` forms. The two events entries also gained label-derived keywords,
  because unfiltered they would tag all 24 events.
- **New feed `nist-ncp`** (feeds 161 → 162): the National Checklist Program's checklist data
  feed (918 checklists: DISA 447, CIS 322, CISA SCuBA 18, NIST mSCP 14). It polls the feed's
  `.meta` sidecar. The site's pages are a JavaScript app whose `Last-Modified` is the build
  date, so polling them would have been a vacuous signal. Metadata only; no loader.
- **Finding: the STIG catalog is behind.** NCP lists DISA versions independently of trackr:
  50 of 96 exactly title-matched STIGs are newer there (e.g. Office 365 ProPlus V3R8 vs our
  V3R5, harvested 2026-07-04), while the monthly STIG check reported `check_failed`. A
  refresh-stale harvest is owed (`disa-stig-library` notes).
- **Correction of record:** README and the architecture diagram still said 76 horizon
  records (the registry has had 77 since phase 45). `count_truth` missed it because a claim
  passes if the value appears once in a cited file. Both lines are fixed, the diagram is now
  cited (proven red, then green), and the limit is recorded on the claim.

## [0.14.2] — 2026-10-19 (phase 48 — NIST Information Technology topic feed added where keywords are specific)

PATCH: registry refresh only (`feed_registry.json`); no code change.

- NIST's feed directory shows topic feeds of the form `/news-events/<topic>/rss.xml`; the
  **official Cybersecurity topic feed is live but empty** (200, 0 items), and cybersecurity
  news now lands in the **Information Technology** topic feed (40 items). Measured over 180
  days with each framework's own keywords, that feed adds **6 nist-csf** and **1 nvd-cve**
  announcements and 0 for the SP/FIPS/IR feeds (no releases in window).
- Added beside the Insights blog on **18 feeds**: the 16 whose keywords are all specific
  identifiers plus nist-csf and nvd-cve. **8 generic-keyword feeds skipped by rule**
  (`oscal-format`'s `release/schema/breaking change` match 10 of 40 general news items);
  their keywords are a redesign of their own, parked. `feeds_count` unchanged at 161.
- Do not "repair" the phase-47 repoint to `/news-events/cybersecurity/rss.xml`: it looks
  alive and carries nothing. Audit: `docs/audits/phase-48-adversarial-audit.md`.
- **Seed-source triage recorded, nothing added** (`docs/source-inventory.md`): 21
  user-supplied GitHub repositories ranked; 4 are already pinned (not the 8 the triage
  claimed — four of those appear nowhere in the repo), `FedRAMP/marketplace-fedramp-gov-data`
  and `usnistgov/macos_security` lead the candidates, 4 are not GRC. Any promotion is a
  future phase that re-verifies first.

## [0.14.1] — 2026-10-19 (phase 47 follow-up — both open checks resolved; docs only)

PATCH: no code or registry change. Supersedes 0.14.0's "the reporting session has been
asked" line; detail in the Resolution section of `docs/audits/phase-47-adversarial-audit.md`.

- **The dead NIST feed is confirmed dead from a residential connection** (HTTP 404 with the
  repo's own User-Agent, a third egress), so the old "works from residential access" notes
  were wrong and the seven dropped duplicates stay dropped. The sibling
  `/news-events/cybersecurity/rss.xml` returns 200 but an **empty** channel, so it must not
  be used as a replacement.
- **The reverse-index report is closed as unreproduced on both platforms**: three runs on
  Windows 11 / Python 3.13.5 each finished in about 1 s. The original stall coincided with an
  interrupted, re-issued command chain under memory pressure (a hypothesis, not a finding).
- **Cross-platform note:** the generated catalog is 674,370 bytes larger on Windows,
  exactly its line count (text-mode CRLF). Nothing hashes those bytes, so the build is
  unaffected.

## [0.14.0] — 2026-10-19 (phase 47 — peer-reported skill defects fixed, three hidden ones found behind them)

MINOR: a new atom (`source-manifest-lookup`). No schema bump, no query-surface change.
Origin: a peer Claude session installing the skills into a read-only clone on a workstation
reported four defects at `3fd3256`. Each was reproduced before any fix; three are confirmed, one is not.

### Fixed — reported, and reproduced
- **framework-update-check crashed on its own documented command**
  (`update_check.py --feed nist-800-53 --days 90 --dry-run --format summary` →
  `TypeError: run() got an unexpected keyword argument 'registry_path'`).
  `announcement_monitor.run()` takes its CLI namespace; the skill now builds one per feed.
- **Two more crashes were hiding behind it**, each found only by running the fix:
  announcements with an explicit `published_at: null` (57 of 62 entries) broke the sort,
  and the changelog reader used a **stale schema** (`version_to`, `change_date`,
  `controls_withdrawn` don't exist) while `json.loads`-ing fields stored as lists. The
  command now exits 0 and the reader returns real values.
- **Unresolvable references:** two packaged workflows stepped into a nonexistent
  `source-manifest-lookup` atom, which is now registered (read-only lookup by source key
  or role; unknown keys and roles are errors, never synthesized entries). changelog-query
  pointed at a nonexistent `framework-registry-lookup` and now points at `feed-poller`.
  compliance-report-analyzer cited an `access-modes.md` it doesn't have and now cites the
  one in the skill its `normalize` step delegates to.

### Why CI never saw the references
- `health_audit.check_workflows` scanned only top-level skills, so the five packaged
  `skills/<name>/<name>/` workflows were never checked. The check now covers them, proven
  red on the live defect (2 blocking findings) before the atom landed and green (0) after.
  Markdown checks deliberately stay top-level: widening them would have emitted 46
  findings, **44 of them false positives** (runtime output paths like
  `crawl/finding-log.json` that those skills emit, not repo files).

### Correction of record — a phase-46 data defect of mine
- `chg-scf-2026.1.1-to-2026.2` stored **counts** (66 / 0 / 31) where every other entry
  stores **id lists or null**, and the 31 was **wrong**: eight controls are in both the
  renamed and wordsmithed lists, so the union is **23**. The entry now carries the 66
  added ids (measured id-set diff), `[]` removed, and the 23 modified ids. The bare int
  had also leaked through `dbz_query changelog --format json`, which now returns lists.

### Dead NIST feed (found while running the fix)
- **22 feeds** polled `nist.gov/news-events/cybersecurity/rss`, which returns **HTTP 404**
  from two independent egresses, although the registry had already recorded it as
  deprecated and named the replacement (`/blogs/cybersecurity-insights/rss.xml`, live).
  Seven duplicates were dropped (no filter keywords lost) and fifteen entries repointed.
- **The trap avoided:** those fifteen had no `filter_keywords`, and an empty list accepts
  every item, so a naive repoint would have tagged **600** blog posts as announcements for
  FIPS 199, SP 800-63 and the rest over 90 days. With revision-agnostic identifier keywords
  derived from each feed's own label (`FIPS 201`, not `FIPS 201-3`, so a 201-4 announcement
  still matches), the same window yields **1**, a genuine hit.

### Not reproduced — no code change
- `build_reverse_index.py` "did not finish after 7 minutes": here it completes in **1 s**
  on a freshly generated 30.5 MB catalog. The obvious causes don't fit the report (a
  missing catalog exits immediately, a partial one fails fast in `json.load`). The docs now
  mark the step optional, since grc.db's reverse_index view serves reverse queries, and the
  reporting session has been asked for OS, Python version, and catalog size.

## [0.13.0] — 2026-09-19 (phase 46 — SCF 2026.2 ingested, rollback-tested; the phase-45 versioning miss repaired)

MINOR: the canonical SCF framework name changes on the query surface (alias-preserved) and
the SCF witness tier expands. No schema bump.

### SCF 2026.2 ingested (released upstream 2026-07-08; on disk since this phase)
- Workbook + errata swapped for the upstream 2026.2 release (the repo renamed its file set
  to kebab-case: `secure-controls-framework-scf-2026-2.xlsx`, plain `errata.txt`).
  Byte-compared re-fetch (sha `9e0a4df4…`) before pinning.
- **Measured deltas** (probe scripts under the phase-46 audit doc): SCF control ids
  **+66 / −0** (1,468 → 1,534; new Quantum Security **QTS** domain — the errata enumerates
  only 65, omitting NET-06.9); the **800-53 projection is IDENTICAL** (1,117 edges / 777
  controls, +0/−0 — including the errata's "Updated Mapping: SAT-03.2, SAT-03.6" rows,
  which normalize to the same edges); fan-out witness **8,609 → 8,983** (800-172 R3 +303,
  800-171 r3 +62, CIS +9); SCF consensus-voter pairs **15,843 → 15,906** (+625/−562,
  CIS-concentrated); **confirmed 23,485 → 23,551** (+66, witness-supported only —
  restated in `docs/BENCHMARK.md`).
- **Label**: canonical `SCF 2026.1` → `SCF 2026.2` (vocab 1.11.0); `SCF 2026.1` remains an
  alias so existing queries resolve. The loader and the consensus voter now resolve the
  workbook **path and sheet from `source_manifest.json`** (they were hardcoded — the sheet
  is renamed every SCF release); the label is spelled once
  (`spine_loader.SCF_FRAMEWORK_LABEL`). Two renamed fanout headers re-pinned
  (GDPR "+2016", 800-172 "R3").
- Registry currency: feed `scf` artifact split closed (artifact_status → current);
  `au-scf` records the ingest; `framework_changelog.json` gains
  `chg-scf-2026.1.1-to-2026.2` (minor_revision, human_confirmed, two-origin provenance).
- Deliberately NOT ingested: the new Focal Documents sheet, maturity-model and
  compensating-controls criteria — recorded so the omission is never mistaken for an
  oversight.

### Versioning repair (correction of record — the phase-45 close missed two checklist items)
- `VERSION` still said 0.12.0 while this changelog said 0.12.1, and no 45-pre/45-close
  snapshot anchors were cut. Repaired at phase-46 open (`26720f6`): VERSION 0.12.1,
  retroactive 45-pre/45-close anchors (both CI-green shas), and the 46-pre baseline.
- Permanent gate: `count_truth` claim `version_current` — the latest changelog heading and
  `VERSION` must state the same version. Proven **red on the live drift** before the repair,
  green after; it fires on every future divergence in either direction.

### Rollback (tested, not assumed)
Anchor `46-pre` = `26720f6` (`ledger/snapshots.json`). To roll the ingest back:
```
git checkout 26720f6 -- \
  "canonical-sources/source_data/Secure Controls Framework (SCF) - 2026.1.1.xlsx" \
  "canonical-sources/source_data/scf/Errata - SCF 2026.1.1.txt" \
  canonical-sources/source_manifest.json canonical-sources/framework_vocab.json \
  canonical-sources/feed_registry.json canonical-sources/anticipated_updates.json \
  canonical-sources/framework_changelog.json \
  cross-mapping/engine/spine_loader.py cross-mapping/engine/consensus_detector.py \
  cross-mapping/tests/test_spine.py cross-mapping/tests/validate_spine.py
git rm "canonical-sources/source_data/secure-controls-framework-scf-2026-2.xlsx" \
       "canonical-sources/source_data/scf/Errata - SCF 2026.2.txt"
# rebuild + full gate battery; record the rollback here (CHANGE_MANAGEMENT.md procedure);
# docs revert by the same checkout. Rehearsed in a scratch worktree at phase close —
# the rebuilt 2026.1.1 tree reproduces scf_direct=1,117 / scf_composed_edges=8,609 /
# label 'SCF 2026.1' (transcript: docs/audits/phase-46-adversarial-audit.md).
```

## [0.12.1] — 2026-09-19 (phase 45 — currency sweep: a vacuous checker, a ten-week miss, and the fixes)

PATCH: registry currency + a re-pin + two monitoring fixes. No schema bump, no
query-surface change, no mapping change.

### The finding about the finder
- The monthly drift check's "no drift" verdicts (August and September) were **structurally
  vacuous**: `stage_check` copied each feed's stored `artifact_status` into its
  classification, so `registry_stale` was unreachable. Proof: **SCF 2026.2** (2026-07-08 —
  Quantum Security domain, compensating-controls lists, STRM refresh) sat behind a
  "current" echo for **ten weeks**, `last_verified` two days before the release.
- Fixed: the 19 `check_strategy: github_release` feeds now get a **live** comparison
  (releases API tag vs `current_version`, boundary-guarded so a shorter tag can never
  satisfy a longer pin, failing CLOSED to `check_failed`); every other row is labeled
  `stored_status_only` so an echo can never again read as a verdict. Red proof:
  `standards_refresh.py --selftest-release-check` replays the SCF incident (6/6, incl. the
  fail-closed 403 case).

### Horizon currency (anticipated_updates 76 → 77)
- **Materialized:** CRA Art. 14 reporting obligations in force 2026-09-11 (EUR-Lex verbatim
  re-confirmed); FedRAMP 20x Class B&C pipeline open 2026-08-31 (timeline unamended past
  its date, phase-42 convention).
- **Reopened undated:** the CMMC task-force report window (2026-07-13 + 60 days) elapsed
  with **no public outcome** — `no_fixed_date`, THIN single-secondary evidence recorded
  (DoW CIO: "over 1,100 responses"), **ODP baseline and suspension records stay frozen**.
- **Early signals (origin-verified):** PCI SSC "beginning the next iteration of PCI DSS"
  (blog, 2026-06-03; RFC 3 Jun–20 Jul); HITRUST CSF **v11.9** "later this year" (blog,
  2026-07-31) → window ≤2026-12-31.
- **New record `au-scf`** (the gap that let 2026.2 go dark); OWASP detection URLs repointed
  (ASVS old path 404, LLM Top 10 → genai.owasp.org); Gemini cv refreshed; parl.ca 403 and
  bcn.cl JS-shell walls recorded honestly.
- **Elapsed-open lens:** `horizon_monitor.py` now reports every open record whose dated
  window has passed **regardless of grace** (the three above sat mechanically "watching"
  inside grace); proven against the real registry (3 before the batch, 0 after).

### FedRAMP consolidated rules re-pinned 2026.07.14.01 → 2026.09.13.02
- Entity sets identical (+0 −0 across KSI/FRR/CTL/FRD; CTL byte-equal); loader-visible
  delta is **one rule statement** (CCM-OCR-AVL "(if applicable):"). KSI 10/46/373 claims
  unchanged; double-build digests identical.
- Two reader-relevant metadata shifts documented (manifest notes + audit): Rev5 continuity
  grace default **2027-01-01 → 2027-07-01**; **Class A dropped** from CSF/CCL subset
  applicability. The `fedramp-20x` feed cv (which had drifted to 2026.07.06.01 internally)
  now matches the manifest pin.
- SCF 2026.2 **ingest deliberately not done** — scoped in the audit doc as a dedicated
  phase (SCF is the largest consensus voter; −5,378 edges on removal).

Audit: `docs/audits/phase-45-adversarial-audit.md` (INDEX row added — including the note
that phase 45 makes the first `feed_registry.json` writes under the closing gate).

## [0.12.0] — 2026-08-16 (phase 44 — a retraction, three identifier defects, and a permanent planning standard)

MINOR: a new framework label, corrected data, two new gates. No schema bump, no query-surface
break.

### RETRACTION — phase-43 finding B-2 was wrong
- **Claimed:** 18 genuine CCI bridge gaps, two of them STIG-exercised. **True: zero gaps.** All
  231 `candidate` anchors are stale-identifier artifacts — **214** where DISA's own Rev-5
  reference points elsewhere and our bridge already follows it, **17** Appendix-J privacy
  enhancement ids with no Rev-5 reference at all.
- **The probe:** each candidate's claimed control compared against `disa_ccis.nist_rev5_refs`
  and our `cci_bridge` row. CCI-000297 claims `CM-2(1)`, DISA says **`CM-2`**; CCI-002364 claims
  `AC-12(1)`, DISA says **`AC-12(2)`**; CCI-002508–2512 claim `SC-34(3)`, DISA says **`SC-51`**.
- **Why it happened:** each pair was judged on whether the CCI's text matched the claimed
  control's *title* — it did, every time — without consulting the authority. **Text
  plausibility is not authority.**
- **No number moves with the retraction**: `candidate` anchors already produce `weak` framework
  rows, and no data was ever changed on B-2's strength. Finding B-3 (two transposed CCIs) is
  *strengthened* — DISA's references confirm the republications have them swapped.
- The worksheet is re-dispositioned in place with `authority_checked` on all 231; the loader
  docstring and validator label no longer call the class a "gain"; the anchor verdicts are now
  defined in `framework_vocab.json`.

### HIPAA citations now carry the label of the rule they cite
- 45 CFR Part 164 has three subparts and each is its own rule. `consensus_detector._canon`
  accepted any `164.xxx` and labelled all of it "HIPAA Security", putting **95 Privacy Rule and
  23 Breach Notification citations under the Security Rule** (118 master rows: SOC 2 47 · PCI 35
  · 800-53 25 · ISO 9 · 800-171 2).
- Routing added at `_row_pairs`, the single choke point all four voters pass through.
  `HIPAA Breach Notification` is a new label registered as deliberately distinct;
  `master_frameworks` moves **35 → 36** and the stored-pair space **60 of 595 → 68 of 630**.
- **A guard added at the same time suppressed 38 manufactured pairs** between subparts of one
  regulation, which splitting the label would otherwise have created. The count is printed at
  build time because it could not be measured before the fix existed.
- **Not fixed, and said so:** the consensus surface still stores `164.308` where the projection
  carries `164.308(a)(1)(ii)(A)`. `consensus_key` coarsens to that level deliberately, and
  re-granularising moves `w_consensus`, `master_mappings`, overlap and the scenario pins
  together.

### Two more identifier defects closed
- **SOC 2 category headings rejected:** `normalize_tsc_id` accepted a `.0` minor, so `P4.0` (a
  category) was treated as a criterion in **11 master rows and 173 consensus edges**. No
  published criterion has a zero minor. Master rows 97,668 → 97,657.
- **Framework-name vocabulary reconciled and gated:** 25 labels the build emits were undeclared
  in `framework_names.allowed` — including `HIPAA Security` itself — while `HIPAA Security Rule`
  was declared and used by nothing. New **validator check 21** fails on any emitted-but-
  undeclared label (declared-but-unused stays legal), proven red by removing a live label.

### The adversary re-draw, run rather than described
The phase-43 audit named its most-likely-wrong claim and the probe that would overturn it. Phase
44 ran it: an equal-allocation draw of **146 edges across 26 pairs** (79 reusing phase-43
verdicts, 67 newly adjudicated). **Unsupported holds — 20.5% vs 20.2%, z = 0.08** — so the
headline survives, and the tier remains statistically indistinguishable from the authoritative
stratum (z = −0.36) and far better than the hub (z = −5.14). **Supported does not hold: 49.6% →
39.0%**, the difference moving into `SCOPE_MISMATCH`, so that figure must always be quoted with
its allocation.

### The planning standard is now permanent
`protocol-layer/planning-standard.md` — the seven questions per workstream, a research record
where every number names its probe, **code executed read-only before it enters a plan**, and an
adversarial check that is run rather than described. Every rule cites the failure in this
repository that it prevents. Cited from `CLAUDE.md`, the quality gate and the recovery package;
a compact copy in the user-level conventions file governs plans in every repository.

### What did not change
No schema. The confirmation headline is unmoved at **23,485 of 180,413**. Moved digests:
`consensus_edges`, `master_mappings`, `framework_labels`, `framework_cci_confirmation`,
`scf_composed_edges`, `anticipated_updates`.

## [0.11.0] — 2026-08-16 (phase 43 — everything still open: measured, coded, and gated)

MINOR: new registered claims, a new validator check, new manifest keys, committed audit
evidence, and two adjudications. No breaking change, no schema bump, and **no mapping row was
mutated, promoted, re-tiered or deleted**.

### The consensus layer's biggest voter had no provenance
- `canonical-sources/crosswalk_80053_master.json` was committed on 2026-07-01 as material
  "staged for future ingestion", was never registered in `source_manifest.json`, and carries
  **no upstream URL, edition or retrieval date** — while voting in **4,071 of the 6,842
  strong/moderate consensus edges**. Dropping the voter would take strong+moderate 6,842 →
  3,537 and `strong` 910 → 148.
- Measured per column against the loaded projections: its PCI column is 1,348 of 1,351
  assertions already present from other sources (a restatement, so not an independent vote
  there), while SOC 2 TSC, HIPAA, 800-171r3 and ISO contribute **1,062 original mapping
  assertions that appear nowhere else in this repository**. Its SCF column is not read by the
  voter at all.
- **Nothing was re-weighted.** The file is registered with the gap recorded, the sensitivity is
  reproducible via the new `cross-mapping/tests/consensus_sensitivity.py`, and the decision is
  left to a later deliberate change. Published in `docs/BENCHMARK.md`.

### Two vocabulary statements the engine contradicts — corrected, with no number changed
- `framework_vocab.json` claimed the confirmation witnesses were "independent by construction".
  They are not, at the anchor layer: acasehs r4/r5 and trackr are **derived republications of
  the same DISA list** (their own metadata says so), which is transcription fidelity, not
  independent authority. STIG usage is the one independent anchor witness and covers **541 of
  5,592** anchor rows against the DISA bridge's 5,361. **The 23,485 headline does not inherit
  this**: `confirmed` additionally requires a CCI-level witness — a second same-anchor publisher
  or a STIG rule — neither derived from DISA.
- The vocabulary defined `corroborated` as "exactly one agreement witness". **18,338 of 102,497
  corroborated rows carry two or more.** The definition now states the rule the engine
  implements.
- **`validate_spine` check 20** re-derives every stored verdict from that row's own witness
  columns: 180,413 of 180,413 match. Proven red against a tampered copy before acceptance.

### Manifest coverage was hand-kept and had drifted
- `build_db`'s `row_counts` was a literal 40-name tuple; the digest block beside it had been
  derived from `sqlite_master` since phase 31-2 precisely because "a hand-kept list is how
  coverage gaps arise". It had: `framework_cci_confirmation` (180,413) and `scf_composed_edges`
  (8,626) were missing since phases 38 and 40. Counts are now derived from the same source and
  exclusion list — 40 → **42 keys**, two additions, zero removals.
- With the manifest key finally present, the two headline figures are registered with
  `count_truth` (**15 claims**): `cci_confirmation_pairs` and `cci_confirmed_count`, both proven
  red against drifted docs. They cite `docs/BENCHMARK.md` only — STATE and CHANGELOG state these
  numbers inside historical phase records, and citing those would force a future legitimate
  change to rewrite history to satisfy a checker.
- Two stale per-framework figures corrected (CIS 1,399 → 1,400; CSA CCM 247 → 318), and the
  claim mechanism's real limit recorded in `doc_claims.json`: a claim asserts a doc states the
  value *somewhere*, not that every restatement agrees.

### The phase-36 audit evidence was one container-death from gone
- Its seeded frame, all **220 sample keys** and the 40-row worksheet lived only in a session
  scratchpad, while STATE parked an "independent re-label" item pointing at that file. All 220
  keys were verified to still resolve and are now committed under `docs/audits/data/` with a
  README. The worksheet ships with its verdict field **null**, as it always was — the 65
  verdicts exist only as prose in the phase-36 report, and an empty worksheet is the better
  starting point for an independent labeler anyway.

### Two adjudications, both deferred for six phases (`docs/audits/phase-43-adjudication.md`)
- **Consensus cross stratum**, seeded n=120 of 3,422: **49.6% supported, 30.3% scope-mismatch,
  20.2% unsupported** (CI [13.9, 28.3]). Against phase 36's reference points the tier is
  significantly better than the hub (63.2%, **z = −5.01**) and statistically indistinguishable
  from the authoritative stratum (25.0%, z = −0.39). Failures concentrate: **20 of 21
  HIPAA-side edges fail** because every HIPAA identifier in this stratum is a whole 45 CFR
  section; three edges carry `164.530`, a Privacy Rule section, under the label "HIPAA
  Security".
- **All 231 `candidate` CCI anchors**: **209 (90.5%) are stale Rev-4 Appendix-J privacy ids**
  (AR/TR/DM/IP/DI/SE/UL/AP) that do not exist in Rev 5 — not gains, despite the code calling
  the class "a gain to review". **18 are genuine bridge gaps** whose CCI text matches the
  claimed control verbatim, two of them STIG-exercised (`CCI-000297 → CM-2(1)`,
  `CCI-002364 → AC-12(1)`). **Two are transposed in the republications**: CCI-002231 and
  CCI-002331 each match the other's claimed control exactly.

### Registry truth
- Two closed FedRAMP records carried `trigger_signal`s naming a state **no FedRAMP page
  publishes** (phase 42 measured this); they now name the timeline entry an observer can check.
  The ARC-AMPE detection mismatch is recorded in the detection block itself, not only in notes.
- The GDPR second-publisher lead is **closed as refuted**: the two on-disk GDPR workbooks are
  keyed by a vendor's own control ids rather than 800-53, are provider-proprietary, and cannot
  serve. GDPR's zero stands and its cause is stated.

### What did not change
No schema, no query surface, no mapping data. The registry edit moved exactly one table digest
(`anticipated_updates`); every other digest is identical to the phase-42 close, and the build is
deterministic across a double rebuild of all 42 tables.

## [0.10.2] — 2026-08-16 (phase 42 — the tidy-up sweep: every missed item, closed with evidence)

PATCH: audit records, registry currency, and ledger hygiene. No schema change, no query-surface
change, no mapping data changed.

### The owed audit, and why it was late
- **`docs/audits/phase-35-adversarial-audit.md`** — the closing adversarial audit the
  regulatory-phase gate required when phase 35 shipped on 2026-08-10. It was never written and
  the omission surfaced only in this phase's missed-items sweep. **This was the second
  occurrence of the identical miss**: phase 34 shipped without its audit and was cited for it
  (finding 34-B, written by phase 35 — which then repeated it). The document says so in its
  first line. Its scope covers the phase-35 registry surface and this phase's own registry
  writes jointly, so the gate is satisfied once for both.
- Results of record: both pins re-fetched live and **byte-identical**
  (`fedramp-consolidated-rules.json` 567,435 B; the govinfo FR PDF 1,067,294 B); 18/18 HIPAA
  Federal-Register verbatims re-assert in the pinned extraction; the FedRAMP re-pin's
  guidance-only claim re-verified by structural recount (KSI 10 families / 46 indicators / 373
  control refs, FRR 17, CTL 14); conformance walk over all 76 records with 0 violations; trap
  sweep clean (its 2 grep hits are the phase-34 audit describing its own sweep); 0 frozen
  `au-cmmc-*` lines touched; commit hygiene clean across all 6 phase-35 commits.
- Adversary result: the pre-named claim — that the ITSG-33 withdrawal and ARC-AMPE downgrade
  chose cadences that would bury both records — is **refuted**; both return as `DUE_REVIEW` at
  2027-02-15. The nuance kept rather than dropped: a "quarterly" `no_fixed_date` record
  resurfaces at ~180 days, not ~90, because the monitor uses twice the poll cadence.
- **`docs/audits/INDEX.md`** — the corrective for a rule that failed twice unobserved: an
  obligation ledger for phases 32→42, with rows 34 and 35 permanently marked `satisfied-late`
  and the discovering phase named. Unfilled obligations appear as visible GAP rows. Honestly
  labelled procedural — no CI-evaluable hook exists without git-history heuristics — but both
  prior misses happened precisely because no list existed. A phase close-out checklist in
  `CHANGE_MANAGEMENT.md` puts the gate question first, and `quality-gates.md` now points at
  the ledger.

### The five elapsed horizon windows, resolved at origin
Each had a window in the past with `last_checked` predating its close; the monitor read clean
only because escalation grace had not caught up.
- `au-fedramp-ready-sunset` (2026-07-28) and `au-fedramp-rev5-bc-temp` (2026-08-10) — one read
  of the authority's own timeline serves both: it still carries each milestone verbatim and
  unamended after the date. Both close **materialized on elapsed, unamended schedule**, with
  the limit stated in the record: FedRAMP publishes no completion notice for timeline
  milestones (the certification-path page 404s, `/legacy` and `/20x` carry no state sentence,
  the marketplace is a JS shell), so this is an inference from schedule elapse, not a state
  confirmation.
- `au-cmmc-rfi` — the comment period closed 2026-08-14; the record closes on that elapse. The
  war.gov release answered **HTTP 403** on re-attempt, so no closure or extension statement
  could be read and the record says so; its due-date sourcing remains THIN. Tied forward to
  `au-cmmc-taskforce-report` (~2026-09-11), whose window this phase does not alter and which
  is the unfreeze event for the deferred ODP baseline work. Frozen CMMC records untouched.
- `au-disa-cci-quarterly` — public.cyber.mil answers HTTP 200 with the DoD Login Portal ADFS
  page, so the recorded SSO wall is **re-confirmed, not resolved**; the July window closed
  unobserved and rolls to 2026-10-31 on the record's own quarterly cadence — a re-date with
  basis, never a date claimed from an authority.
- `au-swift-cscf-2026` — swift.com does not respond from this environment (Wayback errored
  too); DEAD_END re-confirmed and the annual window rolls to July 2027 on the same basis.
  `current_version` stays CSCF v2025: no v2026 publication has been observed.
- `au-fedramp-class-bc` (2026-08-31) has **not** elapsed; it gained only a fresh observation
  and no window change.
- Resurfacing proven, not assumed: the rolled records return as OVERDUE at 2026-12-15 (DISA)
  and 2027-10-15 (SWIFT), i.e. past each record's own grace period.

### Ledger hygiene
- `40-close` pointed at `ac6e2f7`, the sha this session itself flagged `known_good: false`
  (red CI). Added `40-close-clean` → `ea03cf7` as the verified-green phase-40 restore point and
  cross-referenced it from the red entry; noted the true phase-41 close (`08bdd16`) on the
  `41-close` anchor, which names the gates commit. Additive only — no history rewritten. Every
  `known_good: false` entry now names its green alternative.

### What did not change
No mapping data, no schema, no query surface. The registry edit moved exactly one table digest
(`anticipated_updates`) — enumerated, not silent — and the build remains deterministic
(double-build identical across all 42 tables). Record count stays 76; `count_truth` 13 claims
green; benchmark metrics at or above pins.

## [0.10.1] — 2026-08-15 (phase 41 — the phase-40 failure classes, made structural)

### Incident record (researched with proofs; disconfirmed hypotheses listed so they are never re-chased)
- **Red CI at the phase-40 data commit**: the schema version moved in code while four docs
  restating it lagged; `count_truth` blocked in CI as designed. Layered causes: the push that
  shipped it skipped the prose-mandated rehearsal (nothing mechanical prevented that — no
  hook existed), and the 5-file manual bump ritual had opened the same drift window four
  times in one session before finally escaping.
- **False "CI not scheduled" reports**: the session proxy intercepts raw `curl` to
  `api.github.com` with a JSON error body, and the ad-hoc pollers' `.get('workflow_runs', [])`
  made a blocked API indistinguishable from zero runs. Compounded by GitHub's real 1–10 minute
  run-scheduling latency and by the proxy's behavior changing mid-session. Disconfirmed:
  rate limiting (auth-injected limit 15,000, unused) and head_sha filter semantics (the API
  was never reached). Live re-test during this phase: the REST path is blocked with HTTP 403
  even with the shell's bearer token — the GitHub MCP tools are the only working in-session
  path, and the new status reader reports exactly that instead of a false negative.

### Prevention shipped
- **`tools/hooks/pre-push`** runs the full CI rehearsal and refuses the push on failure;
  bypass (`DBZ_SKIP_REHEARSAL=1`) is deliberate and loud. Proven refusing the reproduced
  incident (schema drifted → push blocked) and passing a clean tree. Install is recovery step
  0 and a conventions rule; the rehearsal prints a reminder when the hook path is unset.
- **`tools/bump_schema.py`** bumps the code constant and every doc `doc_claims.json` cites,
  all-or-nothing with ambiguity refusal, finishing with the checker it exists to satisfy.
  Proven: incident reproduced red, tool green across 5 files, refusal leaves nothing written.
- **`tools/ci_status.py`** — error / empty / data as distinct exit codes; the captured proxy
  payload is pinned in a selftest wired into CI and the rehearsal mirror; `--wait` prints the
  scheduling-latency expectation up front; sha filtering is client-side by full-sha prefix.
- **Drift invariant 16** fails if the hook is deleted, non-executable, or edited to skip the
  rehearsal (proven red against a defanged hook). Conventions gain a session-mechanics
  section; the invariant count restatements move 15 → 16.

### What did not change
No data, no schema (3.18 stands), no query surface. `grc.db` content is untouched by this
phase; the build was not re-run because nothing feeding it changed.

## [0.10.0] — 2026-08-14 (phase 40 — the SCF fan-out witness)

Phase 39 closed calling the single-publisher ceilings "data acquisition, not code." One unchecked
assumption made that premature: the SCF workbook on disk carries 45 framework mapping columns, and
only the 800-53 column had ever been loaded.

### Added
- **`scf_composed_edges`** (schema **3.18**) — 8,626 edges from SCF→X columns composed with
  SCF→800-53, column roles pinned in `source_manifest.json` (`structure.fanout_columns`), every
  token gated by an existing normalizer (unparseable tokens dropped AND counted: SOC 2's 788
  are `-POF` points-of-focus, correctly rejected). New normalizers: `normalize_gdpr_article`
  ('Article 24.2' → '24(2)'), `normalize_172_id` ('3.1.2e' → '03.01.02E', version-caveated in
  the manifest note).
- **`w_scf_composed`** — supports-only witness (the X→800-53 composition is ours, not SCF's;
  same honesty rule as `w_olir_composed`), matched per anchor. Results: **SOC 2 0→69 confirmed**
  (SCF + STIG + confirmed anchor; spot-check: A1.1 availability → SC-5 denial-of-service CCIs),
  **800-172 r3 0→5**, GDPR 96→303 corroborated, CCM 318, overall confirmed 23,339→**23,485**.
- One more F-6 instance fixed en route: projection SOC 2 natives carry an `AICPA 2017 ` prefix
  the SCF side lacks; `corroboration_key` gained a SOC 2 branch through `normalize_tsc_id`.

### Honest ceiling that remains
GDPR stays 0 confirmed: the SCF witness is control-granularity and GDPR has no CCI-level witness
anywhere, so `corroborated` (303) is its ceiling until a second publisher maps it to 800-53.

## [0.9.0] — 2026-08-13 (phase 39 — confirmation-layer remediation and correction)

Remediates why 286,642 of phase 38's pairs were unconfirmed — and corrects phase 38's own
headline in the process.

### Corrected
- **Phase 38's 53,046 confirmed was overcounted.** Its publisher witness was anchor-blind:
  two publishers of a control were credited to every CCI the control could reach. Publishers now
  count **per anchor control** (both must have placed the coarse control on the same 800-53
  control the CCI hangs under). **The number of record is 23,339 confirmed** of 180,413 pairs.
  Recorded here and in `docs/BENCHMARK.md`, never smoothed over.

### Fixed
- **FedRAMP graded as a foreign framework** — 252,917 of the 286,642 reachable rows (88%). It is
  now derived from the owner's own `baseline_low/moderate/high` flags per the master surface's
  documented design: 2,777 authoritative rows (302 confirmed via STIG exercise, 1,840
  corroborated), witness `w_baseline_authoritative`.
- **Publisher counting defeated by the F-6 id-dialect class** — exact-`native_id` keying meant
  CMMC's two publishers never met (0 multi-publisher natives exact vs 17 via
  `spine_normalize.corroboration_key`; ISO 4 vs 23). Counting now joins through the coarse key
  (witness join only; stored ids untouched). CMMC gains its first confirmed rows (55).

### Added
- **`w_olir_composed`** — NIST-published X↔CSF-2.0 OLIR pairs composed with NIST's own
  CSF-2.0→800-53 mapping, matched per anchor. Control granularity: supports, never carries.
  CSA CCM 0→247 confirmed, NIST SP 800-171 r3 0→99, SCF 0→63; reachable overall
  286,642→27,145.
- **Gate extensions (check 19)**, both proven red against tampered data: FedRAMP rows must carry
  the baseline witness; control-granularity witnesses (consensus/baseline/olir) still cannot
  carry a confirmation alone. Confirmed floor re-pinned at 18,000 (measured 23,339).

### Honest ceilings (stated, not patched)
`weak` (28,898) is an anchor-layer fact needing new anchor witnesses; GDPR / SOC 2 / 800-172 r3
stay at 0 confirmed until a second mapping publisher exists; STIG coverage of 539 CCIs is
verified complete. All three are data-acquisition items, not code.

## [0.8.0] — 2026-08-13 (phase 38 — the framework→CCI confirmation layer)

Delivers the repository's stated objective: converge every framework onto **confirmed CCI
mappings** rather than reachable ones.

### Added
- **`framework_cci_confirmation`** (schema **3.16**) — one row per (framework, native_id,
  cci_id) with independent witness counts and a derived verdict. **478,610 pairs:
  53,046 confirmed · 81,933 corroborated · 286,642 reachable · 56,989 weak.**
  Before this, frameworks reached CCIs only by transitive join (framework → r5 sub-part →
  `cci_bridge`), which asserts a path exists but never that anyone checked it. The convergence
  machinery already existed one layer down (`cci_mapping_corroboration`, 4,285 confirmed
  CCI→800-53 anchors); nothing had ever combined it with the framework layer.
- **Witnesses, independent by construction** (`cross-mapping/engine/cci_confirm.py`):
  a second mapping publisher on the same anchor · the CCI's own anchor being multi-witness
  confirmed · a STIG rule actually exercising the CCI · another framework agreeing via
  consensus · sub-part precision. The consensus witness matches at control granularity, so it
  may support a confirmation but never carry one alone.
- **`dbz_query cci --framework <fw> [--verdict ...]`** — per-framework verdict breakdown and
  per-CCI witness lists. Output states plainly that `reachable` is not a mapping.
- **`validate_spine` check 19** — verdict vocabulary exact, derivation total, every `confirmed`
  row has a confirmed CCI anchor plus a CCI-level witness plus a traceable witness list, and a
  confirmed-count floor pinned at 40,000 (measured 53,046). Proven to fail two ways against
  corrupted data before acceptance.

### Notes
- Frameworks with one publisher and no STIG-exercised CCIs cap at `corroborated` — CSA CCM,
  GDPR, CMMC 2.0 and FedRAMP r5 report 0 confirmed. That is the honest ceiling of their present
  evidence (phase-36 finding F-4), not a defect, and it is visible rather than implied.
- A label-dialect bug was caught during development: consensus writes `CIS v8` / `SOC 2 (TSC)`
  while the projection writes `CIS CSC v8.0` / `SOC 2`, so the consensus witness silently never
  fired. Fixed by routing through the master surface's own canonical map — the same F-6 class
  phase 37 addressed.

## [0.7.0] — 2026-08-13 (phase 37 — remediation of the phase-36 accuracy audit)

Closes all eleven findings (F-1 … F-11) from `docs/audits/phase-36-master-accuracy-audit.md`,
plus one found during remediation (F-12). Per the approved plan: **no master or projection row
was deleted and no tier was re-rated** — the hub block is annotated, not pruned.

### Fixed
- **F-7 (HIGH) — prose stored as control identifiers** (`49047ee`). `cmmc171` wrote the 800-171A
  assessment-objective *sentence* into `native_id` at the top confidence tier (0.95); 100% of
  page 1 of the obvious 800-171 query showed sentences where ids belong. The crosswalk has no
  800-171 id column, but the CMMC practice id encodes the same objective, so
  `normalize_171_objective_id()` derives `AC.L1-3.1.1(a.)` → `3.1.1[a]` — the exact form the
  HITRUST hub already used. Shared native ids between authority and hub went **0 → 313**, which
  also created the second hub-vs-authority comparison now recorded in `docs/BENCHMARK.md`.
  Prose stays recoverable: every row carries `source_file`/`source_sheet`/`source_row`.
- **F-2 (MED) — bare-zero answers** (`6bb93f0`). A resolvable pair with no stored rows returned
  `0 master mapping(s)` while `overlap` answered 6.8% for the same pair. It now returns a
  structured gap with measured stored-pair coverage and a pointer to `overlap`. A filter that
  empties a *stored* pair reports that distinctly — claiming "not stored" would be false.
- **F-8 (MED) — discarded composition evidence** (`53e0bd3`). Cross-framework edges now carry
  the shared 800-53 anchors both sides project onto: **117 → 1,379 rows**. Spoke edges are
  deliberately excluded — there the control is an endpoint, not a shared pivot.
- **F-1 / F-4 / F-5** (`146ec31`). The README no longer calls the surface "any-to-any" (60 of
  595 pairs are stored); README and architecture doc now disclose that 84.6% of edges derive
  from one licensed artifact; the CCM manifest entries say 1,683 distinct pairs, not 1,684
  (the source repeats `LOG-09 → AU-12(3)`).
- **F-6 (HIGH) — the hub block was almost unauditable** (`8153945`). Authority and hub wrote
  incompatible id dialects, so 82,825 hub rows could be checked on 52 native ids.
  `corroboration_key()` collapses both sides to a shared granularity for comparison only —
  never overwriting stored ids. Frameworks clearing the 20-shared-id bar: **1 → 3**.
- **F-12 (LOW, found during remediation)** — 18 HITRUST control stems appear under 2+ title
  variants ("User Auth. for Ext. Connections" vs the full title), fragmenting 242 rows. The
  coarse key collapses them for corroboration.

### Added
- **F-10 (HIGH, keystone) — the edge-semantic model** (`8576485`). Schema **3.15** adds
  `edge_semantic` to `master_mappings`: `equivalent` / `supports` / `co_referenced` / `informs`,
  derived mechanically with no per-edge judgment, vocabulary in `framework_vocab.json`. Exposed
  in `master` output and as `--semantic`. **12.6% of edges are source-stated shared work; 82.6%
  are hub co-references.** A correction landed mid-phase: authority is read from the *tier*, not
  `relationship_basis`, because NIST's own OLIR exports arrive as `derived_cardinality` and were
  being demoted to `informs` (that fix moved the figure from 9.5% to 12.6%).
- **F-11 / F-9 (HIGH) — two labeled overlap metrics** (`82e2567`). The shipped percentage keeps
  its value but is renamed **co-reference** (topical association). A new **shared work %** counts
  only source-stated edges. SOC 2 × ISO: co-reference **54.2%** (unchanged), shared work **0.0%**
  — SOC 2's projection is 100% hub-derived, so no source states shared work for that pair, and
  the output says so explicitly rather than hiding the zero. ISO × CSF 2.0 shows 46.8%. Overlap
  also now discloses per side how much of a footprint is single-source.
- **Regression gates** (`bb47665`), each **proven red against corrupted data** before acceptance:
  identifier hygiene (F-7), semantic totality + the co-membership conflation guard (F-10),
  anchor retention (F-8), auditability floor (F-6). Plus scenario 12 pinning both overlap
  metrics.

### Not done (deliberate, per the approved plan)
- **No pruning and no re-tiering** of the 82,825 hub rows. F-9's 63.2% is conditional on a
  semantic that this phase only just defined, and deleting licensed-source data on a 65-edge
  self-labeled sample would be indefensible.
- **The consensus stratum (3,422 rows) remains unadjudicated** — phase 36 labeled 65 of 220
  sampled edges. Since the flagship stored pairs are consensus-tier, this is the highest-value
  next audit.
- **No independent re-label** of F-9's sample; the author-as-labeler limit stands.

## [0.6.0] — 2026-08-10 (phase 35 — alias-resolution correctness, the missing phase-34 audit, carried-over regulatory items)

Phase 34 closed the phase-33 findings as written, but B-1 was written as an instance and the
class was never swept. Phase 35 swept it, and the class was worse than the original finding.

### Fixed
- **Alias resolution — one authority, no accidental substring matches** (`ae99dd7`). dbz had
  three query-time resolvers with three hand-maintained alias dictionaries, each ending in a
  "first substring match wins" fallback over a SQL-ordered list. Measured consequences:
  `master --framework-a csf` answered **HITRUST CSF** (because that label sorts before
  "NIST CSF") while `overlap` answered **NIST CSF 2.0** — one word, two frameworks, one
  session; `fedramp` resolved to a label with zero master rows (a silent empty answer);
  `nist-csf` errored as unknown on master while working elsewhere. New
  `cross-mapping/engine/framework_alias.py` is the single authority: the registry decides,
  declared-ambiguous terms raise with their candidates instead of guessing, family groups fan
  out only where an external instrument makes two labels one thing, and the substring fallback
  collects every match and rejects cross-family hits. `framework_vocab.json` → 1.2.0 with
  `ambiguous`, `data_gaps` and `family_groups` blocks (the CMMC group moves out of code).
  **Breaking for one input:** bare `csf` now errors and lists its three candidates.
- **Sibling disclosure** (`c84f509`) — a scoped answer is no longer mistaken for the whole
  family: `iso` names the ISO/IEC 27001 and 27002 labels it did not cover with measured row
  counts, plus a `sibling_labels` JSON key. Matching is by standard number, so unrelated ISO
  standards are not swept in. Version-ambiguous labels are still never merged.
- **FedRAMP consolidated rules re-harvested** (`55ffa93`) at 2026.07.14.01, closing drift the
  horizon record had carried since July. Diffed before re-pinning: guidance-only revision, KSI
  families/indicators/control references byte-for-byte unchanged, so no pinned count moved.
- **The two five-month-overdue horizon records resolved** (`1b7b8f3`) by chasing both at their
  authorities. ITSG-33 still serves the December 2014 Rev-4-based annex, so the unfounded
  March window is withdrawn; the ARC-AMPE watch is downgraded to THIN after its own detection
  URL proved to track the CMS ARS baseline. No date replaced by a guess.
### Added
- **Alias contract test** (`ae99dd7`) — `cross-mapping/tests/test_alias_contract.py` asserts
  agreement, non-emptiness, explicitness and declared ambiguity across all three resolvers,
  and pins the four historical regressions by input string. Proven red on the pre-fix code
  (15 failures) before the fix landed. Wired into `ci_rehearsal` and `standards-watch`.
- **HIPAA NPRM regulatory-text verbatims** (`3399a48`) — all 18 proposed items now quote
  90 FR 898 itself, closing the follow-up two phases could not reach. hhs.gov refuses this
  environment; govinfo serves the Federal Register original, pinned by sha and extracted with
  pdfminer.six 20260107. Each quote is labelled regulatory text or preamble and was
  mechanically asserted present in the pinned document before being written.
- **Phase-34 adversarial audit** (`7737b26`) — `docs/audits/phase-34-adversarial-audit.md`,
  required by the regulatory-phase gate and missing when phase 34 closed. It records both the
  omission and that phase 34's own changelog entry read as a class fix when only the CMMC
  instance was closed.

## [0.5.1] — 2026-08-09 (phase 34 — remediation of the phase-33 audit findings)

Phase 33 was a read-only independent audit of the phase-32 series (8 commits / 37 files):
0 CRITICAL, 1 HIGH, 4 MED, 5 LOW. Every regulatory claim, pin, and count held; this release
fixes the defects it did find. Audit record: the phase-33 log; findings referenced by id.

### Fixed
- **B-1 (HIGH)** (`49aedce`) — master-surface CMMC alias resolution. `master --framework-a
  cmmc` returned 0 rows while 105 SOC 2 × NIST SP 800-171 r2 master pairs existed: the
  `framework_labels` authority maps an alias to ONE canonical, but CMMC's program reality
  spans two labels (Level 2 assesses against 800-171 r2 per the May-2024 class deviation).
  `_MASTER_FW_GROUPS` + `_master_fw_set()` fan the alias out across both labels in pair and
  control modes, rows keep their true labels, and the header names the fan-out and its
  basis. Scenario 11 pins the answer (measured 105, band ±15%) plus the presence of
  r2-labeled rows. The dead alias entries phase 32 added to the legacy `_resolve_fw` map
  (which serves only `unified_mappings`-backed commands) are removed.
- **C-1 / C-6 / C-2 (MED, LOW, LOW)** (`38b69f0`) — horizon record repairs: `au-iso-15408`'s
  empty provenance URL now cites the attempted portal hop (with `source_urls`/`detection`
  filled); `au-fedramp-class-a`'s baseline version reflects the opened pipeline instead of
  "pre-pipeline" on a materialized record; `au-eu-ai-act`'s artifact names the obligations
  milestone its closing verbatim proves, with the acts-side evidence recorded.
- **G-1 (MED)** (`cd1449c`) — the audit-harness gap that let the empty URL ship is now
  mechanized: `load_anticipated_updates()` hard-fails on a non-http provenance URL in every
  terminal state, and `regulatory-provenance.md` §2 states that DEAD_END exempts content
  matching, never the citation. Validation tightening only — schema stays 3.14.
- **F-2 (MED, pre-existing)** (`28ff354`) — the monthly `standards-watch` workflow failed on
  every fresh checkout (`FileNotFoundError` on the generated catalog) and, once past that,
  would have built a silently degraded database (no OSCAL cache → `oscal_structural`
  controls=None, 0 objectives). Both build products are now produced on the runner. The
  failure and the fix were reproduced locally under hidden artifacts first;
  `tools/ci_rehearsal.py --standards-watch` makes that second fresh-checkout mode testable.
- **C-4 / G-2 / B-2 / NOTE-D3 / F-1 / A1 / E2** (`74f022a`) — record-keeping: the deliberate
  drop of `chg-dfars-clause-renumbering-2026` is recorded with its provenance-floor reason;
  the phase-32 audit doc's coverage sentence is corrected (75 of 76 fetched) and carries the
  phase-33 follow-up; the secret-scan docstring enumerates all three allowlisted prefixes;
  the ODP baseline pins the extractor version proven to reproduce it; the runbook gains the
  learned phase-hygiene rules (message length, anchor ordering, recording scope drops) and
  the rehearsal's coverage limit; three stale date labels now match their commits.

## [0.5.0] — 2026-08-09 (phase 32 — CMMC + HIPAA regulatory absorption, provenance hardening)
### Added
- **32-0** (`1cf7aa3`) — `protocol-layer/regulatory-provenance.md`: claim provenance blocks
  (URL + retrieved_at + verbatim + support label), terminal-state vocabulary, citation-loop
  escape, mutation-check intake, an 11-item GRC domain-trap list, recall/injection rules, and
  a recorded non-adoption boundary (decomposed from the maintainer's research-provenance
  skill v1.5.2 — 7 pieces adopted, the rest skipped with reasons). `quality-gates.md` gains
  a permanent regulatory-phase closing gate (adversarial audit with mandatory adversary
  output + residual risk).
- **32-2** (`c1f5f3b`) — CMMC posture absorbed on origin evidence: six suspension-aware
  horizon records (Phase 2 suspended 2026-07-13; RFI closing 2026-08-14; task-force report
  window; Phases 3/4 frozen; 171r3 transition signal), `au-nist-800-172` closed as
  materialized, `dfars-cyber` rescheduled high-priority with a clause-accurate label, new
  `cmmc-32cfr-170` feed (feeds 160→161), two FR agency slugs fixed, suspension + ODP memo
  PDFs sha-pinned. DB schema 3.14: enum-enforced provenance columns on
  `anticipated_updates`; eCFR loader gains Part 170 + a heading-extraction fix.
  *Deliberate scope drop:* the planned `chg-dfars-clause-renumbering-2026` changelog entry
  was NOT written — the Feb-2026 class-deviation memos stayed bot-walled at acq.osd.mil, so
  under the provenance floor there was nothing citable to record. The renumbering is carried
  in the `dfars-cyber` feed label as deviation clauses (not CFR changes); the entry gets
  written when a DPCAP memo is read at origin.
- **32-3** (`1a8ca33`, allowlist fix `4af0bf9`) — CMMC ODP transition baseline frozen per
  the user gate (WAIT for the task-force outcome): diff-ready memo text extraction, full
  32 CFR 170 XML as of 2026-08-01, comparison procedure in `docs/cmmc-odp-baseline.md`.
- **32-4** (`075dc74`) — HIPAA horizon refresh: `au-hipaa` carries the OMB 202510 July-2027
  projection at low confidence/CONTESTED, the `hipaa` feed records the NPRM's full identity
  (90 FR 898, RIN 0945-AA22, docket HHS-OCR-2024-0020, 4,747 comments), and
  `docs/hipaa-security-rule-transition.md` enumerates the 18 proposed items with the repo
  trigger map. Announcement pipeline slug repairs (HHS/CISA/NYDFS), 11 false positives
  pruned, diverged analyzer xlsx resynced, sync invariant 15 (skill-asset hash guard).
- **32-1** (`670d9a2`) — Provenance backfill: all 68 legacy horizon records verified at
  their primary sources and stamped (56 WELL_SUPPORTED/ORIGIN; unreachable primaries
  recorded THIN/DEAD_END with the obstacle named). Ten drift repairs, including a
  two-year-stale IR 8477 watch, the OWASP LLM Top 10 2026 edition, the EU AI Act GPAI
  milestone, Bill C-27's lapse, and the passed CIRCIA final-rule window.
- **32-5/6** — docs/counts sync (this entry), VERSION 0.5.0, and the closing adversarial
  audit `docs/audits/phase-32-adversarial-audit.md` required by the new quality gate.
### Fixed
- Secret-scan allowlist (`4af0bf9`): verbatim regulatory-text paths (CFR JSON, pinned DoD
  documents) join the reasoned prefix allowlist after the 32 CFR 170 org-mailbox finding
  turned CI red on `c1f5f3b`/`1a8ca33`; green from `4af0bf9`.

## [0.4.1] — 2026-07-18 (phase 31 — 48-hour-audit remediation)
### Fixed
- **31-3** (`d8ac868`) — `tools/ci_rehearsal.py`: one-command local reproduction of the CI
  condition (artifact stash + verbatim health-workflow steps + guaranteed restoration +
  workflow drift warning); named in the merge bar as the mandated pre-push step. Closes the
  audit's FINDING-3 failure class (fresh-checkout divergence).
- **31-2** (`9764f7c`) — Determinism-digest coverage derived from `sqlite_master` (40 content
  tables, 22 newly covered, all verified deterministic; reasoned exclusions only; legacy
  digests byte-identical). Closes FINDING-2 and eliminates its hand-kept-list mechanism.
- **31-1** (`54141d5`) — Prefix-scoped, reasoned secret-scan allowlist for the
  output-validator fixture directory; selftest proves the allowlist is path-scoped, never
  pattern-weakening. Closes FINDING-1 (full-range scans now clean).

## [0.4.0] — 2026-07-18 (phase 30 — hardening)
### Fixed
- **docs-sync sweep** (`861bb09`) — internal documentation brought fully in sync with the
  phase 28–30 additions: README doc table, runbook/quality-gates/STATE/merge-bar gate-battery
  descriptions, sync_check docstring (14 invariants), skill MAINTAINER post-step notes, and
  atom input schemas for the new evidence-state/overlay flags (export regenerated).
### Added
- **30-5** (`d2a5a99`) — Staged-diff secret scan + CI backstop with a recorded policy boundary;
  fail-closed data-at-rest placement rules; URL provenance promoted to blocking;
  `docs/persona-audit.md` (three-persona UX gap audit).
- **30-4** (`c3192c8`) — Crawl-seed citation graph: `parent_source_id` on every candidate,
  `--accept` review stubs in `crawl_candidates.json`, `--prune-report` with blocked-is-not-gone
  protection.
- **30-1/2/3** (`5eaa48f`) — `tools/metrics.py` -> generated `docs/METRICS.md` (sync invariant
  13); ten-scenario pinned end-to-end battery in the standards-watch build; single-writer
  `tools/registry_io.py` (invariant 14) + `tools/registry_currency.py` sha baselines.

## [0.3.0] — 2026-07-18 (phase 29)
### Added
- **29-4** (`8ef71f2`) — Evidence-state ladder on `master_mappings` (schema **3.13**): derived
  corroboration state per edge (`oracle_confirmed` / `cross_validated` / `columns_aligned` /
  `asserted_by_source`), `--evidence-state` filter, validate_spine check 14. MINOR (additive
  schema bump); containment invariants unchanged.
- **29-3** (`d5200d9`) — `protocol-layer/` (evidence standards, conflict protocol, quality
  gates, failure recovery — each rule cited to where it already lived) +
  `cross-mapping/engine/score_output.py` deterministic hard-fail-first verdicts; scorer weights
  machine-cross-checked between doc and code.
- **29-2** (`ea917cd`) — `implementation/gpt/api/` generated OpenAI-function schemas for the six
  core operations + `tools/export_openai.py`; drift-guarded (sync_check invariant 12); scope
  recorded as contracts-not-hosted-service.
- **29-1** (`ae0f772`) — Context overlays (`canonical-sources/overlays/` + resolver +
  `--overlay` on master/overlap/scope/search) with always-disclosed suppression counts.

## [0.2.0] — 2026-07-17
### Added
- **28-2** (`2be8088`) — Machine-checked doc numbers (`tools/count_truth.py` +
  `canonical-sources/doc_claims.json`; drift blocks the health audit) and URL-host provenance
  for code literals (warning severity, `tools/url-allowlist.json`). The first run caught a
  stale master-surface framework count (23 → 35) in README and the architecture doc.
- **28-1** (`4c81aa8`) — Measured accuracy benchmark against the production oracle crosswalks
  (`cross-mapping/tests/benchmark_oracles.py`, `docs/BENCHMARK.md`): ER-level P/R/F1 plus
  spine-level oracle coverage / corroboration rate, measure-then-pin regression thresholds,
  and a fresh-build CI check in the standards-watch workflow.
- **28-5** (`650aa66`) — Deterministic output validator (`tools/output_validate.py`):
  id-reality vs the catalog, unsourced-number and overconfident-tier checks, reused leak
  patterns; fixture selftest in pre-commit; advisory post-step notes in the analyzer and
  orchestrator skills.
- **28-4** (`70e807e`) — `fetchkit` shared fetch layer (per-host rate governing, circuit
  breaker, conditional-GET + sha cache, always-labeled Wayback fallback) adopted by the
  framework monitor and the standards-refresh fetch stage; offline unit tests.
- **28-3** (`b6a9f84`) — This changelog, `STATE.md` (live status + phase ledger + recovery package),
  `changes/CHANGE_MANAGEMENT.md` (versioning + merge bar + rollback), and
  `ledger/snapshots.json` (known-good rollback anchors). `VERSION` 0.1.0 → 0.2.0.

## [0.1.x] — 2026-07-03 … 2026-07-14 (phases 19–27)
- **27** (`1007fd8`, `8e06bb8`) — README/architecture rewritten around the unified graph;
  health-audit build-artifact reference exemption fixed the failing CI check.
- **26** (`f27f088`) — FedRAMP Consolidated Rules 2026 as a contained confirmation layer:
  complete canonical dataset + 11 schemas + narrative corpus; 46 KSIs with FedRAMP's own 373
  KSI→800-53 edges; version-transition framing (spine unchanged).
- **25** (`4f9fff1`, `651ad4c`) — Source universe audit + tiered broadening; OLIR-hub composed
  edges (1,870); verification corrections from an adversarial review.
- **24** (`005b745`) — Horizon scanning: 70 anticipated-revision records, no fabricated dates.
- **23** (`6aeac84`) — Standards-currency refresh: monitor repair, 800-53 r5.2.0 re-pin.
- **22** (`98eea12`) — Full DISA CCI dictionary (5,137) with multi-source corroboration.
- **21** (`e6449ab`) — STIG application layer: 383 benchmarks / 19,667 rules as CCI evidence.
- **20** (`eabfc21`) — SCF + CCM projected onto the spine (owner_stated tier).
- **19** (`d8c0d15`) — Master mapping database: private-sector audits merged into one
  any-to-any surface with the 7-tier provenance vocabulary.
- Phases 1–18: catalog ingestion, ER overlap engine, spine normalization, CCI/ODP bridge,
  consensus detection, publication hygiene, health auditor + golden sets (see `docs/`).
