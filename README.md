# Insieme
Web app responsive condivisa per lista spesa, cose da fare, calendario, acquisti desiderati e canzoni da dedicarsi.

## Pubblicazione
La repository usa GitHub Actions per pubblicare la pagina su GitHub Pages. In **Settings → Pages** seleziona **GitHub Actions** come Build and deployment source.

## Firebase necessario per la sincronizzazione
1. Crea un progetto Firebase e una app Web.
2. Attiva Authentication → Sign-in method → Anonymous.
3. Crea Realtime Database (regione Europa).
4. Copia i valori della configurazione Web in `firebase-config.js`.
5. Pubblica le regole contenute in `database.rules.json`.

Il link condiviso contiene un identificativo casuale dello spazio (`?spazio=...`). Chi riceve quel link entra nello stesso spazio. Tratta il link come un invito privato: chi lo possiede può leggere e modificare i dati di quello spazio.

## Musica
La sezione **Le nostre canzoni** accetta link Spotify e YouTube. I link Spotify a brani, album e playlist e i link YouTube vengono mostrati anche con un player incorporato quando il formato è riconosciuto. La riproduzione è fornita dai rispettivi servizi e può richiedere il loro account.
