# Changelog

All notable changes to SynapticFour-Showcase are documented in this file.

## [Unreleased]

- **Licence texts:** Ferrum, Ferrum Lab Kit and BioResearch Assistant were still named as BUSL-1.1. They are Apache-2.0. Solum stays BUSL-1.1.

- Pin Ferrum v0.5.7 (`9fde0000`).

- Pin Ferrum v0.5.6 (`6d32cd11`).

- **Pins: Ferrum v0.5.1 and HelixTest v0.2.2.** Ferrum-GA4GH-Demo `6160867` (Ferrum v0.5.1). The fixture Evidence Pack and SUITE-MANIFEST are regenerated. ga4gh-infra stays at 0.2.16 and BRA at v0.2.17.

### Changed

- **Pins for Ferrum v0.5.0 and Solum v0.1.4 (17 December 2026).** Ferrum-GA4GH-Demo `16678e4` (Ferrum v0.5.0), Solum-Demo `09fc853` and `Solum-tag` v0.1.4. ga4gh-infra, BRA, HELIOS and HelixTest unchanged. Fixture Evidence Pack and `SUITE-MANIFEST.json` regenerated.
- **Suite 2026.12 pins, updated 16 December 2026.** Ferrum-GA4GH-Demo `c333e07` (Ferrum v0.4.1), ga4gh-infra `ga4gh-infra-v0.2.16`, BRA `v0.2.17`, HelixTest `v0.2.1`. HELIOS, Solum-Demo and Solum unchanged. The fixture Evidence Pack and `SUITE-MANIFEST.json` are regenerated with these pins.
- **BRA import uses BRA's DRS API.** `run-m2-bioresearch-import.sh` uploads to `POST /api/v1/drs/ingest/file` (BRA ≥ v0.2.17; the old `POST /ga4gh/drs/v1/objects` is deprecated there). The recorded access endpoint uses access id `default`, which is the id BRA gives its access method.
- **GitHub-hosted live golden path** fails closed unless `SHOWCASE_LIVE_SIBLINGS=1`. Fixture CI remains the push check. Workstation proof is still `make golden-path`.
- Default golden path is a **subset** (Demo + HELIOS), not live proof of product `main`. Pins follow suite 2026.08-draft.
- HelixTest pin **v0.1.3** (`1832c04`). Optional Evidence Pack input; hosted golden path is still not a default CI proof.

### Added

- **Persona evidence sheet** — [docs/for-customers/persona-evidence.md](docs/for-customers/persona-evidence.md): Solum Stage-1 live regen 15 Aug; consent-gate live allow/deny the same day; golden-path WES pins follow a full Nextflow re-run.

### Changed

- **Solum Stage-1 artefacts** regenerated against Solum-Demo `SOLUM_REF` `6b4519c98f5c1e905ab5cf3f517787021d1e2604` (live allow 200 / deny 403 / tamper). Showcase scripts send `X-Solum-Actor` / `X-Solum-Capability`. Consent-gate live allow (HTTP 201) / deny (revoked); `wait_ready` probes consent status because Stage-1 tamper leaves `/v1/audit/export` at HTTP 400. `PINNED_VERSIONS.txt` Ferrum-GA4GH-Demo `b4e4e0a` + HELIOS `336bdc6` match the 15 Aug Nextflow WES regen (`01M03CB216RJ2R4T2G5N1JX3X3`); hap.py F1=0 on that synthetic slice; HELIOS warns on GATK `4.4.0.0` without digest. Optional `ga4gh-infra` pin remains stack tag `ga4gh-infra-v0.2.3` (`613bd14`).
- **Honesty pass (customer confidence):** Fixture CI no longer asserts `CLIN-ACCESS-001` on the genomic HELIOS report (clinical plane is `solum-audit-helios-chain.json`). HELIOS example is a signed export plus `helios-report-example.honesty.json` sidecar (signed JSON is not mutated). H2.2/H2.3 gates report `contract_artefact_present` / `docs_present` (H2.3 path fixed). `make up` is pin-strict (Ferrum + HELIOS) unless `SHOWCASE_ALLOW_PIN_DRIFT=1`. Live Solum scripts refuse a silent demo token (`SHOWCASE_USE_DEMO_SIDECAR_TOKEN=1` or `SOLUM_SIDECAR_TOKEN`). README: founder (bus factor 1), production pricing, fixture vs live. NOTICE for sibling BUSL. Gitleaks scans git history with tarball SHA-256. Unit tests under `tests/`. Horizon records labeled founder rehearsal; evaluate HEAD of `main` (history is not rewritten).


