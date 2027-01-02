# Insieme — piano di migrazione sicurezza

Stato: preparazione/audit. Nessuna modifica alle regole Firebase o al deploy di produzione è stata applicata.

## Stato rilevato il 2027-01-02

- Repository `luca3193/insieme`: visibilità `public`; GitHub Pages attivo; branch predefinito `main`.
- Pubblicazione: GitHub Actions su push a `main`, workflow `.github/workflows/deploy.yml`.
- Database: Firebase Realtime Database, progetto `insieme-luca`, regione `europe-west1`.
- Autenticazione client: `signInAnonymously()`.
- Regole attuali in `database.rules.json`: `.read` e `.write` consentiti a qualsiasi utente autenticato sul nodo dello spazio.
- Gli ID spazio sono inseriti nell'URL come parametro `spazio`; il link è quindi una credenziale bearer.
- Il nome profilo è locale e non costituisce identità verificata.
- La configurazione client Firebase è inclusa in `firebase-config.js`: la Firebase API key client non va trattata come password; la sicurezza deve essere nelle regole e nelle autorizzazioni.
- Non è presente nel repository un progetto Cloud Functions o un flusso di associazione verificata dei due membri.
- Il branch `main` non risulta protetto.

## Rischio principale

Le regole correnti autorizzano qualunque sessione Firebase autenticata (anche anonima) a leggere e scrivere in qualsiasi spazio se ne conosce l'ID. Non esiste un controllo che limiti l'accesso ai due membri previsti. Un ID casuale riduce la probabilità di scoperta, ma non è un controllo di autorizzazione.

## Architettura obiettivo

1. Mantenere il client web statico e GitHub Pages come superficie pubblica, senza segreti server-side nel bundle.
2. Usare Firebase Authentication con UID persistente per dispositivo/utente.
3. Introdurre un backend fidato (Cloud Functions o servizio equivalente con Admin SDK) per:
   - creare uno spazio e registrare il proprietario;
   - generare inviti monouso, a scadenza, con token ad alta entropia;
   - accettare un invito solo se valido, non scaduto e non già usato;
   - limitare ogni spazio a due membri;
   - revocare inviti e membri.
4. Registrare i membri in `spaces/{spaceId}/members/{uid}`; le RTDB Rules consentono lettura/scrittura solo a UID membro.
5. Aggiungere regole `.validate` per schema, tipi, dimensioni e campi ammessi degli elementi; evitare permessi ampi a livello antenato che aggirano le regole figlie.
6. Attivare Firebase App Check come difesa aggiuntiva contro client non autentici, senza considerarlo sostitutivo delle Security Rules.
7. Validare URL in input: consentire solo protocolli/host previsti e rendere sicuro l'output.
8. Testare le regole con Firebase Emulator Suite: anonimo non membro negato; membro A e B autorizzati; terzo utente negato; invito scaduto/riutilizzato negato; payload non valido negato.

## Migrazione senza interruzione

**Non pubblicare regole restrittive direttamente sul database attuale.** Gli spazi esistenti non hanno una lista membri e non è stato possibile verificare gli UID dei due dispositivi. Attivare subito le nuove regole bloccherebbe gli spazi attuali.

Sequenza proposta:
1. Backup/esportazione completa del Realtime Database e verifica ripristino.
2. Implementare backend, nuove regole e client in ambiente Firebase di staging separato.
3. Test automatici delle regole e test manuali su due dispositivi.
4. Preparare una procedura di associazione dei dispositivi esistenti, con conferma da entrambi i dispositivi oppure migrazione amministrativa controllata. Non fidarsi del solo vecchio link come prova di identità.
5. Migrare gli spazi e popolare i membri; mantenere una finestra di compatibilità breve e controllata solo se necessaria.
6. Passare il client alla nuova API di invito/membership.
7. Verificare che gli spazi storici siano leggibili e sincronizzati su entrambi i dispositivi.
8. Solo dopo, applicare le regole restrittive in produzione e monitorare errori/letture/scritture.

## Separazione repository e pubblicazione

Obiettivo:
- repository privato per sorgenti, configurazioni di sviluppo, test e backend;
- repository pubblico separato con soli artefatti statici necessari a GitHub Pages, oppure hosting statico equivalente;
- deploy dal repository privato al repository pubblico tramite GitHub Actions con token a privilegi minimi conservato come secret, mai nel codice;
- dominio personalizzato configurato solo dopo aver verificato il nuovo deploy.

La disponibilità di GitHub Pages da repository privati dipende dal piano GitHub; la pubblicazione Pages resta comunque pubblica sul web. Per evitare dipendenza da un piano a pagamento, il disegno preferito è sorgente privato + repository pubblico di sola distribuzione.

## Criteri di completamento

- I dati degli spazi non sono accessibili a un utente autenticato non membro.
- Solo i due membri autorizzati possono leggere/modificare uno spazio.
- Inviti monouso, scaduti e revocabili.
- Nessuna chiave Admin SDK o segreto server nel client o nel repository pubblico.
- Test di sicurezza superati e backup ripristinabile.
- Nessuna perdita di dati o interruzione per gli spazi esistenti.
