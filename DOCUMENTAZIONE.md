# Lettiera — Documentazione

> *Scoop, setaccia, vendi.*
> Prototipo di gioco incrementale per web: si puliscono lettiere di gatto e si trovano tesori sepolti nella sabbia.

Stato: **primo draft giocabile** · File: [`index.html`](index.html) (unico file, nessuna dipendenza)

---

## Indice

1. [Panoramica](#1-panoramica)
2. [Game design](#2-game-design)
   - 2.1 Core loop · 2.2 Lettiera · 2.3 Setaccio · 2.4 Oggetti · 2.5 Tesori · 2.6 I gatti · 2.7 I limiti · 2.8 Negozio · 2.9 Catalogo · 2.10 Tutorial
3. [Direzione artistica](#3-direzione-artistica)
4. [Audio](#4-audio)
5. [Interfaccia e controlli](#5-interfaccia-e-controlli)
6. [Architettura tecnica](#6-architettura-tecnica)
7. [Algoritmi e sistemi](#7-algoritmi-e-sistemi)
8. [Parametri di bilanciamento](#8-parametri-di-bilanciamento)
9. [Salvataggio](#9-salvataggio)
10. [Come estendere il gioco](#10-come-estendere-il-gioco)
11. [Limiti noti e idee future](#11-limiti-noti-e-idee-future)

---

## 1. Panoramica

| | |
|---|---|
| **Genere** | Incrementale / idle-clicker con scavo attivo |
| **Piattaforma** | Browser desktop (mouse + tastiera) |
| **Tecnologia** | HTML + CSS + JavaScript puro, due `<canvas>` 2D, Web Audio API |
| **Stile** | Due colori (inchiostro e carta), mezzitoni, grafica a quadretti in stile anni '70 |
| **Sessione tipo** | Pochi minuti: scavi, vendi, compri, aspetti che i gatti riempiano di nuovo la lettiera |

**Fantasia del giocatore:** il gatto seppellisce di tutto nella lettiera. Il giocatore è un cercatore d'oro domestico: scava con la paletta, setaccia, scopre roba di valore e la rivende per comprare attrezzatura migliore.

**Pilastri di design**

1. **Scavare deve essere soddisfacente.** La sabbia frana davvero, il setaccio si scuote fisicamente, la scoperta ha un lampo e un suono.
2. **Scegliere dove scavare conta.** I bozzi in superficie danno indizi, la profondità dà rarità, e la frana obbliga a insistere nello stesso punto.
3. **Crescita leggibile.** Ogni potenziamento cambia in modo visibile cosa fai: la paletta più grande si vede, la lettiera più grande si vede.
4. **Estremo minimalismo visivo.** Solo forme vettoriali o a quadretti, solo due colori.

---

## 2. Game design

### 2.1 Core loop

```
 ┌──────────────┐   clic   ┌───────────────┐  scuoti  ┌──────────────┐
 │  LETTIERA    │ ───────▶ │   SETACCIO    │ ───────▶ │   OGGETTI    │
 │ scegli dove  │  1 scavo │ la sabbia cade│          │ raccogli /   │
 │ scavare      │          │ dalla rete    │          │ apri o tieni │
 └──────────────┘          └───────────────┘          └──────┬───────┘
        ▲                                                    │
        │            ┌──────────────┐    vendi   ┌───────────▼──┐
        └─────────── │   NEGOZIO    │ ◀───────── │   BOTTINO    │
          paletta,   │ potenziamenti│     $      │ inventario   │
          lettiera…  └──────────────┘            └──────────────┘
```

**Freno principale:** i **gatti**. Si scava senza limiti, ma la roba da trovare arriva solo con le loro visite, e ogni scavo consuma sabbia (vedi 2.7).

### 2.2 La lettiera (vista dall'alto)

- La lettiera è una **griglia di celle**, e ogni cella ha un'**altezza di sabbia** (un numero decimale).
- La sabbia viene mostrata a **mezzitoni**: in ogni cella c'è un quadratino, più grande dove c'è più sabbia. Una buca appare quindi come una zona più chiara.
- **Scavo:** il giocatore clicca e la paletta (un'area quadrata L×L) toglie fino a `profondità` cm di sabbia da ogni cella dell'area.
- **Frana:** subito dopo, la sabbia intorno scivola nella buca finché i dislivelli tornano sotto una soglia (angolo di riposo). La frana richiude in parte la buca.
- **Indizi:**
  - le **cacche** stanno vicino alla superficie e alzano un **bozzo** ben visibile;
  - i **clump di pipì** alzano un bozzo leggero;
  - gli oggetti sepolti **non si vedono mai** nella lettiera: si scoprono solo nel setaccio.
- **Profondità = rarità:** i tesori più profondi tendono a essere più rari. Per arrivarci bisogna scavare più volte nello stesso punto o comprare una paletta più profonda.
- **La sabbia si esaurisce:** quella tolta non torna. Una cella sotto 0.8 cm è **vuota** (si vede il fondo): scavarci non rende quasi nulla, e i gatti la evitano finché c'è sabbia altrove.
- **Piena al X%:** nella barra in alto, è la sabbia rimasta rispetto a quando la lettiera è stata riempita (100% a inizio partita).
- **Ritmo dei gatti:** la percentuale moltiplica la velocità del loro timer: ×1 al 100%, ×0.5 al 50%, fino a un **minimo di ×0.01** a lettiera vuota. I gatti in pratica smettono di venire: tenere la sabbia alta conta molto.
- **Sabbia nuova:** si compra nel negozio a prezzo fisso ($20). Riempie la lettiera, lascia dov'erano gli oggetti ancora sepolti e **non** ne aggiunge: quelli nuovi li portano i gatti.

### 2.3 Il setaccio

Il setaccio è un piccolo spazio fisico nel pannello laterale.

1. **Versamento:** la sabbia raccolta cade dall'alto e forma un **mucchio** sopra la rete. Gli oggetti cadono insieme alla sabbia e restano **nascosti** sotto il mucchio. Non si sovrappongono: si appoggiano alla rete o l'uno sull'altro, senza mai ruotare, e la pila si allarga da sola (7.4).
2. **Scuotimento:**
   - si trascina il mouse sul setaccio, lo si muove sopra il setaccio **o sopra la lettiera**, oppure si tiene premuto SPAZIO;
   - il setaccio oscilla, il mucchio si allarga e i granelli cadono dalla rete, accumulandosi in un mucchietto sotto;
   - c'è anche un setacciamento passivo lento, che migliora col potenziamento *Setaccio*.
3. **Scoperta:** quando il mucchio sopra un oggetto scende sotto metà della sua altezza, l'oggetto viene **rivelato** con un lampo (colori invertiti), un piccolo ingrandimento, un'etichetta con nome e valore e un arpeggio sonoro.
4. **Raccolta:** si clicca l'oggetto, oppure si usa *Raccogli tutto*. Niente finisce nel bottino da solo: anche facendo nuovi scavi, gli oggetti restano nel setaccio finché il giocatore non li raccoglie.

Si può scavare anche con la sabbia ancora nel setaccio: quella nuova si **aggiunge** al mucchio. Il setaccio però ha una **capienza** (1200 granelli, `SIEVE_MAX`, contando anche quelli in versamento). Se lo spazio non basta per uno scavo intero, la paletta prende solo la parte che ci sta e il resto della sabbia rimane nella lettiera. Quando lo spazio libero scende sotto 40 granelli il setaccio è **pieno**: non si scava finché non lo si scuote, e la riga sotto il setaccio lo segnala. Così scavare tanto ha senso solo se si setaccia altrettanto in fretta, e il potenziamento *Setaccio* (setacciamento automatico) diventa più utile.

### 2.4 Oggetti

| Tipo | Dove si trova | Valore | Interazione |
|---|---|---|---|
| **Cacca** | Vicino alla superficie (fa un bozzo) | `peso / 12`, minimo $1. Peso tra 10 e ~65 g, cresce col cibo | Si raccoglie |
| **Clump di pipì** | Profondità media (25–90%) | `peso / 18` se venduto chiuso. Peso tra 30 e 260 g | Si apre un popup: nel bottino chiuso **oppure** aperto a colpi |
| **Tesoro** | Qualsiasi profondità, più rari in fondo | Valore base ±15/20% | Si raccoglie |

**Aprire i clump di pipì (scelta rischio/ricompensa):**

Cliccando un clump di pipì nel setaccio si apre un popup in stile lootbox al centro dello schermo. Il clump sta in mezzo, con raggi a mezzitoni, un riflesso che lo attraversa e scintille. Il giocatore sceglie:
- **Tienilo chiuso:** va nel bottino e vale `peso / 18`, guadagno sicuro. Si può fare solo prima del primo colpo.
- **Aprilo:** lo si picchietta finché si rompe. Il popup mostra la probabilità di trovare un tesoro.
- **✕ o Esc** (prima del primo colpo): resta nel setaccio e si decide dopo.

Regole:
- Colpi necessari: `max(2, ceil(peso/70) + 1 − livello martelletto)`.
- A ogni colpo il clump di pipì perde il 22% dei pixel rimasti, che schizzano via. L'ultimo lo fa esplodere.
- Probabilità che dentro ci sia un tesoro: `28% + 8% × martelletto + 3% × cibo`.
- Se c'è un tesoro, la sua rarità dipende dal peso del clump di pipì, e finisce nel bottino. Se è vuoto ("…solo sabbia") non si guadagna nulla.
- *Raccogli tutto* e un nuovo scavo mettono nel bottino i clump di pipì chiusi.

**Distribuzione alla generazione:** la quota di tesori è `22% + 4% × livello cibo`. Il resto si divide a metà tra cacche e clump di pipì. Il numero di oggetti è `larghezza × altezza × 0.028 × densità della lettiera`.

### 2.5 Tesori (20 tipi, 5 livelli di rarità)

| Livello | Tesori (valore base) |
|---|---|
| **0** comune | Croccantino ($1) · Elastico ($2) · Graffetta ($3) · Tappo ($4) · Lisca ($5) |
| **1** | Bottone ($9) · Pallina ($11) · Dado ($13) · Mattoncino ($14) · Moneta ($16) |
| **2** | Calzino ($26) · Topolino ($30) · Chiave ($36) · Dentino ($42) |
| **3** raro | Orecchino ($95) · Auricolare ($120) · Anello ($150) |
| **4** leggendario | Gemma ($400) · Fede d'oro ($600) · Moneta antica ($900) |

**Scelta del livello:**

```
s = profondità_relativa × 2.2
  + cibo × 0.45
  + lettiera × 0.25
  + rumore(±0.9)
  + (4% di probabilità: +1)
livello = clamp(floor(s), 0, 4)
```

`profondità_relativa` va da 0 (superficie) a 1 (fondo). Con cibo e lettiera al livello base, il livello 4 si trova solo con molta fortuna. I potenziamenti spostano tutta la curva verso l'alto.

### 2.6 I gatti

- Si parte con 1 gatto e se ne comprano altri nel negozio, **fino a 5**. Ognuno ha il suo timer, quindi più gatti significano bisogni più frequenti.
- Siedono accanto alla lettiera e ogni tanto sbattono gli occhi. Sotto ognuno una **barretta** si riempie fino alla prossima visita (più lentamente se c'è poca sabbia).
- **Ogni 35–60 secondi** a lettiera piena (di più se c'è meno sabbia, vedi 2.2) ciascun gatto entra in un punto che ha ancora sabbia (miagolio, "…", poi "PLOP"):
  - lascia 1 o 2 oggetti tra cacche (55%) e clump di pipì, appena sotto la superficie, con il loro bozzo;
  - con probabilità `25% + 5% × cibo` lascia anche un tesoro poco profondo ("cose che ha ingoiato").
- Non entrano se la lettiera ha già il massimo di oggetti sepolti (il tetto della lettiera, vedi sotto). Una visita non supera mai il tetto: gli oggetti in più non vengono lasciati.
- Dopo gli oggetti iniziali, sono l'unica fonte di roba da trovare.

### 2.7 I limiti

Non c'è un limite agli scavi. A frenare il giocatore sono:
- **i timer dei gatti:** gli oggetti nuovi arrivano solo con le loro visite;
- **la sabbia:** ogni scavo ne toglie, e meno sabbia c'è più i gatti rallentano (2.2);
- **il setaccio:** ha una capienza; quando è pieno non si può scavare finché non lo si scuote (2.3).

**Indicatore "Tesori"** (barra in alto): oggetti sepolti / tetto della lettiera, per esempio `5/10`. Conta tutti gli oggetti, anche cacche e clump di pipì. Il tetto dipende dalla lettiera (10 · 20 · 35 · 60 · 100, vedi 2.8): quando è raggiunto i gatti non usano la lettiera finché non si scava. Un salvataggio fatto con le regole vecchie può superare il tetto (per esempio `35/10`): i gatti aspettano finché non si torna sotto.

### 2.8 Negozio (potenziamenti)

| Potenziamento | Effetto | Valori per livello | Costi |
|---|---|---|---|
| **Paletta · larghezza** | Lato dell'area di scavo (celle) | 3 · 4 · 5 · 6 · 7 · 9 | – · 30 · 120 · 420 · 1300 · 4200 |
| **Paletta · profondità** | cm di sabbia tolti a ogni scavo | 2 · 3 · 4 · 5.5 · 7 · 9 | – · 45 · 160 · 520 · 1600 · 5200 |
| **Lettiera** | Dimensione, profondità, densità e rarità | Vaschetta · Classica · Grande · Coperta XL · Vasca da bagno | – · 160 · 750 · 2600 · 9000 |
| **Gatti** | Numero di gatti | 1 · 2 · 3 · 4 · 5 | – · 60 · 240 · 900 · 3200 |
| **Cibo del gatto** | Rarità dei tesori, quota di tesori, peso delle cacche | Discount · Crocchette · Umido · Premium · Gourmet | – · 90 · 420 · 1600 · 6200 |
| **Setaccio** | Velocità del setacciamento passivo | ×0.25 · ×0.6 · ×1.1 · ×1.8 · ×3 | – · 40 · 210 · 800 · 3000 |
| **Martelletto** | −1 colpo per clump di pipì (minimo 2), +8% tesoro dentro | lv0 · lv1 · lv2 · lv3 | – · 70 · 450 · 2200 |

**Sabbia nuova** è in cima al negozio: costo fisso $20, si può ricomprare ogni volta che serve.

**Lettiere:**

| Nome | Griglia | Profondità (H) | Densità oggetti | Tetto oggetti sepolti |
|---|---|---|---|---|
| Vaschetta | 21×14 | 7 | ×1.0 | 10 |
| Classica | 27×18 | 8 | ×1.15 | 20 |
| Grande | 34×22 | 9.5 | ×1.3 | 35 |
| Coperta XL | 42×26 | 11 | ×1.5 | 60 |
| Vasca da bagno | 51×30 | 13 | ×1.8 | 100 |

Gli oggetti iniziali (0.028 per cella × densità: 8 · 16 · 27 · 46 · 77) non superano mai il tetto.

Comprare una lettiera nuova la rigenera subito.

### 2.9 Catalogo

È l'elenco dei 20 tesori. Quelli già trovati mostrano ■ e il nome, quelli mancanti □ e dei punti interrogativi. È un obiettivo da collezionista oltre ai soldi.

### 2.10 Tutorial

È un popup ("Come si gioca") in 5 passi: scava, setaccia, raccogli, vendi e migliora, gatti e sabbia.
- Si apre da solo alla prima visita, poi viene segnato come visto nel browser.
- Si riapre col tasto *Come si gioca*.
- Si chiude col bottone, con Esc o Invio, o cliccando fuori.

---

## 3. Direzione artistica

**Riferimenti:** poster a griglia di mezzitoni, ASCII art e dot-matrix (vedi le reference iniziali). L'obiettivo è un'estetica da arcade anni '70 e da grafica tipografica svizzera.

- **Palette:** solo due colori, definiti come variabili CSS:
  - `--ink: #141414` (inchiostro)
  - `--paper: #efe9da` (carta)
  - Il tasto *Inverti* li scambia (modalità scura). Il canvas li rilegge con `readColors()`.
- **Nessuna trasparenza e nessun grigio.** Le sfumature si fanno con la dimensione dei punti (mezzitoni) o col tratteggio a scacchiera (dithering). I bottoni disabilitati hanno il bordo tratteggiato, non l'opacità.
- **Sprite:** piccoli disegni scritti come stringhe (`'#'` = pieno, `'.'` = vuoto) e disegnati come quadratini con 1 px di spazio tra l'uno e l'altro. Danno l'effetto griglia delle reference.
- **Tipografia:**
  - titoli in Helvetica Neue o Arial nero (800), con spaziatura stretta;
  - testi e numeri in monospace (`ui-monospace`, Menlo, Consolas);
  - etichette in maiuscolo con spaziatura larga.
- **Layout:** a sinistra la lettiera, a destra una colonna da 384 px separata da una linea piena, con sezioni divise da linee e liste da tratteggi.

---

## 4. Audio

Tutti i suoni sono sintetizzati con la Web Audio API, senza file audio. L'`AudioContext` viene creato al primo click, come richiedono i browser.

| Evento | Suono |
|---|---|
| Scavo | Due fruscii di rumore filtrato (basso e acuto) |
| Granello che cade | Tic di rumore acuto con frequenza casuale, massimo uno ogni 28 ms |
| Oggetto che atterra nel setaccio | Tonfo di rumore basso |
| Scoperta | Arpeggio a onda quadra. Note e altezza crescono col livello di rarità (5 note per i livelli 3 e 4) |
| Colpo al clump di pipì | Rumore basso più un tono a 110 Hz |
| Moneta / vendita | Due note (988 e 1319 Hz) |
| Acquisto | Arpeggio do-mi-sol-do |
| Errore / clump di pipì vuoto | Nota che scende |
| Gatto | Due toni a onda triangolare con glissando ("miao") |

---

## 5. Interfaccia e controlli

| Azione | Input |
|---|---|
| Scavare | Click sinistro sulla lettiera. Il contorno tratteggiato mostra l'area della paletta |
| Scuotere il setaccio | Trascinare sul setaccio, muovere il mouse sopra il setaccio o la lettiera, oppure tenere premuto **SPAZIO** |
| Raccogliere | Click sull'oggetto rivelato, oppure *Raccogli tutto* |
| Aprire un clump di pipì | Click sul clump di pipì nel setaccio, poi nel popup click ripetuti (o **SPAZIO**) |
| Tenerlo chiuso | *Metti nel bottino* nel popup |
| Vendere | *Vendi* su una riga del bottino, oppure *Vendi tutto* |
| Comprare | *Compra $X* nel negozio (tratteggiato se non bastano i soldi) |
| Riempire la lettiera | *Sabbia nuova* nel negozio |
| Altro | *Come si gioca*, *Inverti*, *Reset* (chiede conferma) |

**Messaggi:** la riga in basso a sinistra racconta cosa succede ("Qualcosa di pesante nella paletta…", "Un gatto sta usando la lettiera."). La riga sotto il setaccio indica l'azione da fare in quel momento.

---

## 6. Architettura tecnica

### 6.1 Struttura del file

`index.html` contiene tutto, diviso in sezioni marcate da commenti `// ===== NOME =====`:

```
<style>            variabili colore, layout a griglia, bottoni, popup tutorial
<body>             #main (header, statistiche, canvas #box, #msg)
                   #side (canvas #sieve, #inv, #shop, #catalog)
                   #clump (popup del clump di pipì), #tut (popup tutorial)
<script>
  DATA             BOXES, FOODS, UP (potenziamenti), T (tesori), CAT (sprite)
  STATE            S (stato salvato), load/save, utilità (rnd, clamp, gauss)
  SOUND            AudioContext, noise(), tone(), sfx.*
  ITEMS            poopBmp, blob, pickTier, makeTreasure, genItem, bump
  BOX              newBox, packBox, startBox, buySand, relax, layout, footprint, input, scoop
  SIEVE            SV, sieveLoad/Room/Full, loadSieve, landGrain, itemPhysics, slide, drainOne, updateSieve, input, collectAll
  CLUMP DI PIPÌ    CL, openClump, hitClump, keepClump, endClump, drawClump
  DRAW             drawBmp, drawBox, drawSieve, strokeRect, dashRect
  UI               updateStats, renderUI (HTML di bottino, negozio, catalogo), click
  LOOP             updateEnergy, updateCat, frame()
  TEMPO FUORI      catchUp, eventi visibilitychange e pagehide
  tutorial         showTut, primo avvio
```

### 6.2 Stato

**Stato salvato `S`** (persistente):

```js
{
  money,                     // soldi attuali
  up: { width, depth, box, cats, food, sieve, hammer },  // livelli (indici)
  inv: { [nome]: {c, v, tier} },   // bottino raggruppato: quantità, valore totale
  found: { [chiave_tesoro]: true }, // catalogo
  box: {b, full, hg, items}, // lettiera: livello, riferimento del 100%, altezze, oggetti sepolti
  earned,                    // totale guadagnato (per statistiche future)
  seen                       // Date.now() dell'ultimo salvataggio, per il tempo fuori dal gioco
}
```

`val(k)` restituisce il valore effettivo del potenziamento: `UP[k].vals[S.up[k]]`.

**Stato di lavoro** (di `B` si salvano solo altezze e oggetti, `SV` non si salva):
- `B`, la lettiera:
  - `w, h, H`: griglia e profondità massima;
  - `hg`: altezze (`Float32Array`);
  - `nz`: rumore fisso per cella, per i granelli;
  - `items`, `fx`, `parts`, `hover`;
  - `fill`, `full`: quanto è piena (0–1) e altezza media a lettiera piena;
  - `cats`: per ogni gatto, timer della visita e del battito d'occhi;
  - `cs, ox, oy`: dimensione della cella e offset sul canvas.
- `SV`, il setaccio:
  - `col[56]`: colonne del mucchio (`Int16Array`);
  - `bot[56]`: mucchietto sotto la rete;
  - `parts`: granelli in volo;
  - `pourQ`: granelli ancora da versare;
  - `items`, `labels`;
  - `E`: energia di scuotimento;
  - `acc`: accumulatore del drenaggio;
  - `shakeX`: oscillazione.

- `CL`, il popup del clump di pipì (`null` se chiuso): voce del setaccio, colpi totali, premio, frammenti. Mentre è aperto `#app` è `inert`.

### 6.3 Ciclo di gioco

`frame(now)` gira con `requestAnimationFrame`. `dt` è limitato a 50 ms.

```
relax() ×2            → frana della sabbia nella lettiera
updateSand()          → "Piena al", "Tesori", avviso, bottone della sabbia
updateCat(cat, dt)    → visite, per ogni gatto
updateMoney()         → soldi nella barra in alto
updateSieve(dt)       → versamento, scuotimento, drenaggio, fisica, scoperte
drawBox(dt), drawSieve(), drawClump(dt) se il popup è aperto
salvataggio ogni 5 s
```

**Tempo fuori dal gioco.** Con la scheda nascosta o la pagina chiusa `requestAnimationFrame` si ferma, e il limite su `dt` impedisce di recuperare il tempo al ritorno. Ci pensa `catchUp()`:
- `save()` scrive `S.seen = Date.now()`; si salva anche quando la scheda viene nascosta (`visibilitychange`) e quando la pagina si chiude (`pagehide`);
- all'avvio e quando la scheda torna visibile, `catchUp()` calcola i secondi da `S.seen` (al massimo `AWAY_MAX` = 8 ore; niente sotto i 2 s) e chiama `updateCat` a passi di `AWAY_STEP` = 0,5 s per tutti i gatti, ricalcolando `fill` quando cambiano gli oggetti;
- durante la simulazione `quiet = true` zittisce `msg()` e `sfx.meow()`; alla fine un solo messaggio dice quanti regalini sono arrivati;
- valgono le stesse regole del gioco attivo: ritmo dei gatti legato alla sabbia (`catPace`) e tetto agli oggetti sepolti (`maxItems`). 8 ore costano poche decine di millisecondi.

I timer dei gatti non si salvano: a ogni caricamento ripartono da 20–45 s, sia nel gioco sia nella simulazione.

Le parti HTML (bottino, negozio, catalogo) **non** vengono ridisegnate a ogni frame. `renderUI()` si chiama solo quando qualcosa cambia (vendita, acquisto, raccolta) e salva anche lo stato.

### 6.4 Rendering

- Canvas 2D con solo `fillRect` e `fillText`: niente path, niente immagini, niente antialiasing visibile.
- **Lettiera:**
  - lato del punto = `cs × (0.12 + 0.72·v³) × (0.75 + 0.45·rumore)`, dove `v = altezza / H`;
  - l'esponente 3 rende ben visibili le buche;
  - le celle vuote (sotto 0.8 cm) non si disegnano: si vede il fondo.
- **Oggetti nella lettiera:** non si disegnano.
- **Setaccio:**
  - ordine di disegno: oggetti, poi mucchio (ogni colonna riempie prima un rettangolo color carta, così copre gli oggetti), poi granelli in volo, poi etichette;
  - lo scuotimento è un `translate(shakeX)`;
  - sprite a 5 px per pixel.
- Il canvas della lettiera si ridimensiona sul contenitore (`layout()` su `resize`). La cella è il massimo intero che ci sta.

---

## 7. Algoritmi e sistemi

### 7.1 Generazione della lettiera (`newBox`)

```
altezza(x,y) = H × (0.88 + 0.05·sin(0.35x+φ1)·cos(0.42y+φ2) + 0.04·random)
```

Dà una superficie quasi piatta con ondulazioni morbide. Poi vengono generati `round(w·h·0.028·densità)` oggetti, e `bump()` alza i bozzi:
- cacca: +0.9, raggio 1.6;
- clump di pipì: +0.35, raggio 1.8.

### 7.2 Frana (`relax`)

Rilassamento su una griglia di altezze, controllando solo i vicini a destra e in basso:

```
per ogni coppia di celle adiacenti (i, j):
  d = h[i] − h[j]
  se |d| > R (1.05):
      t = (d − sign(d)·R) × 0.22
      h[i] −= t ; h[j] += t
```

- La massa si conserva.
- Due passaggi per frame danno una frana visibile ma veloce.
- La soglia R lascia stare i bozzi piccoli (indizi) e fa crollare le pareti delle buche.

### 7.3 Scavo (`scoop`)

1. Si calcola l'area L×L centrata sulla cella cliccata e la si tiene dentro la lettiera (`footprint`).
2. Per ogni cella: `r = min(h, profondità)`; il volume possibile è `V = Σr` e i granelli voluti sono `min(SCOOP_MAX, round(V × 7))`. Se il setaccio ha meno spazio (`sieveRoom()`), si prende solo la frazione `parte = granelli che entrano / granelli voluti`: ogni cella perde `r × parte`.
3. Un oggetto è **preso** se il suo centro è nell'area (±0.3) **e** `z ≥ altezza_dopo − 0.35`, cioè se lo scavo è arrivato al suo livello.
4. Effetti: rettangolo che si allarga, schizzi di granelli, suono.
5. `loadSieve(granelli, presi)`: i granelli si aggiungono a quelli da versare (`pourQ`) e gli oggetti presi si aggiungono a quelli già nel setaccio, che restano dove sono.

Lo scavo è bloccato quando `sieveFull()`, cioè quando restano meno di `SIEVE_MIN_ROOM` granelli di spazio. Il carico del setaccio (`sieveLoad()`) è mucchio + `pourQ` + granelli in caduta sopra la rete.

### 7.4 Setaccio

- **Granelli:** `min(900, round(V × 7))` per scavo (meno se il setaccio è quasi pieno), versati a 16 per frame, centrati su un punto casuale nuovo a ogni scavo. Nel setaccio ci stanno al massimo `SIEVE_MAX` = 1200 granelli.
- **Fisica dei granelli:**
  - gravità di 0.35 per frame;
  - sopra la rete, un granello si ferma sulla cima della sua colonna (`landGrain`, massimo `SIEVE_COL_MAX` = 36, il bordo del setaccio); se la colonna è già al massimo, il granello scivola sulla colonna libera più vicina, così la sabbia versata non si perde;
  - sotto la rete, cade sul mucchietto (`bot[c]++`, massimo 16).
- **Scorrimento del mucchio:**
  - se due colonne vicine differiscono più della soglia (2, oppure 1 quando si scuote), un granello passa dalla più alta alla più bassa;
  - scuotendo si fanno due passaggi per frame.
- **Drenaggio** (granelli che passano dalla rete per frame):

  ```
  acc += (setaccio × 0.45 + E × 1.4) × (1 + totale/450)
  ```

  Ogni unità dell'accumulatore toglie un granello dalla colonna più alta tra 6 scelte a caso e lo fa cadere sotto la rete.
- **Energia di scuotimento E** (massimo 6):
  - trascinare aggiunge `|dx| × 0.06`;
  - muovere sopra il setaccio aggiunge `|dx| × 0.012`;
  - muovere sopra la lettiera aggiunge `(|dx| + |dy|) × 0.012`;
  - SPAZIO o il tasto tenuto aggiungono 0.35 per frame;
  - decade ×0.9 per frame;
  - l'oscillazione è `shakeX = sin(55t) × min(5, 1.6E)`.
- **Fisica degli oggetti** (`itemPhysics`, a ogni frame): ogni oggetto è un rettangolo grande quanto il suo sprite e **non ruota mai**.
  1. *Separazione:* due oggetti che si compenetrano (sovrapposizione verticale oltre 1 px) si spingono via in orizzontale, al massimo 3 px per frame; se uno è contro il bordo, si sposta solo l'altro.
  2. *Gravità e appoggio:* dal basso verso l'alto, ogni oggetto cade (0.4 per frame) fino al primo appoggio sotto di lui: la rete oppure la cima di un oggetto che si sovrappone in orizzontale. Così gli oggetti si impilano invece di sovrapporsi.
  3. *Il mucchio si allarga:* un oggetto appoggiato su un solo oggetto, o non centrato tra quelli che lo reggono, scivola via dal loro centro (0.35 px per frame, 0.9 se sporge oltre il bordo, + 0.15·E scuotendo) e ricade quando perde l'appoggio. Resta fermo solo se è incastrato tra due oggetti.
  4. *Scuotimento:* gli oggetti appoggiati scivolano di `shakeX × 0.05 × caso`.
  - Gli spostamenti orizzontali passano da `slide`, che si ferma contro un oggetto di fianco o contro il bordo.
  - Il tonfo suona al primo atterraggio e quando un oggetto ricade da una certa altezza.
  - Gli sprite si disegnano a coordinate intere, mai a metà pixel.
- **Scoperta:** un oggetto atterrato viene rivelato quando la sabbia che lo copre (colonna più alta sotto di lui, meno l'altezza a cui poggia) è meno di metà della sua altezza e il versamento è finito. Un oggetto in cima a una pila si scopre quindi prima di quelli sotto.
- **Click o trascinamento:** se il puntatore si muove meno di 8 px è un click (raccogli, o apri il popup del clump di pipì), altrimenti è uno scuotimento.

### 7.5 Generazione dei clump di pipì (`blob`)

Il raggio è `2 + round(peso/75)`. Il contorno si deforma con 8 settori angolari, ognuno con un raggio tra 0.72 e 1.12 volte quello base. Dentro c'è un 18% di buchi casuali, per un aspetto granuloso. Lo sprite si può modificare: i colpi tolgono pixel.

---

## 8. Parametri di bilanciamento

Tutte le costanti principali sono in cima allo script (`BOXES`, `UP`, `T`) o dentro le funzioni indicate qui.

| Parametro | Valore | Dove |
|---|---|---|
| Densità oggetti | 0.028 per cella × densità della lettiera | `newBox` |
| Quota tesori | 22% + 4%·cibo | `genItem` |
| Valore cacca / clump di pipì | peso/12, peso/18 | `genItem` |
| z cacca / clump di pipì / tesoro | H−[0.6,2.6] · H·[0.25,0.9] · H·(1−df)·0.92 | `genItem` |
| Soglia di frana R | 1.05 (passo 0.22, 2 passaggi per frame) | `relax` |
| Tolleranza di presa | area ±0.3, z ≥ h−0.35 | `scoop` |
| Granelli per cm³ | 7 (massimo 900 per scavo) | `SCOOP_MAX`, `scoop` |
| Capienza del setaccio | 1200 granelli, pieno sotto 40 di spazio | `SIEVE_MAX`, `SIEVE_MIN_ROOM` |
| Altezza massima del mucchio | 36 righe per colonna | `SIEVE_COL_MAX` |
| Probabilità tesoro nel clump di pipì | 28% + 8%·martelletto + 3%·cibo | `clumpChance` |
| Costo sabbia nuova | $20 fisso | `SAND_COST` |
| Cella vuota | sotto 0.8 cm | `EMPTY_H` |
| Ritmo dei gatti | ×(sabbia rimasta), minimo ×0.01 | `catPace`, `CAT_MIN` |
| Tetto oggetti sepolti | 10 · 20 · 35 · 60 · 100 per lettiera | `BOXES[].max`, `maxItems` |
| Intervallo visite di ogni gatto | primo dopo 20–45 s, poi 35–60 s | `newBox`, `updateCat` |

**Ritmo atteso a inizio partita:** scavi da 3×3×2 cm, uno per ogni setacciata. Ogni scavo su un bozzo rende circa $2–5, a volte un tesoro di livello 0–1. I primi acquisti (Larghezza $30, Profondità $45, un secondo gatto $60) arrivano in 1 o 2 cicli di scoop.

> ⚠️ Il bilanciamento è **provvisorio** e non è stato provato in partite lunghe.

---

## 9. Salvataggio

- Chiave `localStorage`: `lettiera-save` (stato `S`, in JSON). I vecchi salvataggi con *Fiato* e *Ritmo* (potenziamenti tolti) ricevono indietro i soldi spesi. Si salva ogni 5 s e a ogni `renderUI()`.
- Si salva anche quando la scheda viene nascosta e quando la pagina si chiude. `S.seen` registra l'orario dell'ultimo salvataggio: al ritorno il tempo trascorso (fino a 8 ore) viene recuperato simulando le visite dei gatti (vedi 6.3, *Tempo fuori dal gioco*).
- Chiave `lettiera-tut`: indica che il tutorial è già stato visto.
- Al caricamento lo stato salvato viene unito ai valori di default (`S0`), così i campi aggiunti in versioni successive non rompono i vecchi salvataggi.
- Ogni accesso a `localStorage` è dentro un `try/catch`: dove il salvataggio è bloccato (pagine `data:`, alcune anteprime, modalità privata restrittiva) il gioco funziona lo stesso, solo senza salvare.
- La lettiera viene salvata (`packBox`), così ricaricare la pagina non dà sabbia gratis. Il contenuto del setaccio **non** viene salvato.
- *Reset* cancella il salvataggio e riporta tutto ai valori iniziali.

---

## 10. Come estendere il gioco

**Aggiungere un tesoro:** una riga nell'array `T`:

```js
{k:'chiave_unica', n:'Nome visibile', v:VALORE, t:LIVELLO_0_4, b:[
  '.##.',
  '####',   // '#' = pixel pieno, '.' = vuoto
]},
```

Compare in automatico nella generazione, nel catalogo e nel bottino.

**Aggiungere un potenziamento:** una voce in `UP` con:
- `n`: nome;
- `d`: descrizione;
- `vals`: valori per livello;
- `cost`: costi, il primo è 0;
- `f`: formattazione.

Poi va aggiunta la chiave in `S0.up` e usato `val('chiave')` dove serve. Il negozio la mostra da solo.

**Aggiungere una lettiera:** una voce in `BOXES` e un livello in più in `UP.box.vals` e `UP.box.cost`.

**Aggiungere un tipo di oggetto** (es. "giocattolo rotto da ricomporre"):
1. un nuovo ramo `kind` in `genItem`;
2. un'etichetta in `updateSieve` (scoperta);
3. il comportamento al click in `pointerup` del setaccio, come per `openClump`.

---

## 11. Limiti noti e idee future

**Limiti attuali**
- Solo desktop: non c'è un layout pensato per il mobile, e il touch funziona ma senza adattamenti.
- Il contenuto del setaccio non viene salvato: ricaricando la pagina si perde.
- Bilanciamento a occhio, nessuna curva di progressione verificata.
- L'oggetto è preso se il suo centro sta nell'area, indipendentemente dalla dimensione dello sprite.
- Non c'è un controllo del volume né un tasto per togliere l'audio.

**Idee per le prossime iterazioni**
- **Gatti con "personalità"** diverse (ladro, ingordo, schizzinoso), ognuno con la sua tabella di tesori.
- **Strumenti speciali:** metal detector (rivela i tesori metallici vicini), rastrello (smuove la superficie), paletta forata (setaccia mentre scava).
- **Eventi:** "il gatto ha rubato le chiavi di casa" con un tesoro unico da ritrovare entro un tempo limite.
- **Collezioni:** set di oggetti (es. tutte le monete) che danno bonus permanenti.
- **Prestigio:** "adotta un nuovo gatto", che azzera la progressione in cambio di moltiplicatori.
- **Sabbie diverse:** silice, mais, pellet di legno, ognuna con una frana e un setacciamento diversi.
- **Feedback:** schermo che trema per i tesori di livello 4, contatore di combo per scoperte consecutive.
- Grafica delle cacche più varia (forme generate come per i clump di pipì).