### Added

- **Start-here map** — [docs/for-customers/start-here.md](docs/for-customers/start-here.md): fixtures → golden path → Passports → Solum.
- **Passports co-deploy harvest (soft)** — `scripts/harvest-co-deploy.sh`, `make co-deploy-harvest` / `-fixtures`, Evidence Pack roles `ga4gh_infra_co_deploy` / `ga4gh_infra_co_deploy_harvest`, golden-path opt-in `SHOWCASE_ENABLE_CO_DEPLOY_HARVEST`.
- **H5 SaaS-ready preparedness (optional)** — H5-SAAS-READY-CHECKLIST (moved out of the public tree) · [H5-MANAGED-SINGLE-TENANT](docs/pilots/H5-MANAGED-SINGLE-TENANT.md) · [ADR 0003 tenant boundaries](docs/adr/0003-tenant-boundaries.md); not a SaaS launch.
- **Horizon open gates** — [HORIZON-OPEN-GATES.md](docs/pilots/HORIZON-OPEN-GATES.md) lists remaining counsel/site/deferred items after H1–H5 eng exits.
- **H3 full engineering exit** — Path E+ CDR + subject-link fixtures; [H3-PILOT-CHECKLIST](docs/pilots/H3-PILOT-CHECKLIST.md); evidence-pack roles `solum_cdr` / `solum_subject_link`.
- **H1 / H2 founder rehearsals** — checklists + execution records (developer host, not a customer site).
- **Kenya K1 Vorprüfung applied (non-counsel)** — Solum `kenya-dpa` → PROVISIONAL-PRODUCTION-CANDIDATE; H4 docs updated; real counsel still required.
- **H2.2 Org CAP contract artefact** — mapping file gate (`decision: contract_artefact_present`); JWT proof is Solum HTTP tests.
- **H2.1 Teeth script** — Solum revoke → Ferrum DRS/WES 403 when configured; [ADR 0001](docs/adr/0001-solum-ferrum-consent-access.md); `make h21-teeth`.
- **H2 spine v1 founder rehearsal** — WES fail-closed under `require_auth` on a developer host; see `docs/pilots/H2-*.md`.
- **H1 founder rehearsal** — developer workstation, not a customer site (execution record not published in this tree).
- **H1 / H4 pilot packs** — `docs/pilots/H1-PILOT-CHECKLIST.md`, `H4-GEOGRAPHY-DECISION.md` (Kenya first).
- **Coordinated portfolio roadmap** — H0–H5 on-prem first; Solum dual-track; SaaS-ready backseat (founder notes, not published in this tree).
- **Customer integration suite** — `scripts/run-integration-suite.sh`, `make integration-suite`, published `demo/verification/`, overview + verification docs.
- **W4 Phase B** — optional Ferrum `--gatk-rs` via `run-gatk-rs-wes.sh` / `SHOWCASE_ENABLE_GATK_RS_WES` (soft-fail; does not replace Broad Nextflow).
- **W4 gatk-rs / S4MP (Phase A)** — soft-fail `run-gatk-rs-smoke.sh` + `attach-s4mp-evidence.sh`, fixtures, Evidence Pack roles, honesty doc; opt-in via `SHOWCASE_ENABLE_GATK_RS` / `SHOWCASE_ENABLE_S4MP`.
- **W3 Consent gate** — `scripts/run-consent-gate.sh`, allow/deny before WES, fixtures, customer honesty doc; golden-path opt-in via `SHOWCASE_ENABLE_CONSENT_GATE`.
- **W2 Evidence Pack** — `scripts/evidence-pack.sh` / `evidence_pack.py`, `make evidence-pack` / `evidence-pack-fixtures`, customer honesty doc, HelixTest gate doc, CI fixture pack.
- **W0 complete / W1 landed** — Solum pins, evaluator Path E, preflight Solum-Demo check, `scripts/run-solum-stage.sh`, `make solum-stage` / `make golden-path-with-solum`, example Solum artefacts, report assembler Solum section.
- **Evidence-chain plan** — founder notes, not published in this tree.
- **Solum companion narrative** — README DE/EN, `which-path` Scenario E, ROADMAP links.

