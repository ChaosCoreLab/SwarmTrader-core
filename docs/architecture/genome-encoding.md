---
title: "Codifica del genoma a punteggio lineare"
layout: doc
last_verified: 2026-12-17
---

# Codifica del genoma a punteggio lineare

<style>
.doc-content table { display: block; max-width: 100%; overflow-x: auto; }
.doc-content li, .doc-content p { overflow-wrap: anywhere; }
</style>

Questo documento fa parte di **SwarmTrader**, il programma che rigioca giorno per giorno una strategia di compravendita sui prezzi storici di ENI. La strategia nuova, in progettazione, calcola ogni sera un **punteggio**, cioè una somma pesata di 7 **ingressi** (numeri calcolati dai prezzi e dai volumi passati), e lo confronta con due **soglie** per decidere `buy` (compra), `hold` (resta com'è) o `sell` (vendi). I numeri della strategia non si scelgono a mano: li cerca un **algoritmo genetico**, una procedura che prova molte strategie, tiene le migliori, le mescola e le cambia un poco, generazione dopo generazione. Il [catalogo degli indicatori](../genome-indicators-catalog/) ha scelto i 7 ingressi (ricerca R2); questo documento è la ricerca **R3**: dice quali numeri della strategia sono **geni** (i numeri che l'algoritmo genetico fa evolvere), entro quali limiti, come si mescolano e si cambiano senza produrre strategie non valide, e come si riconoscono due strategie che decidono sempre allo stesso modo. Il documento preparava undici scelte, Q1-Q11, con una proposta dell'autore; Luca e Simone le hanno fatte il 2026-12-17, e ora il documento è la **specifica della codifica scelta** per il codice del genoma (E2) e per l'evoluzione (E3). Le alternative restano, come traccia di che cosa si è considerato e perché non si è scelto.

> **Avvertenza.** Gli esempi usano il dataset di 20 giorni **inventato** del catalogo, due piccoli dataset **inventati** apposta (capitolo 12) e geni scelti a mano. Nessun numero dice che una codifica o un operatore «funziona meglio»: i confronti riguardano validità, scala e leggibilità, non i risultati dell'evoluzione.

