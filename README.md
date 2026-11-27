# Formazioni e Partite Primi Calci

Due pagine che lavorano insieme, senza server:

- **Formazioni** (`index.html`): rosa, convocazioni Partita 1 e 2, dati di ogni gara, logo, foto ed export PDF.
- **Partite** (`partite.html`): registro delle partite giocate con risultato, presenze e goal di ogni bambino, statistiche.

I dati (rosa, foto, logo, formazione, partite) restano nel browser del dispositivo e sono condivisi tra le due pagine.

## Pubblicare su GitHub Pages (la prima volta)

1. Crea un repository su GitHub (per esempio `formazioni`). Con l'account gratuito deve essere pubblico.
2. Nel repository tocca Add file, poi Upload files, e carica **`index.html` e `partite.html`**. Poi Commit changes.
3. Vai in Settings, Pages. In "Build and deployment" scegli "Deploy from a branch", branch `main`, cartella `/ (root)`, poi Save.
4. Dopo uno o due minuti il sito è su `https://TUONOME.github.io/formazioni/` e la seconda pagina su `https://TUONOME.github.io/formazioni/partite.html`.
5. Su telefono apri il link e usa "Aggiungi alla schermata Home". I due pulsanti Formazioni e Partite in alto passano da una pagina all'altra.

## Se hai già pubblicato la versione precedente

1. Apri il repository, Add file, Upload files.
2. Carica `index.html` (sostituisce quello vecchio) e `partite.html` (nuovo). Commit changes.
3. Aspetta uno o due minuti e ricarica il sito. I dati già inseriti sul telefono restano.

## Dati dei bambini: non metterli su GitHub

Il sito pubblico non contiene nomi, date di nascita, cartellini o foto. Il file `rosa-iniziale-PRIVATO.json` serve solo per riempire la rosa: **non caricarlo su GitHub**.

1. Mandalo al telefono (AirDrop, iCloud Drive, email a te stesso).
2. Apri il sito, tocca "Ripristina" e scegli quel file.
3. Compaiono i 14 giocatori (ora c'è anche Giorgio Rinaldi) e i dati della squadra. Le foto le aggiungi dal sito.
4. Se hai già importato la rosa in passato, puoi importare di nuovo lo stesso file: aggiunge solo i giocatori nuovi e non cancella foto o dati che hai già inserito.

Per completare i dati di Giorgio (cartellino, data di nascita) puoi scriverli nel file JSON prima di importarlo, oppure toccare "Modifica" accanto al suo nome nel sito.

## Logo

Nel pannello "La squadra" tocca il riquadro o "Carica logo" e scegli un PNG o un JPG. Il logo viene ridotto, resta sul dispositivo e compare nell'intestazione della pagina e accanto al titolo del PDF. Un PNG con sfondo trasparente è la scelta migliore.

## Squadra, orari e luogo

- **La squadra:** società, categoria, tecnico e dirigente si scrivono nel pannello "La squadra". Chiunque usi il sito inserisce i propri dati.
- **Orari:** quando imposti il ritrovo, l'inizio partita si porta da solo 30 minuti dopo. Puoi cambiarlo a mano.
- **Luogo:** in ogni partita c'è il campo "Link Google Maps". Nel PDF diventa "Apri su Google Maps", cliccabile.

## Pagina Partite

- **Dalla formazione:** crea le partite 1 e 2 con i bambini convocati, già segnati come presenti, con data, avversario e tipo di gara.
- **Nuova partita:** la crei a mano. Tocca una partita per aprirla.
- Per ogni bambino scegli Presente o Assente e usa + e − per i goal. Segnare un goal mette il bambino presente; segnarlo assente cancella i suoi goal.
- **Risultato:** nella scheda della partita usa + e − per i goal di "Noi" e "Loro". "Usa i goal dei bambini" copia in "Noi" il totale dei goal che hai segnato ai bambini. L'esito (vinta, pari, persa) compare nell'elenco e in alto trovi vinte, pari, perse e goal fatti e subiti.
- **Tempi (facoltativi):** nel risultato scegli Intera, 2, 3 o 4 tempi. Per ogni tempo segni i goal Noi e Loro: chi vince il tempo prende 1 punto, il pareggio dà 1 punto a testa. Il risultato finale può essere il **Totale goal** dei tempi oppure i **Punti dei tempi** (regola FIGC per l'attività non agonistica). Le statistiche contano sempre i goal veri.
- **Allenamenti:** il pannello "Allenamenti" crea una seduta con tutti presenti; tocchi solo gli assenti. La percentuale di presenza agli allenamenti compare nelle statistiche, nelle tessere e nel PDF.
- Le modifiche si salvano da sole. "Bambini" mostra presenze (con percentuale) e goal, ordinabili per nome, goal o presenze.

## Backup

I dati sono legati al browser e al dispositivo. Se cancelli i dati del sito o cambi telefono, li perdi. Tocca "Salva backup" ogni tanto (da una pagina qualsiasi) e conserva il file. Contiene rosa, foto, logo, formazione, partite e allenamenti. Su iPhone si apre il foglio di condivisione: scegli "Salva su File". "Ripristina" lo importa unendolo ai dati presenti.

## Da sapere

- Le due pagine condividono i dati solo se le apri **nello stesso browser** e **allo stesso indirizzo**.
- Su GitHub Pages tutti i tuoi siti `TUONOME.github.io` condividono la stessa memoria del browser. I nomi usati da queste pagine iniziano per `formazioni.`, quindi non interferiscono con altri progetti.
- Il PDF usa la libreria jsPDF caricata da internet (cdnjs), quindi la prima apertura richiede connessione.
