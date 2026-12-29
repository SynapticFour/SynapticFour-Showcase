# Häufige Fragen — Synaptic Four Showcase

*Für Evaluator:innen und technische Leser:innen. Kein Vertriebsgespräch.*

[🇬🇧 English below](#english)

---

## Einstieg und Scope

### Können wir wirklich nur einen Teil einsetzen?

Ja. Ferrum, HELIOS und BioResearch Assistant sind unabhängige Bausteine. Sie müssen nicht alles auf einmal deployen.

Typische Einstiege:
- **Nur Ferrum:** Sie brauchen GA4GH-Interoperabilität für ein Partnernetzwerk, aber keine Pipeline-Änderungen.
- **Nur HELIOS:** Ihre Pipelines laufen schon, Sie brauchen Audit-Trails und technische Dokumentation.
- **Ferrum + HELIOS:** Sie wollen sowohl Interoperabilität als auch Evidenz für Compliance-Prüfungen.
- **Alles inkl. BioResearch Assistant:** Vollständiger Stack mit RAG auf Ihren eigenen Daten.

→ [Welcher Einstieg passt zu mir?](../for-customers/which-path.md)

### Wie schnell sehen wir erste Ergebnisse?

Realistisch: **10–30 Tage** bis zum ersten nachweisbaren Ergebnis, abhängig von:
- Ihrer Infrastruktur (on-prem Setup, Docker-Verfügbarkeit, Netzwerkzugang)
- Ihrer Daten-Readiness (ein repräsentativer Datensatz, der für den Test verwendet werden kann)
- Ihrem internen Genehmigungsprozess

Ein erster, eingegrenzter Proof-of-Value kann und sollte in zwei Wochen stehen.

### Müssen wir unsere bestehenden Pipelines ersetzen?

Nein. HELIOS ist als Overlay konzipiert: Es legt sich über Ihre bestehenden Nextflow- oder Snakemake-Workflows und erzeugt Audit-Artefakte ohne dass Sie Ihre Ausführungslogik ändern.

---

## Daten und Compliance

### Verlassen unsere Daten die Institution?

Nein — wenn Sie on-premise deployen, bleiben alle Daten in Ihrer kontrollierten Infrastruktur. Das ist keine Marketing-Aussage sondern technische Architektur: Ferrum ist für on-premise-first ausgelegt.

### Ist das „certified compliant" (EHDS, DSGVO, NIS2, HIPAA)?

Nein, und wir sagen das offen. Ferrum und HELIOS erzeugen **technische Evidenz-Artefakte** — signierte Audit-Trails, Provenance-Daten, maschinenlesbare Run-Dokumentation. Diese Artefakte unterstützen Ihre Compliance-Prozesse und erleichtern interne und externe Prüfungen.

Die formale Compliance-Verantwortung liegt beim Betreiber. Wir versprechen keine Zertifizierungen, weil ein Werkzeug allein keine Zertifizierung ersetzen kann.

→ [Detailliertes Compliance-Framing](../for-customers/compliance-framing.md)

### Was ist GA4GH — müssen wir das kennen?

Nein, Sie müssen GA4GH nicht im Detail kennen um Ferrum zu evaluieren. Kurz: GA4GH (Global Alliance for Genomics and Health) ist ein internationaler Standard für Schnittstellen rund um genomische Daten. Wenn Ihr Institut mit anderen Institutionen oder Netzwerken (EHDS, MII, EGA, Horizon-Projekte) zusammenarbeiten will, ist GA4GH-Kompatibilität die technische Grundlage dafür.

---

## Technik und Integration

### Welche technischen Voraussetzungen brauchen wir?

Für eine erste Demo-Ausführung:
- Docker Desktop (8–12 GB RAM empfohlen)
- Python 3.11 oder neuer (für HELIOS)
- Git (für den Checkout)

Für einen produktiven Einsatz: Ferrum unterstützt PostgreSQL, S3-kompatiblen Objektspeicher (inkl. MinIO), SLURM/LSF für HPC-Cluster und Kubernetes. Das klären wir in einem ersten Gespräch.

### Wie sieht ein typischer Evaluationsprozess aus?

1. **Demo ansehen oder laufen lassen** — Artefakte in [demo/results/](../../demo/results/) oder selbst ausführen
2. **Einstiegspfad wählen** — welcher Baustein passt zu Ihrem dringendsten Problem
3. **Eingegrenzter Pilot** — zwei Wochen, ein Datensatz, ein definiertes Erfolgskriterium
4. **Stakeholder-Review** — technische und organisatorische Entscheidung

→ [Technical Evaluation Kit](technical-evaluation-kit.md)

---

## Kosten und Lizenz

### Was kostet das?

**Ferrum:** Apache-2.0 seit v0.3.11, kostenfrei, auch für kommerzielle Nutzung. Bezahlt werden Leistungen wie Einrichtung und Support.

**Solum:** BUSL-1.1. Für nicht-kommerzielle Forschung und Lehre kostenfrei; jede Version wechselt vier Jahre nach ihrer Veröffentlichung zu Apache-2.0. Kommerzielle Nutzung erfordert eine schriftliche Lizenzvereinbarung.

**HELIOS:** Apache-2.0, kostenfrei. Synaptic Four bietet optional kostenpflichtigen Support und Dashboard-Hosting — das ist Support, keine zweite Softwarelizenz.

**BioResearch Assistant:** Apache-2.0 wie Ferrum, kostenfrei, auch für kommerzielle Nutzung.

Indikative Preise stehen **nicht** in diesem Repository. Nur ein schriftliches Angebot ist bindend. Kontakt: [contact@synapticfour.com](mailto:contact@synapticfour.com).

### Was passiert wenn Synaptic Four aufhört zu existieren?

Eine berechtigte Frage. **Ferrum, Lab Kit, BioResearch Assistant, HELIOS, HelixTest und ga4gh-infra** sind Apache-2.0. **Solum** (BUSL) wechselt nach der im Lizenztext festgelegten Change Date zu Apache-2.0. Der Code ist öffentlich auf GitHub. Sie sind nicht auf uns angewiesen um die Software zu betreiben.

---

## Über Synaptic Four

### Wer sind Sie?

Ein kleines Bioinformatik-Infrastruktur-Unternehmen aus Stuttgart (Einzelunternehmen). Keine VC-Finanzierung, kein Cloud-Abhängigkeits-Geschäftsmodell. Sie sprechen mit den Leuten, die den Code schreiben — nicht mit einer Account-Manager-Schicht.

→ [Über uns](https://synapticfour.com/de/about)

### Warum Synaptic Four und nicht ein größerer Anbieter?

Weil größere Anbieter oft ein Cloud-Geschäftsmodell haben, das im Widerspruch zu On-Prem-Datensouveränität steht. Lizenzen und Evidence Pack prüfen; eine Vertriebsaussage ist kein Nachweis.

Was wir nicht sind: ein Team mit hundert Referenzkunden und zertifizierten Installationen weltweit. Wir sind präzise in dem was wir anbieten, und ehrlich über was wir noch nicht sind.

### Wie nehme ich Kontakt auf?

[contact@synapticfour.com](mailto:contact@synapticfour.com)

Kein automatisches CRM, keine SDR-Pipeline. Sie schildern Ihr Anliegen, wir antworten ehrlich ob und wie wir helfen können.

---

---

<a name="english"></a>

# Frequently Asked Questions (English)

*Written for evaluators and technical readers. Not a sales pitch.*

---

## Getting started and scope

### Can we really deploy only part of the stack?

Yes. Ferrum, HELIOS, and BioResearch Assistant are independent building blocks. You don't need to deploy everything at once.

Typical starting points:
- **Ferrum only:** You need GA4GH interoperability for a partner network, but no pipeline changes.
- **HELIOS only:** Your pipelines are already running; you need audit trails and technical documentation.
- **Ferrum + HELIOS:** You want both interoperability and evidence for compliance reviews.
- **Full stack including BioResearch Assistant:** Complete stack with RAG over your own data.

→ [Which path fits me?](../for-customers/which-path.md)

### How quickly do we see first results?

Realistically: **10–30 days** to a first demonstrable result, depending on your infrastructure, data readiness, and internal approval process.

A first, scoped proof-of-value can and should be standing in two weeks.

### Do we have to replace our existing pipelines?

No. HELIOS is designed as an overlay: it wraps your existing Nextflow or Snakemake workflows and generates audit artefacts without requiring changes to your execution logic.

---

## Data and compliance

### Does our data leave the institution?

No — if you deploy on-premise, all data stays in your controlled infrastructure. This is a technical architecture choice, not a marketing claim: Ferrum is designed on-premise-first.

### Is this "certified compliant" (EHDS, GDPR, NIS2, HIPAA)?

No, and we say so openly. Ferrum and HELIOS generate **technical evidence artefacts** — signed audit trails, provenance data, machine-readable run documentation. These artefacts support your compliance processes and ease internal and external reviews.

Formal compliance responsibility rests with the operator. We don't promise certifications because a tool alone cannot replace a certification.

→ [Detailed compliance framing](../for-customers/compliance-framing.md)

---

## Cost and licensing

### What does it cost?

**Ferrum:** Apache-2.0 since v0.3.11, free, also for commercial use. Paid are services such as setup and support.

**Solum:** BUSL-1.1. Free for non-commercial research and education; each version switches to Apache-2.0 four years after its release. Commercial use needs a written agreement.

**HELIOS:** Apache-2.0, free. Synaptic Four offers optional paid support and dashboard hosting — support, not a second software licence.

**BioResearch Assistant:** Apache-2.0 like Ferrum, free, also for commercial use.

Indicative prices are **not** published in this repository. Only a written quote is binding. Contact: [contact@synapticfour.com](mailto:contact@synapticfour.com).

### What happens if Synaptic Four ceases to exist?

A legitimate question. **Ferrum, Lab Kit, BioResearch Assistant, HELIOS, HelixTest and ga4gh-infra** are Apache-2.0. **Solum** (BUSL) converts to Apache-2.0 after the Change Date in the licence text. The code is public on GitHub. You are not dependent on us to operate the software.

---

## About Synaptic Four

### Why Synaptic Four and not a larger established provider?

Because larger providers often have a cloud business model that conflicts with on-prem data sovereignty. Inspect the licences and the evidence pack; do not take a sales claim as the proof.

What we're not: a team with a hundred reference customers and certified installations worldwide. We are precise about what we offer and honest about what we're not yet.

### How do I get in touch?

[contact@synapticfour.com](mailto:contact@synapticfour.com)

No automated CRM, no SDR pipeline. You describe your situation; we respond honestly about whether and how we can help.

---

*Synaptic Four · Stuttgart, Germany · [synapticfour.com](https://synapticfour.com/en)*
