---
title: "DM 215/2026 — prime indicazioni operative sull'IA a scuola e utenze pseudonimizzate"
type: source
tags: [ai, normativa, privacy, politiche, governance-scolastica-ia, educazione]
created: 2026-12-03
updated: 2026-12-03
sources: ["Decreto del Ministro dell'istruzione e del merito 6 novembre 2026, n. 215 (Registro Decreti R.0000215.06-11-2026)", "Allegato tecnico al DM 215/2026"]
---

**File raw**: `raw/papers/2026-11-dm-215-2026-ia-contesto-scolastico.md` · `raw/papers/2026-11-dm-215-2026-ia-contesto-scolastico.pdf` · `raw/papers/2026-11-dm-215-2026-allegato-tecnico.pdf`
**Origine**: testo del decreto (17 pagine) e dell'Allegato tecnico (33 pagine) pubblicati su mim.gov.it, letti direttamente il 3 dicembre 2026. [Decreto](https://www.mim.gov.it/documents/20182/10323380/Decreto+Ministeriale+n.+215+del+6+novembre+2026..pdf) · [Allegato tecnico](https://www.mim.gov.it/documents/20182/10323380/Allegato+Tecnico+al+Decreto+Ministeriale+n.+215+del+6+novembre+2026.pdf)

## Sommario
È il decreto previsto dall'art. 10, comma 3, del DM 166/2025 ([[source/linee-guida-mim-dm166-2025|Linee Guida MIM per l'IA a scuola (DM 166/2025)]]): dà alle scuole le «prime indicazioni operative» sull'uso di soluzioni di IA nella didattica. La novità vincolante è una: gli studenti accedono ai sistemi di IA, in particolare generativa, con **utenze pseudonimizzate** create dalla scuola. L'Allegato tecnico, parte integrante del decreto, descrive l'architettura a due domini, i compiti del dirigente, le regole per i docenti, i requisiti per i fornitori e i modelli operativi. Il [[entity/garante-privacy|Garante per la protezione dei dati personali]] ha dato parere favorevole con il provvedimento n. 787 del 20 ottobre 2026 ([[source/garante-parere-787-2026-ia-scuola|Garante privacy — parere n. 787/2026 sullo schema del DM sull'IA a scuola]]); le premesse del decreto lo datano 22 ottobre. Entra in vigore il giorno successivo alla pubblicazione sul sito del MIM (art. 8): secondo la stampa di settore, pubblicazione il 1° dicembre e vigore dal 2 dicembre 2026. Non è il decreto sulla formazione previsto dall'art. 38 del [[source/dlgs-179-2026|D.Lgs. 179/2026 — adeguamento all'AI Act, autorità nazionali e IA nella formazione]], che resta atteso entro il 21 gennaio 2027.

## Punti chiave
Letti sul testo. Tra parentesi l'articolo del decreto o il paragrafo dell'Allegato.

**Che cosa è**
- Decreto di natura non regolamentare, senza nuovi oneri per la finanza pubblica (art. 8, c. 2). Le premesse e l'Allegato sono parte integrante (art. 1).
- Le scuole «possono» ricorrere a soluzioni di IA nell'ambito della propria autonomia; il decreto elenca nove impieghi possibili, dalla preparazione di lezioni ai chatbot di tutoraggio (art. 4). È una facoltà.

**Divieti e alto rischio**
- Le scuole si astengono dalle pratiche vietate dall'art. 5 dell'AI Act, in particolare dall'inferenza delle emozioni (art. 5, c. 1–2).
- Per i quattro usi ad alto rischio dell'Allegato III in materia di istruzione, chi vi ricorre rispetta il Capo III dell'AI Act (art. 5, c. 4–5). Il decreto non indica da quando.
- Tabella dei casi d'uso (All., § 5): a basso rischio chatbot informativi, strumenti per le lingue se i risultati non entrano nel voto, supporti per studenti con neurodivergenze, rilevazione del plagio; ad alto rischio valutazione e feedback che contribuiscono al voto finale, ammissioni, borse di studio, sorveglianza degli esami.

