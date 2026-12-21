---
cycle: 013
status: open
opened: 2026-12-20
problem: "Non è definito come il punteggio lineare dei 7 ingressi diventa una delle tre azioni buy, stay, sell: soglie, isteresi, ruolo della posizione aperta, destino di stop loss, take profit e quota investita, decisioni durante l'avvio; serve una formulazione delle equazioni con casi di esempio sulla serie ENI (issue #8, epica #4)"
track: M
---

## Step 1 — COORDINATOR: Open the Problem

**Agent:** claude-opus-5-5
**Instance:** ubuntu-workstation (operator: Luca)
**Issue:** [#8 R4](https://github.com/ChaosCoreLab/SwarmTrader-core/issues/8), epica [#4](https://github.com/ChaosCoreLab/SwarmTrader-core/issues/4). Repository di lavoro: SwarmTrader-core, branch `epic-genoma-non-fsm` (riallineato a `main` con fast-forward a `bf26231` dopo il merge della PR #24).
**Track:** M — ricerca con una decisione da prendere (le equazioni di decisione) e nessun codice di prodotto. **Step 4 (Explorer) incluso:** oltre alla regola a due soglie già usata nella codifica di R3, l'Explorer cerca formulazioni che l'issue non elenca (isteresi dipendente dalla posizione, banda morta, punteggio saturato o probabilistico, uscite a tempo, dimensionamento della posizione proporzionale al punteggio). **Step 6 (Destroyer) omesso:** nessun input esterno né superficie d'attacco; i casi limite (punteggio esattamente sulla soglia, valori non finiti durante l'avvio, oscillazioni giorno per giorno) li esamina il Critic allo Step 5.
**Cicli in parallelo:** nessuno. L'ultimo ciclo in `main` è il 012 (ACCEPTED il 2026-12-20), quindi il prossimo è il 013; il ciclo vive in `current.md`.
**Stato precedente:** ciclo 012 ACCEPTED dopo la verifica di Pages (NRC-H03, registrata da Simone in `bf26231`); issue #7 Done e chiusa.

**Problem statement**
Il ciclo 012 ha fissato la codifica del genoma a punteggio lineare (`memory/decisions/2026-12-17-genome-encoding-lin7.md`, documento `docs/architecture/genome-encoding.md`): 15 geni, punteggio `s = Σ w_i x_i`, centro `b` con soglie `b + 1` e `b - 1`, oggi letto come «compra sopra la soglia alta, vende sotto la bassa, altrimenti resta». Non è ancora stabilito quale regola trasforma il punteggio nelle tre azioni: se servono isteresi o soglie diverse per entrare e uscire, se la posizione aperta entra nella decisione, che cosa significano «buy» ripetuti con il `Trader` di Consilium (che apre più posizioni), che fine fanno stop loss, take profit e quota investita (costanti, geni o assenti), che cosa decide la strategia durante l'avvio degli indicatori. Il documento di R3 elenca cinque dipendenze aperte (capitolo 8, R4-1 … R4-5) e avverte che una regola con termini in unità assolute rompe la simmetria S1 e riporterebbe la codifica a due soglie libere (16 geni).

