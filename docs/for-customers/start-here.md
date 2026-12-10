# Start here — try Synaptic Four in four steps

*One page. Pick how deep you want to go.*

Vier Fragen, dann die Schritte. Wer ist diese Person? ga4gh-infra. Darf sie diesen Fall jetzt sehen? Solum. Kann jemand außen den Bericht prüfen? HELIOS. Wo liegen Datei, Abfrage und Auswertung? Ferrum. Die Tabelle darunter ist der Weg, das auf einem Laptop zu sehen. Die Befehle bleiben dieselben.

[🇬🇧 English below](#english)

---

## Übersicht

| Schritt | Was | Zeit | Docker? |
|---------|-----|------|---------|
| **0** | Fixture-Spine (kein Docker; = CI) | ~2 Min | Nein |
| **1** | Golden Path (Ferrum + HELIOS) | ~30–90 Min | Ja |
| **2** | Passports / ga4gh-infra | +Stack | Ja |
| **3** | Solum (klinische Plane) | ~10–20 Min | Optional |

Vollständige Clone-Liste und Ports: [DEMO.md](../../DEMO.md) · Portfolio-Karte: [overview.md](overview.md)

**Persona wählen:** [personas/](personas/) · **Was wirklich lief:** [persona-evidence.md](persona-evidence.md) · **Beschaffung:** [procurement-short-path.md](procurement-short-path.md) · **Co-Custody:** [co-custody.md](co-custody.md) · **Legal:** [legal/](legal/)

---

## Schritt 0 — Ohne Installation (Fixture-Spine, kein Docker)

```bash
cd SynapticFour-Showcase
make preflight                 # strict: Docker/Python (pin drift informational)
make integration-suite-fixtures   # Spine + Evidence Pack + demo/verification/
```

Das ist **dieselbe Ebene wie GitHub Actions**. Es startet keinen Ferrum-/HELIOS-/Solum-Stack.

Sie sehen: `demo/verification/` mit `MANIFEST.json` und als Fixtures gekennzeichneten HELIOS-/Solum-/Consent-Dateien. CLIN-ACCESS liegt im Solum-Audit-Artefakt, nicht im genomischen HELIOS-Report.

→ [Evidence Pack — was es beweist](evidence-pack.md) · [Integration verification](integration-verification.md)

---

## Schritt 1 — Golden Path (genomische Evidenz-Kette)

Sibling-Repos: `Ferrum-GA4GH-Demo`, `HELIOS` (siehe DEMO.md).

```bash
make checkout-pins      # Ferrum + HELIOS at published SHAs
make up                 # = golden-path: Demo --nextflow + HELIOS
make evidence-pack      # nach erfolgreichem Lauf
# Entwicklung auf Sibling-HEAD: SHOWCASE_ALLOW_PIN_DRIFT=1 make up
```

Artefakte: `demo/results/`, `helios-reports/`, optional `artifacts/evidence-pack-*`.

Gateway oft auf **:18080** (nicht 8080).

---

## Schritt 2 — Passports / ga4gh-infra (Identity Plane)

Der Default-Golden-Path bleibt **open-auth** (schnell). Passports beweist der Sibling-Demo-Pfad:

```bash
cd ../Ferrum-GA4GH-Demo
# braucht ../ga4gh-infra
./run --with-infra
make smoke-evidence
```

Dann im Showcase ernten (soft; bricht nichts ab):

```bash
cd ../SynapticFour-Showcase
make co-deploy-harvest
SHOWCASE_ENABLE_EVIDENCE_PACK=1 make evidence-pack
# oder: SHOWCASE_ENABLE_CO_DEPLOY_HARVEST=1 SHOWCASE_ENABLE_EVIDENCE_PACK=1 make golden-path
```

Evidence: `artifacts/ga4gh-infra/co_deploy_results.json` · Rolle im Pack: `ga4gh_infra_co_deploy`.

→ [Ferrum-GA4GH-Demo COVERAGE](https://github.com/SynapticFour/Ferrum-GA4GH-Demo/blob/main/docs/COVERAGE.md)

---

## Schritt 3 — Solum (klinische Plane, Companion)

```bash
SHOWCASE_USE_DEMO_SIDECAR_TOKEN=1 make solum-stage
# oder:
SHOWCASE_USE_DEMO_SIDECAR_TOKEN=1 make golden-path-with-solum
SHOWCASE_USE_DEMO_SIDECAR_TOKEN=1 make consent-gate          # Zweckbindung vor WES
```

Smokes auch direkt in [Solum-Demo](https://github.com/SynapticFour/Solum-Demo) (`make smoke-all`).

→ [Consent gate](consent-gate.md) · [Which path?](which-path.md)

---

## Was absichtlich *nicht* hier startet

| Thema | Wo stattdessen |
|-------|----------------|
| Lab-Kit / Field / Edge (Pi) | Ferrum Field / Lab-Kit-Repos |
| Production IdP / SAML | ga4gh-infra + Kunden-OIDC (H2-Runbook) |
| Multi-Tenant SaaS | H5 deferred — [HORIZON-OPEN-GATES](../pilots/HORIZON-OPEN-GATES.md) |

---

<a name="english"></a>

# Start here — try Synaptic Four in four steps

Four questions, then the steps. Who is this person? ga4gh-infra. May they see this case now? Solum. Can someone outside check the report? HELIOS. Where are the file, the query, and the analysis? Ferrum. The table is how to watch that on a laptop. The commands stay the same.

| Step | What | Time | Docker? |
|------|------|------|---------|
| **0** | Fixture spine (no Docker; = CI) | ~2 min | No |
| **1** | Golden path (Ferrum + HELIOS) | ~30–90 min | Yes |
| **2** | Passports / ga4gh-infra | +stack | Yes |
| **3** | Solum (clinical plane) | ~10–20 min | Optional |

Clone list & ports: [DEMO.md](../../DEMO.md) · Portfolio map: [overview.md](overview.md)

**Pick a persona:** [personas/](personas/) · **What actually ran:** [persona-evidence.md](persona-evidence.md) · **Procurement short path:** [procurement-short-path.md](procurement-short-path.md) · **Co-custody:** [co-custody.md](co-custody.md) · **Legal:** [legal/](legal/)

### Step 0 — zero install

```bash
make preflight
make integration-suite-fixtures
```

### Step 1 — golden path

```bash
make checkout-pins
make up
make evidence-pack
```

### Step 2 — Passports

```bash
cd ../Ferrum-GA4GH-Demo && ./run --with-infra && make smoke-evidence
cd ../SynapticFour-Showcase && make co-deploy-harvest && make evidence-pack
```

### Step 3 — Solum

```bash
SHOWCASE_USE_DEMO_SIDECAR_TOKEN=1 make solum-stage   # or make golden-path-with-solum
SHOWCASE_USE_DEMO_SIDECAR_TOKEN=1 make consent-gate
```

*Synaptic Four · Stuttgart · contact@synapticfour.com*