**Obblighi della scuola (art. 6)**
- Misure organizzative e formative per un adeguato livello di alfabetizzazione del personale che usa sistemi di IA (c. 2).
- Informare gli utenti alla prima interazione, documentare finalità e modalità d'uso, tracciare l'uso, monitorare periodicamente il funzionamento (c. 3).
- Forme di confronto con le rappresentanze di studenti e famiglie; un canale dedicato, per esempio un indirizzo di posta, per chiarimenti e segnalazioni di malfunzionamenti e distorsioni (c. 4).
- Fornitori con adeguate garanzie; preferenza per standard di sicurezza riconosciuti (c. 8–9).
- **Utenze pseudonimizzate per gli studenti**, create dalla scuola, con misure contro la reidentificazione da parte di personale ATA, soggetti esterni e fornitori (c. 10–11).
- Le informazioni di collegamento sono consultabili solo dal dirigente e dai docenti interessati (c. 12), stanno in tabelle di transcodifica protette, anche dentro il registro elettronico (c. 14), e a fine anno scolastico sono «in ogni caso» cancellate irreversibilmente (c. 15).
- Nessun trasferimento dei dati fuori dallo Spazio economico europeo, salvo stretta necessità e nel rispetto degli artt. 45 ss. GDPR (c. 13).
- Campagne informative per disincentivare l'inserimento di dati personali nei sistemi generativi (c. 16).
- Accessibilità e non discriminazione (c. 19–20).
- Le iniziative avviate «devono» essere inserite nel servizio IA della Piattaforma Unica (art. 7, c. 2).

**Allegato tecnico**
- Due domini: A (registro elettronico, con la tabella di transcodifica) e B (sistema di IA, che riceve solo lo pseudonimo). Fornitori distinti come regola; lo stesso fornitore per entrambi è ipotesi «residuale ed eccezionale», con cinque misure ulteriori (§ 2–3).
- Il sistema di IA non deve avere API, viste, report o connettori che consentano il ricongiungimento (§ 4).
- Fascicolo minimo prima dell'avvio: verbale di autorizzazione, valutazione di maturità del deployer, formazione e informativa, DPIA, elenco dei docenti autorizzati, dichiarazioni dei due fornitori, log, verbale di cancellazione (§ 6). Si raccomanda una classe pilota (§ 5).
- Regole per i prompt: niente nomi, dati su salute, BES, PEI e PDP, classi o plessi riconoscibili, richieste di inferire emozioni o di valutare singoli studenti. Il docente vigila e interrompe l'attività se entrano dati personali (§ 8–9).
- Requisiti tecnici: pseudonimi casuali da generatore crittografico, almeno 128 bit, diversi per anno scolastico; autenticazione a più fattori; cifratura; log immodificabili che non contengono mai prompt e output (§ 7, 11, 12).
- Il fornitore di IA attesta di non usare prompt e output per l'addestramento e di tenere le infrastrutture nell'UE o nel SEE (§ 14).
- Modelli: verbale di autorizzazione, registro delle consultazioni, tre checklist (§ 15).

