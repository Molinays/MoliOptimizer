<p align="center">
  <img src="docs/images/logo.png" alt="MoliOptimizer" width="96" height="96">
</p>

<h1 align="center">MoliOptimizer 4.5</h1>

<p align="center">
  <strong>Guida all'uso.</strong><br>
  Scansione del PC, ottimizzazioni scelte da te, backup e ripristino.
</p>

<p align="center">
  <img alt="Windows" src="https://img.shields.io/badge/WINDOWS-7%20%7C%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white">
  <img alt="Versione" src="https://img.shields.io/badge/VERSIONE-4.5.0-2563EB?style=flat-square">
</p>

---

## Indice

1. [Quale file scaricare](#1-quale-file-scaricare)
2. [Primo avvio](#2-primo-avvio)
3. [La schermata Ottimizzazioni](#3-la-schermata-ottimizzazioni)
4. [Debloat, Privacy, Prestazioni, Servizi, Avvio, Pulizia](#4-debloat-privacy-prestazioni-servizi-avvio-pulizia)
5. [App Store](#5-app-store)
6. [ISO](#6-iso)
7. [Playbook](#7-playbook)
8. [Attivazione e Office](#8-attivazione-e-office)
9. [Pericolosa](#9-pericolosa)
10. [Ripristino](#10-ripristino)
11. [Aggiornamenti](#11-aggiornamenti)
12. [Domande e problemi comuni](#12-domande-e-problemi-comuni)
13. [Licenza](#13-licenza)

---

## 1. Quale file scaricare

Ogni pacchetto è **un solo `.exe`**: non servono altri file accanto, installer o cartelle. Copia l'exe dove preferisci e avvialo con doppio clic.

| File | Interfaccia | Windows | Note |
|---|---|---|---|
| **MoliOptimizer.exe** | Web (HTML) | 10 e 11, 64 bit | Usa WebView2, già presente su Windows 10/11 aggiornati. È il file consigliato sui PC moderni. |
| **MoliOptimizerFast-IT.exe** | Classica, in italiano | 7, 8.1, 10 e 11 | Non usa WebView2. Serve PowerShell 5.1, incluso in Windows 7 e successivi. |
| **MoliOptimizerFast-EN.exe** | Classica, in inglese | 7, 8.1, 10 e 11 | Come sopra, con l'interfaccia in inglese. |

- Non c'è nulla da installare e nessun servizio resta attivo dopo la chiusura.
- Se Windows mostra l'avviso **"Windows ha protetto il PC"**, premi **Ulteriori informazioni → Esegui comunque**: l'exe non è firmato digitalmente. Controlla l'hash SHA-256 pubblicato con la release prima di eseguirlo (vedi [Domande e problemi comuni](#12-domande-e-problemi-comuni)).
- Le versioni Fast chiedono i permessi di amministratore all'avvio (UAC). La versione Web li chiede solo quando applichi qualcosa: senza permessi puoi comunque consultare il piano.

---

## 2. Primo avvio

1. Avvia l'exe e conferma la richiesta di amministratore, se compare.
2. Compare la schermata di caricamento con la barra di avanzamento: interfaccia, cataloghi, connessione al motore e scansione del PC.
3. La finestra principale si apre a scansione conclusa, con il piano già pronto.

La scansione iniziale è **in sola lettura**: legge hardware, dischi, app installate, servizi, voci di avvio e cache. Non modifica nulla.

---

## 3. La schermata Ottimizzazioni

<p align="center">
  <img src="docs/images/readme-01-piano.png" alt="Schermata Ottimizzazioni con piano personalizzato" width="1000">
</p>

In alto trovi tre riquadri: **punteggio del PC**, **RAM libera** e **cache recuperabile**. Sotto, le schede con tutte le voci disponibili.

| Scheda | Cosa contiene |
|---|---|
| **Per il tuo PC** | Il piano consigliato, costruito sull'hardware e sullo stato reale del PC. |
| **Debloat** | App preinstallate di Windows che puoi rimuovere. |
| **Privacy** | Telemetria, ID pubblicitario, suggerimenti, cronologia, AutoPlay e voci simili. |
| **Prestazioni** | Piano energetico, Game Mode, TRIM, animazioni, latenza di rete e tweak hardware. |
| **Servizi** | Servizi Windows con il tipo di avvio consigliato. |
| **Avvio** | Programmi che partono con Windows. |
| **Pulizia** | File temporanei, cache delle app e residui. |
| **Ripristino** | Ritorno al backup o ai valori predefiniti di Windows. |

**Come si applica qualcosa**

1. Spunta le voci che vuoi (oppure **Seleziona tutto**).
2. Premi **Applica consigliati** per le voci del piano, **Applica tutto** per tutte le selezioni delle schede, o **Applica** dentro una singola scheda.
3. Conferma il riepilogo.
4. Leggi l'esito nella finestra dei risultati e nella **Console** in basso: ogni voce riporta `OK` oppure il motivo dell'errore.

Le modifiche che richiedono i privilegi di amministratore possono far comparire l'UAC. Se non hai i permessi, la barra in alto lo segnala e il pulsante **Richiedi admin ora** riavvia l'app con i privilegi.

Nessuna voce viene applicata senza una selezione esplicita e una conferma.

---

## 4. Debloat, Privacy, Prestazioni, Servizi, Avvio, Pulizia

**Debloat** — seleziona le app e premi **Applica**. Le app rimosse non sono ripristinabili automaticamente: per riaverle serve reinstallarle da Microsoft Store. Le voci protette o non rimovibili vengono segnalate, non contate come completate.

**Privacy e Prestazioni** — ogni voce mostra il valore che verrà scritto. Dopo l'applicazione il valore viene riletto: un errore non viene mai presentato come successo.

**Servizi** — scegli il tipo di avvio (automatico, manuale, disabilitato) e applica. Il servizio viene arrestato quando necessario e lo stato finale è verificato.

**Avvio** — disattiva le voci che non ti servono. La voce viene disattivata tramite `StartupApproved`, senza cancellare il programma.

**Pulizia** — seleziona le voci (o le cache delle app trovate dalla scansione) e premi **Applica**. Il risultato mostra lo spazio realmente liberato; le cartelle in uso possono essere saltate.

**RAM** — la sezione Memoria mostra l'uso attuale e permette di liberare la memoria di lavoro; è separata dalle ottimizzazioni.

---

## 5. App Store

<p align="center">
  <img src="docs/images/readme-04-app-store.png" alt="App Store con catalogo programmi" width="1000">
</p>

Catalogo di programmi installabili con **winget** (Chrome, Firefox, 7-Zip, VS Code, strumenti di sistema e altro).

1. Cerca per nome o scegli una categoria.
2. Seleziona una o più schede.
3. Premi **Installa**.
4. winget scarica e installa i programmi dai siti ufficiali; l'esito compare nella Console.

Se winget non è disponibile, l'app lo segnala. L'App Store installa solo i programmi che selezioni: non aggiorna né rimuove quelli già presenti.

---

## 6. ISO

<p align="center">
  <img src="docs/images/readme-05-iso.png" alt="Catalogo ISO con distribuzioni Linux e sistemi di ripristino" width="1000">
</p>

Elenco di immagini ISO per installare o provare un sistema, con il link al **download ufficiale del produttore**. Include Windows, distribuzioni Linux, distro per il gaming e strumenti di ripristino.

1. Cerca per nome o filtra per categoria (`OS`, `Linux`, `Gaming`, `Security`, `Server`, `Recovery`).
2. Premi **Scarica** sulla scheda: si apre la pagina ufficiale nel browser.
3. Masterizza l'ISO su USB con Rufus (presente nell'App Store) o con lo strumento indicato dal produttore.

MoliOptimizer non scarica né ospita le ISO: apre solo la pagina ufficiale.

---

## 7. Playbook

Raccolta di guide, progetti e strumenti della community, con ricerca e filtri. Ogni scheda apre la pagina del progetto. È materiale di consultazione: nessuna voce viene eseguita automaticamente.

---

## 8. Attivazione e Office

<p align="center">
  <img src="docs/images/readme-03-attivazione.png" alt="Scheda Attivazione con stato Windows e Office" width="1000">
</p>

La scheda legge lo stato reale della licenza: edizione, versione e build, canale, chiave parziale, scadenza e ora dell'ultimo controllo. Se Windows è già attivo lo dice e il pulsante diventa **Riconferma attivazione**.

- **Verifica stato** rilegge la licenza.
- **Riconferma attivazione / Attiva online** esegue `slmgr.vbs /ato`, lo strumento ufficiale Microsoft.
- **Cambia versione di Windows** apre `changepk.exe`.
- **Altre opzioni** raccolgono i collegamenti ufficiali: Impostazioni attivazione, supporto, Store, dettagli licenza.
- **Office / Microsoft 365** mostra se Office è installato e lo stato della licenza. Se manca, **Installa Office** usa winget per installare il pacchetto Microsoft ufficiale; **Pagina ufficiale** apre il sito Microsoft.

Qui non ci sono attivatori, bypass o chiavi: solo gli strumenti Microsoft.

---

## 9. Pericolosa

<p align="center">
  <img src="docs/images/readme-02-pericolosa.png" alt="Zona pericolosa con account Windows e ottimizzazioni estreme" width="1000">
</p>

La zona pericolosa contiene le voci estreme (Windows Update, ricerca, stampa, desktop remoto, telemetria, tweak hardware). Ogni voce viene salvata nel backup e si annulla con **Ripristino**, ma può rompere funzioni di Windows: leggila prima di applicarla.

### Account Windows

In cima alla scheda c'è la gestione dell'account usato per accedere:

- **Esci dall'account Microsoft.** Se l'account è collegato a Microsoft, il pulsante apre la schermata ufficiale di Windows per **passare a un account locale**. Windows chiede la password dell'account Microsoft e il **nuovo nome utente**: è lì che scegli il nome. MoliOptimizer non conosce e non chiede la tua password.
- **Rinomina account locale.** Se l'account è già locale, scrivi il nuovo nome nel campo e premi **Rinomina account locale**. Serve l'amministratore. La cartella del profilo (`C:\Users\...`) non cambia nome: dopo la rinomina esci e rientra per usare il nuovo nome.

Se l'account è già locale, il pulsante di uscita da Microsoft resta disattivato: non c'è nulla da scollegare.

---

## 10. Ripristino

La scheda Ripristino ha due strade:

- **Ripristina** riporta registro, servizi, voci di avvio e impostazioni di alimentazione allo stato salvato prima delle ottimizzazioni.
- **Valori predefiniti** rimuove i tweak applicati e rimette i valori tipici di Windows.

Prima delle modifiche viene creato, quando possibile, anche un punto di ripristino di Windows. Le app rimosse con Debloat non tornano con il ripristino: vanno reinstallate.

Il backup si trova in `%ProgramData%\MoliOptimizer\optimization-backup.xml`.

---

## 11. Aggiornamenti

La versione dell'app è **4.5.0**.

- **Web:** la scheda Info controlla l'ultima release, confronta la versione e, se ce n'è una più nuova, mostra **Scarica aggiornamento**.
- **Fast:** la scheda Info ha **Verifica aggiornamenti**. Se c'è una versione nuova, **Scarica aggiornamento** salva l'exe della stessa edizione in `%LOCALAPPDATA%\MoliOptimizer\Updates`, verifica l'hash SHA-256 pubblicato dalla release e avvia il nuovo file.

Il download parte solo dopo la tua conferma e non sovrascrive l'exe in esecuzione. Se GitHub non è raggiungibile, l'app resta utilizzabile e spiega il motivo.

Pagina delle release: https://github.com/Molinays/MoliOptimizer/releases/latest

---

## 12. Domande e problemi comuni

**Perché viene chiesto l'amministratore?**
Servizi, registro, Appx e impostazioni di alimentazione richiedono i privilegi elevati. Senza UAC l'app resta in sola lettura.

**La scansione è lenta.**
Dipende da CPU, dischi e numero di app installate; la prima esecuzione è la più lunga. La finestra si apre a scansione conclusa.

**Ho applicato una voce e non vedo l'effetto.**
Alcune voci richiedono di uscire e rientrare o di riavviare (per esempio la latenza di rete). La Console riporta la verifica del valore scritto.

**Antivirus o SmartScreen segnalano l'exe.**
L'eseguibile non è firmato digitalmente, quindi può essere segnalato come falso positivo. Scarica solo dalle release ufficiali e confronta l'hash con quello pubblicato:

```powershell
Get-FileHash .\MoliOptimizerFast-IT.exe -Algorithm SHA256
```

Se il file è stato scaricato dal browser, può essere bloccato: tasto destro sull'exe → **Proprietà** → **Annulla blocco**. Se l'antivirus lo mette in quarantena, ripristinalo e aggiungi un'esclusione, oppure segnala il falso positivo al produttore indicando la versione 4.5.0.

**Dove trovo i log?**
- Errori di scansione: `%TEMP%\MoliOptimizer-scan-error.log` (classica) o `%TEMP%\MoliOptimizer-bridge-error.log` (web).
- Diagnosi senza interfaccia: esegui l'exe con `--scan-test`; l'esito viene scritto in `%TEMP%\MoliOptimizer-scan-test.log`.

**Posso usarlo su un PC aziendale?**
Sì, ma le modifiche a servizi e criteri possono essere bloccate dall'amministratore di dominio. Verifica con chi gestisce la rete prima di applicare le voci estreme.

---

## 13. Licenza

**MoliOptimizer è software proprietario.**

Copyright © 2026 Molinays. Tutti i diritti riservati.

L'applicazione compilata può essere usata per scopi personali o aziendali interni. La ridistribuzione dell'applicazione compilata, con o senza modifiche, richiede il consenso scritto preventivo di Molinays. Il testo completo è in [LICENSE](LICENSE).

MoliOptimizer non è affiliato a Microsoft. Windows è un marchio di Microsoft Corporation.

Le ottimizzazioni modificano registro, servizi e alimentazione: usale su un PC di cui hai il controllo e leggi sempre la descrizione della voce prima di applicarla. L'uso avviene a tuo rischio.

<p align="center">
  <sub>MoliOptimizer 4.5.0 · Windows 7/10/11</sub>
</p>