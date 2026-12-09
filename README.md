<p align="center">
  <img src="logo.png" width="120" alt="Amici FC">
</p>

<h1 align="center">⚽ Amici FC</h1>
<p align="center"><b>«Dove i campioni nascono… e litigano!»</b><br>
L'app per il tuo calcetto settimanale tra amici: squadre, risultati, pagelle, classifiche e commenti dell'AI.</p>

<p align="center">
  <a href="https://alby210amrg.github.io/AmiciFC/amici-fc.html"><b>▶ Prova l'app</b></a> ·
  <a href="README.en.md">🇬🇧 English</a>
</p>

<p align="center">
  <img alt="PWA" src="https://img.shields.io/badge/PWA-installabile-3A7BFF">
  <img alt="Offline" src="https://img.shields.io/badge/funziona-offline-A6FF4D">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-opzionale-FF8C00">
  <img alt="Licenza" src="https://img.shields.io/badge/licenza-tutti%20i%20diritti%20riservati-lightgrey">
</p>

<p align="center">
  <img src="docs/screenshots/home.png" width="19%" alt="Home">
  <img src="docs/screenshots/statistiche.png" width="19%" alt="Statistiche">
  <img src="docs/screenshots/partite.png" width="19%" alt="Partite">
  <img src="docs/screenshots/dettaglio-partita.png" width="19%" alt="Dettaglio partita">
  <img src="docs/screenshots/giocatori.png" width="19%" alt="Giocatori">
</p>

---

## 🎯 Cos'è

Amici FC è una **Progressive Web App** per gestire un gruppo di calcetto amatoriale: la installi sul telefono come una vera app, non serve un account né un server. Tieni traccia di ogni partita, dei gol, degli assist e dei voti, e a fine stagione hai classifiche, riepilogo e un archivio di tutto quello che è successo in campo, con quel tocco di sfottò che rende il gruppo vivo.

Pensata per gruppi reali (quella che la usa ogni giovedì conta circa 28 giocatori) e per persone non tecniche: poche schermate, tutto in italiano, tutto dal telefono.

## ✨ Cosa fa

| | |
|---|---|
| 👥 **Squadre bilanciate** | Formazioni generate dall'**AI**, da un algoritmo statistico («Consigliata») o composte a mano trascinando i giocatori. |
| ⚽ **Quattro modi per registrare la partita** | **Uno alla volta**, **Tutti insieme**, **Vota con gli amici** e **Live** (cronometro e gol in diretta). |
| 🗳️ **Pagelle votate da tutti** | Ogni giocatore vota i compagni dal suo telefono con un PIN personale. Il voto finale è la mediana, con scarto automatico degli anomali. |
| 🏅 **Classifiche e OVR** | Gol, assist, media voto, punti, Overall in stile FIFA, clean sheet, Uomo Partita e altre. Filtro per stagione. |
| 🤖 **AI ovunque (opzionale)** | Commenti da telecronista, articolo di giornale, Hall of Fame/Shame del mese, pronostici e Trash Talk. Mai un requisito: le statistiche non dipendono dall'AI. |
| 🖼️ **Card pronte per WhatsApp** | Formazione, risultato, pagelle e scheda giocatore in PNG, con un testo già pronto da condividere. |
| 📖 **Riepilogo stagione** | A fine stagione un riepilogo completo, anche in PDF: numeri, classifiche, annuario, formazioni migliori, curiosità. |
| 🏆 **Achievement** | Traguardi sbloccati in automatico: primo gol, hat-trick, 50 presenze, strisce di vittorie. |
| 🔊 **Effetti sonori** | Pallone sul pulsante centrale e fischio finale quando salvi la partita (disattivabili). |

## 🚀 Come funziona

1. **Crea il gruppo** e aggiungi i giocatori (nome, ruolo, piede, foto).
2. **Giovedì sera**: scegli chi gioca, genera le squadre e inizia la partita.
3. **Registra il risultato** in uno dei quattro modi: gol, assist, portiere, rigori, infortuni e sostituzioni.
4. **Raccogli le pagelle**: con «Vota con gli amici» mandi un link nel gruppo WhatsApp e ognuno vota dal suo telefono.
5. **Condividi**: l'app prepara l'immagine del risultato e il testo, tu li invii al gruppo.
6. **A fine stagione** archivi e ottieni il riepilogo.

## 📲 Installazione

Non c'è nulla da scaricare da uno store.

- **iPhone (Safari)**: apri il link → tocca **Condividi** → **Aggiungi alla schermata Home**.
- **Android (Chrome)**: apri il link → menu ⋮ → **Installa app** (o **Aggiungi a schermata Home**).
- **Computer (Chrome/Edge)**: apri il link e clicca l'icona di installazione nella barra degli indirizzi.

Al primo avvio un wizard ti guida passo dopo passo. L'app si aggiorna da sola quando esce una nuova versione.

## ☁️ Con Firebase o senza?

| | **Senza Firebase** (predefinito) | **Con Firebase** (gratuito) |
|---|---|---|
| Dati | Solo sul tuo dispositivo (IndexedDB) | Sincronizzati su tutti i telefoni del gruppo |
| Configurazione | Nessuna | Un progetto gratuito su Firebase Realtime Database |
| Gestione partite | Un dispositivo | Più admin che registrano le partite |
| «Vota con gli amici» | Non disponibile | Disponibile (link con PIN) |
| Ideale per | Provare l'app o gruppi con un solo organizzatore | Gruppi veri con più persone coinvolte |