**Why now**
È l'ultima ricerca che cambia la forma del genoma prima dell'implementazione: E2 (#12) dipende da R1–R4 ed E1, e l'operatore ha scelto il 2026-12-20 di fare R4 prima di E2, così E2 implementa la forma una volta sola. R5 (fitness, #9) e R6 (protocollo, #10) usano le azioni e l'avvio definiti qui.

**Scope — IN**
- Funzione dal punteggio alle tre azioni: due soglie (regola attuale), isteresi, banda morta; quali conservano l'omogeneità (S1) e la codifica a 15 geni (R4-2).
- Posizione in portafoglio come ingresso della decisione; semantica di «buy» e «sell» ripetuti rispetto al `Trader` di Consilium (`positionState`, `isHolding()`, più posizioni aperte; memoria `consilium-holding-semantics`, `consilium-trader-order-timing`).
- Stop loss, take profit e quota investita: costanti, geni o assenti (R4-1; Q2 di R3: costanti provvisorie in E2, fase con stop disattivati da valutare).
- Misura di agitazione (ATR normalizzato) come divisore o fattore (R4-3) e ingressi riusati fuori dalla somma, per esempio i «cancelli» di R7 (R4-5): solo l'effetto sulla codifica, per decidere se entrano.
- Decisioni durante l'avvio (R4-4), in accordo con quanto R6 dovrà fissare.
- Per ogni scelta, quali simmetrie S1–S6 di R3 sopravvivono e che cosa cambia nei geni.
- Esito: formulazione delle equazioni con casi di esempio sulla serie ENI e su dati fittizi, da portare a Luca.

**Scope — OUT**
- La fitness (R5, #9), il protocollo train/validation/test e la lunghezza dell'avvio (R6, #10): R4 dice solo che cosa la strategia decide durante l'avvio.
- La parte sui dati e sul DPI di R7 (#23).
- Qualsiasi codice in `src/`, `tests/`, `scripts/` o in Consilium; il codice vendorizzato del `Trader` non si modifica (decisione del ciclo 011, Q4). Prove su dati solo come esempi dichiarati, con script nella cartella di lavoro.
- Modifiche a `archimate/**` (nessun elemento implementato cambia).
- Riaprire le scelte Q1–Q11 di R3: se una formulazione di R4 le contraddice, il documento lo dichiara come conseguenza da decidere, non le cambia.
- La scelta finale delle equazioni: è di Luca (criterio di accettazione dell'issue).

**Estimated complexity:** Medium (spazio di scelte delimitato dalla codifica di R3; servono esempi sulla serie ENI riproducibili e un confronto puntuale con il `Trader` di Consilium).

**Lezioni da applicare (cicli 010–012)**
- Lettore: Luca, formazione tecnico-scientifica, senza competenze finanziarie; italiano, termini spiegati alla prima occorrenza, fonte o `[ipotesi]` per ogni affermazione (`decisions/2026-10-11-research-document-conventions`).
- Budget di «In breve» fissato subito e misurato a ogni giro (`errors/2026-11-15-summary-grew-past-reading-target`); ogni opzione descritta solo con ciò che la sua domanda cambia (`errors/2026-11-15-implicit-choice-stated-as-fact`); enunciato del problema verificato dentro il dominio scelto (`errors/2026-11-15-problem-statement-outside-chosen-domain`).
- Esempi su dati fittizi preparati già allo Step 7, con controllo che i valori stiano negli intervalli scelti (proposta P2 del ciclo 012, non adottata ma utile).
- Due letture simulate indipendenti con soglia fissata prima (`patterns/two-round-independent-simulated-reading`); verifica in un altro linguaggio con codice scritto da zero, senza importare quello del verificatore precedente (`patterns/clean-room-recomputation-other-language`, falsa indipendenza del ciclo 012).
- Ancore GFM con cifre iniziali conservate (`errors/2026-11-15-anchor-check-wrong-slug-rule`, `patterns/jekyll-stakeholder-docs`); file di lavoro in una cartella persistente fuori da `/tmp` (`patterns/persistent-research-work-folder`).

**Context check**
- Memory lookup: `decisions/2026-12-17-genome-encoding-lin7` (codifica scelta, punti aperti 10.2 per R4), `decisions/2026-10-18-genome-form-linear-score`, `decisions/2026-10-18-indicator-catalog-constraints`, `decisions/2026-10-11-strategy-contract`, `knowledge/consilium-holding-semantics`, `knowledge/consilium-trader-order-timing` (ordine eseguito alla barra `t+1`, prezzi di vendita alla media del giorno, stop alla soglia), `knowledge/eni-flat-bar-and-non-finite-indicators`, `knowledge/genome-forms-state-memory`.
- Documenti: `docs/architecture/genome-encoding.md` capitolo 8 (R4-1 … R4-5) e 10.2; `docs/architecture/genome-forms-guide.md`; `docs/architecture/genome-indicators-catalog.md`.
- Codice di riferimento: `src/vendor/consilium/trader.js`, `broker.js`, `portfolio.js` (semantica di buy, sell, stop loss, take profit, quota); `src/engine/strategy.js` (`StrategyIndividual.feed`: decide a ogni barra dalla prima); Consilium `experiment/lb77` per confronto. Niente letture in `/var/lib/consilium`.
- Validation matrix: nessun deploy nuovo; il documento si pubblica su Pages (NRC-H03 da estendere al nuovo documento dopo il merge, se usa lo stesso stile locale).
- NRC H-item check: nessun modulo NRC (`src/engine/*`, `src/vendor/consilium/*`, `src/main.js`, `src/style.css`, `index.html`, `archimate/**`) è toccato; NRC-H03 si applica al nuovo documento dopo il merge.
- Domande aperte per Luca (da porre allo Step 2):
  1. **Posizione unica o posizioni multiple.** Oggi il `Trader` di Consilium, a ogni «buy» ripetuto, può aprire un'altra posizione. R4 deve formulare le equazioni per una sola posizione alla volta (tutto dentro o tutto fuori), o anche per acquisti ripetuti che accumulano posizioni, come fa oggi il `Trader`?
  2. **Compatibilità con il `Trader` di Consilium.** Le equazioni devono funzionare con il `Trader` vendorizzato così com'è, cioè senza cambiarne la semantica (vincolo utile per E6, parità tra Consilium e SwarmTrader), o R4 può proporre una regola che richiede un adattatore o un `Trader` diverso, da implementare in E2?
- Fonti: lo Step 2 stabilisce quelle ammesse (letteratura su regole a soglia e isteresi nei sistemi di trading, codice di Consilium, documenti di R1–R3).

**Esecuzione:** gli Step 2–11 sono assegnati a sub-agent nuovi quando l'operatore lo chiede; lo Step 12 aspetta la scelta di Luca (AC dell'issue). Il track, gli step omessi e lo stato si riportano a commento di #8.

**Prossimo step:** Step 2 — PRODUCT OWNER

### Risposte dell'operatore alle domande dello Step 1 (2026-12-20)

1. **Più posizioni ammesse.** Le equazioni valgono anche per acquisti ripetuti che accumulano posizioni, come fa oggi il `Trader` di Consilium (ogni «buy» investe la quota del capitale libero e apre una posizione; «sell» le chiude tutte).
2. **Due livelli di `Trader`.** R4 studia anche regole che richiedono un `Trader` esteso (vendite parziali, quota legata al segnale, stop mobili, uscite a tempo), ma la proposta ha un **livello base** compatibile con il `Trader` vendorizzato così com'è. Il **livello evoluto** contiene il livello base come caso particolare: con le estensioni spente dà esattamente le stesse decisioni. Si valuta dopo il livello base, con i costi dichiarati (un `Trader` esteso anche in Consilium per E3, evoluzioni separate per ciascun `Trader`, parità di E6 sul livello base, tipo di `Trader` nella versione del decodificatore secondo la lettura L2 di R3). Il codice vendorizzato non si modifica: un `Trader` esteso è un componente nuovo.

Scopo: permettere il confronto con Consilium e con il genoma FSM sul `Trader` di oggi (E4, E6) e, in seguito, la misura del guadagno di un `Trader` più evoluto. Da portare allo Step 2 come vincoli del criterio di accettazione.

## Step 2 — PRODUCT OWNER: Define the Value

**Agent:** claude-opus-5-5 (subagent)
**Confidence:** Medium-High (problema delimitato dalla codifica a 15 geni di R3, dal `Trader` vendorizzato e dalle due risposte di Luca del 2026-12-20; il valore dipende da quanto E2, E3 ed E6 useranno le equazioni senza riaprirle, e la parte sul livello evoluto resta un progetto valutato sulla carta).

**Chi ha il problema:** Luca (e Simone come revisore della PR), che deve scegliere come il punteggio diventa `buy`, `stay` o `sell` prima che E2 (#12) implementi la forma lineare; in seconda battuta chi scriverà E2 (decodificatore e regola), E3 (#13, evoluzione in Consilium, eventualmente con geni del `Trader` e con un `Trader` esteso), E4 (#15, interfaccia che mostra azioni e posizioni), E6 (parità tra Consilium e SwarmTrader), R5 (#9, fitness calcolata sulle operazioni che la regola genera) e R6 (#10, protocollo e avvio).

**Profilo del lettore** (come nei cicli 010-012): Luca, sviluppatore con formazione tecnico-scientifica, **senza competenze finanziarie**; conosce la codifica di R3 perché l'ha scelta, ma non necessariamente i dettagli del `Trader` di Consilium (ordini alla barra `t+1`, posizioni multiple, stop alla soglia). Deve poter scegliere leggendo «In breve» e le domande; il resto è consultazione.

**Valore per Luca**
- Una **regola scritta in equazioni** dal punteggio `s` alle tre azioni, con il ruolo esplicito di soglie, isteresi, posizione aperta, quota investita, stop loss, take profit e avvio, invece di una lettura implicita («compra sopra `b + 1`, vende sotto `b - 1`»).
- **Esempi che si possono seguire a mano**: che cosa succede giorno per giorno sulla serie ENI e su dati fittizi, compresi gli acquisti ripetuti che accumulano posizioni e una vendita che le chiude tutte.
- **Due livelli confrontabili** (risposta 2): un livello base che gira sul `Trader` di oggi e un livello evoluto che lo contiene come caso esatto, così il confronto con Consilium e il guadagno di un `Trader` più evoluto si possono misurare in momenti diversi senza rifare la regola.

**Valore per l'epica**
- **E2** implementa la forma una volta sola: regola, geni (15 o più) e versione del decodificatore sono fissati prima del codice.
- **E3** sa quali numeri evolve (pesi, memorie, centro `b`, eventuali geni del `Trader`) e, per il livello evoluto, che serve un `Trader` esteso anche in Consilium e un'evoluzione separata per ciascun `Trader`.
- **E4** sa quali azioni e quali stati di posizione mostrare (posizioni multiple, chiusura per stop o per segnale).
- **E6** ha un perimetro di parità chiaro: il livello base sul `Trader` vendorizzato, dove Consilium e SwarmTrader devono dare le stesse decisioni.
- **R5** sa su quali operazioni si calcola la fitness (acquisti ripetuti, quota, stop) e se la quota investita è un gene o una costante; **R6** riceve che cosa la strategia decide durante l'avvio, senza doverlo inventare.
- La codifica di R3 resta coerente: per ogni scelta si sa quali simmetrie S1-S6 sopravvivono, così la forma canonica e l'hash non uniscono genomi non equivalenti.

**Costo del non farlo:** E2 tradurrebbe la lettura implicita della regola nel codice. Con il `Trader` vendorizzato così com'è, ogni `buy` porta lo stato a `BUYING` e alla barra seguente investe la quota del capitale libero (`src/vendor/consilium/trader.js`, righe 372-400 e 430-443): un punteggio che resta sopra la soglia per più giorni compra ogni giorno e accumula posizioni senza che nessuno l'abbia scelto `[lettura dell'autore sul codice, da verificare allo Step 3 con un esempio]`. Una regola con termini in unità assolute romperebbe S1 e, se la forma canonica continuasse a usarla, l'hash unirebbe genomi diversi senza alcun errore (`docs/architecture/genome-encoding.md`, capitolo 8). Un `Trader` esteso scelto senza un livello base comune renderebbe impossibile il confronto con Consilium e con il genoma FSM (E4, E6). Lo si scoprirebbe in E3, dopo corse lunghe.

**Vincoli dall'operatore** (risposte del 2026-12-20, vincolanti per gli AC)
- **Più posizioni ammesse** (risposta 1): le equazioni valgono anche per acquisti ripetuti che accumulano posizioni, come fa oggi il `Trader` (ogni `buy` investe la quota del capitale libero e apre una posizione; `sell` le chiude tutte).
- **Due livelli di `Trader`** (risposta 2): livello base compatibile con il `Trader` vendorizzato senza modifiche; livello evoluto (vendite parziali, quota legata al segnale, stop mobili, uscite a tempo o altre estensioni) che con le estensioni spente dà **esattamente** le stesse decisioni del livello base; si valuta dopo il livello base, con i costi dichiarati. Il codice vendorizzato non si modifica: un `Trader` esteso è un componente nuovo.
- Da R3 (`decisions/2026-12-17-genome-encoding-lin7`): 15 geni, centro `b` con soglie `b ± 1`, regola omogenea o passaggio dichiarato a due soglie libere con schema nuovo; costanti del `Trader` nella versione del decodificatore (lettura L2); Q1-Q11 non si riaprono.
- Da R1 (`decisions/2026-10-18-genome-form-linear-score`, Q2): la memoria del passato vive solo negli indicatori, **nessuno stato di portafoglio fornito dal motore**. La posizione aperta come ingresso della decisione (Scope IN) va quindi confrontata con questa scelta (AC-05).

**Criteri di accettazione**

Contenuto (AC-01 … AC-12) separato dalla resa (AC-17, AC-18), come chiede lo Step 2 del protocollo.

| ID | Criterio | Priorità |
|----|----------|----------|
| AC-01 | **Documento con evidenze tracciabili.** Un documento nuovo in `docs/architecture/` (nome proposto dall'Architect), in italiano, con l'intestazione degli altri documenti dell'epica. Ogni affermazione non banale ha una fonte (riferimento bibliografico, URL verificato, `percorso/del/codice` con righe) con l'indicazione se è stata letta, oppure è marcata `[ipotesi]`; nessuna promessa di rendimento, nessuna affermazione che una regola «guadagna di più» senza prova riproducibile dichiarata (`decisions/2026-10-11-research-document-conventions`). | Must-have |
| AC-02 | **Equazioni del livello base.** La regola dal punteggio `s` (e, se proposto, da altri ingressi) a `buy`, `stay`, `sell` è scritta in formula e in parole, con il caso di pareggio (`s` esattamente sulla soglia) e i valori non finiti. Il livello base gira sul `Trader` vendorizzato **senza modifiche** e con **più posizioni** (risposta 1): il documento descrive, con file e righe di `src/vendor/consilium/trader.js`, `broker.js`, `portfolio.js`, che cosa fanno `buy` ripetuti, `stay` dopo un `buy` o un `sell`, `sell` con più posizioni aperte, stop loss e take profit, e in quale barra e a quale prezzo (memoria `consilium-trader-order-timing`, `consilium-holding-semantics`). Le differenze tra il codice vendorizzato e il sorgente di Consilium (`/home/luca/Workspace/consilium`, branch `experiment/lb77`, sola lettura) sui punti usati sono elencate, o è detto che non ce ne sono. | Must-have |
| AC-03 | **Livello evoluto che contiene il base.** Per ogni estensione studiata (almeno: vendite parziali, quota legata al segnale, stop mobili, uscite a tempo; altre se l'Explorer le trova) il documento dà le equazioni, il valore dei parametri che la **spegne** e la prova che con tutte le estensioni spente le decisioni sono **esattamente** quelle del livello base: (a) in parole o equazioni, (b) con uno script della cartella di lavoro che sulla serie ENI e sui dati fittizi conta 0 decisioni diverse. Il livello evoluto non è valutato su rendimenti in questo ciclo. | Must-have |
| AC-04 | **Costi del livello evoluto dichiarati** (risposta 2), ciascuno in una frase con chi lo paga: `Trader` esteso da scrivere anche in Consilium per E3; evoluzioni separate per ciascun `Trader`; parità di E6 solo sul livello base; tipo di `Trader` nella versione del decodificatore (lettura L2 di R3, effetto sugli hash); `Trader` esteso come componente nuovo, codice vendorizzato invariato; geni in più per estensione. | Must-have |
| AC-05 | **Posizione aperta e stato del `Trader`.** Se una formulazione usa la posizione aperta (o altro stato del `Trader`) come ingresso della decisione, il documento dice quale grandezza legge (per esempio `broker.hasPositions()`, non `isHolding()`), dichiara il contrasto con la scelta Q2 di R1 (nessuno stato di portafoglio fornito dal motore) come conseguenza da decidere da Luca, senza cambiarla, e indica l'alternativa che non lo usa. | Must-have |
| AC-06 | **Simmetrie e geni per ogni opzione.** Per ogni opzione di regola (due soglie attuali, isteresi, banda morta, alternative dell'Explorer) e per ogni scelta su quota, stop loss e take profit: quali di S1-S6 di R3 sopravvivono, con le condizioni esatte e un controllo su esempi; il numero di geni risultante (15, 16 o 15 + k), i nuovi intervalli e vincoli e se serve uno schema o una versione del decodificatore nuova. Nessuna opzione cambia Q1-Q11 di R3: dove una la contraddice, il documento lo dichiara come conseguenza da decidere. | Must-have |
| AC-07 | **Dipendenze R4-1 … R4-5** (capitolo 8 di `docs/architecture/genome-encoding.md`): ciascuna ha una risposta proposta (con opzioni) **oppure** è passata esplicitamente a un altro lavoro (E2, E3, R5, R6, R7) con il motivo. Per R4-4 il documento dice che cosa la strategia decide durante l'avvio, senza fissarne la lunghezza (R6). Per R4-3 e R4-5 basta l'effetto sulla codifica e la decisione se entrano. Anche i punti 1 e 2 della sezione 10.2 di R3 sono risposti o passati. | Must-have |
| AC-08 | **Esempi sulla serie ENI e su dati fittizi**, prodotti da script nella cartella persistente `/home/luca/Workspace/swarmtrader-r4-work/` (`dataset/`, `ref/`, `out/`, `verify/`, `reviews/`; `patterns/persistent-research-work-folder`), già allo Step 7. Almeno: acquisti ripetuti che accumulano posizioni e una vendita che le chiude tutte; uno stop loss o take profit; un giorno in cui l'isteresi (o l'alternativa proposta) cambia la decisione rispetto alla regola a due soglie; le decisioni durante l'avvio; un'estensione del livello evoluto accesa e spenta. Il livello base usa il `Trader` vendorizzato importato in sola lettura; lo snapshot ENI si legge solo dal repository. Le tabelle di dati del documento sono uguali ai file in `out/`. | Must-have |
| AC-09 | **Controllo di dominio degli esempi** (`errors/2026-11-15-problem-statement-outside-chosen-domain`): ogni esempio dichiara il suo dominio e uno script verifica che i geni rispettino i vincoli di R3 (V1-V6, Vw, Vb, Vs) e che soglie, quota, stop loss e take profit stiano negli intervalli scelti dal documento; l'enunciato di ogni domanda è verificato dentro quegli intervalli. | Must-have |
| AC-10 | **Ricalcolo indipendente in un altro linguaggio** (`patterns/clean-room-recomputation-other-language`): un verificatore diverso dall'autore riscrive da zero, dalle formule del documento e dai dati grezzi, gli esempi di AC-08 e i controlli di AC-03, AC-06 e AC-09 in `verify/`, senza leggere né eseguire `ref/` e `out/` prima di aver finito; le importazioni incrociate sono controllate con `grep` in entrambe le direzioni e il risultato si chiama «indipendente» solo se il controllo è pulito. Differenze corrette o elencate prima della consegna. | Must-have |
| AC-11 | **Domande per Luca.** Ogni domanda ha: il problema in parole, le opzioni ciascuna descritta **solo** con ciò che cambia la sua domanda (ciò che dipende da un'altra domanda si scrive «con Qx a / con Qx b»; `errors/2026-11-15-implicit-choice-stated-as-fact`), l'effetto su geni, simmetrie, livello di `Trader` ed E6, la proposta dell'autore e un criterio «Per scegliere». Ogni domanda è scritta per intero in un solo punto, collegata dalla sezione dove nasce e dall'elenco finale. Un'opzione che nessuno script implementa lo dice. | Must-have |
| AC-12 | **«In breve» con budget fissato ora:** al massimo **2000 parole** in tutto (testo e tabelle, esclusi i blocchi di codice), misurate dallo script di controllo dopo ogni giro di correzioni; se una correzione aggiunge testo e supera il budget, nello stesso giro si sposta dettaglio fuori (`errors/2026-11-15-summary-grew-past-reading-target`). Contiene la regola proposta per il livello base, la differenza col livello evoluto, il numero di geni, un esempio dall'inizio alla fine e le domande in forma autosufficiente (AC-11). | Must-have |
| AC-13 | **Due letture simulate indipendenti** (`patterns/two-round-independent-simulated-reading`), con soglia fissata in `reviews/reader-brief.md` **prima** della prima lettura: leggibilità ≥ 4/5, ogni domanda rispondibile **e motivabile** da «In breve» solo, comprensione ≥ 85 %. Il secondo lettore è nuovo, senza accesso a versioni o rapporti precedenti; sotto soglia si corregge e si rilegge. Rapporti in `reviews/`, esiti nel file del ciclo. | Must-have |
| AC-14 | **Leggibilità.** Matematica di livello intermedio, simboli definiti alla prima comparsa; termini finanziari (posizione, quota investita, stop loss, take profit, stop mobile, vendita parziale, isteresi, banda morta, ATR) spiegati alla prima occorrenza e raccolti in un glossario; non ripete i capitoli di R3 né del catalogo, li richiama con collegamenti. | Must-have |
| AC-15 | **Nessuna modifica fuori perimetro:** nessun file in `src/`, `tests/`, `scripts/`, `archimate/**` né nel codice di Consilium; `Trader` vendorizzato invariato; documenti di R1-R3 invariati salvo un collegamento al nuovo documento, se l'Architect lo propone; file di stato condivisi solo allo Step 12. `npm test` e `npm run archimate:check` restano verdi (esito registrato). | Must-have |
| AC-16 | **Scelta di Luca registrata** nel file del ciclo in un blocco `## Human Verification — [data]` (esecutore, oggetto, esito, note) con le equazioni scelte per il livello base, il destino di quota, stop loss e take profit, le decisioni durante l'avvio e la posizione sul livello evoluto; senza, il ciclo resta DEFERRED. | Must-have |
| AC-17 | **Resa su Pages.** Voce in `_data/docs.yml`; nessun costrutto che Jekyll interpreta come Liquid; ancore interne con la regola GFM (cifre iniziali conservate, `patterns/jekyll-stakeholder-docs`, `errors/2026-11-15-anchor-check-wrong-slug-rule`), controllate dallo script e confermate su un id noto di una pagina pubblicata; righe di codice ≤ 80 colonne. Dopo il merge su `main` la build di Pages si verifica estendendo NRC-H03 al nuovo documento (PENDING_HUMAN fino alla verifica). | Must-have |
| AC-18 | **Anteprima ArchiMate prima della PR** (`.swhouse/policies/archimate-pr-preview.md`): anteprima dal branch pulito, artefatto del workflow collegato nella PR, con la motivazione esplicita dell'assenza di impatto architetturale. | Must-have |

**Fonti ammesse:** i documenti di R1-R3 nel repository (`docs/architecture/genome-forms-guide.md`, `genome-forms-review.md`, `genome-indicators-catalog.md`, `genome-encoding.md`) e la memoria del framework; il codice vendorizzato in `src/vendor/consilium/` e il motore in `src/engine/`; il sorgente di Consilium in `/home/luca/Workspace/consilium` **in sola lettura** (branch `experiment/lb77`); lo snapshot ENI del repository in sola lettura. Letteratura su regole a soglia e regole tecniche di trading (per esempio Brock, Lakonishok e LeBaron 1992; Allen e Karjalainen 1999 per regole evolute), isteresi e banda di non intervento (per esempio il trigger di Schmitt in elettronica; la regione di non scambio con costi di transazione, Davis e Norman 1990), dimensionamento della posizione e regole di stop (per esempio Kaminski e Lo, «When do stop-loss rules stop losses?»), citata con riferimento completo e stato di lettura; la reperibilità di ciascuna è `[ipotesi, fonte da verificare]`. **Non ammesse come prova:** materiale commerciale, backtest non riproducibili, cifre di rendimento senza fonte. **Vietato:** leggere o scrivere in `/var/lib/consilium`.

**Out of scope** (come lo Step 1)
- Fitness (R5), protocollo train/validation/test e lunghezza dell'avvio (R6): R4 dice solo che cosa la strategia decide durante l'avvio.
- La parte sui dati e sul DPI di R7 (#23).
- Codice in `src/`, `tests/`, `scripts/` o in Consilium; il `Trader` vendorizzato non si modifica; un `Trader` esteso è solo progettato sulla carta e, se serve agli esempi, modellato negli script della cartella di lavoro.
- Modifiche a `archimate/**`.
- Le scelte Q1-Q11 di R3 (e Q2 di R1): non si cambiano; un contrasto si dichiara come conseguenza da decidere.
- Valori finali di quota, stop loss e take profit ottimizzati, esperimenti di evoluzione, valutazione del rendimento del livello evoluto.
- La scelta finale delle equazioni (AC-16).

**Assunzioni**
- Con il `Trader` vendorizzato `stay` non dà ordini e non cambia lo stato; dopo un acquisto riuscito lo stato è `HOPING` (`trader.js`, righe 372-400) `[letto sul codice; effetto sulle decisioni ripetute da mostrare negli esempi]`.
- Le costanti attuali del genoma FSM (`buy_percent` 99,6 %, stop loss 50 %, take profit 5,8 %, `src/engine/genome.js`, righe 18-24) sono un riferimento, non i valori del livello base.
- Il sorgente di Consilium sul branch `experiment/lb77` è quello che E3 userà, come nel ciclo 012 `[verificato sul nome del branch]`.

**UX Coherence Check:** non applicabile. Il ciclo produce un documento; non introduce campi, controlli né passi di flusso (AC-15).

**Domande aperte per Luca:** nessuna nuova a questo step; le risposte del 2026-12-20 fissano i vincoli. Il contrasto possibile con Q2 di R1 (AC-05) e le scelte su soglie, quota, stop e avvio nascono agli Step 3-5 e si pongono secondo AC-11.

**Prossimo step:** Step 3 — ARCHITECT

## Step 3 — ARCHITECT: Propose Structure

**Agent:** claude-opus-5-5 (subagent)

**Input Surface Audit:** non applicabile; il ciclo produce un documento, senza UI né input (Step 2, UX Coherence Check e AC-15).

**Assunzioni**
- Il prodotto è **un solo documento** in `docs/architecture/`; le fonti di letteratura si raccolgono allo Step 4, non qui. I vincoli delle risposte del 2026-12-20 (più posizioni; livello base sul `Trader` vendorizzato invariato; livello evoluto che lo contiene come caso esatto) e gli AC-01 … AC-18 dello Step 2 sono vincolanti.
- Nomi delle azioni: l'issue dice `stay`, il contratto dice `hold` (`src/engine/strategy.js`, riga 4: `ACTIONS = buy, sell, hold`). Il documento usa `hold` come R3 e lo dice alla prima occorrenza.
- Fatti verificati sul codice in questo step (letti oggi, 2026-12-20, non a memoria; appunti in `/home/luca/Workspace/swarmtrader-r4-work/notes/step3-architect.md`):
  - **Non esiste `broker.js`.** La classe `Broker` sta in `src/vendor/consilium/trader.js`, righe 19-308. AC-02 cita `broker.js`: il documento cita `trader.js` con le righe giuste.
  - **Costi fissi nel `Broker`.** Il costruttore del `Trader` accetta commissione, Tobin e tassa sulle plusvalenze (righe 326-328) ma non li passa: `new Broker()` (riga 335) usa sempre 0,19 % di commissione con minimo 2,95 € e massimo 19 €, 0,1 % di Tobin, 26 % sulle plusvalenze (righe 21-23, 88-93). Conta per gli acquisti piccoli che l'accumulo produce (il minimo di 2,95 € pesa di più).
  - **`buy()` e `sell()` non danno ordini**: impostano solo lo stato (`BUYING`, `SELLING`, righe 399-405); l'ordine si esegue nel `update` della barra dopo (430-448), poi il `Broker` controlla stop loss e take profit (446). Conferma `knowledge/consilium-trader-order-timing`.
  - **Ogni acquisto riuscito apre una posizione nuova** con stop loss e take profit propri, fissati al prezzo d'apertura di quel giorno (`portfolio.js`, righe 13-19 e 195-199); la quota si applica al **capitale libero** (`trader.js`, riga 373). Una vendita su segnale chiude **tutte** le posizioni al prezzo medio della barra `(O+H+L+C)/4` (`portfolio.js` 207-242) e conta una sola vittoria o sconfitta per tutto il portafoglio (223-226).
  - **Ordine d'acquisto che resta pendente.** Lo stato passa a `HOPING` solo se l'acquisto riesce (righe 386-396). Se la quantità è 0 (capitale libero troppo piccolo per un'azione più i costi), lo stato **resta `BUYING`** e l'ordine si ritenta a ogni barra, **anche dopo decisioni `hold`**: si esegue da solo appena uno stop loss o un take profit libera capitale (caso E sotto). L'unica azione che lo annulla è `sell`, che senza posizioni porta lo stato a `SELLING` e poi non fa nulla (righe 403-405, 439-441).
  - **Consilium `experiment/lb77`** (commit `2ec7237`, sola lettura): `public/src/trader.js` e `public/src/portfolio.js` sono **identici byte per byte** ai file vendorizzati (diff vuoto). C'è anche `public/src/trader_v2.js` (674 righe): `Trader` a margine long/short con leva 4×, `maxDays` (uscita a tempo) e la quota passata a ogni `buy` (righe 112-197, 376, 492). Non è usato da SwarmTrader; è un precedente utile per il livello evoluto (passato all'Explorer).
  - **Anche il genoma FSM accumula posizioni.** Sul replay ENI con il genoma fisso (`ref/fsm-positions.mjs`, motore del repository importato in sola lettura): 2516 barre servite, 38 acquisti eseguiti, al più **3 posizioni aperte insieme**, **1326 barre con più di una posizione** (istogramma: 0 posizioni 1023 barre, 1 → 167, 2 → 652, 3 → 674). L'accumulo non è quindi un difetto della regola lineare ma la semantica del `Trader` di oggi, che il confronto con Consilium (E4, E6) deve conservare.

### Verifica dell'osservazione dello Step 2: l'accumulo con la regola a due soglie

Script `/home/luca/Workspace/swarmtrader-r4-work/ref/check-accumulation.mjs` (uscita in `out/check-accumulation.txt`): importa in sola lettura `Trader` e `StockData` vendorizzati e ripete l'ordine di `StrategyIndividual.feed` (`strategy.js` 46-55: `trader.update` → decisione → `trader.buy()` / `trader.sell()`; la barra 0 va a `init`). Serie **inventata**: apertura 10,00 che sale dello 0,5 % al giorno, massimo +0,4 %, minimo -0,4 %, chiusura +0,2 % sull'apertura; capitale 10000 €. La decisione è data direttamente (punteggio «sempre sopra la soglia alta» = `buy` ogni giorno), così l'esempio riguarda solo il `Trader`.

| Caso | Quota, SL, TP | Decisioni | Risultato |
|---|---|---|---|
| A | 10 %, 50 %, 50 % | `buy` alle barre 1-10 | **un acquisto per barra**: alla barra 10 ci sono **9 posizioni** aperte (98, 88, 79, 70, 63, 56, 50, 45, 41 azioni; la decima è ancora pendente); il capitale libero scende da 10000 a 3909,69 € in modo geometrico (ogni acquisto il 10 % del libero) |
| B | come A | `buy` × 10, `sell` alla barra 11, `hold` alla 12 | 10 posizioni aperte; la `sell` decisa alla barra 11 le chiude **tutte e 10** alla barra 12 (al prezzo medio), capitale 10101,23 € |
| C | costanti FSM: 99,617 %, 50 %, 5,8 % | `buy` alle barre 1-10 | solo **2 posizioni** (983 e 3 azioni): dopo il secondo acquisto restano 9,23 € e ogni acquisto successivo fallisce (quantità 0); lo stato resta `BUYING` |
| D | 99,617 %, 50 %, 50 % | `buy` × 4, poi `hold` × 4 | lo stato resta `BUYING` anche durante gli `hold` (ordine pendente) |
| E | 99,617 %, 50 %, 3 % | `buy` × 3, poi `hold` × 9 | alla barra 8 il take profit chiude la posizione da 983 e libera 10128,96 €; alla **barra 9 il `Trader` compra 961 azioni da solo**, senza nessun `buy` deciso dopo la barra 3 |

In tutti i casi `isHolding()` è `false` finché lo stato è `BUYING`, anche con posizioni aperte (conferma `knowledge/consilium-holding-semantics`). **Conclusione:** l'osservazione dello Step 2 è confermata — con la regola a due soglie e il `Trader` vendorizzato un punteggio che resta sopra la soglia alta compra a ogni barra e accumula posizioni — con due precisazioni: quanto accumula dipende dalla quota (con la quota del genoma FSM, vicina al 100 %, l'accumulo si ferma a 2 posizioni per mancanza di capitale), e un acquisto fallito lascia un **ordine pendente** che può eseguirsi più tardi senza decisione. Entrambe vanno nel capitolo 2 del documento e negli esempi (AC-02, AC-08).

### Il documento

**File:** `docs/architecture/genome-decision-rule.md`, titolo «Regola di decisione del genoma a punteggio lineare» (il prefisso `genome-` lo affianca a rassegna, guida, catalogo e codifica). **Intestazione** come gli altri documenti dell'epica:

```
---
title: "Regola di decisione del genoma a punteggio lineare"
layout: doc
last_verified: <data dello Step 7 o dell'ultima correzione>
---
```

seguita dallo stesso blocco `<style>` locale della codifica (tabelle che scorrono nel loro riquadro, `overflow-wrap: anywhere`), niente `mermaid: true`, equazioni in blocchi di codice con graffe singole (nessun `{{` né `{%`), righe di codice ≤ 80 colonne. Prima di «In breve»: un paragrafo di contesto (che cosa è SwarmTrader, che cosa hanno deciso R1-R3, che cosa decide R4), l'**avvertenza** (dati inventati e ENI come esempi; nessun numero dice che una regola «guadagna di più», AC-01), il **percorso di lettura** con i tempi e i **segni usati** (`[ipotesi]`, `[lettura Ln]`, riferimenti numerati con stato letto / solo abstract / non letto, decimali con la virgola nel testo), come nella codifica. **Sito:** voce in `_data/docs.yml` sotto `architecture` dopo `genome-encoding`; riga in `docs/MAP.md`; **unico tocco proposto a un documento esistente** (ammesso da AC-15): nel capitolo 8 di `genome-encoding.md` una frase con il collegamento al nuovo documento. Tutto allo Step 7, nessun ciclo in parallelo.

**«In breve»** sta subito dopo il percorso di lettura, prima del capitolo 1. **Budget: al più 2000 parole** (testo e tabelle, esclusi i blocchi di codice; AC-12), misurato da `ref/check-doc.mjs` a ogni giro; obiettivo di scrittura 1700 per lasciare margine alle correzioni. Ripartizione indicativa: il problema 200, che cosa fa il `Trader` di oggi in 5 righe 200, la regola base proposta con le equazioni 300, i geni (tabella corta: 15 + quanti) 150, il livello evoluto in una tabella (estensione → valore che la spegne → geni) 250, un esempio dall'inizio alla fine 250, le domande autosufficienti 550. Si scrive per ultimo e si prova da solo con i lettori simulati (AC-13).

**Schema, capitolo per capitolo**

| # | Capitolo | Contenuto | AC |
|---|---|---|---|
| - | Intestazione, contesto, avvertenza, percorso, segni | come sopra | AC-01, AC-14, AC-17 |
| - | **In breve** | come sopra, ≤ 2000 parole | AC-11, AC-12, AC-13 |
| 1 | Che cosa c'è già, simboli e sigle | rimandi (non ripetizioni) a codifica cap. 1-3 e 6, catalogo, guida; simboli nuovi: `s_t`, `a_t` ∈ {`buy`, `hold`, `sell`}, `n_t` (posizioni aperte), `q` quota, `SL`, `TP`, `L` avvio; `buy`/`hold`/`sell` contro `stay` | AC-14 |
| 2 | Che cosa fa il `Trader` vendorizzato con ogni azione | tabella azione × stato (`IDLE`, `BUYING`, `HOPING`, `SELLING`) → effetto, barra, prezzo, con file e righe; `buy` ripetuti, `hold` dopo `buy` e dopo `sell`, ordine pendente, `sell` con più posizioni e senza posizioni, stop e take profit (anche nello stesso giorno dell'acquisto), costi fissi del `Broker`; differenze con `experiment/lb77` (nessuna su `trader.js` e `portfolio.js`) e cenno a `trader_v2.js`; il genoma FSM accumula (fatti sopra) | AC-02 |
| 3 | Dal punteggio all'azione: le famiglie di regole | per ciascuna: equazioni, pareggio, valori non finiti, se legge la posizione, geni, simmetrie S1-S6 (vedi «Spazio delle scelte»), un esempio su punteggio dato | AC-02, AC-05, AC-06 |
| 4 | La posizione aperta come ingresso | quale grandezza (`n_t` = `broker.portfolio.positions.length` o `broker.hasPositions()`, letta dopo `trader.update` della barra `t`; **non** `isHolding()` né `positionState`); il contrasto con Q2 di R1 come conseguenza da decidere; le alternative che non la leggono | AC-05 |
| 5 | Quota investita, stop loss, take profit | costanti, geni, assenti (valori che li spengono esattamente nel `Trader` vendorizzato); intervalli, V5, S6; legame con Q2 di R3 (costanti provvisorie in E2, fase con stop spenti) e con R5 per la quota | AC-06, AC-07 |
| 6 | Le decisioni durante l'avvio | opzioni (sotto), effetto su simmetrie e geni; la lunghezza `L` resta di R6 | AC-07 |
| 7 | Agitazione (ATR) e ingressi fuori dalla somma | solo l'effetto sulla codifica e la proposta se entrano (R4-3, R4-5) | AC-07 |
| 8 | Il livello base proposto | le equazioni complete in un solo posto (formula e parole), con pareggio, non finiti, avvio, costanti del `Trader`; schema e versione del decodificatore | AC-02, AC-06 |
| 9 | Il livello evoluto | per ogni estensione: equazioni, parametro, valore che la spegne, prova a parole che con tutte spente la traccia è quella del base; risultato dello script di contenimento; tabella dei costi con chi li paga | AC-03, AC-04 |
| 10 | Risposte alle dipendenze di R3 | tabella R4-1 … R4-5 e punti 1-2 di 10.2: risposta proposta o passaggio a E2, E3, R5, R6, R7 con il motivo | AC-07 |
| 11 | Esempi | dataset inventati e serie ENI; ogni esempio con dominio dichiarato e tabelle uguali a `out/` | AC-08, AC-09 |
| 12 | Che cosa non si è potuto accertare | elenco, con chi lo accerterà | AC-01 |
| 13 | Domande per Luca | ogni domanda per intero in un solo punto, collegata dalla sezione d'origine e da «In breve»; spazio per la scelta registrata (AC-16) | AC-11, AC-16 |
| - | Glossario | posizione, quota investita, stop loss, take profit, stop mobile, vendita parziale, isteresi, banda morta, ATR, ordine pendente, prezzo medio della barra, livello base / evoluto | AC-14 |
| - | Riferimenti al codice, Riferimenti | file e righe; bibliografia con stato di lettura | AC-01 |

AC-10 (`verify/`), AC-13 (`reviews/`), AC-15 (`npm test`, `npm run archimate:check`) e AC-18 (anteprima) si soddisfano fuori dal documento e si registrano nel file del ciclo.

### Spazio delle scelte da coprire

Notazione dello step: `s_t` punteggio alla barra `t` (dopo `trader.update`), soglie `θ+ = b + 1` e `θ- = b - 1` della codifica, `n_t` posizioni aperte. **Criterio di omogeneità** da scrivere nel capitolo 3 (riformula il capitolo 8 di R3 per la codifica a 15 geni, dove la semi-ampiezza vale 1 per costruzione): la riduzione da 16 a 15 numeri è senza perdita solo se, nella forma a due soglie libere, la regola dà le stesse decisioni quando pesi, soglie **e ogni parametro che si confronta con `s` o lo trasforma** si moltiplicano per lo stesso `k` > 0 (S1). Quindi un parametro nuovo **misurato in semi-ampiezze** (cioè che scala con la zona di attesa) lascia 15 + k geni; un parametro **misurato nelle unità degli ingressi** (per esempio un'isteresi di 0,01 in rendimento logaritmico, o una saturazione `tanh(s)` applicata al punteggio grezzo) rompe S1 e riporta la semi-ampiezza a gene: 16 + k. Parametri in barre, in prezzi o in frazioni di capitale non toccano `s` e non toccano S1. S2 e S3 riguardano solo le due distanze dentro la somma e nessuna regola le cambia, salvo i casi dichiarati sotto. S4 vale finché ogni ingresso è usato solo nella somma; S5 (tutti i pesi nulli) e S6 (numeri del `Trader` irrilevanti) **cambiano classe** con la regola, e il documento lo dice per ciascuna.

**1. Funzioni dal punteggio all'azione** (capitolo 3)

| Famiglia | Regola | Legge la posizione | Geni | S1 | S4 | S5 (pesi tutti nulli, `s_t = 0`) | Note |
|---|---|---|---|---|---|---|---|
| R-A due soglie (oggi) | `buy` se `s_t > θ+`, `sell` se `s_t < θ-`, altrimenti `hold` | no | 15 | conservata | sì | 3 classi: `b < -1` compra ogni barra (accumula), `b > 1` vende ogni barra, altrimenti mai | con il `Trader` di oggi accumula (casi A-C); stessa semantica del genoma FSM |
| R-B attraversamento (fronte) | `buy` solo se `s_{t-1} ≤ θ+ < s_t`, `sell` solo se `s_{t-1} ≥ θ- > s_t` | no, ma ricorda `s_{t-1}` | 15 | conservata | sì | 1 classe: `s` costante non attraversa mai, nessuna operazione qualunque sia `b` (con la regola della prima barra da fissare) | un acquisto per ogni entrata nella zona alta; `s_{t-1}` è memoria fuori dagli indicatori: compatibilità con Q2 di R1 da decidere `[ipotesi]` |
| R-C isteresi con la posizione | `buy` se `n_t < N` e `s_t > θ+`; `sell` se `n_t > 0` e `s_t < θ-`; altrimenti `hold` | sì (AC-05) | 15 con `N` costante (1 = posizione unica, ∞ = R-A), 16 con `N` gene intero | conservata | sì | come R-A ma limitata a `N` posizioni | con `N` = 1 è il trigger di Schmitt classico; `N` gene introduce il primo gene intero |
| R-D scala di ingressi | `buy` se `s_t > θ+ + δ n_t` | sì | 16 (`δ` ≥ 0 in semi-ampiezze) | conservata se `δ` in semi-ampiezze | sì | come R-A con `δ` irrilevante | ogni posizione in più chiede un punteggio più alto; `δ` = 0 è R-A |
| R-E conferma su `m` barre | `buy` se `s > θ+` per `m` barre di fila (idem `sell`) | no, ricorda `m` punteggi | 15 (`m` costante) o 16 (gene intero) | conservata | sì | come R-A | ritarda, non riduce l'accumulo; memoria fuori dagli indicatori |
| R-F soglia unica | `buy` se `s_t > θ`, altrimenti `sell` | no | schema nuovo (zona di attesa nulla: `b ± 1` non la rappresenta) | da togliere in altro modo (norma dei pesi) | sì | 2 classi | sempre in mercato; da Explorer/Critic se scartare |
| Trasformazioni monotone (saturazione) | `f(s_t)` contro `f(θ±)`, `f` crescente | - | - | - | - | - | **stesse decisioni** di R-A per ogni `f` strettamente crescente: contano solo se `f(s)` entra nella quota (livello evoluto); regole probabilistiche escluse dal replay deterministico salvo seme dichiarato |

Pareggio e non finiti per tutte: `s_t` uguale a una soglia → `hold` (come R3); `s_t` non finito → `hold` dichiarato esplicitamente (oggi lo sarebbe per caso, perché ogni confronto con `NaN` è falso); per R-B e R-E un `s_{t-1}` non finito non conta come attraversamento. La «banda morta» della letteratura (regione di non scambio) è già la zona di attesa di R-A: il documento lo dice e la distingue dall'isteresi, che richiede la posizione (R-C) o la memoria di `s` (R-B).

**2. Livello base contro livello evoluto, e la proprietà esatta** (capitoli 8-9)

Definizione da scrivere: la **traccia** di un genoma su una serie è, per ogni barra, la decisione `a_t`, lo stato del `Trader`, le posizioni aperte (quantità, prezzo d'ingresso, stop, take profit), il capitale libero e le chiusure con il motivo. Il livello evoluto con parametri `e` **contiene** il base se esiste `e_off` tale che, per **ogni** genoma valido e **ogni** serie ammessa dal validatore, la traccia del livello evoluto con `e_off` e del `Trader` esteso è **uguale nei bit** alla traccia del livello base con il `Trader` vendorizzato. Uguaglianza della traccia, non delle sole decisioni, perché con R-C e R-D le decisioni dipendono dalle esecuzioni. Estensioni minime (AC-03), con il valore che le spegne e la trappola numerica da verificare:

| Estensione | Parametro | Spenta con | Trappola per l'uguaglianza esatta |
|---|---|---|---|
| vendita parziale | frazione `f` delle posizioni vendute | `f` = 1 | `floor(f Q)` = `Q` solo con `f` = 1 esatto; ordine di chiusura delle posizioni |
| quota legata al segnale | `q_t = clip(q0 + κ (s_t - θ+), q_min, q_max)` | `κ` = 0 e `q_min ≤ q0 ≤ q_max` | `0 · (s - θ+)` vale `NaN` se `s` non è finito (come S4): `κ` = 0 deve **saltare** il termine, non moltiplicarlo |
| stop mobile | stop `= max(stop_ingresso, H_max (1 - d))` o frazione di risalita `α` | `α` = 0 (stop fermo all'ingresso) | il confronto `min ≤ stop` deve usare lo stesso numero, non uno ricalcolato |
| uscita a tempo | durata massima `T` in barre | `T` = ∞ | `∞` esatto, non «più lungo della serie» (dipenderebbe dai dati) |
| annullamento dell'ordine pendente | ordine `BUYING` fallito cancellato | spento = comportamento vendorizzato | è l'unico modo di togliere l'acquisto «da solo» del caso E |
| altre dall'Explorer | - | - | - |

Il **`Trader` esteso** è un componente nuovo, progettato sulla carta e modellato solo negli script (`ref/trader-ext.mjs`); il codice vendorizzato non si tocca. Costi (AC-04) in una tabella con chi paga: `Trader` esteso da scrivere anche in Consilium per E3; evoluzioni separate per ciascun `Trader`; parità di E6 solo sul livello base; tipo di `Trader` nella versione del decodificatore (L2: genomi base ed evoluti non hanno mai lo stesso hash); geni in più per estensione (da 1 a 5 con le estensioni sopra).

**3. Posizione come ingresso o no** (capitolo 4, AC-05). Leggono la posizione R-C e R-D (e le estensioni che dipendono dalle posizioni aperte); non la leggono R-A, R-B, R-E, R-F. La grandezza ammessa è `n_t` dopo `trader.update(t)`: è nota alla decisione (contiene l'esecuzione dell'ordine pendente e le chiusure per stop della barra `t`) e non anticipa nulla; non contiene l'ordine appena deciso. Non `isHolding()` (falso con posizioni aperte e stato `BUYING`) e non `positionState` (che dipende dall'ordine pendente). Il documento dichiara il contrasto con Q2 di R1 come domanda, e indica come alternativa R-A (nessuno stato) o R-B (memoria del solo punteggio, da valutare rispetto a Q2). Effetto su E6: con R-C la decisione di SwarmTrader dipende dallo stato del `Trader`, quindi la parità richiede anche le stesse esecuzioni (già vero, perché il `Trader` è lo stesso).

**4. Quota, stop loss, take profit** (capitolo 5)

| Scelta | Geni | Effetto |
|---|---|---|
| costanti | +0 | nella versione del decodificatore (L2); E2 parte dalle provvisorie (Q2 di R3); S6 non serve |
| geni | +1 … +3 | intervalli e V5 (`0 < q ≤ 1`, `0 < SL ≤ 1`, `TP > 0`); S6: un genoma che non compra mai ha `q`, `SL`, `TP` irrilevanti, e con R-A/R-C uno che compra e non vende mai ha ancora `SL` e `TP` rilevanti |
| assenti | +0 | nel `Trader` vendorizzato `SL` = 1 dà stop a prezzo 0, mai raggiunto perché il validatore vuole `low > 0`; `TP` = `Infinity` dà prezzo infinito, mai raggiunto (`portfolio.js` 18-19, 62-72) [da verificare allo Step 7, anche nel log delle operazioni, dove `Infinity` diventa `null` in JSON]; la quota non può essere assente: `q` = 1 = tutto il capitale libero |

Legame con la regola: con R-A la quota decide **quanto** si accumula (casi A e C); con R-C e `N` = 1 la quota piena è naturale. Il documento lo mostra con gli stessi due valori di quota su F1.

**5. Avvio** (capitolo 6, R4-4). Opzioni: W1 decisione dalla prima barra servita (oggi; `StrategyIndividual`); W2 `hold` forzato per le prime `L` barre, `L` costante dal protocollo (R6); W3 `hold` finché ogni ingresso **con peso non nullo** ha superato il proprio avvio, funzione del suo `τ`; W4 `L` come gene. Effetti: W2 rende irrilevanti le differenze di soli avvio (classe «non riconosciuta» di R3 che si riduce); W3 conserva S4 **solo** se ignora gli ingressi con peso nullo (se usasse tutti i `τ`, un `τ` di peso nullo cambierebbe le decisioni: S4 rotta); W4 aggiunge un gene intero e lega R4 a R6. Durante l'avvio forzato `hold` non annulla un ordine pendente, ma all'inizio non ce ne sono. Il valore neutro esposto dagli indicatori durante l'avvio resta quello del catalogo (3.3).

**6. ATR e ingressi fuori dalla somma** (capitolo 7). ATR normalizzato come divisore di tutto il punteggio o fattore delle soglie: conserva S1 (omogeneo di grado 1), +1 gene (`τ_ATR`), S5 estesa (con pesi nulli `τ_ATR` irrilevante), rischio di divisione per zero da dichiarare (true range nullo se apertura, massimo, minimo e chiusura precedente coincidono; non succede su ENI `[da verificare allo Step 7]`); come divisore di una sola delle due distanze rompe S2. Ingressi riusati come «cancelli» (R7): per quell'ingresso S4 non vale più, +1 … +2 geni. Proposta di struttura: nessuno dei due nel livello base (D3 b di R2 ha tolto l'ATR dalla somma; i cancelli sono di R7), entrambi passati al livello evoluto o a R7 con il motivo; la scelta resta di Luca.

### Approcci strutturali

**Approccio A — livello base = regola di oggi (R-A) senza cambiamenti.** Il documento formalizza R-A con pareggio, non finiti e avvio, descrive l'accumulo e l'ordine pendente come semantica del `Trader` di oggi, e mette tutte le varianti (R-B … R-E) e le estensioni nel livello evoluto o tra le opzioni. **Pro:** 15 geni, nessuno stato di portafoglio (Q2 di R1 intatta), stessa semantica del genoma FSM (che accumula fino a 3 posizioni su ENI), parità E6 immediata. **Contro:** l'accumulo «non scelto» resta, regolato solo dalla quota; un `buy` ripetuto significa «compra ancora», che il lettore deve capire.

**Approccio B — livello base = regola che limita l'accumulo con la posizione (R-C, eventualmente R-D).** **Pro:** l'accumulo diventa un parametro esplicito (`N`, `δ`), con `N` = ∞ / `δ` = 0 si ritrova R-A; **Contro:** legge lo stato del `Trader` (contrasto con Q2 di R1, AC-05); `N` gene è il primo gene intero; la parità con l'FSM regge solo con `N` = ∞.

**Approccio C — livello base = regola sugli attraversamenti (R-B).** **Pro:** nessuno stato di portafoglio, 15 geni, un acquisto per entrata nella zona alta; **Contro:** memoria del punteggio precedente fuori dagli indicatori (da confrontare con Q2 di R1); non contiene R-A come caso particolare con un valore di parametro; S5 cambia classe; semantica diversa dall'FSM, quindi il confronto con Consilium misura anche il cambio di regola.

**Raccomandazione:** struttura del documento **a famiglie con un'unica regola base candidata per famiglia**, e come proposta dell'autore per il livello base l'**Approccio A**, perché è l'unico che soddisfa insieme le due risposte del 2026-12-20 e Q2 di R1 senza condizioni: gira sul `Trader` vendorizzato, ammette più posizioni come oggi, non legge stato, non aggiunge geni, ed è la semantica con cui il genoma FSM viene già confrontato. R-C con `N` e R-D con `δ` vanno nel livello evoluto come prime estensioni (si spengono con `N` = ∞ e `δ` = 0, quindi rispettano la proprietà di contenimento); R-B resta un'alternativa del livello base con la sua domanda. La scelta è di Luca (AC-16); l'Explorer può ribaltare la proposta.

### Cartella di lavoro e script

`/home/luca/Workspace/swarmtrader-r4-work/` (creata in questo step; `patterns/persistent-research-work-folder`), script Node `.mjs` come il repository:
- `dataset/`: `make-fictitious.mjs` → i dataset inventati **definiti presto** (Step 7, prima degli esempi), con la regola di costruzione in testa allo script e l'SHA-256 di ogni file registrato in `out/`; copia di `toy20-ohlcv.json` di R2/R3 con controllo SHA-256 contro `/home/luca/Workspace/swarmtrader-r3-work/dataset/`. Lo snapshot ENI si legge **solo** da `src/data/eni-ohlcv.json` del repository.
- `ref/`: `check-accumulation.mjs` e `fsm-positions.mjs` (già scritti, questo step); `rule.mjs` (R-A … R-E, pareggio, non finiti, avvio W1-W3); `trader-ext.mjs` (`Trader` esteso modellato, che **compone** il `Trader` vendorizzato importato in sola lettura dove possibile); `genome.mjs` (importa decodificatore e indicatori di R3 da `swarmtrader-r3-work/ref/` in sola lettura, con controllo che riproduca l'hash di G1 `29ae884b…0a0d`); `examples.mjs` → `out/*.md`; `check-containment.mjs` (estensioni spente: traccia del `Trader` esteso uguale nei bit a quella del vendorizzato, su ENI e su tutti i dataset inventati, molti genomi casuali: atteso **0 decisioni diverse e 0 campi della traccia diversi**, AC-03 b); `check-symmetry.mjs` (S1 in forma a 16 numeri per le regole omogenee, S4 e S5 per ogni famiglia, W3 con `τ` di peso nullo); `check-domain.mjs` (V1-V6, Vw, Vb, Vs di R3 e intervalli di `q`, `SL`, `TP`, `N`, `δ`, `f`, `κ`, `α`, `T` scelti dal documento per **ogni** genoma degli esempi; enunciato di ogni domanda verificato dentro quegli intervalli, AC-09); `check-doc.mjs` (sotto).
- `out/`: uscite degli script; le tabelle del documento sono confrontate con questi file.
- `verify/`: ricalcolo **indipendente in Python** (`python3 -I`) dello Step 9, scritto da zero dalle formule del documento e dai dati grezzi, senza leggere né eseguire `ref/` e `out/` prima di aver finito; in Python il `Trader` non si può importare, quindi il verificatore lo **riscrive dal capitolo 2**: è anche la prova che il capitolo 2 descrive il `Trader` in modo completo. Controllo `grep` delle importazioni incrociate nei due sensi prima di chiamarlo indipendente (`patterns/clean-room-recomputation-other-language`).
- `reviews/`: `reader-brief.md` con le soglie di AC-13 scritto **prima** della prima lettura; rapporti dei due lettori e dei revisori.
- `notes/`: appunti degli step (`step3-architect.md` già scritto).

**`ref/check-doc.mjs`**, eseguito a ogni giro di correzioni: parole di «In breve» ≤ 2000 (testo e tabelle, blocchi di codice esclusi, con il numero stampato); ogni collegamento interno `](#…)` trova un titolo con la regola GFM (minuscole, punteggiatura tolta, spazi → `-`, **cifre iniziali conservate**), regola confermata su un id noto di una pagina pubblicata (per esempio `#101-letture-dellautore-confermate` della codifica); nessun `{{` né `{%` fuori e dentro i blocchi di codice; righe di codice ≤ 80 colonne; tabelle di dati uguali ai file in `out/`; ogni domanda presente per intero una volta, collegata da «In breve», dalla sezione d'origine e dall'elenco finale; ogni riferimento citato è definito e viceversa; numero di geni coerente in ogni punto.

### Piano degli esempi (AC-08, AC-09)

Due livelli: (i) **esempi di regola** su un punteggio dato (serie di `s_t` scritta a mano) e prezzi inventati, per isolare regola e `Trader`; (ii) **esempi completi** dal genoma alle decisioni, con il genoma G1 di R3 e due o tre genomi scritti a mano, sui dataset inventati e su ENI. Dataset inventati, definiti all'inizio dello Step 7: **F1** salita regolare (come il controllo sopra: accumulo con due quote e una `sell` che chiude tutto); **F2** punteggio che oscilla intorno a `θ+` (dove R-B, R-C e R-E decidono diversamente da R-A); **F3** salto verso il basso all'apertura sotto lo stop (stop eseguito alla soglia anche se l'apertura è più bassa: stop «ottimista»); **F4** acquisto e take profit nello stesso giorno, poi riacquisto da ordine pendente (caso E); **F5** avvio, con ingressi non ancora a regime (W1-W3). Su ENI: una finestra con acquisti ripetuti, la barra piatta `2023-08-15` (valori non finiti, `knowledge/eni-flat-bar-and-non-finite-indicators`), conteggi di decisioni e di posizioni per regola su tutta la serie, **senza rendimenti** (AC-01). Esempi obbligati da AC-08: accumulo e chiusura totale (F1), stop o take profit (F3, F4), una decisione cambiata dall'isteresi (F2), avvio (F5), un'estensione accesa e spenta (F1 o F4 con vendita parziale o stop mobile). Ogni esempio dichiara il dominio e passa `check-domain.mjs`.

### Interfacce e dipendenze

- **Codifica (R3)**: il documento usa i 15 geni e le simmetrie S1-S6 senza riaprirli; dove una famiglia aggiunge geni o cambia classi di S5/S6, lo dichiara come conseguenza (AC-06); lo schema canonico resta `lin7-a1-v1` per il livello base con R-A; ogni regola diversa o gene nuovo chiede uno schema o una versione del decodificatore nuova, da dire per riga.
- **Contratto** (`decisions/2026-10-11-strategy-contract`): la regola vive in `decide()`; R-C e R-D leggono `this.trader` (già esposto da `StrategyIndividual`), R-B ed R-E tengono un piccolo stato nella strategia; il contratto non cambia.
- **E2** riceve le equazioni del livello base e le costanti; **E3** il `Trader` esteso da scrivere anche in Consilium se Luca sceglie il livello evoluto; **E4** gli stati da mostrare (posizioni multiple, ordine pendente, chiusura per stop o segnale); **E6** il perimetro di parità (livello base); **R5** su quali operazioni si calcola la fitness (acquisti ripetuti, chiusura totale, ordine pendente); **R6** che cosa si decide durante l'avvio (W1-W4) e la lunghezza `L`; **R7** ATR e cancelli.

### Impatto ArchiMate e NRC

- **ArchiMate:** nessuno atteso. Nessun elemento implementato cambia; il `Trader` esteso non è implementato e non si modella (regola di progetto: niente lavoro non implementato nel modello). Prima della PR serve comunque l'anteprima dal branch pulito con la motivazione esplicita dell'assenza di impatto (AC-18, `.swhouse/policies/archimate-pr-preview.md`); NRC-H02 non si applica (nessun cambio a `archimate/**`).
- **NRC:** nessun modulo NRC toccato (`src/engine/*`, `src/vendor/consilium/*`, `src/main.js`, `src/style.css`, `index.html`, `archimate/**`); `npm test` e `npm run archimate:check` restano da eseguire e registrare (AC-15). **NRC-H03** si estende al nuovo documento (stesso stile locale): dopo il merge, lettura a 1280 e 390 px, menu, tabelle nel riquadro, blocchi di equazioni interi, collegamenti interni; resta PENDING_HUMAN fino alla verifica (AC-17). L'aggiornamento della riga NRC-H03 si fa allo Step 12.

### Passaggio allo Step 4 (EXPLORER): che cosa cercare

1. Regole a soglia nella letteratura con fonte letta: Brock, Lakonishok e LeBaron 1992 (regole a banda e acquisti ripetuti), Allen e Karjalainen 1999 (regole evolute con programmazione genetica: come trattano le posizioni ripetute), isteresi come trigger di Schmitt, regione di non scambio (Davis e Norman 1990).
2. Regole di stop e uscita: Kaminski e Lo («When do stop-loss rules stop losses?»), stop mobili, uscite a tempo; dimensionamento della posizione legato al segnale.
3. Formulazioni che lo spazio sopra non elenca (per esempio punteggio cumulato, quota frazionaria come obiettivo di esposizione `q* = g(s)` con ribilanciamento, uscite su punteggio relative al punteggio d'ingresso) e come si spengono per contenere il base.
4. `trader_v2.js` di Consilium come precedente di `Trader` esteso (uscita a tempo, quota per ordine): che cosa riusare e che cosa no.
5. Per ogni proposta: se legge la posizione, se ha memoria fuori dagli indicatori, quali simmetrie tocca, quanti geni aggiunge.

### Rischi che segnalo al Critic (Step 5)

1. **Uguaglianza «esatta» del contenimento**: `0 · NaN`, `floor(f Q)`, `∞` contro «grande», ordine delle chiusure; la prova a parole deve coprire ogni campo della traccia e lo script deve confrontare nei bit, non le sole decisioni.
2. **Ordine pendente**: un `hold` che compra (caso E) può essere letto come errore della regola; il documento deve separarlo dalla regola e dire chi può annullarlo (`sell`, o un'estensione).
3. **Q2 di R1**: R-B ed R-E hanno memoria fuori dagli indicatori, R-C ed R-D leggono il portafoglio; il documento non deve presentare nessuna delle due come compatibile senza dirlo.
4. **Classi di S5 e S6 che cambiano con la regola**: la forma canonica di R3 tratta S5 con tre classi; con R-B diventa una; un hash che unisce genomi non equivalenti non dà errore.
5. **Primo gene intero** (`N`, `m`, `L`): gli operatori di R3 sono per geni continui; dichiararlo come conseguenza per E3, non risolverlo qui.
6. **Costi fissi del `Broker`** (minimo 2,95 €) e quote piccole: gli esempi con accumulo mostrano costi alti per acquisto; nessuna conclusione di rendimento.
7. **Numeri da `out/`**: ogni numero del documento viene da uno script; gli esempi di regola su punteggio dato devono dirlo, per non sembrare calcolati da un genoma.
8. **Lunghezza di «In breve»**: sette famiglie, cinque estensioni e le domande stanno strette in 2000 parole; spostare dettaglio fuori nello stesso giro (`errors/2026-11-15-summary-grew-past-reading-target`).

### Domande che probabilmente andranno a Luca (non poste ora)

- Regola del livello base: R-A (come oggi, accumula), R-B (attraversamenti), R-C con `N` = 1 (posizione unica)?
- Lettura della posizione (`n_t`) o memoria del punteggio precedente nella decisione: ammesse rispetto a Q2 di R1?
- Quota, stop loss e take profit: costanti, geni o spenti, e con quali valori o intervalli (e se la fase con stop spenti di Q2 di R3 usa `SL` = 1 e `TP` = ∞)?
- Decisioni durante l'avvio: W1, W2 o W3?
- ATR e cancelli: fuori dal livello base?
- Livello evoluto: quali estensioni entrano nella prima versione, e se l'annullamento dell'ordine pendente è un'estensione o una correzione da fare solo nel `Trader` esteso.

**Confidence:** Medium-High — i fatti sul `Trader` sono letti sul codice e misurati con il `Trader` vendorizzato (accumulo, ordine pendente, FSM fino a 3 posizioni); restano da verificare allo Step 7 lo spegnimento esatto di stop e take profit, l'assenza di true range nullo su ENI e la prova di contenimento, e allo Step 4 le fonti di letteratura.

**Prossimo step:** Step 4 — EXPLORER

## Step 4 — EXPLORER: Generate Alternatives

**Agent:** claude-opus-5-5 (subagent)
**Confidence:** N/A (fase divergente: la fattibilità non si valuta qui)
**Assunzioni:** letti oggi gli Step 1-3 di questo file (risposte di Luca del 2026-12-20, AC-01 … AC-18, «Spazio delle scelte», «Passaggio allo Step 4» punti 1-5, tutti coperti sotto); `software-house-ai/agents/02-explorer.md`; lo Step 4 del ciclo 012 come modello; le memorie `decisions/2026-12-17-genome-encoding-lin7`, `2026-10-18-genome-form-linear-score`, `knowledge/consilium-trader-order-timing`, `consilium-holding-semantics`; `src/vendor/consilium/trader.js` (righe 12-17, 86-170, 321-448) e `portfolio.js` (righe 13-19, 190-300); `trader_v2.js` di Consilium `experiment/lb77` solo per `maxDays` e la quota per ordine (righe 112, 376, 390). Uso «estensione spenta» nel senso dello Step 3 (traccia uguale nei bit). Tecniche: Challenge, Analogies (economia delle opzioni reali, elettronica, apprendimento per rinforzo, gestione del rischio), Biomimicry (soglie di risposta degli insetti sociali, commutatore bistabile del lattosio, periodo refrattario del neurone), Provocation, Lateral Thinking. Confini: nessun rendimento (AC-01), niente fitness (R5) né lunghezza dell'avvio (R6).

**Calcolo esplorativo dichiarato.** Uno script Node nella cartella persistente, `/home/luca/Workspace/swarmtrader-r4-work/ref/step4-explore.mjs` (uscita `out/step4-explore.txt`, appunti in `notes/step4-explorer.md`): importa in sola lettura `Trader` e `StockData` vendorizzati, decodificatore, ingressi e inizializzazione di R3 (`swarmtrader-r3-work/ref/`); genoma G1 di R3 e 100 genomi casuali validi (`init`, mulberry32, seme 4013); snapshot ENI letto solo dal repository; decisione dalla barra 1 (W1). Conta decisioni, acquisti, posizioni, chiusure; **nessun rendimento**. I numeri marcati `[esplorativo]` **non sono citabili nel documento**: vanno rifatti in `ref/` allo Step 7 se il Builder li usa.

### Parte 1 — Approcci alternativi

#### Alternativa 1 — Livello base = automa «dentro o fuori» (R-C con `N` = 1), non R-A (sfida la raccomandazione dell'Architect)
**Tecnica:** Challenge («perché la parità chiede R-A?») e Analogies (regole evolute in letteratura).
**Idea:** il livello base resta sul `Trader` vendorizzato invariato, ma la regola ignora un `buy` quando c'è già una posizione: `buy` se `n_t = 0` e `s_t > b + 1`; `sell` se `n_t > 0` e `s_t < b - 1`; altrimenti `hold`. È esattamente l'automa di Allen e Karjalainen: con stato «in» e segnale «sell» si esce, con «out» e «buy» si entra, negli altri due casi lo stato resta [X1]. Moody e Saffell scrivono che, con costi di transazione, il trader «deve avere informazione di stato interna» ed essere ricorrente, con la posizione precedente `F_{t-1}` come ingresso [X2]. Più posizioni restano **ammesse dal `Trader`** (risposta 1): la regola sceglie di non chiederle; `N` > 1 è il livello evoluto.
**Che cosa cambia nei numeri `[esplorativo]`** (G1, costanti FSM `q` 0,99617, SL 0,5, TP 0,058):

| Regola | `buy` decisi | acquisti eseguiti | eseguiti «da soli» (ordine pendente) | max posizioni | acquisti sotto la commissione minima |
|---|---|---|---|---|---|
| R-A livello | 364 | 190 | 8 | 3 | 84 |
| R-B attraversamento | 175 | 149 | 15 | 3 | 55 |
| R-C `N` = 1 | 103 | 103 | 0 | 1 | 0 |
| R-E conferma `m` = 3 | 118 | 79 | 5 | 3 | 35 |
| R-P pausa `k` = 5 (Alt. 5) | 136 | 129 | 5 | 3 | 36 |

Con la quota FSM l'accumulo di R-A **non è un secondo investimento**: la seconda e la terza posizione comprano poche azioni col capitale avanzato e pagano la commissione minima di 2,95 € (stima: commissione 0,19 % sotto il minimo in 84 acquisti su 190). R-C `N` = 1 toglie esattamente questi acquisti «polvere» e gli acquisti eseguiti da un ordine pendente. Con quota 0,10 e stop spenti l'accumulo è vero: R-A arriva a **34 posizioni aperte** insieme su G1, mediana 40 sui casuali; R-C a 1.
**Perché vale:** è la semantica delle regole evolute in letteratura [X1], toglie il caso E dello Step 3 (`hold` che compra) senza toccare il `Trader`, e non aggiunge geni (`N` costante, 15 geni; S1 conservata: `n_t` non si confronta con `s`).
**Attenzione:** legge `n_t` (AC-05, contrasto con Q2 di R1 da decidere); S5 cambia classe (con pesi nulli e `b < -1` compra una volta e tiene, invece di comprare ogni barra); la semantica è diversa da quella del genoma FSM, che accumula fino a 3 posizioni.

#### Alternativa 2 — Livello «1,5»: un adattatore che scrive i campi pubblici del `Trader` vendorizzato, invece di un `Trader` nuovo (sfida «evoluto = componente nuovo»)
**Tecnica:** Lateral Thinking e Challenge.
**Idea:** tre estensioni si ottengono **senza cambiare né sostituire** il codice vendorizzato, scrivendo campi che la strategia vede già (`this.trader`): (a) **quota per ordine**: prima di `trader.buy()` si scrive `trader.investmentQuota = q_t`, letta da `buyOperation` alla barra dopo (`trader.js` 372-373); (b) **stop mobile**: dopo `trader.update` si alza `position.stopLossPrice` delle posizioni aperte (il confronto è `min <= stopLossPrice`, `portfolio.js` 62-64); (c) **annullamento dell'ordine pendente**: dopo una decisione diversa da `buy`, `positionState` `BUYING` diventa `IDLE`. Non si ottengono così la vendita parziale né l'uscita a tempo di una sola posizione (`remove` chiude tutto, `portfolio.js` 207-242): quelle restano del `Trader` nuovo.
**Numeri `[esplorativo]`:** con le tre estensioni spente (`κ` = 0 che **salta** il termine, `α` = 0, annullamento spento) 82 corse (41 genomi × 2 insiemi di costanti) hanno **0 tracce diverse e 0 barre diverse** dal `Trader` puro (traccia: stato, capitale in esadecimale, quantità, ingresso, stop e take profit delle posizioni aperte, numero di chiuse). Accese su G1: quota `q_t = clip(0,1 + 0,2 (s - θ+), 0,05, 0,5)` → acquisti eseguiti 363 → 336; stop mobile `α` = 1 con SL 0,1 → chiusure per stop 7 → 74; annullamento (costanti FSM) → acquisti «da soli» 8 → 0.
**Perché vale:** il livello evoluto diventa una funzione della strategia, uguale in Consilium (dove `trader.js` e `portfolio.js` sono identici nei bit, Step 3), senza «evoluzioni separate per ciascun `Trader`» per queste tre estensioni (costo di AC-04 che si riduce).
**Attenzione:** dipende da campi interni (`investmentQuota`, `stopLossPrice`, `positionState`) che il codice vendorizzato non promette; `getKey()` usa `stopLossPrice` (`portfolio.js` 117), quindi uno stop mobile cambia la chiave usata per filtrare stop e take profit nello stesso giorno (`portfolio.js` 280-283) `[ipotesi: innocuo perché chiave ricalcolata nello stesso passo, da verificare]`. Se conti come «`Trader` vendorizzato così com'è» è una decisione di Luca.

#### Alternativa 3 — Esposizione obiettivo invece di azioni (principio primo diverso)
**Tecnica:** Analogies (gestione di portafoglio con costi) e Provocation («la strategia non decide azioni, decide quanto tenere»).
**Idea:** il punteggio dà una **frazione obiettivo** del patrimonio in azioni, `e*_t = g(s_t)`, e si scambia solo se l'esposizione corrente esce da una banda intorno all'obiettivo. Con costi proporzionali la politica ottima tiene la frazione in azioni dentro una regione di non scambio [X3]; con rendimenti prevedibili e costi si va «solo in parte» verso un portafoglio obiettivo [X4]. `buy`, `hold`, `sell` diventano conseguenze (`buy` se l'esposizione è sotto la banda, ecc.); la banda è la «banda morta» vera, distinta dalla zona di attesa di R-A.
**Perché vale:** è l'unica formulazione in cui «quanto si accumula» è una grandezza della regola e non un effetto della quota sul capitale libero; con `g` a gradino (0 sotto `θ-`, 1 sopra `θ+`, invariata in mezzo) e banda nulla è R-C `N` = 1 con quota piena `[ipotesi, da verificare: l'ultima azione comprata col capitale residuo]`.
**Attenzione:** richiede vendite parziali, quindi un `Trader` nuovo; **non contiene R-A** come caso esatto (R-A compra una frazione del capitale *libero* a ogni `buy`, non un obiettivo): con il vincolo della risposta 2 sta fuori dal livello evoluto, salvo un livello evoluto costruito su R-C. Materiale per un ciclo futuro.

#### Alternativa 4 — Soglia che si stanca: isteresi da retroazione (biomimetica)
**Tecnica:** Biomimicry (insetti sociali; commutatore bistabile del lattosio in *E. coli*; periodo refrattario del neurone).
**Idea:** nei modelli a soglia di risposta un individuo esegue un compito con probabilità `s²/(s² + θ²)` [X5]; nella variante con rinforzo eseguire il compito **abbassa** la soglia e non eseguirlo la alza [X5]. Il sistema del lattosio è bistabile per una retroazione positiva e la sua risposta isterica si può rendere graduale [X6]: l'isteresi nasce dallo stato, non da due soglie. Tradotto: `θ+_t = b + 1 + δ e_t`, con `e_t` una «fatica» che sale di 1 a ogni acquisto eseguito e decade con fattore `λ` a ogni barra. `δ` = 0 è R-A **esatto** (il termine si salta); `λ` = 1 e `e` = numero di posizioni è R-D dello Step 3; `δ` grande è R-C `N` = 1. Variante neurone: periodo refrattario di `k` barre dopo un acquisto (R-P nella tabella dell'Alt. 1).
**Perché vale:** unisce R-A, R-C ed R-D in una famiglia continua con un parametro che si spegne esattamente; `δ` in semi-ampiezze conserva S1 (15 + 2 geni con `δ`, `λ`); R-P ha memoria solo delle proprie decisioni, non del portafoglio.
**Attenzione:** `e_t` (o il contatore di R-P) è memoria fuori dagli indicatori (Q2 di R1); se `e_t` conta gli acquisti *eseguiti* legge il `Trader`, se conta quelli *decisi* no (scelta da fare: con R-P «decisi» le due versioni differiscono quando un ordine fallisce).

#### Alternativa 5 — Banda d'inazione dai costi fissi: filtro dell'ordine minimo (analogia economica)
**Tecnica:** Analogies (opzioni reali: entrata e uscita sotto incertezza).
**Idea:** Dixit mostra che costi di entrata e di uscita producono due soglie di attivazione separate e una banda d'inazione, cioè isteresi [X7]. Il `Broker` ha un costo fisso (commissione minima 2,95 €, `trader.js` 88-93): sotto `2,95 / 0,0019 ≈ 1553 €` d'ordine la commissione pesa più dello 0,19 %. Regola: `buy` eseguito solo se `q · capitale libero ≥ C_min`. Con `C_min` = 0 è R-A esatto.
**Numeri `[esplorativo]`:** è esattamente il filtro che toglie gli 84 acquisti «polvere» di R-A con la quota FSM; con quota 0,10 e 10000 € **ogni** acquisto è sotto il minimo (1000 € · 0,19 % = 1,90 €).
**Perché vale:** spiega con un costo del `Trader` (non con una preferenza) perché l'accumulo di R-A costa, e dà un parametro in euro che non tocca S1.
**Attenzione:** legge il capitale libero (stato del `Trader`, AC-05); costante legata ai costi del `Broker`, quindi nella versione del decodificatore (L2); si può realizzare come estensione dell'adattatore (Alt. 2) non applicando `buy()`.

#### Alternativa 6 — Rumore come prova, non come regola (rovescia la regola probabilistica)
**Tecnica:** Provocation («e se la strategia tirasse i dadi?») e Lateral Thinking.
**Idea:** una regola probabilistica (`P(buy) = σ((s - θ+)/T)`, o la soglia di risposta di [X5]) rompe il replay deterministico e la parità di E6 salvo stesso generatore e seme in entrambi i sistemi; con `T` → 0 dà R-A solo **al limite**, non con un valore esatto (con `T` = 0 serve un caso a parte). Proposta laterale: niente dadi nella regola; si usa la stessa idea **fuori**, come prova di robustezza (decisioni ricalcolate con piccole perturbazioni del punteggio) per R5 o R6.
**Numeri `[esplorativo]`:** G1 ha **239 barre su 2516** a meno di 0,1 semi-ampiezze da una soglia; i casuali una mediana di 30: è lì che una regola probabilistica o una perturbazione cambiano le decisioni.
**Perché vale:** dà una misura di quanto un genoma dipende da decisioni «al pelo» senza rinunciare alla riproducibilità. Fuori perimetro di R4 per la parte di prova: solo segnalata.

### Parte 2 — Formulazioni nell'elenco del compito, per entrambi i livelli

Legenda: **Stato** = che cosa legge oltre agli indicatori (nessuno; memoria della strategia; `Trader`); **Livello** = base sul `Trader` vendorizzato (B), adattatore dell'Alt. 2 (B+), `Trader` nuovo (E); **Spenta con** = valore che ridà R-A esatto. S1 conservata se il parametro è in semi-ampiezze o non si confronta con `s`; S2, S3 mai toccate salvo dove detto; S4 rotta solo da ingressi usati fuori dalla somma; S5 e S6 cambiano classe come indicato. Fonti in Parte 3; `[ipotesi]` dove non c'è fonte letta.

| Formulazione (in una frase) | Stato | Livello | S1-S6 | Geni | Spenta con |
|---|---|---|---|---|---|
| **Isteresi di Schmitt**: soglie diverse per entrare e uscire, con lo stato che sceglie quale si applica [X8] | `n_t` (R-C) o memoria | B | S1 sì; S5: 3 classi diverse da R-A | +0 (`b ± 1` sono già le due soglie) | con R-A non c'è stato: l'isteresi vera richiede R-C, quindi non «si spegne» in R-A ma vale `N` = ∞ |
| **Isteresi con margine** `η`: uscita a `b - 1 + η` se in posizione | `n_t` | B | S1 sì se `η` in semi-ampiezze | +1 | `η` = 0 (su R-C) |
| **Banda morta**: nessuna azione dentro `[θ-, θ+]` | nessuno | B | tutte | +0 | è la zona di attesa di R-A (Step 3) |
| **Attraversamento contro livello** (R-B) | `s_{t-1}` | B | S1 sì; S5 una classe | +0 | non contiene R-A (Step 3); misurato: 15 acquisti «da soli» su G1, quindi dipende ancora dall'ordine pendente |
| **Conferma su `m` barre** (R-E) | `m` punteggi | B | S1 sì | +0 / +1 intero | `m` = 1 |
| **Saturazione** `tanh`: comprime il punteggio | nessuno | - | S1: decisioni identiche per ogni funzione crescente; conta solo nella quota | +0 | è una no-op sulle decisioni; in quota `tanh((s - θ+)/σ)` con `σ` in semi-ampiezze conserva S1 `[ipotesi]` |
| **Probabilistica / softmax** | seme | B con seme | S1 sì se `T` in semi-ampiezze; parità E6 solo con lo stesso generatore | +1 (`T`) | solo al limite `T` → 0 (Alt. 6): **non** esatta |
| **Quota fissa** (oggi) | nessuno | B | S6 se gene | +0 / +1 | - |
| **Quota proporzionale al segnale** `q_t = clip(q0 + κ(s - θ+))` | nessuno | B+ (Alt. 2) | S1 sì se `κ` per semi-ampiezza | +1 … +3 | `κ` = 0 **saltando** il termine (`0 · NaN`) |
| **Volatilità obiettivo** `q_t = min(q_max, q0 σ*/σ_t)`: si investe meno quando l'agitazione è alta [X9, X10] | indicatore fuori dalla somma | B+ | S4 per l'ingresso di volatilità; S1 sì | +1 (`τ_σ`) +1 (`σ*`) | `σ*` = ∞ con `min` a `q_max = q0`, o termine saltato |
| **Piramide** (aggiungere solo dopo un rialzo di `x` dal prezzo dell'ultimo ingresso; limite di unità) `[fonte da verificare: regole Turtle]` | prezzo d'ingresso | B (legge le posizioni) | S1 sì (`x` in prezzo) | +1 / +2 | `x` = 0 e limite ∞ |
| **Stop fisso** (oggi) | - | B | S6 | +0 / +1 | SL = 1 (prezzo 0, mai raggiunto con `low > 0`) |
| **Stop mobile** (sul massimo dall'ingresso) | posizioni | B+ | S6 | +1 (`α`) | `α` = 0 |
| **Stop in multipli di ATR / chandelier** (massimo dall'ingresso meno 3 ATR [X11]) | ATR fuori dalla somma | B+ | S4 per l'ATR (R4-3) | +2 (`τ_ATR`, moltiplicatore) | moltiplicatore = ∞ |
| **Uscita a tempo** (durata massima `T`; `maxDays` in `trader_v2.js`, predefinito 30, riga 376) | età delle posizioni | B solo come «vendi tutto se la più vecchia ha `T` barre»; E per una sola posizione | nessuna | +1 intero | `T` = ∞ esatto |
| **Pausa / periodo minimo** (R-P, Alt. 4) | contatore | B | S1 sì | +1 intero | `k` = 0 |
| **Annullamento dell'ordine pendente** | `positionState` | B+ | nessuna | +0 (interruttore) | spento |
| **Vendita parziale** | posizioni | E | S6 | +1 | `f` = 1 |
| **Ordine minimo** (Alt. 5) | capitale libero | B+ | nessuna | +0 costante | `C_min` = 0 |

**Numeri utili `[esplorativo]` per stop e uscite:**
- Lo **stop loss 50 %** delle costanti FSM **non scatta mai su ENI** (0 chiusure per stop con G1; il minimo più basso è 0,743 volte l'apertura precedente): con quelle costanti lo stop è già spento di fatto sulla serie ENI; il take profit 5,8 % vale **3,1 ATR(14)** alla mediana.
- ATR(14)/chiusura su ENI: p5 1,25 %, mediana 1,85 %, p95 3,63 %; **true range mai nullo** (risponde per ENI al `[da verificare]` dello Step 3 sul divisore).
- Durata delle posizioni chiuse con R-A (G1 + 100 casuali): costanti FSM mediana **3 barre**, p90 12, massimo 289; stop spenti mediana 5, p90 25, massimo 454. Un'uscita a tempo con `T` = 30 (il predefinito di `trader_v2.js`) toccherebbe poche posizioni con le costanti FSM `[esplorativo; la quota oltre 30 non è stata contata]`.
- Struttura del punteggio di G1: 175 entrate nella zona alta, **84 rientri entro 5 barre** dall'uscita precedente, serie sopra `θ+` lunga 2,08 barre in media: le oscillazioni attorno alla soglia che isteresi, conferma e pausa toccano sono frequenti.

### Sfida alla raccomandazione dell'Architect (Approccio A)

1. **Assunzione: «R-A è l'unico con parità E6 immediata».** E6 confronta Consilium e SwarmTrader con la **stessa** regola: qualunque regola deterministica che legge solo il `Trader` (identico nei bit, Step 3) ha la stessa parità. R-C legge `broker.portfolio.positions.length`, identico nei due sistemi. Ciò che R-A ha in più è la stessa semantica del genoma FSM, che serve al confronto *tra genomi* (E4), non alla parità.
2. **Assunzione: «l'accumulo è la semantica di oggi da conservare».** Con la quota FSM l'accumulo è fatto di acquisti «polvere» sotto la commissione minima (84 su 190 su G1 `[esplorativo]`) più acquisti eseguiti da un ordine pendente (8): non è un secondo investimento. Con quote piccole l'accumulo è vero (34 posizioni) e ogni acquisto paga la commissione minima. La scelta tra R-A e R-C è quindi anche una scelta sulla quota (con Q2 di R3 costanti provvisorie) e conviene porle insieme.
3. **Assunzione: «livello evoluto = `Trader` nuovo».** Tre estensioni su cinque (quota per ordine, stop mobile, annullamento) stanno in un adattatore sui campi del `Trader` vendorizzato, con contenimento esatto misurato `[esplorativo]` (Alt. 2). Il `Trader` nuovo serve solo a vendita parziale e uscita a tempo per posizione.
4. **Assunzione: «uguaglianza nei bit della traccia» (AC-03 b).** `Position.id` vale `pos_${Date.now()}_${contatore globale}` (`portfolio.js` 22): due corse identiche danno id diversi (misurato). La traccia confrontata deve **escludere** `id` (e l'ora del sistema in genere), altrimenti il contenimento fallisce sempre; vale anche per il ricalcolo indipendente di AC-10.
5. **Assunzione: «R-B non legge stato».** Non legge la posizione, ma con la quota FSM ha 15 acquisti eseguiti da un ordine pendente su G1, più di R-A: dipende comunque dalla semantica di `BUYING` del `Trader`.

**Che cosa emerge togliendo le cinque assunzioni** (materiale per il Critic, non una proposta): livello base R-C con `N` costante e quota piena, oppure R-A con il filtro dell'ordine minimo; livello evoluto in due strati, adattatore (quota per ordine, stop mobile, annullamento, ordine minimo, pausa) e `Trader` nuovo (vendita parziale, uscita a tempo per posizione, esposizione obiettivo in un ciclo futuro); traccia senza `id`.

### Parte 3 — Fonti

**Lette il 2026-12-20** (testo estratto dal PDF):
- [X1] F. Allen, R. Karjalainen, *Using genetic algorithms to find technical trading rules*, Journal of Financial Economics 51, 245-271, 1999. PDF: https://www.cs.montana.edu/courses/spring2007/536/materials/Lopez/genetic.pdf — automa «in/out» (sez. 2: segnale ripetuto nello stesso stato ignorato), costi di una sola via 0,25 % (prove con 0,1 % e 0,5 %; 18 contro 1,4 operazioni all'anno con costi bassi e alti). Supporta l'Alt. 1.
- [X2] J. Moody, M. Saffell, *Reinforcement Learning for Trading*, NIPS 11, 917-923, 1998. PDF: https://papers.nips.cc/paper_files/paper/1998/file/4e6cd95227cb0c280e99a195be5f6615-Paper.pdf — posizioni in {-1, 0, 1}, decisione `F_t = F(θ; F_{t-1}, I_t)`, trader ricorrente necessario con costi di transazione. Supporta l'Alt. 1 e la lettura di `n_t`. La versione del 2001 (IEEE TNN 12(4), 875-889) **non** è stata letta (PDF 403); l'uso di `tanh` per la posizione è `[fonte da verificare]`.

**Solo abstract o scheda** (contenuti limitati a quanto riportato):
- [X3] M. H. A. Davis, A. R. Norman, *Portfolio Selection with Transaction Costs*, Mathematics of Operations Research 15(4), 676-713, 1990 (regione di non scambio; da citazioni, es. https://arxiv.org/pdf/1005.5105). Alt. 3.
- [X4] N. Gârleanu, L. H. Pedersen, *Dynamic Trading with Predictable Returns and Transaction Costs*, Journal of Finance 68(6), 2309-2340, 2013: https://www.nber.org/papers/w15205 (muoversi solo in parte verso il portafoglio obiettivo). Alt. 3.
- [X5] E. Bonabeau, G. Theraulaz, J.-L. Deneubourg, *Quantitative study of the fixed threshold model for the regulation of division of labour in insect societies*, Proc. R. Soc. B 263, 1565-1569, 1996 (scheda: https://www.santafe.edu/research/results/working-papers/fixed-response-thresholds-and-the-regulation-of-di); formula `s²/(s² + θ²)` e rinforzo della soglia da G. Theraulaz, E. Bonabeau, J.-L. Deneubourg, *Response threshold reinforcements and division of labour in insect societies*, Proc. R. Soc. B, 1998 (estratto di ricerca; `[fonte da verificare]` per l'esponente). Alt. 4, Alt. 6.
- [X6] E. M. Ozbudak et al., *Multistability in the lactose utilization network of Escherichia coli*, Nature 427, 737-740, 2004, DOI 10.1038/nature02298 (abstract). Alt. 4.
- [X7] A. Dixit, *Entry and Exit Decisions under Uncertainty*, Journal of Political Economy 97(3), 620-638, 1989: https://econpapers.repec.org/RePEc:ucp:jpolec:v:97:y:1989:i:3:p:620-38 (scheda: due soglie di attivazione, banda d'inazione, isteresi). Alt. 5.
- [X8] O. H. Schmitt, *A thermionic trigger*, Journal of Scientific Instruments 15(5), 156-158, 1938, DOI 10.1088/0950-7671/15/5/302 (solo record del DOI). Isteresi in Parte 2.
- [X9] A. Moreira, T. Muir, *Volatility-Managed Portfolios*, Journal of Finance 72(4), 1611-1644, 2017: https://www.nber.org/papers/w22208 (abstract: esposizione scalata con l'inverso della varianza recente; risultato contestato da lavori successivi, citati solo in estratto). Parte 2.
- [X10] T. J. Moskowitz, Y. H. Ooi, L. H. Pedersen, *Time Series Momentum*, Journal of Financial Economics 104(2), 2012: https://papers.ssrn.com/abstract=2089463 (scheda; la volatilità obiettivo del 40 % è riportata da un documento AQR secondario, `[fonte da verificare]`). Parte 2.
- [X11] *Chandelier Exit*, StockCharts ChartSchool: https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/chandelier-exit (pagina di divulgazione, solo per la definizione: massimo dall'ingresso meno 3 ATR, attribuita a C. LeBeau). Parte 2.
- K. M. Kaminski, A. W. Lo, *When do stop-loss rules stop losses?*, Journal of Financial Markets 18, 234-254, 2014, DOI 10.1016/j.finmar.2013.07.001, https://dspace.mit.edu/handle/1721.1/114876 (abstract: con passeggiata aleatoria lo stop non aumenta il rendimento atteso; con momento può farlo). Contesto per gli stop; nessuna conclusione per noi.
- W. Brock, J. Lakonishok, B. LeBaron, *Simple Technical Trading Rules and the Stochastic Properties of Stock Returns*, Journal of Finance 47(5), 1731-1764, 1992: https://ideas.repec.org/a/bla/jfinan/v47y1992i5p1731-64.html (scheda). La banda dell'1 % e la regola a durata fissa di 10 giorni sono `[fonte da verificare]` (riportate solo da fonti secondarie).

**Non letti:** regole Turtle (piramide per mezze unità di ATR, limite di unità; copie del PDF solo su siti terzi, non aperte); R. S. Sutton, A. G. Barto, *Reinforcement Learning: An Introduction* (azione softmax); J. W. Wilder, *New Concepts in Technical Trading Systems*, 1978 (ATR). Nessuna fonte è usata come prova che una regola «guadagna di più».

### Parte 4 — Lista ordinata per il Critic

1. **R-C con `N` costante come candidato del livello base** accanto a R-A (Alt. 1; sfida 1-2): stessi 15 geni, legge `n_t`, toglie acquisti «polvere» e da ordine pendente. Da criticare: Q2 di R1, classi di S5, confronto con il genoma FSM.
2. **Adattatore sui campi pubblici come primo strato del livello evoluto** (Alt. 2; sfida 3): contenimento esatto misurato su 82 corse `[esplorativo]`; da criticare la dipendenza da campi interni, `getKey()` con stop mobile, la portabilità in Consilium.
3. **Traccia senza `Position.id`** (sfida 4): non è una scelta, è una correzione da passare al Builder e al verificatore (AC-03 b, AC-10).
4. **Filtro dell'ordine minimo** (Alt. 5): spiega e toglie l'accumulo «polvere» anche con R-A; legge il capitale libero.
5. **Famiglia della soglia che si stanca** (`δ`, `λ`) e **pausa `k`** (Alt. 4): unificano R-A, R-C, R-D; memoria fuori dagli indicatori.
6. **Stop e quota legati all'agitazione** (ATR, chandelier, volatilità obiettivo): al livello evoluto o a R7 con R4-3; lo stop 50 % non scatta mai su ENI.
7. **Uscita a tempo**: nel base solo come «vendi tutto» (legge l'età), per posizione solo nel `Trader` nuovo; durate misurate (mediana 3-5 barre).
8. **Esposizione obiettivo** (Alt. 3): non contiene R-A; per un ciclo futuro.
9. **Regola probabilistica**: da scartare come regola (contenimento solo al limite, parità solo con lo stesso seme); come prova di robustezza a R5/R6 (Alt. 6).
10. **Saturazione `tanh`**: nessun effetto sulle decisioni; conta solo dentro la quota (riga della Parte 2).

### Diversità cognitiva
Lo Step 3 tratta la regola come funzione del punteggio e il `Trader` come vincolo fisso. Questo step ha cambiato domanda tre volte: (a) che cosa **compra davvero** ogni `buy` ripetuto con la quota di oggi (polvere sotto la commissione minima, non un secondo investimento), che sposta la discussione da «accumulare o no» a «quota e regola insieme»; (b) quali estensioni richiedono **davvero** un `Trader` nuovo e quali solo di scrivere campi già visibili; (c) se la decisione debba essere un'azione o un'esposizione. Analogie usate: opzioni reali (banda d'inazione dai costi fissi), trigger di Schmitt, insetti sociali e commutatori bistabili (isteresi da retroazione), periodo refrattario. Rischi dichiarati: i numeri sono `[esplorativo]` su G1 e 100 genomi casuali, nessuno su un genoma evoluto; la stima delle commissioni minime usa la formula del `Broker` senza Tobin; l'adattatore modifica oggetti `Position` (campo di appoggio `_hmax`) e va riscritto pulito se adottato; quattro fonti (Turtle, BLL, softmax, ATR di Wilder) non sono state lette.

### Domande che probabilmente andranno a Luca (non poste ora)
- Un adattatore che scrive `investmentQuota`, `stopLossPrice` e `positionState` del `Trader` vendorizzato conta come «`Trader` così com'è» (livello base o «1,5») o come `Trader` esteso (costi di AC-04)?
- Livello base R-A o R-C con `N` = 1, da scegliere insieme alla quota (con la quota FSM differiscono per gli acquisti «polvere» e da ordine pendente)?
- Il filtro dell'ordine minimo è una correzione dei costi del `Broker` o un'estensione?

**Prossimo step:** Step 5 — CRITIC

## Step 5 — CRITIC: Analyze Weaknesses

**Agent:** claude-opus-5-5 (subagent)
**Letti:** Step 1–4 di questo file (risposte di Luca del 2026-12-20, AC-01 … AC-18, «Spazio delle scelte», approcci A/B/C, Alternative 1-6, Parte 2, Sfida, Parte 4); `software-house-ai/agents/03-critic.md`; `operational-cycle.md` (Step 5, track M); Step 5 del ciclo 012 come modello; memoria `decisions/2026-12-17-genome-encoding-lin7`, `2026-10-18-genome-form-linear-score` (Q2), `2026-10-11-strategy-contract`, `knowledge/consilium-trader-order-timing`, `consilium-holding-semantics`, `eni-flat-bar-and-non-finite-indicators`, `errors/2026-10-18-identity-claims-imprecise`, `2026-11-15-*`; `docs/architecture/genome-encoding.md` capitolo 6 (S1-S6) e 8; cartella di lavoro (`notes/`, `ref/`, `out/` degli Step 3-4).
**Codice riletto oggi (2026-12-20):** `src/vendor/consilium/trader.js` (tutto), `portfolio.js` (tutto), `stockStream.js` (19-34), `src/engine/strategy.js` (tutto), `simulationController.js` (95-148), `fitnessValidator.js` (20-70), `dataTrainer.js` (24-36, 60-70); Consilium `experiment/lb77` a `2ec7237`, sola lettura: `public/src/trader.js` e `portfolio.js` (diff vuoto con i vendorizzati), `trader_v2.js` (674 righe; `maxDays = 30` alla riga 376), `portfolio_v2.js` (289, 298-299). Niente letto sotto `/var/lib/consilium`.
**Script del Critic:** `/home/luca/Workspace/swarmtrader-r4-work/ref/step5-critic.mjs` → `out/step5-critic.txt` (G1 di R3 e 20 genomi casuali, seme 4013; traccia = decisione, stato, capitale in esadecimale, posizioni aperte, posizioni chiuse con ora, motivo e prezzo, `totalTrades`) e `ref/step5-critic-b.mjs` → `out/step5-critic-b.txt`; appunti in `notes/step5-critic.md`. Sono **controlli, non cifre citabili**: il Builder li rifà in `ref/`, lo Scientist in `verify/`.

**Assunzioni**
- Gravità secondo `agents/03-critic.md`. **Nessun rilievo è Critico**: ognuno ha una mitigazione praticabile in questo ciclo. Due sono Alti (A-1, A-2).
- «Contiene il base» = traccia uguale nei bit su ogni genoma valido e ogni serie ammessa dal validatore (definizione dello Step 3, capitolo 9), con la decisione `a_t` dentro la traccia.
- Step 6 (Destroyer) omesso per track (Step 1): i casi limite chiesti (pareggio, non finiti, avvio, oscillazioni, ordine pendente, acquisto fallito, ordini «polvere») sono nella sezione «Casi limite».

### Fatti verificati sul codice che le critiche usano

- **F-code-1. Affermazioni dello Step 3 sul `Trader`: corrette, con le righe giuste.** `buy()`/`sell()` impostano solo lo stato (`trader.js` 399-405); l'ordine si esegue nell'`update` della barra dopo, prima di stop e take profit (430-448). Ogni acquisto riuscito apre una posizione nuova con stop e take profit dall'apertura (`portfolio.js` 13-19, 195-199); quota sul capitale libero (`trader.js` 373). Vendita su segnale: tutte le posizioni a `(O+H+L+C)/4` (`stockStream.js` 32-34, `portfolio.js` 207-242), una sola vittoria o sconfitta (223-226). Stop prima del take profit nello stesso giorno (280-283). Il caso E dello Step 3 è riletto su `out/check-accumulation.txt`: barra 8 take profit sulla posizione da 983 (capitale 10128,96), barra 9 acquisto di 961 azioni con decisione `hold`.
- **F-code-2. Ordine pendente dopo un acquisto fallito: corretto.** `buyOperation` esce con `return` se la quantità è ≤ 0 (`trader.js` 386-387) e lo stato resta `BUYING`; `hold` non lo tocca; solo un acquisto riuscito (`HOPING`, 396) o `sell` (`SELLING`, 404) lo cambiano. Il ramo `IDLE` di `sellOperation` (412-415) non è raggiungibile da `update`, che chiama `sellOperation` solo con posizioni (440-441): dopo un `sell` senza posizioni lo stato resta `SELLING`, innocuo perché solo `BUYING` apre posizioni.
- **F-code-3. Costi del `Broker`: corretti.** Il costruttore del `Trader` riceve commissione, Tobin e tassa (326-328) ma usa `new Broker()` (335) con 0,19 %, minimo 2,95 €, massimo 19 €, Tobin 0,1 %, 26 % (21-23, 88-93). La commissione minima pesa sotto `2,95 / 0,0019 = 1552,6 €` d'ordine, come dice lo Step 4.
- **F-code-4. `Position.id`: corretto e più largo.** `pos_${Date.now()}_${contatore}` (`portfolio.js` 22) con un contatore **del modulo** (riga 7), che cresce tra corse nello stesso processo; inoltre `_getTimestamp` usa `Date.now()` se `t` non è finito (`trader.js` 31-35), e la chiave del registro delle operazioni cambierebbe a ogni corsa.
- **F-code-5. Consilium `experiment/lb77`:** `trader.js` e `portfolio.js` identici ai vendorizzati (diff vuoto, oggi); `trader_v2.js` 674 righe, `maxDays` predefinito 30 alla riga 376: confermato.
- **F-code-6. `getKey()` con lo stop mobile (ipotesi dello Step 4): innocuo, confermato sul codice.** Le chiavi si calcolano dentro una sola chiamata di `Portfolio.update` dagli stessi oggetti (276-283) e `entryTime` è unico per posizione, perché `update` esegue al più un `buyOperation` per barra.
- **F-code-7. Unità di tempo (fatto nuovo).** In SwarmTrader `t` è in **millisecondi** (`dataTrainer.js` 66, `Date.parse`; `StockData` da stringa ISO, `stockStream.js` 20), mentre `getHoldingPeriodDays` (`portfolio.js` 78-80), `getYearlyPerformance` (`trader.js` 470) e `maxDays` di `portfolio_v2.js` (289, 298-299) dividono per i secondi di un giorno o di un anno. Misurato: 3000 «giorni» da venerdì a lunedì; sul replay di G1 con R-A, 9995,9 «anni» e CAGR -0,0089 % (`out/step5-critic-b.txt`).

### Rilievi

| # | Rilievo ed evidenza | Gravità | Azione richiesta |
|---|---|---|---|
| **A-1** | **R-C come è scritta non contiene R-A.** Step 3 (tabella famiglie: «∞ = R-A»; raccomandazione: «si spengono con `N` = ∞ … rispettano la proprietà di contenimento») ed Explorer (Alt. 1, `step4-explore.mjs` 102-103) vendono solo se `n_t > 0`. R-A vende anche senza posizioni, e quella `sell` porta lo stato a `SELLING` e **annulla l'ordine pendente**. Misurato (`out/step5-critic.txt`, C1): con `N` = ∞, 21 corse su 21 diverse, **18656 decisioni diverse** (costanti FSM) e 18517 (quota 0,10, stop spenti); la prima a G1 barra 1 (`sell`/`SELLING` contro `hold`/`IDLE`). Con R-C' (vendita senza condizione su `n_t`) **0 differenze** (C2). Conseguenza in più: con R-C un acquisto fallito senza posizioni resta pendente per sempre, perché nessuna `sell` è ammessa. | Alto | Il Builder scrive due varianti con nomi diversi: **R-C (automa di Allen e Karjalainen)**, `sell` ignorata senza posizioni, candidata del livello base ma **senza** contenimento di R-A; **R-C'**, `sell` sempre ammessa, estensione del livello evoluto che con `N` = ∞ è R-A esatto. Correggere la tabella famiglie, la raccomandazione dello Step 3, l'Alt. 1 e la Parte 2; rifare i numeri dell'Alt. 1 per entrambe in `ref/`; `check-containment.mjs` include R-C' con `N` = ∞. |
| **A-2** | **L'adattatore (Alt. 2): «0 tracce diverse» è vero per costruzione e la sua classificazione non è chiara.** (a) In `step4-explore.mjs` (205-221) ogni scrittura sta dentro un `if` sul parametro: spento, l'adattatore non esegue nessuna riga, quindi 0 differenze è una tautologia, non una misura. Rifatto con le formule **eseguite** (`κ` = 0 e `α` = 0 calcolati): 0 differenze (C7), ma **0 differenze anche con un `q0` volutamente sbagliato** (0,99617 invece di 0,9961710547935216, su G1): la traccia non vede un valore di spegnimento sbagliato quando `floor` del budget non cambia. (b) L'adattatore scrive campi interni (`investmentQuota`, `Position.stopLossPrice`, `positionState` da `BUYING` a `IDLE`, transizione che l'interfaccia pubblica non offre, più un campo d'appoggio sulle `Position`): il codice vendorizzato resta invariato, ma le esecuzioni non sono più quelle del `Trader` di Consilium. (c) Il risparmio di costi dichiarato (AC-04) è più piccolo: E3 deve avere lo stesso adattatore in Consilium; genomi evoluti con un'estensione accesa restano non confrontabili con il base (evoluzioni separate per livello, se non per `Trader`); la parità di E6 vale solo da spento. | Alto | **Domanda per Luca (Q-L1 sotto).** Nel documento: la prova di contenimento dell'adattatore si fa **a parole** (AC-03 a: da spento non scrive nulla); lo script (AC-03 b) esegue il cammino con le formule e ha un **controllo di potenza**: per ogni estensione un valore di spegnimento volutamente sbagliato deve dare almeno una differenza su almeno una serie, oppure il documento dice che non è rilevabile e perché. Costi di AC-04 riscritti come sopra. |
| **M-1** | **Quota fuori da (0, 1] o non finita nel `Trader` vendorizzato.** `Broker.buy` aggiunge la posizione (`trader.js` 124) **prima** che `buyOperation` controlli il capitale (389-392). Misurato (C4): `q` = 1,5 → posizione da 1172 azioni, capitale **invariato** a 10000, stato `BUYING`, quindi un'altra posizione gratuita a ogni barra; `q` = `NaN` → quantità `NaN`, capitale `NaN`; `q` = 1 corretto (781 azioni, 5,54 € avanzati). Riguarda quota gene, quota legata al segnale e volatilità obiettivo (`σ_t` non finito durante l'avvio → `min(q_max, NaN)` = `NaN`). | Medio | Vincolo V5 `0 < q ≤ 1` e finito per ogni quota scritta, anche per `q_t` calcolata (con `q_max ≤ 1` e controllo di finitezza prima di scrivere; altrimenti termine saltato); `check-domain.mjs` lo verifica (AC-09); il documento cita le righe 124 e 389-392 nel capitolo 2. |
| **M-2** | **«Lo stop loss 50 % non scatta mai su ENI» (Step 4) usa la statistica sbagliata.** Il rapporto di una barra `low_t / open_(t-1)` = 0,743 non dice nulla di uno stop misurato dall'apertura d'**ingresso**. Rifatto (C3): min `low_t / open_s` con `s < t` = **0,341** (apertura 2018-05-10 16,79, minimo 2020-10-29 5,726); da **864** barre d'ingresso uno stop al 50 % sarebbe raggiunto più avanti se la posizione restasse aperta. Le 0 chiusure per stop di G1 vengono dalle durate brevi (mediana 3 barre), non dalla serie. | Medio | Riformulare: «0 chiusure per stop con G1 e R-A sulle costanti FSM»; non dire che lo stop è «spento di fatto»; per la fase con stop disattivati (Q2 di R3) usare `SL` = 1. |
| **M-3** | **Unità di tempo (F-code-7) e uscita a tempo.** L'Explorer propone `maxDays` di `trader_v2.js` come precedente e la Parte 2 parla di `T` «in barre»: `maxDays` è in giorni di calendario e con `t` in millisecondi scadrebbe dopo 30·86400 ms (circa 43 minuti), cioè alla barra dopo. Fuori perimetro di R4 ma rilevante: `getYearlyPerformance` (la `getCAGR` della strategia, `strategy.js` 62-64) usa lo stesso divisore; per un periodo fisso è una funzione crescente del rendimento totale, quindi non cambia l'ordine dei genomi su una stessa serie, ma i valori e medie o deviazioni tra periodi diversi sì. | Medio | Uscita a tempo definita in **barre** (indice della barra d'ingresso), mai con `getHoldingPeriodDays` o `maxDays`; il documento lo dice nel capitolo 9. Il fatto sulla CAGR va passato a R5 (#9) e segnalato a Luca dal Coordinator (nessuna modifica al codice vendorizzato in questo ciclo). |
| **M-4** | **Q2 di R1 è più stretta di come la usano gli Step 3-4.** La decisione dice anche «no free recurrent state» (`decisions/2026-10-18-genome-form-linear-score`). Non solo R-C, R-D e l'Alt. 5 (stato del `Trader`) ma anche R-B (`s_{t-1}`), R-E (contatori), R-P («memoria solo delle proprie decisioni», presentata dall'Explorer come più leggera) e la «fatica» dell'Alt. 4 sono memoria fuori dagli indicatori. Alla lettera, nel livello base solo R-A è compatibile senza condizioni. | Medio | Colonna «compatibile con Q2 di R1 alla lettera» nella tabella delle famiglie e nella Parte 2; una sola domanda AC-05 che copra stato del `Trader` **e** memoria della strategia (Q-L2). Dire se un contatore di barre per l'avvio (W2, W3) conta come memoria (proposta: no, è l'indice del tempo). |
| **M-5** | **Alt. 4 («soglia che si stanca»): due equivalenze non valgono.** «`λ` = 1 e `e` = numero di posizioni è R-D»: con la definizione data (`e` sale di 1 a ogni acquisto eseguito e decade di `λ`) con `λ` = 1 `e` conta gli acquisti **cumulati**, non scende quando una posizione si chiude, quindi non è `n_t`. «`δ` grande è R-C `N` = 1»: solo al limite, e con la vendita invariata è R-C', non R-C (A-1). Resta esatto solo `δ` = 0 → R-A. | Medio | Tenere solo `δ` = 0 come spegnimento esatto; definire `e_t` per esteso (che cosa lo fa scendere) o togliere le due equivalenze (`errors/2026-10-18-identity-claims-imprecise`). |
| **M-6** | **«R-C `N` = 1 toglie esattamente gli acquisti polvere e quelli da ordine pendente» (Alt. 1) è un confronto di conteggi, non di insiemi.** R-A ha 190 acquisti, di cui 84 sotto la commissione minima e 8 «da soli»: 190 − 84 − 8 = 98, R-C ne ha 103. Con quota 0,10 **tutti** i 64 acquisti di R-C sono sotto la commissione minima (`out/step4-explore.txt`): la «polvere» è un effetto della quota, non della regola. | Medio | Riformulare come conteggi con la quota dichiarata; se il documento vuole «esattamente», confrontare gli insiemi di barre in `ref/`. |
| **M-7** | **La traccia dello Step 4 è più povera della definizione dello Step 3.** `snapshot` (`step4-explore.mjs` 147-152) non contiene la decisione `a_t`, prezzi e motivi delle chiusure, statistiche né registro delle operazioni; con questa traccia l'errore A-1 non sarebbe stato visto sulle decisioni con `n_t` = 0 e stato già `SELLING`. | Medio | `check-containment.mjs` confronta: `a_t`, stato, capitale e prezzi in esadecimale, posizioni aperte, chiuse (ora, motivo, prezzo), `statistics`, registro delle operazioni; esclude solo `Position.id` e i valori presi da `Date.now()` (F-code-4); più il controllo di potenza di A-2. |
| **B-1** | **Non finiti: la frase dello Step 3 vale solo per `NaN`.** «oggi lo sarebbe [hold] per caso, perché ogni confronto con `NaN` è falso»: con R-A `+Infinity` dà `buy` e `-Infinity` dà `sell` (C5). Con la regola di salto del catalogo gli ingressi sono finiti (R3, capitolo 6), quindi è raro, non impossibile per costruzione della regola. | Basso | Regola scritta con `Number.isFinite(s_t)` → altrimenti `hold`; per R-B un `s_{t-1}` non finito non attraversa. |
| **B-2** | **Saturazione:** «stesse decisioni di R-A per ogni `f` strettamente crescente» è falso in binary64: 15 casi con `s > θ+` e `tanh(s) == tanh(θ+)` entro 64 ulp (per esempio `θ+` = 2, `s` = 2.0000000000000004; C6). Inoltre il criterio d'omogeneità dello Step 3 dice che `tanh(s)` sul punteggio grezzo **rompe** S1, la tabella dice che non cambia le decisioni: le due frasi si contraddicono (vale la seconda solo in aritmetica esatta). | Basso | «Stesse decisioni in aritmetica esatta; in virgola mobile possono nascere pareggi»; la saturazione conta (e rompe S1 se non scalata) solo dentro la quota. |
| **B-3** | Step 3, R-E: «ritarda, non riduce l'accumulo» è smentita dai numeri dello Step 4 (quota 0,10: 16 posizioni al massimo contro 34; costanti FSM: 503 barre con più di una posizione contro 831). | Basso | Riformulare con i numeri rifatti in `ref/`. |
| **B-4** | **`TP` = `Infinity` non sopravvive a JSON**: `toJSON` lo scrive `null`, `Position.fromJSON` lo rilegge `null` e `max >= null` è vero: take profit immediato (D4 in `out/step5-critic-b.txt`). Lo Step 3 lo aveva come `[da verificare]` solo per il registro. | Basso | Il documento dice che «`TP` assente = `Infinity`» vale finché il `Trader` non passa da JSON; E3 verifica se Consilium serializza i `Trader` durante l'evoluzione. |
| **B-5** | **Dati inventati e determinismo:** l'argomento «`SL` = 1 non scatta mai» richiede `low > 0` (`dataTrainer.js` 34); il registro delle operazioni richiede `t` finito (F-code-4). | Basso | I dataset di `dataset/` passano lo stesso controllo di `validateSnapshot` e hanno `t` finito; `make-fictitious.mjs` lo verifica. |
| **B-6** | **Stop mobile e validatore:** `fitnessValidator.js` controlla lo stop solo come `low <= prezzo`, quindi una chiusura a un prezzo sopra il massimo della barra (salto verso il basso dopo uno stop alzato) passerebbe. Misurato su G1 (`α` = 1, `SL` 0,1): 74 chiusure, **0** sopra l'apertura o il massimo (D1): rischio dichiarato, non osservato. | Basso | Una riga nel capitolo 9 tra i limiti dello stop mobile (stop «ottimista» della memoria `consilium-trader-order-timing`, più frequente con stop alti). |
| **B-7** | **Sfida 1 dell'Explorer (parità E6 uguale per ogni regola deterministica):** vera, ma con R-A le decisioni sono funzione dei soli punteggi e si possono confrontare separatamente dalle esecuzioni (E6, AC-10); con R-C e R-D una differenza d'esecuzione si propaga alle decisioni. | Basso | Un criterio «Per scegliere» nella domanda sulla regola base. |
| **B-8** | **Statistiche diverse per regola:** una vendita su segnale conta una vittoria o sconfitta per tutte le posizioni (`portfolio.js` 223-226), stop e take profit una per posizione (313-315): il tasso di successo di R-A (accumula) e di R-C non è confrontabile. | Basso | Nota per R5 nel capitolo 10. |
| **B-9** | **Ordine di calcolo delle soglie nuove** (`θ+ + δ n_t`, `b - 1 + η`): in virgola mobile `(b + 1) + δ n` e `b + (1 + δ n)` possono differire nell'ultimo bit e cambiare un pareggio, come l'ordine della somma per S2. | Basso | L'ordine fa parte della versione del decodificatore; il documento lo scrive per ogni estensione. |
| **B-10** | `out/check-accumulation.txt`: l'intestazione del caso D («buy, buy, then hold x6») non corrisponde alla tabella (4 `buy`, 4 `hold`) né al testo dello Step 3. | Basso | Correggere quando lo script si rifà allo Step 7. |

### Controlli richiesti dal compito

- **Riduzione esatta di ogni estensione al base.** Esatte con le condizioni scritte: R-D `δ` = 0; R-E `m` = 1; R-P `k` = 0 (con «barre dall'ultimo acquisto ≥ `k`» definito per `k` = 0); quota legata al segnale `κ` = 0 con termine saltato e `q0` uguale nei bit alla quota costante (A-2: lo script da solo non lo vede); stop mobile `α` = 0; uscita a tempo `T` = ∞ in barre (M-3); annullamento spento; ordine minimo `C_min` = 0; vendita parziale `f` = 1. **Non esatte:** R-C con `N` = ∞ (A-1; esatta R-C'), soglia che si stanca con `δ` grande (M-5), regola probabilistica (solo al limite, come dice l'Explorer), esposizione obiettivo (non contiene R-A, come dice l'Explorer).
- **Simmetrie e geni.** 15 geni (7 pesi, `b`, `τ1`, `ρ`, `τ3 … τ7`) corretto. S1: conservata da ogni parametro in semi-ampiezze o che non si confronta con `s` (R-B … R-E, R-P, `δ`, `η`, `κ` per semi-ampiezza): corretto; eccezione B-2. S2-S3: nessuna regola le tocca, salvo un divisore su una sola distanza (Step 3, capitolo 7): corretto. S4: rotta per un ingresso usato fuori dalla somma; W3 la conserva solo ignorando i pesi nulli: corretto. S5 cambia classe con R-B (una), R-C (compra una volta e tiene con `b` < -1): corretto. S6: corretto. Conteggi di geni dello Step 3 e della Parte 2 coerenti (16 con `N` o `δ` gene, 15 + 2 con `δ` e `λ`).
- **R-C e Q2 di R1 (AC-05).** Confermato: R-C legge `n_t` dal `Trader` e contrasta con «no portfolio state supplied by the engine»; il contrasto è più largo (M-4).
- **Nessuna riapertura di Q1-Q11 di R3**, con un'eccezione da dichiarare: **R-F** (soglia unica) richiede una zona d'attesa nulla che `b ± 1` non rappresenta, cioè contraddice Q5 (a); il documento la dichiara come conseguenza da decidere o la esclude. I geni interi (`N`, `m`, `k`, `L`) non riaprono Q9-Q10 ma richiedono operatori non coperti (rischio 5 dello Step 3, a E3). La quota come gene è ammessa da Q2 di R3 (costanti provvisorie fino a R4/R5).

### Casi limite (al posto del Destroyer)

1. **Punteggio esattamente su una soglia:** `hold` con `>`/`<` stretti (R3, pareggi esatti); per R-B la barra precedente uguale alla soglia conta «sotto»; le soglie con termini nuovi hanno un ordine di calcolo da fissare (B-9).
2. **Non finiti durante l'avvio:** `NaN` → `hold` per caso, `±Infinity` → `buy`/`sell` (B-1); quota calcolata da un indicatore non finito → capitale `NaN` (M-1).
3. **Oscillazione giorno per giorno:** con R-A un punteggio che entra ed esce dalla zona alta apre una posizione per ogni barra sopra `θ+` (84 rientri entro 5 barre per G1, Step 4); `sell` a `t` e `buy` a `t+1` danno vendita alla media di `t+1` e acquisto all'apertura di `t+2`, con due commissioni (minime se l'ordine è sotto 1552,6 €).
4. **Ordine pendente:** si esegue «da solo» dopo `hold` (F-code-2, caso E); con R-C (non R-C') non si può più annullare senza posizioni (A-1); con R-C `N` > 1 il limite `n ≤ N` regge comunque, perché il pendente nasce con `n` < `N` e le posizioni nel frattempo possono solo diminuire.
5. **Acquisto fallito:** quantità 0 → `BUYING` resta (F-code-2); quota > 1 → posizione gratuita ripetuta (M-1).
6. **Ordini «polvere»:** sotto 1552,6 € la commissione minima supera lo 0,19 %; sono un effetto della quota più che della regola (M-6); la vendita su segnale paga una sola commissione per tutte le posizioni (`trader.js` 165), stop e take profit una sola per tutte le chiusure automatiche della barra (215).

### Verdetto sulla lista dell'Explorer (Parte 4)

1. **R-C con `N` costante come candidato base:** accettabile come opzione per Luca, **solo** con A-1 (R-C di Allen e Karjalainen non contiene R-A; R-C' sì) e M-4, M-6.
2. **Adattatore:** accettabile come tecnica del livello evoluto; come «`Trader` così com'è» solo se Luca lo dice (Q-L1); prova a parole e controllo di potenza (A-2).
3. **Traccia senza `Position.id`:** accettata, estesa a contatore del modulo e `Date.now()` del registro (F-code-4, M-7).
4. **Filtro dell'ordine minimo:** accettabile nel livello evoluto (`C_min` = 0 esatto); legge il capitale (M-4).
5. **Soglia che si stanca e pausa:** accettabili con il solo spegnimento esatto `δ` = 0, `k` = 0 (M-5).
6. **Stop e quota legati all'agitazione:** al livello evoluto o a R7 con R4-3; vincolo di finitezza della quota (M-1).
7. **Uscita a tempo:** in barre, non con `maxDays` (M-3).
8. **Esposizione obiettivo:** d'accordo, ciclo futuro.
9. **Regola probabilistica:** d'accordo, scartata come regola.
10. **Saturazione:** d'accordo, con la precisazione B-2.

**Classifica per rischio (dal più alto al più basso):** regola probabilistica; esposizione obiettivo; R-F (riapre Q5); adattatore presentato come livello base senza risposta di Luca (A-2); soglia che si stanca con le equivalenze scritte (M-5); R-C come scritta presentata come estensione che contiene R-A (A-1); R-B, R-E, R-P nel livello base (Q2, M-4; R-B non contiene R-A); R-C di Allen e Karjalainen come base alternativo, dichiarato (A-1, M-4); R-C', R-D, filtro dell'ordine minimo come estensioni del livello evoluto; **Approccio A (R-A) come livello base**, rischio più basso: nessuno stato, 15 geni, contenimento banale, parità E6 scomponibile (B-7).

**Inaccettabili così come scritti:** l'affermazione «R-C con `N` = ∞ = R-A» e «si spengono con `N` = ∞» (A-1); «contenimento esatto misurato» per l'adattatore come prova (A-2); «lo stop 50 % non scatta mai su ENI» (M-2); le equivalenze dell'Alt. 4 (M-5); `maxDays` come uscita a tempo (M-3). **Accettabili con mitigazioni:** Approccio A come proposta del livello base; R-C (A&K) come alternativa con la sua domanda; R-C', R-D, R-E, R-P, quota legata al segnale, stop mobile, annullamento, ordine minimo, uscita a tempo in barre, vendita parziale come estensioni, con le azioni sopra.

### Domande per Luca

- **Q-L1 — L'adattatore conta come «`Trader` così com'è»?** Un componente della strategia che, senza cambiare il codice vendorizzato, scrive `investmentQuota`, lo stop delle posizioni aperte e lo stato `BUYING` → `IDLE` del `Trader`. (a) Sì: le tre estensioni stanno nel livello base o in un livello «1,5», con la parità E6 da verificare anche con le estensioni accese (stesso adattatore in Consilium). (b) No: è un modo di realizzare il `Trader` esteso; valgono tutti i costi di AC-04 (evoluzioni separate per livello, parità E6 solo da spento, tipo di `Trader` nella versione del decodificatore). **Proposta del Critic:** (b), perché la risposta 2 del 2026-12-20 lega il livello base al comportamento del `Trader` di oggi, e da accese le esecuzioni non sono più quelle del `Trader` di Consilium. Si può porre ora o portarla nel documento come domanda (AC-11).
- **Q-L2 (per il documento, AC-05/AC-11):** la memoria della strategia (punteggio precedente, contatori) conta come «stato ricorrente libero» escluso da Q2 di R1, come lo stato del `Trader`? (M-4)
- **Segnalazione, non domanda:** la CAGR calcolata dal `Trader` vendorizzato con `t` in millisecondi (F-code-7, M-3) è fuori perimetro di R4; va a R5 (#9). Se aprire un'issue lo decide Luca.

### Raccomandazione operativa per lo Step 7 (BUILDER)

- **Prima di scrivere:** rifare in `ref/` (non copiare da qui) C1-C2 (R-C contro R-C'), C3, C4 e il controllo di potenza di A-2; `check-containment.mjs` con la traccia di M-7; numeri dell'Alt. 1 per R-C e R-C' con la quota dichiarata (M-6).
- **Nel documento:** capitolo 2 con F-code-1 … F-code-7 (anche righe 124 e 389-392, unità di tempo); capitolo 3 con R-C/R-C' distinti, colonna Q2 alla lettera, B-1, B-2, B-3; capitolo 5 con V5 finito e `q ≤ 1` (M-1), `TP` assente con B-4; capitolo 9 con le sole riduzioni esatte elencate sopra, uscita a tempo in barre, B-6, B-9; capitolo 10 con B-8 e il fatto della CAGR per R5; capitolo 12 con ciò che resta da accertare (serializzazione in Consilium, B-4); domande Q-L1 (se Luca non risponde prima) e Q-L2.

### Controllo UX standing

Il ciclo produce un documento, senza campi né passi di flusso (Step 2 e 3): Q3 e Q5 di `ux-coherence.md` non si applicano all'interfaccia. Lo spirito di Q5 («input sbagliato, output silenziosamente sbagliato») ricompare in M-1 (quota > 1 o `NaN` accettata dal `Trader` senza errore) e in B-4 (`TP` = `Infinity` che diventa take profit immediato dopo JSON): portati come vincoli di dominio, non come rilievi UX.

### Nota di diversità cognitiva

Gli Step 3-4 hanno ragionato sulle regole come funzioni del punteggio e hanno misurato conteggi. Questo step ha cambiato **oggetto**: ha confrontato **tracce complete** invece di conteggi (trovando A-1, che i conteggi non mostrano), ha chiesto se un test può fallire (A-2: no, per costruzione), ha cercato le statistiche giuste per un'affermazione (M-2) e le unità dei campi usati (M-3, fatto nuovo sul codice vendorizzato).

**Confidence:** Medium-High — fatti sul codice riletti oggi con le righe; A-1, M-1, M-2, B-1, B-2, B-4 misurati con script; restano non verificati: se Consilium serializza i `Trader` (B-4), l'effetto della CAGR in millisecondi su Consilium (M-3, solo letto in `portfolio_v2.js` e nei dati generati di `index.js`), la frequenza reale di stop sopra il massimo con stop mobile su genomi diversi da G1 (B-6).

**Step 6 (DESTROYER) omesso per track** (Step 1): i casi limite sono nella sezione «Casi limite» qui sopra.

**Prossimo step:** Step 7 — BUILDER

### Risposte dell'operatore alle domande dello Step 5 (2026-12-20)

Poste dal Coordinator prima dello Step 7 perché cambiano la struttura del livello base (lezione del ciclo 012, proposta P1).

- **Q-L1 — adattatore: `Trader` esteso.** Un componente della strategia che scrive campi pubblici del `Trader` vendorizzato (quota, stop delle posizioni aperte, stato per annullare un acquisto in attesa) **non** conta come «`Trader` così com'è»: è un modo di realizzare il livello evoluto, con tutti i costi di AC-04.
- **Q-L2 — stato della strategia: ammesso solo nel livello evoluto.** Il **livello base resta senza stato** (regola di oggi, coerente con Q2 di R1: memoria solo negli indicatori, nessuno stato di portafoglio fornito dal motore). Il numero di posizioni aperte (R-C', R-C) e la memoria della strategia (punteggio precedente, contatori) sono ammessi **solo nel livello evoluto**, come estensioni che si spengono. Q2 di R1 non cambia per il livello base.
- **CAGR in millisecondi (F-code-7, M-3): nota su R5 (#9).** Nessuna issue nuova; il fatto resta anche nel documento di R4 (capitolo 10) e nella memoria del ciclo.

Vincoli per lo Step 7: proposta del livello base = regola a due soglie di oggi (R-A) sul `Trader` vendorizzato, 15 geni, senza stato; R-C', R-C, adattatore e le altre estensioni nel livello evoluto, ciascuna con il valore che la spegne e una riduzione esatta controllata da uno script che può fallire (A-2).

## Step 7 — BUILDER: Produce a Solution

**Agent:** claude-opus-5-5 (subagent)
**Confidence:** Medium-High — i fatti sul `Trader` sono riletti sul codice con le righe e misurati con il `Trader` vendorizzato; ogni numero del documento è in `out/` e `check-doc.mjs` passa 10/10; il contenimento è misurato con un controllo che può fallire (ogni valore di spegnimento «netto» sbagliato è visto). Non sale a High perché la verifica indipendente in un altro linguaggio (AC-10), le due letture simulate (AC-13) e la build di Pages (AC-17) non sono ancora fatte, e il `Trader` esteso degli script è un modello, non il componente di E2.
**Assunzioni**
- Vincoli applicati: risposte del 2026-12-20 dopo lo Step 1 (più posizioni; livello base sul `Trader` vendorizzato invariato; livello evoluto che lo contiene) e dopo lo Step 5 (Q-L1: l'adattatore è `Trader` esteso; Q-L2: livello base senza stato, posizioni aperte e memoria della strategia solo nel livello evoluto; CAGR a R5). Q-L1 e Q-L2 sono nel documento come decise, con la data, non come domande.
- Proposta del livello base: R-A sul `Trader` vendorizzato, 15 geni, nessuno stato, schema `lin7-a1-v1` invariato, controllo `Number.isFinite(s_t)` (B-1). Con Q-L2 R-A è l'unica famiglia compatibile alla lettera con Q2 di R1 e con Q5 di R3; Luca la conferma con la scelta finale (AC-16).
- Domande nuove numerate Q12-Q16, dopo Q1-Q11 di R3 (invariate); scritte per intero una volta in «In breve», collegate dai capitoli d'origine e dall'elenco del capitolo 13 (AC-11, AC-12).
- Toccati solo i file ammessi dal compito: il documento nuovo e la voce di menu in `_data/docs.yml`. **Non** fatti, perché fuori dai file ammessi in questo step: la riga in `docs/MAP.md` (Step 12) e il collegamento dal capitolo 8 di `genome-encoding.md` che lo Step 3 proponeva.
- Cartella di lavoro: `/home/luca/Workspace/swarmtrader-r4-work/`. Gli script degli Step 3-5 non sono importati né copiati (`grep` di `step5-critic`, `step4-explore`, `check-accumulation`, `fsm-positions` sugli script nuovi: nessun risultato); i loro numeri non sono citati, sono rifatti.

### Questioni non risolte (dichiarate prima del resto)
- **AC-10 verifica indipendente** (Python, da zero, in `verify/`): non fatta, è dello Step 9. Il capitolo 2 è scritto perché il verificatore possa riscrivere il `Trader` da esso.
- **AC-13 letture simulate:** non fatte; `reviews/reader-brief.md` con le soglie va scritto prima della prima lettura.
- **«In breve» a 1826 parole:** sotto il budget di 2000 (AC-12), sopra l'obiettivo di scrittura di 1700; margine di 174 parole per le correzioni dei lettori.
- **Build Jekyll e resa a 390 px:** non provate (Ruby/Jekyll non installati); stesso blocco `<style>` della codifica; NRC-H03 da estendere al nuovo documento dopo il merge (PENDING_HUMAN).
- **Anteprima ArchiMate (AC-18):** da fare prima della PR; nessun impatto architetturale (nessun elemento implementato cambia; il `Trader` esteso non è implementato e non si modella).
- **Serializzazione dei `Trader` in Consilium** (B-4) e **CAGR in Consilium** (M-3): non accertate; passate a E3 e R5 nel capitolo 12.
- **Fonti:** non rilette in questo step; [1] e [2] lette dall'Explorer allo Step 4, le altre solo in abstract, scheda o definizione, [8] non letta (stato scritto nei Riferimenti).

### Prodotto
- `docs/architecture/genome-decision-rule.md` (nuovo, 721 righe; 9859 parole di testo e tabelle; 21 tabelle di dati uguali a `out/`): front matter come la codifica (`title`, `layout: doc`, `last_verified: 2026-12-20`), stesso `<style>` locale, nessun costrutto Liquid, codice ≤ 80 colonne. Struttura: contesto, avvertenza, percorso, segni; **In breve** (problema; cinque fatti sul `Trader`; regola base R-A in equazioni; tabella delle 12 estensioni con valore di spegnimento e geni; esempio G1 su ENI dal punteggio all'ordine; Q-L1, Q-L2 e nota CAGR come già decisi; Q12-Q16 per intero); 1 simboli; 2 `Trader` (ordine in una barra, azione × stato, F-code-1 … F-code-7, Consilium `experiment/lb77`); 3 omogeneità, famiglie con la colonna «Q2 di R1 alla lettera», pareggi, non finiti, saturazione; 4 posizione e memoria; 5 quota, stop, take profit; 6 avvio; 7 ATR e cancelli; 8 livello base in pseudocodice; 9 livello evoluto (traccia, 12 estensioni con equazioni, intervalli, spegnimento, geni, simmetrie; prova a parole; prova con script e controllo di potenza; R-C non contenuta; costi; limiti); 10 R4-1 … R4-5 e 10.2 di R3; 11 esempi (11.1-11.12); 12 non accertato; 13 elenco delle domande; glossario; riferimenti al codice; riferimenti [1]-[9].
- `_data/docs.yml`: voce `genome-decision-rule` sotto `architecture`, dopo `genome-encoding` (3 righe).
- Cartella di lavoro, scritta da zero in questo step:
  - `dataset/make-fictitious.mjs` → `dataset/F1.json` … `F4.json` (definiti prima degli esempi; controllati con `validateSnapshot` del repository e `t` finito; SHA-256 in `out/datasets.md`).
  - `ref/lib.mjs`: lettura ENI dal repository, dataset, punteggi con ingressi e decodificatore di R3 (sola lettura; hash di G1 riprodotto, `29ae884b…0a0d`), motore del **livello base** (R-A sul `Trader` vendorizzato) e motore del **livello evoluto** separato (12 estensioni, `ExtTrader` sottoclasse nuova per la vendita parziale, adattatore con stato per posizione in una `WeakMap`, nessun campo scritto sulle `Position` oltre allo stop); traccia completa senza `Position.id`.
  - `ref/check-containment.mjs` → `out/check-containment.md`; `ref/alt1.mjs` → `out/alt1.md`; `ref/examples.mjs` → `out/examples.md`, `out/examples-params.json`; `ref/check-domain.mjs` → `out/check-domain.md`; `ref/check-symmetry.mjs` → `out/check-symmetry.md`; `ref/facts.mjs` → `out/facts.md`; `ref/fsm-accumulation.mjs` → `out/fsm-accumulation.md`; `ref/fill-tables.mjs` (copia le tabelle di `out/` nel documento); `ref/check-doc.mjs` → `out/check-doc.md`; registro dell'ultima corsa del contenimento in `notes/step7-containment.log`.
- **Fatti nuovi trovati scrivendo gli script:** (1) la traccia deve contenere anche quota, stop loss e take profit del `Trader`: senza, una quota di spegnimento un ulp sotto la costante non si vede (era il caso di A-2); con, si vede (152 corse su 210). (2) Lo stop mobile con `SL` = 1 è inerte (`(1 - 1) · …` = 0): con stop spenti si misura solo con K1. (3) Lo stop ATR con `μ` = ∞ e ATR nullo darebbe `∞ · 0 = NaN` e `Math.max(stop, NaN)` = `NaN`: il candidato entra solo se finito. (4) Con `f` = 0,99 la vendita parziale è uguale a quella totale finché le posizioni sono al più 100 (`⌈0,99 n⌉` = `n`): un controllo sui dati non distingue valori di spegnimento «quasi giusti»; il documento lo dice (9.4). (5) La vendita parziale vendorizzata lascia lo stato `SELLING`, che rivenderebbe a ogni barra: dopo una vendita parziale il `Trader` esteso torna `IDLE`. (6) R-C e R-C' con `N` = 1 hanno gli stessi conteggi su G1 (nessun ordine pendente con una sola posizione ammessa), ma R-C con `N` = ∞ differisce da R-A in 140 corse su 210.

### Risposte ai rilievi del Critic (Step 5)

| Rilievo | Risoluzione |
|---|---|
| A-1 R-C non contiene R-A | **Risolto.** Due varianti con nomi diversi: R-C' (vendita sempre, contiene R-A con `N` = ∞) e l'interruttore «vendita solo con posizioni» (spento = vendita sempre); R-C = R-C' con l'interruttore acceso, dichiarata non contenuta (9.5). Rifatto su tracce complete in `ref/check-containment.mjs`: R-C con `N` = ∞ diversa da R-A in 140 corse su 210 (43915 barre, 35678 decisioni; prima differenza G1/ENI/K1 barra 1); R-C' 0 su 210. Numeri dell'Alt. 1 rifatti per R-C e R-C' (11.11). |
| A-2 adattatore, tautologia e classificazione | **Risolto.** Classificazione: Q-L1 (adattatore = `Trader` esteso), costi di 9.6 riscritti con chi paga (adattatore in Consilium, campi non promessi, evoluzioni separate, parità E6 sul base, hash diversi). Prova a parole (9.3) e script che **calcola** ogni formula da spenta (nessun ramo «se acceso»). Controllo di potenza: 21 valori sbagliati, uno alla volta; 12 «netti» tutti visti; dei 9 «vicini» 3 visti (quota un ulp sotto, `κ` = 1e-12, `α` = 1e-9, perché cambiano un numero della traccia) e 6 non visti, con il motivo per ciascuno (9.4). |
| M-1 quota fuori da (0, 1] | **Risolto.** F-code-5 con le righe 124 e 389-392; tabella del primo acquisto con quota 1; 1,5; NaN; 0 (capitolo 5); vincolo `0 < q ≤ 1` finito per ogni quota scritta, anche calcolata (`q_max ≤ 1`, 9.2); `check-domain.mjs` lo verifica e respinge una quota 1,5. |
| M-2 statistica dello stop al 50 % | **Risolto.** «0 chiusure per stop con G1 e R-A sulle costanti K1» (con 80 per take profit, 109 su segnale); statistica dall'apertura d'ingresso rifatta: minimo 0,3410 (2018-05-10 → 2020-10-29), 863 barre d'ingresso possibili (dalla barra 2) da cui lo stop sarebbe raggiunto; la fase con stop spenti usa `SL` = 1 (Q13 b). |
| M-3 unità di tempo, uscita a tempo | **Risolto.** Uscita a tempo in barre (9.2), mai con `getHoldingPeriodDays` o `maxDays`; F-code-7 rifatto (3000 «giorni» da venerdì a lunedì, 9995,9 «anni»); passato a R5 nel capitolo 10, come deciso da Luca. |
| M-4 Q2 di R1 più stretta | **Risolto.** Colonna «Q2 di R1 alla lettera» nella tabella delle famiglie (3.2); R-B, R-E, pausa e «soglia che si stanca» dichiarate memoria fuori dagli indicatori; Q-L2 registrata come decisa; il contatore di barre dell'avvio dichiarato indice del tempo `[ipotesi dell'autore, da confermare]` in Q14. |
| M-5 equivalenze dell'Alt. 4 | **Risolto.** Tenuto solo `δ` = 0 (R-D) come spegnimento esatto; le altre equivalenze dichiarate non valide e non riprese (3.2). |
| M-6 conteggi, non insiemi | **Risolto.** Conteggi con la quota dichiarata (K1 e K2) e confronto di insiemi (11.11): R-A 190 acquisti, 100 senza «polvere» né eseguiti da soli, R-C con `N` = 1 103, di cui 99 nel secondo insieme: «esattamente» è falso. Con K2 tutti gli acquisti sono sotto 1552,63 €. |
| M-7 traccia povera | **Risolto.** Traccia di 9.1: decisione, stato, capitale, quota, stop loss e take profit del `Trader`, posizioni aperte, chiuse con ora, prezzo, motivo e guadagno netto, registro delle operazioni, statistiche, tutto in esadecimale; escluso solo `Position.id` (e i valori dell'orologio, mai presenti con `t` finito). |
| B-1 non finiti | **Risolto.** `Number.isFinite(s_t)` nella regola; `NaN`, `+∞`, `-∞` con e senza controllo in `out/facts.md` (3.3). |
| B-2 saturazione | **Risolto.** «Stesse decisioni solo in aritmetica esatta», esempio di `tanh` di 2 e 2,0000000000000004 (3.3). |
| B-3 R-E e accumulo | **Risolto.** Con i numeri rifatti: R-E con `m` = 3 arriva a 16 posizioni contro 34 (K2), 503 barre con più di una posizione contro 831 (K1) (11.11). |
| B-4 `TP` = ∞ e JSON | **Mitigato.** Rifatto (take profit `null` che scatta subito); scritto nel capitolo 5 e in Q13 (b); se Consilium serializza i `Trader` lo accerta E3 (capitolo 12). |
| B-5 dataset e determinismo | **Risolto.** `make-fictitious.mjs` usa `validateSnapshot` del repository e controlla `t` finito. |
| B-6 stop mobile e validatore | **Risolto.** Limite in 9.7 (`fitnessValidator.js` 54); mostrato su F3 (11.4): chiusura a 9,8800 sopra il massimo 9,40 già con lo stop fisso. |
| B-7 parità E6 | **Risolto.** Criterio nel capitolo 4 e negli effetti di Q16. |
| B-8 statistiche | **Risolto.** Nota per R5 in 9.7 e nel capitolo 10. |
| B-9 ordine di calcolo | **Risolto.** In 9.2: l'ordine dei calcoli fa parte della versione del decodificatore, con l'esempio `(b + 1) + δ n`. |
| B-10 intestazione del caso D | **Risolto per il documento.** Il documento non cita `out/check-accumulation.txt` (script dell'Architect, lasciato com'è come evidenza dello Step 3); gli esempi sono rifatti in `ref/examples.mjs` (E1, E4). |
| Raccomandazione operativa per lo Step 7 | **Seguita.** C1-C2, C3, C4 e il controllo di potenza rifatti da zero; F-code-1 … F-code-7 nel capitolo 2; capitoli 3, 5, 9, 10, 12 come chiesto; Q-L1 e Q-L2 registrate come decise. |

Rilievi del Destroyer: Step 6 omesso per track (Step 1); i casi limite del Critic sono coperti nei capitoli 2, 3.3, 5, 9 (pareggio, non finiti, oscillazioni in 11.5, ordine pendente in 11.3, acquisto fallito, ordini «polvere»).

### Self-Test Log (obbligatorio)

| Componente | Metodo (da `/home/luca/Workspace/swarmtrader-r4-work/`, salvo dove detto) | Uscita osservata | Esito |
|---|---|---|---|
| dataset inventati | `node dataset/make-fictitious.mjs` | F1 14, F2 12, F3 10, F4 12 barre; «Controlli di validateSnapshot e t finito: PASS» | PASS |
| contenimento e potenza | `node ref/check-containment.mjs` (2 min 30 s) | tutte spente: 0 su 210 corse, 0 barre diverse su 107520; 12 valori «netti» su 12 visti; R-C con `N` = ∞ 140/210, R-C' 0/210; «Esito: PASS» | PASS |
| Alt. 1 rifatta | `node ref/alt1.mjs` | K1: R-A 364 `buy` decisi, 190 eseguiti, 8 da soli, 3 posizioni, 84 sotto 1552,63 €; R-C e R-C' `N` = 1: 103, 0, 1; K2: R-A 34 posizioni, R-E 16; insiemi 190/100/103/103/99 | PASS |
| esempi | `node ref/examples.mjs` | E1-E9 scritti in `out/examples.md`; E4: acquisto da solo alla barra 9 (961 azioni) e take profit nello stesso giorno; E5: `s` = 1,5757, 746 azioni a 13,310 | PASS |
| dominio | `node ref/check-domain.mjs` | 43 casi, 0 fuori dominio, 0 disaccordi con il validatore di R3; 3 casi volutamente sbagliati respinti; «Esito: PASS» | PASS |
| simmetrie | `node ref/check-symmetry.mjs` | S1 0 diverse (R-A, R-D in semi-ampiezze, R-C'), 44602 con `δ` assoluto; S4 0, 7474 con W3 su tutti i `τ`; S5 tre classi; S6 0, 2555 per chi compra; «Esito: PASS» | PASS |
| fatti | `node ref/facts.mjs` | quota 1,5: 1481 azioni, capitale 10000, `BUYING`; NaN: capitale NaN; TP dopo JSON `null`, scatta; G1 K1: 0 stop, 80 take profit, 109 segnale; 0,3410, 863; 3000 giorni, 9995,9 anni; true range minimo 0,0340; hash G1 `29ae884b…0a0d` | PASS |
| genoma FSM | `node ref/fsm-accumulation.mjs` | 2516 barre, 38 posizioni, al massimo 3 insieme, 1326 barre con più di una | PASS |
| documento | `node ref/check-doc.mjs` | 10 PASS: GFM su id noto, 20 collegamenti interni (8 distinti) risolti, «In breve» 1826 parole, nessun Liquid, codice ≤ 80 colonne, 21 tabelle = `out/`, 156 numeri della prosa degli esempi trovati in `out/`, intervalli e check-domain, Q12-Q16 una volta e collegate, Q-L1 e Q-L2 con data, 9 riferimenti citati e definiti | PASS |
| Liquid (repository) | `grep -nE '\{\{|\{%' docs/architecture/genome-decision-rule.md` | 0 righe | PASS |
| voce di menu | `python3 -c "import yaml…"` su `_data/docs.yml` | architecture = …, genome-encoding, genome-decision-rule | PASS |
| Consilium `experiment/lb77` | `git show experiment/lb77:public/src/{trader,portfolio,stats,stockStream}.js` contro i vendorizzati (in `/home/luca/Workspace/consilium`, sola lettura) | `2ec7237`; trader, portfolio, stats identici; stockStream diverso solo nel caricamento CSV e in una funzione di date; `trader_v2.js` 674 righe, `maxDays = 30` alla riga 376; `portfolio_v2.js` 288-300 | PASS |
| nessun effetto su codice e modello | `npm test`; `npm run archimate:check` (nel repository) | «# tests 40 / # pass 40 / # fail 0»; «modello "eni-replay" valido (33 elementi, 55 relazioni)» | PASS |
| file toccati | `git status --short` | ` M _data/docs.yml`, `?? docs/architecture/genome-decision-rule.md`, più questo file | PASS |
| indipendenza dagli script precedenti | `grep -l "step5-critic\|step4-explore\|check-accumulation\|fsm-positions"` sugli script nuovi | nessun file (exit 1) | PASS |
| build Jekyll e resa a 390 px | — | SKIPPED: Ruby/Jekyll non installati; rischio: tabelle larghe del capitolo 9 e blocco `<style>`; mitigazione: stesso stile della codifica pubblicata, NRC-H03 dopo il merge | SKIPPED |
| verifica indipendente, letture simulate | — | SKIPPED: Step 9 (AC-10) e Step 8-9 (AC-13); `verify/` e `reviews/` vuote | SKIPPED |

### Domande aperte per Luca (dal documento, «In breve» e capitolo 13)
- **Q12 quota investita:** costante nella versione del decodificatore (proposta, 0,99617 come il genoma FSM) o gene in (0, 1].
- **Q13 stop loss e take profit:** costanti, spenti con `SL` = 1 e `TP` = ∞ (proposta, per la prima evoluzione), o geni.
- **Q14 avvio:** W1 dalla barra 1, W2 da una barra `L` uguale per tutti fissata da R6 (proposta), W3 dal più lungo avvio degli ingressi con peso non nullo.
- **Q15 ATR e cancelli:** fuori da entrambi i livelli, solo nel livello evoluto come stop (proposta), o anche nel livello base come divisore (16 geni); cancelli a R7.
- **Q16 prime estensioni del livello evoluto:** accumulo e ordine pendente (proposta: limite di posizioni, annullamento, ordine minimo), uscite, o quota legata al segnale.
- Conferma della regola base R-A (segue da Q-L2) con la scelta finale (AC-16).

**Prossimo step:** Step 8 — OPTIMIZER

## Step 8 — OPTIMIZER: Improve the Solution

**Agent:** claude-opus-5-5 (subagent)
**Confidence:** Medium-High — nessun numero, proposta, opzione, decisione o risposta registrata è cambiato: l'insieme dei numeri del documento è identico a quello dello Step 7 (confronto con `grep` dei numeri: compaiono solo i nuovi titoli 1.3 e 2.5), le 21 tabelle di dati restano uguali a `out/` e `check-doc.mjs` passa 10/10 senza modifiche allo script. Non sale a High perché la lettura «da Luca» l'ha fatta lo stesso modello che ha scritto le correzioni (AC-13 resta da fare), e la resa a 390 px non è provata in un browser (Jekyll non installato).
**Assunzioni**
- Compito dello step: migliorare il documento senza cambiare numeri, proposte, opzioni, decisioni o risposte; «In breve» verso circa 1700 parole spostando dettaglio fuori; ogni termine finanziario spiegato una volta e glossario completo; Q12-Q16 autosufficienti, senza opzioni che contengano la scelta di un'altra domanda (AC-11); nomi coerenti; tabelle leggibili a 390 px; affermazioni non più larghe di ciò che gli script provano.
- Copia del documento dello Step 7 fuori dal repository: `/home/luca/Workspace/swarmtrader-r4-work/notes/step8-genome-decision-rule.step7.md`.
- Parole contate con `ref/check-doc.mjs` (testo e tabelle, codice escluso).

### Modifiche

| # | Dove | Problema | Correzione |
|---|---|---|---|
| O1 | Apertura | «genoma FSM» usato in «In breve» senza definizione | Una frase nell'apertura (fuori da «In breve»): genoma fisso di Consilium, macchina a stati finiti, termine di confronto; voce di glossario |
| O2 | Capitolo 1 | Sigle R5-R7, E2-E6, S1-S6, V…, L2, W1-W4, F-code-n, G1, F1-F4 usate senza elenco (lezione P18 del ciclo 012) | Nuova **1.3 Sigle** (tabella a 2 colonne); rimando dai «Segni usati» |
| O3 | «In breve», `Trader` | «identici a quelli di Consilium» più largo del controllato | «identici a quelli del branch `experiment/lb77` di Consilium, 2.4» |
| O4 | «In breve», `Trader` | «polvere» usato senza definizione; 34 posizioni ripetute in Q12; fatto sull'FSM con dettagli di script | «polvere» definito in una frase (84 su 190, G1 definito come genoma d'esempio di R3); 34 lasciato solo in Q12; i numeri dell'FSM spostati in una nuova **2.5** (stessi numeri, `out/fsm-accumulation.md`); tassa dello 0,1 % e formula del prezzo medio rimandate a 2.3 e al glossario |
| O5 | «In breve», livello base | «Restano le simmetrie S1-S6 (11.12)»: 11.12 controlla S1, S4, S5, S6, non S2 e S3; «ingressi sempre finiti» più largo della misura | «con le loro condizioni (8)»; la frase sul controllo «finito» tolta da «In breve» (resta nel codice della regola e in 3.3, dove ora dice «nessuna decisione di G1 su ENI» e cita R3 capitolo 6) |
| O6 | «In breve», livello evoluto | «si ottiene esattamente la traccia» senza dire su che cosa poggia | «uguale nei bit»; prova a parole (9.3) e script con 0 differenze su 210 corse che vede ogni valore «netto» sbagliato (9.4) |
| O7 | «In breve», tabella delle estensioni | 4 colonne e 12 righe; geni ripetuti in 9.2 e in Q16 | Tabella a 3 colonne con le 8 estensioni nominate dalle domande; le altre 4 nominate in una frase con rimando a 9.2; la frase sui costi spostata nel problema di Q16 (dove serve per scegliere) |
| O8 | «In breve», Già deciso | La nota sulla CAGR non serve a scegliere | Spostata: resta in F-code-7 (con la data e «senza issue nuova»), nel capitolo 10 e nel capitolo 13; CAGR spiegata in 2.3 e nel glossario |
| O9 | Q12, Q13, Q15 | Totali di geni che presuppongono le scelte di altre domande («16 geni» in Q12 b vale solo con Q13 a/b e Q15 a/b; «17» in Q13 c solo con Q12 a; «16» in Q15 c) | Ogni opzione dice quanti geni **aggiunge**; una frase in testa alle domande dice che il base parte da 15 |
| O10 | Q13 (a) | «0 chiusure per stop e 80 per take profit» misurati con `q` = 0,99617, cioè con Q12 a, non detto | «Con G1 su ENI e `q` = 0,99617 (Q12 a)» |
| O11 | Q12 proposta | «stesso `Trader` con gli stessi numeri»: con la proposta di Q13 (b) gli stop non sono quelli dell'FSM | «usa la stessa quota» |
| O12 | Q14, Q15, Q16 effetto | AC-11 chiede l'effetto su livello di `Trader` ed E6; mancava in Q14, Q15 e in parte in Q16 | Q14: nessun gene, stesso `Trader`, regola nella versione del decodificatore (capitolo 8); Q15: con tutte e tre il base resta sul `Trader` vendorizzato; Q16: parità E6 sul livello base (9.6); E6 spiegata alla prima occorrenza in Q12 |
| O13 | Q14 problema | «età media» (termine di R3) non spiegato; quattro coppie di numeri | «fino a 29 barre per G1, fino a 152 con la memoria più lunga ammessa da R3»; le coppie restano nel capitolo 6, che ora ha anche 152 con 50 |
| O14 | Q15 / Q16 | Lo stop ATR di Q15 (b) non compariva in nessun gruppo di Q16: si poteva leggere come scelto o escluso da Q16 | Q16: «Lo stop ATR dipende da Q15 e non è in questi gruppi» |
| O15 | Q16 (a) | «0 geni con costanti» | «nessun gene con `N` costante» (è l'unico parametro che può essere gene) |
| O16 | 2.2 | Tabella a 4 colonne con celle lunghe, illeggibile a 390 px | Elenco puntato, stesso contenuto e stesse righe di codice |
| O17 | 3.2 | Tabella a 7 colonne | 6 colonne: «Q2 di R1 alla lettera» tolta e detta in una frase (sì solo per R-A e R-F, le righe che non leggono nulla: come prima); «trigger di Schmitt» precisato «stop e take profit a parte» e «`buy` ripetuto riuscito» |
| O18 | 3.2, 11.11, 12, Riferimenti | Gergo del processo («dello Step 4», «Alternativa 1», «B-4», «(Step 4 del ciclo)»), e la «soglia che si stanca» mai definita | «fase esplorativa di questa ricerca», con la soglia che si stanca descritta in una frase; titolo 11.11 «Le regole della fase esplorativa, rifatte»; «letto il 2026-12-20» nei riferimenti |
| O19 | 3.3 | «Il segno di `b ± 1` è esatto» senza dire a che cosa serve | «quindi con pesi nulli le tre classi di S5 sono esatte (R3)», frase di R3 capitolo 6 |
| O20 | 9.2 | Tabella a 7 colonne e 12 righe, la più larga del documento | Elenco puntato con frase di lettura: per ogni estensione equazione, intervallo, spegnimento, geni, che cosa legge, simmetrie; «no» della colonna «Spenta con» scritto «interruttore spento» |
| O21 | 2.4 | «margine» non spiegato | Spiegato sul posto e nel glossario |
| O22 | Glossario | Mancavano acquisto «polvere», automa «dentro o fuori», barra, CAGR, genoma FSM, margine, parità (E6), plusvalenza (2.3), portafoglio, stop «ottimista», versione del decodificatore, zona di attesa | 12 voci aggiunte (da 17 a 29), in ordine alfabetico |

### Parole

| Misura | Step 7 | Step 8 |
|---|---|---|
| «In breve» | 1826 | **1771** |
| documento (testo e tabelle) | 9859 | 10587 |
| righe | 721 | 749 |

«In breve» scende di 55 parole, non fino alle circa 1700 dell'obiettivo: ne ho tolte o spostate circa 180 (34 posizioni ripetute, FSM in 2.5, tassa e formula del prezzo medio, controllo «finito», 4 righe e una colonna della tabella delle estensioni, costi, nota CAGR, totali di geni) ma ne ho aggiunte circa 125 dove AC-11 e AC-14 le chiedono: effetto su `Trader` ed E6 in Q14-Q16, condizioni «con Qx» in Q13 (a), definizione di «polvere» e di E6, stop ATR in Q16. Scendere ancora toglierebbe criteri o effetti delle domande, l'errore che `errors/2026-11-15-summary-grew-past-reading-target` indica di non fare. Il documento cresce di 728 parole fuori da «In breve» (sigle, glossario, 2.5, frasi di lettura degli elenchi).

### Controlli

| Controllo | Uscita | Esito |
|---|---|---|
| `node ref/check-doc.mjs` (cartella di lavoro; script **non modificato**: il nuovo titolo 11.11 non è un'ancora collegata) | 10 PASS: 23 collegamenti interni (9 distinti) risolti, «In breve» 1771 parole, 21 tabelle = `out/`, 154 numeri della prosa degli esempi in `out/`, Q12-Q16 una volta e collegate, Q-L1 e Q-L2 con data, 9 riferimenti | PASS |
| Numeri invariati | `grep -oE` dei numeri, documento dello Step 7 contro Step 8: unica differenza i titoli 1.3 e 2.5 | PASS |
| `npm test` | «# tests 40 / # pass 40 / # fail 0» | PASS |
| `npm run archimate:check` | «modello "eni-replay" valido (33 elementi, 55 relazioni)», nessun file cambiato | PASS |
| `git status --short` | solo `docs/architecture/genome-decision-rule.md` e questo file | PASS |

### Che cosa non ho cambiato, e perché
- **Tabelle di dati larghe** (9.4 a 8 colonne, 11.2-11.4, 11.11, 11.12): sono copiate da `out/` e legate dal controllo 5 di `check-doc.mjs`; ridurle chiede di rigenerare le uscite degli script, fuori da questo step. A 390 px scorrono nel loro riquadro (blocco `<style>`); da guardare in NRC-H03.
- **Nomi R-A, R-C, R-C', W1-W3, F-code-n**: già coerenti in tutto il documento; ho solo uniformato l'ordine «R-C' limite di posizioni», «R-D scala di ingressi», «R-E conferma» nella tabella di «In breve» e «stop ATR» (era «stop in multipli di ATR»).
- **Proposte, opzioni, criteri «Per scegliere»**: invariati nel merito; Q-L1 e Q-L2 invariate.
- **`last_verified`**: lasciato al 2026-12-20, nessuna citazione di codice riletta in questo step.
- **Durata di lettura** («circa 15 minuti», «un'ora e mezza»): non rimisurata; la dice la prima lettura simulata.
- **La frase «R-A … unica compatibile con Q2 di R1 alla lettera e con Q5 di R3»** (capitolo 13): vera sulla tabella di 3.2 (R-F è compatibile con Q2 ma non con Q5), lasciata.

**Prossimo step:** Step 9 — SCIENTIST

## Step 9 — SCIENTIST: Verify

**Agent:** claude-opus-5-5 (subagent)
**Esito in apertura: nessun difetto Critico né Alto; tutte le 21 tabelle di dati e i numeri della prosa sono riprodotti.** Ricalcolo da zero in Python (`python3 -I`, solo libreria standard) di `Trader`, `Broker`, `Portfolio` e `Stats` vendorizzati (riscritti leggendo il codice JS, non eseguendolo), dei 7 ingressi di R3 con l'avvio e la regola di salto del catalogo, del punteggio sommato da sinistra, di R-A, R-C', R-C e delle 12 estensioni del livello evoluto con i loro valori di spegnimento. **860 celle di tabella confrontate, 0 differenze**; contenimento con tutte le estensioni spente **0 corse diverse su 210** (traccia completa nei bit); controllo di potenza con lo stesso esito «visto / non visto» del documento in 21 righe su 21; simmetrie S1, S4, S5, S6 con gli stessi esiti (S4 con W3 su tutti i `τ` 7474 barre e S6 2555 barre, **uguali** al documento). Trovati **1 difetto Medio** (la quota K1 scritta arrotondata, D2) e **10 Bassi**.
**Confidence:** High sui valori deterministici (tabelle, esempi, fatti del codice, citazioni, ancore); Medium sui conteggi aggregati di 9.4, 9.5 e 11.12 che dipendono dai 20 genomi casuali del Builder (generatore non scritto nel testo): riprodotti solo nell'esito e nell'ordine di grandezza con genomi miei (D4).

**Assumptions**
- Documento verificato: `docs/architecture/genome-decision-rule.md` al commit `d4c8dfe` (748 righe), **non modificato**. Unica modifica al repository: questo blocco in coda.
- **Indipendenza.** Non ho letto né eseguito `ref/`, `out/` né `notes/` di `/home/luca/Workspace/swarmtrader-r4-work/` prima di aver finito tutti i calcoli; non ho letto `dataset/make-fictitious.mjs`: i dataset F1-F4 sono usati come dati grezzi (JSON), con SHA-256 ricalcolato. Fonti dei calcoli: il documento, la codifica di R3 (1.3, 1.4, 2.1, capitolo 9: ingressi, `c = f(τ)`, G1), il catalogo (3.2 avvio, 3.3 regola di salto, schede N1, N9/N10, N14, N16, N17, RSI), la **lettura** di `src/vendor/consilium/trader.js`, `portfolio.js`, `stockStream.js`, `stats.js`, `src/engine/strategy.js`, `dataTrainer.js`, `genome.js`; lo snapshot ENI letto solo da `src/data/eni-ohlcv.json`. Nessun codice importato dal verificatore di R3 (`swarmtrader-r3-work/verify/`): riscritto anche quello.
- **Controllo delle importazioni** (`patterns/clean-room-recomputation-other-language`): `grep -nE "ref/|/ref|\bout/|import .*ref" verify/*` → una sola riga, la docstring di `lib.py` che dichiara di non usarli; `grep -n "verify" ref/*.mjs` → nessuna riga (exit 1). Il risultato è quindi un **ricalcolo indipendente**, non un controllo incrociato. Unica eccezione dichiarata: il fatto di 2.5 sul genoma FSM è un **controllo incrociato** (`verify/fsm_crosscheck.mjs`, driver mio in Node che esegue il motore del repository, non `ref/`), perché il genoma FSM non è stato riscritto in Python.
- **Convenzioni ricavate** dove il documento rimanda ad altri testi: barra 0 = «barra 1» del catalogo (init: EMA al primo valore, `EMA0` a zero, `x1 = x2 = x3 = x6 = x7 = 0`, `x4 = C/H - 1`, `x5 = clv`); con `B` = 0 l'RSI tiene il valore precedente; EMA nella forma `e·(1-c) + x·c`; capitale iniziale 10000 € (`src/engine/fixedGenomeGA.js` 5: **non scritto nel documento**, D3); K1 con `q` = 99,61710547935216/100 di `genome.js` 18 (D2). Con queste convenzioni tutto coincide al bit dove il documento dà le cifre.
- Script in `/home/luca/Workspace/swarmtrader-r4-work/verify/`: `lib.py` (dati, ingressi, `Trader` riscritto, motore base, traccia), `ext.py` (livello evoluto da 9.2, ogni formula calcolata anche da spenta), `doctables.py` (estrae le tabelle dopo ogni `<!-- out: … -->`), `examples.py`, `containment.py`, `symmetry.py`, `facts.py`, `doccheck.py`, `fsm_crosscheck.mjs`.

### 1. Ricalcolo delle tabelle e degli esempi

| Oggetto | Confronto | Differenze |
|---|---|---|
| `datasets.md 1` (11.1): barre, date, SHA-256 di F1-F4 | 20 celle | 0 |
| E1-K2, E1-K1 (11.2): accumulo e vendita totale su F1 | 208 celle | 0 |
| E4 (11.3): ordine pendente e take profit su F4 | 99 celle (uguali sia con `q` = 0,9961710547935216 sia con 0,99617) | 0 |
| E4 con annullamento acceso: stato `IDLE` alla barra 4, nessun acquisto alla barra 9 | 2 fatti | 0 |
| E3 (11.4): stop fisso, stop mobile spento e acceso su F3; chiusura a 9,8800 sopra il massimo 9,40 | 72 celle + 2 | 0 |
| E2 (11.5): R-A contro R-C' con `N` = 1 su F2 | 77 celle | 0 |
| E5 (11.6): ingressi, contributi e `s` = 1,5757 di G1 il 2016-10-05 | 32 celle | 0 |
| E6 (11.7), esempio di «In breve» (746 azioni a 13,310, 41,95 €, stop 6,6550, take profit 14,0820; 2016-10-10 `s` = 1,69, seconda posizione di 2 azioni, 12,05 €) | 49 celle + 8 | 0 |
| E7 (11.8): barra piatta 1738; 0 valori non finiti nei 7 ingressi di G1 su tutta la serie | 40 celle + 1 | 0 |
| E8 (11.9): avvio W1, W2 (`L` = 10), W3 (29 e 14) | 36 celle | 0 |
| E9 (11.10): conteggi su 2516 barre, K1 e K2 | 28 celle | 0 |
| `alt1.md` 1-3 (11.11): R-A, R-C, R-C', R-E, pausa; insiemi 190/100/103/103/99 | 80 celle | 0 |
| `facts.md 1` (5): primo acquisto su F1 con quota 1; 1,5; NaN; 0 | 20 celle | 0 |
| `check-symmetry.md 2` (11.12, S5) | 20 celle | 0 |
| **Totale tabelle** | **860 celle** | **0** |

Numeri della prosa ricalcolati (tutti uguali): 84 acquisti «polvere» su 190 e soglia 2,95/0,0019 = 1552,6316; 34 e 3 posizioni (Q12); 0 chiusure per stop, 80 per take profit, 109 su segnale (5, Q13 a); minimo `low/open` d'ingresso 0,3410 (2018-05-10 a 16,79, minimo 5,726 il 2020-10-29) e 863 barre d'ingresso dalla 2; avvio 5, 14, 29, 152 barre; 3000 «giorni» venerdì-lunedì e 9995,9 «anni»; true range minimo 0,0340, una sola barra con H = L; `+∞` → `buy`, `-∞` → `sell`, `NaN` → `hold` senza controllo; `tanh(2) == tanh(2,0000000000000004)` vero in Python e in Node; `SL` = 1 dà stop 0, `TP` = ∞ dà prezzo infinito; in JS `JSON.stringify(Infinity)` = `null` e `max >= null` vero (riga `node -e` mia, solo semantica del linguaggio); 30 giorni in millisecondi = 43,2 minuti. Genoma FSM (2.5, controllo incrociato): 2516 barre, 38 posizioni, al massimo 3, 1326 barre con più di una (istogramma 1023/167/652/674, uguale allo Step 3).

### 2. Contenimento e controllo di potenza (AC-03 b)

Mio livello evoluto (`ext.py`), separato dal motore base, con traccia di 9.1 (decisione, stato, capitale, quota, `SL`, `TP` in esadecimale, posizioni aperte, chiuse con ora, prezzo, motivo e guadagno netto, operazioni nuove, statistiche; esclusi solo gli `id`). Corse: G1 e **20 genomi casuali miei** (generatore di Python, seme 13013, intervalli di R3 e V6) × ENI, F1-F4 × K1, K2 = 210.

| Configurazione | Mio | Documento | Esito |
|---|---|---|---|
| tutte spente | 0 su 210, 0 barre | 0 su 210, 0 barre | uguale |
| 12 valori «netti» | tutti visti (da 21 a 210 corse) | tutti visti | uguale |
| 9 valori «vicini» | visti `κ` = 1e-12, `q0` meno 1 ulp, `α` = 1e-9; non visti `N` = 1000, `δ` = 1e-9, `C_min` = 1e-9, `T` = 3000, `μ` = 1e6, `f` = 0,99 | stessi | uguale |
| R-C con `N` = ∞ contro R-A | 138 su 210, prima differenza G1/ENI/K1 barra 1 | 140 su 210, G1/ENI/K1 barra 1 | stesso esito (conteggi dipendono dai genomi, D4) |

Conteggi per riga dello stesso ordine del documento (per esempio `N` = 3: 74 contro 72 corse; `T` = 30: 21 contro 20; `f` = 0,5: 72 contro 68). Le righe di quota sono 210/210 da me e 152/210 nel documento perché io scrivo `q_t` nel `Trader` a ogni barra decisa, il documento (si vede ora in `ref/`) solo nelle barre con `buy`: 9.2 non lo dice (D5). La prova a parole di 9.3 l'ho rifatta termine per termine: regge (`0 · n` = 0 con `n` finito, `(b + 1) + 0` = `b + 1`, `q0 + (±0)` = `q0`, `(1 - SL)(o + 0)` = `o (1 - SL)` per commutatività del prodotto IEEE, `-∞` e `NaN` esclusi dal controllo di finitezza), salvo l'affermazione su `⌈0,99 n⌉` (D1).

### 3. Simmetrie (11.12)

| Controllo | Mio | Documento |
|---|---|---|
| S1 R-A, R-D con `δ` in semi-ampiezze, R-C' `N` = 1, `k` = 2, 4, 0,5 | 0 barre diverse su 90 casi | 0 |
| S1 R-D con `δ` assoluto | 29723 (deve fallire) | 44602: stessi esiti, numero dipendente dai genomi non scritti (D4) |
| S4 base, R-C' + annullamento + `α` = 0,5, W3 sui pesi non nulli | 0 su 15; punteggi uguali nei bit | 0 |
| S4 W3 su tutti i `τ` | **7474** | **7474** |
| S5 (tabella) | uguale cella per cella | — |
| S6 `b` = 1,5 / `b` = -1,5 | 0 / **2555** (con due insiemi di costanti diversi) | 0 / **2555** |

Dimostrazione: S1 per `k` potenza di 2 vale esattamente (scala binaria commuta con l'arrotondamento), come nel ciclo 012; `δ` scalato insieme ai pesi conserva l'esattezza.

### 4. Fatti sul codice (F-code-1 … F-code-7, capitolo 2, riferimenti)

Rilette tutte le righe citate: `trader.js` 12-17, 19-308, 21-23, 31-35, 88-93, 97, 124, 143-195, 153, 165, 215, 326-328, 335, 372-401, 386-387, 389-392, 396, 399-405, 412-415, 430-448, 433-437, 439-441, 470, 467-481, 535-537, 535-548; `portfolio.js` 7, 18-19, 22, 62-72, 78-80, 117-119, 125-164, 195-199, 207-242, 223-226, 275-300, 280-283, 291, 298, 313-315; `stockStream.js` 18-34; `strategy.js` 4, 36-64, 40-44, 46-55, 62-64; `dataTrainer.js` 15-44, 34, 66; `fitnessValidator.js` 41-58, 54; `genome.js` 18-24, 44-47. **Tutte coincidono.** Consilium `experiment/lb77` (`2ec7237`, sola lettura, `git show`): `trader.js`, `portfolio.js`, `stats.js` identici byte per byte; `stockStream.js` diverso solo per il caricamento CSV e una funzione di date; `trader_v2.js` 674 righe, `maxDays = 30` alla riga 376, una sola posizione (apre solo da `IDLE`); `portfolio_v2.js` 288-300 con la divisione per i secondi di un giorno. Un'imprecisione in F-code-5 (D7).

### 5. Coerenza interna, domande, scelte già fatte

- **Nomi e conteggi:** R-A, R-C, R-C', R-D, R-E, pausa, W1-W4, K1, K2, G1, G1z, F1-F4 usati in modo coerente; 12 estensioni (8 in «In breve» + 4 nominate = 12 in 9.2); 15 geni del livello base ovunque; geni per estensione coerenti tra 3.2, 9.2, Q15 e Q16 (R-D 16 = 15 + 1; stop ATR 2; quota da 1 a 3; uscite da 1 a 3).
- **S1-S6:** enunciati coerenti con il capitolo 6 della codifica; S5 a tre classi (8, 11.12) e cambio di classe con R-C' detti; una formulazione da stringere (D9).
- **Q1-Q11 di R3:** riportate correttamente dove citate: Q1 (`b` in [-2, 2]), Q2 (costanti provvisorie, fase con stop spenti), Q5 (a) (centro `b`, `b ± 1`, R-F la contraddice), Q7 (`ρ` in [ln 2; ln 10], `τ1 + ρ ≤ ln 50`), Q8 (memorie in [ln 0,5; ln 50], 152 barre), Q9-Q10 (geni continui: interi senza operatori, 9.6), lettura L2; nessuna è riaperta. Q2 di R1 citata con le tre parti della decisione («no portfolio state supplied by the engine, no free recurrent state»).
- **Q-L1 e Q-L2 dell'operatore** (risposte del 2026-12-20 sopra): riportate con la data e nel merito esatto in «In breve», 3.2, 4, 9.6 e 13; la nota CAGR è in F-code-7 e nel capitolo 10, «senza issue nuova», come deciso.
- **Q12-Q16:** ciascuna scritta per intero una volta (titoli `####` in «In breve»), collegata dal capitolo d'origine (5, 5, 6, 7, 9.2) e dall'elenco del capitolo 13; ogni opzione dice i geni che aggiunge; proposta e «Per scegliere» presenti. Un'imprecisione nell'effetto di Q16 (D10).
- **Fonti:** [1]-[9] citate e definite; stato dichiarato coerente con il capitolo 12; gli URL rispondono (5 × 200, 1 × 302 su RePEc) e i due DOI risolvono (302). Nessuna affermazione di rendimento.

### 6. Resa, ancore, prove automatiche, NRC

- **Ancore** con la regola GFM (minuscole, punteggiatura e apostrofi tolti, spazi → `-`, **cifre iniziali conservate**): 23 collegamenti interni (9 distinti), **0 non risolti**. Regola confermata sulla pagina pubblicata della codifica (HTTP 200): esistono `id="6-le-simmetrie"`, `id="8-dipendenze-da-r4"` (i due collegamenti del documento verso la codifica) e `id="101-letture-dellautore-confermate"`; le altre tre pagine collegate rispondono 200.
- **Liquid:** 0 occorrenze di `{{` o `{%`; 6 recinti di codice, nessuna riga oltre 80 colonne. «In breve»: 1775 parole con il mio conteggio (1771 per il Builder; budget 2000).
- `npm test` → «# tests 40 / # pass 40 / # fail 0»; `npm run archimate:check` → «modello "eni-replay" valido (33 elementi, 55 relazioni)». File toccati dal ciclo da `bf26231`: solo `.swhouse/cycles/current.md`, `_data/docs.yml`, `docs/architecture/genome-decision-rule.md`: **nessun modulo NRC toccato**, NRC Type-A non applicabile (prove eseguite comunque).
- **Target** `github-pages`: `Reachable by automation: NO` (build dal merge su `main`); `Status: PENDING_HUMAN` (NRC-H03 da estendere al nuovo documento: dopo il merge, `curl` della pagina → 200, 0 `{{`/`{%`, lettura a 1280 e 390 px). Gli altri target `SKIPPED_JUSTIFIED` (nessun codice né dato cambiato).

### 7. Confronto con `out/` (fatto dopo aver finito)

Letti solo ora `out/check-containment.md`, `out/check-symmetry.md` e `ref/lib.mjs` (righe sulla quota): le tabelle del documento sono uguali a `out/`; la differenza 152 contro 210 corse nelle righe di quota viene dalla scrittura di `q_t` solo con `buy` (`ref/lib.mjs` 236), da dichiarare (D5); le altre differenze di conteggio vengono dai genomi casuali (D4). Nessuna differenza nei valori deterministici.

### Difetti trovati

| # | Gravità | Posizione | Difetto ed evidenza | Correzione richiesta |
|---|---|---|---|---|
| D1 | Basso | 9.4, paragrafo dopo la tabella di potenza (riga 375); anche la nota (4) dello Step 7 | «`⌈0,99 n⌉` = `n` finché `n` ≤ 100» è falso a `n` = 100: `0,99 · 100` = 99 (anche in binary64, `0.99*100 == 99.0`) e `⌈99⌉` = 99 ≠ 100; mio controllo: primi `n` con `⌈0,99 n⌉ ≠ n` = 100, 101, 102 | «finché `n` < 100 (al più 99 posizioni)» |
| D2 | **Medio** | 1.2 (K1, riga 161); «In breve» esempio (riga 73), Q12 (righe 91, 96), 11.3 (riga 479), tabella 13 | K1 è scritto `q` = 0,99617, ma gli script (e il genoma FSM, `genome.js` 18 diviso 100) usano 0,9961710547935216; il documento chiede altrove uguaglianze «nei bit» con la costante (9.2, 9.3, 9.4 «`q0` = `q` meno 1 ulp»). Misurato: su G1 e 20 genomi miei × 5 serie, K1 con 0,99617 al posto del valore esatto cambia le posizioni in **4 corse su 105 (605 barre)**; un E2 che implementasse la proposta Q12 (a) «0,99617» non userebbe la quota del genoma FSM, contro quanto la proposta promette («usa la stessa quota») | In 1.2 e in Q12 (a): «`q` = 0,9961710547935216 (`buy_percent` 99,61710547935216 di `src/engine/genome.js` 18, diviso 100; 0,99617 nel testo è il suo arrotondamento)»; negli altri punti basta «0,99617 (arrotondato, 1.2)» |
| D3 | Basso | 1.2 o 11.1 | Il capitale iniziale (10000 €) non è scritto: tutte le tabelle 11.2-11.7, 5 e 11.10 ne dipendono; l'ho preso da `src/engine/fixedGenomeGA.js` 5 | Una riga in 1.2: «capitale iniziale 10000 € (`fixedGenomeGA.js` 5)» |
| D4 | Basso | 9.4 (riga 341), 9.5, 11.12 (S1 «Casi 90», S6 «costanti cambiate») | Costruzioni non scritte: i 20 genomi casuali (seme 7013 senza generatore né modo di estrazione), quali genomi formano i 90 casi di S1, quali costanti cambia S6. Con costruzioni mie gli esiti coincidono (0/210, visto/non visto 21/21, S4 7474 e S6 2555 uguali), i conteggi solo nell'ordine (per esempio R-C 138 contro 140 corse, S1 assoluto 29723 contro 44602) | Una frase per costruzione (generatore mulberry32 e inizializzazione di R3, genomi di S1, costanti di S6), oppure «circa» sui conteggi |
| D5 | Basso | 9.2, ordine dei passi (riga 316) e «Quota legata al segnale» (riga 327) | «quota scritta prima di `buy()`» non dice se la quota si scrive anche nelle barre senza `buy`; la traccia contiene la quota, quindi il controllo di potenza dipende da questa scelta (mie righe di quota 210/210 scrivendo a ogni barra, documento 152/210; `ref/lib.mjs` 236 scrive solo con `buy`) | «scritta nel `Trader` solo nelle barre con decisione `buy`» |
| D6 | Basso | 9.2, «Uscita a tempo» (riga 326) | Non è detta la precedenza tra l'uscita a tempo (`sell`) e un `buy` della stessa barra; due implementazioni ragionevoli danno tracce diverse (le mie 21 corse contro 20) | Scrivere la precedenza (per esempio «`buy` prevale» o «l'uscita prevale») e che fa parte della versione del decodificatore |
| D7 | Basso | F-code-5 (riga 213) | «con quota non finita quantità e capitale diventano `NaN`» vale solo per `NaN`: misurato con il mio `Trader`, `q` = +∞ dà una posizione di quantità infinita, capitale invariato (10000) e stato `BUYING`; `q` = -∞ nessun acquisto, `BUYING` (`errors/2026-10-18-identity-claims-imprecise`) | «con `q` = `NaN` quantità e capitale diventano `NaN`; con `q` = +∞ la quantità è infinita e il capitale non cambia» (il vincolo «finito» di 5 resta giusto) |
| D8 | Basso | 9.2, intervalli di R-C' (riga 320), uscita a tempo (326), stop ATR (329) | Il valore che spegne è fuori dall'intervallo dichiarato: `N` = ∞ e `T` = ∞ non sono «intero ≥ 1», e AC-09 chiede che i parametri stiano negli intervalli scelti | «`N` intero ≥ 1 oppure ∞», idem `T`; `μ` in (0, ∞] |
| D9 | Basso | 9.2, R-C' «S5: `b` < -1 tiene `N` posizioni» (riga 320) | Con pesi nulli e `b` < -1 il numero di posizioni è limitato anche dal capitale: con K1 R-A arriva al massimo a 5 (11.12), quindi con `N` > 5 non si tengono `N` posizioni | «tiene al più `N` posizioni (meno se il capitale libero finisce)» |
| D10 | Basso | Q16, «Effetto» (riga 139) | «Con (a) e (b) le decisioni leggono il portafoglio»: nel gruppo (b) solo l'uscita a tempo legge il portafoglio nella decisione; stop mobile e vendita parziale cambiano le esecuzioni, non gli ingressi della decisione | «Con (a), e in (b) con l'uscita a tempo, le decisioni leggono il portafoglio; stop mobile e vendita parziale cambiano le esecuzioni» |
| D11 | Basso | 5, tabella `facts.md 1` (righe 273-278); 11.12, `check-symmetry.md 1` (riga 649) | Decimali con il punto («1.5», «2.19», «10000.00») contro la convenzione dei «Segni usati» e delle altre tabelle; «unita'» con l'apostrofo al posto dell'accento | Rigenerare le due uscite in `out/` con virgola e «unità» e ricopiarle (le tabelle sono legate a `out/` dal controllo 5 di `check-doc.mjs`) |

**Conteggio:** Critici 0, Alti 0, Medi 1 (D2), Bassi 10 (D1, D3-D11).

### Claims not verified

| Affermazione | Motivo | Piano |
|---|---|---|
| Conteggi esatti di 9.4, 9.5, 11.12 (S1 con `δ` assoluto) | dipendono dai genomi casuali del Builder (D4) | rifarli con il generatore scritto nel testo, se D4 lo aggiunge |
| Genoma FSM (2.5) | non riscritto in Python: solo controllo incrociato con il motore del repository e un driver mio | nessuno necessario; E4 lo rigioca comunque |
| Stato di lettura delle fonti (letto / abstract / scheda) | verificata la raggiungibilità, non il testo dei PDF | come nel documento (capitolo 12) |
| Resa Jekyll a 1280 e 390 px | Ruby/Jekyll assenti | PENDING_HUMAN (NRC-H03 dopo il merge) |
| Letture simulate (AC-13) | compito di altri lettori, non viste | Coordinator |

### Verdetto
**Solution is:** verified (contenuti) / partially verified (pubblicazione). Tabelle, esempi, fatti del codice, contenimento e simmetrie ricalcolati in modo indipendente in un altro linguaggio, 0 differenze nei valori deterministici; ancore, Liquid e righe di codice corretti.
**Recommended action:** proceed with conditions — il Builder corregge D2 (obbligatorio: tocca la costante che E2 implementerà con la proposta Q12 a) e, nello stesso giro, D1, D3-D11 (Bassi, testo e due uscite di `out/`), poi rilancia `ref/check-doc.mjs`; nessuna proposta, opzione o numero già pubblicato cambia, salvo «n ≤ 100» → «n < 100». Il ricalcolo in `verify/` resta valido (le correzioni non cambiano valori). Arbiter: DEFERRED finché mancano la scelta di Luca (AC-16), le letture simulate (AC-13) e la voce `github-pages` (NRC-H03).

**Comandi per riprodurre** (da `/home/luca/Workspace/swarmtrader-r4-work/verify/`):
```
python3 -I examples.py      # 860 celle di tabella contro il documento
python3 -I containment.py   # contenimento e potenza, circa 6 minuti
python3 -I symmetry.py      # S1, S4, S5, S6
python3 -I facts.py         # fatti della prosa (0,3410, 863, 3000, ...)
python3 -I doccheck.py      # ancore GFM, Liquid, 80 colonne, parole
node fsm_crosscheck.mjs     # 2.5, controllo incrociato (motore del repo)
grep -nE "ref/|/ref|\bout/" *.py *.mjs ; grep -n verify ../ref/*.mjs
```

**Prossimo step:** correzioni del Builder (D2 obbligatoria, D1, D3-D11), poi Step 10 — LIBRARIAN

## Correzioni dopo lo Step 9 e la prima lettura simulata

**Agent:** claude-opus-5-5 (subagent, BUILDER)
**Data:** 2026-12-21
**Oggetto:** `docs/architecture/genome-decision-rule.md` (copia prima delle correzioni: `/home/luca/Workspace/swarmtrader-r4-work/notes/step9fix-genome-decision-rule.before.md`); cartella di lavoro `/home/luca/Workspace/swarmtrader-r4-work/`. Nessuna decisione cambiata (Q1-Q11 di R3, Q-L1, Q-L2, nota CAGR); nessuna proposta né opzione di Q12-Q16 cambiata nel merito, solo resa precisa.

### Esito della prima lettura simulata (`reviews/lettore-indipendente-1.md`)

| Soglia (`reviews/reader-brief.md`) | Esito | Superata |
|---|---|---|
| Comprensione ≥ 38 su 44 | **44 su 44** contro `reviews/reader-key.md` | sì |
| Q12-Q16 rispondibili e motivabili da «In breve» | Q15 «incerta» (geni di (b) e (c) non nominati, S1 non spiegata); Q13 con motivazioni in tensione con Q12 | no |
| Leggibilità ≥ 4/5 | **3/5** | no |

Nessuna risposta sbagliata. Tre risposte giuste secondo la chiave ma con un difetto del **documento**, non del lettore: domanda 8 (la frase di 11.11 «la polvere è un effetto della quota, non della regola» contraddiceva i numeri della stessa sezione: il lettore l'ha segnalato), domanda 39 (la chiave riprende la frase imprecisa di F-code-5 su «quota non finita», D7), domanda 36 (il legame tra età media e `c` non era scritto: il lettore l'ha ricavato). Le domande 21 (prodotto 21 × 5 × 2 non scritto) e 35 (geni di Q16 b, c non nominati) erano «abbastanza sicure» per lacune del documento. Soglia **non** superata: serve la seconda lettura.

### Difetti dello Step 9

| # | Correzione |
|---|---|
| D1 | 9.4: «`⌈0,99 n⌉` = `n` finché `n` < 100 (al più 99 posizioni)». La nota (4) dello Step 7 qui sopra resta com'è (file in sola aggiunta): vale la correzione |
| D2 (Medio) | 1.2: K1 definita esattamente come la calcola il repository (`genome.js` 18-24, `/100` in 44-47): `q` = 99,61710547935216/100 = 0,9961710547935216, `SL` = 0,5, `TP` = 5,8/100 = 0,057999999999999996; 0,99617 e 0,058 dichiarati arrotondamenti. Q12 proposta con il valore esatto; 11.3, esempio di «In breve» e tabella 13 rimandano a 1.2. Misurato con uno script nuovo: con 0,99617 la traccia di R-A (esclusa la quota) cambia in 3 corse su 105 (`out/proposal.md`; lo Step 9 trovava 4 su 105 con genomi suoi) |
| D3 | 1.2 e 11.1: capitale iniziale 10000 € (`fixedGenomeGA.js` 5), anche nell'esempio di «In breve» |
| D4 | 9.4: generatore e costruzione dei 20 genomi (mulberry32, seme 7013, inizializzazione di R3, ordine dei geni, V6 ritirato), 210 = 21 × 5 × 2, 107520 barre per configurazione; 11.12: i 90 casi di S1 (G1 e i primi 5 genomi, 5 serie, 3 `k`, K2), i 15 di S4, le costanti di S6 (scritte anche in `out/check-symmetry.md`) |
| D5 | 9.2: la quota si scrive in `investmentQuota` solo nelle barre in cui valgono le condizioni di `buy`, anche se l'uscita a tempo poi trasforma la decisione in `sell`; nelle altre resta l'ultima (come `ref/lib.mjs`) |
| D6 | 9.2: l'uscita a tempo prevale su un `buy` della stessa barra (come `ref/lib.mjs`); precedenze nella versione del decodificatore |
| D7 | F-code-5 riscritto per `NaN`, +∞, -∞ e 0; tabella di 5 rigenerata con sei quote (`ref/facts.mjs`: +∞ → quantità ∞, capitale 10000, `BUYING`; -∞ → nessun acquisto, `BUYING`), uguale al ricalcolo dello Step 9 |
| D8 | 9.2: `N` e `T` «intero ≥ 1, oppure ∞»; `μ` in (0, ∞] (`check-domain.mjs` li accettava già) |
| D9 | 9.2: «`b` < -1 tiene al più `N` posizioni (meno se il capitale libero finisce)» |
| D10 | Q16 Effetto: con (a), e in (b) solo con l'uscita a tempo, le decisioni leggono portafoglio o stato; stop mobile e vendita parziale cambiano solo le esecuzioni |
| D11 | `ref/facts.mjs` e `ref/check-symmetry.mjs` stampano virgola e «unità»; uscite rigenerate (solo formato) e tabelle ricopiate con `fill-tables.mjs` |

### Problemi della prima lettura

| # lettore | Correzione |
|---|---|
| 1 polvere (11.11, Q16) | 11.11: la polvere dipende da quota **e** regola: con K2 tutti gli acquisti sotto 1552,63 € con ogni regola (lì decide la quota); con K1 R-A 84, R-C' `N` = 1 nessuno (lì decide la regola); con K3 47 e 0. «In breve»: «dipende dalla quota e dalla regola … nessuno se la regola ammette una sola posizione» |
| 5 Q12 a + Q13 b non misurata | Nuovo `ref/proposal.mjs` → `out/proposal.md`, nuova sezione **11.13** con due tabelle: K3 (quota esatta di K1, stop spenti) con G1: R-A 364 `buy` decisi, 111 eseguiti, 0 eseguiti da soli, **al più 2 posizioni**, 47 polvere; R-C' `N` = 1 0 polvere; sui 21 genomi al più 2 posizioni. **Le proposte non cambiano**; motivazioni rese coerenti: Q12 (a) «con Q13 (b) la prima evoluzione e il confronto con il genoma FSM differiscono solo per gli stop, G1 tiene al più 2 posizioni»; Q13 «il confronto si rigioca con le costanti FSM (con Q12 a cambiano solo gli stop)»; Q16 proposta: polvere 47 su 111 con la proposta di Q12 e Q13, gli acquisti eseguiti da soli solo «con Q13 (a)» (con stop spenti sono 0). Caso K3 aggiunto a `check-domain.mjs` (44 casi, PASS) |
| 4, 9 sigle in «In breve» | Paragrafo **Sigle** in testa a «In breve»: R5, R6, R7, E2, E4, E6 (parità), «Qn di R1/R3», S1, S4, S6 spiegate; «R3 (Q2)» → «Q2 di R3»; Q5 di R3 spiegata in 3.1; «vendorizzato», «versione del decodificatore», «hash» spiegati alla prima occorrenza e nel glossario |
| 3 S2 | 1.3: una riga per ciascuna di S1-S6; capitolo 7: quali sono «le due distanze» e perché S2 si rompe |
| 2 età media | Capitolo 6: peso `(1 - c)^t`, età media `(1 - c)/c`, `c = 1/(1 + e^τ)`, valori di `c` per 5, 14, 29, 152 barre; voce di glossario |
| 14 avvio 29/barra 29 | Capitolo 6: regola «`hold` se `t < L`», con `L` = `n` la prima decisione libera è alla barra `n` |
| 6 colonne di 11.5 | Frase di lettura: posizioni dopo l'aggiornamento, prima dell'esecuzione della decisione della barra |
| 7 364 contro 363 | 11.10: l'ultimo `buy` è deciso nella barra 2516, l'ultima (`out/proposal.md`) |
| 8 contatore di Q14 | Q14 Effetto: lo conferma Luca con Q14; se no, per Q-L2 nel livello base resta solo (a). Opzioni invariate |
| 10 3.3 frase densa | Riscritta: il confronto `0 > b + 1` dipende dal segno di `b + 1`, calcolato senza errore |
| 11 codice nel capitolo 2 | Percorso di lettura: il capitolo 2 serve a chi implementa e verifica. Righe di codice lasciate: sono le fonti di AC-01 e AC-02 |
| 12 gergo | 3.2 senza nome di file di decisione; 12 senza AC-10/AC-13 (stato aggiornato: verifica indipendente fatta, prima lettura fatta); 11.1 senza `W_i` e V6 (vincoli in parole) |
| 13 `ℓ` | 9.2: `ℓ` = -∞ prima del primo `buy`; 9.3 aggiornata |
| 15, 16 Q16, Q15 | D10; geni nominati: Q15 (b) `μ` e memoria dell'ATR, (c) memoria dell'ATR, S1 regge perché l'ATR divide tutto il punteggio; Q16 (b) `α`, `T`, `f`; (c) `κ`, più `q_min`, `q_max` se non costanti |
| 17 tassa 0,1 % | «In breve» punto 5 (commissione e tassa su ogni ordine) e passo 3 dell'esempio (41,95 € dopo commissione e tassa) |
| 18 totale barre di 9.4 | 107520 barre per configurazione |
| Q-L1 «tutti i suoi costi» | «con i costi elencati in Q16» |

### Parole e misure

| Misura | Step 8 | Ora |
|---|---|---|
| «In breve» | 1771 | **1952** (budget 2000; obiettivo 1800 non raggiunto) |
| documento (testo e tabelle) | 10587 | 12003 |
| righe | 749 | 782 |
| tabelle di dati legate a `out/` | 21 | 23 |

«In breve» cresce di 181 parole: sigle (circa 85, chieste dal lettore), quota esatta e risultati di K3 in Q12, Q13, Q16, geni nominati in Q15 e Q16, tassa, conferma del contatore in Q14. Nello stesso giro ho tolto circa 140 parole (definizioni del problema compattate, paragrafo dopo la tabella delle estensioni, frasi ripetute dell'esempio e del `Trader`, effetto di Q12 e Q16). Scendere a 1800 toglierebbe sigle, numeri di K3 o geni che il lettore ha chiesto per rispondere da «In breve».

### Controlli

| Controllo | Uscita | Esito |
|---|---|---|
| `node ref/check-doc.mjs` (cartella di lavoro, script invariato) | 10 PASS: 25 collegamenti (9 distinti) risolti, «In breve» 1952, nessun Liquid, codice ≤ 80 colonne, 23 tabelle = `out/`, numeri della prosa degli esempi in `out/`, check-domain PASS, Q12-Q16 una volta e collegate, Q-L1 e Q-L2 con data, 9 riferimenti | PASS |
| `node ref/proposal.mjs`, `ref/facts.mjs`, `ref/check-symmetry.mjs`, `ref/check-domain.mjs` | uscite rigenerate; facts e symmetry cambiano solo nel formato e nelle righe +∞, -∞ e nella riga delle costanti di S6; check-domain 44 casi, PASS; check-symmetry PASS | PASS |
| `grep -c "{{\|{%"` sul documento | 0 | PASS |
| `npm test` | «# tests 40 / # pass 40 / # fail 0» | PASS |
| `npm run archimate:check` | «modello "eni-replay" valido (33 elementi, 55 relazioni)» | PASS |
| `git status --short` | ` M docs/architecture/genome-decision-rule.md` (più questo file); `_data/docs.yml` invariato | PASS |

Non rieseguiti: `check-containment.mjs`, `examples.mjs`, `alt1.mjs` (`ref/lib.mjs` e i loro script non sono cambiati; le loro tabelle restano uguali a `out/`). Il ricalcolo di `verify/` resta valido: le correzioni non cambiano valori, salvo le due righe nuove della tabella di 5, che lo Step 9 aveva già misurato.

### Non corretto, e perché
- **Obiettivo di 1800 parole** di «In breve»: non raggiunto (1952, sotto il budget di 2000), vedi sopra.
- **Tabelle larghe** (9.4, 11.11, 11.13 a 11 colonne): scorrono nel loro riquadro; da guardare in NRC-H03 a 390 px.
- **Righe di codice nel capitolo 2**: lasciate (fonti di AC-01, AC-02), con l'indicazione che il capitolo non serve per scegliere.
- **`last_verified`** lasciato al 2026-12-20: oggi ho riletto solo `genome.js` 15-50, `fixedGenomeGA.js` 1-12 e `trader.js` 19-30, 85-130, 160-170, 205-220.
- **Chiave delle risposte** (`reviews/reader-key.md`, domande 8 e 39): scritta sullo stato dello Step 8; per la seconda lettura va aggiornata (polvere da quota e regola; quota +∞ e -∞).

**Prossimo:** seconda lettura simulata da un lettore nuovo, senza accesso a versioni o rapporti precedenti (`reviews/reading-2.md`), poi Step 10 — LIBRARIAN.

## Seconda lettura simulata e correzioni mirate

**Agent:** claude-opus-5-5 (subagent, BUILDER)
**Data:** 2026-12-21
**Rapporto:** `/home/luca/Workspace/swarmtrader-r4-work/reviews/lettore-indipendente-2.md` (lettore nuovo; letti solo `reviews/reader-brief.md` e il documento, 781 righe). Chiave: `reviews/reader-key.md` aggiornata il 2026-12-21 su `c323ded`.
**Oggetto:** `docs/architecture/genome-decision-rule.md` (copia prima delle correzioni: `notes/reading2fix-genome-decision-rule.before.md`). Nessuna decisione cambiata (Q1-Q11 di R3, Q-L1, Q-L2, nota CAGR); nessuna proposta né opzione di Q12-Q16 cambiata nel merito: rese esplicite le condizioni già implicite.

### Esito della seconda lettura

| Soglia (`reviews/reader-brief.md`) | Esito | Superata |
|---|---|---|
| Comprensione ≥ 38 su 44 | **44 su 44** contro la chiave (42 «sicure», 2 «abbastanza sicure»: 14 e 40) | sì |
| Q12-Q16 rispondibili e motivabili da «In breve» | tutte e cinque scelte con motivo, nessuna «incerta»; lacune segnalate in Q14 (contatore, valore di `L`), Q15 («memoria dell'ATR», «sotto il massimo»), Q16 (quattro estensioni senza gruppo, gruppi combinabili, quale `N`) | sì |
| Leggibilità ≥ 4/5 | **4/5** | sì |

Nessuna risposta sbagliata. Risposte giuste con un difetto del **documento**, non del lettore: 40 (chi evita o verifica `TP` = ∞: «In breve» diceva E2, 5 e 12 dicevano E3; problema 4); 11 (746 azioni non ricalcolabili: regola della quantità con i costi non scritta; problema 5); 35 («da 1 a 3» di Q16 b capito per deduzione). Risposta 11 senza il `buy` del 2016-10-10 (dettaglio facoltativo della chiave). Tempi del lettore: «In breve» circa 18 minuti, documento circa 1 ora e 50 (promessi 15 minuti e 1 ora e mezza). **Soglia superata.**

### Correzioni

| # lettore | Correzione | Verifica |
|---|---|---|
| 1 quota in 13 | Riga Q12 del capitolo 13: «la quota esatta del genoma FSM, `q` = 99,61710547935216/100 (1.2)», come «In breve», 1.2 e 11.13 | check-doc 8 |
| 2 Q16 | Problema di Q16: le quattro fuori dai gruppi nominate (R-D, R-E conferma, pausa, vendita solo con posizioni: «restano, per dopo (9.2)», come già nel documento, che non le proponeva); i gruppi si possono combinare, sommando geni e costi, la domanda è da quali cominciare (il modello degli script le accetta insieme, 11.12 accende R-C', annullamento e stop mobile); (a): «nessun gene con `N` costante (`N` = 1 negli esempi e nella proposta), uno se `N` è gene». Opzioni e proposta invariate; il valore di `N` non è deciso | testo |
| 3 Q14 scelta nascosta | La conferma che il contatore di barre è un indice del tempo e non uno dei «contatori» esclusi da Q-L2 è ora detta come parte delle opzioni: «Scegliere (b) o (c) vuol dire anche confermare …; senza conferma nel livello base resta solo (a)», marcata `[lettura dell'autore]`; tolta dall'Effetto. Non decisa al posto di Luca. In (b): un genoma con avvio più lungo di `L` decide ancora nel suo avvio | `errors/2026-11-15-implicit-choice-stated-as-fact` |
| 4 `TP` = ∞ E2/E3 | Verificato sui fatti: il pericolo c'è solo se un `Trader` passa da JSON (`portfolio.js` 125-164, `out/facts.md`); nel repository, fuori da `src/vendor/`, nessun codice lo fa (`grep` di `toJSON`/`JSON.stringify` in `src/engine/` e `src/main.js`: solo lo snapshot); per Consilium non è accertato. Quindi: E2 non deve farlo passare da JSON senza conservare ∞ (codice nuovo), E3 accerta se lo fa Consilium. Scritto uguale in Q13 (b), 5 e 12. In 5: un `TP` finito molto grande non è lo stesso spegnimento (il take profit scritto è nella traccia; uguaglianza solo sui dati, 9.4) `[non misurato]` | `grep` sul repository |
| 5 746 azioni | 2.2 `buy`: regola della quantità (`Broker.buy`, `trader.js` 88-93, 96-140, 395): budget `q` × capitale libero, `n` dalla parte intera di budget / apertura, scende di 1 fino a quando `n` × apertura più tassa e commissione (0,19 % tra 2,95 € e 19 €) sta nel budget. 11.6: due tabelle nuove (tentativi 748, 747, 746 contro il budget 9961,71 €; i due acquisti dell'esempio, 746 e 2 azioni, 41,95 € e 12,05 €, uguali al `Trader` vendorizzato). «In breve», passo 3: «746 azioni, le più che con i costi stanno nel budget di 9961,71 € (quota × capitale, conto in 11.6)» | nuovo `ref/quantity.mjs` → `out/quantity.md`: conto a mano = `Trader` vendorizzato, «sì» |
| 6 simboli | 1.2: righe per `τ_i` e `c`, `ρ` (`τ2 = τ1 + ρ`, [ln 2; ln 10], dalla codifica), `q0`, `q_min`, `q_max`, `o`, `H_max`, `ATR_t`, `ℓ`; 9.2: la frase su `o` e `H_max` prima dell'elenco | testo |
| 7 «Stato dopo» | 11.2: frase di lettura (stato dopo `buy()`/`sell()` della barra; acquisto eseguito → `HOPING`, il `buy` della barra lo riporta a `BUYING`; dopo la vendita resta `SELLING`); 2.2 `sell` con posizioni: lo stato resta `SELLING` fino al `buy` seguente (`trader.js` 411-424) | lettura del codice |
| 8 rimandi a R3 | 3.2, riga R-F: «una soglia sola toglie la zona di attesa `b ± 1` voluta da Q5 di R3»; capitolo 10: collegamento alla sezione 10.2 della codifica | ancora esistente nella codifica |
| 9 gergo | 12: tolta la frase sulle letture simulate; «fase esplorativa» → «una prima versione di queste misure» in 3.2 e 11.11 (titolo di 11.11 cambiato; nessun collegamento interno lo usava) | check-doc 2 |
| 10 938 in K2 e K3 | 11.13: le 938 barre sono **le stesse** con K2 e K3 (non solo lo stesso numero): posizioni chiuse solo su segnale, e con K3 il secondo acquisto di ogni ingresso riesce sempre, nella stessa barra di K2 (47 su 47) | `out/quantity.md` |
| 11 massimo 19 € | «In breve», punto 5: «(minimo 2,95 €, massimo 19 €)» | F-code-3 |
| 12 RSI, OBV | Glossario: «RSI centrato» e «OBV normalizzato» con la definizione del catalogo e il collegamento | catalogo, righe 53 e 58 |
| 13 9.4 densa | 9.4 in tre paragrafi: che cosa confronta; 210 = 21 × 5 × 2 e 107520 barre; *Come sono fatti i genomi* | testo |
| 14 portata | 9.4: «Lo script controlla queste 5 serie; che il contenimento valga per ogni serie ammessa viene dalla prova a parole di 9.3» | testo |
| tempi | Percorso di lettura: «In breve» circa 20 minuti, documento circa due ore (misure del lettore) | - |
| Q15 lacune | «In breve»: l'ATR «una media con la sua memoria»; stop «sotto il massimo raggiunto dall'ingresso» | testo |

Non corretto: nessun problema del lettore resta aperto. Per (8) «L2 di R3» resta la sigla, già spiegata in 1.3, e «10.2 punto 1» ha ora il collegamento alla codifica: il capitolo 10 non ripete R3 (AC-14).

### Parole e misure

| Misura | Prima | Ora |
|---|---|---|
| «In breve» | 1952 | **1987** (budget 2000) |
| documento (testo e tabelle) | 12003 | 12643 |
| righe | 782 | 812 |
| tabelle di dati legate a `out/` | 23 | 25 |

Aggiunte in «In breve» (circa +130 parole): massimo 19 €, quota e budget nel passo 3, conferma del contatore in Q14 e `L` in (b), «massimo raggiunto dall'ingresso» e ATR in Q15, quattro estensioni, combinazione dei gruppi e `N` in Q16, `TP` = ∞ in Q13 (b). Tolte nello stesso giro (circa -95): percorso del codice vendorizzato nel paragrafo sul `Trader`, frase sulle simmetrie nel livello base, proposizione su vendorizzato invariato nel livello evoluto, prova del contenimento compattata, posizioni di Q12 compattate, pesi di G1 nell'esempio (rimando a 11.6), frase sui cancelli nell'Effetto di Q15, frase d'apertura delle domande unita. Margine al budget: 13 parole.

### Controlli

| Controllo | Uscita | Esito |
|---|---|---|
| `node ref/check-doc.mjs` (script invariato) | 10 PASS: 25 collegamenti interni (9 distinti), «In breve» 1987, nessun Liquid, codice ≤ 80 colonne, 25 tabelle = `out/`, 231 numeri della prosa degli esempi in `out/`, check-domain PASS, Q12-Q16 una volta e collegate, Q-L1 e Q-L2 con data, 9 riferimenti | PASS |
| `node ref/quantity.mjs` (nuovo) | conto a mano = `Trader` vendorizzato (746 e 2 azioni; 41,95 e 12,05 €); 938 barre, stesso insieme con K2 e K3; 47 secondi acquisti nella stessa barra | PASS |
| `node ref/proposal.mjs` | rieseguito, tabelle invariate (check-doc 5) | PASS |
| `grep -c "{{\|{%"` sul documento | 0 | PASS |
| `npm test` | «# tests 40 / # pass 40 / # fail 0» | PASS |
| `npm run archimate:check` | «modello "eni-replay" valido (33 elementi, 55 relazioni)» | PASS |
| `git status --short` | ` M docs/architecture/genome-decision-rule.md` (più questo file) | PASS |

`last_verified` lasciato al 2026-12-20: oggi ho riletto solo `trader.js` 19-142, 370-448 e `individual.js` 385-425. La correzione mirata dopo una lettura che supera la soglia è verificata dagli script, **non da una terza lettura** (`patterns/two-round-independent-simulated-reading`, come il ciclo 012).

**Prossimo step:** Step 10 — LIBRARIAN (alla seconda lettura la soglia di AC-13 è superata in tutte e tre le condizioni). Da portare: `ref/quantity.mjs` nuovo; la scelta nascosta di Q14 trovata dal secondo lettore (stessa famiglia di `errors/2026-11-15-implicit-choice-stated-as-fact`); responsabilità E2/E3 su `TP` = ∞ chiarita sui fatti.

## Step 10 — LIBRARIAN: Update Memory

**Agent:** claude-opus-5-5 (subagent)

**Stato del ciclo:** la regola di decisione **non è scelta**. Q12–Q16 sono aperte e Luca non ha ancora confermato la regola base R-A; nessuna voce di memoria le registra come decise, né registra come decisione la proposta del documento (R-A sul `Trader` vendorizzato, 15 geni, quota del genoma FSM, stop spenti, avvio W2, prime estensioni). Le sole scelte registrate sono le risposte dell'operatore del 2026-12-20 (dopo lo Step 1: più posizioni, due livelli di `Trader` con contenimento esatto; dopo lo Step 5: Q-L1, Q-L2, nota CAGR a R5).

**Fonti di questo step:** questo file (Step 1–9, correzioni dopo lo Step 9 e dopo la seconda lettura); intestazioni di `docs/architecture/genome-decision-rule.md` (non modificato); `reviews/reader-brief.md` e intestazione di `reviews/reader-key.md` nella cartella di lavoro; memoria esistente; Step 10 del ciclo 012 come modello. Nessun file letto sotto `/var/lib/consilium`; i fatti sul codice vengono dagli Step 5 e 9 e dalle correzioni, con le righe citate lì. Lingua delle voci: inglese.

### Voci aggiunte (5)

| Voce | Tipo | Perché ha valore durevole |
|---|---|---|
| `knowledge/consilium-trader-accumulation-and-costs.md` | knowledge | Fatti sul `Trader` vendorizzato che E2, E3 ed E6 useranno: ogni `buy` eseguito apre una posizione (accumulo, anche il genoma FSM: al più 3, 1326 barre con più di una), `sell` su segnale chiude tutte con una sola vittoria o sconfitta; acquisto fallito che resta `BUYING` e si esegue da solo più tardi; `sell` senza posizioni che annulla l'ordine pendente; regola della quantità con i costi (748, 747, 746 azioni); `Broker` che ignora i costi del costruttore (0,19 % tra 2,95 e 19 €, Tobin 0,1 %, 26 %); ordini polvere sotto 1552,63 €; quota esatta del genoma FSM; quota fuori da (0, 1] o non finita accettata in silenzio (righe 124 e 389-392); `TP` = ∞ che diventa `null` in JSON; `±Infinity` del punteggio; `Position.id` con `Date.now()` e contatore del modulo, da escludere dalle tracce. Fonti: Step 5 F-code-1 … F-code-6, M-1, B-4, B-8; Step 9 sezione 4; correzioni D2, D7, lettore 2 n. 4-5 |
| `knowledge/consilium-time-unit-milliseconds.md` | knowledge | `t` in millisecondi in SwarmTrader, divisori in secondi in `getHoldingPeriodDays`, `getYearlyPerformance` (CAGR della strategia) e `maxDays` di `trader_v2.js`: 3000 «giorni», 9995,9 «anni», 30 «giorni» = 43,2 minuti; non cambia l'ordine dei genomi su un periodo fisso, cambia valori e confronti tra periodi; uscite a tempo in barre. Nota per R5 (#9). Fonti: Step 5 F-code-7, M-3; Step 9 |
| `decisions/2026-12-20-decision-rule-trader-levels.md` | decisions | Risposte dell'Owner del 2026-12-20 (più posizioni; livello base e livello evoluto con contenimento esatto e costi dichiarati; Q-L1 adattatore = `Trader` esteso; Q-L2 livello base senza stato; CAGR a R5) e, in una sezione a parte, ciò che **non** è deciso (Q12–Q16, conferma di R-A) |
| `patterns/containment-trace-with-power-control.md` | patterns | Come controllare «estensioni spente = livello base»: formule eseguite anche da spente, traccia completa nei bit (decisione, stato, capitale, quota, `SL`, `TP`, chiusure, registro, statistiche; esclusi solo gli `id`), controllo di potenza con un valore di spegnimento volutamente sbagliato, prova a parole per ogni serie, ricalcolo in un altro linguaggio. Serve a E2/E3/E6 |
| `errors/2026-12-20-containment-check-true-by-construction.md` | errors | A-2: «0 tracce diverse» dell'adattatore vero per costruzione (scritture dentro un `if`) e cieco a un `q0` sbagliato; M-7: traccia più povera della sua definizione, che avrebbe nascosto A-1. Gravità alta, corretto allo Step 7 prima del verificatore e di Luca |

### Voci aggiornate (10)

| Voce | Aggiornamento |
|---|---|
| `errors/2026-10-18-identity-claims-imprecise.md` | Sezione «Recurrence (cycle 013)»: A-1 (R-C con `N` = ∞ non è R-A; vale per R-C'), M-5 (equivalenze della soglia che si stanca), M-2 (statistica sbagliata per lo stop al 50 %), M-6 (conteggi invece di insiemi), B-2 (`tanh` e pareggi in binary64). Aggiornamento e non voce nuova: stessa famiglia |
| `errors/2026-11-15-implicit-choice-stated-as-fact.md` | Sezione «Recurrence (cycle 013)»: in Q14 la lettura «contatore di barre = indice del tempo, non contatore escluso da Q-L2» era nell'Effetto come fatto; ora è parte delle opzioni, `[lettura dell'autore]` |
| `errors/2026-11-15-summary-grew-past-reading-target.md` | Sezione «Prevention applied (cycle 013)»: budget di 2000 fissato allo Step 2 e misurato a ogni giro (1826, 1771, 1952, 1987), tenuto con 13 parole di margine; obiettivi 1700/1800 non raggiunti, con il motivo |
| `patterns/two-round-independent-simulated-reading.md` | Sezione «Cycle 013»: brief con elenco dei file vietati (anche la chiave); lettura 1 **3/5** con 44/44 (comprensione perfetta non vuol dire riassunto usabile); **chiave decaduta** dopo le correzioni (domanda 39 ripeteva una frase imprecisa del documento), aggiornata su `c323ded` prima della lettura 2; lettura 2 **4/5**, 44/44, soglia superata, con la scelta nascosta di Q14 e la regola della quantità mancante. Chi abbia scritto brief e chiave non è registrato nel file del ciclo: annotato come raccomandazione (tenerli lontani dall'autore), non come fatto |
| `patterns/clean-room-recomputation-other-language.md` | Sezione «Cycle 013»: `Trader` riscritto in Python dalla lettura del JS, 860 celle e 0 differenze, contenimento 0 su 210, controllo delle importazioni in entrambi i sensi, controllo incrociato dichiarato per il genoma FSM; D2 Medio, 10 Bassi |
| `patterns/independent-verification-chain-research.md` | Sezione «Cycle 013»: il Critic ha cambiato oggetto (tracce complete, «il test può fallire?», statistica giusta, unità dei campi); Q-L1 e Q-L2 poste all'Owner prima dello Step 7 |
| `decisions/2026-10-18-genome-form-linear-score.md` | Conseguenza R4: Q2 di R1 confermata per il livello base (Q-L2), stato solo nel livello evoluto; regola non decisa |
| `decisions/2026-12-17-genome-encoding-lin7.md` | Conseguenza R4: vincoli del 2026-12-20 collegati; punti 1 e 2 di 10.2 diventati Q12–Q14, non decisi |
| `knowledge/consilium-trader-order-timing.md`, `knowledge/consilium-holding-semantics.md` | Rimandi alle due voci knowledge nuove; campo `updated:` |

### Validazione

- `memory/validation/non_regression_checklist.md` — **NRC-H03 esteso** a `docs/architecture/genome-decision-rule.md` come il ciclo 012 per la codifica: modulo aggiunto; criteri in più per questo documento (voce di menu dopo la codifica, 0 `{{`/`{%` nella pagina servita, tabelle larghe di 9.4, 11.11 e 11.13 che scorrono nel riquadro a 390 px, blocchi di codice interi, collegamenti verso la codifica `#6-le-simmetrie`, `#8-dipendenze-da-r4` e 10.2 che arrivano ai titoli); colonna «Since» con «decision-rule document added cycle 013 - PENDING_HUMAN (after merge to `main`: `curl` → 200, then the checks above)»; `last_updated: 2026-12-21 (cycle 013)`. Le parti già VERIFIED restano tali.
- **H-item eseguiti in questo ciclo:** nessuno. **Bug segnalati da un umano e corretti:** nessuno (l'articolo 25 non richiede voci nuove). Nessun modulo NRC toccato (Step 9 sezione 6).
- **Validation matrix:** `last_updated: 2026-10-03`; cicli da allora 009–013 → 5, entro il limite di 10; nessun target, credenziale o procedura cambiati: **nessuna modifica**. Resta l'osservazione dei cicli 011–012: lo stato di `github-pages` («first deploy PENDING_HUMAN») è testo decaduto, riformulazione facoltativa allo Step 12.

### Collegamenti
Ciclo 013 ↔ ciclo 012 (`genome-encoding-lin7`, `implicit-choice-stated-as-fact`, `summary-grew-past-reading-target`, `two-round-independent-simulated-reading`, `clean-room-recomputation-other-language`), ciclo 011 (`identity-claims-imprecise`, `consilium-trader-order-timing`), ciclo 010 (`genome-form-linear-score`, `independent-verification-chain-research`), ciclo 001 (`consilium-holding-semantics`). Voci nuove: `decision-rule-trader-levels` ↔ `consilium-trader-accumulation-and-costs` ↔ `consilium-time-unit-milliseconds`; `containment-trace-with-power-control` ↔ `containment-check-true-by-construction` ↔ `identity-claims-imprecise`. Tutti i `[[nome]]` scritti in questo step risolvono a un file (controllo con `find` su tutta la memoria). Trovato un collegamento rotto **preesistente**, non di questo ciclo: `[[archimate-model-scope]]` in `errors/2026-10-05-archimate-model-semantic-defects.md` (ciclo 007); non corretto qui.

### Voci scartate (e perché)
- **Q12–Q16, conferma di R-A, proposta del documento come decisione:** non decise (AC-16); vanno nel blocco `## Human Verification` e poi in `decisions/2026-12-20-decision-rule-trader-levels.md` o in una voce nuova.
- **Voce knowledge sulle famiglie di regole (R-A … R-F, R-P), le 12 estensioni, le simmetrie S1–S6 con la regola:** sono il contenuto del documento e in parte proposte da scegliere; copiarle duplicherebbe il documento.
- **Voce separata su `Position.id` e `Date.now()`:** fatto piccolo, tenuto dentro `consilium-trader-accumulation-and-costs` e richiamato dal pattern del contenimento.
- **Voce errors sulla chiave decaduta:** un solo caso, senza danno (aggiornata prima della lettura 2); come regola nel pattern delle due letture.
- **Voce sul brief preparato da un agente separato:** il file del ciclo non registra chi l'ha scritto; solo una raccomandazione nel pattern.
- **Errori minori** (D1, D3–D11, rilievi Bassi del Critic, problemi dei lettori non citati): corretti nel ciclo; alcuni citati come esempi nelle voci aggiornate.
- **Stop mobile e validatore (B-6), ordine di calcolo delle soglie (B-9):** rischi dichiarati nel documento (9.2, 9.7), da E2; nessuna lezione nuova oltre al pattern del contenimento.

### Cosa è ora riutilizzabile
Per E2/E3/E6: come si comporta il `Trader` vendorizzato con segnali ripetuti, ordini pendenti, costi e input fuori dominio; le unità di tempo sbagliate dei suoi aiuti; come provare che un `Trader` esteso spento è il `Trader` di oggi con un controllo che può fallire. Per R5: CAGR in millisecondi e statistiche di vittorie non confrontabili tra regole che accumulano e no. Per i cicli di ricerca: porre all'Owner prima dello Step 7 le domande che cambiano la struttura; la chiave delle letture va riallineata al documento dopo ogni giro.

### Da applicare allo Step 12
1. `.swhouse/metrics/summary.yaml`: `memory_entries` contati sulle cartelle dopo questo step: `decisions: 11`, `patterns: 10`, `errors: 12`, `knowledge: 12` (oggi 10/9/11/10: +1 per tipo, +2 knowledge); `total_cycles`, `cycles_by_status`, `last_updated` e riga di commento del ciclo 013 secondo l'esito dell'Arbiter.
2. `.swhouse/reputation/scores.yaml`: voce del ciclo 013 dopo lo Step 11.
3. `docs/MAP.md`: riga di `architecture/genome-decision-rule.md` (Step 7: non fatta perché fuori dai file ammessi); facoltativo il collegamento dal capitolo 8 di `genome-encoding.md` proposto allo Step 3.
4. Dopo la scelta di Luca: blocco `## Human Verification` con Q12–Q16 e la conferma di R-A; aggiornare `decisions/2026-12-20-decision-rule-trader-levels.md` (sezione «Not decided») o scrivere una voce nuova; se la scelta cambia un fatto delle voci knowledge (per esempio la quota esatta), aggiornarle.
5. Dopo il merge su `main`: NRC-H03 sul nuovo documento; esito nel ciclo e nella colonna «Since».
6. Facoltativo: riformulare lo stato `github-pages` nella validation matrix; correggere il collegamento rotto `[[archimate-model-scope]]` del ciclo 007.

**File toccati dal Librarian:** 5 voci nuove in `.swhouse/memory/{decisions,patterns,errors,knowledge}/`, 10 voci aggiornate, `memory/validation/non_regression_checklist.md` (NRC-H03) e questo file (in coda). Nessuna modifica a `docs/`, `_data/`, `metrics/`, `reputation/`, `cycles/archive/`, `validation_matrix.md`, `src/`. Nessun commit.

**Prossimo step:** decisioni dell'Owner su Q12–Q16, poi Step 11 — EVOLUTION MASTER

### Nota del Coordinator dopo lo Step 10 (2026-12-21)

- **Chi ha scritto le istruzioni di lettura:** `reviews/reader-brief.md` e la chiave `reviews/reader-key.md` li ha preparati un sub-agente separato, che non ha letto il documento come lettore e non ha scritto né corretto il documento; la chiave è stata aggiornata da un altro sub-agente dopo le correzioni dello Step 9 (sei risposte cambiate). I due lettori non hanno mai aperto la chiave. Il fatto conferma come fatto, non solo come raccomandazione, la voce `patterns/two-round-independent-simulated-reading`.
- **Pagina di lettura per l'Owner:** copia HTML del documento al commit `abdba23`, costruita con `swarmtrader-r4-work/artifact/build.py` (34 tabelle, 3 blocchi di codice, 0 ancore mancanti): https://claude.ai/artifact/Qw73zzdPtuTXzwQqAwp4Ls. La fonte resta il repository.
