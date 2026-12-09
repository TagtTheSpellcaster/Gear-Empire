# Gear & Empire

[![Version](https://img.shields.io/badge/version-v1.0-c5a059?style=flat-square)](https://github.com)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-b87333?style=flat-square)](https://www.gnu.org/licenses/gpl-3.0)
[![HTML5](https://img.shields.io/badge/HTML5-Single%20File-2b6cb0?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-2b8a56?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Web Audio API](https://img.shields.io/badge/Web%20Audio%20API-Procedural%20Audio-c42b32?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![D3.js](https://img.shields.io/badge/D3.js-d3--geo%20%26%20TopoJSON-755926?style=flat-square)](https://d3js.org/)

**Gear & Empire** (Tabula Mundi Mechanica — 1889) e un gioco di strategia da tavolo a turni ispirato al classico Risiko, ambientato in un universo Steampunk vittoriano e racchiuso interamente in un singolo file HTML (`gear_and_empire.html`).

[Puoi giocarci qui](https://tagtthespellcaster.github.io/Gear-Empire/)

---

## Caratteristiche Principali

- **Cartografia Geografica Reale in SVG (100vh):** Proiezione mondiale naturale realizzata con `d3-geo` e `topojson-client` (`world-atlas`), suddivisa nei **6 Continenti** e nei **42 Territori classici**, completa di rotte marittime curve, rosa dei venti, reticolato nautico in Blu Prussiano e cartiglio vittoriano.
- **Zoom Ottico e Pan Fluido:** Ingrandimento dal **100% al 300%** tramite rotella del mouse (centrato sul cursore) o controlli ottici dedicati in ottone, con trascinamento vincolato ai bordi interni dell'atlante.
- **Quattro Potenze Belligeranti:**
  - **Flotta Cremisi** (Giocatore Umano)
  - **Legione d'Ottone** (Intelligenza Artificiale)
  - **Guardia del Vapore** (Intelligenza Artificiale)
  - **Corporazione Etere** (Intelligenza Artificiale)
- **Meccaniche Strategiche Complete:**
  - **Fasi del Turno:** Rinforzi (territori posseduti diviso 3, minimo 3, piu bonus continente), Attacco con **Manometri a Vapore** (fino a 3 manometri contro 3, parita a favore del difensore, fuoco singolo o assalto totale) e Spostamento Strategico.
  - **Obiettivi Segreti:** Mazzo di 10 direttive imperiali segrete assegnate all'inizio della campagna (conquista di continenti specifici, controllo di 24 province, guarnigioni presidiate o annientamento di una fazione rivale).
  - **Carte Territorio e Tris Steampunk:** Mazzo completo delle 42 province piu 2 Jolly con emblemi **Cannone a Vapore**, **Ingranaggio** e **Dirigibile** (+4, +6, +8, +10 Automi e +2 Automi extra per ogni provincia posseduta raffigurata sulle carte giocate).
- **Feedback Tattico e Visivo:** Animazione elastica sui gettoni rinforzati, vettori di movimento sulla mappa e dispacci tattici auto-chiudenti per le offensive e i ridispiegamenti delle fazioni avversarie, affiancati dal Telegrafo di Guerra cronologico.
- **Sound Design e Ambience Procedurali (Web Audio API):** Sintesi sonora interamente via codice senza file audio esterni, con effetti meccanici dedicati (ingranaggi, sfiati di vapore, cannoni, corazze, relè telegrafici Morse e ottoni imperiali) e sottofondo ambientale indipendente della sala tattica (motori del dirigibile, condotte a vapore, cronometro navale ed eventi meccanici casuali).

---

## Avvio e Utilizzo

1. Scarica o clona il repository.
2. Apri il file `gear_and_empire.html` in qualsiasi browser moderno (Chrome, Firefox, Edge, Safari).
3. Nessuna installazione, build o server locale richiesto (e necessaria una connessione internet solo al caricamento iniziale per recuperare D3.js, TopoJSON e la geometria `world-atlas` da jsDelivr, con fallback frattale integrato).

---

## Licenza

Questo progetto e distribuito sotto licenza **GNU General Public License v3.0 (GPL-3.0)**. Consulta il file `LICENSE` o [gnu.org/licenses/gpl-3.0](https://www.gnu.org/licenses/gpl-3.0) per i dettagli completi.

---

Officina degli Enigmi
Copyright © 2026 by Alessandro Valli