**Configurare Firebase, passo dopo passo** (circa 10 minuti, tutto gratuito):

1. **Crea il progetto**: vai su [console.firebase.google.com](https://console.firebase.google.com/) → *Aggiungi progetto* → dai un nome (es. `calcetto-giovedi`). Google Analytics non serve: puoi disattivarlo.
2. **Crea il database**: menu a sinistra → *Build* → **Realtime Database** → *Crea database* → scegli la regione più vicina → avvia in **modalità bloccata** (le regole vere le incolli al punto 5).
3. **Copia l'URL del database**: in cima alla pagina del database, ha la forma `https://calcetto-giovedi-default-rtdb.europe-west1.firebasedatabase.app`.
4. **Attiva il login**: *Build* → **Authentication** → *Inizia* → metodo **Email/Password** → *Abilita*. Poi *Users* → *Aggiungi utente* e crea un utente (email e password) per ogni persona che potrà **modificare** i dati, cioè gli admin. Chi guarda soltanto non ha bisogno di un account.
5. **Incolla le regole di sicurezza**: Realtime Database → scheda *Regole* → sostituisci tutto con il contenuto di [`docs/firebase-rules.json`](docs/firebase-rules.json) → *Pubblica*. Con queste regole i dati del gruppo sono leggibili da tutti, la scrittura è riservata a chi ha fatto login, e i PIN e i voti stanno in un ramo privato.
6. **Copia la Web API Key**: *Impostazioni progetto* (⚙️) → *Generali* → *Le tue app* → crea una **app Web** se non c'è (basta il nome) → copia il valore `apiKey`.
7. **Collega l'app**: nell'app tocca l'icona ☁️ vicino al nome del gruppo, incolla **URL del database** e **API Key**, poi accedi con email e password creati al punto 4. Da quel momento i dati si sincronizzano tra tutti i telefoni.
8. **Sugli altri telefoni**: apri il link che ti genera «Invita giocatori» (menu Altro): il gruppo è già collegato e per consultare i dati non c'è nulla da configurare (gli admin devono solo accedere con la loro email e password).

> 💡 **Vuoi limitare la scrittura ad alcune email?** Nelle regole sostituisci ogni `auth != null` con `auth != null && (auth.token.email === 'admin1@esempio.it' || auth.token.email === 'admin2@esempio.it')`. Così anche chi ha un account ma non è nell'elenco non può scrivere.

> 🔒 Non spostare PIN e voti dentro il ramo `amicifc`: è leggibile da tutti. Le regole qui sopra li tengono in `amicifc_private`.

Dentro l'app trovi la stessa guida, anche in ☁️ → **«Come configurare Firebase?»**. Se qualcosa non torna, l'**Inspector** (`firebase-inspector.html`) permette di controllare e correggere i dati.

## 🤖 Configurare l'AI (facoltativo)

1. **Impostazioni → Configurazione AI**.
2. Scegli un provider: **Gemini** e **Groq** sono gratuiti e senza carta di credito; **OpenRouter** e **ChatGPT** sono alternative.
3. Incolla la tua chiave: nella stessa schermata trovi i link per ottenerla.
4. Gli admin possono condividere le chiavi con il resto del gruppo, così i commenti partono anche da altri dispositivi.

Le chiavi restano nel browser e vengono inviate soltanto al provider che scegli.

## 🛠️ Tecnologia

Vue 3 (CDN, nessun build) · Dexie.js (IndexedDB) · Firebase Realtime Database (opzionale) · Gemini / Groq / OpenRouter / ChatGPT · Canvas API, html2canvas e jsPDF · Service Worker.
L'app è un unico file HTML, pubblicato su GitHub Pages.

Per chi amministra il gruppo c'è anche **`firebase-inspector.html`**, uno strumento separato per backup, diagnostica, statistiche e correzioni avanzate.

## 📁 File del progetto

```
AmiciFC/
├── amici-fc.html            # L'app completa
├── sw.js                    # Service Worker (offline e aggiornamenti)
├── version.json             # Versione corrente per l'aggiornamento automatico
├── firebase-inspector.html  # Strumento admin/diagnostico
├── inspector-version.json
├── logo.png
├── docs/                    # Screenshot e regole Firebase
├── CHANGELOG.md             # Storico versioni
├── README.md · README.en.md
└── LICENSE
```

## 📱 Compatibilità

Android (Chrome) · iOS (Safari) · Desktop (Chrome, Edge). Installabile come PWA e funzionante offline.

## 🧾 Crediti e licenza

Creato e sviluppato da **Alby** ⚽ — *«Il calcetto non è solo uno sport, è una filosofia di vita… e di amicizie!»*

**Tutti i diritti riservati.** Puoi usare l'app online; per riutilizzare il codice serve l'autorizzazione dell'autore (vedi [LICENSE](LICENSE)).

## Crediti foto
Le 5 foto di archivio del Giornale (incorporate nell’app) provengono da [Pexels](https://www.pexels.com) e sono usate secondo la [licenza Pexels](https://www.pexels.com/license/) (uso e modifica liberi, attribuzione non obbligatoria). Vengono mostrate solo modificate (bianco e nero a punti).
