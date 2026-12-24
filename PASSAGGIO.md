# Passaggio a una nuova chat

Documento per riprendere il lavoro in una sessione nuova senza rileggere la chat precedente.
Aggiornato al 21 novembre 2026 (sera). Leggere anche `V2.md` (decisioni e storia della V2) e `README.md` (registro delle modifiche e compilazione).

## Chi e come
- Progetto di **Federico** (E-Duck Garage): **Magic Play&Print**, segnapunti per Magic: The Gathering con stampa delle pedine su stampantina termica Bluetooth da 58 mm. App Android (Capacitor 8).
- **Si scrive sempre in italiano**, semplice e diretto, senza gergo tecnico inutile.
- Quando Federico dice «prendi nota e non andare avanti»: si annota in `V2.md` e non si esegue finché non dice di farlo.
- Prima di pubblicare qualcosa che vedono altri (push su `main`, release nella vetrina) si chiede conferma.
- Le APK Federico fatica a trovarle su GitHub: scaricarle dagli allegati della compilazione e **mandargliele come file in chat**.
- Niente nomi di modelli nei commit. Nessuna pull request se non la chiede.

## Repository e rami
- Codice: `wolve666/Mtg-play-print` (da rendere privato: lo fa Federico).
- Vetrina pubblica con sole APK: `wolve666/MagicPlayPrint-app` (release, `index.html` per gli aggiornamenti dentro l'app, README pubblico).
- **`v2-prerelease`**: ramo di lavoro attuale (temi nuovi, interfacce, animazioni, ottimizzazioni). Le APK da qui escono solo come allegato, per Federico.
- `ccr-cf6217e4-l2vj20`: ramo della **V2 beta, ferma alla 2.1.3** (pubblicata nella vetrina come `v2.1.3-beta`, scade intorno al 20 dicembre 2026). Solo correzioni urgenti, da riportare anche sulla prerelease.
- `main`: versione definitiva per tutti (2.3.0, dal 24 dicembre 2026, scelta da Federico). Un push su `main` pubblica una release definitiva: mai senza conferma.

## Com'è fatta l'app
- Tutto sta in `index.html` (interfaccia e logica, circa 4600 righe). La parte nativa Java in `native/`: Bluetooth classico, dettatura, gesti, Nearby Connections (`NearbyPlugin.java`). Se cambia `native/` va alzato `APPN` in `index.html`.
- Versione: `var APPV = '2.1.3', APPN = 7;` in `index.html`.
- Due modalità:
  - **gioco su un telefono** (la v0.19): considerata perfetta da Federico, **non si tocca** se non per bug veri;
  - **H&O** (host e ospiti, partita su più telefoni): tutto il lavoro grafico nuovo vale solo qui. La funzione `NV()` dice se si è nella vista su più telefoni; `NET.role` è `host`, `client` o `null`.
- Temi: **Classico** e **Forgia** (classe `th-forgia` sul body). Ogni cosa nuova va fatta e provata nei due temi. I colori nuovi (Verde, Blu, Nero, Bianco, Incolore) sono da fare nella prerelease.
- Android minimo: **12** (minSdkVersion 31, impostato nella compilazione).

## Compilazione e uscite (GitHub Actions, «Compila APK»)
- Avvio a mano da terminale:
  `gh api -X POST repos/wolve666/Mtg-play-print/actions/workflows/build.yml/dispatches -f ref=<ramo> -f 'inputs[uscita]=solo-allegato'`
- Uscite: `solo-allegato` (APK tra gli allegati, nessun link pubblico), `beta` e `prova-generale` (pre-release nella vetrina con scadenza, campo `giorni`, 30 di base), push su `main` = definitiva.
- Scaricare l'allegato: `gh api repos/wolve666/Mtg-play-print/actions/runs/<id>/artifacts`, poi `gh api repos/wolve666/Mtg-play-print/actions/artifacts/<id>/zip > a.zip`. Le APK si tengono in `apk-prova/` (ignorata da git) e si mandano a Federico in chat.
- Segreti già impostati: `VETRINA_TOKEN`, `KEYSTORE_B64`, `KEYSTORE_PASS`. Il token non va mai chiesto né scritto in chat.

## Prove automatiche (cartella `prove/`)
Girano con Playwright (già installato nell'ambiente cloud). Le foto finiscono in `prove/out/` (ignorata da git). `?nettest` nella pagina sostituisce Nearby con un canale tra schede, così più schede fanno da più telefoni.
- `node prove/nettest.js`: partita su 3 telefoni (posti, vita contemporanea, danni da comandante, menu ospite, stampa tramite il principale, Combattimento, rientro, uscita, domanda all'avvio). Deve dire «Tutti i controlli passati».
- `node prove/bye.js`: tasto indietro, principale che chiude, «Continua qui, offline».
- `node prove/drag.js`: trascinamento dei danni anche dopo un attimo di dito fermo; Standard H&O parte su Combattimento.
- `node prove/field.js`: foto H&O nei due temi e **confronto al pixel del gioco su un telefono con la beta**. Deve dire OK; piccole differenze sotto soglia sono le animazioni.
- `node prove/screens.js`: prova sugli schermi (7 misure, due temi). Problemi in `prove/out/screens/problemi.txt`. `SIZES=412x915 THEMES=classico` per una misura sola.
- `node prove/solo.js`, `node prove/exp.js`: gioco su un telefono e scadenza delle uscite di prova.

## Stato al passaggio
Fatto nella V2 (vedi `README.md`, voci da 2.0.0 a 2.1.3, e `V2.md`):
- telefoni collegati (Nearby), posti assegnati dal principale, rientro automatico, domanda all'avvio «Rientra / Esci e torna al menu»;
- menu degli ospiti ridotto; stampa delle pedine degli ospiti tramite il principale;
- campo H&O nuovo (quadratini con pallino, riga del collegamento, elemento centrale fisso sopra la vita, indicatori in fila), pannello personale stretto;
- pagina dei danni (tocco sul quadratino di un avversario o tasto Combattimento nella scheda): combattimento, comandante, veleno, radiazioni, recupero, tutto in un colpo;
- tasto indietro: si esce dall'app solo dalla pagina di scelta del gioco;
- «Collegamento perso» e «Partita chiusa» per gli ospiti;
- prova sugli schermi con correzioni (ultimo commit della prerelease).

Da fare / aperto:
- **Interfacce della prerelease**: prossimo lavoro. Federico decide da dove partire.
- Temi a colori nuovi; animazioni e interazione (il colpo che passa da un telefono all'altro, già previsto un solo messaggio per colpo).
- Idea da valutare: il pannello personale H&O più ampio al posto della scheda completa.
- Gioco su un telefono, trovato nella prova sugli schermi ma non toccato (decide Federico): con 6 giocatori il pannello personale ha tasti piccoli sugli schermi fino a 393; interruttori del menu e pallini dei dadi sotto i 32 px.
- Prova al tavolo con più di 2 telefoni (fatta solo con principale + un ospite).
- Federico deve rendere privato il repository del codice.

## Aggiornamento 21 novembre 2026 (sera): temi con immagini vere
- **Forgia**: il danno è un fulmine (cuore blu, aloni bianchi) che esplode sul telefono di chi è colpito (messaggio `zap`); prove `prove/fulmine.js`, `prove/fulmine-host.js`. Approvato da Federico.
- **Selva** (Verde): nel ramo c'è un'anteprima (commit «Selva, il tema del Verde») che Federico ha giudicato non convincente (carattere Fraunces bocciato, radici disegnate a codice poco materiche). Decisioni nuove in `V2.md` («Selva, seconda strada»): Barlow Condensed, pagina iniziale con lucciole e foglie, elemento centrale rettangolare («Lastra del druido»), colpo = lancio della liana (trascinamento, frusta, liane che avvolgono il campo colpito, radici dal centro).
- **Nuovo metodo**: le parti materiche le disegna ChatGPT come PNG trasparenti, io le animo. Richieste per **tutti i temi** in `grafica/PROMPT-TEMI.md`; Selva in dettaglio in `grafica/selva/STILE.md`; immagini arrivate in `grafica/selva/` (tre radici spinose, originali e WebP).
- Prove grafiche come pagine pubblicate (artifact) fuori dal repository: «Anteprima Selva» e «Prova radici Selva» (lancio della liana). I sorgenti sono in `grafica/prove/` (pagine complete, immagini incluse).
- **In pausa** (chiesto da Federico): compilazione e lavoro nell'app. Si riprende quando arrivano le immagini.
- **Santuario** (Bianco), 21 novembre sera: nome confermato; scheda di stile e richieste in `grafica/santuario/STILE.md`. Si parte dal colpo: **raggio di grazia** (niente spade, deciso da Federico), nuvole che si aprono sul campo colpito, aureola, lampo bianco, piume; pagina di prova `grafica/prove/prova-santuario.html` appena arrivano le immagini.
- **Mox** (Incolore, prima «Officina»), 21 novembre sera: nome deciso; scheda di stile e richieste in `grafica/mox/STILE.md`. Si parte dal colpo: **bomba a orologeria** che cade, esplode e frantuma lo schermo, poi si ricompone; pagina di prova `grafica/prove/prova-mox.html` appena arrivano le immagini.

## 24 novembre (sera): temi nell'app, v2.2.0
- Ramo `claude/wonderful-knuth-sp5exd` (partito da `v2-prerelease`): **sei temi nell'app**. Abisso, Cripta, Santuario e Mox usano uno schema comune (`body.th-gen`, blocco «Temi a colori nuovi» nello stile) ricavato dalla Selva, con forme, colori e caratteri a token (`--shL`, `--clip`, `--pri`, `--sel`, `--ttl`, `--tnum`…). Registro in JS: `GENT`, `GEN()`, `THC`, `FULL()`.
- **Completo / liscio**: `SET.full`; con il completo il body ha la classe `full` e le variabili delle immagini del tema (`TIMG`, blocco di dati prima del codice dell'app, WebP in base64, circa 2,3 MB). Cornici solo su pagina iniziale, Menu (`#ov-tokens`), Stampa (`#ov-menu`) e tasti; tavolo pulito, targa solo sull'elemento centrale H&O.
- Semi a tre tocchi sulla pagina iniziale e nel Menu («Tema»).
- Prove: `node prove/temi.js` (foto di pagina iniziale, tavolo, Menu e Stampa per ogni tema, completo e liscio); `THEMES=abisso,mox-liscio node prove/field.js` fotografa H&O in altri temi.
- Da fare: colpi veri dei temi nell'app (oggi i temi nuovi mandano il fulmine), conferma dei caratteri, pagina di prova «Prova generale dei temi» (fuori dal repository).

## 24 novembre (notte): colpi nell'app
- Modulo «Colpi dei temi» in fondo a `index.html` (un `<script>` a parte, `window.COLPI`): motore della prova (`grafica/prove/prova-colpi.src.html` sul ramo `claude/optimistic-bohr-l0asp9`) + collegamento all'app (schermi `SCR.A`/`SCR.V`, `screenOf`, `setup`, `strike`, `incoming`, `aim`). Su un telefono H&O lo schermo dell'altro giocatore esiste lo stesso ma si disegna su una tela finta, così la storia del colpo è uguale sui due telefoni.
- Immagini: `colpi/<tema>.js` (WebP in base64, circa 10 MB), copiate nell'APK dalla compilazione; si caricano 2,5 secondi dopo l'avvio. `APPN` = 8.
- Ganci nell'app: `dragMove`/`dragEnd` (mira), `fgStrike(a, v, dmg)` (colpo, con raffiche raccolte), `netZap`/`netZapIn` (messaggio con `k` e `w`).
- Prova: `node prove/colpi.js` (colpo normale e grosso per ogni tema, su un telefono e in H&O, foto in `prove/out/colpi/`).
- Per rifare i pacchetti di immagini: dalla pagina costruita `prova-colpi.html` si leggono `A` e `MAN` e si divide per tema (script nella chat del 24 novembre; da mettere in `grafica/prove/strumenti/` se serve di nuovo).

## 25 novembre (notte): colpi su un telefono rifatti sulle posizioni vere
- Vedi `V2.md`, «Segnalazioni di Federico sull'APK 2.2.0» (punti 1-6) e le schermate in `grafica/segnalazioni/`.
- Prove nuove usate in questa sessione (nel cestino della sessione, non nel repository): Commander a 4 con le frecce gialle (Giocatore 3 colpisce 1, 2 e 4), 6 e 2 giocatori, veli dei passaggi fermati a 20/35/50/65/80%, aperture dei menu fermate a 30/60%, colpo con OK.
- Domani Federico prova l'APK: aspettare le sue osservazioni prima di toccare altro.

## 10 dicembre 2026: v2.2.8 (cerca carte, qualità degli effetti)
- **Attenzione al ramo di partenza**: l'ultima versione è sul ramo `claude/santuario-concept-7kf6k1` (2.2.7), non su `main` (0.19.1) né su `v2-prerelease` (2.1.3). Prima di cominciare, controllare `var APPV` sui rami (`git show <ramo>:index.html | grep APPV`). In questa sessione il lavoro era partito per errore da `main` ed è stato rifatto sopra la 2.2.7, sul ramo `claude/exciting-cerf-duu5ax`.
- Fatto nella 2.2.8 (vedi `README.md`): «Cerca carte e regole» (Scryfall, italiano e inglese, rulings) e «Qualità degli effetti» (`QUAL`, livelli alto/medio/basso, classi `q-*` sul body, `qCount` per le particelle, misura agganciata a `diagEnd`).
- `prove/field.js` di base confronta con la beta 2.1.3 e dà sempre DIFF: per vedere se una modifica cambia il gioco su un telefono usare `BASE=<ramo della versione precedente>`. Il caso «classico, 4 giocatori» a volte dà DIFF anche confrontando una versione con se stessa (animazione).
- Scryfall blocca per un minuto chi fa troppe richieste ravvicinate: nelle prove automatiche tenere poche ricerche.
