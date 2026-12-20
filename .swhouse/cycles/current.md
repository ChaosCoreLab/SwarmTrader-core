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
