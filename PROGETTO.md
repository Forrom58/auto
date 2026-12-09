# Auto – ritrovare la macchina parcheggiata

Versione: **v13** (06/12/2026). v1: prima versione; v2: tema chiaro/scuro e Mappe di Apple su iPhone; v3: messaggio vocale e avvisi per cancellare il parcheggio; v4: avvisi solo a voce (nessuna scritta), riquadro nascosto se non c'è parcheggio, "Cancella parcheggio" in fondo alla pagina; v5: "Cancella parcheggio" alzato di 28 px (+ margine di sicurezza della barra di sistema), tastino tema bianco su fondo scuro e nero su fondo chiaro; v6: spazio in basso 28 px + 48 px per la barra dei tasti di Android (sul Realme la pagina finisce sotto la barra), tastino tema lilla #A99BD0 su fondo scuro; v7: bloccato lo scorrimento della pagina (funzione `bloccaScorrimento`: se la pagina supera lo schermo di non più di 90 px, cioè solo per lo spazio della barra, non scorre); v8: tasti rinominati "Parcheggio all'aperto / salva la posizione" e "Parcheggio al chiuso / lascia un messaggio"; dopo il salvataggio della posizione chiede "Vuoi aggiungere un messaggio?" (Sì/No); v9: versione piccola subito dopo il nome "Auto", tastino tema allineato a destra con i tasti, trascinando in giù dall'alto (più di 120 px) la pagina si ricarica (non durante una registrazione); v10: tema chiaro con tasti più scuri (#B3A4DE); v11: "Cancella parcheggio" con lo stesso colore dei tasti grandi (più basso); v12: tolte le domande di cancellazione (12 ore e ritorno dalla mappa), ogni nuovo parcheggio sostituisce il vecchio; v13: sotto "Parcheggio al chiuso" la scritta è "registra un messaggio". PWA per Android (Realme) e iPhone, per ipovedenti. Ogni telefono salva la propria posizione (non è condivisa).

## Cosa fa
- **Parcheggio all'aperto** (riga sotto: salva la posizione; ex "La macchina è qui"): legge il GPS per massimo 15 secondi (si ferma prima se la precisione arriva a 12 m), salva la posizione (localStorage, chiave `auto_posizione`) e dice a voce via, numero civico e precisione. Se il GPS non risponde (es. parcheggio coperto) dice "GPS non disponibile. Lascia un messaggio" e avvia la registrazione. Se la posizione è salvata, chiede "Vuoi aggiungere un messaggio?" (Sì = registra, No = niente).
- **Parcheggio al chiuso** (riga sotto: registra un messaggio; ex "Lascia un messaggio"): registra un messaggio vocale (es. "piano settimo, colonna C4"), anche senza GPS e senza internet. Bip, si parla, si ripreme il tasto (che diventa "Fine messaggio", rossiccio) per finire; massimo 1 minuto. Salvato in localStorage (chiave `auto_messaggio`, audio in dataURL). Un nuovo messaggio sostituisce il vecchio.
- **Dov'è la macchina**: se c'è un messaggio lo fa ascoltare; poi, se c'è la posizione, dice la via e apre la mappa a piedi:
  - Android: **Google Maps** con guida vocale (`google.navigation:q=lat,lon&mode=w`); se non si apre, dopo 1,5 s `https://www.google.com/maps/dir/?api=1&destination=…&travelmode=walking&dir_action=navigate`.
  - **iPhone** (riconosciuto automaticamente): **Mappe di Apple** a piedi (`https://maps.apple.com/?daddr=lat,lon&dirflg=w`); per partire si preme "Vai". Waze scartato: non ha la navigazione a piedi. Su iPhone si installa da Safari → Condividi → Aggiungi alla schermata Home.
- **Parcheggio** = posizione + messaggio. Resta salvato per giorni, finché non se ne salva uno nuovo. **Ogni nuovo parcheggio sostituisce il vecchio**: "Parcheggio all'aperto" cancella il vecchio messaggio, "Parcheggio al chiuso" cancella la vecchia posizione; il messaggio aggiunto con "Vuoi aggiungere un messaggio?" resta insieme alla posizione appena salvata.
- Tasto **Cancella parcheggio** in fondo alla pagina (con conferma Sì/No). Nessuna altra domanda di cancellazione (tolte nella v12: quella dopo 12 ore e "Hai ritrovato la macchina?").
- Riquadro sotto i tasti: posizione (via, ora, precisione) e messaggio (sì/no, ora); nascosto se non c'è nessun parcheggio. Gli avvisi (salvato, cancellato, ecc.) sono solo a voce, senza scritte.
- **Tema chiaro / scuro**: all'avvio segue il tema del telefono; il tastino tondo in alto (sole = passa al chiaro, luna = passa allo scuro) cambia tema e lo ricorda su quel telefono (chiave `auto_tema`). Il cambio tema è silenzioso.

## Dettagli
- Nome della via: servizio gratuito OpenStreetMap Nominatim (serve internet; senza rete la posizione si salva lo stesso, senza nome della via).
- Voce: sintesi vocale del telefono in italiano.
- Una sola posizione salvata: un nuovo salvataggio sostituisce il precedente.
- Colori tema scuro: sfondo nero, tasti viola scuro #3A2F5B, testo #D6CEE6.
- Colori tema chiaro: sfondo bianco, tasti viola #B3A4DE, testo #1E1830.
- Versione visibile in piccolo subito dopo il nome "Auto" (`v13`): aggiornarla in index.html insieme a `CACHE` in sw.js.

## Icona
Standard comune (vedi C:\Appoggio-Claude\ICONE\ICONE-DELLE-MIE-APP.md): scritta **AUTO**, sfondo #3A2F5B, fascia #C4B8E0, scritta #251C40, disegno (macchina con segnaposto, linee 18 px) #E4DCF2. Sorgente: `C:\Appoggio-Claude\ICONE\auto_disegno.svg` (+ `auto-512.png`), generata con lo script del file ICONE-DELLE-MIE-APP.md. Maskable al 90%.

## File
I file da caricare stanno in C:\Appoggio-Claude\AUTO\DA-CARICARE:
icon-192.png, icon-512.png, icon-maskable-512.png, index.html, manifest.json, PROGETTO.md, sw.js

Si caricano tutti su GitHub (repository suggerito: `forrom58/auto`, GitHub Pages ramo main, root → https://forrom58.github.io/auto/).

## Limiti noti
- GPS in città: errore 5–20 m, di più tra palazzi alti.
- Il permesso di posizione e quello del microfono vanno concessi alla prima pressione.
- Al chiuso il GPS non funziona: si usa il messaggio vocale.
