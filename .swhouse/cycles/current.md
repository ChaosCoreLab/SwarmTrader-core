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
