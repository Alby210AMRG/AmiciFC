# Manuale Amici FC

Documento vivo — va aggiornato ad ogni funzionalità nuova o cambiamento importante, come parte della stessa consegna (Regola d'Oro 49), non un passo successivo facoltativo.

Ultimo aggiornamento: 18/8/2026, v1.873 (app) / Inspector v1.12 — riscrittura sostanziale: Pagelle Multi-Utente ora descritta come funzionalità completa e matura (non più "in costruzione"), aggiunti Portiere Dichiarato, Achievement/Albo d'Oro, Uomo Partita votato dai partecipanti, onboarding a wizard, aggiornata la sezione Backup/Sync con la copertura completa di Inspector (PIN, votazioni, Riepiloghi Stagione).

Aggiornamento 27/9/2026, v1.907 (app) — sezione "Come creare una formazione — differenze tra le 3 modalità" riscritta per il nuovo wizard a 3 passi (v1.905), aggiunto il filtro Mercenari nella selezione giocatori, aggiunto un nuovo esempio pratico "Come condividere una formazione con un altro dispositivo" (v1.906 — riserve/orario/luogo/metodo generazione ora trasmessi correttamente, avviso se un giocatore non viene trovato), e aggiornata la menzione della previsione formazione: percentuali di vittoria al posto delle vecchie quote scommessa, commento algoritmico più vario (v1.907).

---

# 1. Lato Giocatore

Cosa vede e può fare chiunque apra l'app, senza bisogno di login.

## Primo avvio (onboarding)
Chi apre l'app per la prima volta (nessun gruppo configurato) vede un wizard a schermate guidate: benvenuto con le funzioni chiave, installazione come app (Android/iPhone/PC, o "ce l'ho già"), scelta del tema (Dark di default), e infine "Da dove vuoi partire?" — creare un nuovo gruppo, unirsi a uno esistente con il link Firebase, o importare un backup JSON. Ogni schermata ha un indicatore di progresso e un tasto Indietro.

## Home e Hero Carousel
La schermata iniziale mostra un carosello che ruota tra diversi contenuti generati dall'AI:
- **Trash Talk** — 3 card di commento ironico sull'ultima partita giocata, una per giocatore (il migliore, un momento negativo/autogol, un episodio particolare come fine di un digiuno di gol)
- **Hall of Fame / Hall of Shame** — miglior giocatore e "bidone" del mese precedente
- **Soprannomi AI** — un soprannome scherzoso generato per ogni giocatore idoneo (almeno 3 partite), con confronto a un calciatore famoso e motivazione
- **Pronostico** — previsione ironica per la prossima partita (primo gol, MVP previsto, disastro annunciato)
- **Telecronista** — commento AI sull'ultima partita giocata
- Card statistiche (Overall, Classifica Gol, Forma Recente, Testa a Testa, Dream Team e altre — vedi il Manuale del Campetto in-app per il catalogo completo)
- Subito dopo un'archiviazione di fine stagione, al posto delle card normali compaiono le **card tutorial** (guida rapida a tutte le funzioni) più, se il gruppo ha almeno una stagione già archiviata, la card "🎉 Si riparte! Benvenuti nella nuova stagione"

Tutti questi contenuti si rigenerano da soli quando servono (nuova partita, soprannome scaduto dopo 4+ partite nuove, pronostico oltre i 7 giorni) — nessuna azione richiesta dal giocatore.

## Giornale dello Sportivo
- Nella barra in basso (al posto di Stats; le Statistiche sono nel menu Altro). Esce **una volta a settimana**, il giorno dopo la partita dalle 6:00, al più tardi **sabato alle 12:00**.
- Contiene: articolo con foto in bianco e nero a punti, pagelle per squadra (★ MVP, 🧤 portiere), Cronaca di Mosca, Trash Talk e Pronostico, podio top 5 (toccalo per la classifica completa) e Hall of Fame corrente.
- Lo pubblica il primo admin che apre l'app; se nessuno usa l'AI esce comunque, senza le rubriche AI. Restano leggibili le **ultime 3 edizioni** e si esporta in **PDF** (A4).
- Quando esce un'edizione nuova, sotto «Giornale» nella barra compare la **data** e nella Home c'è una card **«prima pagina»** (titolo, foto, risultato, MVP, rubriche) con la fascia rossa «Edizione straordinaria» finché non la leggi; si tocca per aprire il Giornale e resta nel carosello fino all'edizione successiva (v1.943).
- Rubrica **«Traguardi della settimana»** (v1.944): gli achievement sbloccati da ciascun giocatore proprio in quella partita (calcolati confrontando le statistiche prima e dopo la partita).
- Zona Pericolo → «Giornale dello Sportivo»: «Pubblica ora» (prova) ed «Elimina ultima».

## Statistiche e Classifiche
- Classifiche complete: Overall, Gol, Media Gol, Punti, Media Punti, Media Voto, Assist (se il gruppo li traccia), Uomo Partita, Testa a Testa, Top Team, Clean Sheet, Autogol, Re/Bidone del mese
- **OVR**: un punteggio complessivo (stile FIFA) calcolato al volo per ogni giocatore con abbastanza partite giocate — mai salvato su Firebase, ricalcolato ogni volta. Per chi ha giocato sia da portiere sia fuori ruolo (vedi Portiere Dichiarato), l'OVR è una media pesata tra le due specialità
- **Gol e Overall per ruolo**: l'**attaccante** vive di gol e assist (nessun premio extra: se segna poco il punteggio scende); il **centrocampista** conta come l'attaccante più un premio (fino a +6) se segna con costanza; il **difensore** non perde nulla se non segna, ma se segna con costanza prende un bonus gol grande (fino a +22), perché per lui è raro. Conta il ritmo di gol per partita, non il totale: con poche partite il bonus vale quasi zero
- **📈 Andamento Overall**: in Stats → Overall, il tasto "📈 Andamento" (accanto a Condividi) mostra il grafico dell'Overall partita dopo partita. Di partenza i primi 10; filtri per ruolo e "Scegli…" per sceglierne fino a 10. Toccando un nome lo evidenzi e vedi l'Overall di oggi, quanto è salito/sceso e come ci arriva punto per punto. Ogni giocatore compare dalla sua 3ª partita
- **Clean Sheet**: conta solo per il portiere effettivamente dichiarato in quella partita — senza dichiarazione, nessuno la riceve
- Filtro per stagione (attuale o archiviata)

## Scheda Giocatore
Cliccando su un giocatore: foto, ruolo, statistiche complete, storico partite, soprannome AI (se generato), eventuale infortunio dichiarato. Da qui si può condividere una card PNG del giocatore e (per un admin loggato) generare/rigenerare il PIN di voto.

**🃏 Carta giocatore (v1.950)**: nella scheda di ogni giocatore la tab «Carta» (terza, dopo Statistiche e Storico; v1.951) mostra la sua carta in stile figurina: Overall, ruolo, foto, numero di maglia, partite, gol, assist (o Uomo Partita se il gruppo non traccia gli assist), media voto, Uomo Partita e piede. Il colore dipende dall'Overall: bronzo sotto 65, argento da 65, oro da 75, olografica da 85 (fondo scuro con riflessi arcobaleno in movimento); i Mercenari hanno la carta viola. I riflessi seguono il dito o l'inclinazione del telefono (su iPhone va attivata con il pulsante). «Condividi la carta» la salva come immagine.

## Partite
Dalla v1.953 la pagina si apre con tre numeri della stagione (partite, gol, gol a partita) e mostra le partite divise per mese, una riga ciascuna (giorno, squadre, risultato, Uomo Partita, 📷 se c'è una foto); i due mesi più recenti sono aperti, gli altri si aprono toccando il mese. Toccando una partita si apre il dettaglio, dove ci sono Condividi, Modifica ed Elimina. Dalla v1.955 «📤 Condividi» (in alto e in fondo al dettaglio) apre subito la condivisione del telefono con l'immagine del risultato e il testo per WhatsApp; se il telefono non lo permette si apre l'anteprima (Condividi, Scarica, Copia testo). Dalla v1.956 la regola vale ovunque: la Squadra A è sempre prima (a sinistra o in alto) e blu 🔵, la Squadra B sempre seconda (a destra o in basso) e arancione 🟠 — formazioni (Elenco, Campo, probabilità), immagine e testo della formazione, inserimento del risultato, dettaglio partita, immagine del risultato e Inspector. Nel dettaglio: risultato, formazioni, statistiche per giocatore, chi ha fatto il portiere (se dichiarato), commento AI (se generato), foto della partita (se caricata). La **foto della partita**, se c'è, compare intera nel dettaglio: toccandola si apre grande e si può condividere o scaricare (v1.946). Quando carichi la foto (in inserimento o da Modifica Partita) scegli lo stile **«Originale»** o **«Effetto giornale»** (bianco e nero a punti, con anteprima) e puoi spuntare **«Mostra solo nel Giornale»**: la foto resta nel Giornale ma non compare nel dettaglio partita né nel Riepilogo Stagione (v1.949). Da **Modifica Partita** si può aggiungere, cambiare o togliere la **foto della partita** anche dopo il salvataggio (v1.945): il Giornale la usa da solo, senza ripubblicare. Modificare solo foto o note non cancella più il Trash Talk della partita; lo cancella (per rigenerarlo) solo una correzione di risultato, squadre, statistiche o sostituzioni. Per le partite giocate in modalità Live, il dettaglio mostra anche la durata effettiva e la cronologia degli eventi con il minuto di ciascuno — assente per le altre 3 modalità, che non registrano questo dettaglio.

## Pagelle Multi-Utente ("Vota con gli amici")
Invece del voto inserito da un admin, ogni giocatore che ha partecipato alla partita (+ gli admin del gruppo, anche se non hanno giocato) può votare le prestazioni dei compagni dal proprio telefono, tramite un link condiviso su WhatsApp/Telegram — funziona su qualsiasi dispositivo, anche senza l'app installata.

- Si vota con il proprio **PIN personale** a 6 cifre — nessun account o login richiesto per chi vota
- Il voto si può modificare finché la votazione resta aperta (sovrascrive il precedente)
- Interfaccia di voto: uno alla volta, stile card
- **Uomo Partita votato dai partecipanti** (novità): l'admin che apre la votazione sceglie se decidere lui stesso l'Uomo Partita a fine serata (come sempre), oppure lasciarlo scegliere direttamente ai votanti insieme alle pagelle. In quel caso ogni votante deve indicare qualcuno prima di poter concludere il proprio voto — non è possibile saltare
- Il voto finale di ogni giocatore è la **mediana** dei voti ricevuti, con uno scarto automatico di quelli troppo anomali (soglia configurabile per gruppo)
- Chiudendo la votazione, se era attivo il voto Uomo Partita dei partecipanti, l'admin vede un riepilogo di chi ha preso più voti prima di confermare — resta un suggerimento, si può sempre cambiare lì
- La card "🗳️ Votazione in corso" appare ovunque nelle liste partite finché la votazione resta aperta
- Richiede **Firebase attivo** per il gruppo — in modalità solo locale questa funzione non è disponibile

## Achievement e Albo d'Oro
Ogni giocatore sblocca automaticamente traguardi in base a quello che fa in campo (primo gol, 50 presenze, hat-trick, striscia di vittorie e molti altri) — nessuna azione richiesta. Alcuni achievement sono di **carriera** (restano per sempre, anche dopo l'archiviazione), altri legati alla singola stagione. Il catalogo completo, con chi ha sbloccato cosa, è in "Altro" → **Albo d'Oro**. Il Riepilogo Stagione include anche un capitolo dedicato agli achievement sbloccati in quella stagione specifica.

## Riepilogo Stagione
A fine stagione, durante l'Archiviazione, viene generato un riepilogo completo — consultabile sia come vista in app sia come PDF scaricabile: copertina, numeri della stagione, "Gli Oscar" (premi simpatici), tutte le classifiche, riepilogo partite, Annuario giocatori (con soprannome AI, statistiche e ruoli), formazioni migliori per taglia (5v5 fino a 11v11), curiosità (partita più pazza, manita della stagione, strisce più lunghe), Achievement della stagione. Si trova sempre in "Altro" → **Riepilogo Stagione**, o tra i **Riepiloghi Stagionali** per le stagioni passate — un box in home lo segnala appena pronto.

## Impostazioni disponibili a tutti
- Tema chiaro/scuro (default: **scuro** nell'onboarding, dal 18/8/2026)
- Font Grande
- Card Tutorial (si disattivano da sole dopo la prima partita)
- Le impostazioni "serie" (Firebase, AI, gestione dati) sono visibili ma richiedono il contesto giusto per essere utili — un giocatore normale non ha motivo di toccarle

---

# 2. Lato Admin

Tutto quello che serve agli amministratori del gruppo per la gestione quotidiana. Serve login (email/password Firebase) per qualsiasi azione di scrittura.

## Login
Icona ☁️ in alto accanto al nome del gruppo → "Login Firebase". Le credenziali sono gestite in Firebase Authentication (vedi `FIREBASE-SETUP.md` per come aggiungerne di nuove).

## Inserire una partita
Da una formazione pianificata, "⚽ Gioca questa" apre la scelta tra:
- **Uno alla Volta** (consigliato) — un giocatore per schermata, con foto grande, dati inseriti uno alla volta
- **Tutti Insieme** — tutti i giocatori in un'unica schermata, più veloce se i dati sono già pronti
- **Vota con gli amici** — salva la partita con voto in sospeso e apre una votazione condivisa (vedi "Pagelle Multi-Utente" sopra) invece di inserire i voti direttamente
- **Live** — segui la partita dal campo in tempo reale, con timer e registrazione degli eventi mentre accadono (vedi sezione dedicata sotto)

In tutte e quattro le modalità, il campo Rigore Segnato (🎯 RG) è affiancato al campo Gol — segnare un rigore incrementa automaticamente anche il conteggio Gol, non serve inserirlo due volte.

## Modalità Live
Pensata per seguire la partita dal campo mentre si gioca, invece di inserire tutto a fine partita a memoria.

**Avvio**: dopo "⚽ Gioca questa" → "Live", si sceglie in sequenza:
1. **Tempo Unico** o **Due Tempi** (con intervallo) — a seconda di come si gioca quel giorno
2. **Chi darà i voti a fine partita**: **"Li do io"** (il voto e l'Uomo Partita si impostano dal vivo, modificabili in ogni momento durante la partita) oppure **"Vota con gli amici"** (durante il tracciamento si vedono solo gli eventi — voto e Uomo Partita li decideranno i partecipanti con una votazione condivisa aperta automaticamente a fine partita, esattamente come nella modalità "Vota con gli amici" descritta sopra)

Fatte queste due scelte parte il cronometro. Si tocca un giocatore per registrare un evento (Gol, Assist, Autogol, Rigore Segnato/Sbagliato/Parato) con il minuto calcolato in automatico — un errore si corregge toccando la ✕ accanto all'evento nella lista sotto. Il Portiere Dichiarato resta sempre modificabile dal vivo, in entrambi i casi (non esiste un sistema di voto per quello).

**Cambi per infortunio**: stesso pulsante/schermata già usati dalle altre modalità, raggiungibile direttamente dalla schermata Live.

**Fine partita**: "Fine Partita" porta a una schermata di revisione dove tutto (voti, gol, assist, Portiere, Uomo Partita) è già precompilato dagli eventi registrati dal vivo e resta modificabile prima di confermare — utile per correggere un errore prima del salvataggio definitivo. Se era stata scelta "Vota con gli amici", da qui si apre direttamente la votazione condivisa.

**Se si esce dall'app durante una partita Live**: il cronometro continua a girare in sottofondo (il tempo trascorso si calcola sempre correttamente, anche dopo un'interruzione). Un indicatore in basso su ogni schermata permette di tornare alla partita in qualsiasi momento. Se l'app si chiude/crasha a metà, alla riapertura viene proposto di riprendere esattamente da dove ci si era fermati — nulla va perso.

**Annullare una partita Live**: il pulsante "✕ Annulla Partita" (visibile dopo aver scelto Tempo Unico/Due Tempi) elimina definitivamente tutto quello che era stato registrato — utile se si è iniziata per errore o non si vuole più tracciarla.

## Portiere Dichiarato
Per ogni partita si può indicare chi ha fatto il portiere in ciascuna squadra — opzionale, se non indicato si assume "a turno" (nessuno fisso). Si imposta durante l'inserimento del risultato o dopo da "Modifica Partita". Serve per la Classifica Clean Sheet (senza dichiarazione, nessuno la riceve per quella partita) e per il calcolo OVR pesato di chi gioca sia in porta sia fuori ruolo.

## Infortuni e Sostituzioni
Se durante la partita qualcuno si infortuna ed esce, sostituito da un altro giocatore già censito:
- Bottone dedicato "🩹 Sostituzioni per infortunio" in tutte e tre le modalità di inserimento
- Indica squadra, chi è uscito e chi è entrato — il sostituto prende voti/gol/assist come un giocatore normale, nessuna differenza nel calcolo
- Il collegamento infortunato→sostituto resta visibile ovunque: dettaglio partita, PNG del giornale (badge 🩹), testo di condivisione WhatsApp, Riepilogo Stagione
- Accorto solo dopo aver già salvato? La stessa funzione è disponibile anche da "Modifica Partita"
- **Riserve dichiarate in anticipo** (es. "giochiamo 6v6 ma siamo in più"): si impostano invece durante la creazione della formazione, in "Chi gioca oggi?"

## Gestione Giocatori
- Aggiungi/modifica/elimina giocatore (non eliminabile se ha già giocato partite nella stagione corrente)
- **Giocatore Mercenario**: per chi viene "spot" a completare le formazioni, senza far parte stabile del gruppo. Riceve un badge ⚔️ viola distintivo e una silhouette dedicata ovunque compaia; le sue statistiche continuano comunque a essere conteggiate normalmente. Nelle Impostazioni Gruppo si può attivare "Nascondi Mercenari da statistiche e home" per toglierli da classifiche e carosello senza toccare i loro numeri; nella schermata Giocatori c'è anche un filtro rapido indipendente
- Campo **"👑 Questo giocatore è anche un admin del gruppo"** — chi ha anche accesso Firebase in scrittura, serve per calcolare chi ha sempre diritto di voto nelle Pagelle Multi-Utente
- **PIN di voto**: dalla scheda del giocatore — genera/rigenera un PIN a 6 cifre per quel giocatore, necessario per le Pagelle Multi-Utente. Il PIN si vede **una sola volta** al momento della generazione — va comunicato subito al giocatore, non è recuperabile dopo, solo rigenerabile. **Il PIN dura per sempre** finché non lo si rigenera manualmente — non si azzera con l'archiviazione di fine stagione
- **Votazione condivisa di una partita**: da "Modifica Partita", apri/chiudi/riapri la votazione, ottieni il link da condividere
- **Toggle Assist**: impostazione **di gruppo** (non del singolo dispositivo) — nella gestione gruppo, per i gruppi che non vogliono tracciare gli assist. Rispettato ovunque nell'app (statistiche, card AI, Riepilogo Stagione)
- **Soglia di scarto voti anomali** (Pagelle Multi-Utente): impostazione di gruppo, sincronizzata su tutti i dispositivi
- Foto giocatore, infortunio, frase celebre, rivalità/affinità con altri giocatori, Numero Preferito, Squadra del Cuore

## Backup e Sync
- Il salvataggio di una partita sincronizza automaticamente su Firebase (upload)
- All'apertura dell'app, un controllo leggero verifica se ci sono aggiornamenti da scaricare
- **Backup manuale locale** (app, Impostazioni → Import/Export): esportazione JSON di giocatori/partite/stagioni archiviate per conservazione/ripristino sullo stesso dispositivo. **Nota**: non include PIN o sessioni di voto (vivono solo su Firebase), e attualmente non include correttamente le foto già migrate nella tabella separata (bug noto, non ancora corretto)
- **Backup completo da Inspector** (Manutenzione → Backup): il più completo, legge direttamente da Firebase — include giocatori, partite, stagioni archiviate, foto, **PIN dei giocatori**, **sessioni di voto** e **Riepiloghi Stagione**. È il backup da preferire prima di un'archiviazione di stagione o altre operazioni delicate
- **Zona Pericolo** (Impostazioni app): cancellazione dati locali (forza un resync completo da Firebase), rigenerazione manuale delle AI Cards, rigenerazione dei soprannomi dell'Annuario anche per un Riepilogo di una stagione già archiviata (con selettore di quale stagione)

## Archiviazione Stagione
A fine stagione: archivia tutte le partite/classifiche in una sezione storica, azzera le statistiche correnti (gol, assist, media voto, ecc.) mantenendo intatti i profili giocatore (uid, soprannome, nome, foto — questi non si azzerano mai, restano identici stagione dopo stagione). Genera anche il Riepilogo Stagione della stagione appena conclusa. Su un dispositivo diverso da quello che ha archiviato, sia le Stagioni Archiviate sia il Riepilogo Stagione vengono scaricati automaticamente da Firebase al primo avvio o sync, anche senza aver fatto login.

## Esempi Pratici
Nell'app questa stessa sezione è raggiungibile con un salto rapido dal pulsante "🎓 Vai agli Esempi Pratici" sotto il titolo del Manuale.

**👤 Come inserire un giocatore**
1. Vai su Giocatori → tocca il pulsante **+** in basso a destra
2. Inserisci almeno il nome — foto, ruolo, soprannome, piede preferito sono facoltativi ma consigliati
3. Se è qualcuno preso "spot" per una sola serata, spunta **"Giocatore Mercenario"** — riceve un badge dedicato e puoi nasconderlo dalle classifiche in un secondo momento senza perdere le sue statistiche
4. Salva — è subito disponibile per essere inserito in una formazione

**⚽ Come creare una formazione — wizard a 3 passi**
1. Tocca il pallone colorato al centro della barra in basso → "➕ Nuova" → "⚽ Nuova Formazione"
2. **Passo 1 — 📅 Dettagli Partita**: data, orario, campo
3. **Passo 2 — 👥 Chi gioca oggi**: seleziona chi gioca stasera, quante riserve per squadra, e se vuoi nascondere i Mercenari da questa selezione (chip dedicato, indipendente dal filtro della schermata Giocatori)
4. **Passo 3 — ⚙️ Come dividiamo le squadre**: scegli come bilanciarle
   - **📊 Consigliata** — un algoritmo statistico calcola squadre equilibrate in base a voti/gol/presenze di ognuno. Veloce, nessuna AI richiesta, nome squadra scelto da una lista buffa
   - **🤖 AI** — la stessa idea ma affidata all'intelligenza artificiale, che tiene conto anche di ruoli/caratteristiche e propone nomi squadra più mirati (usa rivalità/affinità tra i presenti quando ha senso). Richiede una API key configurata
   - **✏️ Manuale** — le formi tu trascinando i giocatori, per il controllo totale. Per il nome squadra c'è un pulsante 🎲 "Genera nome" (usa l'AI se configurata, altrimenti la stessa lista buffa della Consigliata)
5. Salva — la trovi tra le formazioni pronte, pronta per "⚽ Gioca questa" quando è il momento. Sotto al nome trovi anche una previsione con le **percentuali di vittoria** di ciascuna squadra (e pareggio) e un breve commento — generato dall'AI se configurata (tranne che per la Consigliata, che usa sempre il commento algoritmico), altrimenti da un testo che varia in base a rivalità tra i presenti, capocannoniere di serata e forma recente dei giocatori più forti. Se modifichi la formazione (✏️) la previsione si ricalcola da sola, e conta anche quanti titolari ha ogni squadra: con un 10 contro 2 la squadra in superiorità numerica parte nettamente favorita

**🏟️ Vista Campo (v1.947)**: sulla card di ogni formazione c'è l'interruttore «Elenco | Campo». In «Campo» le due squadre sono schierate per ruolo (portiere in porta, poi difesa, centrocampo e attacco; i Jolly dove c'è meno gente), con l'OVR di ognuno, l'OVR medio di squadra in alto e le riserve in panchina. L'app ricorda l'ultima scelta. Per spostare i giocatori resta l'editor ✏️.

**📤 Come condividere una formazione con un altro dispositivo**
1. Apri la formazione → "📤 Invia" — genera un codice a 6 cifre (valido 48 ore) oppure copia un testo da incollare direttamente su WhatsApp
2. Sull'altro dispositivo: "📥 Ricevi Formazione" → inserisci il codice, oppure incolla il testo ricevuto
3. Arrivano correttamente anche le riserve, l'orario/luogo partita, e il metodo con cui è stata generata (così una Consigliata ricevuta non richiama mai l'AI per errore). Se un giocatore non viene trovato nel gruppo di chi riceve, un avviso lo segnala invece di ometterlo in silenzio
4. Nel testo WhatsApp e nella PNG condivisibile, i giocatori riserva sono etichettati chiaramente (badge 🪑 nella PNG, "(riserva)" nel testo)

**🤖 Come configurare l'AI**
1. Vai su Altro → Impostazioni → sezione AI
2. Scegli un provider (Gemini è quello consigliato, ha un livello gratuito generoso)
3. Tocca "❓ Come prendere una API key gratuita?" per le istruzioni passo-passo dirette al sito del provider
4. Incolla la chiave nel campo apposito — si salva da sola
5. Da questo momento tutte le funzioni AI (formazioni, card, commenti, nomi squadra mirati) si attivano da sole — senza chiave, l'app usa comunque dei ripieghi automatici dove possibile

**🗳️ Come mettere i voti — o farli votare agli altri**
Per inserire tu i voti a fine partita, usa "Uno alla Volta" o "Tutti Insieme" da "Gioca questa" — qui invece il percorso per farli votare direttamente ai partecipanti.
1. Inserita la formazione, vai su "⚽ Gioca questa"
2. Scegli "🗳️ Vota con gli amici"
3. Indica chi ha fatto il portiere fisso, o metti "A turno" se non c'è stato uno fisso
4. Inserisci chi ha segnato, fatto autogol, assist ecc. (il resto delle statistiche, i voti li daranno i partecipanti)
5. Avanti
6. Decidi: l'Uomo Partita lo scegli tu, o lo votano anche quello i partecipanti?
7. Salva e Apri il voto
8. Ti arriva un link — incollalo nel gruppo WhatsApp. Se lo perdi, lo ritrovi sempre andando sull'ultima partita in Partite → Modifica
9. Per votare serve un PIN personale a testa (segreto). Si genera da Giocatori → apri il giocatore → "➕ Genera" in basso — esce un PIN a 6 cifre, comunicalo tu. Va fatto per ogni giocatore che vuoi far votare; se qualcuno lo perde, si rigenera dallo stesso punto
10. Chi riceve il link inserisce il PIN e il sistema lo riconosce da solo — nessun login, nessuna app da scaricare. Si può votare e rivotare quante volte si vuole, conta sempre solo l'ultimo voto dato (vale anche per te: usa il tuo link e il tuo PIN, tocca votare pure a te!)
11. Quando ti sembra il momento giusto, vai sulla partita → Modifica → "Controlla stato votazione" (ti dice quanti hanno votato) → "🔒 Chiudi e Pubblica" — il sistema calcola la media (scartando i voti troppo fuori scala) e aggiorna tutto da solo. Ci mette 1-2 minuti, lascialo lavorare

## Quando usare l'Inspector invece dell'app
L'Inspector (`firebase-inspector.html`) è uno strumento **separato** per diagnostica e correzioni di emergenza — non serve per la gestione quotidiana (quella si fa dall'app). Usarlo per:
- Controllare lo stato di salute del database (Dashboard con semafori)
- Correggere dati inconsistenti (id legacy, partite senza matchUUID, ecc.)
- Vedere chi ha un PIN di voto impostato e chi no, e il dettaglio delle votazioni in corso (chi ha votato chi, incluso l'Uomo Partita se votato dai partecipanti)
- Backup/ripristino avanzato (il più completo disponibile, vedi sopra), pulizia Firebase, log di attività

**Importante**: una correzione fatta via Inspector agisce solo su Firebase — se un telefono ha ancora dati locali vecchi e fa un upload dopo la correzione, la sovrascrive. Dopo ogni correzione via Inspector, usare **"⚡ Forza Sync Globale"** (Manutenzione → Sync) per far riscaricare tutto a tutti i dispositivi prima che possano ricaricare dati vecchi.

**Versione e aggiornamento**: l'Inspector ha un proprio numero di versione e un banner di aggiornamento automatico basato su `inspector-version.json` — nessun Service Worker/cache da pulire, "aggiornare" significa solo ricaricare la pagina dalla rete.

---

# 3. Lato Tecnico

Visione d'insieme — per il dettaglio delle regole/lezioni tecniche vedi `REGOLE-PROGETTO.md`, per la configurazione Firebase vedi `FIREBASE-SETUP.md`.

## Architettura
- **Single-file**: `amici-fc.html` (tutto: HTML, CSS, JS, Vue 3 via CDN) + `sw.js` (service worker) + `version.json`. Nessun build step, nessun bundler.
- **Dexie.js** (IndexedDB) per i dati locali sul dispositivo
- **Firebase Realtime Database** per la sincronizzazione multi-dispositivo — path radice dati: `amicifc/...`
- **Gemini AI** (con Groq come fallback) per le AI Cards
- Strumento companion: `firebase-inspector.html`, file separato, stessa architettura single-file

## Sincronizzazione
- **Download** (`syncFromCloud`): "Firebase è la bibbia" — cancella i dati locali del gruppo e reimporta esattamente da Firebase. Se c'è un upload pendente lo carica PRIMA (guardia anti-wipe); `force=true` la salta ed è usato solo dal Ripristino totale e dal force-sync admin
- **Upload** (`syncToCloud`): payload dal locale ma, dalla v1.912, con **merge** su Firebase sia per le partite (per `matchUUID`/`updatedAt`) sia per i **giocatori** (per `uid`/`updatedAt`; solo-cloud tenuti; **lapidi** `deletedPlayers` per i giocatori eliminati, valide solo se più recenti dell'ultima modifica del giocatore). Le AI Cards fanno merge a parte
- **Scritture admin** (`syncAdminWrite`, v1.912): giocatore nuovo/modificato/eliminato/importato, foto ottimizzate → flag pendente + 3 tentativi + toast chiaro (online / solo sul dispositivo)
- **Controllo leggero** (`checkSyncNeeded`): confronta `syncVersion` e `lastModified` per **uguaglianza** (`localSyncTs` = ultimo lastModified visto o scritto da noi; niente più tolleranza di 30s). Ogni 2 minuti (periodico), non scarica se l'utente sta scrivendo o è in creazione partita/formazione, pausa 10 min dopo un download fallito. Scrittura `deviceVersions` al massimo 1 volta/ora
- **Swipe in home / pulsante Aggiorna** (`smartRefresh`): carica prima l'eventuale pendente, poi check leggero, scarica solo se serve; messaggi: aggiornato / già aggiornato / offline / non riuscito
- **Ripristino totale da Firebase**: Impostazioni → Zona Pericolo (con conferma, avvisa se ci sono modifiche non caricate); prima erano i pulsanti Scarica / Scarica senza foto in Azioni Cloud
- **Pull silenzioso delta**: oltre al sync principale, esistono meccanismi dedicati e separati per scaricare su un dispositivo nuovo le Stagioni Archiviate e i Riepiloghi Stagione mancanti — girano automaticamente, anche senza login, se le regole Firebase permettono la lettura pubblica

## Sicurezza Firebase
- `.read: true` a livello radice — chiunque abbia l'indirizzo del database può leggere quasi tutto (non è un errore, è il modello di fiducia dell'app: nessun vero backend)
- `.write` riservato agli admin autenticati (email/password Firebase)
- `amicifc/votePins` e `amicifc/votes/*/*entries` hanno letture riservate agli admin — i PIN (hashati SHA-256, mai in chiaro) e i voti dei singoli non sono pubblici come il resto
- Vedi `firebase-security-rules.json` per il testo esatto in vigore

## AI Cards — pattern comune da conoscere
Le AI Cards (TrashTalk, HoF, Soprannomi, Pronostico, Telecronista) condividono un pattern di auto-rigenerazione basato su un flag a tempo (localStorage) + verifica su Firebase. Il prompt dei soprannomi ha un vincolo esplicito di lunghezza (confronto max 30 parole, motivazione max 60) per restare coerente indipendentemente da quale modello AI risponde in una data sessione (i modelli hanno verbosità naturale diversa a parità di budget token).

## Pagelle Multi-Utente — architettura
Funzionalità completa e matura, in produzione da fine luglio 2026.

- Chi vota: chi ha giocato quella partita + admin (anche se non hanno giocato), identificati dal campo `isAdminGruppo` sulla scheda giocatore
- Auto-voto consentito
- Condivisione: link unico per partita (`amici-fc.html?vota=<matchUUID>`) via WhatsApp/Telegram, funziona su qualsiasi dispositivo/browser senza bisogno dell'app installata
- Identità: PIN personale a 6 cifre per giocatore, salvato come hash SHA-256 (mai in chiaro), verificato dalle regole di sicurezza Firebase stesse — nessun server necessario. Il PIN è legato al giocatore (uid) + nome del gruppo, non alla stagione — dura per sempre finché non lo si rigenera manualmente
- Aggregazione: mediana ± soglia di scarto configurabile — scarta i voti troppo anomali prima di fare la media
- Uomo Partita opzionalmente votato dai partecipanti stessi, con scelta obbligatoria (non si può saltare) quando questa modalità è attiva per la partita
- Chiusura: da qualsiasi admin, dall'app — calcola la media, completa il salvataggio partita, sincronizza a tutti i dispositivi
- Supervisione: vista dedicata in Inspector ("Votazioni", dentro Manutenzione) — chi ha votato/chi manca, stato PIN, dettaglio voti per giocatore, breakdown Uomo Partita se votato dai partecipanti

## File di progetto
| File | Scopo |
|---|---|
| `amici-fc.html` / `sw.js` / `version.json` | App principale |
| `firebase-inspector.html` / `inspector-version.json` | Strumento diagnostico/admin, backup/ripristino avanzato |
| `CHANGELOG.md` | Storico versioni |
| `REGOLE-PROGETTO.md` | Regole tecniche vincolanti, lezioni apprese |
| `FIREBASE-SETUP.md` | Configurazione Firebase da zero + regole di sicurezza |
| `PROMPT-PROSSIMA-CHAT.md` | Handoff tra sessioni di sviluppo |
| `MANUALE-AMICI-FC.md` | Questo file — come funziona l'app, tre punti di vista |


### Provider AI (v1.913)

Impostazioni → AI: **Gemini** (consigliato, prova 3.6 Flash → 3.8 Flash → 2.5 Flash-Lite), **Groq** gratuito (GPT-OSS 120B, riserva Qwen 3.8) o **OpenRouter** con modelli gratuiti (Gemma 4 31B predefinito, Gemma 4 26B, Nemotron 3 Ultra, Ling 3.2 Flash). Usa «Testa connessione» dopo aver inserito la chiave.


### Articolo della partita e risultato previsto (v1.915)

Ogni articolo è scritto nello stile di una grande firma del giornalismo sportivo scelta a rotazione (Brera, Viola, Ciotti, Montes, Mura, Pizzul, Caressa, Processo del Lunedì), sempre ironico, con risultato, marcatori, voti, note dal campo e curiosità della stagione. L'AI vede gli ultimi articoli per non ripeterli e il testo finisce sempre con una firma simpatica. Funziona con qualunque provider AI configurato. I soprannomi/Identikit AI evitano di ripetere quelli già assegnati agli altri giocatori. Il **Risultato più probabile** delle formazioni è calcolato dai gol medi reali del gruppo e dalla forza delle squadre: è lo stesso nel testo, nel PNG e nel commento AI.


### Zona Pericolo protetta (v1.916)

La Zona Pericolo (Impostazioni) compare solo agli admin con login Firebase. La prima volta chi la apre imposta la **parola segreta del gruppo** (min. 6 caratteri, salvata su Firebase solo come impronta); poi serve per sbloccarla. Dopo 3 errori blocco di 5 minuti; si richiude da sola dopo 5 minuti. Reset, Reset totale, Ripristino totale e cancellazione storico Riepiloghi chiedono anche di scrivere una parola di conferma. Parola dimenticata: cancellare il nodo `amicifc/security/zonaPericolo` dalla Console Firebase e reimpostarla.


### Commento AI automatico (v1.925)
Se è configurata almeno una chiave AI, dopo "Salva partita" l'articolo si scrive da solo in background: il salvataggio non aspetta. Appena pronto viene sincronizzato e gli altri lo ricevono da soli (~2 minuti) o con lo scroll in basso dalla Home. Con la votazione condivisa si genera alla chiusura dei voti. Se l'AI non risponde, si riprova al prossimo avvio; se il dispositivo che ha salvato non riapre l'app, un altro admin con chiave AI genera il commento al suo posto.

### Palloni stagionali (v1.923)
Il pallone centrale cambia col calendario: Classic (sempre), Champions 15 set–1 giu, Special 15 lug–31 ago, Inverno 21 dic–20 mar, Natale 8 dic–6 gen, Capodanno 31 dic–3 gen (vince il periodo più speciale). Dall'Inspector → Palloni stagionali si può forzare un tema per tutti.

### Chiavi AI condivise (v1.923)
Un admin può inserire le chiavi AI dall'Inspector (🔑 Chiavi AI condivise, cifrate, con tasto Prova) oppure dall'app con «☁️ Condividi le mie chiavi» (Impostazioni → AI). Gli altri admin le caricano da soli; se hanno una chiave propria usano quella.

### Cronaca della settimana — stile Mosca (v1.916)
Ogni lunedì l'AI scrive una cronaca scherzosa (nome storpiato, scoop e voci di mercato inventate) sui giocatori dell'ultima partita (con la loro forma nelle ultime 5; dalla v1.942, prima: almeno 2 presenze nelle ultime 5). Dalla v1.938 esce il giorno dopo la partita, non più il lunedì. Appare nella home, si condivide come immagine, si rigenera da Impostazioni → Zona Pericolo → Cronaca della settimana. Dall'Inspector (Cronaca Mosca) si vede ed elimina; la parola della Zona Pericolo si cambia/azzera da Inspector → Parola Zona Pericolo.


### Invita giocatori (v1.921) — dalla v1.934 è la schermata «Invita»
Menu Altro → **Invita** (o card «Invita gli amici» nel carosello della home; in Impostazioni → Utilità resta un pulsante «Apri»). La schermata ha due scelte: 1) invitare un giocatore nel proprio gruppo; 2) far conoscere l'app a un altro gruppo (link generico all'app, istruzioni di installazione, link alla guida su GitHub). Per la prima scelta l'app genera il link `…/amici-fc.html?db=<Firebase>&g=<gruppo>` con il messaggio per WhatsApp (istruzioni Android/iPhone incluse). Il link si collega da solo solo su installazioni vuote e accetta solo indirizzi Firebase. Su iPhone aggiungere l'app alla Home mentre il link è aperto.

