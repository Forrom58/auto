# Auto – ritrovare la macchina parcheggiata

Versione: **v2** (06/12/2026). v1: prima versione; v2: tema chiaro/scuro. PWA per Android (Realme) e iPhone, per ipovedenti. Ogni telefono salva la propria posizione (non è condivisa).

## Cosa fa
- **La macchina è qui**: legge il GPS per massimo 15 secondi (si ferma prima se la precisione arriva a 12 m), salva la posizione nel telefono (localStorage, chiave `auto_posizione`) e dice a voce via, numero civico e precisione.
- **Dov'è la macchina**: dice la via salvata e apre **Google Maps** in navigazione **a piedi** con guida vocale (`google.navigation:q=lat,lon&mode=w`); se non si apre, dopo 1,5 s usa l'indirizzo web `https://www.google.com/maps/dir/?api=1&destination=…&travelmode=walking&dir_action=navigate`.
- **Su iPhone** (riconosciuto automaticamente) apre invece **Mappe di Apple** con percorso a piedi (`https://maps.apple.com/?daddr=lat,lon&dirflg=w`); per partire con la guida vocale si preme "Vai". Waze scartato: non ha la navigazione a piedi. Su iPhone l'app si installa da Safari → Condividi → Aggiungi alla schermata Home.
- Riquadro sotto i tasti: via, giorno/ora del salvataggio e precisione.
- **Tema chiaro / scuro**: all'avvio segue il tema del telefono; il tastino tondo in alto (sole = passa al chiaro, luna = passa allo scuro) cambia tema e lo ricorda su quel telefono (localStorage, chiave `auto_tema`). Ogni telefono ha la sua scelta. Il cambio tema è silenzioso.

## Dettagli
- Nome della via: servizio gratuito OpenStreetMap Nominatim (serve internet; senza rete la posizione si salva lo stesso, senza nome della via).
- Voce: sintesi vocale del telefono in italiano.
- Una sola posizione salvata: un nuovo salvataggio sostituisce il precedente.
- Colori tema scuro: sfondo nero, tasti viola scuro #3A2F5B, testo #D6CEE6.
- Colori tema chiaro: sfondo bianco, tasti viola chiaro #CFC4EA, testo #1E1830.
- Versione visibile in alto a destra (`v2`): aggiornarla in index.html insieme a `CACHE` in sw.js.

## Icona
Standard comune (vedi C:\Appoggio-Claude\ICONE\ICONE-DELLE-MIE-APP.md): scritta **AUTO**, sfondo #3A2F5B, fascia #C4B8E0, scritta #251C40, disegno (macchina con segnaposto, linee 18 px) #E4DCF2. Sorgente: `C:\Appoggio-Claude\ICONE\auto_disegno.svg` (+ `auto-512.png`), generata con lo script del file ICONE-DELLE-MIE-APP.md. Maskable al 90%.

## File
I file da caricare stanno in C:\Appoggio-Claude\AUTO\DA-CARICARE:
icon-192.png, icon-512.png, icon-maskable-512.png, index.html, manifest.json, PROGETTO.md, sw.js

Si caricano tutti su GitHub (repository suggerito: `forrom58/auto`, GitHub Pages ramo main, root → https://forrom58.github.io/auto/).

## Limiti noti
- GPS in città: errore 5–20 m, di più tra palazzi alti.
- Il permesso di posizione va concesso alla prima pressione.
