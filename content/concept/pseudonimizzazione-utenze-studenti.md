---
title: "Pseudonimizzazione delle utenze studente"
type: concept
tags: [privacy, normativa, governance-scolastica, ai, politiche]
created: 2026-11-16
updated: 2026-12-03
sources: ["Garante privacy, provv. n. 787 del 20 ottobre 2026", "Vargiu Scuola, nota SVR 122/2026"]
---

## Definizione
Misura tecnica e organizzativa per cui **gli studenti accedono ai sistemi di IA — in particolare generativi — mediante identificativi che non consentono al fornitore di risalire alla loro identità**. Le informazioni aggiuntive che permettono la re-identificazione sono conservate separatamente dalla scuola e consultabili soltanto dal dirigente scolastico e dai docenti autorizzati.

È prevista dall'**art. 6, commi 10–15, del DM 6 novembre 2026, n. 215**, in vigore dal 2 dicembre 2026, e dal suo Allegato tecnico: vedi [[source/dm-215-2026-ia-contesto-scolastico|DM 215/2026 — prime indicazioni operative sull'IA a scuola e utenze pseudonimizzate]]. Il decreto attua l'**art. 10, comma 3, del DM 166/2025**; il [[entity/garante-privacy|Garante]] aveva espresso parere favorevole sullo schema con il provvedimento n. 787 del 20 ottobre 2026 ([[source/garante-parere-787-2026-ia-scuola|Garante privacy — parere n. 787/2026 sullo schema del DM sull'IA a scuola]]; il decreto lo cita come «del 22 ottobre»). Questa pagina è nata sul commento allo schema: le parti che seguono sono state confrontate con il testo adottato il 3 dicembre 2026.

## Come funziona
L'allegato tecnico traduce la regola in **due ambienti distinti**, ciascuno affidato a un soggetto diverso.

| Dominio | Che cosa contiene | Chi lo gestisce |
|---|---|---|
| **A** | Registro elettronico, anagrafica studenti e **tabella di transcodifica** che associa ogni pseudonimo all'identità reale, sotto controllo esclusivo della scuola | Partner tecnologico della scuola (es. fornitore del registro elettronico) |
| **B** | Il sistema di IA, che opera **esclusivamente** con identificativi pseudonimizzati | Partner tecnologico IA, cui è **vietato** trattare dati che consentano l'identificazione |

Entrambi i partner rilasciano alla scuola una **dichiarazione di conformità** alle misure dell'allegato, che individua anche i compiti del dirigente scolastico e le regole con cui i docenti formulano richieste che non consentano di identificare le persone.

La **coincidenza dei due ruoli in capo al medesimo soggetto** è ammessa dal parere solo come ipotesi residuale, con misure ulteriori che rendano effettiva la separazione dei domini.

## Applicazioni o esempi
- Una scuola con Google Workspace for Education potrà ammettere Gemini **per il personale**, ma non potrà consentirlo agli studenti attraverso l'identità rilasciata nel proprio dominio, perché Google sarebbe insieme gestore delle identità e fornitore dell'IA.
- L'**uso mediato dal docente** — lo strumento è impiegato dall'insegnante con la propria utenza e gli studenti non vi accedono con utenze proprie — resta pienamente coerente con lo schema e non richiede pseudonimizzazione.
- Il **personale** non è soggetto all'obbligo: può continuare ad accedere con credenziali istituzionali nominative, con tutele di natura diversa (disciplina lavoristica, attenzione ai dati inseriti, tracciamento delle operazioni).

## Relazioni con altri concetti
- [[concept/privacy-protezione-dati|Privacy e protezione dei dati]] — è un'applicazione del principio di minimizzazione a un contesto nuovo
- [[concept/regolamento-ia-istituto|Regolamento d'istituto per l'uso dell'IA]] — i regolamenti che ammettono l'uso autonomo degli studenti andranno aggiornati
- [[concept/governance-scolastica-ia|Governance scolastica dell'IA]] — l'architettura a due domini è una scelta di governance, non solo tecnica
- [[concept/deployer|Deployer (utilizzatore professionale di IA)]] — la scuola resta titolare e deployer; i due partner sono responsabili del trattamento
- [[concept/alfabetizzazione-ia|Alfabetizzazione all'IA (AI Literacy)]] — lo schema accompagna la misura con campagne informative di disincentivo all'inserimento di dati personali
- [[concept/divario-digitale|Divario digitale]] — l'onere tecnico di costruire i due domini non è alla portata di tutti gli istituti

## Contraddizioni e dibattiti
**Che cosa precisa il testo adottato.** La separazione tra i due fornitori è «la regola»; lo stesso fornitore è ipotesi «residuale ed eccezionale» con cinque misure ulteriori (separazione organizzativa, segregazione di ambienti e privilegi, divieto di accessi incrociati, tracciamento rafforzato, attestazioni distinte). Gli pseudonimi sono casuali, di almeno 128 bit, diversi per anno scolastico; la tabella si cancella a fine anno. L'Allegato si contraddice su che cosa contenga la tabella (§ 10: codice fiscale, nome e cognome; § 11.1: solo l'identificativo del registro). Le tre richieste del Garante al Ministero non hanno risposta nel decreto.

**La regola arriva prima della condizione che la rende applicabile.** I due ambienti che la quasi totalità delle scuole italiane usa — Google Workspace for Education e Microsoft 365 for Education — fanno coincidere chi gestisce le identità degli studenti e chi fornisce le funzioni di IA: è esattamente l'ipotesi che il parere qualifica come residuale. L'esito pratico è che l'impiego autonomo dell'IA generativa da parte degli studenti diventa, per ora, impraticabile nella generalità degli istituti.

**Il Garante stesso rileva il vuoto.** Le tre osservazioni rivolte al Ministero — supporto alle scuole, standard e servizi-tipo per i fornitori, un servizio di assistenza dedicato — descrivono strumenti che oggi non esistono. È il riconoscimento, da parte dell'autorità di controllo, che la valutazione di un fornitore di IA e la configurazione di un'architettura come quella descritta «richiedono competenze che una singola scuola difficilmente possiede».

**Chi costruisce l'architettura?** Il Dominio A è affidato al fornitore del registro elettronico, soggetto che finora non ha avuto alcun ruolo nell'erogazione di servizi di IA. Il corpus non contiene elementi su disponibilità, costi o tempi di questa integrazione.

## Fonti
[[source/dm-215-2026-ia-contesto-scolastico|DM 215/2026 — prime indicazioni operative sull'IA a scuola e utenze pseudonimizzate]], [[source/vargiu-svr-122-26-parere-garante-ia-scuola|SVR 122/26 — Il parere del Garante sull'IA a scuola (provv. 787/2026)]], [[source/linee-guida-mim-dm166-2025|Linee Guida MIM per l'IA a scuola (DM 166/2025)]]

## Aggiornamento — 3 dicembre 2026 (fonti europee)

> Fonti ora nel wiki: [[source/edpb-linee-guida-01-2025-pseudonimizzazione|EDPB — Linee guida 01/2025 sulla pseudonimizzazione]] (il dato pseudonimizzato resta personale; il «dominio» va isolato dalle informazioni aggiuntive; da sola la misura di norma non basta) e [[source/garante-parere-454-2025-linee-guida-ia-scuola|Garante privacy — parere n. 454/2025 sul DM 166/2025 e sulle Linee guida MIM per l'IA]] (configurazioni che impediscano conservazione dei prompt, profilazione e tracciamento). La sentenza della Corte di giustizia C-413/23 P è in `raw/papers/`, non ancora ingerita: per la scuola, che è titolare, i dati restano personali.
