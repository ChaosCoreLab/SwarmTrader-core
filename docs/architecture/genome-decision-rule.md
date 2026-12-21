---
title: "Regola di decisione del genoma a punteggio lineare"
layout: doc
last_verified: 2026-12-20
---

# Regola di decisione del genoma a punteggio lineare

<style>
.doc-content table { display: block; max-width: 100%; overflow-x: auto; }
.doc-content li, .doc-content p { overflow-wrap: anywhere; }
</style>

Questo documento fa parte di **SwarmTrader**, il programma che rigioca giorno per giorno una strategia di compravendita sui prezzi storici di ENI. Oggi rigioca un genoma fisso di Consilium, il **genoma FSM** (una macchina a stati finiti), con cui la strategia nuova va confrontata. La strategia nuova, in progettazione, calcola ogni sera un **punteggio** `s`, la somma pesata di 7 **ingressi** calcolati dai prezzi e dai volumi passati, e lo trasforma in una di tre **azioni**: `buy` (compra), `hold` (resta com'è) o `sell` (vendi). La [rassegna](../genome-forms-review/) e la [guida](../genome-forms-guide/) hanno scelto questa forma (ricerca R1), il [catalogo](../genome-indicators-catalog/) i 7 ingressi (R2), la [codifica](../genome-encoding/) i 15 **geni**, cioè i numeri che l'algoritmo genetico fa evolvere (R3). Questo documento è la ricerca **R4**: scrive in equazioni come il punteggio diventa un'azione, che cosa fa con ogni azione il `Trader` (il componente di Consilium che esegue gli ordini e tiene il capitale), che fine fanno quota investita, stop loss e take profit, che cosa si decide nelle prime barre e quali regole più ricche si possono aggiungere in seguito senza perdere il confronto con la regola di oggi. Prepara cinque domande per Luca, Q12-Q16, numerate dopo le Q1-Q11 di R3, che restano invariate.

> **Avvertenza.** Gli esempi usano quattro piccoli dataset **inventati** (capitolo 11) e la serie ENI del repository. Mostrano decisioni, posizioni e ordini, **non** guadagni: nessun numero di questo documento dice che una regola «guadagna di più» di un'altra.

**Percorso di lettura.** «In breve» (circa 20 minuti) contiene la regola proposta, il livello evoluto, un esempio completo e le cinque domande scritte per intero: basta per scegliere. Il capitolo 2 descrive il `Trader` con file e righe del codice, per chi implementa e verifica (per scegliere non serve); i capitoli 3-7 le alternative con i loro effetti sui geni e sulle simmetrie; 8 e 9 i due livelli; 10 le risposte alle dipendenze lasciate da R3; 11 gli esempi; 13 l'elenco finale delle domande. Il documento intero richiede circa due ore.

**Segni usati.** `[ipotesi]` marca un giudizio dell'autore o un fatto senza fonte letta; i numeri tra parentesi quadre, per esempio [1], rimandano ai [Riferimenti](#riferimenti), ognuno con il suo stato (letto, solo abstract, non letto); `file.js` 10-20 rimanda alle righe del codice del repository, letto il 2026-12-20. Decimali con la virgola nel testo, con il punto nel codice. Tutti i numeri vengono da script conservati in `/home/luca/Workspace/swarmtrader-r4-work/` (fuori dal repository; `dataset/` i dati inventati, `ref/` gli script, `out/` le uscite). Simboli in [1.2](#12-simboli), sigle (R5-R7, E2-E6, S1-S6, W1-W3 e le altre) in [1.3](#13-sigle), termini nuovi nel [Glossario](#glossario).

## In breve

### Il problema

Ogni sera la strategia calcola `s_t = w1·x1 + … + w7·x7` (pesi `w`, ingressi `x`, barra `t`, cioè giorno di borsa) e lo confronta con le **soglie** `b + 1` e `b - 1` (`b` gene di R3). Mancava la regola scritta: che cosa fa un `buy` con una **posizione** già aperta (un gruppo di azioni comprate insieme), se la regola guarda il portafoglio, che fine fanno **quota investita** (frazione del capitale libero spesa a ogni acquisto), **stop loss** e **take profit** (vendita automatica se il prezzo scende sotto una soglia o sale sopra un'altra), che cosa si decide nelle prime barre.

**Sigle.** R5 fitness, R6 protocollo di valutazione, R7 cancelli: ricerche future. E2 il codice della regola, E4 l'interfaccia del confronto con il genoma FSM, E6 la **parità** (stesse decisioni ed esecuzioni in Consilium e in SwarmTrader). «Qn di R1» o «di R3»: domande già decise là. **Simmetrie** di R3, casi in cui genomi diversi decidono uguale: S1, pesi e soglie moltiplicati per lo stesso fattore positivo (per questo bastano 15 geni); S4, la memoria di un ingresso con peso nullo; S6, quota e stop di un genoma che non compra mai. Le altre sigle sono in 1.3.

### Che cosa fa oggi il `Trader`

Il `Trader` **vendorizzato**, cioè copiato da Consilium senza modifiche (2.4), fa cinque cose che la regola deve conoscere (capitolo 2):

1. **Esegue il giorno dopo.** `buy` e `sell` cambiano solo lo stato; alla barra seguente l'acquisto si esegue all'apertura, la vendita al **prezzo medio della barra** (media di apertura, massimo, minimo e chiusura).
2. **Ogni `buy` riuscito apre una posizione nuova**, con la quota del capitale *libero* e stop e take profit propri: un punteggio che resta sopra la soglia alta compra ogni giorno e **accumula** posizioni.
3. **Una `sell` chiude tutte le posizioni** insieme.
4. **Un acquisto fallito resta in attesa.** Se il capitale libero non basta per un'azione più i costi, l'ordine resta pendente anche dopo giorni di `hold` e si esegue da solo appena uno stop o un take profit libera capitale; solo una `sell` lo annulla.
5. **Costi fissi:** su ogni ordine una commissione dello 0,19 % (minimo 2,95 €, massimo 19 €) e una tassa dello 0,1 % (2.3): sotto 1552,63 € d'ordine pesa il minimo.

Quanto si accumula dipende dalla quota ([Q12](#q12-quota-investita)) e dalla regola. Con le costanti del genoma FSM molti acquisti sono **«polvere»**, piccoli ordini con il capitale avanzato che pagano la commissione minima: 84 su 190 con il genoma d'esempio G1 di R3 su ENI, nessuno se la regola ammette una sola posizione (11.11). Anche il genoma FSM accumula (2.5).

### Il livello base proposto

La regola di oggi, **R-A** («due soglie»), sul `Trader` vendorizzato **senza modifiche**:

```
s_t = w1 x1_t + w2 x2_t + ... + w7 x7_t   (somma da sinistra, come R3)
a_t = buy   se s_t è finito e s_t > b + 1
      sell  se s_t è finito e s_t < b - 1
      hold  altrimenti: s_t uguale a una soglia, s_t non finito,
            barre d'avvio (Q14)
```

Ammette più posizioni, come oggi, e **non legge nulla** oltre agli indicatori (né il portafoglio né le proprie decisioni passate). **15 geni**, gli stessi di R3; schema `lin7-a1-v1` invariato; regola, costanti del `Trader` e avvio stanno nella **versione del decodificatore** (l'etichetta che dice come i geni diventano decisioni: cambiarla cambia l'**hash**, l'impronta di ogni genoma).

### Il livello evoluto

Regole più ricche, da valutare **dopo** il livello base, su un **`Trader` esteso**, un componente nuovo. Ogni estensione ha un valore che la **spegne**: con tutte spente la **traccia** (tutto ciò che il `Trader` registra, barra per barra) è uguale nei bit a quella del base (prova sulle formule, 9.3; 0 differenze su 210 corse con uno script capace di vederle, 9.4).

| Estensione | Che cosa fa | Spenta con |
|---|---|---|
| R-C' limite di posizioni | `buy` solo con meno di `N` posizioni aperte | `N` = ∞ |
| ordine minimo | `buy` solo se l'ordine vale almeno `C_min` euro | `C_min` = 0 |
| uscita a tempo | `sell` quando la posizione più vecchia ha `T` barre | `T` = ∞ |
| quota legata al segnale | quota che cresce con `s_t - (b + 1)` | `κ` = 0 e quota di partenza uguale nei bit alla costante |
| stop mobile | lo stop sale con il massimo raggiunto | `α` = 0 |
| stop ATR | stop a `μ` volte l'ATR (agitazione del prezzo, Q15) sotto il massimo | `μ` = ∞ |
| annullamento dell'ordine pendente | un acquisto in attesa si cancella se la decisione non è `buy` | spento |
| vendita parziale | `sell` chiude solo una frazione `f` delle posizioni | `f` = 1 |

Le altre quattro e i costi: [Q16](#q16-prime-estensioni-del-livello-evoluto).

### Un esempio dall'inizio alla fine

Genoma G1 di R3 (centro `b` = 0, pesi in 11.6), serie ENI, capitale iniziale 10000 €, costanti del genoma FSM (quota 0,99617, stop loss 0,5, take profit 0,058, valori arrotondati: 1.2), decisioni dalla barra 1.

1. **Il 2016-10-05** (barra 4) i sette contributi peso × ingresso sommano `s` = 1,5757 (11.6).
2. **Decisione:** 1,5757 > `b + 1` = 1, quindi `buy`.
3. **Esecuzione il 2016-10-06** all'apertura, 13,310 €: 746 azioni, le più che con i costi stanno nel budget di 9961,71 € (quota × capitale, conto in 11.6); restano 41,95 € di capitale libero; la posizione ha stop a 6,6550 € e take profit a 14,0820 €.
4. **Il 2016-10-10** `s` = 1,69 torna sopra 1: di nuovo `buy`, e il 2016-10-11 i 41,95 € comprano una seconda posizione di 2 azioni (restano 12,05 €). Più avanti gli ordini falliscono e restano in attesa (11.7).

### Già deciso da Luca

- **Q-L1 (2026-12-20):** un componente che scrive campi del `Trader` vendorizzato (quota, stop, stato) **non** è il `Trader` di oggi: realizza il livello evoluto, con i costi elencati in Q16.
- **Q-L2 (2026-12-20):** il livello base resta **senza stato**, come chiede la scelta Q2 di R1 (memoria solo negli indicatori); numero di posizioni aperte e memoria della strategia (punteggi o decisioni passate, contatori) sono ammessi **solo nel livello evoluto**.

### Domande per Luca

Ogni opzione dice solo ciò che cambia la sua domanda (ciò che dipende da un'altra è scritto «con Qx») e quanti geni aggiunge ai 15 del livello base.

#### Q12 Quota investita

**Problema.** Ogni `buy` spende la quota `q` del capitale libero. Con G1 su ENI, al massimo 34 posizioni insieme con `q` = 0,10 e stop spenti (con Q13 b), 3 con quota e stop del genoma FSM (con Q13 a), 2 con la sua quota e stop spenti (con Q13 b; 11.13). Il `Trader` non controlla `q`: serve `0 < q ≤ 1`, finito (5).
- **(a) Costante** nella versione del decodificatore: valore provvisorio in E2, definitivo con R5. Nessun gene in più.
- **(b) Gene** in (0, 1]: un gene in più; un genoma che non compra mai ha `q` irrilevante (S6).

**Effetto.** Con entrambe il livello base resta sul `Trader` vendorizzato e la parità (E6) non cambia.
**Proposta.** (a) con la quota del genoma FSM, `q` = 99,61710547935216/100 (1.2): con Q13 (b) la prima evoluzione e il confronto con il genoma FSM (E4) differiscono solo per gli stop, e G1 tiene al più 2 posizioni (11.13).
**Per scegliere.** Se l'evoluzione deve scegliere anche quanto accumulare, (b); se conta prima il confronto con il genoma FSM, (a).

#### Q13 Stop loss e take profit

**Problema.** Ogni posizione ha uno stop a `(1 - SL)` volte il prezzo d'ingresso e un take profit a `(1 + TP)` volte; Q2 di R3 chiedeva di valutare una fase con entrambi spenti, per misurare il segnale da solo.
- **(a) Costanti** provvisorie, per esempio quelle del genoma FSM, 0,5 e 0,058; nessun gene in più. Con G1 su ENI e la quota del genoma FSM (Q12 a): 0 chiusure per stop e 80 per take profit.
- **(b) Spenti** con `SL` = 1 (stop a prezzo 0, mai raggiunto perché ogni minimo è positivo, 5) e `TP` = ∞; nessun gene in più; ogni chiusura è su segnale. Se un `Trader` passa da JSON, ∞ diventa `null` e il take profit scatta subito (5): il codice di E2 non deve farlo senza conservare ∞; se lo fa Consilium lo accerta E3.
- **(c) Geni**, `SL` in (0, 1] e `TP` > 0: due geni in più; irrilevanti per chi non compra mai (S6).

**Effetto.** Nessuno sul livello di `Trader` né su E6.
**Proposta.** (b) per la prima evoluzione, come suggeriva Q2 di R3; il confronto si rigioca con le costanti del genoma FSM (con Q12 a cambiano solo gli stop).
**Per scegliere.** Se si vuole il segnale da solo, (b); se contano numeri subito confrontabili con il genoma FSM, (a); se l'evoluzione deve cercare anche gli stop, (c).

#### Q14 Decisioni durante l'avvio

**Problema.** Nelle prime barre le medie degli ingressi dipendono ancora per più del 5 % dal primo valore: fino a 29 barre per G1, fino a 152 con la memoria più lunga ammessa da R3 (6).
- **(a) W1, dalla barra 1:** come oggi (G1 su ENI vende già alla barra 1, 11.9).
- **(b) W2, `hold` fino alla barra `L`**, uguale per tutti i genomi; `L` la fissa R6, e un genoma con avvio più lungo decide ancora nel suo avvio.
- **(c) W3, `hold` finché ogni ingresso con peso non nullo ha superato il suo avvio:** `L` dipende dal genoma (29 per G1, 14 se il suo `w4` diventa 0).

Scegliere (b) o (c) vuol dire anche confermare che il contatore di barre è un indice del tempo, non uno dei «contatori» esclusi da Q-L2 `[lettura dell'autore]`; senza conferma nel livello base resta solo (a).

**Effetto.** Nessun gene; il livello di `Trader` non cambia; la regola scelta entra nella versione del decodificatore (8). Con (c) la simmetria S4 (peso nullo) regge solo perché si contano i soli pesi non nulli.
**Proposta.** (b): tutti i genomi decidono sulle stesse barre.
**Per scegliere.** Se ogni genoma deve decidere il prima possibile, (c); se tutti vanno valutati sulle stesse barre, (b); se conta la continuità con oggi, (a).

#### Q15 ATR e ingressi fuori dalla somma

**Problema.** L'**ATR** (ampiezza media della barra, una media con la sua memoria: misura l'agitazione del prezzo) potrebbe dividere il punteggio o fissare la distanza di uno stop; un **cancello** (un ingresso che accende o spegne gli altri) è un caso di studio di R7.
- **(a) Fuori da entrambi i livelli**, passati a R7.
- **(b) Solo nel livello evoluto**, come stop a `μ` ATR sotto il massimo raggiunto dall'ingresso: 2 geni in più là (`μ` e la memoria dell'ATR).
- **(c) Anche nel livello base**, come divisore del punteggio: un gene in più nel livello base (la memoria dell'ATR); S1 regge, perché l'ATR divide tutto il punteggio (7).

**Effetto.** Con (a) e (b) il livello base non cambia; con tutte e tre resta sul `Trader` vendorizzato.
**Proposta.** (b): R2 ha tolto l'ATR dalla somma; come stop non tocca il punteggio.
**Per scegliere.** Se il livello base deve restare quello di oggi, (a) o (b); se l'agitazione deve pesare su ogni decisione, (c).

#### Q16 Prime estensioni del livello evoluto

**Problema.** Le dodici estensioni si spengono esattamente, ma ognuna costa geni o costanti nuove, il `Trader` esteso va scritto anche in Consilium, e i genomi che le usano si fanno evolvere a parte, con hash diversi (9.6). Lo stop ATR dipende da Q15. Fuori dai gruppi restano, per dopo (9.2), R-D scala di ingressi, R-E conferma, pausa e vendita solo con posizioni. I gruppi si possono combinare, sommando geni e costi: la domanda è da quali cominciare.
- **(a) Accumulo e ordine pendente:** limite di posizioni, annullamento dell'ordine pendente, ordine minimo; nessun gene con `N` costante (`N` = 1 negli esempi e nella proposta), uno se `N` è gene.
- **(b) Uscite:** stop mobile (`α`), uscita a tempo (`T`), vendita parziale (`f`); un gene per ciascuna, da 1 a 3.
- **(c) Quota legata al segnale:** da 1 a 3 geni (`κ`, più `q_min` e `q_max` se non sono costanti).

**Effetto.** Ogni gruppo cambia la versione del decodificatore e le esecuzioni rispetto al `Trader` di oggi; la parità E6 resta sul livello base. Con (a), e in (b) con l'uscita a tempo, le decisioni leggono il portafoglio o lo stato del `Trader`, e un errore d'esecuzione si propaga alle decisioni (4); stop mobile e vendita parziale cambiano solo le esecuzioni.
**Proposta.** (a): agisce sui comportamenti non scelti che gli esempi mostrano: gli acquisti «polvere» (47 su 111 con la proposta di Q12 e Q13, nessuno con il limite a una posizione; 11.13) e, con Q13 (a), quelli eseguiti da soli da un ordine pendente.
**Per scegliere.** Se interessa prima capire l'accumulo, (a); il controllo delle perdite, (b); la dimensione degli acquisti, (c).

## 1. Che cosa c'è già, simboli e sigle

### 1.1 Rimandi

La codifica spiega geni, intervalli, vincoli V1-V6, Vw, Vb e le simmetrie S1-S6 ([capitolo 6 della codifica](../genome-encoding/#6-le-simmetrie)), e le dipendenze lasciate a R4 ([capitolo 8](../genome-encoding/#8-dipendenze-da-r4)). Il catalogo descrive i 7 ingressi e la regola di salto (un ingresso con denominatore nullo non si aggiorna; [catalogo](../genome-indicators-catalog/), sezione 3.3). Qui non si ripetono.

### 1.2 Simboli

| Simbolo | Significato |
|---|---|
| `t` | indice della barra (giorno di borsa); la barra 0 inizializza, le decisioni partono dalla barra 1 |
| `s_t` | punteggio della barra `t`, calcolato con i dati fino alla barra `t` |
| `b` | centro delle soglie (gene di R3, in [-2, 2]); soglia alta `θ+ = b + 1`, bassa `θ- = b - 1` |
| `a_t` | azione decisa alla barra `t`: `buy`, `hold` o `sell` |
| `n_t` | posizioni aperte dopo l'aggiornamento del `Trader` alla barra `t` |
| `τ_i`, `c` | gene della memoria dell'ingresso `i` (R3): logaritmo dell'età media dei valori nella sua media; `c = 1/(1 + e^τ)` è il peso del valore nuovo nella media (capitolo 6) |
| `ρ` | gene di R3 al posto di `τ2`: logaritmo del rapporto tra le età medie della distanza lenta e della veloce, `τ2 = τ1 + ρ`, in [ln 2; ln 10] |
| `q`, `SL`, `TP` | quota investita, stop loss, take profit del `Trader` (frazioni) |
| `L` | prima barra in cui la strategia decide (avvio) |
| `N`, `δ`, `m`, `r`, `C_min`, `T`, `κ`, `α`, `μ`, `f` | parametri delle estensioni del livello evoluto (capitolo 9) |
| `q0`, `q_min`, `q_max` | quota di partenza, minima e massima della quota legata al segnale (9.2) |
| `o`, `H_max`, `ATR_t` | apertura d'ingresso di una posizione, massimo dalla sua barra d'ingresso alla barra `t`, ATR alla barra `t` (stop mobile e stop ATR, 9.2) |
| `ℓ` | ultima barra con un `buy` deciso, -∞ prima del primo (estensione «pausa», 9.2) |
| K1, K2, K3 | insiemi di costanti degli esempi. **K1**, quelle del genoma FSM come le calcola il repository (`src/engine/genome.js` 18-24, divise per 100 in 44-47): `q` = 99,61710547935216/100 = 0,9961710547935216, `SL` = 50/100 = 0,5, `TP` = 5,8/100 = 0,057999999999999996 in virgola mobile; nel testo 0,99617 e 0,058 sono arrotondamenti, e chi implementa la quota del genoma FSM usa il valore esatto (con 0,99617 la traccia, esclusa la quota stessa, cambia in 3 corse su 105, 11.13). **K2**: `q` = 0,10 con stop spenti (`SL` = 1, `TP` = ∞). **K3**: la `q` di K1 con stop spenti, la combinazione proposta da Q12 (a) e Q13 (b) (11.13) |
| capitale | capitale iniziale 10000 € in tutti gli esempi (`src/engine/fixedGenomeGA.js` 5) |

**Azioni.** Il codice usa `hold` (`src/engine/strategy.js` 4: `buy`, `sell`, `hold`), l'issue #8 dice `stay`: sono la stessa azione.

### 1.3 Sigle

| Sigla | Significato |
|---|---|
| R1-R7 | le ricerche dell'epica: R1 forma del genoma, R2 ingressi (il catalogo), R3 codifica, R4 questo documento, R5 fitness (#9), R6 protocollo di valutazione e lunghezza dell'avvio (#10), R7 caso di studio Koncorde e cancelli (#23) |
| E2, E3, E4, E6 | i lavori di sviluppo che useranno R4: E2 codice del genoma e della regola (#12), E3 evoluzione in Consilium (#13), E4 interfaccia che mostra azioni e posizioni (#15), E6 parità, cioè stesse decisioni ed esecuzioni in Consilium e in SwarmTrader |
| Q1-Q11, Q12-Q16 | le domande di R3, già decise; le domande di questo documento, in «In breve» |
| Q-L1, Q-L2 | due domande di questa ricerca già decise da Luca il 2026-12-20 (In breve) |
| S1-S6 | le simmetrie di R3, casi in cui genomi diversi danno le stesse decisioni. **S1** scala comune: moltiplicare pesi e soglie per lo stesso `k` > 0 non cambia le decisioni (per questo bastano 15 geni invece di 16); **S2** scambio veloce-lenta: scambiare `(w1, τ1)` con `(w2, τ2)` dà lo stesso punteggio; **S3** velocità uguali: con `τ1 = τ2` conta solo `w1 + w2`; **S4** peso nullo: con `w_i` = 0 la memoria `τ_i` non conta; **S5** pesi tutti nulli: decisione costante secondo `b`; **S6** un genoma che non compra mai ha quota, stop e take profit irrilevanti |
| V1-V6, Vw, Vb, Vs | i vincoli di validità dei geni di R3 |
| L1, L2 | letture dell'autore di R3 confermate; L2: costanti del `Trader` nella versione del decodificatore |
| R-A … R-F, R-C' | le famiglie di regole del capitolo 3 (R-A è la regola di oggi) |
| W1-W4 | le regole d'avvio del capitolo 6 |
| F-code-1 … F-code-7 | i fatti sul codice del `Trader` di 2.3 |
| G1, G1z | il genoma d'esempio G1 di R3 e la sua copia con `w4` = 0 |
| F1-F4 | i dataset inventati del capitolo 11 |

## 2. Che cosa fa il `Trader` vendorizzato

### 2.1 Una barra, nell'ordine

`StrategyIndividual.feed` (`src/engine/strategy.js` 46-55) a ogni barra `t` dalla 1: aggiorna gli indicatori, chiama `trader.update(barra t)`, chiede la decisione, poi chiama `trader.buy()` o `trader.sell()`; la barra 0 va a `init` (40-44), che non decide. Dentro `update` (`trader.js` 430-448) prima si esegue l'ordine deciso alla barra `t - 1`, poi il `Broker` controlla stop e take profit su tutte le posizioni aperte, anche quella appena comprata.

```
barra t:  indicatori(t) -> update(t): ordine di t-1, poi stop e take profit
          -> n_t, s_t -> a_t -> buy()/sell(): solo lo stato
barra t+1: update(t+1) esegue a_t
```

### 2.2 Ogni azione in ogni stato

Gli stati sono `IDLE`, `BUYING` (in acquisto), `HOPING` (acquistato) e `SELLING` (in vendita) (`trader.js` 12-17).

Per ogni azione decisa alla barra `t`: che cosa succede subito, che cosa alla barra `t + 1`, dove sta nel codice.

- **`buy`.** Subito: stato `BUYING`, da qualunque stato. Alla barra `t + 1`: il budget è `q` × capitale libero; la quantità `n` parte dalla parte intera di budget / apertura e scende di 1 fino a quando `n` × apertura più i costi (tassa 0,1 %, commissione 0,19 % tra 2,95 € e 19 €) sta nel budget; il capitale libero scende di `n` × apertura più i costi (`trader.js` 88-93, 96-140, 395; esempio in 11.6). Se `n` è almeno 1 si apre una posizione nuova e lo stato diventa `HOPING`, altrimenti resta `BUYING` (`trader.js` 372-401, 434-437).
- **`buy` ripetuti.** Ogni volta `BUYING`; una posizione nuova per barra, finché il capitale libero basta (`portfolio.js` 195-199).
- **`hold`.** Subito nulla. Alla barra `t + 1` nulla, ma un ordine `BUYING` ancora in attesa si ritenta (`trader.js` 433-437).
- **`sell` con posizioni.** Subito: stato `SELLING`. Alla barra `t + 1`: **tutte** le posizioni chiuse al prezzo medio della barra, con una sola commissione; lo stato resta `SELLING` fino al `buy` seguente (`trader.js` 143-195, 403-405, 411-424, 439-441; `portfolio.js` 207-242).
- **`sell` senza posizioni.** Subito: stato `SELLING`, che **annulla** un ordine in attesa. Alla barra `t + 1` nulla (`trader.js` 403-405, 440).
- **Senza nessuna azione**, a ogni barra: stop se il minimo della barra tocca lo stop, take profit se il massimo tocca il take profit, al prezzo della soglia; se scattano entrambi vince lo stop (`portfolio.js` 62-72, 275-300).

### 2.3 Fatti verificati sul codice

- **F-code-1 Ordini e prezzi.** `buy()` e `sell()` impostano solo lo stato (`trader.js` 399-405). L'acquisto usa l'apertura (`trader.js` 97), la vendita su segnale `getActualValue()` = `(O+H+L+C)/4` (`trader.js` 153, `stockStream.js` 32-34). Stop e take profit si fissano all'apertura d'ingresso (`portfolio.js` 18-19) e chiudono al prezzo della soglia anche se l'apertura è già oltre (`portfolio.js` 291, 298): lo stop è «ottimista» (11.4).
- **F-code-2 Ordine pendente.** Se la quantità è 0, `buyOperation` esce con lo stato `BUYING` (`trader.js` 386-387); `hold` non lo cambia; solo un acquisto riuscito (396) o una `sell` (404) lo fanno. Il ramo `IDLE` di `sellOperation` (412-415) non è raggiungibile da `update`, che la chiama solo con posizioni (440-441).
- **F-code-3 Costi fissi.** Il costruttore del `Trader` riceve commissione, tassa sulle transazioni e sulle plusvalenze (`trader.js` 326-328) ma crea `new Broker()` (335), che usa sempre 0,19 % con minimo 2,95 € e massimo 19 €, 0,1 % e 26 % (21-23, 88-93). Una vendita su segnale paga una commissione per tutte le posizioni (165), le chiusure automatiche di una barra una sola (215).
- **F-code-4 Identificativi non ripetibili.** `Position.id` contiene `Date.now()` e un contatore del modulo (`portfolio.js` 7, 22): due corse identiche hanno id diversi. Il registro delle operazioni usa `Date.now()` se il tempo della barra non è finito (`trader.js` 31-35). Le tracce del capitolo 9 escludono `id`.
- **F-code-5 Quota non controllata.** `Broker.buy` aggiunge la posizione (`trader.js` 124) **prima** che `buyOperation` controlli il costo contro il capitale (389-392). Con `q` = 1,5 la posizione nasce ma il capitale non scende e lo stato resta `BUYING`: una posizione gratuita, ripetuta a ogni barra perché lo stato resta `BUYING` (lettura del codice). Con `q` = `NaN` quantità e capitale diventano `NaN`; con `q` = +∞ la quantità è infinita, il capitale non cambia e lo stato resta `BUYING`; con `q` = -∞ o 0 non si compra nulla e lo stato resta `BUYING` (tabella in 5).
- **F-code-6 Chiave delle posizioni.** `getKey()` usa lo stop (`portfolio.js` 117-119) per separare stop e take profit della stessa barra (280-283); le chiavi si calcolano nella stessa chiamata dagli stessi oggetti, quindi alzare uno stop (stop mobile) non confonde il filtro.
- **F-code-7 Unità di tempo.** In SwarmTrader il tempo `t` delle barre è in **millisecondi** (`dataTrainer.js` 66, `stockStream.js` 20), mentre `getHoldingPeriodDays` (`portfolio.js` 78-80) e `getYearlyPerformance` (`trader.js` 470) dividono per i secondi di un giorno o di un anno: da venerdì a lunedì risultano 3000 «giorni», la serie ENI dura 9995,9 «anni». La CAGR della strategia (rendimento annuo composto, `strategy.js` 62-64) usa lo stesso calcolo: per un periodo fisso cresce con il rendimento totale, quindi l'ordine dei genomi su una stessa serie non cambia, ma valori e medie tra periodi diversi sì. Passato a R5 (#9) per decisione di Luca del 2026-12-20, senza issue nuova; il codice vendorizzato non cambia.

### 2.4 Consilium `experiment/lb77`

Sul branch `experiment/lb77` di Consilium (commit `2ec7237`, sola lettura) `public/src/trader.js`, `portfolio.js` e `stats.js` sono identici byte per byte ai file vendorizzati; `stockStream.js` differisce solo nel caricamento dei file CSV e in una funzione di date, non nella classe `StockData`. `trader_v2.js` (674 righe) è un `Trader` diverso, con **margine** (operazioni in parte a credito, anche sul ribasso) e un'uscita a tempo `maxDays` (predefinito 30, riga 376), confrontata con la stessa divisione per i secondi di un giorno (`portfolio_v2.js` 288-300): non è usato da SwarmTrader ed è un precedente, non un modello (9.7).

### 2.5 Anche il genoma FSM accumula

Il genoma FSM fisso del repository, rigiocato su ENI con il suo `Trader` (`ref/fsm-accumulation.mjs`, motore del repository in sola lettura): 2516 barre, 38 posizioni aperte in tutto, al massimo 3 insieme, più di una posizione in 1326 barre (`out/fsm-accumulation.md`). L'accumulo non è quindi un effetto della regola lineare ma del `Trader` di oggi, che il confronto con il genoma FSM (E4, E6) deve conservare.

## 3. Dal punteggio all'azione

### 3.1 Criterio di omogeneità

Con il centro `b` la semi-ampiezza della zona di attesa vale 1 per costruzione (Q5 di R3: un gene `b` con soglie `b ± 1` al posto di due soglie libere). La riduzione da 16 numeri (due soglie libere) a 15 è senza perdita solo se la regola decide uguale quando pesi, soglie **e ogni parametro che si confronta con `s` o lo trasforma** si moltiplicano per lo stesso fattore positivo (S1). Quindi un parametro **misurato in semi-ampiezze** (per esempio `δ` di R-D) lascia 15 + k geni; un parametro **in unità degli ingressi** (un margine fisso di 0,01 sul punteggio) rompe S1 e riporta la semi-ampiezza a gene, 16 + k, con uno schema nuovo. Parametri in barre, in euro o in frazioni di capitale non toccano `s`. Il controllo in 11.12 lo mostra: R-D con `δ` scalato insieme ai pesi decide uguale, con `δ` fisso no.

### 3.2 Le famiglie di regole

«Q2 di R1 alla lettera»: memoria solo negli indicatori, nessuno stato di portafoglio, nessuno stato ricorrente libero (decisione di R1 del 2026-10-18). Con Q-L2 solo le regole compatibili alla lettera possono stare nel livello base, e lo sono solo quelle che non leggono nulla oltre agli indicatori: R-A e R-F. La colonna «Legge» dice che cosa legge ciascuna in più.

| Famiglia | Regola | Legge | Contiene R-A | Geni | Dove |
|---|---|---|---|---|---|
| R-A due soglie | `buy` se `s > θ+`, `sell` se `s < θ-` | nulla | è R-A | 15 | livello base |
| R-C' limite di posizioni | come R-A, `buy` solo se `n_t < N` | `n_t` | sì, `N` = ∞ | 15 (+1 se `N` gene) | evoluto |
| R-C dentro o fuori [1] | come R-C', e `sell` solo se `n_t > 0` | `n_t` | no: con `N` = ∞ differisce (9.5) | 15 | evoluto, come R-C' più l'interruttore «vendita solo con posizioni» |
| R-D scala di ingressi | `buy` se `s > θ+ + δ n_t` | `n_t` | sì, `δ` = 0 | 16 | evoluto |
| R-E conferma | `buy` (o `sell`) se la condizione vale da `m` barre | punteggi passati | sì, `m` = 1 | 15 (+1) | evoluto |
| pausa | `buy` solo se l'ultimo `buy` deciso ha più di `r` barre | decisioni passate | sì, `r` = 0 | 15 (+1) | evoluto |
| R-B attraversamento | `buy` solo quando `s` entra sopra `θ+` | punteggio precedente | no, nessun valore la riduce | 15 | esclusa |
| R-F soglia unica | `buy` sopra `θ`, altrimenti `sell` | nulla | no | schema nuovo: una soglia sola toglie la zona di attesa `b ± 1` voluta da Q5 di R3 | esclusa |
| probabilistica | `buy` con probabilità crescente in `s` | lo stato di un generatore casuale | solo al limite | 16 | esclusa: replay non deterministico |
| esposizione obiettivo [3] | `s` fissa la frazione del patrimonio da tenere | portafoglio | no | | esclusa: ciclo futuro |

R-A è una regola a soglia come quelle studiate sulle medie mobili [9]. La «banda morta» della letteratura (una regione in cui non si scambia [3]) è la zona di attesa di R-A. Con R-A l'essere dentro o fuori dal mercato si comporta già come un **trigger di Schmitt** [5] (si entra sopra `θ+`, si esce sotto `θ-`, in mezzo si resta; stop e take profit a parte), ma ogni `buy` ripetuto riuscito apre una posizione in più; l'**isteresi** vera sul numero di posizioni (ignorare un `buy` quando si è già dentro) richiede di leggere `n_t`, cioè R-C' con `N` = 1. Con costi di transazione la letteratura sulle regole evolute usa questo automa a due stati [1] o una posizione precedente come ingresso [2]. Una famiglia esaminata in una prima versione di queste misure, la «soglia che si stanca» (la soglia alta sale di `δ` a ogni acquisto e poi torna giù), si riduce a R-A solo con `δ` = 0: le altre equivalenze proposte allora non valgono e non sono riprese.

### 3.3 Pareggi, valori non finiti, saturazione

- **Pareggio.** `s_t` uguale a una soglia dà `hold`, con `>` e `<` stretti (come R3). Con pesi tutti nulli `s` = 0 e il confronto `0 > b + 1` dipende solo dal segno di `b + 1` (idem per `b - 1`), che in virgola mobile è calcolato senza errore: per questo le tre classi di S5 sono esatte (R3).
- **Non finiti.** La regola controlla `Number.isFinite(s_t)`. Senza controllo `NaN` darebbe `hold` per caso, ma `+∞` darebbe `buy` e `-∞` `sell` (`out/facts.md`). Con la regola di salto del catalogo gli ingressi sono finiti (R3, capitolo 6; 0 valori non finiti per G1 su ENI, anche nella barra piatta, 11.8): il controllo non cambia nessuna decisione di G1 su ENI.
- **Saturazione.** Una funzione crescente applicata a punteggio e soglie (per esempio `tanh`) dà le stesse decisioni solo in aritmetica esatta: in virgola mobile può creare pareggi (`tanh` di 2 e di 2,0000000000000004 coincidono). Conta, e rompe S1 se non è scalata, solo dentro una quota legata al segnale.

## 4. Posizione aperta e memoria della strategia

R-C', R-C, R-D, l'ordine minimo e le uscite leggono il `Trader`; R-E e la pausa ricordano punteggi o decisioni. Per Q-L2 stanno nel livello evoluto. La grandezza ammessa è `n_t` = `broker.portfolio.positions.length` letta **dopo** `trader.update(t)`: contiene l'acquisto eseguito alla barra `t` e le chiusure per stop della stessa barra, non anticipa nulla e non contiene l'ordine appena deciso. Non si usano `isHolding()`, falso con posizioni aperte e stato `BUYING` (`trader.js` 535-537), né `positionState`, che dipende dall'ordine pendente. Con le estensioni che leggono `n_t` le decisioni dipendono dalle esecuzioni: un errore di esecuzione in Consilium o in SwarmTrader si propaga alle decisioni; con R-A le decisioni dipendono solo dai punteggi e si confrontano separatamente (criterio per Q16).

## 5. Quota investita, stop loss, take profit

| Scelta | Geni | Vincolo | Effetto |
|---|---|---|---|
| quota costante | +0 | `0 < q ≤ 1`, finito | nella versione del decodificatore; [Q12](#q12-quota-investita) (a) |
| quota gene | +1 | idem | S6: irrilevante se il genoma non compra mai; [Q12](#q12-quota-investita) (b) |
| stop e take profit costanti | +0 | `0 < SL ≤ 1`, `TP > 0` | [Q13](#q13-stop-loss-e-take-profit) (a) |
| stop e take profit spenti | +0 | `SL` = 1, `TP` = ∞ | stop a prezzo 0, mai toccato perché `low > 0` (`dataTrainer.js` 34); take profit infinito, mai toccato; [Q13](#q13-stop-loss-e-take-profit) (b) |
| stop e take profit geni | +2 | come le costanti | S6; [Q13](#q13-stop-loss-e-take-profit) (c) |

La quota non può essere «assente»: `q` = 1 spende tutto il capitale libero. Il `Trader` non controlla la quota (F-code-5); la tabella mostra il primo acquisto su F1 con sei quote (`ref/facts.mjs`):

<!-- out: facts.md 1 -->
| Quota | Posizioni aperte | Azioni | Capitale libero | Stato |
|---|---|---|---|---|
| 1 | 1 | 987 | 2,19 | HOPING |
| 1,5 | 1 | 1481 | 10000,00 | BUYING |
| NaN | 1 | NaN | NaN | HOPING |
| +∞ | 1 | ∞ | 10000,00 | BUYING |
| -∞ | 0 | - | 10000,00 | BUYING |
| 0 | 0 | - | 10000,00 | BUYING |

Il vincolo `0 < q ≤ 1` e finito vale quindi per **ogni** quota scritta nel `Trader`, anche per una quota calcolata dall'estensione «quota legata al segnale» (con `q_max ≤ 1`). Con G1 su ENI e le costanti K1 lo stop al 50 % non scatta mai: 0 chiusure per stop, 80 per take profit, 109 su segnale. Questo viene dalle durate brevi delle posizioni, non dalla serie: dall'apertura del 2018-05-10 (16,79 €) il minimo scende fino a 5,726 € il 2020-10-29, e da 863 barre d'ingresso possibili uno stop al 50 % sarebbe raggiunto se la posizione restasse aperta (`out/facts.md`). **Attenzione:** `TP` = ∞ vale finché il `Trader` non passa da JSON: `toJSON` lo scrive `null`, `Position.fromJSON` lo rilegge `null` e il confronto `max >= null` è vero, quindi il take profit scatta subito (`portfolio.js` 125-164, `out/facts.md`). Nel repository, fuori da `src/vendor/`, nessun codice fa passare un `Trader` da JSON (`src/engine/`, `src/main.js`): il codice nuovo di E2 non deve farlo, o deve conservare ∞. Se Consilium serializza i `Trader` durante l'evoluzione lo verifica E3. Un `TP` finito molto grande non è lo stesso spegnimento: il take profit scritto è nella traccia, e l'uguaglianza delle chiusure varrebbe solo sui dati (9.4) `[non misurato]`. Se uno stop serva, e quando, dipende dal comportamento dei prezzi [6]: R4 non ne valuta l'effetto. Con R-A la quota decide quanto si accumula; con R-C' e `N` = 1 una quota vicina a 1 è naturale.

## 6. Le decisioni durante l'avvio

L'**avvio** di un ingresso è il numero di barre in cui la sua media dipende dal primo valore per più del 5 %: con coefficiente `c` (il peso del valore nuovo nella media esponenziale), alla barra `t` il primo valore pesa `(1 - c)^t`, quindi `n = ⌈ln 0,05 / ln(1 - c)⌉`. R3 misura la memoria con l'**età media** dei valori nella media, `(1 - c)/c` barre, e il gene `τ` ne è il logaritmo: `c = 1/(1 + e^τ)`. Età media 1 (`c` = 0,5): 5 barre; 4 (`c` = 0,2): 14; 9 (`c` = 0,1): 29; 50 (`c` = 1/51, la memoria più lunga ammessa): 152. Le opzioni sono in [Q14](#q14-decisioni-durante-lavvio): W1 dalla barra 1, W2 da una barra `L` uguale per tutti, W3 da `L(g)` = il più lungo avvio tra gli ingressi con peso non nullo (`L(g)` = 0 se tutti i pesi sono nulli). In tutte la regola è «`hold` se `t < L`»: con `L` = `n` le barre 1 … `n` - 1 sono in `hold` e la prima decisione libera è alla barra `n`, la prima in cui ogni ingresso usato dipende dal primo valore per al più il 5 %. Una quarta, W4 con `L` gene, aggiunge un gene intero e lega R4 a R6: non proposta. Con W3 un `τ` di peso nullo non cambia le decisioni solo perché non entra nel massimo; contandolo, S4 si rompe (11.12). Durante l'`hold` forzato non ci sono ordini pendenti, perché all'inizio non ce ne sono. Il valore neutro esposto dagli ingressi nell'avvio resta quello del catalogo (3.3). La lunghezza `L` è di R6.

## 7. Agitazione (ATR) e ingressi fuori dalla somma

L'ATR (average true range [8], la media dell'ampiezza di barra contando il salto dalla chiusura precedente) può entrare in tre modi, in [Q15](#q15-atr-e-ingressi-fuori-dalla-somma). Come **divisore di tutto il punteggio** o fattore delle soglie conserva S1 (omogeneo di grado 1), aggiunge il gene della sua memoria (16) ed estende S4 e S5 (con pesi nulli la sua memoria non conta); un ATR nullo darebbe una divisione per zero, ma su ENI il true range minimo è 0,0340, mai nullo (`out/facts.md`). Come divisore di **una sola** delle due distanze dalle medie (`x1` veloce o `x2` lenta) rompe S2, perché i due ingressi non sono più la stessa formula e scambiare `(w1, τ1)` con `(w2, τ2)` cambia il punteggio. Come **stop** del livello evoluto (stop a `μ` ATR sotto il massimo dall'ingresso, l'idea del «chandelier exit» [7]) non tocca il punteggio. Un ingresso riusato fuori dalla somma come **cancello** (R4-5) rompe S4 per quell'ingresso e aggiunge 1-2 geni: è un caso di studio di R7.

## 8. Il livello base proposto

```
dati:  barre 0..N-1 validate (low > 0), geni g = (w1..w7, b, tau1, rho,
       tau3..tau7), costanti q, SL, TP, regola d'avvio (Q14)
barra 0: inizializza indicatori e Trader (nessuna decisione)
barra t >= 1:
  aggiorna i 7 ingressi x_i(t)            (catalogo, regola di salto)
  trader.update(t)                         (ordine di t-1, stop, take profit)
  s = ((((((0 + w1 x1) + w2 x2) + w3 x3) + w4 x4) + w5 x5) + w6 x6) + w7 x7
  se t < L, o s non finito:  a = hold
  altrimenti se s > b + 1:   a = buy   -> trader.buy()
  altrimenti se s < b - 1:   a = sell  -> trader.sell()
  altrimenti:                a = hold
```

In parole: dopo l'avvio, compra quando il punteggio è strettamente sopra la soglia alta, vende quando è strettamente sotto la bassa, altrimenti resta; ogni `buy` riuscito apre una posizione, ogni `sell` le chiude tutte. **Geni:** 15, intervalli e vincoli di R3 invariati. **Schema** `lin7-a1-v1` invariato; la **versione del decodificatore** contiene la regola R-A, il controllo di finitezza, la regola d'avvio e le costanti `q`, `SL`, `TP` (lettura L2 di R3): cambiare una di queste cambia tutti gli hash. **Simmetrie:** S1-S6 di R3 restano con le loro condizioni; S5 ha tre classi (`b` < -1 compra a ogni barra, `b` > 1 vende a ogni barra, altrimenti mai; 11.12); S6 vale se `q`, `SL`, `TP` sono geni. **E6:** Consilium e SwarmTrader usano lo stesso `Trader` (2.4), quindi la parità chiede le stesse decisioni e le stesse esecuzioni; con R-A le decisioni si possono confrontare da sole.

## 9. Il livello evoluto

### 9.1 Traccia e contenimento

La **traccia** di un genoma su una serie è, per ogni barra dalla 1: la decisione `a_t`, lo stato del `Trader`, capitale libero, quota, stop loss e take profit del `Trader` (in esadecimale, cioè nei bit), le posizioni aperte (ora d'ingresso, quantità, apertura, stop, take profit), le posizioni chiuse nella barra (ora, prezzo, motivo, guadagno netto), le operazioni nuove del registro e le statistiche. Si escludono solo `Position.id` e i valori presi dall'orologio (F-code-4). Il livello evoluto **contiene** il base se, con i parametri spenti, la sua traccia è uguale nei bit a quella del base su ogni genoma valido e ogni serie ammessa dal validatore. Si confronta la traccia, non solo le decisioni, perché con R-C' e R-D le decisioni dipendono dalle esecuzioni.

### 9.2 Le estensioni

Quali estensioni studiare per prime è [Q16](#q16-prime-estensioni-del-livello-evoluto). Ordine dei passi in una barra del livello evoluto: `update` (con la vendita parziale, se accesa) → stop mobile e stop ATR sulle posizioni aperte → decisione con le estensioni (l'uscita a tempo, se scatta, prevale su un `buy` della stessa barra e la decisione diventa `sell`) → quota scritta prima di `buy()` → annullamento dell'ordine pendente. La quota si scrive nel `Trader` (`investmentQuota`) solo nelle barre in cui valgono le condizioni di `buy` delle estensioni, anche se poi l'uscita a tempo trasforma la decisione in `sell`; nelle altre barre resta l'ultima scritta. Precedenze e ordine dei calcoli fanno parte della versione del decodificatore: per esempio `(b + 1) + δ n` e `b + (1 + δ n)` possono differire nell'ultimo bit e cambiare un pareggio.

Per ogni estensione: equazione, intervallo dei parametri, valore che la spegne, geni in più, che cosa legge oltre agli indicatori, effetto sulle simmetrie. Nelle formule `o` è l'apertura d'ingresso della posizione e `H_max` il massimo dalla barra d'ingresso alla barra `t`.

- **R-C' limite di posizioni.** `buy` se `s > θ+` e `n_t < N`. Intervallo: `N` intero ≥ 1, oppure ∞. Spenta con: `N` = ∞. Geni: 0 o 1 intero. Legge: `n_t`. Simmetrie: S1 sì; S5: `b` < -1 tiene al più `N` posizioni (meno se il capitale libero finisce).
- **Vendita solo con posizioni.** `sell` se `s < θ-` e `n_t > 0`. Intervallo: sì/no. Spenta con: interruttore spento. Geni: 0. Legge: `n_t`. Simmetrie: S5 invariata.
- **R-D scala di ingressi.** `buy` se `s > (b + 1) + δ n_t`. Intervallo: `δ` ≥ 0, in semi-ampiezze. Spenta con: `δ` = 0. Geni: 1. Legge: `n_t`. Simmetrie: S1 sì solo con `δ` in semi-ampiezze.
- **R-E conferma.** `buy` se `s > θ+` nelle ultime `m` barre (idem `sell`). Intervallo: `m` intero ≥ 1. Spenta con: `m` = 1. Geni: 0 o 1 intero. Legge: punteggi passati. Simmetrie: S1 sì.
- **Pausa.** `buy` solo se `t - ℓ > r`, `ℓ` ultima barra con `buy` deciso (`ℓ` = -∞ prima del primo `buy`). Intervallo: `r` intero ≥ 0. Spenta con: `r` = 0. Geni: 0 o 1 intero. Legge: decisioni passate. Simmetrie: S1 sì.
- **Ordine minimo [4].** `buy` solo se `q_t` × capitale libero ≥ `C_min`. Intervallo: `C_min` ≥ 0 euro. Spenta con: `C_min` = 0. Geni: 0 (costante, legata ai costi del `Broker`). Legge: capitale. Simmetrie: nessuna.
- **Uscita a tempo.** `sell` se `n_t > 0` e la posizione più vecchia ha almeno `T` barre. Intervallo: `T` intero ≥ 1, oppure ∞. Spenta con: `T` = ∞. Geni: 1 intero. Legge: età in barre. Simmetrie: nessuna.
- **Quota legata al segnale.** `q_t = min(q_max, max(q_min, q0 + κ (s_t - (b + 1))))` scritta prima di `buy()`. Intervallo: `0 ≤ q_min ≤ q0 ≤ q_max ≤ 1`, `κ` ≥ 0 per semi-ampiezza. Spenta con: `κ` = 0 e `q0` uguale nei bit a `q`. Geni: da 1 a 3. Legge: nulla. Simmetrie: S1 sì con `κ` per semi-ampiezza; S6.
- **Stop mobile.** `stop_t = max(stop_(t-1), (1 - SL)(o + α (H_max - o)))`. Intervallo: `α` in [0, 1]. Spenta con: `α` = 0. Geni: 1. Legge: massimo dall'ingresso. Simmetrie: S6; inerte con `SL` = 1.
- **Stop ATR.** `stop_t = max(stop_(t-1), H_max - μ ATR_t)` se finito. Intervallo: `μ` in (0, ∞], memoria in [ln 0,5; ln 50]. Spenta con: `μ` = ∞. Geni: 2. Legge: ATR. Simmetrie: S4 invariata (l'ATR non è uno dei 7).
- **Annullamento dell'ordine pendente.** Se `a_t ≠ buy` e stato `BUYING`: stato `IDLE`. Intervallo: sì/no. Spenta con: interruttore spento. Geni: 0. Legge: stato del `Trader`. Simmetrie: nessuna.
- **Vendita parziale.** `sell` chiude le `⌈f n_t⌉` posizioni più vecchie, poi stato `IDLE`. Intervallo: `f` in (0, 1]. Spenta con: `f` = 1. Geni: 1. Legge: posizioni. Simmetrie: S6.

L'**uscita a tempo** è in **barre** (indice della barra d'ingresso), mai con `getHoldingPeriodDays` o `maxDays`, che con il tempo in millisecondi scadrebbero dopo circa 43 minuti, cioè alla barra dopo (F-code-7). La **quota legata al segnale** si calcola solo dopo il controllo di finitezza di `s_t` (con `κ` = 0, `0 · ∞` sarebbe `NaN`), e `min` e `max` la tengono in [`q_min`, `q_max`] con `q_max ≤ 1` (vincolo di 5).

### 9.3 Prova a parole

Con i valori spenti ogni termine nuovo vale esattamente il termine del base, anche in virgola mobile: `n_t < ∞` è sempre vero; `δ n_t` = 0 e `(b + 1) + 0` = `b + 1`; con `m` = 1 la conferma guarda solo la barra corrente; `t - ℓ > 0` vale sempre perché `ℓ < t` (o `ℓ` = -∞); `q_t · capitale ≥ 0` vale sempre con capitale finito e non negativo; `età ≥ ∞` è sempre falso; con `κ` = 0 e `s_t` finito il termine è `+0` o `-0`, `q0 + 0` = `q0`, uguale nei bit a `q` per ipotesi, e `min`/`max` lo lasciano uguale perché `q_min ≤ q ≤ q_max`; con `α` = 0 lo stop calcolato è `(1 - SL) · o`, lo stesso prodotto del `Trader` (`portfolio.js` 18), e `max` lo lascia uguale; con `μ` = ∞ il candidato è `-∞` (o `NaN` se l'ATR è 0) e non è finito, quindi non entra; con `f` = 1 `⌈n⌉` = `n` e si usa la vendita vendorizzata; l'annullamento spento non scrive nulla. Ogni formula **si calcola** anche da spenta: lo spegnimento non è un ramo saltato.

### 9.4 Prova con lo script e controllo di potenza

`ref/check-containment.mjs` confronta la traccia del livello evoluto (con il `Trader` esteso, una sottoclasse nuova nella cartella di lavoro) con quella del livello base (con il `Trader` vendorizzato) su G1 e 20 genomi casuali validi, sulla serie ENI e sui dataset F1-F4, con le costanti K1 e K2.

Le corse sono 210 = 21 genomi × 5 serie × 2 insiemi di costanti, con 107520 barre confrontate per configurazione. Lo script controlla queste 5 serie; che il contenimento valga per ogni serie ammessa viene dalla prova a parole di 9.3.

*Come sono fatti i genomi.* I genomi casuali sono l'inizializzazione di R3: generatore mulberry32 con seme 7013, ogni gene uniforme nel suo intervallo nell'ordine `w1` … `w7`, `b`, `τ1`, `ρ`, `τ3` … `τ7`, con `τ1` e `ρ` estratti di nuovo finché vale V6 (`τ1 + ρ ≤ ln 50`); stessi 20 genomi in `ref/check-domain.mjs` e `ref/proposal.mjs`, i primi 5 in `ref/check-symmetry.mjs`. Il ricalcolo indipendente in Python (`verify/`, con genomi casuali suoi) ha dato gli stessi esiti «visto / non visto» e conteggi vicini (per esempio 138 corse invece di 140 in 9.5).

<!-- out: check-containment.md 1 -->
| Configurazione | Corse con differenze | Barre diverse | Decisioni diverse |
|---|---|---|---|
| tutte spente | 0 su 210 | 0 | 0 |

Il **controllo di potenza** cambia un parametro alla volta in un valore di spegnimento sbagliato: «netto» (chiaramente sbagliato, il controllo deve vederlo) o «vicino» (appena diverso).

<!-- out: check-containment.md 2 -->
| Estensione | Spenta con | Valore provato | Tipo | Corse con differenze | di cui su ENI | Barre diverse | Visto |
|---|---|---|---|---|---|---|---|
| R-C' posizioni massime | N = ∞ | N = 3 | netto | 72 su 210 | 35 | 74450 | sì |
| R-C' posizioni massime | N = ∞ | N = 1000 | vicino | 0 su 210 | 0 | 0 | no |
| R-D scala di ingressi | δ = 0 | δ = 0,5 | netto | 63 su 210 | 42 | 95258 | sì |
| R-D scala di ingressi | δ = 0 | δ = 1e-9 | vicino | 0 su 210 | 0 | 0 | no |
| R-E conferma | m = 1 | m = 2 | netto | 210 su 210 | 42 | 106776 | sì |
| pausa dopo un buy | r = 0 | r = 1 | netto | 146 su 210 | 42 | 105824 | sì |
| ordine minimo | C_min = 0 | C_min = 1552,63 euro | netto | 149 su 210 | 42 | 106388 | sì |
| ordine minimo | C_min = 0 | C_min = 1e-9 euro | vicino | 0 su 210 | 0 | 0 | no |
| uscita a tempo | T = ∞ | T = 30 | netto | 20 su 210 | 20 | 43231 | sì |
| uscita a tempo | T = ∞ | T = 3000 (più lunga della serie) | vicino | 0 su 210 | 0 | 0 | no |
| quota legata al segnale | κ = 0 | κ = 0,2 | netto | 152 su 210 | 42 | 106662 | sì |
| quota legata al segnale | κ = 0 | κ = 1e-12 | vicino | 152 su 210 | 42 | 106662 | sì |
| quota legata al segnale | q0 = q | q0 = 0,5 | netto | 152 su 210 | 42 | 106662 | sì |
| quota legata al segnale | q0 = q | q0 = q meno 1 ulp | vicino | 152 su 210 | 42 | 106662 | sì |
| stop mobile | α = 0 | α = 0,5 | netto | 76 su 210 | 21 | 34560 | sì |
| stop mobile | α = 0 | α = 1e-9 | vicino | 76 su 210 | 21 | 34560 | sì |
| stop ATR | μ = ∞ | μ = 3 | netto | 152 su 210 | 42 | 99748 | sì |
| stop ATR | μ = ∞ | μ = 1e6 | vicino | 0 su 210 | 0 | 0 | no |
| annullamento ordine pendente | spento | acceso | netto | 31 su 210 | 28 | 18399 | sì |
| vendita parziale | f = 1 | f = 0,5 | netto | 68 su 210 | 42 | 104838 | sì |
| vendita parziale | f = 1 | f = 0,99 | vicino | 0 su 210 | 0 | 0 | no |

Ogni valore «netto» è visto, quindi il controllo può fallire. Dei valori «vicini» sono visti quelli che cambiano un numero della traccia (quota scritta, stop); non sono visti quelli che su queste serie non cambiano nulla: 1000 posizioni aperte non si raggiungono, una soglia più alta di 1e-9 per posizione non cade mai tra due punteggi, un ordine minimo di 1e-9 euro vale sempre, 3000 barre sono più della serie, `⌈0,99 n⌉` = `n` finché `n` < 100 (al più 99 posizioni), uno stop un milione di ATR sotto il massimo è negativo. Sono uguaglianze **sui dati**, non per ogni serie: per questo gli spegnimenti sono i valori esatti della tabella di 9.2 e non «grandi abbastanza».

### 9.5 Che cosa non contiene il livello base

R-C, cioè R-C' con la vendita solo con posizioni, **non** contiene R-A anche con `N` = ∞: R-A vende anche senza posizioni, e quella `sell` annulla un ordine pendente (F-code-2).

<!-- out: check-containment.md 3 -->
| Regola | Vendita | Corse con differenze | Barre diverse | Decisioni diverse | Prima differenza |
|---|---|---|---|---|---|
| R-C (automa dentro o fuori) | solo con posizioni aperte | 140 su 210 | 43915 | 35678 | G1/ENI/K1 barra 1 |
| R-C' | sempre | 0 su 210 | 0 | 0 | nessuna |

Per questo l'interruttore «vendita solo con posizioni» è un'estensione a sé, spenta = vendita sempre. Con R-C acceso, un acquisto fallito senza posizioni resta pendente per sempre, perché nessuna `sell` è ammessa. Non contengono R-A neanche R-B, R-F, la regola probabilistica (solo al limite) e l'esposizione obiettivo (3.2).

### 9.6 Costi

| Costo | Chi lo paga |
|---|---|
| Il `Trader` esteso va scritto anche in Consilium, perché E3 fa evolvere i genomi là | E3 |
| L'adattatore che scrive `investmentQuota`, `stopLossPrice` e `positionState` usa campi che il codice vendorizzato non promette (Q-L1: è `Trader` esteso) | E2 ed E3, a ogni aggiornamento del codice vendorizzato |
| Genomi base ed evoluti si fanno evolvere separatamente: un genoma con un'estensione accesa non si confronta con uno base | E3, tempo di calcolo |
| La parità tra Consilium e SwarmTrader (E6) vale sul livello base; per il livello evoluto serve lo stesso `Trader` esteso nei due sistemi | E6 |
| Tipo di `Trader` ed estensioni nella versione del decodificatore (lettura L2 di R3): genomi base ed evoluti non hanno mai lo stesso hash | E2, E3 |
| Codice vendorizzato invariato: il `Trader` esteso è un componente nuovo da mantenere | E2 |
| Geni in più (da 0 a 3 per estensione); `N`, `m`, `r`, `T` interi chiedono operatori per geni interi, che R3 non ha | E3 |

### 9.7 Limiti

- Lo **stop mobile** alza lo stop; con un salto verso il basso la chiusura avviene al prezzo dello stop anche se è sopra il massimo della barra (11.4), e il validatore del repository controlla solo `low <= prezzo` (`src/engine/fitnessValidator.js` 54): il rischio, già presente con lo stop fisso, cresce con stop alti.
- Le **statistiche** contano una vittoria o una sconfitta per tutte le posizioni chiuse da una `sell` (`portfolio.js` 223-226) e una per posizione per stop e take profit (313-315): il tasso di successo di regole che accumulano e di regole a posizione unica non è confrontabile (nota per R5).
- `trader_v2.js` di Consilium (2.4) ha quota per ordine e uscita a tempo, ma con margine, una sola posizione e tempo in giorni di calendario: non si riusa.
- Il `Trader` esteso degli script è un modello; la sua implementazione è di E2 se Luca sceglie il livello evoluto.

## 10. Risposte alle dipendenze di R3

| Dipendenza ([codifica, capitolo 8](../genome-encoding/#8-dipendenze-da-r4)) | Risposta | Dove |
|---|---|---|
| R4-1 quota, stop loss, take profit | costanti o geni, con il vincolo `0 < q ≤ 1` finito; valori provvisori di E2, quota definitiva con R5 | [Q12](#q12-quota-investita), [Q13](#q13-stop-loss-e-take-profit), 5 |
| R4-2 omogeneità | R-A è omogenea: 15 geni, S1 conservata; ogni estensione del livello evoluto è in semi-ampiezze o non tocca `s`; nessun termine in unità assolute proposto | 3.1, 9.2 |
| R4-3 agitazione (ATR) | fuori dal livello base nella proposta; nel livello evoluto come stop | [Q15](#q15-atr-e-ingressi-fuori-dalla-somma), 7 |
| R4-4 decisioni durante l'avvio | W1, W2 o W3; la lunghezza `L` è di R6 | [Q14](#q14-decisioni-durante-lavvio), 6 |
| R4-5 ingressi fuori dalla somma (cancelli) | passati a R7 (#23): rompono S4 per quell'ingresso | 7 |
| [codifica, 10.2](../genome-encoding/#102-parametri-e-regole-lasciati-a-e2-ed-e3), punto 1 (avvio) | come R4-4 | 6 |
| 10.2 punto 2 (valori delle costanti) | natura decisa qui (Q12, Q13), valori provvisori di E2, quota definitiva con R5 | 5 |
| per R5 (#9) | CAGR con il tempo in millisecondi (F-code-7); statistiche non confrontabili tra regole che accumulano e no (9.7); la fitness si calcola su acquisti ripetuti, chiusura totale e ordini pendenti | 2.3, 9.7 |

## 11. Esempi

### 11.1 Dataset e domini

I dataset inventati sono generati da `dataset/make-fictitious.mjs`, che li controlla con il validatore del repository (`validateSnapshot`, date in ordine, `low > 0`, massimo e minimo coerenti) e scrive lo SHA-256 di ogni file. F1: salita regolare dello 0,5 % al giorno; F2: prezzo quasi fermo; F3: salita e poi un salto verso il basso all'apertura; F4: come F1 con un picco del massimo alla barra 9.

<!-- out: datasets.md 1 -->
| Dataset | Barre | Prima data | Ultima data | SHA-256 |
|---|---|---|---|---|
| F1 | 14 | 2025-03-03 | 2025-03-20 | 4a48bb1326cf409a5f10779efbbf884a60d13da1137f12836216f5af82eb998f |
| F2 | 12 | 2025-03-03 | 2025-03-18 | b807ae263a9ae5be7bb76c1285646bcf22680dab4c29f492340341235a8377bc |
| F3 | 10 | 2025-03-03 | 2025-03-14 | 030f85d4891a82c1c611237930ba0bec6460b04d5d1f93d34844ca4683cfbe93 |
| F4 | 12 | 2025-03-03 | 2025-03-18 | 491a35a009c51e3da774cb530bc1ace2b6ff0a827818e92b089153809ae869f7 |

**Domini.** Negli esempi 11.2-11.5 il punteggio è **dato** (scritto a mano), non calcolato da un genoma, per isolare regola e `Trader`; il centro è `b` = 0 (soglie 1 e -1), dentro [-2, 2]. Negli esempi 11.6-11.12 i genomi sono G1 di R3, G1 con `w4` = 0 e genomi casuali dall'inizializzazione di R3: `ref/check-domain.mjs` controlla per ognuno i vincoli di R3 (15 geni, ogni peso entro il suo limite di R3, `b` in [-2, 2], memorie in [ln 0,5; ln 50], rapporto tra le memorie delle due distanze in [ln 2; ln 10], somma `τ1 + ρ ≤ ln 50`), per ogni insieme di costanti `0 < q ≤ 1`, `0 < SL ≤ 1`, `TP > 0`, e per ogni estensione gli intervalli di 9.2; respinge tre casi volutamente fuori dominio (`out/check-domain.md`). Le costanti sono K1, K2 o K3 (1.2) dove non è detto altro; il capitale iniziale è 10000 €.

### 11.2 Acquisti ripetuti e vendita totale

F1, punteggio 1,50 dalla barra 1 alla 10, -1,50 alla 11, poi 0. Con K2 (quota 0,10): una posizione nuova a ogni barra, ciascuna con il 10 % del capitale libero rimasto; la `sell` decisa alla barra 11 chiude tutte le 10 posizioni alla barra 12, al prezzo medio. «Stato dopo» è lo stato dopo `buy()` o `sell()` della barra (come in 11.3 e 11.7): un acquisto eseguito in `update` porta il `Trader` a `HOPING`, ma il `buy` deciso nella stessa barra lo riporta a `BUYING`; dopo la vendita lo stato resta `SELLING` fino a un nuovo `buy` (2.2).

<!-- out: examples.md E1-K2 -->
| Barra | Data | Apertura | s | Decisione | Stato dopo | Azioni per posizione | Capitale libero |
|---|---|---|---|---|---|---|---|
| 1 | 2025-03-04 | 10,0500 | 1,50 | `buy` | BUYING | - | 10000,00 |
| 2 | 2025-03-05 | 10,1002 | 1,50 | `buy` | BUYING | 98 | 9006,24 |
| 3 | 2025-03-06 | 10,1508 | 1,50 | `buy` | BUYING | 98 + 88 | 8109,13 |
| 4 | 2025-03-07 | 10,2015 | 1,50 | `buy` | BUYING | 98 + 88 + 79 | 7299,45 |
| 5 | 2025-03-10 | 10,2525 | 1,50 | `buy` | BUYING | 98 + 88 + 79 + 70 | 6578,11 |
| 6 | 2025-03-11 | 10,3038 | 1,50 | `buy` | BUYING | 98 + 88 + 79 + 70 + 63 | 5925,37 |
| 7 | 2025-03-12 | 10,3553 | 1,50 | `buy` | BUYING | 98 + 88 + 79 + 70 + 63 + 56 | 5341,94 |
| 8 | 2025-03-13 | 10,4071 | 1,50 | `buy` | BUYING | 98 + 88 + 79 + 70 + 63 + 56 + 50 | 4818,12 |
| 9 | 2025-03-14 | 10,4591 | 1,50 | `buy` | BUYING | 98 + 88 + 79 + 70 + 63 + 56 + 50 + 45 | 4344,04 |
| 10 | 2025-03-17 | 10,5114 | 1,50 | `buy` | BUYING | 98 + 88 + 79 + 70 + 63 + 56 + 50 + 45 + 41 | 3909,69 |
| 11 | 2025-03-18 | 10,5640 | -1,50 | `sell` | SELLING | 98 + 88 + 79 + 70 + 63 + 56 + 50 + 45 + 41 + 36 | 3526,06 |
| 12 | 2025-03-19 | 10,6168 | 0,00 | `hold` | SELLING | - | 10101,22 |
| 13 | 2025-03-20 | 10,6699 | 0,00 | `hold` | SELLING | - | 10101,22 |

Con K1 (quota 0,99617) la prima posizione prende quasi tutto il capitale, la seconda compra 3 azioni con i 42,71 € rimasti, poi gli acquisti falliscono e lo stato resta `BUYING`.

<!-- out: examples.md E1-K1 -->
| Barra | Data | Apertura | s | Decisione | Stato dopo | Azioni per posizione | Capitale libero |
|---|---|---|---|---|---|---|---|
| 1 | 2025-03-04 | 10,0500 | 1,50 | `buy` | BUYING | - | 10000,00 |
| 2 | 2025-03-05 | 10,1002 | 1,50 | `buy` | BUYING | 983 | 42,71 |
| 3 | 2025-03-06 | 10,1508 | 1,50 | `buy` | BUYING | 983 + 3 | 9,28 |
| 4 | 2025-03-07 | 10,2015 | 1,50 | `buy` | BUYING | 983 + 3 | 9,28 |
| 5 | 2025-03-10 | 10,2525 | 1,50 | `buy` | BUYING | 983 + 3 | 9,28 |
| 6 | 2025-03-11 | 10,3038 | 1,50 | `buy` | BUYING | 983 + 3 | 9,28 |
| 7 | 2025-03-12 | 10,3553 | 1,50 | `buy` | BUYING | 983 + 3 | 9,28 |
| 8 | 2025-03-13 | 10,4071 | 1,50 | `buy` | BUYING | 983 + 3 | 9,28 |
| 9 | 2025-03-14 | 10,4591 | 1,50 | `buy` | BUYING | 983 + 3 | 9,28 |
| 10 | 2025-03-17 | 10,5114 | 1,50 | `buy` | BUYING | 983 + 3 | 9,28 |
| 11 | 2025-03-18 | 10,5640 | -1,50 | `sell` | SELLING | 983 + 3 | 9,28 |
| 12 | 2025-03-19 | 10,6168 | 0,00 | `hold` | SELLING | - | 10319,42 |
| 13 | 2025-03-20 | 10,6699 | 0,00 | `hold` | SELLING | - | 10319,42 |

### 11.3 Ordine pendente e take profit

F4, costanti `q` di K1 (0,99617 arrotondato), `SL` 0,5, `TP` 0,03; punteggio 1,50 alle barre 1-3, poi 0 (`hold`). Alla barra 8 il take profit chiude la posizione da 983 azioni; alla barra 9 l'ordine rimasto in attesa dalla barra 3 compra 961 azioni **senza nessun `buy` deciso dopo la barra 3**, e il picco del massimo fa scattare nello stesso giorno il take profit di quella posizione e della posizione da 3.

<!-- out: examples.md E4 -->
| Barra | Apertura | Massimo | s | Decisione | Stato dopo | Azioni per posizione | Chiusure nella barra | Capitale libero |
|---|---|---|---|---|---|---|---|---|
| 1 | 10,0500 | 10,0902 | 1,50 | `buy` | BUYING | - |  | 10000,00 |
| 2 | 10,1002 | 10,1407 | 1,50 | `buy` | BUYING | 983 |  | 42,71 |
| 3 | 10,1508 | 10,1914 | 1,50 | `buy` | BUYING | 983 + 3 |  | 9,28 |
| 4 | 10,2015 | 10,2423 | 0,00 | `hold` | BUYING | 983 + 3 |  | 9,28 |
| 5 | 10,2525 | 10,2935 | 0,00 | `hold` | BUYING | 983 + 3 |  | 9,28 |
| 6 | 10,3038 | 10,3450 | 0,00 | `hold` | BUYING | 983 + 3 |  | 9,28 |
| 7 | 10,3553 | 10,3967 | 0,00 | `hold` | BUYING | 983 + 3 |  | 9,28 |
| 8 | 10,4071 | 10,4487 | 0,00 | `hold` | BUYING | 3 | take profit, 983 azioni | 10128,96 |
| 9 | 10,4591 | 10,8252 | 0,00 | `hold` | HOPING | - | take profit, 3 azioni; take profit, 961 azioni | 10324,79 |
| 10 | 10,5114 | 10,5534 | 0,00 | `hold` | HOPING | - |  | 10324,79 |
| 11 | 10,5640 | 10,6062 | 0,00 | `hold` | HOPING | - |  | 10324,79 |

Con l'annullamento dell'ordine pendente acceso, lo stato torna `IDLE` alla barra 4 e alla barra 9 non si compra nulla (`out/examples.md`).

### 11.4 Stop fisso e stop mobile

F3, `q` = 1, `SL` 0,05, take profit spento; punteggio 1,50 alla barra 1, poi 0. Acquisto alla barra 2 all'apertura 10,40: stop fisso a 9,8800. Alla barra 7 l'apertura salta a 9,30 e il minimo 9,20 tocca lo stop: la posizione si chiude a 9,8800, **sopra il massimo della barra** (9,40), lo stop «ottimista» di F-code-1. Con lo stop mobile acceso (`α` = 1) lo stop sale con il massimo e la chiusura è a 10,7397; con lo stop mobile spento (`α` = 0) gli stop sono identici al livello base.

<!-- out: examples.md E3 -->
| Barra | Apertura | Massimo | Minimo | Stop, livello base | Stop, stop mobile spento | Stop, stop mobile acceso (α = 1) | Chiusura con stop mobile acceso |
|---|---|---|---|---|---|---|---|
| 1 | 10,2000 | 10,2408 | 10,1592 | - | - | - |  |
| 2 | 10,4000 | 10,4416 | 10,3584 | 9,8800 | 9,8800 | 9,9195 |  |
| 3 | 10,6100 | 10,6524 | 10,5676 | 9,8800 | 9,8800 | 10,1198 |  |
| 4 | 10,8200 | 10,8633 | 10,7767 | 9,8800 | 9,8800 | 10,3201 |  |
| 5 | 11,0400 | 11,0842 | 10,9958 | 9,8800 | 9,8800 | 10,5300 |  |
| 6 | 11,2600 | 11,3050 | 11,2150 | 9,8800 | 9,8800 | 10,7397 |  |
| 7 | 9,3000 | 9,4000 | 9,2000 | - | - | - | stop loss a 10,7397 |
| 8 | 9,3000 | 9,4000 | 9,2000 | - | - | - |  |
| 9 | 9,3000 | 9,4000 | 9,2000 | - | - | - |  |

### 11.5 Limite di posizioni contro regola a due soglie

F2, K2, punteggio che entra ed esce dalla zona alta. R-A compra a ogni barra sopra la soglia e arriva a 4 posizioni; R-C' con `N` = 1 ignora i `buy` quando c'è già una posizione (barre 3, 4 e 6). La `sell` della barra 8 chiude tutto in entrambe. Le colonne «posizioni dopo» contano le posizioni aperte dopo l'aggiornamento del `Trader` alla barra, cioè prima che si esegua la decisione della barra stessa, che si esegue alla barra seguente: per questo alla barra 1 R-A decide `buy` e ha ancora 0 posizioni.

<!-- out: examples.md E2 -->
| Barra | s | R-A: decisione | R-A: posizioni dopo | R-C' con N = 1: decisione | R-C' con N = 1: posizioni dopo | Diversa |
|---|---|---|---|---|---|---|
| 1 | 1,20 | `buy` | 0 | `buy` | 0 |  |
| 2 | 0,50 | `hold` | 1 | `hold` | 1 |  |
| 3 | 1,30 | `buy` | 1 | `hold` | 1 | sì |
| 4 | 1,10 | `buy` | 2 | `hold` | 1 | sì |
| 5 | 0,40 | `hold` | 3 | `hold` | 1 |  |
| 6 | 1,40 | `buy` | 3 | `hold` | 1 | sì |
| 7 | -0,20 | `hold` | 4 | `hold` | 1 |  |
| 8 | -1,20 | `sell` | 4 | `sell` | 1 |  |
| 9 | 0,30 | `hold` | 0 | `hold` | 0 |  |
| 10 | 1,20 | `buy` | 0 | `buy` | 0 |  |
| 11 | 0,00 | `hold` | 1 | `hold` | 1 |  |

### 11.6 Dal genoma all'ordine su ENI

G1 su ENI con K1: il primo `buy` è alla barra 4, il 2016-10-05. La tabella dà ingressi, pesi e contributi (ingressi con 4 decimali; la somma è calcolata con tutti i decimali). Il `buy` si esegue il 2016-10-06 all'apertura di 13,310 €: 746 azioni, capitale libero 41,95 €, stop a 6,6550 €, take profit a 14,0820 €, stato `HOPING`.

<!-- out: examples.md E5 -->
| Ingresso | Peso | Valore il giorno 2016-10-05 | Contributo |
|---|---|---|---|
| x1 distanza veloce | 25,0 | 0,0131 | 0,3271 |
| x2 distanza lenta | 10,0 | 0,0218 | 0,2179 |
| x3 RSI centrato | 0,5 | 0,7774 | 0,3887 |
| x4 distanza dal massimo | 5,0 | -0,0015 | -0,0075 |
| x5 chiusura nella giornata | 1,0 | 0,3625 | 0,3625 |
| x6 volume relativo | 1,0 | -0,0072 | -0,0072 |
| x7 OBV normalizzato | 0,5 | 0,5884 | 0,2942 |
| somma s | | | 1,5757 |

Le 746 azioni si rifanno a mano con la regola di 2.2. Il budget è la quota esatta di K1 per 10000 €, cioè 9961,71 €; 9961,71 / 13,310 dà 748 azioni, ma con 748 e con 747 il valore più tassa e commissione supera il budget, con 746 no (`ref/quantity.mjs`):

<!-- out: quantity.md 2 -->
| n | Valore n × apertura | Tassa 0,1 % | Commissione | Valore e costi | Entro il budget |
|---|---|---|---|---|---|
| 748 | 9955,88 | 9,96 | 18,92 | 9984,75 | no |
| 747 | 9942,57 | 9,94 | 18,89 | 9971,40 | no |
| 746 | 9929,26 | 9,93 | 18,87 | 9958,05 | sì |

Il secondo acquisto, il 2016-10-11, segue la stessa regola con i 41,95 € rimasti: budget 41,78 €, 3 azioni costano troppo, 2 no, e la commissione è il minimo di 2,95 €. L'ultima colonna è il `Trader` vendorizzato, uguale al conto a mano:

<!-- out: quantity.md 1 -->
| Data | Apertura | Capitale libero prima | Budget | n di partenza | n | Valore | Tassa | Commissione | Capitale libero dopo (a mano) | Trader vendorizzato: azioni e capitale libero |
|---|---|---|---|---|---|---|---|---|---|---|
| 2016-10-06 | 13,310 | 10000,00 | 9961,71 | 748 | 746 | 9929,26 | 9,93 | 18,87 | 41,95 | 746; 41,95 |
| 2016-10-11 | 13,460 | 41,95 | 41,78 | 3 | 2 | 26,92 | 0,03 | 2,95 | 12,05 | 2; 12,05 |

### 11.7 Acquisti ripetuti su ENI

G1 su ENI con K1, le barre intorno alla prima volta con 3 posizioni aperte. Alla barra 50 il take profit chiude la posizione grande e libera il capitale; dal giorno dopo ogni `buy` compra di nuovo, prima una posizione grande, poi 2 azioni alla volta; dalla barra 54 gli ordini falliscono e restano in attesa.

<!-- out: examples.md E6 -->
| Barra | Data | s | Decisione | Stato dopo | Azioni per posizione | Capitale libero |
|---|---|---|---|---|---|---|
| 49 | 2016-12-07 | 2,12 | `buy` | BUYING | 732 + 2 | 11,29 |
| 50 | 2016-12-08 | 2,02 | `buy` | BUYING | 2 | 10158,32 |
| 51 | 2016-12-09 | 1,70 | `buy` | BUYING | 2 + 706 | 40,49 |
| 52 | 2016-12-12 | 2,82 | `buy` | BUYING | 706 + 2 | 33,43 |
| 53 | 2016-12-13 | 2,44 | `buy` | BUYING | 706 + 2 + 2 | 0,95 |
| 54 | 2016-12-14 | 1,45 | `buy` | BUYING | 706 + 2 + 2 | 0,95 |
| 55 | 2016-12-15 | 1,77 | `buy` | BUYING | 706 + 2 + 2 | 0,95 |

### 11.8 La barra piatta del 2023-08-15

La barra 1738 di ENI ha massimo uguale al minimo e volume 0. Con la regola di salto, la posizione della chiusura `x5` e il volume relativo `x6` non si aggiornano e restano finiti; il punteggio resta finito e la decisione è `hold` (0 valori non finiti nei 7 ingressi di G1 su tutta la serie).

<!-- out: examples.md E7 -->
| Barra | Data | Massimo - minimo | Volume | x5 | x6 | s | Decisione (R-A) |
|---|---|---|---|---|---|---|---|
| 1736 | 2023-08-10 | 0,168 | 12020615 | 0,1435 | 0,0011 | 1,00 | `hold` |
| 1737 | 2023-08-11 | 0,160 | 8393627 | 0,1298 | -0,2959 | 0,20 | `hold` |
| 1738 | 2023-08-15 | 0,000 | 0 | 0,1298 | -0,2959 | 0,06 | `hold` |
| 1739 | 2023-08-16 | 0,170 | 8472308 | 0,0215 | -0,2355 | -0,36 | `hold` |
| 1740 | 2023-08-17 | 0,238 | 7765319 | 0,0457 | -0,2659 | -0,10 | `hold` |

### 11.9 L'avvio

G1 (memorie con età media 1, 4 e 9, avvio fino a 29 barre) e G1 con `w4` = 0 (l'ingresso con età media 9 non conta: avvio 14), sulle prime 40 barre di ENI con K1. W2 usa `L` = 10 solo come valore d'esempio; la lunghezza vera è di R6.

<!-- out: examples.md E8 -->
| Genoma | Regola d'avvio | Decide dalla barra | buy nelle barre 1-40 | sell nelle barre 1-40 | Prima decisione non hold |
|---|---|---|---|---|---|
| G1 | W1 dalla barra 1 | 1 | 4 | 10 | barra 1, `sell` |
| G1 | W2 con L = 10 (valore d'esempio) | 10 | 2 | 9 | barra 15, `buy` |
| G1 | W3 dal suo avvio | 29 | 0 | 3 | barra 31, `sell` |
| G1z (G1 con w4 = 0) | W1 dalla barra 1 | 1 | 4 | 7 | barra 4, `buy` |
| G1z (G1 con w4 = 0) | W2 con L = 10 (valore d'esempio) | 10 | 2 | 7 | barra 15, `buy` |
| G1z (G1 con w4 = 0) | W3 dal suo avvio | 14 | 2 | 7 | barra 15, `buy` |

### 11.10 Conteggi su tutta la serie

G1 su ENI, 2516 barre decise, nessun rendimento: quante decisioni, quanti acquisti eseguiti, quante posizioni al massimo, con R-A e con R-C' a `N` = 1. Con K2 R-A esegue 363 dei 364 `buy` decisi: l'ultimo è deciso nella barra 2516, l'ultima della serie, e non ha una barra dopo in cui eseguirsi (`out/proposal.md`). Con K1 molti `buy` non si eseguono perché il capitale libero non basta (11.7).

<!-- out: examples.md E9 -->
| Costanti | Regola | buy decisi | sell decisi | hold | acquisti eseguiti | posizioni aperte al massimo |
|---|---|---|---|---|---|---|
| K1 | R-A (base) | 364 | 439 | 1713 | 190 | 3 |
| K1 | R-C' con N = 1 | 103 | 439 | 1974 | 103 | 1 |
| K2 | R-A (base) | 364 | 439 | 1713 | 363 | 34 |
| K2 | R-C' con N = 1 | 64 | 439 | 2013 | 64 | 1 |

### 11.11 Le regole di una prima versione, rifatte

I conteggi di una prima versione di queste misure (R-A contro R-C, R-C', R-E e pausa) rifatti con la quota dichiarata (`ref/alt1.mjs`), G1 su ENI. Con K1:

<!-- out: alt1.md 1 -->
| Regola | buy decisi | acquisti eseguiti | eseguiti senza buy il giorno prima | posizioni aperte al massimo | barre con più di una posizione | acquisti sotto 1552,63 euro |
|---|---|---|---|---|---|---|
| R-A | 364 | 190 | 8 | 3 | 831 | 84 |
| R-C, N = 1 | 103 | 103 | 0 | 1 | 0 | 0 |
| R-C', N = 1 | 103 | 103 | 0 | 1 | 0 | 0 |
| R-E, m = 3 | 118 | 79 | 5 | 3 | 503 | 35 |
| pausa, r = 5 | 136 | 129 | 5 | 3 | 373 | 36 |

Con K2:

<!-- out: alt1.md 2 -->
| Regola | buy decisi | acquisti eseguiti | eseguiti senza buy il giorno prima | posizioni aperte al massimo | barre con più di una posizione | acquisti sotto 1552,63 euro |
|---|---|---|---|---|---|---|
| R-A | 364 | 363 | 0 | 34 | 938 | 363 |
| R-C, N = 1 | 64 | 64 | 0 | 1 | 0 | 64 |
| R-C', N = 1 | 64 | 64 | 0 | 1 | 0 | 64 |
| R-E, m = 3 | 118 | 118 | 0 | 16 | 649 | 118 |
| pausa, r = 5 | 136 | 136 | 0 | 9 | 643 | 136 |

R-C e R-C' con `N` = 1 hanno qui gli stessi conteggi: con `N` = 1 un `buy` si decide solo senza posizioni, cioè con quasi tutto il capitale libero, e nessun acquisto resta in attesa (colonna «eseguiti senza buy il giorno prima» a 0); senza ordini pendenti la `sell` che R-C ignora cambia solo lo stato del `Trader`, non acquisti e posizioni `[lettura dell'autore sui conteggi]`. La «polvere» dipende dalla quota **e** dalla regola. Con K2 **tutti** gli acquisti sono sotto 1552,63 €, con ogni regola: con un decimo del capitale libero ogni ordine è piccolo, e lì la decide la quota. Con K1 R-A ne fa 84 e R-C' con `N` = 1 nessuna: con una quota vicina a 1 la polvere nasce dagli acquisti ripetuti con il capitale avanzato, e lì la decide la regola. Con K3 (11.13) R-A ne fa 47 e R-C' con `N` = 1 nessuna. La conferma R-E riduce l'accumulo (16 posizioni al massimo contro 34). Che R-C' con `N` = 1 tolga «esattamente» gli acquisti piccoli e quelli eseguiti da soli è falso come confronto di insiemi:

<!-- out: alt1.md 3 -->
| Insieme | Barre |
|---|---|
| acquisti di R-A | 190 |
| R-A senza acquisti sotto 1552,63 euro e senza eseguiti senza buy il giorno prima | 100 |
| acquisti di R-C, N = 1 | 103 |
| acquisti di R-C, N = 1 nella stessa barra di un acquisto di R-A | 103 |
| barre del secondo insieme che sono anche acquisti di R-C, N = 1 | 99 |

### 11.12 Simmetrie controllate

`ref/check-symmetry.mjs`, su ENI e F1-F4: ogni riga «deve fallire» mostra che il controllo vede una rottura. I 90 casi di S1 sono G1 e i primi 5 genomi casuali di 9.4, per 5 serie e 3 valori di `k`, con K2; i 15 casi di S4 sono G1 con `w4` = 0 per 5 serie e 3 valori di `τ4`, con K1. In S6 la traccia con K1 si confronta con quelle con K2 e con `q` = 0,3, `SL` = 0,2, `TP` = 0,1 (per `b` = 1,5, 10 casi) e solo con l'ultima (per `b` = -1,5, 5 casi).

<!-- out: check-symmetry.md 1 -->
| Simmetria | Regola | Confronto | Casi | Barre diverse | Atteso |
|---|---|---|---|---|---|
| S1 | R-A | pesi e soglie per k = 2, 4, 0,5 | 90 | 0 | 0 |
| S1 | R-D, delta = 0,5 in semi-ampiezze | pesi e soglie per k = 2, 4, 0,5 | 90 | 0 | 0 |
| S1 | R-C', N = 1 | pesi e soglie per k = 2, 4, 0,5 | 90 | 0 | 0 |
| S1 | R-D, delta = 0,5 in unità assolute | pesi e soglie per k = 2, 4, 0,5 | 90 | 44602 | > 0 (deve fallire) |
| S4 | base R-A | G1 con w4 = 0, tau4 = ln 0,6; ln 20; ln 49 | 15 | 0 | 0 |
| S4 | R-C' N = 1, annullamento, stop mobile alfa = 0,5 | G1 con w4 = 0, tau4 = ln 0,6; ln 20; ln 49 | 15 | 0 | 0 |
| S4 | base con avvio W3 sui pesi non nulli | G1 con w4 = 0, tau4 = ln 0,6; ln 20; ln 49 | 15 | 0 | 0 |
| S4 | base con avvio W3 su tutti i tau | G1 con w4 = 0, tau4 = ln 0,6; ln 20; ln 49 | 15 | 7474 | > 0 (deve fallire) |

S5, pesi tutti nulli (punteggio sempre 0), su ENI:

<!-- out: check-symmetry.md 2 -->
| b | Decisioni | Posizioni aperte al massimo, K1 | Posizioni aperte al massimo, K2 |
|---|---|---|---|
| -1,5 | `buy` | 5 | 50 |
| -1,0 | `hold` | 0 | 0 |
| 0,0 | `hold` | 0 | 0 |
| 1,0 | `hold` | 0 | 0 |
| 1,5 | `sell` | 0 | 0 |

<!-- out: check-symmetry.md 3 -->
| Simmetria | Regola | Confronto | Casi | Barre diverse | Atteso |
|---|---|---|---|---|---|
| S6 | base R-A, pesi nulli, b = 1,5 (vende sempre, non compra mai) | quota, stop loss, take profit cambiati (traccia senza le costanti) | 10 | 0 | 0 |
| S6 | base R-A, pesi nulli, b = -1,5 (compra sempre) | stesse costanti cambiate | 5 | 2555 | > 0 (deve fallire) |

### 11.13 La combinazione proposta: quota del genoma FSM con stop spenti

Le proposte di [Q12](#q12-quota-investita) (a) e [Q13](#q13-stop-loss-e-take-profit) (b) insieme danno le costanti K3: la quota esatta di K1 con `SL` = 1 e `TP` = ∞. `ref/proposal.mjs` le misura su ENI accanto a K1 e K2. Prima G1, con R-A (livello base) e con R-C' a `N` = 1; le ultime tre colonne dicono come si chiudono le posizioni.

<!-- out: proposal.md 1 -->
| Costanti | Regola | buy decisi | acquisti eseguiti | eseguiti senza buy il giorno prima | posizioni aperte al massimo | barre con più di una posizione | acquisti sotto 1552,63 euro | chiusure per stop | per take profit | su segnale |
|---|---|---|---|---|---|---|---|---|---|---|
| K1 | R-A | 364 | 190 | 8 | 3 | 831 | 84 | 0 | 80 | 109 |
| K1 | R-C', N = 1 | 103 | 103 | 0 | 1 | 0 | 0 | 0 | 41 | 61 |
| K2 | R-A | 364 | 363 | 0 | 34 | 938 | 363 | 0 | 0 | 362 |
| K2 | R-C', N = 1 | 64 | 64 | 0 | 1 | 0 | 64 | 0 | 0 | 63 |
| K3 | R-A | 364 | 111 | 0 | 2 | 938 | 47 | 0 | 0 | 110 |
| K3 | R-C', N = 1 | 64 | 64 | 0 | 1 | 0 | 0 | 0 | 0 | 63 |

Con K3 G1 tiene al più 2 posizioni: la prima prende quasi tutto il capitale, la seconda è un acquisto «polvere» con il capitale avanzato, poi gli ordini restano in attesa finché una `sell` li annulla. Senza stop né take profit nessuna chiusura libera capitale, quindi nessun acquisto si esegue da solo (colonna a 0), mentre la polvere resta (47 acquisti su 111); R-C' con `N` = 1 la toglie. Poi G1 e i 20 genomi casuali di 9.4, con R-A:

<!-- out: proposal.md 2 -->
| Costanti | genomi | genomi che comprano | genomi con più di una posizione insieme | posizioni aperte al massimo (il più alto) | acquisti eseguiti | di cui sotto 1552,63 euro |
|---|---|---|---|---|---|---|
| K1 | 21 | 21 | 21 | 4 | 7657 | 3891 |
| K2 | 21 | 21 | 21 | 48 | 23379 | 23379 |
| K3 | 21 | 21 | 21 | 2 | 7059 | 3282 |

Le «barre con più di una posizione» di R-A sono 938 con K2 e con K3, e sono le stesse barre: senza stop né take profit le posizioni si chiudono solo su segnale, nelle stesse barre, e con K3 il secondo acquisto di ogni ingresso riesce sempre con il capitale avanzato, nella stessa barra in cui lo fa K2 (47 ingressi su 47, `out/quantity.md`). Nessuno dei 21 genomi supera 2 posizioni insieme con K3; tutti ne tengono più di una in qualche barra. I numeri non cambiano le proposte: con K3 il confronto con il genoma FSM (K1) cambia solo stop e take profit. Infine, con la quota scritta 0,99617 invece del valore esatto la traccia di R-A (esclusa la quota) cambia in 3 corse su 105 (21 genomi × 5 serie, K1; `out/proposal.md`): per questo la proposta di Q12 dà il valore esatto.

## 12. Che cosa non si è potuto accertare

- **Serializzazione in Consilium** (5): se l'evoluzione di Consilium salva e rilegge i `Trader` in JSON, un take profit infinito scatta subito. Lo accerta E3; per il codice nuovo di SwarmTrader vale il vincolo di Q13 (b) per E2.
- **CAGR in Consilium** (F-code-7): l'effetto del tempo in millisecondi è misurato in SwarmTrader; in Consilium è solo letto nel codice (`portfolio_v2.js` 288-300). Lo accerta R5.
- **Stop sopra il massimo con lo stop mobile** (9.7): mostrato su F3, non misurato su genomi diversi da quelli degli esempi.
- **Fonti** (Riferimenti): [1] e [2] sono letti; [3]-[7] e [9] solo in abstract, scheda o definizione; [8] non letto. Nessuna è usata come prova che una regola guadagni di più.
- **Verifica indipendente e letture simulate:** il ricalcolo da zero in Python (`verify/`) ha riprodotto tabelle, esempi e controlli con 0 differenze nei valori deterministici.

## 13. Domande per Luca

Le domande sono scritte per intero in «In breve»; qui l'elenco, con dove nascono.

| Domanda | Proposta dell'autore | Nasce in |
|---|---|---|
| [Q12 Quota investita](#q12-quota-investita) | (a) costante, la quota esatta del genoma FSM, `q` = 99,61710547935216/100 (1.2) | 5 |
| [Q13 Stop loss e take profit](#q13-stop-loss-e-take-profit) | (b) spenti nella prima evoluzione | 5 |
| [Q14 Decisioni durante l'avvio](#q14-decisioni-durante-lavvio) | (b) W2, `L` di R6 | 6 |
| [Q15 ATR e ingressi fuori dalla somma](#q15-atr-e-ingressi-fuori-dalla-somma) | (b) solo nel livello evoluto, come stop | 7 |
| [Q16 Prime estensioni del livello evoluto](#q16-prime-estensioni-del-livello-evoluto) | (a) accumulo e ordine pendente | 9 |

Già decise da Luca il 2026-12-20: Q-L1 (adattatore = `Trader` esteso), Q-L2 (livello base senza stato) e la nota sulla CAGR passata a R5 (F-code-7). La regola R-A del livello base segue da Q-L2: è l'unica della tabella di 3.2 compatibile con Q2 di R1 alla lettera e con Q5 di R3; Luca la conferma con la scelta finale, registrata nel file del ciclo.

## Glossario

- **Acquisto «polvere»:** acquisto piccolo fatto con il capitale avanzato, sotto 1552,63 €, dove la commissione minima pesa più dello 0,19 %.
- **ATR** (average true range): media dell'ampiezza della barra, contando anche il salto dalla chiusura precedente; misura quanto si agita il prezzo [8].
- **Automa «dentro o fuori»:** regola con due stati, in posizione o fuori; un segnale ripetuto nello stato in cui porta già è ignorato [1]. Qui è R-C con `N` = 1.
- **Avvio:** barre iniziali in cui una media dipende ancora dal primo valore per più del 5 %.
- **Banda morta:** intervallo del segnale in cui non si fa nulla; qui è la zona di attesa tra le soglie.
- **Barra:** un giorno di borsa, con apertura, massimo, minimo, chiusura e volume (numero di azioni scambiate).
- **Capitale libero:** il denaro non investito; la quota si applica a questo, non al patrimonio.
- **CAGR:** rendimento annuo composto, il tasso annuo costante che darebbe lo stesso guadagno totale (F-code-7).
- **Commissione minima:** costo fisso di 2,95 € per ordine, che pesa più dello 0,19 % sotto 1552,63 €.
- **Età media** (di una media esponenziale): quante barre fa, in media, sono stati presi i valori che la compongono, `(1 - c)/c`; il gene `τ` di R3 ne è il logaritmo (6).
- **Genoma FSM:** il genoma fisso di Consilium che SwarmTrader rigioca oggi, una macchina a stati finiti; termine di confronto della strategia nuova.
- **Hash:** l'impronta che identifica un genoma, calcolata dai geni e dalla versione del decodificatore (R3).
- **Isteresi:** la decisione dipende anche dallo stato (dentro o fuori), così non oscilla con il segnale.
- **Livello base / livello evoluto:** la regola R-A sul `Trader` di oggi / regole più ricche su un `Trader` esteso, che con le estensioni spente danno la stessa traccia.
- **Margine:** operare in parte a credito presso l'intermediario, con la possibilità di guadagnare anche dal ribasso; lo usa solo `trader_v2.js` (2.4).
- **OBV normalizzato** (ingresso `x7`): quanta parte del volume recente è stata scambiata in giorni di rialzo (+1 = tutta) o di ribasso (-1); OBV vuol dire «volume in equilibrio» ([catalogo](../genome-indicators-catalog/)).
- **Ordine pendente:** un acquisto deciso che non si è potuto eseguire e resta in attesa nello stato `BUYING`.
- **Parità (E6):** Consilium e SwarmTrader, con lo stesso genoma e la stessa serie, danno le stesse decisioni e le stesse esecuzioni.
- **Plusvalenza:** guadagno realizzato vendendo sopra il prezzo d'acquisto; il `Broker` vi applica una tassa del 26 % (2.3).
- **Portafoglio:** l'insieme delle posizioni aperte.
- **Posizione:** un gruppo di azioni comprate con lo stesso ordine, con il suo prezzo d'ingresso, stop e take profit.
- **Prezzo medio della barra:** `(apertura + massimo + minimo + chiusura)/4`, il prezzo delle vendite su segnale.
- **Quota investita:** frazione del capitale libero spesa a ogni acquisto.
- **RSI centrato** (ingresso `x3`, indice di forza relativa): se negli ultimi giorni hanno prevalso i rialzi (verso +1) o i ribassi (verso -1) ([catalogo](../genome-indicators-catalog/)).
- **Stop loss / take profit:** vendita automatica di una posizione quando il minimo della barra scende alla soglia di perdita, o il massimo sale alla soglia di guadagno.
- **Stop mobile:** stop che sale con il massimo raggiunto dalla posizione e non scende mai.
- **Stop «ottimista»:** lo stop chiude al prezzo della soglia anche quando il prezzo è già saltato più in basso (F-code-1, 11.4).
- **Traccia:** tutto ciò che il `Trader` registra barra per barra (9.1).
- **Trigger di Schmitt:** circuito con due soglie, una per accendersi e una per spegnersi [5].
- **ulp:** la distanza tra un numero in virgola mobile e il successivo; «un ulp sotto» è il numero immediatamente più piccolo.
- **Vendita parziale:** vendere solo una parte delle posizioni aperte.
- **Vendorizzato:** codice copiato da un altro progetto (qui Consilium) nel repository e non modificato.
- **Versione del decodificatore:** l'etichetta di R3 che fissa come i geni diventano decisioni (formule, regola, costanti del `Trader`); cambiarla cambia tutti gli hash.
- **Zona di attesa:** l'intervallo tra le soglie `b - 1` e `b + 1`, dove la decisione è `hold`; la sua semi-ampiezza vale 1.

## Riferimenti al codice

| File | Righe | Che cosa |
|---|---|---|
| `src/vendor/consilium/trader.js` | 12-17, 19-308, 321-448, 467-481, 535-548 | stati; `Broker` con costi, acquisto, vendita, chiusure automatiche; `Trader` con ordini e aggiornamento; CAGR; `isHolding`, `reset` |
| `src/vendor/consilium/portfolio.js` | 7-27, 62-80, 117-164, 195-353 | posizione, stop, take profit, durata, chiave, JSON; aggiunta, vendita totale, chiusure automatiche |
| `src/vendor/consilium/stockStream.js` | 18-34 | `StockData`, tempo, prezzo medio |
| `src/engine/strategy.js` | 4, 36-64 | azioni; `StrategyIndividual` |
| `src/engine/dataTrainer.js` | 15-44, 66 | validatore; tempo in millisecondi |
| `src/engine/fitnessValidator.js` | 41-58 | controlli dei prezzi delle operazioni |
| `src/engine/genome.js` | 18-24, 44-47 | costanti del genoma FSM |

## Riferimenti

- [1] F. Allen, R. Karjalainen, *Using genetic algorithms to find technical trading rules*, Journal of Financial Economics 51, 245-271, 1999. https://www.cs.montana.edu/courses/spring2007/536/materials/Lopez/genetic.pdf — **letto** il 2026-12-20: regola «dentro o fuori», segnale ripetuto nello stesso stato ignorato.
- [2] J. Moody, M. Saffell, *Reinforcement Learning for Trading*, NIPS 11, 917-923, 1998. https://papers.nips.cc/paper_files/paper/1998/file/4e6cd95227cb0c280e99a195be5f6615-Paper.pdf — **letto** il 2026-12-20: posizione precedente come ingresso della decisione, con costi di transazione.
- [3] M. H. A. Davis, A. R. Norman, *Portfolio Selection with Transaction Costs*, Mathematics of Operations Research 15(4), 676-713, 1990 — **solo da citazioni**: regione di non scambio con costi proporzionali.
- [4] A. Dixit, *Entry and Exit Decisions under Uncertainty*, Journal of Political Economy 97(3), 620-638, 1989. https://econpapers.repec.org/RePEc:ucp:jpolec:v:97:y:1989:i:3:p:620-38 — **solo scheda**: costi di entrata e di uscita danno due soglie e una banda d'inazione, motivo dell'estensione «ordine minimo».
- [5] O. H. Schmitt, *A thermionic trigger*, Journal of Scientific Instruments 15(5), 156-158, 1938, DOI 10.1088/0950-7671/15/5/302 — **solo il record del DOI**.
- [6] K. M. Kaminski, A. W. Lo, *When do stop-loss rules stop losses?*, Journal of Financial Markets 18, 234-254, 2014, DOI 10.1016/j.finmar.2013.07.001 — **solo abstract**: contesto per gli stop, nessuna conclusione per questo documento.
- [7] *Chandelier Exit*, StockCharts ChartSchool, https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/chandelier-exit — pagina divulgativa, **letta per la definizione** il 2026-12-20: stop al massimo dall'ingresso meno 3 ATR.
- [8] J. W. Wilder, *New Concepts in Technical Trading Systems*, 1978 — **non letto**; definizione dell'ATR come la riporta [7].
- [9] W. Brock, J. Lakonishok, B. LeBaron, *Simple Technical Trading Rules and the Stochastic Properties of Stock Returns*, Journal of Finance 47(5), 1731-1764, 1992. https://ideas.repec.org/a/bla/jfinan/v47y1992i5p1731-64.html — **solo scheda**: regole a soglia su medie mobili; i dettagli delle bande sono `[fonte da verificare]`.
