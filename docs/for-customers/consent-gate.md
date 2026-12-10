# Consent gate (W3) — PhenoFlow purpose → Solum before WES

[🇬🇧 English below](#english)

---

## Was das ist

Solum entscheidet bei der Anfrage, ob diese Person diese Daten für diesen Zweck jetzt sehen darf. Ohne gültige Einwilligung kommt nichts zurück. Jeder Versuch, erlaubt oder abgelehnt, steht im Protokoll.

Der Showcase setzt davor einen technischen Riegel: bevor ein Ferrum-WES-Lauf startet, fragt er Solum, ob für `(subject, purpose)` die Einwilligung **granted** ist.

- Phenopacket-Zweckbindung als Showcase-Artefakt (PhenoFlow-Narrativ)
- Solum `POST /v1/consent/grant` + `GET /v1/consent/status`
- Bei **deny**: WES/HELIOS werden **nicht** gestartet (Orchestrator)

**H2.1:** Wenn Ferrum mit `FERRUM_SOLUM__*` konfiguriert ist, erzwingt Ferrum selbst Deny auf gebundenen DRS/WES-Aufrufen (HTTP **403**) — siehe [ADR 0001](../adr/0001-solum-ferrum-consent-access.md) und `make h21-teeth`. Der Consent-Gate bleibt Defence-in-Depth.

**Das ist kein rechtliches Consent und kein Ersatz für institutionelle Einwilligungsverfahren.**

---

## Befehle

```bash
make consent-gate              # allow: grant → status=granted
make consent-gate-deny         # deny: kein Grant / revoke → WES blockiert
make consent-gate-fixtures     # CI / ohne Docker

# Im Golden Path:
SHOWCASE_ENABLE_CONSENT_GATE=1 make golden-path
SHOWCASE_ENABLE_CONSENT_GATE=1 SHOWCASE_CONSENT_GATE_MODE=deny make golden-path
```

Artefakte: `artifacts/consent-gate/consent-gate-result.json`
Beispiele: `demo/results/consent-gate-*-example.json`

---

## Default purpose

| Feld | Default |
|------|---------|
| subject | `patient/showcase-phenoflow-001` |
| purpose | `secondary_use_hdab` (must be in Solum jurisdiction `required_purposes`) |

Optional BRA: `SHOWCASE_CONSENT_TRY_BRA=1` versucht `POST /api/v1/phenopackets` wenn BRA erreichbar ist (Gate braucht BRA **nicht**).

---

<a name="english"></a>

# Consent gate (W3) — PhenoFlow purpose → Solum before WES

Solum decides, at the request, whether this person may see this data for this purpose now. Without a valid consent, nothing is returned. Every attempt, allowed or refused, is written into a log. This is a technical check. It is not a legal consent and it does not replace the institution's consent process.

The showcase asks Solum for grant and status before it starts WES. **H2.1:** when Ferrum has `FERRUM_SOLUM__*` set, Ferrum itself returns **403** on bound DRS/WES after revoke (`make h21-teeth`, [ADR 0001](../adr/0001-solum-ferrum-consent-access.md)).

```bash
make consent-gate
make consent-gate-deny
make h21-teeth
SHOWCASE_ENABLE_CONSENT_GATE=1 make golden-path
SHOWCASE_ENABLE_CONSENT_GATE=1 SHOWCASE_CONSENT_GATE_MODE=deny make golden-path
```

See [start-here.md](start-here.md).