### Effetti sonori e formazioni AI (v1.930)
Impostazioni → Configurazione → Effetti sonori (acceso di default): suono del pallone centrale e fischio finale con boato quando si salva una partita nuova (in tutte e quattro le modalità). Le formazioni con AI usano la stessa catena di provider e le stesse chiavi (anche condivise) delle altre funzioni AI.

### Lingua e traduzioni (v1.935)
Impostazioni → Configurazione → Lingua (Italiano / English). Il testo italiano nel codice è la chiave di traduzione (`t('…')`); le traduzioni stanno in `lang/<codice>.json` (da pubblicare nella cartella `lang/`). Se una voce manca resta in italiano. Con l'inglese anche i testi scritti dall'AI escono in inglese. La conversione delle schermate procede a blocchi: finora barra, menu Altro, tessere home e schermata Invita.

### Pronostico e Cronaca più mirati (v1.942)
Il **Pronostico** sceglie primo marcatore, MVP e «disastro annunciato» solo tra i giocatori delle **ultime 3 partite**, con i loro numeri reali in quelle partite (presenze, gol, autogol, voto) più i totali di stagione: se l'AI cita qualcuno che non c'è, la risposta viene scartata. La **Cronaca** racconta i giocatori dell'**ultima partita**. Il **Trash Talk** di una partita lo scrive solo chi lo genera: il sync non salva più le card in memoria sotto la data dell'ultima partita.