**Percorso di lettura.** «In breve» (circa 20 minuti) riassume la codifica scelta: i geni con i loro intervalli, i vincoli, gli operatori, l'hash, un esempio completo dai geni all'hash e una tabella delle undici scelte con il loro motivo. Il [capitolo 11](#11-scelte-di-luca-e-simone) dà per ogni scelta il motivo e le opzioni non scelte. I capitoli 1-8 sono la specifica in dettaglio, con le prove; dove una scelta ha cambiato la proposta iniziale lo dicono. Il capitolo 9 contiene gli esempi completi, che servono anche come casi di prova per E2 ed E3. Il [capitolo 12](#12-esempi-per-le-scelte) mostra su dati inventati piccoli che cosa fa ogni scelta (Q2 esclusa, 12.10), circa 20 minuti. Il documento intero richiede circa due ore e mezza.

**Segni usati.** `[ipotesi]` marca un giudizio dell'autore o un fatto senza una fonte letta; `[lettura Ln]` marca una regola che le risposte di Luca e Simone non fissano e che l'autore ha aggiunto e Luca ha confermato il 2026-12-17 (elenco L1-L12 in [10.1](#101-letture-dellautore-confermate)); i numeri tra parentesi quadre, per esempio [3], rimandano ai [Riferimenti](#riferimenti), ognuno con il suo stato (letto, solo abstract, non letto). Decimali con la virgola nel testo, con il punto nel codice. Tutti i numeri vengono da script conservati in `/home/luca/Workspace/swarmtrader-r3-work/` (fuori dal repository; `ref/` gli script, `out/` le uscite). Simboli e sigle sono raccolti nel capitolo 1 ([Sigle](#15-sigle)), i termini nuovi nel [Glossario](#glossario).

## In breve

### Il problema

Ogni sera i 7 ingressi `x1 … x7`, moltiplicati ciascuno per il suo **peso** `w1 … w7`, si sommano nel punteggio `s = w1·x1 + … + w7·x7`. Se `s` è strettamente sopra la **soglia alta** si compra, se è strettamente sotto la **soglia bassa** si vende, altrimenti si resta (con `s` uguale a una soglia si resta); tra le soglie c'è la **zona di attesa**, e metà della sua larghezza è la **semi-ampiezza**. Ogni ingresso contiene una **media esponenziale** (EMA), che ogni giorno si sposta verso il dato nuovo di una frazione `c` tra 0 e 1; l'**età** media dei dati che contiene è `(1 - c)/c` **barre** (giorni di borsa). I primi due ingressi sono la distanza del prezzo da una media con memoria **veloce** e da una con memoria **lenta**; gli altri cinque (RSI centrato, distanza dal massimo che dimentica, chiusura nella giornata, volume relativo, **OBV normalizzato**) sono descritti in 1.3.

La codifica dice quali numeri sono **geni** (quelli che l'algoritmo genetico fa evolvere), entro quali limiti, come **incrocio** (il figlio prende geni dai due genitori) e **mutazione** (piccolo cambiamento casuale) restano validi, e quando due genomi sono «lo stesso»: genomi equivalenti hanno lo stesso **hash**, un'impronta di 64 caratteri, che li segnala senza eliminarli. I 7 ingressi sono sempre tutti presenti (deciso il 2026-11-14).

### La codifica scelta

**15 geni** reali in ordine fisso; una riga per gruppo di geni, con intervallo e motivo della forma.

| Geni | Che cosa sono | Intervallo | Perché questa forma |
|---|---|---|---|
| `w1 … w7` | pesi dei 7 ingressi | da -W_i a +W_i, W_i da 19 a 300 secondo la grandezza tipica dell'ingresso (3.2) | «quanto sposta il punteggio questo ingresso» |
| `b` | centro della zona di attesa: soglie `b + 1` e `b - 1` | da -2 a 2 | nessuna scala comune tra pesi e soglie; alta sempre sopra bassa |
| `τ1`, `τ3 … τ7` | memoria degli ingressi: `τ = ln((1 - c)/c)`, logaritmo dell'età media | da ln 0,5 a ln 50 (età media da 0,5 a 50 barre) | un passo moltiplica l'età media per lo stesso fattore |
| `ρ`, al posto di `τ2` | rapporto tra le memorie delle due distanze, `ρ = ln(età lenta / età veloce)`; il decodificatore calcola `τ2 = τ1 + ρ` | da ln 2 a ln 10 (rapporto da 2 a 10) | la lenta è sempre almeno il doppio della veloce, per costruzione |

Ogni genoma porta anche il suo **passo di mutazione** `σ`, un **meta-gene** salvato con il genoma, fuori dalle decisioni e dall'hash.

**Vincoli.** Ogni gene sta nel suo intervallo, `σ` tra un minimo e un massimo, ogni numero è finito, e **`τ1 + ρ ≤ ln 50`**: la lenta non supera l'età media 50, quindi la veloce arriva al più a 25 barre (con rapporto 2) o a 5 (con rapporto 10).

### Gli operatori

- **Inizializzazione:** ogni gene uniforme nel suo intervallo; `τ1` e `ρ` si estraggono di nuovo insieme finché `τ1 + ρ ≤ ln 50` `[lettura L3]`; passo iniziale uguale per tutti `[lettura L4]`.
- **Incrocio gene per gene:** ogni gene viene da un genitore a caso; poi un controllo di validità, in cui può mancare solo `τ1 + ρ ≤ ln 50`. Se manca si rifanno le estrazioni di tutti i geni `[lettura L5]`, al più N volte, poi si copia il primo genitore `[lettura L6]`, con il suo passo `[lettura L7]`. Passo del figlio: media geometrica dei passi dei genitori.
- **Mutazione:** prima il passo `[lettura L9]` cambia in modo **log-normale**, cioè viene moltiplicato per `e^(λ z)` con `z` gaussiana, e fuori dai suoi limiti si estrae di nuovo `[lettura L8]`; poi ogni gene scelto riceve un passo gaussiano largo `σ` volte l'ampiezza del suo intervallo. Un gene uscito dal suo intervallo si **estrae di nuovo** finché rientra; se manca `τ1 + ρ ≤ ln 50` si estrae di nuovo la coppia `τ1`, `ρ`, anche il gene non scelto `[lettura L10]`.
- **Parametri di E3:** N, passo iniziale, minimo, massimo, velocità di adattamento λ, probabilità di mutazione di ogni gene, e come si combinano gli operatori. Valori provvisori degli esempi `[ipotesi]` `[lettura L11]`: N = 20, passo 0,05 (da 0,005 a 0,2), λ = 0,2582, probabilità 1/15.

In prova, 100000 figli per operatore: 0 non validi (5.2).

**Letture dell'autore, confermate** (regole non fissate dalle risposte; alternative in [10.1](#101-letture-dellautore-confermate)): L1 schema invariato; L2 costanti del `Trader` in `decoder`; L3 coppia `τ1`, `ρ` all'inizio; L4 passo iniziale unico; L5 tutti i geni a ogni tentativo; L6 primo genitore; L7 suo passo; L8 passo fuori limiti; L9 prima il passo; L10 coppia nella mutazione; L11 valori provvisori; L12 motivi di Q3, Q10, Q11. Lasciati a E2, E3, R4 e R6: [10.2](#102-parametri-e-regole-lasciati-a-e2-ed-e3).

### Un esempio dall'inizio alla fine

Il genoma G1 (capitolo 9, Esempio 1) ha pesi 25, 10, 0,5, 5, 1, 1, 0,5, centro `b` = 0 (soglie +1 e -1), `τ1` = 0 (distanza veloce con età media 1 barra), `ρ` = ln 4 = 1,3863, memoria 2,1972 per il massimo che dimentica (età media 9) e 1,3863 per gli altri quattro (età media 4), passo 0,05.

1. **Dai geni alle memorie.** `τ2 = τ1 + ρ` = 1,3863: la lenta ha età media 4.
2. **Dalle memorie agli ingressi.** Il giorno 12 del dataset inventato i 7 ingressi valgono -0,0228; -0,0287; -0,3804; -0,0662; -0,1736; 0,3104; -0,3533.
3. **Dagli ingressi al punteggio.** Ogni contributo è peso per ingresso (25 × (-0,0228) = -0,57); i sette sono -0,57; -0,29; -0,19; -0,33; -0,17; 0,31; -0,18 e la somma è `s` = -1,42.
4. **Dal punteggio alla decisione.** -1,42 è sotto la soglia bassa `b - 1` = -1: `sell`. Sui 20 giorni G1 decide 11 `buy`, 5 `hold`, 4 `sell`.
5. **Dal genoma all'hash.** La forma canonica di G1 è G1 stesso, scritto con le memorie decodificate e senza il passo; ogni numero si scrive con 16 cifre esadecimali e il testo dà l'hash SHA-256 `29ae884bca99df08a94d0a4b018d12f1577f65415d169ef216c4404c63440a0d`, lo stesso con qualunque passo.

### L'hash

**Come si calcola.** Sulla **forma canonica** della forma decodificata (pesi, `b` e le memorie `τ1 … τ7`, con `τ2 = τ1 + ρ`), senza il passo: genomi equivalenti per una simmetria dimostrata diventano identici (per esempio il `τ` di un peso nullo non conta). Ogni numero si scrive con le 16 cifre esadecimali dei suoi 64 bit, poi SHA-256.

**Che cosa garantisce.** Stesso hash vuol dire stesse decisioni su ogni serie, se le calcola lo stesso programma: il riferimento sarà E2, il codice del genoma, in Node; le verifiche indipendenti ricalcolano in Python, dove `c` può differire nell'ultima cifra (1.4). Hanno lo stesso hash anche genomi che differiscono solo nel passo, o che con un peso nullo su una distanza hanno `τ1` e `ρ` diversi ma la stessa memoria utile: decidono uguale (7.1). Il contrario non vale: G5, G1 con il peso 25 cambiato nell'ultima cifra binaria, decide come G1 ma ha un altro hash: l'hash riconosce solo le equivalenze dimostrate. Testo canonico, schema `lin7-a1-v1` `[lettura L1]` e vettori di prova T1-T3 sono quelli della proposta iniziale (7.3).

### Le undici scelte

Luca e Simone hanno risposto tra il 9 e il 17 dicembre 2026, con un criterio comune: partire con un genoma semplice e arricchirlo solo quando l'evoluzione non riesce più a migliorare. Una riga per domanda; opzioni non scelte nel capitolo 11.

| Domanda | Scelta | Motivo | Esempio |
|---|---|---|---|
| Q5 Soglie | centro `b`, soglie `b ± 1` | due soglie libere aggiungono complessità e casi degeneri senza un vantaggio reale | [12.3](#123-q5-soglie-e-scala-comune) |
| Q6 Memoria | `τ` = ln(età media) | un passo cambia l'età media sempre in proporzione; popolazione iniziale equilibrata tra memorie corte e lunghe | [12.4](#124-q6-passo-sulla-memoria) |
| Q1 Azioni senza segnali | permesse, con `b` tra -2 e 2 | passo su `b` più fine (0,2 invece di 0,5) e popolazione iniziale meno sbilanciata | [12.5](#125-q1-decisioni-senza-segnali) |
| Q7 Due memorie | gene `ρ` al posto di `τ2`, rapporto da 2 a 10 | esclude coppie quasi identiche, ammette il MACD 12/26 (rapporto 2,27) | [12.6](#126-q7-due-memorie-vicine) |
| Q8 Limiti | età media da 0,5 a 50 per tutti, W_i ricalcolati: da -14 % a +20 %, più delle «piccole differenze» attese (3.2) | circa una EMA a 100 giorni; provvisorio fino all'avvio di R6 | [12.7](#127-q8-limite-alto-della-memoria) |
| Q9 Incrocio | gene per gene, con controllo di validità | E3 misurerà quanti figli migliorano i genitori; se pochi, confronto con l'incrocio per blocchi | [12.8](#128-q9-figli-di-un-incrocio) |
| Q10 Mutazione | gaussiana, nuova estrazione ai bordi, passo auto-adattivo | direzione casuale; nessun valore fermo sul bordo e passo che si adatta `[lettura L12]` | [12.9](#129-q10-una-mutazione-vicino-al-bordo) |
| Q2 Numeri del `Trader` | costanti provvisorie in E2, nella versione del decodificatore `[lettura L2]` | servono R4 e R5; da valutare una fase con stop loss e take profit spenti e una regolazione a posteriori sui genomi migliori | [12.10](#1210-q2-nessun-esempio) |
| Q3 Genomi quasi uguali | solo hash esatto | basta sapere quali genomi sono certamente uguali `[lettura L12]` | [12.11](#1211-q3-due-genomi-quasi-uguali) |
| Q4 Impronta delle decisioni | nessuna; E3 controlla «stesso hash ⇒ stesse decisioni» | decisioni uguali sui dati di valutazione non bastano: su dati nuovi possono differire | [12.12](#1212-q4-genomi-che-non-decidono-mai) |
| Q11 Numeri nell'hash | esadecimale dei 64 bit | testo uguale in Node e in Python per costruzione `[lettura L12]` | [12.13](#1213-q11-lo-stesso-genoma-in-node-e-in-python) |

**Che cosa non decide R3.** Equazioni di decisione e numeri del `Trader` (R4), fitness (R5), dati di valutazione e **avvio** (R6). L'**avvio** è il numero di barre iniziali in cui una media dipende dal primo valore per più del 5 % `[ipotesi]`: 152 con età media 50. Un termine di R4 in unità assolute riporterebbe a due soglie libere, con un nuovo schema (capitolo 8).

## 1. Che cosa c'è già, simboli e sigle

### 1.1 Rimandi

Il catalogo spiega che cosa sono ingresso, parametro e gene ([«Ingresso, parametro, gene»](../genome-indicators-catalog/#ingresso-parametro-gene)), il punteggio con soglie ([«Il punteggio lineare con soglie»](../genome-indicators-catalog/#il-punteggio-lineare-con-soglie)), la media esponenziale e la sua età media (sezione 2.2), la regola per cui un ingresso con denominatore nullo salta l'aggiornamento (sezione 3.3) e le formule dei 7 ingressi (schede N1, RSI, N9 con la variante N10, N14, N16, N17). La [guida alle forme di genoma](../genome-forms-guide/) spiega incrocio e mutazione con i numeri (sezioni 2.4.3 e 2.4.4). Qui non si ripetono.

### 1.2 Simboli

Una riga per simbolo, con il suo significato; tutti compaiono anche nel testo alla prima occorrenza.

| Simbolo | Significato |
|---|---|
| `x_i` (i da 1 a 7) | valore dell'ingresso i in un giorno |
| `w_i` | peso dell'ingresso i |
| `s` | punteggio, `w1 x1 + … + w7 x7`, sommato in quest'ordine |
| `θ_alta`, `θ_bassa` | soglia alta e soglia bassa, quando sono due geni liberi (Q5 b, c) |
| `h` | semi-ampiezza: metà della distanza tra le soglie, `(θ_alta - θ_bassa)/2` |
| `b` | centro delle soglie misurato in semi-ampiezze; le soglie sono `b + 1` e `b - 1` |
| `c_i` | coefficiente della media esponenziale dell'ingresso i |
| `τ_i` | logaritmo dell'età media, `ln((1 - c_i)/c_i)` |
| `ρ` | logaritmo del rapporto tra l'età media della lenta e quella della veloce, `τ2 - τ1`; è il gene 10, e il decodificatore calcola `τ2 = τ1 + ρ` |
| `W_i` | limite del peso: `w_i` sta tra `-W_i` e `W_i` |
| `σ` | passo di mutazione del genoma (meta-gene), frazione dell'intervallo di ogni gene: il passo sul gene j è `σ (hi[j] - lo[j])` |
| `λ` | velocità di adattamento del passo: una mutazione moltiplica `σ` per `e^(λ z)` |
| `N` | numero massimo di nuove estrazioni dell'incrocio |
| `k` | fattore positivo per cui si moltiplicano pesi e soglie (simmetria S1) |
| `lo[j]`, `hi[j]` | limite basso e alto del gene j |

### 1.3 Gli ingressi

Gli ingressi, nell'ordine fisso della codifica; una riga per ingresso, con la formula del catalogo.

| # | Ingresso | Formula (catalogo) |
|---|---|---|
| 1 | distanza dalla EMA veloce | `x1 = ln(C / EMA(C; c1))` |
| 2 | distanza dalla EMA lenta | `x2 = ln(C / EMA(C; c2))` |
| 3 | RSI centrato | `x3 = EMA0(dC; c3) / EMA0(abs(dC); c3)` |
| 4 | distanza dal massimo che dimentica | `x4 = C / m - 1`, `m = max(H, m * (1 - c4) + C * c4)` |
| 5 | posizione della chiusura nella giornata, in EMA | `x5 = EMA(clv; c5)` |
| 6 | logaritmo del volume relativo | `x6 = ln(V / EMA(V; c6))` |
| 7 | OBV normalizzato | `x7 = EMA0(sgn(dC) * V; c7) / EMA0(V; c7)` |

`C`, `H`, `L`, `V` sono chiusura, massimo, minimo e volume del giorno; `dC` è la variazione della chiusura rispetto al giorno prima; `clv` è la posizione della chiusura tra minimo e massimo del giorno, da -1 a +1; `sgn` è il segno (+1, 0 o -1); `EMA0` è una media avviata da zero (nel rapporto di due `EMA0` con lo stesso `c` l'errore dei primi giorni si cancella; catalogo, sezione 3.2). RSI (*Relative Strength Index*, indice di forza relativa) e OBV (*On-Balance Volume*) sono gli indicatori classici di cui gli ingressi 3 e 7 sono una forma centrata tra -1 e +1; ATR (*Average True Range*, escursione vera media) è la misura dell'agitazione che la risposta D3 b ha tolto dalla somma. Il massimo che dimentica (N10) non era nel codice di R2: è implementato in `ref/indicators.mjs`, riproduce la tabella D4 del catalogo su tutti i 13 giorni ed è controllato contro una formula diretta (scarto relativo massimo 1,5e-13).

*Per chi verifica:* la formula diretta è `m[t]` = massimo, su `j` ≤ `t`, di `(1-c)^(t-j) H[j] + Σ_{k=j+1..t} c (1-c)^(t-k) C[k]`.

### 1.4 Età media e `τ`

Una EMA con coefficiente `c` contiene dati vecchi in media `(1 - c)/c` barre (catalogo, sezione 2.2). Il gene scelto è il suo logaritmo; la formula inversa ridà `c`:

```
tau = ln((1 - c) / c)          eta' media = e^tau barre
c   = 1 / (1 + e^tau)          (in aritmetica esatta)
```

Esempio: `c` = 0,2 ha età media 4 barre e `τ` = ln 4 = 1,3863; `c` = 0,5 ha età media 1 e `τ` = 0. Come le due medie inseguono un salto del prezzo, giorno per giorno: [12.2](#122-come-una-ema-insegue-un-salto).

**Il calcolo esatto di `c` nel decodificatore.** In virgola mobile due scritture uguali in aritmetica esatta non danno gli stessi bit: in Node la forma qui sotto e `1/(1 + e^τ)` differiscono nell'ultima cifra binaria nel 38,4 % dei `τ` dell'intervallo scelto (39,4 % su quello della proposta iniziale; `ref/check-fixes-rho.mjs`, `ref/check-corrections.mjs`). Il decodificatore `lin7-dec-v1` fissa quindi questa forma, con le operazioni in quest'ordine (come `cOfTau` in `ref/indicators.mjs`):

```
se tau >= 0:  e = exp(-tau);  c = e / (1 + e)
altrimenti:   c = 1 / (1 + exp(tau))
```

**Limite: `exp` non dà gli stessi bit in Node e in Python.** Misure di `ref/check-corrections.mjs`, che chiama Python:

- **Che cosa differisce.** Su 200000 `τ` uniformi nell'intervallo della proposta iniziale (da ln 0,5 a ln 100, che contiene quello scelto), `exp(-|τ|)` calcolato con `Math.exp` di Node e con `math.exp` di Python differisce nell'ultima cifra binaria nel 10,1 % dei casi, e `c` calcolato con la forma sopra nel 7,6 %, al più di 2 ultime cifre; sull'intervallo scelto (da ln 0,5 a ln 50) `c` differisce nel 7,2 % di altri 200000 `τ`. Lo stesso può valere per `ln`, usato da tre ingressi, non misurato `[ipotesi]`.
- **Come si è misurato l'effetto.** 200 genomi casuali, ciascuno valutato una volta con i `c` di Node e una con i `c` di Python su tutte le barre di tre serie: il dataset inventato (20 barre), la serie sintetica (3000) e lo snapshot ENI (2517), cioè 5537 barre; 200 genomi × 5537 barre fanno 1107400 valutazioni (un genoma su una barra). Le stesse tre serie servono alle prove del capitolo 6.
- **Che cosa non cambia.** L'hash, perché si calcola sui `τ` e non sui `c`; anche `τ2 = τ1 + ρ` è una sola somma, che Node e Python arrotondano allo stesso modo (IEEE 754): 0 differenze su 200000 somme.
- **Che cosa può cambiare.** I punteggi differiscono nell'ultima cifra nel 18,0 % delle valutazioni. Nessuna decisione e nessuna impronta delle decisioni (l'opzione Q4 b, non scelta) risulta diversa, ma una decisione può cambiare in un giorno in cui il punteggio cade a una o due ultime cifre da una soglia.
- **Che cosa fare.** «Punteggi uguali nei bit» vale dentro uno stesso programma; il programma di riferimento è quello di E2, in Node. Specificare un `exp` proprio, fatto solo di somme e prodotti (che Node e Python arrotondano allo stesso modo), toglierebbe il limite ed è una possibilità per E2 `[ipotesi]`.

### 1.5 Sigle

Una riga per famiglia di sigle: che cosa indica e dove è spiegata.

| Sigla | Che cosa indica | Dove |
|---|---|---|
| R2-R7 | le ricerche dell'epica: R2 indicatori (il catalogo), R3 questa codifica, R4 equazioni di decisione, R5 fitness, R6 protocollo di valutazione, R7 caso di studio Koncorde | glossario |
| E2, E3 | le implementazioni: E2 codice del genoma (issue #12), E3 evoluzione in Consilium (issue #13) | glossario |
| Q1-Q11 | le undici domande e le scelte di Luca e Simone | «In breve», capitolo 11 |
| V1-V6, Vw, Vb, Vs | i vincoli di validità | 3.1 |
| S1-S6 | le simmetrie del punteggio | capitolo 6 |
| R4-1 … R4-5 | le scelte di R4 che toccano la codifica | capitolo 8 |
| A, B, C | i tre approcci di partenza alla codifica | 4.1 |
| G1, P2, F, G3, M, G4, H4, G5, K | i genomi degli esempi | capitolo 9 |
| Z1-Z15 | i genomi degli esempi su dati inventati | capitolo 12 |
| T1-T3 | i vettori di prova dell'hash | 7.3 |
| D3 b, D4 b | due risposte di Luca al catalogo: l'agitazione (ATR normalizzato) esce dalla somma; la distanza dal massimo usa il massimo che dimentica | 1.3, capitolo 9 |
| N1, N9, N10, N14, N16, N17 | codici delle schede del catalogo per gli ingressi 1-2, 4, 5, 6, 7 | 1.1 |

## 2. I geni

### 2.1 La tabella dei geni

Una riga per gene, nell'ordine in cui si scrivono; tutti i geni sono continui (numeri reali), nessuno è intero. La colonna «G1» dà il valore nel genoma d'esempio del capitolo 9; la colonna «Vincoli» dice in quali vincoli del capitolo 3 entra il gene (Vw e Vb sono gli intervalli di pesi e `b`, V1 l'intervallo delle memorie, V2 quello del rapporto, V6 il limite della lenta, Vs quello del passo); V4, «numero finito», vale per tutti. L'ultima riga è il passo di mutazione, che non è un gene di decisione.

| # | Gene | Significato | Intervallo | Origine dell'intervallo | G1 | Vincoli |
|---|---|---|---|---|---|---|
| 1 | `w1` | peso della distanza veloce | [-300, 300] | W = 5 / scala tipica, `[ipotesi]` (3.2) | 25 | Vw |
| 2 | `w2` | peso della distanza lenta | [-300, 300] | come sopra | 10 | Vw |
| 3 | `w3` | peso dell'RSI centrato | [-19, 19] | come sopra | 0,5 | Vw |
| 4 | `w4` | peso della distanza dal massimo | [-300, 300] | come sopra | 5 | Vw |
| 5 | `w5` | peso della chiusura nella giornata | [-36, 36] | come sopra | 1 | Vw |
| 6 | `w6` | peso del volume relativo | [-24, 24] | come sopra | 1 | Vw |
| 7 | `w7` | peso dell'OBV normalizzato | [-22, 22] | come sopra | 0,5 | Vw |
| 8 | `b` | centro delle soglie (alta `b + 1`, bassa `b - 1`) | [-2, 2] | scelta Q1 | 0 | Vb |
| 9 | `τ1` | memoria della EMA veloce | [ln 0,5; ln 50] | scelta Q8, provvisoria fino all'avvio di R6 (3.2) | 0 | V1, V6 |
| 10 | `ρ` | rapporto tra le memorie delle due distanze, in logaritmo: `τ2 = τ1 + ρ` | [ln 2; ln 10] | scelta Q7 | 1,3863 | V2, V6 |
| 11 | `τ3` | memoria dell'RSI | [ln 0,5; ln 50] | come `τ1` | 1,3863 | V1 |
| 12 | `τ4` | memoria del massimo che dimentica | [ln 0,5; ln 50] | come `τ1` | 2,1972 | V1 |
| 13 | `τ5` | memoria della chiusura nella giornata | [ln 0,5; ln 50] | come `τ1` | 1,3863 | V1 |
| 14 | `τ6` | memoria del volume medio | [ln 0,5; ln 50] | come `τ1` | 1,3863 | V1 |
| 15 | `τ7` | memoria dell'OBV normalizzato | [ln 0,5; ln 50] | come `τ1` | 1,3863 | V1 |
| - | `σ` | passo di mutazione, frazione dell'intervallo di ogni gene (meta-gene, Q10) | [0,005; 0,2] `[ipotesi]` | parametro di E3 | 0,05 | Vs |

**Unità.** I pesi sono in «semi-ampiezze per unità di ingresso»: un contributo `w_i * x_i` = 1 sposta il punteggio di metà della zona di attesa. `b` è nella stessa unità. I `τ` e `ρ` sono adimensionali; `e^τ` è in barre (giorni di borsa), `e^ρ` è il rapporto tra l'età media della lenta e quella della veloce. In termini di `c`, ln 0,5 corrisponde a `c` = 0,6667 e ln 50 a `c` = 0,0196. La memoria della lenta, `τ2 = τ1 + ρ`, non è un gene: la calcola il decodificatore e va da ln 1 = 0 a ln 50.

### 2.2 Il conteggio

- **Catalogo: 18 numeri, poi 16.** Il capitolo 6 del catalogo conta 18 numeri per i suoi 8 ingressi (8 pesi, 2 soglie, 7 `c` e la finestra intera N del massimo di 10 giorni). Con le risposte D3 b (l'ATR normalizzato esce dalla somma: -1 peso, -1 `c`) e D4 b (il massimo che dimentica al posto del massimo su N giorni: un `c` invece di N) restano **16** numeri: 7 pesi, 2 soglie, 7 `c`. Il riconteggio lo conferma: il massimo che dimentica ha un solo `c` continuo e nessun ingresso ha un secondo parametro.
- **Forma scelta: 15.** Pesi e soglie moltiplicati per la stessa costante positiva danno le stesse decisioni (simmetria S1, capitolo 6), quindi uno dei 16 numeri non cambia il comportamento: fissare la distanza tra le soglie lo toglie. I gradi di libertà del comportamento sono **al più** 15: sono esattamente 15 solo se i 7 ingressi non hanno combinazioni lineari esatte tra loro e le soglie cadono dove il punteggio arriva, cose non dimostrate `[ipotesi]`.
- **Numeri del `Trader`.** Il motore costruisce il `Trader` (il componente che esegue gli ordini) con quota investita (`buyPercent`), stop loss e take profit (`src/engine/strategy.js`, righe 36-37). Non sono nei 16 del catalogo: se R4 li fa evolvere i geni sono **18**, se li fissa restano costanti fuori dal genoma; per ora E2 usa costanti provvisorie (scelta Q2).
- **Altre scelte di R4** (capitolo 8: isteresi, agitazione, avvio) possono aggiungere da 0 a circa 5 geni oltre ai 3 del `Trader`: in tutto da 15 (forma scelta, nessuna aggiunta) a circa 23 con la forma scelta e a circa 24 con le due soglie libere `[ipotesi]`.
- **Il passo non conta.** Il meta-gene `σ` è salvato con il genoma ma non entra nelle decisioni: non è un gene di decisione e non cambia il conteggio.
- **Genoma attuale (macchina a stati).** `FIXED_GENOME` in `src/engine/genome.js` (righe 13-36) ha 11 numeri reali (4 coefficienti dei filtri, 4 margini, quota investita, stop loss, take profit) più una struttura discreta: 9 stati, 36 transizioni, 135 identificativi di condizione e 1 azione (contati da `ref/facts.mjs`). Le liste di condizioni cambiano lunghezza con la mutazione. Il confronto onesto è quindi «15 numeri reali a lunghezza fissa» contro «11 numeri reali più circa 170 valori discreti a lunghezza variabile».

### 2.3 Un ingresso con peso nullo

Non c'è un gene che spegne un ingresso (risposta di Luca). Se un peso vale esattamente 0, il suo ingresso non conta e il suo `τ` è **irrilevante**: due genomi che differiscono solo in quel `τ` decidono uguale (simmetria S4), e la forma canonica sostituisce quel `τ` con `null`. Per le due distanze conta la memoria decodificata: con `w2` = 0 il gene `ρ` è irrilevante; con `w1` = 0 conta solo `τ2 = τ1 + ρ`, e coppie (`τ1`, `ρ`) diverse con la stessa somma decidono uguale (7.1, Esempio 4). Un peso piccolo ma non nullo **non** rende il `τ` irrilevante: in un giorno con l'ingresso grande può ancora spostare una decisione, e la forma canonica non lo tratta come nullo. Con la mutazione scelta un peso esattamente nullo nasce solo per costruzione (un genoma iniziale scritto a mano), non per caso.

## 3. I vincoli di validità

### 3.1 Elenco e strategie

Un **vincolo di validità** è una condizione senza la quale il genoma non si può valutare, o è ambiguo. Un vincolo si può far rispettare in quattro modi: **nuova estrazione** (il valore uscito si estrae di nuovo, Q10), **riparazione** (si corregge il figlio), **rifiuto** (si scarta il figlio e si ritenta) e **riparametrizzazione** (si scrive il gene in una forma che non può violarlo). La tabella ha una riga per vincolo: che cosa dice, perché serve, come lo fa rispettare la codifica scelta e che cosa si era considerato.

| Vincolo | Che cosa dice | Perché | Come si fa rispettare | Alternative considerate |
|---|---|---|---|---|
| V1 | `τ1` e `τ3 … τ7` nel loro intervallo | `c` = 1 annulla le due distanze e il volume relativo (ingresso sempre 0) e `genome.js` rifiuta `c` ≥ 1 (riga 86); `c` molto piccolo allunga l'avvio | nuova estrazione | riflessione al bordo (proposta iniziale), saturazione al bordo (clamp), rifiuto |
| V2 | `ρ` tra ln 2 e ln 10 | distingue la veloce dalla lenta (simmetria S2) e tiene lontane velocità quasi uguali (S3) | è l'intervallo di un gene, quindi rispettato per costruzione; la veloce è sempre la prima | margine `τ2 - τ1 ≥ ln 2` tra due geni `τ`, con scambio delle distanze e rifiuto (proposta iniziale) |
| V3 | soglia bassa sotto la alta | altrimenti le zone di `buy` e `sell` si sovrappongono | impossibile da violare: le soglie sono `b ± 1` | con due soglie libere: soglie invertite scambiate o rifiutate |
| V4 | ogni gene è un numero finito | un `NaN` rende ogni confronto falso, quindi sempre `hold` (catalogo 3.3) | controllo prima della valutazione e dell'hash, come `assertFinite` in `genome.js` (righe 40-42) | nessuna |
| V5 | numeri che R4 aggiungerà (ad es. stop loss positivo) | dipendono da R4 | da fissare in R4 | - |
| V6 | `τ1 + ρ ≤ ln 50`, calcolato in virgola mobile | la lenta, `τ2 = τ1 + ρ`, non supera il limite alto della memoria | inizializzazione: nuova estrazione della coppia `τ1`, `ρ` `[lettura L3]`; mutazione: nuova estrazione della coppia `[lettura L10]`; incrocio: nuove estrazioni di tutti i geni `[lettura L5]`, al più N, poi copia del primo genitore `[lettura L6]` con il suo passo `[lettura L7]` | nessuna: nasce con il gene `ρ` |
| Vw, Vb | pesi e `b` nei loro intervalli | tengono i passi di mutazione proporzionati | nuova estrazione | riflessione, saturazione |
| Vs | passo `σ` tra minimo e massimo | un passo nullo ferma l'evoluzione, uno enorme la rende casuale | nuova estrazione `[lettura L8]` | saturazione |

Le conseguenze del gene `ρ`, verificate con `ref/check-ops-rho.mjs`:

- **La veloce più lunga.** Con `ρ` ≥ ln 2, V6 dà `τ1` ≤ ln 50 - ln 2 = 3,2189: la memoria veloce arriva al più a 25 barre, e a 5 con `ρ` = ln 10. Nell'inizializzazione il `τ1` più grande su 100000 genomi è 3,2112 (età media 24,81).
- **Il rapporto decodificato.** `τ2` è una somma in virgola mobile, quindi `τ2 - τ1` può differire da `ρ` nell'ultima cifra: su 1000000 coppie uniformi, metà con `ρ` = ln 2, `τ2 - τ1` non è mai sotto ln 2, ma con alcuni `τ1` vicini a 0 sì, di un'ultima cifra (per esempio `τ1` = 0.0019988616974093154 e `ρ` = ln 2 danno 0.6931471805599452; 8189 casi su 1000000 `τ1` presi su scala logaritmica con valore assoluto fino a 0,25, `ref/check-fixes-rho.mjs`). Non conta: il decodificatore usa solo `τ2`.
- **Lo scambio non serve più:** la veloce è la prima in ogni genoma valido; la forma canonica usa ancora S2 quando una distanza ha peso nullo (7.1).

**Scelta Q7 — gene del rapporto.** Il gene `ρ` = ln(età lenta / età veloce) sostituisce `τ2`, con il rapporto tra 2 e 10. Il dato su cui si è scelto è quanto si somigliano le due distanze: la tabella ha una riga per età media della distanza veloce e una colonna per rapporto tra l'età media della lenta e quella della veloce; ogni cella è la correlazione tra `x1` e `x2` sulla serie sintetica (3000 barre, prime 300 escluse come avvio; `ref/check-q7-rho.mjs`), con «-» dove la lenta supererebbe 50 barre.

| eta' media veloce | rapporto 1,25 | rapporto 2 | rapporto 4 | rapporto 10 |
|---|---|---|---|---|
| 1 | 1,00 | 0,97 | 0,87 | 0,66 |
| 4 | 1,00 | 0,95 | 0,82 | 0,61 |
| 25 | 0,99 | 0,95 | - | - |

Con rapporto 1,25 le due distanze sono quasi lo stesso ingresso; con 2 restano molto simili; con 10 si separano di più. Il minimo 2 esclude le coppie quasi identiche e ammette ancora il MACD 12/26 (età medie 5,5 e 12,5, rapporto 2,27). Opzioni non scelte: capitolo 11.

### 3.2 Gli intervalli e da dove vengono

**Memoria.** L'età media va da 0,5 a 50 barre per tutti gli ingressi (scelta Q8), cioè `τ` tra ln 0,5 e ln 50: circa una EMA a 100 giorni. Il limite basso tiene `c` lontano da 1, dove le due distanze e il volume relativo valgono sempre 0. Il limite alto è legato all'**avvio**, il numero di barre prima che il valore iniziale della media pesi meno del 5 % (soglia scelta dall'autore, `[ipotesi]`): 3 barre a età media 0,5, 29 a età media 9, **152** a età media 50, circa 7 mesi di borsa (302 con il limite 100 della proposta iniziale; `ref/scales-rho.mjs`). Il limite è **provvisorio**: R6 fisserà un avvio comune escluso dalla valutazione, e da quello si ricalcolerà il limite alto prima che parta E3. Gli intervalli di Consilium non sono una fonte: il genoma fisso di SwarmTrader ne è fuori (per esempio `iir_price_2` = 0,99 contro un massimo di 0,5 in `individual.js`, righe 195-237).

**Pesi.** W_i = 5 / q_i, dove q_i è il valore assoluto mediano dell'ingresso sulla serie sintetica di R2 (le prime 3000 barre della passeggiata aleatoria di 10000 giorni del catalogo, sezione 5.5, seme 20261018; le prime 300 escluse come avvio), a età media 5 (√(0,5 × 50), il centro in scala logaritmica del nuovo intervallo), arrotondato a due cifre `[ipotesi]`: con W_i un ingresso «tipico» sposta il punteggio fino a 5 semi-ampiezze (fattore 5 scelto dall'autore). Nessun dato ENI entra in questa scelta. La tabella ha una riga per ingresso; le tre colonne q danno il valore tipico dell'ingresso con tre memorie diverse, l'ultima il limite del peso che ne deriva (`ref/scales-rho.mjs`).

| # | Ingresso | q a eta' media 0,5 | q a eta' media 5 | q a eta' media 50 | W = 5/q (2 cifre) |
|---|---|---|---|---|---|
| 1 | distanza EMA veloce | 0,0040 | 0,0166 | 0,0694 | 300 |
| 2 | distanza EMA lenta | 0,0040 | 0,0166 | 0,0694 | 300 |
| 3 | RSI centrato | 0,7538 | 0,2611 | 0,1032 | 19 |
| 4 | distanza dal massimo che dimentica | 0,0090 | 0,0167 | 0,0476 | 300 |
| 5 | chiusura nella giornata (EMA) | 0,3986 | 0,1391 | 0,0455 | 36 |
| 6 | log volume relativo | 0,0755 | 0,2068 | 0,2709 | 24 |
| 7 | OBV normalizzato | 0,6871 | 0,2276 | 0,0920 | 22 |

**Quanto sono cambiati.** I W_i della proposta iniziale erano calcolati al centro dell'intervallo da 0,5 a 100 (età media 7,07); con il centro a 5 le differenze sono da -14 % a +20 %, più grandi delle «piccole differenze» attese nelle risposte. La tabella ha una riga per ingresso: il limite precedente, quello nuovo e la differenza.

| # | W con eta' media 0,5-100 (centro 7,07) | W con eta' media 0,5-50 (centro 5) | differenza |
|---|---|---|---|
| 1 | 250 | 300 | +20 % |
| 2 | 250 | 300 | +20 % |
| 3 | 22 | 19 | -14 % |
| 4 | 260 | 300 | +15 % |
| 5 | 42 | 36 | -14 % |
| 6 | 23 | 24 | +4 % |
| 7 | 25 | 22 | -12 % |

I W_i vengono da una sola serie e vanno letti come «circa»: con 8 semi della stessa serie (semi da 20261018 a 20261025) W1 e W2 vanno da 271 a 316, W4 da 259 a 300, gli altri di ±2 al più, cioè al più il 14 % dal valore della tabella. Un limite più largo o più stretto di un decimo non cambia la logica della codifica, solo le costanti.

**Limite noto dei pesi.** La grandezza tipica di un ingresso cambia molto con la sua memoria: per le distanze di 17,5 volte tra età media 0,5 e 50 (0,0040 contro 0,0694). Con un W_i fisso, quando la memoria rende l'ingresso piccolo anche il peso massimo sposta il punteggio di poco, e dall'altra parte un passo di mutazione del peso lo sposta molto. La tabella ha una riga per ingresso: quanto sposta il punteggio, in semi-ampiezze, un ingresso tipico con il peso al limite (W q) e con un passo di mutazione del peso (0,05 × 2W × q, con il passo iniziale `[ipotesi]`), alle tre memorie.

| # | W q, eta' 0,5 | W q, eta' 5 | W q, eta' 50 | passo, eta' 0,5 | passo, eta' 5 | passo, eta' 50 |
|---|---|---|---|---|---|---|
| 1 | 1,19 | 4,98 | 20,82 | 0,12 | 0,50 | 2,08 |
| 2 | 1,19 | 4,98 | 20,82 | 0,12 | 0,50 | 2,08 |
| 3 | 14,32 | 4,96 | 1,96 | 1,43 | 0,50 | 0,20 |
| 4 | 2,69 | 5,00 | 14,27 | 0,27 | 0,50 | 1,43 |
| 5 | 14,35 | 5,01 | 1,64 | 1,43 | 0,50 | 0,16 |
| 6 | 1,81 | 4,96 | 6,50 | 0,18 | 0,50 | 0,65 |
| 7 | 15,12 | 5,01 | 2,03 | 1,51 | 0,50 | 0,20 |

Sul lato della memoria che rende piccolo l'ingresso, il peso massimo sposta il punteggio da 1,19 a 2,69 semi-ampiezze secondo l'ingresso, quanto dicevano le risposte («1-2 semi-ampiezze»); sull'altro lato un solo passo arriva a 2,08 per le distanze. Il limite resta, **dichiarato**: la codifica non lo corregge, e i rimedi (normalizzare gli ingressi, o esprimere il peso in unità normalizzate rispetto alla memoria) sono scelte di R4.

**Scelta Q8 — intervalli.** Età media da 0,5 a 50 per tutti gli ingressi, W_i ricalcolati come sopra, `b` come Q1. Il limite 50 è provvisorio e va ricalcolato dall'avvio che fisserà R6, prima che parta E3. Opzioni non scelte: capitolo 11.

**Scelta Q1 — segno delle soglie.** `b` tra -2 e 2: le azioni senza segnali restano permesse (con `b` < -1 si compra a punteggio 0, con `b` > 1 si vende). Il limite 2 non è più il fattore 5 dei W_i: l'intervallo più stretto dà un passo di mutazione più fine su `b` (0,2 invece di 0,5 con il passo iniziale), una popolazione iniziale meno sbilanciata ed evita sbilanciamenti molto forti. Opzioni non scelte: capitolo 11.

## 4. Tre modi di scrivere soglie e memoria

### 4.1 Le opzioni

La ricerca è partita da tre approcci. **A** scrive i geni come si leggono (i `c` e due soglie) e ripara i figli dopo gli operatori. **B** riscrive i numeri in una forma che rende i vincoli impossibili da violare. **C** è un ibrido: la memoria come `τ` (da B), pesi leggibili (da A). La codifica scelta è C con il centro `b` e, per la lenta, il gene del rapporto `ρ` (una riparametrizzazione, da B). **Rinormalizzare** vuol dire dividere pesi e soglie per la semi-ampiezza `h`, così che torni 1: con la regola del catalogo non cambia le decisioni (simmetria S1, capitolo 6). La tabella ha una riga per opzione; le colonne dicono quanti geni ha il genoma, quali vincoli vanno gestiti, che cosa fa la forma canonica e su che cosa si calcola l'hash.

| Opzione | Geni | Vincoli da gestire | Forma canonica | Hash |
|---|---|---|---|---|
| **C con centro `b` e gene `ρ`** (scelta: Q5 a, Q6 a, Q7) | 15 | V1 sui `τ`, V6; V2 e V3 impossibili da violare | quasi la forma decodificata stessa (restano S2, S4, S5) | sulla forma decodificata |
| C con centro `b` e due geni `τ` per le distanze (proposta iniziale) | 15 | V1 e il margine `τ2 - τ1 ≥ ln 2`; V3 impossibile | quasi il genoma stesso | sui geni, con lo stesso testo canonico della scelta |
| C con due soglie libere, senza rinormalizzare (Q5 b) | 16 | V1, V2, V3 | divisione per la semi-ampiezza `h`, poi come sopra | stesso testo canonico della scelta |
| C con due soglie, rinormalizzate prima dell'incrocio (Q5 c) | 16 salvati; semi-ampiezza riportata a 1 prima di ogni incrocio | V1, V2, V3 | come Q5 b | come Q5 b |
| A: geni come si leggono, `c` invece di `τ` (Q6 b) | 15 con centro `b`, 16 con due soglie | V1 su `c`, V2, V3 | come la riga della scelta o di Q5 b, con `c` al posto di `τ` | testo diverso (schema diverso) |
| B: pesi e soglie come direzione di lunghezza 1 | 16 salvati, legati dalla lunghezza 1 (15 liberi) | proiezione dopo ogni operatore | quasi il genoma | sui geni |

**B è scartata** come codifica: dopo ogni operatore il vettore dei pesi e delle soglie va riportato a lunghezza 1 (si **proietta**), e la proiezione cambia tutti i pesi quando ne cambia uno; i numeri non si leggono più come pesi; il vantaggio (togliere la scala comune) lo dà già il centro `b` con una sola divisione. La variante di B con soglia alta fissata a 1 e bassa negativa descrive gli stessi comportamenti del centro `b` limitato a [-1, 1] (Q1 b, non scelta), in un'altra scala.

### 4.2 Perché la scala comune non è innocua

Questa sezione riguarda solo le opzioni non scelte Q5 b e c; resta come traccia del perché si è scelto il centro `b`. Con due soglie libere (Q5 b) moltiplicare tutto per `k` > 0 non cambia le decisioni, ma cambia **l'effetto degli operatori**: un passo di mutazione fisso su un peso è un cambiamento relativo piccolo su un genoma «grande» e grande su uno «piccolo», e un incrocio tra due genitori equivalenti a scale diverse mescola numeri incoerenti. La scala diventa un passo di mutazione nascosto. Rinormalizzare ogni genitore prima dell'incrocio (Q5 c) non è neutro: ogni genitore è diviso per il proprio fattore, e gli incroci usuali dipendono dalla scala di ciascun genitore. Il risultato della prova: se i due genitori sono alla stessa scala il figlio non cambia, se sono a scale diverse cambia quasi sempre. In numeri, scalare entrambi i genitori per lo stesso fattore non cambia mai la forma canonica del figlio; scalare solo il secondo la cambia in 16247 casi su 16326 con l'incrocio uniforme, in 20000 su 20000 con quello intermedio e in 14607 su 14607 con BLX-0,5 (i tre incroci sono descritti in 5.3). Il metodo (`ref/check-ops.mjs`): 20000 coppie di genitori a 16 numeri, ciascuno dall'inizializzazione con pesi e soglie moltiplicati per `e^U`, `U` uniforme in [-3; 3]; fattore `k = 2^m`, `m` intero tra -4 e 4 diverso da 0, potenza di 2 per evitare arrotondamenti. Con il centro `b` e semi-ampiezza fissata a 1 il problema non esiste: tutti i genomi sono alla stessa scala.

Il passaggio da due soglie alla forma scelta è `h = (θ_alta - θ_bassa)/2`, `b = ((θ_alta + θ_bassa)/2)/h` e ogni peso diviso per `h`. Vale solo se R4 lascia la regola **omogenea** in pesi e soglie, cioè senza termini fissi che non si moltiplicano insieme a loro (capitolo 8).

**Scelta Q5 — soglie e scala comune.** (a), centro `b` con soglie `b ± 1`: le alternative a due soglie libere aggiungono complessità e casi degeneri senza un vantaggio reale (capitolo 11). Con regola omogenea la forma canonica di (b) e (c) dividerebbe per `h` e darebbe lo stesso testo della scelta (stesso hash, stesse decisioni quasi sempre, non sempre: 7.1); con un termine non omogeneo non divide più (capitolo 8). Se R4 aggiunge un termine fisso in unità assolute, i genomi a 15 geni passano a 16 senza perdita (soglie `b + 1` e `b - 1`, stessi pesi, stessi confronti) con un nuovo schema, quindi con hash nuovi, perché la versione dello schema entra nel testo dell'hash.

### 4.3 Il gene della memoria: `τ` o `c`

Con `c` come gene e un passo fisso (Consilium: ±0,05 e saturazione in [0,01; 1], `individual_v2.js`, righe 203-214), lo stesso passo vale cose diverse: da `c` = 0,99 a 0,94 l'età media passa da 0,0101 a 0,0638 barre, da 0,10 a 0,05 passa da 9 a 19. Con `τ` un passo moltiplica o divide l'età media sempre per lo stesso fattore: con il passo iniziale `σ` = 0,05 `[ipotesi]` il passo su `τ` è 0,2303 e la moltiplica o divide per 1,259. È la mutazione log-normale delle strategie evolutive (una famiglia di algoritmi evolutivi su numeri reali), applicata all'età media: «log-normale» vuol dire che il passo è gaussiano sul logaritmo [2]. Il primo caso è fuori dall'intervallo di V1 (`c` da 0,0196 a 0,6667 con la scelta, 2.1): dentro, con un passo del 5 % dell'intervallo di `c` della proposta iniziale (da 0,0099 a 0,6667), il fattore cambia ancora con la memoria, ma è piccolo sulle memorie corte e grande sulle lunghe (età media 1 → 0,88 o 1,14; 49 → 17,9). Inoltre la saturazione di Consilium ammette `c` = 1 (0,99 + 0,04 diventa 1), che `genome.js` rifiuta.

`τ` «per costruzione» non basta: in virgola mobile `1/(1 + e^τ)` vale esattamente 1 già da `τ` = -36,7369 e `e^τ` va in overflow sopra 709,7827 (in Python solleva un errore invece di dare 0). Servono quindi i limiti di V1, ben dentro questi valori, e la forma stabile della formula.

**La lenta come rapporto.** La proposta iniziale scartava la variante `τ2 = τ1 + e^η` (lenta legata alla veloce) perché con i limiti di V1 il vincolo torna accoppiato e un incrocio che cambia `τ1` sposta anche la lenta. La scelta Q7 adotta una riparametrizzazione dello stesso tipo, `τ2 = τ1 + ρ` con `ρ` limitato direttamente a [ln 2, ln 10], e ne accetta i due costi: il vincolo accoppiato è V6, `τ1 + ρ ≤ ln 50` (3.1), e nell'incrocio la lenta segue la veloce (12.8). In cambio il margine tra le due memorie non si può più violare e lo scambio delle distanze non serve.

**Scelta Q6 — gene della memoria.** (a), `τ` = ln(età media): un passo cambia l'età media sempre in proporzione e la popolazione iniziale è equilibrata tra memorie corte e lunghe (capitolo 11). L'opzione (b), `c` con passo lineare, non è implementata nelle prove: l'unica misura su `c` è la passeggiata con la saturazione di Consilium (5.3). I due schemi avrebbero hash diversi per lo stesso comportamento.

## 5. Gli operatori

### 5.1 Pseudocodice

Il genoma è un vettore di 15 numeri `g[1..15]` = `w1..w7, b, τ1, ρ, τ3..τ7`, più il passo `σ`; `lo[j]`, `hi[j]` sono i limiti del gene `j` e `ln50` il limite alto delle memorie. `u()` è un numero casuale uniforme in [0, 1), `N()` una gaussiana standard. Il generatore degli script è mulberry32 (un generatore di numeri pseudocasuali semplice e riproducibile) con seme dichiarato, lo stesso di R2; gli esempi del capitolo 9 scrivono le estrazioni, quindi non dipendono dal generatore.

In parole: la **nuova estrazione** ripete un passo gaussiano dal valore del genitore finché il risultato sta nell'intervallo; l'**inizializzazione** estrae ogni gene a caso nel suo intervallo e ripete `τ1` e `ρ` insieme finché `τ1 + ρ ≤ ln 50` `[lettura L3]`; l'**incrocio** prende ogni gene da uno dei due genitori, controlla V6 e, se manca, ripete le estrazioni di tutti i geni `[lettura L5]` al più N volte, poi copia il primo genitore `[lettura L6]`, con il suo passo `[lettura L7]`; la **mutazione** cambia prima il passo `[lettura L9]`, in modo log-normale, poi ogni gene con probabilità `pm`, e se manca V6 estrae di nuovo la coppia `τ1`, `ρ` `[lettura L10]`. Nel pseudocodice le righe che applicano una lettura la citano in commento.

```
nuova_estrazione(v, passo, lo, hi):              # Q10
  ripeti: y = v + passo * N()
  finche' y < lo oppure y > hi
  restituisci y

inizializzazione():
  per ogni gene j: g[j] = lo[j] + (hi[j] - lo[j]) * u()
  finche' tau1 + rho > ln50:                     # V6, L3
    tau1 = lo[tau1] + (hi[tau1] - lo[tau1]) * u()
    rho  = lo[rho] + (hi[rho] - lo[rho]) * u()
  g.sigma = sigma0;  restituisci g               # L4

incrocio(p1, p2):                                # Q9, un figlio
  ripeti al piu' 1 + N volte:
    per ogni gene j: f[j] = p1[j] se u() < 0.5, altrimenti p2[j]  # L5
    se f.tau1 + f.rho <= ln50:                   # V6
      f.sigma = sqrt(p1.sigma * p2.sigma);  restituisci f
  restituisci copia(p1)                          # L6, L7

mutazione(g, pm):                                # Q10
  ripeti: sigma = g.sigma * exp(lambda * N())    # L9: prima il passo
  finche' sigma < sigma_min oppure sigma > sigma_max   # L8
  h = copia(g);  h.sigma = sigma
  per j = 1..15, in quest'ordine:
    se u() < pm:
      h[j] = nuova_estrazione(g[j], sigma * (hi[j] - lo[j]), lo[j], hi[j])
  finche' h.tau1 + h.rho > ln50:                 # V6, L10
    per j in (tau1, rho):
      h[j] = nuova_estrazione(g[j], sigma * (hi[j] - lo[j]), lo[j], hi[j])
  restituisci h
```

**Parametri.** Il numero N di nuove estrazioni dell'incrocio e i parametri del passo (valore iniziale `sigma0`, minimo `sigma_min`, massimo `sigma_max`, velocità di adattamento `lambda`) sono di E3, come la probabilità `pm`, la dimensione della popolazione e la selezione; E3 decide anche se mutare tutti i geni (`pm` = 1) o ciascuno con una probabilità. Gli script usano valori provvisori `[ipotesi]` `[lettura L11]`: N = 20, `sigma0` = 0,05 (il passo del 5 % della proposta iniziale, come `individual.js` di Consilium, righe 271-275), `sigma_min` = 0,005, `sigma_max` = 0,2, `lambda` = 1/√15 = 0,2582 (la regola 1/√n delle strategie evolutive con n = 15 geni [2]). Con `σ` = 0,05 il passo vale 0,2303 su ogni `τ` (l'età media si moltiplica o divide per 1,259), 0,0805 su `ρ`, 0,20 su `b` e 30 su `w1`; un `z` = 1 moltiplica `σ` per 1,295. Nelle prove di 5.2 `pm` vale 1/15 o 1. Come si combinano gli operatori (probabilità di incrocio, mutazione del figlio dopo l'incrocio, figli per coppia: il pseudocodice ne dà uno) è di E3 ([10.2](#102-parametri-e-regole-lasciati-a-e2-ed-e3)).

**Letture dell'autore.** Dove le risposte non fissano una regola, il pseudocodice ne usa una scelta dall'autore e segnata con il suo numero dell'elenco di [10.1](#101-letture-dellautore-confermate): L3-L10 qui, L11 per i valori provvisori. Tre richiedono una spiegazione:

- **Quale genitore si copia, con quale passo** (L6, L7), quando le N + 1 estrazioni dell'incrocio falliscono: il primo, con il suo passo. Il passo copiato non è la media geometrica dei passi dei genitori che Q9 dà al figlio; l'alternativa è dare anche alla copia la media geometrica. L'effetto pratico è quasi nullo: in ogni tentativo `τ1` e `ρ` vengono dallo stesso genitore valido con probabilità 1/2, quindi la ricaduta ha probabilità al più 2^-21 = 4,8e-7 con N = 20; in più, con due genitori validi delle due combinazioni miste di `τ1` e `ρ` al più una manca V6 (in aritmetica esatta; in virgola mobile salvo somme a un'ultima cifra da ln 50), e il limite scende a 0,25^21 = 2,3e-13 (0 coppie con entrambe le combinazioni invalide su 1000000 genitori vicini al limite; 0 ricadute su 100000 incroci; `ref/check-fixes-rho.mjs`, `ref/check-ops-rho.mjs`).
- **Il passo fuori dai limiti** (L8) si estrae di nuovo, come i geni (la regola di Q10 applicata anche al meta-gene; il troncamento è scartato per i geni).
- **V6 nella mutazione** (L10) si fa rispettare estraendo di nuovo la **coppia** `τ1`, `ρ`, anche quello dei due che non era stato scelto per la mutazione. Estraendo di nuovo solo i geni mutati la regola può non terminare: da un genitore sull'angolo (`ρ` = ln 2 e `τ1` = 3,2188758248682006, il più grande con `τ1 + ρ ≤ ln 50`) con solo `ρ` mutato, sono ammessi solo ln 2 e i due numeri binari successivi (una larghezza di 2,2e-16), che una nuova estrazione gaussiana con passo 0,0805 colpisce con probabilità circa 3,3e-15 (`ref/check-fixes-rho.mjs`); dopo 100000 giri il vincolo manca ancora. Con la coppia 10000 mutazioni da quel genitore terminano tutte, con al più 24 giri (`ref/check-ops-rho.mjs`).

### 5.2 Perché producono solo genomi validi

- **Inizializzazione:** ogni gene nasce nel suo intervallo e V6 si ripete finché è rispettato.
- **Incrocio gene per gene:** ogni gene è copiato bit per bit da un genitore valido, quindi sta nel suo intervallo; l'unico vincolo tra due geni, V6, è controllato, e dopo N + 1 tentativi falliti resta una copia del primo genitore `[lettura L6]`, che è valido. Il passo del figlio, media geometrica di due passi nei limiti, è nei limiti.
- **Mutazione:** la nuova estrazione rimette ogni gene e il passo nel loro intervallo senza mai fermarli sul bordo, e V6 si ripete sulla coppia `τ1`, `ρ` finché è rispettato `[lettura L10]`.

Prova su molte estrazioni (`ref/check-ops-rho.mjs`, seme 4712). Ogni genitore è, con probabilità 1/2, un genoma dall'inizializzazione oppure un genitore «sui bordi»: ogni gene su uno dei due estremi del suo intervallo, scelto a caso, il passo sul minimo o sul massimo, e `τ1` spinto al limite di V6 quando la somma lo supererebbe o, con probabilità 1/2, comunque. Una riga per operatore:

```
inizializzazione: figli invalidi 0 su 100000; nuove estrazioni
  di tau1 e rho per V6 47895
incrocio gene per gene: figli invalidi 0 su 100000; primo
  tentativo non valido (V6) 9674; tentativi rifiutati 12874;
  ricadute sulla copia del genitore 0
mutazione pm = 1/15: figli invalidi 0 su 100000; nuove
  estrazioni ai bordi 56044, del passo 50405, per V6 5405
mutazione pm = 1: figli invalidi 0 su 100000; nuove estrazioni
  ai bordi 801480, del passo 49444, per V6 39340
```

Le nuove estrazioni sono frequenti perché metà dei genitori ha geni sui bordi, dove metà dei passi esce. Tra genitori dall'inizializzazione il primo tentativo dell'incrocio manca V6 in 3623 figli su 100000. Un gene ha richiesto al più 20 estrazioni, V6 al più 15 giri. L'inizializzazione ripete `τ1` e `ρ` in 32401 genomi su 100000 (valore atteso 32526), con 47895 nuove estrazioni della coppia in tutto (`ref/check-fixes-rho.mjs`): con la lettura L3 la popolazione iniziale ha quindi meno memorie veloci lunghe di una estrazione uniforme, perché le coppie con `τ1` grande superano più spesso ln 50.

### 5.3 Le alternative e Consilium

La tabella ha una riga per operatore: dove si trova (in Consilium o in letteratura), se da solo rispetta i vincoli e che cosa serve dopo per avere solo figli validi. DEAP e pymoo sono due librerie Python di algoritmi evolutivi. BLX-α estrae ogni gene del figlio in un intervallo un po' più largo di quello tra i due genitori; SBX («incrocio binario simulato») lo estrae vicino ai genitori con una legge che imita l'incrocio dei bit; la mutazione polinomiale limitata estrae il passo da una legge polinomiale scalata sulla distanza dal bordo, che resta nei limiti da sola. Il **riporto nell'intervallo** porta sul bordo un valore uscito di un'ultima cifra. Le righe della proposta iniziale riportano le prove fatte allora, con il margine `τ2 - τ1 ≥ ln 2` tra due geni `τ` (V2 di allora) e l'età media fino a 100.

| Operatore | Dove | Conserva i vincoli? | Che cosa serve dopo |
|---|---|---|---|
| incrocio gene per gene con controllo (scelto, Q9) | Consilium: `individual_v2.js` 161-193, `individual.js` 350-382, `ga_v2.js` 93-126; DEAP `cxUniform` [3] | intervalli sì; V6 no: 9674 figli su 100000 lo mancano al primo tentativo | nuove estrazioni, al più N, poi copia di un genitore: 0 ricadute, 0 invalidi |
| incrocio per blocchi (proposta iniziale) | questo documento | sì, tutti (ogni peso con la sua memoria, le due distanze insieme) | nulla |
| incrocio intermedio, lo stesso peso α per tutti i geni | ricombinazione intermedia delle strategie evolutive [2] | proposta iniziale: 3543 su 100000 escono di un'ultima cifra | riporto nell'intervallo e rifiuto |
| BLX-α, SBX | Deb e Agrawal [1]; DEAP [3], pymoo [4] | no: i figli escono dall'intervallo dei genitori | riflessione o versioni limitate |
| mutazione gaussiana con nuova estrazione e passo auto-adattivo (scelta, Q10) | DEAP `mutGaussian` [3] per il passo; Beyer e Schwefel [2] per il passo auto-adattivo | sì, con la nuova estrazione della coppia per V6 | nulla |
| mutazione gaussiana con riflessione (proposta iniziale) | DEAP `mutGaussian` [3] per il passo | intervalli sì; il margine tra le memorie no | scambio e rifiuto |
| mutazione uniforme con saturazione al bordo | Consilium: `individual_v2.js` 199-279 (±0,05 sui `c`, clamp [0,01; 1]), `ga_v2.js` 128-193 (±0,125) | intervalli sì, ma ammette `c` = 1 | - |
| mutazione polinomiale limitata | Deb; DEAP `mutPolynomialBounded` [3], pymoo [4] | intervalli sì per costruzione; V6 no | nuova estrazione o rifiuto |
| mutazione moltiplicativa sui pesi | - | scartata: un peso non cambia mai segno e uno zero resta zero per sempre | - |

**I bordi senza selezione.** In una passeggiata senza selezione (10000 geni con partenza uniforme, 2000 generazioni, probabilità di mutazione 0,1; `ref/check-ops.mjs` e `ref/check-ops-rho.mjs`), la saturazione di `individual_v2.js` lascia il 3,92 % dei `c` esattamente su un bordo, l'1,85 % esattamente a `c` = 1; la riflessione su `τ` della proposta iniziale lo 0,00 %; la nuova estrazione scelta lo 0,00 %, ma lascia meno valori vicino ai bordi: nel 5 % dell'intervallo vicino a ciascun bordo finisce il 3,81 % e il 3,52 % dei geni, contro il 5,00 % di una distribuzione uniforme. Senza selezione anche il passo si disperde: partendo da 0,05, dopo 2000 mutazioni la mediana è 0,0320, con il 16,65 % dei genomi sotto 0,01 e il 16,90 % sopra 0,1. Sono fatti sugli operatori senza selezione, non previsioni sull'evoluzione; una distorsione della ricerca dovuta alla gestione dei bordi è descritta in letteratura per un altro algoritmo [6, solo abstract].

**Consilium non riconosce i duplicati:** `ga_v2.js` salva ogni figlio con `Genoma.create` (righe 330-336). `db/orm.js` gestisce un errore di unicità sul testo del genoma (`SaveGenoma`, righe 454-504), ma nelle basi dati lette in sola lettura durante questa ricerca il vincolo `UNIQUE` c'è solo in un file vecchio (`db/database.sqlite`), e `SaveGenoma` è usata solo da script manuali.

**Scelta Q9 — incrocio.** Gene per gene, con controllo di validità prima della valutazione; con il gene `ρ` l'unico vincolo che può mancare è V6. Il costo, noto quando si è scelto, è che un peso può finire con una memoria diversa da quella con cui si era evoluto, e con `ρ` anche la lenta cambia quando cambia `τ1` (12.8). In E3 si misura quanti figli migliorano sui genitori; se fossero pochi, si confronta con l'incrocio per blocchi. Opzioni non scelte: capitolo 11.

**Scelta Q10 — mutazione.** Passo gaussiano, quindi con direzione casuale; nuova estrazione ai bordi, confermata da Luca il 2026-12-17 al posto del troncamento sul bordo; passo auto-adattivo, uno per genoma, espresso come frazione dell'intervallo di ciascun gene, mutato in modo log-normale con un minimo e un massimo, salvato con il genoma ed escluso dall'hash. E3 seguirà l'andamento del passo nella popolazione: se crolla presto al minimo, l'evoluzione si ferma troppo presto. Opzioni non scelte: capitolo 11.

## 6. Le simmetrie

Una **simmetria** è una trasformazione dei geni che lascia uguali **tutte** le decisioni su **ogni** serie di barre ammessa dal validatore (`low > 0`, volume ≥ 0; `src/engine/dataTrainer.js`, riga 34). Con la regola di salto del catalogo (un ingresso con denominatore nullo non si aggiorna e tiene il valore precedente, 1.1) e `low > 0` i 7 ingressi sono sempre finiti: è la condizione che S4 e S5 richiedono (controllato su 200 genomi casuali su tutte le barre delle tre serie descritte sotto, in S1: 0 valori non finiti).

**S1 — scala comune** (solo con due soglie libere, Q5 b e c: riguarda solo le opzioni non scelte). Moltiplicare pesi e soglie per `k` > 0 non cambia nessuna decisione, perché `s > θ` equivale a `k s > k θ`; vale anche nei pareggi (`s = θ` resta pareggio). Con `k` < 0 non è una simmetria: le disuguaglianze si invertono e `buy` e `sell` si scambiano. In virgola mobile S1 è **esatta** se `k` è una potenza di 2 e nessun prodotto, somma o soglia scalata va in overflow o nella zona dei numeri subnormali; con `k` = 2^-1000 un esempio costruito passa da `buy` a `hold`. Per gli altri `k` i numeri `k * w` sono arrotondati e la forma canonica di `k g` in genere differisce da quella di `g`.

La tabella confronta 200 genomi casuali `r` a 16 numeri (due soglie libere: genomi dall'inizializzazione con pesi e soglie moltiplicati per `e^U`, `U` uniforme in [-3; 3]; `ref/check-symmetry.mjs`, seme 31337) con le loro copie `k r`, su tutte le barre di tre serie: il dataset inventato (20 barre), la serie sintetica (3000) e lo snapshot ENI (2517, in sola lettura), 5537 barre. Ogni genoma su ogni barra è una valutazione: 200 genomi × 5537 barre = 1107400 valutazioni per fattore. Una riga per fattore `k`; le colonne contano le valutazioni, le decisioni diverse tra `r` e `k r`, quelle tra `r` e la sua forma a 15 geni (divisa per `h`), e su quanti dei 200 genomi l'hash di `k r` differisce da quello di `r`. Nella riga «casuale» ogni genoma ha il suo `k = e^U`, `U` uniforme in [-3; 3]. Da leggere così: con `k` potenza di 2 tutto resta uguale; con `k` non potenza di 2 (3, 0,7, casuale) le decisioni non cambiano ma l'hash sì (ultima colonna), perché i numeri `k * w` sono arrotondati.

| k | valutazioni (genoma × barra) | decisioni diverse tra r e k r | decisioni diverse tra r e la sua forma a 15 geni | hash diversi su 200 genomi |
|---|---|---|---|---|
| 2 | 1107400 | 0 | 0 | 0 |
| 3 | 1107400 | 0 | 0 | 194 |
| 8 | 1107400 | 0 | 0 | 0 |
| 0,5 | 1107400 | 0 | 0 | 0 |
| 2^-20 | 1107400 | 0 | 0 | 0 |
| 0,7 | 1107400 | 0 | 0 | 196 |
| casuale | 1107400 | 0 | 0 | da 197 a 199 |

Con `k` non potenza di 2 una decisione può cambiare solo quando il punteggio cade a ridosso di una soglia: sulle serie provate non succede mai, ma succede in un caso costruito apposta mettendo la soglia sul punteggio. Il caso: 7 pesi uniformi in [-2; 2], 7 ingressi uniformi in [-0,1; 0,1], la soglia alta uguale al punteggio oppure (metà dei casi) appena sopra, di circa un'ultima cifra; la decisione cambia 44132 volte su 200000 con `k` = 3 e 0 volte con `k` = 8. Gli equivalenti con `k` qualsiasi non nascono comunque durante l'evoluzione: nessun operatore scelto moltiplica un genoma per una costante (la sola eccezione è la rinormalizzazione di Q5 c).

**S2 — scambio veloce-lenta.** Scambiare `(w1, τ1)` con `(w2, τ2)` dà lo stesso punteggio, perché `x1` e `x2` sono la stessa formula con lo stesso avvio. È il caso più piccolo del problema delle «convenzioni in competizione» noto nella neuroevoluzione (l'evoluzione di reti neurali): la stessa soluzione scritta in due ordini diversi, che l'incrocio mescola male [5]. È esatta nei bit **solo se le due distanze sono i primi due addendi** della somma, `s = ((0 + w1 x1) + w2 x2) + …`: su ENI 0 punteggi diversi su 503400, mentre scambiare il secondo e il settimo addendo cambia l'ultima cifra in 279871 casi. Il decodificatore fissa quindi l'ordine della somma. Con il gene `ρ` ≥ ln 2 la veloce è sempre la prima per costruzione (V2); la forma canonica usa ancora S2 per i genomi con una distanza di peso nullo (7.1).

**S3 — velocità uguali.** Con `τ1 = τ2` contano solo `w1 + w2`: una retta di genomi equivalenti. `ρ` ≥ ln 2 la esclude; velocità vicine danno genomi **quasi** equivalenti, che la forma canonica non riconosce.

**S4 — peso nullo.** Con `w_i = 0` il `τ_i` non conta: `0 * x = ±0` e `s + (±0) = s` esattamente, se `x_i` è finito (`0 * NaN = NaN`) ed è usato solo nella somma. Su ENI, 50 genomi × 7 ingressi con `τ_i` cambiato: 0 punteggi diversi su 880950. Con S2 insieme: se una sola delle due distanze ha peso non nullo, è indifferente in quale posizione stia (0 punteggi diversi su 125850).

**S5 — tutti i pesi nulli.** Il punteggio è sempre 0 e la decisione è costante: `buy` se `b` < -1, `sell` se `b` > 1, `hold` se -1 ≤ `b` ≤ 1, confini compresi (controllato con `b` = ±1 e con i numeri immediatamente oltre). Il segno di `b + 1` e `b - 1` è esatto in virgola mobile, quindi le tre classi sono esatte.

**S6 — numeri del `Trader` inutili** (solo se R4 li fa evolvere): un genoma che non compra mai ha quota, stop loss e take profit irrilevanti.

**Non riconosciute** (genomi che decidono uguale senza che la forma canonica lo sappia): soglie fuori dal campo che il punteggio raggiunge (alcuni ingressi sono limitati, per esempio l'RSI centrato tra -1 e 1, la distanza dal massimo ≤ 0); genomi che decidono uguale solo sui dati osservati; differenze che contano solo durante l'avvio; ingressi quasi uguali (velocità vicine); combinazioni lineari esatte tra i 7 ingressi, che la regola di conteggio del catalogo (sezione 7.1, punto 2: nessun ingresso che sia esattamente una somma pesata di altri) esclude per le identità note ma che non sono escluse in generale `[ipotesi]`.

## 7. Forma canonica, testo canonico e hash

### 7.1 La regola

La forma canonica serve **solo all'hash** e si calcola sulla **forma decodificata**: i 7 pesi, `b` e le 7 memorie `τ1 … τ7`, con `τ2 = τ1 + ρ` calcolato dal decodificatore; il passo `σ` non entra. Non cambia il genoma che evolve. Per questo il gene `ρ` non cambia la regola, e le regole S2 e S4 restano valide senza modifiche. In parole, nell'ordine: un genoma con un numero non finito non ha hash; un peso -0 diventa 0; se tutti i pesi sono nulli resta solo la classe della decisione costante, scritta come `b` = -2 (sempre `buy`), 2 (sempre `sell`) o 0 (sempre `hold`), senza nessun `τ`; il `τ` di un peso nullo diventa `null`; le due distanze si mettono in ordine di memoria, con un peso nullo che conta come memoria infinita, così una distanza spenta va sempre in seconda posizione (altrimenti due genomi uguali nei bit con l'unica distanza attiva in posizione 1 o 2 avrebbero hash diversi); a pari chiave va per primo il peso minore (serve quando le due memorie sono uguali, caso che `ρ` ≥ ln 2 esclude nei genomi validi ma che la forma canonica deve trattare, o quando i due pesi delle distanze sono entrambi nulli); infine `b` = -0 diventa 0.

```
forma_canonica(g):
  1. se un gene non e' finito: errore (nessun hash)
  2. ogni peso -0 diventa 0
  3. se tutti i pesi sono 0 (S5):
       b = -2 se b < -1;  b = 2 se b > 1;  altrimenti b = 0
       tutti i tau = null;  fine
  4. per ogni i con w_i = 0: tau_i = null                     (S4)
  5. distanze (S2): chiave_i = infinito se w_i = 0, altrimenti tau_i;
     se chiave_1 > chiave_2, oppure chiavi uguali e w1 > w2:
       scambia (w1, tau1) con (w2, tau2)
  6. se b e' -0 diventa 0
```

**Esempio passo per passo** (genoma K, capitolo 9, Esempio 4). K è una forma decodificata che i geni non possono produrre (avrebbe `ρ` negativo): G1 con le due distanze scambiate (pesi 10 e 25, `τ` 1,3863 e 0) e con `w7` = -0 e `τ7` = 3. Passo 2: `w7` diventa 0. Passo 4: `τ7` diventa `null`. Passo 5: la chiave della prima distanza (1,3863) supera quella della seconda (0), quindi le coppie si scambiano e tornano pesi 25 e 10 con `τ` 0 e 1,3863. Il risultato è la forma canonica di G1 con `w7` = 0, con lo stesso hash `d5844680cedf1c2293e3627e76df64351bf247edd77bded965564a7ae67f8f36`; i punteggi dei due genomi sono uguali nei bit.

**Solo per le opzioni non scelte Q5 b e c, da non implementare.** Con le due soglie libere e regola omogenea si dividerebbe prima per `h` (4.2): la forma canonica è la stessa della scelta, e due genomi a 16 numeri che differiscono per un fattore potenza di 2 hanno lo stesso hash. La divisione arrotonda: se il punteggio cade entro l'arrotondamento da una soglia, il genoma a 16 numeri e la sua forma divisa possono decidere diversamente, pur avendo lo stesso hash. Esempio (`ref/check-corrections.mjs`): il genoma A a 16 numeri con i `τ` di G1, pesi `[15.059158984660659, 5.182963606355583, 0.3576984041714715, 4.466249214301612, 1.1598329551603848, 1.350931155513518, 0.3947127508281677]` e soglie `-0.8451122981711758` (alta, uguale al suo punteggio del giorno 12 del dataset inventato) e `-1.9815337736027159` decide `hold` quel giorno; il genoma B, la sua forma divisa scritta con soglie `b + 1` e `b - 1`, ha lo stesso hash e decide `buy`, perché il suo punteggio supera la sua soglia alta di due ultime cifre binarie; negli altri 19 giorni i due genomi decidono uguale (ricalcolato anche in Python). Con la soglia messa esattamente sul punteggio succede in 25103 dei 73043 genomi così costruiti che hanno lo stesso hash della loro forma divisa; sulle tre serie del capitolo 6, con genomi casuali, non è mai successo.

**Che cosa garantisce lo stesso hash.** Con la scelta (Q5 a) due genomi con lo stesso hash hanno la stessa forma decodificata a meno di -0, dei `τ` dei pesi nulli e dello scambio delle due distanze; quindi possono differire nel passo `σ` e, con un peso nullo su una distanza, in `τ1` e `ρ` purché la memoria che conta sia la stessa; per S2, S4 e S5 decidono allo stesso modo su ogni serie, con punteggi uguali nei bit, se li valuta lo stesso programma (1.4). Con le opzioni non scelte Q5 b o c la garanzia sarebbe valsa solo nei giorni in cui il punteggio non cade entro un arrotondamento da una soglia. Non c'è **quantizzazione** (arrotondamento dei numeri a una precisione fissa): l'hash riconosce solo le equivalenze dimostrate (domanda Q3).

### 7.2 Il testo canonico

Ogni numero si scrive come **16 cifre esadecimali minuscole** della sua rappresentazione binary64 (IEEE 754, i 64 bit del numero in virgola mobile) dal byte più significativo al meno significativo (ordine big-endian), dopo aver trasformato -0 in 0. Il testo è un oggetto JSON con le chiavi in quest'ordine e nessuno spazio:

```
{"b":"<b>","decoder":"lin7-dec-v1","schema":"lin7-a1-v1",
"tau":[<7 voci: "<tau_i>" oppure null>],"w":["<w_1>",...,"<w_7>"]}
```

`schema` dice che cosa contiene il testo canonico, cioè la forma decodificata (7 pesi, le 7 memorie come `τ` = logaritmo dell'età media, soglie `b ± 1`), non come sono scritti i geni né i loro intervalli `[lettura L1]`. Per questo il gene `ρ`, i nuovi intervalli e il passo `σ` lasciano lo schema `lin7-a1-v1` e gli hash come prima, come chiede la scelta Q7; la proposta iniziale legava invece la versione dello schema anche agli intervalli (Q8). Geni, intervalli e passo stanno nel formato di salvataggio di E2, che conserva il passo accanto al genoma e fuori dal testo dell'hash; `decoder` dice come i geni diventano decisioni (formule degli ingressi, calcolo di `c` da `τ` nella forma di 1.4, regola di salto, ordine della somma, forma dei confronti `s > b + 1` e `s < b - 1`, e le costanti del `Trader` fuori dal genoma `[lettura L2]`: cambiarle, per esempio per la fase con stop loss e take profit spenti, cambierebbe tutti gli hash). Se cambia una delle due cose, cambia la versione, e genomi uguali con decodificatori diversi non risultano duplicati. L'hash è **SHA-256** [12] dei byte ASCII del testo, in esadecimale minuscolo. In Node: `DataView.setFloat64` e `node:crypto`; in Python: `struct.pack('>d', x).hex()` e `hashlib.sha256`. Servono entrambi perché il genoma girerà in Node (E2, E3), mentre le verifiche indipendenti delle ricerche ricalcolano numeri e hash in Python: gli hash della proposta iniziale sono stati ricalcolati così, 10 su 10 uguali; quelli nuovi della codifica scelta, decodifica compresa, sono stati ricalcolati dalla verifica indipendente e confrontati tra Node e Python con `ref/check-rho.mjs`, che usa il codice Python della verifica. Si consiglia di conservare il testo canonico accanto all'hash, per poter controllare un'eventuale collisione `[ipotesi]`.

Il testo contiene solo stringhe, `null` e chiavi ASCII ordinate, quindi coincide con la forma canonica JSON di RFC 8785 [9] dello stesso oggetto. **Perché non i numeri decimali:** RFC 8785 scrive i numeri con l'algoritmo di ECMAScript [13, letto solo l'indice], e Python non li scrive allo stesso modo. La prima tabella ha una riga per numero, con la scrittura di Node e quella di Python:

| numero | Node `JSON.stringify` | Python `json.dumps` |
|---|---|---|
| 1e-7 | 1e-7 | 1e-07 |
| 0.000001 | 0.000001 | 1e-06 |
| -0.0 | 0 | -0.0 |
| 9007199254740992 | 9007199254740992 | 9007199254740992.0 |
| 1.2345678901234568e20 | 123456789012345680000 | 1.2345678901234568e+20 |
| 0.1 | 0.1 | 0.1 |
| 2.5 | 2.5 | 2.5 |

Le cifre sono le stesse, la forma no: Python sceglie la stringa più corta che ridà il numero [10], Node segue l'algoritmo di ECMAScript [13, non letto], e qui le cifre coincidono solo sugli esempi della tabella. Anche gli arrotondamenti differiscono, un `NaN` passa senza errore (Node lo scrive `null`, Python `NaN`) e un overflow dà 0 in Node e un errore in Python; la seconda tabella ha una riga per operazione, con le funzioni usate (prima quella di Node, poi quella di Python):

| operazione | Node | Python |
|---|---|---|
| 1,25 a 2 cifre (Node `toPrecision(2)`; Python `format(x, ".1e")`) | 1.3 | 1.2e+00 |
| 2,5 a 1 cifra (`toPrecision(1)`; `format(x, ".0e")`) | 3 | 2e+00 |
| arrotondamento di 2,5 all'intero (`Math.round`; `round`) | 3 | 2 |
| NaN in JSON (`JSON.stringify`; `json.dumps`) | null | NaN |
| 1/(1+e^710) (`Math.exp`; `math.exp`) | 0 | OverflowError |

**Scelta Q11 — scrittura dei numeri.** (a), esadecimale dei 64 bit (capitolo 11). L'opzione decimale (b) avrebbe richiesto una funzione Python provata su vettori di prova; esistono implementazioni di JCS, lo schema di RFC 8785, in più linguaggi [11], non provate qui.

### 7.3 Vettori di prova

Un **vettore di prova** è un genoma con il suo testo canonico e il suo hash, scritto qui perché chi implementa in un altro linguaggio possa controllare di ottenere gli stessi caratteri. Ogni vettore dà la forma decodificata (come letterali decimali che Node e Python leggono nello stesso numero binario), il testo canonico (qui spezzato dopo una virgola per l'impaginazione: il testo vero è una riga sola) e l'hash. I tre vettori sono quelli della proposta iniziale: ricalcolati dai geni con `ρ` (`ref/examples-rho.mjs`), danno gli stessi testi e gli stessi hash, perché la forma canonica si calcola sulle memorie decodificate e per T1-T3 la somma `τ1 + ρ` ridà esattamente il `τ2` di allora. T3 contiene i casi delicati: un peso -0, un numero subnormale (5e-324), 1e-7, pareggi decimali (1,25 e 2,5), `τ` sui due bordi dell'intervallo della proposta iniziale (ln 0,5 e ln 100) e le due velocità esattamente al rapporto 2.

**T1** = genoma G1 (capitolo 9; geni `τ1` = 0, `ρ` = ln 4).

```
{"b":"0000000000000000","decoder":"lin7-dec-v1",
"schema":"lin7-a1-v1","tau":["0000000000000000",
"3ff62e42fefa39ef","3ff62e42fefa39ef","400193ea7aad030b",
"3ff62e42fefa39ef","3ff62e42fefa39ef","3ff62e42fefa39ef"],
"w":["4039000000000000","4024000000000000","3fe0000000000000",
"4014000000000000","3ff0000000000000","3ff0000000000000",
"3fe0000000000000"]}
```

SHA-256: `29ae884bca99df08a94d0a4b018d12f1577f65415d169ef216c4404c63440a0d`

**T2** = tutti i pesi nulli, `b` = 0,3, `τ` di G1 (classe `hold`).

```
{"b":"0000000000000000","decoder":"lin7-dec-v1",
"schema":"lin7-a1-v1","tau":[null,null,null,null,null,null,null],
"w":["0000000000000000","0000000000000000","0000000000000000",
"0000000000000000","0000000000000000","0000000000000000",
"0000000000000000"]}
```

SHA-256: `dce8550be5440a988891282a954bbdd489cea70d91feed5506bc68e67d1b33e8`

**T3** = `w` = [1.25, -0, 2.5, 1e-7, 5e-324, -22, 0.1], `b` = 2.5, `τ` = [-0.6931471805599453, 0, 4.605170185988092, 1.25, 2.5, 1e-7, 0.1]; nei geni `τ1` = -0.6931471805599453 e `ρ` = 0.6931471805599453, sul bordo basso, con somma esattamente 0. **Con gli intervalli scelti T3 non è un genoma valido:** `b` = 2,5 è fuori da [-2, 2] e `τ3` = ln 100 è fuori da [ln 0,5; ln 50] (violati Vb e V1). Resta un vettore di prova della scrittura: la forma canonica e il testo non controllano gli intervalli, quindi il suo testo e il suo hash non cambiano. Un'implementazione deve calcolare l'hash anche di genomi fuori dagli intervalli, come T3 e K (Esempio 4), e rifiutarli solo nel controllo di validità.

```
{"b":"4004000000000000","decoder":"lin7-dec-v1",
"schema":"lin7-a1-v1","tau":["bfe62e42fefa39ef",null,
"40126bb1bbb55516","3ff4000000000000","4004000000000000",
"3e7ad7f29abcaf48","3fb999999999999a"],"w":["3ff4000000000000",
"0000000000000000","4004000000000000","3e7ad7f29abcaf48",
"0000000000000001","c036000000000000","3fb999999999999a"]}
```

SHA-256: `32e58bc1ca99c93042f0d886551a8508aac2bddbf1ee377e8b7945cbb97e860f`

La tabella dà, una riga per numero, la scrittura esadecimale dei numeri usati e dei limiti della codifica scelta (ln 0,5 = -0.6931471805599453 tra i numeri di T3; ln 50, ln 10 e ln 2 in fondo); i limiti sono scritti come letterali decimali, non ricalcolati con `ln`, perché la funzione logaritmo può differire nell'ultima cifra tra linguaggi (`ref/check-fixes-rho.mjs`).

| numero | binary64 big-endian |
|---|---|
| 1 | 3ff0000000000000 |
| 0 | 0000000000000000 |
| -0 | 0000000000000000 |
| 0.1 | 3fb999999999999a |
| 1.25 | 3ff4000000000000 |
| 2.5 | 4004000000000000 |
| 1e-7 | 3e7ad7f29abcaf48 |
| 5e-324 | 0000000000000001 |
| -22 | c036000000000000 |
| -0.6931471805599453 | bfe62e42fefa39ef |
| 4.605170185988092 | 40126bb1bbb55516 |
| 1.3862943611198906 | 3ff62e42fefa39ef |
| 3.912023005428146 | 400f4bd2b7ac1baf |
| 2.302585092994046 | 40026bb1bbb55516 |
| 0.6931471805599453 | 3fe62e42fefa39ef |

Le costanti dei limiti, tutte provvisorie per E2: `τ` in [-0.6931471805599453; 3.912023005428146] (ln 0,5 e ln 50), `ρ` in [0.6931471805599453; 2.302585092994046] (ln 2 e ln 10), `b` in [-2; 2], W = [300, 300, 19, 300, 36, 24, 22] (3.2); per il passo `σ` in [0.005; 0.2] e `σ0` = 0.05 `[ipotesi]`.

### 7.4 Che cosa l'hash non fa

- **Non riconosce** le equivalenze del capitolo 6 marcate «non riconosciute», né S1 con fattori che non siano potenze di 2.
- **Non unisce genomi quasi uguali:** due genomi che differiscono nell'ultima cifra binaria di un peso hanno hash diversi anche se decidono uguale su tutti i dati provati (Esempio 5).
- **Segnala, non elimina:** due genomi con lo stesso hash sono duplicati per comportamento (sempre, se valutati dallo stesso programma; con le due soglie libere, non scelte, sarebbe stato quasi sempre, 7.1); se tenerli, eliminarli o ridurne la pressione nella selezione è una scelta di E3 (#13). E3 farà anche un controllo automatico «stesso hash ⇒ stesse decisioni» sulle decisioni della valutazione, senza simulazioni in più (scelta Q4).
- **Il passo non conta:** due genomi che differiscono solo nel passo `σ` hanno lo stesso hash. È coerente con «stesso hash = stesse decisioni», perché il passo non entra nelle decisioni: G1 con passo 0.05 e con passo 0.12 ha lo stesso hash e le stesse decisioni (`ref/examples-rho.mjs`).
- Le collisioni di SHA-256 non sono un rischio pratico; lo diventano se l'hash si accorcia per la visualizzazione (con 8 cifre esadecimali, cioè 32 bit, la probabilità di almeno una collisione arriva al 50 % con 77164 genomi, per il «paradosso del compleanno»).

**Scelta Q3 — genomi quasi uguali.** (a), solo hash esatto (capitolo 11). Per traccia, come si sarebbe calcolata la **chiave di quasi-duplicato** dell'opzione (b), non scelta: lo stesso testo canonico, con lo schema `lin7-a1-v1-near24`, e con ogni numero arrotondato a 24 bit di frazione, cioè 24 cifre binarie dopo il bit implicito della mantissa (25 cifre binarie significative, circa 7,5 cifre decimali; precisione scelta dall'autore, `[ipotesi]`); la chiave si segnala a parte. L'operazione è intera sui 64 bit del numero, come `roundBits` in `ref/genome.mjs`: si tolgono gli ultimi 28 dei 52 bit di frazione arrotondando al pari (un riporto che passa nell'esponente è corretto; -0 e 0 restano 0); un numero subnormale si arrotonda sullo stesso campo, quindi a un multiplo di 2^-1046 (5e-324 diventa 0). La stessa operazione scritta in Python dà gli stessi bit di Node su 20022 valori, compresi quelli dell'Esempio 5 e del vettore T3 (`ref/check-corrections.mjs`). I 24 bit di frazione non vanno confusi con la precisione di un `float32`, che ha 23 bit di frazione: con 23 bit la coppia di numeri vicini a 25 dell'Esempio 5 avrebbe la stessa chiave. Con l'opzione (c) la conversione numero-griglia va specificata, perché i linguaggi arrotondano diversamente i pareggi (in Node `Math.round(2.5)` = 3, in Python `round(2.5)` = 2).

**Scelta Q4 — impronta delle decisioni.** (a), nessuna impronta in R3: decisioni uguali sui dati di valutazione non bastano per trattare due genomi come duplicati, perché su dati nuovi possono decidere diversamente e questa diversità ha valore (capitolo 11). Per traccia, l'opzione (b): un'**impronta di comportamento** sarebbe stata l'hash della sequenza di decisioni del genoma su un insieme di prova fisso e versionato, fuori dai dati di valutazione (per esempio il dataset inventato seguito da 3000 barre della serie sintetica di R2: 3020 barre), al costo di una simulazione in più per genoma. In prova (`ref/fingerprint.mjs`) 600 coppie equivalenti hanno dato 0 incoerenze, 300 coppie di genomi casuali indipendenti 0 impronte uguali, e G1 e G5 hanno hash diversi ma la stessa impronta.

## 8. Dipendenze da R4

R4 (#8) sceglierà le equazioni di decisione. La tabella dice, per ogni sua scelta, che cosa cambia nella codifica; nessuna riga decide per R4. La regola generale: **ogni simmetria usata dalla forma canonica vale solo se R4 la conserva**, e R4 deve dire quali di S1-S6 sopravvivono. Se R4 rompe una simmetria e la forma canonica continua a usarla, l'hash unisce genomi **non** equivalenti, senza alcun errore. Tre termini da sapere: l'**isteresi** usa soglie diverse per entrare e per uscire da una posizione, così la decisione non oscilla da un giorno all'altro; una **saturazione del punteggio** è una funzione che lo limita (per esempio a ±1); un **cancello** (caso di studio R7) è un ingresso che accende o spegne gli altri.

| Scelta di R4 | Opzioni | Effetto sulla codifica |
|---|---|---|
| R4-1 quota investita, stop loss, take profit | costanti; geni | +0 o +3 geni; con geni servono intervalli (V5), passi propri e la simmetria S6; con costanti entrano nella versione del decodificatore `[lettura L2]` |
| R4-2 omogeneità della regola | regola come oggi; isteresi o soglie in più proporzionali alla zona di attesa; termini fissi (isteresi in unità assolute, saturazione del punteggio, soglie costanti) | i primi due conservano S1 e la codifica scelta a 15 geni; i termini fissi rompono S1: la semi-ampiezza torna gene (16) e la forma canonica non divide più |
| R4-3 agitazione (ATR normalizzato) | assente; divisore di un ingresso; fattore del punteggio | non rompe S1; +1 gene per il suo `τ` (più uno per un esponente); un divisore applicato a una sola delle due distanze rompe S2; con peso nullo dell'ingresso diviso anche il `τ` dell'ATR diventa irrilevante (S4 esteso) |
| R4-4 decisioni durante l'avvio | come oggi; regola fissa; gene | 0 o 1 gene (intero o costante); la regola entra nel decodificatore |
| R4-5 ingressi riusati fuori dalla somma (prodotti, «cancelli» di R7) | assenti; presenti | per quell'ingresso S4 non vale più; nuovi geni come righe della tabella |

**Scelta Q2 — numeri del `Trader`.** (a): fino alle decisioni di R4 (e di R5 per la quota investita), E2 usa costanti dichiarate provvisorie, scritte nella versione del decodificatore `[lettura L2]`; da valutare una prima fase con stop loss e take profit disattivati, per misurare il segnale da solo, e una regolazione a posteriori di questi parametri sui genomi migliori (capitolo 11). La riga R4-1 della tabella sopra dice che cosa cambia nella codifica quando R4 deciderà.

## 9. Esempi lavorati

Tutti sul dataset inventato di 20 giorni (catalogo, sezione 1.5); numeri da `ref/examples-rho.mjs` (uscita `out/examples-rho.md`), con la codifica scelta. I geni sono scritti con tutte le cifre, nel formato del codice: punto decimale, `w` i pesi, `b` il centro, `mem` i sette geni di memoria nell'ordine dei geni (`τ1`, `ρ`, `τ3 … τ7`; `ρ` è un rapporto, non una memoria) e `sigma` il passo `σ`; dove serve la forma decodificata, `tau` sono le sette memorie con `τ2 = τ1 + ρ`, e nella forma a due soglie `ta` e `tb` sono la soglia alta e la bassa. I nomi dei genomi (G1, P2, F, G3, M, G4, H4, G5, K) servono solo a ritrovarli nel testo e negli script. Sono genomi validi della codifica scelta, quindi ingressi per E2, G1, P2, F, G3, M e G5. G4 e H4 sono genomi a 16 numeri dell'opzione non scelta Q5 b (H4 ha anche `τ4` fuori dall'intervallo) e K è solo una forma decodificata: servono a provare forma canonica e hash, non come genomi di E2; lo stesso vale per il vettore T3 (7.3).

### Esempio 1 — un genoma completo (G1)

Pesi e soglie del catalogo (sezione 7.5) divisi per `h` = 2 (soglie ±2 → `b` = 0), senza l'ATR normalizzato (che Luca ha tolto dalla somma, risposta D3 b) e con il massimo che dimentica al posto del massimo di 10 giorni (risposta D4 b); memorie dei «parametri dell'esempio» del catalogo, con la lenta scritta come rapporto `ρ` = ln 4 sulla veloce. Una riga per ingresso: il peso, la memoria decodificata come `τ`, e il `c` e l'età media che ne derivano.

| # | Ingresso | peso w | tau decodificato | c = 1/(1+e^tau) | eta' media e^tau (barre) |
|---|---|---|---|---|---|
| 1 | distanza EMA veloce | 25,0 | 0,0000 | 0,5000 | 1,00 |
| 2 | distanza EMA lenta | 10,0 | 1,3863 | 0,2000 | 4,00 |
| 3 | RSI centrato | 0,5 | 1,3863 | 0,2000 | 4,00 |
| 4 | distanza dal massimo che dimentica | 5,0 | 2,1972 | 0,1000 | 9,00 |
| 5 | chiusura nella giornata | 1,0 | 1,3863 | 0,2000 | 4,00 |
| 6 | log volume relativo | 1,0 | 1,3863 | 0,2000 | 4,00 |
| 7 | OBV normalizzato | 0,5 | 1,3863 | 0,2000 | 4,00 |

```
G1.w   = [25, 10, 0.5, 5, 1, 1, 0.5]
G1.b   = 0
G1.mem = [0, 1.3862943611198906, 1.3862943611198906, 2.1972245773362196,
          1.3862943611198906, 1.3862943611198906, 1.3862943611198906]
G1.sigma = 0.05
```

G1 rispetta tutti i vincoli. Il decodificatore dà `τ2` = 0 + 1.3862943611198906 = 1.3862943611198906, esattamente il `τ2` della proposta iniziale, quindi la forma decodificata, i punteggi e l'hash sono quelli di allora. I `c` ricavati sono 0,5, 0,2 e, per il massimo che dimentica, 0,09999999999999998 (non esattamente 0,1, perché `τ` è scritto con 17 cifre). Giorno 12: ingressi -0,0228; -0,0287; -0,3804; -0,0662; -0,1736; 0,3104; -0,3533; contributi (peso per ingresso) -0,57; -0,29; -0,19; -0,33; -0,17; 0,31; -0,18; punteggio -1,42, sotto la soglia bassa -1: `sell`. La tabella ha una riga per giorno, con il punteggio e la decisione.

| Giorno | punteggio s | decisione |
|---|---|---|
| 1 | -0,03 | hold |
| 2 | 1,30 | buy |
| 3 | 1,81 | buy |
| 4 | 2,31 | buy |
| 5 | 2,52 | buy |
| 6 | 2,65 | buy |
| 7 | 2,58 | buy |
| 8 | 2,30 | buy |
| 9 | 1,34 | buy |
| 10 | 0,25 | hold |
| 11 | -0,61 | hold |
| 12 | -1,42 | sell |
| 13 | -1,88 | sell |
| 14 | -2,10 | sell |
| 15 | -1,18 | sell |
| 16 | -0,12 | hold |
| 17 | 0,84 | hold |
| 18 | 1,50 | buy |
| 19 | 1,67 | buy |
| 20 | 1,60 | buy |

11 `buy`, 5 `hold`, 4 `sell`: le decisioni coincidono giorno per giorno con quelle del catalogo (sezione 7.5), anche se due ingressi sono cambiati. Testo canonico e hash: vettore T1 (7.3). G1 con passo 0.12 invece di 0.05 ha lo stesso hash e le stesse decisioni.

### Esempio 2 — un incrocio gene per gene

Secondo genitore P2 (valido; `τ2` decodificato 1.2 + 1.3 = 2.5, lo stesso della proposta iniziale, quindi lo stesso hash di allora, Esempio 5):

```
P2.w   = [10, 30, 1, -5, 2, -1, 1]
P2.b   = 0.5
P2.mem = [1.2, 1.3, 1, 3, 2, 1.5, 2]
P2.sigma = 0.08
```

Estrazioni dei 15 geni, nell'ordine `w1 … w7`, `b`, `τ1`, `ρ`, `τ3 … τ7` (vero = da G1): vero, falso, vero, falso, vero, falso, falso, falso, vero, falso, vero, falso, vero, falso, vero. Figlio F:

```
F.w   = [25, 30, 0.5, -5, 1, -1, 1]
F.b   = 0.5
F.mem = [0, 1.3, 1.3862943611198906, 3, 1.3862943611198906, 1.5,
         1.3862943611198906]
F.sigma = 0.06324555320336758
```

- **Controllo di validità.** `τ1 + ρ` = 0 + 1,3 = 1,3, sotto ln 50 = 3,9120: F è valido al primo tentativo. Con questi due genitori nessuna estrazione può mancare V6: la somma più grande tra le quattro combinazioni di `τ1` e `ρ` è 2,5863. Un incrocio che la manca è in 12.8.
- **Passo.** La media geometrica dei passi dei genitori: √(0,05 × 0,08) = 0,0632.
- **Peso e memoria separati.** F ha la veloce di G1 (età media 1) e il rapporto di P2, quindi una lenta di età media 3,67; il peso `w2` = 30 viene da P2, dove stava con una lenta di età media 12,18. È il costo dell'incrocio gene per gene (Scelta Q9, 5.3).
- **Decisioni e hash.** F decide 11 `buy`, 4 `hold`, 5 `sell`, diverso da G1 solo il giorno 11. Hash `df9d818613bbc106131b6d3a431f3af808ceedcfc509bdedec08a2a0d4e0c52c`.

### Esempio 3 — una mutazione con valori fuori dall'intervallo

Genitore G3 (valido; `τ2` decodificato 1.8):

```
G3.w   = [40, -20, 3, 10, 5, -2, 4]
G3.b   = -0.5
G3.mem = [1, 0.8, 2, 2.5, -0.5, 1, 2]
G3.sigma = 0.05
```

Le estrazioni gaussiane `z` (i valori di `N()` nel pseudocodice) sono scelte a mano per mostrare i casi; mutano il passo, `w1`, `τ1`, `ρ` e `τ5`, gli altri geni restano.

1. **Il passo.** `z` = 1,0: `σ` = 0,05 × e^(0,2582 × 1,0) = 0,0647, dentro i limiti. Con il nuovo passo i passi sui geni sono 38,84 su `w1` (0,0647 × 2 × 300), 0,2981 su ogni `τ` e 0,1042 su `ρ`.
2. **`w1`.** `z` = 0,4: 40 + 38,84 × 0,4 = 55,5352, dentro.
3. **`τ1`.** `z` = 3,0: 1,8943, dentro.
4. **`ρ`.** `z` = -1,5 dà 0,6437, sotto ln 2 = 0,6931: **nuova estrazione**, `z` = 0,5, dà 0,8521, dentro. Il rapporto resta almeno 2 per costruzione.
5. **`τ5`.** `z` = -2,0 dà -1,0962, sotto ln 0,5: **nuova estrazione**, `z` = -0,5, dà -0,6490, dentro. Nessun valore resta sul bordo.
6. **V6.** `τ1 + ρ` = 2,7464 ≤ ln 50: nessuna nuova estrazione della coppia (un caso che la richiede è in 12.9).

```
M.w   = [55.53515529935773, -20, 3, 10, 5, -2, 4]
M.b   = -0.5
M.mem = [1.894275425241214, 0.8520893081548706, 2, 2.5,
         -0.649045904206869, 1, 2]
M.sigma = 0.06472981374732388
```

Hash `cd323e93f59a1fefd5c9be0d8b1c9a6aa03e0f093d401812fc2a8c18d2110fdd`.

### Esempio 4 — genomi equivalenti con lo stesso hash

- **S1 con due soglie libere** (opzione Q5 b, non scelta). G4 = pesi del catalogo [50, 20, 1, 10, 2, 2, 1], soglie 2 e -2, `τ` di G1. Diviso per `h` = 2 dà esattamente la forma decodificata di G1: stesso hash. Moltiplicato per 2 o per 3, stesso hash: qui anche `k` = 3 è esatto, perché i numeri sono interi piccoli (gli esempi scritti a mano sono più «facili» dei genomi veri).
- **S1 con numeri non tondi.** Genoma H4 a 16 numeri della proposta iniziale (dall'inizializzazione di allora con seme 12, pesi e soglie moltiplicati per 0,7); il suo `τ4` = 4.224070267863481 è fuori dall'intervallo scelto (oltre ln 50), ma l'esempio riguarda solo la divisione per `h`:

```
H4.w   = [-74.14718025829643, -148.51637189276516,
          2.468960847984999, 160.6552002830431,
          -20.417030546441673, -15.659252580255268,
          6.860132756410167]
H4.ta  = 1.680912196682766
H4.tb  = 0.28091219668276607
H4.tau = [2.246408197415068, 3.208899713582597,
          -0.5318671493286484, 4.224070267863481,
          1.036440393469206, 2.0369846456317124,
          3.2791114713288794]
```

  H4 ha hash `ace0e266343fc73dc81f1ffdbe083013522fe6e1fa64eaafeb5c3272241d3973`; 2 × H4 ha lo stesso hash; 3 × H4 no, perché 6 degli 8 numeri della forma divisa per `h` differiscono nell'ultima cifra binaria. H4 e 3 × H4 decidono uguale su tutti i 20 giorni (1 `buy`, 19 `sell`).
- **S2.** La forma decodificata di G1 con le coppie veloce-lenta scambiate non viene da nessun genoma di geni (avrebbe `ρ` = -1,3863), ma la forma canonica la riporta a G1: stesso hash e punteggi uguali nei bit.
- **S4.** G1 con `w7` = 0 e `τ7` = ln 4, e con `w7` = -0 e `τ7` = 3: stesso hash (`d5844680cedf1c2293e3627e76df64351bf247edd77bded965564a7ae67f8f36`) e punteggi uguali nei bit; decidono 10 `buy`, 7 `hold`, 3 `sell`.
- **Peso nullo su una distanza, memoria utile uguale.** G1 con `w2` = 0 e `ρ` = ln 4 oppure ln 8 (stesso `τ1`): la lenta non conta, stesso hash (`8876c6aaa3f78fd642112b59a0ceb12b3d0f39952999e5052a8d4063713bcb98`). G1 con `w1` = 0 e (`τ1`, `ρ`) = (0, ln 4) oppure (ln 2, ln 2): la veloce non conta e la lenta è la stessa, `τ2` = 1.3862943611198906 in entrambi; stesso hash (`9471f4674941824409848c7d3208504939c577ffde25bd5c753281bae664e0b2`). In entrambe le coppie i punteggi sono uguali nei bit sul dataset inventato, sulla serie sintetica e sullo snapshot ENI.
- **Forma canonica passo per passo** (7.1). Genoma K, scritto nella forma decodificata = G1 con le due distanze scambiate e `w7` = -0, `τ7` = 3:

```
K.w   = [10, 25, 0.5, 5, 1, 1, -0]
K.b   = 0
K.tau = [1.3862943611198906, 0, 1.3862943611198906,
         2.1972245773362196, 1.3862943611198906,
         1.3862943611198906, 3]
```

  K non viene da nessun genoma di geni (la veloce è in seconda posizione), ma la forma canonica lo riporta a G1 con `w7` = 0 e `τ7` = `null`: stesso hash dell'esempio S4 e punteggi uguali nei bit.

### Esempio 5 — genomi diversi con hash diversi

G5 è G1 con `w1` = 25.000000000000004, il numero binary64 successivo a 25: hash `2379bea21c8aafdc206f82b78b330a0a947d3fade1cf257ba13d8a4f7750816d`, diverso da G1, anche se le decisioni sui 20 giorni sono le stesse. La chiave di quasi-duplicato a 24 bit (opzione Q3 b, non scelta) di G5 è uguale a quella di G1; ma due genomi con `w1` = 25.00000143051147 e 25.000001430511475, due numeri binari consecutivi, hanno chiavi **diverse**, perché cadono ai due lati di un arrotondamento: con 24 bit di frazione i numeri vicini a 25 si arrotondano a multipli di 2^-20, e 25.000001430511475 è esattamente il punto di mezzo `25 + 1,5 · 2^-20`, che al pari va su 25.000001907348633 (`25 + 2^-19`), mentre il numero prima va su 25.000000953674316 (`25 + 2^-20`). P2 (Esempio 2) ha hash `a33e6a16796a148134d62457c5dfdfe3919b19f43a760ee3b40f2aab4b050c7d`.

### Esempio 6 — pesi tutti nulli

Con tutti i pesi nulli e le memorie di G1: `b` = 0,3, `b` = -0,7 e `b` = 1 danno sempre `hold` e lo stesso hash (vettore T2); `b` = -1,5 dà sempre `buy` e un hash diverso, `cc933c9cf3782f53a88aed8f599d84f7ac0e68f57fea50162d5264b79a490bba`. Tutti e quattro i centri sono nell'intervallo scelto [-2, 2].

## 10. Che cosa non si è potuto accertare

- Il limite alto della memoria (età media 50) è provvisorio: aspetta l'avvio di R6. I W_i, con il fattore 5, vengono da una sola serie: con altri semi variano fino al 14 % (3.2). Il passo iniziale, i suoi limiti, la velocità di adattamento e il numero N dell'incrocio sono parametri di E3, con valori provvisori negli esempi (5.1).
- Sono scelte dell'autore anche la soglia del 5 % che definisce l'avvio (3.2) e le dodici letture L1-L12, confermate da Luca il 2026-12-17 (10.1).
- `exp` (e forse `ln`, non misurato) non dà gli stessi bit in Node e in Python (1.4): l'hash non ne dipende, ma punteggi e decisioni vicine a una soglia sono garantiti uguali solo dentro uno stesso programma. La somma `τ1 + ρ` del decodificatore è invece un'operazione IEEE 754 arrotondata allo stesso modo nei due linguaggi.
- Che i 7 ingressi non abbiano combinazioni lineari esatte tra loro (quindi che i gradi di libertà siano proprio 15): non dimostrato.
- Quante decisioni cambierebbe S1 con fattori non potenze di 2 su dati lunghi diversi da quelli provati: sulle tre serie nessuna, ma il caso costruito mostra che è possibile (riguarda solo le due soglie libere, non scelte).
- La variante limitata di SBX (sezione 6 di [1]) e l'originale di BLX-α non sono stati letti; dell'effetto della gestione dei bordi [6], dei vincoli [7] e della neutralità (mutazioni che non cambiano il comportamento) [8] sono letti solo gli abstract.
- L'algoritmo di ECMAScript per scrivere i numeri non è stato letto [13]; il comportamento è osservato solo su Node 20.20.2 e Python 3.12.3.
- Il limite noto dei pesi resta (3.2), dichiarato: lo può togliere solo R4.
- Se l'incrocio gene per gene produca abbastanza figli migliori dei genitori, e come si comporti il passo auto-adattivo con la selezione, si vedrà solo in E3.

### 10.1 Letture dell'autore, confermate

Le risposte di Luca e Simone non fissano queste regole; l'autore ne ha scelta una, che il documento usa e segna `[lettura Ln]` dove compare. Ogni punto dice la lettura, l'alternativa e dove si trova. Luca le ha confermate tutte il 2026-12-17; le alternative restano come traccia. Nessuna cambia una decisione Q1-Q11.

1. **L1 — schema invariato.** `schema` descrive il testo canonico (la forma decodificata), non i geni né gli intervalli, quindi resta `lin7-a1-v1` e gli hash non cambiano. Alternativa: una nuova versione dello schema per il gene `ρ` e i nuovi intervalli, con tutti gli hash nuovi (7.2).
2. **L2 — costanti del `Trader` nel decodificatore.** Le costanti provvisorie del `Trader` fanno parte della versione `decoder`, quindi cambiarle cambia tutti gli hash. Alternativa: tenerle fuori da `decoder`, in una versione propria del formato di salvataggio, così che gli hash non cambino (7.2, capitolo 8).
3. **L3 — V6 nell'inizializzazione.** Se `τ1 + ρ` supera ln 50 si estraggono di nuovo `τ1` e `ρ` insieme, uniformi; la popolazione iniziale ha così meno memorie veloci lunghe. Alternative: estrarre di nuovo solo `ρ`, o tutto il genoma (5.1, 5.2).
4. **L4 — passo iniziale.** Il passo `σ0` è lo stesso per tutti i genomi iniziali. Alternativa: estrarlo per ogni genoma tra il minimo e il massimo (5.1).
5. **L5 — tentativi dell'incrocio.** Ogni nuovo tentativo estrae di nuovo da quale genitore viene ciascuno dei 15 geni. Alternativa: rifare solo la scelta di `τ1` e `ρ`, tenendo gli altri 13 geni del primo tentativo (5.1).
6. **L6 — genitore copiato.** Dopo N + 1 tentativi falliti si copia il primo genitore. Alternativa: un genitore estratto a caso, con probabilità 1/2 ciascuno (5.1).
7. **L7 — passo della copia.** La copia tiene il passo del genitore copiato, mentre Q9 dà al figlio la media geometrica dei passi. Alternativa: dare anche alla copia la media geometrica. Succede con probabilità al più 2^-21 = 4,8e-7 per incrocio, in pratica al più 2,3e-13 (5.1).
8. **L8 — passo fuori dai limiti.** Un passo mutato fuori da [minimo, massimo] si estrae di nuovo, come i geni. Alternative: riportarlo sul limite (saturazione) o rifletterlo (3.1, 5.1).
9. **L9 — ordine della mutazione.** Prima muta il passo, poi i geni con il passo nuovo, come nelle strategie evolutive [2]. Alternativa: prima i geni con il passo del genitore, poi il passo (5.1, 12.9).
10. **L10 — V6 nella mutazione.** Si estrae di nuovo la coppia `τ1`, `ρ`, dai valori del genitore, anche quello dei due che non era stato scelto. Alternative: estrarre di nuovo solo il gene mutato, che dal genitore d'angolo non termina (5.1); oppure rifare l'intera mutazione.
11. **L11 — valori provvisori.** N = 20, `σ0` = 0,05, minimo 0,005, massimo 0,2, `λ` = 1/√15 = 0,2582 e, nelle prove, `pm` = 1/15, tutti `[ipotesi]`. Alternativa: altri valori, che sceglierà E3 (5.1).
12. **L12 — motivi non dati nelle risposte.** Nella colonna «Motivo» di «In breve» e nel capitolo 11 i motivi di Q3 e Q11, e per Q10 «nessun valore fermo sul bordo» e «passo che si adatta», sono della proposta o dell'autore. Alternativa: il motivo che daranno Luca e Simone.

### 10.2 Parametri e regole lasciati a E2 ed E3

Punti che chi implementa deve conoscere e che né le risposte né questo documento decidono. Ogni punto dice chi decide; un valore provvisorio c'è solo dove un esempio lo usa.

1. **Decisioni durante l'avvio** (riga R4-4). Oggi la classe base delle strategie del motore, `StrategyIndividual` (`src/engine/strategy.js`, righe 46-54), chiede una decisione a ogni barra, dalla prima. Se il genoma lineare debba decidere già nelle prime barre lo decidono R4 e R6; fino ad allora gli esempi decidono dalla prima barra.
2. **Valori delle costanti del `Trader`.** Quota investita, stop loss e take profit provvisori: li fissa E2, quelli definitivi R4 e R5; se cambiarli cambi gli hash dipende dalla lettura L2, che conferma l'Owner.
3. **Probabilità di mutazione `pm`** e mutazione senza geni scelti. La decide E3 (provvisorio nelle prove `pm` = 1/15 `[ipotesi]`). Con `pm` = 1/15 nessuno dei 15 geni è scelto con probabilità (14/15)^15 = 0,355: cambia solo il passo e il figlio ha lo stesso hash del genitore. Se ammetterlo, o richiedere almeno un gene mutato, lo decide E3.
4. **Composizione degli operatori.** Probabilità di incrocio, mutazione del figlio dopo l'incrocio, numero di figli per coppia, dimensione della popolazione e selezione: E3.
5. **Formato di salvataggio.** Che contenga geni e passo è deciso (Q10); se salvare `ρ` o `τ2`, e una versione dei limiti separata da `schema` (il limite ln 50 cambierà dopo R6), lo decide E2, con R6 per il limite.
6. **Tetto dei cicli di nuova estrazione.** La nuova estrazione di un gene e il ciclo di V6 non hanno un numero massimo di giri: nelle prove un gene ha chiesto al più 20 estrazioni e V6 al più 24 giri, e gli script hanno un tetto di sicurezza di 1000000 di giri, mai raggiunto. Se mettere un tetto, e che cosa fare quando si raggiunge, lo decidono E2 ed E3.
7. **Ricalcolo dei W_i.** Il limite alto della memoria e quindi i W_i si ricalcolano dall'avvio di R6, prima di E3 (Q8); lo fa chi prepara E3, con R6. Per ottenere gli stessi numeri: gli script prendono come mediana l'elemento `n/2` (contando da 0) dei valori ordinati (`ref/scales-rho.mjs`), e la verifica indipendente ha ricostruito la serie sintetica del catalogo (5.5) in Python con la variante di Box-Muller che usa anche il secondo valore, il seno.

## 11. Scelte di Luca e Simone

Le undici risposte, concordate tra Luca e Simone nei commenti al documento tra il 9 e il 17 dicembre 2026, nello stesso ordine di «In breve» (prima Q5 e Q6, che decidono la forma dei geni). Sette confermano la proposta dell'autore (Q1, Q2, Q3, Q4, Q5, Q6, Q11), alcune con precisazioni; quattro se ne discostano (Q7, Q8, Q9, Q10). Per ognuna: la scelta, il motivo dato nelle risposte (dove le risposte non ne danno, quello della proposta, segnato `[lettura L12]`) e le opzioni non scelte, una riga ciascuna. Le regole che le risposte non fissano sono in [10.1](#101-letture-dellautore-confermate). Le tabelle delle opzioni preparate per la scelta sono nella storia del documento (commit `dea3dcb`).

**Q5 — Soglie e scala comune** (4.2; esempio in [12.3](#123-q5-soglie-e-scala-comune)). **Scelta (a):** centro `b`, soglie `b + 1` e `b - 1`, 15 geni, nessuna scala comune. *Motivo:* le alternative a due soglie libere aggiungono complessità e casi degeneri da gestire, senza un vantaggio reale; se R4 introducesse termini in unità assolute, si passerà a due soglie libere con un nuovo schema.
- (b) due soglie libere mai rinormalizzate: 16 geni, la scala diventa un passo di mutazione nascosto.
- (c) due soglie libere rinormalizzate prima dell'incrocio: 16 geni, la mutazione sposta di nuovo la scala tra un incrocio e l'altro.

**Q6 — Gene della memoria** (4.3; esempio in [12.4](#124-q6-passo-sulla-memoria)). **Scelta (a):** `τ` = ln(età media). *Motivo:* un passo di mutazione cambia l'età media sempre in proporzione, e la popolazione iniziale è equilibrata tra memorie corte e lunghe.
- (b) `c` direttamente: lo stesso passo cambia molto le memorie lunghe e poco le corte; hash diversi per lo stesso comportamento.

**Q1 — Azioni senza segnali** (3.2; esempio in [12.5](#125-q1-decisioni-senza-segnali)). **Scelta (a), con `b` in [-2, 2]** invece di [-5, 5]. *Motivo:* le azioni di default restano permesse; l'intervallo più stretto dà un passo di mutazione più fine su `b` (0,2 invece di 0,5), una popolazione iniziale meno sbilanciata ed evita sbilanciamenti molto forti.
- (b) `b` in [-1, 1]: senza segnali sempre `hold`.

**Q7 — Le due memorie** (3.1; esempio in [12.6](#126-q7-due-memorie-vicine)). **Scelta:** il gene `ρ` = ln(rapporto tra le due memorie) sostituisce `τ2`, con `ρ` in [ln 2, ln 10]; il decodificatore calcola `τ2 = τ1 + ρ`; vincolo `τ1 + ρ ≤ ln 50`; hash sulle memorie decodificate, con lo schema `lin7-a1-v1` invariato (lettura L1). *Motivo:* il minimo 2 esclude le coppie quasi identiche e ammette ancora il MACD 12/26 (rapporto 2,27); la veloce è la prima per costruzione e lo scambio delle due distanze non serve più; i geni restano 15 e forma canonica e vettori di prova non cambiano.
- (a) lenta almeno il doppio della veloce come margine tra due geni `τ`: scambio e rifiuto negli operatori.
- (b) nessun margine: velocità quasi uguali ammesse.
- (c) un altro rapporto minimo come margine (per esempio 1,25 o 4).

**Q8 — Limiti** (3.2; esempio in [12.7](#127-q8-limite-alto-della-memoria)). **Scelta (a), con il limite alto della memoria a 50 barre:** età media da 0,5 a 50 per tutti, W_i ricalcolati, `b` come Q1. *Motivo:* corrisponde all'incirca a una EMA a 100 giorni; il limite è provvisorio e va ricalcolato dall'avvio che fisserà R6, prima che parta E3.
- (a) della proposta iniziale, età media fino a 100: avvio di 302 barre.
- (b) limiti per ingresso: memorie diverse per ingressi diversi già ora.
- (c) limite alto subito dall'avvio di R6: R6 non c'è ancora.

**Q9 — Incrocio** (5.3; esempio in [12.8](#128-q9-figli-di-un-incrocio)). **Scelta (b):** gene per gene, con controllo di validità prima della valutazione; se il figlio non è valido si rifanno le estrazioni, al più N volte, poi si copia un genitore (quale e con quale passo: letture L6 e L7); il passo del figlio è la media geometrica di quelli dei genitori. *Motivo:* con il gene `ρ` l'unico vincolo che può mancare è `τ1 + ρ ≤ ln 50`; in E3 si misura quanti figli migliorano sui genitori, e se fossero pochi si confronta con l'incrocio per blocchi.
- (a) per blocchi (ogni peso con la sua memoria, le due distanze insieme): nessun figlio da controllare, ma nessuna combinazione nuova di memorie.
- (c) intermedio, con lo stesso peso α per tutti i geni: la media restringe la popolazione verso il centro.

**Q10 — Mutazione** (5.3; esempio in [12.9](#129-q10-una-mutazione-vicino-al-bordo)). **Scelta:** passo gaussiano, quindi con direzione casuale; un valore che esce dall'intervallo, o dal vincolo `τ1 + ρ ≤ ln 50`, si estrae di nuovo finché rientra (nuova estrazione confermata da Luca il 2026-12-17); passo come meta-gene auto-adattivo, uno per genoma, frazione dell'intervallo di ciascun gene, mutato in modo log-normale con un limite minimo e uno massimo, salvato con il genoma ed escluso dall'hash. *Motivo:* direzione casuale; gli altri due motivi, nessun valore fermo sul bordo e un passo che l'evoluzione regola da sola, sono dell'autore `[lettura L12]`. Come si applica la regola al passo e a V6: letture L8-L10.
- (a) della proposta iniziale, gaussiana al 5 % fisso con riflessione al bordo.
- (b) uniforme ±5 % con saturazione al bordo, come Consilium: valori fermi sul bordo.
- (c) polinomiale limitata: il passo si accorcia vicino al bordo.
- Troncamento sul bordo, discusso nei commenti: scartato.

**Q2 — Numeri del `Trader`** (capitolo 8; perché non c'è un esempio: [12.10](#1210-q2-nessun-esempio)). **Scelta (a):** fino alle decisioni di R4 (e di R5 per la quota investita), E2 usa costanti dichiarate provvisorie. *Motivo e note:* sono numeri delle equazioni di decisione; che stiano nella versione del decodificatore è la lettura L2; da valutare una prima fase con stop loss e take profit disattivati, per misurare il segnale da solo, e la regolazione a posteriori di questi parametri sui genomi migliori.
- (b) geni già ora: 18 geni.
- (c) costanti definitive già ora, nella versione del decodificatore.

**Q3 — Genomi quasi uguali** (7.4; esempio in [12.11](#1211-q3-due-genomi-quasi-uguali)). **Scelta (a):** solo hash esatto. *Motivo:* nessuno aggiunto nelle risposte; quello della proposta: basta sapere quali genomi sono certamente uguali `[lettura L12]`.
- (b) in più una chiave di quasi-duplicato a 24 bit di frazione: unisce anche genomi che decidono diversamente.
- (c) geni su una griglia di interi: operatori a passi.

**Q4 — Impronta delle decisioni** (7.4; esempio in [12.12](#1212-q4-genomi-che-non-decidono-mai)). **Scelta (a):** nessuna impronta in R3. *Motivo:* decisioni uguali sui dati di valutazione non bastano per trattare due genomi come duplicati: su dati nuovi possono decidere diversamente, e questa diversità ha valore, per esempio in un uso «a consenso» di più genomi buoni. *Nota per E3:* un controllo automatico «stesso hash ⇒ stesse decisioni», sulle decisioni della valutazione, senza simulazioni in più.
- (b) impronta su un insieme di prova fisso: una simulazione in più per genoma.

**Q11 — Scrittura dei numeri nell'hash** (7.2; esempio in [12.13](#1213-q11-lo-stesso-genoma-in-node-e-in-python)). **Scelta (a):** scrittura esadecimale dei 64 bit di ciascun numero. *Motivo:* nessuno aggiunto nelle risposte; quello della proposta: il testo è uguale in Node e in Python per costruzione `[lettura L12]`.
- (b) decimale secondo RFC 8785, con una funzione Python dedicata: leggibile, ma un suo errore darebbe hash diversi senza messaggio.

## 12. Esempi per le scelte

Questo capitolo mostra su numeri piccoli che cosa fa ciascuna scelta, nell'ordine di «In breve» e del capitolo 11. I dati sono **inventati** apposta (12.1): non sono prezzi ENI né il dataset di 20 giorni del catalogo. Ogni esempio dice che cosa fa la scelta sugli stessi dati e, in una riga, che cosa avrebbero fatto le opzioni non scelte. I genomi Z1-Z15 sono scelti a mano e i loro nomi servono solo a ritrovarli. I numeri vengono da `ref/examples-fictitious.mjs` (uscita `out/examples-fictitious.md`, i numeri che non dipendono dalle scelte) e da `ref/examples-fictitious-rho.mjs` (uscita `out/examples-fictitious-rho.md`, quelli della codifica scelta), e sono ricontrollati sul testo da `ref/check-examples-fictitious.mjs`.

### 12.1 I due dataset inventati

**Gradino** (10 barre di prezzo): la chiusura vale 10 per tre giorni e 11 dal giorno 4 in poi; apertura uguale alla chiusura del giorno prima ma non fuori da massimo e minimo (il giorno 4 apre in rialzo a 10,9), massimo e minimo a 0,1 dalla chiusura, volume costante. È costruito per vedere come una media esponenziale insegue un salto (12.2) e quanto si somigliano due memorie vicine (12.6). La tabella ha una riga per giorno, con i cinque numeri della barra.

| giorno | apertura | massimo | minimo | chiusura | volume |
|---|---|---|---|---|---|
| 1 | 10,0 | 10,1 | 9,9 | 10,0 | 1000 |
| 2 | 10,0 | 10,1 | 9,9 | 10,0 | 1000 |
| 3 | 10,0 | 10,1 | 9,9 | 10,0 | 1000 |
| 4 | 10,9 | 11,1 | 10,9 | 11,0 | 1000 |
| 5 | 11,0 | 11,1 | 10,9 | 11,0 | 1000 |
| 6 | 11,0 | 11,1 | 10,9 | 11,0 | 1000 |
| 7 | 11,0 | 11,1 | 10,9 | 11,0 | 1000 |
| 8 | 11,0 | 11,1 | 10,9 | 11,0 | 1000 |
| 9 | 11,0 | 11,1 | 10,9 | 11,0 | 1000 |
| 10 | 11,0 | 11,1 | 10,9 | 11,0 | 1000 |

**Ingressi pronti** (10 giorni): i 7 ingressi `x1 … x7` sono già dati, scelti a mano e non calcolati da prezzi, con grandezze simili a quelle tipiche di 3.2; nei giorni 4 e 5 valgono tutti 0, e il giorno 9 `x1` vale 0,03125 (cioè 2^-5, un numero esatto in binario). Serve a Q5, Q1 e Q3, dove conta il punteggio e non il modo in cui gli ingressi nascono. La tabella ha una riga per giorno e una colonna per ingresso.

| giorno | x1 | x2 | x3 | x4 | x5 | x6 | x7 |
|---|---|---|---|---|---|---|---|
| 1 | 0,010 | 0,020 | 0,400 | -0,010 | 0,300 | 0,100 | 0,300 |
| 2 | 0,030 | 0,040 | 0,600 | 0,000 | 0,500 | 0,200 | 0,500 |
| 3 | 0,005 | 0,015 | 0,200 | -0,020 | 0,100 | -0,100 | 0,100 |
| 4 | 0,000 | 0,000 | 0,000 | 0,000 | 0,000 | 0,000 | 0,000 |
| 5 | 0,000 | 0,000 | 0,000 | 0,000 | 0,000 | 0,000 | 0,000 |
| 6 | -0,010 | -0,005 | -0,300 | -0,030 | -0,200 | 0,050 | -0,200 |
| 7 | -0,030 | -0,020 | -0,600 | -0,050 | -0,400 | 0,200 | -0,500 |
| 8 | -0,015 | -0,025 | -0,200 | -0,060 | 0,100 | -0,100 | -0,300 |
| 9 | 0,03125 | 0,010 | 0,100 | -0,040 | 0,200 | 0,000 | 0,100 |
| 10 | 0,020 | 0,030 | 0,500 | -0,010 | 0,400 | 0,300 | 0,400 |

### 12.2 Come una EMA insegue un salto

Sul gradino il prezzo passa da 10 a 11 il giorno 4. Con età media 1 (`c` = 0,5) la EMA copre ogni giorno metà della distanza che le resta (10,5; 10,75; 10,875 …); con età media 4 (`c` = 0,2) ne copre un quinto (10,2; 10,36; 10,488 …). Perché «età media»: con `c` = 0,5 i dati di 0, 1, 2 e 3 barre prima pesano 0,5; 0,25; 0,125; 0,0625, e la media delle età con questi pesi, continuando la serie all'infinito, è 1 barra; con `c` = 0,2 pesano 0,2; 0,16; 0,128; 0,1024, e la media, allo stesso modo, è 4 barre. L'ingresso `x1 = ln(C/EMA)` il giorno 4 vale 0,0465 con età 1 e 0,0755 con età 4; il giorno 10 vale 0,0007 e 0,0192: la memoria corta ha quasi «dimenticato» il salto, la lunga no. La tabella ha una riga per giorno: la chiusura, le due EMA e i due valori dell'ingresso.

| giorno | chiusura | EMA con eta' media 1 | EMA con eta' media 4 | x con eta' media 1 | x con eta' media 4 |
|---|---|---|---|---|---|
| 1 | 10 | 10,0000 | 10,0000 | 0,0000 | 0,0000 |
| 2 | 10 | 10,0000 | 10,0000 | 0,0000 | 0,0000 |
| 3 | 10 | 10,0000 | 10,0000 | 0,0000 | 0,0000 |
| 4 | 11 | 10,5000 | 10,2000 | 0,0465 | 0,0755 |
| 5 | 11 | 10,7500 | 10,3600 | 0,0230 | 0,0599 |
| 6 | 11 | 10,8750 | 10,4880 | 0,0114 | 0,0477 |
| 7 | 11 | 10,9375 | 10,5904 | 0,0057 | 0,0379 |
| 8 | 11 | 10,9688 | 10,6723 | 0,0028 | 0,0302 |
| 9 | 11 | 10,9844 | 10,7379 | 0,0014 | 0,0241 |
| 10 | 11 | 10,9922 | 10,7903 | 0,0007 | 0,0192 |

### 12.3 Q5 soglie e scala comune

Due genomi a 16 numeri che decidono sempre uguale, sugli ingressi pronti: Z1 (pesi 20, 10, 1, 10, 1, 1, 1; soglie 1 e -1; `τ` di G1) e Z2 = 8 × Z1 (pesi 160, 80, 8, 80, 8, 8, 8; soglie 8 e -8).

- **Scelta (a), centro `b`:** Z1 e Z2 sono lo stesso genoma, centro `b` = 0 con i pesi di Z1 (Z2 diviso per `h` = 8 dà Z1 nei bit, con lo stesso hash). Ogni genoma ha semi-ampiezza 1, quindi un incrocio non mescola mai scale diverse e un passo di mutazione su un peso vale lo stesso per tutti.
- **Non scelte:** con due soglie libere mai rinormalizzate (b) Z1 e Z2 restano due genomi, e un figlio con i pesi di Z1 e le soglie di Z2 decide diversamente dai genitori in 6 giorni su 10; rinormalizzando prima dell'incrocio (c) il figlio torna Z1, ma la mutazione sposta di nuovo la scala tra un incrocio e l'altro.

### 12.4 Q6 passo sulla memoria

Con `τ` = ln(età media) e il passo iniziale 0,05 `[ipotesi]` il passo su ogni `τ` è 0,05 × (ln 50 - ln 0,5) = 0,2303, e moltiplica o divide l'età media per 1,259 a qualunque memoria. La tabella ha una riga per memoria di partenza: il suo `τ` e l'età media dopo un passo in su e uno in giù (`ref/examples-fictitious-rho.mjs`).

| eta' media di partenza | tau | tau + passo: eta' media | tau - passo: eta' media |
|---|---|---|---|
| 1 | 0,0000 | 1,26 | 0,79 |
| 9 | 2,1972 | 11,33 | 7,15 |
| 25 | 3,2189 | 31,47 | 19,86 |

Con il passo auto-adattivo il fattore cambia con il passo del genoma, ma resta lo stesso per memorie corte e lunghe. Non scelta (b), `c` come gene: con un passo del 5 % dell'intervallo di `c` della proposta iniziale l'età media 1 diventava 0,88 o 1,14 barre e la 49 scendeva a 17,9.

### 12.5 Q1 decisioni senza segnali

Il genoma Z1 nella forma a centro `b` (pesi 20, 10, 1, 10, 1, 1, 1) con quattro centri `b`, sugli ingressi pronti; nei giorni 4 e 5 il punteggio è 0 perché tutti gli ingressi valgono 0. Con la scelta, `b` tra -2 e 2, tutti e quattro i centri sono ammessi.

- **Scelta (a), `b` da -2 a 2:** con `b` = -1,5 si compra anche nei giorni 4 e 5 (7 `buy`, 2 `hold`, 1 `sell`); con `b` = 1,5 si vende (1 `buy`, 3 `hold`, 6 `sell`); con `b` = -1 (5 `buy`, 4 `hold`, 1 `sell`) e `b` = 0 (3 `buy`, 4 `hold`, 3 `sell`) i giorni senza segnali restano in `hold`. Con il passo iniziale 0,05 `[ipotesi]` un passo su `b` vale 0,20 (0,50 con l'intervallo [-5, 5] della proposta iniziale).
- **Non scelta (b), `b` da -1 a 1:** le colonne -1,5 e 1,5 non sarebbero genomi ammessi.

La tabella ha una riga per giorno: il punteggio e la decisione con ciascun `b`.

| giorno | punteggio | b = -1,5 | b = -1 | b = 0 | b = 1,5 |
|---|---|---|---|---|---|
| 1 | 1,40 | buy | buy | buy | hold |
| 2 | 2,80 | buy | buy | buy | buy |
| 3 | 0,35 | buy | buy | hold | sell |
| 4 | 0,00 | buy | hold | hold | sell |
| 5 | 0,00 | buy | hold | hold | sell |
| 6 | -1,20 | hold | hold | sell | sell |
| 7 | -2,60 | sell | sell | sell | sell |
| 8 | -1,65 | hold | hold | sell | sell |
| 9 | 0,72 | buy | buy | hold | hold |
| 10 | 2,20 | buy | buy | buy | hold |

### 12.6 Q7 due memorie vicine

Sul gradino, la distanza veloce `x1` con età media 1 e la lenta `x2` con `ρ` = ln 2, ln 4 e ln 10, cioè età media 2, 4 e 10: i tre estremi e il centro di quello che il gene ammette con questa veloce. Il genoma Z3 (`w1` = 40, `w2` = -40, gli altri pesi 0, `b` = 0) guarda solo la differenza tra le due distanze: il suo punteggio arriva al più a -0,73 con rapporto 2, a -1,48 con 4 (giorno 5) e a -2,37 con 10 (giorno 6), quindi vende in 0, 5 e 7 giorni su 10. Un rapporto 1,25 (`ρ` = 0,2231) non si può scrivere: il gene parte da ln 2 = 0,6931. La memoria veloce più lunga è 25 barre con rapporto 2 e 5 barre con rapporto 10. La tabella ha una riga per giorno e una colonna per memoria; ogni cella è il valore dell'ingresso.

| giorno | x1, eta' media 1 | x2, eta' media 2 (rho = ln 2) | x2, eta' media 4 (rho = ln 4) | x2, eta' media 10 (rho = ln 10) |
|---|---|---|---|---|
| 1 | 0,0000 | 0,0000 | 0,0000 | 0,0000 |
| 2 | 0,0000 | 0,0000 | 0,0000 | 0,0000 |
| 3 | 0,0000 | 0,0000 | 0,0000 | 0,0000 |
| 4 | 0,0465 | 0,0625 | 0,0755 | 0,0863 |
| 5 | 0,0230 | 0,0412 | 0,0599 | 0,0781 |
| 6 | 0,0114 | 0,0273 | 0,0477 | 0,0707 |
| 7 | 0,0057 | 0,0181 | 0,0379 | 0,0641 |
| 8 | 0,0028 | 0,0120 | 0,0302 | 0,0581 |
| 9 | 0,0014 | 0,0080 | 0,0241 | 0,0527 |
| 10 | 0,0007 | 0,0053 | 0,0192 | 0,0478 |

Non scelte: un margine tra due geni `τ` (rapporto minimo 2, un altro minimo come 1,25, o nessun margine) non aveva il limite 10 e, con un minimo più basso, ammetteva coppie più vicine; richiedeva lo scambio delle due distanze e il rifiuto negli operatori.

### 12.7 Q8 limite alto della memoria

Con la scelta l'età media massima è 50 barre per tutti gli ingressi, provvisoria: R6 fisserà l'avvio e da quello si ricalcolerà il limite. La tabella ha una riga per età media massima: il `τ` massimo, il `c` minimo e l'avvio al 5 % (soglia dell'autore, `[ipotesi]`, 3.2) che ne seguono.

| eta' media massima | tau massimo | c minimo | avvio al 5 % (barre) |
|---|---|---|---|
| 25 | 3,2189 | 0,0385 | 77 |
| 50 | 3,9120 | 0,0196 | 152 |
| 100 | 4,6052 | 0,0099 | 302 |

Con il limite 50 l'avvio è di 152 barre, circa 7,2 mesi di borsa; con il limite 100 della proposta iniziale era di 302. Se R6 sceglierà un avvio più corto, il limite scenderà: con 77 barre a 25.

Non scelte: limiti diversi per ingresso, oppure il limite alto preso subito dall'avvio di R6, che non c'è ancora.

### 12.8 Q9 figli di un incrocio

Due genitori validi: Z13 con le due distanze di età media 1 e 8 (`τ1` = 0, `ρ` = ln 8; `w1` = 100, `w2` = 20; passo 0,02) e Z14 con età media 10 e 40 (`τ1` = ln 10, `ρ` = ln 4; `w1` = 30, `w2` = 60; passo 0,08); gli altri geni non contano qui. Con l'incrocio gene per gene `τ1` e `ρ` vengono ciascuno da uno dei due genitori, quindi i figli possibili per le due distanze sono quattro. La tabella ha una riga per figlio: da chi vengono `τ1` e `ρ`, le due età medie, il rapporto e il controllo di V6.

| figlio | tau1 da | rho da | eta' media veloce | eta' media lenta | rapporto | tau1 + rho <= ln 50 |
|---|---|---|---|---|---|---|
| 1 | Z13 | Z13 | 1,00 | 8,00 | 8,00 | sì |
| 2 | Z13 | Z14 | 1,00 | 4,00 | 4,00 | sì |
| 3 | Z14 | Z13 | 10,00 | 80,00 | 8,00 | no: nuove estrazioni |
| 4 | Z14 | Z14 | 10,00 | 40,00 | 4,00 | sì |

- **Il controllo.** Il figlio 3 ha una lenta di età media 80, oltre il limite 50: si rifanno le estrazioni. Ogni estrazione dà il figlio 3 con probabilità 0,25, quindi tutte le 21 estrazioni (N = 20 `[ipotesi]`) falliscono con probabilità 0,25 alla 21ª potenza, meno di un miliardesimo, e solo allora si copia il primo genitore `[lettura L6]`.
- **Combinazioni nuove.** Il figlio 2 ha una lenta di età media 4, che nessuno dei due genitori aveva: con `ρ` il rapporto passa da un genitore all'altro e la lenta segue la veloce.
- **Peso e memoria separati.** Nei figli 3 e 4, se gli altri geni vengono da Z13, il peso `w1` = 100, che in Z13 stava con l'età media 1, finisce con la veloce di età media 10 di Z14.
- **Passo.** Il passo del figlio è √(0,02 × 0,08) = 0,0400.

Non scelte: l'incrocio per blocchi dava solo i figli 1 e 4 (ogni peso con la sua memoria, nessuna combinazione nuova); l'incrocio intermedio dava figli tra i genitori, restringendo la popolazione verso il centro.

### 12.9 Q10 una mutazione vicino al bordo

Un `τ` vicino al bordo alto: 3,8 (età media 44,7), con il bordo a ln 50 = 3,9120 e il passo 0,2303 (passo iniziale 0,05 `[ipotesi]`); 100000 mutazioni (seme 1216), tutte con il passo rimasto 0,05 (`z` = 0 sul passo, che nel pseudocodice muta prima dei geni). Un passo con `z` = 1,5 arriva a 4,1454, fuori: si estrae di nuovo, e `z` = 0,3 dà 3,8691. La tabella ha una sola riga: quante prime estrazioni escono, quante estrazioni servono, quanti valori finiscono sul bordo o vicino e lo spostamento medio.

| prima estrazione fuori | estrazioni in media | estrazioni al massimo | valori esattamente su ln 50 | valori a meno di 0,01 da ln 50 | spostamento medio |
|---|---|---|---|---|---|
| 31,44 % | 1,456 | 10 | 0,00 % | 2,27 % | 0,1485 |

- **Il vincolo `τ1 + ρ ≤ ln 50`.** Z15 ha `τ1` = 3 (età media 20,09) e `ρ` = 0.875 (rapporto 2,40): la lenta ha età media 48,18, vicino al limite. Una mutazione di `ρ` con il passo rimasto 0,05 (`z` = 0 sul passo) e `z` = 1,0 dà 0,9555 e la somma 3,9555, oltre 3,9120: si estrae di nuovo la coppia `[lettura L10]`, `τ1` con `z` = -0,5 dà 2,8849 e `ρ` con `z` = 0,2 dà 0,8911. Il figlio ha età medie 17,90 e 43,64.
- **Il passo auto-adattivo.** Prima dei geni cambia il passo `[lettura L9]`: 0,05 con `z` = 1 diventa 0,0647, con `z` = -1 0,0386, sempre tra 0,005 e 0,2 `[ipotesi]`.

Non scelte, con l'età media fino a 100 della proposta iniziale: la riflessione lasciava lo 0,00 % dei valori sul bordo e il 2,80 % a meno di 0,01; la saturazione di Consilium il 30,03 % esattamente sul bordo; la polinomiale limitata non usciva mai e ne lasciava il 3,91 % vicino al bordo.

### 12.10 Q2 nessun esempio

La scelta di Q2 rende quota investita, stop loss e take profit costanti provvisorie di E2; il loro effetto sulle decisioni dipende dalle equazioni di R4, che gli script di questo documento non modellano. Un esempio dovrebbe inventare una regola di R4, quindi non c'è.

### 12.11 Q3 due genomi quasi uguali

Sugli ingressi pronti, Z6 ha `w1` = 32 e gli altri pesi 0 (`b` = 0, `τ` di G1); Z7 è uguale con `w1` = 32.0000004 e Z12 con `w1` = 31.999999999999996, il numero binary64 prima di 32. Il giorno 9 (`x1` = 0,03125) il punteggio di Z6 è esattamente 1, uguale alla soglia alta: `hold`; quello di Z7 è 1.0000000125: `buy`; quello di Z12 è 0.9999999999999999: `hold`. Negli altri 9 giorni decidono tutti e tre uguale.

- **Scelta (a), solo hash esatto:** Z6, Z7 e Z12 hanno tre hash diversi (prime cifre `c832e10c`, `3df6fe2d`, `bc2bf9cb`) e restano separati, anche Z6 e Z12 che decidono uguale ogni giorno. Lo stesso hash dice soltanto che due genomi sono certamente uguali.
- **Non scelte:** la chiave a 24 bit (b) avrebbe unito i tre genomi, compreso Z7 che decide diversamente il giorno 9; la griglia (c) non avrebbe ammesso né Z7 né Z12.

### 12.12 Q4 genomi che non decidono mai

Z9 ha solo il peso dell'RSI centrato, `w3` = 0,5, con `b` = 0; Z10 ha `w3` = 0,9, `b` = 0,05 e un'altra memoria dell'RSI. Poiché l'RSI centrato sta tra -1 e 1, il punteggio di Z9 non supera 0,5 contro la soglia 1, quello di Z10 resta tra -0,9 e 0,9 contro 1,05 e -0,95: entrambi restano in `hold` su ogni serie, ma per una ragione (soglie mai raggiunte) che la forma canonica non riconosce (capitolo 6).

- **Scelta (a), nessuna impronta:** Z9 e Z10 hanno hash diversi (prime cifre `43e38ecc` e `585d9386`) e restano due genomi. Che decidano uguale su certi dati non basta: su dati nuovi due genomi così possono decidere diversamente. E3 controllerà soltanto che lo stesso hash dia le stesse decisioni sui dati di valutazione.
- **Non scelta (b), impronta:** sull'insieme di prova di 3020 barre Z9 e Z10 avrebbero avuto la stessa impronta, al costo di una simulazione in più per genoma.

### 12.13 Q11 lo stesso genoma in Node e in Python

G1 con `w7` = 1e-7, scritto per l'hash in Node (dove girerà il genoma) e in Python (dove si verifica).

- **Scelta (a), esadecimale:** `w7` diventa `3e7ad7f29abcaf48` in entrambi i linguaggi e l'hash è lo stesso: `ee3f420e9e4dfac8d756d2d363faa633cc94d29760dc3d6752d15962bfcfbbc6`.
- **Non scelta (b), decimale:** i pesi diventano `[25,10,0.5,5,1,1,1e-7]` con `JSON.stringify` di Node e `[25.0,10.0,0.5,5.0,1.0,1.0,1e-07]` con `json.dumps` di Python; una funzione dedicata scritta male darebbe hash diversi senza alcun messaggio.

## Glossario

Una riga per termine, con il significato usato in questo documento.

| Termine | Significato |
|---|---|
| agitazione | quanto il prezzo oscilla in un giorno; nel catalogo l'ATR normalizzato, tolto dalla somma e lasciato a R4 |
| algoritmo genetico | procedura che prova molte varianti di genoma, tiene le migliori, le mescola e le cambia un poco |
| approcci A, B, C | i tre modi di partenza di scrivere i geni: grezzi con riparazione, riparametrizzati, ibrido (4.1) |
| ATR | *Average True Range*, escursione vera media: misura dell'agitazione del prezzo; normalizzata, era un ingresso del catalogo, tolto dalla somma (D3 b) |
| avvio | barre iniziali in cui una media dipende ancora molto dal primo valore |
| barra | i cinque numeri di un giorno di borsa: apertura, massimo, minimo, chiusura, volume |
| big-endian | ordine dei byte di un numero dal più significativo al meno significativo |
| binary64 | il formato dei numeri in virgola mobile a 64 bit (IEEE 754), usato da JavaScript e Python |
| BLX-α, SBX | due incroci per numeri reali che estraggono il figlio vicino ai genitori o un po' oltre (5.3) |
| blocco | gruppo di geni che l'incrocio per blocchi (proposta iniziale, non scelta) passa intero da un genitore |
| cancello | ingresso che accende o spegne altri ingressi (caso di studio R7) |
| chiave di quasi-duplicato | hash del testo canonico con i numeri arrotondati a 24 bit di frazione, al pari, sui 64 bit del numero (opzione Q3 b, non scelta, 7.4) |
| clamp (saturazione) | riportare sul bordo un valore uscito dall'intervallo |
| Consilium | il simulatore da cui viene il genoma attuale e il codice dell'algoritmo genetico |
| DEAP, pymoo | due librerie Python di algoritmi evolutivi, citate per gli operatori |
| decodificatore | la regola che trasforma i geni in decisioni (formule, ordine della somma, confronti) |
| duplicato | genoma con lo stesso hash di un altro: con la codifica scelta decide sempre allo stesso modo (valutato dallo stesso programma; con le due soglie libere, non scelte, sarebbe stato quasi sempre, 7.1) |
| EMA | media mobile esponenziale: `e = e * (1 - c) + x * c` |
| `EMA0` | EMA avviata da zero invece che dal primo valore; usata in coppia, nel rapporto di due `EMA0` con lo stesso `c` (1.3) |
| epica | il gruppo di ricerche (R2-R7) e implementazioni (E2, E3) per un genoma che non sia una macchina a stati (issue #4) |
| età media | età media dei dati in una EMA, `(1 - c)/c` barre |
| fitness | il numero che misura quanto è buona una strategia (ricerca R5) |
| forma canonica | la forma decodificata del genoma riscritta in modo che genomi equivalenti diventino identici |
| forma decodificata | pesi, `b` e le 7 memorie `τ1 … τ7`, con `τ2 = τ1 + ρ`: ciò che il decodificatore usa per decidere |
| gaussiana | distribuzione «a campana»; `N()` ne estrae un valore con media 0 e larghezza 1 |
| gene | numero del genoma che l'algoritmo genetico fa evolvere |
| genoma | l'insieme dei numeri che descrive una strategia |
| hash | impronta di lunghezza fissa calcolata da un testo; testi diversi danno impronte diverse salvo collisioni rarissime |
| impronta di comportamento | hash delle decisioni su un insieme di prova fisso (opzione Q4 b, non scelta) |
| incrocio | operazione che costruisce un figlio con parti di due genitori |
| incrocio intermedio | figlio = media pesata dei genitori, con lo stesso peso α per tutti i geni |
| ingresso | numero calcolato ogni giorno dai prezzi e dai volumi passati, che entra nel punteggio |
| isteresi | soglie diverse per entrare e per uscire, perché la decisione non oscilli da un giorno all'altro (R4) |
| Koncorde | indicatore pubblicato da un autore indipendente (joapen, 2021) che la ricerca R7 (issue #23) proverà a riprodurre con il punteggio lineare |
| lettura dell'autore | regola che le risposte di Luca e Simone non fissano, aggiunta dall'autore e confermata da Luca il 2026-12-17; `[lettura Ln]` rimanda all'elenco di 10.1 |
| log-normale | passo di mutazione gaussiano sul logaritmo di un numero, quindi moltiplicativo sul numero; così cambia il passo `σ` |
| meta-gene | numero salvato con il genoma che non entra nelle decisioni ma guida gli operatori: qui il passo di mutazione `σ`, escluso dall'hash |
| mantissa | le cifre binarie significative di un numero in virgola mobile; in binary64 un bit implicito più 52 bit di **frazione** |
| massimo che dimentica | un massimo recente dei prezzi che ogni giorno scende verso la chiusura di una frazione `c`, finché un nuovo massimo lo rialza (ingresso 4, 1.3) |
| margine | distanza minima tra le memorie delle due distanze; con il gene `ρ` è il limite basso ln 2 del suo intervallo |
| mulberry32 | generatore di numeri pseudocasuali usato dagli script, riproducibile dato il seme |
| mutazione | piccolo cambiamento casuale di alcuni geni |
| nuova estrazione | regola dei bordi scelta (Q10): un valore uscito dall'intervallo, o dal vincolo V6, si estrae di nuovo finché rientra |
| mutazione polinomiale limitata | mutazione il cui passo si accorcia avvicinandosi al bordo, così il valore non esce mai dai limiti (5.3; opzione di Q10 non scelta) |
| neuroevoluzione | evoluzione di reti neurali con algoritmi evolutivi |
| OBV | *On-Balance Volume*: volume sommato con il segno della variazione del giorno; l'ingresso 7 ne è la forma normalizzata, tra -1 e +1 |
| passo auto-adattivo | passo di mutazione che è esso stesso un numero del genoma e cambia con la mutazione (Q10) |
| peso | numero che moltiplica un ingresso nel punteggio |
| pressione di selezione | quanto spesso un genoma è scelto come genitore rispetto agli altri (E3) |
| punteggio | somma pesata degli ingressi, confrontata con le soglie |
| quantizzazione | arrotondamento dei numeri a una precisione fissa |
| quota investita | parte del capitale usata per un acquisto (`buyPercent`) |
| R2-R7, E2, E3 | le ricerche e le implementazioni dell'epica: R2 indicatori, R3 codifica, R4 equazioni di decisione, R5 fitness, R6 protocollo di valutazione, R7 caso di studio Koncorde, E2 codice del genoma, E3 evoluzione in Consilium |
| riflessione | riportare dentro un valore uscito, di tanto quanto è uscito (proposta iniziale, non scelta) |
| rifiuto | scartare un figlio non valido e ritentare con nuove estrazioni |
| rinormalizzare | dividere pesi e soglie per la semi-ampiezza, così che torni 1 |
| riparametrizzazione | scrivere un gene in una forma che rende impossibile violare un vincolo |
| riporto nell'intervallo | portare sul bordo un valore uscito di un'ultima cifra per arrotondamento |
| RSI | *Relative Strength Index*, indice di forza relativa: confronta rialzi e ribassi recenti; l'ingresso 3 ne è la forma centrata, tra -1 e +1 |
| saturazione del punteggio | funzione che limita il punteggio, per esempio a ±1 (R4) |
| schema | la descrizione di che cosa sono i geni, con la sua versione, scritta nel testo canonico |
| seme | numero di partenza di un generatore pseudocasuale: stesso seme, stesse estrazioni |
| semi-ampiezza | metà della distanza tra soglia alta e bassa; nella codifica scelta vale 1 |
| serie sintetica | serie di prezzi casuale con seme dichiarato, costruita in R2 per le prove |
| SHA-256 | funzione di hash standard a 256 bit |
| simmetria | trasformazione dei geni che non cambia nessuna decisione |
| snapshot ENI | la copia fissa dei 2517 giorni di prezzi ENI usata dal programma |
| soglia | valore del punteggio sopra cui si compra (alta) o sotto cui si vende (bassa) |
| stop loss, take profit | vendita automatica quando la perdita o il guadagno superano una percentuale |
| strategie evolutive | famiglia di algoritmi evolutivi su numeri reali, da cui vengono la mutazione log-normale e l'incrocio intermedio |
| subnormale | numero in virgola mobile così piccolo da perdere cifre significative |
| `ρ` (rho) | gene del rapporto tra le due memorie delle distanze: `τ2 = τ1 + ρ`, con `ρ` tra ln 2 e ln 10 |
| `τ` (tau) | logaritmo dell'età media di una media: `ln((1 - c)/c)` |
| testo canonico | la forma canonica scritta come testo JSON, da cui si calcola l'hash |
| `Trader` | il componente del motore che esegue gli ordini con quota investita, stop loss e take profit |
| vettore di prova | genoma con il suo testo canonico e il suo hash, per controllare un'implementazione |
| vincolo di validità | condizione senza la quale un genoma non si può valutare o è ambiguo |
| zona di attesa | intervallo del punteggio tra soglia bassa e soglia alta, in cui la decisione è `hold` |

## Riferimenti al codice

Una riga per file, con le righe citate e che cosa contengono.

| File (righe) | Che cosa contiene |
|---|---|
| `src/engine/genome.js` (13-36, 40-42, 86) | genoma fisso FSM; controllo dei numeri finiti; rifiuto di `c` ≥ 1 |
| `src/engine/strategy.js` (36-37) | il `Trader` richiede quota, stop loss e take profit |
| `src/engine/dataTrainer.js` (34) | barre ammesse: `low > 0`, volume ≥ 0 |
| Consilium `public/src/individual_v2.js` (161-193, 199-279) | incrocio uniforme per gene; mutazione uniforme con saturazione |
| Consilium `public/src/individual.js` (195-237, 271-275, 350-382) | intervalli; passo ±5 % con saturazione; incrocio |
| Consilium `ga/ga_v2.js` (17, 93-126, 128-193, 330-336) | probabilità di mutazione 0,1; incrocio; mutazione ±0,125; salvataggio senza controllo dei duplicati |
| Consilium `db/orm.js` (454-504) | gestione di un errore di unicità sul testo del genoma |

Consilium è letto sul branch `experiment/lb77`, commit `2ec7237`.

## Riferimenti

1. K. Deb, R. B. Agrawal, *Simulated Binary Crossover for Continuous Search Space*, Complex Systems 9(2), 115-148, 1995. Letto (sezioni 1-3): https://www.cse.unr.edu/~sushil/class/gas/papers/SimulatedBinaryCrossover.pdf
2. H.-G. Beyer, H.-P. Schwefel, *Evolution strategies – A comprehensive introduction*, Natural Computing 1, 3-52, 2002, DOI 10.1023/A:1015059928466. Letto (sezioni 4.1, 4.2.2 e ricombinazione): https://gwern.net/doc/reinforcement-learning/model-free/2002-beyer.pdf
3. DEAP, documentazione degli operatori. Letta: https://deap.readthedocs.io/en/master/api/tools.html. Codice di `mutPolynomialBounded` letto (`deap/tools/mutation.py`, ramo `master`, per 12.9): https://github.com/DEAP/deap/blob/master/deap/tools/mutation.py
4. pymoo, *Crossover* e *Mutation*. Lette: https://pymoo.org/operators/crossover.html, https://pymoo.org/operators/mutation.html
5. K. O. Stanley, R. Miikkulainen, *Evolving Neural Networks through Augmenting Topologies*, Evolutionary Computation 10(2), 99-127, 2002 (convenzioni in competizione, analogo di S2). Letto (sezione 2.2): https://www.cse.unr.edu/~sushil/class/gas/papers/NEAT.pdf
6. S. Helwig, J. Branke, S. Mostaghim, *Experimental Analysis of Bound Handling Techniques in Particle Swarm Optimization*, IEEE Trans. Evolutionary Computation 17(2), 259-271, 2013, DOI 10.1109/TEVC.2012.2189404. Solo abstract, letto nel repository WRAP dell'Università di Warwick; dati bibliografici confermati da Crossref: https://doi.org/10.1109/TEVC.2012.2189404
7. C. A. Coello Coello, *Theoretical and numerical constraint-handling techniques used with evolutionary algorithms: a survey of the state of the art*, Computer Methods in Applied Mechanics and Engineering 191(11-12), 1245-1287, 2002, DOI 10.1016/S0045-7825(01)00323-1. Solo abstract.
8. E. Galván-López, R. Poli, A. Kattan, M. O'Neill, A. Brabazon, *Neutrality in evolutionary algorithms... What do we know?*, Evolving Systems 2(3), 145-163, 2011, DOI 10.1007/s12530-011-9030-5. Solo abstract: https://gpbib.cs.ucl.ac.uk/gp-html/GalvanLopezPKOB_2011_ESNeEAWDWK.html
9. A. Rundgren, B. Jordan, S. Erdtman, RFC 8785, *JSON Canonicalization Scheme (JCS)*, 2020. Letto (sezioni 3.1-3.2.4, appendice B): https://www.rfc-editor.org/rfc/rfc8785
10. *What's New In Python 3.1* (scrittura dei float con la stringa più corta). Letta la parte: https://docs.python.org/3/whatsnew/3.1.html
11. Repository `cyberphone/json-canonicalization` (implementazioni di JCS). Letta la pagina principale, codice non provato: https://github.com/cyberphone/json-canonicalization
12. NIST, FIPS 180-4, *Secure Hash Standard*, 2015, DOI 10.6028/NIST.FIPS.180-4. Letta la pagina di presentazione, non il testo: https://csrc.nist.gov/pubs/fips/180-4/upd1/final
13. ECMA-262, *ECMAScript Language Specification*, `Number::toString`. Letto solo l'indice: https://tc39.es/ecma262/#sec-numeric-types-number-tostring
