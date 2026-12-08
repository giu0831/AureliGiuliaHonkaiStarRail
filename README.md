# API REST - Honkai: Star Rail

Questo progetto simula le meccaniche principali di *Honkai: Star Rail*.

---

## 1. Architettura e Integrazione file JSON/API REST

Il programma interroga esclusivamente gli endpoint JSON statici di **StarRailStaticAPI**:

- **`characters.json`**: fornisce metadati base dei personaggi, rarità (4★ / 5★), **Elemento** (*Fire, Ice, Lightning, Wind, Physical, Quantum, Imaginary*) e **Path** (*Destruction, Hunt, Erudition, Harmony, Nihility, Preservation, Abundance*).
- **`character_promotions.json`**: fornisce le statistiche base (`ATK`, `HP`, `DEF`, `SPD`) e i relativi incrementi per livello.
- **`light_cones.json`**: fornisce i metadati base degli equipaggiamenti (rarità e *Path*) da assegnare ai personaggi.
- **`light_cone_promotions.json`**: fornisce le statistiche base (`ATK`, `HP`, `DEF`) e i relativi incrementi per livello dei Light Cone.

---

## 2. Meccaniche di Gioco Principali

### 2.1 Sistema Gacha (Pull) e Gestione Duplicati

- Il giocatore spende la valuta di gioco (**Stellar Jade**) per effettuare estrazioni casuali (*Pull*) dal catalogo scaricato dall'API, ottenendo personaggi e Light Cone di rarità **4★** e **5★**.
- **Sistema Eidolon:** Se viene estratto un personaggio già presente nell'inventario del giocatore, il duplicato sblocca automaticamente un livello **Eidolon** (da `E0` fino a `E6`), conferendo un bonus permanente alle prestazioni del personaggio (es. **+10% ai danni finali** per ogni livello Eidolon sbloccato).

### 2.2 Team Building e Potenziamento (Level Up)

- **Gestione Squadra:** Il giocatore può comporre una squadra di **4 personaggi** e assegnare a ciascuno un **Light Cone**, sommando i valori base di `ATK` e `HP` dell'arma a quelli del personaggio.
- **Progressione:** Tramite un apposito menu di potenziamento, il giocatore può spendere **Punti EXP / Crediti** (ottenuti completando sfide) per aumentare il livello di personaggi e Light Cone.

### 2.3 Incarichi a Requisiti

Rispetto ad Honkai Star Rail che usa un combattimento a turni, il gioco può funzionare come un **gestionale strategico** in cui i personaggi ottenuti tramite Gacha vengono impiegati per superare prove di squadra:

- **Generazione della Missione:** Il sistema crea una missione con una soglia di difficoltà specifica (es. *"Esplorazione del Pianeta Ghiacciato"* – Difficoltà: `1200`).
- **Requisiti di Squadra:** Ogni incarico richiede determinati **Elementi**, **Path** e valori minimi di statistiche (es. almeno 1 personaggio *Fire*, 1 *Abundance* e un `ATK` totale di squadra maggiore di `1200`).
- **Composizione del Team:** Il giocatore deve selezionare la combinazione ottimale tra i personaggi posseduti e i relativi **Light Cone** (che incrementano le statistiche base).
