# 🎯 Open Dart Marvulli 2027 — PDC World Tour Manager & Live Scorer

![HTML5](https://img.shields.io/badge/HTML5-Single--File_App-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-Broadcast_UI-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PWA Ready](https://img.shields.io/badge/PWA-Mobile_%26_Tablet_Ready-10B981?style=for-the-badge)

**Open Dart Marvulli 2027** è una WebApp completa e autonoma (racchiusa in un singolo file HTML, senza dipendenze da server o database esterni) progettata per organizzare, arbitrare e proiettare un torneo di freccette con **2 gironi all'italiana** seguiti da un **tabellone a eliminazione diretta**, ispirata all'estetica televisiva del **PDC World Tour**.

---

## ✨ Caratteristiche Principali

### 1. ⚙️ Configurazione Flessibile del Torneo
- **Da 4 a 64 giocatori**: preset rapidi (`8`, `16`, `24`, `32`, `48`, `64`) o inserimento libero del numero di iscritti.
- **Gestione Gironi A e B**: modifica istantanea dei nomi, spostamento manuale giocatore per giocatore con un clic, divisione alternata (`⇄`) oppure **sorteggio casuale** (`🎲`).
- **Regolamento Darts personalizzabile**:
  - Punteggio di partenza del leg: `101`, `201`, `301`, `401` o `501`.
  - Apertura: **Straight In (Libera)** o **Double In (Doppia obbligatoria)**.
  - Chiusura: **Double Out (Doppia obbligatoria / Bullseye)** o **Straight Out (Libera)**.
  - Punti assegnati per vittoria nei gironi (`2` o `3` punti).

### 2. 🔥 Classifica "Max 3 Frecce" (Highest Visit `0–180`)
- Scheda unificata per monitorare e ordinare il punteggio più alto realizzato con 3 frecce da ciascun giocatore.
- Validazione rigorosa `0–180` con badge celebrativo automatico **`180!`**.
- Aggiornamento manuale oppure **automatico** durante le partite arbitrate tramite il *Live Scorer*.

### 3. 🏆 Fase a Gironi & Criteri di Spareggio Professionali
- **2 Gironi all'italiana (A e B)** con generazione automatica di tutti gli incontri.
- Registrazione sia dei **Set/Leg vinti** sia dei **Punti Residui di fine partita** (es. `0 - 124`).
- **Criteri a pari punti riordinabili** in tempo reale secondo la priorità desiderata:
  1. **Scontro Diretto (Head-to-Head)**
  2. **Differenziale Punti Residui di Chiusura** *(più bassa è la somma dei punti rimasti sul tabellone, migliore è il piazzamento)*
  3. **Miglior Visita a 3 Frecce (`0–180`)**

### 4. 📅 Scaletta Incontri Bilanciata (Anti-Attesa)
- Algoritmo di scheduling intelligente che ordina tutte le partite dei due gironi **bilanciando il numero di gare disputate** da ciascun giocatore ed evitando turni consecutivi o lunghe attese.
- Filtri rapidi per *Tutti*, *Girone A*, *Girone B* e *Da Giocare*, con barra di avanzamento in tempo reale.

### 5. 🥇 Tabellone a Eliminazione Diretta Dinamico
- Calibrazione fino a **64 qualificati**: *32-esimi di Finale*, *Sedicesimi*, *Ottavi*, *Quarti*, *Semifinali* e *Finale*.
- **Scelta libera degli accoppiamenti** al primo turno tramite menu a tendina (con indicazione della posizione ottenuta nel girone) oppure pulsante **⚡ Popola Incrociato (A vs B)**.
- Gestione automatica dei `BYE`, avanzamento istantaneo dei vincitori ai turni successivi e banner celebrativo per il **Campione**.

### 6. 🎯 Live Match Scorer Integrato *(stile Darts Scorer 180)*
- Avviabile direttamente da qualsiasi partita dei Gironi, dell'Ordine Incontri o dell'Eliminazione Diretta cliccando su **`🎯 Gioca Live`**.
- **Inserimento freccia per freccia** (`1ª`, `2ª`, `3ª Freccia`) con tastierino `0 (Miss)`, `1–20`, `25 (Single Bull)`, `50 (Bullseye)` e selettori **`DOPPIA (2x)`** e **`TRIPLA (3x)`**.
- **Suggeritore dinamico di Checkout**: mostra in tempo reale le **varie combinazioni di chiusura possibili** in base al punteggio residuo, alle frecce rimaste nella mano (`3`, `2` o `1`) e alle regole *Double In / Double Out*, cliccabili anche con un tocco rapido.
- Rilevamento automatico del **BUST**, tasto **⌫ Cancella Freccia** (undo multi-livello), calcolo live di **Media a 3 frecce**, **Max visita** e **Frecce tirate**.
- Al salvataggio aggiorna in automatico risultato dell'incontro, punti residui, classifiche, eventuale record *Max 3 Frecce* e passaggio del turno KO.

### 7. 🎨 6 Temi Grafici & Installazione Mobile/Tablet (PWA)
- **4 Temi Scuri Arena**: *PDC Arena Dark*, *Ally Pally Green*, *Royal Premier Navy*, *World Masters Red*.
- **2 Temi Chiari**: *Broadcast Studio*, *Classic Ivory Club*.
- Layout responsive ottimizzato per **Desktop**, **Tablet** (sia *Portrait* che *Landscape*) e **Smartphone**, installabile sulla schermata Home tramite Web App Manifest dinamico.