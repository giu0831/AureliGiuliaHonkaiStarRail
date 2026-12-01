# API REST - Honkai: Star Rail

## 1. Descrizione del Progetto

Questo progetto simula le meccaniche principali di *Honkai: Star Rail*. 

---

## 2. Architettura e Integrazione API REST

Il programma interroga esclusivamente gli endpoint JSON statici di **StarRailStaticAPI**:

* **`characters.json`**: fornisce metadati base dei personaggi, rarità (4★ / 5★), **Elemento** (*Fire, Ice, Lightning, Wind, Physical, Quantum, Imaginary*) e **Path** (*Destruction, Hunt, Erudition, Harmony, Nihility, Preservation, Abundance*).
* **`character_promotions.json`**: fornisce le statistiche base (`ATK`, `HP`, `DEF`, `SPD`) e i relativi incrementi per livello.
* **`character_skills.json`**: contiene i dettagli di *Basic ATK*, *Skill* e *Ultimate*, inclusi i moltiplicatori percentuali reali nell'array `params`.
* **`light_cones.json`** (e relative promozioni): fornisce gli equipaggiamenti da assegnare ai personaggi per aumentarne le statistiche base.

---

## 3. Meccaniche di Gioco Principali

### 3.1 Sistema Gacha (Pull) e Gestione Duplicati

* Il giocatore spende la valuta di gioco (**Stellar Jade**) per effettuare estrazioni casuali (*Pull*) dal catalogo scaricato dall'API, ottenendo personaggi e Light Cone di rarità **4★** e **5★**.
* **Sistema Eidolon:** Se viene estratto un personaggio già presente nell'inventario del giocatore, il duplicato sblocca automaticamente un livello **Eidolon** (da `E0` fino a `E6`), conferendo un bonus permanente alle prestazioni del personaggio (es. **+10% ai danni finali** per ogni livello Eidolon sbloccato).

### 3.2 Team Building e Potenziamento (Level Up)

* **Gestione Squadra:** Il giocatore può comporre una squadra di **4 personaggi** e assegnare a ciascuno un **Light Cone**, sommando i valori base di `ATK` e `HP` dell'arma a quelli del personaggio.
* **Progressione:** Tramite un apposito menu di potenziamento, il giocatore può spendere **Punti EXP / Crediti** (ottenuti completando sfide) per eseguire il `levelUp()` di personaggi e Light Cone, incrementando le statistiche secondo le curve di crescita dell'API.

### 3.3 Incarichi a Requisiti

In alternativa a un combattimento a turni complesso, il gioco può funzionare come un **gestionale strategico** in cui i personaggi ottenuti tramite Gacha vengono impiegati per superare prove di squadra:

* **Generazione della Missione:** Il sistema crea una missione con una soglia di difficoltà specifica (es. *"Esplorazione del Pianeta Ghiacciato"* – Difficoltà: `1200`).
* **Requisiti di Squadra:** Ogni incarico richiede determinati **Elementi**, **Path** e valori minimi di statistiche (es. almeno 1 personaggio *Fire*, 1 *Abundance* e un `ATK` totale di squadra maggiore di `1200`).
* **Composizione del Team:** Il giocatore deve selezionare la combinazione ottimale tra i personaggi posseduti e i relativi **Light Cone** (che incrementano le statistiche base).
* **Calcolo del Successo e Ricompense:** Maggiore è la corrispondenza tra la squadra schierata e i requisiti richiesti, più alta sarà la percentuale di successo calcolata in Java per ottenere **Stellar Jade** e materiali utili a effettuare nuovi pull.
