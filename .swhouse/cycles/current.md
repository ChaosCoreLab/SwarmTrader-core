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
