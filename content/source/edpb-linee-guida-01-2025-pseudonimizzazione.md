---
title: "EDPB — Linee guida 01/2025 sulla pseudonimizzazione"
type: source
tags: [privacy, normativa, politiche]
created: 2026-12-03
updated: 2026-12-03
sources: ["European Data Protection Board, Guidelines 01/2025 on Pseudonymisation, adottate il 16 gennaio 2025, versione per la consultazione pubblica"]
---

**File raw**: `raw/papers/2025-01-edpb-linee-guida-01-2025-pseudonimizzazione-en.pdf`
**Origine**: PDF dal sito del Comitato europeo per la protezione dei dati (46 pagine, in inglese). Letti il 3 dicembre 2026 la sintesi iniziale, l'introduzione, il § 2.3 e il § 3.4. Non letti: il resto dei capitoli 2 e 3 e i dieci esempi dell'allegato.

## Sommario
Sono le linee guida con cui i garanti europei spiegano che cosa è la pseudonimizzazione nel GDPR, a che cosa serve e come si fa. Il [[source/dm-215-2026-ia-contesto-scolastico|DM 215/2026 — prime indicazioni operative sull'IA a scuola e utenze pseudonimizzate]] le cita nelle premesse e l'Allegato tecnico ne riprende il lessico: il «dominio» in cui lo pseudonimo non deve poter essere ricondotto alla persona. La versione scaricata è quella messa in consultazione nel gennaio 2025.

## Punti chiave
- **Il dato pseudonimizzato resta un dato personale** se può essere attribuito a una persona con informazioni aggiuntive. Vale anche quando dato e informazioni aggiuntive sono in mani diverse.
- **Non c'è un obbligo generale** di pseudonimizzare: lo sceglie il titolare in base ai rischi. Una legge dell'Unione o nazionale può però imporlo. Per le scuole lo fa ora il DM 215/2026.
- **Tre azioni**: trasformare i dati; tenere separate le informazioni aggiuntive; proteggerle con misure tecniche e organizzative.
- **Dominio di pseudonimizzazione**: è il contesto, fatto di persone e mezzi, dentro il quale l'attribuzione deve essere impedita. Lo definisce il titolare. Può essere un solo ufficio, un destinatario esterno, tutti i destinatari autorizzati.
- **Chi opera nel dominio non deve poter invertire la trasformazione**: anche con mezzi contrattuali, se si possono far rispettare.
- **Da sola di norma non basta**: riduce il rischio, non sostituisce le altre misure.
- **Procedura** (§ 3.4): fissare gli obiettivi; individuare gli identificatori diretti e gli attributi che identificano in combinazione; scegliere il metodo e chi lo esegue; decidere chi conserva i segreti; verificare che il rischio di attribuzione dentro il dominio sia trascurabile.
- **Diritti e trasparenza restano**: il trattamento di dati pseudonimizzati deve rispettare il GDPR, con informativa e diritti degli interessati.

## Entità menzionate
[[entity/garante-privacy|Garante per la protezione dei dati personali]] — componente del Comitato

## Concetti trattati
[[concept/pseudonimizzazione-utenze-studenti|Pseudonimizzazione delle utenze studente]] — applicazione scolastica
[[concept/privacy-protezione-dati|Privacy e protezione dei dati]] — protezione dei dati fin dalla progettazione, sicurezza

## Citazioni rilevanti
> «pseudonymisation alone will normally not be a sufficient measure»

## Contraddizioni o tensioni
- **Quasi-identificatori.** Le linee guida chiedono di trattare anche gli attributi che identificano in combinazione. In una classe di venti alunni, stile di scrittura, argomenti e orari possono bastare a riconoscere uno studente: lo pseudonimo sull'utenza non copre questo rischio. L'Allegato del DM 215 lo affronta con le regole sui prompt.
- **Formula del decreto.** Per le linee guida il dato pseudonimizzato è personale. La frase dell'art. 6 del DM 215 («non consentono di risalire all'identità personale») va letta in questo senso: vedi [[source/garante-parere-787-2026-ia-scuola|Garante privacy — parere n. 787/2026 sullo schema del DM sull'IA a scuola]].
- **Corte di giustizia.** La sentenza C-413/23 P del 4 settembre 2025, successiva a questa versione, precisa che per chi riceve i dati senza poter risalire alle persone il dato può non essere personale. Per il titolare, cioè la scuola, lo resta. La versione definitiva delle linee guida dovrà tenerne conto.
- **Versione.** È il testo in consultazione: non ho verificato se sia uscita la versione definitiva.

## Domande aperte
- Il fornitore di IA del Dominio B riceve dati che per lui sono personali? Dipende dai mezzi che ha per risalire agli studenti: va valutato caso per caso.
