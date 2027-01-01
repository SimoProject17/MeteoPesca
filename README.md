# Meteo Mare Live & Pesca

Web App (PWA) per monitorare le condizioni meteo-marine in tempo reale, consultare le previsioni fino a 15 giorni, gestire spot di pesca personalizzati e visualizzare profili batimetrici manuali.

## Funzionalità principali
- **Dati Live & Previsioni:** integrazione con API Open-Meteo (vento, onde, periodo, marea stimata, fase lunare, indice pesca).
- **Selettore data:** previsioni consultabili da oggi fino a +15 giorni.
- **Gestione Spot:** salvataggio locale (`localStorage`), selezione rapida e rimozione spot.
- **Batimetria manuale:** inserimento profondità a 5m, 10m, 20m, 50m e 100m con link diretto al portale EMODnet Bathymetry.
- **Vista PC / Smartphone:** modalità Desktop compatta a 3 colonne x 2 righe scalabile automaticamente su schermo mobile.
- **Installabile (PWA):** manifest e Service Worker integrati per installazione diretta su Android, iOS e Desktop.

## Tecnologie
- HTML5, CSS3, JavaScript (single-file)
- Leaflet.js (mappa costiera)
- Open-Meteo API