## Entità menzionate
[[entity/mim|Ministero dell'Istruzione e del Merito (MIM)]] — autore del decreto; può attivare progetti pilota (art. 7, c. 1)
[[entity/garante-privacy|Garante per la protezione dei dati personali]] — parere favorevole n. 787 del 20 ottobre 2026
[[entity/agid|Agenzia per l'Italia Digitale (AgID)]] — Linee guida richiamate nella versione in consultazione
[[entity/acn|ACN — Agenzia per la Cybersicurezza Nazionale]] — misure di cifratura e qualificazione dei servizi cloud

## Concetti trattati
[[concept/pseudonimizzazione-utenze-studenti|Pseudonimizzazione delle utenze studente]] — la regola è ora in vigore
[[concept/privacy-protezione-dati|Privacy e protezione dei dati]] — minimizzazione, localizzazione, cancellazione annuale
[[concept/ai-act-categorie-rischio|AI Act — categorie di rischio]] — tabella dei casi d'uso a basso e alto rischio
[[concept/riconoscimento-emozioni|Riconoscimento delle emozioni (pratica vietata)]] — pratica vietata richiamata
[[concept/alfabetizzazione-ia|Alfabetizzazione all'IA (AI Literacy)]] — art. 6, c. 2
[[concept/trasparenza-algoritmica|Trasparenza algoritmica (art. 50 AI Act)]] — informazione alla prima interazione
[[concept/dpia|DPIA — Valutazione d'Impatto sulla Protezione dei Dati]] — nel fascicolo minimo
[[concept/grado-maturita-ia|Grado di maturità dell'amministrazione (modello AgID)]] — la valutazione di maturità del deployer è un documento del fascicolo
[[concept/governance-scolastica-ia|Governance scolastica dell'IA]] — compiti del dirigente, confronto con le rappresentanze
[[concept/deployer|Deployer (utilizzatore professionale di IA)]] — dichiarazioni di conformità dei fornitori
[[concept/regolamento-ia-istituto|Regolamento d'istituto per l'uso dell'IA]] — regolamenti da adeguare
[[concept/valutazione-integrita-accademica|Valutazione e integrità accademica]] — rilevazione del plagio classificata a basso rischio

## Citazioni rilevanti
> «gli studenti accedono ai sistemi di IA, in particolare in relazione ai sistemi di IA generativa, mediante utenze pseudonimizzate, che non consentono di risalire all'identità personale degli studenti medesimi» (art. 6, c. 10)

> «La separazione soggettiva tra i due partner costituisce la regola.» (Allegato, § 3)

## Contraddizioni o tensioni
- **Premesse non aggiornate.** Il decreto è del 6 novembre 2026 ma cita il [[source/dlgs-179-2026|D.Lgs. 179/2026 — adeguamento all'AI Act, autorità nazionali e IA nella formazione]] come «schema in corso di adozione», con articoli 35, 36 e 37: il decreto legislativo è in Gazzetta dall'8 ottobre e la formazione sta negli artt. 36–38. Cita le Linee guida AgID come Determinazione n. 17/2025 «in corso di adozione»: la versione definitiva è del 9 novembre ([[source/linee-guida-agid-ia-pa-2026|Linee Guida AgID per l'adozione di IA nella PA — versione definitiva (det. 169/2026)]]). I rinvii alle Linee guida AgID vanno letti sulla versione definitiva.
- **Alfabetizzazione.** L'art. 6, c. 2, chiede misure per «garantire un adeguato livello»; l'art. 4 dell'AI Act riscritto dall'Omnibus chiede misure di sostegno senza livello garantito ([[source/ai-act-digital-omnibus-2026|AI Act e Digital Omnibus: applicazione e rinvii (agosto 2026)]]). Per la scuola vale la formula più esigente, coerente con le Linee guida AgID.
- **Alto rischio.** L'art. 5, c. 5, impone il Capo III dell'AI Act senza dire che per l'Allegato III si applica dal 2 dicembre 2027.
- **Emozioni.** L'art. 5, c. 2, non riporta l'eccezione per motivi medici o di sicurezza, citata solo nelle premesse.
- **Cancellazione.** Il decreto dice «in ogni caso» a fine anno scolastico; l'Allegato (§ 4, punto 6) ammette la conservazione per obblighi di legge, tutela di diritti o finalità istituzionali motivate.
- **Che cosa contiene la tabella.** Il § 10 dice che contiene codice fiscale, nome e cognome; il § 11.1 dice che non contiene nome, cognome e codice fiscale, solo l'identificativo del registro.
- **Rinvio errato.** L'Allegato (§ 1) attribuisce le utenze pseudonimizzate all'«articolo 6, comma 6»: è il comma 10.
- **Rilevatori di plagio.** L'Allegato li classifica a basso rischio; nel wiki [[concept/valutazione-integrita-accademica|Valutazione e integrità accademica]] ne registra l'inaffidabilità e il contrasto con i regolamenti d'istituto. Basso rischio per l'AI Act non significa uso consigliato.
- **Rispetto al parere del Garante.** Le tre richieste al Ministero registrate in [[source/vargiu-svr-122-26-parere-garante-ia-scuola|SVR 122/26 — Il parere del Garante sull'IA a scuola (provv. 787/2026)]] (supporto, standard e servizi-tipo, assistenza) non trovano risposta nel testo: l'art. 7 prevede solo progetti pilota facoltativi.
- **Data del parere.** Le premesse del decreto indicano 22 ottobre 2026; il provvedimento del Garante è del 20 ottobre 2026 ([[source/garante-parere-787-2026-ia-scuola|Garante privacy — parere n. 787/2026 sullo schema del DM sull'IA a scuola]]).
- **Osservazioni del Garante senza risposta.** Il parere chiedeva al Ministero supporto alle scuole, standard e servizi-tipo per i fornitori, un servizio di assistenza: il decreto prevede solo progetti pilota facoltativi (art. 7, c. 1).

## Domande aperte
- Quali fornitori di registro elettronico offrono già la tabella di transcodifica, e a quali costi?
- Google Workspace e Microsoft 365 for Education ricadono nell'ipotesi residuale: le cinque misure ulteriori sono praticabili per una scuola?
- Il decreto si applica alle paritarie? Le premesse citano la L. 62/2000, il testo parla di «Istituzioni scolastiche» senza distinguere.
- Le iniziative già avviate prima del 2 dicembre 2026 vanno adeguate subito? Il decreto non ha norme transitorie.
- L'uso mediato dal docente, senza utenze degli studenti, resta fuori dall'obbligo: è la lettura che discende dal testo, non una disposizione espressa.
