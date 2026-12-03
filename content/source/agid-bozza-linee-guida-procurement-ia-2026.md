---
title: "AgID — bozza di Linee guida per il procurement di IA nella PA (2026)"
type: source
tags: [ai, normativa, politiche, governance-scolastica-ia]
created: 2026-12-03
updated: 2026-12-03
sources: ["Agenzia per l'Italia Digitale, Bozza di linee guida per il procurement di IA nella Pubblica Amministrazione, versione 1.0, in consultazione dal marzo 2026 (Determinazione n. 43/2026 secondo il DM 215/2026)"]
---

**File raw**: `raw/papers/2026-03-agid-bozza-linee-guida-procurement-ia-pa.pdf`
**Origine**: PDF di [[entity/agid|Agenzia per l'Italia Digitale (AgID)]] (105 pagine). Letti il 3 dicembre 2026 l'ambito di applicazione, il § 3.1 sui principi, l'inizio del § 3.2 e l'inizio del § 5.3 sulle gare. Non letti: architettura e ruolo del dato (§ 3.3–3.5), cybersicurezza (§ 3.6), gestione del rischio (§ 3.8), il capitolo 4 su metriche e costi, il resto del capitolo 5. Gli estremi della determinazione vengono dal [[source/dm-215-2026-ia-contesto-scolastico|DM 215/2026 — prime indicazioni operative sull'IA a scuola e utenze pseudonimizzate]]: non ho letto l'atto.

## Sommario
È la bozza delle linee guida su come una pubblica amministrazione acquista sistemi di IA. Affianca le linee guida sull'adozione ([[source/linee-guida-agid-ia-pa-2026|Linee Guida AgID per l'adozione di IA nella PA — versione definitiva (det. 169/2026)]]) e quelle sullo sviluppo. Si rivolge ai soggetti dell'art. 2, comma 2, del CAD, quindi anche alle scuole statali. L'Allegato tecnico del DM 215/2026 la richiama per la dichiarazione di conformità del fornitore di IA. È una bozza: non è ancora vincolante.

## Punti chiave
- **Ambito**: ogni componente applicativa o infrastrutturale che usa IA, anche quando l'IA è solo una funzione di supporto dentro un altro prodotto.
- **Perché l'IA non si compra come il software**: il comportamento del sistema cambia nel tempo con dati, configurazioni e aggiornamenti.
- **Principi del Codice dei contratti letti per l'IA**: risultato (obiettivi chiari, prestazioni misurabili), fiducia (competenze interne, presidio effettivo), accesso al mercato (standard aperti, interoperabilità, niente requisiti restrittivi).
- **Trasparenza**: l'amministrazione deve saper descrivere e documentare come funziona il sistema, almeno a livello di architettura, funzioni e decisioni; il contratto deve garantirle le informazioni per farlo.
- **Responsabilità**: l'amministrazione resta titolare delle decisioni anche con un fornitore esterno o un servizio in cloud.
- **Dipendenza dal fornitore**: la prevenzione del lock-in torna in più punti; il rischio è indicato come minore per l'IA statistica e da valutare per l'IA generativa.
- **Atti di gara** (formulati con «dovrebbero»): requisiti funzionali misurabili; regole sui dati, cioè accesso, uso, conservazione e portabilità; requisiti di sicurezza e continuità; monitoraggio delle prestazioni. Consigliate le consultazioni preliminari di mercato.

## Entità menzionate
[[entity/agid|Agenzia per l'Italia Digitale (AgID)]] — autrice
[[entity/acn|ACN — Agenzia per la Cybersicurezza Nazionale]] — riferimento per la sicurezza

## Concetti trattati
[[concept/ia-pubblica-amministrazione|IA nella Pubblica Amministrazione]] — acquisto di IA nella PA
[[concept/deployer|Deployer (utilizzatore professionale di IA)]] — rapporto tra amministrazione e fornitore
[[concept/trasparenza-algoritmica|Trasparenza algoritmica (art. 50 AI Act)]] — conoscibilità del sistema acquistato

## Citazioni rilevanti
> «l'amministrazione non può delegare la responsabilità delle decisioni»

## Contraddizioni o tensioni
- **Taglia.** Nelle parti lette la bozza ragiona su gare e capitolati. Una scuola compra quasi sempre con affidamento diretto o attiva una funzione di IA dentro una piattaforma che ha già. Una ricerca nel testo delle parole «scuola», «istituzioni scolastiche», «sotto soglia» e «affidamento diretto» non dà risultati.
- **Verbi.** Nelle parti lette prevalgono «dovrebbe» e «dovrebbero»: sono indicazioni, non obblighi. Non vanno riportate nei documenti della scuola come obblighi.
- **Rinvio del DM 215.** Il decreto rinvia a una bozza in consultazione: il contenuto della dichiarazione di conformità del fornitore può cambiare con la versione definitiva.

## Domande aperte
- La versione definitiva avrà indicazioni proporzionate per gli acquisti di piccolo importo?
- Il Ministero fisserà standard per i fornitori, come chiesto dal Garante nel [[source/garante-parere-787-2026-ia-scuola|Garante privacy — parere n. 787/2026 sullo schema del DM sull'IA a scuola]]?
