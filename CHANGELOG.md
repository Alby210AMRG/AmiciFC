## App v1.958 — 2027-01-01 — Schermata di avvio Android: logo non più tagliato

Segnalazione di Alby (screen): all'avvio il logo compariva tagliato ai lati dentro un disco nero.

- Causa: nel `manifest.json` le icone `icons/icon-192.png` e `icon-512.png` (logo su sfondo trasparente, quasi a filo dei bordi) erano dichiarate `"any maskable"`. Android ritaglia le icone maskable sul cerchio centrale (zona sicura 80%) e riempie di nero la trasparenza.
- Nuove icone `icons/icon-maskable-192.png` e `icon-maskable-512.png` generate da script: logo intero dentro la zona sicura (raggio reale dei pixel ≤ 0,4 × lato, margine 3%), sfondo opaco `#111118` uguale a `background_color`.
- Manifest: icone originali con `purpose: "any"`, nuove con `purpose: "maskable"`.
- `sw.js` CACHE v1958 per svuotare la vecchia cache (il service worker è cache-first e poteva servire il manifest vecchio).
- Sui telefoni già installati schermata e icona si aggiornano quando Chrome ricontrolla il manifest (di solito entro 1–2 giorni). iPhone non ha questa schermata.

---

## App v1.957 — 2026-12-30 — Pallini squadra in Home/Storico, Condividi più visibile, aggiornamento obbligatorio

Scelte di Alby sul mockup: pulsante variante **A**, **pallini** come nel mockup.

- **Home (Ultime partite) e Storico**: pallino blu prima della Squadra A, pallino arancione dopo la Squadra B (verso il bordo, come nel dettaglio partita). `.rm-team` ora flex, nome in `.rm-nm` con troncamento; riusa `.md-dot .md-a/.md-b`.
- **Pulsante Condividi** (`.md-share`): ciclo 1,6 s invece di 2,4 s, alone fino a 14 px (prima 8), riflesso più luminoso. Fermo con «riduci movimento».
- **`version.json` con `critical: true`**: tutti i dispositivi si aggiornano da soli, così nessuno resta con le squadre ancora invertite (v1.955–v1.956).

---

## App v1.956 · Inspector v1.37 — 2026-12-30 — Squadre coerenti ovunque (posizione e colore)

Richiesta di Alby: «La squadra deve essere corretta da dove si inserisce al risultato alla condivisione al dettaglio della partita, sia la posizione sia il colore». Regola unica: **Squadra A = prima (sinistra / in alto), blu #3A7BFF 🔵; Squadra B = seconda (destra / in basso), arancione #FF8C00 🟠.** Verificato con una scansione di tutti i punti in cui compaiono entrambe le squadre (template, canvas, testi WhatsApp, Inspector).

- **Formazioni, vista Elenco** (mini campo): A sopra, B sotto (prima B sopra).
- **Formazioni, vista Campo**: A nella metà alta, B in quella bassa; intestazione A a sinistra, B a destra; probabilità «A% · X% · B%». `formationPitch`: `side(ids,res,top,sd)`.
- **Predizione AI** nella card formazione: A a sinistra.
- **Immagine formazione** (`drawFormationCanvas`): pannello A a sinistra (blu), B a destra; riquadri probabilità e «risultato più probabile» nello stesso ordine.
- **Testo WhatsApp formazione**: A prima, probabilità A · X · B.
- **Inserimento risultato**: numero gol A blu, B arancione (`.score-a`/`.score-b` erano invertiti rispetto alle etichette).
- **Formazione manuale**: anteprima A blu / B arancione (erano scambiati), etichetta «🟠 Nome Squadra B» (era 🔴).
- **Inserimento a passi, «vs», sostituzioni**: B arancione 🟠 (era rosso 🔴).
- **Inspector v1.37**: nomi squadra A blu / B arancione nelle card partita (prima A lime, B rosso), sostituzioni 🟠, etichette dell'editor partita colorate.
- Già a posto e non toccati: dettaglio partita e immagine risultato (v1.955), testo risultato, Giornale, modifica partita, voti, campo/formazioni editor.
- Manuale (app + .md) e `lang/en.json` aggiornati.

---

## App v1.955 — 2026-12-30 — Condividi partita in un tocco + immagine risultato non più invertita

Contesto: Alby ha notato che i giocatori fanno lo screenshot del dettaglio invece di usare Condividi. Dallo screen reale della partita del 29/12 (Squadra 1 8–2 Squadra 2): l'immagine condivisa mostrava «2 – 8» con la Squadra 2 a sinistra.

- **Immagine del risultato** (`drawMatchResultFormationCanvas`): Squadra A a sinistra in blu, B a destra in arancione, punteggio `goalA – goalB` (scambiati `PLX`/`PRX` solo in questa funzione; prima B a sinistra e risultato al contrario). Il testo WhatsApp era già A-prima.
- **Dettaglio partita**: pallini A blu / B arancio (`.md-a`/`.md-b`) e sostituzioni 🔵/🟠, come in tutto il resto dell'app (formazioni, campo, voti, modifica). Prima il dettaglio era l'unico posto con A arancione.
- **Condividi in un tocco**: `shareMatchNow(m)` → `regenerateNewspaper(m,{direct:true})` → `generateAndShareMatchPNG({direct:true})` → `_tryDirectShare` (navigator.share con file + testo). Se il telefono non supporta la condivisione di file o il browser la rifiuta, si apre l'anteprima di sempre; se l'utente annulla, niente anteprima. Stato «⏳ Preparo l'immagine…» (`matchSharing`) che blocca il doppio tocco. Gli altri punti che chiamano `regenerateNewspaper` (fine partita ecc.) restano con l'anteprima.
- **Pulsante** `.md-share`: riflesso che scorre + alone pulsante (fermi con «riduci movimento»), presente anche in fondo al dettaglio prima di Modifica/Elimina.
- Manuale (app + .md) e `lang/en.json` aggiornati.
- Non toccata l'immagine della formazione (`drawFormationCanvas`), che ha ancora B a sinistra.

---

## App v1.954 — 2026-12-19 — Dettaglio partita e Statistiche nello stile della Home (mockup approvato da Alby)

- **Dettaglio partita**: testata `.md-score` con nomi delle squadre (pallino arancione/azzurro) ai lati e risultato lime al centro; data `.md-date`; chip Uomo Partita/MVP/formato/durata Live uniformi (`.rm-chip`).
- **Commento AI una volta sola**: tolto il doppione (prima `ai-comment-box` sotto Condividi + «Commento AI» in fondo). Resta un solo box `.md-ai` subito dopo Condividi, con l'eventuale titolo del giornale.
- Intestazioni squadre `.md-th` (pallino, nome, gol della squadra a destra); «Elimina» con solo bordo/scritta rossi (`.md-del`), conferma invariata.
- **Statistiche**: titoli delle classifiche (`.st-h`) su una riga intera, pulsanti Andamento/Condividi compatti e arrotondati (`.st-act`) sotto il titolo (`div:has(> .st-h)` va a capo).
- Nessun testo nuovo da tradurre.

---

## App v1.953 — 2026-12-19 — Storico partite e Giocatori nello stile della Home (mockup approvato da Alby)

- **Storico**: tolte le card «Ultime 5» (con Dettaglio/Condividi) e il «Calendario completo» separato. Ora: riepilogo `.hs-sum` (partite, gol, gol a partita della stagione mostrata, anche archiviata) + un riquadro `.hs-month` per mese da `matchesByMonth`, righe `.rm-row` come in Home (giorno + nome del giorno, squadre, risultato lime, chip MVP / votazione / 📷 se c'è una foto visibile). I due mesi più recenti sono aperti: il tocco sull'intestazione inverte lo stato (`openCalMonths.includes(ym) !== (indice<2)`).
- Condividi, immagine risultato ed Elimina non sono più nella lista: restano nel dettaglio partita (Condividi grande, Modifica, Elimina con conferma `askDeleteMatch`).
- Risolta l'incoerenza dei colori (nome Squadra A azzurro ma risultato arancione).
- **Giocatori**: tolta la barretta blu→lime sopra le card, gol in colore testo. Cerchio foto invariato (colore per voto/infortunio).
- `lang/en.json`: «Gol a partita».

---

## App v1.952 — 2026-12-19 — Ritocco grafico della Home (punto 5 del confronto EasyKick, approvato da Alby col prima/dopo)

- **Barra in basso**: tolti i colori per voce (verde/blu/giallo/viola); voci grigie e voce attiva lime con lineetta sopra (`.nav-item.active`). Tema chiaro: voci bianche al 72%, attiva bianco pieno.
- **Riquadri Stats/Giocatori/Partite**: classe `.home-tile` (card neutra con bordo, icona lime) al posto degli stili inline colorati.
- **Manuale del Campetto**: striscia `.home-strip` neutra al posto della hero-card blu.
- **Ultime Partite**: riga compatta `.rm-*` — riquadro data (giorno + mese), squadre e risultato lime su una riga, chip MVP / «Votazione in corso» sotto; intestazione 12px invece di 17px.
- Carosello invariato. Nessun testo nuovo da tradurre.

---

## App v1.951 — 2026-12-18 — Rifiniture carta, tab e foto del Giornale (segnalate da Alby con screenshot)

- **Tab scheda giocatore**: ordine Statistiche · Storico · Carta · Achievement; icona sopra e testo sotto, mai a capo (prima «Achievement» andava su due righe e le tab erano disallineate).
- **«📤 Condividi Card Giocatore»** (la PNG giocatore di sempre) solo nella tab Statistiche; nella tab Carta resta solo «Condividi la carta».
- **Carta olografica**: fondo scuro metallico, strato `.pc-foil` con bande arcobaleno e righine diagonali che scorrono, Overall e nome con testo arcobaleno animato; la foto sta sopra i riflessi (non più colorata). Nell'immagine condivisa (html2canvas non gestisce fusioni e testo su gradiente) testo bianco e arcobaleno semplice.
- **Giornale**: `_gzHalftone` segue le proporzioni della foto (da 16:9 a 4:5) invece di tagliare sempre a 3:2; se serve tagliare una foto molto verticale tiene la parte alta (teste). Vale anche per l'«Effetto giornale» della foto partita.
- Manuale `.md` e `lang/en.json` aggiornati.

---

## App v1.950 — 2026-12-18 — Carta giocatore olografica

- Scheda giocatore: quarta tab «🃏 Carta» (`detailPlayerTab==='carta'`). `playerCardData(p)`: OVR (`overallScore`), livello `bronzo` < 65 ≤ `argento` < 75 ≤ `oro` < 85 ≤ `holo`, `merc` per i Mercenari; ruolo, numero di maglia (`numeroMaglia`), foto (`_avatarPhotoUrl` / `getSilhouette`), 6 statistiche (assist sostituiti da Uomo Partita/Punti se il gruppo non traccia gli assist).
- Riflesso: `cardTilt`/`cardTiltReset` aggiornano variabili CSS sull'elemento (nessuna scrittura reattiva); inclinazione col telefono via `deviceorientation` (Android subito, iPhone con pulsante che chiede il permesso).
- «Condividi la carta» (`sharePlayerCard`): html2canvas su un clone fuori schermo, senza riflesso (html2canvas non gestisce i metodi di fusione) e con la silhouette SVG convertita in PNG (Regola 36); apre il modal immagine (Condividi/Scarica).
- Verificata in Chrome con 5 giocatori (bronzo, argento, olografica, Mercenario) e condivisione.
- Manuale (in-app e `.md`) e `lang/en.json` aggiornati.

---

## App v1.949 — 2026-12-18 — Foto partita: effetto giornale e «solo nel Giornale»

- Nuovi campi partita `fotoStile` (`'originale'` | `'giornale'`) e `fotoSoloGiornale` (bool), impostabili in inserimento (`matchPhotoStile`, `matchPhotoSoloGiornale`) e in Modifica Partita (`saveEditMatch` li salva nella lista esplicita); viaggiano con la partita nel sync.
- `photoDisplay(url, stile)`: con «Effetto giornale» mostra la stessa resa a punti del Giornale (`_gzHalftone`, stile carta), calcolata fuori dal render e messa in cache; usata in anteprime, dettaglio partita e foto aperta grande.
- Dettaglio partita: la foto non compare se `fotoSoloGiornale`; Riepilogo Stagione (sezione D) idem. Il Giornale la usa sempre (lì è sempre a punti).
- Bug corretto: all'avvio di una nuova partita la foto della partita inserita prima non veniva azzerata.
- Manuale (in-app e `.md`) e `lang/en.json` aggiornati.

---

## App v1.948 — 2026-12-18 — Vista Campo: gettoni più grandi

- `formationPitch`: diametro dei gettoni 54 px fino a 3 giocatori per riga, 48 px con 4, 40 px con 5 o più (prima 38/34/30); OVR, ruolo e nome un po' più grandi. Verificato in Chrome con 6, 8 e 11 per squadra: nessuna sovrapposizione.

---

## App v1.947 — 2026-12-18 — Formazione vista sul campo

- Card formazione: interruttore «Elenco | Campo» (`formationViewMode`, salvato in `localStorage.amicifc_form_view`). «Elenco» è la mini-vista di prima.
- «Campo» (`formationPitch(f)`): squadra B nella metà alta e A nella bassa, come la mini-vista; righe per ruolo (Portiere in porta, un secondo portiere va in difesa; Difensori, Centrocampisti, Attaccanti; i Jolly nella riga meno piena), righe distribuite su tutta la metà campo, altezza del campo in base al numero di righe. Gettone con foto/silhouette, OVR (`overallScore`, in cache per giocatore/partite) e ruolo; nome sotto. In alto nome squadra, OVR medio dei titolari e percentuali della previsione. Riserve (`riserveA/B`) in «Panchina» sotto il campo.
- Solo visualizzazione: per spostare i giocatori resta l'editor.
- Ispirato al confronto con EasyKick (formazione disegnata sul campo).
- Manuale (in-app e `.md`) e `lang/en.json` aggiornati.

---

## App v1.946 — 2026-12-18 — Foto della partita nel dettaglio

- Dettaglio partita: la foto (`fotoPartita`) compare intera (`object-fit: contain`, max 260 px) sotto risultato e badge; toccandola `openMatchPhoto` la apre nel modal immagine già esistente (Condividi / Scarica). Prima la foto non era mostrata da nessuna parte nel dettaglio.
- Anteprime in inserimento partita e Modifica Partita: intere invece che ritagliate (`contain`, max 220 px; prima `cover` alto 140 px, sembrava tagliata).
- `sharePNG` usa il tipo reale dell'immagine (anche JPEG) invece di forzare `image/png`.
- Manuale `.md` aggiornato (in-app: nessuna voce nuova, la riga della v1.945 copre già la foto).

---

## App v1.945 — 2026-12-17 — Foto da Modifica Partita, Trash Talk non cancellato a vuoto, chiave AI senza messaggi a raffica

- **Foto in Modifica Partita**: blocco «📸 Foto partita» (Carica/Cambia, Rimuovi, anteprima) nel modal di modifica; `handleEditMatchPhoto` con la stessa riduzione dell'inserimento (`_readMatchPhoto`, 800 px JPEG 80%); `saveEditMatch` salva `fotoPartita` (lista esplicita dei campi).
- **Giornale**: `_gzPhotoFor` usa la foto della partita dell'edizione (`_gzMatchOf`, per data) anche se è stata aggiunta dopo la pubblicazione; la foto della pagina e della card in Home si aggiornano da sole.
- **Trash Talk**: `saveEditMatch` lo invalida solo se cambiano risultato, squadre, statistiche (gol, assist, autogol, voto, Uomo Partita, rigori) o sostituzioni (`_gameSig`). Prima ogni salvataggio lo cancellava, anche per una foto o una nota.
- **Chiave AI**: il campo usa `saveApiKeyQuiet` (salva in silenzio, un solo «✅ Chiave salvata» 1 s dopo l'ultima modifica) invece di `saveSettings` a ogni carattere.
- `critical: false`: tutti i dispositivi attivi risultano già alla v1.944.
- Manuale (in-app e `.md`) e `lang/en.json` aggiornati.

---

## App v1.944 — 2026-12-12 — Card del Giornale visibile, rubrica Traguardi, «Chi l'ha visto?» senza Mercenari (critical)

- **Bug card Giornale (v1.943)**: `_heroLaunch()` parte una sola volta (`_heroLaunched`) e le edizioni si caricano dopo, quindi la card non entrava mai nel carosello già costruito (e il «ricostruisci» della v1.943 non faceva nulla). Nuova `_gzHeroRefresh()`: inserisce/aggiorna la card direttamente in `_heroCards` (1ª se non letta, 3ª dopo), chiamata quando le edizioni arrivano (locale e Firebase) e dopo la pubblicazione.
- **Rubrica «Traguardi della settimana»** (blocco `ach`, anche nel PDF): `_gzAchievementsFor(m)` confronta per ogni giocatore della partita gli achievement con le partite fino alla precedente e fino a questa (`_computeSubsetStats`); per quelli di carriera e Hall of Fame usa il registro (sbloccati dal giorno della partita). Salvato nell'edizione come `snap.achv`, raggruppato per giocatore; chip «🏅 Traguardi» sulla card.
- **«Chi l'ha visto?»**: esclusi i giocatori Mercenari (vengono per definizione solo ogni tanto).
- `critical: true` mantenuto finché tutti i dispositivi non hanno almeno la v1.943.
- Le edizioni già pubblicate non hanno la rubrica: compare dalla prossima pubblicazione (o con «Pubblica ora»).

---

## App v1.943 — 2026-12-12 — Giornale in primo piano (critical)

- **Card «prima pagina»** nel carosello (`giornaleCard` rifatta): testata, numero e data dell'edizione, titolo, prima frase dell'articolo, foto a punti dell'edizione (`_gzPhotoFor(..., 'pdf')`, ref `giornaleCardPhoto`), risultato, MVP, rubriche presenti, striscia «Leggi l'edizione». Fascia rossa «Edizione straordinaria» finché l'edizione non è letta. Resta nel carosello finché esiste un'edizione (prima: solo finché non letta).
- **Posizione fissa**: `_fyShuffle` non mescola più le card con `pinAt` → il Giornale è la 1ª card se non letto, la 3ª dopo la lettura. Bug trovato: prima la card veniva mescolata a caso con le altre, per questo spesso non si vedeva.
- **Arrivo da Firebase**: `_giornaleLoad` ricostruisce il carosello (in Home) se arriva un'edizione nuova dopo l'avvio; prima la card compariva solo al riavvio.
- **Barra**: sotto «Giornale» la data dell'ultima edizione (`giornaleNavDate`, es. «ven 11/12»), evidenziata finché non letta.
- `version.json` con `critical: true`: aggiornamento automatico per tutti (serve a portare il telefono rimasto alla v1.940 sul sync corretto della v1.942).
- Manuale (in-app e `.md`) e `lang/en.json` aggiornati.

---

## App v1.942 — 2026-12-11 — Card AI: niente più testi vecchi, Pronostico e Cronaca sui giocatori giusti

- **Bug Trash Talk «della settimana prima»** (partita del 10/12): `syncToCloud` prendeva le card Trash Talk in memoria (della partita precedente) e le scriveva sotto la data dell'**ultima** partita con `generatedAt` nuovo. Subito dopo il salvataggio di una partita nuova (sync automatico) nasceva così un Trash Talk finto per la partita nuova, che il giro del giorno dopo considerava già fatto. Fix: il sync non scrive più il Trash Talk; lo scrivono solo `_generateTrashTalk` / `_forceGenerateTrashTalk`.
- **Bug Cronaca sovrascritta**: `syncToCloud` legge l'intero ramo `aiCards` all'inizio e lo riscriveva per intero con una PATCH ~40 s dopo: ciò che veniva scritto nel frattempo (qui la Cronaca, salvata 1 s dopo l'avvio del sync lanciato dal Pronostico) tornava alla copia vecchia. Stesso rischio per Giornale e blocchi. Fix: PATCH multi-percorso solo sui sotto-nodi gestiti dal sync — `aiCards/hallOfFame/<gruppo>/<mese>` (o il nodo intero se in formato vecchio), `aiCards/soprannomi/<gruppo>`, `aiCards/pronostico/<gruppo>` (solo se più recente di quello su Firebase). Cronaca, Giornale, Trash Talk e locks non vengono più toccati.
- **Pronostico**: profili dei giocatori presenti nelle ultime 3 partite (ordinati per presenze), con presenze/gol/assist/autogol/voto/Uomo Partita/risultati nelle 3 e totali di stagione, più il riepilogo delle 3 partite con i marcatori. I tre nomi devono essere tra questi (un secondo tentativo, poi niente aggiornamento). Prima: i "primi 10" in ordine di salvataggio, solo totali e senza autogol (l'AI inventava autogol).
- **Cronaca**: candidati = giocatori dell'ultima partita (le ultime 5 restano come contesto per gli spunti). Prima: almeno 2 presenze nelle ultime 5.
- Manuale in-app, `MANUALE-AMICI-FC.md` e `lang/en.json` aggiornati (regola della Cronaca).
- Per sistemare la settimana del 10/12: Zona Pericolo → Trash Talk «Azzera e Rigenera», Cronaca «Azzera e Rigenera», poi Giornale «Pubblica ora».

---

## App v1.941 — 2026-12-11 — Fix: Giornale fermo fino a sabato

- Bug (segnalato da Alby con log, partita del 10/12): il Giornale scartava il Trash Talk generato **prima** delle 6:00 del giorno dopo (qui alle 22:49 della sera della partita, da «Rigenera» o da un altro dispositivo), mentre il giro AI lo considerava valido e non lo rigenerava → il Giornale aspettava fino alla scadenza di sabato 12:00.
- Fix in `_gzGather`: il Trash Talk letto da Firebase sotto `aiCards/trashTalk/<gruppo>/<AAAAMMGG>` conta sempre (la chiave lo lega già alla partita); la copia locale `amicifc_tt_<gid>`, non legata alla data, deve restare successiva all'apertura del giro.
- `_giornaleCheck` ora scrive nel log cosa manca quando aspetta («⏳ In attesa di: … — esce al più tardi sabato 12:00»), una volta per edizione e per avvio.
- Manuale invariato (il comportamento previsto non cambia).

---

## App v1.940 — 2026-12-09 — Foto del Giornale incorporate nell'app

- Le 5 foto di archivio del Giornale (Pexels) ora sono dentro `amici-fc.html` (`GZ_STOCK`, immagini in base64 generate da script dai file originali, Regola 25) invece che nella cartella `foto/`, che è stata eliminata dal repository. Si vedono anche offline e prima di essere mai state scaricate.
- Correzione: in v1.939 il testo diceva "incorporate nell'HTML", ma in realtà l'app le caricava da `foto/g1–g5.jpg`.
- Il file cresce di circa 280 KB (da 3,50 a 3,79 MB): le foto erano già in bianco e nero e compresse, ricomprimerle non fa risparmiare.
- Nessun cambiamento per chi usa l'app (Manuale invariato). README IT/EN aggiornati.

---

## App v1.939 — 2026-12-09 — Giornale dello Sportivo

- Nuova schermata **Giornale** al posto di Stats nella barra in basso (Statistiche restano nel menu Altro). Layout da giornale, tema chiaro/scuro.
- **Un'edizione a settimana**, il giorno dopo la partita dalle 6:00; la pubblica il primo admin (con accesso Firebase) che apre l'app. Attende articolo, Trash Talk, Pronostico e Cronaca; **al più tardi sabato alle 12:00** esce con quello che c'è e si completa dopo. Se nessuno usa l'AI esce comunque (dopo 3 ore dall'apertura) con pagelle, podio e Hall of Fame.
- Contenuto: articolo con foto, pagelle per squadra (MVP ★, portiere 🧤), Cronaca di Mosca, Dal campo (3 Trash Talk + Pronostico), podio top 5 (Overall, Punti, Media punti, Gol; tocco → classifica completa), Hall of Fame corrente con commenti.
- Foto di copertina: foto della partita, altrimenti una delle 5 di archivio (Pexels, incorporate nell’HTML), in bianco e nero a punti.
- Salvataggio: `aiCards/giornale/<gruppo>/<AAAAMMGG>` (testi + numeri come "fotografia"), blocco `aiCards/locks/round_giornale<n>_…`; restano le ultime 3 edizioni.
- **Esporta PDF** (A4, 2 pagine, sezioni mai tagliate a metà). Nuova card nel carosello e icona animata con pallino quando c'è una nuova edizione.
- Zona Pericolo → «Giornale dello Sportivo»: «Pubblica ora» (per provare) ed «Elimina ultima».
- Inglese aggiornato (+46 voci).

---

## App v1.938 — 2026-12-08 — Giro AI del giorno dopo

- Trash Talk, Pronostico e Cronaca della settimana non escono più a calendario (3 giorni / 7 giorni / lunedì): si generano **una volta per partita**, dal giorno dopo alle 6:00, al primo avvio di un admin con una chiave AI (propria o condivisa).
- Blocco su Firebase (`aiCards/locks/round_<tipo>_<gruppo>_<data>`) per non generare in due; se un admin non finisce, un altro riprende dopo 10 minuti.
- Il Trash Talk non parte più al salvataggio della partita; l'articolo della partita resta immediato (con subentro dopo ~30 min, come in v1.926). Hall of Fame invariata (mensile).
- «Fresco» = generato dopo l'apertura del giro della partita più recente. Il Pronostico usa solo le statistiche. Senza chiavi AI niente cambia (restano gli ultimi contenuti).
- Manuale e Impostazioni aggiornati (testi e inglese). I pulsanti «Azzera e Rigenera» funzionano come prima.
- Prossimi passi: Giornale (con scadenza sabato 12:00 e ultime 3 edizioni); poi le ultime parti da tradurre.

---

## App v1.937 — 2026-12-08 — Inglese esteso (Impostazioni, onboarding, gruppi, schede)

- `lang/en.json` passa a ~1270 voci: wrap automatico di tutti i testi semplici del template (onboarding, guide di installazione, Gestione gruppi, wizard «Archivia stagione», Impostazioni, Zona Pericolo, schede giocatore e partita, guida Firebase, voto condiviso, parte del Manuale).
- In italiano il testo è identico (confronto di 14 schermate con la v1.935/1.936). Corretto un attributo (`v>0?…`) rovinato dal wrap.
- Ancora in italiano quando si usa l'inglese: toast/messaggi di sistema, frasi del Manuale con grassetti/virgolette, descrizioni achievement, card del carosello generate dal codice, PNG condivisibili.

---

## App v1.936 — 2026-12-07 — Inglese per le schermate più usate

- Tradotti in inglese (`lang/en.json`, ~380 voci): Home (tessere, ultime partite, card guida), Statistiche (tutte le classifiche, OVR, H2H, log), Partite e calendario (mesi/giorni/date secondo la lingua), Giocatori, nuova partita (Uno alla volta, Tutti insieme, Vota con gli amici, Live), formazioni (nuova, manuale, riceve/invia), infortuni, albo d'oro, riepiloghi stagione. Ruoli dei giocatori tradotti in visualizzazione.
- In italiano il testo è identico a prima (verificato confrontando il contenuto di 14 schermate con la v1.935).
- Non ancora tradotti: Impostazioni (quasi tutto), Manuale in-app, Gestione gruppi, wizard di onboarding, toast/messaggi di sistema, card del carosello generate dal codice, descrizioni achievement, PNG condivisibili.

---

## App v1.935 — 2026-12-07 — Sistema di traduzione (base) + inglese

- Nuovo sistema di traduzione: `t('testo italiano')` — il testo italiano è la chiave; se manca la traduzione o il file non si carica resta l'italiano. Dizionari in file separati `lang/<codice>.json` (oggi `lang/en.json`), caricati solo quando servono e salvati in localStorage per l'uso offline.
- Impostazioni → Configurazione → **Lingua** (Italiano / English). La scelta si ricorda sul dispositivo.
- L'AI scrive nella lingua scelta: `_callAI` aggiunge al prompt l'istruzione di rispondere in quella lingua (chiavi JSON e formati fissi invariati).
- Schermate già tradotte: barra in basso, menu Altro, tessere e «Ultime Partite» della home, schermata Invita (testi, card, messaggi), selettore lingua. Il resto resta in italiano e verrà convertito a blocchi.
- Nuovo file da pubblicare: `lang/en.json` (cartella `lang/` accanto ad `amici-fc.html`).

---

## App v1.934 — 2026-12-07 — Schermata «Invita» e card nel carosello

- Nuova vista `invite` (menu Altro → «Invita», ex «Invita giocatori»): 1) invitare un giocatore nel proprio gruppo (link con `?db=…&g=…`, come in v1.921); 2) far conoscere l'app a un altro gruppo (link generico `location.origin+pathname`, istruzioni Android/iPhone, link alla guida GitHub https://github.com/Alby210AMRG/AmiciFC). Copia o condividi con il foglio di sistema.
- Nuova card `inviteCard` nel carosello (sempre presente, accanto alla card Manuale): tocco sulla card o sul tasto 📤 apre la schermata Invita.
- Impostazioni → Utilità: il vecchio blocco «Invita giocatori» è sostituito da un pulsante «Apri» che porta alla nuova schermata.
- Titolo vista «Riepiloghi Stagione» allineato al menu. Manuale in-app e MANUALE-AMICI-FC.md aggiornati.

---

## App v1.933 — 2026-12-07 — Barra verde (tema chiaro), Stats in Altro, Riepiloghi unificati

- Tema chiaro: barra in basso verde piena (gradiente #34AE48→#2A9D3C), icone e scritte bianche, pallone centrale cerchiato di bianco.
- Menu Altro: nuova voce «Statistiche»; «Riepilogo Stagione» e «Riepiloghi Stagionali» unite in «Riepiloghi Stagione» (apre l'elenco di tutte le stagioni, con l'ultima in cima; resta «🔒 a fine stagione» finché non c'è nessun riepilogo). La card in home del riepilogo non cambia.
- Manuale in-app aggiornato.

---

## App v1.932 — 2026-12-07 — Tema chiaro «Pulito» e cronologia in-app

- Tema chiaro rifatto: sfondo grigio-bianco (#F2F4F7), card bianche con ombra leggera, verde (#2A9D3C) come accento, fascia verde sopra la barra in basso, bordi neutri, scritte piccole come «OVR» più leggibili.
- Cronologia versioni in-app: ridotta alle ultime 10 (le precedenti restano in questo file, comprese 26 voci storiche che mancavano qui e sono state recuperate in fondo).

---

## App v1.931 — 2026-12-06 — Manuale del Campetto aggiornato

- Manuale in-app: aggiunto pallone Capodanno, articolo automatico (750 caratteri, completamento da parte di un altro admin), chiavi condivise valide anche per le formazioni, «Invita giocatori» come prima voce di Altro, fischio al salvataggio. MANUALE-AMICI-FC.md allineato.
- README (IT/EN) con guida Firebase completa e `docs/firebase-rules.json` (regole generiche, senza email reali).

---

## App v1.930 — 2026-12-06 — Fischio al salvataggio, formazioni AI con chiavi condivise

- Salvataggio partita (`saveMatch`, quindi tutte e 4 le modalità: Uno alla volta, Tutti insieme, Vota con gli amici, Live): fischio finale + boato (`playWhistleSound`, Web Audio, segue l'interruttore «Effetti sonori»). Non suona nelle modifiche di partite già salvate.
- `generateTeamsAI` ora usa `_callAI`: catena provider con fallback (Gemini/Groq/OpenRouter/ChatGPT), chiavi condivise incluse. Prima gestiva solo Gemini/ChatGPT e con Groq/OpenRouter ricadeva sul bilanciamento locale; rimosso il ramo morto 'claude' e il `gpt-4o-mini` fisso in questa funzione.
- Verifica: con la sola chiave Groq la funzione chiama Groq (1 chiamata, 0 Gemini); node --check OK; CSS bilanciato.

---

## Inspector v1.36 — 2026-12-04 — Nuova vista «📈 Statistiche»

- Nuova voce di menu «Statistiche» (separata da «Statistiche Rapide»), SOLO lettura, grafici SVG inline senza librerie.
- Contenuto: KPI (partite, gol, gol/partita, giocatori, voto medio, peso dati), andamento gol e presenze per mese/partita, distribuzione dei voti, Top 10 marcatori e presenze, peso dei dati per sezione, partite per versione dell'app, ultimi salvataggi (syncVersion e ultima modifica globale).
- Nota: la «cronologia» mostra syncVersion/lastModified e gli ultimi salvataggi delle partite, non un log completo dei sync.
- Verificato con l'export di Alby (15 partite, 39 giocatori), tema scuro, zero errori.

---

## App v1.929 — 2026-12-04 — Articolo 750 caratteri, testo WhatsApp, Configurazione, suono

- Articolo partita: prompt con limite assoluto 750 caratteri (90-110 parole, 2 paragrafi) + rete di sicurezza `_trimToSentence` (taglio a fine frase).
- Testo di condivisione (`buildMatchResultText`): budget 1000 caratteri (limite didascalia WhatsApp ~1024, inferito da screenshot); parte fissa sempre completa, articolo tagliato a fine frase nello spazio rimasto; il footer salta solo se lo spazio è < 120.
- Impostazioni: «Aspetto» → «⚙️ Configurazione» (Tema Scuro/Chiaro a due pulsanti, Font Grande, Card Tutorial, 🔊 Effetti sonori).
- Effetti sonori: Web Audio sintetizzato, acceso di default (`settings.soundFx`, assente = acceso); suono sul pallone centrale (`ballTap`).
- Verificato con l'export di Alby: 18 giocatori senza foto non hanno foto neanche nell'app → nessun bug nell'Export completo.

---

## Inspector v1.35 — 2026-12-03

- Tabella Palloni stagionali: aggiunto Capodanno (6 temi, da tenere allineati con l'app).

## App v1.928 — 2026-12-03 — Fix grafica card + pallone Capodanno (critico)

- FIX: una `}` in più dopo `@keyframes play-pulse` (introdotta in v1.923) faceva scartare la regola `.card`: tutte le card senza sfondo/padding/margini. Rimossa; verificato il bilanciamento delle parentesi CSS.
- Nuovo pallone Capodanno dal 31/12 al 3/1 (priorità 5, sopra Natale), alone oro.

---

## App v1.927 — 2026-12-03 — Fix riepilogo finale (critico)

- Rimosso il tasto «Condividi» dal riepilogo finale (entrambe le modalità di inserimento); nota che il risultato si condivide dall'area Partite.

---

## App v1.926 — 2026-12-03 — Subentro tra admin per il commento AI (aggiornamento critico)

- Se il commento automatico non riesce sul dispositivo che ha salvato, all'avvio un altro admin con chiave AI e login lo genera: partite degli ultimi 3 giorni senza commento, salvate da più di 30 min, max 2 per avvio, controllo al massimo ogni 20 min. Lock `aiCards/locks/matchComment_{gruppo}_{matchUUID}` (`done` = fatto, altrimenti attesa 30 min dopo un tentativo).

---

## Inspector v1.34 — 2026-12-03 — Hall of Fame: Rigenera testo e Undo

- Hall of Fame/Shame: per ogni mese «🔄 Rigenera testo» (usa una chiave AI condivisa, stile a caso, evita i commenti degli altri mesi) e «↩️ Undo (originale)» che ripristina il testo salvato la prima volta (`commentoOriginale`).

## App v1.925 — 2026-12-03 — Commento AI automatico, HoF sempre diversa (aggiornamento critico)

- Commento AI automatico in background dopo il salvataggio (solo con almeno una chiave AI): salvataggio e sync immediati, poi articolo + nuovo sync. Elenco tentativi in localStorage `amicifc_autocomment_pending` (max 3 tentativi, pausa 30 min, scarto dopo 3 giorni; ripresa all'avvio solo sul dispositivo che ha salvato). In modalità votazione si genera alla chiusura dei voti, senza più la domanda.
- Hall of Fame/Shame: 10 stili a rotazione, ultimi 4 commenti nel prompt (anti-ripetizione), dato di partenza sempre diverso.
- Pulsante «Genera articolo con l'AI» a larghezza piena, distanziato da Indietro/Salva.
- «📨 Invita giocatori» prima voce del menu Altro: condivide subito link e istruzioni del gruppo corrente.

---

## App v1.924 — 2026-12-03 — Barra in basso (aggiornamento critico)

- Pallone centrale 64px → 54px, bordo/margini ridotti (opzione 1 scelta da Alby). Rilascio `critical:true`: si installa da solo all'avvio.

## Inspector v1.33 — 2026-12-03

- Fix «Prova» Groq: usa `openai/gpt-oss-120b` (come l'app); `llama-3.3-70b-versatile` non è più disponibile sul piano gratuito.

## Inspector v1.32 — 2026-12-03 — Chiavi AI condivise, 5 palloni

- Nuova voce «🔑 Chiavi AI condivise» (Manutenzione): per Gemini/Groq/OpenRouter/ChatGPT imposta (cifrata AES-GCM), elimina, vede stato (ultime 4 cifre, data, autore) e **🧪 Prova** (chiamata reale minuscola; usa la chiave nel campo o quella condivisa).
- Tabella «Palloni stagionali» aggiornata a 5 temi (copia di `BALL_THEMES` dell'app: tenere allineate).

## App v1.923 — 2026-12-03 — 5 palloni, chiavi AI condivise

- Palloni: Classic (tutto l'anno), Champions (15/9→1/6), Special (15/7→31/8), Inverno (21/12→20/3), Natale (8/12→6/1). Priorità Natale > Inverno > Special > Champions > Classic. Alone pulsante con colori per tema.
- Chiavi AI condivise (`amicifc_private/aiKeys/{provider}`, AES-GCM): Impostazioni → AI (admin loggati): «☁️ Condividi le mie chiavi» e «⬇️ Carica chiavi condivise»; caricamento automatico (max ogni 10 min) solo per i provider senza chiave propria (la chiave locale vince). Nessuna modifica alle regole Firebase.

---

## Inspector v1.31 — 2026-12-03 — Palloni stagionali

- Nuova voce «🎨 Palloni stagionali»: tabella con miniature, periodi e priorità (copia di `BALL_THEMES` dell'app: tenere allineate), tema in uso, pulsanti «Forza» / «Torna al calendario» (`amicifc/appControl/ballTheme`).

## App v1.922 — 2026-12-03 — Palloni stagionali, grafico Goal/Punti

- `BALL_THEMES` (classico, inverno 21/12–20/3, natale 8/12–6/1; WebP 256px incorporati), alone pulsante via variabili CSS `--pa/--pb/--pc`; override letto da `appControl/ballTheme` ad ogni controllo aggiornamenti.
- Pulsante «📈 Andamento» in Classifica Marcatori e Classifica Punti: gol/punti cumulati partita per partita (top 10 o scelta libera).
- Fix `btn-secondary` inesistente nel pulsante «Copia messaggio» di Invita giocatori.

---

## App v1.921 — 2026-12-03 — Invita giocatori

- Impostazioni: «Import / Export» → «Utilità»; nuova card «📨 Invita giocatori» (gruppo singolo o tutti, copia/condividi, istruzioni Android/iPhone).
- Avvio: `?db=<firebase>&g=<gruppo>` su installazione vuota → `syncFromCloudAndGo()` automatico; solo host `*.firebaseio.com` / `*.firebasedatabase.app`.
- `syncFromCloudAndGo` salva `amicifc_sync_version/ts` (evitava un sync forzato inutile al primo avvio).

---

## App v1.920 — 2026-12-02 — Timeout AI

- `_callAI` Gemini: `AbortController` 60s per richiesta. Dal log: 12:45:41 503 su gemini-3.6-flash, poi 3.8-flash appeso fino alle 12:50:15 («Failed to fetch») e 2.5-flash-lite fallito subito dopo.

---

## App v1.919 — 2026-12-02 — Fix Hall of Fame/Shame e rete AI

- Log analizzato: HoF di novembre non generata il 01/12 (503 Gemini + «Failed to fetch») e il 02/12 (Failed to fetch); `_checkHallOfFame` segnava il tentativo PRIMA di generare, perdendo la giornata («già tentata oggi»). Ora cooldown di 30 minuti solo dopo un fallimento (`amicifc_hof_retry_at_<mese>`).
- `_callAI` Gemini: errore di rete su un modello → si passa al modello successivo (prima l'eccezione usciva dal provider intero).

---

## Inspector v1.30 — 2026-11-27 — Controlli sicurezza, aggiornamento forzato, deprecati

- Analisi DB: riquadro «🛡️ Sicurezza» (test lettura pubblica di `amicifc_private`, vecchi nodi `votePins`/`votes`, parola Zona Pericolo, PIN mancanti, votazioni orfane).
- Nuovo «⚡ Aggiornamento forzato»: scrive `amicifc/appControl/forceUpdate = {version, at, by}`.
- In Deprecato: Migrazione Sicurezza, Pulizia Firebase, Correggi ID Legacy.

## App v1.918 — 2026-11-27 — Aggiornamento forzato

- `checkForUpdates`: se `appControl/forceUpdate.version` ≤ versione di `version.json` (già online) e maggiore di quella installata, l'aggiornamento diventa critico (silenzioso in background). Mai loop: richiede che i file nuovi siano già pubblicati. `version.json` della 1.918 con `critical: true`. Include tutto di 1.917.

---

# Changelog - Amici FC

Changelog completo di tutte le versioni dell'app. Mantenuto da Claude, aggiornato ad ogni rilascio.

L'app in-app (`changelogEntries`) mostra solo le ultime 5 versioni (richiesta di Alby, 10/7/2026 — prima erano 15) per motivi di dimensione; questo file è l'archivio completo.

---

## Inspector v1.29 — 2026-11-27 — Cronaca Mosca + parola Zona Pericolo + Migrazione Sicurezza

- **Segreti fuori da `amicifc`**: `votePins`, `votes`, `security` ora in `amicifc_private/` (regole admin-only; pubblico solo `votes/.../_meta`; scrittura voto senza login con PIN hash). Nuovo strumento «🛡️ Migrazione Sicurezza» (copia verificata → elimina vecchi nodi). Backup/ripristino aggiornati. Regole in `REGOLE-FIREBASE-v1.916.json`.
- Nuova voce AI Cards «📣 Cronaca Mosca»: visualizza la card, eliminazione per gruppo; aggiunta anche in AI Status.
- Nuovo strumento Manutenzione «🔐 Parola Zona Pericolo»: imposta/cambia la parola (stesso algoritmo dell'app, min 6 caratteri) o azzera il nodo `amicifc/security/zonaPericolo` (reset parola dimenticata).

---

## App v1.917 — 2026-11-27 — Zona Pericolo protetta + Cronaca Mosca + segreti in amicifc_private

- `getPrivateBase()` = `{url}/amicifc_private`: votePins, votes, security/zonaPericolo. `_fbWrite('@p/…')` scrive nel nodo privato. Pagina di voto: `pbase`.
- Sezione visibile solo con login Firebase (`zpAvailable`; nei gruppi senza Firebase resta visibile). Parola segreta di gruppo: su Firebase `amicifc/security/zonaPericolo` = `{salt, hash(SHA-256 di salt|parola in minuscolo), updatedAt, updatedBy}`; cache locale `amicifc_zp_{gid}`. Prima impostazione da un admin loggato; cambio con parola attuale; min 6 caratteri.
- 3 errori → blocco 5 min (localStorage `amicifc_zpfail_{gid}`), sblocco valido 5 min poi richiusura automatica; il countdown da 3 secondi è stato rimosso.
- Conferma scritta (`zpAsk`/`zpConfirmOk`, modale) per: Reset Dati Gruppo («AZZERA»), Reset Totale («RESET TOTALE»), Ripristino totale da Firebase con/senza foto («RIPRISTINA»), cancellazione storico Riepiloghi («CANCELLA»). Eventi nel Log di sistema.
- Reset parola dimenticata: cancellare il nodo `amicifc/security/zonaPericolo` dalla Console Firebase (o in futuro dall'Inspector).
- **Cronaca della settimana (stile Maurizio Mosca)**: nuova card AI in `aiCards/mosca/{gruppo}` (`weekKey, titolo, servizi[{nome,uid,scoop,testo}], pronostico, firma, generatedAt, createdBy`). Esce il lunedì (auto lun–mer se manca), criterio ≥2 presenze nelle ultime 5 partite, scoop + voci di mercato dichiarate scherzo. Slide nel carosello home, condivisione PNG, rigenerazione da Zona Pericolo (sezione Generazione Card AI), azzerata con archivio/nuova stagione. Non passa dal payload di sync (resta solo in aiCards).
- Limite noto: protezione contro errori e curiosi, non contro chi manomette il browser; la difesa reale sono le Regole di sicurezza Firebase.

---

## App v1.915 — 2026-11-27 — Articoli partita, Identikit più vari, risultato previsto

- **Un solo generatore** (`_generateMatchArticle`) per Genera Articolo, Rigenera (`regenAIComment`) e commento post-votazione, basato su `_callAI`: ora funziona con Gemini, Groq, OpenRouter e ChatGPT (prima Groq/OpenRouter non producevano nulla in questi due punti) con fallback tra provider.
- 8 stili a rotazione (Brera, Viola, Ciotti, Montes, Mura, Pizzul, Caressa, Processo del Lunedì), ultimi 5 stili memorizzati su localStorage (`amicifc_art_stili_{gid}`), 120-170 parole, niente markdown/emoji, niente esempi fissi, vietate aperture tipo «Amici miei».
- `_matchFacts`: fatti dai dati (goleada/misura, record di gol, doppiette/triplette, primo gol stagionale dopo N partite, passaggio in testa ai marcatori, difensore in gol, assist, autogol, rigori, miglior/peggior voto, UoM, sostituzioni, portiere in campo aperto) + note dal campo obbligatorie.
- Anti-ripetizione: titoli e prime 12 parole degli ultimi 5 articoli passati all'AI; firma scelta fra 24 nomi escludendo quelle delle ultime partite (non più una al giorno). Il dato «storico» ora è «stagione prima di questa partita».
- Identikit AI: `_buildNicknamePrompt(profili, evita)` passa soprannomi/confronti già assegnati agli altri giocatori; regola di varietà.
- **Risultato più probabile**: `_predictScoreline` (Poisson, gol/giocatore reali del gruppo × titolari, split coerente con pctA/pctX/pctB, esito più probabile). Rimosso `5 + hash%3` e il `Math.random()` del PNG; testo, PNG e commento AI coincidono. Tabellone PNG più grande (26%).
- Verificato sul backup reale 27/11/2026: totali di tutti i 39 giocatori coerenti con le 14 partite; il conteggio `<template>` 105/106 era solo testo di un vecchio changelog.

---

## App v1.914 — 2026-11-27 — Fix Identikit AI con numeri vecchi

- Bug segnalato da Alby: Identikit con «9 gol in 29 partite» per un giocatore con 13 partite e 1 gol in stagione. Causa: la rigenerazione scattava solo con differenza partite ≥ 4; dopo un azzeramento stagione la differenza è negativa e non scattava mai (e il testo vecchio restava visibile).
- Ora `_nickIsStale` (partiteAl > partite attuali) nasconde l'Identikit vecchio in carosello e scheda giocatore, e `_generateNicknames` lo rigenera.
- Prompt: i dati sono della STAGIONE CORRENTE, citare solo quei numeri.

---

## App v1.913 — 2026-11-21 — Modelli AI aggiornati

- Gemini: catena `gemini-3.6-flash` → `gemini-3.8-flash` → `gemini-2.5-flash-lite` (gemini-2.5-flash esce di produzione il 1/12/2026). Per 3.8 thinking `low` (`minimal` non supportato). La chiamata fissa per la generazione squadre usa ora 3.6.
- Groq: Llama 3.3 70B tolto dal piano gratuito → catena `openai/gpt-oss-120b` → `qwen/qwen3.8-27b` → llama (riserva), con `reasoning_effort` basso e più token di uscita.
- OpenRouter: gratuiti aggiornati (Gemma 4 31B predefinito, Gemma 4 26B, Nemotron 3 Ultra, Ling 3.2 Flash); migrazione automatica dei vecchi modelli salvati.
- Test connessione: un 400 non è più scambiato per «chiave non valida» se non cita la chiave.
- Da verificare con chiavi reali (fonti terze, alcune discordanti).

---

## Inspector v1.28 — 2026-11-21 — Editor partite (correzione, inserimento, statistiche per giocatore)

- Vista Partite: ✏️ Modifica su ogni partita e ➕ Nuova partita (serve il login). Modificabili data, orario, luogo, formato, nomi squadre, risultato, formazioni, Uomo Partita, portieri dichiarati e per ogni giocatore gol, assist, autogol, rigori segnati/sbagliati/parati e voto. Avviso se il risultato non coincide con gol+autogol dei giocatori.
- Flusso sicuro: anteprima differenze (partita + totali giocatori ricalcolati, stessa formula di «Ricalcola Statistiche» dell'app) → conferma scrivendo SALVA → backup completo scaricato in automatico → UNA scrittura atomica (PATCH multi-path: partita + solo i totali cambiati + lastModified) → rilettura e verifica.
- Controllo conflitti: se la partita è stata modificata da un altro dispositivo dopo l'apertura, il salvataggio è bloccato. I totali sono ricalcolati sullo stato fresco di Firebase.
- NON tocca `syncVersion`: le app vedono un normale aggiornamento (`lastModified`) e scaricano con la guardia anti-wipe, senza forzare nessun dispositivo.
- Corretto un difetto preesistente: i pulsanti «Modifica» (giocatori JSON/partite) chiamavano `openEditor`/`closeEditor` mai definite. Ora l'editor JSON dei giocatori funziona e imposta `updatedAt`.

---

## Inspector v1.27 — 2026-11-21 — Avviso backup completo (max 7 giorni)

- Dashboard: in alto un riquadro mostra data ed età dell'ultimo backup COMPLETO con foto (verde se < 7 giorni; arancione se ≥ 7 giorni o mai fatto) con pulsante «Backup completo ora». Si aggiorna subito dopo il backup.
- Nuova grafica stile BeeCart: font Inter incorporato (niente più Google Fonts, funziona offline), superfici pulite, tema chiaro/scuro con interruttore 🌓 (scelta ricordata, predefinito chiaro), accento lime Amici FC. Tutti i colori fissi sostituiti da variabili CSS.
- Limite noto: la data è salvata nel browser (localStorage) perché il backup è un file scaricato; da un altro browser/dispositivo risulterà «mai fatto». Il backup «senza foto» non azzera l'avviso.

---

## App v1.912 — 2026-11-21 — Sicurezza sync (scritture admin garantite, merge giocatori, swipe leggero)

Richiesta di Alby: propagazione lenta dei nuovi giocatori (~15 min), swipe che scaricava tutto il database, certezza che ciò che scrive un admin arrivi su Firebase.
- `syncAdminWrite`: giocatore nuovo/modificato/eliminato/importato e foto ottimizzate usano `syncToCloudWithRetry` (flag pendente, 3 tentativi) con toast di esito. `deletePlayer` prima NON sincronizzava mai.
- Merge giocatori in `syncToCloud` (solo-cloud tenuti, `updatedAt` più recente vince, lapidi `deletedPlayers`, mai eliminato un giocatore usato in partite). `syncFromCloud` importa le lapidi.
- `checkSyncNeeded(skipDebounce)`: confronto `!==` su lastModified (via la finestra cieca di 30s e la dipendenza dagli orologi), `localSyncTs = payload.lastModified` dopo l'upload, `deviceVersions` max 1/ora, flag `_lastCheckFailed`.
- Controllo periodico 10 → 2 minuti, saltato se l'utente scrive/crea partite (`_isUserBusy`), backoff 10 min dopo download fallito.
- Swipe e pulsante «Aggiorna» → `smartRefresh` (pendente prima, check, download solo se serve). Ripristino totale spostato in Zona Pericolo con conferma.

---

## App v1.911 — 2026-11-21 — Overall: più premio a difensori e centrocampisti che segnano

Alby (dopo aver visto v1.910): per un difensore o un centrocampista segnare è più difficile che per un attaccante, quindi vanno premiati di più; l'attaccante che segna con costanza non ha bonus (i gol sono già la sua base); e la spiegazione non faceva capire che i ruoli sono trattati in modo diverso.

### Fatto
- Difensore: bonus gol `min(22, max(0, (pContrib − 60) × 0.75))` (era ×0.35, cap 12) = un gol vale 1,2× quello di un attaccante.
- Centrocampista: nuovo premio additivo `min(6, max(0, (pContribS − 60) × 0.15))` sopra la formula da attaccante, coesistente col bonus squadra compensativo.
- Attaccante: invariato. `pContrib` usa già `smorzamento` (√(n/8)): con poche partite il bonus è ~0 ("con costanza").
- Spiegazione "Come si calcola l'OVR?" e Manuale (in-app + `MANUALE-AMICI-FC.md`) riscritti per ruolo. Stessa formula in `firebase-inspector.html` (Inspector v1.26).
- Sul backup reale del 21/11/2026: Stefano Martinelli 75 → 84 (1°), Manuel 64 → 69, Antonio Porcino 73 → 76, Alessio Merlo 65 → 66; tutti gli altri invariati.

### Verificato
Vedi sezione verifiche della consegna.

---

## App v1.910 — 2026-11-21 — Overall: grafico Andamento + bonus gol difensori (Inspector: stessa formula)

Richieste di Alby: (a) un difensore (10 gol in 13 partite, 3 volte Uomo Partita, il più votato come UoM) risultava solo 6° nella classifica Overall; (b) il testo "Come si calcola l'OVR?" non era chiaro; (c) un grafico dell'Overall nel tempo accanto a Condividi, con i primi 10 e giocatori selezionabili.

### Causa (a)
Per i Difensori i gol pesavano solo il 5% del bonus ruolo (30% del totale): circa mezzo punto anche con 10 gol. Nessuna regola equivalente a quella già esistente per i Centrocampisti ("chi segna prende quanto un attaccante", 13/7/2026). Verificato sul backup reale del 21/11/2026 (13 partite, 18 giocatori in classifica): 68 → 6°.

### Fatto
- `overallScoreBreakdown` (app) e la copia in `firebase-inspector.html`: bonus gol Difensore ADDITIVO, `min(12, max(0, (50 + (gol+assist)/n*40.83*smorzamento − 60) * 0.35))` — mai negativo. Sul backup reale: Stefano Martinelli 68 → 75 (4°, pari con Max ed Elton); Manuel +3, Nino +1; tutti gli altri invariati.
- Grafico "📈 Andamento" (Stats → Overall): `ovrSeries` rigioca le partite una per una riusando `_computeSubsetStats` + `overallScoreBreakdown` (nessuna formula duplicata), pigro (si calcola solo a schermata aperta), segue il filtro stagione, max ~60 punti calcolati sulle stagioni lunghissime. Un giocatore appare dalla 3ª presenza. Filtri Top 10 / ruolo / "Scegli…" (max 10). Tocco su un nome = vista singolo giocatore (Overall di oggi, variazione, posizione, scomposizione punto per punto, uguale al ▾ della classifica).
- Testo "Come si calcola l'OVR?" riscritto: prima citava una "Forma ultime 5 gare" inesistente nella formula e "+Gol" per il difensore (quasi irrilevante).
- Manuale (in-app + `MANUALE-AMICI-FC.md`) aggiornato.

### Nota per il futuro
La formula in `firebase-inspector.html` è una copia a mano e NON è del tutto allineata all'app: manca la divisione portiere/movimento ("Portiere dichiarato") e `_calcCleanSheets` non usa `portiereDichiarato`. Non toccato qui (fuori perimetro); da riallineare se in Inspector l'OVR dovesse risultare diverso da quello dell'app.

### Verificato
Vedi sezione verifiche della consegna (node --check, tag, test headless con il backup reale).

---

## App v1.909 — 2026-10-08 — Fix previsioni dopo la modifica formazione

Alby ha segnalato che modificando una formazione (es. da 6v6 a 10v2) percentuali e commento, sia con AI sia con l'algoritmo, non venivano riscritti in modo sensato.

### Causa
`saveFormationEdit` rigenerava già commento e percentuali, ma `computeFormationPrediction` calcolava la forza di ogni squadra come **media** dei suoi giocatori, ignorando quanti titolari scendono in campo: un 10v2 con medie simili risultava 35%/30%/35% "testa a testa" (riprodotto con la funzione estratta e testata in Node).

### Fatto
- La media viene moltiplicata per i **titolari** della squadra (squadra meno riserve, come in `computeFormato`), normalizzata sulla media dei titolari delle due squadre: con squadre pari il risultato è identico a prima, con squadre sbilanciate la superiorità numerica pesa (10v2 → ~70% / 16% / 14%).
- Anche senza alcuna statistica disponibile, con titolari sbilanciati vince la superiorità numerica (prima: sempre "tutto aperto").
- Il commento algoritmico aggiunge la frase "👥 X in superiorità numerica: 10 contro 2".
- Il prompt AI riceve il numero di titolari per squadra e l'istruzione di dire chiaramente che la superiorità numerica è decisiva.
- Manuale (in-app + file esterno) aggiornato.

### Verificato
Test Node sulla funzione reale estratta (6v6 invariato, 10v2, 10v2 senza statistiche, riserve), `node --check`, tag bilanciati, test headless end-to-end: formazione creata, modificata spostando giocatori, salvata → percentuali e commento cambiati (34/32/34 → 70/16/14), zero `pageerror`.

---

## App v1.908 — 2026-09-27 — Manuale aggiornato (documentazione, nessuna modifica funzionale)

Alby ha segnalato che `MANUALE-AMICI-FC.md`, `REGOLE-PROGETTO.md` e `CHANGELOG.md` non erano stati aggiornati per le ultime versioni. Verificato: vero per il Manuale (violazione della Regola d'Oro 49, per la seconda volta — vedi Regola 50 in `REGOLE-PROGETTO.md`), il CHANGELOG in realtà era già aggiornato ma non ancora consegnato ad Alby.

### Fatto

- **Manuale del Campetto aggiornato in ENTRAMBI i posti** (in-app e file esterno), per tutte e 3 le versioni che l'avevano saltato:
  - Sezione "Come creare una formazione" riscritta per il wizard a 3 passi (v1.905): Dettagli Partita → Chi gioca oggi (con filtro Mercenari) → Come dividiamo le squadre.
  - Nuovo esempio pratico "Come condividere una formazione con un altro dispositivo" (copre i fix v1.906: riserve/orario/luogo/metodo generazione trasmessi correttamente, avviso giocatore non trovato, etichetta riserve nel testo WhatsApp e nella PNG).
  - Aggiornata la menzione della previsione formazione: percentuali di vittoria invece delle vecchie quote, commento più vario (v1.907).
- **`REGOLE-PROGETTO.md`**: aggiunta Regola d'Oro 50 (recidiva della Regola 49 — il Manuale dimenticato per 3 consegne di fila) e aggiunto un punto 6 alla checklist "Verifica pre-consegna obbligatoria" per rendere il controllo Manuale parte della routine eseguita ad ogni rilascio, non uno step mentale facile da saltare.
- Versione bumpata a v1.908 pur trattandosi di sola documentazione, perché il Service Worker cachea `amici-fc.html` per nome versione — senza il bump, i dispositivi che hanno già installato la PWA su v1.907 non avrebbero mai ricevuto il file aggiornato.

### Verificato prima della consegna

Sintassi JS (`node --check`), bilanciamento `<template>`/`<div>` nel blocco `#app`, test interattivo reale in Chrome headless: navigato fino al Manuale in-app e confermato che i nuovi contenuti (wizard a 3 passi, condivisione formazione, percentuali di vittoria) sono presenti e renderizzati, zero `pageerror`.

---

## App v1.907 — 2026-09-27 — Percentuali al posto delle quote, commento più vario

Dopo v1.906, Alby ha condiviso una PNG di formazione reale segnalando due cose: il commento algoritmico "scrive sempre le stesse cose grossomodo", e le quote scommessa "non sono molto capibili". Discusso insieme prima di scrivere codice (con `AskUserQuestion`): confermato che l'AI viene davvero usata quando configurata (tranne che per le formazioni Consigliata, per scelta esplicita precedente di Alby), e che il caso segnalato era probabilmente un commento algoritmico puro. Deciso di sostituire le quote con percentuali dirette (opzione "solo percentuali", niente quote residue) e ampliare la varietà del testo algoritmico.

### Fatto

- **Percentuali di vittoria al posto delle quote scommessa**, in tutti e 3 i punti dove comparivano: anteprima in-app della formazione, PNG condivisibile ("📊 PROBABILITÀ VITTORIA" al posto di "🎯 QUOTE SCOMMESSA"), testo WhatsApp copiabile. L'algoritmo di calcolo dell'equilibrio tra le squadre non è cambiato — cambia solo come viene presentato il risultato (percentuale invece di quota da scommessa, arrotondata in modo che la somma faccia sempre 100).
- **Commento algoritmico più vario** (usato quando l'AI non è configurata, o sempre per le formazioni Consigliata): da 15 a 24 varianti fisse nelle 3 fasce di scarto esistenti (+3 per fascia), più un dettaglio extra opzionale quando i dati lo permettono, scelto in modo deterministico (stessa formazione → stesso testo, come già per le varianti fisse): una rivalità dichiarata tra due giocatori di squadre opposte, il capocannoniere di stagione tra i presenti in formazione, oppure la forma recente (ultime 3 partite, vittorie o sconfitte di fila) del miglior giocatore di una delle due squadre.

### Verificato prima della consegna

Sintassi JS (`node --check`), bilanciamento `<template>`/`<div>` nel blocco `#app`, test interattivo reale in Chrome headless (Playwright): creato un gruppo di prova, generata una formazione "Consigliata", verificate le percentuali nell'anteprima in-app e ispezionata visivamente la PNG generata (pannello "PROBABILITÀ VITTORIA" con percentuali corrette, che sommano a 100), zero `pageerror`.

---

## App v1.906 — 2026-09-27 — Fix Invia/Ricevi/Condividi Formazione

Dopo il wizard di v1.905, su richiesta di Alby ("già che ci sei puoi verificare anche la funzione di Ricevi Formazione e anche quella di condividi la formazione") ho verificato l'intero flusso Invia→Ricevi→Condividi di una formazione tra due dispositivi. Trovati 6 problemi concreti (perdita dati/incoerenze, non crash), confermati con Alby e sistemati come intervento separato dal wizard, come richiesto ("si sistemalo in un intervento a parte dopo questo che stiamo facendo").

### Fatto

- **`serializeFormation`/`importFormation` portate a payload v2** (`v:1`→`v:2`, retrocompatibile con payload v1 già in giro): aggiunti i campi mancanti `ra`/`rb` (riserve squadra A/B), `o`/`l` (orario/luogo partita), `m` (metodo di generazione).
- **Riserve non trasmesse** (bug): una formazione con riserve, condivisa e ricevuta su un altro dispositivo, perdeva completamente l'informazione di chi fosse riserva. Ora `riserveA`/`riserveB` vengono serializzate, trasmesse e ricostruite lato ricevente (filtrate per includere solo uid effettivamente presenti nella squadra corrispondente), e il `formato` (es. "5v5") viene ricalcolato coerentemente con `computeFormato(...)`.
- **Metodo di generazione non trasmesso** (bug più subdolo): `generazioneMetodo` non viaggiava nel payload, quindi una formazione ricevuta aveva sempre `generazioneMetodo: undefined` — che nel codice esistente si comporta come `'ai'`/`'manuale'` (solo `'equilibrata'` salta l'AI). Risultato: una formazione "Consigliata" (che non dovrebbe mai chiamare l'AI) ricevuta su un altro dispositivo poteva richiamare l'AI inutilmente. Ora il metodo viaggia nel payload, con `'manuale'` come default sicuro per i payload v1 più vecchi che non lo includono.
- **Orario e luogo partita non trasmessi**: `matchOrario`/`matchLuogo` restavano sempre vuoti dopo un Ricevi, anche se erano stati impostati su chi condivideva. Ora viaggiano nel payload.
- **Giocatore non trovato scartato in silenzio**: se chi riceve non ha nel proprio gruppo uno dei giocatori della formazione (nome/uid diverso), quel giocatore veniva scartato senza alcun avviso. Ora compare un toast (`⚠️ Formazione importata, ma N giocatore/i non trovato/i nel gruppo`) invece del generico messaggio di successo.
- **Condividi Formazione — riserve non visibili nel materiale condiviso**: nel testo WhatsApp generato (`buildWhatsAppText`), i giocatori riserva sono ora etichettati `(riserva)` accanto al nome. Nella PNG condivisibile (funzione `drawFormationCanvas`, usata dal pulsante "🖼️ Condividi" — la funzione quasi-duplicata usata per il risultato partita non è stata toccata, fuori scope), aggiunto un piccolo distintivo giallo con 🪑 sopra l'avatar dei giocatori riserva.

### Verificato prima della consegna

Sintassi JS (`node --check`), bilanciamento `<template>`/`<div>` nel blocco `#app`, test interattivo reale in Chrome headless (Playwright): creato un gruppo di prova, generata una formazione "Consigliata" con 1 riserva per squadra, verificato il badge "🪑 2 riserva/e" nella lista, cliccato "Condividi" con zero `pageerror`, ispezionata visivamente la PNG generata (badge 🪑 presenti e posizionati correttamente sui 2 giocatori riserva) e letto il testo copiato negli appunti (contiene correttamente "Nome (riserva)" per entrambi i giocatori riserva).

---

## App v1.905 — 2026-09-25 — Wizard "Crea Formazione" a 3 passi

Alby segnalava da tempo che la schermata dopo "Crea Formazione" era troppo densa: dettagli partita, filtri, selezione giocatori e, in fondo, 4 pulsanti ("Annulla"/"AI"/"Consigliata"/"Manuale") compressi in una sticky bar che su un cellulare arrivava a occupare 1/5 dello schermo. Discusso insieme il redesign prima di scrivere codice (struttura a step, default del filtro Mercenari) con `AskUserQuestion`.

### Fatto

- **Wizard a 3 step**, con lo stesso header a barra di progresso già usato in "Inserimento passo passo" (`stepbystep`), per coerenza visiva:
  - **Step 1 — 📅 Dettagli Partita**: solo data/orario/campo (prima era una card dentro la stessa schermata di selezione).
  - **Step 2 — 👥 Chi gioca oggi?**: la schermata di selezione esistente, alleggerita — via la card dettagli partita, via i 4 pulsanti finali, footer ridotto a "← Indietro / Avanti →".
  - **Step 3 — ⚙️ Come dividiamo le squadre?**: nuova schermata con 3 card grandi e descrittive (🤖 AI, 📊 Consigliata, ✏️ Manuale) al posto dei vecchi pulsanti piccoli — ognuna spiega in una riga cosa fa, non solo il nome.
- Nessuna funzione di generazione formazione toccata (`generateFormationsWithAI`, `generateFormationsAI`, `startManualFormation` restano identiche) — solo spostate al punto giusto del wizard.
- **Bug trovato durante il redesign**: nello Step 2 (ex schermata unica) mancava del tutto un filtro Mercenari, a differenza della schermata Giocatori che ce l'ha da tempo — i giocatori "Mercenario" comparivano sempre tra i selezionabili. Aggiunto lo stesso chip "⚔️" già in uso altrove, con **stato indipendente** da quello della schermata Giocatori (nasconderli qui non li nasconde lì, e viceversa — scelta esplicita di Alby), default che segue l'impostazione di gruppo "Nascondi Mercenari".
- Nuovi computed `formationMinPlayersAuto`/`canGenerateAutoFormation` per il calcolo del minimo giocatori richiesto da AI/Consigliata in base alle riserve dichiarate (Manuale resta sempre disponibile da 2 giocatori in su, dato che lì le riserve si scelgono a mano).

### Verificato prima della consegna

Sintassi JS (`node --check` sullo script principale estratto), bilanciamento `<template>`/`<div>` nel blocco `#app` (103/103 e 2403/2403), caricamento reale in Chrome headless via Puppeteer senza `pageerror` in console.

---

## App v1.904 — 2026-08-20 — Manuale del Campetto: nuovo capitolo Esempi Pratici

Dopo la guida WhatsApp scritta insieme per "Vota con gli amici" (stile pratico, passo-passo, molto apprezzato), Alby ha chiesto di portare quello stesso stile nel Manuale del Campetto, con una sezione "Esempi" dedicata e un pulsante di accesso rapido, oltre ad aggiornare il manuale con le funzionalità recenti mancanti.

### Verificato prima di scrivere

L'app ha **due copie** del manuale, entrambe da aggiornare insieme (regola d'oro del progetto): una in-app (HTML statico dentro `amici-fc.html`) e il file esterno `MANUALE-AMICI-FC.md`. Controllo incrociato: **Modalità Live** era già documentata per intero nel file esterno ma completamente assente in-app; **Giocatori Mercenario** e i **nomi squadra buffi** mancavano da entrambe le parti.

### Fatto

- **Capitoli mancanti aggiunti**: "⚔️ Giocatori Mercenario" e "🔴 Modalità Live" (in-app), più la stessa voce Mercenario nel file esterno (sezione Gestione Giocatori)
- **Nuovo capitolo "🎓 Esempi Pratici"** in entrambe le copie, con 4 casi d'uso concreti passo-passo: come inserire un giocatore, come creare una formazione (con le differenze tra AI/Consigliata/Manuale spiegate), come configurare l'AI, come mettere i voti o farli votare agli altri (la guida WhatsApp scritta insieme, riadattata)
- **Pulsante "🎓 Vai agli Esempi Pratici"** sotto il titolo del Manuale in-app, che salta direttamente al capitolo

### Bug trovato e corretto durante lo sviluppo

Il pulsante di salto, nella sua prima versione, usava un'espressione inline dentro `@click` (`$nextTick(() => document.getElementById(...).scrollIntoView(...))`) che **Vue non eseguiva, senza nessun errore visibile** — stesso identico pattern di bug già incontrato più volte in questo progetto (espressioni inline complesse dentro `@click`). Confermato con un test mirato: la stessa identica chiamata funzionava se invocata a mano nella console, ma non se lasciata inline nel template. Corretto estraendo una funzione dedicata (`scrollToEsempiPratici`).

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2422/2422). Verificato visivamente con screenshot: il pulsante salta correttamente all'inizio del nuovo capitolo, contenuto ben leggibile. File esterno cresciuto da 190 a 229 righe, 25 sezioni.

### File toccati

`amici-fc.html` (v1.903→v1.904), `sw.js`, `version.json`, `MANUALE-AMICI-FC.md`.

---

## App v1.903 — 2026-08-20 — Firme AI storpiate: corrette e ampliate

Alby ha chiesto di riprendere dal backlog le "11 firme AI storpiate" — nomi comicamente storpiati di allenatori famosi, usati come firma del commento AI generato per formazioni/risultati/riepilogo stagione. Prima di scrivere codice, proposta una revisione concreta ad Alby (2 domande mirate) e confermata prima di procedere.

### Trovato

Le firme (`_firmePool`/`_ttFirmePool`) esistono in **tre punti diversi del codice**, byte-identiche tra loro — nessuna traccia visibile dei "4 già sistemati" citati nel backlog, probabilmente un fix rimasto solo abbozzato in una sessione precedente.

### Fatto

**3 firme corrette** (uniformando lo stile alle altre 12, che restano tutte invariate):
- "Zdenek Zemantico" → "Zdenek Zemone"
- "Marcello Lippo" → "Marcello Lippardo"
- "Giovanni Trapattoni il Vecchio" → "Giovanni Trapattonaccio" (era l'unica con uno stile diverso — epiteto invece di suffisso comico)

**4 nuove firme**, ispirate a film comici di calcio italiani (richiesta esplicita di Alby):
- "Oronzo Canaglia" (da Oronzo Canà, il leggendario allenatore della Longobarda ne *L'Allenatore nel Pallone*, Lino Banfi)
- "Learco Borlottone" (da Learco Borlotti, il presidente della squadra nello stesso film)
- "Ugo Fantozzone" (da Ugo Fantozzi, Paolo Villaggio)
- "Lino Banfollone" (l'attore stesso)

Totale: da 15 a 19 firme, aggiornate identicamente in tutti e tre i punti del codice dove la lista compare.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2393/2393). Verificato via script che tutte e tre le occorrenze abbiano 19 elementi senza duplicati, e che il **contenuto** (non solo la formattazione) sia identico tra le tre — la differenza di stringa grezza rilevata inizialmente era solo dovuta a spaziatura/a capo diversi tra la versione su riga singola e quella multi-riga.

### File toccati

`amici-fc.html` (v1.902→v1.903), `sw.js`, `version.json`.

---

## App v1.902 — 2026-08-20 — Liste nomi squadra ampliate

Dopo la consegna di v1.901 ("Nomi squadra simpatici"), Alby ha giustamente notato che con solo 15 nomi per lista (`TEAM_NAMES_A`/`TEAM_NAMES_B`, usate da "Consigliata" e dal ripiego senza AI di "Manuale"), un utente senza AI configurata avrebbe visto ripetersi gli stessi nomi dopo poche partite.

### Fatto

Ampliate entrambe le liste da 15 a 51 nomi ciascuna, stesso tono scherzoso/auto-ironico da calcetto amatoriale delle 15 originali (che restano in cima a ciascuna lista, invariate). `TEAM_NAMES_A` tende al tono "squadra vincente/dominante", `TEAM_NAMES_B` al tono "sottotono ma simpatica", coerentemente con lo stile già impostato.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2393/2393). Verificato via script che entrambe le liste abbiano 51 elementi senza duplicati. Testato con Puppeteer su 60 semi diversi: zero collisioni di emoji tra Squadra A e B (la logica di `pickTeamNames` che sceglie un nome alternativo in caso di stesso emoji finale continua a funzionare correttamente con le liste più grandi).

### File toccati

`amici-fc.html` (v1.901→v1.902), `sw.js`, `version.json`.

---

## App v1.901 — 2026-08-20 — Nomi squadra simpatici, completato

Alby ha chiesto di riprendere "Nomi squadra simpatici" dal backlog. Prima di scrivere codice, verificato lo stato reale nelle 3 modalità di generazione formazione (Consigliata/Manuale/AI) — scoperta importante: la portata reale era molto più piccola del previsto.

### Stato trovato, verificato nel codice

- **Consigliata**: già completamente implementata da tempo — ogni formazione generata con l'algoritmo bilanciato prende già un nome da due liste esistenti (`TEAM_NAMES_A`/`TEAM_NAMES_B`, 15 combinazioni buffe ciascuna, es. "I Fenomeni del Giovedì ⚡" vs "I Disperati ma Belli 😅"). Nessuna modifica necessaria.
- **AI**: già in gran parte implementata — il prompt esistente chiede già all'AI un nome per ciascuna squadra, con `pickTeamNames` come ripiego se l'AI non lo fornisce. Mancava solo l'ultimo pezzo richiesto da Alby: usare rivali/affinità dei giocatori per nomi più mirati.
- **Manuale**: genuinamente mancante — solo un campo di testo libero, nessun modo per generare un nome.

### Implementato

**Manuale**: nuovo pulsante 🎲 "Genera nome" accanto a ciascun campo squadra. Con AI configurata, chiede un nome mirato ai giocatori di quella specifica squadra (`_callAI`, non la funzione "callAI" mai esistita — stesso bug di pattern già trovato e corretto altrove in questo progetto, evitato qui fin dall'inizio); altrimenti pesca a caso dalla stessa lista già usata da "Consigliata" — nessuna lista nuova, coerenza automatica.

**AI**: il prompt esistente ora include, per ogni giocatore, eventuali rivali o "grande intesa" **presenti quella sera stessa** (un rivale che non gioca è irrilevante per il nome squadra, quindi filtrato) — con un'istruzione che invita l'AI a usare questo spunto quando ha senso, senza forzarlo se non ci sono sfide rilevanti tra i presenti.

### Bug evitato durante lo sviluppo

Il primo tentativo di implementazione usava `resolveId` (una funzione che risolve un NOME in un uid, usata per interpretare la risposta testuale dell'AI) su `rivali`/`affinita`, che sono invece **già** array di uid — uso sbagliato, corretto rimuovendo la chiamata inutile. Inoltre `resolveId` è definita più avanti nella stessa funzione asincrona: usarla prima della sua dichiarazione avrebbe lanciato un errore di temporal dead zone al primo utilizzo reale.

### Segnalato ma non toccato (fuori perimetro di questa richiesta)

Il prompt esistente della modalità AI referenzia campi (`p.puntiTot`, `p.puntiMedi`, `p.desc`) che non esistono nell'oggetto `playerProfiles` costruito — sembra un bug preesistente, non collegato a questa richiesta. Segnalato ad Alby, non corretto ora per rispettare "una modifica alla volta".

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2393/2393). Testato con Puppeteer: `generaNomeSquadraManuale` in tutti gli scenari (senza AI → lista fissa; squadra vuota → nessuna azione; con AI che fallisce → ripiego corretto sulla lista). Testato l'arricchimento del prompt AI intercettando la richiesta di rete: rivali/affinità reciproci correttamente inclusi, un rivale assente quella sera correttamente escluso, istruzione per l'AI presente. Verificato visivamente il nuovo pulsante nel form manuale.

### File toccati

`amici-fc.html` (v1.900→v1.901), `sw.js`, `version.json`.

---

## App v1.900 + Inspector v1.24 — 2026-08-20 — Terza conseguenza dell'incidente, sicurezza Inspector, overlay sync forzato

Alby ha confermato risolti nome stagione e riparazione partite/giocatori, poi ha segnalato altre 2 cose e chiesto 2 miglioramenti.

### 1. Correzione nome stagione — confermata funzionante da Alby, nessuna modifica necessaria

### 2. Terza conseguenza dell'incidente: Albo d'Oro Achievement incongruente tra dispositivi

**Trovate DUE funzionalità distinte chiamate "Albo d'Oro"** nell'app: il catalogo achievement (calcolato dal registro `achievementsUnlocked`) e una card AI mensile cache separata (`aiCards/hallOfFame`). Alby si riferiva alla prima.

**Causa trovata**: a differenza delle statistiche numeriche (che "Ricalcola Statistiche" corregge), gli achievement **si sbloccano una volta e restano sbloccati per sempre** — la funzione che li verifica (`_updateAchievementsUnlocked`) aggiunge solo nuovi sblocchi, non li rimuove mai anche se le statistiche scendono di nuovo sotto la soglia. Se durante l'incidente di duplicazione partite qualche giocatore ha temporaneamente superato una soglia (es. "50 gol in carriera") grazie ai dati gonfiati dalle partite duplicate, quello sblocco è stato registrato e persiste — sia in `localStorage` locale sia su un terzo percorso Firebase (`achievements/{groupKey}`) — anche dopo la correzione delle statistiche. Questo spiega perfettamente l'incongruenza tra dispositivi: quello usato durante l'incidente ha registrato lo sblocco sporco, l'altro (mai aperto in quella finestra) no.

**Corretto**: nuovo pulsante "🏅 Ricalcola Achievement" in Zona Pericolo (vicino a "Ricalcola Statistiche") — azzera il registro e lo ricostruisce da capo riusando `_updateAchievementsUnlocked()` (la stessa funzione già usata normalmente dopo ogni salvataggio partita, nessuna logica nuova). Le date di sblocco originali vengono perse nel processo — tutto ciò che risulta sbloccato ora prende la data di oggi, un compromesso ragionevole per garantire correttezza.

### 3. Sicurezza Inspector: sezione Manutenzione sotto login

Richiesta esplicita di Alby: prima tutte le voci di menu della sezione "🛠️ Manutenzione" (e "⏸️ Deprecato", stessa categoria di rischio) comparivano nel menu anche senza aver effettuato il login — le AZIONI di scrittura erano già protette internamente, ma le voci stesse erano visibili e cliccabili. Ora l'intera sezione (tutte le voci) è completamente nascosta dal menu finché non si effettua l'accesso.

### 4. Overlay a schermo intero durante il sync forzato

Richiesta di Alby: quando un admin forza il sync da Inspector, il dispositivo dell'utente cancellava e riscaricava tutto senza alcun avviso — poteva sembrare un crash. Aggiunto un overlay a schermo intero con tono scherzoso ("L'arbitro ha fermato il gioco 🟨"... "L'admin ha chiamato un time-out amministrativo"), che a fine sync mostra un pulsante "Ricarica ora".

**Bug di rendering trovato e corretto durante la verifica visiva**: il primo screenshot mostrava intestazione e barra di navigazione visibili SOPRA l'overlay, nonostante uno z-index molto più alto (99999 vs 100). Investigazione approfondita: `document.elementFromPoint()` confermava che il DOM/hit-test era già corretto (l'overlay era davvero in cima), ma lo SCREENSHOT non lo rifletteva — un bug di compositing di Chrome headless con elementi `position:fixed` semi-trasparenti (`rgba(...)`) sovrapposti ad altri elementi `position:fixed` (header e bottom-nav). Confermato confrontando con un overlay esistente dello stesso tipo (`appUpdateOverlay`, che usa un colore PIENO invece che semi-trasparente) — quello si screenshotta correttamente. Risolto cambiando lo sfondo da `rgba(10,10,20,0.96)` a un colore pieno (`var(--bg1)`), stesso pattern del modal esistente.

### Verifica pre-consegna

`node --check` OK su entrambi i file; bilanciamento `<div>` coerente (2391/2391) su amici-fc.html. Testato con Puppeteer: il ricalcolo achievement con uno scenario preciso (sblocco legittimo mantenuto, sblocco "sporco" rimosso); la sezione Manutenzione/Deprecato correttamente nascosta senza login e visibile con login; l'overlay di sync forzato verificato visivamente in entrambi gli stati (in corso/completato) dopo la correzione del bug di compositing.

### File toccati

`amici-fc.html` (v1.899→v1.900), `sw.js`, `version.json`, `firebase-inspector.html` (v1.23→v1.24), `inspector-version.json`.

---

## App v1.899 — 2026-08-20 — Prevenzione incidenti sync + chiusura dettaglio partita

Dopo aver confermato la riparazione riuscita dell'incidente di duplicazione partite, Alby ha chiesto di pensare a una soluzione per evitare che si ripeta. Discusse due strade (fix mirato sull'archiviazione vs controllo di versione prima di ogni scrittura) — scelta la prima, più mirata e a basso rischio, tenendo la seconda come possibile passo successivo più corposo da valutare con calma.

### Fix mirato sull'archiviazione

Prima, `doArchiveStagione()` cancellava correttamente le partite in locale, ma la correzione arrivava su Firebase solo se e quando un sync generico successivo la catturava — esattamente il punto debole che ha causato l'incidente (un dispositivo rimasto indietro poteva sovrascrivere quello stato corretto prima che questo accadesse).

**Ora**: appena l'archiviazione completa, il dispositivo pubblica SUBITO lo stato corretto su Firebase (`syncToCloud()`) e incrementa `syncVersion` — lo stesso contatore già usato da "Forza Risync Globale" in Inspector, reso incondizionato nei giorni scorsi. Qualunque dispositivo rimasto indietro (che non ha partecipato a QUESTA archiviazione), alla prossima apertura, viene SEMPRE forzato a scaricare i dati freschi prima di poter scrivere qualsiasi cosa di suo — chiudendo esattamente il buco che ha causato l'incidente.

Se la pubblicazione su Firebase fallisse per qualche motivo (rete assente, ecc.), l'archiviazione locale resta comunque valida — viene solo mostrato un avviso che suggerisce di usare "Forza Risync Globale" da Inspector come rete di sicurezza.

### Chiusura dettaglio partita

Aggiunto un pulsante ✕ in alto a destra nel dettaglio partita, riusando la classe `.modal-close` già esistente e usata in altri modal dell'app (Log Unificato, ecc.) per coerenza visiva — prima si poteva chiudere solo toccando fuori dal modal.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2382/2382). Verificata con un test mirato la logica di incremento `syncVersion` (stessa sequenza usata da Inspector: leggi versione attuale, scrivi +1, stesso URL per lettura e scrittura). Verificato visivamente e funzionalmente il pulsante di chiusura (screenshot + click che chiude davvero il modal).

### File toccati

`amici-fc.html` (v1.898→v1.899), `sw.js`, `version.json`.

---

## App v1.898 — 2026-08-20 — Fix sicurezza: Forza Risync ora vale sempre

Alby, riflettendo su come mettere in sicurezza la riparazione dell'incidente di duplicazione partite, ha chiesto: si può forzare `syncOnStartup` attivo su tutti i dispositivi, un po' come già avviene con "Forza Risync"?

### Trovato un varco reale nella sicurezza del "Forza Risync"

Verificando, è emerso che il controllo "Forza Risync Globale" (basato su `syncVersion`, incrementata da Inspector) era **condizionato dall'interruttore "Sincronizza all'avvio"** di ogni singolo dispositivo — se un dispositivo l'avesse disattivato (per qualunque motivo, anche per errore), quel dispositivo non avrebbe mai controllato `syncVersion` all'avvio, restando "invisibile" pure allo strumento pensato apposta per casi come l'incidente appena vissuto. Impostare `syncOnStartup:true` su Firebase, come chiedeva Alby, non avrebbe risolto il problema alla radice: un dispositivo con quell'interruttore già disattivato in locale non avrebbe comunque MAI controllato Firebase per scoprire il cambiamento — un classico problema dell'uovo e la gallina.

### La soluzione più solida

Invece di forzare un valore su un'impostazione che un dispositivo potrebbe comunque ignorare, il controllo "force" (via `syncVersion`) ora è **sempre eseguito ad ogni avvio, indipendentemente da "Sincronizza all'avvio"**. Quel toggle continua a valere per il normale controllo periodico ("c'è qualcosa di più recente su Firebase?"), ma un override amministrativo esplicito come il force resync — pensato apposta per situazioni di emergenza come questa — ora vale sempre, senza eccezioni. Aggiornata anche la descrizione dell'interruttore nell'app per chiarirlo.

Per completezza, individuato e verificato anche `syncOnStartup` nell'interfaccia (etichettato "🔄 Sincronizza all'avvio", nella schermata "Configura Cloud" raggiungibile dall'icona ☁️ in alto accanto al nome del gruppo) — esiste già, Alby probabilmente lo cercava nella sezione Impostazioni Gruppo generale invece che lì.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2381/2381). Verificata la logica di decisione con tutti i casi rilevanti (force con toggle attivo/disattivato, update normale con toggle attivo/disattivato, nessun Firebase configurato) — tutti corretti.

### File toccati

`amici-fc.html` (v1.897→v1.898), `sw.js`, `version.json`.

---

## App v1.897 — 2026-08-20 — Fix Uomo Partita votato e terza silhouette Mercenario mancante

Alby ha segnalato: una partita dove l'Uomo Partita "votato" (Vota con gli amici) non compariva nel dettaglio partita nonostante Inspector confermasse il dato corretto nel database, e ha allegato due screenshot della stessa partita con badge diversi ("Jacopo" con pallone verde in un caso, "MatteoM" con medaglia oro nell'altro).

### 1. Uomo Partita votato dai partecipanti — bug critico trovato e corretto

**Indagine**: la partita aveva DUE campi indipendenti — `mvp` (calcolato automaticamente dalle statistiche, in questo caso "Jacopo") e `uomoPartita` (scelto manualmente o votato dai partecipanti, in questo caso "MatteoM"). Il dettaglio partita mostra entrambi i badge se presenti, indipendentemente. I due screenshot di Alby mostravano quindi momenti diversi della stessa partita: prima che la votazione condivisa si chiudesse (solo `mvp` calcolato, `uomoPartita` ancora vuoto) e dopo.

**Bug trovato**: quando l'admin conferma l'Uomo Partita risultato dalla votazione dei partecipanti (`confermaChiusuraVotazioneConMvp`), la scelta finale viene impostata con `modal.match.uomoPartita = ...` — ma questa è una mutazione su un **oggetto JavaScript in memoria**, non su IndexedDB. La funzione che segue (`_finalizzaChiusuraVotazione`) scrive sul database, ma il suo payload includeva solo `statisticheGiocatori`, `votazioneCondivisaPending` e `updatedAt` — **mai `uomoPartita`**. Stesso problema identico nella scrittura diretta di sicurezza verso Firebase (payload anch'esso privo del campo). La scelta dei partecipanti rischiava quindi di non essere mai davvero persistita, né in locale né sul cloud, restando visibile solo temporaneamente nella sessione corrente finché la pagina non veniva ricaricata o risincronizzata.

**Corretto**: aggiunto `uomoPartita` (e l'azzeramento del vecchio `mvp` statistico, per coerenza — i due badge non devono coesistere in visualizzazione, stesso principio già in uso in "Modifica Partita") in entrambi i punti di scrittura, locale e Firebase diretto.

### 2. Terza silhouette Mercenario mancante nel PNG

Dopo le due correzioni della volta scorsa (formazione e risultato partita), Alby ha confermato che anche le **pagelle individuali condivisibili** (`drawPlayerCardCanvas`) mostravano ancora la silhouette standard per i Mercenari. Trovata: questa funzione ha una sua terza silhouette "a mano", con uno schema colori diverso dagli altri due punti del canvas (identico invece alla silhouette standard usata nell'app normale) — sfuggita alla correzione precedente perché cercata con un pattern di colori diverso. Corretta con lo stesso viola già usato nell'app (`#4c1d95`/`#a855f7`).

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2381/2381). Testato con Puppeteer lo scenario esatto del bug: partita con `mvp` statistico preesistente, simulata la conferma di un Uomo Partita votato dai partecipanti, verificato che ora si salvi correttamente su IndexedDB con il vecchio `mvp` azzerato. Verificato **visivamente generando una vera pagella individuale PNG** con un giocatore Mercenario, confermando la silhouette viola.

### File toccati

`amici-fc.html` (v1.896→v1.897), `sw.js`, `version.json`.

---

## App v1.896 — 2026-08-20 — Fix PNG formazione: silhouette Mercenari, bug AI, testo di previsione

Alby ha segnalato 3 problemi nell'invio della formazione (PNG): la silhouette dei Mercenari non compariva nel PNG condivisibile, il testo di previsione era diverso e ripetitivo tra anteprima e condivisione, e le quote sembravano sbagliate.

### 1. Silhouette Mercenari nel PNG — corretto

Il canvas che disegna la formazione condivisibile ha una sua silhouette "disegnata a mano" (cerchio + testa + spalle con primitive canvas), completamente separata dalle costanti usate nel resto dell'app — mai aggiornata quando è stata introdotta la feature Mercenari. Corretta in entrambi i punti dove compare (formazione e risultato partita), stesso viola usato altrove ma adattato allo stile "sfondo chiaro + sagoma scura" già in uso nel canvas.

### 2. Testo di previsione diverso e ripetitivo — causa trovata e corretta

**Indagine**: il testo mostrato nell'anteprima dell'app (calcolato al volo, algoritmico) e quello nell'immagine condivisa (che prova a generarne uno nuovo con l'AI) sono sempre stati due percorsi diversi — non un bug in sé, ma la causa della sensazione "scrive sempre le stesse cose": il testo algoritmico aveva solo **3 frasi fisse possibili in tutto**.

**Bug critico trovato**: il commento AI per le formazioni non è mai stato davvero generato. La funzione chiamata si chiamava `callAI`, ma quella realmente esistente nell'app è `_callAI` (con underscore) e ha una firma diversa (il numero massimo di token è un parametro semplice, non un oggetto). Ogni chiamata falliva con un errore silenziosamente catturato dal `catch`, senza mai emettere un avviso — l'AI non veniva mai davvero interpellata, si tornava sempre e comunque all'algoritmo.

**Discusso con Alby il comportamento corretto**: le formazioni generate con l'algoritmo bilanciato ("Equilibrata") useranno sempre e solo un testo algoritmico — mai l'AI, anche se configurata. Le formazioni "AI" e quelle create manualmente proveranno l'AI se disponibile, altrimenti useranno lo stesso identico algoritmo di ripiego. Aggiunto un nuovo campo `generazioneMetodo` sulla formazione (`'equilibrata'|'ai'|'manuale'`), impostato una sola volta alla creazione e mai più cambiato in seguito, anche modificando la squadra a mano.

**Testo algoritmico riscritto**: da 3 frasi fisse totali a **15 varianti** (5 per ciascuna delle 3 fasce di scarto tra le squadre), che ora menzionano anche i migliori giocatori di ciascuna squadra (stesso stile del commento AI). La scelta della variante è deterministica (basata sulla composizione esatta della formazione, non casuale) — stessa formazione, stesso testo ad ogni ricalcolo; formazioni diverse, testi diversi. Anche il punteggio previsto (prima scelto con `Math.random()`, quindi diverso ogni volta che veniva ricalcolato) è ora deterministico per lo stesso motivo.

**Ricalcolo al salvataggio**: modificando una formazione esistente e premendo "Salva", il testo di previsione si rigenera automaticamente con la squadra aggiornata (le quote si ricalcolavano già da sole, dato che dipendono direttamente dalla composizione corrente). L'anteprima ora mostra sempre il testo salvato sulla formazione (`commentoFormazione`) invece di ricalcolarlo al volo ogni volta — stesso testo garantito tra anteprima e condivisione.

### 3. Quote scommessa — formula verificata, nessun bug trovato

La formula (conversione probabilità→quota con margine standard) è risultata matematicamente sensata alla verifica. Non essendoci un esempio concreto con numeri "sbagliati" da riprodurre, non ho modificato la formula stessa — resta un punto aperto se Alby nota ancora qualcosa di specifico da segnalare con un caso reale.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2381/2381). Testato a fondo con Puppeteer: confermato che la chiamata a `_callAI` non lancia più errori (prima un `ReferenceError` silenzioso), che le formazioni "equilibrata" non provano mai l'AI anche con le impostazioni configurate, che la stessa formazione dà sempre lo stesso testo e lo stesso punteggio previsto a chiamate ripetute, che formazioni diverse danno testi diversi, e che salvare una modifica rigenera correttamente il testo con i nuovi dati. Verificato **visivamente generando un vero PNG** con un giocatore Mercenario — durante questa verifica ho scoperto che il fix della silhouette era andato perso (sovrascritto da un ripristino file a inizio sessione) e l'ho riapplicato, confermando poi con un secondo PNG che la silhouette viola compare correttamente.

### File toccati

`amici-fc.html` (v1.895→v1.896), `sw.js`, `version.json`.

---

## App v1.895 — 2026-08-20 — Mercenari: 5 rifiniture dopo il primo utilizzo

Alby ha provato la feature e segnalato 5 punti concreti.

### 1. Filtro Mercenari nella schermata Giocatori

Nuovo chip "⚔️ Mercenari visibili/nascosti" accanto ai chip di ordinamento esistenti (visibile solo se il gruppo ha almeno un Mercenario). Default preso dall'impostazione di gruppo "Nascondi Mercenari da statistiche e home", ma modificabile liberamente in qualsiasi momento — un getter/setter (`playersViewHideMercenari`) segue il default finché l'utente non lo tocca, poi la sua scelta prende il sopravvento per il resto della sessione.

### 2, 5. Badge riorganizzati agli angoli della card (elenco Giocatori)

Prima Admin e Mercenario erano piccole icone inline accanto al nome — diverse dal trattamento già riservato a Infortunato/PIN voto (badge colorati fissi agli angoli). Ora tutti e quattro seguono lo stesso schema: colonna in alto a destra con Infortunato sopra Mercenario, colonna in alto a sinistra con PIN voto sopra Admin. Ogni colonna si accorcia da sola se un badge non serve, e più badge possono coesistere senza sovrapporsi.

### 3. Badge "MERCENARIO" con scritta nella scheda dettaglio

L'icona accanto al nome non comunicava chiaramente lo status. Sostituita con un badge pillola con scritta per esteso "⚔️ MERCENARIO", stesso identico stile già usato per "🏥 INFORTUNATO" — posizionato all'angolo opposto (in alto a sinistra invece che a destra) così i due badge possono comparire insieme senza sovrapporsi.

### 4. Silhouette Mercenario molto più satura

Il viola precedente (`#3a2a4a`/`#6a4a8a`, un tono scuro-mutato) era troppo simile al grigio-blu della silhouette standard. Sostituito con un viola molto più acceso e saturo (`#4c1d95`/`#a855f7`), nettamente distinguibile anche a colpo d'occhio nell'elenco.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2381/2381). Testato con Puppeteer: il filtro segue correttamente il default di gruppo e risponde alla scelta manuale in entrambe le direzioni. Verificato visivamente con screenshot: elenco con badge riorganizzati (Admin+Mercenario in alto, Infortunato+Mercenario insieme senza sovrapposizioni), scheda dettaglio con badge "MERCENARIO" testuale, e la nuova silhouette nettamente più visibile. Un piccolo controllo aggiuntivo: durante la verifica visiva il testo del chip filtro appariva troncato/corrotto nello screenshot — verificato via codice che il testo del bottone fosse effettivamente corretto ("⚔️ Mercenari visibili"), confermando che si trattava solo di un limite di rendering dei font emoji nell'ambiente di test headless, non un bug reale.

### File toccati

`amici-fc.html` (v1.894→v1.895), `sw.js`, `version.json`.

---

## App v1.894 — 2026-08-20 — Fix sincronizzazione Mercenari

Alby ha chiesto conferma: il campo `mercenario` e l'impostazione "Nascondi Mercenari" sono sincronizzati correttamente su Firebase e nel backup JSON? Verificato punto per punto.

### Confermato OK (nessuna modifica necessaria)

- **Campo `mercenario` sul giocatore**: sia in upload verso Firebase (`const players = _rawPlayers;` — nessuna trasformazione) sia nel backup JSON completo (`_stripGroupSecrets` toglie solo la chiave API Firebase) passa integro.

### Trovato e corretto un problema reale

**L'impostazione di gruppo "Nascondi Mercenari" (`nascondiMercenari`) andava persa scaricando da Firebase.** L'upload verso Firebase la includeva correttamente (l'intero oggetto gruppo viene caricato, non un elenco di campi). Ma `syncFromCloud` — la funzione che ricostruisce il gruppo locale a partire dai dati scaricati — lo fa **campo per campo esplicito** (non uno spread dell'intero oggetto), e `nascondiMercenari` non era tra i campi elencati. Risultato: ogni volta che un dispositivo scaricava i dati da Firebase (sync automatico, cambio dispositivo, ecc.), l'impostazione veniva silenziosamente azzerata localmente, anche se su Firebase era salvata correttamente.

**Corretto**: aggiunto `nascondiMercenari: !!g.nascondiMercenari` in entrambi i rami di `syncFromCloud` (creazione di un gruppo nuovo da Firebase, aggiornamento di uno esistente) — stesso identico pattern già usato con successo per l'impostazione "Assist nelle Card AI" (`trackAssist`).

**Verificato anche il ripristino da backup JSON**: per completezza, controllato se soffriva dello stesso problema — risulta che il ripristino da backup non applica MAI le impostazioni di gruppo a nessun campo (comportamento preesistente e coerente per tutte le impostazioni, non solo Mercenari — probabilmente intenzionale, per non sovrascrivere le preferenze correnti del gruppo quando si ripristinano solo i dati di partite/giocatori). Non è quindi un problema nuovo introdotto da questa feature.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2376/2376). Verificato con un test mirato che la logica di ricostruzione (sia per un gruppo nuovo sia per uno esistente) produca ora correttamente `nascondiMercenari` a partire da un oggetto gruppo di esempio scaricato da Firebase.

### File toccati

`amici-fc.html` (v1.893→v1.894), `sw.js`, `version.json`.

---

## App v1.893 — 2026-08-20 — Giocatori "Mercenario"

Nuova feature richiesta da Alby: giocatori presi "spot" per completare le formazioni, senza far parte stabile del gruppo. Discussa a fondo prima di scrivere codice — nome confermato, poi scelta di badge e silhouette tramite un mockup visivo con più opzioni, infine combinazione scelta: badge ⚔️ viola, silhouette con occhiali scuri tinta viola.

### Cosa c'è

- **Campo dati**: nuovo checkbox "Giocatore Mercenario" nella scheda giocatore, stesso pattern già usato per "Admin del gruppo".
- **Badge**: ⚔️ viola accanto al nome, ovunque compaia (elenco giocatori, scheda dettaglio, tutte e 9 le righe di classifica).
- **Silhouette dedicata**: stessa forma della silhouette standard, tinta viola con occhiali scuri, per chi non ha caricato una foto — riconoscibile a colpo d'occhio.
- **Impostazione di gruppo**: "Nascondi Mercenari da statistiche e home" — quando attiva, filtra i Mercenari da classifiche e carosello home. Le statistiche continuano comunque a essere conteggiate normalmente, cambia solo la visualizzazione.

### Decisioni di design

**Filtro applicato a una sola fonte condivisa.** Un commento già presente nel codice confermava che `statsSourcePlayers` (la fonte per le 8+ classifiche di Statistiche) è la STESSA fonte condivisa da Home hero card e generazione card AI. Filtrando lì, in un unico punto, si copre automaticamente sia le classifiche sia il carosello home — esattamente i due ambiti richiesti — senza ripetere la stessa condizione in 8+ computed singoli.

**Scope della silhouette limitato all'app live.** La sostituzione della silhouette copre l'app in uso (elenco, dettaglio, classifiche, formazioni, Live) ma NON gli snapshot statici salvati dalle card AI (es. TrashTalk) né il codice di generazione PNG condivisibili (canvas) — questi due punti conservano la silhouette standard. Motivo: gli snapshot AI salvano una foto al momento della generazione senza portarsi dietro il flag mercenario, e il codice di generazione PNG è ad alto rischio da modificare senza una verifica visiva molto più approfondita di quella possibile in questa sessione. Segnalato esplicitamente come limite noto.

### Bug critico trovato e corretto durante il test

Testando a fondo (non fidandosi del solo screenshot, che a piccola dimensione non permetteva di distinguere i colori), è emerso che la silhouette viola **non compariva mai in pratica**. Causa: `getPlayerPhoto` e `onPhotoError` — due funzioni condivise usate da tutti i punti che mostrano una foto giocatore — avevano già un proprio fallback interno che restituiva la silhouette standard (o un percorso file) PRIMA che il nuovo codice nei template (con `getSilhouette(p)`) potesse mai intervenire. Il pattern `v-if="getPlayerPhoto(...)" / v-else="getSilhouette(p)"` non funzionava perché `getPlayerPhoto` non ritorna mai un valore "falso" quando manca la foto — ritorna comunque una stringa (la silhouette standard o un URL), rendendo il ramo `v-else` codice morto.

**Corretto alla fonte**: `getPlayerPhoto` e `onPhotoError` ora cercano internamente il giocatore tramite l'uid che già ricevono, e usano `getSilhouette(giocatore)` nei loro fallback finali — un'unica correzione in due funzioni condivise, invece di dover toccare i 30+ singoli punti del template che le chiamano.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2376/2376). Testato con Puppeteer: salvataggio del flag tramite form, `getSilhouette` con giocatore mercenario/non mercenario/undefined (nessun errore), filtro `statsSourcePlayers` (verificato che nasconda solo il mercenario lasciando gli altri visibili, e che le statistiche restino invariate anche quando nascosto). Trovato e corretto il bug critico sopra descritto con un test mirato che confronta l'esatta src dell'immagine con le costanti `SILHOUETTE`/`SILHOUETTE_MERCENARIO`, non un semplice screenshot.

### File toccati

`amici-fc.html` (v1.892→v1.893), `sw.js`, `version.json`.

---

## App v1.892 — 2026-08-20 — Modalità "Live + Vota con gli amici", fix estetico, Annulla Partita

Alby ha testato a fondo la Fase 3, segnalato un bug estetico, notato che eventi/durata non erano visibili da nessuna parte (correzioni del turno precedente mai consegnate — riportate qui), e proposto un'idea grossa: unire Live con "Vota con gli amici". Discussa insieme prima di scrivere codice, con un chiarimento importante emerso durante la discussione.

### Fix estetico: punteggio che si spezzava

Con nomi squadra lunghi che andavano a capo su più righe, il punteggio al centro ("2 - 2") veniva schiacciato in larghezza dal contenitore flex e si spezzava a sua volta su due righe. Corretto: il punteggio ora non si restringe/spezza mai (`flex-shrink:0` + `white-space:nowrap`), i nomi squadra possono continuare ad andare a capo liberamente senza intaccarlo.

### Cronologia eventi e durata nel dettaglio partita

Aggiunta sia nell'app (modal "Dettaglio Partita") sia in Inspector — un badge con la durata effettiva e un elenco cronologico degli eventi con minuto, entrambi visibili **solo** per le partite giocate in Live (le altre 3 modalità non hanno questo dettaglio, nessun errore o sezione vuota per quelle).

### Nuovo: "Live + Vota con gli amici"

Discusso a fondo con Alby prima di implementare. Punto chiave emerso: **oggi il voto dell'admin non "conta" mai** nel sistema di votazione — quando è attiva "Vota con gli amici", qualsiasi voto inserito dall'admin viene azzerato prima di salvare, i voti sono sempre e solo dei partecipanti. Questo ha risolto la domanda di design (il voto/Uomo Partita scelti dal vivo devono "contare" come un voto in più?) nel modo più semplice: no, si riusa esattamente il meccanismo già esistente, senza insegnare al sistema di voto un concetto nuovo ("l'admin è anche lui un votante").

**Flusso implementato**: dopo aver scelto Tempo Unico/Due Tempi, una seconda scelta sequenziale — **"Li do io"** (comportamento identico a prima, tutto modificabile dal vivo) oppure **"Vota con gli amici"** (durante il tracciamento si vedono solo gli eventi: voto e Uomo Partita spariscono dall'interfaccia, li decideranno i partecipanti). Il **Portiere Dichiarato resta sempre modificabile dal vivo in entrambi i casi** — non esiste un sistema di voto per quello, confermato con Alby. A fine partita, se scelto "Vota con gli amici", la schermata di revisione arriva già con l'interruttore attivato — stesso bottone "💾 Salva e Apri Voto" e stessa votazione condivisa già usati oggi dalle altre modalità, nessun codice di voto nuovo scritto.

### Nuovo: pulsante "Annulla Partita"

Prima non c'era modo di annullare una partita Live in corso se non uscendo dall'app, rientrando, e aspettando il popup di recupero da crash per scartarla da lì. Aggiunto un pulsante diretto nella schermata Live (visibile dopo la prima scelta), con una conferma esplicita prima di eliminare tutto definitivamente.

### Ripulita la schermata di scelta modalità

Rimossa l'etichetta "🚧 BETA" e l'avviso "ancora in sviluppo" (le 3 fasi sono ormai complete), descrizione aggiornata per menzionare anche la nuova scelta su chi vota.

### Manuale aggiornato

Nuova sezione dedicata alla modalità Live in `MANUALE-AMICI-FC.md` — avvio, le due scelte iniziali, eventi, cambi, fine partita, recupero da crash, annullamento. Aggiunta anche una riga nella sezione "Partite" sulla cronologia eventi/durata visibili nel dettaglio.

### Verifica pre-consegna

`node --check` OK entrambi i file; bilanciamento `<div>` coerente (2370/2370). Testato a fondo con Puppeteer: le due scelte sequenziali (verificato che il cronometro NON parta prima di entrambe), lo scenario "Vota con gli amici" completo (eventi registrati normalmente, `matchIsVoteMode`/`matchUomoPartitaVotato` attivati da soli a fine partita), lo scenario "Li do io" per verificare **nessuna regressione** (voto/Uomo Partita impostabili come sempre, nessuna attivazione indesiderata del voto condiviso), e l'annullamento partita (record eliminato dal database, stato azzerato, ritorno alla home). Verificato visivamente con screenshot ogni nuova schermata.

### File toccati

`amici-fc.html`, `sw.js`, `version.json`, `MANUALE-AMICI-FC.md` (v1.891→v1.892).

---

## App v1.891 — 2026-08-20 — Modalità Live: salvata anche la durata effettiva

Alby ha fatto tre domande di verifica sulla Fase 3 appena consegnata: il minutaggio degli eventi finisce su Firebase? E nel backup JSON? E la durata totale della partita viene salvata?

### Verificato (nessuna modifica necessaria)

- **Firebase**: confermato — `eventiPartita` viene sincronizzato integro. L'unica esclusione dal payload cloud sono le 3 immagini PNG (formazione/risultato/pagelle), per non appesantirlo — nessun'altra trasformazione sui dati della partita.
- **Backup JSON**: confermato — incluso integro, nessuna esclusione di campo.

### Trovata un'omissione reale — corretta

**La durata totale NON era salvata da nessuna parte.** La Fase 3 salvava la cronaca degli eventi (`eventiPartita`) ma non la durata effettiva registrata dal cronometro — il minuto dell'ultimo evento da solo non è sufficiente a ricostruirla con certezza (se la partita finisce senza eventi negli ultimi minuti, il dato risulterebbe sbagliato per difetto).

**Fix**: nuovo campo `durataLive` sulla partita salvata — `{ modalitaTempo, secondiTempo1, secondiTempo2 }`, letto direttamente dal cronometro (`elapsedHalf1`/`elapsedHalf2` del record Live, già correttamente finalizzati da `liveFinishAndReview()` prima del salvataggio). Oggetto vuoto per le altre 3 modalità, che non hanno mai avuto questo dato.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2358/2358). Testato con Puppeteer: partita in Tempo Unico con oltre 2 secondi di gioco reale cronometrato, salvata e verificata — `durataLive` corretto (`modalitaTempo:'tempo_unico'`, `secondiTempo1>=2`, `secondiTempo2:0`).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.890→v1.891).

---

## App v1.890 — 2026-08-20 — Modalità Live: Fase 3 COMPLETATA (cambi, riepilogo modificabile, salvataggio definitivo)

Ultima fase della modalità Live, come da piano concordato con Alby. Con questa versione, la modalità Live è **completa end-to-end**: dal fischio d'inizio al salvataggio nelle statistiche del gruppo.

### 1. Cambi per infortunio

Aggiunto il pulsante "🩹 Sostituzioni per infortunio" nella schermata Live — stesso identico pulsante/modal già usato dalle altre 3 modalità, nessuna interfaccia nuova da costruire o imparare. Le sostituzioni sono protette dal recupero da crash: salvate/ripristinate insieme a voto/portiere/Uomo Partita (stesso meccanismo della Fase 2), con l'accortezza di ripristinare il sostituto in squadra PRIMA di riapplicare gli eventi (un evento potrebbe riguardare proprio lui).

### 2. Riepilogo finale modificabile — riuso invece di reinventare

Invece di costruire un riepilogo nuovo da zero, "Fine Partita" ora porta alla schermata **"Tutti Insieme" già esistente** — la stessa interfaccia già testata e familiare, dove ogni giocatore ha già i suoi dati precompilati (voto, gol, assist, ecc.) dagli eventi registrati dal vivo, tutto ancora modificabile con gli stessi controlli +/- di sempre. Il record di lavoro Live resta attivo (nuovo stato `reviewing`) finché non si conferma il salvataggio — quindi anche questa fase di revisione è protetta da crash.

### 3. Salvataggio definitivo

La partita, una volta confermata, si salva con `saveMatch()` — la stessa funzione già usata da tutte le altre modalità, nessuna duplicazione. Due aggiunte:
- **Cronaca dettagliata**: nuovo campo `eventiPartita` sulla partita salvata, con orario di ogni gol/assist/ecc. — utile di per sé come cronaca, e come base per un futuro minutaggio "manuale" (altro punto del backlog). Vuoto per le altre 3 modalità, popolato solo per Live.
- **Pulizia**: dopo un salvataggio riuscito, il record di lavoro `liveMatches` viene eliminato e tutto lo stato Live azzerato, altrimenti l'indicatore "torna alla partita" e il recupero da crash continuerebbero a proporre una partita già salvata.

### Due bug reali trovati e corretti durante il test end-to-end

**1. Bug preesistente in `saveMatch()` (non introdotto da Live)**: le sostituzioni per infortunio venivano copiate con uno spread superficiale dell'array — ogni oggetto sostituzione restava un Proxy reattivo, causando `DataCloneError` al salvataggio. Probabilmente questo percorso non era mai stato esercitato prima con una sostituzione REALMENTE presente al momento del salvataggio in nessuna delle 3 modalità esistenti — trovato testando a fondo la Fase 3 con uno scenario realistico (sostituzione + gol del sostituto). Corretto — il fix vale per tutte le modalità, non solo Live.

**2. Recupero da crash non copriva la fase di revisione**: un crash tra "Fine Partita" e il salvataggio definitivo (stato `reviewing`) non veniva rilevato come recuperabile — la partita sarebbe rimasta orfana nella tabella di lavoro, invisibile al meccanismo di recupero. Corretto: `reviewing` è ora tra gli stati riconosciuti, e il recupero riporta direttamente alla schermata di revisione (non al tracciamento live, dato che la partita è già conclusa) con tutti i dati intatti.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2358/2358). Testato a fondo con Puppeteer l'intero flusso end-to-end realistico: avvio → gol → sostituzione per infortunio → gol del sostituto → portiere/Uomo Partita → fine partita → revisione → salvataggio definitivo — verificato che la partita salvata contenga correttamente squadre (sostituto incluso), risultato, sostituzioni, cronaca eventi completa, portiere e Uomo Partita, e che il record di lavoro Live venga ripulito. Testato separatamente il recupero da crash durante la fase di revisione. Verificato visivamente con screenshot il pulsante sostituzioni nella vista Live e la transizione alla schermata di revisione con i dati già correttamente popolati.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.889→v1.890).

---

## App v1.889 — 2026-08-20 — Modalità Live: fix contrasto, silhouette, e "torna alla partita"

Alby ha confermato che la Fase 2 funziona e segnalato tre cose: il simbolo "+" a fianco dei giocatori poco visibile, la silhouette di default mancante quando manca la foto, e una domanda architetturale importante — come si rientra nella partita dopo essere usciti a fare altro nell'app?

### 1-2. Contrasto "+" e silhouette mancante — corretti

Il "+" testuale (grigio chiaro) era poco visibile e non in linea con lo stile dell'app — sostituito con un pulsante circolare pieno, stesso lime scuro-su-chiaro già usato con successo per il FAB "Aggiungi Giocatore" (v1.883). La silhouette di default (per giocatori senza foto) era un semplice div vuoto invece dell'immagine `SILHOUETTE` già usata correttamente in tutti gli altri punti dell'app — corretto per coerenza.

### 3. "Come si rientra nella partita?" — domanda architetturale importante

**Buona notizia verificata subito**: la barra di navigazione inferiore non era mai stata nascosta durante la vista Live — si può già navigare liberamente (Stats, Partite, ecc.) e la partita continua a girare in sottofondo, dato che il timer usa timestamp assoluti, non legati a quale schermata è visibile. Mancava però un modo per **tornarci**.

**Aggiunto**: un indicatore globale stile "mini player" (🔴 timer · punteggio · "Torna alla partita →"), visibile su qualsiasi schermata mentre una partita Live è in corso, posizionato sopra la barra di navigazione.

**Rischio architetturale trovato e risolto durante lo sviluppo**: le variabili di squadra/statistiche usate dal Live (`teamA`, `teamB`, `playerStats`, `matchGoalA/B`) sono deliberatamente le stesse condivise da TUTTE le altre modalità di inserimento partita (per poter riusare `saveMatch()` in Fase 3). Questo significa che se, mentre si è usciti dal Live per fare altro, si apre un'ALTRA partita in modifica altrove nell'app, quelle variabili condivise verrebbero sovrascritte con dati di tutt'altro — corrompendo silenziosamente lo stato della partita Live in corso. Risolto: il rientro nella partita ora **ricostruisce sempre tutto da capo** leggendo da IndexedDB (stessa logica già scritta per il recupero da crash, estratta in una funzione riusabile), mai fidandosi di quello che è rimasto nelle variabili condivise durante la navigazione.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2369/2369). Testato con Puppeteer lo scenario esatto del rischio trovato: partita avviata, uscita verso un'altra schermata, **corruzione deliberata** delle variabili condivise (squadra sostituita con dati finti, punteggio a 999, statistiche giocatore cancellate) per simulare l'apertura di un'altra partita altrove nell'app — il rientro tramite il nuovo indicatore ricostruisce comunque tutto correttamente (punteggio, squadre, gol) ignorando la corruzione. Verificato visivamente con screenshot: silhouette e "+" corretti nella riga giocatore, indicatore "torna alla partita" visibile e ben leggibile da un'altra schermata (testato dalla vista Statistiche).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.888→v1.889).

---

## App v1.888 — 2026-08-20 — Modalità Live: etichetta Beta + Fase 2 (Portiere, Uomo Partita, voto dinamico)

Alby ha confermato che la Fase 1 funziona e chiesto due cose: un'etichetta ben visibile per far capire che la modalità Live è ancora in fase di rilascio, e di procedere con il resto (Fase 2).

### Etichetta "🚧 BETA"

Aggiunta accanto al titolo "Live" nella schermata di scelta modalità, con una riga aggiuntiva nella descrizione che ricorda esplicitamente che i dati non finiscono ancora nelle statistiche del gruppo.

### Fase 2: Portiere Dichiarato, Uomo Partita, voto dinamico

Tutti e tre **modificabili in qualsiasi momento durante la partita** (non solo alla fine, a differenza delle altre modalità dove sono fissati una volta per tutte). Riusano deliberatamente gli stessi meccanismi già usati da "Tutti Insieme" (`matchPortiereDichiarato`, `setUomoPartita`/`computedUomoPartita`) — nessuna nuova struttura dati per questi due. Il voto dinamico è nuovo: ogni giocatore ha uno stepper ±0.5 (limiti 1-10) nella propria riga, con tap-target separato dal tocco che apre il selettore eventi.

### Due bug critici trovati e corretti durante la verifica

**1. Voto/Portiere/Uomo Partita non sopravvivevano al recupero da crash.** Testando esplicitamente questo scenario (esattamente il requisito di Alby: "salvataggio continuo... per evitare la perdita dei dati in caso di crash"), il test falliva: dopo un crash simulato e la ripresa, questi tre dati tornavano ai valori di default invece di essere ripristinati. Causa: la funzione di salvataggio copiava lo stato con uno spread superficiale, che copia un oggetto annidato (`voti`) per **riferimento** invece che per valore — Vue avvolge automaticamente quell'oggetto in un Proxy reattivo quando viene assegnato a un genitore reattivo, e Dexie fallisce silenziosamente nel salvarlo su IndexedDB (nessun errore visibile, il dato semplicemente non viene scritto). Stesso identico tipo di bug già incontrato altrove in questa sessione. Corretto spacchettando esplicitamente anche `voti`, non solo `eventi`. Verificato con un test diretto: chiamare `db.put()` con un oggetto pulito (`JSON.parse(JSON.stringify(...))`) funzionava correttamente, confermando che il problema era specificamente nello spread superficiale.

**2. Schermo nero nella nuova interfaccia.** Una funzione di sincronizzazione richiamata direttamente nel template iniziava con underscore (`_liveSyncExtraState`) — stesso identico bug già risolto altrove in questa sessione per un motivo diverso (Vue non risolve correttamente nomi con underscore iniziale chiamati da un'espressione di template). Diagnosticato intercettando gli handler di errore interni di Vue per ottenere lo stack trace completo. Rinominata senza underscore.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2369/2369). Testato a fondo con Puppeteer: voto dinamico (incremento/decremento/limiti 1-10), portiere e Uomo Partita modificabili, e soprattutto il **recupero da crash completo** — partita avviata, voto/portiere/Uomo Partita impostati, azzeramento totale dello stato in memoria (simulando un crash vero), poi ripresa con tutti e tre i dati correttamente ripristinati (verificato sia leggendo direttamente da IndexedDB sia dopo la ripresa in memoria). Verificato visivamente con screenshot l'intera schermata Live con Fase 2 completa.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.887→v1.888).

---

## App v1.887 — 2026-08-20 — Modalità Live: Tempo Unico

Alby ha provato la Fase 1 della modalità Live (v1.886, funzionante) e segnalato un limite reale: non tutte le partite amatoriali hanno un vero primo e secondo tempo con intervallo — spesso si gioca un tempo unico continuo, specialmente per partite corte o informali.

### Fix

Aggiunta una scelta esplicita all'avvio, prima che parta il cronometro: **"Tempo Unico"** o **"Due Tempi"** (due bottoni, nessun default silenzioso — stesso principio già in uso per il Portiere Dichiarato: una scelta va sempre fatta attivamente). Con "Tempo Unico":
- Il cronometro conta in su senza mai passare per un intervallo
- Il bottone "Fine Tempo" diventa direttamente "Fine Partita"
- L'intestazione mostra "IN CORSO" invece di "1° TEMPO" / "2° TEMPO"
- Il minuto degli eventi continua a calcolarsi correttamente (nessuna modifica necessaria lì: `currentHalf` resta semplicemente sempre `1` per tutta la partita, che è esattamente il calcolo già usato per il primo tempo in modalità Due Tempi)

Con "Due Tempi" il comportamento resta **identico** a prima (nessuna regressione) — intervallo tra i due tempi, bottone "Inizia 2° Tempo".

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2360/2360). Testato con Puppeteer entrambi i flussi end-to-end: Tempo Unico (mai passa per lo stato "halftime", `currentHalf` resta 1, minuto calcolato correttamente, va direttamente al riepilogo finale) e Due Tempi (passa correttamente per l'intervallo, poi il secondo tempo, poi la fine — verificato che nulla sia cambiato rispetto alla v1.886). Verificato anche visivamente con screenshot: la scelta iniziale, l'intestazione "PRONTO" prima di scegliere (corretta una piccola incongruenza trovata subito: mostrava "1° TEMPO" anche prima della scelta), e "IN CORSO" con bottone "Fine Partita" diretto una volta scelto Tempo Unico. Confermato che il recupero da crash preserva correttamente la modalità scelta (l'intero record viene ripristinato, incluso il nuovo campo).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.886→v1.887).

---

## App v1.886 — 2026-08-20 — Modalità "Live" (Fase 1 di 3)

Nuova funzionalità grossa, progettata insieme ad Alby in due passaggi di discussione prima di scrivere codice (name, architettura a un solo dispositivo, timer a cronometro, cambi solo per infortunio, riuso del voto dinamico dall'admin, salvataggio anti-crash) prima di procedere. Prima fase di tre concordate.

### Cosa fa questa fase

Quarta opzione ("🔴 Live") accanto a Uno alla Volta/Tutti Insieme/Vota con gli amici, nella stessa schermata di scelta modalità dopo "⚽ Gioca questa":

- **Timer a cronometro** (conta in su, non un countdown) — avvio, pausa, ripristino, gestione due tempi separati con intervallo
- **Registrazione eventi** per ogni giocatore al tocco: Gol, Assist, Autogol, Rigore Segnato, Rigore Sbagliato, Rigore Parato — con minuto di partita calcolato automaticamente (nel secondo tempo continua a contare dalla fine del primo, es. 47', come nel calcio vero)
- **Timeline eventi** con possibilità di annullare un singolo evento per correggere un errore inserito dal vivo
- **Salvataggio automatico continuo** — dopo ogni azione più un giro periodico di sicurezza ogni 20 secondi mentre il timer è in corso, su IndexedDB (nessuna connessione richiesta)
- **Recupero da crash**: se l'app si chiude/crasha/il telefono si scarica a metà partita, alla riapertura un modal propone di riprendere esattamente da dove ci si era fermati — timer compreso, calcolato sul tempo reale trascorso (non resta congelato a quando si era interrotto)

### Scelte di design concordate con Alby

- Un solo dispositivo (l'admin dal campo) — niente sincronizzazione multi-dispositivo in tempo reale, troppo rischiosa da gestire bene senza un vero gruppo che gioca dal vivo per testarla
- Cronometro libero, non un countdown con durata fissa — il calcetto amatoriale raramente rispetta tempi fissi
- Cambi durante la partita solo per infortunio (Fase 3) — non cambi tattici liberi
- Il voto durante il Live è quello dell'admin che segue la partita dal vivo, non il sistema multi-utente "Vota con gli amici" (Fase 2)

### Decisione architetturale chiave

La modalità Live **riusa deliberatamente** le stesse strutture reattive già usate da "Tutti Insieme" (`teamA`/`teamB`/`playerStats`/`matchGoalA`/`matchGoalB`) — ogni evento live le aggiorna esattamente come farebbero i pulsanti +/- di quella modalità. Questo significa che il salvataggio finale (Fase 3) potrà riusare `saveMatch()` così com'è, senza doverlo riscrivere. L'elenco eventi con orario (`liveMatchState.eventi`) è un'aggiunta sopra quella base — serve per la timeline, l'undo, e il futuro minutaggio (altro punto del backlog), senza toccare come funziona il resto dell'app.

Il timer usa **timestamp assoluti** (non un contatore incrementale) — cruciale per il recupero da crash: se il telefono si blocca mentre il cronometro sta girando, alla ripresa riflette correttamente il tempo reale trascorso, incluso il tempo dell'interruzione, esattamente come farebbe un arbitro con un vero cronometro.

### Bug trovati e corretti durante la verifica visiva

- `v-for="pid in team.value"` — Vue spacchetta automaticamente i ref referenziati per nome dentro le espressioni del template, quindi `{A: teamA, B: teamB}` diventava già `{A: [...array], B: [...array]}` prima ancora di entrare nel loop — `team` era già l'array, non un ref, quindi `.value` restituiva `undefined` e la lista giocatori appariva vuota. Corretto in `v-for="pid in team"`.
- Frammento di espressione JS finito per errore in un attributo `style` statico invece che nel binding `:style` corretto — ripulito.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2357/2357). Testato a fondo con Puppeteer: flusso completo avvio→timer→eventi→annullamento→cambio tempo (verificato che autogol conti per la squadra avversaria e rigore segnato conti anche come gol, coerente con le altre modalità); **scenario di crash reale** — partita avviata, timer in corsa, un gol registrato, azzeramento totale dello stato in memoria (simulando un crash vero), poi recupero e ripresa con tutti i dati intatti e cronometro correttamente calcolato sul tempo reale trascorso durante l'interruzione simulata. Verificato visivamente con screenshot ogni schermata (scelta modalità, schermata Live, controlli timer contestuali, selettore evento, riepilogo di fine Fase 1).

### Cosa manca ancora (fasi successive, già concordate)

- **Fase 2**: voto dinamico modificabile durante la partita, portiere dichiarato, Uomo Partita — tutti aggiustabili dal vivo
- **Fase 3**: cambi per infortunio, riepilogo finale modificabile, salvataggio definitivo in `matches` (per ora i dati Live restano solo nella loro schermata, non ancora nelle statistiche del gruppo — segnalato chiaramente nel riepilogo di fine Fase 1)

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.885→v1.886).

---

## App v1.885 — 2026-08-20 — Fix Card Tutorial: rilevamento a evento, non a stato

Alby ha corretto il fix di v1.884 dopo averlo riletto con attenzione: "il tutorial non va disattivato se c'è anche solo una partita, ma va disattivato ogni volta che all'utente si aggiunge una partita, indipendentemente se l'ha salvata lui o arriva da Firebase".

### Il problema del fix precedente

v1.884 usava un controllo **statico**: `if (groupMatches.value.length > 0 && tutorialEnabled.value) tutorialEnabled.value = false;`, eseguito ad ogni `loadGroupData()`. Bug concettuale: se un utente riattivava il tutorial a mano da Impostazioni mentre il gruppo aveva **già** partite giocate, la primissima chiamata successiva a `loadGroupData()` (che scatta molto spesso — anche solo cambiando schermata) lo avrebbe **ridisattivato immediatamente**, senza dare all'utente il tempo di vederlo. Un controllo di stato ("esistono partite?") non è la stessa cosa di un evento ("è appena arrivata una partita in più?").

### Fix

Sostituito con un rilevamento a **evento**: ogni dispositivo tiene un elenco locale (`localStorage`) dei `matchUUID` delle partite già "conosciute". Ad ogni caricamento dati, se il tutorial è attivo, si confronta l'elenco attuale con quello conosciuto — se c'è almeno una partita **mai vista prima su questo dispositivo**, quella è la "nuova partita aggiunta" che disattiva il tutorial. Se non ce ne sono di nuove (anche con partite già esistenti da prima), il tutorial resta acceso quanto l'utente lo lascia. L'elenco conosciuto si aggiorna sempre, anche a tutorial già disattivato, per mantenere il confronto accurato nel tempo.

Usato `matchUUID` (l'identificativo stabile tra dispositivi, mai l'id locale) per il confronto, coerente con la convenzione già in uso in tutto il resto del progetto.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2305/2305). Testato con Puppeteer lo scenario esatto descritto da Alby: gruppo con 3 partite già esistenti, tutorial riattivato a mano, poi **due** ricaricamenti successivi senza nuove partite — resta correttamente acceso in entrambi; solo quando arriva una quarta partita si disattiva. Riverificato anche lo scenario di Bruno (v1.884): prima partita mai vista su un dispositivo che non ha mai giocato/salvato nulla — si disattiva correttamente.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.884→v1.885).

---

## App v1.884 — 2026-08-20 — Fix cross-device: il tutorial si disattiva su tutto il gruppo, non solo su chi salva

Alby ha fatto un esempio concreto per verificare il fix di ieri (v1.883): se lui salva una partita e Bruno (stesso gruppo, connesso via Firebase) la riceve via sync senza averla salvata di persona, il tutorial si disattiva anche a Bruno?

### Risposta onesta: no, non con l'implementazione precedente

Il fix di v1.883 disattivava il tutorial **dentro `saveMatch()`** — quindi solo sul dispositivo che salva materialmente la partita. Bruno, ricevendo la partita solo via sync da Firebase, non passa mai da quella funzione: il suo tutorial sarebbe rimasto attivo finché non avesse salvato lui stesso una partita in prima persona. Stesso identico tipo di limite già trovato e corretto ieri per achievement/Identikit AI (v1.881) — un fix legato al *salvataggio* di un'azione, anziché allo *stato* dei dati, copre solo chi esegue l'azione, non chi la riceve via sync.

### Fix

Spostato il controllo da `saveMatch()` a `loadGroupData()` (chiamata su **qualsiasi** dispositivo ad ogni apertura dell'app o sincronizzazione, inclusa comunque alla fine dello stesso `saveMatch()`, quindi nessuna funzionalità persa): se esiste almeno una partita nel gruppo e il tutorial risulta ancora attivo, si disattiva — indipendentemente da chi l'abbia salvata o da come sia arrivata su quel dispositivo. Rimossa la logica ridondante rimasta dentro `saveMatch()`.

Verificato che questo nuovo controllo non entri in conflitto con il rilevatore di cambio stagione (v1.881/v1.882): il nuovo controllo gira per primo (subito dopo il caricamento partite) — se ci sono già partite disattiva subito il tutorial, e il rilevatore di stagione (che riattiva il tutorial solo se `partite === 0`) non lo sovrascrive per errore in nessun ordine di esecuzione.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2305/2305). Testato con Puppeteer lo scenario esatto di Bruno descritto da Alby (partita scritta direttamente nel DB locale, mai passando dalla funzione di salvataggio — esattamente come farebbe un sync reale da cloud): tutorial correttamente disattivato dopo il caricamento dati. Verificato anche il caso complementare: nessuna partita nel gruppo, il tutorial resta correttamente attivo.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.883→v1.884).

---

## App v1.883 — 2026-08-20 — Tutorial auto-disattivante, fix contrasto FAB, fix iOS (incluso un giro proattivo)

Quattro segnalazioni di Alby, più una domanda finale ("c'è altro che conosci o puoi verificare dal codice per iPhone?") che ha portato a un giro di verifica proattiva aggiuntivo.

### 1. Card Tutorial — proposta di Alby, implementata e confermata

Il tutorial si disattivava solo alla **primissima partita in assoluto** — se un utente lo riattivava a mano dopo aver già giocato, restava attivo per sempre. Alby ha proposto: dovrebbe disattivarsi da solo dopo un giorno, o alla partita successiva. Scelto "alla partita successiva" (più semplice e prevedibile di un timer a tempo). **Confermato con Alby**: si disattiva a chiunque salvi una partita, ma solo sul dispositivo su cui viene salvata — il flag vive in `localStorage`, non su Firebase, non è mai stato sincronizzato tra dispositivi.

### 2. Contrasto colore "+" — corretto e verificato con screenshot

Il "+" nel FAB "Aggiungi Giocatore" era quasi invisibile in tema scuro (bianco su lime chiaro). Corretto con lo stesso colore scuro già usato con successo sullo stesso sfondo altrove, più grassetto.

### 3-4. Barra di navigazione e carosello che si muovono su iPhone — tentativo di fix

Bug visivi confermati solo su iPhone, mai su Android. **Claude non ha accesso a un dispositivo iOS reale** — applicate le correzioni CSS standard e documentate per questa esatta classe di comportamento noto di Safari: `touch-action: pan-y` sul carosello (i listener touch sono `passive` per performance, e su iOS questo può far interpretare uno swipe orizzontale anche come scroll/rimbalzo verticale nativo), `overscroll-behavior-y` da `contain` a `none` su `html`/`body`, `transform: translateZ(0)` su barra di navigazione/superiore/FAB per forzare un livello di composizione GPU indipendente. **Da confermare da Alby su un vero iPhone.**

### Verifica proattiva aggiuntiva (su richiesta di Alby)

Chiesto se ci fosse altro di verificabile dal codice per iPhone — trovate e corrette altre due classi di problemi noti:

- **`100vh` residuo**: la schermata "Uno alla Volta" (inserimento partita step-by-step) usava ancora `100vh` invece di `100dvh` come il resto dell'app — stessa identica causa dei bug segnalati (su iOS, `100vh` include la barra degli indirizzi e "salta" quando compare/scompare). Corretto per coerenza.
- **Zoom automatico su iOS quando si tocca un campo**: su iOS Safari, toccare un `<input>`/`<select>` con carattere sotto i 16px fa zoomare automaticamente l'intera pagina — fastidio molto comune, spesso non riconosciuto come tale. Verificato che i campi standard dell'app (`.input-field`, `.select-field`) usano `0.95rem` (15.2px con le impostazioni di default, sotto soglia) — corretto con `max(16px, 0.95rem)` per restare sempre sopra la soglia senza perdere la scalabilità di "Font Grande". Trovati e corretti altri 8 campi con dimensione ancora più piccola e font-size fisso (non scalabile): email/password del login Firebase (0.82rem — proprio nel momento del login), 4 menu a tendina (rivali/affinità nel form giocatore, sostituzioni infortunio, selettore stagione in Zona Pericolo) e 2 select nella gestione rigori (0.8rem) — tutti portati a 16px fissi.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2305/2305); verificato con screenshot il fix contrasto FAB; verificata per ispezione diretta la logica del fix tutorial; scansione mirata dell'intero file per eventuali altri campi `<input>`/`<select>` sotto soglia rimasti, nessuno trovato. I fix specifici iPhone (punti 3-4 e il fix `touch-action`/`overscroll`) restano best-effort non testabili in questo ambiente — **da confermare da Alby sul dispositivo reale**; i fix `100vh`→`100dvh` e zoom-su-campo sono invece verificabili con certezza dal codice/CSS, non richiedono conferma sul dispositivo.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.882→v1.883).

---

## App v1.882 — 2026-08-20 — Fix tutorial bloccato attivo per sempre

Alby ha testato la v1.881 in locale su PC prima di pubblicarla (come fa sempre) e segnalato: gli Identikit AI erano finalmente corretti (confermando che il rilevatore cross-device funziona), ma il tutorial restava bloccato attivo — sia le card sia l'interruttore in Impostazioni — nonostante avesse già giocato una partita.

### Causa

Il rilevatore introdotto in v1.881 (`_syncLocalCachesToCurrentSeason`) riattivava **sempre** `tutorialEnabled` quando rilevava una nuova stagione mai vista da quel dispositivo — stesso comportamento di `doArchiveStagione`, dove è sicuro perché lì le partite sono appena state azzerate (sempre 0 in quel momento esatto). Ma il nuovo rilevatore può scattare **in un momento qualsiasi**, non necessariamente all'inizio della stagione — se scatta **dopo** che la prima partita della nuova stagione è già stata salvata su quel dispositivo (esattamente il caso di Alby: testando in locale, aveva presumibilmente già giocato/salvato quella partita con una build precedente, prima che questo rilevatore esistesse), il meccanismo "disattiva il tutorial al salvataggio della prima partita" **non ha più occasione di scattare** — controlla `groupMatches.value.length === 0`, condizione vera una sola volta, ormai già passata. Il tutorial restava quindi riattivato per sempre, senza alcun modo di disattivarsi da solo.

### Fix

Il rilevatore ora riattiva il tutorial **solo se** non è ancora stata giocata nessuna partita in quella stagione su quel dispositivo (`groupMatches.value.length === 0`, stessa identica condizione già usata dal meccanismo di disattivazione, per coerenza) — altrimenti lascia `tutorialEnabled` invariato.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2305/2305). Testato con Puppeteer entrambi i casi: rilevatore che scatta con 1 partita già salvata (tutorial correttamente NON riattivato, resta `false`) e rilevatore che scatta senza nessuna partita ancora giocata (tutorial correttamente riattivato, `true`, comportamento normale per un vero nuovo inizio).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.881→v1.882).

---

## App v1.881 — 2026-08-20 — Fix cross-device: dati della vecchia stagione su ogni dispositivo diverso da quello che archivia

Alby ha aggiornato l'app dopo il fix di ieri (v1.880) e segnalato che il problema persisteva — ma con un dettaglio decisivo: si verificava su **PC (Chrome)**, non su **Android**. Tre sintomi collegati: (1) l'Achievement screen mostrava ancora dati della vecchia stagione; (2) il flag "Card Tutorial" restava attivo e le card tutorial continuavano a comparire nonostante una partita già giocata; (3) Identikit AI ancora visibili nel carosello nonostante una sola partita nella nuova stagione.

### Causa reale

Il fix di ieri (v1.880) riordina la sequenza di pulizia **dentro `doArchiveStagione`** — la funzione che esegue materialmente l'archiviazione. Ma quella funzione gira **solo sul dispositivo che archivia**. Qualsiasi altro dispositivo (nell'esempio di Alby: il PC) riceve i risultati dell'archiviazione **via sync da Firebase** — giocatori azzerati, partite svuotate, tutto corretto — ma non passa **mai** dal codice di `doArchiveStagione`, quindi non azzera mai le sue cache locali **per-dispositivo**: registro achievement, Identikit AI, TrashTalk, Pronostico, Hall of Fame, flag tutorial. Nessuna di queste vive su Firebase (solo `localStorage`), quindi restano quelle della stagione precedente **per sempre**, su quel dispositivo, finché qualcosa non le tocca esplicitamente.

Questo spiega perfettamente la differenza Android/PC: presumibilmente Alby ha eseguito l'archiviazione (o comunque giocato/testato per primo) su Android, che quindi è passato dal codice corretto — mentre il PC ha solo ricevuto i dati puliti via sync, senza mai pulire le proprie cache locali.

### Fix

Nuova funzione `_syncLocalCachesToCurrentSeason`, che gira su **qualsiasi** dispositivo: confronta la data dell'ultima stagione archiviata (non il nome/testo della stagione, che potrebbe essere semplicemente rinominato senza una vera archiviazione — usata la data proprio per evitare falsi positivi) con un marcatore salvato in locale su quel dispositivo. Se non coincidono — prima volta che *questo* dispositivo vede *questa* archiviazione — ripulisce tutte le cache locali con lo stesso identico set già usato nel fix di ieri, poi aggiorna il marcatore.

Chiamata in due punti:
- Dentro `loadGroupData()` (chiamata su ogni apertura/cambio gruppo) — copre il caso più comune: un dispositivo che aveva **già** la stagione archiviata scaricata da prima, ma non aveva mai pulito le sue cache (esattamente la situazione in cui si trovava il PC di Alby in questo momento).
- Subito dopo un nuovo download di stagioni archiviate da Firebase (dentro `_pullArchivedSeasonsFromFirebase`) — copre il caso di un dispositivo che riceve l'archiviazione per la prima volta proprio in quel momento.

Il dispositivo che esegue l'archiviazione imposta subito lo stesso marcatore (con la data appena creata), così non attiva ridondantemente questo nuovo rilevatore al giro successivo — evita un effetto collaterale reale: senza questo, il tutorial sarebbe ricomparso anche lì dopo che l'admin lo aveva già chiuso giocando la prima partita.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2305/2305). Testato con Puppeteer lo scenario esatto di Alby: dispositivo con stagione archiviata già scaricata ma cache locali stantie (achievement/soprannomi vecchi, tutorial disattivato) — dopo `loadGroupData()`, tutto correttamente ripulito e marcatore impostato. Verificata anche la stabilità: dopo aver simulato l'utente che gioca la prima partita (tutorial disattivato di nuovo, legittimamente), un secondo caricamento **non** riattiva il tutorial per errore.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.880→v1.881).

---

## App v1.880 — 2026-08-20 — Fix ordine reset archiviazione (achievement + tutte le cache AI)

Alby ha giocato la prima partita della nuova stagione e segnalato due problemi collegati: (1) alcuni achievement di stagione (es. "10 presenze") risultavano già sbloccati subito dopo, come se i giocatori avessero già 10+ presenze quando in realtà ne avevano appena 1; (2) comparivano Identikit AI nel carosello home anche per giocatori che non avevano ancora giocato la prima partita della nuova stagione.

### Indagine

Verificato innanzitutto che i controlli achievement di stagione (es. `check:(p,m)=>(p.partiteTotali||0)>=10`) leggono correttamente il dato di stagione diretto del giocatore, non quello di carriera (nessuna fuga tra i due sistemi, che pure esistono entrambi nel catalogo achievement). Una simulazione diretta e isolata dell'intera sequenza di archiviazione non ha riprodotto il problema — ha però portato a esaminare con attenzione l'**ordine esatto** delle operazioni dentro `doArchiveStagione`.

### Causa reale trovata

`loadGroupData()` (chiamata per ricaricare i dati subito dopo l'archiviazione) contiene una logica di caricamento/aggiornamento della cache achievement che, se eseguita PRIMA che il registro venga esplicitamente svuotato, può ricaricare il registro della stagione appena chiusa da `localStorage` e ri-salvarlo — anche su Firebase, in modo "fire-and-forget" (senza `await`, quindi con tempistiche di rete non garantite). Nella sequenza originale, l'azzeramento esplicito del registro achievement avveniva **dopo** `loadGroupData()` e dopo `currentView.value = 'home'` (che rende già visibile la home) — lasciando una finestra in cui dati della vecchia stagione potevano essere letti, ri-mostrati o persino ri-scritti prima della pulizia.

**Lo stesso identico problema strutturale** è stato trovato anche per le altre cache AI azzerate durante l'archiviazione: Identikit AI (soprannomi), TrashTalk, Pronostico, Hall of Fame del mese corrente — tutte posizionate dopo `loadGroupData()` e dopo `currentView.value = 'home'`.

### Fix

Riordinata l'intera sequenza: registro achievement, Identikit AI, TrashTalk, Pronostico e Hall of Fame vengono ora tutti azzerati (locale + Firebase) **prima** di `loadGroupData()` e di `currentView.value = 'home'` — quando la home diventa visibile, tutte le cache sono già correttamente vuote. Il trigger finale del sistema hero (`_heroLaunched=false`, `_heroRawData=[]`, `nextTick(()=>_heroLaunch())`) resta all'ultimo posto, invariato, così ricostruisce il carosello solo dopo che tutto il resto è pulito.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2305/2305); verificato con un grep mirato che l'ordine relativo delle operazioni nel file sia esattamente quello atteso (tutti gli azzeramenti prima di `loadGroupData()`, `currentView='home'` e del trigger hero); test di integrità generale con Puppeteer senza errori JS.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.879→v1.880).

---

## App v1.879 — 2026-08-20 — Fix sistemico: classifiche troncate oltre 10-15 giocatori

Alby ha giocato la prima partita della nuova stagione (8 contro 8, 16 giocatori totali) e segnalato: la classifica Punti in Statistiche ne mostrava solo 15, non 16.

### Causa: bug sistemico, non isolato a "Punti"

Verificato che il computed `statsTopPoints` (che alimenta **direttamente** la lista completa mostrata nella tab "Classifica Punti") aveva un `.slice(0,15)` incorporato — un taglio fisso applicato PRIMA che la vista potesse mostrare tutti i giocatori qualificati. Controllando gli altri computed dello stesso tipo, il problema si è rivelato **sistemico**: `statsTopScorers` (Gol), `statsTopAssists` (Assist), `statsTopRatedClassifica` (Media Voto), `statsTopUomoPartita`, `statsTopAutogol`, `statsTopCleanSheets`, `statsTopAvgPoints` (Media Punti) avevano tutti lo stesso taglio a 10-12 incorporato, usato direttamente dalla vista "classifica completa" in ognuna delle rispettive tab.

"Punti" è stata la prima a manifestare il problema perché include **chiunque** abbia giocato almeno una partita (conteggio automatico), mentre le altre classifiche richiedono di aver segnato/servito assist/parato/vinto MVP — ci vuole più tempo prima che superino la soglia, ma con un gruppo di 27-28 persone il problema le avrebbe coinvolte tutte prima o poi nel corso della stagione.

### Verificato sicuro prima di correggere

Ogni utilizzo di questi computed è stato controllato: le card "leader" (i banner in home/hero) prendono sempre e solo l'elemento `[0]` (il primo classificato, mai influenzato dal taglio); il generatore di PNG condivisibile ha già un proprio `.slice(0,10)` esplicito e separato applicato più a valle (pensato apposta per restare un'immagine compatta da condividere) — nessuno dei due usi risente della rimozione del taglio a monte.

**Lasciato intenzionalmente invariato**: `statsTopRated` (diverso da `statsTopRatedClassifica`) — non alimenta nessuna classifica visibile, serve solo per hero card/export secondo una Regola d'Oro esistente (11).

### Fix

Rimosso il taglio incorporato da tutti i computed che alimentano una classifica completa visibile: `statsTopScorers`, `statsTopAssists`, `statsTopRatedClassifica`, `statsTopUomoPartita`, `statsTopAutogol`, `statsTopCleanSheets`, `statsTopPoints`, `statsTopAvgPoints`.

**Testato con Puppeteer**: scenario esatto di Alby (16 giocatori, tutti con 1 partita) — prima del fix 15/16 mostrati, dopo il fix 16/16 corretti. Ripetuto poi con un gruppo di 28 giocatori per tutte le classifiche contemporaneamente (Punti, Gol, Assist, Uomo Partita, Autogol tutte a 28/28) — l'unica classifica rimasta a 0 in quel test (Media Voto) è comportamento corretto e voluto, dato che ha una soglia dinamica separata (minimo 5 partite votate a testa, decisa con Alby il 17/7/2026), non correlata a questo bug.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2305/2305); 3 test end-to-end con Puppeteer (16 giocatori, 28 giocatori su tutte le classifiche, conferma indiretta che il taglio del PNG condivisibile resta indipendente e intatto).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.878→v1.879).

---

## App v1.878 + Inspector v1.16 — 2026-08-19 — Infortuni a cavallo tra stagioni

Dopo il fix v1.877 (priorità nome/stagione), Alby ha notato — con uno screenshot dei dati reali — che sia il suo infortunio sia quello di Maik comparivano solo nella stagione archiviata "Stagione 25/26", nonostante quello di Maik fosse ancora in corso oggi (quindi anche nella stagione attuale). Ha chiesto: un infortunio che attraversa il confine tra due stagioni dovrebbe comparire in **entrambe**.

### Design concordato

Un infortunio con intervallo [Dal, Al-o-oggi-se-in-corso] che si sovrappone temporalmente a più di una stagione ora compare in **tutte** quelle con cui si sovrappone, non solo in quella di inizio.

### Implementazione e bug trovato durante il test

Riscritto il raggruppamento (sia app sia Inspector) per calcolare, per ogni stagione, un intervallo di confini (data di archiviazione della stagione precedente, esclusa → data di archiviazione di questa stagione, inclusa; nessun limite superiore per quella corrente), e verificare la sovrapposizione con l'intervallo dell'infortunio.

**Bug trovato e corretto durante il test end-to-end**: al primo tentativo i due controlli di sovrapposizione erano scritti al contrario (confrontavo l'inizio dell'infortunio con l'inizio del bucket invece che con la sua fine, e viceversa) — risultato: **nessun** infortunio veniva mostrato in nessuna stagione. Individuato subito testando lo scenario reale di Alby con Puppeteer (elenco vuoto invece che popolato), corretto scambiando i due confronti.

### Corretto anche il calcolo "giorni di assenza" nel Riepilogo Stagione

Stesso ragionamento, bug collegato: il conteggio dei giorni di assenza per la stagione (mostrato nell'Annuario) escludeva **per intero** un infortunio iniziato prima dell'inizio della stagione, anche se continuato al suo interno per settimane. Ora il conteggio "taglia" (clip) l'intervallo dell'infortunio all'inizio della stagione, contando solo i giorni che ricadono realmente al suo interno.

### Verifica pre-consegna

`node --check` OK entrambi i file; bilanciamento `<div>` coerente (2305/2305). Testato con Puppeteer: scenario esatto di Alby (entrambi gli infortuni ora in entrambe le stagioni, dopo aver trovato e corretto il bug dei confronti invertiti); caso di controllo per verificare che infortuni SENZA sovrapposizione restino in una sola stagione (non falsi positivi); taglio corretto dei giorni di assenza per un infortunio simulato a cavallo del confine (10 giorni attesi su 20 totali, confermato); stessa verifica ripetuta in Inspector.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.877→v1.878); `firebase-inspector.html`, `inspector-version.json` (v1.15→v1.16).

---

## App v1.877 + Inspector v1.15 — 2026-08-19 — Fix priorità nome/stagione nella vista Infortuni

Alby ha risposto al punto 1 della segnalazione precedente con uno screenshot: la stagione archiviata si chiamava effettivamente **"Stagione 25/26"** (visibile come titolo della card in Archivio Stagioni), non "Stagione 1" come mostrato invece nella vista Infortuni.

### Causa esatta

Ogni stagione archiviata ha **due campi distinti**, verificati confrontando con l'etichetta "Stagione origine" già esistente in Inspector (Archivio Stagioni):
- **`nome`** — il nome che l'admin personalizza esplicitamente durante il wizard di archiviazione (es. "Stagione 25/26"), mostrato come titolo della card
- **`stagione`** — il valore del campo "Stagione" del gruppo **al momento** dell'archiviazione, un campo diverso che spesso resta al default generico "Stagione 1" se non lo si personalizza separatamente

Il codice della vista Infortuni (sia app sia Inspector) dava priorità sbagliata a `stagione` invece che a `nome` — l'esatto opposto della convenzione già corretta usata altrove nel codice (verificato: un punto preesistente, la formattazione dello storico presenze giocatore, usa già `nome||stagione`, la priorità giusta).

### Fix

Invertita la priorità in 3 punti, tutti con lo stesso identico bug:
1. `infortuniByStagione` nell'app (raggruppamento vista "Altro → Infortuni")
2. `renderInfortuni` in Inspector (stessa vista, lato Inspector)
3. **Trovato cercando altre occorrenze dello stesso pattern**: la card "🎉 Si riparte! Benvenuti nella nuova stagione" mostrata in home subito dopo l'archiviazione — anche questa citava il nome sbagliato della stagione appena conclusa

### Sulla domanda di Alby: che nome ha la nuova stagione?

La stagione **corrente** (non ancora archiviata) non ha un campo "nome" separato come quelle già archiviate — usa direttamente il campo "Stagione" del gruppo, impostato al valore scelto nel wizard di archiviazione al passo "nome della nuova stagione". Verificabile in Gestione Gruppo (app) o Dati → Gruppi (Inspector).

### Verifica pre-consegna

`node --check` OK entrambi i file; bilanciamento `<div>` coerente (2305/2305). Testato con Puppeteer lo scenario esatto di Alby (nome="Stagione 25/26", stagione="Stagione 1") — la vista ora mostra correttamente "Stagione 25/26"; verificata anche in isolamento la stringa corretta per la card di benvenuto.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.876→v1.877); `firebase-inspector.html`, `inspector-version.json` (v1.14→v1.15).

---

## App v1.876 — 2026-08-19 — Fix critico Infortuni + migrazione automatica

Alby ha testato la funzionalità Infortuni (v1.875) in produzione reale e segnalato 3 punti, allegando screenshot e il log completo della console del browser.

### 1. Schermo nero su "Altro → Infortuni" — bug critico, corretto

**Causa esatta** (confermata dal log allegato): `ReferenceError: _infortuniByStagione is not defined`, lanciato dalla funzione di render compilata di Vue. La funzione era correttamente definita ed esposta nel `return` di `setup()`, ma veniva chiamata **direttamente dal template** (`v-if`/`v-for`) — e i nomi che iniziano con underscore, in questo punto specifico della risoluzione dei binding di Vue a runtime, non vengono risolti correttamente (a differenza di quando la stessa funzione viene chiamata da altro codice JS, dove funziona normalmente). Diagnosticato con Puppeteer intercettando gli handler di errore interni di Vue per ottenere lo stack trace completo, dopo aver escluso (con un confronto diretto contro la vista Achievement, strutturalmente simile) che fosse un problema generale di naming.

**Fix**: rinominata `_infortuniByStagione` → `infortuniByStagione` (nessun underscore iniziale), coerente con tutte le altre funzioni già chiamate dai template in questo codebase. Aggiornati i 2 punti nel template, la dichiarazione, e l'esposizione nel `return`.

Gli altri due errori nel log allegato da Alby (`SW failed: Script URL's scheme is not 'http' or 'https'` e l'errore di sourcemap di jsPDF) sono innocui — limiti noti del protocollo `file://` (nessuna installazione, apertura diretta del file) e di un file `.map` per il devtools, non riguardano la funzionalità dell'app.

**Testato con Puppeteer**: click reale sul menu "Infortuni" (non solo chiamata diretta alla funzione) — prima del fix schermo vuoto con l'errore in console, dopo il fix la vista renderizza correttamente con i dati.

### 2. Badge "infortunato" invisibile e bloccato per sempre — bug di migrazione, corretto

Alby ha segnalato: un giocatore con un vecchio infortunio già segnato (dal sistema precedente a questa funzione) risultava ancora "infortunato" in giro per l'app, ma aprendo la modifica non c'era **nessun dato visibile** — né nel vecchio testo, né nel nuovo elenco.

**Causa**: quel giocatore aveva il vecchio campo `infortunio` (testo libero) ancora valorizzato, ma **nessuna voce** nel nuovo elenco `infortuni[]` (introdotto in v1.875). La nuova interfaccia del form mostra solo l'elenco — quindi appariva vuota — mentre il vecchio testo restava "invisibile" nel campo cache, continuando silenziosamente a far comparire il badge ovunque nell'app (liste, PNG, ecc.) senza che nessuno potesse più vederlo o correggerlo da nessuna parte dell'interfaccia.

**Confermato con Alby che la sua correzione manuale (rimettere una data e risalvare) fosse quella giusta** — lo era, ed è esattamente il comportamento che ora avviene in automatico.

**Fix**: migrazione automatica in due punti — proattiva (per **tutti** i giocatori del gruppo, ad ogni caricamento, non serve più aprirli in modifica per essere notata) e all'apertura della scheda in modifica (ridondante ma innocua, doppia sicurezza). Il vecchio testo viene convertito in una voce reale nell'elenco, con data "Dal" impostata a oggi come stima ragionevole (l'admin può correggerla se conosce la data reale) e "Al" vuoto (infortunio ancora considerato in corso, coerente con cosa rappresentava il vecchio campo).

**Testato con Puppeteer**: riprodotto esattamente lo scenario di Maik (vecchio campo valorizzato, elenco assente) sia via caricamento gruppo automatico sia via apertura diretta della scheda — in entrambi i casi la voce compare correttamente, sia in memoria sia persistita su IndexedDB.

### 3. Etichetta "Stagione 1" nella vista Infortuni — chiarimento, non un bug

Alby si chiedeva perché comparisse "Stagione 1" nonostante ci fosse già una stagione archiviata. **Non è un bug della funzione Infortuni**: è il nome reale che quella stagione aveva al momento dell'archiviazione — `"Stagione 1"` è il valore di default usato in tutto il codice quando il campo "Stagione" del gruppo non è mai stato personalizzato prima di archiviare. La vista mostra fedelmente quel nome, qualunque esso sia.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2305/2305); 4 test end-to-end con Puppeteer per i due bug corretti (schermo nero risolto, migrazione riprodotta e verificata in entrambi i punti di innesco).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.875→v1.876).

---

## App v1.875 + Inspector v1.14 — 2026-08-19 — Storico Infortuni con date

Alby ha chiesto di espandere la funzione "Infortunio" esistente (prima un semplice campo testo libero) con date "Dal"/"Al" selezionabili, storico persistente, e utilizzo da parte dell'AI per soprannomi e Riepilogo Stagione.

### Modello dati

Nuovo campo `infortuni[]` per giocatore — elenco di `{descrizione, dal, al}`, `al` opzionale (infortunio ancora in corso, confermato con Alby). Il vecchio campo `infortunio` (stringa) **resta**, ma diventa una **cache di sola visualizzazione**, ricalcolata automaticamente da `_hydrateInjuryStatus()` ad ogni caricamento gruppo confrontando le date con oggi — questo approccio (invece di riscrivere ogni punto dell'app che già legge `infortunio`: badge, PNG, card auguri) ha permesso di aggiungere la funzione senza toccare quei punti esistenti. Il badge "infortunato" sparisce da solo quando la data "Al" passa (confermato con Alby: automatico, non un'azione manuale), sia in memoria sia persistito su IndexedDB.

### App

- **Form giocatore**: il campo testo singolo diventa gestione a elenco — aggiungi infortunio (descrizione + date), elimina voci esistenti, validazione (Al non prima di Dal)
- **Scheda giocatore**: nuova sezione "Storico Infortuni" con tutte le voci passate, non solo quella attiva
- **Nuova vista "Altro → Infortuni"**: tutti gli infortuni del gruppo, divisi per stagione (un infortunio appartiene alla prima stagione archiviata la cui data di archiviazione è ≥ alla sua data "Dal", altrimenti alla stagione corrente)
- **AI Soprannomi**: nuovo campo opzionale `infortunio_attuale` nel prompt (sia generazione normale sia rigenerazione Annuario di una stagione già archiviata), con istruzione esplicita di usarlo con leggerezza
- **Riepilogo Stagione**: giorni di assenza per infortunio calcolati e mostrati nell'Annuario per ogni giocatore, e citati nel testo narrativo AI se qualcuno ne ha avuti (nuova istruzione per `commentoE`)

### Bug trovato e corretto durante lo sviluppo

Salvare un giocatore con un infortunio appena aggiunto dava `DataCloneError` — stesso tipo di bug già risolto altrove in precedenti sessioni (array reattivo di Vue passato a IndexedDB senza spacchettarlo), ma questa volta più insidioso: spacchettare solo l'array esterno (`[...array]`) non bastava, serviva spacchettare **anche ogni singolo oggetto al suo interno** (`.map(i=>({...i}))`), dato che Vue avvolge in un Proxy reattivo anche gli oggetti annidati. Corretto in tutti e 3 i punti di scrittura (aggiornamento giocatore esistente, fallback, nuovo giocatore).

### Verificato compatibile con dati esistenti (su richiesta esplicita di Alby)

- **Sync Firebase**: il campo fluisce automaticamente nel payload di upload (nessun filtro che esclude campi non conosciuti)
- **Backup JSON**: incluso automaticamente sia nell'export locale dell'app sia nel backup completo di Inspector (nessuna delle due funzioni fa un allowlist di campi specifici)
- **Stagioni già archiviate**: `statsZero` (l'azzeramento statistiche di fine stagione) è un update parziale che non tocca `infortuni` — resta intatto tra le stagioni come soprannome/foto/descrizione. I vecchi archivi precedenti a questa funzione (senza il campo) non causano errori, protetti da controlli `Array.isArray` in ogni punto nuovo del codice

### Inspector

- **Vista "Infortuni" in Dati** (non in Manutenzione — spostata dopo osservazione di Alby: è sola consultazione, nessuna azione di scrittura, coerente con Achievement/Archivio Stagioni/Riepiloghi Stagione che sono nella stessa sezione per lo stesso motivo), con badge di conteggio totale infortuni nella sidebar — stessa logica di raggruppamento per stagione dell'app
- **Badge "🏥 N in storico"** nella card giocatore (Tab Giocatori), distinto dall'indicatore "attualmente infortunato" già esistente

### Verifica pre-consegna

App: `node --check` OK; bilanciamento `<div>` coerente (2305/2305). Inspector: `node --check` OK. Test end-to-end con Puppeteer: aggiunta infortunio con salvataggio (dopo il fix del bug), idratazione automatica del badge (sia scaduto che ancora in corso, verificata sia in memoria sia su IndexedDB), raggruppamento per stagione con una vera stagione archiviata di mezzo, vista e badge in Inspector, posizionamento corretto della voce di menu in "Dati" con badge di conteggio.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.874→v1.875); `firebase-inspector.html`, `inspector-version.json` (v1.13→v1.14).

---

## Inspector v1.13 — 2026-08-19 — Generazione PIN Giocatori (singola e massiva)

Alby ha segnalato come urgente la mancanza, in Inspector, di un modo per generare i PIN di voto dei giocatori — prima l'unico modo era aprire l'app e farlo uno alla volta dalla scheda di ogni giocatore, scomodo per preparare l'elenco a inizio stagione con 27-28 persone.

### Generazione singola

Nuovo bottone "🔑 Genera" / "🔄 Rigenera" direttamente nella card di ogni giocatore (vista Giocatori), accanto al badge di stato PIN già esistente. Stesso identico algoritmo dell'app (`generateVotePin`): PIN a 6 cifre casuali, hash SHA-256 (mai il PIN in chiaro su Firebase), stesso percorso `amicifc/votePins/{gKey}/{uid}`. Il PIN generato si vede una sola volta in un messaggio di conferma, esattamente come nell'app.

### Generazione massiva

Nuova sezione "🔑 PIN Giocatori" in Manutenzione, subito dopo "Votazioni":
- Elenco di tutti i giocatori, raggruppati per gruppo, con checkbox e stato PIN attuale
- Scorciatoia "☑️ Seleziona tutti senza PIN" per il caso d'uso più comune (inizio stagione)
- Un click genera i PIN per tutti i selezionati in sequenza, con gestione dei singoli fallimenti (mostra chi non è andato a buon fine senza bloccare gli altri)
- Al termine, un elenco finale **nome → PIN** con bottone "📋 Copia elenco" — pensato per essere incollato direttamente su WhatsApp e distribuito ai giocatori, dato che è l'unico momento in cui il PIN è visibile in chiaro

### Dettagli tecnici

Estratta la slugificazione del nome gruppo (`_slugGroupName`) come funzione globale condivisa — prima esisteva già una copia locale identica dentro `renderVotazioni`, ora promossa e riusata anche dalla generazione PIN, nessuna duplicazione. Aggiunto anche `_sha256Hex` come helper globale (prima assente in Inspector, solo nell'app).

**Testato con Puppeteer**: generazione singola e massiva end-to-end con mock delle scritture Firebase — verificato che il payload scritto contenga solo l'hash (64 caratteri esadecimali) e mai il PIN in chiaro, che `updatedBy` rifletta l'email dell'admin loggato, che non ci siano duplicati generando due volte di seguito, e che l'elenco finale mostri correttamente nome e PIN per ciascun giocatore selezionato. Verificato anche visivamente con screenshot prima/dopo la generazione massiva.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` del nuovo blocco verificato isolatamente (17/17).

### File toccati

`firebase-inspector.html`, `inspector-version.json` (v1.12→v1.13).

---

## v1.874 — 2026-08-18 — Documentazione aggiornata (Manuale in-app + file esterni)

Alby ha chiesto di aggiornare tutta la documentazione, rimasta indietro rispetto a settimane di sviluppo.

### Manuale del Campetto (in-app)

Aggiunti i capitoli mancanti da giorni nonostante le funzioni fossero già consegnate e in produzione (violazione della Regola d'Oro 49, che impone l'aggiornamento del manuale come parte della stessa consegna):

- **Portiere Dichiarato** — completamente assente, nonostante sia una funzione multi-fase consegnata giorni fa (Clean Sheet accurato, OVR pesato per chi gioca sia in porta sia fuori ruolo)
- **Achievement e Albo d'Oro** — mai spiegato come concetto nel manuale, pur esistendo una vista dedicata raggiungibile da "Altro"
- **Uomo Partita votato dai partecipanti** — aggiunto come sotto-voce della sezione "Vota con gli amici" già esistente

**Bug trovato e corretto durante l'editing**: un errore di battitura in una modifica intermedia aveva fatto perdere il titolo e il contenitore della sezione "Riepilogo Stagione" (rimaneva solo il corpo del testo, senza intestazione né bordo). Trovato subito dal controllo di bilanciamento `<div>` (2277 aperti contro 2278 chiusi) prima ancora di testare visivamente — corretto e riverificato bilanciato (2278/2278).

**Verificato con Puppeteer**: tutte e tre le nuove sezioni compaiono correttamente nel manuale renderizzato (il primo controllo case-sensitive aveva dato falsi negativi sui titoli per via del `text-transform:uppercase` via CSS — non un bug, solo un dettaglio del test).

### MANUALE-AMICI-FC.md (file esterno del progetto)

Riscrittura sostanziale — il file più aggiornato risaliva in gran parte all'1-6/8/2026, con "Pagelle Multi-Utente" ancora etichettata **"in costruzione, non ancora attiva"** quando in realtà è una funzionalità completa e matura da fine luglio. Aggiornato:
- Pagelle Multi-Utente ora descritta come funzionalità completa, incluso il voto Uomo Partita dai partecipanti
- Nuovi capitoli: Portiere Dichiarato, Achievement/Albo d'Oro, onboarding a wizard
- Sezione Backup e Sync aggiornata con la copertura completa del backup Inspector (PIN, votazioni, Riepiloghi Stagione) e il pull automatico delle Stagioni Archiviate/Riepiloghi su un dispositivo nuovo
- Nota sul rigore segnato che ora conta automaticamente come gol
- Rimossa l'intera sezione "stato di avanzamento" delle Pagelle Multi-Utente (non più pertinente, funzione completa da tempo), sostituita con una sezione tecnica concisa

### README.md (GitHub)

Riscrittura completa — il file precedente descriveva una versione molto più vecchia dell'app: nessun riferimento a Firebase, provider AI elencati come "Claude/Gemini/ChatGPT" (mai stati quelli reali: Gemini/Groq/OpenRouter/ChatGPT), versione dichiarata "1.0.0 – Maggio 2026", struttura file con `index.html` invece di `amici-fc.html`. Aggiornato con tutte le funzioni principali attuali (sync Firebase, Pagelle Multi-Utente, Achievement, Riepilogo Stagione, Portiere Dichiarato), provider AI corretti, struttura file reale, palette colori aggiornata (arancione per Squadra B).

### Verifica pre-consegna

App: `node --check` OK; bilanciamento `<div>` coerente (2278/2278, dopo la correzione del bug trovato); test end-to-end con Puppeteer sul manuale renderizzato. File esterni: verifica di integrità del markdown generato (nessun problema di encoding).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.873→v1.874); `MANUALE-AMICI-FC.md`, `README.md`.

---

## v1.873 — 2026-08-18 — Fix hero card mancanti dopo onboarding con Firebase

Alby ha testato il nuovo onboarding wizard (v1.872) connettendosi a un gruppo esistente tramite link Firebase, e ha segnalato due problemi collegati.

### 1. Home bloccata sulla sola card di benvenuto — bug reale, corretto

**Causa**: la schermata "Unisciti a un gruppo esistente" usa `syncFromCloudAndGo`, una funzione di sync "una tantum" separata dal ciclo periodico normale dell'app. Il sistema delle hero card (`_heroLaunch()`) viene normalmente avviato in due punti: `selectGroup()`, ma **solo per i gruppi senza Firebase** (per quelli con Firebase l'avvio è delegato al ciclo di sync periodico), oppure dal ciclo di sync periodico stesso una volta che gira. `syncFromCloudAndGo` non fa girare nessuno dei due, quindi per un gruppo con Firebase configurato durante l'onboarding, `_heroLaunch()` non veniva mai chiamato — la home restava con le hero card al loro valore di partenza (solo la card di benvenuto).

**Fix**: aggiunta la chiamata mancante alla fine di `syncFromCloudAndGo`, con lo stesso reset (`_heroLaunched = false`, `_heroRawData.value = []`) già usato altrove per garantire dati freschi.

### 2. Card "nuova stagione" mancante per un gruppo con stagioni già archiviate — bug reale, corretto

**Causa**: `syncFromCloudAndGo` importava solo `groups`/`players`/`matches` dal payload Firebase — mai `archivedSeasons`. Un gruppo con almeno una stagione già archiviata restava quindi con `currentGroupArchivedSeasons` vuoto subito dopo l'onboarding, e la card "🎉 Si riparte! Benvenuti nella nuova stagione" (che dipende da quel dato) non poteva mai comparire finché non arrivava il primo sync periodico normale, minuti dopo.

**Fix**: aggiunta la chiamata al meccanismo di download già esistente (`_pullArchivedSeasonsFromFirebase`, lo stesso usato dal ciclo di sync periodico) prima di avviare le hero card, seguita da un `loadGroupData()` esplicito — necessario perché `currentGroupArchivedSeasons` è un semplice `ref`, non un computed reattivo su IndexedDB, quindi non si aggiorna da solo dopo una scrittura diretta sul database.

**Testato con Puppeteer** end-to-end, simulando lo scenario esatto di Alby (gruppo Firebase con 0 partite nella stagione corrente + 1 stagione archiviata sul cloud, con mock di tutte le chiamate Firebase coinvolte): prima del fix, 1 sola card; dopo il fix, 16 card totali incluse tutte le tutorial slide e la card "nuova stagione" al secondo posto, subito dopo il benvenuto.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2261/2261); test end-to-end completo con Puppeteer.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.872→v1.873).

---

## v1.872 — 2026-08-18 — Onboarding ridisegnato in stile wizard

Alby ha chiesto di rivedere l'onboarding iniziale (11 punti specifici) e cosa ne pensassi in generale. Prima di implementare, discusso l'approccio: l'onboarding era una singola pagina lunga che si "srotolava" progressivamente man mano che si compivano le scelte (installazione → tema → punto di partenza tutti sulla stessa schermata, gestiti da due variabili di stato separate e intrecciate `installStep`+`onboardingStep`). Proposto e concordato: trasformarlo in un vero wizard a schermate distinte, con un'unica variabile di navigazione (`onboardingScreen`), aggiungendo un indicatore di progresso a puntini (stesso pattern `step-dot` già usato in "Registra Partita").

### Le 11 richieste, tutte implementate

1. **Tema scuro di default** nell'onboarding — impostato automaticamente ai due punti in cui l'app reindirizza a onboarding (nessun gruppo presente). Corretto anche un bug introdotto durante l'implementazione: il tema veniva impostato solo nel valore reattivo ma non applicato subito al DOM (l'attributo `data-theme` viene normalmente applicato una sola volta all'avvio, prima di questo nuovo reset) — risolto usando `setTheme(true)` invece di un'assegnazione diretta.
2. **Box info iniziale aggiornato** con le funzioni chiave attuali (formazioni con AI, Vota con gli amici con PIN e Uomo Partita, Riepilogo Stagione con Annuario, soprannomi e card AI per WhatsApp) + bottone "Avanti →" per passare alla schermata di installazione, invece di scorrere tutto sulla stessa pagina.
3. **4 box di installazione** ridisegnati: stessa dimensione, impilati verticalmente, ciascuno con un bordo colorato a sinistra diverso per dispositivo (verde Android, argento iPhone, blu PC). "Ce l'ho già installata" reso visivamente diverso (bordo tratteggiato, colore giallo/oro) per segnalare che è un'azione diversa (salta l'installazione) e non un quarto dispositivo — esattamente come chiarito da Alby.
4. **Testo "Prima di tutto..."** racchiuso in una card dedicata con titolo più grande, con i 4 box di installazione al suo interno.
5. **Nuova schermata dedicata per il tema**, aperta dopo "Ce l'ho già installata" o al termine delle istruzioni di installazione — Dark mostrato per primo (ora il default) con testi descrittivi simpatici per entrambi i temi ("Dark: per chi gioca il giovedì sera e non vuole accecarsi controllando il telefono a bordocampo" / "Light: per chi le pagelle le controlla anche col sole in faccia, o di nascosto in ufficio").
6. **Bottone "Avanti →"** (stesso testo già usato altrove nell'app, es. registrazione partita) per passare dalla schermata tema a "Da dove vuoi partire?".
7. **Schermata "Da dove vuoi partire?"** con bordi colorati diversi per opzione (verde Nuovo gruppo, blu Gruppo esistente, viola Importa JSON) — la selezione stessa fa da avanzamento (tap = apre la schermata dedicata), non serve un passo di conferma separato per una scelta che è già di per sé un bivio.
8. **Tasto Indietro** presente su ogni schermata del wizard, con target esplicito alla schermata precedente logica.
9. **"Crea un nuovo gruppo"** ora apre una schermata dedicata (stessa identica funzionalità di prima, solo isolata dal resto).
10. **"Unisciti a un gruppo esistente"** ora apre una schermata dedicata (stessa identica funzionalità di prima).
11. **"Importa un backup JSON"** — spiegazione ampliata per chiarire la differenza rispetto a "Unisciti a un gruppo esistente": non serve il link Firebase di nessuno, basta un file di backup già in tuo possesso (proprio o ricevuto da un amico).

### Aggiunte proposte da Claude e concordate con Alby

- **Indicatore di progresso** (5 puntini in alto, riusa lo stesso stile già presente in altre parti dell'app) — sempre visibile, mostra a che punto del percorso ci si trova.
- **Stato di navigazione unificato**: le due variabili separate `installStep`/`onboardingStep` sono state sostituite da un'unica `onboardingScreen`, più semplice da gestire con Indietro/Avanti su un vero wizard, meno casi limite di sincronizzazione tra i due stati precedenti.

### Cosa NON è cambiato

Nessuna modifica alla logica sottostante: creazione gruppo, connessione Firebase con login, import JSON — tutte le funzioni esistenti sono rimaste identiche, solo racchiuse in schermate dedicate con la nuova navigazione attorno.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2261/2261, verificato anche il nuovo blocco isolato prima dell'inserimento: 149/149). Test end-to-end con Puppeteer sull'intero flusso (numerazione progressiva dei passi 1→5 corretta ad ogni schermata, tema scuro applicato di default, Dark mostrato prima di Light, tutte le schermate raggiungibili e con i testi attesi) + 6 screenshot di verifica visiva per le schermate principali e le sotto-schermate di installazione/connessione.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.871→v1.872).

---

## App v1.871 + Inspector v1.12 — 2026-08-18 — Il Riepilogo Stagione sopravvive sempre a un ripristino

Alby ha fatto una domanda diretta dopo il fix del giorno: "nel caso di ripristino del backup prima di un riepilogo, il riepilogo della stagione sarebbe cancellato anche localmente?" — la domanda ha fatto emergere **due bug reali distinti**, uno nell'app e uno più serio nell'Inspector.

### 1. App — ripristino locale cancellava il Riepilogo con un backup vecchio, bug reale confermato

La funzione di ripristino locale (Impostazioni → Ripristina Backup) cancella **sempre** l'intera tabella `seasonSummaries` locale del gruppo come primo passo, prima di reimportare quello che il backup contiene. Un backup preso PRIMA che il Riepilogo esistesse (o comunque privo di quella sezione) non ha nulla da rimettere al suo posto — il Riepilogo sparisce localmente, senza alcuna sostituzione.

**Fix**: se il backup non contiene alcun Riepilogo, l'app ora tenta subito di riscaricarlo da Firebase (che il ripristino locale non tocca mai, resta la fonte di verità intatta) usando il meccanismo di sync-down appena costruito in v1.870 — invece di lasciare il vuoto fino al prossimo giro di sync naturale.

### 2. Inspector — backup/ripristino non gestiva MAI il Riepilogo Stagione, bug più serio

Indagando la domanda di Alby è emerso un problema più grave: **il backup e il ripristino dell'Inspector non includevano mai `seasonSummary`**, a differenza di `votePins`/`votes` (protetti in una sessione precedente lo stesso giorno). Dato che il ripristino Inspector scrive con un **PUT completo** sull'intero nodo Firebase, qualsiasi ripristino — anche con un backup fatto oggi stesso — avrebbe cancellato `seasonSummary` **da Firebase per tutti i gruppi**, indipendentemente da quando il backup fosse stato preso. Molto più grave del caso locale: qui la fonte di verità stessa sarebbe stata compromessa, senza nulla da cui recuperare.

**Fix** (stesso identico pattern già applicato a votePins/votes):
- `doFullBackup`: include ora anche `seasonSummary`, letto direttamente da `DB` (già in memoria da un fetch completo, non serve una chiamata dedicata come per votePins).
- `doRestoreFromBackup`: legge lo stato attuale di `seasonSummary` su Firebase prima del PUT — usa quello del backup se presente, altrimenti preserva quello già su Firebase. Aggiunto anche al messaggio di conferma pre-ripristino.

**Testato con Puppeteer**: backup con dati finti conferma `seasonSummary` incluso con conteggio corretto nelle statistiche; ripristino con un backup vecchio (senza questa chiave) conferma che il Riepilogo già su Firebase resta intatto nel payload del PUT.

### Verifica pre-consegna

App: `node --check` OK; bilanciamento `<div>` coerente (2255/2255). Inspector: `node --check` OK; 2 test end-to-end con Puppeteer.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.870→v1.871); `firebase-inspector.html`, `inspector-version.json` (v1.11→v1.12).

---

## v1.870 — 2026-08-18 — Testi AI più lunghi + fix Riepilogo invisibile su altri dispositivi

Alby ha segnalato due problemi dopo la prima rigenerazione dei soprannomi Annuario (v1.869), allegando due log distinti.

### 1. Soprannomi rigenerati troppo corti — parametro regolato su richiesta di Alby

Il vincolo di lunghezza introdotto in v1.867 (confronto max 15 parole, motivazione max 30) è risultato troppo stretto secondo Alby. **Discusso e concordato**: raddoppiato a confronto max 30 parole, motivazione max 60 parole. Alzato anche il budget token della chiamata AI da 800 a 1400 — col testo più lungo richiesto, 800 token rischiavano di sforare più spesso in `MAX_TOKENS`, la stessa causa che in origine aveva prodotto l'incoerenza di lunghezza risolta in v1.867 (retry su un modello diverso, verboso in modo diverso).

### 2. Riepilogo Stagione invisibile su un dispositivo che non l'ha mai generato — bug reale, corretto

Alby ha usato un secondo dispositivo (mai autenticato su Firebase) e non ha trovato da nessuna parte il Riepilogo Stagione, nonostante fosse regolarmente presente su Firebase — confermato aprendo l'Inspector, che lo mostrava senza problemi.

**Causa**: esisteva già un meccanismo (`_pullArchivedSeasonsFromFirebase`) che scarica automaticamente su un dispositivo nuovo le Stagioni Archiviate mancanti da Firebase — ma **nessun meccanismo equivalente per il Riepilogo Stagione stesso**. La funzione che carica il Riepilogo corrente (`_reconcileCurrentSeasonSummary`) cerca sempre e solo una riga **già esistente in locale**: se il dispositivo non l'ha mai generato né scaricato, quella riga non esiste, la funzione ritorna `null` senza mai tentare un fetch da Firebase — e le voci di menu "Riepilogo Stagione"/"Riepiloghi Stagionali" (condizionate a quella stessa variabile) restano quindi nascoste per sempre su quel dispositivo, anche se il dato esiste legittimamente su Firebase.

**Fix**: nuova funzione `_pullSeasonSummariesFromFirebase`, che rispecchia esattamente la struttura già collaudata di `_pullArchivedSeasonsFromFirebase` — scansione shallow dei livelli, download solo dei Riepiloghi mancanti in locale, abbinamento al gruppo corretto tramite un nuovo campo `groupNome` (aggiunto ora ad ogni Riepilogo salvato, stesso principio già in uso per le Stagioni Archiviate dal 2026-07), con fallback per i Riepiloghi più vecchi che non hanno ancora questo campo. Agganciata allo stesso punto di avvio del pull esistente. Funziona anche **senza login**, esattamente come richiesto dallo scenario di Alby — le letture non richiedono un token se le regole di sicurezza Firebase lo permettono, mentre le scritture (non toccate da questa funzione) continuano a richiederlo.

**Testato con Puppeteer** in 4 scenari distinti, tutti con nessun token (scenario esatto di Alby): download riuscito partendo da zero righe locali; verifica che dopo il download `seasonSummarySnapshot` si popoli correttamente e sblocchi le voci di menu; nessun doppio download rieseguendo la funzione una seconda volta; nessuna contaminazione tra gruppi diversi sullo stesso URL Firebase (un Riepilogo con `groupNome` non corrispondente viene correttamente escluso).

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2255/2255); 4 test end-to-end con Puppeteer.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.869→v1.870).

---

## v1.869 — 2026-08-18 — Rigenera Soprannomi Annuario spostato in Zona Pericolo con selettore

Alby ha chiesto di spostare il bottone "Rigenera Soprannomi Annuario" (introdotto in v1.868 dentro la vista Riepilogo Stagione, disponibile solo per la stagione già aperta a schermo) in Impostazioni → Zona Pericolo, con un selettore per scegliere quale Riepilogo rigenerare tra tutti quelli del gruppo — più centralizzato e coerente con gli altri strumenti di manutenzione già presenti lì (es. "Cancella storico Riepiloghi").

### Cosa è cambiato

- **Rimosso** il bottone dall'intestazione della Sezione E (Annuario) nella vista Riepilogo Stagione.
- **Aggiunto** in Zona Pericolo → "Riepilogo Stagione (TEST)": un nuovo blocco con bottone "📂 Carica elenco Riepiloghi di questo gruppo", che al click popola una tendina con tutti i Riepiloghi salvati localmente per il gruppo attivo (corrente + storici), etichettati con nome stagione e numero di giocatori nell'Annuario. Selezionata una voce, il bottone "🔄 Rigenera Soprannomi Annuario" la rigenera — stessa funzione `retryAnnuarioNicknames` di v1.868, invariata, solo il modo di selezionare la stagione target è cambiato.
- Dopo la rigenerazione, l'elenco si ricarica automaticamente per riflettere i nuovi soprannomi, con un messaggio di conferma esplicito sotto il selettore.

**Testato con Puppeteer** end-to-end: caricamento elenco con 2 stagioni finte, rigenerazione mirata sulla più vecchia, verificato che i nuovi soprannomi compaiano SOLO su quella selezionata e l'altra stagione resti invariata. Verificato anche visivamente con screenshot che il blocco si integri correttamente nello stile esistente di Zona Pericolo.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2255/2255).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.868→v1.869).

---

## v1.868 — 2026-08-18 — Rigenera Soprannomi Annuario anche su stagioni già archiviate

Dopo il fix v1.867 (vincolo di lunghezza nel prompt soprannomi), Alby ha chiesto come rigenerare il Riepilogo della Stagione 25/26 appena archiviata, i cui soprannomi nell'Annuario erano già "congelati" con la vecchia lunghezza incoerente.

### Il problema

Il bottone esistente "🔄 Riprova testo AI" rigenera solo il **testo narrativo** del Riepilogo (introduzione, commenti di sezione, chiusura) — non tocca i **soprannomi dei giocatori**, che vengono fotografati dentro l'Annuario (Sezione E) al momento dell'archiviazione e restano bloccati così com'è per sempre, anche rigenerando i soprannomi globali dopo.

### La soluzione

Nuovo bottone **"🔄 Rigenera Soprannomi"** nell'intestazione della Sezione E (Annuario), disponibile sia sul Riepilogo della stagione corrente sia su una voce storica aperta da "Riepiloghi Stagionali".

**Sfida tecnica**: la generazione normale dei soprannomi (`_generateNicknames`) legge dati LIVE (`groupPlayers`/`groupMatches`) — ma per una stagione già archiviata quei dati non esistono più in quella forma (partite cancellate, statistiche azzerate per la nuova stagione). La nuova funzione `retryAnnuarioNicknames` usa invece le statistiche già congelate dentro `sezioneE` dello snapshot, arricchite — quando possibile — con i dati anagrafici del giocatore che l'archiviazione NON tocca (descrizione, numero maglia, squadra del cuore, piede): questi restano validi da `groupPlayers` per chi è ancora nel gruppo. Per i giocatori eliminati e non portati avanti, procede comunque senza quel bonus.

**Isolamento dalla stagione corrente**: la funzione scrive **solo** dentro la copia locale di `sezioneE` all'interno dello snapshot passato — mai nella cache globale `aiNicknames` (quella già in uso per la stagione corrente 26/27). Verificato esplicitamente con test: la cache globale resta bit-per-bit identica prima e dopo la chiamata.

**Nessuna duplicazione di prompt**: il testo del prompt (incluso il vincolo di lunghezza della v1.867) è stato estratto in una funzione condivisa `_buildNicknamePrompt`, usata sia dalla generazione normale sia da questa nuova funzione — un solo posto da mantenere.

**Testato con Puppeteer** end-to-end con risposta AI mockata: entrambi i giocatori del test (uno ancora presente nel gruppo, uno "eliminato" per simulare chi non è stato portato avanti nella nuova stagione) aggiornati correttamente con i nuovi soprannomi, cache globale invariata, record salvato correttamente su IndexedDB con `id`/`archivioId` giusti.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2253/2253); test end-to-end completo.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.867→v1.868).

---

## v1.867 — 2026-08-18 — Fix banner Leader Gol post-archiviazione + coerenza lunghezza Soprannomi AI

Alby ha archiviato la stagione live (25/26 → 26/27) e segnalato due problemi osservati subito dopo, allegando il log dell'app.

### 1. Banner "Leader" mostrava 0 gol subito dopo l'archiviazione — bug reale, corretto

Nella tab Statistiche → Gol, il banner grande in cima ("🥇 Leader") mostrava un giocatore con "0" gol, anche se nessuna partita era ancora stata giocata nella nuova stagione (tutti i giocatori a `goalTotali: 0` dopo il reset di fine stagione).

**Causa**: la configurazione del banner Leader per la tab `goal` prendeva semplicemente il primo della classifica marcatori (`statsTopScorers.value[0]`, non filtrata), senza controllare che avesse davvero almeno un gol — a differenza delle tab Assist e Autogol, che già avevano questo controllo (`(t?.assistTotali||0)>0`).

**Verificato che nessun'altra tab avesse lo stesso problema**: Punti, Media Punti, Overall, Media Voto e Uomo Partita usano tutte classifiche già filtrate a monte (verificato leggendo `statsTopPoints`, `statsTopAvgPoints`, `statsTopOverall`, `statsTopRatedClassifica`, `statsTopUomoPartita`) — solo Gol era scoperto.

**Fix**: stesso pattern già usato per Assist/Autogol — il banner Leader ora resta nascosto (null) finché nessuno ha segnato davvero.

**Riprodotto e verificato** con Puppeteer: scenario con 2 giocatori a 0 partite/0 gol (esattamente lo stato subito dopo l'archiviazione) — prima del fix il banner "🥇 Leader" con "0" compariva, dopo il fix resta nascosto e si vede solo la card "Classifica Marcatori" (vuota, corretta).

### 2. Soprannomi AI generati con lunghezza incoerente — causa reale identificata nel log, non un bug di codice

Alby ha notato che alcuni soprannomi nel Riepilogo Stagione (Alby, Dani, Ale, Ruud, Manuel, Brunello di Montalcino, De Ligt) risultavano molto più corti di altri (Diego, Director, Elton, Franceschino, Nino, Salva, Ste, Matteo).

**Causa identificata leggendo il log allegato**: durante la generazione, `gemini-3.6-flash` era temporaneamente sovraccarico (errore 503) per due dei quattro batch di giocatori — l'app è passata automaticamente a `gemini-2.5-flash` per quei batch, come da comportamento previsto (catena di fallback tra modelli). Il problema: il prompt non imponeva alcun limite di lunghezza per i campi "confronto" e "motivazione", quindi ogni modello scriveva quanto gli veniva naturale — `gemini-3.6-flash` è risultato più conciso (completava entro 800 token, `finishReason: STOP`), mentre `gemini-2.5-flash` ha avuto bisogno di più token per lo stesso compito (sforato a 800, `MAX_TOKENS`, riuscito solo dopo il retry automatico a 1600) — segno di uno stile naturalmente più prolisso per questi campi. Nessun testo troncato o mancante in nessuno dei due casi: entrambi i modelli hanno completato correttamente tutti i campi richiesti, solo con lunghezze molto diverse.

**Discusso con Alby** prima di implementare: proposta di aggiungere un vincolo esplicito di lunghezza nel prompt, così il risultato resta coerente indipendentemente da quale modello risponde in quella sessione. Confermato.

**Fix**: aggiunta una sezione "LUNGHEZZA" al prompt — "confronto: UNA frase breve, massimo 15 parole" e "motivazione: 1-2 frasi, massimo 30 parole in totale". Un solo punto nel codice genera questo prompt (`_generateNicknames`, condiviso da generazione automatica, "Rigenera" e "Azzera e Rigenera" e dal controllo pre-Riepilogo Stagione) — nessun duplicato da tenere sincronizzato altrove.

**Verificato** che il vincolo sia effettivamente presente nel prompt costruito, caricando il file in un browser reale via Puppeteer.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2252/2252); test end-to-end con Puppeteer per entrambi i fix.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.866→v1.867).

---

## Inspector v1.10-1.11 — 2026-08-18 — Uomo Partita nel dettaglio + backup con PIN e votazioni

### v1.10 — Uomo Partita spostato dentro il dettaglio voti

Alby ha chiesto di spostare il riquadro "Uomo Partita votato" dentro la sezione collassabile "Vedi/nascondi dettaglio voti e anteprima calcolo", invece di mostrarlo sempre subito dopo "hanno votato/non hanno votato". Fatto — ora è il primo blocco dentro quella sezione, verificato con Puppeteer che compaia/scompaia correttamente insieme al resto del dettaglio.

### v1.11 — Backup completo: aggiunti PIN giocatori e sessioni di voto

Alby ha chiesto conferma che il "Backup Completo (con foto)" fosse davvero comprensivo di tutto, in vista dell'archiviazione della stagione live di stasera. Verificato: **mancavano** `votePins` (i PIN dei giocatori) e `votes` (le sessioni di voto "Vota con gli amici", incluse le scelte di Uomo Partita) — entrambi vivono in rami Firebase separati da `groups`, mai letti dalla funzione di backup.

**Discusso con Alby**: inizialmente proposto di includere solo `votePins` (dato che i PIN sono permanenti per design, e senza backup andrebbero rigenerati tutti a mano in caso di ripristino), lasciando fuori `votes` (dato che il risultato finale di una votazione chiusa finisce già nelle statistiche della partita, che sono nel backup). Alby ha preferito includere entrambi per completezza.

**Implementato**:
- `doFullBackup`: ora fa anche un fetch fresco e completo di `votePins` (non il flag booleano già in cache, che scarta hash/updatedAt/updatedBy) e include `votes` (già caricato per intero in `VOTAZIONI_DATA`). Solo l'hash SHA-256 del PIN viene incluso, mai il PIN in chiaro.
- `doRestoreFromBackup`: dato che il ripristino fa un **PUT completo** sul nodo Firebase (non PATCH — sovrascrive tutto quello che non è esplicitamente nel payload), aggiunta la stessa protezione già esistente per `playerPhotos`/`archivedSeasons`: se il backup caricato ha `votePins`/`votes` (formato nuovo) li usa, altrimenti legge e preserva quelli già presenti su Firebase — un backup vecchio non li cancella più per errore. Aggiunto il conteggio nel messaggio di conferma pre-ripristino.

**Testato con Puppeteer** (con mock delle richieste Firebase, dato che l'Inspector richiede una connessione reale): backup con dati finti conferma che `votePins` e `votes` vengono inclusi correttamente con contenuto reale; ripristino con un backup "vecchio" (senza queste chiavi) conferma che i dati già su Firebase restano intatti nel payload del PUT.

### File toccati

`firebase-inspector.html`, `inspector-version.json` (v1.9→v1.11).

---

## Inspector v1.9 — 2026-08-18 — Fix visti dopo screenshot di Alby: chi ha votato chi + parità

Dopo aver consegnato il riquadro "Uomo Partita votato" (v1.8), Alby ha mandato uno screenshot segnalando due problemi:

1. **Non si vedeva chi avesse votato chi** — solo il conteggio aggregato per candidato, senza sapere quale votante avesse scelto quale giocatore.
2. **La stella/verde comparivano sempre sul primo della lista anche in caso di parità** — nello screenshot, Falco e Joker avevano entrambi 1 voto, ma solo Falco aveva la stella e il colore verde, facendo sembrare un pareggio come se ci fosse un leader netto.

**Fix 1**: aggiunta una colonna "Votato da" alla tabella, con i nomi dei votanti per ciascun candidato (stessa logica già usata per il dettaglio voti/pagelle).

**Fix 2**: la stella e il colore verde ora compaiono solo se il primo classificato ha *strettamente più voti* di chiunque altro (nessun pareggio in testa). In caso di parità, compare invece un avviso esplicito "⚖️ Parità in testa finora — nessun leader netto".

**Testato con Puppeteer** entrambi gli scenari: parità (nessuna stella, messaggio parità visibile, nomi votanti visibili) e leader netto (stella solo sul vero primo, nessun messaggio di parità).

### File toccati

`firebase-inspector.html`, `inspector-version.json` (v1.8→v1.9).

---

## Inspector v1.8 — 2026-08-18 — Uomo Partita votato visibile in Votazioni

Alby ha notato che la sezione "Manutenzione → Votazioni" mostrava l'andamento dei voti (chi ha votato, dettaglio voti per giocatore) ma non chi stesse prendendo più voti come Uomo Partita — dato che ora è possibile far scegliere l'Uomo Partita direttamente ai partecipanti (funzione introdotta in app v1.862).

**Aggiunto**: per le partite dove ai votanti è stato chiesto di scegliere l'Uomo Partita (`match.uomoPartitaVotato`), la card della votazione ora mostra anche un riquadro "⭐ Uomo Partita votato" con il conteggio live di chi sta prendendo più voti tra i votanti finora, ordinato per numero di voti decrescente, con indicazione di quanti non hanno ancora scelto nessuno. Stessa logica di aggregazione già usata nel popup di conferma dell'app (`chiudiVotazione`) — solo lettura, non scrive nulla, si aggiorna man mano che arrivano i voti.

Per le partite dove l'Uomo Partita viene scelto manualmente dall'admin (comportamento di default, non cambiato), il riquadro semplicemente non compare — nessuna informazione fuorviante.

**Verificato con Puppeteer** (con dati finti, dato che l'Inspector richiede una connessione Firebase reale): breakdown corretto con più votanti, messaggio "nessun voto ancora arrivato" quando nessuno ha scelto, e assenza totale del blocco per le partite senza voto MVP richiesto. Corretto anche un piccolo errore grammaticale trovato durante il test ("2 votoi" → "2 voti").

### File toccati

`firebase-inspector.html`, `inspector-version.json` (v1.7→v1.8).

---

## v1.866 — 2026-08-18 — Rigore segnato = Gol, fix modal PIN, Uomo Partita obbligatorio

### 1. Rigore segnato non contava come gol — bug strutturale, corretto

Alby ha segnalato: "se uno segna un rigore e mette 1 non viene calcolato come goal nel risultato nella stessa schermata", chiedendo di controllare anche "Uno alla Volta" e "Tutti Insieme".

**Causa**: `rigoriSegnati` era sempre stato tracciato come statistica a sé stante (per gli achievement dedicati, es. "3+ rigori segnati"), ma non veniva mai sommato al conteggio "Gol" in nessun punto dell'app: né nel calcolo del risultato della partita (`statsGoalA`/`statsGoalB`, i bottoni "calcola automaticamente"), né nel totale gol carriera del giocatore (`goalTotali`, quindi nemmeno nella classifica marcatori).

**Confermato con Alby** (via discussione): il rigore segnato deve contare come gol **ovunque** nell'app (non solo nella schermata di inserimento), ma **senza ricalcolare lo storico** già giocato — solo da ora in avanti.

**Soluzione scelta**: invece di sommare `rigoriSegnati` in ogni singolo punto dell'app che usa "gol" (rischio concreto di dimenticarne qualcuno, dato che i punti coinvolti sono sparsi: risultato partita, gol totali, classifica marcatori, `statsScore` per il bilanciamento squadre), il pulsante "+1" su 🎯 RG ora incrementa **direttamente anche** il contatore Gol nello stesso click (nuove funzioni dedicate `incrementRigoreSegnato`/`decrementRigoreSegnato`, sostituendo l'espressione inline precedente per rispettare la regola del progetto sui click multi-istruzione). Da qui in avanti, "Gol" include già i rigori segnati, e tutto il resto dell'app (che già legge da "Gol") si aggiorna automaticamente senza bisogno di toccare altri punti.

**Verificato che non c'è rischio di doppio conteggio**: nessun punto dell'app sommava già `goal + rigoriSegnati` insieme prima di questo fix.

**Applicato in tutte e 3 le schermate**: "Uno alla Volta" (un blocco proprio) e "Tutti Insieme"/"Vota con gli amici" (che condividono lo stesso blocco di editing compatto, ripetuto per Squadra A e Squadra B).

**Testato con Puppeteer**: chiamata diretta a `incrementRigoreSegnato('p1')` — Gol e Rig.Segnati salgono insieme da 0 a 1; `decrementRigoreSegnato('p1')` — scendono insieme da 1 a 0.

### 2. Layout: RG spostato vicino a Gol + spiegazione mancante in legenda

Su richiesta di Alby ("🎯 RG lo metterei a fianco a goal"), il contatore Rigore Segnato è stato spostato dalla riga "RP + RS + RG" (assieme a Rigore Parato e Rigore Sbagliato) alla riga di "Gol", in tutte e 3 le schermate. La riga "RP + RS" ora contiene solo quei due.

Aggiunta anche la spiegazione di "🎯 RG" nella legenda simboli in cima a "Registra Partita" (Step 1), che elencava già RP e RS ma non RG.

### 3. Modal "PIN generato" appariva dietro la scheda giocatore — bug reale, corretto

Il modal PIN e la scheda giocatore condividono la stessa classe CSS `.modal-overlay` (stesso z-index:200) — nel codice HTML il modal PIN è definito PRIMA della scheda giocatore, quindi quest'ultima (aperta per prima, resta sotto) lo copriva visivamente. **Fix**: z-index esplicito 300 sul modal PIN, coerente con la convenzione già usata da `.photo-lightbox-overlay` (z-index:300) per altri elementi che si aprono sopra la scheda giocatore.

### 4. Uomo Partita reso obbligatorio nel voto "Vota con gli amici"

Alby ha chiesto di rendere obbligatoria la scelta dell'Uomo Partita da parte del votante (prima era esplicitamente facoltativa, con possibilità di saltarla). Il bottone "✅ Riepilogo →" nello step "Chi è stato l'Uomo Partita?" ora resta **disabilitato** finché il votante non seleziona un giocatore, con lo stesso avviso "⚠️ Seleziona l'Uomo Partita per continuare" già usato nel flusso admin (v1.863). Aggiornato anche il sottotitolo della schermata, che diceva "Facoltativo" in modo fuorviante.

**Testato con Puppeteer**: bottone disabilitato con avviso visibile prima della selezione, abilitato con avviso nascosto dopo.

### 5. Verifica durata PIN — nessuna modifica, comportamento confermato corretto

Alby ha chiesto di discutere se il PIN di voto debba scadere a ogni nuova stagione. Verificato nel codice: il PIN è legato al giocatore (uid) + nome del gruppo, non alla stagione — dura per sempre finché non lo si rigenera manualmente. L'archiviazione di fine stagione non tocca in alcun modo `votePins` su Firebase (la scrittura root usa PATCH, non PUT, quindi non sovrascrive rami "fratelli"). Alby inizialmente pensava di aver notato un azzeramento dopo un'archiviazione, ma ha poi chiarito che si trattava di un backup di test precedente alla generazione dei PIN — falso allarme. **Confermato: comportamento attuale (PIN permanente) è quello desiderato, nessuna modifica fatta.**

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2252/2252, corretto un errore di bilanciamento emerso durante la sostituzione dei blocchi Tutti Insieme/Vota con gli amici — mancavano 2 tag di chiusura); test Puppeteer mirati per ciascun fix (increment/decrement RG, disabled state del bottone Riepilogo MVP con e senza selezione).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.865→v1.866).

---

## v1.865 — 2026-08-18 — Uniformato il colore Squadra B in tutta l'app

Dopo il fix v1.864 (bordo colorato nell'editor formazione), Alby ha chiesto conferma se il colore corretto (arancione, non rosso) fosse stato applicato ovunque nell'app. Verifica sistematica: **no**, era rimasto rosso in circa 25 punti sparsi.

### Punti trovati e corretti

- **CSS globale**: `.team-box.team-b`, `.mini-player.red .mini-avatar`, `.formation-player-chip.team-b`
- **Nuova classe** `.btn-orange` per i bottoni legati alla Squadra B, senza toccare `.btn-red` (usato ovunque per azioni "elimina", che restano correttamente rosse)
- **Setup partita**: etichette nome Squadra B, selettore squadra per sostituzione infortunio
- **Lista formazioni**: badge nome squadra nella mini-preview del campo
- **Dettaglio formazione**, **formazione manuale**, **Modifica Formazione** (bottoni `→B`/`+B`, già col bordo dalla v1.864)
- **"Uno alla Volta"**: badge e bordo box colorato attorno al giocatore in inserimento
- **"Vota con gli amici" lato votante**: riepilogo risultato, badge giocatore corrente da valutare, riepilogo voti finale (3 punti)
- **Modifica Partita**: etichetta input, nome accanto al risultato, intestazione formazione, bottone sposta giocatore
- **PNG condivisi** (formazione e risultato): intestazioni "SQUADRA B"/"SQD B" e chip giocatore — questi vengono catturati da html2canvas dai template HTML, quindi la correzione dei template li sistema automaticamente

Verificato che i punti **non** legati all'identità della Squadra B (badge autogol, errori di validazione voto, indicatore "sconfitta" nel grafico forma, box "OG Auto") sono rimasti rossi correttamente, perché quel rosso non ha a che fare con la squadra ma con dati negativi.

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` coerente (2250/2250); verifica visiva con Puppeteer/screenshot sulla lista formazioni (badge, bordo avatar, box quote AI) — tutti confermati arancione `rgb(255,140,0)` via `getComputedStyle`.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.864→v1.865).

---

## v1.864 — 2026-08-18 — Fix salvataggio formazione + conteggio + chiarezza visiva editor

Alby ha segnalato tre problemi legati all'editor "Modifica Formazione" (icona matita), scoperti dopo aver generato formazioni con "📊 Consigliata":

### 1. `DataCloneError` al salvataggio — bug reale, corretto

In `saveFormationEdit`, i campi `riserveA`/`riserveB` venivano scritti su IndexedDB come riferimento **diretto** all'array reattivo di Vue (`ed.riserveA || []`), mai spacchettati in un array puro con lo spread `[...]` — a differenza di `squadraA`/`squadraB`, che passano per `sortByRole()` (il cui `[...pids]` interno li rende array puri). IndexedDB non sa clonare un Proxy reattivo di Vue, quindi ogni salvataggio con un campo riserve presente (anche vuoto, perché `[] || []` un array vuoto reattivo resta comunque truthy) falliva sempre con `DataCloneError: [object Array] could not be cloned`.

**Riprodotto end-to-end** con Puppeteer: generata una formazione reale via `generateFormationsAI`, aperto l'editor, modificato un giocatore, chiamato `saveFormationEdit()` — errore riprodotto esattamente come segnalato da Alby.

**Stesso bug trovato e corretto anche in `saveManualFormation`** (creazione formazione manuale), stesso pattern esatto.

**Fix**: `riserveA: [...(ed.riserveA || [])]`, `riserveB: [...(ed.riserveB || [])]` — spacchettati come già avviene per squadraA/squadraB.

Verificati tutti gli altri punti di scrittura `db.formations.*` nel file: nessun altro punto a rischio (già tutti spread correttamente, incluso `saveMatch` alla riga ~15844).

### 2. "Generate 3 formazioni" quando in realtà ne aveva create 1 o 2 — bug reale, corretto

In `generateFormationsAI` (il generatore locale "📊 Consigliata"), il messaggio finale riportava sempre `toGen` (il numero **richiesto**, es. 3), non `generated` (il numero **effettivamente creato**). Se il ciclo di generazione esauriva i tentativi (max 15) per troppe combinazioni duplicate tra le strategie disponibili — più probabile con rose piccole o poco diversificate nei ruoli — il messaggio mentiva.

**Riprodotto** con un roster di 4 giocatori (poca diversità di ruoli → poche combinazioni bilanciate possibili): generata 1 sola formazione ma messaggio diceva "Generate 3 formazioni". Con un roster di 12 giocatori diversificati (scenario tipico di Alby con 12 giocatori) le 3 formazioni si generano regolarmente senza problemi — il bug si presenta solo quando le combinazioni si esauriscono.

**Fix**: il messaggio ora riporta sempre `generated` (il numero vero), con testo esplicito e badge di tipo "info" più persistente (5s invece di 3s) se inferiore a quanto richiesto.

### 3. Bordi colorati per distinguere le squadre nell'editor — richiesta di Alby, non un bug

Alby aveva inizialmente segnalato come bug che il tasto "+A"/"+B" per aggiungere un giocatore "non presente in nessuna squadra" lo inserisse nella squadra sbagliata. Approfondendo insieme, si è chiarito che il giocatore veniva già inserito correttamente — mancava solo un indizio visivo chiaro per distinguere a colpo d'occhio le righe delle due squadre nell'elenco (solo un bordo grigio generico tra tutte le righe, senza colore).

**Soluzione concordata con Alby**: bordo colorato di 4px a sinistra di ogni riga giocatore, blu per Squadra A, **arancione** per Squadra B (non rosso — Alby ha corretto: la palette ufficiale delle due squadre, visibile ad es. nella sezione "Partite", usa `#FF8C00` per la Squadra B, non `var(--red)`). Corretta anche l'etichetta di intestazione della sezione B e l'etichetta del campo nome Squadra B nello stesso editor, che erano rimaste rosse per una svista pregressa.

**Verificato visivamente** con Puppeteer/screenshot: bordo blu `rgb(21,101,192)` per i giocatori di Squadra A, bordo arancione `rgb(255,140,0)` per quelli di Squadra B — colori confermati via `getComputedStyle`.

### Verifica pre-consegna

`node --check` OK; bilanciamento `<div>` coerente (2250/2250); **3 test end-to-end distinti con Puppeteer**: salvataggio reale con formazione generata (errore riprodotto poi risolto), generazione con roster piccolo (bug conteggio riprodotto poi risolto) e roster grande (nessuna regressione, 3/3 corrette), verifica visiva dei bordi colorati con screenshot.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.863→v1.864).

---

## v1.863 — 2026-08-16 — Fix: salvataggio bloccato con "Lo votano i partecipanti"

Alby ha segnalato: dopo aver scelto "Lo votano i partecipanti" per l'Uomo Partita, il bottone di salvataggio restava bloccato con il messaggio "⚠️ Seleziona l'Uomo Partita per continuare".

**Causa**: il controllo `:disabled="!computedUomoPartita"` sul bottone "Salva" (e il messaggio di avviso collegato) esisteva da prima di questa funzionalità e non sapeva nulla della nuova opzione — quando i votanti devono ancora scegliere, `computedUomoPartita` resta giustamente vuoto a questo punto, ma il controllo lo interpretava come "dimenticato di selezionarlo", bloccando il salvataggio.

**Fix**: sia il messaggio di avviso sia lo stato disabilitato del bottone ora ignorano il controllo quando `matchIsVoteMode && matchUomoPartitaVotato` sono entrambi veri.

**Verificato che non ho rotto gli altri due casi**, che devono restare bloccati come prima: modalità normale senza Uomo Partita scelto, e modalità voto con "lo scelgo io" senza averlo ancora scelto.

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; **testato con Puppeteer tutti e 3 gli scenari**: modalità normale (bottone correttamente disabilitato), voto con "lo scelgo io" e nessun Uomo Partita ancora scelto (correttamente disabilitato), voto con "lo votano i partecipanti" (correttamente abilitato, nessun avviso mostrato).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.862→v1.863).

---

## v1.862 — 2026-08-16 — Riordino home + Voto Uomo Partita in "Vota con gli amici"

**1) Riordino home**: la card "Riepilogo Stagione" (quando presente) ora appare sopra "Manuale del Campetto" — prima era il contrario. Verificato con Puppeteer l'ordine effettivo dei titoli nel DOM.

**2) Voto Uomo Partita in "Vota con gli amici"** — feature discussa e progettata insieme ad Alby prima di scrivere codice (2 giri di domande di chiarimento):

- **Selettore per chi inserisce i dati**: in modalità voto, comparsa una scelta "✋ Lo scelgo io ora" / "🗳️ Lo votano i partecipanti" — default sul primo, comportamento identico a prima per chi non usa questa opzione. **Correzione di una premessa sbagliata**: inizialmente avevo detto ad Alby che il controllo manuale fosse "nascosto in modalità voto" — verificato con Puppeteer che in realtà era sempre visibile in entrambe le modalità; corretto prima di procedere, il lavoro si è rivelato più semplice del previsto.
- **Nuovo passaggio nel link condiviso**: dopo le pagelle e prima del riepilogo (solo se attivato dall'admin), ogni votante può scegliere facoltativamente chi ritiene sia stato l'Uomo Partita, tra l'elenco di entrambe le squadre — con badge per chi ha segnato, fatto autogol, rigore segnato o sbagliato, per aiutare la memoria. Riepilogo finale mostra la scelta con possibilità di cambiarla.
- **Alla chiusura della votazione**: se l'opzione è attiva, un nuovo popup aggrega i voti ricevuti e mostra "chi ha preso quanti voti" — l'admin conferma il più votato (default) o sceglie chiunque altro con un tocco, mai applicato in automatico (**resta un suggerimento**, come esplicitamente richiesto).
- **Refactoring tecnico**: la logica di scrittura di `chiudiVotazione` (scrittura diretta Firebase con retry, sync generico, prompt commento AI) è stata estratta in una funzione condivisa `_finalizzaChiusuraVotazione`, riusata identica sia dal percorso "nessun voto Uomo Partita da confermare" sia da quello "confermato dal popup" — nessuna duplicazione di una logica delicata e già testata.

**Bug trovato e corretto durante la verifica visiva**: pluralizzazione errata "3 votoi" invece di "3 voti" nel popup di conferma (concatenazione ingenua di "voto"+"i" invece del plurale irregolare corretto).

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` coerente; **testato a fondo con Puppeteer**: instradamento condizionale del passaggio voto (mvp/review) in base al flag della partita, `voteStatsFor` verificata per ogni giocatore (incluso un artefatto di serializzazione di Puppeteer con i Proxy reattivi di Vue, diagnosticato e distinto da un vero bug), logica di aggregazione voti verificata (il più votato vince correttamente), **verifica visiva completa** con screenshot di: selettore admin in entrambi gli stati, schermata di voto Uomo Partita con badge statistiche corretti, popup di conferma con conteggio voti.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.861→v1.862).

---

## v1.861 — 2026-08-16 — Commento AI dedicato per il capitolo Achievement (richiesta di Alby prima dell'archiviazione reale)

Alby ha chiesto 3 cose prima di archiviare la sua stagione vera: (1) commento AI dedicato per il capitolo Achievement, (2) aggiornamento manuali, (3) aggiornamento README.md GitHub. Questa consegna copre il punto 1.

**Aggiunto al prompt AI del Riepilogo Stagione** (`_buildSeasonSummaryAIPrompt`): una riga dati con l'elenco di chi ha sbloccato achievement in stagione e quanti, un'istruzione per scrivere `commentoF` (con fallback goliardico se nessuno ne ha sbloccati), e il campo aggiunto allo schema JSON di risposta atteso.

**Scoperta importante durante il lavoro**: il testo AI del Riepilogo viene costruito in **3 punti diversi** del codice (flusso di produzione combinato, flusso di anteprima principale, flusso di rigenerazione manuale del solo testo) — ciascuno costruisce il proprio oggetto `d` passato al prompt. Solo il terzo (rigenerazione manuale) leggeva `sezioneF` correttamente (perché la legge dallo snapshot già salvato, che la contiene fin dalla Fase G). Gli **altri due** costruivano `d` PRIMA che `sezioneF` venisse calcolata come variabile locale separata, quindi non gliela passavano mai — il prompt AI avrebbe sempre visto "nessun achievement" in quei due flussi, anche con achievement realmente sbloccati. Corretti entrambi, aggiungendo `sezioneF` all'oggetto `d` in ciascun punto.

**Aggiunta anche la visualizzazione mancante**: il testo `commentoF` generato dall'AI non veniva mostrato da nessuna parte nella card — aggiunto, stesso pattern già usato per `commentoE` nella sezione Annuario.

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; **testato con Puppeteer** chiamando direttamente `_buildSeasonSummaryAIPrompt` con e senza `sezioneF`: con achievement presenti, il prompt include correttamente nomi e conteggi di ciascun giocatore, l'istruzione `commentoF`, e il campo nello schema JSON; senza achievement, mostra correttamente il fallback "nessuno quest'anno".

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.860→v1.861).

---

## v1.860 — 2026-08-16 — Fix pre-archiviazione reale: rigoriSegnatiTotali non si azzerava

Alby ha chiesto, prima di archiviare la sua stagione VERA (non più di test): "manca qualcosa per poter archiviare?". Data l'importanza (dati reali, non ripetibili come nei test), ho riletto per intero — riga per riga — la funzione `doArchiveStagione()`, dato che in questa sessione era stata toccata molte volte in punti diversi (Portiere Dichiarato, poi tutte le 7 fasi del Sistema Achievement).

**Bug trovato**: `rigoriSegnatiTotali` (il campo aggiunto in questa stessa sessione, v1.850, come prerequisito per gli achievement sui rigori) non era mai stato aggiunto all'oggetto `statsZero` usato per azzerare le statistiche dei giocatori all'archiviazione. Conseguenza: un giocatore avrebbe portato avanti il vecchio conteggio rigori segnati nella stagione nuova, invece di ripartire da zero come tutte le altre statistiche.

**Verifica aggiuntiva fatta durante la rilettura** (nessun altro problema trovato): confermato che tutti i punti di azzeramento cache aggiunti in questa sessione (tutorial, Identikit AI, TrashTalk, Pronostico, Hall of Fame, registro Achievement) usano correttamente il riferimento al gruppo che si sta archiviando (`g`/`gid`) — in particolare, `currentGroup.value` viene esplicitamente riallineato al gruppo archiviato PRIMA che questi azzeramenti girino, quindi anche le funzioni che leggono `currentGroup.value` implicitamente (`_fbWrite`, `_aiCardGroupKey()`) scrivono sempre al posto giusto, anche se si archivia un gruppo diverso da quello attivo.

**Fix**: aggiunto `rigoriSegnatiTotali:0` a `statsZero`.

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; **testato con Puppeteer l'intero flusso di archiviazione end-to-end**, scenario realistico (2 giocatori con rigori segnati/parati, 1 partita, achievement già sbloccati): dopo l'archiviazione — statistiche azzerate correttamente incluso il campo appena corretto, partite eliminate dal locale, registro achievement live azzerato, ma lo storico achievement preservato per sempre nello snapshot archiviato (3 achievement di Max ancora consultabili), stagione rinominata, nessun errore sollevato durante l'intero processo.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.859→v1.860).

---

## v1.859 — 2026-08-16 — Fix PDF Riepilogo: sezione Achievement mostrava "Sezione" invece del titolo

Alby ha generato il PDF del Riepilogo Stagione dopo la Fase G e segnalato: sia nel sommario sia nella copertina di capitolo, la nuova sezione Achievement compariva come generico "Sezione" invece del titolo giusto, senza l'emoji appropriata.

**Causa**: il generatore PDF usa 3 mappe dedicate (`_seasonSummaryPdfSectionLabels`, `_seasonSummaryPdfChapterEmoji`, `_seasonSummaryPdfChapterTitle`) per associare l'id HTML di ogni sezione (es. `rp-pdf-sezF`) a emoji/titolo — avevo aggiunto la sezione al PDF (Fase G) registrandola correttamente nell'array delle sezioni catturate, ma dimenticato di aggiungerla anche a queste 3 mappe. Il codice ha un fallback esplicito a `'Sezione'` quando l'id non viene trovato in nessuna mappa — esattamente il sintomo segnalato.

**Scoperta durante l'indagine**: sommario e copertina di capitolo condividono la STESSA variabile `chapterTitle` (letta da `_seasonSummaryPdfChapterTitle`) — un solo fix alle mappe risolve entrambi i problemi segnalati da Alby, non serviva un secondo intervento separato per il sommario.

**Fix**: aggiunta `rp-pdf-sezF` a tutte e 3 le mappe, con l'emoji 🏅 già usata ovunque nel resto dell'app per gli Achievement (scheda giocatore, Albo d'Oro).

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; testato con Puppeteer che tutte e 3 le mappe restituiscano i valori corretti (`🏅`, `"Achievement della Stagione"`, `"Achievement"`).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.858→v1.859).

---

## v1.858 — 2026-08-16 — Sistema Achievement (Fase G, ULTIMA FASE): capitolo nel Riepilogo Stagione

Con questa versione si conclude l'intero progetto "Sistema Achievement" (7 fasi, A→G), avviato come conseguenza della discussione sul progetto "Portiere dichiarato" (necessario come prerequisito per un Clean Sheet affidabile).

**Nuova funzione** `buildSeasonSummaryTestSectionF()`, che riusa il registro `achievementsUnlocked` (Fase B) e il catalogo `ACHIEVEMENTS_CATALOG` (Fase A) — nessun nuovo calcolo, dato che il registro contiene già esattamente ciò che è stato sbloccato IN QUESTA stagione (si azzera a ogni archiviazione). Per ogni giocatore con almeno un achievement, costruisce l'elenco con emoji/etichetta/categoria/data, ordinando i giocatori per numero di achievement decrescente.

**Vista app**: nuova card "🏅 Achievement della Stagione" (`id="rp-pdf-sezF"`), inserita subito dopo la Sezione E (Annuario), visibile solo se almeno un achievement è stato sbloccato in stagione — badge dorati per ciascun achievement, con un'etichetta "🏆" aggiuntiva per quelli di carriera.

**PDF**: scoperto durante l'indagine che il generatore PDF cattura le sezioni **direttamente dal DOM** tramite i loro `id` (non le ricostruisce separatamente) — bastato aggiungere `'rp-pdf-sezF'` all'array `seasonSummaryPdfSectionIds` perché la nuova sezione venga automaticamente inclusa, nessun codice PDF-specifico aggiuntivo necessario.

**Manutenzione**: aggiornata anche `_stripFotoArr` (funzione di alleggerimento Riepiloghi vecchi) per includere `sezioneF`, stesso trattamento già riservato a `sezioneE`.

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; **testata a fondo con Puppeteer**: la funzione dati verificata isolatamente (2 giocatori su 3 hanno achievement, correttamente esclude chi non ne ha, ordina per conteggio, riconosce correttamente lo scope "carriera"); **verificata la resa visiva completa** costruendo un fixture realistico dell'intero Riepilogo Stagione (richiesto un giro di debug, dato che un errore in QUALSIASI altra sezione del template — non collegata al mio lavoro — impedisce il render dell'intera vista, non solo della sezione in errore: individuate e completate le strutture dati mancanti di sezioneA/B/gabbione per un test pulito) — risultato finale verificato via screenshot, corretto in ogni dettaglio.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.857→v1.858). Nessuna modifica a Inspector in questa fase.

---

## v1.857 — 2026-08-16 — Sistema Achievement (Fase E): achievement di carriera + Inspector v1.7

Quinta fase del sistema Achievement, la più complessa e lasciata deliberatamente per ultima: gli achievement di **carriera**, che sommano le statistiche su tutte le stagioni archiviate più quella corrente.

**Nuove funzioni di supporto**, entrambe basate sullo stesso identico pattern già collaudato e in uso altrove nell'app (`detailPlayerHistoryMatches`, riga ~9760) per combinare stagione corrente + stagioni archiviate — non reinventato da zero:
- `_getCareerMatches()`: tutte le partite del gruppo, stagione corrente + tutte le archiviate (usa `s.partite || s.matches`, stesso fallback di sicurezza già presente nel pattern originale)
- `_getCareerStats(p)`: somma diretta dei campi già calcolati per stagione (presenze, gol, assist, punti, uomo partita, rigori) su tutte le stagioni archiviate + quella corrente, cercando il giocatore per `uid` nell'array `giocatori` di ogni snapshot

**3 nuovi achievement aggiunti al catalogo**, quelli originariamente proposti ad Alby ma non ancora implementati nella Fase A:
- `presenze_100` — 100 presenze in carriera
- `gol_50` — 50 gol in carriera
- `vittorie_50` — 50 vittorie in carriera (usa `_getCareerMatches()` con la funzione `calcPlayerWins` già esistente, nessuna nuova logica di calcolo vittorie)

Tutti e 3 marcati con `scope:'carriera'`, mostrato con un'etichetta dorata "🏆 CARRIERA" sia sulla scheda giocatore sia nell'Albo d'Oro, per distinguerli visivamente dalle soglie di stagione.

**Inspector v1.7**: aggiunte le 3 nuove etichette al catalogo minimo `ACHV_LABELS`, mantenuto allineato come da nota di manutenzione lasciata nella Fase C.

**Verifica pre-consegna**: `node --check` OK su entrambi i file al primo colpo; bilanciamento `<div>` coerente sull'app; **testato con Puppeteer uno scenario realistico** con 2 stagioni archiviate (40+35 presenze, 20+15 gol, partite tutte vinte) più la stagione corrente (30 presenze, 18 gol): somma esatta confermata (105 presenze, 53 gol, 65 partite combinate), tutti e 3 gli achievement di carriera sbloccati correttamente — **verificato anche, punto cruciale**, che la soglia di STAGIONE equivalente ("45 presenze") NON si sblocchi per errore, dato che la sola stagione corrente ne ha solo 30: conferma che le due logiche (stagione vs carriera) restano correttamente separate.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.856→v1.857); `firebase-inspector.html`, `inspector-version.json` (v1.6→v1.7).

---

## Inspector v1.6 — 2026-08-16 — Fix: Achievement non visibili (percorso Firebase sbagliato)

Alby ha segnalato: gli achievement si vedono nell'app (confermato anche dal log allegato, tutto pulito) ma non compaiono da nessuna parte in Inspector — né nella schermata dedicata né nel badge sulla scheda giocatore.

**Causa trovata**: `loadAchievementsData()` (aggiunta in Fase C) leggeva da `{base}/achievements/{gruppo}.json`, alla radice del database — ma l'app scrive tramite `getFirebaseBase()`, che restituisce `{url}/amicifc`, quindi il percorso reale è `amicifc/achievements/{gruppo}`. Mancava il prefisso `amicifc/`, verificato confrontando con TUTTI gli altri fetch già esistenti in Inspector (`amicifc.json`, `amicifc/votes.json`, `amicifc/votePins.json`) che lo includono correttamente — un'svista introdotta scrivendo quella funzione da zero senza verificare il pattern già stabilito nel resto del file.

**Fix**: aggiunto il prefisso mancante.

**Verifica pre-consegna**: `node --check` OK; **testato con Puppeteer intercettando la richiesta di rete** (senza bisogno di un vero database Firebase) per confermare l'URL esatto generato — ora corretto: `.../amicifc/achievements/{slug-gruppo}.json`.

### File toccati

`firebase-inspector.html`, `inspector-version.json` (v1.5→v1.6). Nessuna modifica all'app (resta v1.856) — il bug era solo lato lettura in Inspector.

---

## v1.856 — 2026-08-13 — 2 fix Achievement: Migliore/Peggiore del Mese + sincronizzazione Firebase

Alby ha segnalato, dopo il fix v1.855, altri due problemi legati agli Achievement.

**1) Migliore/Peggiore del Mese mai sbloccati (nonostante presenti su Firebase)**: `hofStorico` (lo storico mensile, da cui dipende `hofCountsFor`) non era ancora caricato nel momento in cui il controllo achievement partiva in `loadGroupData()` — caricato altrove nell'app, quasi sempre senza `await`. Il controllo achievement leggeva quindi sempre `{fame:0, shame:0}`. Fix: `await _loadHofStorico()` (se non già caricato) subito prima di `_updateAchievementsUnlocked()`.

**2) Firebase non mostrava nulla per nessun giocatore, nonostante l'app mostrasse achievement sbloccati**: il salvataggio su Firebase (`_saveAchievementsUnlocked`) scattava solo quando `_updateAchievementsUnlocked` rilevava qualcosa di NUOVO — se il primissimo tentativo di sincronizzazione fosse fallito silenziosamente (rete, timing), da quel momento in poi tutto sarebbe risultato "già aggiornato" localmente, senza mai un secondo tentativo verso Firebase. Fix: sincronizzazione forzata (se c'è qualcosa da sincronizzare) a ogni apertura del gruppo, non solo sui nuovi sblocchi — economico, garantisce il riallineamento anche dopo un fallimento passato.

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; verificato che `_loadHofStorico` gestisce correttamente errori di rete (try/catch/finally, non blocca mai l'app anche offline); **testato con Puppeteer**: storico HOF precaricato dalla cache locale (`amicifc_hof_storico_{gid}`), Max come "Giocatore del Mese" di luglio — dopo il fix, `loadGroupData()` sblocca correttamente `hof_fame_1`; verificato anche che il registro achievement venga salvato (localStorage aggiornato) a ogni apertura del gruppo, non solo sui nuovi sblocchi.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.855→v1.856).

---

## v1.855 — 2026-08-13 — Fix Achievement: sblocco mancante per le partite già giocate

Alby ha segnalato: zero achievement sbloccati nella sua stagione, nonostante avesse già partite giocate.

**Causa**: il controllo achievement (`_updateAchievementsUnlocked`) scattava SOLO dopo salvare una nuova partita o modificarne una esistente (Fase B). Non c'era mai stato un controllo per le partite **già esistenti** al momento in cui questa funzionalità è stata introdotta (o comunque mai toccate da allora) — esattamente il caso di Alby, che aveva partite reali già giocate ma non aveva ancora salvato/modificato nulla dopo l'aggiornamento.

**Fix**: il controllo scatta ora anche al caricamento del gruppo (`loadGroupData()`), oltre ai due punti già esistenti. Innocuo se già tutto aggiornato (la funzione aggiunge solo i sblocchi NUOVI, non duplica mai una data già presente) — corrisponde esattamente al principio di "sblocco silenzioso al lancio" discusso all'inizio del progetto, semplicemente non era ancora stato implementato per il caso "gruppo con partite pregresse mai controllate".

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; **testato con Puppeteer lo scenario esatto di Alby**: gruppo creato con 15 partite già esistenti (8 vinte con gol, mai controllate), registro achievement vuoto — dopo il fix, il semplice caricamento del gruppo sblocca correttamente 7 achievement (10 presenze, 5 gol, prima volta Uomo Partita, 5 e 10 vittorie, 3 e 5 vittorie di fila), tutti con la data odierna.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.854→v1.855).

---

## v1.854 — 2026-08-13 — Sistema Achievement (Fase D): schermate dedicate + Inspector v1.5

Quarta fase del sistema Achievement: dopo il catalogo (A), la persistenza (B) e la scheda giocatore (C), questa consegna aggiunge le **schermate dedicate** — un "albo d'oro" completo del gruppo, non limitato al singolo giocatore.

**App — nuova view "🏅 Albo d'Oro"** (`currentView='achievements'`), raggiungibile da:
- Nuova card in "Altro", subito dopo "Manuale del Campetto"
- Nuova voce nel menu rapido a scorciatoie (`showMoreMenu`)

Mostra **tutti** i 51 achievement del catalogo (anche quelli con zero sblocchi, mostrati come obiettivo — "Nessuno ancora, chi sarà il primo?"), raggruppati per categoria, ciascuno con l'elenco dei giocatori che l'hanno sbloccato e la data. Nuova funzione `_achievementGalleryData()` — esposta anche su `window` **preventivamente** fin da subito, dato il bug ricorrente dei `ReferenceError` visto più volte in questa sessione per funzioni nuove usate nel template (verificato con Puppeteer: nessun errore, la precauzione ha funzionato al primo colpo).

**Incidente durante lo sviluppo, individuato e corretto subito**: una sostituzione di testo in `firebase-inspector.html` ha rimosso per errore la riga di dichiarazione di una funzione già esistente (`renderSeasonSummaries`), lasciandone il corpo orfano — la verifica di sintassi (`node --check`) l'ha intercettato immediatamente, prima di qualunque test funzionale o consegna. Diagnosticato con un confronto riga per riga e corretto reinserendo la dichiarazione mancante nel punto esatto.

**Inspector v1.5 — nuova vista "🏅 Achievement" nella sidebar** (sezione Dati, dopo Riepiloghi Stagione): stesso principio della vista app, per gruppo, con conteggio totale sblocchi nel titolo e badge sulla voce di menu. Nuova funzione `renderAchievements()`.

**Verifica pre-consegna**: `node --check` OK su entrambi i file; bilanciamento `<div>` coerente sull'app; **testato con Puppeteer entrambe le viste**: la galleria app mostra correttamente achievement con e senza sblocchi, con i nomi giusti nei posti giusti (verificato che "10 presenze" mostri sia Max sia Alby, "25 presenze" solo Max, coerente con le partite impostate); la vista Inspector mostra il conteggio corretto (4 sblocchi totali) e le stesse informazioni in formato tabellare.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.853→v1.854); `firebase-inspector.html`, `inspector-version.json` (v1.4→v1.5).

---

## v1.853 — 2026-08-13 — Sistema Achievement (Fase C): interfaccia finalmente visibile + Inspector v1.4

Terza fase del sistema Achievement: dopo Fase A (catalogo+motore) e Fase B (persistenza), entrambe invisibili nell'app, questa consegna rende gli achievement finalmente **visibili**.

**App — nuova tab "🏅 Achievement" sulla scheda giocatore**: terza tab accanto a "📊 Statistiche"/"📅 Storico" (stesso componente, stesso pattern di switch già esistente). Mostra solo gli achievement sbloccati (decisione di Alby: non quelli mancanti sfumati), raggruppati per categoria, ciascuno con emoji, titolo, descrizione e data di sblocco. Nuova funzione `_playerAchievementsList(p)`.

**Bug ricorrente di questa sessione, di nuovo**: `_playerAchievementsList`, pur esposta correttamente in `setup()`, dava `ReferenceError` nel template compilato — stesso fenomeno già visto più volte (`_heroSlideRef`, `_avatarPhotoUrl`). Risolto con lo stesso rimedio ormai consolidato: esposizione anche su `window`, sicura perché la funzione è pura (nessuna scrittura su stato reattivo).

**Insidia di metodo scoperta durante il testing**: iniettare dati di test dall'esterno su un ref NON esposto in `setup()` (in questo caso `achievementsUnlocked`, esposto solo indirettamente tramite le funzioni che lo usano) crea una proprietà "fantasma" sul proxy di Vue — leggibile subito dopo tramite lo stesso proxy (dando l'illusione che la scrittura sia riuscita), ma completamente invisibile alle funzioni che accedono al ref reale tramite closure interna. Non è un bug dell'app, solo un'insidia del metodo di test — risolto lasciando che sia il flusso reale (`_updateAchievementsUnlocked`) a popolare i dati internamente prima di verificare il risultato.

**Inspector v1.4 — badge achievement espandibile sulla card giocatore**: stesso pattern già esistente per la scomposizione OVR (`toggleOvrExpand`/`_ovrExpandedUid`), replicato per gli achievement (`toggleAchvExpand`/`_achvExpandedUid`). Nuovo caricamento dati `loadAchievementsData()` (legge `achievements/{groupKey}` per ogni gruppo, nessuna autenticazione richiesta — a differenza dei PIN di voto, non è un dato sensibile). Nuovo catalogo minimo `ACHV_LABELS` (solo emoji/label/categoria per la visualizzazione — Inspector non ricalcola nulla, legge soltanto ciò che l'app ha già calcolato e salvato, a differenza dell'OVR che viene ricalcolato fresco).

**Verifica pre-consegna**: `node --check` OK su entrambi i file; bilanciamento `<div>` coerente sull'app; **testato con Puppeteer**: la tab Achievement mostra correttamente i dati quando popolati dal flusso reale (categorie, emoji, date); il badge Inspector mostra il conteggio corretto e si espande al click mostrando l'elenco con etichette leggibili.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.852→v1.853); `firebase-inspector.html`, `inspector-version.json` (v1.3→v1.4).

---

## v1.852 — 2026-08-13 — Sistema Achievement (Fase B): persistenza dello sblocco

Seconda fase del sistema Achievement: un registro persistente di QUANDO ogni achievement è stato sbloccato la prima volta per ciascun giocatore. **Nessuna interfaccia ancora** — questo pezzo resta invisibile nell'app, propedeutico alle fasi successive (in particolare la celebrazione con card rotativa nel carosello home, che dovrà sapere quali sblocchi sono NUOVI).

**Struttura**: `achievementsUnlocked` (ref), `{ [playerUid]: { [achievementId]: { data:'YYYY-MM-DD' } } }`, salvata in localStorage (`amicifc_achv_{groupId}`) e su Firebase (`achievements/{groupKey}`), caricata in `loadGroupData()` come tutte le altre cache per-gruppo.

**Funzione centrale** `_updateAchievementsUnlocked()`: per ogni giocatore del gruppo, valuta il catalogo (Fase A) e confronta con il registro — se un achievement risulta vero ma non è ancora nel registro, lo aggiunge con la data odierna; se è già presente, non lo tocca (la data di sblocco non viene mai sovrascritta da controlli successivi). Restituisce l'elenco dei nuovi sblocchi di questa chiamata specifica — non ancora consumato da nessuno (arriverà con la celebrazione, fase successiva).

**Agganciata a 3 punti**, come pianificato: salvataggio di una nuova partita, modifica di una partita esistente (entrambi dopo il reload dei dati freschi), e archiviazione stagione — qui con un dettaglio importante: il registro dell'intera stagione viene salvato PRIMA per intero dentro lo snapshot storico (`achievementsUnlocked` è ora un campo dello snapshot di archiviazione, accanto a `giocatori`/`partite`), poi azzerato sia in locale sia su Firebase per il nuovo inizio — stesso identico pattern già usato per Identikit AI/TrashTalk/Pronostico/Hall of Fame in questa stessa funzione.

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; **testato con Puppeteer il ciclo completo**: primo controllo sblocca 2 achievement con la data di oggi; un secondo controllo identico non sblocca nulla di nuovo (0 celebrazioni ripetute); un miglioramento successivo del giocatore sblocca SOLO il nuovo traguardo, lasciando invariata la data del primo achievement già sbloccato; verificata la scrittura corretta su localStorage, incluso il nuovo achievement dell'ultimo controllo.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.851→v1.852).

---

## v1.851 — 2026-08-13 — Sistema Achievement (Fase A): catalogo e motore di calcolo completati

Nucleo della Fase A completato: il catalogo dei 51 achievement concordati con Alby, e il motore che li valuta per ciascun giocatore. **Nessuna interfaccia ancora** — questo pezzo esiste solo "sotto il cofano", non cambia nulla di visibile nell'app. Le fasi successive (B: persistenza, C: interfaccia scheda giocatore, D: schermate dedicate) lo renderanno visibile.

**Funzioni di supporto aggiunte** (riusabili anche fuori dal contesto achievement):
- `_maxStatInMatch(p, matches, campo)`: valore massimo di un campo in una singola partita (doppietta/tripletta/quadrupletta)
- `_extremeVoto(p, matches, dir)`: voto più alto/basso mai ricevuto (ignora i voti a 0 = non votato)
- `_playerResultsHistory(p, matches)`: storico V/P/S in ordine cronologico
- `_hasStreak(results, tipo, lunghezza)`: rileva una sequenza di risultati consecutivi, ovunque nello storico (non solo l'ultima serie)
- `_maxAbsenceStreak(p, allMatches)`: massima serie di assenze consecutive, contando solo da dopo la prima presenza del giocatore nel gruppo (per non penalizzare chi si è unito a stagione iniziata)

**Il catalogo** (`ACHIEVEMENTS_CATALOG`, 51 voci) copre tutte le categorie concordate: Presenze, Gol, Doppietta/Tripletta/Quadrupletta, Assist, Uomo Partita, Vittorie, Streak (vittorie/sconfitte di fila, pareggi), Portiere (Clean Sheet, rigori parati), Rigori (segnati/sbagliati — sfrutta il tracciamento aggiunto in v1.850), Pagelle alte e basse, Costanza, Punti procurati, Assenze (ironico), Overall, Giocatore/Peggiore del Mese (quest'ultimi già "di carriera" gratis, tramite `hofCountsFor` esistente).

**Il motore** (`_computeAchievementsForPlayer(p, matches)`) valuta l'intero catalogo per un giocatore e restituisce solo quelli sbloccati (per coerenza con la decisione di Alby di non mostrare quelli mancanti sulla scheda giocatore). Ogni singolo `check()` è avvolto in un try/catch — un achievement che fallisce il calcolo non blocca gli altri.

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; **testate tutte le funzioni di supporto singolarmente** con scenari mirati (max gol in partita, voto massimo/minimo con voti a 0 correttamente ignorati, streak di 3 vittorie rilevato correttamente escludendo un fittizio streak di 4, 3 partite di assenza consecutive rilevate correttamente); **testato l'intero catalogo**: un giocatore a statistiche zero non sblocca nulla (0/51), un giocatore con statistiche specifiche (27 gol, quadrupletta, voto 9.5 e 3.5, ecc.) sblocca esattamente le 19 soglie attese, rispettando correttamente i confini tra livelli (es. sblocca "10 presenze" e "25 presenze" ma non "45 presenze" con 26 presenze totali).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.850→v1.851).

---

## v1.850 — 2026-08-13 — Sistema Achievement (Fase A, in corso): tracciamento rigori segnati

Inizio del nuovo progetto "Sistema Achievement", pianificato in 7 fasi (A→G) discusse e concordate con Alby. Questa consegna copre solo il primo prerequisito della Fase A: il tracciamento dei rigori segnati, necessario per gli achievement dedicati (approvato da Alby in una discussione precedente).

**Il problema**: i rigori segnati finivano semplicemente nel conteggio gol generale, senza un contatore dedicato — il codice aveva persino un commento esplicito ("i rigori segnati si deducono dai goal ma non li tracciamo separatamente").

**Soluzione**: nuovo contatore "🎯 RG" (Rigore Goal) accanto ai già esistenti "🥅 RP" (Rigore Parato) e "❌ RS" (Rigore Sbagliato), in tutte e 3 le posizioni dell'interfaccia di inserimento partita (vista estesa + 2 versioni compatte). Gestito anche nella modifica di partite esistenti: la lista `_rigori` (usata per calcolare i totali nel modal di modifica) ora ricostruisce correttamente anche gli eventi "segnato" quando si riapre una partita già salvata, non solo "parato"/"sbagliato" come prima.

**Punti toccati per completezza**: `_aggregateMatchStats` (usata da "Ricalcola Statistiche"), `_computeSubsetStats` (Overall Fase 3, Portiere dichiarato — non strettamente necessario per gli achievement ma tenuto coerente), `saveMatch()`, `saveEditMatch()` (già includeva `statisticheGiocatori` per intero nella lista esplicita dei campi, quindi rigoriSegnati è automaticamente coperto — nessun rischio di ripetere il bug già corretto per `portiereDichiarato`).

**Nessun impatto visibile nell'app oggi** — questo è solo tracciamento dati, propedeutico agli achievement che arriveranno più avanti nella Fase A.

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; **testato con Puppeteer il ciclo completo**: salvataggio nuova partita con 2 rigori segnati → verificato il valore sul database → apertura in modifica → verificato che la lista venga ricostruita correttamente (2 eventi "segnato" trovati) → risalvataggio → verificato che il valore resti intatto (2).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.849→v1.850).

---

## v1.849 — 2026-08-13 — Portiere dichiarato (Fase 4 di 4, ULTIMA FASE): Identikit AI e commento post-partita

Con questa versione si conclude il progetto "Portiere dichiarato", iniziato in v1.844 e proseguito su 4 fasi distinte, ciascuna verificata prima di passare alla successiva.

**Condizione precisa concordata con Alby** per questa fase: menzionare il fatto SOLO quando un giocatore **Portiere di ruolo** gioca una partita dove la sua squadra è dichiarata **"a turno"** (non un altro portiere specifico) **E** in quella partita ha fatto gol, assist, o sbagliato un rigore — un segnale genuino che probabilmente quel giorno non era lui in porta. Esplicitamente escluso il caso in cui un altro portiere è dichiarato specificamente (in quel caso sappiamo per certo che ha giocato fuori, non è una sorpresa).

**Nuova funzione condivisa** `_countPortiereFuoriRuoloAmbiguo(p, matches)`, usata sia dal commento post-partita sia dall'Identikit AI:
- Nel **commento post-partita**: verifica la condizione per la partita specifica appena giocata (usando `matchPortiereDichiarato.value` e `playerStats.value`, i dati live dell'inserimento in corso), aggiunge una riga "Portiere in campo aperto" ai dati passati all'AI, con istruzione di raccontarlo con un tocco scherzoso solo se presente.
- Nell'**Identikit AI**: conta quante volte è successo nell'INTERA stagione (usando `groupMatches.value`, i dati salvati), aggiunge un campo `volte_fuori_porta_con_contributo` al profilo del giocatore inviato all'AI, con istruzione di menzionarlo come spunto ironico solo se presente.

**Verifica pre-consegna**: `node --check` OK al primo colpo (changelog scritto evitando apostrofi); bilanciamento `<div>` coerente; **testati con Puppeteer tutti i casi limite**: partita "a turno" con contributo offensivo → conta; partita con lui stesso dichiarato specificamente portiere → NON conta (dichiarazione specifica, non ambigua, anche se il dichiarato è lui); partita con un altro portiere specifico dichiarato → NON conta (sappiamo per certo); partita "a turno" ma senza contributo → NON conta; un giocatore che non è Portiere di ruolo → sempre 0, qualunque cosa succeda.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.848→v1.849).

---

## v1.848 — 2026-08-13 — Fix: modifica portiere in una partita esistente non veniva salvata

Alby ha segnalato: modificando una partita (quella dove JJ Simy aveva fatto il portiere senza subire gol) per correggere il campo, salvando e riaprendo, il campo tornava sempre "A turno" — la modifica sembrava non avere effetto.

**Causa**: `saveEditMatch()` costruisce l'oggetto per `db.matches.update()` elencando ogni campo **a mano**, non con uno spread generico dell'oggetto — scelta intenzionale documentata nel codice per non perdere le sostituzioni per infortunio a ogni modifica. `portiereDichiarato` non era mai stato aggiunto a questa lista quando introdotto in Fase 1 — quindi qualunque scelta fatta nel form di modifica veniva silenziosamente scartata al salvataggio, e la partita nel database restava con il valore precedente (spesso assente o vuoto, da cui il fallback "A turno" alla riapertura).

**Fix**: aggiunto `portiereDichiarato: m.portiereDichiarato || {A:null,B:null}` alla lista esplicita.

**Nota tecnica scoperta durante l'indagine**: il modal di modifica usa `null` direttamente per "A turno" (non la stringa sentinella `__turno__` usata nei form delle partite nuove) — nessuna conversione aggiuntiva necessaria in questo punto, a differenza di `saveMatch()`.

**Scoperta collaterale**: il bottone "✏️ Modifica" per le partite in Inspector chiama una funzione (`openEditor`) che non è definita da nessuna parte nel file — probabilmente già non funzionante da prima, indipendente da questo lavoro. Non toccato in questa consegna (Alby non ha usato quel percorso), segnalato per una sessione futura se necessario.

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; **test end-to-end con Puppeteer** che replica esattamente il flusso reale: partita salvata senza il campo → apertura modifica (fallback "A turno" corretto) → impostazione di un portiere specifico con valori realistici (`playerId`/`null`, non la stringa sentinella) → salvataggio → **lettura diretta dal database** (non dallo stato in memoria, per essere sicuri) → riapertura → il valore scelto risulta correttamente persistito e non torna più ad "A turno".

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.847→v1.848).

---

## v1.847 — 2026-08-13 — Fix Clean Sheet (partite vecchie) + Inspector v1.3

**Domanda di Alby dopo aver modificato una partita** ("devo ricalcolare le statistiche?") ha portato a scoprire un'incoerenza reale nel comportamento di Clean Sheet.

**Confermato via codice** (nessuna supposizione): Clean Sheet e Overall non vengono mai salvati — sempre calcolati dal vivo dalle partite reali ogni volta che si apre Statistiche. Nessun ricalcolo manuale è mai necessario, in nessuna circostanza. Confermato anche che `portiereDichiarato` viene salvato sia nel JSON locale sia sincronizzato su Firebase (incluso automaticamente in `syncToCloud`, che esclude solo i PNG dal payload).

**Il bug**: le partite VECCHIE (senza il campo `portiereDichiarato`, salvate prima di questa funzionalità) assegnavano il clean sheet a **chiunque fosse in squadra** se la squadra aveva subito 0 gol — anche a un attaccante. Le partite NUOVE con "a turno" invece non assegnavano il clean sheet a nessuno, per la stessa identica situazione (non sappiamo chi era davvero in porta). Due comportamenti diversi per lo stesso caso.

**Diagnosi concreta**: Alby ha notato che un giocatore (Diego) mostrava un Clean Sheet inatteso — confermato trattarsi di una partita più vecchia con la sua squadra a porta inviolata, non della partita appena modificata (dove aveva subito 2 gol e correttamente non prendeva il clean sheet).

**Soluzione proposta da Alby**: valorizzare "a turno" su tutte le partite vecchie esistenti (migrazione dati). **Soluzione alternativa proposta e adottata**, equivalente ma senza toccare alcun dato: rimosso il controllo speciale `if ('portiereDichiarato' in m)` in `calcCleanSheets` — l'accesso opzionale (`?.`) ora tratta il campo assente esattamente come `{A:null,B:null}` ("a turno"), stesso risultato della migrazione ma un solo punto di codice invece di migliaia di record da toccare. Comportamento ora identico a `_splitMatchesByRuolo` (Fase 3, Overall), che già trattava il campo assente allo stesso modo.

**Effetto**: i conteggi Clean Sheet storici di alcuni giocatori scenderanno (quelli che beneficiavano della vecchia logica permissiva). Nessuna azione richiesta da Alby — cambio automatico al prossimo caricamento di Statistiche.

**Verificato con Puppeteer** lo scenario esatto descritto da Alby: Diego (partita nuova con 2 gol subiti + partita vecchia senza il campo con squadra a 0 gol) → 0 clean sheet dopo il fix (era 1 prima); JJ Simy (partita nuova dichiarata, 0 gol subiti) → 1 clean sheet, invariato.

**Inspector v1.3**: aggiunto un badge nella vista Partite che mostra chi è dichiarato portiere per ciascuna squadra ("🧤 A: JJ Simy · B: a turno"), o un badge di avviso "🧤 portiere non dichiarato (partita vecchia)" per le partite senza il campo — utile proprio per verificare casi come questo in futuro senza dover incrociare i dati a mano. Testata la logica del badge sui 4 scenari possibili (vecchia, entrambe dichiarate, entrambe a turno, mista).

**Verifica pre-consegna**: `node --check` OK al primo colpo (changelog scritto evitando apostrofi, per non ripetere l'errore di escape delle volte precedenti); bilanciamento `<div>` coerente su entrambi i file; test mirati con Puppeteer sullo scenario reale di Alby.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.846→v1.847); `firebase-inspector.html`, `inspector-version.json` (v1.2→v1.3).

---

## v1.846 — 2026-08-13 — Portiere dichiarato (Fase 3 di 4): Overall pesato per chi gioca più ruoli

**Il problema tecnico centrale**: `overallScoreBreakdown` (la funzione OVR) non ricalcola le statistiche dalle singole partite — legge i totali già aggregati del giocatore (`p.goalTotali`, `p.mediaVoto`, ecc., calcolati su *tutte* le sue partite). Per calcolare un OVR "da portiere" e uno "da movimento" separati, servivano prima due mini-set di statistiche aggregate distinte, uno per ogni sottoinsieme di partite.

**Domanda di Alby durante la discussione del piano**: quando un Portiere di ruolo gioca fuori porta, con quale formula si calcolano quelle partite? Nessuna formula "movimento generica" esisteva esplicitamente — ma verificando il codice, si è scoperto che **"Jolly" è già un ruolo anagrafico esistente nell'app**, e i giocatori Jolly cadono già oggi nel ramo generico gol+assist (lo stesso di Attaccante/Centrocampista, nessun `else if` dedicato). Soluzione naturale: le partite fuori ruolo di un portiere usano la formula Jolly — coerente con come i Jolly sono già trattati ovunque nell'app, nessuna formula nuova da inventare.

**Implementato**:
- `_splitMatchesByRuolo(p, matches)`: divide le partite di un giocatore in due gruppi (portiere/movimento) usando `portiereDichiarato`. Dichiarazione specifica (un giocatore preciso) → certezza; dichiarazione ambigua ("a turno" o partita vecchia senza il campo) → conta come ruolo abituale del giocatore (confermato da Alby).
- `_computeSubsetStats(p, subsetMatches)`: ricostruisce gol/assist/autogol/uomo partita/punti/voto medio/rigori da un sottoinsieme di partite, leggendo i dati grezzi per-partita (`statisticheGiocatori`).
- `overallScoreBreakdown` ora rileva se un giocatore ha partite in **entrambi** i gruppi: se sì, calcola due OVR separati (ricorsione con flag `_skipSplit` per evitare loop infiniti) e fa una media pesata sul numero di partite di ciascun gruppo. Se il giocatore ha partite in un solo gruppo, il comportamento è **identico a prima** (bypass completo del nuovo codice) — zero rischio di regressione per chi non cambia mai ruolo.
- Nuovo campo `misto` nel breakdown restituito, usato dal template per mostrare, solo quando presente: *"⚖️ OVR misto: X partite da Portiere (N), Y da Jolly (M) — media pesata sul numero di partite"* nella riga espandibile "Come si calcola l'Overall" già esistente in Statistiche.

**Verifica pre-consegna**: `node --check` OK (corretto un altro errore di escape negli apostrofi del changelog — sempre lo stesso tipo di errore, nonostante la nota in memoria); bilanciamento `<div>` coerente; **testato con Puppeteer** uno scenario realistico (Diego, portiere di ruolo, 5 partite da portiere + 5 fuori ruolo): split corretto (5/5), OVR parziali calcolati (79 da Portiere, 74 da Jolly), media pesata corretta (76.5 → 77 arrotondato); **verificata la non-regressione** con un giocatore puro portiere (10/10 partite): bypassa completamente il ramo misto, nessuna differenza rispetto a prima; **verificato visivamente** nella UI reale che l'indicatore "OVR misto" compare con il testo e i numeri corretti.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.845→v1.846).

---

## v1.845 — 2026-08-11 — Portiere dichiarato (Fase 2 di 4): reso obbligatorio + fix Clean Sheet + nuova classifica

**Nota su questa voce**: scritta a posteriori — il lavoro era stato completato nella sessione ma non ancora consegnato/documentato quando la conversazione ha avuto un'interruzione. Verificato tutto da capo (sintassi, bilanciamento tag, test funzionali mirati) prima di questa consegna, per sicurezza, non essendoci memoria diretta dei test originali.

**Decisione di Alby**: la dichiarazione del portiere (Fase 1, v1.844) passa da opzionale a **obbligatoria** per le partite nuove. Il campo parte sempre vuoto (non pre-selezionato), "A turno" è la prima opzione disponibile nella lista ma va comunque scelta attivamente, e il salvataggio si blocca finché non è selezionata per entrambe le squadre. Le partite già esistenti (senza il campo) non vengono toccate — nessun impatto retroattivo sullo storico.

**Fix Clean Sheet** (`calcCleanSheets`): prima contava chiunque fosse in squadra con la porta a zero, indipendentemente da chi avesse davvero giocato in porta. Ora, per le partite NUOVE (che hanno il campo `portiereDichiarato`), conta solo se il giocatore è esattamente quello dichiarato per quella squadra — "a turno" non assegna il clean sheet a nessuno (decisione esplicita di Alby: "non sappiamo chi era davvero in porta"). Le partite VECCHIE (senza il campo) mantengono la vecchia logica invariata, per non alterare di colpo lo storico.

**Nuova classifica "Clean Sheet"** nelle Statistiche, con lo stesso bottone di condivisione (📤) delle altre classifiche.

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` coerente; testato con Puppeteer: (1) `saveMatch()` bloccato correttamente se il portiere non è dichiarato per entrambe le squadre; (2) `calcCleanSheets` su una partita NUOVA assegna il clean sheet SOLO al portiere dichiarato (non a un compagno di squadra qualsiasi); (3) `calcCleanSheets` su una partita VECCHIA (senza il campo) mantiene la vecchia logica invariata; (4) la voce "Clean Sheet" è presente nel DOM della vista Statistiche.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.844→v1.845).

---

## v1.844 — 2026-08-11 — Nuova feature: "Portiere dichiarato" (Fase 1 di 4) + discussione Achievement

Sessione dedicata a due grandi discussioni di design (Achievement/badge giocatori, e "portiere che gioca fuori"), con la seconda arrivata a una prima implementazione concreta.

### Achievement/badge per giocatori — discussione, non ancora implementato

Alby ha proposto un sistema di achievement (es. "chi arriva a 5 gol", "5 vittorie"). Discusso a fondo prima di scrivere codice:
- **Portata**: badge sia di stagione sia di carriera (carriera = aggregando anche le stagioni archiviate, dato già disponibile via `currentGroupArchivedSeasons`)
- **Celebrazione**: proposta e accettata la combinazione popup immediato (per chi salva il risultato) + card rotativa nel carosello home (per tutto il gruppo), in stile Identikit AI — non fissa, "gira" nel mazzo di card come le altre
- **Achievement scartati per impossibilità tecnica**: "primo gol della storia del gruppo" non è determinabile senza un minutaggio dei gol (non esiste oggi) — segnato come feature separata futura ("minutaggio gol opzionale"), che se implementata in seguito sbloccherebbe achievement legati all'ordine
- **Retroattività**: achievement già raggiunti al momento del lancio si sbloccano silenziosamente (nessuna celebrazione), solo i superamenti da quel momento in poi festeggiano
- **Dipendenza scoperta**: il Clean Sheet per portieri richiede prima di sapere con certezza chi ha giocato in porta in ogni partita — da cui la feature "Portiere dichiarato" qui sotto, promossa a prerequisito
- Domanda aperta non ancora risolta: se un giocatore lascia il gruppo, i suoi achievement di carriera restano visibili da qualche parte?

### Portiere dichiarato — Fase 1 di 4: dati e interfaccia

**Problema**: oggi Clean Sheet e Overall calcolano tutto in base al ruolo anagrafico fisso del giocatore (`p.ruolo`) — se un portiere gioca eccezionalmente fuori (o viceversa), le statistiche non lo sanno.

**Modello dati deciso con Alby**: dichiarazione **opzionale, per squadra, per partita** — non un flag per singolo giocatore con default automatico. Se non dichiarata per una squadra, significa "portiere a turno": nessuno prende il clean sheet quella partita per quella squadra (deciso esplicitamente da Alby: "nessuno prende il clean sheet, non sappiamo chi era davvero in porta"), e l'Overall ricade sul comportamento di oggi (ruolo anagrafico). Se dichiarata, quel giocatore specifico è il portiere per quella partita — tutti gli altri della sua squadra sono "fuori ruolo" per quella partita.

**Implementato in questa fase**:
- Nuovo campo `match.portiereDichiarato: {A: playerId|null, B: playerId|null}`
- Nuovo stato reattivo `matchPortiereDichiarato`, azzerato a ogni nuova partita in `_initMatchData`
- Interfaccia (2 menu a tendina, uno per squadra, opzione di default "A turno") inserita in tutti i punti necessari: la view `newmatch` (che serve SIA "Tutti Insieme" SIA "Vota con gli amici", essendo la stessa identica view differenziata solo da un flag — scoperta utile che ha dimezzato il lavoro), la view `stepbystep` ("Uno alla Volta"), e il modal "Modifica Partita"
- Salvataggio: aggiunto in `saveMatch` (nuove partite) e già gestito da `saveEditMatch` senza codice aggiuntivo (usa una clonazione generica dell'intero oggetto partita in modifica)
- **Fallback per partite salvate prima di questa feature**: `openEditMatch` inizializza il campo mancante a `{A:null, B:null}` ("a turno"), così l'interfaccia di modifica ha sempre un oggetto valido

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; **testato end-to-end con Puppeteer**: binding dei menu a tendina (selezione aggiorna correttamente lo stato), salvataggio di una nuova partita (il campo arriva correttamente nell'oggetto finale), apertura di una partita "vecchia" senza il campo (fallback corretto a "a turno" per entrambe le squadre), modifica e salvataggio di una partita esistente (il nuovo valore viene persistito correttamente). Verificato anche visivamente con screenshot che il blocco si integri bene nelle due view principali, senza ingombro eccessivo.

**Prossime fasi** (in ordine): 2) fix del calcolo Clean Sheet (oggi non controlla il ruolo davvero giocato) + aggiunta classifica Clean Sheet in Statistiche (richiesta separata di Alby); 3) calcolo Overall pesato per chi ha giocato più ruoli nella stessa stagione/carriera; 4) integrazione con Identikit AI e commento AI post-partita.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.843→v1.844).

---

## v1.843 — 2026-08-10 — Card condivisibili: 7 nuovi tipi (11 etichette) + redesign "Il Gruppo nel Tempo"

Confermato da Alby: dopo un'archiviazione pulita fatta con la v1.842, tutto funziona correttamente (card tutorial, "Nuova Stagione", nessuna card portiere/AI stantia). Sessione dedicata a estendere ulteriormente la condivisibilità e sistemare un problema di layout segnalato con screenshot.

**Card condivisibili — richiesta di 11 etichette da Alby, mappate a 7 tipi distinti nel codice**:
- Squadra Perfetta del Momento → `dreamteam`
- Testa a Testa → `h2hCard`
- Trending Ora → `trend`
- I Fantasmi del Gol → `fantasma`
- Forma Recente → `forma`
- Pronostico (Disastro Annunciato + Previsione Assurda, stesso tipo) → `pronoMini`
- Crisi di Forma + Cronaca Top Scorer + Il Guascone Striscia Positiva (stesso tipo, differenziate solo da label/kicker) → `cronaca`
- Record Personale → `record`

Bottone 📤 aggiunto a tutti e 7, foto convertite al metodo `background-image` + `_avatarPhotoUrl()` già collaudato (dove presenti, incluse le card con 2 foto come `duel`/`h2hCard`/`forma`). **Verificato con Puppeteer** su tutti e 8 i tipi (incluso `assenza` già fatto in precedenza) con foto di test rettangolare: PNG generati correttamente, nessuna foto schiacciata, nessun errore.

**Redesign "Il Gruppo nel Tempo" (`anniversary`)**, su segnalazione con screenshot di Alby: mancava la filigrana (aggiunta una torta 🎂 in trasparenza in basso a destra) e il testo scrollabile aveva pochissimo spazio a disposizione (il blocco superiore — emoji grande + titolo + data impilati verticalmente, poi 3 box statistiche — occupava troppa altezza). Ridisegnato più compatto: emoji e data ora affiancate su una riga sola invece che impilate, statistiche più piccole — lo spazio risparmiato va automaticamente al box di testo sottostante (che si espande via flex). **Verificato visivamente** con screenshot catturato tramite lo stesso meccanismo del bottone di condivisione (più affidabile di uno screenshot diretto della pagina, che risente della posizione del carosello).

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; tutti i nuovi tipi testati singolarmente.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.842→v1.843).

---

## v1.842 — 2026-08-10 — Card portiere a stagione zero + card "Nuova Stagione" finalmente visibile e ridisegnata

Alby ha allegato uno screenshot mostrando, dopo un'archiviazione con card tutorial disattivate, la card "Scorpione è il portiere titolare con 0.00 pts/g" — che non doveva esserci a zero partite. Ha anche segnalato di non aver mai visto la card "Nuova Stagione" nonostante l'aggiornamento.

**Bug 1 — card portiere a stagione zero**: nella generazione delle card statistiche home (riga ~19072), il codice per "portiere titolare" filtrava i giocatori SOLO per ruolo (`p.ruolo==='Portiere'`), senza il controllo `partiteTotali>0` presente in TUTTE le altre card statistiche simili appena sopra (assist, uomo partita, presenze...). Il ruolo di un giocatore non viene azzerato dall'archiviazione (solo le statistiche lo sono), quindi la card si generava sempre, con dati a zero. Corretto aggiungendo lo stesso controllo già presente altrove.

**Bug 2 — card "Nuova Stagione" mai vista**: dipendeva da `seasonSummarySnapshot`, popolato solo se il Riepilogo Stagione viene generato con successo (richiede AI configurata, può fallire o essere saltato) — un segnale inaffidabile per "questo gruppo ha già archiviato". Sostituito con `currentGroupArchivedSeasons`, che si popola sempre in `loadGroupData()` indipendentemente dall'AI.

**Redesign richiesto da Alby**: aggiunta una filigrana (🌱, tema "nuovo inizio"), bagliore sull'icona 🎉, e il testo ora include il messaggio sulle card AI che torneranno dopo le prime partite. Testo accorciato dopo aver scoperto (con uno screenshot ritagliato esattamente sui 320px reali della card) che la versione più lunga usciva dai bordi — questa card non ha lo scroll interno come le altre card AI, quindi il testo deve stare in uno spazio fisso.

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; testata la funzione `_buildTutorialOnlySlides()` con `currentGroupArchivedSeasons` popolato ma `seasonSummarySnapshot` assente (lo scenario che prima falliva) — card generata correttamente; verificato visivamente con screenshot ritagliato sulle dimensioni esatte della card che il testo ora sta comodamente nello spazio disponibile.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.841→v1.842).

---

## v1.841 — 2026-08-10 — TrashTalk, Pronostico, Hall of Fame: stesso problema degli Identikit AI, ora corretto

Alby ha verificato con l'Inspector dopo il fix v1.840 (azzeramento Identikit AI) e notato che TrashTalk **non** si era azzerato, mentre i soprannomi sì. Domanda concreta e verificabile — indagine invece di supposizioni.

**Causa TrashTalk**: usa un meccanismo di validità diverso da quello dei soprannomi — un flag a **TTL calendario** (tempo trascorso), non legato al numero di partite. Il fix v1.840 copriva solo il pattern "soglia partite" (soprannomi), non questo. La cache (`amicifc_tt_{groupId}` in locale, `aiCards/trashTalk/{groupKey}` su Firebase) restava quindi "valida" secondo il proprio TTL e veniva ricaricata con contenuto della stagione appena archiviata.

**Stesso identico problema trovato per altre due card AI**, verificate proattivamente per completezza:
- **Pronostico**: stesso pattern (TTL 7 giorni), stessa correzione.
- **Hall of Fame del mese corrente**: cache per mese (`amicifc_hof_YYYY-MM`) — normalmente si aggiorna da sola al cambio di mese, ma se si archivia a metà mese la cache di quel mese specifico potrebbe ancora referenziare partite appena eliminate. Azzerato SOLO il mese corrente al momento dell'archiviazione — tutti i mesi passati restano intatti (vedi risposta a domanda 5 di Alby, sotto).

**Fix**: tutte e 3 le card seguono ora lo stesso pattern già collaudato per gli Identikit AI — azzeramento locale (ref in memoria + localStorage) e su Firebase (scrittura `null` sul path dedicato), applicato durante ogni archiviazione.

**Verifica pre-consegna**: `node --check` OK al primo colpo; bilanciamento `<div>` coerente; testata la logica di azzeramento con un mock completo di tutte e 3 le cache popolate con dati "vecchi" prima del reset, confermato lo stato vuoto/nullo dopo.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.840→v1.841).

---

## v1.840 — 2026-08-10 — Identikit AI congelati dopo archiviazione: trovato e corretto (domanda di Alby)

**Chiarimento sul fix v1.839**: Alby ha testato di nuovo e visto lo stesso problema — ma riaprendo un gruppo che aveva già archiviato PRIMA di installare v1.839. Il fix scatta solo al MOMENTO di una nuova archiviazione, non retroattivamente sui gruppi già archiviati con una versione precedente. Non era un bug nuovo, solo un test su uno stato "congelato" da prima.

**La domanda più interessante di questa sessione**: Alby ha notato, ragionando in autonomia, che gli Identikit AI di un gruppo che riprende da un'archiviazione mostrano contenuti della stagione passata, e si è chiesto per quanto tempo — stimando "circa 4 giornate" in base alla soglia normale di rigenerazione.

**Indagine**: la soglia di rigenerazione (`_generateNicknames`, riga ~13814) confronta `partiteTotali` correnti con `partiteAl` (il numero di partite al momento dell'ultima generazione, salvato nella cache). L'archiviazione azzera `partiteTotali` a 0 ma **non tocca** la cache dei soprannomi — quindi `partiteAl` resta il vecchio valore alto (es. 10). La differenza `partiteTotali_nuovo - partiteAl_vecchio` diventa un numero NEGATIVO, che non raggiunge mai la soglia di 4 richiesta per rigenerare. **La realtà è peggiore della stima di Alby**: non 4 giornate, ma potenzialmente MAI entro la stagione (servirebbero 14+ partite per un giocatore che aveva partiteAl=10, non 4).

**Ulteriore complicazione trovata**: anche il bottone manuale "Azzera e Rigenera" esistente non risolverebbe subito il problema se chiamato appena dopo un'archiviazione — nessun giocatore avrebbe ancora `partiteTotali>=3` (soglia minima di eleggibilità), quindi la rigenerazione non produrrebbe nulla, e i vecchi dati resterebbero su Firebase pronti a "resuscitare" al sync successivo (stesso meccanismo già visto con le partite).

**Fix**: l'archiviazione ora azzera esplicitamente la cache Identikit AI (`aiNicknames`) sia in locale sia su Firebase (path dedicato `aiCards/soprannomi/{groupKey}`, scrittura `null` per cancellare il nodo) — la nuova stagione riparte con Identikit tutti da generare, come per un gruppo nuovo.

**Verificato che altre card AI NON hanno lo stesso problema**: TrashTalk è legata a partite specifiche (eliminate durante l'archiviazione, si risolve da sé); Giocatore/Peggiore del Mese è basata sul mese corrente (`YYYY-MM`), non su un contatore cumulativo di partite — si aggiorna naturalmente col passare del tempo.

**Verifica pre-consegna**: `node --check` OK al primo colpo (scritto il changelog evitando apostrofi problematici, seguendo la lezione delle volte precedenti); bilanciamento `<div>` coerente; verificata la logica di azzeramento con un test mirato.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.839→v1.840).

---

## v1.839 — 2026-08-10 — Trovata la vera causa del bug "card AI dopo l'archiviazione"

Alby ha segnalato di nuovo (con screenshot: "Identikit AI · Gatto" comparsa sulla home dopo un'archiviazione di test) che il bug persisteva nonostante il fix v1.837. Quel fix (guardia mancante nel "riprova tra 1s" di `_heroLaunch()`) era corretto ma **non era la causa completa** — c'era un problema più a monte.

**Vera causa**: `tutorialEnabled` è un'impostazione **globale** (non per gruppo, non per stagione), salvata in localStorage. Viene disattivata **automaticamente** non appena viene inserita la prima partita in un gruppo (riga ~14898: `if (_wasFirstMatchForTutorial) tutorialEnabled.value = false;`). Se un gruppo ha già giocato partite prima di archiviare una stagione — come nel test "Calcetto Test Arc" di Alby — `tutorialEnabled` è già `false` da tempo. Dopo l'archiviazione (partite azzerate a 0), il controllo `!groupMatches.value.length && currentGroup.value && tutorialEnabled.value` in `_heroLaunch()` non scattava MAI, perché `tutorialEnabled` restava `false` — quindi la home cadeva nel ramo che mostra le card AI (stantie, della stagione appena archiviata) invece delle tutorial.

**Fix**: l'archiviazione ora **riattiva esplicitamente** `tutorialEnabled.value = true` prima di richiamare `_heroLaunch()` — semanticamente corretto, dato che archiviare è concettualmente "si riparte da zero", quindi la guida tutorial deve tornare a mostrarsi.

**Verifica pre-consegna**: `node --check` OK (corretto ancora un errore di escape negli apostrofi del changelog — terza volta che capita, aggiunta una nota permanente in memoria per evitarlo in futuro). Testato con Puppeteer **end-to-end nello scenario esatto di Alby**: gruppo con `tutorialEnabled=false` pre-esistente, card AI stantia (`nickCard`) già presente in `_heroCards`, zero partite — dopo aver simulato la sequenza esatta aggiunta all'archiviazione (`tutorialEnabled.value=true` poi `_heroLaunch()`), la home mostra **15 card, tutte e sole di tipo tutorial** (`welcome`, `manualCard`, `tutorial`×13) — la card AI stantia non compare più.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.838→v1.839).

---

## v1.838 — 2026-08-10 — Fix importante: foto giocatori schiacciate in 12 tipi di card condivisibili

Alby ha segnalato con screenshot che la foto di "Giocatore del Mese" risultava schiacciata nel PNG condiviso. Avevo frainteso in un primo momento (pensavo si riferisse alla card "manca da 3 partite"/"Fantasmi del Gol") — chiarito che si trattava di un problema distinto: il fix delle foto fatto in v1.833 copriva **solo** Overall Rating e Classifiche (le uniche due card con layout "podio" a 3 posizioni), non le altre card con una singola foto o coppia di foto.

**Causa**: le altre 12 card condivisibili usavano ancora `<img style="object-fit:cover">` per la foto giocatore — lo stesso identico problema di `html2canvas` già risolto per Overall Rating/Classifiche, mai esteso al resto.

**Fix**: convertite tutte le foto rimaste nelle card condivisibili (15 foto totali in 12 tipi di card: `stat`, `duel` ×2, `story` ×2, `news`, `newsGoals` marcatore, `trashTalk`, `hallFame`, `hallShame`, `nickCard`, `bilancia` ×2, `infortunio`, `assenza`) allo stesso metodo già collaudato: `background-image` invece di `<img object-fit:cover>`, tramite la funzione condivisa `_avatarPhotoUrl()` già esistente (usata per Overall Rating/Classifiche), passando oggetti `{foto, uid}` costruiti al volo per i campi con nomi diversi (es. `fotoA`/`uidA`, `foto2`/`uid2`).

**Verifica pre-consegna**: `node --check` OK (corretto anche qui un errore di escape negli apostrofi, come già capitato in precedenza — da tenere a mente per il futuro); bilanciamento `<div>` coerente; testato con Puppeteer con una foto rettangolare disegnata apposta (testo "TEST" leggibile) su tutte e 12 le card: **PNG generato correttamente per tutte, nessuna foto più schiacciata, tutte perfettamente ritagliate in cerchio** (o quadrato per "Chi l'ha visto", come da design).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.837→v1.838).

---

## v1.837 — 2026-08-10 — 5 fix/richieste: Chi l'ha visto, testo tagliato nella condivisione, bug post-archiviazione

Cinque richieste di Alby in un'unica sessione, gestite con cautela dato lo storico recente in quest'area:

**1) Emoji Pronostico "previsione assurda"**: cambiata da 🚄 (pendolino) a 🔮 (sfera di cristallo), con effetto di bagliore pulsante animato (`@keyframes crystal-glow`). Applicato con sicurezza solo a questo sottotipo specifico, l'unico senza foto giocatore (quindi isolabile senza toccare gli altri tipi di pronostico).

**2) Bug post-archiviazione — card AI/giocatori comparivano insieme alle tutorial**: individuato nel "riprova tra 1 secondo" di `_heroLaunch()` (per quando le card AI non sono ancora pronte al primissimo avvio) — quel ramo NON ricontrollava lo scenario "zero partite" prima di mostrare le card AI arrivate nel frattempo. Gli altri 2 punti che scrivono `_heroCards.value` (watcher su `_heroRawData`, refresh periodico 45min) avevano già questa guardia da fix precedenti (18/7 e 6/8/2026) — questo era l'unico punto rimasto scoperto. Estratta la costruzione delle tutorial slides in `_buildTutorialOnlySlides()`, condivisa tra il ramo diretto e il retry, per evitare che si disallineino di nuovo in futuro. **Verificato**: chiamata diretta della funzione con `currentGroup` impostato produce sempre e solo card `welcome`/`manualCard`/`tutorial` (mai tipi AI/giocatori) — 15 card generate, tutte dei tipi attesi.

**3) Card "manca da 3 partite" — foto sempre silhouette + redesign "Chi l'ha visto"**: analisi del codice non ha trovato un bug nel passaggio della foto (stesso campo `p.foto` usato con successo da molte altre card, es. capocannoniere) — ipotesi più probabile: coincidenza dei dati, i giocatori che mancano spesso alle partite tendono a essere anche i meno attivi nell'app (mai caricata una foto). Creato un tipo di card dedicato (`assenza`, prima era il generico `news`) con tema "poster persona scomparsa": foto in bianco e nero/seppia, cornice tratteggiata, filigrana "?" gigante, header "🕵️ CHI L'HA VISTO? · ASSENTE DAL CAMPETTO". Bottone di condivisione incluso.

**4) Bottone di condivisione mancante sulla card "Bilancia"**: aggiunto (stesso meccanismo sicuro già in uso).

**5) Testo tagliato + foto schiacciata nel PNG condiviso (card con scroll interno)**: la causa era che `html2canvas` cattura solo la porzione VISIBILE del box di testo (altezza fissa con scroll). Riscritta `shareHeroCardPNG`: invece di catturare l'elemento live nel carosello (rischioso — potrebbe interferire con swipe/animazioni in corso, esperienza già fatta in quest'area), clona l'elemento **fuori schermo** (`position:fixed;left:-9999px`), rimuove il vincolo di altezza/scroll SOLO sui box di testo del clone (`.hc-scroll-box`), aspetta due frame per il layout, cattura il clone, poi lo rimuove sempre (anche in caso di errore, tramite `finally`). L'elemento originale nel carosello non viene mai toccato. **Scoperta utile**: questo fix risolve ANCHE il problema della foto schiacciata — non era un bug separato di `object-fit`, ma un effetto collaterale dello stesso box compresso che disturbava il calcolo del layout flessibile. Verificato con testo forzatamente lungo (6 ripetizioni) su Identikit AI: testo completo nel PNG, foto perfettamente circolare. Verificato anche che condivisioni ripetute (5 di fila) non lascino cloni residui nel DOM, e che l'app resti reattiva con rotazioni automatiche del carosello.

**Verifica pre-consegna complessiva**: `node --check` OK (corretto anche un mio errore di escape negli apostrofi del changelog, trovato prima della consegna); bilanciamento `<div>` coerente; tutti i nuovi tipi/fix testati singolarmente con Puppeteer; nessun errore in console; app stabile.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.836→v1.837).

---

## v1.833 — 2026-08-10 — Foto ritagliate male nel PNG condiviso: risolto (e nuovo indizio importante sul bug dei ReferenceError)

**Segnalazione di Alby** (con screenshot): frecce ok, bottone di condivisione ok, ma le foto dei giocatori nel PNG condiviso (Overall Rating / Classifiche) a volte venivano ritagliate male.

**Causa**: `html2canvas` non gestisce in modo affidabile `<img style="object-fit:cover">` — a volte inquadra la foto in modo diverso da come appare davvero nell'app dal vivo.

**Primo tentativo, scartato**: `foreignObjectRendering:true` (opzione di html2canvas che delega il rendering al motore nativo del browser via SVG `<foreignObject>`, che rispetta `object-fit` correttamente in teoria) — **ma produceva un PNG completamente bianco** in questo ambiente, sia con foto di rete che con foto `data:` locali. Scartato subito, troppo rischioso per la produzione.

**Soluzione adottata**: sostituito `<img object-fit:cover>` con `background-image` + `background-size:cover` sui 3 avatar del podio (Overall Rating e Classifiche) — pattern molto più affidabile con `html2canvas`. Nuova funzione `_avatarPhotoUrl(p)`.

**Nuovo indizio importante sul bug dei ReferenceError ricorrente in questo progetto**: la nuova funzione, pur verificata presente e corretta in `setupState` a runtime (controllato direttamente con un test mirato), dava lo stesso `ReferenceError` già visto con `_heroSlideRef` — **anche usandola dentro una concatenazione di stringa nel `:style`, lo stesso identico pattern già collaudato e funzionante altrove nel file per `heroLightBg`**. Questo esclude alcune ipotesi precedenti (non è specifico ai `:ref`, non è specifico al restituire un oggetto invece di una stringa) — il fenomeno sembra legato più genericamente a **funzioni aggiunte di recente e usate in binding dinamici del template** (`:ref`, `:style`), indipendentemente dalla sintassi esatta. Causa di fondo ancora non identificata con certezza.

**Soluzione pratica, sicura in questo caso**: esposizione anche su `window` (stesso pattern già usato per `_heroSlideRef`). A differenza del caso che causò il blocco totale dell'app in v1.826 (`_heroAutoScroll`, che scriveva su un ref reattivo usato in un `v-if`), qui è sicuro: `_avatarPhotoUrl` è una funzione **pura** (nessuna scrittura su stato reattivo, restituisce solo una stringa), quindi non può innescare nessun ciclo di re-render.

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` coerente; testato con Puppeteer con foto di test appositamente disegnata (testo "TOP/FACCIA/BOTTOM" su un rettangolo verticale, per vedere chiaramente il ritaglio) — **confermato visivamente che il ritaglio ora è centrato e coerente su tutti e tre gli avatar** (oro/argento/bronzo); nessun errore in console; app rimasta reattiva per 10+ secondi con rotazioni automatiche del carosello tra card `ovr3` e `podio3`.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.832→v1.833).

---

## v1.830-v1.832 — 2026-08-10 — Rifinitura freccia scroll + bottone condivisione finalmente risolto

Dopo la consegna della v1.829 (indicatore scroll senza `:ref`, vedi voce precedente), Alby ha confermato **l'app non si blocca più** — il nuovo approccio ha funzionato. Tre rifiniture rapide con feedback diretto di Alby:

**v1.830**: il badge circolare attorno alla freccia sembrava un bottone premibile (non lo è, solo un indicatore). Tolto il cerchio, sostituita la singola freccia con una doppia freccia disegnata in puro CSS (bordi ruotati 45°, nessun font di icone nel progetto), animazione a cascata.

**v1.831**: Alby segnalava che si vedeva solo una freccia, non due. Causa: l'animazione faceva sparire le frecce a turno (fade in/out sfalsato), raramente visibili insieme. Cambiata l'animazione a "sempre visibili con rimbalzo leggero" (opacità minima .5 anche a riposo) e aumentata la distanza tra le due — verificato con screenshot ravvicinato 3x che ora si leggono chiaramente come due frecce distinte.

**v1.832**: due fix — (1) la freccia più bassa si sovrapponeva ai puntini del carosello, alzato il contenitore da `bottom:12px` a `bottom:22px`; (2) **finalmente risolto il bug storico "Card non trovata"** sul bottone di condivisione (📤), presente fin dalla v1.822 e mai davvero risolto (i tentativi precedenti con `:ref`/`window` avevano causato il blocco totale dell'app in v1.826). Stesso approccio sicuro validato per l'indicatore scroll: rimosso `_heroSlideEls` e il suo `:ref`, sostituito con un data-attribute statico (`data-hero-slide-idx`) su ogni slide, cercato via `document.querySelector` al momento del click — nessun `:ref`, nessun rischio di loop reattivo.

**Verifica pre-consegna (v1.832)**: `node --check` OK; bilanciamento `<div>` coerente; testato con Puppeteer con dati reali iniettati (`_heroCards` con card `ovr3`/`pronoMini`): elemento trovato correttamente, `html2canvas` genera il PNG (`previewPNGUrl` valido, `showPNGPreview` attivato), **app rimasta reattiva senza errori** dopo l'operazione e oltre 6 secondi di attesa extra.

**Lezione consolidata**: per QUALSIASI nuova esigenza di riferimento DOM in questo progetto (misurazioni, catture per PNG, ecc.), il pattern di riferimento è ormai "niente `:ref` per elementi in un `v-for`, usare invece un data-attribute statico + `document.querySelector` al momento in cui serve" — evita del tutto la categoria di bug che ha causato sia "Card non trovata" sia il blocco totale dell'app.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.829→v1.832, tre passaggi).

---

## v1.829 — 2026-08-07 — Indicatore "testo continua" nel carosello home (senza il rischio della v1.826)

**Contesto:** subito dopo il rilascio v1.826 (fix dei `:ref`), l'app di Alby si è bloccata sulla schermata di splash — nessuna interazione possibile, console irraggiungibile. Rollback in due passaggi (v1.827 parziale, v1.828 completo, torna a v1.823) per ripristinare la stabilità. Vedi le voci corrispondenti più sotto per i dettagli del rollback.

**Richiesta di Alby:** aggiungere una freccia "il testo continua" alle card AI del carosello home (Identikit, Pronostico, TrashTalk...) — funzionalità già discussa in una chat precedente (28/6/2026) ma mai realmente attiva, perché la funzione che la alimentava (`_heroAutoScroll`) non veniva mai chiamata dal `:ref` del template (lo stesso identico problema del bottone di condivisione, mai diagnosticato prima perché solo estetico).

**Design scelto:** proposti 3 mockup (fascia centrata come il design storico, badge in basso a destra con sfondo, freccia sola senza sfondo) — Alby ha scelto il badge in basso a destra.

**Decisione architetturale chiave, presa con Alby dopo un piano scritto approvato prima dell'implementazione:** niente `:ref` per-card. La stessa identica meccanica (`:ref` su elementi dentro un `v-for`) è quella che ha causato il blocco totale in v1.826, quindi va evitata anche solo per misurare l'overflow (senza scroll automatico). Approccio scelto invece: `document.querySelector('.hc-scroll-box[data-hero-idx="N"]')` agganciato a `heroGo()` — funzione imperativa già esistente e sicura, non un `:ref` Vue, che gestisce ogni cambio di slide (swipe, timer automatico, click sui puntini). Pattern già presente nello stesso file (`_clearHeroScrollTimers` usava `querySelectorAll` allo stesso modo).

**Implementazione:**
- Rimossa completamente la vecchia `_heroAutoScroll` (mai realmente funzionante — includeva anche uno scroll automatico dopo 3s, non più voluto da Alby) e `_clearHeroScrollTimers` (mai chiamata da nessuna parte, codice morto).
- Nuova `_heroCheckOverflow()`: misura SOLO la card attualmente visibile (`heroUnifiedIdx`), aggiorna `heroScrollHasMore` (ref esistente, invariato).
- Rimossi i 12 `:ref="el => el && _heroAutoScroll(el, s, s.type)"` dal template, sostituiti con `:data-hero-idx="i"` (attributo statico, non un ref).
- Indicatore visivo aggiornato: badge circolare 26×26px, sfondo nero semi-trasparente, freccia ↓ bianca 75% opacità, posizione `bottom:10px;right:10px` (non copre più i puntini del carosello).

**Testing pre-consegna:**
- `node --check` OK, bilanciamento `<div>` coerente.
- Puppeteer con dati reali iniettati (card con 800 caratteri di testo forzato): confermato che gli elementi `.hc-scroll-box[data-hero-idx]` vengono trovati correttamente, `heroGo()` chiamata ripetutamente senza errori, **app rimasta reattiva per 8+ secondi con rotazioni automatiche del carosello incluse — nessun loop, nessun freeze** (il test critico di sicurezza, dato il precedente).
- **Non verificato con certezza sintetica**: la soglia esatta di overflow (se il box si comporta come previsto con testo realmente lungo) — coerente con la Regola d'Oro sui problemi di layout, riproducibili in modo affidabile solo con dati reali, non sintetici. Da confermare visivamente da Alby.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.828→v1.829).

---

## v1.828 — 2026-08-06 — 🔴 ROLLBACK URGENTE COMPLETO: app ancora bloccata dopo v1.827

Alby ha caricato la v1.827 (rollback parziale, solo `_heroAutoScroll`) e l'app restava bloccata sulla schermata di splash — stesso identico sintomo di prima, console irraggiungibile. L'unico indizio ottenuto "forzando un po'" la console: un `TypeError` sulla registrazione del Service Worker, previsto e innocuo (succede sempre aprendo il file in locale via `file://`, non è mai stata la causa).

Il rollback parziale della v1.827 non bastava — significa che l'ipotesi "solo `_heroAutoScroll` causava il loop" era incompleta o sbagliata. **Decisione presa per massima sicurezza, con un'app di produzione bloccata**: tornare byte per byte al comportamento esatto della v1.823 su tutto il carosello hero, invece di continuare a indovinare. Rimossa completamente `_heroSlideRef` e ogni esposizione su `window` (sia per lei che per `_heroAutoScroll`, già tolta in v1.827); il `:ref` del template torna all'espressione inline originale `el => el && (_heroSlideEls[i] = el)`. Il bug "Card non trovata" sul bottone di condivisione torna presente (non bloccante, isolato a quel bottone) — ma l'app torna stabile.

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` coerente; confermato che non restano riferimenti a `_heroSlideRef` o `window._hero*` nel codice funzionante (solo commenti/changelog storici).

**Risultato**: confermato da Alby — l'app è ripartita. Base stabile da cui ripartire con calma nella sessione successiva (v1.829), invece di continuare a rincorrere il bug sotto pressione.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.827→v1.828).

---

## v1.827 — 2026-08-06 — 🔴 Rollback urgente (parziale): app bloccata sullo splash screen

Subito dopo aver caricato la v1.826, Alby ha segnalato: "app rotta, non si avvia, rimane nella schermata di splash screen bloccata e non mi fa accedere alla console". Nessun accesso alla console per diagnosticare in tempo reale.

**Ipotesi formulata**: la v1.826 aveva reso `_heroAutoScroll` finalmente chiamabile (esposta su `window`) — ma questa funzione era **sempre stata "rotta" (mai chiamata) fino a quel momento**, quindi il suo comportamento reale non era mai stato testato. Scrive su `heroScrollHasMore`, un ref usato in un `v-if` nel template (non solo stile, vero mount/unmount del DOM) — la sua prima attivazione reale poteva aver scatenato un ciclo di aggiornamento continuo, bloccando il thread principale (coerente con: splash bloccato, console irraggiungibile, sintomo tipico di un loop sincrono).

**Azione**: rimossa l'esposizione `window._heroAutoScroll` e la chiamata `logEvent` al suo interno (tornata identica, byte per byte, al comportamento pre-v1.826) — mantenuta SOLO l'esposizione di `_heroSlideRef`, l'unica necessaria per il bug del bottone di condivisione.

**Esito**: non sufficiente — vedi v1.828. L'ipotesi era incompleta.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.826→v1.827).

---

## v1.826 — 2026-08-06 — Fix reale: bottone condivisione e auto-scroll (grazie al Log di sistema)

Storia di questo fix, per intero, perché istruttiva: dopo il fix v1.823 (esposizione di `_heroSlideEls` nel return di `setup()`), Alby ha testato di nuovo e il bug persisteva identico. Ho passato molto tempo a verificare staticamente tutto il possibile (bilanciamento tag, `</script>` fuori posto, template duplicati) senza trovare nulla di conclusivo. Alby ha avuto l'idea giusta: **usare il sistema di log interno dell'app** (Impostazioni → Log di sistema) invece della console del browser, molto più pratico da controllare su telefono.

**Il log ha dato la risposta definitiva**: la funzione `_heroSlideRef` (che scrive nell'array `_heroSlideEls` quando il `:ref` del template scatta) **non è mai stata chiamata**, nemmeno una volta in tutta la sessione — zero righe "ref registrato" dall'avvio dell'app fino al click sul bottone. Eppure il bottone di condivisione TROVAVA correttamente i dati della card (`heroUnifiedData.value[i]`), a conferma che il template viene eseguito regolarmente — solo il meccanismo del `:ref` specificamente falliva, in silenzio, senza errori visibili.

**Causa esatta ancora non del tutto chiarita** (probabilmente legata a come questo progetto compila i template Vue a runtime, con differenze sottili tra la creazione di un'espressione arrow function nel `:ref` e la sua successiva esecuzione da parte di Vue durante il mount del DOM) — ma la **soluzione pratica e robusta** trovata: esporre `_heroSlideRef` (e per lo stesso motivo, `_heroAutoScroll`, usata identicamente in altri 12 punti del template) **anche come proprietà di `window`**, non solo tramite il return di `setup()`. Qualunque sia il meccanismo esatto per cui la sola esposizione tramite `setup()` fallisce per questi specifici `:ref`, `window` resta sempre raggiungibile dalla catena di risoluzione degli identificatori JavaScript.

**Bonus probabile**: `_heroAutoScroll` gestisce l'auto-scroll del testo lungo nelle card AI (Identikit, Pronostico, TrashTalk, ecc.) — soffriva quasi certamente dello stesso identico bug da tempo, mai notato perché è un dettaglio estetico (nessun messaggio di errore visibile per l'utente, a differenza del bottone "Card non trovata"). Con questo fix dovrebbe iniziare a funzionare per la prima volta.

**Passaggi intermedi (v1.824 e v1.825, non fondamentali di per sé, ma parte del percorso)**: v1.824 ha aggiunto i primi log diagnostici via `console.log`; v1.825 li ha spostati sul sistema di log interno dell'app (`logEvent`, Impostazioni → Log di sistema) su suggerimento di Alby, molto più pratico da controllare su telefono — è stato proprio questo cambio a rendere possibile la diagnosi definitiva.

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` coerente; caricamento reale in Chrome headless senza errori; **confermato con Puppeteer che sia `window._heroSlideRef` sia `window._heroAutoScroll` sono effettivamente funzioni accessibili** nella pagina reale dopo il caricamento (non solo nel codice sorgente).

**Lezione per il futuro**: quando un `:ref` di callback in questo progetto smette di funzionare senza errori visibili in console, il pattern "esponi anche su `window`" è la soluzione di riferimento da provare per prima, prima di perdere tempo in analisi statiche approfondite del template. E quando serve un log diagnostico da un dispositivo mobile, il sistema di log interno dell'app (Impostazioni → Log di sistema) è molto più pratico della console del browser.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.823→v1.826, tre passaggi).

---

## Inspector v1.1 — 2026-08-06 — Rimossi tutti i riferimenti specifici al gruppo di Alby

Alby ha segnalato due problemi, entrambi legati al fatto che l'Inspector verrà usato anche da altri gruppi:

**1) Etichette profilo genericizzate**: "Scegli profilo" mostrava "🔴 PRODUZIONE — Calcetto Giovedì" e "🟢 TEST — testamicifc" (nomi hardcoded nel file, `DB_PROFILES_SEED`) — ora sono semplicemente "🔴 Produzione" / "🟢 Test". Il nome del gruppo reale (letto da Firebase) viene ora **aggiunto dinamicamente al banner "STAI OPERANDO SU"** dopo il caricamento dei dati (nuova funzione `updateDbBannerGroupName()`, chiamata da `loadAll()` subito dopo aver popolato `GROUPS`) — mai più scritto a mano nel file, sempre quello vero del database a cui ci si connette.

**2) "Configura Credenziali" ripulita**: rimosso "(progetto TestAmiciFC)" dall'etichetta "🧪 Test Suite" (restava solo "🧪 Test Suite"); aggiunta una breve spiegazione sotto il titolo di ciascuna delle 3 sezioni (Produzione, Test, Test Suite) — prima non c'era alcuna indicazione di cosa servisse ciascuna, ora è chiaro anche per chi apre l'Inspector la prima volta. Genericizzato anche "Precompilato con TestAmiciFC" nella vista Test Suite.

**Audit di sicurezza completo** (richiesto esplicitamente da Alby): cercate a fondo API key, URL Firebase reali, password ed email hardcoded nel file — **nessuna trovata**. Tutti i campi credenziali partono sempre vuoti (`dbUrl:''`, `apiKey:''`, `loginEmail:''`) e vengono popolati SOLO a runtime nel browser di chi li inserisce (salvati in `localStorage`, mai scritti nel file).

**Trovato e rimosso, per motivi di privacy (non di sicurezza in senso stretto)**: una card "👑 Ripristino Hall of Fame Maggio 2026 (una tantum)" e la funzione `runRestoreMaggio2026_05()` associata — un intervento di emergenza specifico fatto per il gruppo di Alby a luglio 2026, che conteneva **dati reali di due giocatori** (nomi, UID, statistiche, commenti generati) hardcoded direttamente nel codice. Non era una credenziale, ma dato personale di membri reali del gruppo — non ha senso lasciarlo in uno strumento ora condiviso con altri gruppi. Genericizzato anche un fallback minore ("Calcetto Giovedì" → "Gruppo Ripristinato") nel ripristino di backup in formato "flat".

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` invariato (538/539, identico all'originale); scansione finale dell'intero file per "Calcetto Giovedì"/"testamicifc"/"TestAmiciFC"/"calcetto-giovedi" — zero occorrenze residue; test reale con Puppeteer: il menu a tendina mostra correttamente "🔴 Produzione"/"🟢 Test" senza nomi di gruppo, la modal Configura Credenziali contiene "Test Suite" ma non più "TestAmiciFC", e le nuove spiegazioni sono presenti.

### File toccati

`firebase-inspector.html`, `inspector-version.json` (v1.0→v1.1).

---

## v1.823 — 2026-08-06 — Fix: bottone condivisione dava sempre "Card non trovata"

Alby ha testato subito il bottone 📤 appena consegnato (v1.822) e ha trovato un bug reale: premendolo su qualunque delle 4 card (Overall Rating, Classifica Gol, Classifica Punti, Media Punti/Partita) usciva sempre "Card non trovata".

**Causa trovata**: la variabile `_heroSlideEls` (l'array di riferimenti DOM delle slide del carosello, popolato dal callback `:ref` nel template — `:ref="el => el && (_heroSlideEls[i] = el)"`) era stata dichiarata in `setup()` ma **mai aggiunta all'elenco restituito** da `setup()`. Con il compilatore Vue usato in questo progetto (template compilato a runtime, non `<script setup>` di una SFC), il template può accedere SOLO a ciò che `setup()` restituisce esplicitamente — il compilatore NON ha visibilità sulle variabili locali del closure di `setup()`. Il riferimento a `_heroSlideEls` dentro il callback `:ref` falliva quindi silenziosamente ad ogni render, l'array restava sempre vuoto, e `shareHeroCardPNG(i)` non trovava mai l'elemento DOM da catturare.

**Fix**: aggiunta `_heroSlideEls` all'elenco esposto da `setup()`.

**Controllo di sicurezza fatto**: cercati TUTTI gli altri `:ref="el => ..."` nel file (13 occorrenze) per verificare che non ci fossero altri casi dello stesso tipo — confermato che gli altri 12 richiamano tutti la funzione `_heroAutoScroll` (già correttamente esposta), solo il nuovo `_heroSlideEls` introdotto in questa sessione usava una variabile "grezza" invece di una funzione, ed è l'unico caso che soffriva di questo problema.

**Lezione per il futuro**: quando si aggiunge un nuovo `:ref` nel template che scrive direttamente su una variabile locale (array/oggetto), non basta dichiararla in `setup()` — va sempre aggiunta anche all'elenco esposto, esattamente come qualsiasi altro ref/funzione usata dal template. Questo tipo di bug non viene mai rilevato da `node --check` (sintatticamente valido) né dal semplice caricamento della pagina (nessun errore visibile finché non si prova davvero a usare la funzione) — solo un test funzionale reale lo trova, come ha fatto Alby.

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` invariato; caricamento reale in Chrome headless senza errori; confermato con `grep` che `_heroSlideEls` sia ora presente nell'elenco esposto; scansionati tutti gli altri `:ref` di callback nel file per escludere problemi simili.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.822→v1.823).

---

## v1.822 — 2026-08-06 — Card condivisibili nel carosello home: primo gruppo (Classifiche)

Punto 2 della richiesta di Alby sulla sistemazione del carosello home: rendere le card condivisibili premendo un bottone dedicato (deciso insieme: bottone, non il tap sulla card, per non confondersi con lo swipe del carosello e la navigazione esistente).

**Scoperta tecnica utile**: html2canvas è già incluso e usato nel progetto (per il PDF del Riepilogo Stagione) — nessuna libreria nuova da aggiungere. Riusato anche il modal di anteprima/condivisione già esistente (`showPNGPreview`/`previewPNGUrl`/`previewPNGName`/`previewPNGText` + funzione `sharePNG`), lo stesso già usato per formazioni e partite — nessun flusso di condivisione nuovo da inventare, solo la cattura è diversa (html2canvas su un elemento DOM specifico, invece di disegnare un canvas da zero).

**Implementato per il primo gruppo (Classifiche/Podio)**:
- Nuovo bottone 📤 (icona rotonda semi-trasparente, angolo in alto a destra) su: **Overall Rating**, **Classifica Gol**, **Classifica Punti**, **Media Punti/Partita**
- Al tocco: cattura SOLO l'elemento della card (via `_heroSlideEls`, un array di riferimenti DOM popolato con un ref callback su ogni slide del carosello) con `html2canvas(el, {backgroundColor:null, scale:2, useCORS:true})`, poi apre il modal esistente con l'immagine pronta e un testo di accompagnamento generato ad hoc (`_buildHeroCardShareText`) — es. per Overall Rating: "🏆 Overall Rating\n🥇 Nome: 87 OVR\n🥈 ...\n🥉 ...\n\n⚽ Amici FC"
- **Rimosso il vecchio comportamento** "tap sulla card → vai alle statistiche" (`dest:'stats'`) su queste 4 card — il tap resta libero per lo swipe del carosello, il testo di richiamo in fondo alla card aggiornato da "Premi per la classifica completa" a "📤 Tocca l'icona per condividere"

**Cards ancora da fare** (prossimi gruppi, come da piano concordato): Forma Recente, Record Personale, Identikit AI, Pronostico, Infortunio, Peggior/Miglior Giocatore, Top Scorer, Rivalità Reale, Classifica Marcatori, Sfida della Settimana — procedendo un gruppo alla volta per poter verificare bene ogni pezzo.

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` coerente; caricamento reale in Chrome headless senza errori; **confermato con Puppeteer che `html2canvas` è effettivamente accessibile come funzione globale** nella pagina reale (non solo nel codice sorgente); navigazione Manuale ancora funzionante. **Limite di verifica onestamente segnalato**: non è stato possibile in questa sessione simulare un click end-to-end sul bottone di condivisione con dati reali (players/matches), perché agganciare in modo affidabile l'istanza Vue montata dall'esterno via script di automazione si è rivelato instabile — la logica è stata verificata a livello di codice/sintassi/pattern riusato, non con un test funzionale completo del click reale.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.821→v1.822).

---

## v1.821 — 2026-08-06 — Sistemazione card carosello home (punto 1 di 4 richiesti da Alby)

Alby ha allegato 3 screenshot con 3 problemi distinti nelle card del carosello home.

**1) "Rivivi la Partita" — box scrollabile quasi sempre vuoto**: verificato nel codice che questa card non ha MAI mostrato il vero commento AI (Telecronista) — mostrava sempre una delle 3 frasi brevi generate localmente (marcatori, nota partita, o commento sui gol totali), a rotazione giornaliera. Non un bug di "commento non ancora pronto" come ipotizzato da Alby, ma un limite di design: il box scrollabile enorme (pensato per testo lungo) restava quasi vuoto con una riga sola. Corretto: ora, se `last.commentoAI` esiste per l'ultima partita, è quello a comparire nel box scrollabile — le 3 frasi brevi restano solo come fallback per le partite senza commento AI generato.

**2) Classifiche (Classifica Gol, Classifica Punti, Media Punti/Partita — tipo `podio3`) non allineate a "Overall Rating"**: confrontato riga per riga il template `ovr3` con `podio3`, trovate differenze reali — foto più piccole (52/64/44px contro 72/88/62px), nessun glow animato sulle medaglie (`circle-glow-gold/silver/bronze`), nessun ruolo giocatore visibile, nessun testo di richiamo in fondo alla card, un design "a scalini" (step-bar colorati) invece del semplice podio centrato. Riscritto il template `podio3` per essere **strutturalmente identico** a `ovr3`, parametrizzato solo su `val`/`valLabel` invece di `ovr`/testo fisso "OVR" — il colore di sfondo di ciascuna card resta diverso (già gestito a monte per tipo), come richiesto esplicitamente da Alby.

**3) Pronostico — emoji sbagliata e testo doppio fuori contesto**: l'emoji del "pendolino" era 🚆 (treno generico), sostituita con 🚄 (treno alta velocità, più vicino visivamente a un Pendolino reale). Trovato e rimosso un bug più sottile: sotto ogni singola mini-card di pronostico (Primo Gol, MVP Previsto, Disastro Annunciato, Previsione Assurda) veniva mostrata, in corsivo, ANCHE `s.titolo` — che è il titolo generale dell'intero pronostico del giorno (condiviso da tutte e 4 le previsioni), non un commento specifico di quella singola previsione. Risultato: sotto la previsione specifica compariva un secondo testo scollegato, esattamente come segnalato da Alby ("non c'entra nulla"). Rimossa la riga, mantenuta solo la firma dell'autore.

**4) Firme finte degli articoli — 4 su 15 storpiate troppo debolmente**: Alby ha notato che alcune firme (es. "Carlo Ancelottiiii" — solo tripla vocale, "Josè Mourinhow" — solo una lettera aggiunta) erano molto meno creative delle altre (es. "Roberto Mancinifico", "Claudio Ranieriello"). Corrette: "Ancelottone", "Mourinaccio", "Guardiolone" (era "Guardialà", solo un accento), "Sacchettoni" (era "Sacconi") — stesso stile comico delle firme già buone (suffissi -one/-accio/-etto tipici della storpiatura scherzosa italiana). **Trovata e corretta la stessa identica lista duplicata in 3 punti diversi del file** (TrashTalk, Pronostico, commento AI post-partita) — nessuna refactorizzazione in una costante condivisa in questa consegna (fuori scope), ma tutte e 3 le copie aggiornate in modo identico per coerenza.

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` coerente; caricamento reale in Chrome headless senza errori; navigazione Manuale ancora funzionante; confermato con `grep` che tutte e 3 le occorrenze del pool firme sono state aggiornate in modo identico.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.820→v1.821).

### Punti ancora da fare (stessa richiesta di Alby, non in questa consegna)

- **Punto 2 — Card condivisibili** nel carosello home (tap → Condividi via WhatsApp con testo completo), con rimozione del comportamento attuale "tap → vai alle statistiche" per le card che diventano condivisibili
- **Punto 3 — Nuovo ruolo "portiere che gioca anche fuori"** — Alby aveva già fatto degli esempi in una chat precedente, da recuperare prima di ragionarci insieme (ricerca in corso nelle conversazioni passate)

---

## v1.820 — 2026-08-06 — Soprannomi AI: da automatico a bottone esplicito nel wizard

Alby ha rivisto la propria richiesta dopo aver visto il fix di v1.819: non voleva un aggiornamento automatico e invisibile dentro la generazione del Riepilogo, ma un **passaggio esplicito e spiegato** nel wizard "Archivia Stagione" (Step 4/4), coerente con gli altri 3 box già presenti (Backup, ZIP giornale, Riepilogo Stagione) — mostrato nello screenshot allegato da Alby.

**Rimosso**: la chiamata automatica `_generateNicknames(true)` dentro `generateSeasonSummarySnapshot()` aggiunta in v1.819.

**Aggiunto — nuovo box "🧬 Aggiornamento Soprannomi AI obbligatorio"**, posizionato tra "ZIP giornale" e "Riepilogo Stagione" come richiesto, con spiegazione dettagliata del perché serve (soglia 1 partita invece delle 4 normali, dato che il Riepilogo è uno scatto permanente — stesso ragionamento di v1.819, ora reso visibile all'utente invece che nascosto nel codice). Bottone dedicato con stato (loading/completato), colore viola distintivo (nessun altro box del wizard lo usava).

**Incluso nella sezione "Salta controlli obbligatori"** come 4° checkbox indipendente (`skipSoprannomi`), stesso pattern degli altri 3. **Pre-spuntata automaticamente** all'apertura del wizard se questo dispositivo non ha una API key AI configurata — altrimenti bloccherebbe l'archiviazione di chi non usa affatto le funzioni AI, senza alcun beneficio possibile per loro.

**Promemoria d'ordine**: aggiunta una nota "💡 Consiglio: aggiorna prima i Soprannomi AI qui sopra..." dentro il box del Riepilogo Stagione, visibile finché i Soprannomi non sono stati aggiornati o saltati — non blocca nulla (l'utente può comunque generare il Riepilogo prima, se vuole), ma avvisa che così facendo l'Annuario non includerà i soprannomi più freschi.

**Bottone di conferma finale**: la condizione che lo abilita ora include anche il controllo Soprannomi, esattamente come gli altri 3 (soddisfatto se aggiornato OPPURE saltato).

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` coerente; caricamento reale in Chrome headless senza errori; navigazione Manuale ancora funzionante; verificato che `settings.apiKey` sia già esposto al template (nessuna nuova esposizione necessaria); confermato che il pre-skip automatico per dispositivi senza API key funzioni leggendo `!settings.value.apiKey` al momento dell'apertura del wizard (`openArchiveWizard`), non una volta sola al caricamento dell'app.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.819→v1.820).

---

## v1.819 — 2026-08-06 — Correzione al fix Soprannomi AI (soglia sbagliata per il Riepilogo Stagione)

Alby ha fatto un esempio concreto che ha smontato la mia soluzione di ieri: "io Alby ho avuto il commento AI due settimane fa, faccio altre 2 partite e poi c'è l'archiviazione — mi viene aggiornato il Soprannome AI? Dovrebbe farlo, anche se vale per una sola partita, non ti sembra?". Aveva ragione.

**L'errore nel fix precedente (v1.818)**: avevo richiamato `_generateNicknames()` prima del Riepilogo Stagione, ma quella funzione usa SEMPRE la soglia "≥4 partite dall'ultima generazione" — quindi con solo 2 partite in più (come nell'esempio di Alby), il controllo non scattava comunque, esattamente il bug che doveva risolvere. Il fix di ieri garantiva che il controllo VENISSE FATTO al momento giusto, ma non correggeva la soglia stessa.

**Il ragionamento corretto**: la soglia "ogni 4 partite" ha senso per la rotazione delle card AI DURANTE la stagione (risparmio token, non serve un soprannome fresco ad ogni singola partita) — ma il Riepilogo Stagione è uno scatto **unico e permanente**, non una card che ruota e si aggiorna da sola in seguito. Una volta archiviato, quel dato resta così com'è per sempre: anche 1 sola partita di differenza dall'ultima generazione merita un aggiornamento.

**Fix**: `_generateNicknames()` ora accetta un parametro `forceAll` (default `false`, nessun impatto sulle 3 chiamate esistenti). Quando `true` — usato SOLO dalla chiamata prima del Riepilogo Stagione — la soglia scende da 4 a 1 partita. Non rigenera comunque tutti i soprannomi a prescindere (chi non ha giocato nel frattempo resta invariato, nessuno spreco di token), solo abbassa la soglia minima che fa scattare l'aggiornamento.

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` invariato; caricamento reale in Chrome headless senza errori; **test isolato con l'esempio esatto di Alby** (soprannome generato a 10 partite, poi 2 partite in più prima dell'archiviazione) — confermato che con la soglia normale (4) non scatta nulla, mentre con quella del Riepilogo (1) scatta correttamente; confermato che le 3 chiamate esistenti di `_generateNicknames()` restano invariate (nessun argomento passato, `forceAll` di default `false`).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.818→v1.819).

---

## v1.818 — 2026-08-06 — Fix Soprannomi AI + Manuale aggiornato + nuova Regola d'Oro

Alby ha sollevato 5 punti in un colpo solo, tutti verificati singolarmente prima di agire.

**1) Hall of Fame — nessun bug, confermato per iscritto**: la logica calcola SOLO il mese appena concluso (`_checkHallOfFame` usa `mesePrec`, mai il mese corrente) — oggi (agosto) genera Luglio, e non toccherà Agosto finché non saremo a Settembre, indipendentemente da quante partite ci siano già state ad agosto. Comportamento corretto e voluto: un "MVP del mese" calcolato su 1 sola partita non avrebbe senso statistico.

**2) Soprannomi AI — bug reale trovato e corretto**: `buildSeasonSummaryTestSectionE()` (l'Annuario del Riepilogo Stagione) leggeva `aiNicknames.value` così com'era in memoria al momento, **senza mai un controllo di freschezza** — la rigenerazione normale (`_generateNicknames()`, criterio: rigenera chi ha ≥4 partite dall'ultima volta) scatta solo all'avvio dell'app, non garantita fresca proprio nel momento in cui si archivia la stagione. Fix: in `generateSeasonSummarySnapshot()`, subito prima di costruire Sezione E, viene ora richiamato `await _generateNicknames()` — **stesso identico criterio già in uso ovunque, zero costo AI aggiuntivo** rispetto a quanto sarebbe comunque dovuto prima o poi, garantito però al momento giusto invece che a caso.

**3) Riepilogo Stagione + infortuni/sostituzioni — riverificato**: confermato ancora presente e funzionante (`formato: m.formato`, `sostituzioni: m.sostituzioni` in Sezione D), nessuna regressione dalla Consegna C di ieri.

**4) Manuale del Campetto — nuovo capitolo "🩹 Infortuni e Sostituzioni"**, aggiunto in ENTRAMBI i posti (mancava completamente da entrambi, nonostante la funzione fosse stata consegnata da giorni):
   - In-app: tra "Card AI" e "Riepilogo Stagione"
   - `MANUALE-AMICI-FC.md`: sotto "Lato Admin", con anche un fix collaterale (la sezione "Inserire una partita" era rimasta ferma a "in futuro (Pagelle Multi-Utente)" — ora riflette la realtà, inclusa la terza modalità "Vota con gli amici")
   - Aggiornata la riga "Ultimo aggiornamento" in cima al file, con nota onesta che il resto del documento resta parzialmente indietro rispetto a questa sessione (tracciato nel backlog)

**5) Nuova card tutorial "🩹 Qualcuno si è infortunato?"** (13ª card, posizionata dopo "Inserisci il risultato").

**Nuova Regola d'Oro (49)**: il Manuale va aggiornato SEMPRE, in entrambi i posti, come parte della STESSA consegna di ogni funzionalità utente-visibile — non un passo successivo facoltativo. Aggiunta esplicitamente per non ripetere l'errore appena fatto (l'intera Modalità Sostituzioni, 3 consegne, era stata rilasciata senza mai toccare il Manuale).

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` coerente; caricamento reale in Chrome headless senza errori; array `tutorialCards` estratto e verificato (13 card, ordine corretto); **navigazione reale con Puppeteer** confermando che il nuovo capitolo del Manuale è effettivamente presente nel DOM renderizzato, non solo nel codice sorgente.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.817→v1.818); `MANUALE-AMICI-FC.md`; `REGOLE-PROGETTO.md` (nuova regola 49).

---

## v1.817 — 2026-08-06 — Fix: sostituzione persa se non confermata prima di salvare

Bug reale segnalato da Alby con screenshot: aveva usato "Modifica Partita" per registrare se stesso (Alby) uscito infortunato con Matthijs de Ligt subentrato, "fatto, salvato" — ma dopo il salvataggio, nessun voto per de Ligt, e nessuna traccia della sostituzione né nella formazione né in Inspector né nel PNG del giornale.

**Causa trovata**: negli screenshot allegati, i due menu "Sostituzioni per infortunio" (infortunato/sostituto) risultavano ancora compilati con le scelte fatte (Alby → de Ligt) — questo è esattamente lo stato PRIMA di premere il bottone separato "🩹 Aggiungi sostituto" (che, una volta premuto, li svuota e resetta al default). Conclusione: il bottone di conferma intermedio non era mai stato premuto — solo il "Salva" generale della partita, che non aveva idea di quella selezione mai confermata. Un flusso a due passaggi (compila i menu → premi "Aggiungi sostituto" → POI premi "Salva") non era abbastanza ovvio — errore di design, non un errore dell'utente.

**Fix — rete di sicurezza automatica**: `saveEditMatch()` ora controlla, prima di salvare, se i due menu sono compilati ma la sostituzione non è ancora stata confermata — se sì, la registra automaticamente lui stesso, usando la stessa identica funzione (`addSostituzioneToEditingMatch`) del bottone dedicato. Una selezione fatta non va più persa solo perché manca un click.

**Fix collaterale evitato in fase di scrittura**: aggiungendo questa rete di sicurezza si apriva un rischio nuovo — un modulo sostituzione lasciato compilato su una partita (mai salvato né confermato) sarebbe rimasto visibile riaprendo l'editor su una PARTITA DIVERSA, e con la nuova rete di sicurezza sarebbe stato applicato per errore a quella partita sbagliata. Risolto azzerando il modulo (`editSostForm`) ogni volta che si apre l'editor di una partita (`openEditMatch`), prima ancora che questo diventasse un problema reale.

**Miglioramento UI**: aggiunto un avviso visibile ("👆 Premi per confermarla subito, o verrà comunque aggiunta salvando la partita") quando entrambi i menu sono compilati, per rendere il comportamento trasparente invece di affidarsi solo alla rete di sicurezza silenziosa.

**Nota per Alby**: questo fix previene il problema **d'ora in poi** — la partita di ieri con Alby/de Ligt va rifatta manualmente riaprendo "Modifica Partita" (la sostituzione non è mai stata salvata, quindi non c'è nulla da "correggere", va semplicemente registrata di nuovo — questa volta funzionerà anche senza premere il bottone di conferma, grazie alla rete di sicurezza).

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` coerente; caricamento reale in Chrome headless senza errori; navigazione Manuale ancora funzionante; verificato manualmente l'ordine delle operazioni in `saveEditMatch()` (l'auto-conferma avviene PRIMA della copia `JSON.parse(JSON.stringify(editingMatch.value))` usata per il salvataggio, quindi la sostituzione registrata automaticamente viene davvero inclusa nel payload salvato).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.816→v1.817).

---

## Inspector v1.2 — 2026-08-06 — Dati → Partite mostra formato/riserve/sostituzioni

Alby ha notato un vuoto reale: l'Inspector, lo strumento diagnostico per eccellenza, non mostrava da nessuna parte i dati della Modalità Sostituzioni (introdotta in app v1.814-816) nella sezione Dati → Partite — verificato, confermato, corretto.

**Badge aggiunti** accanto a quelli esistenti (matchUUID/playerID): 🏟️ formato dichiarato (es. "6v6"), 🪑 conteggio riserve totali, 🩹 conteggio sostituzioni — visibili solo se presenti sulla partita, per non affollare le partite "vecchie" senza questi dati.

**Sezione dedicata** "🩹 Sostituzioni per infortunio", subito sotto marcatori/assist/autogol, con l'elenco infortunato➜sostituto per squadra. **Controllo diagnostico incluso** (coerente con lo spirito dello strumento): se l'uid di un infortunato o sostituto non corrisponde a nessun giocatore censito, mostra un badge "⚠️ uid non trovato" invece di fallire silenziosamente — stesso principio già in uso per il badge "id legacy" sui giocatori.

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` coerente; **test funzionale con dati finti iniettati direttamente nelle variabili globali** (`PLAYERS`/`MATCHES` — nota tecnica: le dichiarazioni `let` di primo livello in uno script classico non diventano proprietà di `window`, quindi l'iniezione va fatta assegnando direttamente il nome della variabile, non `window.PLAYERS`) e chiamata reale di `renderMatches()`: confermati a schermo formato, riserve, sostituzioni, e il caso limite di un uid infortunato inesistente correttamente segnalato come "uid non trovato".

### File toccati

`firebase-inspector.html`, `inspector-version.json` (v1.1→v1.2).

---

## v1.816 — 2026-08-06 — Modalità Sostituzioni: Consegna C (ULTIMA — completa il pacchetto)

Terza e ultima consegna. Il grosso del lavoro (dati salvati, badge canvas, testo WhatsApp, dettaglio partita, Sezione D Riepilogo) risultava già scritto nel file all'inizio di questa consegna — verificato a fondo riga per riga invece di riscrivere da zero, trovato e corretto un bug reale, poi completate le verifiche mancanti e rilasciato.

**PNG del giornale**: in `drawMatchResultFormationCanvas` (la funzione reale che disegna il PNG condiviso, non il vecchio template `#png-result` mai usato in pratica), badge 🩹 disegnato sull'avatar di ogni giocatore coinvolto in una sostituzione — angolo in alto a destra, opposto alla corona MVP (in alto al centro) per non sovrapporsi mai.

**Testo di condivisione WhatsApp** (`buildMatchResultText`): nuova riga "🩹 *Sostituzioni:* [infortunato] ➜ [sostituto], ..." quando presenti, sia per la partita appena inserita sia per una già salvata riaperta da "Condividi" nello storico.

**Dettaglio partita**: badge formato (🏟️, es. "6v6") accanto agli altri badge esistenti; box dedicato "🩹 Sostituzioni per infortunio" con elenco infortunato➜sostituto; icona 🩹 accanto al nome nell'elenco squadra per ogni giocatore coinvolto (distinta: arancione per chi è entrato, grigia opaca per chi è uscito).

**Riepilogo Stagione**: `formato` e `sostituzioni` salvati per ogni partita in Sezione D (`buildSeasonSummaryTestSectionD`), col dettaglio per-giocatore (flag `sostituto`/`infortunato`) nel roster testuale. Mostrati sia nella vista a schermo sia nel **PDF esportabile** — verificato che il PDF cattura via html2canvas lo stesso identico elemento HTML già usato a schermo (`id="rp-pdf-sezD-m"+mi`), quindi eredita tutto automaticamente senza bisogno di codice PDF-specifico separato.

**Prompt AI**: sia il commento generato al primo salvataggio (`generateCommentAI`) sia quello rigenerato in un secondo momento (funzione di regenerazione) includono ora una frase con le sostituzioni per infortunio, quando presenti — verificato che la variabile costruita venga davvero iniettata nel prompt finale, non solo calcolata a vuoto.

**Bug reale trovato e corretto**: le funzioni `isSostituto(m, pid)` e `isInfortunato(m, pid)`, usate nel template del dettaglio partita per marcare ogni giocatore nell'elenco squadra, **non erano esposte nel return di `setup()`** — un errore che `node --check` non avrebbe mai potuto trovare (è sintatticamente valido chiamare una funzione non definita in un template Vue, l'errore emerge solo a runtime, silenziosamente, senza badge visibile). Trovato con un controllo incrociato manuale tra le funzioni usate nel template e l'elenco di quelle effettivamente esposte — corretto aggiungendole all'elenco.

**Verifica pre-consegna**: `node --check` su tutti gli script OK; bilanciamento `<div>` coerente; caricamento reale in Chrome headless senza errori; navigazione Manuale ancora funzionante; verificato a mano, leggendo il codice, che `_generateGiornalePNGForMatch` (usata sia per lo ZIP di fine stagione sia per il Riepilogo Stagione) passa sempre da `regenerateNewspaper()`, garantendo un'unica fonte di verità per le sostituzioni in ogni punto in cui un PNG giornale viene generato.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.815→v1.816).

### 🎉 Pacchetto Modalità Sostituzioni completo

Tutte e 3 le consegne fatte: A (formato+riserve in creazione formazione), B (sostituto per infortunio durante l'inserimento risultato), C (rappresentazione ovunque + AI). Confermato compatibile con Firebase sync, JSON export, e UID come richiesto da Alby.

---

## v1.815 — 2026-08-06 — Modalità Sostituzioni: Consegna B (aggiunta sostituto per infortunio)

Seconda delle 3 consegne (Consegna A: v1.814 — formato+riserve in creazione formazione). Questa tocca il momento di **inserimento risultato**, dove si scopre un infortunio avvenuto durante la partita.

**Nuovo bottone "🩹 Sostituzioni per infortunio"**, stesso identico modal condiviso in tutte e 3 le modalità di inserimento, posizionato secondo le indicazioni di Alby:
- **Uno alla Volta**: in cima, prima di valutare il primo giocatore
- **Vota con gli amici**: in cima, identico a Uno alla Volta (stessa vista `newmatch`, differenziata solo dal flag `matchIsVoteMode`)
- **Tutti Insieme**: in fondo all'elenco delle formazioni, prima della sezione Risultato

**Modal**: scegli squadra → chi è uscito infortunato (tra chi è già in formazione) → chi lo sostituisce (tra i giocatori censiti non già in squadra). Mostra anche l'elenco delle sostituzioni già registrate con possibilità di rimuoverle.

**A differenza delle riserve (Consegna A)**, qui **il collegamento infortunato↔sostituto viene tracciato** — nuovo array `matchSostituzioni` (`[{squadra, infortunatoUid, sostitutoUid}]`), confermato esplicitamente da Alby, servirà per mostrare l'icona nel dettaglio partita (Consegna C). Il sostituto entra a far parte di `teamA`/`teamB` e prende voti/gol/assist esattamente come un giocatore normale (`ensureStats` già esistente, nessuna logica di calcolo nuova).

**Attenzione particolare per "Uno alla Volta"**: la lista dei giocatori da valutare (`stepByStepPlayers`) è un elenco fisso costruito una sola volta all'avvio del flusso — un sostituto aggiunto a metà flusso va accodato lì esplicitamente, altrimenti entrerebbe in squadra ma non verrebbe mai valutato. Gestito sia nell'aggiunta che nella rimozione di una sostituzione.

**"Modifica Partita" — colmato un vuoto reale trovato durante l'analisi della sessione precedente**: prima permetteva solo di *spostare* un giocatore già presente tra le due squadre (`movePlayerInEdit`), mai di *aggiungerne* uno nuovo — quindi non c'era modo di registrare un infortunio scoperto solo dopo aver già salvato la partita. Aggiunta una sezione dedicata dentro l'editor, con le stesse 3 scelte del modal condiviso (squadra/infortunato/sostituto), che aggiorna `squadraA`/`squadraB`, crea una riga nuova in `statisticheGiocatori` con stat di default, e registra il collegamento in `sostituzioni`.

**Nota tecnica importante**: `saveMatch()` (creazione) e la sincronizzazione Firebase (`syncToCloud`/`syncFromCloud`, entrambe basate su spread generico `...rest`) portano con sé il nuovo campo `sostituzioni` senza bisogno di modifiche — verificato nella sessione precedente. **Ma `saveEditMatch()` no**: quella funzione salva un elenco esplicito e curato di campi (non uno spread), quindi `sostituzioni: m.sostituzioni || []` è stato aggiunto lì a mano — senza questa riga, ogni correzione fatta da "Modifica Partita" avrebbe cancellato in silenzio le sostituzioni già registrate in precedenza. Stessa `formato`/`riserveA`/`riserveB` ereditati dalla formazione anche sul record partita salvato, per uso futuro nella Consegna C.

**Bug evitato durante lo sviluppo**: stavo per usare una classe CSS `btn-orange`, che il changelog storico (v1.??, corretta l'8/8) documenta già come inesistente nel file — stesso identico errore già fatto e corretto in passato su un bottone diverso. Trovato e corretto prima della consegna (`node --check` da solo non lo avrebbe rilevato, essendo un problema visivo non sintattico — trovato per attenzione diretta, confermato scansionando le classi CSS realmente definite nel file).

**Verifica pre-consegna**: `node --check` su tutti gli script OK; bilanciamento `<div>` coerente; caricamento reale in Chrome headless senza errori; navigazione Manuale ancora funzionante; scansione delle classi `.btn-*` effettivamente definite nel CSS per confermare che tutte quelle usate nel nuovo modal esistano davvero.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.814→v1.815).

---

## v1.814 — 2026-08-06 — Modalità Sostituzioni: Consegna A (formato + riserve in creazione formazione)

Prima delle 3 consegne previste per la Modalità Sostituzioni (disegno finale confermato con Alby lo stesso giorno — vedi PROMPT-PROSSIMA-CHAT.md per il dettaglio completo). Questa consegna tocca solo il momento di **creazione** della formazione, non ancora l'aggiunta di un sostituto per infortunio a partita già giocata (Consegna B).

**Nuovo selettore "🪑 Riserve per squadra"** in "Chi gioca oggi?" (0-4, default 0 = comportamento invariato). Si azzera automaticamente ogni volta che si entra nella schermata di selezione giocatori.

**Formato dichiarato — introdotto per la prima volta come dato reale**: prima "6v6" ecc. non era mai stato un campo salvato da nessuna parte, era solo dedotto al volo dal numero di giocatori selezionati (es. nel toast "Generate formazioni bilanciate 6v6!"). Ora ogni formazione ha un campo `formato` calcolato dai SOLI titolari (squadra meno le riserve) tramite il nuovo helper `computeFormato()` — così anche con più giocatori in campo per via delle riserve, il formato dichiarato resta corretto (es. 8 titolari+riserve in una squadra ma solo 6 titolari → formato "6v6", non "8v8").

**Generatore Consigliata** (`generateFormationsAI`, algoritmico locale): le riserve vengono scelte automaticamente tra i giocatori con `statsScore` più basso — stesso criterio già usato per bilanciare le squadre, quindi nessuna logica nuova da capire, solo applicata anche qui. Nuovo helper `splitTitolariRiserve()`.

**Generatore AI** (`generateFormationsWithAI`, Gemini/Claude/OpenAI): prompt esteso per chiedere anche le riserve quando dichiarate (punto 5 aggiunto solo se `formationRiserve.value > 0`), schema JSON esteso con campo `riserve` per squadra. **Rete di sicurezza**: se l'AI non restituisce le riserve, o ne restituisce un numero diverso da quello richiesto, si applica automaticamente lo stesso criterio della Consigliata (`splitTitolariRiserve`) — il numero dichiarato dall'utente è SEMPRE rispettato, indipendentemente da cosa risponde l'AI.

**Formazione Manuale** e editor "✏️ Modifica Formazione": nuovo pulsante 🪑 su ogni giocatore già assegnato a una squadra, per segnare/togliere lo stato di riserva — con etichetta "🪑 riserva" visibile ovunque quel giocatore compare (anteprima, editor). Nell'editor, spostare un giocatore da una squadra all'altra mantiene lo stato di riserva se lo aveva. Rimuovere un giocatore dalla formazione lo toglie correttamente anche dall'elenco riserve.

**Lista formazioni**: ogni card mostra ora un badge col formato dichiarato (🏟️ 6v6) e, se presenti, un badge col conteggio totale delle riserve (🪑 N riserva/e).

**Decisione di design importante**: `squadraA`/`squadraB` continuano a contenere TUTTI i giocatori di una squadra (titolari+riserve insieme) — `riserveA`/`riserveB` sono solo un elenco di QUALI, tra quelli già in squadraA/squadraB, sono riserve. Nessuna struttura dati duplicata, nessuna rimozione — qualunque codice esistente che legge squadraA/squadraB (statistiche, PDF, condivisione, ecc.) continua a vedere esattamente gli stessi giocatori di prima, senza bisogno di modifiche. Questo era un requisito esplicito di Alby ("il resto funziona identico gestendo i giocatori per ogni squadra").

**Verifica pre-consegna**: `node --check` su tutti gli script OK; bilanciamento `<div>` coerente (+11/+11, per i nuovi elementi UI); caricamento reale in Chrome headless senza errori; `computeFormato()` testata isolatamente in Node con un caso reale (8 giocatori con 2 riserve vs 7 giocatori con 1 riserva → confermato "6v6", cioè i soli titolari); navigazione Manuale ancora funzionante dopo tutte le modifiche.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.813→v1.814).

---

## v1.813 — 2026-08-06 — Card "Manuale del Campetto" nel carosello hero

Richiesta di Alby: una card nel carosello hero (diversa dal box statico sotto il carosello, che resta condizionato al toggle "Card Tutorial" — v1.809) sempre visibile indipendentemente dal toggle, che apre la Guida al tocco.

**Design**: nuovo tipo di card `manualCard` con identità visiva propria — gradiente magenta (`#2d0a3d → #6b1f8f → #c026d3`), distinto da tutti gli altri tipi già in uso (teal=tutorial, lime=trend/riepilogo, oro=hallFame, rosso=trashTalk/duel, blu=recap/h2h, verde scuro=newSeason), filigrana fissa 📖, glow esterno dedicato quando è la card attiva nel carosello. Testo: "Perso tra le card? 🤔 — La Guida del Campetto spiega tutto — statistiche, voti, Firebase e i trucchi del mestiere. Due minuti ben spesi, promesso!" — tono simpatico come richiesto, invita alla lettura senza essere invadente.

**Comportamento**:
- Sempre presente nel carosello, **indipendentemente dal toggle "Card Tutorial"** — usa un mixer dedicato (`_mixManualCard`), separato e sempre attivo, diverso dal mixer delle tutorial (`_mixTutorial`, condizionato al toggle) — applicato a tutti e 4 i punti del codice che ricostruiscono il carosello (build iniziale, retry AI non pronta, rebuild dopo sync, refresh periodico 45min)
- Quando il gruppo non ha ancora partite giocate: la card compare **per prima**, prima di ogni card tutorial (posizionata esplicitamente in testa all'array, non conta nella numerazione 1/12→12/12 delle tutorial — è concettualmente "fuori sequenza", una segnalazione a parte)
- Anche nello scenario limite "nessuna partita e Card Tutorial disattivato" (prima lasciava la home con il solo Benvenuto e nient'altro), la card Manuale ora compare comunque subito, senza aspettare
- Il tap usa il meccanismo `dest` già esistente e generico di `heroClick` (nessun codice nuovo per la navigazione, riusa lo stesso pattern di tutte le altre card cliccabili) → apre `currentView='manuale'`

**Manuale del Campetto**: aggiornato il riferimento al nome dell'Inspector (v6→senza versione, vedi sotto) nel capitolo Firebase.

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<template>` (+1/+1) e `<div>` coerenti; caricamento reale in Chrome headless senza errori; struttura dati di `_buildManualCard()` verificata isolatamente in Node (campi corretti, incluso `dest:'manuale'`); confermata nel codice la posizione della card come primo elemento prima di `_buildTutorialSlides()` nel ramo "nessuna partita ancora". **Nota di trasparenza**: non è stato possibile fare in questa sessione un test visivo end-to-end del carosello con dati di partita reali seminati (richiederebbe automatizzare l'intero flusso di onboarding+creazione gruppo via UI) — la verifica si è fermata al livello strutturale/logico, più la conferma che `heroClick` già gestisce `dest` in modo generico per altri tipi di card esistenti senza bisogno di codice nuovo.

---

## Rinomina Inspector: firebase-inspector-v6.html → firebase-inspector.html + versione propria

Richiesta di Alby: l'Inspector va chiamato da ora in poi `firebase-inspector.html` (tolto il numero di versione dal nome file) e deve avere un proprio sistema di aggiornamento automatico da GitHub, come l'app.

**Rinomina**: titolo pagina e header aggiornati da "Firebase Inspector v6" a "Firebase Inspector". I commenti interni al codice che citano "Inspector v6" come riferimento storico (es. "corretto in Inspector v6") sono stati lasciati invariati — descrivono un momento nel tempo, non il nome attuale dello strumento.

**Sistema di versione e aggiornamento**, costruito da zero seguendo lo stesso modello dell'app ma volutamente più semplice (l'Inspector non è una PWA, non ha Service Worker né cache offline — si usa solo online):
- Nuova costante `INSPECTOR_VERSION` nel file (primo rilascio: `1.0` — prima l'Inspector non aveva alcun numero di versione proprio, era tracciato solo a parole nel CHANGELOG come "v6")
- Nuovo file `inspector-version.json`, **separato** da `version.json` (quello dell'app) apposta, per evitare che i due meccanismi si confondano leggendo il file sbagliato
- Banner di aggiornamento identico nello stile a quello dell'app (stessa animazione, stesso bordo lime), che confronta `INSPECTOR_VERSION` con `inspector-version.json` (fetch con `cache:'no-store'`) e mostra un pulsante "⚡ Aggiorna ora"
- L'aggiornamento stesso è più semplice: nessuna cache/Service Worker da pulire, basta un ricaricamento della pagina con parametro anti-cache

**Nuova Regola d'Oro (48)** aggiunta in REGOLE-PROGETTO.md: le 2 fonti di versione dell'Inspector (costante + JSON) vanno sempre aggiornate insieme, sullo stesso principio della Regola 28 per l'app (lì sono 3 fonti, qui 2, perché manca il Service Worker).

**Verifica pre-consegna**: `node --check` su tutti gli script dell'Inspector OK; bilanciamento `<div>` invariato rispetto all'originale; caricamento reale in Chrome headless senza errori; **test con server HTTP locale reale** (non solo `file://`, che fallisce per CORS): banner correttamente nascosto con versione remota uguale (1.0 vs 1.0), correttamente visibile con testo e highlight corretti quando la versione remota intercettata è più recente (1.1 vs 1.0).

**Documentazione aggiornata di conseguenza**: `MANUALE-AMICI-FC.md`, `REGOLE-PROGETTO.md` (albero file + nuova regola), `PROMPT-PROSSIMA-CHAT.md` — tutti i riferimenti al vecchio nome file nei documenti che descrivono lo stato *corrente* del progetto sono stati aggiornati. Le voci storiche di questo stesso CHANGELOG.md che parlano di "Inspector v6" al passato sono state lasciate intatte (sono un resoconto di cosa si chiamava in quel momento, non della situazione attuale).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.812→v1.813); `firebase-inspector.html` (nuovo nome, ex `firebase-inspector-v6.html`) + `inspector-version.json` (nuovo); `MANUALE-AMICI-FC.md`, `REGOLE-PROGETTO.md`, `PROMPT-PROSSIMA-CHAT.md`.

---

## v1.812 — 2026-08-06 — Manuale: aggiunta menzione dell'Inspector

Alby ha chiesto conferma diretta: il Manuale parlava mai dell'Inspector come pannello di controllo opzionale per Firebase? Verificato cercando nel file — **nessuna menzione utente-visibile esisteva**, solo commenti interni al codice.

Aggiunta una riga nel capitolo "☁️ Firebase o solo locale (JSON)?": spiega cos'è l'Inspector (`firebase-inspector-v6.html`, file separato), che è facoltativo, cosa serve a fare (guardare/correggere dati direttamente su Firebase, diagnostica), e che non è necessario per l'uso quotidiano (quello resta sempre dall'app).

**Verifica pre-consegna**: `node --check` OK subito (nessun apostrofo mal escapato questa volta); JSON di `version.json` validato con parser reale; bilanciamento `<div>` invariato; caricamento reale in Chrome headless senza errori; navigazione end-to-end con Puppeteer confermata.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.811→v1.812).

---

## v1.811 — 2026-08-06 — Guida rapida Firebase aggiornata

Richiesta di Alby: la "Guida rapida Firebase" dentro l'app (icona ☁️ → "Come configurare Firebase?") non era mai stata aggiornata da quando sono state introdotte le Pagelle Multi-Utente — confrontata riga per riga con `firebase-security-rules.json` (le regole realmente in uso) e con `FIREBASE-SETUP.md`, trovate 2 discrepanze reali:

**1) "Modalità test" → "Modalità bloccata"**: `FIREBASE-SETUP.md` raccomanda esplicitamente di non lasciare mai il database in modalità test/aperta, dato che le regole vere si incollano subito dopo comunque (punto 6) — la guida in-app diceva ancora "Modalità test", ora corretto.

**2) Regole di sicurezza incomplete**: la guida in-app mostrava solo le regole base (`.read: true`, `.write: auth != null`) — chi la seguiva alla lettera per configurare un gruppo nuovo otteneva Firebase funzionante ma **senza i rami `votePins`/`votes`** necessari per "Vota con gli amici", scoprendolo solo al momento di provare a usarla. Il blocco di regole nella guida ora include entrambi i rami di default (con `auth != null` generico invece delle email specifiche hardcoded nel file di produzione di Alby, non adatto a una guida generica per chiunque) — chi non userà mai il voto condiviso non ne risente in alcun modo, i rami restano semplicemente inutilizzati. Aggiunta anche una nota su come restringere la scrittura a email specifiche per chi vuole un controllo più stretto.

**Manuale del Campetto**: il capitolo "☁️ Firebase o solo locale (JSON)?" ora indica esplicitamente *dove* si trovano le istruzioni (bottone "❓ Come configurare Firebase?" dentro la schermata aperta dall'icona ☁️), non solo che Firebase va configurato da lì.

**Verifica pre-consegna**: `node --check` su tutti gli script OK al primo colpo (attenzione extra sugli apostrofi nel changelog dopo il bug della v1.810); bilanciamento `<div>` e `<pre>` invariati; caricamento reale in Chrome headless senza errori; verifica testuale statica che "Modalità test" sia sparita, "Modalità bloccata" e `votePins` siano presenti, e che il rimando al bottone della guida sia nel Manuale.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.810→v1.811).

---

## v1.810 — 2026-08-06 — Manuale: capitoli AI e Firebase/JSON, correzioni su segnalazione di Alby

Quattro segnalazioni dirette di Alby dopo aver provato la v1.809.

**1) Nuovo capitolo "🤖 Come configurare e usare l'AI"** nel Manuale: dove si configura (Impostazioni → Configurazione AI), come prendere una API key gratuita in 2 minuti, quando l'AI si attiva da sola (nessun bottone da premere ogni volta), cosa succede se non è configurata (l'app funziona comunque, mancano solo le card contrassegnate "AI").

**2) Card tutorial "Crea le squadre" corretta**: il testo citava solo "generatore AI... oppure trascinale manualmente", omettendo l'opzione "Consigliata" (algoritmo statistico) — verificato nel codice reale (`generateFormationsWithAI`, `generateFormationsAI`, `startManualFormation`) che sono davvero 3 opzioni distinte, non 2. Testo riscritto per menzionarle tutte e 3.

**3) Sezione "Vota con gli amici" completata**: mancava di specificare due vincoli reali e importanti, verificati nel codice (`firebaseUser &&` come guardia sul badge PIN, scrittura del PIN autenticata con `fbIdToken` su Firebase) — il PIN di voto può generarlo/rigenerarlo **solo un admin del gruppo, loggato su Firebase**, e l'intera funzione **richiede Firebase attivo** (non disponibile in modalità solo locale).

**4) Nuovo capitolo "☁️ Firebase o solo locale (JSON)?"** nel Manuale, con relativa **nuova card tutorial** (12ª, posizionata prima di "Vota con gli amici" di cui è un prerequisito): spiega che l'app funziona perfettamente anche senza configurare nulla (dati solo sul dispositivo, backup manuale con Import/Export → JSON), oppure con Firebase attivo per la sincronizzazione automatica multi-dispositivo e per sbloccare "Vota con gli amici" — con indicazione di dove si attiva (icona ☁️ accanto al nome del gruppo).

**Bug reale trovato e corretto durante la stesura**: 3 apostrofi nel changelog in-app erano scritti con un doppio backslash (`\\\'` invece di `\'`) — errore di battitura che rompeva la stringa JavaScript a runtime (`Unexpected identifier`), impedendo il caricamento dell'intera app. Trovato SOLO grazie alla verifica `node --check` eseguita prima di consegnare (mai saltarla, anche per modifiche "solo testo" al changelog).

**Verifica pre-consegna**: `node --check` su tutti gli script OK (dopo la correzione dei 3 apostrofi); scansione dell'intero file per altre occorrenze dello stesso pattern di escaping errato (nessuna residua); bilanciamento `<div>` invariato; caricamento reale in Chrome headless senza errori; navigazione end-to-end con Puppeteer (Altro→Manuale) con verifica testuale di tutti i nuovi contenuti nel DOM renderizzato; array `tutorialCards` estratto ed eseguito isolatamente per confermare 12 card nell'ordine atteso.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.809→v1.810).

---

## v1.809 — 2026-08-06 — Manuale del Campetto: correzioni su segnalazione di Alby

Due segnalazioni dirette di Alby dopo aver provato la v1.808, più un audit del contenuto del Manuale fatto leggendo il codice reale (non fidandosi del testo già scritto).

**1) Box "Manuale del Campetto" in home ora condizionato a "Card Tutorial"**: prima appariva sempre (`v-if="currentGroup"`), anche a chi aveva già disattivato la guida rapida (manualmente, o perché aveva già giocato la prima partita). Ora segue esattamente la stessa condizione di visibilità delle card tutorial (`v-if="currentGroup && tutorialEnabled"`) — chi ha disattivato il tutorial non vede più nemmeno questo box.

**2) Sezione "Come Iniziare" riscritta — riferimento a un bottone che non esiste più**: Alby ha segnalato che il testo menzionava ancora "Premi il tasto ▶ Play verde", sostituito da tempo dal FAB centrale col pallone multicolore. Verificato nel codice reale il flusso attuale esatto (`startNewMatch()` → vista Formazioni → "➕ Nuova" → "⚽ Nuova Formazione" → selezione giocatori → generazione con AI/Consigliata/Manuale → dalla formazione salvata, "⚽ Gioca questa" → scelta tra Uno alla Volta/Tutti Insieme/Vota con gli amici) e riscritto il testo per rispecchiarlo esattamente.

**Audit di verifica del resto del contenuto** (richiesto da Alby: "verifica che non manchino guide"), fatto incrociando ogni card citata nel Manuale con il suo effettivo generatore nel codice:
- Confermate corrette tutte le card di Statistiche, Cronaca e AI (Dream Team, Testa a Testa, La Bilancia, Record Personale, Il Gruppo nel Tempo, Trending Ora, Rivivi la Partita, Crisi di Forma, L'Infallibile, Re del Pareggio, Il Guascone, Identikit AI, Frase Celebre, Telecronista, ecc. — tutte trovate nel codice con etichette corrispondenti)
- **Trovata e rimossa una voce duplicata**: "Rivalità Reale" (Card Sfide, descritta come "H2H con barre") è risultata essere la STESSA identica card già descritta correttamente come "Testa a Testa" (Card Statistiche) — stesso tipo `h2hCard`, stesso generatore, con le percentuali `pctA`/`pctB` che confermano le barre. Era un'imprecisione di scrittura precedente, non una card mancante o rimossa dal codice. La voce "Sfida della Settimana" arricchita per chiarire che il titolo ruota tra 4 varianti (Sfida/Derby/Duello/Rivalità) — probabile origine della confusione.
- **Fix minore collaterale**: le card tutorial "Crea le squadre" e "Inserisci il risultato" avevano un campo `view:'generate'` per una CTA mai realmente collegata a un bottone visibile nell'interfaccia (dato "morto", innocuo ma corretto per pulizia) — puntava a una vista che non esiste più; corretto in `formations`, la vista reale.

**Verifica pre-consegna**: `node --check` su tutti gli script OK; caricamento reale in Chrome headless senza errori; navigazione reale end-to-end con Puppeteer (Altro→Manuale) che conferma il nuovo testo "Come Iniziare" renderizzato correttamente e l'assenza della voce duplicata rimossa.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.808→v1.809).

---

## v1.808 — 2026-08-06 — Riepilogo Stagione in home: bordo fluo (Consegna C di 3, ULTIMA)

Terza e ultima consegna del lavoro Home/Card Tutorial/Manuale (Consegna A: v1.806, Consegna B: v1.807). Il pacchetto è ora completo.

**Box "Riepilogo Stagione" in home**: applicato lo stesso bordo fluo lime (3px, `#A6FF4D`) già usato per la card "Si riparte!" (v1.792), con l'aggiunta di un nuovo keyframe dedicato `seasonSummaryGlow` che fa pulsare il glow (da `0 0 20px` a `0 0 34px` ogni 2.2s) invece di restare statico — per farlo notare di più e invogliare a toccarlo, come richiesto da Alby.

**Verifica pre-consegna**: `node --check` OK; bilanciamento `<div>` invariato (nessun nuovo elemento, solo attributi su uno esistente); caricamento reale in Chrome headless senza errori; **verifica visiva isolata con screenshot** (stile estratto in un HTML minimale, catturato con Puppeteer) — bordo fluo e glow confermati visibili e coerenti con lo stile atteso.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.807→v1.808).

---

## v1.807 — 2026-08-06 — Manuale del Campetto: vista propria + contenuto aggiornato (Consegna B di 3)

Seconda consegna del lavoro Home/Card Tutorial/Manuale (Consegna A: v1.806). Resta la Consegna C (bordo fluo box Riepilogo Stagione).

**Manuale del Campetto — diventa una vista propria**: prima viveva dentro Impostazioni come pannello collassabile (con un toggle "Come Iniziare" che, si è scoperto in Consegna A, non aveva mai funzionato — vedi Regola d'Oro 47). Ora è una vista a sé (`currentView==='manuale'`), richiamabile da:
- "Altro" → nuova voce 📖 Manuale del Campetto (sempre visibile, non condizionata all'esistenza di un Riepilogo Stagione)
- Impostazioni → bottone "📖 Apri il Manuale" (al posto del vecchio pannello collassabile)
- Un nuovo box in home, sempre visibile subito sotto il carosello hero — posizione che risulta naturalmente anche sopra al box "Riepilogo Stagione" quando quest'ultimo è presente (stessa richiesta di Alby "sotto il carosello E sopra il riepilogo", risolta con un solo box invece di due, dato che la posizione coincide)

**Contenuto aggiornato — mancavano funzionalità intere**, verificato leggendo il codice reale prima di scrivere qualunque riga:
- 👤 **Profilo Giocatore** (nuova sezione): Numero Preferito, Squadra del Cuore, PIN di voto, ruolo Admin gruppo — introdotti in v1.787-v1.790 ma mai comparsi nel Manuale
- 🗳️ **Vota con gli amici** (nuova sezione): spiega le Pagelle Multi-Utente — PIN personale, link condiviso WhatsApp/Telegram, media con scarto voti anomali, badge "Votazione in corso"
- 📖 **Riepilogo Stagione** (nuova sezione): cosa contiene il PDF di fine stagione e dove trovarlo
- La sezione "Come Iniziare" ora menziona anche la possibilità di votare in modo condiviso, non solo l'inserimento diretto

**Verifica pre-consegna**: `node --check` su tutti gli script OK; bilanciamento `<template>` (+1/+1, per la nuova vista) e `<div>` (+29/+29) coerenti; caricamento reale in Chrome headless senza `pageerror`; **navigazione reale end-to-end con Puppeteer** (click su "Altro" → click su "Manuale del Campetto") confermata funzionante, con verifica testuale che tutte le nuove sezioni (Vota con gli amici, Numero Preferito, Squadra del Cuore, Riepilogo Stagione, PIN di voto) siano effettivamente presenti nel DOM renderizzato.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.806→v1.807).

---

## v1.806 — 2026-08-06 — Card Tutorial ricostruite (Consegna A di 3)

Prima consegna di un lavoro più ampio su Home/Card Tutorial/Manuale, richiesto da Alby il 5-6/8/2026. Le consegne B (Manuale aggiornato+spostato in "Altro"+box richiamo) e C (bordo fluo box Riepilogo Stagione) restano da fare.

**Contenuto — da 8 a 11 card:**
- Card "Aggiungi i giocatori" riscritta: ora menziona anche Numero Preferito e Squadra del Cuore (introdotti in v1.787-v1.789, mai comparsi nel tutorial finora).
- Nuova card "🗳️ Vota con gli amici" (Pagelle Multi-Utente), posizionata dopo "Inserisci il risultato".
- Nuova card "📖 Riepilogo Stagione" (il PDF di fine anno), posizionata prima di "Fine stagione — Archivia".
- Nuova card "🎓 A cosa servono queste guide" in chiusura, che spiega il meccanismo stesso del tutorial (si disattiva da solo, si riattiva dalle Impostazioni).

**Bug reale trovato e corretto — contatore sbagliato**: il contatore in basso a sinistra di ogni card tutorial (es. "2/9") contava la posizione nell'INTERO carosello (che include anche la card Benvenuto e, dopo un'archiviazione, la card "Si riparte!"), non tra le sole tutorial — quindi mostrava sempre numeri sballati rispetto alle 8 (ora 11) card reali. Corretto: ogni tutorial slide porta ora con sé `tutIdx`/`tutTotal` calcolati sulla sola lista tutorialCards, il contatore li usa direttamente.

**Identità visiva unica**: prima le 8 card tutorial ruotavano su 5 gradienti di sfondo diversi (blu/verde/viola/arancio/rosso), rendendole difficili da riconoscere come un gruppo coerente. Ora usano tutte un solo gradiente teal dedicato, e la filigrana di sfondo (prima riusava l'icona per-card tramite `heroWatermarkEmoji`, quindi cambiava ad ogni card) è stata resa fissa (🎓) per tutte — l'icona per-card resta solo in primo piano, per differenziare visivamente ogni singola card mantenendo l'identità di famiglia.

**Toggle "Card Tutorial" ricostruito da zero**: il vecchio toggle, dentro "Manuale del Campetto" → "Come Iniziare", era salvato/ricaricato ma **non aveva mai avuto alcun effetto reale** sulla visibilità delle card tutorial (la logica esistente si basava solo su "0 partite giocate", ignorando il toggle). Spostato in Impostazioni → 🎨 Aspetto come "Card Tutorial":
- Si disattiva automaticamente al salvataggio della primissima partita del gruppo (catturato PRIMA di qualunque `await` in `saveMatch`, per evitare problemi di timing con la reattività di `groupMatches`).
- L'utente può riattivarlo in qualsiasi momento dalle Impostazioni.
- Se riattivato con partite già esistenti, le card tutorial ora si **mescolano** al carosello normale (stats/AI) invece di sostituirlo interamente — comportamento applicato a tutti e 4 i punti del codice che ricostruiscono il carosello (build iniziale, retry AI non pronta, rebuild dopo sync, refresh periodico 45min), tramite un helper comune `_mixTutorial()`.
- **Migrazione automatica e silenziosa**: chi ha già partite e non ha mai toccato esplicitamente il toggle (localStorage mai scritto) lo trova disattivato di default al primo avvio dopo l'aggiornamento — altrimenti migliaia di utenti "già navigati" avrebbero visto ricomparire le card tutorial per errore.

**Verifica pre-consegna**: `node --check` su tutti e 7 gli script del file OK; bilanciamento `<template>` e `<div>` invariato rispetto a v1.805 (nessuna nuova asimmetria); array `tutorialCards` estratto ed eseguito isolatamente in Node per confermare 11 card nell'ordine atteso e contatori corretti (1/11 → 11/11, con "Vota con gli amici" in posizione 4/11); caricamento reale in Chrome headless (Puppeteer) senza `pageerror` e con testo effettivamente renderizzato.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.805→v1.806).

---

## Inspector v6 — 2026-08-02 — Step 9/9 completato: vista "📖 Riepiloghi Stagione"

Ultimo step del piano originale a 9 step del Riepilogo Stagione PDF (chiarito con Alby il 2/8/2026: doveva essere una vista diagnostica in Inspector per verificare se un Riepilogo è stato generato/è completo — non rigenerazione/download da Inspector). Solo `firebase-inspector-v6.html` toccato, nessuna modifica ad `amici-fc.html` (resta a v1.791).

**Cosa è stato costruito:**
- Nuova voce di menu "📖 Riepiloghi Stagione" (stesso pattern di "📦 Archivio Stagioni" già esistente), con badge contatore.
- `DB.seasonSummary` era già presente in memoria (l'intero nodo Firebase `amicifc` viene caricato in un colpo solo da `loadAll()`) — non è servita nessuna fetch aggiuntiva, solo una vista che finora non esisteva.
- **Elenco per gruppo** di ogni Riepilogo trovato: data di generazione, stato (📖 completo con foto / 📄 alleggerito storico), presenza testo AI (o l'errore specifico da `aiError`), controllo di completezza delle sezioni (A/B/C/D/E, Gabbione — segnala quali mancano o sono vuote), conteggio partite/giocatori.
- **Controllo incrociato con Archivio Stagioni** (il punto esplicitamente richiesto da Alby: "verificare SE è stato generato"): elenco separato in evidenza (bordo rosso) delle stagioni archiviate il cui `archivioId` non ha nessun Riepilogo corrispondente su Firebase — il caso di una stagione archiviata senza che il Riepilogo sia mai stato salvato (generazione saltata, wizard interrotto, bug).
- Filtro per gruppo quando ce n'è più di uno, stesso pattern di Archivio Stagioni.

**Verifica pre-consegna:** `node --check` sullo script (unico, non frammentato in più `<script>` come l'app principale) OK, bilanciamento `<div>` invariato rispetto al file originale (+11 coerenti, nessuna nuova asimmetria introdotta). Testato con Playwright + dati mock iniettati direttamente nelle variabili globali `DB`/`GROUPS` (nessuna vera connessione Firebase necessaria per il test): 1) caso con una stagione archiviata priva di Riepilogo → correttamente segnalata nell'elenco "SENZA Riepilogo"; 2) caso con Riepilogo completo e sezioni tutte presenti → nessun avviso; 3) caso con sezioni vuote/mancanti ed errore AI → entrambi i flag di allerta mostrati correttamente; 4) badge del menu con conteggio corretto.

### File toccati

`firebase-inspector-v6.html` (nessun bump di versione numerica per l'Inspector, resta v6 — le modifiche sono tracciate qui in changelog).

---

## Inspector v6 — 2026-08-03 — Fix reale "Archivio Stagioni": errore btoa su emoji

Alby ha mandato l'errore console esatto: `Uncaught DOMException: String contains an invalid character` in `renderArchive`. Causa reale confermata con Playwright: `btoa()` nativo supporta solo caratteri Latin1 (0-255) — qualunque **emoji** nei dati (nomi giocatore, soprannomi AI, ecc. — comuni in questa app) fa lanciare esattamente questa eccezione quando si prepara il pulsante "Scarica archivio JSON". Le lettere accentate italiane (es. "Giovedì") NON erano la causa (rientrano in Latin1) — confermato che solo emoji/caratteri fuori Latin1 rompono `btoa()`.

**Fix**: aggiunti due helper (`_b64EncodeUtf8`/`_b64DecodeUtf8`, pattern `btoa(unescape(encodeURIComponent(str)))`) che gestiscono correttamente l'UTF-8 completo, sostituendo `btoa`/`atob` diretti nel pulsante di download e nella sua decodifica. Verificato con Playwright: round-trip di una stringa con emoji reali (🔥😈) preservato esattamente, nessun errore.

### File toccati

`firebase-inspector-v6.html` (nessun bump di versione numerica, resta v6).

---

## v1.805 — 2026-08-05 — Riepilogo Stagione PDF: Le Partite ristrutturata come Annuario/Formazioni

Alby, netto: "basta tagli e uso l'ultima versione che hai mandato" — richiesta esplicita e definitiva di applicare a Le Partite lo stesso trattamento già dato ad Annuario e Formazioni dopo problemi analoghi.

**Cambio di approccio, non un'altra riduzione del rischio**: i fix precedenti (cattura a lotti, immagini più piccole) riducevano la PROBABILITÀ di un taglio ma non la eliminavano — più partite nello stesso lotto potevano ancora impacchettarsi sulla stessa pagina, lasciando aperta la stessa classe di rischio già vista altrove. Ora ogni partita viene catturata **singolarmente** e forza sempre una **pagina propria** (`forceNewPage`+`atomic`, stesso meccanismo di Annuario/Formazioni) — una partita da sola è sempre più corta di una pagina intera, quindi la ricerca del punto di taglio non serve più: elimina l'intera classe di bug, non la riduce soltanto.

Il raggruppamento a lotti nel template (`v-for` annidato per organizzazione visiva) resta, ma non ha più alcun ruolo nella cattura/paginazione — ogni partita viene identificata e catturata con il proprio id (`rp-pdf-sezD-m{indice}`) indipendentemente dal lotto in cui si trova nel template.

**Verifica pre-consegna**: 1) simulazione della logica `forceNewPage` con pezzi sintetici — confermato che ogni partita finisce sempre da sola; 2) cattura reale con html2canvas di 6 partite di test (commento AI lungo quanto quello mostrato da Alby + immagine alla dimensione attuale) catturate singolarmente — tutte a 1204px di altezza, ben sotto il limite di una pagina A4 reale (1873px), confermando che anche il caso più pesante (commento lungo + immagine) sta sempre in una pagina.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.804→v1.805).

---

## v1.804 — 2026-08-05 — Riepilogo Stagione PDF: grafico a scala 1:1, immagini partita più robuste

Alby ha confermato esplicitamente di essere già in v1.803 e di vedere ANCORA sia il grafico Annuario tagliato sia il rischio di taglio delle immagini partita — quindi non era un problema di versione vecchia. Ho verificato a fondo entrambi i punti con la massima fedeltà possibile al template reale dell'app (HTML esatto, html2canvas vero, dimensioni pagina A4 reali): **entrambi i test sono passati senza trovare il problema**, il che significa che la causa reale non è quella che avevo ipotizzato, o dipende da dati/condizioni che i miei test non riproducono esattamente (es. proporzioni reali delle immagini, lunghezza esatta del testo, dati specifici di formHistory).

**Grafico Annuario — fix più robusto possibile applicato comunque**: il tentativo precedente (v1.803) usava un viewBox (240x74) con dimensioni width/height leggermente diverse (220x68, un fattore di scala ~0.9167) — anche se il rapporto era quasi identico, questo introduce comunque una trasformazione di scala che html2canvas potrebbe gestire in modo inconsistente (limitazione nota di html2canvas con SVG scalati). Ridisegnato con viewBox e dimensioni ESATTAMENTE uguali (220x80, fattore di scala 1:1 assoluto) — nessuna trasformazione di scala necessaria, eliminando quella specifica classe di rischio alla radice, anche se non ho potuto confermare che fosse la causa esatta.

**Immagini partita — vincolo reso più esplicito**: aggiunto `width:'auto', height:'auto'` espliciti insieme a `max-width`/`max-height`, pattern CSS più affidabile per il ridimensionamento proporzionale di immagini con proporzioni diverse da quelle usate nei miei test sintetici (quadrate). Ridotto anche il limite massimo di altezza da 420px a 380px per un margine di sicurezza maggiore.

**Nota di onestà per Alby e per chi riprende il lavoro**: senza accesso ai dati reali (il `formHistory` esatto di un giocatore che mostra il problema, o il PDF file stesso invece di uno screenshot) è difficile individuare la causa esatta con certezza assoluta — ho applicato i fix più robusti possibili basati sulle ipotesi più probabili, ma se il problema persiste ANCHE dopo questo aggiornamento, servirebbe idealmente il file PDF stesso (non solo uno screenshot) o i dati specifici del giocatore/partita che mostra il problema, per poter riprodurre l'esatta condizione che lo causa.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.803→v1.804).

---

## v1.803 — 2026-08-05 — Riepilogo Stagione PDF: 3 fix da un PDF reale di 115+140 pagine

Alby ha mandato due PDF reali generati con dati reali estesi (115 pagine senza immagini, 140 con), permettendo di trovare problemi non emersi nei test precedenti (fatti su dataset più piccoli).

**1) Titolo partita tagliato a metà (con molte partite)**: causa probabile individuata — nel percorso SENZA immagini, tutte le partite venivano catturate in un unico canvas gigante (assunto "ben sotto i limiti anche con decine di partite" — assunzione sbagliata con centinaia di partite su più stagioni). Un canvas troppo grande può causare artefatti di rendering in html2canvas senza sollevare errori, indipendentemente dalla logica di taglio pagina. Fix: la sezione Partite usa ora SEMPRE la cattura a lotti (già usata per il percorso con immagini), con dimensione dinamica — 40 partite per lotto senza immagini (righe più corte, lotti più grandi restano comunque sicuri), 6 con immagini (invariato).

**2) Grafico andamento Annuario — mancavano la "S" e la fine del grafico**: causa trovata — le dimensioni CSS del contenitore SVG (larghezza fino a 260px, altezza fissa 56px, rapporto ~4.64:1) non corrispondevano al rapporto del viewBox interno (240x74, rapporto ~3.24:1). In un browser normale questo scala solo il contenuto, ma in cattura html2canvas può causare un taglio invece di un ridimensionamento pulito. Fix: dimensioni fisse (220×68px) proporzionate esattamente al viewBox, eliminando l'ambiguità. Verificato catturando con html2canvas vero: prima del fix la S e "Ultima partita" sarebbero stati a rischio di taglio, dopo il fix tutto il grafico è visibile.

**3) Immagini partita troppo grandi, sconfinano sopra il piè di pagina**: Alby le chiamava "immagini delle formazioni" ma sono in realtà il titolo giornale e la foto della partita (inclusi quando si attiva "Includi immagini" nella sezione Le Partite — le immagini delle Formazioni vere e proprie, le foto giocatore nel campo verde, sono già dimensionate correttamente e non c'entrano). Ridotte da 72% a 45% di larghezza (circa il 62% dell'altezza precedente, dato che le proporzioni restano invariate), aggiunta anche un'altezza massima di sicurezza (420px) con `object-fit:contain` per i casi con proporzioni insolite. Questo lascia molto più margine quando un match ha anche un commento AI lungo, riducendo sensibilmente il rischio che l'insieme superi l'altezza di una pagina.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.802→v1.803).

---

## v1.802 — 2026-08-04 — 4 micro-miglioramenti al Riepilogo Stagione PDF

Alby: "ok ora ci siamo, 4 micro sistemazioni per renderlo ancora meglio".

**1) Intestazione — rettangolo più lungo e verde più tenue**: la larghezza è passata da ~2.4x a ~4.8x l'altezza (circa il doppio, come richiesto), e il verde da acceso (`#4fbf5f`→`#2F8F2F`) a molto più tenue (`#e4f5e2`→`#bfe3bc`). Verificato visivamente con screenshot.

**2) Indice dopo la copertina**: nuova pagina "📑 Indice" inserita subito dopo la copertina iniziale, con titolo di ogni capitolo (grassetto, colore brand, emoji) e — per le Formazioni, le uniche con una pagina propria per ciascuna voce — i sottocapitoli (5vs5, 6vs6, ecc.) indentati sotto, tutti con puntini guida fino al numero di pagina corretto. Le categorie di Oscar/Classifiche non sono elencate come sottocapitoli: condividono spesso la stessa pagina tra loro, quindi affollerebbero l'indice senza aggiungere informazione utile — restano comunque elencate come parte del capitolo "Gli Oscar"/"Classifiche".

Tecnicamente: `_flowSectionsIntoPages` ora traccia (`tocMarks`) a quale pagina locale inizia ogni pezzo etichettato (`.tocLabel`), man mano che lo elabora — nessun secondo passaggio o ispezione dei pixel necessaria, il dato è già certo nel momento in cui viene registrato. Ogni capitolo registra la propria voce con la pagina "grezza" (calcolata come se l'indice non occupasse ancora spazio); una volta composti tutti i capitoli, si calcola l'offset dell'indice stesso e si inserisce la pagina risultante subito dopo la copertina. Verificato tracciando a mano un caso con 2 capitoli e sottocapitoli: i numeri di pagina calcolati coincidono esattamente con l'ordine reale delle pagine.

**3) Le Partite — immagini protette allo stesso modo delle altre sezioni**: Alby ha chiesto conferma esplicita che anche le immagini della sezione Partite (titolo giornale + foto partita, incluse quando si attiva "Includi immagini") fossero protette da tagli. Verificato che usavano ancora solo la protezione per singola immagine (fix del 26/7/2026), non la protezione a blocco atomico introdotta più avanti per Annuario/Formazioni/Oscar/Classifiche. Estesa la stessa tecnica (classe dedicata `.rp-match-row`, margine 0 — le righe partita sono perfettamente adiacenti come le righe dell'Annuario) anche qui. Verificato con html2canvas vero su 15 partite di test (30 immagini): zero violazioni anche in uno stress-test a pagine piccole.

**4) Grafico andamento Annuario più comprensibile**: prima era una semplice linea senza contesto. Ora ha un riquadro con bordo, un titolo ("📈 Andamento stagionale (V/P/S)"), le etichette **V**/**P**/**S** sull'asse verticale (colorate: verde per Vittoria, grigio per Pareggio, rosso per Sconfitta) alle tre altezze corrispondenti, e "Inizio stagione"/"Ultima partita" sull'asse orizzontale. Verificato visivamente con screenshot.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.801→v1.802).

---

## v1.801 — 2026-08-04 — Riepilogo Stagione PDF: filigrana/piè di pagina a piena altezza + intestazione a rettangolo

Alby ha segnalato due problemi rimasti nelle pagine "parziali" (fine capitolo): 1) la filigrana di sfondo appariva tagliata a metà pagina invece di coprirla tutta; 2) il piè di pagina finiva al centro della pagina invece che in fondo. Ha anche chiarito meglio la richiesta sull'intestazione: non un quadrato col logo a destra e un pallone separato a sinistra, ma un unico rettangolo (più largo che alto) che sfuma dal pallone (a sinistra) al logo (a destra).

**Causa di entrambi i problemi**: quando una sezione/capitolo finiva a metà pagina, quella pagina veniva "accorciata" al contenuto reale invece di restare a piena altezza A4 — quindi sia la filigrana (disegnata in proporzione alle dimensioni del canvas) sia il piè di pagina (ancorato al fondo del canvas) finivano posizionati in base a un'immagine più corta del previsto, apparendo "a metà" o "al centro" una volta inserita nella pagina A4 vera e propria del PDF finale.

**Fix**: ogni pagina, compresa l'ultima parziale di ogni sezione/capitolo, viene ora SEMPRE finalizzata a piena altezza A4 — lo spazio in eccedenza resta semplicemente sfondo pieno, la filigrana lo copre per intero, il piè di pagina è sempre ancorato al vero fondo pagina.

**Intestazione ridisegnata una seconda volta**: il primo tentativo (quadrato+pallone separati) non era quello richiesto. Ora è un unico elemento: un rettangolo verde arrotondato (largo ~2.4x la sua altezza), con un pallone semi-trasparente sovrapposto sulla parte sinistra (dà l'effetto "sfumato" senza tecniche di trasparenza fragili che in un primo tentativo avevano prodotto un risultato visivamente sporco — verificato con screenshot, scartato, e sostituito con questo approccio più semplice e affidabile) e il logo dell'app pieno e leggibile sulla parte destra.

**Verifica pre-consegna**: sintassi e bilanciamento div verificati; nuova intestazione testata visivamente con screenshot isolato (prima versione con trasparenze a più livelli scartata per risultato visivamente sporco, seconda versione — gradiente di sfondo sempre opaco + pallone semi-trasparente sovrapposto — verificata pulita e leggibile).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.800→v1.801).

---

## v1.800 — 2026-08-04 — Riepilogo Stagione PDF: struttura a capitoli con copertine

Alby ha chiesto di dare al PDF una vera struttura "a capitoli" — una copertina a tutta pagina prima di ogni sezione (Numeri della stagione, Gli Oscar, Classifiche, Le partite, Annuario giocatori, Il Gabbione, Formazioni della Stagione, Curiosità), e ogni sezione che parte sempre da una pagina nuova, invece che le sezioni si susseguano in un flusso continuo.

**Ristrutturazione dell'assemblaggio**: prima, tutti i pezzi di tutte le sezioni venivano accumulati in un unico elenco e composti in pagine in un solo passaggio finale, alla fine dell'intero ciclo. Ora ogni sezione viene elaborata e "esaurita" per intero prima di passare alla successiva: per ognuna, prima si genera e si aggiunge una copertina a tutta pagina (stesso stile della copertina iniziale — sfondo verde scuro sfumato, filigrane a tema, ma con una grande emoji e il titolo del capitolo al centro), poi si catturano tutti i suoi pezzi e si compongono SUBITO in pagine (nuova funzione interna `_flushCurrentSection`), prima di passare alla sezione successiva — questo garantisce automaticamente che ogni sezione inizi sempre da una pagina nuova (la composizione di una sezione non può mai "toccare" quella della sezione dopo, dato che avvengono in due passaggi separati).

**Copertine di capitolo**: nuova funzione `_buildChapterCoverHTML(emoji, titolo)`, con la stessa emoji già usata nel titolo di ciascuna sezione in-app (🔢 Numeri, 🏆 Oscar, 📊 Classifiche, 🗞️ Partite, 📇 Annuario, 🥊 Gabbione, 📐 Formazioni, 🎲 Curiosità).

**Verifica pre-consegna**: sintassi verificata, bilanciamento div verificato, caricamento app senza errori; copertina di capitolo verificata visivamente con screenshot isolato (font titolo non caricato nel test isolato per assenza del webfont offline — non un problema, l'app reale carica già lo stesso font per la copertina principale esistente, che funziona correttamente).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.799→v1.800).

---

## v1.799 — 2026-08-04 — Riepilogo Stagione PDF: la VERA causa dei tagli residui, trovata e corretta

Alby ha mandato altri due screenshot ("è uno scherzo, i problemi ci sono ancora ed è anche peggio di prima") mostrando il blocco "10vs10" ancora tagliato a metà tra due pagine, nonostante il fix v1.797 (cattura per blocco singolo). Aveva ragione: il fix precedente era insufficiente per un motivo preciso, ora trovato con certezza.

**La causa reale**: avere ogni blocco come pezzo catturato singolarmente non basta, se il codice può ancora decidere di *tagliarlo* quando non entra nello spazio rimasto. Il controllo esistente (v1.795, "se il taglio sfora lo spazio disponibile, sposta tutto alla pagina dopo") scattava solo **dopo** aver già provato a cercare un punto di taglio sicuro dentro il blocco — ma un blocco a colore pieno come il campo verde delle Formazioni **non ha righe di sfondo puro al suo interno** dove tagliare in sicurezza. La ricerca falliva, e il codice usava comunque un punto arbitrario come ultima risorsa (lo stesso identico meccanismo di fallback che causava i tagli originali). **Verificato numericamente** chiamando la funzione di ricerca reale su un blocco catturato identico a quello vero: su un'ipotesi di taglio a metà campo, zero punti "sicuri" trovati — conferma diretta della causa.

**Fix vero**: nuovo meccanismo `atomic` — per i blocchi mai-spezzabili (Formazioni, Annuario, categorie di Oscar/Classifiche), se il blocco non entra nello spazio rimasto, la pagina si chiude **subito**, PRIMA di provare qualunque ricerca di taglio. Le Formazioni mantengono anche `forceNewPage` (una per pagina, richiesta esplicita e ripetuta di Alby); Oscar/Classifiche usano solo `atomic` (permette comunque più categorie piccole sulla stessa pagina, quando ci stanno, senza mai rischiare un taglio).

**Altri due problemi corretti nello stesso passaggio, entrambi segnalati da Alby**:
- **Padding mancante**: i testi/intestazioni catturati singolarmente (introduzioni di sezione, commento finale di Oscar/Classifiche) avevano perso il padding laterale del contenitore originale — risultato, testo "attaccato" al bordo sinistro. Aggiunto padding orizzontale condizionale (20px, solo in modo stampa) a tutte queste intestazioni/testi.
- **Contenuto che invadeva l'intestazione**: il contenuto poteva partire da y=0 (il bordissimo superiore), rischiando di sovrapporsi al logo. Aggiunta una zona riservata anche in ALTO (24mm), speculare a quella già esistente in basso per il piè di pagina — stessa identica tecnica, mai il contenuto entra in quello spazio.

**Intestazione ridisegnata** su indicazione precisa di Alby: un quadrato verde arrotondato (stesso verde del campo/app, sfumatura) con il logo dentro, allineato a destra; un pallone in filigrana semi-trasparente e ruotato, in stile "serigrafia" (stesso principio della filigrana grande già in fondo pagina), tutto a sinistra.

**Verifica pre-consegna, la più rigorosa finora**: 1) catturato con html2canvas un blocco identico al campo verde reale e chiamata diretta a `_findSafeCutY` per confermare zero punti sicuri trovati (prova diretta della causa, non solo del sintomo); 2) verificato che il meccanismo `atomic` intercetta lo scenario PRIMA che la ricerca fallita possa avvenire; 3) verificata numericamente la nuova intestazione (badge verde: 82% pixel verdi nell'area attesa; filigrana pallone: pixel non-sfondo trovati nell'area attesa) con screenshot di conferma visiva.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.798→v1.799).

---

## v1.798 — 2026-08-04 — Riepilogo Stagione PDF: stesso fix esteso a Gli Oscar e Classifiche

Alby ha chiesto esplicitamente di controllare TUTTE le sezioni invece di aspettare una segnalazione per ognuna, e ha mandato uno screenshot di "Gli Oscar" con lo stesso problema (blocco "Scarpa d'Oro" a rischio taglio tra pagine). Controllate direttamente (senza aspettare ulteriori segnalazioni) tutte le sezioni rimaste con la vecchia logica di taglio condivisa: **Sezione B (Gli Oscar) e Sezione C (Classifiche) avevano esattamente la stessa struttura a blocchi ripetuti** già vista in Annuario e Formazioni (etichetta categoria + card vincitore/i con foto + eventuale elenco extra) — stesso rischio, stesso fix applicato preventivamente.

**Fix**: ogni blocco categoria (Pallone d'Oro, Scarpa d'Oro, Fedelissimo, ecc. in Sezione B; Overall, Marcatori, Assist, ecc. in Sezione C) viene ora catturato singolarmente con html2canvas — stesso pattern già rodato per Formazioni: nessuna pagina forzata per blocco (più categorie piccole possono benissimo stare insieme sulla stessa pagina), solo la garanzia che nessun blocco venga mai spezzato, tramite il controllo anti-sconfinamento già esistente dalla v1.795.

**Sezioni controllate e lasciate invariate** (nessuna struttura a blocchi ripetuti, rischio basso): Sezione A (Numeri della stagione — solo 4 numeri + un paragrafo), Il Gabbione (solo testo, nessuna immagine).

**Verifica pre-consegna**: dataset di test con 5 categorie realistiche (Pallone d'Oro, Scarpa d'Oro, Fedelissimo con 2 card affiancate, Giocatore Più Premiato, Bidone d'Oro) catturate singolarmente con html2canvas vero, fatte fluire con la stessa logica di pagina del codice reale su una pagina volutamente piccola (stress test) — risultato: 4 categorie sulla prima pagina, l'ultima + il paragrafo di chiusura sulla seconda, nessun blocco mai spezzato.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.797→v1.798).

---

## v1.797 — 2026-08-04 — Riepilogo Stagione PDF: stesso fix applicato anche alle Formazioni della Stagione

Alby ha mandato uno screenshot mostrando lo **stesso identico problema** già risolto nell'Annuario (v1.796), ma in una sezione diversa: il blocco formazione "7vs7" (titolo + campo verde con i giocatori) tagliato a metà tra due pagine, con il piè di pagina che spuntava in mezzo al campo verde. Causa identica: la sezione Formazioni condivideva la stessa logica di taglio "intelligente" (fragile) usata per tutte le altre sezioni, mai aggiornata con l'approccio robusto introdotto per l'Annuario.

**Fix — stesso approccio, applicato qui**: ogni blocco formazione (5vs5, 6vs6, ... 11vs11) viene ora catturato **singolarmente** con html2canvas, invece che come parte di un unico canvas alto da tagliare. A differenza dell'Annuario (dove ogni riga viene forzata su una pagina propria, `forceNewPage`), qui non serve forzare una pagina nuova per ciascuno — più formazioni piccole possono benissimo stare insieme sulla stessa pagina. Basta che ogni blocco sia un pezzo atomico: se non entra nello spazio rimasto sulla pagina corrente, il controllo anti-sconfinamento già introdotto in v1.795 (`sliceHeight > available`) lo sposta per intero alla pagina successiva invece di tagliarlo — nessuna modifica ulteriore a quella logica, bastava dare alle Formazioni lo stesso trattamento "cattura singola" già dato all'Annuario.

**Verifica pre-consegna**: dataset di test con 7 blocchi formazione (5vs5→11vs11, con foto/nomi realistici), catturati singolarmente con html2canvas vero e fatti fluire con la stessa logica di pagina del codice reale — risultato: 3 formazioni per pagina (header+5vs5+6vs6+7vs7 sulla prima, 8vs8+9vs9+10vs10 sulla seconda, 11vs11 da sola sulla terza essendo l'ultima), **nessun blocco mai spezzato** (garantito per costruzione, non solo verificato empiricamente: un pezzo catturato come canvas singolo non può essere tagliato a metà da una logica che si limita a decidere se disegnarlo tutto o spostarlo tutto).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.796→v1.797).

---

## v1.796 — 2026-08-04 — Riepilogo Stagione PDF: ristrutturazione RADICALE dell'Annuario (una pagina per giocatore)

Dopo 4 round di fix incrementali sulla stessa "logica intelligente" di taglio pagina (v1.792→v1.795), ognuno dei quali risolveva il sintomo segnalato ma ne introduceva uno nuovo (taglio a metà riga → spreco di spazio → sconfinamento sopra il piè di pagina → di nuovo taglio/spazio disordinato), Alby ha chiesto — giustamente — di smettere di rincorrere bug su un sistema fragile e cambiare approccio: **"fai una pagina per giocatore [...] senza tagli di immagini e di grafici"**.

**Cambio di approccio, non un altro fix incrementale**: invece di catturare l'intero Annuario come UN canvas alto da tagliare con una ricerca "intelligente" del punto sicuro (fragile per costruzione: dipendeva da euristiche su colori di sfondo, margini di sicurezza, casi limite di sovrapposizione — la fonte di tutti e 4 i bug precedenti), ogni riga giocatore viene ora **catturata singolarmente** con html2canvas, e forzata su una **pagina propria** tramite un nuovo meccanismo `forceNewPage` nel compositore di pagine. Un giocatore, catturato da solo, è sempre molto più corto di una pagina intera — quindi entra sempre per intero, in un solo colpo, senza bisogno di alcuna ricerca del punto di taglio: l'intera classe di bug di questi 4 round (taglio a metà riga, sconfinamento, spreco di spazio) diventa strutturalmente impossibile, non semplicemente "gestita meglio".

**Cosa è cambiato nel codice:**
- `_pushPiece` ora accetta un flag `forceNewPage`; `_flowSectionsIntoPages` lo rispetta chiudendo la pagina corrente prima di iniziare un pezzo che lo richiede.
- Nuovo branch dedicato per `rp-pdf-sezE` (Annuario): cattura il titolo/introduzione come pezzo normale, poi ogni `.rp-annuario-row` singolarmente con `forceNewPage:true`.
- Aggiunto `id="rp-pdf-sezE-header"` al blocco titolo/introduzione per poterlo catturare separatamente dalle righe.
- La riga Annuario ha ora un padding orizzontale proprio (20px) durante la cattura PDF (`seasonSummaryPdfPrintMode`), così risulta ben leggibile anche catturata da sola, senza dipendere dal padding del contenitore `.card` che la racchiudeva prima; la vista in-app resta invariata (il padding si applica solo in modo stampa).

**Nuova intestazione di pagina** (richiesta esplicita di Alby): ogni pagina di contenuto ha ora, oltre al piè di pagina già esistente, anche un'intestazione in alto con il **logo del gioco allineato a destra** — nuova funzione `_drawPageHeader`, logo caricato una sola volta (`LOGO_EMBEDDED`, già usato altrove nell'app) e riusato per tutte le pagine.

**Verifica pre-consegna:** simulazione della logica `forceNewPage` con pezzi sintetici (confermato: ogni giocatore sempre su una pagina propria, mai insieme a un altro); cattura reale con html2canvas di righe giocatore singole dal dataset di test a 45 giocatori (altezze variabili) — tutte catturate correttamente, altezze comprese tra 344 e 604px canvas, ben sotto qualunque limite di pagina; caricamento e disegno del logo nell'intestazione verificato numericamente (pixel non-sfondo trovati nell'area attesa in alto a destra).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.795→v1.796).

---

## v1.795 — 2026-08-04 — Riepilogo Stagione PDF: fix del problema introdotto dal fix precedente

Alby ha mandato due nuovi screenshot ("non ci siamo... sei finito sopra al piè di pagina e i dati sono messi male e tagliati"). Aveva ragione: il fix v1.794 (continua a riempire la pagina invece di chiuderla subito) aveva introdotto un problema nuovo e diverso — non più un taglio a metà riga, ma un vero **sconfinamento**: quando la protezione anti-taglio estende un pezzo oltre lo spazio `available` rimasto sulla pagina corrente (per includere una riga intera), quel pezzo veniva comunque disegnato a partire da dove eravamo arrivati — finendo dentro o oltre la zona riservata al piè di pagina, sovrapposto al testo "Amici FC — ... Pagina X di Y" o addirittura tagliato dal bordo del canvas.

**Fix**: aggiunto un controllo esplicito PRIMA di disegnare — se il pezzo (esteso dalla protezione) non entra nello spazio rimasto E la pagina corrente ha già del contenuto, la pagina si chiude subito COSÌ COM'È (senza disegnare quel pezzo), e il pezzo viene ritentato per intero su una pagina nuova, dove c'è tutto lo spazio di una pagina intera per contenerlo. Se invece la pagina è già vuota e il pezzo non entra comunque (caso patologico: una singola riga più alta di un'intera pagina), viene disegnato ugualmente come ultima risorsa — mai perdita di contenuto, ma questo caso non si verifica con dati reali.

**Verifica pre-consegna**: stesso dataset di test (45 giocatori, altezze fortemente variabili, html2canvas vero, pagina A4 realistica) con tre controlli distinti eseguiti insieme: 1) nessun disegno supera lo spazio riservato al contenuto (il bug appena descritto) — **zero violazioni**; 2) nessuna riga tagliata tra pagine — **zero violazioni**; 3) riempimento pagina — **9 pagine per 45 giocatori, 85.6% di riempimento medio** (leggermente più conservativo delle 8 pagine di ieri, per via del margine di sicurezza aggiunto, ma sempre enormemente meglio delle 45 pagine — un giocatore a testa — di prima di tutti questi fix).

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.794→v1.795).

---

## v1.794 — 2026-08-04 — Riepilogo Stagione PDF: fix RADICALE del riempimento pagina

Alby ha mandato un nuovo screenshot ("basta ora, risolvi") mostrando Treno, Pallone d'Oro e Razor: guardandolo con attenzione, **nessuna riga era effettivamente tagliata** — ogni card era completa. Il vero problema era un altro, e più grave: **ogni giocatore finiva da solo su una pagina quasi interamente bianca**, invece di condividerla con altri come prima dei fix del 3/8. Un giocatore per pagina invece di 5-6 è un difetto enorme (spreco di carta/spazio, PDF gonfiato), anche se tecnicamente non era "un taglio".

**Causa di fondo, trovata ripercorrendo tutta la logica di riempimento pagina** (non solo quella di taglio riga già corretta il giorno prima): la funzione che assembla le pagine chiamava **`finishPage()` (chiusura pagina) subito dopo QUALSIASI taglio**, sempre, incondizionatamente — un'assunzione valida quando i tagli cadevano vicino al bordo naturale della pagina (spazio quasi tutto usato), ma diventata sbagliata dal 3/8/2026: da quel giorno il taglio può essere **anticipato** apposta per non spezzare una riga a metà, il che spesso lascia ancora **molto** spazio libero sulla pagina corrente. Il codice, però, la chiudeva comunque come se fosse piena — sprecando quello spazio ogni singola volta che la protezione anti-taglio scattava (cioè quasi sempre, con righe alte come quelle dell'Annuario).

**Fix**: la pagina si chiude ora solo se lo spazio rimasto dopo il taglio è sotto una soglia minima (150px canvas); altrimenti il ciclo continua sulla stessa pagina e il turno successivo calcola di nuovo quanto spazio resta, provando a incastrarci altro contenuto — proprio come dovrebbe funzionare un normale "bin packing" di pagina.

**Verifica pre-consegna**: stesso dataset di test del giorno prima (45 giocatori, altezze di riga fortemente variabili, html2canvas vero, logica di taglio copiata 1:1 dal codice) simulato con una pagina A4 realistica (non lo stress-test a pagine piccole): **da 45 pagine (1 giocatore a testa) a 8 pagine**, riempimento medio **96.3%** (range 56–104%, l'ultima pagina naturalmente più vuota a fine contenuto), **zero righe tagliate** confermato di nuovo.

**Nota per il futuro**: questo bug non era specifico dell'Annuario — la stessa funzione di riempimento pagina è condivisa da tutte le sezioni del PDF (partite, formazioni, ecc.), quindi il fix migliora il riempimento ovunque la protezione anti-taglio scatta, non solo lì.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.793→v1.794).

---

## v1.793 — 2026-08-03 — Riepilogo Stagione PDF: trovato e corretto il VERO bug del taglio riga nell'Annuario

Alby ha segnalato che il taglio persisteva anche dopo il fix v1.792, e — cosa fondamentale — ha allegato il **PDF reale generato dall'app**, non solo uno screenshot. Controllandolo pagina per pagina, inizialmente sembrava tutto a posto (Fulmine/Diesel, le pagine del suo screenshot precedente, risultavano intatte). Ma Alby ha indicato un caso specifico — **"Mister X" a pagina 73** — che ha rivelato il problema reale: l'intestazione "Mister X · Centrocampista · ambidestro · OVR 71" restava sola in fondo a pagina 72, mentre foto, statistiche e testo AI ripartivano da zero in cima a pagina 73, **senza ripetere l'intestazione**. Riga tagliata a metà, nonostante la protezione introdotta in v1.792.

**Indagine e causa reale** (questa volta verificata con un test end-to-end completo: html2canvas vero + la stessa identica logica di taglio pagina del codice, non solo ragionamento teorico):

1. **Bug logico**: nel controllo delle zone protette, quando il punto di taglio cadeva dentro una riga che era **già "in corso" nella pagina corrente** (la riga più recente, il cui inizio coincide con l'inizio di ciò che resta da disegnare), il codice segnalava il problema ma **non correggeva il taglio** — lo lasciava esattamente dov'era, anche se cadeva a metà riga. Corretto: in questo caso il taglio viene ora esteso fino alla fine della riga (inclusa per intero sulla pagina corrente), non lasciato a metà.
2. **Bug geometrico, la causa più profonda**: verificato con Playwright che le righe dell'Annuario sono **perfettamente adiacenti — zero gap reale** tra una riga e la successiva (il bordo superiore e il padding-top di ogni riga fanno parte del box della riga stessa, non sono uno spazio "tra" due righe). Il margine di sicurezza di 8px per lato usato per le immagini (ereditato senza pensarci per le righe in v1.792) faceva quindi SEMPRE sovrapporre le zone protette di righe consecutive — e il codice, trovando un punto di taglio dentro una sovrapposizione, **rimbalzava all'infinito** tra "sposta prima" e "estendi dopo" senza mai uscirne (bloccato solo da un contatore di sicurezza), lasciando il taglio in un punto arbitrario a metà riga — esattamente il pattern osservato con Mister X.

**Fix applicato**: le righe dell'Annuario ora usano un margine di sicurezza di **0** (il loro confine è già geometricamente esatto, non serve assorbire imprecisioni), mentre le immagini mantengono il loro margine di 8px (tarato per la Sezione D). Aggiunta anche una fusione di sicurezza per le sole sovrapposizioni VERE residue (es. il margine di un'immagine che sconfina leggermente nella riga precedente — locale, non a catena).

**Verifica pre-consegna, questa volta molto più rigorosa**: dataset di test con altezze di riga fortemente variabili (testo AI corto/lungo misto, sparkline presente/assente, come nei dati reali), catturato con html2canvas vero, con la stessa identica logica di taglio del codice copiata 1:1 (non un'approssimazione) — verificato che **nessuna riga** (non solo le foto) venga mai spezzata tra due pagine, in uno stress-test a pagine piccole che forza più di 40 tagli. Riprodotto anche il bug esatto con la logica precedente (rimbalzo infinito tracciato passo-passo) per confermare la causa prima di correggerla.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.792→v1.793).

---

## v1.792 — 2026-08-03 — Gestisci Gruppi in Impostazioni, fix taglio foto Annuario, hardening Inspector

Tre correzioni su segnalazione diretta di Alby.

**1) Impostazioni — Gestisci Gruppi:** nuova card "👥 Gruppo" in cima a Impostazioni con il pulsante "⚙️ Gestisci Gruppi" (stessa azione già raggiungibile premendo sul nome del gruppo in alto e poi "Gestisci Gruppi" dal selettore).

**2) Riepilogo Stagione PDF — foto giocatore tagliata tra pagine (Annuario):** segnalato con screenshot. Causa probabile: l'aggiunta dello sparkline in v1.791 ha reso ogni riga giocatore più alta, e la protezione esistente (zona protetta = solo il bounding box della singola `<img>`, introdotta il 26/7/2026 per le immagini di Sezione D) non copriva il resto della riga (testo + sparkline) — un taglio poteva quindi cadere subito sopra o sotto la foto senza tecnicamente "toccarla", ma spezzando comunque la riga in un punto che nello screenshot appariva come foto tagliata. Fix: ogni riga giocatore dell'Annuario (nuova classe `rp-annuario-row`) viene ora protetta per intero come blocco atomico, in aggiunta (non in sostituzione) alla protezione della singola immagine — verificato con Playwright che la zona protetta della riga contenga sempre completamente quella della foto, per più righe. Effetto collaterale noto e accettato: righe adiacenti molto ravvicinate possono generare zone protette che si sovrappongono leggermente (stesso margine di sicurezza di 8px già in uso, applicato ora anche alle righe), causando in rari casi uno spreco di qualche decina di pixel di spazio bianco — preferito a qualsiasi rischio di taglio a metà contenuto.

**3) Inspector — "Archivio Stagioni" non rispondeva al click:** non riprodotto con dati sintetici standard, ma la causa più probabile individuata: il nuovo calcolo del badge "📖 Riepiloghi Stagione" (v6, 2/8/2026) leggeva `DB.seasonSummary` assumendo sempre il formato nuovo (`seasonSummary/{gruppo}/{archivioId}`) — se sul database reale fosse rimasta anche una sola entry nel formato vecchio pre-migrazione (`seasonSummary/{gruppo}` diretto, senza nesting), il calcolo lanciava un'eccezione che interrompeva la valutazione dell'intera sidebar (tutti i badge vengono calcolati nella stessa espressione), lasciando il menu in uno stato inconsistente — spiegherebbe perché proprio "Archivio Stagioni", costruita subito prima nella stessa sidebar, sembrava non rispondere. Reso l'intero calcolo (badge + vista Riepiloghi Stagione) difensivo: qualunque entry priva di `archivioId` valido viene scartata silenziosamente invece di interrompere l'esecuzione. Verificato con Playwright iniettando esplicitamente dati nel vecchio formato: nessuna eccezione, entrambe le viste (Archivio Stagioni e Riepiloghi Stagione) si aprono correttamente. **Se il problema persiste dopo questo aggiornamento, serve il messaggio di errore preciso dalla console del browser (F12) per individuare la causa reale.**

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.791→v1.792), `firebase-inspector-v6.html` (nessun bump di versione numerica, resta v6).

---

## v1.791 — 2026-08-02 — Riepilogo Stagione: Vittorie/Pareggi/Sconfitte + sparkline nell'Annuario (terzo dei nuovi punti backlog)

Terzo dei quattro item di backlog richiesti da Alby il 2/8/2026 (resta: nuova Card AI testuale "Rivalità della giornata"). Decisioni prese con Alby prima di implementare: sparkline nel tempo (partita per partita), non un riepilogo a totali; stessa stagione già riepilogata nel resto del PDF (quella in fase di archiviazione, non "carriera").

**Cosa è stato costruito:**
- `playerFormHistory` (già esistente, usata da "Andamento Forma" nella scheda giocatore e dal confronto Testa a Testa) ha ora un terzo parametro opzionale `cap` (default 10, invariato per gli usi esistenti) — permette di richiedere l'intera stagione invece delle sole ultime 10 partite, senza duplicare la logica di calcolo vittoria/pareggio/sconfitta in un secondo posto.
- `buildSeasonSummaryTestSectionE` (la funzione che costruisce l'Annuario — usata sia per l'anteprima live sia per il salvataggio reale dello snapshot, stessa funzione unica) ora calcola anche `vittorie`/`pareggi`/`sconfitte` e l'intero `formHistory` della stagione per ogni giocatore, derivandoli dallo stesso array anziché ricalcolare la logica una seconda volta.
- **Annuario (vista in app, catturata via html2canvas per il PDF)**: nuova riga "✅ NV · ➖ NP · ❌ NS (su N presenze)" per ogni giocatore, più un mini-sparkline SVG (linea, nessun pallino per non affollare con stagioni lunghe) che mostra l'andamento dall'inizio alla fine della stagione.
- Aggiunta la stessa riga V/P/S anche al log testuale di Zona Diagnostica, per coerenza.

**Verifica pre-consegna:** verifica numerica isolata della logica V/P/S e formHistory con dati sintetici noti (5 partite, sequenza V-V-P-S-V attesa e confermata esatta), verifica visiva dello sparkline con Playwright su un caso realistico a 20 partite, `node --check` sul blocco script (OK), bilanciamento `<div>` (2018→2019, +1 coerente con il nuovo elemento SVG), caricamento app senza errori JS.

**Ancora aperto:** nessun impatto sul PDF vettoriale legacy (dismesso), lo sparkline vive solo nella vista HTML catturata — nessuna azione ulteriore necessaria perché html2canvas cattura il DOM così com'è.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.790→v1.791).

---

## v1.790 — 2026-08-02 — Piccola correzione placeholder Squadra del Cuore

Corretto l'esempio nel placeholder del campo Squadra del Cuore ("Es: Inter, Milan, Juventus..." → "Es: Juventus, Barcellona, Arsenal...") su segnalazione di Alby.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.789→v1.790).

---

## v1.789 — 2026-08-02 — Squadra del Cuore (secondo dei nuovi punti backlog)

Secondo dei quattro item di backlog richiesti da Alby il 2/8/2026 (restano: grafico W/D/L + contatori nell'annuario del Riepilogo Stagionale, nuova Card AI testuale "Rivalità della giornata").

**Cosa è stato costruito:**
- Nuovo campo `squadraCuore` sul giocatore (form Modifica/Aggiungi, testo libero, opzionale, subito dopo Numero Preferito).
- **Identikit AI, Trash Talk e Pronostico** (i tre confermati da Alby, non solo Identikit): la squadra del cuore, se impostata, viene inclusa nel profilo inviato al prompt come `squadra_cuore` — l'AI può usarla per una battuta/parallelo se pertinente, non è mai obbligatoria né forzata.
- **Scheda giocatore in-app**: mostrata accanto a Numero Preferito/Vittorie/Pareggi/Sconfitte (aggiunti in v1.788) quando impostata.

**Verifica pre-consegna:** `node --check` sul blocco script principale (OK), bilanciamento `<div>` (2015→2018, +3 coerenti con i nuovi elementi), caricamento app senza errori JS.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.788→v1.789).

---

## v1.788 — 2026-08-02 — Filigrana numero ridisegnata (diagonale, full-width) + Vittorie/Pareggi/Sconfitte in scheda giocatore

Rifinitura su segnalazione di Alby subito dopo la v1.787: la filigrana del numero preferito nella **maschera giocatore in-app** (non nella card PNG, che resta invariata) era troppo piccola e confinata all'angolo in alto a destra.

**Filigrana ridisegnata:**
- Ancorata al centro dell'intero blocco header (non più angolo), ruotata a **45°** (`rotate(-45deg)`, sale da sinistra a destra), passa dietro foto/nome/soprannome (che restano `z-index:1` sopra di essa, foto sempre cliccabile).
- Font-size **condizionale per numero di cifre**: 320px per 2 cifre, 440px per 1 cifra — verificato con Playwright + analisi pixel (libreria `sharp`) che in entrambi i casi la filigrana copra effettivamente da bordo a bordo del box header (container fisso a 380px di larghezza, non responsive — uso di `vw` scartato perché avrebbe reso la filigrana enorme su finestre desktop larghe). Un singolo carattere non può fisicamente raggiungere la stessa estensione orizzontale di due cifre affiancate a parità di altezza disponibile (limite geometrico, non di codice) — 440px è il compromesso che massimizza la copertura senza distorsioni.
- Opacità confermata al 12% (leggibilità di foto/testo sopra invariata).

**Nuove statistiche in scheda giocatore:** Vittorie, Pareggi, Sconfitte (calcolate al volo dalla partite della stagione corrente, stessa logica di confronto squadraA/squadraB + risultato già usata da `playerFormHistory` per il grafico Andamento Forma — nuova computed `detailPlayerRecord`, non persistita, non necessita ricalcolo stats esistente) e il Numero Preferito (quando impostato).

**Verifica pre-consegna:** `node --check` sul blocco script (OK), bilanciamento `<div>` (2011→2015, +4 coerenti con le nuove statistiche), caricamento app senza errori JS, verifica geometrica con analisi pixel (bounding box della filigrana rispetto al box header, per 1 e 2 cifre) su harness isolato a larghezza identica al modal reale (380px).

**Ancora da fare (richiesta esplicita, non implementata ora):** Squadra del Cuore — quando costruita, andrà mostrata anche in questa stessa scheda giocatore accanto a Numero/Vittorie/Pareggi/Sconfitte.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.787→v1.788).

---

## v1.787 — 2026-08-02 — Numero Preferito Giocatore (primo dei nuovi punti backlog: Identikit, Squadra del Cuore, Riepilogo Stagionale W/D/L, Card AI Rivalità)

Primo di quattro nuovi item di backlog richiesti da Alby il 2/8/2026 (gli altri tre restano da fare: Squadra del Cuore, grafico andamento W/D/L + contatori nell'annuario del Riepilogo Stagionale, nuova Card AI testuale "Rivalità della giornata" tra le due squadre di una partita).

**Cosa è stato costruito:**
- Nuovo campo `numeroMaglia` sul giocatore (form Modifica/Aggiungi, accanto a "Piede Preferito") — intero 1-99, opzionale, **nessun controllo di unicità** tra giocatori dello stesso gruppo (confermato esplicitamente da Alby: numeri ripetuti sono ammessi). Nessun bump di schema Dexie necessario (campo non indicizzato).
- **Identikit AI** (`_generateNicknames`): il numero, se impostato, viene incluso nel profilo inviato al prompt come `numero_preferito` — l'AI può citarlo con ironia se pertinente (es. legato a un calciatore famoso), non è obbligatorio.
- **Card PNG condivisibile del giocatore** (`drawPlayerCardCanvas`): la filigrana pallone esistente (angolo alto a destra, stile "sticker" semi-trasparente) viene **sostituita** — non convivono — da una filigrana numero grande (font-weight 900, opacità 20%, dimensione adattiva a 1 o 2 cifre) quando il giocatore ha un numero impostato; altrimenti resta il pallone di sempre, nessuna regressione.
- **Maschera giocatore in-app** (modale aperta da "Giocatori"): stesso trattamento filigrana, riusando lo stile watermark numero già esistente nelle card Home (font-weight 900, opacità 10%, `pointer-events:none`), posizionato in alto a destra dell'header, dietro foto/nome/badge — verificato con Playwright che l'avatar foto resti sempre cliccabile/in primo piano sopra la filigrana (richiede `position:relative;z-index:1` sugli elementi non posizionati, altrimenti gli elementi `position:absolute` dipingerebbero sempre sopra per via delle regole di stacking CSS, indipendentemente dallo z-index).

**Verifica pre-consegna:** `node --check` sul blocco script principale (OK), conteggio bilanciamento `<div>` (2008→2011, +3 coerenti con i nuovi elementi aggiunti, nessuna regressione), Playwright: caricamento app senza errori JS, rendering isolato della filigrana numero su canvas con verifica numerica dei pixel (non vuota, non fuori schermo), verifica z-index/stacking order con `elementFromPoint` per confermare che la foto giocatore resti sopra la filigrana.

### File toccati

`amici-fc.html`, `sw.js`, `version.json` (v1.786→v1.787).

---

## v1.766 → v1.786 — 2026-07-29/08-01 — Pagelle Multi-Utente (voti condivisi): costruzione completa + bug strutturale grave trovato durante i test

Sessione lunghissima, quasi interamente dedicata a costruire da zero la funzionalità di voto condiviso per le partite ("Pagelle Multi-Utente") e a testarla a fondo con dati reali. Il test meticoloso di Alby ha fatto emergere diversi bug seri, alcuni dei quali pre-esistenti e del tutto scollegati dalla nuova funzionalità.

### La funzionalità costruita

- **Regole di sicurezza Firebase**: PIN a 6 cifre hashati (SHA-256, mai scaricati in locale), voti privati leggibili solo dall'admin, eligibilità (`_meta`) pubblica per permettere ai votanti di vedersi nell'elenco senza login.
- **Gestione PIN in-app**: generazione/rigenerazione per qualsiasi admin, con conferma esplicita.
- **Pagina di voto pubblica** (link condiviso via WhatsApp, nessun login): identificazione automatica del votante tramite tentativo di scrittura col PIN (niente più schermata "chi sei", rischio di sicurezza rimosso su richiesta di Alby), votazione un giocatore alla volta raggruppata per squadra/ruolo, validazione voto (virgola/punto, step 0.5).
- **Gestione admin**: apri/chiudi/riapri votazione da "Modifica Partita", con soglia di scarto voti anomali configurabile **per gruppo** (stesso schema già in uso per "Assist nelle Card AI").
- **Terza modalità "Vota con gli amici"** nel flusso "Gioca questa": salva la partita con voto in sospeso (le statistiche aggregate esistenti ignorano già correttamente i voti non impostati, nessuna nuova logica necessaria), apre automaticamente la votazione, mostra un box per preparare foto/titolo/note dell'articolo AI in anticipo (il commento vero e proprio resta bloccato fino alla chiusura del voto — richiede i dati che il voto stesso produce).
- **Inspector — vista "Votazioni"**: chi ha votato/chi manca, dettaglio dei singoli voti ricevuti per giocatore, anteprima del calcolo finale (mediana ± soglia di scarto) prima ancora di chiudere davvero il voto; rilevamento e pulizia delle sessioni orfane (partita eliminata ma dati di voto rimasti su Firebase).
- Badge "🗳️ Votazione in corso" in ogni lista partite (home, calendario, ultime partite); nella pagina di voto: logo/slogan dell'app, foto dei giocatori, statistiche della partita (gol/assist/autogol/rigori) e Uomo Partita visibili mentre si vota, bottone "Condividi" con testo pronto per WhatsApp/Telegram.

### I bug trovati durante il test — dal più superficiale al più grave

**Sync silenzioso senza retry** (v1.774): `chiudiVotazione()` si affidava al sync interno di `forceRecomputeStats()`, un solo tentativo e senza alcun avviso in caso di fallimento — il voto veniva calcolato e scritto in locale, ma se il token non era valido in quel preciso istante Firebase non riceveva mai l'aggiornamento, senza che nessuno se ne accorgesse. Fix: `syncToCloudWithRetry` esplicito (3 tentativi, avviso visibile in caso di fallimento reale).

**Merge/risoluzione conflitti che scartava il voto appena chiuso** (v1.775): anche col sync riuscito, la logica generica di `syncToCloud` (pensata per più dispositivi: tiene la versione con `updatedAt` più recente) poteva scartare il voto appena calcolato se Firebase risultava "più recente" per qualsiasi motivo pregresso — scoperto grazie al log di Alby, che mostrava "sync riuscito" eppure Firebase restava con i dati vecchi. Fix: scrittura diretta e garantita sul percorso Firebase di quella specifica partita, prima e a prescindere dal sync generico.

**Il più grave: id numerico locale al posto dell'uid in `squadraA`/`squadraB`** (v1.782). Segnalato da Alby dopo un test con formazione generata dall'AI: tutti e 12 i giocatori di quella partita risultavano con id numerico locale invece di uid (confermato con Inspector: 12 su 12 orfani). **Non era un problema di "Vota con gli amici"** — riguardava direttamente i generatori di formazione "📊 Consigliata" e "🤖 AI", usati da tutte le modalità di gioco, e probabilmente presente da molto tempo prima di questa sessione. Trovate e corrette 4 istanze indipendenti dello stesso errore (`p.id` invece di `p.uid`): `buildBalancedTeams` (portiere e primi due attaccanti assegnati SEMPRE con l'id sbagliato, non un caso occasionale), la lettura della risposta dell'AI in `generateFormationsWithAI` (causa principale — risolveva ogni nome in id invece che uid, colpiva il 100% dei giocatori), l'editor di una formazione già creata, e `splitGK` (che altrimenti si sarebbe rotta silenziosamente confrontando id con uid dopo la correzione degli altri tre punti). Corretta anche una piccola incoerenza scollegata trovata durante la ricerca, nello stesso file, nel calcolo della "rivalità storica" delle Card AI.

**v-cloak mancante** (v1.778): flash di sintassi Vue grezza (tipo `{{ voteSelectedVoter.nomeCompleto }}`) visibile per un istante all'apertura/aggiornamento dell'app — mancava la protezione standard di Vue contro il "flash di template non compilato". Probabilmente la stessa causa di un flash "tipo voto" segnalato giorni prima.

**Foto giocatori mancanti in votazione** (v1.780): la pagina di voto leggeva la foto solo dal campo inline del giocatore, ma dopo la migrazione delle foto in un nodo Firebase separato (`playerPhotos/{uid}`) quel campo risulta quasi sempre vuoto — la pagina di voto non conosceva questo secondo nodo.

**Tre bug nella modale "Link Votazione"** (v1.778): "Copia Link" non funzionava (stessa causa di un bug "Link" precedente — espressione inline con più istruzioni separate da `;` che Vue non esegue); la modale appariva trasparente col testo in basso a sinistra (classe CSS `modal` usata al posto di quella vera, `modal-sheet` — stesso errore trovato anche nella modale di rivelazione PIN); si chiudeva cliccando fuori (ora solo col bottone "Chiudi").

**Eliminare una partita con voto in corso lasciava dati orfani su Firebase** (v1.781): ora avvisa esplicitamente prima di procedere e pulisce i dati associati; Inspector ha un nuovo strumento per pulire anche le sessioni già orfane trovate.

### Rifiniture UX su segnalazione di Alby (v1.783 → v1.786)

Le formazioni già giocate spariscono dalla lista attiva (restano consultabili nella partita corrispondente sotto "Partite"). Durante il voto si vedono ora anche le statistiche del giocatore (gol/assist/autogol/rigori) e se è stato eletto Uomo Partita. Nella modalità "Uno alla Volta": box colorato per squadra attorno ai dati di ogni giocatore durante l'inserimento; "Riepilogo Finale →" bloccato finché non si seleziona l'Uomo Partita **e** si conferma il risultato (prima si poteva proseguire senza nessuno dei due); rimosso il bottone "Salva senza AI"; la sezione successiva rinominata da "Articolo AI" a "Riepilogo Finale" con testo che chiarisce che tutto è opzionale. Nel menu di scelta modalità: tolte le etichette "CONSIGLIATO" e "🧪 Test", le tre opzioni ora hanno tutte un bordo pieno con colori diversi coerenti con l'app.

### File toccati

`amici-fc.html` (v1.766→v1.786), `sw.js`, `version.json` ad ogni bump; `firebase-inspector-v6.html` (vista Votazioni, pulizia orfane).

### Cosa resta aperto

Vedi `PROMPT-PROSSIMA-CHAT.md` per il report completo — in breve: una funzione esplicita di "azzera tutti i voti" (segnata per il futuro, non richiesta ora), il limite di piattaforma sulla condivisione immagine+testo tra iPhone/Android (irrisolvibile con certezza lato nostro), e il backlog generale invariato (fix strutturale sync partite/giocatori, ruolo portiere-che-gioca-fuori, tema chiaro).

---

## v1.756 → v1.765 — 2026-07-26/27 — Inspector v6 completo + saga AI Cards (TrashTalk/Soprannomi/Pronostico bloccati)

Sessione molto lunga e densa, partita da due fix iOS minori ed esplosa in una revisione completa dell'Inspector e nella caccia a tre bug indipendenti (ma imparentati) che bloccavano silenziosamente le AI Cards da settimane. Riassunto per chi riprende da qui.

### iOS — due fix cosmetici (v1.756)

Segnalati da utenti iOS: font diversi da Android, banner aggiornamento schiacciato contro il notch. Causa più probabile (mai confermata al 100%, bug noti e documentati di WebKit): `black-translucent` per la status bar è deprecato da Apple e ha comportamento incoerente sulle versioni recenti di iOS; il preconnect verso `fonts.gstatic.com` (dove risiedono i file font veri, non solo il CSS) mancava. Fix: `black-translucent` → `black`, aggiunto il preconnect mancante.

### Inspector v6 — riscrittura completa (`firebase-inspector-v5.html` → `firebase-inspector-v6.html`)

Lavoro in più fasi, tutte proposte e confermate da Alby prima di procedere:

1. **Rimozione credenziali hardcoded**: `DB_PROFILES_SEED` (apiKey/email/URL di Produzione e Test) e `TEST_CFG` (incluse una **password in chiaro** per l'account Test Suite) erano scritte nel codice sorgente. Sostituite con una modale "⚙️ Configura credenziali" che salva tutto in `localStorage` del browser, mai nel file. Bug di consegna scoperto e risolto nello stesso giro: un errore di editing aveva lasciato la nuova modale annidata dentro quella di Login (quindi invisibile), e un `getActiveDb()` con match falso-positivo su url vuoto faceva sembrare "già connesso a Produzione" un Inspector mai configurato.
2. **Pulizia menu — rimozione tool morti/duplicati**: "Ripristina backup" (Manutenzione) rimossa — usava `PUT` invece di `PATCH`, scartava `archivedSeasons`, non ripristinava `aiCards` dal backup; l'unica funzione di restore supportata resta "Ripristina da Backup JSON" (Avanzato→Backup). Trovato e rimosso un secondo duplicato: "Migrazione Foto (v2)" faceva lo stesso lavoro di una card già presente dentro "Sync" — eliminate 238 righe di codice ridondante. Rimossi due link morti verso una vista "maint-migrate" già cancellata in passato.
3. **Riorganizzazione completa del menu**: Statistiche Rapide spostata sopra Gruppi in "Dati"; Sync, Dispositivi, Log Attività, JSON Grezzo, Audit ID, Backup, Test Suite confluiti in un unico gruppo "Manutenzione" **sempre visibile** (prima nascosto senza login — ora le viste di sola lettura restano accessibili, solo le azioni di scrittura richiedono ancora il login); "Deprecato" e "Obsoleti" unificate in una sola sezione (erano concettualmente la stessa cosa, causavano confusione).
4. **Redesign responsive + tipografico**: menu a scomparsa (hamburger) sotto i 768px con backdrop e chiusura automatica alla selezione; font Fredoka One sui titoli (coerente con l'app), system-font sui dati/tabelle; banner "STAI OPERANDO SU: PRODUZIONE" con pulse discreto (rispetta `prefers-reduced-motion`); fix di un bug di overflow verticale della modale credenziali (ora `max-height` + scroll interno).
5. **Dashboard "Stato Database" a semafori**: nuova funzione condivisa `computeAuditSummary()` (stessa logica di Audit ID, niente doppioni) usata sia per i semafori 🟢🟡🔴 in Dashboard sia per un triangolo ⚠️ nel menu accanto ad "Audit ID" quando ci sono problemi — **non** su "Analisi DB"/"AI Status" (rimosso dopo segnalazione di Alby: quelle pagine non spiegavano il warning, il triangolo lì era fuorviante).
6. **Fix minori su segnalazione di Alby**: colonna "Giocatore" mancante nella tabella Soprannomi AI (il nome era già salvato in ogni voce come `nomeOriginale`, semplicemente non mostrato); TTL "Scaduto" fuorviante sui Soprannomi (calcolo a calendario fisso di 7gg, sostituito col vero criterio per-giocatore, vedi sotto).

### La saga delle AI Cards bloccate — tre bug indipendenti, stessa famiglia

Il filo conduttore di quasi tutta la sessione: un pattern anti-pattern già noto per l'Hall of Fame (Regola d'Oro 22, "flag a tempo fisso non deve gatekeepare un compito calendario-specifico") si è rivelato presente, in forme leggermente diverse, in **quattro punti separati** mai coperti dal fix originale del 18/7. Vedi Regola d'Oro 38 per il quadro completo.

**TrashTalk mancante per una partita specifica** (segnalato da Alby: partita del 23/07 senza Trash Talk). Tre round di indagine:
- v1.757: rimosso un gate "non generato negli ultimi 3 giorni" (timestamp locale non legato alla partita) sia al salvataggio partita sia sulle soglie di ritorno in foreground (10/15 minuti, ridondanti perché `checkSyncNeeded()` ha già un freno interno da 60s).
- v1.758: stesso gate trovato anche nel pulsante "Rigenera" manuale, rimosso.
- v1.759/v1.761/v1.762: **il vero bug**, trovato solo al terzo giro con un log reale di Alby — `_forceGenerateTrashTalk` ("Azzera e Rigenera", l'unico modo per testare senza incappare nel già-esistente) leggeva il nome giocatore da `statisticheGiocatori`, che non ha **mai** avuto un campo nome (solo `playerId`, vedi `saveMatch()`) — restituiva sempre `"?"` all'AI, indipendentemente da come veniva gestito il campo target nei tentativi precedenti (testo libero v1.759, numero v1.761, poi assegnazione lato codice per posizione invece che richiesta all'AI, v1.762 — quest'ultimo pattern resta comunque il più robusto e va mantenuto). Vedi Regole d'Oro 39/40.

**Soprannomi AI "6 da aggiornare" ma mai rigenerati da soli** (v1.763): il controllo di init verificava solo i soprannomi COMPLETAMENTE mancanti, mai quelli scaduti (4+ partite nuove dal loro ultimo soprannome) — criterio per-giocatore, non a calendario. Fix: chiamare sempre `_generateNicknames()` (che ha già il controllo corretto al suo interno). **Regressione auto-inflitta scoperta subito dopo dallo stesso Alby** (v1.765): il nuovo controllo girava PRIMA che `_loadAiNicknames()` avesse ricaricato i 20 soprannomi in memoria — vedeva la cache vuota e rigenerava tutti e 20 ad ogni avvio, bruciando quota AI (errori 429 nel log). Fix: invertito l'ordine, dati caricati prima del controllo. Vedi Regola d'Oro 42.

**Pronostico fermo al 23/06 per oltre un mese, "scrive sempre le stesse cose"** (v1.764): un log fornito da Alby (zero righe `[Pronostico]` in un ciclo di init) ha isolato la causa in un colpo solo — durante il download da Firebase (`syncFromCloud`), il flag veniva riattivato SEMPRE appena Firebase aveva un pronostico, qualunque fosse la sua età: loop che si autoalimenta (contenuto vecchio mai rigenerato perché il flag sempre valido, ogni sync lo confermava di nuovo). Stesso principio già corretto il 18/7 per la cache locale, ma quel fix non copriva il download da Firebase. Fix: riattiva solo se il contenuto è davvero fresco (<7gg); spostato anche il controllo di auto-rigenerazione prima del bivio fast-path/full-init (stesso motivo dei Soprannomi). **Nota per Alby**: dopo il deploy, il flag può restare "valido" per il tempo residuo di un'attivazione PRECEDENTE al fix (localStorage non si autocorregge retroattivamente) — usare "Azzera e Rigenera" una volta per resettare, poi il ciclo di 7gg funziona da solo.

### Bug architetturale trovato (non ancora risolto nel codice, workaround operativo disponibile)

**Un fix applicato direttamente su Firebase via Inspector non si propaga ai dispositivi con dati locali più vecchi.** Scoperto quando l'id legacy di Evans (2155), corretto con "Correggi ID Legacy", è ricomparso dopo che un dispositivo ha fatto un upload di routine: `syncToCloud` costruisce il payload partite/giocatori interamente dal Dexie locale, senza merge con Firebase (a differenza delle AI Cards). **Workaround verificato e funzionante**: dopo ogni correzione via Inspector, usare "⚡ Forza Sync Globale" (Manutenzione→Sync) — forza tutti i dispositivi a scaricare tutto da zero al prossimo avvio, prima di poter fare qualsiasi upload. Un fix strutturale (merge vero anche per partite/giocatori, non solo AI Cards) resta possibile ma non ancora proposto/discusso — vedi Regola d'Oro 41.

### Fix cosmetico

**v1.760**: durante l'aggiornamento app (banner "Aggiorna"), per ~1 secondo restava visibile la schermata precedente prima del reload — se si era sul Riepilogo Stagione con il PDF in corso, si vedeva un flash di "Genero PDF...". Aggiunto un overlay a schermo intero dedicato all'aggiornamento, z-index più alto di ogni altro overlay dell'app.

### File toccati

`amici-fc.html` (v1.756→v1.765), `sw.js`, `version.json` ad ogni bump; `firebase-inspector-v5.html` rinominato `firebase-inspector-v6.html` durante la sessione.

### Cosa resta aperto

Vedi `PROMPT-PROSSIMA-CHAT.md` per il report completo.

---

## v1.741 → v1.755 — 2026-07-25/26 — PDF Riepilogo Stagione: riscrittura completa HTML+CSS+html2canvas, integrazione finale

Sessione lunga e densa: da zero a un PDF Riepilogo Stagione completo e funzionante, sostituendo del tutto la vecchia versione vettoriale jsPDF (direzione già confermata da Alby il 20/7, vedi Regola d'Oro 27). Riassunto per chi riprende da qui.

### Cosa è stato costruito (in ordine)

- **v1.741-1742** — Scaffolding + Copertina + Chiusura: pagine costruite da zero in HTML/CSS (filigrana di emoji sparse in stile hero card, logo letto a runtime da `.splash-logo`), catturate offscreen con html2canvas. Fix font (Fredoka One con `font-weight:900` forzato causava fallback silenzioso a un font di sistema in html2canvas — tolto il peso forzato).
- **v1.743-1744** — Tutte le sezioni intermedie (Numeri, Oscar, Classifiche, Le partite, Annuario, Gabbione, Formazioni, Curiosità) catturate dalla vista Riepilogo Stagione già esistente invece di essere ridisegnate. "Modo stampa" per Sezione D (tutte le partite aperte, frecce nascoste). Tema forzato chiaro + larghezza mobile durante la generazione (poi nascosti da un overlay, vedi sotto). Fix: il pulsante di test era invisibile fuori dalla vista Riepilogo per colpa di un `v-if` sbagliato.
- **v1.745-1747** — Tre fix su segnalazione di Alby con screenshot: (1) box bianchi tra le sezioni → flusso continuo invece di una pagina nuova forzata per sezione; (2) testo tagliato a metà riga → il taglio cerca la riga di sfondo più vicina invece di tagliare a un'altezza fissa; (3) filigrane assenti nelle pagine intermedie → aggiunte; (4) silhouette assente per giocatori senza foto → html2canvas non renderizza `<img>` con SVG base64, rasterizzata in PNG prima della cattura (regola 36). Aggiunto piè di pagina (numero pagina + nome app), poi corretto un bug di sovrapposizione col contenuto riservando sempre spazio in fondo pagina.
- **v1.748** — Integrazione finale: pulsante reale "Condividi PDF" spostato in cima alla vista (prima in fondo, poco visibile) e collegato alla nuova versione. Rimossa la vecchia funzione vettoriale (~460 righe) e i pulsanti di test.
- **v1.749-1750** — Overlay di generazione a schermo intero con barra di progresso reale (per sezione), per nascondere il lampo di tema/layout che cambiava sotto gli occhi dell'utente durante la generazione (regola 37). Sfondo portato al 94% di opacità + blur, il 72% iniziale non bastava.
- **v1.751** — Aggiunto il checkbox mancante "Includi immagini delle partite" (la variabile esisteva già ma senza un modo per attivarla) e fix titoli di sottosezione orfani (es. "Assist" rimasto da solo in fondo pagina).
- **v1.752-1755** — Filone "immagini delle partite nel PDF": (1) con molte partite e immagini incluse la sezione risultava completamente vuota → catturare tutta la sezione in un solo scatto superava i limiti di dimensione canvas del browser (regola 32), risolto catturando a lotti di 6 partite (regola 31); (2) le immagini venivano tagliate a metà tra una pagina e l'altra → aggiunte "zone protette" che il taglio pagina non attraversa mai (regola 35); (3) troppo spazio vuoto lasciato dopo un'immagine che non entrava in una pagina → immagini ridotte al 72% della larghezza nel PDF (trovato empiricamente, non è un rapporto lineare); (4) ancora una sottile fetta di immagine tagliata in un caso limite → margine di sicurezza di 8px attorno alle zone protette (margini più ampi o una rifinitura a pixel peggioravano le cose, vedi regola 35).

### Stato finale

Il PDF è completo: Copertina, tutte le sezioni, Chiusura, filigrane, piè di pagina, taglio pagina intelligente, overlay di progresso, toggle immagini partite. File toccati: solo `amici-fc.html` (nessuna modifica a `firebase-inspector-v5.html` in questa sessione).

### Cosa resta aperto (vedi anche `PROMPT-PROSSIMA-CHAT.md`)

- **Promemoria per Alby**: nel prossimo giro di test con dati reali, inserire qualche commento AI su almeno una partita — con dati di prova la Sezione D non ha mai potuto testare quella parte del PDF.
- **Step 9 del piano originale a 9 step del Riepilogo Stagione**: integrazione con l'Inspector (non ancora iniziata).
- Un caso minore noto e accettato: a volte un piccolo spazio vuoto resta dopo un'immagine che non entra in una pagina (prezzo di non tagliarla mai, comunicato e accettato da Alby).

---

## v1.740 — 2026-07-25 — Fix strutturale Riepiloghi duplicati, tool di reset locale, fix font completo

Alby ha rifatto il test con v1.739 e ha mandato il log completo come richiesto — e quel log è stato decisivo.

### La prova nel log: la verifica non stava girando

**Osservazione chiave**: nessuna delle righe diagnostiche aggiunte in v1.739 (`📖 Verifica Riepilogo Stagione...`, `🗑️ Riepilogo Stagione locale... eliminato`, ecc.) compariva da nessuna parte nel log, in nessuno dei tre avvii dell'app prima dell'archiviazione. Questo è prova diretta che quella verifica non stava proprio girando in tempo, non un problema del suo esito.

**Causa reale**: la verifica viveva SOLO dentro `loadSeasonSummarySnapshot()`, chiamata da `selectGroup()` **senza `await`** (fire-and-forget) — non c'era alcuna garanzia che completasse prima che l'utente procedesse ad archiviare. Nel frattempo, `generateSeasonSummarySnapshot()` (la funzione che decide cosa alleggerire) faceva una **query locale grezza e completamente indipendente**, senza mai verificare Firebase per conto proprio. Se la riconciliazione di `loadSeasonSummarySnapshot` non aveva ancora completato (o non era mai partita) nel momento in cui l'utente premeva "Genera Riepilogo", `generateSeasonSummarySnapshot` trovava comunque il vecchio Riepilogo "corrente" — mai verificato — e lo alleggeriva credendolo legittimo.

**Fix strutturale**: estratta la logica di riconciliazione in una funzione condivisa (`_reconcileCurrentSeasonSummary`), ora chiamata **con `await`** direttamente dentro `generateSeasonSummarySnapshot()`, prima di decidere se alleggerire qualcosa. Il controllo Firebase ora è garantito, non importa se e quando `loadSeasonSummarySnapshot` sia già girata.

### Un limite onesto da riconoscere

Va detto con chiarezza, per non ripetere l'errore di annunciare "risolto" senza riserve una quarta volta: **anche con questo fix, i Riepiloghi storici già esistenti da sessioni di test precedenti sullo stesso dispositivo continueranno a comparire.** Non sono residui stantii — sono record storici legittimi, esattamente il comportamento voluto (conservare lo storico per sempre). Inspector scrive solo su Firebase, mai sull'IndexedDB locale del dispositivo di test; nessun meccanismo automatico dovrebbe mai cancellare da solo uno storico legittimo. Per chi, come Alby, ripete lo stesso test di archiviazione più volte sullo stesso dispositivo e vuole davvero ripartire pulito, serve un'azione esplicita.

**Nuovo strumento**: "🧹 Cancella storico Riepiloghi (solo locale, solo questo gruppo)" in Zona Pericolo → sezione Riepilogo Stagione. Cancella tutte le righe locali (correnti e storiche) del gruppo attivo — non tocca Firebase. Pensato esplicitamente per i test ripetuti, non per l'uso normale.

### Fix font/colore/dimensione bottoni — completato

Il fix v1.739 (solo `font-family`) non bastava — segnalato di nuovo da Alby con screenshot, che mostrava anche colore e dimensione del testo diversi dal resto dell'app. Causa: i browser applicano colore e dimensione di sistema ai `<button>` non altrimenti stilizzati, non solo il font. Esteso il reset globale a `color` e `font-size`.

**File toccati**: solo `amici-fc.html`.

**Verifica pre-consegna**: sintassi, bilanciamento, caricamento reale. Test mirato che riproduce lo scenario ESATTO di Alby — chiamata diretta a `generateSeasonSummarySnapshot()` senza mai passare prima da `loadSeasonSummarySnapshot()` (replicando "nessun log di riconciliazione prima dell'archiviazione") — confermato che ora la riconciliazione avviene comunque, sempre, dentro la generazione stessa. Rieseguiti tutti i test di regressione delle versioni precedenti (ciclo multi-stagione, vista storico, backup con più Riepiloghi, barra di progresso): tutti ancora positivi.

---

## v1.739 — 2026-07-25 — Fix font Riepiloghi Stagionali, barra di progresso, più visibilità sul bug del residuo

Alby ha rifatto il test del v1.738: stavolta 3 Riepiloghi invece di 2, più un problema di font nella vista storico, più la richiesta (ripetuta) di un indicatore di avanzamento.

### Fix font non coerenti nella vista "Riepiloghi Stagionali"
**Causa**: i `<button>` HTML non ereditano `font-family` dal `body` per comportamento standard dei browser — solo i bottoni con classe `.btn` lo impostavano esplicitamente. I bottoni-card usati per la lista storico (aggiunti in v1.734) non avevano quella classe, quindi cadevano sul font di sistema del browser invece che su quello dell'app.

**Fix**: reset globale `button { font-family: inherit; }` — sistemico, non si ripresenta su nessun bottone scritto in futuro, non solo su questa vista.

### Barra di progresso durante "Genera Riepilogo Stagione"
Richiesta da Alby due volte. La generazione della Sezione D (una PNG per partita, generata e ricompressa una alla volta) è la parte lenta dell'operazione — prima non c'era alcun feedback oltre a "⏳ Genero...". Aggiunto un contatore reale ("partita 12/40") e una barra di progresso visiva, aggiornati partita per partita tramite un callback passato a `buildSeasonSummaryTestSectionD()`.

### Il bug dei Riepiloghi duplicati — trovata una seconda causa di silenzio
Il fix v1.738 (righe senza `archivioId` mai controllate) era corretto per il caso specifico che copriva, ma Alby ha rifatto il test e ha ottenuto **3** Riepiloghi invece di 1 — segno che esiste un'altra falla. Analizzando `loadSeasonSummarySnapshot()` più a fondo: se **`getValidToken()` non restituisce un token valido nel preciso momento in cui il controllo gira** (es. rinnovo del token Firebase ancora in corso, plausibile nei primi istanti dopo l'avvio dell'app), l'intera verifica veniva **saltata in silenzio** — nessun log, nessun errore, il Riepilogo locale ormai stantio restava marcato come "corrente" indisturbato, pronto per essere scambiato per "la stagione precedente" alla successiva archiviazione.

**Non affermiamo con certezza che questa sia LA causa** — dopo essere stati corretti due volte dalla stessa segnalazione, questa volta si è scelto di non dichiarare "risolto" senza prova diretta. Aggiunta invece **visibilità completa**: ogni ramo della funzione (token assente, richiesta Firebase fallita con codice HTTP, Riepilogo confermato aggiornato, Riepilogo aggiornato da una versione più recente, Riepilogo eliminato perché stantio) ora scrive nel log — prima tre di questi rami erano completamente silenziosi. Riprodotto in test isolato il caso "nessun token disponibile": confermato che ora produce un log invece di fallire senza lasciare traccia.

**File toccati**: solo `amici-fc.html`.

**Verifica pre-consegna**: sintassi, bilanciamento, caricamento reale; test funzionale della barra di progresso (conferma che il contatore avanza 1→N durante la generazione reale); test del caso "nessun token" (conferma che ora produce un log diagnostico). Rieseguiti tutti i test di regressione delle versioni precedenti (ciclo multi-stagione, vista storico, backup con più Riepiloghi, scenario completo v1.738): tutti ancora positivi.

**Nota per Alby**: al prossimo test, il log dirà finalmente con certezza quale dei rami si sta verificando — se emerge davvero "nessun token Firebase valido al momento del controllo", la soluzione sarà probabilmente far aspettare (o riprovare) questo controllo finché il token non è pronto, invece di eseguirlo una volta sola e arrendersi.

---

## v1.738 — 2026-07-25 — Fix: due Riepiloghi Stagionali dopo una sola archiviazione

Alby ha giustamente contestato la mia spiegazione precedente ("hai testato due volte") con una sequenza precisa: backup pulito caricato, una sola archiviazione, due Riepiloghi comparsi.

**Ricostruzione della catena completa**, verificata leggendo anche `firebase-inspector-v5.html` (lo strumento che Alby ha effettivamente usato, non le funzioni dell'app):

1. Il "♻️ Ripristina da Backup JSON" di Inspector (sezione "💾 Backup Serio") fa un **PUT sulla radice `amicifc`** di Firebase — il payload include `groups`, `aiCards`, `archivedSeasons`, foto, ma **mai `seasonSummary`**. Un PUT sostituisce interamente il nodo bersaglio: qualunque cosa non elencata nel payload viene cancellata. Effetto collaterale corretto e prevedibile: il nodo `seasonSummary` viene azzerato del tutto su Firebase.
2. Il dispositivo di test, però, aveva già in locale una riga residua nella tabella `seasonSummaries` **senza `archivioId`** — ereditata dalla migrazione dello schema pre-v1.734 (quando questo campo non esisteva).
3. Il controllo che decide "questo Riepilogo locale è ancora valido o è stantio?" (in `loadSeasonSummarySnapshot`) confrontava Firebase con il local **solo se `row.archivioId` era presente**. Per righe senza archivioId, il controllo veniva saltato integralmente — per sempre, indipendentemente da cosa contenesse Firebase.
4. Risultato: il PUT di Inspector non aveva alcun effetto su questo residuo locale, che restava marcato come "corrente" (non alleggerito). Alla prima archiviazione successiva, `generateSeasonSummarySnapshot()` lo trovava, lo alleggeriva credendolo la stagione precedente, e ne creava uno nuovo — 2 righe invece di 1.

**Fix**: quando la riga locale non ha `archivioId`, il controllo ora verifica l'intero nodo `seasonSummary/{groupId}` su Firebase (non un percorso specifico per archivioId, che non esisterebbe) — se risulta vuoto, il residuo locale viene eliminato.

**Verifica pre-consegna**: test funzionale mirato — creata una riga locale senza `archivioId`, Firebase mockato come completamente vuoto per quel percorso, chiamata `loadSeasonSummarySnapshot()`: confermato che il residuo viene eliminato (1 riga → 0). Poi test end-to-end completo che riproduce l'intero scenario di Alby (residuo presente → pulizia via `loadSeasonSummarySnapshot` → una sola archiviazione via `generateSeasonSummarySnapshot`): risultato correttamente **un solo** Riepilogo, non due. Rieseguiti anche tutti i test di regressione delle versioni precedenti (ciclo multi-stagione, vista storico, backup con più Riepiloghi): tutti ancora positivi.

**File toccati**: solo `amici-fc.html` (Inspector non modificato in questo giro — il suo comportamento, sebbene sia stata la causa scatenante, è corretto per quello che deve fare; il problema era nella mancata pulizia lato app).

---

## v1.737 — 2026-07-25 — TrashTalk: fix v1.736 era un duplicato inutile, aggiunta visibilità reale nel log

Alby ha giustamente messo in dubbio la mia precedente risposta ("Sicuro che doveva rigenerarsi da solo?") con un nuovo log reale a distanza di pochi minuti, che mostrava zero attività legata al TrashTalk.

**Ammissione**: il "fix" della v1.736 (`aiCardsTrashTalk.value = []` all'invalidazione) era un **duplicato** di un fix identico già presente dal 16/7/2026 per lo stesso identico bug — stesso codice, stesso commento quasi parola per parola. Non ha cambiato alcun comportamento reale. La vera causa del mancato rigeneramento **non era stata isolata**, nonostante la spiegazione dettagliata data ad Alby.

**Cosa è stato fatto invece**: analizzato a fondo `_initAiCards()` (il controllo automatico che decide se rigenerare il TrashTalk ad ogni avvio app) e trovati **tre punti che fallivano in totale silenzio**, senza scrivere nulla nel log:
1. Il gate iniziale (`settings.apiKey` presente e `groupMatches.value.length > 0`) — se falso, usciva senza dire perché.
2. Il ramo "Firebase ha già un Trash Talk per questa data" — nessun log quando questo era il caso, quindi impossibile distinguere "il controllo non è nemmeno partito" da "è partito ed è arrivato a questa conclusione".
3. Il blocco `catch` finale — commento esplicito nel codice: "Silenzioso: check best-effort" — qualunque eccezione spariva senza traccia.

**Fix**: aggiunta una riga di log in tutti e tre i punti (nessun cambiamento di comportamento, solo visibilità) — dal prossimo giro, il log di Alby dirà con certezza quale dei tre scenari si sta verificando, invece di lasciare a me il compito di indovinare da indizi circostanziali (come ho fatto, sbagliando, con la v1.736).

**Rimosso** anche il duplicato inutile della v1.736.

**File toccati**: solo `amici-fc.html`.

**Nota per Alby**: mi scuso per la risposta troppo sicura data la volta scorsa — non avrei dovuto affermare che si sarebbe rigenerato da solo senza averlo prima verificato a fondo. Per stasera, il rimedio pratico è usare il pulsante "Azzera e Rigenera Trash Talk" in Zona Pericolo, che forza la rigenerazione bypassando completamente il controllo "esiste già" (chiama l'AI direttamente con i dati della partita più recente e sovrascrive Firebase). Al prossimo giro naturale (o al prossimo problema), il nuovo log dirà finalmente la verità.

---

## v1.736 — 2026-07-25 — Fix critico TrashTalk (resurrezione dati vecchi) + fix CSS Riepiloghi Stagionali

Dopo il giro di archiviazione reale, Alby ha segnalato due problemi con log ed evidenze dettagliate.

### Fix critico: il TrashTalk "resuscitava" con la data sbagliata

**Sintomo**: dopo aver giocato e corretto la partita di giovedì, il TrashTalk mostrato in app faceva riferimento alla partita della settimana precedente, non a quella appena giocata — pur avendo un timestamp di generazione recente.

**Causa, ricostruita dal log reale fornito da Alby**: quando una partita viene corretta, il codice invalida il TrashTalk associato (cancella la copia su Firebase, il flag locale e la cache in `localStorage`) — ma **non svuotava il ref in memoria `aiCardsTrashTalk`**, quello che alimenta le card effettivamente mostrate a schermo. Il sync generico che gira quasi sempre subito dopo il salvataggio di una correzione include SEMPRE le card correnti in memoria nel proprio payload (per preservare generazioni fatte in sessione) — quindi, trovando ancora le card vecchie in `aiCardsTrashTalk`, le ripubblicava su Firebase, questa volta timbrate con la data dell'ULTIMA partita del gruppo (calcolata al volo dalla lista partite, non dalla card originale) — cioè la data della partita appena corretta. Risultato: il contenuto vecchio veniva "resuscitato" e riassociato alla partita sbagliata, e i controlli successivi (che vedono un TrashTalk già presente per quella data) non lo rigeneravano mai più.

**Fix**: l'invalidazione ora svuota anche `aiCardsTrashTalk.value` e `aiCardsTrashTalkFirma.value`. Il prossimo sync non ha più nulla di vecchio da ripubblicare, e la rigenerazione vera parte al successivo controllo AI (al prossimo avvio dell'app) con i dati corretti della partita.

### Fix CSS: vista "Riepiloghi Stagionali" fuori posto

**Causa**: errore mio nella v1.734 — la card della vista era stata inserita nel punto sbagliato del template, subito dopo la barra di navigazione e il popup del menu "Altro", invece che insieme alle altre schermate principali (Riepilogo Stagione, Statistiche, ecc.). Essendo fuori dal contenitore che dà stile/scroll/padding alle viste, appariva rotta — esattamente come nello screenshot allegato da Alby.

**Fix**: spostata la vista subito dopo la vista "Riepilogo Stagione" (stesso contenitore, stesso livello di annidamento) — ora eredita correttamente lo stile del resto dell'app.

**File toccati**: solo `amici-fc.html`.

**Verifica pre-consegna**: sintassi, bilanciamento, caricamento reale senza errori; rieseguito il test funzionale della vista (lista, apertura voce storica, banner, ritorno) — tutto ancora corretto dopo lo spostamento; screenshot di controllo visivo della vista corretta.

**Nota per Alby**: il rilascio è marcato `critical` per il fix del TrashTalk — dopo l'aggiornamento, la prossima volta che l'app farà il controllo AI (al prossimo avvio) dovrebbe rigenerare correttamente il TrashTalk della partita di giovedì con i dati giusti.

### Aggiunto al backlog (non implementato in questa versione)
- **Voti formazione condivisi tra giocatori** (media finale = voto), con tutte le domande aperte discusse su chi vota/come/finestra a tempo/permessi differenziati — richiede una discussione architetturale a parte prima di partire.
- **Barra di progresso / indicazione tempo durante "Genera Riepilogo"** nel wizard di archiviazione — oggi non c'è alcun feedback visivo che l'operazione sia in corso.

---

## v1.735 — 2026-07-24 — Fix CRITICO avvio app + fix generatore Formazioni AI

Alby ha segnalato che l'app non partiva più dopo la v1.734, con l'errore Dexie in console: `UpgradeError: Not yet support for changing primary key`.

### Fix critico: l'app non si apriva

**Causa**: la migrazione di `seasonSummaries` introdotta in v1.734 provava a cambiare la chiave primaria della tabella (da `groupId` a `++id`) **dentro la stessa versione** (`db.version(8).stores({seasonSummaries:'++id, groupId, archivioId'}).upgrade(...)`). Dexie non supporta questo tipo di cambiamento in-place e lancia un errore bloccante non appena lo rileva — l'errore impedisce l'apertura del database, e senza database l'intera app non parte.

**Fix**: seguito il pattern corretto per Dexie — eliminare la tabella in una versione e ricrearla da zero con la nuova chiave nella versione successiva (due operazioni distinte, entrambe pienamente supportate, a differenza di "cambia la chiave di una tabella esistente"). I dati vengono letti nell'upgrade della versione 8 (quando la vecchia tabella esiste ancora, prima che Dexie la elimini), tenuti in una variabile di modulo, e reinseriti nella versione 9 quando la tabella nuova viene creata — nessuna perdita di dati nel passaggio, nonostante il cambio di chiave.

**Verifica**: dato che l'errore si manifesta solo per chi ha già un database esistente in schema precedente (un database nuovo di zecca salta direttamente alla versione più recente, senza passare per la migrazione), ho simulato esattamente lo scenario di Alby — creato a mano, con le API IndexedDB dirette, un database nello schema v7 (quello prima di questo fix) con dentro un vero Riepilogo Stagione, poi caricata l'app corretta: nessun errore, database aperto correttamente, Riepilogo migrato con tutti i suoi dati intatti più i nuovi campi (`archivioId`, `isLightweight`) aggiunti correttamente. Rieseguiti anche tutti i test di regressione delle versioni precedenti (ciclo multi-stagione, vista Riepiloghi Stagionali, export/import): tutti ancora positivi.

### Fix generatore Formazioni AI

Alby ha anche segnalato (con screenshot) che il generatore di formazioni bilanciate via AI mostrava "AI non disponibile: Gemini: This model is currently experiencing high demand... Uso algoritmo locale" — l'AI non veniva usata pur essendo disponibile.

**Causa**: `generateFormationsWithAI()` (una funzione distinta, mai toccata nei fix Gemini delle versioni precedenti) usava un **singolo modello Gemini fisso** (`gemini-2.5-flash`), senza nessuna catena di fallback e senza `thinkingConfig` — al primo errore, anche transitorio come un modello temporaneamente sovraccarico, l'intera generazione AI veniva abbandonata in favore del bilanciamento locale, anche se altri modelli sarebbero stati disponibili e funzionanti.

**Fix**: allineata allo stesso pattern ormai consolidato nel resto del codice — catena di modelli (`gemini-3.6-flash → gemini-2.5-flash → gemini-2.5-flash-lite`) con retry automatico sul modello successivo in caso di errore, e `_geminiThinkingConfig(model)` per il parametro di thinking corretto in base alla famiglia di modello. Aggiunto anche il log del modello effettivamente usato.

**Verifica**: test funzionale reale con `fetch` mockato — simulato il primo modello (gemini-3.6-flash) che fallisce con lo stesso identico errore "high demand" visto da Alby, confermato che la funzione prova correttamente il secondo modello (gemini-2.5-flash) invece di arrendersi, e completa con successo usando la sua risposta.

**File toccati**: solo `amici-fc.html`. Rilascio marcato `critical: true` per far scattare l'aggiornamento silenzioso, dato che la v1.734 lasciava l'app non avviabile per chi aveva già un database esistente.

---

## v1.734 — 2026-07-23 — Riepilogo Stagione: storico permanente per stagione (non più uno solo sovrascritto)

Lavoro grosso concordato con Alby dopo la discussione sulla dimensione del JSON (v1.733): il Riepilogo Stagione passa da "un solo record per gruppo, sovrascritto ad ogni archiviazione" a "un record permanente per ogni stagione archiviata" — solo l'ULTIMO generato resta ricco di foto/PNG, tutti i precedenti si alleggeriscono automaticamente.

### Il meccanismo

Quando si genera un nuovo Riepilogo (`generateSeasonSummarySnapshot()`), PRIMA di creare quello nuovo:
1. Cerca il Riepilogo "corrente" esistente (quello della stagione appena conclusa prima di questa)
2. Lo alleggerisce — `_stripSnapshotImages()` toglie `pngGiornale`/`fotoPartita` (Sezione D) e `foto` (Oscar/Classifiche/Annuario/Formazioni Top), lasciando intatto tutto il resto
3. Lo salva così per sempre come storico (locale + Firebase)
4. Genera il nuovo Riepilogo, completo di immagini, come "corrente"

**Nessuna perdita di informazione nell'alleggerimento**: prima di questo lavoro, Sezione D (Le partite) esisteva solo come immagine PNG per la formazione/il racconto della partita — segnalato da Alby come rischio reale. Ora ogni partita porta anche formazioni, gol, assist, autogol, MVP, titolo e commento AI come campi di TESTO separati, mostrati esplicitamente nell'accordion di ogni partita (prima erano salvati ma mai mostrati). Le Formazioni Top non hanno mai avuto un'immagine propria (sono già solo dati: nome/ruolo/score). Autogol e assist per giocatore aggiunti a `rosterOf()`, mancavano.

### UID e struttura dati

- **Dexie bump a v8**: `seasonSummaries` da chiave `groupId` a `++id` con indici su `groupId` e `archivioId` — migrazione automatica (best-effort, non distruttiva) delle righe esistenti.
- **`archivioId` condiviso**: ogni Riepilogo porta lo stesso `archivioId` della stagione archiviata corrispondente — generato una volta sola all'apertura del wizard di Archiviazione (`archiveStepData.pendingArchivioId`), riusato sia da `generateSeasonSummarySnapshot()` sia da `doArchiveStagione()`. Legame 1:1 naturale, nessun UID separato da inventare.
- **Firebase ristrutturato**: da `seasonSummary/{groupId}` (nodo singolo) a `seasonSummary/{groupId}/{archivioId}` (un nodo per stagione).

### Nuova vista "🗂️ Riepiloghi Stagionali"

Nuova voce nel menu Altro, subito dopo "Riepilogo Stagione": elenco di tutte le stagioni con un Riepilogo (corrente + storico), selezionabili. Riusa **integralmente** il template esistente della vista Riepilogo Stagione (nessuna vista duplicata da mantenere) scambiando temporaneamente `seasonSummarySnapshot.value` con la voce selezionata; un banner "← Torna allo storico" appare quando si sta visualizzando una voce storica (alleggerita) e permette di tornare, ripristinando il Riepilogo corrente.

### Export/Import

`doExport`, `doExportCompleto`, `importData`, `restoreFromBackup` aggiornati per gestire `seasonSummaries` come **array** (uno per stagione) invece di un oggetto singolo, con piena retrocompatibilità sul vecchio campo singolare `seasonSummary` (backup pre-v1.734).

### Verifica pre-consegna

Oltre ai soliti controlli (sintassi, bilanciamento, caricamento reale — inclusa la migrazione Dexie v7→v8 avvenuta senza errori), tre test funzionali end-to-end mirati:
- **Ciclo multi-stagione reale**: generato il Riepilogo di una "Stagione 1" (con foto), poi di una "Stagione 2" — confermato che la Stagione 1 risulta alleggerita (zero PNG/foto, ma testo/formazioni intatti) e la Stagione 2 è quella corrente con le immagini; `loadSeasonSummarySnapshot()` seleziona correttamente la Stagione 2.
- **Vista Riepiloghi Stagionali**: lista con 2 voci renderizzate nel DOM, apertura di una voce storica (banner "Torna allo storico" confermato visibile), ritorno con ripristino corretto del Riepilogo corrente.
- **Export/Import con più Riepiloghi**: esportati 2 Riepiloghi in un unico backup, cancellati localmente, reimportati correttamente con i flag `isLightweight` giusti; verificata anche la retrocompatibilità con un backup del vecchio formato a riga singola (`seasonSummary`).

Rieseguiti anche i test di regressione delle versioni precedenti (backup singolo Riepilogo, v1.732): ancora positivi.

---

## v1.733 — 2026-07-23 — Fix Gemini 3.6 Flash (parametro thinking sbagliato) + verifica dimensione JSON

Alby ha segnalato due cose dopo la v1.732.

**1) Fix Gemini 3.6 Flash — risposta troncata nel test di connessione.** Il test restituiva "Gemini OK (gemini-3.6-flash): Respond ONLY" invece del testo atteso. Causa: **Gemini 3.x usa un parametro diverso da Gemini 2.5 per il "thinking"** prima della risposta — `thinkingConfig:{thinkingLevel:'minimal'}` per i modelli 3.x contro `thinkingConfig:{thinkingBudget:0}` per i 2.5. Non sono intercambiabili: la documentazione ufficiale Google segnala che usare `thinkingBudget` con un modello 3.x è accettato per retrocompatibilità ma può dare "unexpected performance". La v1.732 aveva aggiunto `gemini-3.6-flash` in cima alla catena senza differenziare questo parametro — il test di connessione non ne impostava nessuno (quindi il thinking di default consumava silenziosamente il budget di 50 token), mentre gli altri 3 punti di chiamata Gemini nel codice usavano ovunque il parametro 2.5-style, o nessun parametro affatto.

**Fix**: nuovo helper condiviso `_geminiThinkingConfig(model)` che sceglie il parametro corretto in base al nome del modello (`model.startsWith('gemini-3')`). Applicato a tutti e 4 i punti di chiamata Gemini nel codice: test di connessione, funzione AI condivisa `_callAI` (usata da TrashTalk/pronostici/soprannomi), generazione del commento partita, rigenerazione del commento. Prima solo `_callAI` gestiva il thinking, e comunque nel modo sbagliato per un eventuale modello 3.x; gli altri due punti (commento partita, rigenerazione) non lo gestivano affatto.

**2) Verificata la dimensione del JSON di export (~5MB segnalati da Alby) — non è un bug.** Scomposizione esatta: `players` 192KB, `archivedSeasons` 174KB, `seasonSummary` 4.23MB — di cui **quasi tutto (3.73MB) è `sezioneD`** (Le partite): 50 partite × ~75KB di PNG giornale compresso ciascuna (540px di larghezza, qualità JPEG 0.7, già ridimensionato/ricompresso da `_recompressForSummary`). È il primo export che contiene davvero il contenuto delle partite nel Riepilogo Stagione — i test precedenti erano fatti su un gruppo già archiviato (0 partite live, quindi Sezione D sempre vuota). Il dato è reale e già usato in app (si vede espandendo ogni partita in Sezione D → PNG giornale), non duplicato né generato per errore. Segnalato ad Alby come informazione utile per la decisione ancora aperta sull'UID/storico del Riepilogo Stagione: se si decide di conservare un Riepilogo per ogni stagione archiviata invece di uno solo per gruppo, queste dimensioni si sommerebbero (es. 5 stagioni ≈ 20-25MB).

**File toccati**: solo `amici-fc.html`.

**Verifica pre-consegna**: sintassi OK, bilanciamento invariato, caricamento reale senza errori, riconfermato il test end-to-end del backup completo (v1.732) ancora positivo dopo queste modifiche.

---

## v1.732 — 2026-07-23 — Export Completo davvero completo, pulizia credenziali, Gemini 3.6 Flash

Alby aveva allegato un backup reale fatto con "Export Completo" (v1.731) per verificare cosa mancasse — analisi confermata: era un buco reale, diverso da quello già corretto in v1.731.

**Scoperto**: esistono due strumenti di backup separati nell'app — quello corretto in v1.731 (`doExport`/`restoreFromBackup`, sezione "Ripristina/Esporta Backup") e "📦 Export Completo" (`doExportCompleto`/`importData`, sezione Import/Export principale, quella che Alby ha effettivamente usato). Il secondo, pur etichettato "backup completo o per condividere con un nuovo dispositivo", non includeva affatto `archivedSeasons` né `seasonSummary`.

**Fix**:
- `doExportCompleto()`: aggiunte `archivedSeasons` e `seasonSummary`, stesso contenuto ora garantito su entrambi gli strumenti di export.
- `importData()`: riconosce e reimporta `archivedSeasons`/`seasonSummary` anche dal formato a singolo gruppo (`_type:'completo'`), non solo dal formato multi-gruppo. Vista `seasonSummarySnapshot` aggiornata in memoria dopo l'import con lettura diretta da Dexie (stesso principio anti-race di v1.731: non richiamare `loadSeasonSummarySnapshot(gid)` subito dopo un import, altrimenti rischia di cancellare quanto appena importato se Firebase risultasse vuoto per quel gruppo).
- **Pulizia credenziali** (richiesta esplicita di Alby): `firebaseApiKey` non viene più inclusa in NESSUN export di gruppo (nuovo helper condiviso `_stripGroupSecrets`, applicato sia a `doExportCompleto` sia a `doExport`) — chi ripristina un backup reinserisce le proprie credenziali manualmente in app. `firebaseUrl` resta (non è una credenziale in sé, serve a sapere a quale progetto Firebase riconnettersi). Le configurazioni AI e login/password Firebase non erano comunque mai incluse in questi export (vivono in `settings`, non nel gruppo) — nulla da togliere lì.
- Descrizione del pulsante "Export Completo" aggiornata nel template per riflettere il contenuto reale.

**Gemini**: `gemini-3.6-flash` aggiunto in cima a tutte e 4 le catene di fallback dei modelli (`gemini-3.6-flash → gemini-2.5-flash → gemini-2.5-flash-lite`). Rimossi `gemini-2.0-flash`/`-lite`: verificato che Google li ha dismessi dal 1° giugno 2026 — restavano nella catena come rami morti, avrebbero sempre fallito con 404. Aggiunto anche il log del modello Gemini effettivamente usato nei due punti che ne erano privi (commento partita in tempo reale, rigenerazione commento) — gli altri due punti di chiamata (test connessione AI, funzione condivisa `_callAI` usata dalle altre funzioni AI) lo registravano già.

**Verifica pre-consegna**: oltre ai soliti controlli, test end-to-end reale in Puppeteer sulle vere funzioni `doExportCompleto`/`importData` — creato un gruppo di test con foto giocatore, stagione archiviata, Riepilogo Stagione e credenziali Firebase fittizie; esportato (verificato: stagioni archiviate ✓, Riepilogo ✓, foto ✓, `firebaseApiKey` assente ✓, `firebaseUrl` presente ✓); cancellato tutto localmente; reimportato dal JSON catturato (verificato: gruppo ✓, giocatore con foto ✓, stagione archiviata ✓, Riepilogo Stagione con la stagione corretta ✓).

**Ancora aperto**: la domanda sull'UID del Riepilogo Stagione (oggi chiave = `groupId`, un solo Riepilogo per gruppo, sovrascritto ad ogni nuova archiviazione) resta in sospeso — Alby vuole decidere in base a quanto occupa nel DB. Serve un nuovo export reale con Export Completo ora corretto per misurare la dimensione effettiva del Riepilogo Stagione e decidere se serve conservarne la storia per stagione (richiederebbe un UID proprio, es. legato all'`archivioId`) invece di uno solo per gruppo.

---

## v1.731 — 2026-07-21 — Riepilogo Stagione incluso nel backup JSON

Primo passo del piano concordato con Alby il 20/7/2026 (backup completo → PDF come "stampa" della vista esistente → Inspector).

**Problema**: il Riepilogo Stagione era già scritto correttamente su Firebase (`_persistSeasonSummarySnapshot` → `seasonSummary/{groupId}`), ma `doExport()` e `restoreFromBackup()` — le funzioni di export/import del backup JSON — non lo leggevano né lo scrivevano affatto. Un backup JSON esportato non conteneva mai il Riepilogo Stagione.

**Fix**:
- `doExport()`: aggiunto `seasonSummary: await db.seasonSummaries.get(gid)` per ogni gruppo esportato (riga singola, non un array — `groupId` è la chiave primaria della tabella Dexie `seasonSummaries`).
- `restoreFromBackup()`: aggiunta cancellazione locale (`db.seasonSummaries.delete(gid)`) e reimport (`db.seasonSummaries.put(...)`) simmetrici, con lo stesso principio di sicurezza già usato per `archivedSeasons` — il ripristino è **solo locale**, non viene mai ripubblicato su Firebase (che ce l'ha già dal momento della generazione originale).
- Messaggi di conferma e di stato del ripristino aggiornati per menzionare il Riepilogo Stagione.

**Attenzione tecnica non ovvia**: dopo il ripristino, la vista `seasonSummarySnapshot` **non** viene aggiornata chiamando `loadSeasonSummarySnapshot(gid)` — quella funzione, in condizioni normali corrette, cancella la riga locale se interroga Firebase e lo trova vuoto per quel gruppo (comportamento voluto per ripulire residui stantii, introdotto in v1.717). Chiamarla subito dopo un ripristino avrebbe potuto cancellare esattamente il Riepilogo appena reimportato, nel caso in cui Firebase non lo avesse ancora. Usata invece un'assegnazione diretta da Dexie (`seasonSummarySnapshot.value = await db.seasonSummaries.get(gid)`), stesso principio già seguito per le stagioni archiviate.

**Verifica pre-consegna**: oltre ai soliti controlli, test end-to-end reale in Puppeteer — non solo la logica replicata, ma le vere funzioni `doExport`/`restoreFromBackup` dell'app: creato un gruppo di test con un Riepilogo Stagione fittizio, esportato un backup reale (intercettando il Blob generato), cancellato tutto localmente per simulare la perdita dati, poi passato il file JSON catturato alla vera `restoreFromBackup()` — Riepilogo Stagione, giocatori e la vista `seasonSummarySnapshot` in memoria risultano tutti correttamente ripristinati.

**Prossimo passo**: verificare la dimensione reale occupata dal Riepilogo Stagione (Firebase e JSON) su un'archiviazione vera con dati reali, poi passare al PDF come "stampa" della vista esistente.

---

## v1.730 — 2026-07-20 — Tutorial: 2 nuove card + nota importante su MVP nelle Partite

**Tutorial** (`tutorialCards`): aggiunte le 2 card proposte e approvate da Alby, da 6 a 8 card totali:
- **"🏆 Scopri le Statistiche"** — inserita dopo "Inserisci il risultato", con CTA diretta alla vista Stats. Testo: classifiche, medie, Overall, Top Team.
- **"✨ L'AI conosce il gruppo"** — inserita dopo "Condividi il Giornale". Testo: TrashTalk, pronostici, soprannomi generati dall'AI sui dati reali del gruppo.

Comportamento invariato: le card tutorial scompaiono automaticamente alla prima partita registrata (guardia esistente su `!groupMatches.value.length`, non toccata).

**Nota importante su "MVP nelle Partite" (introdotto in v1.729) — non un bug di codice.** Alby ha segnalato che il dato non compare. Causa reale: `uomoPartita` in Sezione D è un campo **nuovo**, aggiunto in v1.729 — chi ha già un Riepilogo Stagione generato **prima** di questa versione ce l'ha salvato senza questo campo, e non c'è modo di "recuperarlo" a posteriori dallo snapshot stesso (a differenza del fix di formazioniTop in v1.727, qui non c'è nessuna informazione equivalente già presente nel vecchio formato da cui ricostruirlo).

Il problema più grosso, however: **l'unico modo per generare un nuovo Riepilogo Stagione oggi è ripetere l'intero wizard di Archiviazione Stagione** (`archiveGeneraRiepilogoStagione()` → `generateSeasonSummarySnapshot()`, chiamata solo dallo Step 4 del wizard) — non è praticabile ri-archiviare solo per vedere una modifica di formattazione. Prima di procedere con qualunque fix va deciso con Alby come vuole gestire questo — ad esempio con una azione dedicata "Rigenera Riepilogo" che ricostruisca Sezione D/E/C/formazioniTop/curiosità dai dati già conservati in `archivedSeasons` (players+matches della stagione archiviata), senza dover ripetere l'intera archiviazione. Proposta in attesa di conferma di Alby, **non ancora implementata** in questa versione.

**File toccati**: solo `amici-fc.html` (array `tutorialCards`).

**Verifica pre-consegna**: sintassi OK, bilanciamento invariato, caricamento reale senza errori, confermato programmaticamente che `tutorialCards` espone 8 elementi nell'ordine corretto con i testi giusti.

---

## v1.729 — 2026-07-20 — Riepilogo Stagione e Home: foto più grandi, MVP nelle partite, Oscar oro, card Home rinnovate

Cinque richieste di Alby.

**1) Formazioni della Stagione — foto ingrandite.** Avatar giocatori sul campo da 38px a 50px, con `.rp-player`/`.rp-name` allargati di conseguenza per non far sovrapporre i nomi.

**2) Le partite — Uomo Partita accanto al risultato.** Aggiunto `uomoPartita` alla Sezione D (letto dal campo denormalizzato `m.uomoPartita` già presente su ogni partita), mostrato giustificato a destra sotto la riga data/squadre/risultato: "🏅 nome".

**3) Gli Oscar — bordo oro.** Le hero card dei vincitori Oscar (Pallone d'Oro, Scarpa d'Oro, Fedelissimo, Più Premiato, Bidone d'Oro) ora hanno bordo `#FFD700` con leggero glow, al posto del bordo lime condiviso con le Classifiche — distingue visivamente i "premi" dalle statistiche pure.

**4) Card Home "stagione precedente negli archivi" — testo riscritto + bordo fluo.** Prima diceva solo "la trovi in Altro quando vuoi"; ora menziona esplicitamente che statistiche e Partite restano consultabili scegliendo la stagione passata dal menu (funzionalità già esistente, `historySeasonFilter`/`statsSeasonFilter`), e che il Riepilogo Stagione completo è in "Altro". Aggiunto anche un bordo lime fluo (3px + box-shadow glow) su tutto il perimetro della card, per farla risaltare nel carosello Home.

**5) Card Tutorial e Nuova Stagione — filigrana + emoji animata.** Prima erano escluse dalla filigrana generica di sfondo (introdotta l'11/7 per altri 17 tipi di card) o mostravano un fallback ⚽ non pertinente per "Nuova Stagione". Ora `heroWatermarkEmoji()` controlla anche `s.icon` (l'emoji già scelta a mano per ciascuna card) prima di ricadere sui fallback per tipo — quindi la filigrana è sempre coerente col contenuto. Aggiunta anche una nuova animazione (`heroIconBounce`, un lieve rimbalzo, distinta da `splashPulse` già usata nello splash screen) all'icona in primo piano di entrambi i tipi di card.

**File toccati**: solo `amici-fc.html`.

**Verifica pre-consegna**: oltre ai soliti controlli (sintassi, bilanciamento, caricamento reale senza errori), verifiche mirate per ciascun punto — dimensione avatar formazioni confermata via `getComputedStyle` (50px), colore bordo Oscar confermato (`rgb(255,215,0)`), MVP confermato nel testo effettivamente renderizzato nelle Partite, bordo fluo della card Nuova Stagione confermato risalendo dal testo univoco della card fino al contenitore giusto nel DOM (necessario perché una prima ricerca ingenua con `querySelectorAll('*')` matchava erroneamente l'intero `<html>` invece dell'elemento specifico), e conteggio di 2 elementi con `animationName==='heroIconBounce'` (uno per newSeason, uno per tutorial) confermato via `getComputedStyle`. Rieseguiti anche i test di regressione delle versioni precedenti (pari merito v1.728, retrocompatibilità formazioni v1.727, zero immagini rotte): tutti ancora positivi.

---

## v1.728 — 2026-07-20 — Riepilogo Stagione: fino a 3 foto nei pari merito

Richiesta di Alby dopo la v1.727: nei pari merito (Oscar e Classifiche) si vedeva la foto di un solo giocatore; ora se ne vedono fino a 3.

**Classifiche** (Marcatori, Overall, Media Voto, Classifica Punti, Media Gol, Media Punti, Uomo Partita, Autogol, Assist): il numero di foto mostrate corrisponde a quanti giocatori sono realmente a pari merito al primo posto — se sono 2, 2 foto; se sono 5, le prime 3 con foto e le altre 2 nell'elenco sotto con la numerazione corretta (4., 5., ...). Il confronto per determinare i pari merito è fatto sui valori **arrotondati a 2 decimali**, per non generare falsi "non pari merito" dovuti a differenze di virgola mobile nelle medie calcolate (es. Media Gol, Media Punti).

**Oscar** (Pallone d'Oro, Scarpa d'Oro, Fedelissimo, Giocatore Più Premiato, Il Bidone d'Oro): stessa logica — fino a 3 foto, il resto in una riga "🤝 Anche a pari merito: nome1, nome2, ...". Kryptonite non toccata (non è un "vincitore" nello stesso senso).

**Dettagli tecnici**: nuove funzioni di sola visualizzazione `catValue(cat,p)` / `catValueDisplay(cat,p)` / `catTiedCount(list,cat)` / `catSplit(cat,list)` per le Classifiche (che a differenza degli Oscar non hanno un gruppo di pari merito già pre-raggruppato nei dati, essendo una classifica ordinata top-10: la funzione conta quante voci in testa condividono lo stesso valore del primo). CSS ristrutturato: la vecchia hero card a riga singola (`.rp-classifica-hero`) è diventata una riga di card verticali affiancate (`.rp-hero-row` contenitore + `.rp-hero-card` per ogni giocatore), che si adattano automaticamente da 1 a 3 elementi.

**Verifica pre-consegna**: oltre ai soliti controlli (sintassi, bilanciamento template/div, caricamento reale senza errori), test funzionale mirato — forzati nei dati sintetici 5 giocatori a pari merito su più categorie contemporaneamente (Marcatori, Media Voto, Classifica Punti, Pallone d'Oro, Scarpa d'Oro, Fedelissimo) e confermato nel testo effettivamente renderizzato nel DOM che ovunque compaiono esattamente 3 foto seguite dal resto in elenco numerato correttamente. Riverificate anche le regressioni delle versioni precedenti: zero immagini rotte, retrocompatibilità con snapshot in formato pre-v1.726 ancora funzionante (7 campi, 56 giocatori).

---

## v1.727 — 2026-07-20 — Riepilogo Stagione: 4 fix da screenshot reali (Oscar, silhouette, formazioni vuote, ordine classifiche)

Alby ha segnalato, con screenshot, 4 problemi dopo aver visto la v1.726.

**1) Foto anche negli Oscar.** Pallone d'Oro, Scarpa d'Oro, Fedelissimo, Giocatore Più Premiato e Il Bidone d'Oro ora usano la stessa hero card con foto+nome già introdotta per le Classifiche in v1.726. Gestiti anche i pari merito (possibili in tutte e 5 le categorie): il primo classificato va in evidenza con la foto, gli altri a pari merito compaiono in una riga "🤝 Pari merito con: ...". Kryptonite resta testuale — non è un "vincitore" nello stesso senso (è una coppia vittima/incubo), non l'ho toccata.

**2) FIX: silhouette anonima mancante.** Quando un giocatore non ha una foto propria comparivano immagini rotte invece della silhouette. Causa: `getPlayerPhoto()` **non restituisce mai un valore falsy** — se non trova una foto vera tenta comunque un percorso locale indovinato (es. `./images/players/{uid}.png`), che nella maggior parte dei casi non esiste. Il fallback finale alla silhouette scatta solo dopo che il gestore `onPhotoError` (che riprova `.jpg`, poi arrende e mette la silhouette) intercetta il fallimento del caricamento — gestore che avevo dimenticato di aggiungere su TUTTE le immagini nuove introdotte in v1.726 (hero avatar Classifiche, avatar sul campo Formazioni). Aggiunto ovunque.

**3) FIX importante: Formazioni della Stagione vuote (solo il campo verde, nessun giocatore).** Causa: chi aveva già uno snapshot Riepilogo generato **prima** della v1.726 lo aveva salvato nel vecchio formato (array piatto), mentre il template introdotto in v1.726 si aspetta il nuovo formato a righe per ruolo (`{Portiere:[...], Difensore:[...], ...}`). Indicizzare un array con una chiave stringa come `'Difensore'` restituisce `undefined` in JavaScript — il `v-for` non aveva quindi nulla su cui iterare, ma il contenitore del campo (che dipende solo dall'esistenza dell'oggetto, non dal suo contenuto) veniva comunque renderizzato: da qui il campo vuoto. **Fix**: nuova funzione di sola visualizzazione `formazioneRows(size)` che riconosce se `seasonSummarySnapshot.formazioniTop[size]` è ancora nel vecchio formato array e lo converte al volo nel formato nuovo, con la stessa tecnica di raggruppamento-per-posizione-nello-schema già usata in `_buildTopFormazioni()` — funziona per **qualsiasi** snapshot già esistente, **non serve rigenerarlo**. Gli array vecchi non avevano mai salvato la foto (introdotta solo in v1.726): per quelli la foto viene ricalcolata al volo con `getPlayerPhoto`, che comunque pesca dalla cache foto live lato client se disponibile.

**4) Overall (OVR) spostato in prima posizione** nell'elenco delle Classifiche, come richiesto.

**File toccati**: solo `amici-fc.html` — `_topTiedPlayers()` e `_tiedFromCount()` arricchite con il campo `foto`, template Sezione B (Oscar) riscritto in stile hero card, nuova funzione `formazioneRows()` esposta al template, `@error="onPhotoError(...)"` aggiunto su tutte le immagini mancanti, riordino dell'array categorie in Sezione C.

**Verifica pre-consegna**: oltre ai soliti controlli (`node --check`, bilanciamento template/div, caricamento reale senza `pageerror`, coerenza delle tre fonti di versione per la Regola d'Oro 28), due verifiche specifiche per QUESTI bug: (a) simulato in Chrome headless uno snapshot in formato vecchio — esattamente come uno generato con la v1.724/v1.725 — e confermato che tutti i 7 campi si riempiono con tutti e 56 i giocatori attesi; (b) contate programmaticamente nel DOM le immagini effettivamente rotte dopo il render (`naturalWidth === 0`): 0 su 82 immagini totali. Più screenshot mirati di Oscar, Classifiche e Formazioni per controllo visivo.

---

## v1.726 — 2026-07-20 — Riepilogo Stagione: Classifiche con foto del primo, Formazioni su vero campo

Feedback di Alby dopo aver visto la v1.724/v1.725: le Classifiche erano righe di testo con tutti i nomi appiccicati, e le Formazioni della Stagione erano un elenco poco leggibile.

**1) Classifiche — hero card con foto.** Ognuna delle 9 classifiche (Marcatori, Assist, Media Voto, Overall, Punti, Media Gol, Media Punti, Uomo Partita, Autogol) ora mostra: foto + nome del primo classificato in evidenza (bordo lime, come le hero card già usate altrove nell'app), seguito da un elenco compatto con posizione/nome/valore per il resto della classifica. Nessuna modifica alla logica di calcolo — stessi dati, stesse soglie della v1.724, solo presentazione.

**2) Formazioni della Stagione — vero campo da calcio.** Prima: un elenco di nomi separati da "·". Ora: un campo verde (stesso stile cromatico di `.field-png`/`.field-lines` già usato per i PNG condivisibili di formazione/risultato, per coerenza visiva con il resto dell'app) con i giocatori disposti su righe per ruolo — Attaccanti in alto (verso la porta avversaria), poi Centrocampisti, Difensori, Portiere in basso — ciascuno con la propria foto in un cerchio.

**Nota tecnica importante**: la riga di appartenenza di ogni giocatore nel campo è dedotta dalla **posizione** nell'array restituito da `buildTopFormation` (che rispecchia esattamente l'ordine dello schema Portiere→Difensore→Centrocampista→Attaccante), **non** dal campo `ruolo` anagrafico del giocatore — un Jolly usato per riempire uno slot da Difensore mantiene `ruolo:'Jolly'` nei suoi dati personali, ma va disegnato comunque nella riga dei difensori. `_buildTopFormazioni()` ora restituisce righe già raggruppate (`{Portiere:[...], Difensore:[...], Centrocampista:[...], Attaccante:[...]}`) invece di un array piatto — aggiornato di conseguenza anche l'output testuale del pulsante TEST in Zona Pericolo.

**File toccati**: solo `amici-fc.html` — nuove classi CSS `.rp-pitch`/`.rp-row`/`.rp-player`/`.rp-avatar`/`.rp-name` (campo) e `.rp-classifica-hero`/`.rp-classifica-rest` (classifiche), `_buildTopFormazioni()` ristrutturata, template Sezione C e "Formazioni della Stagione" riscritti.

**Verifica pre-consegna**: `node --check` OK, bilanciamento template/div invariato rispetto alla v1.725 (nessuna nuova asimmetria), caricamento reale in Chrome headless senza `pageerror`. Verifica funzionale vera: dati sintetici (11 giocatori, 25 partite) iniettati nel componente Vue montato nel browser, snapshot Riepilogo costruito e renderizzato — contati programmaticamente 7 campi formazione (`.rp-pitch`) e 9 hero card classifiche (`.rp-classifica-hero`) effettivamente presenti nel DOM, più screenshot mirati delle due card per controllo visivo. Verificata anche la Regola d'Oro 28 (le tre fonti del numero di versione coincidono, nessun rischio di loop di aggiornamento).

---

## v1.725 — 2026-07-20 — Fix CRITICO: loop infinito del banner "Aggiorna Ora"

Alby ha segnalato subito dopo la consegna della v1.724: il banner "Aggiorna Ora" restava sempre visibile, anche subito dopo averlo premuto — l'app non si considerava mai aggiornata.

**Causa**: il numero di versione dell'app vive in **due posti separati**, non collegati a runtime — `version.json` (letto via `fetch` da `checkForUpdates`) e la costante `const appVersion = ref('X.YYY')` incorporata come stringa fissa dentro `amici-fc.html` stesso. Bumpando la v1.724 ho aggiornato solo `version.json` (a `1.724`), dimenticando di aggiornare anche `appVersion` nel file HTML, rimasta a `'1.723'`. `checkForUpdates` confronta `remoteVer` (da `version.json`) con `currentVer` (da `appVersion.value`): il confronto restava sempre vero, **anche dopo aver premuto "Aggiorna Ora" e ricaricato il file nuovo**, perché anche il file v1.724 scaricato conteneva al suo interno la stessa costante `appVersion` mai aggiornata (`'1.723'`) — loop infinito autoalimentato.

**Fix**: `appVersion` allineata a `'1.725'` in `amici-fc.html`, coerente con `version.json` e con la cache `sw.js` (`amicifc-v1725`). Rilascio marcato `"critical": true` in `version.json` per far scattare il percorso di aggiornamento silenzioso (`checkForUpdates` → reload automatico se l'app non è in primo piano) e liberare più in fretta chi è rimasto bloccato nel loop, oltre al normale banner per chi la sta usando attivamente.

**Verifica**: oltre ai soliti controlli (`node --check`, bilanciamento template/div, caricamento reale in Puppeteer senza `pageerror`), aggiunta una verifica specifica per QUESTO bug — intercettata la richiesta `version.json` in Chrome headless con una risposta mock `{"version":"1.725",...}` e rieseguita la stessa identica logica di confronto di `checkForUpdates` nel browser reale: `remoteVer` e `currentVer` risultano ora uguali (1725 = 1725), `wouldShowUpdateBanner: false` — confermato che il loop è chiuso.

**Lezione**: aggiunta la Regola d'Oro 28 in `REGOLE-PROGETTO.md` — ad ogni rilascio, le TRE fonti del numero di versione (`appVersion` in `amici-fc.html`, `version` in `version.json`, il numero dopo `amicifc-v` nella `CACHE=` di `sw.js`) vanno verificate con un comando esplicito PRIMA di consegnare, non dopo. Aggiunta anche alla checklist "Verifica pre-consegna obbligatoria" come punto 5.

---

## v1.724 — 2026-07-20 — Riepilogo Stagione (app): classifiche complete, Formazioni Top, Annuario arricchito, Curiosità

Prima di passare alla riscrittura del PDF Riepilogo Stagione in HTML+CSS (vedi v1.723/REGOLE-PROGETTO Regola 27), Alby ha chiesto di sistemare prima la vista in app: mancavano molti dati rispetto a quelli già disponibili altrove nell'app.

**1) Sezione C "Classifiche" — da 3 a 9 classifiche.** Prima c'erano solo Marcatori/Assist/Media Voto. Aggiunte tutte le altre già presenti in Statistiche: **Overall (OVR)**, **Classifica Punti**, **Media Gol/partita**, **Media Punti/partita**, **Uomo Partita**, **Autogol**. Stesse identiche soglie minime (es. Overall: min. 25% delle partite giocate) e stessa formula OVR (`overallScoreBreakdown`) già usate in Statistiche — nessuna logica duplicata o reinventata.

**2) Nuova sezione "📐 Formazioni della Stagione" (5vs5→11vs11).** Sezione SEPARATA dal Gabbione — concetti diversi: il Gabbione sono sfide "rivincita" tra incubi personali (2vs2/3vs3), le Formazioni Top sono i più forti in assoluto per taglia. Riusa integralmente `buildTopFormation`, la stessa identica funzione già usata in Statistiche → Top Team — zero codice nuovo per il calcolo, solo l'aggregazione per tutte le 7 taglie. Una taglia viene omessa (mostra semplicemente niente) se il gruppo non ha abbastanza giocatori idonei per riempirla — meglio niente che una formazione incompleta.

**3) Annuario giocatori arricchito.** Prima: gol, presenze, media voto, Uomo Partita, max gol/partita, vittima/incubo. Aggiunti: **Assist** (solo se il gruppo li traccia), **Autogol**, **Punti totali e Media Punti**, **Overall (OVR)**, **Rigori Parati** per i soli portieri quando > 0.

**4) Nuova sezione "🎲 Curiosità".** Dati "simpatici" per condire il Riepilogo, su richiesta esplicita di Alby: **Partita più pazza** (più gol complessivi in una partita), **Manita della stagione** (scarto di gol più ampio), **Striscia vittorie più lunga** di un giocatore (min. 3, contata solo sulle partite che ha effettivamente giocato — le partite saltate non la interrompono), **Striscia presenze più lunga** (min. 3, qui invece calcolata su TUTTE le partite del gruppo in ordine cronologico — una partita saltata la interrompe davvero, a differenza della striscia vittorie). Esclusi su richiesta esplicita di Alby: "Muro della stagione" (clean sheet, dato già coperto altrove e poco distintivo qui) e "Rimonta dell'anno" (non calcolabile: l'app non registra l'andamento/punteggio parziale della partita, solo il risultato finale).

**5) Nomi squadra in Sezione Partite — verificato, non era un bug di codice.** Il campo `squadraANome`/`squadraBNome` e il relativo fallback `'Squadra A'`/`'Squadra B'` per le partite senza nome squadra impostato erano già presenti nel codice e nel template. Confermato con Alby che va bene così (mostrare i nomi generici quando l'utente non ne ha impostati di suoi).

**Assist disattivabili**: ogni nuovo punto che tocca gli assist (Annuario) è condizionato allo stesso flag `trackAssist` del gruppo già usato per la classifica Assist esistente — se disattivati in un gruppo, non compaiono da nessuna parte nel Riepilogo.

**File toccati**: solo `amici-fc.html` — nuove funzioni `_buildTopFormazioni()` e `_buildCuriosita()`, `buildSeasonSummaryTest()` e `buildSeasonSummaryTestSectionE()` estese, template Riepilogo Stagione con le nuove sezioni, output testuale del pulsante TEST (Zona Pericolo) aggiornato per verifica rapida, `generateSeasonSummarySnapshot()` (il flusso reale di archiviazione) aggiornato per includere `formazioniTop` e `curiosita` nello snapshot persistito.

**Verifica pre-consegna**: `node --check` sullo script principale OK. Bilanciamento `<template>`/`<div>` invariato rispetto alla v1.723 (nessuna nuova asimmetria introdotta dalle mie modifiche). Caricamento reale in Chrome headless via Puppeteer: nessun `pageerror`, testo renderizzato correttamente. Test funzionale vero (non solo sintattico): dati sintetici realistici iniettati direttamente nel componente Vue montato nel browser (11 giocatori, 25 partite, ruoli assortiti) e chiamata diretta a `buildSeasonSummaryTest()`/`buildSeasonSummaryTestSectionE()` — nessuna eccezione, tutti i valori sensati (classifiche popolate, tutte le 7 formazioni piene, curiosità coerenti). Testati anche i casi limite: zero partite in stagione (tutto torna `null`/0 senza errori) e gruppo troppo piccolo per le formazioni più grandi (le taglie non riempibili tornano `null` invece di andare in eccezione o mostrare una formazione incompleta).

---

## v1.723 — 2026-07-19 — Fix dimensione file: logo duplicato trovato e rimosso

Alby ha segnalato — a ragione — che l'app cresce di dimensione a ogni rilascio, sospettando cose aggiunte senza reale bisogno. Controllato subito.

**Trovato un vero spreco**: il logo dell'app (~296KB in base64) era incorporato **due volte**. Una copia è nello splash screen (`<img class="splash-logo">`), necessaria perché deve mostrarsi prima ancora che Vue e il resto del JavaScript vengano caricati. La seconda copia era una costante JS (`APP_LOGO_BASE64`) che avevo aggiunto io stesso qualche versione fa per la copertina del PDF — inutile, perché l'elemento `.splash-logo` resta nel DOM anche dopo il caricamento (viene solo nascosto via classe CSS, mai rimosso). **Fix**: il PDF ora legge il logo direttamente da quell'elemento esistente con `document.querySelector('.splash-logo').src`, zero byte aggiuntivi.

**Risultato**: file sceso da ~2935 KB a ~2627 KB (circa 300KB recuperati, esattamente la dimensione della copia duplicata).

**Il resto della dimensione, per trasparenza** (analisi fatta script per script):
- Vue 3: 144 KB
- html2canvas: 193 KB (già presente prima del mio lavoro, usato per i PNG di formazione/risultato)
- JSZip: 95 KB
- Sortable: 43 KB
- jsPDF: 357 KB (aggiunto per l'export PDF — resta necessario anche con un futuro redesign in HTML+CSS, perché serve comunque per assemblare il file PDF finale da immagini/canvas)
- Codice applicativo vero e proprio: 939 KB (la logica dell'app accumulata nel tempo, non legata al PDF)

Le librerie vendorizzate sono un requisito di progetto (l'app deve funzionare offline), non uno spreco — ma il logo duplicato lo era, ed è stato lo spunto giusto per controllare tutto il resto.

---

## v1.722 — 2026-07-19 — PDF Riepilogo Stagione: terzo giro, fix seri su tutti i punti

Feedback diretto e duro di Alby, con ragione: diversi problemi segnalati nel giro precedente non erano stati davvero risolti. Questa volta ogni punto è stato affrontato con verifica rigorosa (numerica, non solo "ad occhio") prima di consegnare.

**1) Copertina e chiusura**: il titolo passava sopra la linea/cerchio di centrocampo, illeggibile — riprogettate da zero con una regola precisa: tutto il testo sta SEMPRE nella metà campo superiore (logo, titolo, sottotitolo) o in quella inferiore (motto), MAI a cavallo delle righe bianche del campo. Sfondo non più un verde piatto ma **strisce "erba tosata"** — due tonalità di verde alternate orizzontalmente, come un campo davvero rasato.

**2) Icona pallone**: quella precedente (un puntino con 5 righe che uscivano, tipo un sole) è stata sostituita con la vera costruzione geometrica di un'icona pallone professionale — un **pentagono pieno al centro** con 5 cunei triangolari che escono dai suoi lati verso il bordo del cerchio, la stessa struttura delle icone "futbol" standard.

**3) Classifiche**: completamente rifatte da zero seguendo l'esempio a 3 colonne fornito da Alby — tre card affiancate (Marcatori/Assist/Media Voto), ciascuna con un'icona pallone colorata diversa, la **foto del primo classificato** in evidenza con nome e valore grandi, poi l'elenco numerato 2-10 sotto.

**4) Bug Annuario "un giocatore per pagina, poi due"**: segnalato per la terza volta consecutiva — questa volta risolto alla radice eliminando completamente il calcolo dinamico "quanto spazio resta sulla pagina" (che continuava a comportarsi in modo incoerente sui dati reali di Alby, nonostante nei test sintetici funzionasse), sostituito con un **contatore a righe fisse**: 6 righe (12 giocatori) per pagina, sempre, senza eccezioni, senza margine per calcoli che possano sbagliare.

**5) Le partite davvero a 4 per pagina**: stesso principio del punto 4 applicato alla sezione partite — richiesta esplicita di Alby dal giro precedente, rimasta inascoltata per una svista. Ora **verificato numericamente** con lo strumento `pdfimages -list`: ogni singola pagina della sezione partite mostra esattamente 4 immagini, nessuna pagina ne mostra 6, nessuna eccezione su tutte le pagine controllate. Conseguenza diretta e prevista: il totale pagine sale da 17 a 21 (più partite = più pagine, ma è il trade-off che Alby ha chiesto esplicitamente).

**Metodo di verifica per questa consegna**: oltre al solito test end-to-end e ispezione visiva, questa volta la verifica principale è stata **numerica e programmatica** (conteggio automatico delle immagini per pagina) proprio per non ripetere l'errore di dichiarare "risolto" qualcosa verificato solo superficialmente.

**Test da fare**: rigenerare il PDF e controllare in particolare i 5 punti sopra — soprattutto Annuario e Partite, dato che erano già stati segnalati come irrisolti in precedenza.

---

## v1.721 — 2026-07-19 — PDF Riepilogo Stagione: copertina con logo vero, campo stilizzato, effetto WOW

Completate le richieste rimaste in sospeso dal giro precedente (punti 1, 3, 5, 6 del feedback di Alby).

**Copertina**: rifatta da zero. Campo da calcio verde pieno (colore-marchio dell'app, non più un gradiente marcato — richiesta esplicita di Alby), con una **filigrana di un campo da calcio stilizzato** disegnata a vettori (bordo campo, linea di metà campo, cerchio di centrocampo, due aree di rigore semplificate) a bassissima opacità. Al centro il **vero logo dell'app** — non un cerchio vuoto: riutilizzato lo stesso file immagine dello splash screen già presente nell'HTML, nessuna seconda copia da gestire. In fondo lo slogan reale dell'app: *"Il Calcetto Manager Definitivo — dove i campioni nascono... e litigano!"*.

**Icona pallone nei titoli sezione**: sostituita la semplice fascia colorata con un pallone da calcio disegnato a vettori (cerchio + pallino centrale + 5 raggi, nello stesso stile di un pallone stilizzato) accanto al testo — niente emoji, per lo stesso motivo tecnico già spiegato (i font PDF standard non le renderizzano).

**Pagina di chiusura**: ora coerente con la copertina — stesso campo verde pieno, stessa filigrana, piccolo logo in alto, testo di chiusura e firma del telecronista in bianco/lime, slogan in fondo.

**Piè di pagina**: esteso con "Amici FC · Il Calcetto Manager Definitivo" a sinistra, numero pagina a destra — su ogni pagina tranne la copertina. Il colore del testo si adatta automaticamente sulla pagina di chiusura (chiaro su sfondo scuro) per restare leggibile.

**Verifica**: oltre al solito test end-to-end e ispezione visiva delle pagine renderizzate, questa volta anche una verifica **numerica** con `pdfimages -list` sul PDF generato, per confermare che il logo (1024×1024 con trasparenza) sia davvero incorporato sia in copertina sia in chiusura, non solo referenziato.

**Test da fare**: rigenerare il PDF e controllare a occhio il risultato finale — colpo d'occhio della copertina, leggibilità del footer, e se il "pallone" nei titoli sezione si vede bene a schermo/stampa.

---

## v1.720 — 2026-07-19 — PDF Riepilogo Stagione: secondo giro (colori, foto, copertina, due colonne)

Alby ha risposto "meglio ma" con una lista puntuale di 8 osservazioni sul redesign v1.719. Affrontate tutte tranne l'ultima (rimandata, vedi sotto).

1. **Colori**: il verde scuro dominante non era "il verde dell'app" — sostituito con **lime brillante** (#A6FF4D, il vero colore-marchio) per i banner sezione, tenendo il verde scuro solo per il testo/accenti su sfondo chiaro. Molto più fedele all'identità visiva reale dell'app.

2. **Foto giocatori mancanti negli Oscar — bug reale trovato**: le foto non apparivano affatto, sostituite da cerchi verde scuro pieno invece della silhouette grigia prevista. Causa: `getPlayerPhoto()` può restituire un vecchio percorso locale legacy (non un'immagine vera in base64) quando manca la foto — il codice ci provava comunque a incorporarlo, falliva silenziosamente, lasciando un cerchio dai contorni indefiniti. Fix: ora si verifica esplicitamente che il valore sia davvero un'immagine incorporabile (`data:image/...`) prima di tentare — altrimenti va dritto al cerchio grigio pulito di riserva. Riprodotto apposta il bug in un test isolato per confermare la causa prima di correggere.

3. **Copertina**: prima era solo una fascia colorata in cima alla prima pagina di contenuto — ora è una **pagina dedicata a sé**, con gradiente verde scuro → lime (stesso stile delle card gradiente già usate in home per "Si riparte"), titolo grande, cerchio decorativo.

4. **Numeri di pagina**: aggiunti in fondo a ogni pagina (tranne la copertina), formato "N / totale".

5-6. **Un giocatore/una partita per pagina, troppo sprecato**: Annuario e Le partite riprogettati come **griglia a due colonne** con card compatte (foto più piccola, testo troncato con "…" dove serve per stare nello spazio) invece di un blocco a piena larghezza per elemento.

7. **37 pagine, troppe**: conseguenza diretta dei punti 5-6 — in un test con 46 giocatori e 50 partite (dati realistici, con il bug foto riprodotto apposta), il totale è sceso da 37 a **17 pagine**.

8. **Classifiche aggiuntive (Media Punti, Punti) e formazioni migliori 5vs5/6vs6/ecc.**: richiesta legittima ma **rimandata alla prossima sessione** — non è un ritocco di formattazione, richiede di raccogliere e calcolare dati che oggi non fanno parte dello snapshot del Riepilogo Stagione (le formazioni migliori per taglia squadra in particolare sono un calcolo nuovo, mai fatto per questo contesto). Va progettata come una vera estensione dei dati prima di poterla mostrare nel PDF o nel report.

**Verifica prima di consegnare**: nuovo test end-to-end in Node con dataset realistico (46 giocatori con distribuzione foto realistica — solo 7/46 con foto vera, il resto con lo stesso percorso-bug del caso reale — e 50 partite), poi rasterizzazione e ispezione visiva diretta di copertina, Oscar, Annuario e Partite prima di scrivere questa consegna.

**Test da fare**: rigenerare il PDF e confermare che i colori assomiglino di più all'app, che le foto (quelle vere) compaiano correttamente e quelle mancanti mostrino un cerchio grigio pulito, che ci sia una copertina vera, i numeri di pagina, e che il totale pagine sia molto più contenuto.

---

## v1.719 — 2026-07-19 — Redesign completo del PDF Riepilogo Stagione

Alby ha allegato il PDF generato dalla v1.718: giudizio "a dir poco orribile". Aveva ragione — la prima versione era un test funzionale minimo (verificare solo che jsPDF funzionasse), senza alcuna cura grafica. Riscritto da zero seguendo punto per punto il feedback.

**Punto per punto:**
1. **Filigrana**: niente emoji reali — verificato che i font PDF standard di jsPDF (Helvetica ecc.) non le renderizzano in modo affidabile, escono come riquadri vuoti. Sostituita con un motivo vettoriale a cerchi concentrici a bassissima opacità (5%), negli stessi colori del brand app, su ogni pagina.
2. **Titoli/sottotitoli/font**: banner colorati (verde scuro, testo bianco) per ogni titolo sezione invece di semplice grassetto nero; palette colori dedicata (verde scuro/lime/oro/rosso) pensata per lo sfondo bianco della stampa, diversa dai colori "neon" dell'app pensati per lo sfondo scuro.
3. **Elenchi puntati/numerati**: aggiunta una funzione `addList()` dedicata — Kryptonite ora a elenco puntato, Marcatori/Assist/Media Voto a elenco numerato, invece delle vecchie righe con tutto attaccato da virgole.
4. **Colori nelle scritte**: sì — oro per gli Oscar "positivi", rosso per Incubo personale/Kryptonite, verde per i soprannomi AI, grigio per i sottotitoli.
5. **Spazi enormi tra le sezioni**: individuata la causa — immagini partita ridimensionate rispettando il limite di altezza risultavano molto strette (il PNG giornale è alto e stretto), lasciando tanto spazio bianco a fianco. Ora le immagini sono centrate orizzontalmente invece che allineate a sinistra, il limite di altezza è stato abbassato (110mm invece di 140mm) per farne stare di più per pagina, e gli spazi tra paragrafi sono stati ridotti.
6. **Foto giocatori**: aggiunte foto ritagliate a cerchio (tramite `ellipse()`+`clip()`, verificato funzionante con test dedicato) sia nell'Annuario sia accanto ai vincitori degli Oscar (Pallone d'Oro, Scarpa d'Oro, ecc. — fino a 2 foto per premio, con "+N a pari merito" se ce ne sono di più).
7. **Le partite**: aggiunto un header colorato per ogni partita con **nomi delle squadre** + punteggio ben leggibili (prima mancavano del tutto — nuovo campo `squadraANome`/`squadraBNome` aggiunto ai dati di ogni partita, sia nel PDF sia nella schermata reale del Riepilogo). Immagine PNG giornale centrata sotto l'header, non più "buttata" in un angolo.

**Verifica prima di consegnare**: test end-to-end completo in Node con un mock realistico dello snapshot (dati veri, foto e PNG giornale generati con Pillow), poi rasterizzazione delle pagine del PDF risultante in PNG (`pdftoppm`) e ispezione visiva diretta di ogni pagina chiave (copertina, Oscar con foto, classifiche, Annuario, partite, chiusura) prima di scrivere questa consegna — non solo "non dà errori", controllato che sia visivamente quello che ci si aspetta.

**Limite noto e onesto**: lo snapshot già generato da Alby durante il test precedente **non ha** i nuovi campi `squadraANome`/`squadraBNome` (introdotti solo ora) — e non è possibile rigenerarli retroattivamente, perché una volta archiviata la stagione i dati delle partite vive vengono cancellati (solo lo snapshot congelato resta). Rigenerando il PDF da quello snapshot esistente, l'header delle partite mostrerà "Squadra A"/"Squadra B" come segnaposto invece dei nomi veri. Il fix vale pienamente per le **prossime** archiviazioni. Se Alby vuole vedere anche questo dettaglio, dovrebbe rifare un ciclo di test completo (nuovo import + nuova archiviazione).

**Test da fare**: rigenerare il PDF dallo snapshot esistente per vedere il netto miglioramento grafico generale (foto, colori, layout) — sapendo che i nomi delle squadre nelle partite di quello specifico snapshot resteranno "Squadra A/B" per il motivo sopra.

---

## v1.718 — 2026-07-19 — Riepilogo Stagione: Step 8/9 (export PDF vero)

Ottavo step del piano a 9 step per il Riepilogo Stagione.

**jsPDF vendorizzata inline**: scaricata la versione 2.5.2 (bundle UMD minificato, ~366KB) e incorporata direttamente nell'HTML come nuovo blocco `<script>`, esattamente con lo stesso principio già usato per Dexie, html2canvas, Sortable e JSZip — tutto offline, nessuna dipendenza da CDN esterni a runtime.

**Bottone "Condividi PDF" ora funzionante** (prima era disabilitato con nota "in arrivo"): genera un PDF completo con:
- Copertina con nome stagione + intro AI
- Sezione A (numeri), B (Gli Oscar), C (Classifiche) — testo nativo, con i relativi commenti AI quando disponibili
- Il Gabbione — testo nativo
- Sezione E (Annuario giocatori) — una pagina dedicata, tutti i giocatori con statistiche testuali complete
- Sezione D (Le partite) — **tutte per esteso**, non un'anteprima: PNG giornale e foto partita incorporati come immagini reali, scalate mantenendo le proporzioni originali (mai deformate) e con paginazione automatica
- Chiusura + firma del telecronista in fondo

**Verifica**: testata la libreria vendorizzata con uno script Node indipendente (testo multilinea con `splitTextToSize`, paginazione multipla, output `datauristring`) prima di consegnare, per confermare che il bundle funzioni correttamente prima ancora di un test nel browser reale.

**Test da fare**: Riepilogo Stagione → "📤 Condividi PDF" → verificare che il download parta e che il PDF risultante sia leggibile, con le immagini delle partite ben visibili e non distorte, e che tutte le sezioni siano presenti.

---

## v1.717 — 2026-07-18 — Fix critico riconciliazione con storico Firebase completamente vuoto

Terzo giro di test di Alby su TestAmiciFC: dopo aver corretto la Web API Key e rifatto un ripristino pulito da Inspector (confermato: 0 stagioni archiviate su Firebase, verificato direttamente su Inspector → Archivio Stagioni), il dispositivo con v1.716 **continuava comunque** a mostrare in Statistiche lo storico delle vecchie stagioni di test, e restava visibile anche un Riepilogo Stagione che non doveva esserci (il backup ripristinato era precedente all'archiviazione).

**Causa individuata**: la fetch di primo livello verso `archivedSeasons` (usata da `_pullArchivedSeasonsFromFirebase`, introdotta in v1.716) passava dall'helper generico `_fbReadFromGroup`, che restituisce `null` sia quando la richiesta HTTP fallisce sia quando la richiesta riesce ma il nodo Firebase è genuinamente vuoto — i due casi erano indistinguibili. Il codice trattava un `null` come "richiesta fallita, non toccare nulla" per sicurezza — ma nel caso di un ripristino pulito, il `null` significava invece "richiesta riuscita, storico vuoto per davvero", e la funzione usciva PRIMA di arrivare al codice di pulizia dei residui locali appena aggiunto in v1.716, vanificandolo.

**Fix**: sia `_pullArchivedSeasonsFromFirebase` sia (stesso identico problema, corretto allo stesso modo) `loadSeasonSummarySnapshot` ora fanno una fetch diretta con controllo esplicito di `response.ok`, distinguendo correttamente "richiesta riuscita ma vuota" (via libera alla pulizia dei residui locali) da "richiesta fallita/rete assente" (non tocca nulla, stesso principio di sicurezza di sempre).

**Test da fare**: risincronizzare il dispositivo di test (ora dovrebbe funzionare anche con lo storico Firebase completamente vuoto) e verificare che sia lo Storico stagioni sia il Riepilogo Stagione locali si ripuliscano correttamente, mostrando solo lo stato realmente presente su Firebase.

---

## v1.716 — 2026-07-18 — Riconciliazione stagioni archiviate + card benvenuto nuova stagione

**Riconciliazione stagioni archiviate**: Alby ha chiarito il suo modello mentale — un backup/ripristino deve riportare *ogni dispositivo* esattamente allo stato presente su Firebase, non limitarsi ad aggiungere quello che manca ("il backup serve a recuperare tutto e riportare tutto e tutti a quella condizione"). Verificato che l'**import JSON diretto in app** (`importData`) già faceva esattamente questo per `archivedSeasons` (cancella e reimporta da zero, con un flag `_skipNextArchivedPull` per non farle ricontaminare dal sync successivo) — il buco era solo nel **sync ordinario da Firebase** (`_pullArchivedSeasonsFromFirebase`, quello che gira ad ogni avvio/refresh), rimasto puramente additivo.

Corretto: ora questo sync raccoglie l'insieme completo degli `archivioId` visti su Firebase durante la scansione (non solo quelli mancanti), e rimuove dal locale qualunque stagione archiviata di questo gruppo il cui ID non compare più da nessuna parte su Firebase. La pulizia scatta **solo** se la lettura shallow di primo livello (`archivedSeasons` root) è andata a buon fine — su un fetch fallito, offline, o risposta nulla, non viene cancellato nulla, per non rischiare di perdere dati validi in scenari di connettività incerta.

Questo risolve il caso concreto del test: "Stagione 2025/26_OK" (residuo di un test precedente) restava visibile nello Storico locale nonostante non fosse più presente su Firebase dopo il ripristino da Inspector — al prossimo sync ordinario dovrebbe sparire automaticamente.

**Card "Si riparte!" nell'hero**: nuova card mostrata in home, **prima** delle tutorial slides esistenti, quando una nuova stagione inizia (0 partite) dopo un'archiviazione — riconosciuta dalla presenza di un Riepilogo Stagione per il gruppo (un gruppo nuovo di zecca, mai archiviato, continua a vedere solo le tutorial slides come prima). Nuovo tipo di card `newSeason` nel sistema hero, con etichetta "NUOVA STAGIONE" e testo che nomina sia la stagione appena chiusa sia quella nuova, ricordando che il Riepilogo resta disponibile in "Altro".

**Test da fare**: 
- Sync stagioni archiviate: sincronizzare un dispositivo dopo aver ripristinato un backup pulito da Inspector (senza la stagione di test residua) e verificare che sparisca automaticamente dallo Storico locale, con un log tipo "🧹 Rimosse N stagioni archiviate locali non più presenti su Firebase"
- Card benvenuto: archiviare una stagione e verificare che in home, prima delle tutorial slides, compaia la card "🎉 Si riparte!"

---

## v1.715 — 2026-07-18 — Fix bug timezone Hall of Fame

Risolto il difetto minore segnalato durante il secondo test: `_checkHallOfFame()` calcolava mese corrente/precedente con `oggi.toISOString().slice(0,7)` — conversione a UTC. In Italia (sempre avanti su UTC, sia in CET che CEST) questo può far scivolare il calcolo al mese sbagliato per le richieste eseguite nelle prime ore del 1° del mese (mezzanotte locale è ancora il giorno prima in UTC). `_generateHallOfFame()` invece calcolava lo stesso mese con componenti data locali (`getFullYear()`/`getMonth()`), senza questo problema — i due calcoli potevano quindi disallinearsi tra loro, come visto nel log del test reale ("HoF di 2026-05 mancante" nel check, ma "generazione" poi eseguita per 2026-06).

**Fix**: nuova coppia di helper condivisi `_localMonthKey(date)` e `_localDateKey(date)`, basati solo su componenti data locali, mai `.toISOString()`. Sostituiti tutti e tre i punti del modulo Hall of Fame che usavano la conversione UTC (`_checkHallOfFame`, il throttle giornaliero, e il controllo cache in `_initAiCards`).

**Test da fare**: nessun test specifico possibile a comando (il bug si manifesta solo in una finestra oraria ristretta vicino alla mezzanotte del cambio mese) — tienilo d'occhio nei prossimi cambi di mese, il log dovrebbe ora mostrare sempre lo stesso mese sia nel check sia nella generazione.

---

## v1.714 — 2026-07-18 — Correzioni dal secondo test reale (foto, accordion, menu, hero card)

Alby ha fatto l'archiviazione vera su TestAmiciFC (50 partite) e segnalato una lunga lista di osservazioni. Ecco cosa è stato sistemato in questa versione, e cosa resta aperto per la prossima sessione.

**Corretti**:
- **Foto Annuario senza silhouette**: le immagini `<img>` dell'Annuario (sia nella schermata reale sia nell'anteprima Zona Pericolo) non avevano il gestore `@error="onPhotoError"` già usato ovunque nel resto dell'app — quando `getPlayerPhoto` tentava un vecchio percorso locale legacy inesistente, l'immagine falliva senza il recupero automatico verso la silhouette standard. Aggiunto in entrambi i punti.
- **Sezione Partite → accordion**: prima tutte le partite (fino a 50+) erano aperte in un lungo scroll continuo; ora ogni partita è una riga collassata (data + risultato), si apre singolarmente al tocco.
- **Menu "Altro" riordinato**: Riepilogo Stagione ora prima di Impostazioni, che resta sempre l'ultima voce del menu.
- **Banner home intelligente**: il banner "Riepilogo Stagione" ora scompare da solo appena viene giocata la prima partita della nuova stagione (`v-if` esteso con `!groupMatches.length`).
- **Testo esplicativo wizard**: aggiunta una frase chiara nella sezione "Salta controlli obbligatori" — saltare i controlli riguarda solo backup/ZIP/Riepilogo *extra*, la stagione viene comunque archiviata regolarmente e resta sempre consultabile in Statistiche e Storico Partite.

**Fix hero card stantie dopo archiviazione** (bug reale, con causa individuata nel codice): `_heroLaunch()` imposta correttamente le tutorial slides quando ci sono 0 partite (comportamento già corretto da una fix precedente), ma un watcher generico su `_heroRawData` — il computed che alimenta la rotazione — non aveva la stessa guardia. `_heroRawData` include anche tipi di card che non dipendono dal numero di partite (es. Identikit AI dai soprannomi). Nel test, il re-init AI post-archiviazione ha ricaricato i vecchi soprannomi da localStorage, cambiando la lunghezza di `_heroRawData` — il watcher ha ricostruito le hero card ignorando che le partite erano 0, riportando in home contenuto vecchio (incluso un TrashTalk riferito all'ultima partita della stagione appena archiviata). Aggiunta la stessa guardia "0 partite → non toccare" sia al watcher sia al refresh periodico dei 45 minuti.

**Diagnosticato, non è un bug di codice**: quasi tutti gli errori Firebase visti nel log del test (scrittura fallita su `archivedSeasons` e `seasonSummary`, sync post-archiviazione fallito, "Archivio Stagioni" vuoto su Inspector) risalgono a un'unica causa — il campo **"Firebase API Key"** del gruppo TestAmiciFC risulta impostato con la **password di login** (`tesTTE12345!!!`) invece della vera Web API Key del progetto. `refreshFirebaseToken()` usa quel campo per chiamare `securetoken.googleapis.com` e rinnovare il token — con una chiave sbagliata il rinnovo fallisce sempre silenziosamente (mai una volta "✅ Token Firebase rinnovato automaticamente" in tutto il log), quindi ogni scrittura successiva ottiene 401. **Azione per Alby**: sostituire quel campo con la vera Web API Key di TestAmiciFC (Firebase Console → Impostazioni progetto → Generale → Web API Key).

**Rimandato a prossima sessione** (serve più tempo/discussione):
- Stagione "2025/26_OK" duplicata e non più presente su Firebase che resta visibile nello Storico locale — causa probabile: `archivedSeasons` è una cache "fetch-once" locale per dispositivo, mai riconciliata/pulita quando Firebase cambia sotto di lei (es. dopo un ripristino da Inspector). Serve una soluzione pensata con attenzione per non rischiare di cancellare dati validi in scenari offline.
- Idea di una card "buona nuova stagione" simpatica nella rotazione hero, per sostituire/affiancare le tutorial slides a inizio stagione — da progettare.

**Test da fare**: rifare la verifica delle card in home dopo un'archiviazione (dovrebbero apparire solo tutorial slides pulite, niente TrashTalk vecchio). Impostare la vera Web API Key su TestAmiciFC e riprovare "Genera Riepilogo Stagione" per confermare che la scrittura su Firebase questa volta vada a buon fine e che compaia su Inspector → Archivio Stagioni.

---

## v1.713 — 2026-07-18 — Wizard Archiviazione: bypass controlli obbligatori (opzionale)

Richiesto da Alby dopo il test reale: a volte non serve davvero avere tutti e 3 i passaggi obbligatori (Backup di sicurezza, ZIP giornale, Riepilogo Stagione) — es. una stagione senza foto/PNG rilevanti, o un backup già fatto per altra via.

**Nuova sezione nello Step 4**, collassata di default (va aperta apposta cliccandola, non è visibile subito): "⚠️ Salta controlli obbligatori", con:
- Un testo esplicativo chiaro: perché quei controlli esistono (sono l'unica occasione per conservare foto/PNG prima che vengano cancellati per sempre dall'archiviazione) e che chi salta un controllo si assume la responsabilità di eventuali dati persi
- 3 checkbox indipendenti (una per Backup, una per ZIP, una per Riepilogo) — ognuna disabilita **solo** il controllo corrispondente sul bottone "Conferma Archiviazione", le altre restano obbligatorie finché non vengono anch'esse spuntate
- Stato azzerato ad ogni apertura del wizard (`openArchiveWizard`) — non resta "acceso" per le volte successive, va riattivato consapevolmente ogni volta

**Test da fare**: Impostazioni → Gestione Gruppi → Archivia Stagione → Step 4 → aprire "Salta controlli obbligatori", spuntare una sola voce (es. ZIP) e verificare che il bottone di conferma resti comunque disabilitato finché Backup e Riepilogo non sono stati generati — poi spuntarle tutte e verificare che si abiliti anche senza aver scaricato/generato nulla.

---

## v1.712 — 2026-07-18 — Fix critico DataCloneError Riepilogo Stagione + Gestione Gruppi

**Fix critico**: nel primo test reale (TestAmiciFC, 50 partite), "Genera Riepilogo Stagione" falliva sempre con `DataCloneError: Failed to execute 'put' on 'IDBObjectStore': [object Array] could not be cloned`. Causa: lo snapshot costruito in `generateSeasonSummarySnapshot()` contiene dati derivati da `groupPlayers.value`/`groupMatches.value`, entrambi Proxy reattivi Vue — la Structured Clone Algorithm di IndexedDB non sa clonarli. Stesso identico problema già affrontato in passato per `archivedSeasons` (vedi `doArchiveStagione`), qui mancava lo stesso fix. Risolto: `_persistSeasonSummarySnapshot()` ora fa `JSON.parse(JSON.stringify(snapshot))` prima di scrivere su Dexie e su Firebase.

Marcato `critical:true` in `version.json` — senza questo fix l'intera feature Riepilogo Stagione è totalmente inutilizzabile (blocco hard, non un fastidio), da confermare con Alby se preferisce comunque un aggiornamento silenzioso o no.

**Gestione Gruppi**: la creazione di un nuovo gruppo ("Nome nuovo gruppo..." + bottone "Crea") era nello stesso box della lista gruppi esistenti/archiviazione, generando confusione (segnalato con screenshot da Alby). Ora è in una card dedicata, separata.

**Rimandato a prossima sessione** (bisogno di proposta/conferma prima di implementare, essendo un flusso di sicurezza su un'azione irreversibile):
- **Wizard Archiviazione — bypass controlli obbligatori**: Alby ha chiesto una funzione per confermare l'archiviazione anche senza aver scaricato Backup/ZIP/Riepilogo, disattivata di default, con un pulsante dedicato e un flag per voce che disabilita il controllo su quella specifica voce.

**Test da fare**: Zona Pericolo/wizard di Archiviazione (ambiente TestAmiciFC) → "Genera Riepilogo Stagione" → verificare che non dia più errore e che lo snapshot venga salvato correttamente. Gestione Gruppi → verificare che "Crea nuovo gruppo" sia ora in un box separato.

---

## v1.711 — 2026-07-18 — Riepilogo Stagione: Step 7/9 (hook reale, schermata, sblocco menu)

Settimo step del piano a 9 step per il Riepilogo Stagione — il più grande finora, passa da "solo test in Zona Pericolo" a feature reale integrata nel flusso dell'app.

**Nuova tabella Dexie `seasonSummaries` (schema v7)**: una riga per gruppo (l'ultimo snapshot generato), primary key `groupId`. Per gruppi con Firebase, scrittura parallela su `seasonSummary/{groupId}` (mirror pattern di `archivedSeasons`).

**Hook nel wizard di Archiviazione Stagione**: nuovo box obbligatorio "📖 Riepilogo Stagione" nello Step 4, stesso principio di Backup di sicurezza e ZIP giornale già esistenti — bottone che genera e salva lo snapshot completo (Fase 1: numeri/Oscar/classifiche/Annuario con foto/partite con PNG giornale/Il Gabbione; Fase 2: testo AI, mai bloccante) **prima** che l'utente confermi l'archiviazione. Verificato leggendo `doArchiveStagione()`: l'eliminazione delle partite (`db.matches.delete`) avviene solo DOPO la conferma — quindi il momento scelto per la generazione è quello corretto, i dati sono ancora vivi. Il bottone "Conferma Archiviazione" resta disabilitato finché il Riepilogo non è stato generato (insieme a Backup e ZIP, come già per gli altri due).

**Limite noto**: la generazione riusa i computed della UI (`groupPlayers`/`groupMatches`/`currentGroup`) che lavorano sempre sul gruppo *attualmente selezionato* — se si archivia un gruppo diverso (da Gestione Gruppi, non il gruppo aperto in quel momento), il box mostra un avviso e non genera nulla. Copre comunque il caso reale di Alby (un solo gruppo). Da rivedere in futuro se servirà davvero archiviare gruppi non correnti con Riepilogo incluso.

**Nuova schermata "Riepilogo Stagione"** (`currentView = 'seasonSummary'`): scrollabile, mostra tutte le sezioni A-E + Il Gabbione + testo AI (o l'errore, con bottone "Riprova testo AI" gated su Firebase login + AI configurata per gruppi cloud, solo AI per gruppi "solo JSON" — come deciso il 17/7/2026). In fondo, bottone "📤 Condividi PDF" per ora disabilitato con nota "in arrivo" (Step 8).

**Sblocco navigazione**: voce "Riepilogo Stagione" nel menu "Altro" — mostrata bloccata (🔒, grigia) finché non esiste uno snapshot per il gruppo corrente, sbloccata automaticamente non appena generato. Aggiunta anche una card dedicata in home (sotto il carosello hero, non dentro la rotazione per non rischiare di introdurre bug nel sistema hero già complesso), visibile solo quando lo snapshot esiste.

**Sincronizzazione multi-dispositivo**: al cambio gruppo, l'app controlla anche Firebase per una versione più recente dello snapshot (es. generata da un altro dispositivo) e allinea la copia locale — stesso principio già usato per TrashTalk/HoF.

**Test da fare**: avviare il wizard di Archiviazione Stagione (sul gruppo corrente) → Step 4 → verificare che il nuovo box "Riepilogo Stagione" compaia insieme a Backup/ZIP, generarlo, e controllare che il bottone di conferma si abiliti solo dopo tutti e tre. Dopo l'archiviazione: verificare che in "Altro" compaia la voce sbloccata, che la card in home compaia, e che la schermata mostri correttamente tutte le sezioni con foto/PNG.

---

## v1.710 — 2026-07-18 — Firma finale Riepilogo Stagione + diagnostica Pronostico

**Riepilogo Stagione — firma finale**: Alby ha confermato che toni e contenuto del testo AI (Step 6) sono giusti, ma mancava una firma finale in stile "personaggio inventato" come nel TrashTalk. Aggiunta: stesso pool `_ttFirmePool` (nomi da telecronista/allenatore storpiati, es. "Sven-Göran Erikssonetto"), stessa rotazione giornaliera deterministica già usata da TrashTalk e Pronostico — coerenza tra le tre feature invece di inventare un pool a parte. Mostrata in corsivo dopo la chiusura del diario.

**Pronostico — segnalazione bug + diagnostica aggiunta (non ancora risolto)**: Alby ha segnalato che il Pronostico su Firebase risulta fermo al 23/06/2026 (generato/prossima gen. 30/06/2026) nonostante il gruppo abbia "Modalità rinnovo: si rigenera automaticamente ogni 7 giorni" — oggi 18/7, quindi ~25 giorni di ritardo. Verificato il codice: `_generatePronostico()` ha tre condizioni di uscita anticipata (AI non configurata, nessun gruppo, dati insufficienti — meno di 4 giocatori con almeno 2 presenze o meno di 2 partite) che **non lasciavano alcuna traccia nel log**, rendendo impossibile capire quale di queste stesse bloccando la rigenerazione. Aggiunto `_aiLog` a tutte e tre.

**Non risolto**: la soglia minima dati (4 giocatori/2 partite) sembra ampiamente superata sul gruppo reale di Alby (28 giocatori, 25 partite), quindi probabilmente non è quella la causa — ma senza il log non era possibile confermarlo con certezza. La prossima volta che il Pronostico risulterà scaduto, il log dirà esattamente perché non si è rigenerato, permettendo una diagnosi mirata invece di ipotesi. Da riprendere in una prossima sessione con i log reali del dispositivo di Alby.

**Test da fare**: Zona Pericolo → Riepilogo Stagione (TEST) → rigenera testo AI → verificare che compaia la firma in corsivo dopo la chiusura. Per il Pronostico: nessun test immediato possibile, aspettare che la situazione si ripresenti e controllare il log Pronostico in quel momento.

---

## v1.709 — 2026-07-18 — Riepilogo Stagione: Step 6/9 (testo AI)

Sesto step del piano a 9 step per il Riepilogo Stagione.

**Testo AI**: una sola chiamata AI (non 8 separate) genera contemporaneamente `intro`, `commentoA`-`commentoE` (una per sezione), `commentoGabbione` (telecronaca ironica delle sfide 2vs2/3vs3) e `chiusura`. Riusa `_callAI()`/`_parseAIJson()` già esistenti (stessa infrastruttura di TrashTalk/HoF/Pronostico — provider chain Gemini→Groq→OpenRouter→ChatGPT, `thinkingBudget:0`, retry su MAX_TOKENS). Nuova funzione `_buildSeasonSummaryAIPrompt(d, gab)`: passa solo i nomi reali già calcolati (Oscar, classifiche, Gabbione), con istruzione esplicita di non inventarne altri.

**Generazione a due fasi** (principio guida di tutto il progetto, ora davvero implementato):
- **Fase 1** (numeri, Oscar, PNG partite, Annuario) — già esistente dagli step precedenti, non tocca l'AI, quindi non può mai fallire per motivi esterni. Salvata in `seasonSummaryLastData` per essere riusata.
- **Fase 2** (solo testo AI) — chiamata separata (`generaTestoAIRiepilogoStagione()`), **mai bloccante**: se fallisce (quota, rete, JSON malformato), si limita a impostare `_errore` — tutto il resto (numeri/Oscar/foto/PNG) resta comunque consultabile, nessuna assegnazione parziale di campi a metà tra testo vero e placeholder (se anche un solo campo del JSON manca, si scarta l'intera risposta invece di mostrarla incompleta).

**Zona Pericolo**: dopo l'anteprima Annuario, mostra ora anche i testi generati (o il messaggio di errore, se l'AI non ha risposto) più un bottone dedicato **"🔄 Rigenera testo AI"** che richiama solo la Fase 2, senza ricalcolare/riricomprimere nulla del resto.

**Test da fare**: Zona Pericolo → Riepilogo Stagione (TEST) → rigenera (ora ci vorrà qualche secondo in più per la chiamata AI) → leggere i testi generati, verificare che citino solo nomi reali della stagione e che il tono sia quello giusto (ironico, mai cattivo). Provare anche "Rigenera testo AI" da solo per confermare che riusi i dati già calcolati senza richiedere una nuova generazione completa.

---

## v1.708 — 2026-07-18 — Tasto Chiudi + foto ingrandibile + fix hero card bloccate con segnale debole

**Schermata Giocatori — tasto Chiudi**: aggiunto un tasto "✕" esplicito (classe `.modal-close` già usata altrove nell'app, es. Log Unificato) in alto a destra nel modal dettaglio giocatore. Prima l'unico modo per chiudere era toccare fuori dal modal o trascinare la maniglia in alto — nessun bottone visibile. Segnalato da Alby la sera del 17/7/2026.

**Schermata Giocatori — foto ingrandibile**: la foto nel dettaglio giocatore ora è cliccabile (cursore `zoom-in`). Al tocco si apre un overlay a schermo intero (`.photo-lightbox-overlay`, sfondo scurito 88% opacità) con la foto ingrandita e un'animazione di zoom+dissolvenza in apertura (`.photo-lightbox-img`, `@keyframes photoZoomIn`, scelta da Alby tra 3 opzioni proposte). Tocco in qualsiasi punto per richiudere. Nuovo ref `showPhotoLightbox`, con `watch` su `showPlayerDetail` per resettarlo automaticamente quando si chiude il dettaglio giocatore (evita che resti aperto se si passa a un altro giocatore).

**Fix: hero card bloccate con segnale debole**. Segnalato da Alby: in una zona con poco segnale, le hero card in home restavano bloccate sulla card di caricamento iniziale; spegnendo completamente wifi e rete mobile e rilanciando l'app, le card si caricavano subito. Causa individuata leggendo il codice: `checkSyncNeeded()` (chiamata durante l'avvio, prima di `_initAiCards()` e di `_heroLaunch()` che ne aspetta il completamento) esegue due `fetch()` verso Firebase **senza alcun timeout**. In offline pulito la fetch fallisce quasi istantaneamente (nessuna rotta di rete), ma con segnale debole/instabile la connessione TCP può stabilirsi parzialmente e restare "appesa" in attesa di risposta per decine di secondi prima di fallire — ritardando di conseguenza tutto l'avvio delle hero card.

**Fix applicato**: nuova funzione `_fetchWithTimeout(url, options, timeoutMs=8000)` basata su `AbortController`, usata per le due fetch di `checkSyncNeeded`. Su segnale debole, dopo 8 secondi la richiesta viene abortita e l'app procede comunque con i dati locali invece di restare bloccata. Il catch distingue ora tre casi nel log: offline pulito, timeout per segnale debole, ed errore di rete generico — utile per diagnosticare casi futuri simili.

**Test da fare**: 
- Giocatori → apri un dettaglio giocatore → verifica il tasto ✕ in alto a destra e che la foto si apra ingrandita al tocco con l'animazione, richiudibile toccando fuori
- Per il fix di rete: difficile da riprodurre a comando (serve un ambiente con segnale davvero debole/instabile, non semplice offline) — tienilo d'occhio la prossima volta che càpita in una zona con poco segnale, il log dovrebbe mostrare "⏱️ Check Firebase saltato (timeout 8s...)" invece di un blocco prolungato

---

## v1.707 — 2026-07-17 — Il Gabbione: garantita sempre una rivincita

Segnalato da Alby con l'output reale: il test del Gabbione aveva prodotto "0 rivincite in gioco" sia per il 2vs2 sia per il 3vs3. Verificato con un'analisi Python indipendente sui dati reali: **non era un bug di calcolo** — tutti e 6 i giocatori scelti (Max, Franceschino, Matteo, Alby, Elton, Ale) avevano lo stesso identico incubo personale, **Diego** (tassi di sconfitta altissimi: Max 6/6, Alby 8/10, Ale 6/7...), ma Diego stesso non rientrava tra i migliori per overall — quindi nessuna rivincita era geometricamente possibile con quel gruppo.

Chiesto ad Alby come gestire il caso: ha scelto di **garantire sempre una rivincita** invece di accettare l'eventualità di 0.

**Nuova regola** in `buildSeasonSummaryTestGabbione()`: si scorre il pool dei migliori per overall in ordine; se il primo che ha un incubo personale non ancora nel pool esiste tra i giocatori idonei, lo si include al posto dell'ultimo classificato (l'overall più basso del gruppo selezionato).

Verificato con una nuova simulazione Python sui dati reali: con la forzatura, Diego entra nel pool e il punteggio rivincite sale da **0 a 2** (2vs2, Alby+Dani vs Director+Diego) e da **0 a 3** (3vs3).

**Test da fare**: Zona Pericolo → Riepilogo Stagione (TEST) → rigenera → verificare che ora "Il Gabbione" mostri un punteggio rivincite maggiore di 0, con Diego (o comunque un nemico ricorrente) incluso nell'abbinamento.

---

## v1.706 — 2026-07-17 — Riepilogo Stagione: Step 5/9 (Il Gabbione — 2vs2/3vs3 rivincita)

Quinto step del piano a 9 step per il Riepilogo Stagione.

**Il Gabbione**: contenuto speculativo/goliardico (non partite realmente giocate) — un abbinamento 2vs2 e 3vs3 suggerito tra i migliori giocatori della stagione, con taglio "rivincita" come deciso con Alby: tra i migliori per overall rating (stessa formula OVR già usata in Statistiche, `overallScore()`), l'algoritmo prova ogni possibile divisione bilanciata delle due squadre e sceglie quella che mette il maggior numero di "incubi personali" (l'avversario contro cui si perde di più, dalla Sezione E) nella squadra avversaria — per il gusto della rivincita.

Nuove funzioni:
- `_bestRivalrySplit(playerIds, rivalries)`: con gruppi piccoli (4 o 6 giocatori) enumera tutte le divisioni bilanciate via bitmask (max 32 combinazioni) e sceglie quella con più rivalità incrociate — esatto, non un'euristica approssimata
- `buildSeasonSummaryTestGabbione()`: seleziona i top 4 (2vs2) e top 6 (3vs3) per overall tra i giocatori idonei (stessa soglia minima presenze già usata in Statistiche → Overall) e applica il best-split

`_buildPersonalRivalries` (Sezione E) esteso per includere anche l'`uid` dell'avversario, non solo il nome — necessario per verificare l'appartenenza alla squadra durante il calcolo del miglior abbinamento.

Verificata la logica con una simulazione Python indipendente sui dati reali: l'algoritmo trova sempre la divisione con il punteggio di rivincita più alto, anche quando risulta 0 (nessuna rivalità tra i giocatori selezionati — capita, non è un errore).

**Nota**: qui c'è solo l'abbinamento e la logica — il commento AI in stile telecronaca ("si preannuncia battaglia...") arriva allo Step 6 insieme a tutti gli altri testi AI (intro, commenti sezione, chiusura).

**Test da fare**: Zona Pericolo → Riepilogo Stagione (TEST) → rigenera → controllare in fondo al testo la sezione "Il Gabbione": gli abbinamenti 2vs2 e 3vs3 ti sembrano plausibili? Se qualcuno dei giocatori scelti ha una rivalità nota con un compagno di squadra nell'abbinamento (invece che avversario), segnalalo — potrebbe indicare un problema nel calcolo.

---

## v1.705 — 2026-07-17 — Riepilogo Stagione: Step 4/9 (Sezione E — Annuario giocatori)

Quarto step del piano a 9 step per il Riepilogo Stagione.

**Sezione E — Annuario**: una card per ogni giocatore con almeno 1 presenza nella stagione corrente (chi non ha mai giocato non compare, niente da raccontare). Ogni card include:
- Foto (via `getPlayerPhoto`, stesso helper già usato ovunque in app), ruolo, piede
- Gol totali, presenze, media voto (con conteggio voti reali), Uomo Partita
- 🥅 Massimo gol segnati in una singola partita
- 😈 **Vittima preferita** — l'avversario contro cui si vince di più in scontro diretto (minimo 3 partite dirette per essere significativo)
- ☠️ **Incubo personale** — l'avversario contro cui si perde di più in scontro diretto (stessa soglia minima)
- 🎭 Soprannome AI + confronto scherzoso, quando già presenti in `aiCards.soprannomi` (idea nata analizzando il JSON di backup in una chat precedente)

Nuova funzione `_buildPersonalRivalries()`: stessa logica di tracking vinte/perse per avversario già usata per Kryptonite in Sezione B, ma estesa a ogni giocatore invece che al solo caso estremo di stagione.

**Nota tecnica per gli step futuri**: `getPlayerPhoto` può restituire un URL esterno (link Google Drive) invece di un base64 incorporato — per lo snapshot definitivo (Step 6-7, salvataggio reale) andrà gestito il download e l'incorporamento di quelle foto esterne prima di congelare lo snapshot, altrimenti il Riepilogo dipenderebbe da link esterni che potrebbero rompersi in futuro. Per ora, nel solo test, si mostra la foto così com'è.

Bottone TEST in Zona Pericolo aggiornato: mostra ora anche un'anteprima visiva delle prime 4 card Annuario (foto reale + gol/presenze) per verificare a occhio che le foto carichino correttamente.

**Test da fare**: Zona Pericolo → Riepilogo Stagione (TEST) → rigenera → controllare in fondo al testo la Sezione E per un paio di giocatori conosciuti (i numeri di gol/presenze/media voto tornano?) e l'anteprima visiva delle prime 4 card (le foto si vedono bene?).

---

## v1.704 — 2026-07-17 — Fix Riepilogo Stagione: Giocatore Più Premiato/Bidone d'Oro a 0 nonostante dati reali

Segnalato da Alby con l'output del test Step 3: Sezione D finalmente corretta (25/25 partite con PNG giornale, ~1,90 MB totali — bene sotto la stima), ma **Giocatore Più Premiato** e **Il Bidone d'Oro** mostravano entrambi "0 titoli" nonostante lo storico HoF reale contenga 2 mesi (maggio: Re=Ste/Bidone=Alby; giugno: Re=Manuel/Bidone=Ste, verificati nel backup JSON in una chat precedente).

**Causa**: `hofStorico` (il ref con lo storico Re/Bidone del Mese) si carica pigramente solo quando si visita la tab "Re Mese" o "Bidone Mese" dentro Statistiche — se in quella sessione dell'app non erano ancora state aperte, il ref restava `[]` (vuoto), e il calcolo del Riepilogo Stagione (che legge `hofStorico.value` direttamente) trovava zero titoli anche se i dati esistevano davvero su Firebase.

**Fix**: `testGeneraRiepilogoStagione()` ora chiama `_loadHofStorico()` esplicitamente prima di calcolare la Sezione B, se non già caricato in sessione (`hofStoricoLoaded.value === false`).

**Test da fare**: aprire una sessione "pulita" dell'app (senza aver visitato le tab Re Mese/Bidone Mese in Statistiche) → Zona Pericolo → Riepilogo Stagione (TEST) → verificare che questa volta Giocatore Più Premiato mostri "Manuel, Ste" e Il Bidone d'Oro mostri "Ste, Alby" (1 titolo a testa, come da storico reale), non più "0 titoli".

---

## v1.703 — 2026-07-17 — Fix critico Sezione D (PNG sempre a zero) + descrizione Media Voto collassabile

**Fix critico Riepilogo Stagione**: il primo test reale della Sezione D (v1.702) ha mostrato "0 con PNG, 0 con foto partita" su tutte e 25 le partite. Causa individuata leggendo il codice: `m.pngFormazione`/`m.pngRisultato`/`m.pngPagelle` vengono scritti **solo alla creazione** della partita (`generatePNG('formation'/'result'/'pagelle')`, invocato una volta sola al salvataggio) e **azzerati ad ogni correzione partita** (con l'aspettativa di rigenerarsi "alla prossima condivisione" — ma se nessuno preme mai il tasto Condividi dopo una correzione, restano vuoti per sempre). Nella pratica reale, con partite corrette più volte durante la stagione, questi campi sono quasi sempre vuoti.

Il PNG "giornale" (formazione + risultato + commento in un unico canvas) realmente mostrato/condiviso oggi in app è tutt'altra cosa: generato al volo da `regenerateNewspaper()` → `generateAndShareMatchPNG()`, **mai persistito** sulla partita — esattamente lo stesso meccanismo già usato dallo ZIP di fine stagione (funzione `_generateGiornalePNGForMatch`, già esistente per quel caso).

**Fix**: la Sezione D ora usa `m.pngRisultato` se già in cache, altrimenti genera al volo con `_generateGiornalePNGForMatch` — stessa strategia collaudata dello ZIP. Un solo PNG giornale per partita (non più 3 campi quasi sempre vuoti), poi ricompresso a 540px/JPEG 70% come già prima.

**Descrizione Media Voto** (Statistiche): sostituita con lo stesso pattern collassabile "ℹ️ ... ▼/▲" già usato per "Come si calcola l'OVR?" (nuovo ref `showMediaVotoInfo`) — prima era un blocco di testo fisso, giudicato poco chiaro e senza la freccina di espansione a cui Alby è abituato nel resto dell'app.

**Test da fare**: Zona Pericolo → Riepilogo Stagione (TEST) → rigenera (ora richiederà più tempo, genera i PNG al volo per ogni partita priva di cache) → verificare che questa volta compaiano PNG reali (non più "0 con PNG") e che l'anteprima in fondo mostri un'immagine leggibile. Statistiche → Media Voto → verificare che la nuova freccina ℹ️ funzioni e che il contenuto sia più chiaro.

---

## v1.702 — 2026-07-17 — Riepilogo Stagione: Step 3/9 (Sezione D) + descrizione Media Voto più chiara

Terzo step del piano a 9 step per il Riepilogo Stagione.

**Sezione D — Partite**: nuova funzione `buildSeasonSummaryTestSectionD()` (asincrona) che, per ogni partita della stagione in ordine cronologico, ricomprime i 3 PNG "giornale" (formazione/risultato/pagelle — originariamente 1080×1920, molto pesanti) a **540px di larghezza, JPEG qualità 70%**, tramite una copia offscreen su `<canvas>` (nuova funzione `_recompressForSummary`). La foto partita (`fotoPartita`, già leggera — max 800px/JPEG 80%) resta invariata, non serve ricomprimerla ulteriormente.

Motivo (discusso con Alby): incorporare i PNG a piena risoluzione per ~25 partite avrebbe pesato 20-45 MB solo per questa sezione; ricompressi, l'obiettivo è portare il totale a 3-6 MB. Il bottone TEST in Zona Pericolo ora calcola e mostra il peso stimato reale della Sezione D (KB/partita in media, MB totali) e mostra un'**anteprima visiva** (le 3 immagini ricompresse + la foto partita) dell'ultima partita disponibile, per verificare a occhio che qualità e dimensioni siano accettabili prima di procedere agli step successivi.

Verificato con un test sintetico (Pillow, immagine 1080×1920 con blocchi colore e testo): il meccanismo di resize+ricompressione riduce correttamente le dimensioni. I numeri reali (con foto vere nei PNG) andranno verificati da Alby con il bottone TEST sui dati reali, dato che una foto reale comprime diversamente da un'immagine sintetica.

**Descrizione Media Voto** (Statistiche): riscritta perché poco chiara — prima era una singola riga densa ("solo giocatori con almeno N partite votate"), ora sono due frasi separate: cosa conta per il calcolo della media, e cosa serve per entrare in classifica.

**Test da fare**: Zona Pericolo → Riepilogo Stagione (TEST) → genera anteprima → attendere il completamento della Sezione D (richiede qualche secondo, ricomprime tutte le partite) → controllare il peso stimato mostrato e la qualità delle 3-4 immagini di anteprima in fondo al pannello.

---

## v1.701 — 2026-07-17 — Media Voto: soglia "partite votate" ora dinamica

Discusso con Alby analizzando il JSON reale: il voto come funzione è partito solo dal 7 maggio 2026 (le prime 14 partite della stagione, gennaio-aprile, non avevano voto attivo). Con una soglia fissa a 15 partite votate (introdotta in v1.700), la classifica Media Voto sarebbe rimasta **sempre vuota** per mesi, perché strutturalmente nessun giocatore può avere più partite votate di quelle in cui il voto è stato effettivamente usato.

**Nuova regola** (funzione condivisa `_dynamicMediaVotoEligible()`):
1. Parte da una soglia ideale di **15** partite votate
2. Se meno di 5 giocatori la raggiungono, scala a 14, poi 13, 12... fino a trovare almeno 5 giocatori qualificati
3. Non scende mai sotto **5** partite votate — se nemmeno a soglia 5 si raggiungono 5 giocatori, la classifica resta vuota (dati ancora troppo pochi per essere rappresentativi)
4. **Nessun padding**: si è scartata l'idea intermedia di "riempire" i voti mancanti fino a 15 con un 6 fittizio (proposta e poi abbandonata durante la discussione, dopo aver verificato che avrebbe appiattito troppo le differenze reali tra giocatori) — si mostra sempre e solo la media vera dei voti realmente dati

Verificato sui dati reali (25 partite, 11 votate al 17/7): la soglia dinamica si assesta a **10**, con 5 giocatori qualificati (Diego 6,91 · Manuel 6,40 · Alby 6,18 · Director 6,00 · Dani 5,91) — risultato sensato, coerente con l'andamento reale della stagione.

Applicato sia a **Statistiche → Media Voto** (etichetta e stato vuoto ora dinamici, mostrano la soglia trovata) sia al **Pallone d'Oro** del Riepilogo Stagione.

**Test da fare**: Statistiche → tab Media Voto → verificare che l'etichetta mostri la soglia corretta trovata (oggi dovrebbe essere "min 10 partite votate" con nota "soglia abbassata") e che compaiano gli stessi 5 giocatori della tabella sopra. Zona Pericolo → Riepilogo Stagione (TEST) → verificare che il Pallone d'Oro mostri Diego come vincitore.

---

## v1.700 — 2026-07-17 — Correzione soglia Media Voto: da 5 a 15 partite votate (poi resa dinamica in v1.701)

Corretta la soglia minima "partite votate" per la classifica Media Voto: da 5 a 15 (una stagione ha minimo ~15 partite, 5 era una soglia troppo bassa e poco rappresentativa). Corretta sia in **Statistiche → Media Voto** sia nel **Pallone d'Oro** del Riepilogo Stagione (Step 2).

Nota: questa soglia fissa a 15 si è rivelata subito dopo problematica (vedi v1.701) perché il gruppo ha iniziato a votare solo a metà stagione — corretto il giorno stesso con una soglia dinamica.

---

## v1.699 — 2026-07-17 — Riepilogo Stagione: Step 2/9 (Sezioni A/B/C, solo testo)

Secondo step del piano a 9 step per il Riepilogo Stagione (discusso con Alby in chat dedicata — vedi anche v1.697).

Aggiunta la logica di calcolo per:
- **Sezione A** — numeri stagione: partite giocate, gol totali, media gol/partita, presenze totali
- **Sezione B** — Gli Oscar, tutti con gestione pari-merito (array di giocatori invece di un singolo vincitore quando c'è parità):
  - 🏆 Pallone d'Oro (media voto, stessa soglia "min 5 partite votate" già usata nella classifica Media Voto di Statistiche — non la soglia "50% presenze" ipotizzata in un mockup precedente, poi corretta verificando il codice reale)
  - 👟 Scarpa d'Oro (gol totali)
  - 💪 Fedelissimo (più presenze)
  - ☠️ Kryptonite (rivalità con tasso di sconfitta più alto, minimo 3 scontri diretti — nuova funzione `_buildKryptonite`)
  - 👑 Giocatore Più Premiato / 🪣 Il Bidone d'Oro (conteggio titoli Re/Bidone del Mese da `hofStorico`, filtrati per stagione corrente)
- **Sezione C** — classifiche complete: marcatori, assist (solo se `trackAssist` attivo sul gruppo), media voto

Tutto il calcolo riusa `_aggregateMatchStats()` già esistente (stessa funzione di `recomputeStats`) invece di reimplementare l'aggregazione da zero. Nuova funzione `buildSeasonSummaryTest()` più bottone TEST in Zona Pericolo ("📖 Riepilogo Stagione (TEST)") che mostra l'output in formato testo semplice a schermo — **nessun salvataggio, nessuna foto/PNG, nessun testo AI**: quelli arrivano negli step successivi (3-6).

Lavora sempre e solo sulla stagione corrente (`groupPlayers`/`groupMatches`), mai su stagioni archiviate, come deciso con Alby.

**Test da fare**: Impostazioni → Zona Pericolo → sezione "📖 Riepilogo Stagione (TEST)" → premere "🧪 Genera Anteprima" e verificare a mano che i numeri (marcatori, media voto, presenze) corrispondano a quelli già visibili in Statistiche per la stagione corrente.

---

## v1.698 — 2026-07-16 — Fix critico: TrashTalk non si azzerava in memoria dopo correzione partita

Segnalato da Alby con screenshot: dopo aver corretto la partita del 16/7, il TrashTalk mostrato in home era identico a quello della settimana precedente (9/7) — bug già capitato in passato.

**Causa individuata leggendo il codice**: il flusso di salvataggio partita, dopo una correzione, invalida correttamente il TrashTalk su tre fronti — nodo Firebase (scrittura `null` sulla chiave della data), flag locale (`aiFlagClear`), localStorage (`removeItem`) — ma **non azzerava mai la variabile in memoria `aiCardsTrashTalk`**, quella che la UI legge davvero per mostrare le card in home. Risultato: finché la rigenerazione vera (chiamata AI in background, non sempre immediata) non arrivava, la home continuava a mostrare tranquillamente le card della partita precedente, ancora presenti in memoria da prima della correzione — stesso tipo di problema già risolto il 10/7 per i PNG partita "congelati", ma qui mancava lo stesso accorgimento sulle card TrashTalk.

**Fix**: nello stesso blocco di invalidazione, aggiunto:
```js
aiCardsTrashTalk.value = [];
aiCardsTrashTalkFirma.value = '';
```
Ora, subito dopo una correzione partita, la home mostra onestamente "nessuna card ancora" finché la rigenerazione (automatica in background o manuale con "🔄 Rigenera") non porta i dati freschi — mai più contenuto vecchio spacciato per nuovo.

`version.json` marcato **non critico** (`critical:false`) — bug fastidioso ma non distruttivo/bloccante, da confermare con Alby se preferisce renderlo un aggiornamento silenzioso forzato.

**Test da fare**: correggere una partita che ha già un TrashTalk generato e verificare che le card spariscano subito dalla home (stato vuoto) invece di restare visibili fino alla rigenerazione.

---

## v1.697 — 2026-07-16 — Top Team: aggiunte taglie 9vs9 e 10vs10 (Step 1/9 progetto "Riepilogo Stagione")

Primo step di un piano di rilascio a 9 step per la nuova feature "Riepilogo Stagione" (report di fine stagione con numeri, Oscar goliardici, Annuario giocatori, Il Gabbione, testo AI ed export PDF — discusso con Alby in chat dedicata).

`FORMATION_SCHEMAS` copriva solo le taglie 5, 6, 7, 8, 11 — mancavano 9 e 10, necessarie sia per il Top Team in Statistiche sia per una sezione del futuro Riepilogo Stagione. Aggiunti:
- **9vs9**: 1 Portiere · 3 Difensori · 3 Centrocampisti · 2 Attaccanti
- **10vs10**: 1 Portiere · 3 Difensori · 4 Centrocampisti · 2 Attaccanti

Aggiunti anche i bottoni 9vs9/10vs10 nel selettore taglia di Statistiche → Top Team e le relative righe informative schema. Nessuna modifica a `buildTopFormation()` (già generico per taglia, leggeva `FORMATION_SCHEMAS[size]`).

**Test da fare**: Statistiche → tab Top Team → selezionare 9vs9 e poi 10vs10, verificare che la formazione venga generata coi ruoli corretti e che i bottoni/badge esistenti (5,6,7,8,11) continuino a funzionare come prima.

---

## Nota 11/7/2026 — Inspector: correzione mirata id legacy alla radice (fix path + spostata in Manutenzione)

Dopo il primo Audit ID post-fix (v1.689), risultato pulito tranne per Evans (id legacy `2155` in una sola partita, 9/7/2026) — confermato da Alby come unico caso residuo, i 5 warning su giocatori con 0 gol/assist/voto sono normali/attesi.

Aggiunto in Inspector un tool "🆔 Correggi ID Legacy" che scrive l'uid corretto al posto dell'id legacy direttamente su Firebase, SOLO nelle partite dove serve — scrittura mirata, con conferma esplicita per ogni partita e verifica di univocità del giocatore prima di scrivere.

**Primo tentativo fallito** ("gruppo non trovato"): bug nel path di lettura — usato `groups` invece di `amicifc/groups` (il nodo radice dei dati app è `amicifc`, confermato in `loadAll()`). Corretto sia in lettura sia in scrittura (`amicifc/groups/{gi}/matches/{mi}`).

**Riposizionato su richiesta di Alby**: i tool di correzione/manutenzione del DB devono stare SOLO nella sezione "🛠️ Manutenzione", non sparsi nelle varie schermate diagnostiche. Spostato da "Audit ID" (che ora torna a essere sola diagnostica in lettura, con un rimando testuale a Manutenzione se trova problemi) a una nuova voce dedicata in Manutenzione, accanto a "Migrazione AI Metadata" (che già seguiva questa convenzione correttamente).

Nessuna modifica ad `amici-fc.html` — solo Inspector, nessun bump di versione app.

---

## Nota 10/7/2026 — v1.684 marcata come aggiornamento critico

Dato il rischio di un dispositivo con permessi di scrittura Firebase ancora su una versione precedente (che potrebbe far ripartire il ciclo di cancellazione dell'uid appena corretto), `version.json` è stato aggiornato con `"critical": true` per la v1.684. Questo attiva il meccanismo già esistente nell'app (introdotto in una sessione precedente): banner di aggiornamento non chiudibile se l'app è aperta, aggiornamento automatico silenzioso non appena l'app va in background. Nessuna modifica di codice — solo il flag nel file di versione. Alby ha inoltre disattivato via Firebase i permessi di scrittura degli altri due utenti come misura precauzionale aggiuntiva.

---

## v1.696 — 2026-07-15 — Condivisione Statistiche: ulteriore ottimizzazione spazi righe

### Contesto
Dopo la v1.695, Alby ha chiesto di stringere ancora: meno spazio vuoto tra un giocatore e l'altro, foto/font più grandi.

### Fix
- `ROW_H` da 132 a 112px (righe più compatte, meno vuoto)
- Raggio avatar da 34 a 42px
- Font nome da 28/32px a 32/36px (normale/top3)
- Font punteggio da 32/38px a 38/44px (normale/top3)
- Cerchio del numero di posizione da 24 a 26px di raggio, font da 20/23px a 22/25px
- Ricalcolate di conseguenza le posizioni orizzontali (avatar, nome, larghezza massima nome) per il nuovo raggio maggiore, evitando sovrapposizioni

### Verifica pre-consegna
Sintassi + caricamento app in browser reale: ok. **Test visivo isolato** rieseguito con lo stesso set di dati finti (7 giocatori) — confermato: righe visibilmente più compatte, elementi più grandi, nessuna sovrapposizione o testo tagliato.

---

## v1.695 — 2026-07-15 — Ottimizzazione spazi Condivisione Statistiche + fix logo mancante

### Contesto
Alby ha mandato uno screenshot reale della card "Overall" generata dalla v1.694, con 4 richieste puntuali di ottimizzazione spazio.

### Le 4 modifiche richieste
1. **Titolo/sottotitolo/data più grandi**: "AMICI FC" da 22px a 30px, titolo da un massimo di 42px a 56px (minimo 30 invece di 22), nome gruppo da 20px a 26px, data da 16px a 20px.
2. **Logo spostato in alto a destra**: prima centrato sopra il titolo (occupava spazio verticale prezioso), ora in un angolo, più piccolo (76px), stesso trucco del cerchio scuro isolante usato nelle card partita per non farlo "lavare" dai riflettori.
3. **Righe più grandi, spaziatura ottimizzata**: `ROW_H` da 108 a 132px, font nome giocatore da 23/27px a 28/32px, font punteggio da 27/32px a 32/38px, avatar da 30 a 34px di raggio.
4. **Footer/slogan rimosso**: tolto il pannello con lo slogan in fondo, spazio recuperato per i punti 1-3 (`HEADER_H` passa da 280 a 232, ma con font più grandi grazie allo spazio del footer liberato).

### 🔴 Bug trovato durante la verifica: il logo non si vedeva affatto
Prima di consegnare, verifica visiva isolata in browser reale (stessa procedura della v1.694) — e stavolta il logo in alto a destra **non appariva nello screenshot**, nonostante nessun errore in console. Indagando: la stringa base64 dell'immagine embedded nella funzione (`logoB64`) risultava **troncata** — probabilmente copiata da un'anteprima del codice troncata per lunghezza in una sessione precedente, senza che il troncamento fosse mai notato (un'immagine che fallisce a caricarsi silenziosamente, senza errori, è esattamente il tipo di problema che il solo controllo "nessun pageerror" non intercetta). Confermato con un decode Python: `Incorrect padding` / `broken data stream`. **Questo bug era presente anche nella v1.694 consegnata in precedenza** — il logo non si vedeva già da prima, semplicemente non era stato notato perché il resto della card sembrava comunque a posto.

**Fix**: trovata nel file una costante `LOGO_EMBEDDED` (usata correttamente altrove, es. `drawMatchResultFormationCanvas`) — completa, valida, verificata via decode Python (120×120px). Sostituita la stringa locale troncata con un riferimento a questa costante condivisa, eliminando sia il bug sia la duplicazione.

### Verifica pre-consegna
Oltre a sintassi + caricamento app in browser reale: **test visivo isolato con dati finti** (7 giocatori, stesso set di prima) rieseguito da zero dopo il fix, screenshot ispezionato — logo ora visibile chiaramente in alto a destra, titolo/sottotitolo/data leggibilmente più grandi, righe con più respiro, nessun footer.

### Nota di processo
Ottimo esempio di perché la verifica visiva reale (non solo "l'app si carica senza errori") è necessaria: un'immagine che fallisce silenziosamente non genera nessun errore rilevabile dai controlli standard. Il logo era assente da almeno due consegne senza che nessuno se ne accorgesse, finché la verifica visiva sistematica introdotta dopo l'incidente v1.691/v1.692 non l'ha fatto emergere.

---

## v1.694 — 2026-07-15 — Rimosso lucchetto partita + Condivisione Statistiche riscritta

### Contesto
Due task partiti dall'audit di sessioni precedenti: "lucchetto partita poco chiaro" (rimandato apposta) e "revisione grafica Condivisione Statistiche" (priorità alta, segnalata l'11/7).

### 1) Lucchetto partita — rimosso, non semplificato
Audit completo: il campo `isLocked` era usato in un unico punto — bloccava il pulsante "✏️ Modifica" nel dettaglio partita. Nessuna gestione di permessi/utenti reale collegata (chiunque poteva bloccare/sbloccare chiunque). Alby ha deciso, correttamente, che senza una funzione reale (es. permessi utente) non ha senso tenerlo — meglio rimuoverlo che spiegarlo con un tooltip. Rimossi: `toggleMatchLock`, `openEditIfUnlocked` (il bottone "Modifica" ora chiama `openEditMatch` direttamente), il bottone lucchetto dal template, i riferimenti nel return di `setup()`. Il campo `isLocked` può restare nei dati storici già salvati (innocuo, non più letto da nessuna parte) — nessuna migrazione necessaria.

### 2) Condivisione Statistiche — riscritta in stile "stadio"
Audit: le 9 card (Marcatori, Assist, Punti, Media Punti, Media Voto, Uomo Partita, Overall, Top Team, Autogol) condividevano un'unica funzione (`drawStatsCanvas`) con uno stile a sé — sfondo scuro semplice, font "Arial Black", nessuna filigrana. Alby ha chiesto esplicitamente di allinearle allo stile già usato per partite e giornale (stesso font, stesse dimensioni, stessi colori).

**Riscritta `drawStatsCanvas` per intero**, riprendendo dallo stesso `drawMatchResultFormationCanvas`:
- Sfondo "stadio" (riflettori radiali agli angoli, oscuramento centrale, striscia campo verde in basso) invece dello sfondo scuro piatto
- Font "Segoe UI" 900 invece di "Arial Black", con lo stesso helper `fitFontSize` per il titolo
- Logo isolato con sfondo scuro dietro (stesso trucco anti-lavaggio dai riflettori)
- Filigrana aggiunta (mancava del tutto) — stesso schema `drawWatermark` già usato per formazioni/partite, usando l'icona già associata a ogni tipo di classifica (⚽ Marcatori, 🅰️ Assist, 🏆 Punti, ecc.)
- Footer con pannello arrotondato e bordo lime, stesso stile del footer commento partita
- **Fix aggiuntivo**: Overall nel PNG condiviso mostrava ancora il decimale (`78.3 pts`) — ora `Math.round()`, coerente con la freccina espandibile introdotta in v1.691
- **Fix aggiuntivo**: `autogol` mancava dalla mappa nomi file in `shareStatsPNG` — aggiunto

### Verifica pre-consegna — test visivo dedicato al Canvas
Oltre alla verifica standard (sintassi + caricamento pagina in browser reale, vedi Regola d'Oro 24), per questa modifica **il codice della nuova `drawStatsCanvas` è stato eseguito isolatamente in Chrome headless con dati finti realistici** (6 giocatori di ruoli diversi, inclusi i casi limite già discussi con Alby — Evans, JJ Simy), generando tutte e 9 le varianti e ispezionando visivamente lo screenshot risultante prima di consegnare. Tutte e 9 generate senza errori, layout verificato a vista (filigrana visibile, medaglie podio, font coerente, Overall senza decimali).

### Verifica pre-consegna standard
`new Function()` su tutti gli script, bilanciamento `<template>`/`<div>`: invariato. Caricamento app completo in browser reale: zero errori.

---

## v1.693 — 2026-07-14 — Revisione formula Overall (Portiere + Centrocampista)

### Contesto
Dopo aver spiegato la formula Overall ad Alby con esempi teorici, sono seguiti diversi giri di verifica con dati reali (backup completo del gruppo, 28 giocatori, 24 partite) per capire se la formula fosse equa tra i ruoli.

### Scoperte dall'analisi dati reale
1. **Centrocampista e Attaccante condividevano la stessa formula**, quasi interamente basata sui gol — un centrocampista che segna quanto un attaccante veniva trattato correttamente, ma uno che non segna (anche con ottimi risultati di squadra) veniva schiacciato verso il minimo. Caso reale: Evans, 0 gol/assist ma 2.17 punti/partita di media (tra i più alti del gruppo), risultava a 51 — quasi il minimo assoluto.
2. **Portiere**: il risultato di squadra pesava troppo rispetto al voto personale. Caso reale: JJ Simy, voto medio 8.50 (il più alto di tutto il gruppo) ma squadra in difficoltà (0.56 punti/partita), risultava solo a 62.

### Iterazioni con Alby (rifiutati 2 tentativi prima di trovare la soluzione giusta)
- **Tentativo 1**: dare al Centrocampista una formula mista (voto + risultato squadra + gol), pesando meno i gol — RIFIUTATO, penalizzava troppo chi segnava (Alby, 21 gol: 77→67, −10).
- **Tentativo 2**: stessa idea ma con pesi più equilibrati — ANCORA RIFIUTATO: Alby ha fatto notare che qualsiasi calo per chi segna è comunque una penalizzazione ingiusta, il criterio dev'essere "chi segna non deve MAI perdere punti".
- **Tentativo 3 (accettato)**: formula gol(+assist) per il Centrocampista **identica, byte per byte, a quella dell'Attaccante** — chi segna prende esattamente lo stesso punteggio di prima, punto. Aggiunto poi un **bonus squadra puramente additivo**, che si attiva solo quando il contributo gol+assist è sotto una soglia (0.15 a partita) e si azzera automaticamente per chi la supera — quindi non riduce mai nulla a chi già si guadagna i punti sul campo.

### Il tema assist disattivati
Verificato nel backup: `trackAssist: false` per il gruppo di Alby (disattivato dal suo stesso account in passato). Alby ha fatto notare un punto importante: se gli assist sono disattivati, i centrocampisti sono strutturalmente "azzoppati" nel dimostrare un contributo che normalmente passerebbe anche dagli assist — la formula deve **compensare** questo handicap, non limitarsi a ignorare il dato mancante. Per questo il bonus squadra compensativo è particolarmente rilevante quando `trackAssist` è `false`: senza quel dato, più giocatori restano sotto la soglia di gol+assist e ricevono la compensazione.

### Fix implementato
- **Portiere**: `baseOvr` da `punti×55%+voto×30%+UomoPartita×15%` a `voto×50%+punti×35%+UomoPartita×15%`; `bonusRuolo` da `CS×50%+voto×30%+punti×20%` a `CS×50%+voto×35%+punti×15%`.
- **Centrocampista**: nuova formula propria, `baseOvr`/`bonusRuolo` identici a quelli dell'Attaccante ma usando `gol+assist` (invece di solo gol) quando `trackAssist` è attivo. Aggiunto un `extraBonus` additivo: `min(15, max(0,(puntiSquadra-55)×0.45)) × soppressione`, dove `soppressione = max(0, 1-(gol+assist)/partite / 0.15)` — tende a zero per chi già contribuisce a un ritmo normale.
- **Attaccante e Difensore**: formule invariate.

### Verifica pre-consegna (rafforzata dopo l'incidente v1.691/v1.692)
1. `new Function()` su tutti gli script di entrambi i file: ok
2. Bilanciamento `<template>`/`<div>`: invariato
3. **Caricamento in browser reale (Chrome headless via Puppeteer)** per entrambi i file, `pageerror` verificato vuoto, contenuto testuale renderizzato correttamente — vedi Regola d'Oro 24
4. **Esecuzione diretta della funzione `overallScoreBreakdown` REALE (quella appena scritta in Inspector) nel browser, sui dati veri del backup di Alby** — risultati confrontati e confermati identici ai numeri concordati in chat (Alby 77 invariato, Evans 51→65, Ale 72 invariato, Ruud 73 invariato, Peter 58 invariato, Salva 61 invariato)

### Nota di processo
Sessione esemplare di iterazione guidata dai dati: tre design diversi testati con numeri reali prima di arrivare a una versione che Alby ha confermato corretta, invece di implementare al primo tentativo "ragionevole" sulla carta. La regola "niente tentativi ripetuti senza evidenza" vale anche al contrario — qui i tentativi ripetuti erano legittimi perché ogni iterazione era guidata da un feedback concreto di Alby su dati reali, non da ipotesi.

---

## v1.692 — 2026-07-14 — 🔴 FIX CRITICO: l'app non si avviava (v1.691 rotta)

### Segnalazione di Alby
Console del browser: `Uncaught SyntaxError: missing } after property list`, con l'app completamente non funzionante (schermata bianca/non montata).

### Causa
Un errore di battitura mio, introdotto nella consegna della v1.691: nell'attributo `:title` del nuovo bottone freccina Overall, la stringa JS conteneva un doppio backslash invece di uno singolo per l'escape dell'apostrofo:
```
:title="'Vedi come si calcola l\\'OVR di ' + (p.soprannome||p.nome)">
```
In JS, `\\` è un backslash letterale escapato — l'apostrofo subito dopo NON risultava più escapato e chiudeva la stringa in anticipo, lasciando `OVR di '` come codice non valido. Vue compila i template (incluse le espressioni negli attributi come `:title`) in una funzione a runtime, nel browser — questo tipo di errore **non viene rilevato dal controllo di sintassi che faccio di solito** (`new Function()` sui soli tag `<script>`), perché il codice rotto vive dentro un attributo HTML del template, non dentro uno script. Da qui il fatto che sia sfuggito al controllo pre-consegna della v1.691 nonostante la verifica sintattica risultasse "OK".

### Fix
Riscritta la frase per evitare del tutto l'apostrofo problematico (uso di un apostrofo tipografico `’` invece di quello dritto `'`, che non necessita di escape).

### Verifica pre-consegna — cambiata la procedura
Oltre al controllo di sintassi sugli script, per QUESTA consegna il file è stato caricato in un vero browser (Chrome headless via Puppeteer, già presente nell'ambiente) e verificato che:
1. Nessun `pageerror` in console
2. Il contenuto testuale della pagina viene effettivamente renderizzato (non uno schermo bianco)

Questo avrebbe individuato il bug della v1.691 prima della consegna. **Aggiunta una nuova Regola d'Oro** (vedi `REGOLE-PROGETTO.md`) per rendere questo passaggio obbligatorio per ogni consegna che tocca il template (non solo gli script), non solo per le modifiche al PNG come era finora.

### Impatto per Alby — come recuperare un dispositivo bloccato sulla v1.691
Il meccanismo di aggiornamento automatico "critico" **non può funzionare** in questo caso, perché richiede che l'app si avvii per controllare gli aggiornamenti — e la v1.691 non si avvia proprio. La correzione arriva comunque a livello di Service Worker/browser, indipendente dal crash della app Vue: un semplice **ricaricamento della pagina** (o chiudere e riaprire l'app) dovrebbe bastare, perché il browser controlla `sw.js` ad ogni caricamento e, trovandolo cambiato, scarica da zero i file nuovi (incluso l'HTML corretto) prima ancora che la app Vue provi a partire. Se il semplice ricaricamento non bastasse, un refresh forzato (Ctrl+Shift+R su desktop) o "Forza Aggiornamento" dalle Impostazioni (se raggiungibile) risolve.

### Nota di processo
Bug serio e imbarazzante — un banale errore di battitura ha reso l'app inutilizzabile. La procedura di verifica pre-consegna è stata rafforzata di conseguenza (browser reale, non solo controllo sintattico sui soli script) per tutte le consegne future che toccano il template.

---

## v1.691 — 2026-07-13 — Filigrana Hero carosello + Overall espandibile (app + Inspector)

### Contesto — tre punti discussi e concordati con Alby prima di implementare
1. **Filigrana Hero carosello**: prima verifica sbagliata (avevo detto "tutte tranne stat"), Alby ha corretto — in realtà Infortunio, Trash Talk, Hall of Fame/Shame, Pronostico, Identikit AI, Fantasma e le card "stat" (es. Partite Totali) avevano già una filigrana propria. Riverificato uno per uno: **17 tipi ne erano davvero privi**. Alby ha chiesto che la filigrana derivi dall'emoji già presente nel testo della card quando c'è, altrimenti un fallback per categoria (tabella concordata in chat) — Benvenuto/Tutorial restano volutamente pulite.
2. **Overall — chiarito il fraintendimento**: non un pannello diviso per ruolo, ma ogni riga giocatore espandibile (freccina, non calcolatrice) per vedere la scomposizione DEL SINGOLO giocatore. Alby ha segnalato il rischio di conflitto con il click-riga esistente (apre il profilo) — la freccina usa `@click.stop` per non propagare.
3. **Stessa scomposizione anche in Inspector**, nella schermata Giocatori (non Statistiche/Audit).

### Filigrana — implementazione
Un solo punto nel template (subito dopo lo sfondo condiviso da tutte le card), gated su tutti i tipi TRANNE quelli che già ce l'hanno propria o restano puliti. Nuova funzione `heroWatermarkEmoji(s)`: usa `s.badge` o `s.emoji` se presenti, altrimenti estrae l'emoji-prefisso dal `label` (molte card tipo Record/Forma/Anniversario/Bilancia/H2H/Podio3 hanno già l'emoji scritta all'inizio del testo, es. "🏆 RECORD PERSONALE"), altrimenti fallback fisso per tipo concordato con Alby.

### Overall — implementazione
`overallScore()` refactorizzata: ora chiama internamente una nuova `overallScoreBreakdown()` che fa lo stesso identico calcolo ma restituisce anche i singoli pezzi (base pesata 70%, bonus ruolo pesato 30%, costanza, malus autogol/rigori) — un'unica fonte di verità, il totale mostrato e la sua scomposizione non possono mai disallinearsi. Riga Overall ora è un `<template v-for>` con due elementi: la riga normale (invariata, click apre il profilo) + un pannello di scomposizione condizionale sotto, aperto da una freccina `▾` con `@click.stop` dedicato.

**Inspector**: stessa formula riportata di peso in JS vanilla (`overallScoreBreakdown` duplicata, i due file non condividono codice — se la formula cambia nell'app va aggiornata anche qui a mano, annotato nel commento). Scoperto un piccolo bug preesistente nel farlo: `ovr_color(p.ovr||0)` veniva calcolato ma il risultato non era mai usato nell'HTML — l'OVR non compariva affatto prima in Inspector. Ora calcolato fresco (mai un campo salvato, l'app non lo persiste su Firebase) e mostrato con lo stesso meccanismo di espansione a tocco.

### Verifica pre-consegna
`new Function` su tutti gli script di entrambi i file, bilanciamento `<template>`/`<div>` in amici-fc.html (82/83 template — +1 dal nuovo `<template v-for>`, coerente; 1706/1706 div). Nessuna funzione di sync toccata.

---

## v1.690 — 2026-07-13 — Statistiche: 3 tab rese cliccabili

### Contesto
Audit richiesto da Alby dopo il capitolo ID/UID: Media Gol/Partita, Classifica Autogol e Top Team non avevano il collegamento al profilo giocatore già presente in Overall, Classifica Punti, Marcatori, Uomo Partita, Media Punti, Assist e Media Voto.

### Fix
Aggiunto lo stesso `@click="openPlayerDetail(...)"` già usato altrove alle tre righe mancanti. Confermato fuori scope: H2H (usa menu a tendina, UX diversa) e Re/Bidone del mese (il click esiste già ma per un altro scopo, espandere il dettaglio mensile — richiederebbe una scelta di design separata, non un fix diretto).

### Verifica pre-consegna
`new Function`, bilanciamento `<template>`/`<div>`: invariato rispetto alla baseline.

---

## v1.689 — 2026-07-11 — Fix CRITICO offline + bonifica completa mismatch ID/UID

### Segnalazioni di Alby
1. "Ancora questi problemi di ID/UID — non doveva essere già risolto? Ce ne sono altri?"
2. "Oggi ero in una zona senza internet e l'app non partiva! Doveva funzionare offline."

### 1) Offline — causa e fix

**Causa**: il meccanismo di aggiornamento "critico" (attivato per la prima volta questa settimana, v1.684, per la crisi Hall of Fame) non controllava la connessione prima di agire. Sequenza esatta ricostruita: app aperta rileva un aggiornamento critico → va in background → scatta `doUpdate()` automaticamente, SENZA verificare `navigator.onLine` → la funzione cancella TUTTI i service worker e TUTTE le cache, poi ricarica la pagina dopo 800ms aspettandosi di scaricare tutto da zero da internet. Se il dispositivo era offline in quel momento (come nel caso di Alby), il ricaricamento non aveva più nulla — né cache né rete — da cui servire l'app: schermata rotta finché non si tornava online.

**Fix**: `doUpdate()` ora controlla `navigator.onLine` PRIMA di iniziare (se offline, si ferma subito e riprova più avanti) e di NUOVO subito prima del reload (nel caso la connessione cada durante la pulizia di cache/service worker). Stesso controllo aggiunto anche al punto che lo richiama automaticamente al passaggio in background, come ulteriore livello di sicurezza.

**Nota importante per Alby**: questo fix protegge tutti i dispositivi **una volta che avranno ricevuto questa versione mentre erano online almeno una volta**. Un dispositivo ancora fermo su una versione precedente a questa, se va offline esattamente nel momento in cui riceve un aggiornamento critico, potrebbe incontrare ancora il vecchio problema un'ultima volta — non è possibile correggere codice già in esecuzione sul dispositivo senza che prima scarichi la versione corretta. Da qui in avanti, però, il problema è risolto in modo permanente.

### 2) Altri mismatch ID/UID — trovati e risolti

Confermato ad Alby: il sistema uid non è "rotto" — i dati nuovi lo usano sempre correttamente. Il problema è che le partite vecchie, salvate PRIMA che alcuni giocatori migrassero al sistema uid, mantengono per sempre l'id con cui furono scritte (Firebase non riscrive lo storico da solo). Ogni funzione che rilegge quei dati deve gestire entrambi gli schemi — cosa fatta ad-hoc nel tempo, non con un'unica soluzione centrale (da qui il fatto che emergano ancora casi non coperti).

Ricerca sistematica nel codice di tutti i confronti diretti `s.playerId === ...` senza il doppio controllo uid/id legacy. Trovati e corretti 3 punti aggiuntivi (oltre al PNG già risolto in v1.688):
- **Card statistiche "hero"** (`_heroRawData`: streak vittorie, forma ultime 3 partite, media ultime 3, digiuno gol) — 7 occorrenze corrette
- **Controllo di sicurezza prima di eliminare un giocatore** (`deletePlayer`) — il più delicato: un giocatore con partite vecchie a id legacy poteva risultare erroneamente "senza partite giocate" e diventare eliminabile per errore
- **Esportazione Excel** — qui il bug andava nella direzione OPPOSTA: cercava solo per l'id legacy (mai per l'uid), quindi falliva per la MAGGIOR PARTE dei giocatori (quelli già sul sistema nuovo), non solo per i pochi con id legacy

Verificato e confermato SENZA problemi: il dettaglio partita in-app (`getStatForMatch`), che infatti mostrava sempre i dati corretti per Evans.

### Monitoraggio in Inspector (richiesta di Alby)
- **Vista Partite**: badge "⚠️ id legacy" accanto a ogni giocatore il cui id in quella specifica partita non è un uid — visibile a colpo d'occhio, nessuna necessità di controllare manualmente
- **Audit ID**: nuovo conteggio dedicato — quanti giocatori DISTINTI (non quante partite) hanno almeno un id legacy residuo in qualche partita, con nomi. Prima si potevano solo contare le righe di errore per partita, ora c'è un numero diretto alla domanda "quanti giocatori sono coinvolti?"

### Verifica pre-consegna
`new Function` su tutti gli script di `amici-fc.html` e `firebase-inspector-v5.html`, bilanciamento `<template>`/`<div>`: invariato rispetto alla baseline. Nessuna funzione di sync toccata.

### Nota di processo
La domanda di Alby ("ce ne sono altri?") ha portato a una ricerca sistematica invece di limitarsi al singolo bug segnalato — approccio preventivo piuttosto che reattivo, per chiudere davvero questa classe di bug invece di risolverla un caso alla volta man mano che viene segnalata.

---

## v1.688 — 2026-07-10 — Fix CRITICO: voto mancante nel PNG — causa reale trovata

### Segnalazione di Alby
Anche dopo aver rigenerato manualmente la partita ("Modifica Partita" → salva → "Condividi"), il PNG continuava a non mostrare il voto di Evans.

### Scoperta durante l'audit
Il bottone "Condividi" nello Storico (riga ~4058 del template) chiama `regenerateNewspaper(m)` **direttamente**, non `shareHistoryMatchPNG` — quindi rigenera già sempre da zero, a ogni click. Il fix di v1.686 (invalidazione cache PNG) non era la causa di questo problema specifico: era già bypassato dal flusso reale usato da Alby.

### Causa reale (confermata dal log diagnostico v1.687)
```
Evans pid=2155 uid=6ed21932-16a7-4f69-83c0-d8f70df7b450 voto=undefined
```
Nella rosa (`squadraB`) di questa partita, Evans è ancora salvato con il suo **vecchio ID numerico legacy** (`2155`) invece del suo `uid` attuale — probabilmente una partita giocata prima della migrazione del suo profilo al sistema uid. Le sue statistiche (`statisticheGiocatori`) usano correttamente lo stesso id (2155), quindi il voto arriva integro fino a `md.statisticheGiocatori`. Ma nel punto in cui il disegno cerca le statistiche del giocatore da mostrare, il codice cercava per `p.uid` (l'uid **corrente** del profilo di Evans) invece che per l'id **effettivamente usato in questa partita** — un mismatch tra schema id vecchio e nuovo. Stesso tipo di bug già noto e documentato nel progetto (Regola d'Oro 3: "il confronto era p.id===s.playerId"), qui presente in un punto non ancora coperto.

### Fix
La ricerca delle statistiche giocatore in `drawPlayerGrid` ora cerca PRIMA per `pid` (lo stesso id con cui è stato costruito `md.statisticheGiocatori`, sempre corretto per costruzione — stessa fonte), poi in fallback per `p.uid||p.id`. Stessa protezione applicata anche al riconoscimento MVP nello stesso ciclo, per prevenzione (stesso tipo di mismatch, non ancora segnalato ma potenzialmente presente).

### Rimossa la diagnostica temporanea
I log `[diag PNG]` introdotti in v1.687 nei 3 checkpoint (fonte partita, playerStats, md finale) sono stati rimossi — hanno fatto il loro lavoro, causa isolata con certezza dal primo log fornito da Alby.

### Verifica pre-consegna
`new Function` su tutti gli script, bilanciamento `<template>`/`<div>`: invariato rispetto alla baseline. Nessuna funzione di sync toccata.

### Nota di processo
Terzo tentativo su questo bug (v1.686 invalidazione cache, poi diagnostica v1.687, poi fix reale v1.688) — i primi due erano ipotesi ragionevoli ma sbagliate/incomplete, corrette solo grazie ai log diagnostici che hanno mostrato il dato reale invece di continuare a ipotizzare. Esempio diretto della regola "niente tentativi ripetuti senza evidenza": il terzo tentativo è stato quello giusto perché basato su un log concreto, non su un'altra ipotesi.

---

## v1.687 — 2026-07-10 — Diagnostica temporanea per il voto ancora mancante (nessun fix)

### Contesto
Dopo il fix v1.686 (invalidazione cache PNG su correzione partita), Alby ha confermato: anche dopo aver corretto e ricondiviso la partita, il voto di Evans continuava a mancare nel PNG. Prima di tentare un quarto fix alla cieca, aggiunta strumentazione diagnostica in 3 punti della catena dati (fonte partita salvata → `playerStats.value` dopo il popolamento → `md.statisticheGiocatori` appena prima del disegno), per vedere dove esattamente il voto si perdeva.

### Verifica pre-consegna
`new Function` su tutti gli script: ok. Nessun cambio di comportamento, solo log aggiuntivi.

---

## v1.686 — 2026-07-10 — Fix CRITICO: PNG condivisibile congelato dopo una correzione partita

### Segnalazione di Alby
Confermato via Inspector (con lo screenshot dei dettagli partita, voto compreso): Evans ha davvero `voto: 5.5` salvato correttamente nel record della partita del 9/7. Il PNG condiviso, però, mostrava il voto mancante — significava che il problema non era nei dati, ma nella generazione/gestione del PNG.

### Causa reale
`shareHistoryMatchPNG(m)` (il pulsante "Condividi" su una partita già salvata, in Storico) usa SEMPRE l'immagine già salvata in `m.pngRisultato` se presente — non la rigenera mai dai dati correnti. Quell'immagine viene scattata UNA VOLTA SOLA, al primo salvataggio della partita (dentro `saveMatch`). Quando una partita viene corretta con "Modifica Partita" (`saveEditMatch`), il codice aggiorna tutti i dati (risultato, statistiche, punti — vedi fix v1.681/v1.682) ma **non tocca affatto** `pngRisultato`/`pngPagelle`/`pngFormazione` — quell'immagine resta congelata alla versione PRECEDENTE alla correzione. La partita del 9/7 è stata corretta alle 23:29 (stessa correzione già identificata come causa del bug TrashTalk in v1.681) — il PNG condiviso era quindi lo scatto di PRIMA della correzione, quando probabilmente il voto di Evans non era ancora stato inserito o la situazione era diversa.

Stesso identico principio dei bug precedenti di questa settimana (TrashTalk, Hall of Fame): un dato "fotografato" una volta e mai più aggiornato quando la fonte cambia.

### Fix
Due parti:
1. `saveEditMatch` ora invalida (`null`) i tre campi PNG salvati (`pngRisultato`, `pngPagelle`, `pngFormazione`) ad ogni correzione partita — non restano più a raccontare una versione superata.
2. `shareHistoryMatchPNG`, quando trova il PNG assente (sia perché mai generato sia perché appena invalidato da una correzione), non si limita più a un avviso ("Nessun PNG salvato") ma **rigenera automaticamente al volo** chiamando `regenerateNewspaper(m)` — stesso pattern già usato per la generazione bulk nello ZIP giornale.

### Verifica pre-consegna
`new Function` su tutti gli script, bilanciamento `<template>`/`<div>`: invariato rispetto alla baseline. Nessuna funzione di sync toccata.

### Nota di processo
Causa trovata SOLO dopo che Alby ha confermato via Inspector che il dato sorgente (voto) era corretto — a quel punto il problema era per forza nella generazione/gestione del PNG, non nei dati, ed è stato mirato l'audit di conseguenza invece di continuare a sospettare la generazione Canvas in astratto.

---

## Fix Inspector aggiuntivi (stessa sessione)

### Email offuscate nel Log Attività
Segnalazione di Alby: le email nel Log Attività erano in chiaro, leggibili da chiunque avesse accesso a Inspector. Aggiunta la stessa funzione di offuscamento già usata nell'app principale (`obfuscateEmail`, es. `al***@gmail.com`), portata anche in Inspector.

### Chiarimento su spazio occupato e persistenza del Log Attività
Il Log Attività **non è un log a parte** salvato da qualche parte: ogni voce viene ricostruita al volo dai campi `lastModifiedBy`/`lastModifiedAt` già presenti su ogni partita esistente. Nessuno spazio extra su Firebase oltre a quei due campi (già esistenti per altri scopi), nessuna scadenza — una voce sparisce solo se la partita corrispondente viene eliminata o archiviata. Aggiunta una nota esplicativa diretta nella pagina, cosi non serve chiederlo di nuovo.

---

## v1.685 — 2026-07-10 — Batch urgente: UI/UX (Overall, novità, rinomina, pulsantiera, separatore)

### Contesto
Alby ha chiesto 7 interventi urgenti in un'unica sessione. Riepilogo di questa release (gli altri 2 punti — voto mancante nel PNG e Log Attività — sono stati indagati/corretti lato Inspector, vedi sotto).

### Overall senza decimali
`statsLeader`'s config per il tab 'overall': `val:p=>(p._score||0).toFixed(1)` → `val:p=>Math.round(p._score||0)`. Il punteggio Overall è naturalmente un numero decimale (formula pesata su più statistiche) — ora arrotondato a intero nel banner hero, come richiesto.

### Elenco Novità ridotto a 5
`v-for="(entry,i) in changelogEntries"` → `v-for="(entry,i) in changelogEntries.slice(0,5)"`. L'array resta comunque completo internamente (storico), solo la visualizzazione è limitata. Era già stato ridotto da tutte le versioni a 15 in una sessione precedente; ora ulteriormente a 5.

### Rinomina "Storico" → "Partite"
Verificate tutte le occorrenze prima di rinominare (come da nota nel TODO): pulsantiera home (`setHomeSeg(2)`), tab nella barra di navigazione in basso (entrambi puntano alla stessa vista `currentView==='history'`), e titolo della pagina stessa ("📅 Storico Partite" → "📅 Partite"). Non toccati: il tab "Storico" nella scheda giocatore (cronologia partite del singolo giocatore — contesto diverso) e "Storico Hall of Fame" (nome interno della sezione HoF in Statistiche, non visibile come label diretta).

### Pulsantiera home più visibile
Scelta da Alby tra due mockup proposti: **chip colorata piena** (Opzione A). Ogni pulsante ora ha uno sfondo colorato tenue (tinta del proprio colore — blu per Stats, verde per Giocatori, ambra per Partite) invece di solo testo colorato su sfondo trasparente. Icone ingrandite (20px, prima 14px), disposizione verticale icona-sopra-testo-sotto per maggior peso visivo. Nota emersa durante l'audit: esisteva già una variabile `homeSegHL` per un indicatore di stato attivo "a scorrimento", ma non era mai stata effettivamente usata nel template — il controllo non aveva MAI mostrato quale tab fosse selezionato. Il nuovo design non necessita di quell'indicatore (ogni bottone ha già il proprio colore pieno).

### Separatore colorato tra blocchi formazione
Scelta da Alby dopo mockup: divisorio + variante colorata. Implementato come bordo sinistro colorato (4px, a rotazione su una palette di 5 colori) più badge numerato cerchiato sulla stessa palette, su ogni `.formation-card`. Rende immediato vedere dove finisce una formazione e comincia la successiva, anche solo scorrendo rapidamente.

### Verifica pre-consegna
`new Function` su tutti gli script, bilanciamento `<template>` (81/82, invariato) e `<div>` (1701/1701, +1 rispetto alla baseline per il nuovo wrapper del badge numerato, bilanciato). Diff mirato alle sole sezioni toccate.

---

## Fix Inspector (stessa sessione, nessun bump versione app)

### Voto mancante nei dettagli Partite
Segnalazione di Alby (screenshot Evans senza voto nel PNG condivisibile): aggiunto il voto di ogni giocatore direttamente nella lista squadre di ogni card partita in Inspector (`renderMatches`), per poter verificare a vista se il dato manca già a monte (sul record Firebase) o solo nel PNG. Tre stati possibili mostrati: voto presente (verde), voto assente/null (rosso "assente"), nessuna riga statistiche trovata per il giocatore (rosso "no stats"). Diagnostica, non ancora un fix — in attesa del riscontro di Alby su cosa mostra per Evans.

### Log Attività fermo al 31/05/2026 — bug reale trovato e corretto
Alby ha segnalato (con screenshot) che il "Log Attività" in Inspector risultava fermo al 31/05/2026 nonostante ci fossero partite più recenti. Causa: l'ordinamento cronologico confrontava le date **come stringhe semplici**, ma il campo usato non è sempre nello stesso formato — le voci "Modificata partita" usano `lastModifiedAt` in formato **DD/MM/YYYY, HH:mm:ss** (locale it-IT), mentre le voci "Partita" usano `m.data` in formato **YYYY-MM-DD** (ISO). Confrontando le due stringhe direttamente, "31/05/2026" risultava sempre "maggiore" di "2026-07-09" (il carattere '3' viene dopo '2' nell'ordinamento alfabetico) — quindi le 3 voci di modifica finivano SEMPRE in cima alla lista, indipendentemente da quando erano avvenute davvero, seppellendo sotto di esse tutte le voci più recenti.

**Fix**: aggiunta una funzione `_sortKey()` che normalizza entrambi i formati in uno schema comune (YYYY-MM-DD) prima del confronto, cosi l'ordinamento cronologico è finalmente corretto indipendentemente dal formato originale della singola voce.

### Verifica pre-consegna Inspector
`new Function` su tutto lo script: ok.

---

## v1.684 — 2026-07-10 — Fix CRITICO Hall of Fame: sync cancellava di nuovo l'uid dopo la migrazione

### Segnalazione di Alby
Dopo il fix v1.683 (cache locale sempre confrontata con Firebase), Alby continuava a non vedere le foto di Giugno. Ho aggiunto foto+uid diagnostici in Inspector (stessa versione) e Alby ha confermato: **"?" (uid assente)** — nonostante il log della migrazione (sessione precedente) avesse confermato "aggiunti... fame.uid, shame.uid".

### Causa reale
`syncToCloud()` — anche dopo il fix v1.681 (merge invece di overwrite totale) — scriveva SEMPRE `aiCardsHallOfFame.value` (il mese corrente tenuto in memoria sul dispositivo) dentro la chiave del mese su Firebase, senza MAI verificare se la versione già presente su Firebase per quello stesso mese fosse più recente. La cache in memoria di Alby conteneva ancora la versione di Giugno DA PRIMA della migrazione (senza uid) — quindi ad ogni sync successivo alla migrazione, quella versione vecchia veniva riscritta sopra quella appena corretta, cancellando di nuovo l'uid. Un ciclo che si ripete ad ogni sync finché la cache locale non viene rinfrescata correttamente (v1.683 doveva risolvere proprio questo, ma il problema si presenta anche PRIMA che quel refresh abbia il tempo di avvenire, dato che syncToCloud gira più spesso).

### Fix
Il blocco HoF in `syncToCloud` ora confronta `generatedAt` tra la versione locale e quella già presente su Firebase per lo STESSO mese, prima di scrivere: se Firebase ha già una versione con `generatedAt` pari o più recente (es. appena toccata da una migrazione esterna via Inspector), la cloud vince e non viene sovrascritta. La versione locale vince solo se genuinamente più recente (rigenerazione vera). Stesso principio dei fix precedenti di questa settimana: mai fidarsi ciecamente della cache locale quando un dato esterno può essere cambiato fuori dal normale flusso dell'app.

### Prossimo passo per Alby
Rilanciare "🚀 Esegui Migrazione" un'altra volta per re-inserire l'uid su Giugno — stavolta dovrebbe restare stabile, perché il sync non lo cancellerà più.

### Verifica pre-consegna
`new Function` su tutti gli script, bilanciamento `<template>`/`<div>`: invariato rispetto alla baseline. Nessuna altra funzione di sync toccata.

### Nota di processo
Bug trovato grazie al diagnostico foto+uid aggiunto in Inspector su richiesta di Alby — esattamente lo strumento giusto per non dover ipotizzare alla cieca una terza volta.

---

## v1.683 — 2026-07-10 — Fix Hall of Fame: cache locale non si aggiornava dopo una migrazione esterna

### Segnalazione di Alby
Dopo la migrazione AI Metadata e il retrofit di `uid` su Giugno (v1.682), l'app continuava a mostrare Re/Bidone del mese di Giugno senza foto.

### Causa
`_loadHallOfFame()` aveva uno "skip cieco": se il flag locale `hof` era ancora valido (TTL 30 giorni) E c'era già qualcosa in cache locale, la funzione usciva subito senza nemmeno controllare Firebase — il confronto tra `generatedAt` locale e remoto (già presente e corretto più sotto nella stessa funzione) non veniva mai raggiunto. La cache locale di Alby risaliva a PRIMA della migrazione (senza `uid`), quindi restava bloccata su quei dati vecchi fino alla scadenza naturale del flag, ignorando che la migrazione aveva aggiornato `generatedAt` su Firebase proprio per segnalare un cambiamento.

Stesso identico principio dei bug TrashTalk risolti in precedenza questa settimana: un flag pensato per evitare lavoro ripetuto (rigenerare/richiamare l'AI) viene usato anche per saltare un controllo economico che invece dovrebbe girare sempre.

### Fix
Rimosso lo skip cieco. Ora `_loadHallOfFame()` fa sempre una lettura leggera su Firebase e confronta `generatedAt` con quello in cache locale, aggiornando se necessario — indipendentemente dal flag. Il flag resta comunque aggiornato per compatibilità con altri usi, ma non blocca più il confronto.

### Verifica pre-consegna
`new Function` su tutti gli script, bilanciamento `<template>`/`<div>`: invariato rispetto alla baseline. Nessuna funzione di sync toccata.

---

## v1.682 — 2026-07-10 — Fix definitivo Punti (autocorrezione retroattiva)

### Contesto
Dopo il fix v1.681 (ricalcolo punti su "Modifica Partita"), Alby ha rilanciato "Ricalcola Statistiche" per correggere il totale già sbagliato di un giocatore — ma il totale non cambiava. Causa: `_aggregateMatchStats` (usata da `recomputeStats`) si fidava del valore `punti` già salvato su ogni partita, ricalcolandolo da zero SOLO se `null`/`undefined` — quindi risommava lo stesso valore vecchio e sbagliato.

### Confermato con Alby prima del fix
Il campo "Punti" editabile a mano in "Modifica Partita" **non è mai usato per override manuali** — è sempre 3 vittoria / 1 pareggio / 0 sconfitta, nessuna eccezione (forfeit, penalità, ecc.).

### Fix
`_aggregateMatchStats` ora deriva SEMPRE i punti dal risultato e dalle squadre di ogni partita, ignorando qualsiasi valore già salvato. Questo rende "Ricalcola Statistiche" un'operazione realmente autoritativa — corregge in automatico anche eventuali drift storici (come quello di Diego), non solo le correzioni fatte da ora in poi tramite "Modifica Partita" (fix v1.681, che resta comunque utile per tenere sincronizzato il dato salvato su ogni singola partita).

### Verifica pre-consegna
`new Function` su tutti gli script, bilanciamento `<template>`/`<div>`: ok, invariato rispetto alla baseline.

---

### Addendum — esito del test con Alby (stesso giorno)
- **Migrazione AI Metadata**: ha spostato correttamente il formato legacy di Giugno sotto la chiave `"2026-06"`, ma il retrofit di `uid`/`gruppo`/`stagione` sulla stessa chiave NON è scattato nello stesso passaggio — il ciclo di retrofit lavora su uno snapshot letto PRIMA dello spostamento, quindi non vede ancora la chiave appena creata. **Fix in `firebase-inspector-v5.html`**: dopo lo spostamento, lo snapshot in memoria viene ora sincronizzato con la scrittura appena fatta, cosi il retrofit la vede subito nello stesso giro. Servirà comunque rilanciare la migrazione una volta per completare Giugno (il primo giro, con lo strumento vecchio, non l'aveva presa).
- **Ripristino Maggio 2026**: eseguito con successo.
- **Punti**: Alby ha rilanciato "Ricalcola Statistiche" ma il totale resta sbagliato. Causa: `recomputeStats`/`_aggregateMatchStats` si fidano del valore `punti` già salvato per ogni partita (lo ricalcolano da zero SOLO se `null`/`undefined`) — quindi risommano lo stesso valore sbagliato già presente sulla partita incriminata. Il fix di questa versione (ricalcolo su "Modifica Partita") previene il problema per le correzioni FUTURE, ma non corregge da solo un valore già sbagliato salvato in passato. Serve capire se il campo "Punti" editabile a mano nella schermata Modifica Partita è mai usato intenzionalmente per scostarsi da 3/1/0 (es. forfeit, penalità) prima di decidere se il ricalcolo debba sempre fidarsi del risultato/squadre o rispettare un override manuale — chiesto ad Alby, in attesa di risposta.
- **TrashTalk della partita del 9/7**: il codice ora previene il problema per le correzioni future, ma il TrashTalk GIA' generato con i dati vecchi (5-5) resta tale finché non viene rigenerato manualmente — serve "🗑️ Azzera e Rigenera" per quella specifica card, un fix di codice non lo corregge retroattivamente da solo.

---

## v1.681 — 2026-07-10 — 🔴 Sessione multi-fix: Hall of Fame, TrashTalk su modifica, punti, ordine sync

### Segnalazioni di Alby (in ordine di indagine)
1. Hall of Fame di Maggio sparita sia da app che da Inspector, resta solo Giugno con avviso "Formato non standard"
2. Statistiche → Punti: totale di un giocatore (42) non corrisponde alla somma reale del suo storico W/D/L (44)
3. TrashTalk generato, ma sempre identico a quello della partita precedente (stesso testo parola per parola)
4. Foto mancanti nelle card Migliore/Peggiore del mese (statistiche)

### 1) Hall of Fame — causa e fix
**Causa**: `syncToCloud()` scriveva `cloudAiCards.hallOfFame[gKey] = aiCardsHallOfFame.value` — un overwrite diretto dell'intero nodo del gruppo con il SOLO mese in memoria (la ref locale non è mai una struttura multi-mese). Ogni sync cancellava così tutti i mesi precedenti già su Firebase. Stesso identico bug — mai risolto qui — per cui il TrashTalk aveva già un fix (merge) da tempo.

**Conferma nel backup del 1° luglio fornito da Alby**: il nodo del gruppo conteneva sia una chiave nidificata `"2026-06"` (formato corretto) sia campi piatti diretti sul gruppo (`fame/shame/mese`) con dati di **Maggio** — la fotografia esatta del bug in corso: Maggio era già stato "spiazzato" in posizione piatta, e un secondo overwrite lo ha poi sostituito con Giugno.

**Fix**: `syncToCloud` ora fa il merge esattamente come già faceva per il TrashTalk — legge quello che c'è già, aggiorna solo la chiave del mese corrente, preserva tutto il resto (incluso il caso limite di un mese legacy piatto trovato già presente: viene spostato sotto la sua chiave prima di scrivere il mese nuovo, invece di perderlo).

**Recupero Aprile**: dati AI-generati non presenti nel backup (persi prima del 1° luglio) — le partite però ci sono ancora, rigenerabile da zero su richiesta. Alby ha deciso di lasciare perdere Aprile.

**Recupero Maggio**: dati trovati nel backup e recuperabili testualmente. Aggiunto un tool dedicato one-off in `firebase-inspector-v5.html` (pagina "Migrazione AI Metadata", nuova card "Ripristino Hall of Fame Maggio 2026") che scrive SOLO la chiave `2026-05` via PATCH, con controllo di sicurezza che si ferma se la chiave esiste già. Contenuto arricchito con `uid` (Ste, Alby — trovati nel backup, abbinamento univoco), `gruppo` e `stagione`, stesso standard della migrazione esistente.

**Nota su Giugno**: la mancanza di `uid` su Giugno (causa delle foto mancanti, vedi punto 4) non è un bug del codice attuale — quel record fu generato da una versione del codice precedente all'introduzione del campo `uid` (Regola d'Oro 23) e non è mai stato rigenerato da allora. La funzione "Migrazione AI Metadata" già esistente in Inspector lo corregge in automatico (retrofit di uid/gruppo/stagione su tutte le chiavi-mese già nidificate) — Alby può lanciarla quando vuole, indipendentemente da questa release.

### 2) Punti — causa e fix
**Causa**: `saveEditMatch` (funzione dietro "Modifica Partita") salvava `statisticheGiocatori` così come modificato dall'utente, ma **senza ricalcolare il campo `punti`** di ciascun giocatore in base al risultato/squadre eventualmente corretti. Il successivo `recomputeStats()` si fida del `punti` già presente per ogni partita (lo ricalcola da zero solo se `undefined`/`null`), quindi propagava il valore VECCHIO (pre-correzione) nel totale. Confermato da Alby: la partita del 9/7 è stata effettivamente corretta dopo il primo salvataggio.

**Fix**: `saveEditMatch` ora ricalcola `punti` (3 vittoria / 1 pareggio / 0 sconfitta) per ogni giocatore in base al risultato e alle squadre ATTUALI (post-modifica), con la stessa identica formula usata da `saveMatch` al primo inserimento.

### 3) TrashTalk identico tra due partite — causa e fix
**Causa**: la stessa correzione della partita del 9/7 (risultato cambiato da 5-5 a 5-4, confermato da Alby) non invalidava il TrashTalk già generato per quella data — il quale restava quindi basato sui dati SBAGLIATI (pre-correzione), risultando testualmente identico al TrashTalk della partita precedente perché generato sulle stesse identiche statistiche (5-5, stessi marcatori). Il controllo automatico di rigenerazione (v1.678/v1.679) funzionava correttamente per il proprio scopo — trova "esiste già" ed è vero, semplicemente non sapeva che il contenuto esistente era ormai disallineato dalla partita corretta.

**Fix**: `saveEditMatch` ora invalida anche il TrashTalk della data della partita modificata — cancella (PATCH a `null`, mai l'intero nodo) la chiave specifica su Firebase, pulisce flag e cache locali — cosi il prossimo controllo lo rigenera con i dati corretti.

### 4) Foto mancanti Migliore/Peggiore del mese
Stessa causa del punto 1 (Giugno senza `uid`, generato da codice precedente alla Regola d'Oro 23) — risolvibile con la Migrazione AI Metadata già esistente in Inspector, nessun fix di codice necessario.

### Fix aggiuntivi in questa release (già in coda da sessioni precedenti)
- **Ordine in `forceRecomputeStats`** (bottone "Ricalcola Statistiche" in Zona Pericolo): invertito da "sync poi ricalcola" a "ricalcola poi sync" — prima pubblicava su Firebase i dati vecchi/errati ancora prima di correggerli, quindi la correzione restava solo sul dispositivo che premeva il bottone. Confermato con Alby: il bottone esistente resta l'unico necessario (nessuna nuova funzione), basta invertire l'ordine e premerlo una sola volta su un dispositivo aggiornato.
- **Firma mancante in `_forceGenerateTrashTalk`** ("Azzera e Rigenera"): non gestiva affatto la firma (prompt/JSON schema non la richiedevano, `ttData` salvato non aveva il campo). Ora allineata a `_generateTrashTalk` — pool nomi commentatori estratto in una costante condivisa (`_ttFirmePool`) per non duplicarlo tra le due funzioni.
- **Rimossi i log diagnostici temporanei** `[diag TT]` introdotti in v1.680 per isolare il bug TrashTalk — non più necessari, causa isolata e risolta.

### Verifica pre-consegna
- `new Function` su tutti gli script di `amici-fc.html` (6/6) e di `firebase-inspector-v5.html` (1/1): ok
- Bilanciamento `<template>`/`<div>` in entrambi i file: invariato rispetto alla baseline precedente (mismatch preesistenti, non introdotti da queste modifiche)
- Diff riga per riga: modifiche isolate alle funzioni interessate (`syncToCloud`, `saveEditMatch`, `forceRecomputeStats`, `_forceGenerateTrashTalk`/`_generateTrashTalk`, `_initAiCards`), nessuna funzione di sync/lettura toccata oltre a quanto descritto
- Nessuna funzione di sync (`syncFromCloud`, `loadGroupData`) alterata

### Nota di processo
Tutti e quattro i bug di questa sessione sono stati trovati tramite audit di sola lettura del codice e/o dei log/backup forniti da Alby, mai per tentativi — inclusa la ricostruzione cronologica precisa dal log per il punto 3 (partita corretta alle 23:29 dopo la generazione del TrashTalk alle 22:51), confermata da Alby prima di scrivere qualsiasi fix.

---

## v1.680 — 2026-07-07 — 🔍 Diagnostica temporanea per il bug TrashTalk (nessun fix)

### Contesto
Dopo il fix v1.679 (controllo TT spostato anche prima del guard 30s), Alby ha rifornito il log: il controllo indipendente ora è strutturalmente raggiungibile in ogni esecuzione, ma **non produce alcuna traccia** — né il messaggio di generazione né un errore. Verificato che `settings.value.apiKey` viene popolato correttamente in `onMounted()` prima del caricamento gruppo/partite, quindi non è la spiegazione ovvia.

### Decisione
Anziché ipotizzare e modificare di nuovo alla cieca (violerebbe la regola "niente tentativi ripetuti: la soluzione dev'essere corretta e completa al primo colpo, se incerto discutere prima"), aggiunta **solo strumentazione diagnostica**, nessun cambio di comportamento:
- log dello stato di `apiKey`/`groupMatches` appena entra nel controllo
- log della partita più recente trovata in locale, del path Firebase interrogato e se il token è presente
- log del risultato della lettura Firebase (TT già presente o no)
- log esplicito se non viene trovata nessuna partita locale
- log esplicito del messaggio di errore se scatta un'eccezione (prima veniva ingoiata silenziosamente)

Al prossimo test da Alby, il log dirà con certezza quale dei rami silenziosi viene preso, permettendo un fix mirato e definitivo alla prossima versione.

### Verifica pre-consegna
`new Function` su tutti gli script, bilanciamento `<template>`/`<div>`: ok. Nessuna funzione di sync toccata.

### Addendum — esito del test con il log diagnostico (stesso giorno)
Il log `[diag TT]` ha mostrato che il meccanismo **funziona correttamente**: per la partita del 2/7 il controllo trova un TrashTalk già esistente su Firebase per quella data esatta e giustamente non rigenera nulla. La generazione era quindi già avvenuta durante uno dei cicli di test di questa sessione — i fix v1.678/v1.679 sembrano funzionare, ma la verifica definitiva resta il comportamento **automatico** sulla prossima partita reale di giovedì (nessun intervento manuale nel frattempo).

Durante la verifica, Alby ha notato che la card trovata aveva contenuto della partita **precedente** (non i dati del 2/7). Rigenerata manualmente con "🗑️ Azzera e Rigenera": contenuto corretto dopo la rigenerazione. Analizzando `_forceGenerateTrashTalk` (la funzione dietro quel bottone) è emerso un secondo bug, distinto: non gestisce affatto la firma (a differenza di `_generateTrashTalk`, la generazione automatica) — prompt e schema JSON non la richiedono, e l'oggetto salvato su Firebase/localStorage non ha il campo `firma`.

**Deciso con Alby**: accorpare in un'unica consegna, DOPO il test di giovedì — (1) rimozione dei log diagnostici `[diag TT]`, (2) fix firma in `_forceGenerateTrashTalk`. Dettaglio completo in `PROMPT-PROSSIMA-CHAT.md`.

---

## v1.679 — 2026-07-07 — 🔴 FIX CRITICO TrashTalk, parte 2: bloccato anche dal guard 30s

### Segnalazione di Alby
Dopo il deploy della v1.678, Alby ha riaperto l'app (utente con AI configurata) ma il TrashTalk della partita di giovedì non era comunque stato generato. Log fornito da Alby per la diagnosi.

### Audit (sola lettura, prima del fix) — lettura del log reale
Dal log: `_initAiCards()` è partita normalmente ("AI Cards pronte"), ma **nessuna traccia** del controllo indipendente aggiunto in v1.678 — né il messaggio di generazione né un errore. Tre secondi dopo, un secondo tentativo risulta bloccato da `⏭️ Init AI già eseguita di recente — skip (guard 30s)`.

### Causa reale
Il fix di v1.678 aveva spostato il controllo indipendente prima del `return` del fast-path, ma **non prima del guard dei 30 secondi**, che si trova ancora più in alto nella funzione. Sequenza reale ricostruita dal log:
1. All'avvio, `loadGroupData()` schedula `_initAiCards()` (debounce 3s) usando ancora i dati partita **precedenti al sync** con Firebase.
2. Il timer scade e la funzione gira per prima con questi dati non aggiornati: il controllo indipendente valuta l'ultima partita *nota localmente in quel momento* (non ancora quella di giovedì), la trova già coperta da un TT esistente e non fa nulla — silenziosamente, coerente col log.
3. Il sync da Firebase completa poco dopo, aggiorna le partite locali e rischedula `_initAiCards()` — stavolta con i dati corretti.
4. Ma questa seconda esecuzione trova che sono passati meno di 30 secondi dall'esecuzione precedente (punto 2) e si ferma subito per il guard, senza mai arrivare al controllo indipendente — che nel frattempo è quello con i dati giusti.

Il guard dei 30s è corretto e va mantenuto per il resto dell'init (Soprannomi/HoF/Pronostico, chiamate AI più costose), ma bloccava anche il controllo TT, molto più leggero (una singola lettura Firebase, nessuna chiamata AI).

### Fix
Spostato il controllo indipendente TrashTalk **prima anche del guard dei 30s** (oltre che prima del fast-path, come già in v1.678). Il guard resta invariato per il resto della funzione (Soprannomi/HoF/Pronostico). Nessuna modifica a `syncFromCloud`/`syncToCloud`/`loadGroupData`: il sync multi-dispositivo non è toccato da questa modifica, solo la tempistica interna di un controllo isolato dentro `_initAiCards()`.

### Verifica pre-consegna
- `new Function(scripts[N])` su tutti e 6 gli script: ok
- Bilanciamento `<template>` (81/82, mismatch preesistente invariato) e `<div>` (1700/1700): ok
- Diff riga per riga contro la v1.678: conferma che la modifica è isolata a `_initAiCards()` (riordino + commenti), nessuna funzione di sync toccata

### Nota
Come per la parte 1, bug trovato tramite audit di sola lettura del log fornito da Alby, non per tentativi — la sequenza di causa-effetto è stata ricostruita interamente dai timestamp e dai messaggi del log reale prima di scrivere qualsiasi modifica.

---

## v1.678 — 2026-07-07 — 🔴 FIX CRITICO: TrashTalk non si rigenerava dopo la partita

### Segnalazione di Alby
Dalla partita di giovedì il TrashTalk non veniva più generato, mentre dovrebbe rinnovarsi dopo ogni partita inserita — dal primo utente disponibile con AI configurata, anche se non è lui ad aver inserito la partita.

### Audit (sola lettura, prima del fix)
In `_initAiCards()` esiste già dal 2/7 un "controllo indipendente" pensato esattamente per questo scenario (partita inserita da un utente senza API key): legge da Firebase se la partita più recente ha già un TrashTalk e, se manca, forza la rigenerazione invalidando il flag locale. Il commento nel codice dice esplicitamente che deve girare "SEMPRE... indipendentemente dal flag".

### Causa reale
Quel blocco si trovava **dopo** il fast-path della funzione, che contiene un `return` anticipato quando i flag locali (`tt`, `hof`, `nicks`, `pronostico`) sono ancora validi. Il flag `tt` ha TTL di 3 giorni: se un dispositivo con AI configurata (es. quello di Alby) ha già generato un TT negli ultimi 3 giorni — anche per una partita precedente — quel `return` scattava sempre prima di arrivare al controllo indipendente, rendendolo di fatto **irraggiungibile** proprio nel caso che doveva coprire.

### Fix
Spostato il blocco "controllo indipendente" **prima** del fast-path/return, cosi da girare sempre ad ogni avvio (se c'è API key e ci sono partite), indipendentemente dall'esito del gate sui flag. Nessuna modifica alla logica interna del blocco, solo alla sua posizione. Nessun impatto su HoF/Soprannomi/Pronostico.

### Verifica pre-consegna
- `new Function(scripts[N])` su tutti e 6 gli script del file: ok
- Bilanciamento `<template>` (81/82, mismatch preesistente e identico alla v1.677, non introdotto da questa modifica) e `<div>` (1700/1700): ok
- Diff riga per riga contro la v1.677: conferma che l'unica modifica è lo spostamento del blocco (nessuna riga di logica alterata, solo i commenti aggiornati)

### Nota di processo
Bug trovato tramite audit di sola lettura prima di proporre qualsiasi fix, come da regola di processo — non si trattava di codice mai scritto, ma di codice corretto scritto nel punto sbagliato della funzione.

---

## v1.677 — 2026-07-02 — Alleggeriti i log diagnostici del bug foto

### Richiesta
Alby ha giustamente notato, ora che il bug foto è risolto (v1.676), che i log diagnostici aggiunti in v1.675 erano diventati inutili e potenzialmente ingombranti: il buffer log condiviso ha un limite di 250 righe totali (`LOG_MAX`), e i log per singolo giocatore (uno per ogni `uid` diverso) non si raggruppano tra loro come invece fanno i messaggi identici ripetuti (deduplica su 10 minuti, `LOG_DEDUP_MS`) — con 28 giocatori, una singola sessione poteva generare 15-20 righe.

### Modifica
- **Rimossi** i log per singolo giocatore in `onPhotoError` (i più rumorosi — uno per ogni foto non trovata).
- **Semplificato** `_hydratePlayerPhotos()`: tolte le righe di "narrazione" (early-return, "provo a recuperarle"), tenuta solo **una riga di riepilogo**, e solo se restano davvero giocatori senza foto da nessuna parte (non logga più nulla nel caso di successo pieno).
- **Mantenuti** i due log di riepilogo dopo il sync (avvio e onboarding) — una riga sola ciascuno, non per giocatore, utili come controllo leggero permanente in caso il problema si ripresentasse in futuro.

### Verifica pre-consegna
`new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.676 — 2026-07-02 — 🔴 FIX: foto giocatori mancanti al primo avvio su dispositivo nuovo

### Indagine (riassunto dei log reali raccolti con Alby)
Aggiunta strumentazione diagnostica in v1.675 (log categoria `photos`, nessun fix). Tre test successivi con log reali hanno isolato la causa:
1. **Test su browser già configurato (2 volte)**: 19/28 giocatori con foto recuperata dalla cache locale (`db.playerPhotos`, 19 record), 9 mostrati come sagoma. Alby ha confermato che i 19 comparivano da soli, senza refresh — meccanismo di sync/rendering corretto in questo scenario.
2. **Test su dispositivo genuinamente nuovo**: `db.playerPhotos` con **0 record**, 28/28 giocatori senza foto. Alby ha poi confermato che le foto sono comunque apparse da sole dopo qualche minuto, senza intervento manuale.

Il punto 2, incrociato con l'architettura del progetto (polling di sync ogni 10 minuti), ha rivelato la causa reale.

### Causa reale
L'app ha **due funzioni di sync distinte**: `syncFromCloud()` (sync periodico/normale, usato dopo la prima configurazione) e `syncFromCloudAndGo()` (usata solo per l'onboarding, cioè la primissima configurazione su un dispositivo mai usato). Solo la prima gestiva correttamente il nodo separato Firebase `playerPhotos/{uid}` (Sync v2 — foto non salvate inline sul record giocatore) sia in lettura sia scrivendole nella tabella locale `db.playerPhotos`. `syncFromCloudAndGo()` ignorava completamente questo nodo e non scriveva mai nella tabella locale.

Risultato: su un dispositivo nuovo, i giocatori con foto salvata nel nodo separato restavano senza foto **fino al primo sync periodico automatico** (fino a 10 minuti dopo), quando finalmente interveniva la funzione corretta — spiegando esattamente "le foto sono apparse dopo qualche minuto" riferito da Alby.

### Fix
`syncFromCloudAndGo()` ora applica la stessa logica già corretta di `syncFromCloud()`: unisce la foto dal nodo separato `data.playerPhotos` quando il record giocatore non ne ha una inline, e la scrive anche in `db.playerPhotos` per le hydration future. **Nessuna chiamata Firebase aggiuntiva**: il nodo `playerPhotos` è già incluso nella stessa risposta fetch usata per il resto dei dati (una singola GET su `${base}.json`) — rispettato il vincolo di traffico minimo (Regola d'Oro).

### Verifica pre-consegna
Verificata la struttura del ciclo dopo la modifica (nessuna parentesi/cicli rotti). `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok. **Da confermare sul campo**: prossimo test su dispositivo nuovo dovrebbe mostrare le foto da subito, senza attesa.

---

## v1.675 — 2026-07-02 — Log diagnostici per il bug "foto mancanti al primo avvio"

### Contesto
Alby ha osservato con precisione il sintomo: su installazione nuova (o browser senza cache), i dati Firebase arrivano subito e le foto sembrano arrivare velocemente nel payload, ma bisogna chiudere e riaprire l'app per vederle.

### Indagine (audit di sola lettura)
Ipotesi iniziale (v1.675 pre-log): la cache foto (`playerPhotoCacheByUid`) veniva costruita da `_hydratePlayerPhotos()` chiamata da `selectGroup()`, PRIMA del sync di avvio — quindi su un'installazione vuota resterebbe vuota anche dopo l'arrivo dei dati veri.

**Verificata e SCARTATA**: `_hydratePlayerPhotos()` è in realtà dentro `loadGroupData()`, e sia `syncFromCloud()` (sync normale) sia `syncFromCloudAndGo()` (sync di onboarding) chiamano già `loadGroupData()` alla fine — quindi la cache viene già ricostruita sui dati freschi in entrambi i percorsi. Un primo fix proposto in base a questa ipotesi è stato quindi scartato perché ridondante (non avrebbe cambiato nulla).

**Trovato invece**, ma non ancora confermato come causa: `_hydratePlayerPhotos()` ha un return anticipato quando zero giocatori risultano "senza campo foto" nel momento esatto della chiamata — scenario plausibile ma il cui impatto pratico non è ancora chiaro senza dati reali.

### Modifiche (solo strumentazione, nessun fix)
- Log in `_hydratePlayerPhotos()`: quanti giocatori totali, quanti senza foto, se scatta il return anticipato, dimensione finale della cache.
- Log di riepilogo dopo il sync di avvio e dopo il sync di onboarding: quanti giocatori su quanti hanno il campo foto valorizzato, dimensione della cache.
- Log quando un'immagine fallisce definitivamente il caricamento (dopo tutti i tentativi di fallback), per distinguere un problema di dato mancante da un problema di rete/caricamento.

### Prossimo passo
Aspettare che il problema ricapiti e leggere i log nell'Inspector (tab log, categoria "photos") per capire con dati reali dove si interrompe la catena, prima di proporre un fix vero.

---

## v1.674 — 2026-07-02 — Nomi squadra più leggibili + fix emoji duplicate

### Contesto
Alby ha segnalato due cose sulla schermata Formazioni: i nomi delle squadre si capiscono poco, e le emoji che li accompagnano a volte escono uguali per entrambe le squadre (esempio reale visto in uno screenshot precedente: "La Macchina da Guerra 💪" vs "La Resistenza Calcistica 💪" — stessa emoji).

### Causa reale (emoji duplicate)
`TEAM_NAMES_A` e `TEAM_NAMES_B` sono due elenchi di 15 nomi ciascuno, scelti sempre allo **stesso indice** per le due squadre di una partita. All'indice 2, per puro caso in fase di scrittura degli elenchi, entrambe le liste avevano l'emoji 💪. Bug presente in entrambi i punti dell'app dove questi elenchi vengono usati per generare nomi squadra automatici.

### Fix
- **Nuova funzione `pickTeamNames(seed)`**: sceglie i nomi squadra e verifica che le emoji finali siano diverse; se coincidono (rilevato via una piccola funzione `_teamEmoji` con regex Unicode `\p{Extended_Pictographic}`), scorre gli indici successivi dell'elenco B finché non trova un nome con emoji diversa. Robusto anche a modifiche future degli elenchi (non richiede più che siano "manualmente" senza coincidenze).
- Sostituiti i 2 punti che pescavano direttamente da `TEAM_NAMES_A[i]`/`TEAM_NAMES_B[i]` con questa nuova funzione.
- **Nomi squadra nel mini-campo**: da semplice testo colorato (0.7rem) a badge con sfondo scuro semi-trasparente, bordo colorato e font quasi raddoppiato (0.92rem) — molto più leggibile contro lo sfondo verde del campo.

### Verifica pre-consegna
Test Node standalone su tutti e 15 gli indici possibili con gli elenchi reali: zero collisioni di emoji dopo il fix (prima: 1 collisione all'indice 2). Mock HTML per verificare visivamente la leggibilità dei nuovi badge nome squadra. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`/`<div>`: ok.

---

## v1.673 — 2026-07-02 — Schermata Formazioni: rifinitura su feedback con screenshot

### Contesto
Alby ha allegato nuovo screenshot dopo v1.672: "migliorato ma non troppo" — foto/nomi ancora piccoli, campo da ingrandire leggermente, testo del verdict/commento nella predizione piccolo, e gerarchia dei bottoni confusa (il bottone "Invia formazione" piccolo, mentre "Condividi" e "Gioca questa" avevano lo stesso colore/peso visivo nonostante importanza diversa).

### Modifiche
- **`miniFieldSize`**: valori aumentati sensibilmente in tutte le fasce (es. squadre fino a 5: foto 52→68px, font 0.8→0.92rem; fino a 11: foto 32→38px, font 0.64→0.7rem).
- **Campo (`.mini-field`)**: padding aumentato (12px→18px/14px), aggiunta una texture a strisce verticali ("erba tagliata", `repeating-linear-gradient`) per rompere la piattezza del colore, verde più acceso (#1e5c38/#2a7548 → #1e6a3f/#2f8552), bordo/linea centrale/cerchio centrocampo leggermente più spessi.
- **Testo predizione AI**: font del verdict da 0.72rem a 0.85rem, interlinea aumentata.
- **Gerarchia bottoni**: "Gioca questa" resta l'unica azione in verde lime acceso (btn-primary) — l'azione principale della card. "Condividi" (PNG) e "Invia formazione" (a un altro giocatore) diventano entrambi blu (btn-blue), stessa importanza visiva reciproca, entrambi con etichetta testuale e padding generoso — prima "Invia" era solo un'icona piccola.

### Verifica pre-consegna
Bilanciamento `<template>` (81/82) e `<div>` (1700/1700). Mock HTML con lo stesso CSS reale per confrontare 6vs6 (stessa configurazione dello screenshot di Alby) e 11vs11, inclusi i tre bottoni con la nuova gerarchia colore. `new Function(scripts[5])`, `node --check`: ok.

---

## v1.672 — 2026-07-02 — Schermata Formazioni: foto/nomi più grandi, campo più vivace, bottone Condividi visibile

### Contesto
Alby ha allegato screenshot della schermata Formazioni (lista formazioni salvate, mini-campo con foto giocatori): foto e nomi troppo piccoli, colori del campo scialbi, bottone "Condividi immagine formazione" (solo emoji 🖼️, bottoncino piccolo) poco visibile. Ha chiesto consiglio su come sistemarlo, poi confermato la proposta con un vincolo: le partite vanno da 5vs5 a 11vs11, va tenuto in considerazione.

### Modifiche
- **Nuova funzione `miniFieldSize(f)`**: calcola dimensione foto/font in base al numero di giocatori per squadra — 52px/0.8rem per squadre fino a 5, scendendo gradualmente fino a 32px/0.64rem per squadre da 10-11. Foto grandi quando possibile, ma il campo non diventa ingestibile con partite numerose.
- **Template mini-campo**: foto e nomi ora usano dimensioni dinamiche via binding inline (`:style`) invece di valori CSS fissi (prima 28px foto / 0.55rem nome fissi per qualunque numero di giocatori).
- **CSS `.mini-field`**: gradiente verde più vivo, aggiunto un accenno di luce (radial-gradient sfumato in alto, blend mode screen) per dare profondità, bordo lime invece di bianco trasparente.
- **CSS `.mini-avatar`**: dimensione base aumentata (28→46px, sovrascritta comunque dinamicamente), bordo più spesso, aggiunta ombra per far risaltare le foto.
- **Bottone Condividi**: da `btn-blue btn-sm` con solo emoji "🖼️" e padding minimo, a `btn-primary btn-sm` con etichetta testuale "🖼️ Condividi" ben visibile.

### Verifica pre-consegna
Bilanciamento `<template>` (81/82) e `<div>` (1700/1700) verificati. Creato mock HTML statico con lo stesso CSS reale per confrontare visivamente il caso 5vs5 e 11vs11 — foto grandi e leggibili nel primo caso, ridotte ma ancora chiare nel secondo, nessun caso di campo eccessivamente affollato. `new Function(scripts[5])`, `node --check`: ok.

---

## v1.671 — 2026-07-02 — PNG Partita: voto e icone ancora più grandi

### Richiesta
Alby ha confermato che l'allineamento (v1.670) funziona bene, ma ha chiesto di ingrandire ulteriormente il font del voto e soprattutto le icone gol/assist/autogol/rigore parato, definite "troppo troppo troppo piccole".

### Modifica
- **Voto**: font da 115%/min 20px a **135%/min 24px** della dimensione del nome.
- **Icone statistiche** (gol/assist/autogol/rigore): font da 65%/min 10px a **105%/min 18px** della dimensione del nome — quasi raddoppiate.
- **Riserva di spazio griglia** (`extraStatsH`) aumentata da `fontSizeBase*2.0+24` a `fontSizeBase*2.8+32`, proporzionalmente ai font più grandi, per non ricadere nel bug di sovrapposizione già corretto in v1.670.

### Verifica pre-consegna
Nuovo test Puppeteer con la stessa configurazione delle sessioni precedenti, verificato che le righe non si sovrappongano nonostante i font molto più grandi. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.670 — 2026-07-02 — PNG Partita: corretta sovrapposizione badge voto (bug del fix precedente)

### Contesto
Alby ha allegato un nuovo screenshot dopo v1.669: i voti restavano poco visibili e ora si sovrapponevano con la riga di giocatori sottostante.

### Causa reale
Il fix di v1.669 (allineamento fisso a 2 righe) conteneva un **errore di calcolo**: la formula originale per posizionare l'ultima riga di un nome a 2 righe è `py+R+nameFontSize+4+li*(nameFontSize+4)` con `li=1` per la seconda riga, cioè `py+R+2*(nameFontSize+4)`. Il fix precedente aveva scritto `py+R+nameFontSize+4+2*(nameFontSize+4)` — una riga intera di troppo — spingendo il badge del voto più in basso del necessario, fino a invadere la riga di giocatori successiva nella griglia.

### Fix
- Corretta la formula: `afterY=py+R+2*(nameFontSize+4)` (rimossa la riga di troppo).
- Font del voto aumentato ulteriormente (da 95% a 115% della dimensione del nome, minimo da 16 a 20px) e badge leggermente più grande, per la richiesta di Alby di renderlo più visibile.
- Aumentata di conseguenza la riserva di spazio (`extraStatsH`) usata per calcolare le dimensioni della griglia, coerente col badge più grande.

### Verifica pre-consegna
Nuovo test Puppeteer con la stessa configurazione (6 giocatori per squadra, incluso il nome lungo "Brunello di Montalcino"), verificate tutte e 3 le righe della griglia senza sovrapposizioni. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.669 — 2026-07-02 — PNG Partita: badge voto allineato e più leggibile

### Contesto
Alby ha allegato screenshot reale della v1.668: i voti ancora poco visibili, e in particolare il badge di "Brunello di Montalcino" (soprannome lungo, va a capo su 2 righe) risultava più in basso rispetto agli altri giocatori della stessa griglia, disallineato.

### Causa reale
Il badge voto veniva posizionato in base a `nameLines.length` (righe **effettive** usate dal nome di quel giocatore specifico) — per un nome corto (1 riga) il badge saliva, per un nome lungo (2 righe) scendeva, disallineando l'intera riga della griglia. Il calcolo delle dimensioni della griglia (`R`, `rowH`) invece riservava già spazio per il caso peggiore (2 righe sempre, indipendentemente dal nome specifico) — le due logiche non erano coerenti tra loro.

### Fix
- Il badge voto ora si posiziona sempre assumendo **2 righe di nome riservate** (`2*(nameFontSize+4)`), non `nameLines.length*(...)` — coerente con come la griglia stessa calcola già lo spazio disponibile. Risultato: tutti i badge voto di una stessa griglia sono sulla stessa linea orizzontale, indipendentemente dalla lunghezza del nome dei singoli giocatori.
- **Leggibilità badge**: sfondo da semi-trasparente (`rgba(0,0,0,0.55)`) a pieno (`rgba(4,6,10,0.92)`), bordo da 2px a 3px, font da 85% a 95% della dimensione del nome.

### Verifica pre-consegna
Nuovo test Puppeteer con la stessa identica configurazione dello screenshot di Alby (Brunello di Montalcino insieme a nomi corti nella stessa squadra), verificato visivamente l'allineamento corretto. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.668 — 2026-07-02 — PNG Partita: voto ben visibile accanto al nome

### Richiesta
Dopo il redesign v1.667, Alby ha segnalato che il voto di ogni giocatore non si vedeva bene — era mischiato in una riga piccola insieme a gol/assist/autogol/rigori. Richiesta: metterlo accanto al nome, con un colore che risalti.

### Modifica
- **Badge voto separato**: subito sotto al nome, un badge colorato (bordo + testo, colore in base al valore: verde ≥8, giallo ≥6, rosso sotto), font più grande (85% del font nome) rispetto alle altre statistiche.
- **Riga statistiche secondarie**: gol/assist/autogol/rigore parato restano sotto il badge voto, ma più piccoli (65% del font nome) e in bianco tenue — chiaramente secondari rispetto al voto.
- **Ridimensionamento griglia**: la formula che calcola il raggio massimo delle foto e l'altezza di riga è stata aggiornata per riservare lo spazio extra del nuovo badge, evitando sovrapposizioni tra giocatori — verificato che regga anche con 11 giocatori per squadra (font/foto più piccoli, ma proporzioni coerenti).

### Verifica pre-consegna
Nuovo test Puppeteer con la stessa partita di prova, verificato visivamente che il badge voto sia leggibile e non si sovrapponga alle righe adiacenti. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.667 — 2026-07-02 — PNG Partita: nuovo layout basato sulla formazione

### Contesto
Dopo il fix per WhatsApp (v1.666), Alby ha proposto un approccio diverso e più elegante: invece di sezioni separate marcatori/pagelle, riusare esattamente lo stesso layout della PNG formazione (foto giocatori in griglia, squadra contro squadra) arricchendolo con punteggio, statistiche per giocatore e commento al posto delle quote scommessa. Idea approvata dopo audit di fattibilità: risolve il problema dell'altezza per costruzione, riusando un layout già collaudato.

### Implementazione
- **Nuova funzione `drawMatchResultFormationCanvas(f, md)`**: copia esatta della struttura di `drawFormationCanvas` (sfondo stadio, header con logo, pannelli squadra colorati, griglia giocatori con ridimensionamento automatico fino a 11 per squadra, filigrana), con queste modifiche mirate:
  - **Header**: "SQUADRE UFFICIALI · PER IL [data]" sostituito con "RISULTATO FINALE" + punteggio in grande (arancio/blu, coerente con i pannelli).
  - **Griglia giocatori**: sotto al nome, nuova riga con voto (colorato in base al valore), gol (icone, max 4+), assist, autogol, rigore parato — solo i dati presenti, per non affollare inutilmente.
  - **MVP**: alone dorato attorno alla foto + corona 👑 sopra il nome.
  - **Rimosso**: badge "VS" centrale (ridondante col punteggio ora in testa).
  - **Footer**: quote-scommessa e tabellone risultato-probabile rimossi, sostituiti dal commento AI a piena altezza del pannello (stessa logica di auto-adattamento font già usata per il commento pre-match).
- **`generateAndShareMatchPNG`**: ora costruisce i dati partita (formazione + statistiche + MVP + commento) e chiama la nuova funzione, al posto dell'implementazione da zero introdotta in v1.665.
- **`shareHistoryMatchPNG`/`regenerateNewspaper`**: nessuna modifica necessaria, riusano già `generateAndShareMatchPNG` internamente.

### Verifica pre-consegna
Nuovo harness Puppeteer con la stessa partita di test usata nelle sessioni precedenti (5-5, 12 giocatori, MVP, commento lungo). Altezza 1920px (fissa, come la formazione — nessun problema di spazio vuoto essendo lo stesso layout collaudato). Verifica automatica dei colori chiave via campionamento pixel: alone dorato MVP, pannelli arancio/blu tutti presenti. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

### Nota
Le funzioni scritte da zero in v1.665/v1.666 (grafico unico marcatori, blocchi pagelle impilati, box MVP/commento dedicati) restano nel file ma non sono più usate da `generateAndShareMatchPNG` — sostituite interamente da questo approccio. Da valutare in futuro se rimuoverle come codice morto.

---

## v1.666 — 2026-07-02 — PNG Partita: compattato per WhatsApp

### Contesto
Alby ha segnalato (con screenshot da WhatsApp) che nonostante il redesign v1.665 con font grandi, l'immagine risultava comunque piccola/poco leggibile aprendola in chat. Causa: l'altezza totale era troppo elevata (impilando marcatori E pagelle per squadra) — WhatsApp scala le immagini molto allungate per adattarle allo schermo, sia in anteprima che aprendole, vanificando l'ingrandimento dei font.

Discusso l'approccio: invece di rimpicciolire di nuovo i font, ridurre l'altezza recuperando spazio da altre parti, tenendo conto che le partite vanno da 5vs5 a 11vs11 (quindi la sezione pagelle scala comunque con più giocatori).

### Modifiche
- **Marcatori**: tornati a doppia colonna affiancata (arancio/blu) invece di blocco impilato per squadra — con pochi marcatori per partita, la doppia colonna resta leggibile anche con font grandi (24px) e dimezza lo spazio verticale necessario.
- **Pagelle**: restano impilate per squadra (qui la leggibilità con font piccoli era il problema originale), ma righe più strette (`ROW_H` 76→62px, avatar 30→25px raggio) e margini tra sezioni ridotti — font dei nomi invariato (24px, era 26px, differenza minima), font voto leggermente ridotto (26→23px) ma badge ben visibile.
- **MVP**: box da 260 a 200px di altezza, avatar e testo più compatti.
- **Commento**: box con meno padding interno, interlinea da 38 a 33px.
- **Risultato**: stessa identica partita di test (5-5, 6vs6, 12 giocatori) passa da 3104px a **2334px** di altezza (-25%), restando ben dentro proporzioni leggibili anche scalate da WhatsApp.

### Verifica pre-consegna
Testato sia il caso standard (stessa partita 6vs6 usata nel test precedente, per confronto diretto prima/dopo) sia il caso limite **11vs11** (22 giocatori in pagella) — altezza finale 2894px, nessun taglio, layout tiene. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.665 — 2026-07-02 — PNG Partita: redesign completo (mobile-first)

### Contesto
Alby ha allegato uno screenshot reale: il PNG partita risultava illeggibile su mobile — troppo spazio vuoto, testo minuscolo. Diagnosi tecnica: canvas largo 1080px (uguale alla card giocatore) ma font tra 13 e 21px — meno della metà di quelli usati con successo nella card giocatore (25-40px) per contenuti analoghi.

Discusso il layout: scartata la colonna singola pura (avrebbe perso il senso di "due squadre contrapposte" tipico di un risultato partita); scelta una soluzione ibrida che mantiene l'header "scontro" a doppia colonna (già efficace) ma impila marcatori e pagelle a piena larghezza per squadra, guadagnando spazio per font grandi senza perdere la chiarezza di appartenenza squadra (intestazioni colorate coerenti, blu vs arancio in tutta la card).

### Modifiche (riscrittura completa di `generateAndShareMatchPNG`)
- **Font raddoppiati**: nomi giocatori 17→26px, marcatori 20→26px, voto pagelle 20→26px, commento 21→27px, titoli sezione 20→26px — stessa scala già validata nella card giocatore.
- **Layout marcatori e pagelle**: da doppia colonna stretta affiancata a blocco pieno per squadra, uno sotto l'altro — ogni riga usa tutta la larghezza del canvas.
- **Sfondo "stadio"**: sostituito lo sfondo "da giornale" (riquadri scuri/blu navy) con lo stesso sfondo stadio scuro sfumato + riflettori radiali già usato in formazione e card giocatore — le tre PNG dell'app ora condividono la stessa identità visiva.
- **Filigrana pallone**: aggiunta nell'angolo, stile sticker (stessa tecnica della card giocatore).
- **Hero "vs" ingrandito**: foto giocatori da r=72 a r=100, punteggio da 88px a 110px, nomi squadra e badge vincitore ingranditi.
- **Altezza dinamica**: da calcolo fisso a canvas generoso (3600px) + ritaglio finale sul contenuto reale (stessa tecnica della card giocatore) — elimina alla radice il problema degli spazi vuoti.
- **MVP e Commento**: da box affiancati stretti a blocchi a piena larghezza, commento con testo a capo automatico invece di troncamento con "…".
- Contenuti invariati: stessi dati mostrati (marcatori, pagelle, MVP, commento), solo leggibilità e layout cambiati.

### Verifica pre-consegna
Nuovo harness Puppeteer con dati realistici equivalenti allo screenshot di Alby (partita 5-5, 6 marcatori totali, 12 giocatori in pagella, MVP, commento lungo). Altezza finale 3104px, entro il limite di sicurezza 3600px. Screenshot ispezionati per sezioni. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.664 — 2026-07-02 — Dettaglio partita: bottone Condividi + Card giocatore: testo completo

### 1) Dettaglio partita: bottone Condividi non era verde/ben visibile
La v1.663 aveva sistemato il bottone "Condividi" solo nel flusso di **creazione** partita. Alby ha giustamente notato che aprendo una partita **già salvata** (modal "Dettaglio Partita"), il bottone era rimasto piccolo e grigio (`btn-ghost btn-sm`), in fondo insieme a Lock/Modifica/Elimina — non coerente con la creazione.

**Fix**: bottone spostato subito dopo il punteggio e i badge Uomo Partita/MVP, prima del box Commento AI — stessa posizione relativa e stesso stile (`btn-primary btn-full`, verde lime) del flusso di creazione. Nascosto per le stagioni archiviate in sola lettura (coerente con la regola esistente: PNG e foto non sopravvivono all'archiviazione, quindi non ha senso offrire la rigenerazione lì).

### 2) Card giocatore: testo condiviso troppo povero
Alby ha segnalato che il testo condiviso insieme al PNG della card giocatore conteneva solo 4 dati sparsi e non l'Identikit AI.

**Fix**: riscritto il testo in `sharePlayerCardPNG` per includere, oltre alle statistiche base: i contatori Migliore/Peggiore del Mese (se presenti) e il testo completo dell'Identikit AI (motivazione + confronto, se generato). Formattazione WhatsApp (`*grassetto*`, `_corsivo_`) coerente con gli altri testi di condivisione dell'app.

**Nota per Alby**: verificato che non c'è nessun troncamento nel codice (`sharePNG` passa il testo per intero, senza tagli) — il problema era il contenuto povero, ora corretto. Va detto per trasparenza che `navigator.share()` su alcuni dispositivi/OS impone comunque un limite di caratteri per il campo testo (limite di sistema, non dell'app) — con l'Identikit AI ora incluso il testo è più lungo, se qualche dispositivo dovesse troncarlo useremo un testo più conciso.

### Verifica pre-consegna
`new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

### Ancora aperto
**PNG risultato partita**: Alby ha chiesto di discutere miglioramenti al design/contenuto del PNG stesso (non solo al bottone) — non ancora affrontato, in attesa di indicazioni più specifiche su cosa migliorare.

---

## v1.663 — 2026-07-02 — Giornale partita → "Condividi": fix visibilità e testo mancante

### Contesto e diagnosi
Alby ha segnalato che il PNG "giornale" della partita non viene quasi mai condiviso — gli utenti fanno print screen invece di usare la funzione di condivisione dell'app. Richiesta: analizzare bene la causa, non solo rinominare il bottone.

**Trovate due cause reali, non solo di etichetta:**
1. **Visibilità/posizione**: il bottone si chiamava "📰 Anteprima Giornale" (secondario, giallo, piccolo) ed era posizionato in fondo alla card "Articolo AI", DOPO tutta la sezione opzionale di generazione commento — facile da non notare o da scambiare per un bottone secondario di anteprima, non per l'azione principale di condivisione.
2. **Testo mancante nella condivisione (bug vero)**: il modal di anteprima PNG ha già un bottone "📤 Condividi" funzionante che usa la Web Share API nativa con immagine+testo insieme (`sharePNG(url, name, previewPNGText)`) — esattamente come già funziona per la formazione. Ma `generateAndShareMatchPNG()` (il "giornale") non impostava **mai** `previewPNGText`, quindi la condivisione partiva sempre con la sola immagine, senza testo, e il bottone "📋 Copia testo" nemmeno compariva (era condizionato a `previewPNGText` non vuoto). Stesso problema anche nella condivisione rapida di una partita già salvata dallo storico (`shareHistoryMatchPNG`).

### Modifiche
- **Nuova funzione `buildMatchResultText(m=null)`**: costruisce il testo WhatsApp/Telegram (risultato, marcatori, Uomo Partita, commento AI) — stesso pattern di `buildWhatsAppText` già usato per la formazione. Riusabile sia dal flusso live di creazione partita (nessun argomento → legge i ref in corso) sia da una partita già salvata nello storico (passando l'oggetto partita `m`).
- **`generateAndShareMatchPNG`**: ora imposta `previewPNGText.value = buildMatchResultText()` prima di aprire l'anteprima — immagine+testo funzionante.
- **`shareHistoryMatchPNG`**: stesso fix per la condivisione rapida dallo storico.
- **`downloadPNG` (helper generico)**: ora azzera esplicitamente `previewPNGText` per evitare che resti visibile un testo residuo di una condivisione precedente non pertinente (es. testo formazione mostrato per errore condividendo un PNG statistiche).
- **Bottone rinominato e riposizionato**: da "📰 Anteprima Giornale" (`btn-yellow btn-sm`, in fondo alla card Articolo AI) a "📤 Condividi" (`btn-primary btn-full`, verde lime, ben visibile) — spostato **subito dopo la card Uomo Partita e prima della card Articolo AI**, come richiesto.
- **Coerenza in tutta l'app**: rinominati anche i bottoni "📰 Giornale" nello storico partite e nel dettaglio partita in "📤 Condividi" (chiamano `regenerateNewspaper`, che già riusa `generateAndShareMatchPNG` — beneficiano automaticamente del fix del testo).

### Verifica pre-consegna
`new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok. Verificato che `buildMatchResultText` non soffra dello stesso bug di temporal dead zone risolto in v1.656 (qui non c'è rischio: è una closure invocata solo al click, dopo che `setup()` ha già completato tutte le dichiarazioni).

---

## v1.662 — 2026-07-02 — Card giocatore: grafico unico, commento AI più leggibile, pallone più grande

### Richiesta
Alby ha segnalato (con screenshot) che il commento AI era poco leggibile per via del font piccolo, e ha chiesto di unire i 3 grafici separati (Voto/Gol/Punti) in uno solo con colori distinti, per recuperare spazio da dare al commento. Ha anche corretto due nomi: "Media Voto" era sbagliato (ogni punto è il voto della singola partita, non una media) → "Voto"; "Punti" → "Punti Fatti". Pallone in filigrana ancora da ingrandire.

### Modifiche
- **Grafico unico combinato**: sostituiti i 3 blocchi grafico separati con uno solo (`SERIES` array con voto/gol/punti, ciascuno con colore ed etichetta dedicati). Ogni serie è normalizzata sulla propria scala indipendente (voto ~4-10, gol/punti 0-3) ma disegnata nella stessa area — tecnica dual/multi-axis con assi indipendenti nascosti, solo le linee sono visibili. Legenda con pallino colorato + etichetta sopra il grafico. Rimossi i numeri per punto (troppo affollati con 3 serie sovrapposte) — l'andamento resta leggibile dalla forma/colore delle linee.
- **Etichette corrette**: "MEDIA VOTO" → "VOTO", "PUNTI" → "PUNTI FATTI" (coerente col fatto che ogni punto è il dato della singola partita).
- **Font commento AI aumentato**: motivazione da 25px a 32px, confronto da 21px a 27px, titolo "IDENTIKIT AI" da 26px a 30px, con line-height e padding del box aumentati di conseguenza per restare leggibile.
- **Filigrana pallone**: da 420px a 600px.
- Spazio verticale netto recuperato dalla fusione dei grafici (da ~810px per 3 grafici separati a ~410px per quello unico con legenda) più che sufficiente a compensare l'aumento del font del commento: altezza finale della card ridotta nonostante testo più grande (da 2140px a 1882px nel test con lo stesso identikit lungo).

### Verifica pre-consegna
Nuovo test Puppeteer con stessi dati del test precedente (stesso identikit lungo). Verificata altezza finale (1882px), assenza di sovrapposizioni tra legenda/grafico/box commento. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.661 — 2026-07-02 — Card giocatore: filigrana stile sticker (angolo, metà dentro/fuori)

### Richiesta
Alby ha chiesto di riposizionare la filigrana pallone (introdotta in v1.660) nello stile "sticker" già usato nel watermark emoji della PNG formazione (`drawWatermark`): ancorata proprio all'angolo, più grande, con metà del pallone che sfora fuori dal bordo.

### Modifica
- Dimensione da 280px a 420px.
- Ancoraggio spostato da `(W-WM*0.42, WM*0.42)` (pallone quasi interamente contenuto) a `(W-90, 90)` — molto più vicino al vero angolo, così una porzione consistente (circa 120px di raggio) sfora naturalmente oltre i bordi destro e superiore del canvas. Non serve un clip esplicito come nel watermark della formazione: qui il "taglio" è semplicemente il bordo del canvas stesso, che non renderizza nulla oltre le sue dimensioni.
- Opacità aumentata da 0.16 a 0.22 per maggiore presenza visiva, restando comunque un elemento di sfondo (l'header con logo e testo viene disegnato sopra, quindi resta sempre leggibile).

### Verifica pre-consegna
Screenshot Puppeteer della sezione superiore della card per confermare l'effetto sticker. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.660 — 2026-07-02 — Card giocatore: fix su screenshot reale (v1.659)

### Contesto
Alby ha allegato uno screenshot reale della card v1.659 con 4 richieste puntuali.

### Modifiche
- **Filigrana pallone**: aggiunta in alto a destra, dietro all'header (riusa `BALL_EMBEDDED` già presente per il bottone play, nessun asset nuovo), stesso pattern concettuale del `drawWatermark` già usato nella PNG formazione (glifo/immagine ruotata a bassa opacità).
- **Fix testo Identikit AI che usciva dal box**: bug reale — il testo `confronto` veniva disegnato per intero su una riga sola senza andare a capo, e l'altezza del box veniva calcolata assumendo che occupasse una sola riga. Ora `confronto` viene avvolto a capo con lo stesso helper `wrapText()` già usato per `motivazione`, e l'altezza del box si adatta al numero reale di righe di entrambi i testi.
- **Fix contatori Migliore/Peggiore del Mese a volte mancanti**: causa reale — `_loadHofStorico()` (chiamata quando si apre la scheda giocatore) è intenzionalmente non bloccante, per non rallentare l'apertura della scheda. Se si preme "Condividi Card" subito dopo aver aperto la scheda, il caricamento da Firebase potrebbe non essere ancora completato quando la card viene generata. `sharePlayerCardPNG` ora attende esplicitamente `_loadHofStorico()` se non ancora completato, prima di disegnare la card.
- **Leggibilità**: aumentato il contrasto del testo nome/cognome (opacità 0.5→0.65) e ruolo/stagione (0.55→0.7); migliorato leggermente lo spacing verticale attorno a questi elementi.

### Verifica pre-consegna
Nuovo test Puppeteer con lo stesso identikit lungo mostrato nello screenshot reale di Alby (motivazione + confronto entrambi estesi), per verificare concretamente che il fix dell'overflow funzioni sul caso reale. Altezza finale 2140px, entro il limite di sicurezza 2400px. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.659 — 2026-07-02 — Card giocatore: rifinitura completa su feedback con screenshot

### Contesto
Alby ha allegato uno screenshot reale della card generata in v1.658 (dispositivo reale), con 4 richieste puntuali.

### Modifiche
- **Fix visibilità icone**: le emoji nei box statistiche/titoli grafici usavano `font='...px Arial'` senza fallback esplicito a un font emoji a colori. Aggiunto stack `'"Segoe UI Emoji","Noto Color Emoji","Apple Color Emoji",Arial'` ovunque compaiano emoji nella card. **Nota di trasparenza**: testato in locale con Puppeteer (Noto Color Emoji installato e verificato presente) ma le emoji risultavano già visibili anche con il font originale nel mio ambiente — non sono riuscito a riprodurre il problema esatto visto da Alby, probabile particolarità del WebView Android/iOS. Il fix è comunque la pratica standard corretta; da confermare sul dispositivo reale.
- **Nome e Cognome**: nuova riga piccola sopra il soprannome (es. "ALBERTO ROSSI"), soprannome resta il testo grande principale.
- **Contatori Migliore/Peggiore del Mese**: nuova riga con badge "👑 Migliore del Mese: N" / "🪣 Peggiore del Mese: N" (riusa `hofCountsFor()` già esistente), mostrata solo se almeno uno dei due conteggi è > 0 — stesso pattern già usato nella scheda giocatore in-app.
- **Identikit AI**: nuovo blocco dopo i 3 grafici, con testo `motivazione` (a capo automatico via nuovo helper `wrapText()`) ed eventuale `confronto`, riusando `getPlayerNick()` già esistente. Non mostrato se il giocatore non ha ancora un Identikit generato.
- **Altezza dinamica**: la card veniva disegnata su un canvas fisso 1080×1920; con le aggiunte lo spazio non bastava più in tutti i casi. Ora si disegna su un canvas generoso (1080×2400) e si ritaglia alla fine all'altezza reale del contenuto (`curY` finale + margine footer) — niente più spazio vuoto sprecato né rischio di tagli, si adatta automaticamente a quanti dati ha il giocatore (partite giocate, presenza o meno di Identikit, badge HoF).
- Confermato (nessuna modifica necessaria): il flag `trackAssist` del gruppo era già rispettato correttamente nella card fin da v1.658.

### Verifica pre-consegna
Nuovo harness Puppeteer con dati finti completi (HoF counts, Identikit AI con testo lungo). Verificata altezza finale reale (2024px, entro il limite di sicurezza 2400px, nessun taglio). Screenshot ispezionati per sezioni. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.658 — 2026-07-02 — Nuovo: Card giocatore condivisibile (PNG stile FIFA)

### Contesto
Feature "grande" già in TODO ("PNG condivisibile stile FIFA"), richiesta esplicitamente da Alby con specifiche dettagliate dopo discussione: formato 1080×1920 (stesso stile della PNG formazione — sfondo stadio scuro con riflettori, stesso logo), statistiche stagione corrente, ruolo, grafici andamento partita-per-partita.

### Implementazione
- **Nuova funzione `drawPlayerCardCanvas(player)`**: genera un canvas 1080×1920 riusando lo stesso sfondo "stadio" (gradiente scuro + riflettori radiali) di `drawFormationCanvas`, per coerenza visiva. Riusa `LOGO_EMBEDDED` esistente (nessun asset duplicato).
- **Contenuto card**: header con logo+nome gruppo, foto giocatore con glow colorato in base alla media voto (verde/giallo/rosso), nome e ruolo, griglia statistiche (gol, assist se `trackAssist` attivo, media voto, partite, MVP se >0), tre grafici a linee impilati (Media Voto, Gol, Punti) con un punto per ogni partita della stagione corrente, in ordine cronologico.
- **Dati per i grafici**: estratti da `groupMatches` filtrando le partite del giocatore (per `uid`) e leggendo `voto`/`goal`/`punti` da `match.statisticheGiocatori`, ordinati per data.
- **Nuova funzione `sharePlayerCardPNG(player)`**: genera la card e la condivide tramite la funzione `sharePNG()` già esistente (Web Share API nativa con immagine+testo, fallback a download) — nessuna duplicazione di logica di condivisione. Testo di accompagnamento: riepilogo emoji delle statistiche stagionali.
- **UI**: nuovo bottone "📤 Condividi Card Giocatore" nella scheda giocatore, visibile solo per la stagione corrente (non per stagioni archiviate in sola lettura).

### Verifica pre-consegna (Regola d'Oro 14/19 — obbligatoria per modifiche PNG)
Creato harness di test isolato con dati finti realistici (giocatore con 6 partite di stagione, voti/gol/punti variabili) ed eseguito `drawPlayerCardCanvas` realmente in Chrome headless via Puppeteer. Verificato: dimensioni corrette (1080×1920), nessun elemento tagliato (coordinata Y finale prima del footer: 1582px, ampio margine rispetto ai 1920 totali), logo caricato correttamente, foto con clip circolare e glow, tre grafici renderizzati con punti/linee leggibili. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.657 — 2026-07-02 — Pallone: fix padding ereditato + Sync: flag pendente proattivo

### 1) Bottone play: pallone ancora "piccolo" — causa reale trovata
Alby continuava a segnalare spazio vuoto attorno al pallone nonostante gli ingrandimenti precedenti (v1.653→v1.655). Causa: `.center-btn` eredita da `.nav-item` un `padding: 8px 2px` pensato per i pulsanti con icona+etichetta di testo della barra — il pulsante centrale non ha testo, quindi quel padding gli sottraeva spazio su tutti i lati, vanificando parzialmente ogni aumento di dimensione del pallone.

**Fix**: aggiunto `padding: 0` su `.nav-item.center-btn` per azzerare l'eredità. Con `box-sizing: border-box` globale già presente nel progetto, il pallone da 60px ora tocca esattamente il bordo interno lime (64px totali − 2px di bordo per lato = 60px disponibili).

**Nota di metodo**: le verifiche Puppeteer isolate dei rilasci precedenti (v1.653-655) non includevano la regola base `.nav-item` (solo `.center-btn`), quindi non avrebbero mai potuto rilevare questo problema — riproducevano un bottone semplificato, non quello reale. Corretto per questo rilascio: il test isolato ora include anche `.nav-item` con il suo padding originale, cosi replica fedelmente il contesto CSS reale.

### 2) Sync: flag "pending" scritto in modo proattivo
Come discusso durante l'indagine sull'incidente di sync (v1.656): il flag `amicifc_pending_sync_{groupId}` viene ora scritto **anche prima** di tentare il sync (al primo tentativo), non solo dopo un fallimento. Protezione aggiuntiva per lo scenario in cui il processo JS si interrompe subito dopo il salvataggio (es. iOS in background) prima che il primo tentativo di sync possa completarsi — così i meccanismi di retry già esistenti (avvio app, ritorno online, guardia anti-wipe) trovano comunque una traccia da cui recuperare.

### Verifica pre-consegna
Screenshot Puppeteer del bottone con `.nav-item` incluso fedelmente. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.656 — 2026-07-02 — 🔴 FIX CRITICO: ReferenceError bloccava il sync partite su Firebase

### Contesto e indagine
Alby ha segnalato che una partita inserita da un utente con diritti di scrittura Firebase (iPhone) non è mai arrivata né su Firebase né sugli altri dispositivi, ed è sparita anche dal dispositivo che l'aveva inserita. Prima ipotesi (iOS sospende il JS in background prima che il sync parta) — plausibile ma non confermata. Poi Alby ha reinserito la stessa partita da un dispositivo Android e ha ottenuto un errore visibile in console: `Cannot access 'allGroups' before initialization`.

### Causa reale
In `syncToCloud()`, la variabile `allGroups` veniva **usata** (nel merge dei TrashTalk verso Firebase, per trovare l'ultima partita del gruppo corrente) **prima** della propria dichiarazione `const allGroups = []` più in basso nella stessa funzione — violazione della temporal dead zone di JS, `ReferenceError` garantito.

Il bug scattava **solo** quando `aiCardsTrashTalk.value` aveva già almeno una card in cache locale (branch condizionale) — questo spiega perché "di solito funziona": nella maggior parte dei salvataggi partita quell'array è vuoto al momento del sync. Quando invece ci sono TrashTalk in cache, **ogni** chiamata a `syncToCloud()` falliva con eccezione, inclusi tutti e 3 i tentativi di `syncToCloudWithRetry` (stesso codice, stesso errore deterministico ogni volta) — la causa radice reale dell'incidente, non un blip di rete o un problema iOS-specifico.

### Fix
Spostato l'intero blocco di costruzione di `allGroups` (lettura giocatori/partite locali da IndexedDB per tutti i gruppi) **prima** della sezione che unisce le AI card (TrashTalk/HoF/Soprannomi/Pronostico) verso Firebase, così la variabile è popolata prima di ogni suo utilizzo. Nessuna logica cambiata, solo riordino — stesso comportamento, nessun side-effect diverso (il blocco spostato non dipende da nulla calcolato nella sezione aiCards).

### Perché non lo aveva preso la verifica pre-consegna
`new Function(scripts[5])` e `node --check` verificano solo la **sintassi**, non gli errori di scope/TDZ a runtime — motivo esatto per cui la Regola d'Oro 4 esiste già ("bug ricorrente: p.id===s.playerId... se una card mostra dati sbagliati, controllare prima questo pattern") ma non copriva questo caso specifico. Aggiunta nota in REGOLE-PROGETTO.md.

### Rilascio
**`critical: true`** in `version.json` — dato l'impatto (rischio di perdita silenziosa di partite), l'aggiornamento si attiva automaticamente sui dispositivi in background invece di richiedere il tap manuale sul banner.

### Ancora aperto
La proposta di scrivere il flag `pending_sync` in modo proattivo (prima di tentare il sync, non solo dopo un fallimento) resta valida come miglioramento difensivo aggiuntivo — non ancora implementata, in attesa di conferma di Alby.

---

## v1.655 — 2026-07-02 — Bottone play Home: rimosso lo sfondo scuro pieno

### Contesto
Ulteriore feedback di Alby con screenshot su v1.654: risolto il "troppo verde" ma introdotto un disco nero visibile dietro al pallone (lo sfondo `var(--dark)` aggiunto per far risaltare meno il lime).

### Modifica
- `.nav-item.center-btn`: `background` da `var(--dark)` a `transparent` — il bottone non crea più un disco scuro proprio, si fonde con lo sfondo della bottom-nav (`--card`).
- `.center-btn-ball`: da 58px a 60px, per ridurre ulteriormente il margine visibile.
- Resta solo il sottile bordo lime da 2px e l'alone pulsante multicolore (v1.654).

### Verifica pre-consegna
Screenshot Puppeteer del bottone isolato su sfondo `--card` (colore reale della bottom-nav, non bianco) per verificare che il nero non risalti più. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.654 — 2026-07-02 — Bottone play Home: pallone più grande + glow multicolore

### Contesto
Feedback di Alby con screenshot su v1.653: pallone troppo piccolo, troppo verde visibile, richiesto un alone che cicli tra i colori dell'app invece del solo lime fisso.

### Modifica
- `.center-btn-ball`: da 44px a 58px (su bottone 64px) — il pallone ora occupa quasi tutto il cerchio, resta solo un sottile bordo lime da 2px.
- Sfondo del bottone: da disco lime pieno a `var(--dark)` con bordo lime — riduce drasticamente il verde visibile, lasciando il pallone stesso a dominare il colore.
- `play-pulse`: da pulsazione lime fissa (2s) a ciclo tra i tre colori reali già usati nell'app — lime `#A6FF4D` (`--lime`), arancio `#f59e0b` (stesso arancio già usato per la tab Gol in Statistiche), blu `#3A7BFF` (`--blue`) — su un loop di 6s (2s per colore).

### Verifica pre-consegna
Screenshot Puppeteer del bottone isolato in 5 istanti nell'arco del ciclo di 6s, per confermare visivamente dimensione pallone e cambio colore dell'alone. `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.653 — 2026-07-02 — Bottone play Home: pallone illustrato rotante

### Contesto
Feature "medie" dal TODO, richiesta con un PNG fornito da Alby (pallone cartoon lucido, sfondo trasparente, nessun testo) dopo tentativi precedenti insoddisfacenti di disegnare un pallone via codice.

### Modifica
- Sostituita l'icona SVG del triangolo play nel bottone centrale della bottom nav con il PNG del pallone fornito da Alby (ridimensionato a 192px, ~35KB, embedded come base64 — stesso pattern di `LOGO_EMBEDDED`/`SILHOUETTE`, nessun file da caricare separatamente su GitHub).
- Nuova costante `BALL_EMBEDDED`, esposta al template.
- **Effetti**: rotazione continua lenta (6s/giro), alone pulsante esistente (`play-pulse`) invariato, nuovo effetto "flow" (riflesso diagonale che attraversa il bottone in loop leggero via `::after`), scatto di rotazione più rapido durante la pressione (riusa la classe `.pressed` già gestita da `@touchstart`/`@touchend` esistenti — nessun nuovo JS).
- Rimosso CSS morto duplicato (`(.nav-item.center-btn svg` compariva due volte, ora non più referenziato).

### Verifica pre-consegna
- Screenshot Puppeteer del bottone isolato in due istanti, per confermare rotazione ed effetto flow funzionanti senza overflow/clipping strani.
- `new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: ok.

---

## v1.652 — 2026-07-02 — Fix: banner Leader Media Voto non rispettava la soglia 5 partite

### Bug trovato e risolto
Segnalato da Alby con screenshot: il banner "🥇 Leader" in cima alla classifica Media Voto mostrava un giocatore con 1 sola partita votata (media 8.5), nonostante la lista sottostante fosse già correttamente filtrata a "almeno 5 partite votate" (v1.651).

**Causa**: il banner Leader è renderizzato da un computed separato, `statsLeader`, con una propria mappa di configurazione per tab (`TAB_CFG`) indipendente dal blocco `<template>` della lista. La entry `mediavoto` in quella mappa era rimasta agganciata a `statsTopRated` (non filtrato) invece che al nuovo `statsTopRatedClassifica` introdotto in v1.651 — stesso tipo di svista della tab duplicata, ma in un punto diverso del codice, non coperto dalla verifica precedente.

**Fix**: `TAB_CFG.mediavoto.getter` ora usa `statsTopRatedClassifica.value[0]`. Rimossa anche la entry `voti` residua nella stessa mappa, ormai irraggiungibile dopo la rimozione della tab duplicata in v1.651.

### Verifica pre-consegna
`new Function(scripts[5])`, `node --check`, bilanciamento `<template>`: tutto ok, nessun altro riferimento a `statsTopRated` non filtrato nella zona del banner Leader/tab `mediavoto`.

---

## v1.651 — 2026-07-02 — Classifica Media Voto: soglia minima partite, rimossa tab duplicata

### Contesto
Alby ha notato la presenza di due tab quasi identiche in Statistiche ("Voto" e "Media ⭐"), entrambe mostranti la stessa classifica di media voto. Ne ha approfittato per chiedere una modifica di merito: la media voto in classifica deve avere senso statistico, quindi va calcolata/mostrata solo per chi ha un numero minimo di partite votate.

### Modifica
- **Nuovo computed `statsTopRatedClassifica`**: filtra `statsSourcePlayers` per `votiTotali >= 5` PRIMA di ordinare e tagliare al top 10 (per non escludere ingiustamente chi supera la soglia solo dopo aver tolto chi ha pochissimi voti). Computed indipendente da `statsTopRated` (Regola d'Oro 11) — `statsTopRated` resta invariato e continua a essere usato altrove (hero card MVP, export PNG/CSV, H2H, ecc.), che restano fuori dal perimetro di questa modifica su richiesta esplicita di Alby.
- **Rimossa la tab "Voto" (id `voti`)** in Statistiche: duplicato della tab "Media ⭐" (id `mediavoto`), stesso identico contenuto salvo la nota descrittiva. Rimossi: entry dalla lista tab, ramo del ternario per il label, intero blocco `<template v-if="statsTab==='voti'">`. La chiave `'voti'` usata internamente per l'export PNG (`shareStatsPNG('voti')`, oggetto card in `statsCardTypes`) NON è stata toccata — è un identificativo diverso, tuttora usato dalla tab `mediavoto` rimasta.
- **Tab "Media ⭐" rimasta**: ora usa `statsTopRatedClassifica` invece di `statsTopRated`. Nota descrittiva aggiornata: "Media voto nelle partite in cui si è stati votati · solo giocatori con almeno 5 partite votate". Empty-state aggiornato di conseguenza.

### Verifica pre-consegna
- Bilanciamento `<template>`/`</template>`: baseline 82/83 (differenza attesa: stringa nel changelog che menziona `</template>`) → dopo la rimozione del blocco duplicato, 81/82, coerente.
- `new Function(scripts[5])` e `node --check`: sintassi valida, nessun riferimento residuo a `statsTab==='voti'`.

---

## v1.649 — 2026-07-01 — Fix Hall of Fame: check mensile automatico e migrazione dati

### Contesto
Sessione dedicata al capitolo Hall of Fame: recupero dati Maggio/Giugno 2026, audit del bug che ha impedito la generazione automatica del 1° luglio, migrazione del formato dati legacy, e fix definitivo del meccanismo di controllo mensile.

### Bug trovato e risolto: check automatico HoF bloccato
- **Causa**: il flag `hof` (30 giorni, scollegato dal calendario) poteva restare valido a cavallo del cambio mese, bloccando `_checkHallOfFame` prima ancora che potesse controllare lo specifico mese mancante. Un secondo blocco più a monte, nell'inizializzazione generale (`_initAiCards`), usava lo stesso flag generico per decidere se saltare del tutto il controllo — bloccando la generazione anche a prescindere dal giorno del mese.
- **Fix**: introdotto `_hofMesePrecCoperto()`, helper che controlla sempre lo specifico mese che serve (mese precedente rispetto a oggi) invece di un flag a tempo fisso. Usato sia nel gate a monte di `_initAiCards` sia in `_checkHallOfFame`.
- **Rimosso il limite dei primi 10 giorni del mese**: non tutti i dispositivi con login Firebase hanno anche l'AI configurata — ora, finché il mese precedente risulta mancante, la card viene generata a qualsiasi giorno del mese dal primo dispositivo idoneo (AI configurata + login Firebase) che apre l'app, con throttle di un tentativo al giorno.

### Recupero dati Maggio 2026 e migrazione formato
- Trovato: Hall of Fame di Maggio 2026 salvata in formato "legacy" (fame/shame/mese sciolti direttamente sul nodo del gruppo, invece che nidificati sotto la chiave del mese) — probabile residuo di una versione precedente al fix uid/id di v1.544. Coesisteva con Giugno 2026 già in formato corretto sullo stesso nodo gruppo.
- Aprile 2026: card mai generata a causa del bug uid/id (stessa causa del fix TrashTalk in v1.544, corretto solo dopo che la finestra di generazione retroattiva di Aprile era già passata) — dato perso, accettato consapevolmente da Alby.
- Generata manualmente la card di Giugno 2026 (via bottone "Rigenera" in Impostazioni).

### Inspector v5 — fix migrazione, visualizzazione, copia
- **Migrazione AI Metadata**: estesa per migrare davvero il formato legacy HoF (spostamento sotto la chiave-mese + aggiunta generatedAt/createdBy), non solo patchare i metadati mancanti in place come faceva prima. Guardie di sicurezza: si ferma se manca il campo `mese`, o se esiste già una chiave nidificata con lo stesso nome (conflitto, richiede intervento manuale).
- **Pagina Hall of Fame**: fix bug di visualizzazione — prima mostrava SOLO il formato legacy OPPURE SOLO le chiavi nidificate (alternativa esclusiva), nascondendo mesi validi se coesistevano entrambi i formati sullo stesso gruppo. Ora mostra sempre tutte le chiavi-mese nidificate, e in più segnala con un badge giallo "⚠️ Formato non standard" le eventuali card ancora in formato legacy, invece di nasconderle o normalizzarle silenziosamente.
- **Pagina Hall of Fame — tab "Corrente"/"Storico"**: aggiunte 2 tab (riusando la funzione `switchTab()` già esistente nell'Inspector). "📅 Corrente" mostra solo il mese più recente con la card completa; "📜 Storico" mostra tutti i mesi precedenti in tabella compatta (Mese/Fame/Shame/Generato il) con riga espandibile al click per i dettagli completi.
- **Bottone Copia** (JSON Grezzo, Audit ID, Test Suite): non funzionava quando l'Inspector viene aperto come file locale (`file://`), perché `navigator.clipboard` richiede un contesto sicuro (https/localhost) e il codice non gestiva il caso di API assente. Aggiunta funzione condivisa `copyToClipboard()` con ripiego automatico (execCommand legacy, poi prompt selezionabile come ultima risorsa).

---

## v1.617–v1.648 — 2026-06-29/07-01 — PNG Formazione, Import Giocatori, Fix Sistematici

### Contesto
Sessione che ha coperto: import giocatori da stagioni precedenti, fix sistematici p.id→p.uid, redesign completo del PNG formazione (logo, header, footer, watermark), aggiornamento icona PWA.

---

### Import Giocatore da Stagioni Precedenti (v1.622–v1.626)

- **v1.622** — FAB "+" → mini-menu: "➕ Nuovo giocatore" e "📦 Importa da stagioni precedenti". Modal con lista giocatori archiviati non presenti in stagione attuale, ordinati per soprannome, badge stagioni con presenze. Stesso UID per collegare automaticamente lo storico.
- **v1.623** — Fix critico: SyntaxError al caricamento — changelog con `items:[,date:` duplicato.
- **v1.624** — Fix critico: dichiarazione `openPlayerDetail` persa durante refactoring, doppio `};` in `shareFormationPNG`.
- **v1.625** — Fix critico: div apertura modal form giocatore persa durante `str_replace`, rompeva bilanciamento HTML e Vue mostrava `{{ }}` grezzi.
- **v1.626** — Fix critico: `const detailMatch = ref(null)` persa durante refactoring storico giocatore — `ReferenceError` bloccava tutto il `return {}` del setup.

### Fix Sistematici p.id → p.uid (v1.627)

- **v1.627** — Fix `playerFormHistory`: confrontava `pid` (id numerico) contro `squadraA`/`squadraB` che contengono uid → grafico forma mai visibile. Fix `detailPlayerFormHistory`: passava `.id` invece di `.uid`. Fix H2H: stesse chiamate con `.id`. Fix storico stagioni archiviate: campo `partite` non `matches`.

### Fix Commento AI Formazione + Indicatore (v1.628)

- **v1.628** — Fix: `generateFormationComment` controllava `currentGroup.geminiApiKey` invece di `settings.apiKey` → commento sempre algoritmico anche con API key configurata. Aggiunto indicatore "✨ commento AI" / "🤖 commento automatico" nel PNG e nel testo WhatsApp.

### PNG Formazione — Redesign Completo (v1.629–v1.648)

- **v1.629** — Header compatto: SQUADRE UFFICIALI + PER IL data stessa riga (centrato), ora+campo stessa riga. Rimossa pillola data/campo ridondante sotto i panel. Quote pareggio formula migliorata (`diffNorm = |probA-probB|*3`).
- **v1.630** — Fix DataCloneError import giocatore: Vue Proxy non clonabile da IndexedDB → `JSON.parse(JSON.stringify(p))`. PNG formazione: fix `QUOTE_Y` dinamico basato su righe reali commento. Aggiunto risultato previsto con tabellone stadio.
- **v1.631** — Logo ingrandito (occupa tutta altezza header), testi QUOTE SCOMMESSA e RISULTATO PIÙ PROBABILE più grandi.
- **v1.632** — Fix critico logo: il base64 embedded era corrotto (header PNG ok ma dati compressi troncati). Sostituito con logo ufficiale caricato da Alby. Giocatori con raggio adattivo allo spazio reale. Pattern decorativo leggero nei panel.
- **v1.633** — Rimosso bordo verde ridondante dal logo (aveva già il suo bordo arancione). VS spostato sopra le foto giocatori (z-order) con sfondo ellittico semitrasparente. Nomi lunghi a capo su 2 righe. Font cambiato da Arial Black a Segoe UI.
- **v1.634** — Logo ricreato con margine extra (crop non tagliava banner). Label quote su striscia nera con testo bianco. Tabellone risultato stadio con griglia LED.
- **v1.635** — Box quote scommessa con angoli arrotondati (`rrect`), striscia label arrotolata.
- **v1.636** — Fix mini-preview formazione: `.slice(0,6)` tagliava a 6 giocatori anche con 8v8/11v11.
- **v1.637** — Fix logo: cause cumulative trovate — `ctx.restore()` orfano che corrompeva stato canvas + clip circolare tagliava stelle. Watermark filigrana: emoji dal nome squadra (regex Unicode `\p{Emoji_Presentation}`) disegnata DOPO `drawPlayerGrid`.
- **v1.638** — Fix filigrana coperta da giocatori: era disegnata prima, i cerchi la coprivano. Spostata dopo con angolo basso-destra, 180px.
- **v1.639** — Fix filigrana ancora invisibile: spostata in angolo basso-destra piccolo dopo giocatori. Fix DEFINITIVO logo (dichiarato ma ancora non funzionante): `drawW/drawH` usate ma non definite nel nuovo codice.
- **v1.640** — Fix logo VERIFICATO con bounding box pixel numpy: centro contenuto era a (109.5, 120.5) invece di (110,110) — scostamento di 10.5px. Logo ricreato pre-centrato con margine 18%. Filigrana: stile watermark sticker, 180px, rotazione -0.45, angolo basso-destra.
- **v1.641** — Anteprima PNG ripulita: rimosso titolo e box testo WhatsApp visibile. Bottoni in griglia 2×2. Nuova icona PWA: sfondo verde lime `#A6FF4D`, logo centrato matematicamente (bounding box pixel), 192x512px.
- **v1.642** — Filigrana: 250px, spostata 60px verso centro, rotazione -0.4.
- **v1.643** — Fix critico logo VERO: trovato secondo `ctx.drawImage()` residuo che usava `drawW/drawH` non definite → ReferenceError silenzioso a metà blocco. Rimosso. Pannello footer scuro unico per commento+quote+risultato. Pill nome squadra ridisegnato.
- **v1.644** — Fix causa logo definitiva: `ctx.restore()` orfano (senza `save()` corrispondente) corrompeva lo stato Canvas, probabilmente riapplicando clip residui. Riscritto da zero senza clip circolare. Bottoni anteprima riordinati: Condividi (verde) + Scarica (arancio) sopra, Copia+Chiudi sotto.
- **v1.645** — Font header autoadattivi (titolo 36px, data 30px, nome 22px, ora/campo 27px). Logo VERIFICATO con rendering Puppeteer reale: corretto in Chrome headless.
- **v1.646** — Fix DEFINITIVO logo VERIFICATO: il secondo `ctx.drawImage()` residuo con `drawW/drawH` era ancora lì. Rimosso definitivamente. Dimensioni fisse dirette (110px). Verified visivamente con Puppeteer. Pill nome squadra: testo bianco con glow colorato (non testo colorato su sfondo). Nome file PNG include data partita + nomi squadre.
- **v1.647** — Font header autoadattivi con `fitFontSize()`: riducono automaticamente se lo spazio non basta. VS verde lime con contorno bianco. Footer ridistribuito proporzionalmente (32%/48%/20%), font dinamici senza tetti fissi, `FOOTER_H=520`.
- **v1.648** — Fix logo DEFINITIVO e VERIFICATO con Puppeteer (causa finale): il riflettore `fl2` (centrato a `W-40,80`, luminosità 95% bianco) "lavava" visivamente il logo. Fix: cerchio scuro pieno `rgba(8,10,18,0.85)` dietro il logo. Rimossi tetti massimi fissi su box quote e tabellone risultato. `manifest.json` ripristinato con campi originali (name, description, lang, categories) — solo icone cambiate.

---

### Icona PWA aggiornata (fuori versioning app)

- `manifest.json`: campi originali preservati (`name: "Amici FC – Il Calcetto Manager Definitivo"`, `description: "Dove i campioni nascono… e litigano!"`, `background_color: "#111118"`, `lang: "it"`, `categories: ["sports","utilities"]`, `orientation: "portrait-primary"`). Solo icone cambiate.
- `icons/icon-192.png`, `icons/icon-512.png`: sfondo verde lime, logo centrato matematicamente su bounding box pixel del contenuto reale con margine 18%.

## v1.593–v1.608 — 2026-06-27/28 — Restyling UI, Nuove Feature, Sync V3 Audit

### Contesto
Sessione lunga che ha coperto: restyling completo delle hero card, nuove feature (Assist Toggle, Infortunio, Fantasmi del Gol), refactoring schermata Statistiche, migrazione AI Metadata, e audit completo del Sync V3.

---

### Assist Toggle (v1.593–v1.594)

- **v1.593** — Assist Toggle per gruppo in Gestione Gruppi: quando OFF, esclude assist da tutti i prompt AI (TrashTalk `assist_oggi`, HoF `st.assist`, Soprannomi `assist`, Pronostico `ast`), dalla news item "top assist" (`_computeNewsItems`) e dalla card record personale assist (`_heroRawData`). Assist sempre visibili nell'app (inserimento, statistiche, storico). Tutorial card "Gli assist contano!" aggiunta al carousel iniziale. Campo `trackAssist: true` default retrocompatibile (assenza = ON).
- **v1.594** — Toggle ora salva anche `trackAssistSetAt` (timestamp) e `trackAssistSetBy` (email mascherata da localStorage `amicifc_fb_user`) su Firebase. Inspector: nuova card "⚙️ Impostazioni Gruppi" in Sync & Diagnostica — mostra stato toggle, timestamp e utente per ogni gruppo.

### Migrazione AI Metadata (Inspector)

- **Inspector** (nessun bump app) — Nuova voce "🤖 Migrazione AI Metadata" in Manutenzione Inspector (solo se loggati). Corregge il formato legacy delle card AI su Firebase: TrashTalk da array piatto a `{YYYYMMDD:{cards,generatedAt,createdBy}}`, HoF e Pronostico con `generatedAt`/`createdBy` mancanti. Eseguita con successo in produzione il 26/6/2026 (3 corretti, 0 errori).

### Restyling Hero Card (v1.595–v1.597)

- **v1.595** — (1) CSS `hc-label` unificata: `11px`, `letter-spacing:2.5px`, `uppercase`, `color:rgba(255,255,255,.6)` — tutti i titoli delle card usano questa classe, rimossi font-size inline diversi. (2) Watermark "AI" in background (`hc-ai-bg`) su TrashTalk, HoF, HoS, Pronostico, Soprannomi — rimosso badge "✨ AI" in alto a destra. (3) Emoji animate nelle card motivazionali: ⚽=spin, ⭐=pulse, 📺=shake, 🏆=bounce, 🦁=wobble. (4) Card "Voto più Alto" (`bestVote`): nuovo tipo con layout multi-giocatore dinamico (1 centrata / 2 affiancate / 3-4 griglia), gestione parimerito fino a 4, voto in box dorato. Logica `_computeNewsItems` aggiornata per estrarre tutti i giocatori col voto massimo.
- **v1.596** — Completamento uniformazione titoli: rimossi `font-size:13px` inline da `trend`, `cronaca`, `recap`; rimossi `font-size:11px` con `letter-spacing:2px` da `duel`, `story`, `dreamteam`, `ovr3`. Emoji animate completate: 🧠=pulse, 🔮=pulse, 🥅=shake, 😅=shake, 🚩=shake, ⏱️=bounce, 🌧️=bounce, 🏟️=wobble.
- **v1.597** — (1) Rimosso badge "✨ AI" overlay in alto a destra (era rimasto separato dal watermark). (2) Card H2H: layout centrato verticalmente, foto più grandi (72px), glow colorato rosso/blu, VS più visibile, ultimi risultati con bordo. (3) Silhouette generica come fallback `@error` su tutte le 24 immagini delle hero card (invece di nascondere l'elemento). (4) Glow dinamico sul bordo del carousel: colore cambia in base al tipo di card visibile (verde=trend, oro=bestVote/hallFame, rosso=trashTalk/h2hCard, arancio=duel, azzurro=recap).

### Statistiche Restyling (v1.598–v1.601)

- **v1.598** — (1) Rimosso carousel hero dalla schermata Statistiche. (2) Leader in evidenza per ogni tab con leader: foto grande, valore con glow nel colore del tab, nome e sub-testo. Computed `statsLeader` con colori e gradienti per tab. (3) Tab riordinati: Gol → Media Gol → Punti → Media Punti → Voti → Media Voto → UoM → H2H → Assist → Top Team → Autogol. (4) Nuovo tab "Media Voto" con colore dinamico verde/giallo/rosso. (5) Soglia minima Media Punti alzata da 3 a 10 partite. (6) Card Forma Recente: fix layout verticale — titolo in cima, box giocatori centrati. (7) Card Classifica Punti Totali aggiunta al carousel (sfondo blu, punta a tab Punti).
- **v1.599** — Fix critico: `</template>` mancante dopo il blocco `mediavoto` bloccava silenziosamente il mount Vue (schermata di caricamento infinita, nessun errore in console).
- **v1.600** — Fix label: card "CLASSIFICA PUNTI" nel carousel ora mostra punti totali; rinominata "MEDIA PUNTI/P" la card che mostra `mediaPunti`.

### Campo Infortunio + Inspector (v1.601–v1.604)

- **v1.601** — (1) Campo `infortunio` (testo libero) nel form giocatore — se valorizzato: badge 🏥 in alto a destra nella lista con bordo rosso, testo infortunio visibile nella scheda dettaglio senza aprire modifica, card hero stile croce rossa nel carousel. Giocatore rimane selezionabile nelle formazioni. (2) Inspector: commento AI (troncato a 200 caratteri) visibile nella card partita. Campo infortunio visibile nella card giocatore con testo.
- **v1.602** — Fix critico: struttura home persa (quick menu e ultime partite invisibili) — il template della card infortunio aveva perso i div di chiusura del carousel. Ripristinati i dot indicator e la struttura corretta.
- **v1.603** — (1) Fix Inspector: template string rotta in `renderMatches` — il bottone "✏️ Modifica" era fuori dal blocco `AUTH_TOKEN`, causando errore JS che bloccava `window.onload` e impediva la selezione del profilo DB. (2) Rimossa barra di avanzamento in alto nel carousel home — rimangono solo i dot indicator in basso.
- **v1.604** — (1) Badge infortunio: spostato in alto a destra nella lista giocatori (era in basso a destra), sfondo rosso solido con glow. Scheda dettaglio: badge su sfondo rosso pieno con testo bianco. (2) Card infortunio carousel: watermark 🏥 grande, bande rosse decorative in cima e fondo, colori bianco/rosso vivaci, foto in filtro grigio. (3) Dot indicators hero: fix su mobile — `left:8px;right:8px;justify-content:center;overflow:hidden` invece di `transform:translateX(-50%)` che causava sforamento. (4) Fix card "manca da 3 partite": usava `p.id` invece di `p.uid` nel confronto con le squadre Firebase — ora corretto.

### Fix p.id → p.uid (v1.605)

- **v1.605** — Fix streak vittorie (riga ex-12214): usava `p.id` (ID numerico IndexedDB locale) invece di `p.uid` (UUID stabile usato nelle squadre Firebase). Audit sistematico: i pattern `p.uid||String(p.id)` esistenti sono retrocompatibilità legittima, non bug. I soli due bug reali erano questi due confronti diretti con `p.id`.

### Card Fantasmi del Gol (v1.606)

- **v1.606** — Nuova card hero `fantasma`: lista dei giocatori con 5+ partite e 0 gol in stagione. Appare solo se ci sono almeno 2 fantasmi e almeno 8 partite stagionali. Sfondo viola scuro, foto in grigio, testo bonario. Ordinate per presenze decrescenti.

### Sync V3 — Audit e Fix (v1.607–v1.608)

- **v1.607** — *critical:true*. (1) Fix critico sw.js: ripristinata esclusione Firebase dalla cache SW (`firebasedatabase.app` e `firebaseio.com`) — causa principale della mancata sincronizzazione su PWA Chrome PC. Il cambio nome cache invalida automaticamente le vecchie cache con risposte Firebase intrappolate. (2) Fix syncFromCloud: aggiorna `trackAssist`/`trackAssistSetAt`/`trackAssistSetBy` sul gruppo locale al sync — prima questi campi venivano persi. (3) Fix syncToCloud TrashTalk: scrive nel formato nuovo `{YYYYMMDD:{cards,generatedAt,createdBy}}` invece dell'array piatto legacy. syncFromCloud aggiornato per leggere entrambi i formati (retrocompatibile con dati precedenti la migrazione).
- **v1.608** — (1) Audit Sync V3 completato: verifica sistematica di ogni punto di lettura/scrittura Firebase nell'app. Tutte le letture usano `_fbRead`/`_fbReadFromGroup` con `cache:'no-store'` o XHR (che bypassa il SW). Tutte le scritture sono PUT/PATCH non cachate. Nessun problema critico residuo. (2) fetch merge in `syncToCloud` (riga ex-11431) ora include il token auth — coerente con tutte le altre chiamate Firebase.

---

### Note Sync V3 — Architettura verificata
- **Polling**: 10 minuti — valore scelto per limitare traffico Firebase (5 utenti × 6 check/ora = 30 req/ora). Non ridurre senza valutare impatto su quota Firebase.
- **syncFromCloud usa XHR**: bypass intenzionale del SW per garantire dati freschi sempre.
- **checkSyncNeeded usa fetch con `cache:'no-store'`**: protezione doppia (SW esclude Firebase + browser non usa cache).
- **Test sul campo**: giovedì prossimo — flusso B inserisce partita → tutti vedono entro 10 min, PWA PC, trackAssist sync, TrashTalk formato corretto.

---

## v1.571–v1.592 — 2026-06-22/23 — Rilascio 6: Archiviazione Stagione + AI Cards
---

## v1.571–v1.592 — 2026-06-22/23 — Rilascio 6: Archiviazione Stagione + AI Cards

### Contesto
Ciclo di sviluppo lungo che ha coperto: completamento e verifica del Rilascio 6 (archiviazione stagione), numerosi bug fix emersi durante i test reali sul DB di test, e un ciclo di miglioramenti alle AI cards (timestamp Inspector, badge hero, fix flusso generazione).

---

### Archiviazione Stagione (v1.571–v1.585) — Rilascio 6 verificato

- **v1.571** — `--bg1` CSS non definita causava wizard archiviazione trasparente. Fix: aggiunta come alias di `--bg`.
- **v1.572** — ZIP giornale: ora usa `regenerateNewspaper` + `generateAndShareMatchPNG` (layout identico al giornale normale) invece di un Canvas custom. Genera PNG per tutte le partite, anche quelle senza PNG salvato.
- **v1.573** — Correzione: la funzione giornale era stata erroneamente riscritta in Canvas custom invece di riusare quella esistente. Ora usa correttamente le funzioni native.
- **v1.574** — Fix critico: DataCloneError (`[object Array] could not be cloned`) all'archiviazione. Causa: oggetti Vue Proxy non serializzabili da IndexedDB. Fix: `JSON.parse(JSON.stringify(...))` prima di ogni scrittura su Dexie.
- **v1.575** — Fix post-test: (1) `mediaPunti` non azzerata all'archiviazione — aggiunta a `statsZero`. (2) Stagioni archiviate non scaricate su nuovo dispositivo — `_pullArchivedSeasonsFromFirebase` usava gid Dexie locale come chiave Firebase; ora scansiona tutti i key e abbina per `groupNome`. (3) Nome nuova stagione non aggiornato nella UI senza reload — `currentGroup.value` ora aggiornato esplicitamente dopo `loadGroups()`. Aggiunto campo `groupNome` allo snapshot per abbinamento stabile tra dispositivi.
- **v1.576** — (1) Fix: dettaglio partita da stagione archiviata non si apriva — click bloccato. Ora apre in sola lettura con badge `📦 Stagione archiviata`. (2) Tutorial cards nel carosello hero quando stagione ha 0 partite. NOTA: implementate senza approvazione design (violazione Regola 16) — aggiunta Regola 17 sulle tutorial cards.
- **v1.577** — Fix crash: apostrofo in stringa Vue inline nel template HTML causava parse error e app non si avviava. Fix: dati tutorial cards spostati in costante JS `tutorialCards` fuori dal template. Fix CORS su `file://`: controllo aggiornamenti ora salta se protocollo è `file:`.
- **v1.578** — Fix crash: `</div>` duplicato nel modale detailMatch (str_replace aveva incluso il tag di chiusura nel new_str mentre era già nel file) rompeva struttura HTML e impediva a Vue di compilare il template → ReferenceError su `_heroAutoScroll`.
- **v1.579** — Tutorial cards spostate nel posto giusto: carosello hero (non nella lista partite). Ogni slide ha icona, titolo e testo. Scompaiono alla prima partita.
- **v1.580** — Fix: dettaglio partita da stagione archiviata mostrava UID invece di nomi per giocatori eliminati. Aggiunto `detailMatchPlayers` ref e `getPlayerForDetail()` che cerca prima nella lista dello snapshot archiviato.
- **v1.581** — Fix: `mediaPunti` (Pt/gara) con valore residuo per giocatori con 0 partite. Normalizzazione automatica in `loadGroupData`: se `partiteTotali=0` e `mediaPunti>0`, azzera in DB. Retroattivo per archivi pre-v1.575.
- **v1.582** — Fix: reimportare backup pre-archiviazione mostrava stagioni archiviate da test precedenti. `importData` ora sincronizza `archivedSeasons` dal backup (se il campo è presente, è autorevole — svuota locale e reimporta). Flag `_skipNextArchivedPull` sopprime il pull Firebase successivo. Toast import distingue "dati già presenti" da "N elementi importati".
- **v1.583** — Fix critico: dopo import backup i dati scomparivano "dopo un po'". Causa: `syncFromCloud` sovrascriveva il locale con Firebase (che aveva 0 partite dall'archiviazione precedente). Fix: `syncToCloud()` subito dopo import per allineare Firebase. Cancella anche le archivedSeasons su Firebase non presenti nel backup.
- **v1.584** — Fix: reimportare backup ripristinava giocatori/partite ma lasciava il nome stagione dell'ultima archiviazione. `importData` ora aggiorna le proprietà del gruppo (inclusa `stagione`) dal backup quando il gruppo esiste già.
- **v1.585** — Fix: (1) hero cards mostravano dati stantii dopo archiviazione (Folletto mancante, portiere titolare ecc.) — `_heroLaunched` non veniva resettato. Ora `_heroLaunched=false` + `_heroRawData=[]` + `nextTick(_heroLaunch)` dopo archiviazione. (2) Foto giocatori non visibili in statistiche/storico stagione archiviata — `getPlayerPhoto` non cercava in `db.playerPhotos` per giocatori eliminati. Aggiunta cache sincrona `playerPhotoCacheByUid` popolata da `_hydratePlayerPhotos`.

**✅ Rilascio 6 verificato da Alby il 23/6/2026** — tutti i check confermati.

---

### AI Cards (v1.586–v1.592) — Fix flusso generazione e miglioramenti Inspector

- **v1.586** — (1) Fix AI cards 0 quando flag valido ma localStorage vuoto (restore da backup, cambio browser): invalida il flag e forza reload da Firebase. (2) Inspector: timestamp (generato il / prossima gen / TTL residuo / modalità rinnovo) su HoF e Pronostico. Soprannomi: TTL header globale del set. Guard `if(!DB)` su tutte le viste AI.
- **v1.587** — (1) Badge `✨ AI` in alto a destra nelle hero cards AI (trashTalk, hallFame, hallShame, nickCard, pronoMini). (2) "Previsione Assurda" → "Previsione Assurda del Pendolino" con icona 🚆, sia in app che Inspector. (3) Fix hero carousel: watch su `aiCardsTrashTalk` e `aiPronostico` per aggiornare `_heroCards` immediatamente quando arrivano da Firebase, senza aspettare il prossimo ciclo sync. (4) Inspector Soprannomi: TTL globale del set + guard DB.
- **v1.588** — Fix max_tokens: Pronostico 600→1500 (retry a 2048), HoF 1200→1800 (retry a 2048). Risolve MAX_TOKENS su gruppi con molti giocatori.
- **v1.589** — Fix: Pronostico non si rigenerava mai automaticamente alla scadenza del TTL 7gg — era l'unica card AI senza auto-regen nell'init. Aggiunto check: se flag scaduto e partite presenti, `_generatePronostico()` in background.
- **v1.590** — (1) Fix doppio init AI: `loadGroupData` e `syncFromCloud` chiamavano entrambi `_scheduleInitAiCards` a 3s di distanza — il debounce non li filtrava. Aggiunto guard 30s (`_initAiCardsLastRun`). (2) Fix Pronostico MAX_TOKENS anche a 2048: `thinkingBudget:0` su tutte le chiamate Gemini per disabilitare thinking silenzioso che consumava il budget di output.
- **v1.591** — (1) Inspector: nuova tab "🤖 AI Status Dashboard" in cima alla sezione AI Cards — vista unificata con stato (✅/⚠️/❌), card su Firebase vs attesi, timestamp, TTL residuo, prossima gen, modalità rinnovo, `createdBy` offuscato per ogni tipo. (2) Campo `createdBy: email` aggiunto al salvataggio Firebase di tutti e 5 i punti di generazione AI (TrashTalk normale, TrashTalk forzato, HoF, Soprannomi, Pronostico). `obfuscateEmail()` helper nel Inspector.
- **v1.592** — Fix TrashTalk: controllo indipendente al termine dell'init che verifica se Firebase ha già un Trash Talk per la data dell'ultima partita locale. Se non c'è E l'utente ha API key, genera. Copre il caso "utente B inserisce partita senza API key — Alby apre app e genera il TT". Gira indipendentemente dal flag 3-giorni.

---

### Pending / Note per prossima sessione

- **Assist toggle**: aggiungere opzione per gruppo che esclude gli assist dai prompt AI e dalle hero card stat. Approvato da Alby, non implementato.
- **TrashTalk `generatedAt = —`**: struttura mista su Firebase (vecchio formato senza date key + nuovo con date key). Da pulire con migrazione.
- **Soprannomi mancanti** (7/19): quota Gemini esaurita durante test del 23/6. Si completeranno automaticamente al prossimo avvio.
- **Sync audit completo**: ogni punto che legge/scrive Firebase — richiesto dopo incidenti 18-20/6, non ancora eseguito sistematicamente.


## v1.570 — 2026-06-20 — Log diagnostico dettagliato per l'archiviazione

**Contesto**: Alby ha chiesto log più dettagliati in app e Inspector per poter verificare da solo, leggendo il log, se un'archiviazione o una cancellazione sono andate a buon fine — senza dover indovinare o fidarsi ciecamente.

- **`doArchiveStagione`**: ogni passaggio ora lascia una traccia esplicita in Impostazioni → Log di sistema — avvio, snapshot salvato in locale, snapshot scritto su Firebase, stagione rinominata, giocatori azzerati/eliminati (con conteggi), partite eliminate, pubblicazione su Firebase.
- **Verifica di rilettura reale**: dopo il push finale con `skipMerge=true`, l'app non si limita a fidarsi che la richiesta sia andata a buon fine — rilegge davvero da Firebase e conta le partite rimaste per quel gruppo. Zero partite → log di conferma esplicito. Partite ancora presenti → log di errore che invita a controllare con l'Inspector. Errore di rete durante il push → loggato chiaramente invece di essere inghiottito in silenzio (prima: `try { await syncToCloud(true); } catch(e) {}`, un anti-pattern che questo stesso progetto aveva già imparato essere pericoloso — vedi v1.560).
- **`_pushDeletionToCloud`** (cancellazione di una singola partita): controlla ora il valore di ritorno di `syncToCloud` invece di ignorarlo, e logga esplicitamente successo o fallimento della pubblicazione.
- **Inspector**: la vista principale "📁 Gruppi" mostra ora anche il conteggio delle stagioni archiviate per gruppo (con la stessa logica di attribuzione di `doFullBackup` — un solo gruppo attivo, attribuzione certa), così dopo un'archiviazione fatta dall'app basta premere "Connetti" per vedere subito il risultato, senza scavare nel JSON grezzo o nella sezione Backup.

**Nota di processo (20/6)**: durante la stesura di questo rilascio sono stati commessi e poi corretti diversi errori di editing — un tentativo di correzione automatica via espressione regolare mal scritta ha corrotto in modo sparso decine di righe non correlate nel file (concatenazioni di stringa trasformate in escape di apostrofo, e viceversa). L'errore è stato individuato grazie a `node --check` (che fallisce su qualunque corruzione che rompe la sintassi) e corretto riga per riga con verifica del contesto. La chiusura del capitolo è stata confermata non solo dalla sintassi valida, ma da un **diff completo contro l'ultima versione consegnata e già verificata da Alby (v1.569, 12/12 test PASS)** — le uniche differenze risultanti sono le modifiche di logging effettivamente volute, nessun residuo. Lezione per il futuro: mai usare sostituzioni regex ampie su un file di questa dimensione senza verificare subito dopo con un diff mirato, non solo con un controllo sintattico.

## Inspector — Profili DB (switch Produzione/Test) — 2026-06-20 (solo `firebase-inspector-v5.html`, nessun bump versione app)

**Contesto**: Alby ha chiesto un modo per cambiare facilmente DB nell'Inspector (produzione/test), con indicazione chiara di quale fosse attivo. Verificando come implementarlo è emerso un **bug di sicurezza preesistente, serio**: il campo URL visibile in pagina non controllava davvero tutte le operazioni.

- **🔴 Bug trovato**: esistevano due costanti fisse `FB_URL`/`FB_APIKEY`, sempre puntate sulla produzione, usate DIRETTAMENTE (bypassando il campo URL modificabile) da 6 funzioni: `forceGlobalSync`, `renderAudit`, `loadSyncVersion`, `doForceSyncGlobal`, **`doRestoreFromBackup`** (la più distruttiva di tutto l'Inspector — "SOVRASCRIVE TUTTO Firebase"), e `saveEditor`. Cambiare l'URL nel campo in cima alla pagina dava l'illusione di controllo, ma queste 6 funzioni avrebbero comunque silenziosamente operato su produzione. Le altre 9 funzioni (incluse `deleteEntireDB`, `doMigrate`, `doPhotoMigration` e altre) rispettavano già correttamente il campo.
- **Fix — sistema a profili nominati**: nuova struttura `DB_PROFILES` con due profili precompilati (🔴 Produzione, 🟢 Test), persistiti in localStorage, selezionabili da un dropdown. Eliminate per sempre le costanti fisse `FB_URL`/`FB_APIKEY` — ogni funzione ora legge da `getActiveDb()`, un'unica fonte di verità che calcola dal vivo il profilo corrispondente all'URL **effettivamente presente nel campo** (non un valore "agganciato" che potrebbe disallinearsi).
- **Banner sempre visibile**: nuova barra colorata in cima alla pagina — rosso acceso per produzione, verde per test, giallo "URL personalizzato" per qualunque URL non riconosciuto — aggiornata in tempo reale a ogni cambio di profilo o modifica manuale del campo.
- **Frizione extra sulla produzione**: `doRestoreFromBackup` e `deleteEntireDB` (le due operazioni più distruttive) ora mostrano il nome del profilo attivo nel messaggio di conferma, e se il profilo è produzione richiedono un secondo passaggio esplicito — digitare "PRODUZIONE" — prima di procedere. Sul DB di test, restano veloci (una sola conferma, come prima).
- **Avvio**: nessun default silenzioso — al primo utilizzo nessun DB è precompilato (il vecchio comportamento partiva già puntato su produzione). L'ultimo profilo usato viene ricordato per comodità nelle sessioni successive, sempre con il banner a renderlo esplicito.
- **Suite di test automatici**: non toccata, resta intenzionalmente isolata e bloccata sulle proprie credenziali di test (`TEST_CFG`) indipendentemente da quale profilo sia selezionato nell'interfaccia principale — già ben etichettata ("⚙️ Configurazione DB Test — Precompilato con TestAmiciFC").
- **🔴 Seconda scoperta, segnalata da Alby provando il sistema appena rilasciato**: cambiare profilo dal menu aggiornava banner e campo URL, ma NON cancellava i dati già mostrati a schermo — risultato, dopo aver caricato produzione e poi selezionato "test", lo schermo continuava a mostrare i dati di produzione sotto un banner verde "TEST". Stessa falla anche modificando l'URL a mano. Fix: estratta `clearStaleSessionData()`, condivisa tra il cambio da menu e la modifica manuale (quest'ultima attivata solo al termine della modifica — `onchange`, non a ogni carattere digitato) — cancella DB/GROUPS/PLAYERS/MATCHES/AI, il token di login attivo (un token valido per un progetto Firebase potrebbe non esserlo per un altro), e sostituisce lo schermo con un messaggio esplicito "profilo cambiato, premi Connetti". Se c'era già una sessione con dati caricati, viene chiesta conferma prima di scartarla — niente cancellazioni accidentali per un click sbagliato sul menu. Se la conferma viene annullata, il menu a tendina torna visivamente coerente con il profilo realmente attivo.
- **🔴 Terza scoperta, 21/6, segnalata ancora da Alby**: `clearStaleSessionData()` ripuliva i dati dentro `#main` ma dimenticava il **menu laterale** (`#sidebar`), un elemento DOM separato che mostra i conteggi di gruppi/giocatori/partite/AI cards — risultato, passando da Produzione a Test il menu a sinistra continuava a mostrare i numeri di produzione finché non si premeva di nuovo Connetti. Fix: aggiunta una chiamata a `buildSidebar()` dentro `clearStaleSessionData()`, così il menu si azzera insieme a tutto il resto. Stessa lezione di sempre — un pezzo di stato visualizzato in un punto diverso dello schermo è facile da dimenticare quando si scrive una funzione di pulizia, va cercato sistematicamente (vedi Regola d'Oro #14, ora ampliata).
- **Chiarimento, non un bug di sicurezza, 21/6**: dopo aver cambiato profilo e lanciato la Test Suite (che resta isolata, vedi sopra), Alby ha notato che "Sync" e "Pronostico" mostravano "Clicca prima Connetti" mentre "Audit" mostrava un report apparentemente pieno di dati con DB ancora vuoto. Causa: su 23 funzioni `render*` dell'Inspector, solo 2 (`renderPronostico`, `renderSyncTools`) avevano la guardia `if(!DB)` che blocca con un messaggio chiaro; `renderAudit` ne era priva e produceva comunque un report strutturato (righe ✅/info) anche con zero gruppi/giocatori/partite caricati — non sbagliato nei numeri (riportava correttamente zero), ma fuorviante a un primo sguardo. Aggiunta la stessa guardia anche a `renderAudit`. Le altre 20 viste senza guardia (Dashboard, Gruppi, Giocatori, ecc.) mostrano comunque "0" onestamente quando vuote, solo senza un messaggio esplicito — meno urgente, possibile estensione futura se Alby la richiede.
- **Quarta scoperta, 21/6**: importando il file JSON di test generato per il test reale di archiviazione, l'anteprima di `doRestoreFromBackup` mostrava "Giocatori: ? · Partite: ?" invece dei numeri reali — non un'importazione rotta (la logica reale legge correttamente `backup.groups[].players/matches`, sempre stata corretta), solo l'anteprima che calcolava i conteggi unicamente da `_stats` (assente nel file generato) o da `backup.players`/`backup.matches` a livello radice (formato piatto, non quello usato), senza mai guardare dentro `groups[]`. Vedere "?" in un messaggio che dice "SOVRASCRIVE TUTTO" non ispira fiducia a ragione. Fix: l'anteprima ora calcola i conteggi sommando dentro `groups[]` quando `_stats` manca, e mostra anche il numero di gruppi. Aggiornato anche lo script di generazione del JSON di test per includere `_stats` di default, per coerenza con il formato che l'Inspector produce nativamente — anche se ora non è più strettamente necessario, i dati restano identici (stesso seed).
- **Verifica sistematica completa, su richiesta esplicita di Alby ("controlla tutti i punti dell'inspector")**: censite tutte le 16 funzioni che fanno chiamate dirette a Firebase — confermato che le 9 storiche usano correttamente il campo URL, le 6 appena corrette usano `getActiveDb()` (che legge lo stesso campo, sempre fresco), nessuna fa più riferimento alla vecchia costante fissa. Censite anche le 47 chiamate della Test Suite — tutte esplicitamente parametrizzate con `TEST_CFG`, mai dipendenti da stato condiviso col selettore principale. Cercato ogni occorrenza letterale dell'URL/API key di produzione nel file: presenti SOLO nella definizione del profilo "Produzione", nessun residuo nascosto altrove.

## Inspector — Fix Test 11 — 2026-06-20 (solo `firebase-inspector-v5.html`, nessun bump versione app)

- **Bug**: eseguendo la suite completa, Test 11 falliva ("attesa 1 stagione archiviata, trovate 2"). Causa: Test 10 scrive una propria stagione archiviata in `amicifc/archivedSeasons/{gid}/...` e non la ripulisce alla fine; Test 11 conta TUTTE le stagioni archiviate presenti nel nodo (replica fedele di come si comporta `doFullBackup` reale con un solo gruppo attivo), quindi sommava il residuo di Test 10 alla propria. Non un bug della logica di backup reale — solo isolamento mancante tra due test eseguiti in sequenza sullo stesso DB di test condiviso.
- **Fix**: aggiunto `await cleanTestDB(token)` in testa a Test 11, così parte sempre da uno stato pulito indipendentemente da cosa è girato prima (sia in sequenza completa, sia lanciato da solo con "▶ Solo").
- Verificato che Test 12 sia già indipendente dall'ordine (sovrascrive sempre per intero il proprio path `amicifc/groups` via PUT) — nessuna modifica necessaria lì.

## v1.569 — 2026-06-20 — 🔴 FIX CRITICO: cancellazioni resuscitate dal merge

**Contesto**: Alby ha chiesto "ok quindi ora è archiviabile una stagione?" — nel ricontrollare con cura `doArchiveStagione` prima di rispondere di sì, è emerso che l'ultimo passo (cancella partite locali → `syncToCloud()`) avrebbe attivato la stessa logica di merge anti-conflitto appena rinforzata in v1.566, con un effetto collaterale non previsto.

- **Causa radice**: il merge "partite presenti solo su Firebase → aggiunte da un altro dispositivo" non sa distinguere "un altro dispositivo le ha aggiunte" da "questo dispositivo le ha appena cancellate di proposito". Risultato: subito dopo `doArchiveStagione` cancella le partite in locale e chiama `syncToCloud()`, il merge le avrebbe trovate ancora su Firebase, concluso che mancavano solo localmente, e rimesse dentro — sia in locale che su Firebase. L'archiviazione sarebbe sembrata riuscita (giocatori azzerati correttamente, quello passa per un'altra strada) ma le vecchie partite sarebbero rimaste tutte visibili nella nuova stagione.
- **Bug gemello, più ampio, scoperto nello stesso controllo**: `deleteMatch`/`confirmDeleteDo` (cancellazione di una singola partita, in ogni altro contesto dell'app) non pubblicavano MAI la cancellazione su Firebase — restava solo locale. Il prossimo sync per qualsiasi altro motivo (modifica di un giocatore, salvataggio di un'altra partita) avrebbe ritrovato la partita ancora su Firebase e l'avrebbe riportata indietro con lo stesso meccanismo. Bug preesistente, non introdotto in questa sessione — scoperto solo ora ripercorrendo la stessa logica per rispondere alla domanda di Alby sull'archiviazione.
- **Fix `syncToCloud`**: nuova firma `syncToCloud(skipMerge=false, excludeFromMerge=[])`. `skipMerge=true` salta l'intero blocco di merge (usato da `doArchiveStagione`, dove TUTTE le partite del gruppo sono state cancellate di proposito e l'operazione ha già passato backup obbligatorio + ZIP obbligatorio + conferma testuale — nessun'eccezione da proteggere). `excludeFromMerge` esclude solo UUID specifici dal merge "partite mancanti = aggiunte da altri", lasciando intatta la protezione per tutto il resto — usato da `deleteMatch`/`confirmDeleteDo`, che ora catturano il `matchUUID` prima di cancellare e pubblicano subito su Firebase escludendo solo quella partita. Una partita genuinamente nuova aggiunta da un altro dispositivo nel frattempo continua a essere correttamente integrata.
- **Nuovo Test 12 (Inspector)**: due scenari verificati contro Firebase di test reale nello stesso test — (A) archiviazione: 3 partite locali azzerate con `skipMerge=true`, verificato che restano a zero su Firebase, non resuscitate; (B) cancellazione singola: una partita cancellata con esclusione mirata resta cancellata, le altre due restano intatte, E una quarta partita scritta da un "altro dispositivo" simulato viene comunque correttamente integrata — prova che il fix non rompe la protezione generale.
- **Nota minore, non corretta in questo rilascio**: `deletePlayer` ha lo stesso ritardo di propagazione (cancellazione locale non immediatamente pubblicata), ma senza rischio di resurrezione attiva — il merge non ha logica analoga per i giocatori, quindi la cancellazione comunque si propaga correttamente al sync successivo, solo con un ritardo. Candidato per l'audit completo del sync, non urgente quanto i due fix sopra.
- `version.json` con `critical:true` per propagazione rapida, stessa logica delle versioni precedenti.
- **✅ CHIUSO — verificato da Alby, 20/6**: suite Inspector eseguita due volte contro Firebase di test reale. Prima esecuzione: Test 11 fallito per un problema di isolamento tra test (vedi voce "Inspector — Fix Test 11" sotto), non un bug della logica reale. Dopo il fix, seconda esecuzione: **12/12 PASS**. Capitolo chiuso secondo la regola del progetto: un capitolo si dichiara chiuso solo dopo un test eseguito davvero, non dopo che il codice "sembra corretto" (vedi Regola d'Oro #13 in REGOLE-PROGETTO.md).

## v1.568 — 2026-06-19 — Rilascio 6: Filtro Stagione (Stats + Storico)

- **Filtro stagione in Statistiche**: nuovo selettore (visibile solo se esistono stagioni archiviate) — "Stagione attuale" (default), "Carriera" (tutte le stagioni insieme), o una singola stagione passata. Cambia la *fonte dati* delle classifiche esistenti, non la struttura dei tab.
- **Architettura**: introdotti `statsSourcePlayers`/`statsSourceMatches` (computed che selezionano la fonte in base al filtro) e una famiglia parallela di classifiche `statsTopScorers`/`statsTopAssists`/`statsTopRated`/`statsTopUomoPartita`/`statsTopPoints`/`statsTopAvgPoints`/`statsTopOverall`/`statsTotalGoals`. Le classifiche ORIGINALI (`topScorers` ecc.) restano **intatte e sempre live**, perché condivise con la Home e con la generazione delle card AI — nessuna variabile reattiva live viene riusata con un flag di modalità, coerente col principio guida del progetto.
- **`h2hComputed` e `statsHeroData`** (esclusivi della schermata Stats) reindirizzati direttamente alla fonte filtrata, inclusi i selettori giocatore del tab H2H.
- **Funzioni condivise parametrizzate** (parametro opzionale, default = dato live, comportamento invariato per ogni chiamata esistente che non lo passa): `calcPlayerWins`, `calcCleanSheets`, `overallScore`, `buildTopFormation`, `playerFormHistory`. Permette al tab "Top Team" e al grafico forma del dettaglio giocatore di rispettare il filtro senza duplicare la logica.
- **`recomputeStats` refactorizzato**: la formula di aggregazione (somma vera, poi divide — mai una media ricostruita da un'altra media) è ora isolata in `_aggregateMatchStats`, condivisa con il nuovo aggregato Carriera. Stessa identica fonte per stagione corrente e Carriera, garanzia di non poter mai disallinearsi.
- **Carriera**: ricalcolata sempre al volo (mai salvata) sommando `statisticheGiocatori` di ogni partita di ogni stagione (passate + attuale), per `uid`. Identità (nome/ruolo/foto) presa dalla stagione più recente in cui il giocatore compare.
- **PNG condivisibile (`drawStatsCanvas`)**: ora legge dalle classifiche filtrate, così il PNG condiviso corrisponde a quanto visualizzato sullo schermo; aggiunta un'etichetta nel sottotitolo del PNG quando il filtro non è su "Stagione attuale" (es. "🏆 CARRIERA" o "📦 STAGIONE 2025/26"), perché altrimenti l'immagine condivisa sarebbe ambigua su quale periodo rappresenta.
- **Filtro stagione in Storico**: stesso meccanismo, senza l'opzione Carriera. Su una stagione archiviata le card partita perdono i bottoni di modifica/rigenerazione (PNG e foto non sopravvivono all'archiviazione) e diventano sola consultazione, con badge "📦 Sola lettura" — confermato con Alby prima di procedere.
- **Dettaglio giocatore in sola lettura**: `openPlayerDetail` ora accetta un flag `readOnly` opzionale — quando aperto da una classifica su stagione archiviata/Carriera, nasconde "✏️ Modifica" e "🗑️ Elimina" (dati congelati, non vanno toccati), mostrando un avviso al loro posto. Aggiunto anche un terzo parametro opzionale per la fonte partite, così il grafico "Andamento Forma" mostra l'andamento coerente con la stagione/Carriera selezionata invece di restare sempre sui dati live.

## Inspector — Rilascio 5 — 2026-06-19 (solo `firebase-inspector-v5.html`, nessun bump versione app)

- **Fix `doFullBackup`**: produceva tre liste piatte separate (`groups`/`players`/`matches`, tutti i gruppi insieme) invece del formato annidato per gruppo che `restoreFromBackup()` dell'app si aspetta — caricando un backup Inspector nell'app, l'import avveniva a ZERO record in silenzio (sembrava riuscito, non faceva nulla). Ora costruisce `groups[].{group,players,matches,archivedSeasons}`, raggruppando per nome gruppo (stesso meccanismo di matching già usato altrove nel progetto).
- **Fix `doRestoreFromBackup`**: `archivedSeasons` arriva nel backup annidata dentro ogni gruppo (comodo per l'export), ma su Firebase vive in un nodo separato (`archivedSeasons/{groupId}/{archivioId}`) — il restore ora la estrae correttamente prima di scrivere `groups` su Firebase, usando il `groupId` già presente in ogni snapshot. Backup vecchi (senza questa chiave) non causano una cancellazione: lo stato attuale viene letto e preservato, stesso principio già in uso per `playerPhotos`.
- **Nota**: `archivedSeasons` viene attribuita correttamente solo quando l'Inspector vede un solo gruppo attivo (il caso reale di oggi) — il `groupId` con cui sono chiavizzate su Firebase è un id locale Dexie del dispositivo che ha archiviato, non un identificativo stabile cross-device, quindi con più gruppi l'attribuzione non sarebbe affidabile. In quel caso vengono lasciate fuori dal backup e segnalate nel log, invece di indovinare.
- **Nuovo Test 11**: round-trip completo backup→restore isolato (non tocca lo stato globale di una sessione Inspector attiva) — verifica che il backup annidi correttamente `archivedSeasons` dentro il gruppo, che il restore la estragga nel nodo Firebase separato corretto, e che non resti mai annidata dentro `groups[]` dopo la scrittura reale su Firebase di test.

## v1.567 — 2026-06-19 — 🔴 FIX CRITICO CACHE (stesso giorno, secondo episodio)

**Contesto**: poche ore dopo il fix v1.566, Alby ha rifatto la modifica (nomi squadre + commento AI) su Android. Push riuscito e verificato su Firebase. Due minuti dopo, in locale su Android la modifica è di nuovo sparita — ma questa volta su Firebase i dati erano ancora corretti (confermato da Alby). Sintomo diverso da prima: non più Firebase corrotto, ma un dispositivo che si "auto-disallinea" da un Firebase che nel frattempo è giusto.

- **Causa radice trovata nel log in diretta**: `checkSyncNeeded()` ha registrato `⚠️ Timestamp locale corrotto (locale:12:10:47 > FB:08:32:07) — reset e sync` — due minuti DOPO un push completato con successo alle 12:10:47, la lettura di `lastModified` da Firebase restituiva ancora le 08:32:07 di quella mattina. La differenza superava la soglia di 1 ora prevista per la diagnosi "orologio locale corrotto", facendo scattare un reset forzato che ha riscaricato (da una fonte altrettanto stantia) la versione vecchia della partita, sovrascrivendo in locale la modifica appena fatta.
- **Causa di fondo — `sw.js` non riconosceva il dominio Firebase di questo progetto**: il Service Worker escludeva dalla cache offline solo gli URL contenenti `firebaseio.com` (il dominio storico/legacy di Firebase). Questo database però vive in regione `europe-west1`, con dominio `*.firebasedatabase.app` — una stringa che non contiene `firebaseio.com`. Risultato: ogni lettura da Firebase (incluse le chiamate leggere di `checkSyncNeeded` a `/syncVersion.json` e `/lastModified.json`, ed anche la lettura completa di `syncFromCloud`) cadeva nel ramo generico "cache-first" pensato per gli asset statici dell'app — la prima volta che un URL veniva richiesto, la risposta restava in cache e da quel momento veniva servita SEMPRE da lì, mai più dalla rete, indipendentemente da quante volte il dato reale su Firebase cambiasse nel frattempo.
- **Fix**: aggiunto `firebasedatabase.app` alla lista dei domini esclusi dalla cache in `sw.js` — ora ogni richiesta verso Firebase (qualunque regione) va sempre e solo in rete, mai in cache.
- **Pulizia cache vecchia**: il nome interno della cache è stato cambiato insieme al fix — l'evento `activate` del Service Worker cancella automaticamente ogni cache con nome diverso da quello corrente, quindi l'aggiornamento a questa versione elimina da solo tutte le risposte Firebase rimaste intrappolate prima del fix, senza bisogno di intervento manuale su ogni dispositivo.
- **Nota**: è plausibile che questo stesso bug abbia avuto un ruolo anche nell'incidente precedente (v1.566) — non c'è una prova diretta altrettanto netta per quel caso, ma il meccanismo è coerente. I due fix sono comunque complementari e restano entrambi necessari: v1.566 impedisce che un dispositivo con dati superati sovrascriva Firebase; v1.567 impedisce che un dispositivo legga dati superati da Firebase quando in realtà sono già aggiornati.
- `version.json` con `critical:true`, stessa logica di propagazione rapida di v1.566.

## v1.566 — 2026-06-19 — 🔴 FIX CRITICO DI SICUREZZA DATI

**Contesto**: incidente reale del 18-19/6 — una partita modificata da Alby (nomi squadre + commento AI) su Android è stata silenziosamente cancellata da Firebase, e la versione vecchia si è poi ripropagata su tutti i dispositivi tramite il normale download "Firebase è la bibbia". Diagnosi completa e timeline in REGOLE-PROGETTO.md, sezione "🔴 Incidente 18-19/6".

- **Fix strutturale — `syncToCloud()` ora risolve i conflitti per data, non per ordine di scrittura**: prima di questo fix, il merge pre-scrittura aggiungeva solo le partite mancanti in locale (`onlyOnFb`), ma per le partite già presenti su entrambi i lati vinceva sempre il contenuto locale, anche se più vecchio di quello su Firebase — un classico "last writer wins" senza confronto di merito. Ora, per ogni partita esistente su entrambi i lati, si confronta `updatedAt` e si tiene la versione più recente; se vince Firebase, il Dexie locale viene allineato di conseguenza, altrimenti il prossimo sync ripartirebbe dal dato locale stale.
- **Fix — `pending_sync` ora scade ovunque, non solo dentro `syncFromCloud`**: il flag "upload pendente" (impostato quando un push fallisce per errore di rete) veniva ricontrollato in tre punti — l'anti-wipe guard di `syncFromCloud`, il retry all'avvio app, il retry al ritorno online. Solo il primo aveva un controllo di età (2h). Gli altri due, se un flag restava lì per giorni o settimane da un blip di rete ormai dimenticato, riprovavano automaticamente e in silenzio a pubblicare su Firebase qualunque cosa quel dispositivo avesse in locale in quel momento — anche dati ormai superati. Estratto un helper condiviso `_isPendingSyncValid(gid)` usato ora in tutti e tre i punti.
- **Fix collaterale — `saveMatch()` ora imposta `updatedAt` alla creazione**: prima lo faceva solo `saveEditMatch()` (alla modifica). Senza questo campo sulle partite mai modificate, il confronto per data del punto 1 non aveva nulla da confrontare per loro.
- **`version.json` con `critical:true`** per questa versione — forza un aggiornamento silenzioso sui dispositivi non in primo piano, per propagare il fix il più in fretta possibile.
- Recupero dati: la partita persa è stata recuperata manualmente da un export "Esporta partite" fatto da Alby la mattina del 19/6 (prima dei resync distruttivi successivi), che conteneva ancora la versione corretta — confermato che l'export stesso funziona correttamente (il sospetto iniziale di un bug nell'export si è rivelato un problema del gestore file del telefono, non del codice).

## v1.565 — 2026-06-18

- **Pulizia codice orfano (Rilascio 4)**: rimosse `startNewSeason`, `confirmStartNewSeason` e le modali "NEW SEASON" e "SEASON ARCHIVE VIEWER" dal template — nessuna di queste era raggiungibile dall'UI (le ref `showNewSeasonModal` e `showSeasonArchive` non venivano mai impostate a `true` da nessun punto del codice). La logica corretta di inizio stagione è interamente nel wizard di Archivio Stagioni. Rimosse anche le ref `newSeasonName`, `showSeasonArchive` e tutte le voci dal `return` di `setup()`.

## v1.564 — 2026-06-18

- **Pull automatico delle stagioni archiviate da Firebase (fix multi-dispositivo)**: all'apertura di un gruppo con Firebase, `loadGroupData` lancia silenziosamente `_pullArchivedSeasonsFromFirebase` — una chiamata `?shallow=true` legge solo le chiavi degli snapshot presenti su Firebase, le confronta con `db.archivedSeasons` locale, e scarica solo gli snapshot effettivamente mancanti. In condizioni normali (già in sync) fa una sola piccola chiamata e non trasferisce nulla. Se il gruppo cambia durante il fetch, il ref locale non viene aggiornato (controllo `currentGroup.value?.id === gid` prima di scrivere i ref reattivi). Il pull è best-effort e silenzioso: eventuali errori di rete non bloccano né mostrano messaggi all'utente.
- Nuova funzione interna `_fbReadFromGroup(group, path, token, extraParams)` — speculare a `_fbWriteToGroup`, necessaria perché `_fbRead` esistente usa sempre `getFirebaseBase()` che assume il gruppo corrente, non un gruppo esplicito passato come parametro.
- Il conteggio "📦 Stagioni archiviate" in Gestione Gruppi e la lista nel modale "📚 Archivio Stagioni" ora riflettono i dati Firebase anche su dispositivi che non hanno eseguito l'archiviazione direttamente.

## v1.563 — 2026-06-18

- **Backup di sicurezza e ZIP giornale nel wizard (Rilascio 3 di 6)**: prima di poter confermare l'archiviazione, il wizard richiede due download obbligatori — un JSON di sicurezza completo del gruppo (riusa `doExport()`, lo stesso usato in Impostazioni → Esporta) e uno ZIP con le immagini delle partite della stagione. Il bottone "Conferma Archiviazione" resta disabilitato finché entrambi non sono stati scaricati almeno una volta in questa sessione del wizard.
- **`doExport()` ora include anche `archivedSeasons`**: l'export di un gruppo non si fermava più alla sola stagione corrente — ora porta con sé anche tutte le stagioni già archiviate in passato per quel gruppo. Anticipato dal Rilascio 5 originale dopo una discussione con Alby: un backup "completo" deve esserlo sempre, indipendentemente da dove viene invocato (wizard o Impostazioni), non solo nel caso specifico dell'archiviazione.
- **Fix `restoreFromBackup()`, due correzioni**: (1) il ripristino ora cancella e reimporta anche `db.archivedSeasons` del gruppo, non solo giocatori e partite; (2) il `matchUUID` delle partite ripristinate viene ora preservato com'era nel backup invece di essere sempre rigenerato — rigenerarlo avrebbe fatto perdere a Firebase il collegamento con le partite già esistenti, causando duplicati al sync successivo. Le snapshot delle stagioni archiviate non richiedono remapping di ID giocatore: sono record storici autosufficienti.
- Scope rimasto per il Rilascio 5: solo il fix del formato di `doFullBackup` nell'Inspector (percorso separato, multi-gruppo, lavora direttamente su Firebase — non coinvolto in questo flusso).
- Nuova libreria inlineata: JSZip 3.10.1 (stesso pattern delle altre librerie del progetto — nessun CDN esterno, tutto nel singolo file HTML).
- Nuova funzione `archiveDownloadZipGiornale()`: per ogni partita della stagione, estrae `pngRisultato` (PNG del giornale, non formazione/pagelle) e `fotoPartita`, le decodifica da base64 e le inserisce in uno ZIP nominato per data e ID breve della partita.
- Aggiunto parametro `silent` opzionale a `doExport()` per evitare un doppio toast quando viene richiamato da contesti che mostrano già un proprio messaggio di conferma specifico.

## v1.562 — 2026-06-18

- **Archivio Stagioni, meccanismo base (Rilascio 2 di 6)**: `doArchiveStagione` ora pulisce le immagini prima di salvare lo snapshot — via `foto` dai giocatori, via `pngFormazione`/`pngRisultato`/`pngPagelle`/`fotoPartita` dalle partite. Pulizia a lista nera (non whitelist): qualsiasi campo nuovo aggiunto in futuro ai giocatori o alle partite viene incluso automaticamente nello snapshot senza bisogno di modificare questa funzione.
- Nuova tabella Dexie `archivedSeasons` (versione 6 dello schema) e, per i gruppi con Firebase, nuovo nodo separato `archivedSeasons/{groupId}/{archivioId}` — scrittura singola e indipendente per ogni archiviazione, mai dentro il payload principale del gruppo che viene risincronizzato ad ogni minima modifica.
- Deprecato `group.archivioStagioni[]`: non viene più scritto. La schermata "📚 Archivio Stagioni" e il conteggio in "Gestione Gruppi" ora leggono dalla nuova tabella (il riepilogo completo con i 6 numeri a colpo d'occhio arriva nel Rilascio 6).
- Aggiunto Test 10 nell'Inspector: verifica che lo snapshot d'archivio non contenga immagini, che tutti gli altri campi (numerici e testuali) siano preservati correttamente, e che il payload live del gruppo non venga contaminato dall'archivio.

## v1.561 — 2026-06-17

- Corretta la card "GOAL TOTALI" della home: contava la somma dei gol personali dei giocatori (escludendo gli autogol), mentre ovunque altro nell'app "gol totali" significa la somma dei risultati delle partite (autogol compresi, perché contano comunque sul tabellone). I due numeri divergevano esattamente per quanti autogol c'erano stati in stagione. Ora la card usa la stessa formula del resto dell'app.
- Primo passo del lavoro su Archivio Stagioni: verifica di consistenza dei calcoli prima di costruire il riepilogo di stagione sopra di essi.

## v1.560 — 2026-06-17 (CRITICA)

- Scoperta durante un audit del sync multi-dispositivo: `syncToCloud()` non rilanciava mai i propri errori (li intercettava e basta, senza `throw`), quindi OGNI `try/catch` scritto attorno alle sue chiamate era codice morto — il flag `pending_sync` non veniva mai impostato in caso di fallimento reale, e i messaggi "upload pendente completato" comparivano anche quando l'upload era fallito
- `syncToCloud()` ora restituisce davvero true (successo) / false (fallimento) / null (nessuna credenziale — niente da ritentare), e pulisce da sé i flag pendenti di tutti i gruppi locali quando l'upload riesce
- Nuova guardia anti-wipe in `syncFromCloud()`: prima di cancellare e reimportare il locale da Firebase, controlla se c'è un salvataggio non ancora confermato (scope per Firebase URL, con fallback di 2 ore per flag residui) e tenta di pusharlo per primo — se il push fallisce, salta il download invece di distruggere dati locali non ancora sincronizzati. `force=true` (reset admin) bypassa volutamente questa protezione
- Nuova funzione condivisa `syncToCloudWithRetry()` (retry automatico fino a 3 tentativi + flag pendente) usata sia da `saveMatch` che da `saveEditMatch` — prima, correggere una partita esistente non aveva NESSUNA rete di sicurezza in caso di fallimento del push
- Corretti altri due punti con lo stesso bug (blocco "sync pendente" all'avvio, listener `online`): mostravano sempre un messaggio di successo indipendentemente dall'esito reale
- Aggiunto Test 9 nell'Inspector per validare l'invariante "nessuna perdita dati" nella race tra salvataggio pendente e scrittura concorrente di un altro dispositivo
- Rimossa dal toast di blocco cancellazione giocatore la frase "Archivia la stagione per liberarlo" (l'Archivio Stagioni non è ancora completo)

## v1.559 — 2026-06-16

- Nuovo: blocco cancellazione giocatore con presenze nella stagione corrente
- Un giocatore con almeno 1 partita giocata non può essere eliminato (evita "buchi" in formazioni/statistiche/PNG)
- Compatibile con Archivio Stagioni: dopo un'archiviazione, il giocatore torna eliminabile se non ha più partite nella nuova stagione

## v1.558 — 2026-06-16

- Pulizia: tolto il log "Tracking dispositivo: HTTP 200" ad ogni sync riuscito — restava solo per debug
- Il tracking dispositivi resta attivo e silenzioso; un log appare solo se davvero fallisce

## v1.557 — 2026-06-16

- Fix CRITICO tracking dispositivi: HTTP 401 — il blocco usava fbIdToken.value diretto invece di getValidToken(), quindi non rinnovava un token scaduto prima di scrivere
- Ora usa getValidToken() come syncToCloud — rinnovo automatico se il token è scaduto

## v1.556 — 2026-06-16

- Privacy: email nel tracking dispositivi ora offuscata (es. "al***@gmail.com") — il nodo è leggibile senza autenticazione
- Aggiunto log diagnostico per capire perché il tracking non appariva su Inspector (HTTP status o motivo del salto)

## v1.555 — 2026-06-16

- Fix: tracking versioni dispositivi (v1.554) scriveva solo durante syncToCloud (upload) — se non salvavi nulla, il dispositivo non veniva mai registrato
- Spostato in checkSyncNeeded: ora si registra ad ogni controllo periodico/avvio, anche senza modifiche da salvare

## v1.554 — 2026-06-16

- Nuovo: tracking versioni dispositivi — ogni sync (solo utenti con login) scrive versione/email/ultimo accesso su deviceVersions/{deviceId}
- Utile per verificare prima di operazioni critiche chi è davvero aggiornato, senza chiedere manualmente

## v1.553 — 2026-06-16

- Fix: card a rotazione temporale (Identikit AI, Pronostico, Record, Forma, H2H) restavano "congelate" sugli stessi 3 elementi anche per ore
- Causa: Date.now() non è reattivo in Vue — il carosello si aggiornava solo quando cambiavano i dati, non col passare del tempo
- Nuovo refresh periodico ogni 45 minuti per far girare davvero queste card nel tempo
- Segnalato da Alby: "vedo sempre Ruud, Diego, Dani, Alby nell'Identikit AI anche dopo ore"

## v1.552 — 2026-06-16 (CRITICA)

- Fix CRITICO: il fix precedente (v1.551) rimetteva tutte le foto nel payload principale, vanificando il risparmio banda (payload tornato a 850KB)
- syncToCloud ora usa PATCH invece di PUT — scrive solo le chiavi del payload, lasciando playerPhotos intatto su Firebase senza doverlo rileggere/riscrivere ogni volta
- Payload principale tornato leggero (~80KB) mantenendo comunque la protezione contro la cancellazione di playerPhotos

## v1.551 — 2026-06-16 (CRITICA)

- Fix CRITICO: syncToCloud non includeva playerPhotos nel payload — ogni upload cancellava tutte le foto già migrate, lasciando solo quelle modificate in quella sessione
- Ora il payload fonde sempre playerPhotos esistenti su Firebase con eventuali nuovi upload
- Le foto in cache locale verranno ri-uploadate automaticamente al prossimo sync se mancanti su Firebase
- Scoperto dopo un test reale: caricata 1 foto, le altre 17 già migrate sono scomparse da Firebase (rimaste in cache locale, recuperabili)

## v1.550 — 2026-06-16 (CRITICA)

- Fix CRITICO: syncToCloud non riscriveva playerPhotosMigrated nel payload — ogni sync cancellava il flag
- Ora il flag viene sempre preservato/riscritto correttamente ad ogni upload
- Bug scoperto dopo la migrazione del 15/6: le foto restavano correttamente in playerPhotos/, ma il flag che dice all'app "comportati in modalità leggera" veniva perso al primo salvataggio successivo
- Necessario anche un intervento via Inspector per "riaccendere" il flag su Firebase (lo stato attuale era già spento)

## v1.549 — 2026-06-15 (CRITICA)

- Sync v2 (fase 1, retrocompatibile): nuova tabella locale playerPhotos, foto idratate per uid
- syncFromCloud legge anche playerPhotos/{uid} su Firebase come fallback se la foto non è più inline
- syncToCloud: comportamento INVARIATO finché Firebase non ha playerPhotosMigrated=true (foto ancora nel payload)
- Quando playerPhotosMigrated=true: payload senza foto, upload separato solo delle foto cambiate su playerPhotos/{uid}
- Nuovo bottone "Scarica (senza foto)" nella sezione Firebase del gruppo
- Cancellazione giocatore: rimuove anche playerPhotos/{uid} locale e su Firebase (no foto orfane)
- Marcata critical:true — necessaria su tutti i dispositivi prima della migrazione foto via Inspector (prevista domani)

## v1.548 — 2026-06-15

- Nuovo: sistema aggiornamenti critici/non-critici — version.json supporta "critical" e "highlights"
- Aggiornamenti critici: se app in background, reload automatico silenzioso + toast riassuntivo al ritorno
- Aggiornamenti critici: se app attiva, banner non chiudibile, si applica al passaggio in background
- Banner aggiornamento ridisegnato: compatto (2 righe), glow pulsante (lime=normale, rosso=critico), sezione "Cosa è cambiato?" espandibile con novità in sintesi

## v1.547 — 2026-06-15

- Fix CRITICO: card "Marcatori ultima partita" mostrava sempre "?" — stesso bug uid/id (x.id vs s.playerId)
- Nuova card dedicata "newsGoals": Marcatori ultima partita ridisegnata con pallone animato, sfondo a tema campo, elenco verticale con foto/nome/gol

## v1.546 — 2026-06-14

- Fix CRITICO: aiPronostico non veniva mai caricato da localStorage all'avvio (a differenza di TrashTalk/HoF/Soprannomi) — card pronostico invisibile se il sync completo non scattava
- Fix: aggiunto retroactive flag-set per pronostico in init AI cards, come per le altre 3 card

## v1.545 — 2026-06-14

- Fix CRITICO: card Pronostico non appariva mai se Trash Talk era vuoto (condizione errata)
- Pronostico ridisegnato: 4 mini-card separate (Primo Gol, MVP Previsto, Disastro Annunciato, Previsione Assurda)
- Pronostico: le 4 mini-card ruotano a coppie casuali ogni 30 min, con foto giocatore e colori dedicati

## v1.544 — 2026-06-14

- Fix CRITICO: Trash Talk confrontava playerId (uid) con id Dexie — profili giocatori sempre vuoti, AI generava senza dati reali
- Fix CRITICO: Hall of Fame stesso bug uid/id — statsMap sempre vuota, nessuna card generata
- Zona Pericolo: ogni card AI (Trash Talk, Hall of Fame, Soprannomi, Pronostico) ora ha 2 azioni separate — "Rigenera" (solo se mancante/scaduto) e "Azzera e Rigenera" (sempre da zero)
- Fix: "Rigenera Soprannomi" non azzera più i soprannomi esistenti — genera solo quelli mancanti o scaduti

## v1.543 — 2026-06-14

- Squadra Perfetta -> "Squadra Perfetta al Momento": ora basata su media punti ultime 5 presenze (min 4 partite), non più su media storica totale
- Nuovo: file CHANGELOG.md e REGOLE-PROGETTO.md per documentazione esterna del progetto

## v1.542 — 2026-06-14

- Fix grafica: card "Forma Recente" e "Testa a Testa" ora partono dall'alto
- Fix CRITICO: Trending Ora confrontava id Dexie invece di uid — valori sempre a 0
- Fix: Trending Ora ora richiede presenza in almeno 3 ultime partite (no più giocatori marginali)
- Fix CRITICO: Sfida della Settimana e Rivalità Reale — confronti squadraA/B con uid invece di id
- Fix: streak Top Scorer e card Crisi/Pareggio/Guascone — confronti con uid invece di id
- Manutenzione: changelog in-app ridotto alle ultime 15 versioni (38KB -> 2.7KB)
- Nuovo: file CHANGELOG.md e REGOLE-PROGETTO.md per documentazione esterna

## v1.541 — 2026-06-14

- Soprannomi: soglia rigenerazione abbassata da 5 a 4 partite (~1 mese)
- Fix: toggle Tutorial ora visibile nel Manuale del Campetto

## v1.540 — 2026-06-14

- Soprannomi AI: prompt arricchito con piede preferito, descrizione/qualità, autogol, rigori, punti medi
- Campi rinominati senza abbreviazioni (partite_giocate invece di "g") per evitare ambiguità AI

## v1.539 — 2026-06-14

- Soprannomi: log batch mostra "Nome → Soprannome" per verifica immediata dei match

## v1.538 — 2026-06-14

- Fix definitivo soprannomi: prompt usa indice numerico 1-4 invece di UUID — gli UUID confondevano gemini sotto stress token
- Match rigoroso: se il numero non è valido, il soprannome viene scartato (non più assegnato a caso)

## v1.537 — 2026-06-14

- Nuovo: pulsante Esporta UID Giocatori in Zona Pericolo (debug, zero token)
- Rimosso check uid pre-generazione (sostituito da export)

## v1.536 — 2026-06-14

- Debug: controllo giocatori senza uid prima di generare soprannomi

## v1.535 — 2026-06-14

- Fix CRITICO soprannomi: AI a volte inventa id non corrispondenti — ora fallback per posizione nel batch
- Causa trovata: gemini-2.5-flash-lite sotto stress token ritorna UUID casuali invece degli id reali

## v1.534 — 2026-06-14

- Debug: log quando AI ritorna un id che non matcha nessun giocatore del batch

## v1.533 — 2026-06-14

- Debug: log conteggio chiavi updated dopo ogni batch

## v1.532 — 2026-06-14

- Debug: log per ogni chiave aggiunta a updated nei soprannomi

## v1.531 — 2026-06-14

- Debug: log diagnostico per capire perché sync post-nicks non parte

## v1.530 — 2026-06-14

- Fix critico: modal-box, modal-header, modal-close non avevano CSS — log apparivano trasparenti
- Fix: modal Log, Invia Formazione e Ricevi Formazione ora hanno box visibile e centrato

## v1.529 — 2026-06-14

- Fix: Manuale del Campetto ora si espande (manualeExpanded nel return)
- UI: Generazione AI Cards riprogettata — card singole con stato e pulsante

## v1.528 — 2026-06-13

- Fix: nextTick prima di syncToCloud post-nicks — soprannomi sempre nel payload

## v1.527 — 2026-06-13

- Fix soprannomi: cerca in locale → localStorage → Firebase path dedicato

## v1.526 — 2026-06-13

- Fix urgente: rimosso sync forzato su foto mancanti che causava loop infinito

## v1.525 — 2026-06-13

- Diagnostica: log foto importate da Firebase durante syncFromCloud

## v1.524 — 2026-06-13

- Fix: sync forzato se foto o soprannomi mancanti — recupero automatico
- Fix: soprannomi aggiornati da Firebase durante syncFromCloud con log

## v1.523 — 2026-06-13

- ROLLBACK: foto sempre nel payload — nessun hash check che causava foto vuote

## v1.522 — 2026-06-13

- Fix critico: soprannomi sempre inclusi nel payload Firebase
- Fallback: se locali vuoti, legge soprannomi dal path dedicato Firebase
- Log: conta soprannomi inclusi in ogni upload

## v1.521 — 2026-06-13

- Fix foto: hash check funzionante — foto escluse dal payload se non cambiate
- Fix syncFromCloud: preserva foto locale quando riceve _hasFoto=true
- Log upload: mostra foto nuove vs foto cache

## v1.520 — 2026-06-13

- Fix critico: syncToCloud dopo rigenerazione soprannomi e pronostico
- Tutti i dispositivi ricevono le nuove card AI al prossimo sync

## v1.519 — 2026-06-13

- Fix: Manuale del Campetto ora si espande (manualeExpanded dichiarato)
- Fix: box info Pronostico visibile in Zona Pericolo

## v1.518 — 2026-06-13

- Fix: syncToCloud include aiCards locali (pronostico, trashTalk, HoF, soprannomi)
- Fix: syncFromCloud aggiorna aiCards locali dal payload Firebase
- Ora le card AI si propagano su tutti i dispositivi come partite e giocatori

## v1.517 — 2026-06-13

- Fix: Manuale del Campetto visibile nelle impostazioni — Tutorial spostato qui
- UI: box info stato Pronostico in Zona Pericolo
- Fix: cardId univoco per card AI Pronostico

## v1.516 — 2026-06-13

- Nuovo: 📖 Manuale del Campetto nelle impostazioni con elenco tutte le card
- Fix: Rigenera Soprannomi ora svuota tutto e rigenera davvero
- Nuovo: 🔮 Card AI Pronostico Prossima Partita (ogni 7 giorni)
- Nuovo: pulsante Rigenera Pronostico in Zona Pericolo

## v1.515 — 2026-06-12

- Fix critico: PNG formazioni esclusi dal payload Firebase (riducono da 17MB a ~200KB)
- I PNG vengono rigenerati localmente — non servono su Firebase

## v1.514 — 2026-06-12

- Diagnostica: log dimensione payload e numero foto incluse in upload
- Diagnostica: verifica foto dopo ogni sync completo

## v1.513 — 2026-06-12

- Fix definitivo foto: incluse nel payload principale Firebase
- Hash check locale per non ricaricare foto non cambiate
- Rimosso sistema /playerFotos separato — causa di tutti i problemi foto
- syncFromCloud scarica foto con il payload normale — zero codice extra

## v1.512 — 2026-06-12

- ROLLBACK URGENTE: rimossa _downloadMissingPhotos che cancellava i dati locali

## v1.511 — 2026-06-12

- Fix: _downloadMissingPhotos pulisce tutti i flag e forza sync completo se mancano foto

## v1.510 — 2026-06-12

- Fix definitivo foto: le foto restano nel payload Firebase principale
- Rimosso path /playerFotos separato che non veniva mai popolato
- syncFromCloud ora recupera le foto direttamente dal campo foto del giocatore

## v1.509 — 2026-06-12

- Diagnostica: log dettagliato per ogni foto — HTTP status e risposta Firebase

## v1.508 — 2026-06-12

- Tool: pulsante forza re-upload foto in Zona Pericolo
- Fix: log upload foto con esito per diagnosi

## v1.507 — 2026-06-12

- Fix: pulizia flag foto legacy amicifc_foto_checked_ ad ogni avvio
- Fix: usa nuova chiave amicifc_foto_ per tutti i check

## v1.506 — 2026-06-12

- Fix definitivo foto: distingue assenza confermata da errore rete
- Flag absent = Firebase conferma nessuna foto (non riprova)
- Nessun flag = da verificare (riprova ad ogni avvio finché non riesce)

## v1.505 — 2026-06-12

- Diagnostica: log dettagliato foto per trovare il problema

## v1.504 — 2026-06-12

- Fix foto: flag localStorage per ogni giocatore — scarica solo se non già verificato
- Zero fetch inutili: giocatori senza foto vengono verificati una sola volta

## v1.503 — 2026-06-12

- Fix definitivo foto: download separato dal sync — scarica sempre le foto mancanti
- Foto scaricate sia all avvio che dopo ogni sync completo

## v1.502 — 2026-06-12

- Fix foto: scarica sempre da Firebase per ogni uid — non dipende da _hasFoto

## v1.501 — 2026-06-12

- Fix: sync errori ora visibili nel log — debuggabile
- Fix: foto download semplificato e con log errori per diagnosi

## v1.500 — 2026-06-12

- Fix: foto giocatori scaricate con auth token — visibili dopo sync
- Fix: foto skip logic corretta con flag _hasFoto
- Fix: uomoPartita salva uid oltre al nome — consistente tra dispositivi

## v1.499 — 2026-06-12

- Fix: auto-reset localSyncTs se corrotto (locale > Firebase di più di 1 ora)

## v1.498 — 2026-06-12

- Fix critico: localSyncTs aggiornato con timestamp Firebase (non Date.now()) dopo sync
- Fix: debounce checkSyncNeeded persistente su localStorage — sopravvive ai reload

## v1.497 — 2026-06-12

- Fix: debounce 60s su checkSyncNeeded — evita 4 check in rapida successione

## v1.496 — 2026-06-12

- Fix CRITICO: checkSyncNeeded leggeva shallow=true che dava true invece dei valori reali
- Fix: lastModified e syncVersion ora letti direttamente — sync funziona correttamente
- Questo era il motivo per cui la partita non arrivava agli altri dispositivi

## v1.495 — 2026-06-12

- Fix critico: checkSyncNeeded ora logga sempre nel log app — visibile cosa succede
- Fix: startup sync logga errori nel log invece di solo console.warn
- Fix: checkSyncNeeded con tolleranza 30s per differenze di clock tra dispositivi
- Fix: log timestamp FB vs locale per diagnosi problemi sync

## v1.494 — 2026-06-11

- Fix: formazione manuale usa solo uid — coerente con architettura UUID
- Rimosso fallback su p.id — tutti i giocatori hanno uid garantito dalla migrazione Dexie

## v1.493 — 2026-06-11

- Fix: formazione manuale mostra i giocatori selezionati — usava id invece di uid

## v1.492 — 2026-06-11

- Fix: formazione manuale — pulsanti A/B si colorano correttamente (uid invece di id)
- Fix: autogol visualizzati nella squadra corretta nel riepilogo SBS

## v1.491 — 2026-06-11

- Fix: watch _heroRawData ripristinato nel posto corretto — hero si aggiorna dopo sync

## v1.490 — 2026-06-11

- Fix: rigoriParati e rigoriSbagliati ora salvati correttamente in saveMatch

## v1.489 — 2026-06-11

- Fix: utente senza credenziali scrittura non entra in loop pending_sync
- Fix: merge partite concorrenti in syncToCloud — nessuna perdita dati

## v1.488 — 2026-06-09

- Fix Caso 4: retry automatico sync con backoff (3 tentativi, 5/10/15s)
- Fix Caso 6: merge partite concorrenti — nessuna perdita di dati tra utenti
- Fix Caso 7: utente senza token non entra in loop infinito pending_sync

## v1.487 — 2026-06-09

- Fix Caso 3: al ritorno online carica automaticamente partite salvate offline
- Fix Caso 2: token rinnovato silenziosamente — log non più allarmante
- Fix: pending sync verificato sia all avvio che al ritorno online con toast conferma

## v1.486 — 2026-06-09

- Fix PNG: punteggio previsto colorato — gol squadra B arancio, gol squadra A blu

## v1.485 — 2026-06-09

- Fix PNG: nomi squadre su 3 righe sotto le quote (NomeB / score / NomeA)
- Fix PNG: commento risultato 28px bold — leggibile
- UI PNG: glow fluo arancio sul box squadra B, blu sul box squadra A

## v1.484 — 2026-06-09

- Fix: PNG formazioni — campo ridotto, quote scommessa più grandi (58px), commento 24px leggibile
- Fix: marcatori recap usa uid con fallback nome

## v1.483 — 2026-06-09

- Nuovo: 7 nuove hero card — Record, Forma, Anniversary, Bilancia, Classifica Gol, Classifica Punti, H2H
- Seed 30min per varietà massima nel carosello
- Ordine carosello preservato: ovr3/nick1/rest/nick2/rest/nick3

## v1.482 — 2026-06-09

- Fix: testo AI nella card news completo — rimossa troncatura a 120 caratteri

## v1.481 — 2026-06-09

- Fix definitivo: scroll testo hero card via scrollTop — il testo scorre completamente

## v1.480 — 2026-06-09

- Fix: card news testo non più troncato — scroll automatico

## v1.479 — 2026-06-09

- Nuovo: sistema tipografico unificato per tutte le hero card
- Nuovo: scroll automatico testo — 3s fermo poi una riga ogni 2s
- Fix definitivo: font uguale in tutte le card — hc-body 14px, hc-title 17px, hc-name 20px

## v1.478 — 2026-06-09

- Fix definitivo: Identikit AI usa classi CSS con !important — funziona davvero

## v1.477 — 2026-06-09

- Fix definitivo: Identikit AI font-size con !important — nessun override CSS possibile

## v1.476 — 2026-06-09

- Fix: Identikit AI font adattivo via Vue (no DOM) — testo bianco e verde stessa dimensione

## v1.475 — 2026-06-09

- UI: Identikit AI testo verde stesso font del testo bianco

## v1.474 — 2026-06-09

- Fix: Identikit AI testo verde (motivazione) scala con stesso font del testo principale

## v1.473 — 2026-06-09

- Fix: Identikit AI font auto-fit — parte da 17px e si riduce solo se necessario

## v1.472 — 2026-06-09

- Fix: Rivivi la Partita — marcatori mostrano nome corretto (uid invece di id)
- Fix: Dream Team ruota ogni giorno con seed giornaliero
- Fix: Rivali e Affinità usano uid per trovare i giocatori
- Fix: Identikit AI — testo parte dall alto del box con font adattivo migliorato

## v1.471 — 2026-06-09

- Fix: watch _heroRawData spostato dopo dichiarazione — app torna a partire
- Fix: confirmDeleteModal ref aggiunto

## v1.470 — 2026-06-09

- Fix: hero card si aggiornano automaticamente quando cambiano i dati (sync, nuova partita)
- Fix: duel e story mostrano giocatori aggiornati invece dei primi al lancio

## v1.469 — 2026-06-09

- Fix: card AI visibili nella home — hero aspetta _initAiCards prima di costruire le slide
- Fix: se le slide sono vuote riprova dopo 1s

## v1.468 — 2026-06-09

- Fix: Rig.Parato e Rig.Sbag non escono dallo schermo in SBS

## v1.467 — 2026-06-09

- Fix: card Statistiche OVERALL mostra OVR corretto (es 82) invece di mediaPunti (es 1.3)

## v1.466 — 2026-06-09

- Fix: OVR hero card usa topOverall computed — valori corretti (es. 82 non 1.3)
- UI: SBS spazio tra nome squadra/nav/foto

## v1.465 — 2026-06-09

- UI: SBS spaziatura verticale tra blocchi voto/gol/assist
- Fix: OVR hero card mostra valore corretto (no NaN, pMaxOvr minimo 8)

## v1.464 — 2026-06-09

- UI: SBS schermata giocatore riorganizzata — NomeSquadra/Nav/Foto/Nome/Voto/Gol/Assist+OG/RP+RS
- UI: tema chiaro aggiornato con sfondo verde tenue #EBF6EB

## v1.463 — 2026-06-09

- Fix CRITICO: modalità classica non mostra più il riepilogo SBS
- Fix: OG/RP/RS in SBS su layout a righe separate — tutto visibile
- Fix: saveMatch resetta stato SBS correttamente

## v1.462 — 2026-06-08

- Fix: scroll in cima funzionante quando si passa a step 2

## v1.461 — 2026-06-08

- Fix: scroll in cima quando si passa a step 2
- Fix: UoM duplicato rimosso dal riepilogo SBS
- Fix: indietro da riepilogo SBS torna all ultimo giocatore
- Fix: step 2 via SBS non mostra UoM (gia selezionato nel riepilogo)
- Fix: indietro da AI torna a SBS o step 1 con scroll in cima

## v1.460 — 2026-06-08

- Fix: SBS navigazione sopra la foto (non sotto)
- Fix: SBS riepilogo con UoM + Top Scorer + bottoni corretti
- Fix: SBS Articolo AI torna al riepilogo SBS con Indietro
- Fix: step 2 classico rinominato Uomo Partita invece di Pagelle

## v1.459 — 2026-06-08

- Fix: sync post-offline con retry automatico (fino a 3 tentativi)
- Fix: layout classico giocatore — Voto+Gol / Assist+OG / RP+RS
- Fix: SBS — navigazione in alto, UoM rimosso (c è nel riepilogo)
- Fix: SBS — indietro da AI torna al riepilogo SBS, non alla modalità classica

## v1.458 — 2026-06-08

- Nuovo: modalità inserimento "🎯 Uno alla Volta" — step by step per giocatore
- Nuovo: modal scelta modalità prima di ogni partita
- Nuovo: schermata riepilogo con marcatori, autogol, risultato da confermare

## v1.457 — 2026-06-08

- UI: step 1 — giocatori prima, risultato in fondo
- UI: legenda valori dopo le squadre, non prima
- UI: RS non più troncato nei counter
- Fix: step 2 — rimossa lista riepilogativa giocatori
- Fix: Top Scorer non appare se partita 0-0 senza dati inseriti

## v1.456 — 2026-06-08

- UI: banner aggiornamento ridisegnato — scuro con bordo lime, più info
- Fix: rimosso toast aggiornamento ridondante col banner

## v1.455 — 2026-06-08

- Fix: toast checkForUpdates rimosso quando offline — era il toast residuo

## v1.454 — 2026-06-08

- Log: registra quando il dispositivo va offline e torna online con durata
- Fix: al ritorno online controlla automaticamente aggiornamenti Firebase

## v1.453 — 2026-06-08

- Fix: offline silenzioso — nessun toast di errore quando non c è rete
- Fix: icona cloud mostra 📵 quando offline invece di ⚠️
- Fix: pannello Firebase non mostra errori di rete come errori reali

## v1.452 — 2026-06-08

- Fix: Verificato si aggiorna ad ogni check Firebase (visibilitychange e timer 10min)

## v1.451 — 2026-06-08

- Fix: pannello Firebase mostra sia ultima sync che ultima verifica

## v1.450 — 2026-06-08

- UI: data verifica Firebase aggiornata anche quando sync non necessario
- UI: mostra "Verificato: HH:MM" quando dati locali già aggiornati

## v1.449 — 2026-06-08

- Fix: flag AI Cards settati retroattivamente da localStorage esistente
- Risultato: early exit immediato — solo 2 righe di log invece di 8

## v1.448 — 2026-06-08

- Fix: TrashTalk imposta flag dopo generazione — early exit funziona ora
- Fix: log duplicato sync rimosso definitivamente da tutte le sorgenti

## v1.447 — 2026-06-08

- Fix: _initAiCards early exit — carica localStorage e mostra solo 2 righe di log
- Fix: log duplicato sync rimosso definitivamente

## v1.446 — 2026-06-08

- Fix: AI Cards non vengono più controllate due volte ad ogni avvio
- Fix: _initAiCards esce subito se tutti i flag sono validi — zero log inutili
- Rimosso: caricamento diretto AI cards prima dell hero (duplicato)

## v1.445 — 2026-06-08

- FIX CRITICO banda: rimosso syncFromCloud diretto su visibilitychange hero
- Era la causa dei 28MB/ora — scattava ad ogni sblocco schermo senza check

## v1.444 — 2026-06-08

- Fix: log duplicato sync rimosso
- Fix: HoF check saltato se flag valido (evita tentativi inutili)
- Fix: log più chiari per sync — visibile se scarica o salta
- Fix: log import JSON — mostra nuovi dati aggiunti o deduplicati

## v1.443 — 2026-06-07

- Fix: visibilitychange usa checkSyncNeeded — sync completo solo se dati cambiati

## v1.442 — 2026-06-07

- Nuovo: sistema flag AI Cards — Firebase letto solo se flag scaduto
- Soprannomi: flag 7 giorni, rigenerazione settimanale automatica
- Hall of Fame: flag 30 giorni — lettura Firebase una volta al mese
- Trash Talk: flag 3 giorni — lettura Firebase ogni 3 giorni
- Fix: pulsanti Forza nelle impostazioni resettano il flag corretto

## v1.441 — 2026-06-07

- Fix: TrashTalk generato ogni 3 giorni invece di ogni partita
- Fix: TrashTalk letto da Firebase solo se locale più vecchio di 3 giorni
- Fix: lazySyncIfNeeded usa checkSyncNeeded (200B invece di 100KB)

## v1.440 — 2026-06-07

- Fix CRITICO banda: sync automatico ogni 3min → check leggero ogni 10min (200B invece di 100KB)
- Fix: visibilitychange sync da 5min → 15min di inattività minima
- Riduzione traffico stimata: da 14MB/ora a <1MB/ora

## v1.439 — 2026-06-07

- Nuovo: box Import/Export collassabile con sezioni dedicate
- Nuovo: Export Partite parziale (ultime 1/3/5/10/tutte) con ID univoci Firebase-compatibili
- Nuovo: Export Completo con opzione includi/escludi foto
- Fix: import JSON usa deduplicazione per uid/matchUUID — nessun duplicato

## v1.438 — 2026-06-07

- Fix banda: foto giocatori su path Firebase separato (/playerFotos/{uid})
- Fix: foto caricate su Firebase solo quando cambiano (hash check locale)
- Fix: foto scaricate da Firebase solo se mancanti in locale
- Fix: payload syncToCloud senza foto — drastica riduzione traffico dati

## v1.437 — 2026-06-07

- FIX CRITICO: foto base64 escluse dal payload Firebase — riduzione drastica traffico dati
- FIX CRITICO: rimosso autoSync duplicato su visibilitychange (causava loop upload)
- FIX: recomputeStats non chiama più syncToCloud automaticamente — solo il pulsante manuale

## v1.436 — 2026-06-07

- Fix: rimosso box Gestione Stagione dalle impostazioni (spostato in Gestione Gruppi)
- UI: bottoni gruppo — solo icone (✏️ 🗑️ ⚽→📦), più compatti
- UI: elimina gruppo richiede digitazione ELIMINA per confermare

## v1.435 — 2026-06-07

- Fix: archivio stagione ha UUID univoco (archivioId) identico su tutti i dispositivi e Firebase

## v1.434 — 2026-06-07

- Nuovo: Archivia Stagione — wizard 4 step nella gestione gruppi
- Nuovo: lista gruppi espandibile con dettagli stagione e pulsante Archivia
- Nuovo: selezione giocatori per nuova stagione, reset statistiche, archivio su Firebase

## v1.433 — 2026-06-07

- Pulizia: rimossa migrazione playerId (non più necessaria — db già pulito)
- Pulizia: rimosso log ridondante sync in avvio

## v1.432 — 2026-06-07

- Nuovo: sistema sync intelligente con syncVersion e lastModified
- Nuovo: checkSyncNeeded — confronta versione e timestamp prima di scaricare
- Nuovo: sync forzato globale tramite syncVersion su Firebase (da Inspector)
- Ottimizzazione: avvio più veloce se dati locali già aggiornati

## v1.431 — 2026-06-07

- Fix architettura statistiche: recomputeStats non gira più ad ogni loadGroupData
- Statistiche calcolate solo dopo saveMatch o Ricalcola manuale, poi salvate su Firebase
- syncFromCloud scarica giocatori già con stats da Firebase — nessun ricalcolo automatico

## v1.430 — 2026-06-06

- Fix: H2H ora usa uid UUID per trovare le partite — sfide dirette finalmente corrette

## v1.429 — 2026-06-06

- Fix: toast "Token non valido" rimosso per utenti in sola lettura — sync stats solo con token

## v1.428 — 2026-06-06

- Fix: statistiche salvate su Firebase dopo ricalcolo — tutti i device le vedono subito
- Fix: secondo sync non cancella più le statistiche calcolate

## v1.427 — 2026-06-06

- Fix DEFINITIVO statistiche: rimossa repairMatchPlayerIds che svuotava squadraA/B dopo il sync
- Questa funzione filtrava via gli UUID dalle squadre cercando vecchi id numerici

## v1.426 — 2026-06-06

- Fix: errore JS in Ricalcola Statistiche — riferimento a variabile diagnostica rimossa

## v1.425 — 2026-06-06

- Fix DEFINITIVO statistiche: rimossa repairPlayerUids che sovrascriveva uid Firebase con uuid casuali
- Fix: uid giocatori sempre coerenti con Firebase dopo sync — statistiche ora corrette

## v1.424 — 2026-06-06

- Debug: stack trace nel log sync per identificare doppio sync

## v1.423 — 2026-06-06

- Fix CRITICO: repairPlayerUids spostata dopo syncFromCloud — uid coerenti con Firebase
- Fix definitivo statistiche: statsMap e partite ora usano gli stessi uid

## v1.422 — 2026-06-06

- Fix CRITICO: toArr ora ordina per chiave numerica e filtra null — fix statistiche vuote

## v1.421 — 2026-06-06

- Fix CRITICO: players e matches da Firebase erano oggetti non array — ora normalizzati con toArr()
- Fix: statistiche finalmente corrette dopo sync da Firebase

## v1.420 — 2026-06-06

- Fix CRITICO: Firebase restituisce array come oggetti — normalizzazione automatica al sync
- Fix: squadraA, squadraB, statisticheGiocatori ora sempre array dopo syncFromCloud
- Fix: storicoPartite, rivali, affinita giocatori normalizzati da oggetto a array

## v1.419 — 2026-06-06

- Debug: log diagnostico in Ricalcola Statistiche per trovare causa statistiche vuote

## v1.418 — 2026-06-06

- Fix: toast "Inserisci URL Firebase" non appare più all avvio — migrazione eseguita dopo selectGroup
- Fix: syncToCloud e syncFromCloud silenziosamente ignorati se Firebase non configurato

## v1.417 — 2026-06-06

- Fix DEFINITIVO: migrazione automatica playerId numerici → uid in tutte le partite (locale + Firebase)
- Fix: recomputeStats semplificato — nessuna patch, solo uid ovunque
- Migrazione eseguita una volta al primo avvio, poi dati sempre coerenti

## v1.416 — 2026-06-06

- Fix CRITICO: statistiche giocatori vuote — recomputeStats ora risolve vecchi id numerici → uid
- Fix: partite con playerId numerico ora vengono aggregate correttamente nelle statistiche

## v1.415 — 2026-06-06

- Fix: spiegazione OVR nelle statistiche aggiornata con formula per ruolo e rigori

## v1.414 — 2026-06-06

- Fix: card "In Diretta dallo Spogliatoio" — font quote adattivo, foto non schiacciata
- Fix: OVR portiere include bonus rigori parati (+max 15) e malus sbagliati
- Fix: OVR universale include malus rigori sbagliati da rigorista

## v1.413 — 2026-06-06

- Fix CRITICO audit uid completo: statsMap, saveMatch, recomputeStats, calcStats, resolveIds, import JSON
- Fix: manualFormation, last10Pids, AI profiles, generateTeamsBalanced, soprannomi — tutti su uid
- Fix: import JSON senza rimappatura id — stesso approccio di syncFromCloud
- Fix: saveMatch post-save update player usa uid per find, id Dexie per update DB

## v1.412 — 2026-06-06

- Fix: selezione giocatori — spunta verde visibile al tap (confronto uid corretto)

## v1.411 — 2026-06-06

- Fix CRITICO: tutti i riferimenti ai giocatori usano p.uid (UUID stabile) invece di p.id Dexie
- Fix: selezione giocatori, formazioni, drag&drop, statistiche — tutti basati su uid
- Fix: getPlayer cerca per uid come priorità assoluta

## v1.410 — 2026-06-06

- Fix: getPlayer ora confronta id come stringa e numero — nomi giocatori visibili in inserimento partita

## v1.409 — 2026-06-06

- Fix: layout giocatore — 4 righe: Nome+Ruolo / Voto(+/-0.5)+UoM / Gol+Assist / OG+RP+RS
- Fix: voto con pulsanti +/- da 1 a 10 a passi di 0.5 (parte da 6)
- Nuovo: risultato auto-calcolato dai gol in tempo reale con pulsante "Usa →"

## v1.408 — 2026-06-06

- UI: Card Identikit AI — font adattivo: testo lungo riduce automaticamente la dimensione
- UI: Hall of Fame — label "👑 Miglior Giocatore · Maggio 2026" invece di "Hall of Fame · 2026-05"
- UI: Modifica partita — sezione Rigori (segnato/sbagliato/parato per giocatore) prima delle Note
- UI: Inserimento partita — statistiche squadre con accordion collassabile + voto numerico

## v1.407 — 2026-06-06

- UI: "Versione App" rinominata "Info & Diagnostica" — include Log di sistema e Crediti
- UI: Zona Pericolo riorganizzata — avviso + countdown 3s + pulsante sblocco esplicito
- UI: Zona Pericolo — sottosezioni collassabili (Foto, AI Cards, Backup, Statistiche, Reset)
- UI: Zona Pericolo si blocca automaticamente quando si rientra nelle impostazioni

## v1.406 — 2026-06-06

- Fix: log di sistema — buffer reale ora 250 voci (costante LOG_MAX e UI allineate)

## v1.405 — 2026-06-06

- UI: icona nuvola ☁️ con animazione durante sync (pulse), flash verde OK, shake giallo errore
- UI: toast di sync routine rimossi — solo log (buffer aumentato a 250 entry)
- Fix: syncToCloud non sovrascriveva più le aiCards — path corretto

## v1.404 — 2026-06-06

- Fix CRITICO: syncFromCloud conserva id originali di Firebase — niente rimappatura id
- Fix CRITICO: giocatori e partite in locale sono identici a Firebase (stesso id, stessi playerId)
- Fix: path aiCards corretto in syncToCloud — TrashTalk e HoF non vengono più cancellate al sync

## v1.403 — 2026-06-06

- Fix: soprannomi AI usano p.uid (UUID stabile multi-device) come chiave, non p.id Dexie
- Fix: migrazione pulisce chiavi vecchie (nome/soprannome/id-numerico) → uid su Firebase
- Fix: getPlayerNick cerca per uid come priorità assoluta

## v1.402 — 2026-06-06

- Fix: soprannomi AI salvati con chiave id invece di nome — 19 giocatori = 19 entry (non 30)
- Fix: migrazione automatica che pulisce le vecchie chiavi nome/soprannome da Firebase
- Fix: _buildNick hero usa lookup per id invece che per nome

## v1.401 — 2026-06-06

- Fix: hero card "Goal Totali" — aggiunta etichetta "gol totali" sotto il numero grande
- Fix: tab Autogol — aggiunto tasto Condividi con generazione PNG
- Fix AI: Gemini MAX_TOKENS — retry automatico con doppio token invece di fallire
- Fix AI: aumentati token HoF (800→1200), TrashTalk (700→900), Soprannomi (600→800)

## v1.400 — 2026-06-06

- Fix: rimossa card "Hall of Shame Autogol" dalla tab Uomo Partita
- Fix: rimosso suffisso "OG" nella classifica Autogol (solo numero)

## v1.393 — 2026-06-05

- 🔧 Fix CRITICO sync: salvataggio partita non salta più syncToCloud se token sembra scaduto
- 🔄 Sync pendente: se upload fallisce viene riprovato al prossimo avvio

## v1.392 — 2026-06-05

- 🔧 Fix CRITICO: auto-refresh usa solo syncFromCloud (download) — non sovrascrive più dati altrui su Firebase
- 🔍 Log: conteggio partite cloud vs locali ad ogni sync per diagnostica

## v1.391 — 2026-06-05

- 🔍 Sync: log conteggio partite cloud vs locali per diagnostica
- ⚡ Sync: skip update giocatori se firma invariata — risolve "10 giocatori aggiornati" ad ogni sync

## v1.390 — 2026-06-05

- 🔄 Sync: chiave duplicati migliorata (data+score+nomeSquadra) — rileva correttamente partite nuove
- 🔄 Sync: aggiunto updatedAt nel remapped per aggiornamenti cloud più recenti
- ⏰ Auto-refresh: sync automatico ogni 3min in foreground + al ritorno da background

## v1.389 — 2026-06-05

- 🔧 Fix HoF: throttle giornaliero — non riprova se già tentato oggi e fallito
- 🔧 Fix HoF: controlla localStorage prima di decidere se generare
- ⏱️ Debounce init AI Cards aumentato a 3s

## v1.388 — 2026-06-05

- 📊 Excel: Classifica aggiunta colonne Rig.Parati e Rig.Sbagliati
- 📊 Excel: Storico Partite aggiunta colonne Rigori Parati/Sbagliati totali per partita
- ✅ JSON/Firebase: export/import già completo automaticamente (serializza tutto il player object)

## v1.387 — 2026-06-04

- 👤 Scheda giocatore: layout 2 colonne label+valore — 5 righe simmetriche, niente spazi vuoti

## v1.386 — 2026-06-04

- 📋 Legenda match: aggiunte spiegazioni 🥅 RP e ❌ RS
- 📊 Spiegazione OVR aggiornata con formula reale e pesi rigori

## v1.385 — 2026-06-04

- 🥅 Rigori parati/sbagliati: contatore nel match form per ogni giocatore
- 📊 recomputeStats: calcola rigoriParatiTotali e rigoriSbagliatiTotali
- 💫 OVR: +1.5 rigore parato, -0.8 rigore sbagliato
- 👤 Scheda giocatore: 10 statistiche in griglia 3 colonne (punti, pt/gara, rigori, autogol)

## v1.384 — 2026-06-04

- 🔗 Configurazione AI: link provider cliccabili (aistudio, groq, openrouter, openai)

## v1.383 — 2026-06-04

- 🧬 Identikit AI scheda: cerca per nome, soprannome, id e uid — trova sempre il nick corretto

## v1.382 — 2026-06-04

- 🔧 Fix AI cards hero: carica esplicitamente nicknames e HoF prima di _heroLaunch
- 🔧 Fix Identikit scheda: chiave nome.toLowerCase() (corretta, non p.id)

## v1.381 — 2026-06-04

- 🔧 Fix Identikit AI: usa p.id come chiave (non nome) — ora visibile in scheda giocatore
- 👆 Stats: tap su giocatore in tutte le classifiche apre la scheda dettaglio

## v1.380 — 2026-06-04

- 👤 Scheda giocatore: avatar 90px → 130px con glow colorato
- 🧬 Scheda giocatore: Identikit AI visibile sotto la sezione Qualità

## v1.379 — 2026-06-04

- 🧹 Pulizia codice: rimossi console.log, commenti verbose, changelog ridotto a 15 versioni
- 📦 Riduzione file: ~40KB in meno — caricamento PWA più veloce

## v1.378 — 2026-06-04

- 💬 Giornale: font commento aumentato 18→21px (con MVP) e 19→22px (senza MVP)

## v1.377 — 2026-06-04

- 📰 Giornale: MVP box ridotto a 1/3, Commento espanso a 2/3 — font commento 18px (era 15px)
- 🎯 MVP: avatar centrato con nome e voto sotto, layout compatto
- 💬 Commento: più spazio, testo più grande e leggibile

## v1.376 — 2026-06-04

- 📦 AI Cards: locale-first — usa sempre localStorage, Firebase solo se dati più recenti
- 🔄 Timestamp check: confronta generatedAt locale vs Firebase prima di scaricare
- 📴 Offline safe: se Firebase non raggiungibile logga warning e usa locale senza bloccare
- ⚠️ Badge ☁️⚠️ già esistente mostra errore Firebase anche per AI cards

## v1.375 — 2026-06-03

- 🔧 Fix: apostrofo in frase welcome card causava SyntaxError

## v1.374 — 2026-06-03

- 🎙️ Welcome card: frasi notiziario sportivo rotanti ogni 2s con fade in/out
- 🔴 Badge IN DIRETTA pulsante + barra caricamento animata
- 🔤 Rimossi nome e slogan — solo logo + notiziario in caricamento

## v1.373 — 2026-06-03

- ✅ Hero: singolo aggiornamento dopo sync completo — zero flickering barre
- 🎴 Welcome card sola fino al completamento, poi tutte le card in un colpo

## v1.372 — 2026-06-03

- 🚫 Barra avanzamento nascosta sulla welcome card (niente flickering)
- ⏱️ Welcome card: dur infinita durante caricamento → 1s quando le card sono pronte

## v1.371 — 2026-06-03

- 🎴 Fix: welcome card mostrata con heroGo(0) — avanza da sola dopo 2.5s al timer naturale

## v1.370 — 2026-06-03

- 🎴 Hero a fasi: welcome(2.5s)→4 locali→AI cards→tutte le card
- ⚡ Zero attese: ogni fase alimenta la successiva, carosello parte in <3s
- 🔀 Shuffle indipendente per ogni fase

## v1.369 — 2026-06-03

- 🔧 Fix CRITICO welcome card: heroGo(1) non heroGo(0) — non aspetta più dur:99999ms
- ⚡ Carosello parte immediatamente dalla prima card reale dopo il caricamento

## v1.368 — 2026-06-03

- ⚡ Hero: _heroFinalize chiamata SUBITO dopo selectGroup (dati locali) — carosello parte in <1s
- ✅ Sync Firebase in background — non blocca più il carosello

## v1.367 — 2026-06-03

- 🔧 Hero: finalizzazione esplicita post-sync (dati stabili) — no watch anticipato su dati parziali
- ⚡ Fallback offline: finalizza subito dopo loadGroupData se no Firebase

## v1.366 — 2026-06-03

- 🔧 Hero v2: watch diretto su _heroRawData con immediate:true — scatta appena currentGroup ha dati
- ✅ No timer, no polling: il watch auto-stop dopo il primo uso garantisce zero flash e zero attesa

## v1.365 — 2026-06-03

- 🔧 Fix CRITICO welcome card: se dati non pronti a 2.5s usa watch — non svuota più l'array
- ✅ _heroFinalize: logica separata _heroApplyFinal + watch una tantum sui dati

## v1.364 — 2026-06-03

- ⚡ Timer hero spostato all inizio di onMounted — scatta entro 2.5s dall apertura app
- 🔠 Welcome card: logo 180px, titolo 2.4rem, slogan 1rem, frase 0.85rem

---

## Voci storiche recuperate dalla cronologia in-app (v1.609–v1.835)

Queste versioni erano presenti solo nella cronologia dell'app (che da v1.932 mostra solo le ultime 10): riportate qui per completezza.

### v1.835 — 2026-08-10
- Card condivisibili — gruppo 1 di 5: aggiunto il bottone 📤 anche a "stat" (statistica singola giocatore), "duel" (sfida diretta gol), "story" (confronto testa a testa), "news" (radio spogliatoio) e "newsGoals" (marcatori partita). Stesso meccanismo sicuro già in uso per Overall Rating/Classifiche. Testato ogni tipo singolarmente con Puppeteer: PNG generato correttamente, testo di condivisione corretto, nessun errore.

### v1.834 — 2026-08-10
- Rimossa la scritta "📤 Tocca l'icona per condividere" dalle card Overall Rating e Classifiche — su richiesta di Alby, non serve più ora che il bottone di condivisione è visibile e funzionante.

### v1.785 — 2026-08-01
- Pagelle Multi-Utente — in "Vota con gli amici", sotto Uomo Partita ora c'è un box per inserire già foto/titolo/note dell'articolo AI (senza il bottone Genera, che resta disponibile solo dopo la chiusura della votazione) — prima questi campi erano completamente nascosti fino a "Modifica Partita", ora si possono preparare subito invece di doverci tornare dopo (proposta di Alby).

### v1.784 — 2026-08-01
- Badge "🗳️ Votazione in corso" aggiunto anche nella card "Ultime Partite" in home (era già presente nella lista partite recenti e nel calendario, mancava qui — segnalato da Alby durante i test).

### v1.779 — 2026-07-30
- Pagelle Multi-Utente — rifiniture sulla pagina di voto (richiesta di Alby): (1) logo e slogan dell'app sopra "Vota la partita", per renderla più riconoscibile e meno "pagina anonima" (logo letto a runtime, stesso pattern già usato per il PDF Riepilogo Stagione); (2) aggiunto un bottone "Chiudi" dopo "Voto inviato!" invece di lasciare solo scritto "puoi chiudere questa pagina" — prova a chiudere la scheda e, se non ci riesce (il link arriva da WhatsApp, non da uno script, quindi window.close() spesso non funziona), porta all'app normale invece di restare su una pagina morta; (3) messaggio di errore PIN reso più caloroso — nota tecnica: non è possibile distinguere con certezza "PIN sbagliato" da "PIN giusto ma senza diritto di voto per questa partita specifica", perché il PIN di chi non è eleggibile per quella partita non viene mai verificato — il messaggio ora copre onestamente entrambi i casi invece di affermare una causa che non possiamo conoscere con certezza.

### v1.777 — 2026-07-30
- Flusso "Gioca questa" (Tutti Insieme + Uno alla Volta + Vota con gli amici) — sette rifiniture su segnalazione di Alby dopo il primo test: (1) legenda delle icone (Voto/Gol/Assist/OG/RP/RS) spostata in alto, subito sotto nome/squadre, invece che in fondo dove nessuno la notava; (2) badge "✓ dati inseriti" rimosso in "Vota con gli amici" (non più significativo senza il voto); (3) il riquadro "Da statistiche" con il bottone "Usa" spostato SOPRA il punteggio principale invece che sotto, con un bordo giallo pulsante quando ci sono gol/autogol inseriti ma il punteggio è ancora 0-0 — segno quasi certo che ci si è dimenticati di premere "Usa"; (4) in quello stesso caso, il bottone "Avanti" resta disabilitato finché non si sistema; (5) Uomo Partita ora obbligatorio per salvare, in tutte le modalità (prima si poteva salvare senza sceglierlo); (6) in "Vota con gli amici": nascosto il bottone "Condividi" (non ha senso condividere prima dei voti) e l'intera sezione "Articolo AI" (serviranno i voti, arriverà da "Modifica Partita" dopo la chiusura — stesso principio già applicato al Commento AI); (7) etichetta del bottone finale cambiata in "💾 Salva e Apri Voto" quando si sta usando questa modalità, per riflettere cosa succede davvero.

### v1.776 — 2026-07-30
- Pagelle Multi-Utente — integrazione nel flusso "Gioca questa" per partite nuove (in test, non ancora da usare su partite reali). Terza opzione "🗳️ Vota con gli amici" nel menu di scelta modalità, con etichetta "🧪 Test". Riusa la schermata "Tutti Insieme" per inserire risultato/gol/assist/autogol/rigori, con il voto nascosto: al salvataggio il voto resta a 0/non impostato (le statistiche aggregate esistenti lo ignorano già correttamente, nessuna nuova logica necessaria) e si apre automaticamente la votazione condivisa. Il pulsante "Rigenera Commento AI" resta nascosto finché la votazione è in sospeso (non aveva senso generarlo senza i voti), sostituito da un messaggio esplicativo. Badge "🗳️ Votazione in corso" sulla card della partita nelle liste. Alla chiusura della votazione, suggerimento (non obbligo) di generare ora il commento AI, visto che i dati sono finalmente completi.
- Migliorata la separazione visiva delle due squadre nella schermata "Tutti Insieme" (richiesta di Alby: "non si capisce molto") — due card separate invece di un'unica card con due header colorati, ciascuna con un bordo laterale colorato su tutta l'altezza e uno spazio reale tra le due. Corretto anche il colore: Squadra B ora arancione (#FF8C00, coerente con l'unico altro punto dell'app che già usava questo colore) invece di rosso, come segnalato da Alby.

### v1.773 — 2026-07-28
- Pagelle Multi-Utente: aggiunto un badge fisso in alto a destra ("Stai votando come: Nome Cognome (Soprannome)"), visibile durante la votazione e nel riepilogo — richiesta di Alby dopo il primo voto reale, per capire subito se il PIN inserito corrisponde davvero alla persona giusta.

### v1.772 — 2026-07-28
- Pagelle Multi-Utente — tre bug corretti dal test reale di Alby: (1) il bottone "Chiudi e Pubblica" usava una classe CSS ("btn-orange") che non esiste da nessuna parte nel file — risultato bottone bianco su bianco, illeggibile. Sostituita con "btn-red", una classe vera già usata per azioni significative; (2) il bottone "Link" non faceva nulla: un'espressione inline con due istruzioni separate da ";" dentro @click non veniva eseguita da Vue, senza generare alcun errore — sostituita con una funzione dedicata; (3) il conteggio "voti ricevuti" contava anche chi aveva solo verificato il PIN (la scrittura di prova usata per identificare il votante) senza aver completato l'invio del voto vero — ora conta solo le voci con voti effettivamente presenti.

### v1.771 — 2026-07-28
- Pagelle Multi-Utente — sei correzioni dal primo giro di test reale di Alby: (1) rimossa la schermata "chi sei" (chiunque poteva scegliere il nome di un altro) — ora appare prima una schermata con i dettagli della partita (gruppo, data, luogo, squadre, risultato, marcatori, autogol, rigori), poi si inserisce direttamente il PIN, che identifica da solo il votante provando la scrittura di verifica su ciascun eleggibile finché una non viene accettata; (2) il campo voto parte vuoto, non più precompilato a 6 — bisogna inserire un valore per andare avanti; (3) validazione del voto: accetta "6.5" o "6,5", rifiuta "6.4"/"6,4" (o qualsiasi valore non multiplo di 0.5) con un messaggio di errore chiaro, blocca l'avanzamento finché non è valido; (4) la votazione uno-alla-volta ora è ordinata per squadra poi per ruolo (con badge colorato coerente con il resto dell'app); (5) stesso raggruppamento per squadra nel riepilogo finale; (6) BUG corretto (segnalato da Alby, partita test 11/06 con "Pirata" admin non in campo): i giocatori DA VOTARE ora sono solo chi ha giocato davvero la partita (squadraA+squadraB) — un admin che non ha giocato può votare gli altri ma non compare più come qualcuno da valutare lui stesso.

### v1.770 — 2026-07-28
- Pagelle Multi-Utente — rifiniture su richiesta di Alby: (1) la gestione della votazione condivisa (apri/chiudi/riapri/link) spostata da "Dettaglio Partita" a "Modifica Partita", subito sotto "Rigenera Commento AI" — evita azioni accidentali mentre si sta solo guardando una partita; (2) la soglia di scarto voti anomali non è più un'impostazione globale del dispositivo, ma un campo del GRUPPO (stesso identico schema già in uso per "Assist nelle Card AI": salvata su Firebase, sincronizzata su tutti i dispositivi, con SetAt/SetBy per audit) — visibile nelle opzioni di gruppo subito sotto il toggle Assist.

### v1.769 — 2026-07-28
- Pagelle Multi-Utente — Fase 3 completa: meccanismo di voto vero e proprio. Link condiviso via WhatsApp/Telegram (?vota=matchUUID&db=...) apre una pagina di voto leggera (nessun login, nessun caricamento del resto dell'app), con schermata "chi sei" (solo giocatori eleggibili per quella partita), PIN a 6 cifre verificato con una scrittura di prova su Firebase, votazione uno alla volta (stile card, coerente con lo stile giocoso dell'app), riepilogo finale e conferma invio. Lato admin: nuova sezione nel dettaglio partita per aprire/chiudere/riaprire una votazione, con link generato e copiabile, avviso esplicito se la partita ha già voti significativi prima di aprirne una nuova. Alla chiusura: calcolo del voto finale per mediana ± soglia di scarto (configurabile da Impostazioni, default 2 punti) — scarta i voti anomali prima di fare la media, non un fixed-trim — poi ricalcolo di tutte le statistiche tramite la funzione "Ricalcola Statistiche" già esistente e testata (nessuna nuova logica di aggiustamento incrementale, più sicuro). Da usare per ora solo su partite di test o dove i voti non sono già stati presi sul serio, come discusso con Alby — l'integrazione nel flusso "Gioca questa" per le partite nuove resta un passo successivo.

### v1.768 — 2026-07-28
- Pagelle Multi-Utente: aggiunto un campo "👑 Questo giocatore è anche un admin del gruppo" nel form di modifica giocatore (visibile solo se loggato) — sostituisce l'idea iniziale di una lista di uid admin scritta a mano nel codice (proposta di Alby). Da qui in poi il calcolo di chi ha diritto di voto per una partita (chi ha giocato + admin) si farà leggendo direttamente questo campo dai giocatori, senza bisogno di aggiornare il codice quando cambia la lista admin. Piccola corona 👑 accanto al nome nella lista giocatori per riconoscerli a colpo d'occhio.

### v1.767 — 2026-07-28
- Pagelle Multi-Utente: aggiunta una conferma esplicita prima di generare/rigenerare un PIN di voto (richiesta di Alby dopo il primo test reale) — un click per sbaglio non invalida più un PIN già funzionante senza avviso. Testo diverso a seconda che il giocatore abbia già un PIN o no.

### v1.754 — 2026-07-26
- PDF Riepilogo Stagione — fix segnalato da Alby con screenshot: dopo il fix precedente (mai tagliare un'immagine a metà), restava molto spazio vuoto in fondo ad alcune pagine. Causa reale: ogni partita ha FINO A DUE immagini (PNG giornale + foto), ciascuna alta quasi quanto un'intera pagina — quando la seconda non ci sta più nello spazio rimasto, va INTERA alla pagina successiva (corretto, per non tagliarla), ma lo spazio che lasciava libero restava sprecato. Ridotta la dimensione delle immagini SOLO nel PDF (non nell'app, dove restano piene come sempre) al 72% della larghezza — trovato empiricamente il punto migliore tra diverse prove (55/65/72/80%). Verificato: da 103 a 78 pagine con lo stesso identico contenuto di prova (50 partite, 2 immagini ciascuna), zero immagini tagliate a metà confermato di nuovo. Nota onesta: un po' di spazio vuoto resta comunque inevitabile quando un'immagine non entra nello spazio rimasto — è il prezzo di non tagliarle mai, come richiesto.

### v1.753 — 2026-07-26
- PDF Riepilogo Stagione — fix segnalato da Alby con screenshot: i PNG delle partite (formazioni con foto giocatori) venivano tagliati a metà tra una pagina e l'altra. Causa: il taglio pagina cerca righe di solo sfondo per non spezzare il testo, ma un'immagine non ha righe di sfondo al suo interno, quindi quella ricerca da sola non basta a evitare di tagliarla. Aggiunta una mappa delle "zone protette" (bounding box di ogni <img>, calcolato al momento della cattura) che il taglio pagina ora controlla esplicitamente: se il punto di taglio scelto cade dentro un'immagine, viene spostato subito prima di essa, spingendo l'immagine intera alla pagina successiva. Verificato su tutte le 103 pagine di un PDF di prova con 50 partite e immagini vere: zero confini di pagina con un'immagine tagliata a metà (prima della verifica: controllo automatico che cerca "rumore" di immagine sia in fondo a una pagina che in cima alla successiva).

### v1.750 — 2026-07-26
- Overlay generazione PDF — fix segnalato da Alby con screenshot: lo sfondo scuro dietro la card di progresso era troppo trasparente (72%), si intravedeva ancora chiaramente il contenuto sottostante che cambiava (tema, layout). Portato al 94% di opacità e aggiunto un blur (10px) sopra — verificato numericamente: la zona di sfondo è ora praticamente uniforme, il testo sotto non è più distinguibile.

### v1.747 — 2026-07-26
- PDF Riepilogo Stagione — fix segnalato da Alby con screenshot: il piè di pagina veniva disegnato a una posizione fissa in basso, ma il contenuto poteva arrivare fino al bordo della pagina e finirci scritto sopra (es. i numeri di una classifica sovrapposti a "Pagina X di Y"). Ora viene sempre riservato uno spazio vuoto in fondo a ogni pagina (16mm) dentro cui il contenuto non entra mai — il taglio tra le pagine tiene conto di questo spazio riservato, e anche l'ultima pagina (parziale) di ogni blocco di sezioni viene allungata di quel tanto in più, mai lasciata esattamente al bordo del contenuto. Verificato con OCR a coordinate (non solo a occhio): su tutte le pagine controllate, nella zona riservata compare ora SOLO il testo del piè di pagina, mai una parola del contenuto.

### v1.746 — 2026-07-26
- PDF Riepilogo Stagione — 2 miglioramenti su segnalazione di Alby: 1) taglio pagina più intelligente: prima si fermava alla prima riga di solo sfondo trovata vicino al punto ideale, che spesso era solo l'interlinea tra due righe di una lista (es. tra "2. Volpe" e "3. Pantera" nelle Classifiche) — tecnicamente non tagliava una lettera a metà, ma spezzava comunque una lista/sottosezione in un punto arbitrario. Ora individua TUTTE le strisce di sfondo vicino al punto ideale e preferisce quelle più larghe (i veri margini tra sottosezioni, es. prima di un titoletto) rispetto alle strisce sottili (semplice interlinea) — verificato con OCR sul PDF generato: "Overall (OVR)" e "Marcatori" restano ora interi sulla stessa pagina invece di spezzarsi a metà lista. Caso residuo noto e minore: a volte il titolo di una sottosezione può restare da solo in fondo pagina con la lista che parte nella successiva — meno grave del taglio a metà lista, migliorabile in un giro successivo se richiesto. 2) Aggiunto piè di pagina: numero di pagina (Copertina, Chiusura e tutte le pagine di contenuto), più nome app e slogan sulle pagine di contenuto (non ripetuti su Copertina/Chiusura che hanno già il marchio nel design), in basso a destra su ogni pagina.

### v1.744 — 2026-07-26
- Fix pulsante "Test PDF: completo" segnalato da Alby: era invisibile da Impostazioni → Zona Pericolo perché la condizione v-if richiedeva currentView === 'seasonSummary', vero solo se si era già aperti sul Riepilogo. Tolto quel vincolo dal pulsante; la funzione ora passa da sola alla vista Riepilogo Stagione (necessaria per avere le card rp-pdf-* nel DOM da fotografare), genera il PDF, e torna automaticamente alla vista di partenza — verificato end-to-end chiamando la funzione da Impostazioni: PDF generato correttamente, vista tornata a 'settings' alla fine.

### v1.742 — 2026-07-25
- Fix probabile del font sbagliato in Copertina/Chiusura del PDF, segnalato da Alby ("AMICI FC" e la stagione sembravano un font classico/generico invece di Fredoka One). Causa più probabile: veniva forzato `font-weight:900` su Fredoka One, che ha un solo peso disponibile — html2canvas può sostituire silenziosamente un font di sistema quando il peso richiesto non esiste per quel font, pur senza errori visibili. Tolto il peso forzato (ora 400, il peso naturale del font), aggiunta anche un'attesa esplicita di `document.fonts.ready` prima di ogni cattura. Non verificabile visivamente in questa sessione: Google Fonts (da cui Fredoka One viene scaricato) risulta bloccato nell'ambiente di sviluppo usato — richiede conferma da Alby con connessione reale.

### v1.650 — 2026-07-02
- NUOVA FEATURE: Storico Hall of Fame in Statistiche — 2 nuove tab "Re del Mese" (Miglior Giocatore) e "Bidone del Mese" (Peggior Giocatore), elenco cronologico di tutti i mesi con riga espandibile per il commento completo AI.
- Storico HoF filtrabile per stagione riusando il filtro gia esistente in Statistiche (Attuale/Carriera/Archivio).
- Caricamento on-demand: lo storico HoF si carica da Firebase solo quando si apre una delle 2 nuove tab (o il profilo di un giocatore), non ad ogni avvio app. Cache leggera in localStorage per funzionare offline dopo il primo caricamento.
- Profilo giocatore: 2 nuovi badge "Migliore del Mese: N volte" e "Peggiore del Mese: N volte" (mostrati solo se N>0), conteggio a vita su tutto lo storico.
- Le card Hall of Fame ora salvano anche uid del giocatore (Fame/Shame), stagione e gruppo — necessario per rendere i record collegabili al profilo giocatore e filtrabili per stagione. Abbinamento uid per nome, solo se univoco.
- Inspector: migrazione estesa per aggiungere retroattivamente uid/stagione/gruppo alle card HoF di Maggio e Giugno 2026 gia esistenti (generate prima che questi campi facessero parte del formato standard).

### v1.621 — 2026-06-29
- Fix critico: SyntaxError al caricamento — rimosso blocco codice residuo vecchio drawFormationCanvas che causava doppia dichiarazione const e await fuori da async.
- Fix storico giocatore: il campo partite nelle stagioni archiviate si chiama "partite" non "matches" — ora lo storico mostra correttamente i dati delle stagioni archiviate.
- PNG formazione: logo Amici FC con slogan, header ridotto, panel giocatori piu alto, giocatori dinamici per numero, commento narrativo, footer logo rimosso.
- Commento narrativo AI o algoritmico sopra le quote nel PNG.
- Testo WhatsApp pre-compilato nel modal anteprima con copia e condivisione integrata.

### v1.616 — 2026-06-28
- Firme calcio nel Commento AI partita: firma in fondo al testo generato (es. "— Luciano Spallucci").
- Firme calcio nel TrashTalk: firma visibile in fondo al box testo su tutte e 3 le card, salvata su Firebase e localStorage.

### v1.615 — 2026-06-28
- Card hero con testo lungo: indicatore scroll visivo — fade in basso con freccia animata che scompare quando si raggiunge il fondo.
- Pronostico: pool di 15 firme calcistiche divertenti (nomi storpiati) — rotazione giornaliera.

### v1.609 — 2026-06-28
- Scheda giocatore: aggiunto tab Storico con lista cronologica inversa delle partite. Per ogni partita: data, V/P/N colorato, risultato, voto, gol, assist, badge MVP. Click per aprire il dettaglio partita.
- Scheda giocatore: filtro stagione nel tab Storico (Stagione attuale / Carriera / stagioni archiviate). Se aperta dalle Statistiche con un filtro attivo, lo eredita automaticamente.