### Changed

- **Showcase entry honesty** — README “orchestrated today / next” matches W1–W4 Done; ga4gh-infra / Passports via Demo `--with-infra`; clone recipe in DEMO; overview C8 + Lab-Kit/Field row; pin `ga4gh-infra`; preflight soft-check.
- **Ferrum-GA4GH-Demo pointers** — Demo `docs/COVERAGE.md` / `make smoke-evidence`; gatk-rs Phase B via Demo `--gatk-rs` (soft-skip); `FERUM_SRC`/`FERRUM_SRC` alias honesty in Ferrum ECOSYSTEM cross-links.
- **Horizon open gates** — pointer to Solum-Demo `make smoke-all` / H3 `make smoke-h3` as the local verification surface beside Showcase `make solum-stage`.
- **PINNED_VERSIONS.txt** — added optional `gatk-rs`, `S4MP` (W4); Ferrum/HELIOS/BRA/Solum pins retained.
- **PINNED_VERSIONS.txt** — added `Solum-Demo`, `Solum-tag`, optional `HelixTest` (Ferrum/HELIOS/BRA pins retained for committed demo artefacts).
- **PINNED_VERSIONS.txt** — Ferrum-GA4GH-Demo pin `41d7b89` (benchmark artefacts committed upstream after showcase run).

### Changed (June 2026 sync #2)

- **PINNED_VERSIONS.txt** — Updated sibling Git HEADs (June 2026 sync #2):
  - Ferrum-GA4GH-Demo: `0e487af` (paper bundle redaction; benchmark refresh `d00744b`)
  - HELIOS: `af1c5a5` (dependabot hygiene; no CLI/API changes)
  - bioresearch-assistant: `08cefef` (cryptography security bump; compose ports unchanged)
- **demo/results/** — Regenerated from golden path (23 Jun 2026); sanitized host paths; added `drs-micro-example.json`.
- **scripts/publish-demo-results.sh** — New helper to copy golden-path outputs into `demo/results/` with portable paths after `./scripts/run-golden-path.sh` (stakeholder report + illustrative DRS object).

### Changed (June 2026 sync #1)

- **PINNED_VERSIONS.txt** — Updated sibling Git HEADs (June 2026):
  - Ferrum-GA4GH-Demo: `115ebe0` (ferrum-field link update)
  - HELIOS: `a519e03` (includes `python -m helios.cli` fix)
  - bioresearch-assistant: `a2a1827` (unified lifecycle/docs)
- **demo/results/** — Regenerated from golden path (Nextflow engine, Ferrum gateway on port 18080):
  - `metrics.json`, `benchmark.json`, `helios-report-example.json`
  - `drs-link-example.json` (DRS URI scheme `drs://ferrum-gateway:8080/…`)
  - `showcase-report-example.md`
- **docs/for-evaluators/technical-evaluation-kit.md** — Ferrum service-info via gateway `127.0.0.1:18080`; HELIOS commands aligned with `helios run` CLI (replaces obsolete `helios-audit run --workdir`).
- **DEMO.md** — Documented `.venv` + `pip install -e ../HELIOS` for local HELIOS dependencies; troubleshooting for missing Python deps.
- **ROADMAP.md** — Marked neighbor-repo sync and artefact refresh as completed (June 2026).

### Notes

- Ferrum-GA4GH-Demo now defaults to host gateway port **18080** (not 8080/8090 on separate services).
- HELIOS showcase config (`helios.toml`) still uses minimal check set `SEC-CONTAINER-001` for GRCh37 demo compatibility.
- Upstream HELIOS: `python -m helios.cli` fix merged (move `if __name__` after helper definitions).

## [2026-04] — Customer-facing showcase launch

- Customer README (DE/EN), `demo/results/` pre-generated artefacts
- Docs split: `for-customers/`, `for-evaluators/`
- `PINNED_VERSIONS.txt`, `scripts/preflight.sh`, golden-path orchestration
