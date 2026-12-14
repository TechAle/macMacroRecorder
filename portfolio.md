---
name: "Mac Macro Recorder"
tagline: Registra una routine e la ripete, con le azioni modificabili
description: App macOS in Python e PyQt5 che registra mouse e tastiera, mostra le azioni come elenco modificabile e le riproduce con una scorciatoia. Le azioni sono scoperte a runtime, quindi aggiungerne una è aggiungere un file.
highlight: PyQt5 · azioni a runtime · macOS
stack:
  linguaggi: [Python]
  desktop: [PyQt5]
  automazione: [pynput]
types: [tool, automation, concorrenza]
priority: 4
status: finished
start_date: 2024-04
end_date: 2024-11
---

Un registratore di macro per macOS che trasforma una sequenza di azioni in un file di testo correggibile e la ripete con una scorciatoia.

## Contesto

Su macOS non c'era un registratore di macro gratuito e usabile: l'unico che faceva il lavoro costava, e gli altri erano scomodi. Volevo poter fare una volta a mano una sequenza ripetitiva, rivederla come elenco di azioni da correggere, e ripeterla con una scorciatoia, senza scrivere codice.

## Il mio ruolo

Progetto personale, interamente mio: l'interfaccia, la registrazione di mouse e tastiera, il motore che esegue le macro e il sistema di azioni.

## Screenshot

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/TechAle/macMacroRecorder/main/docs/screenshots/app.jpg" alt="Finestra principale con l'elenco delle azioni" width="430"></td>
  </tr>
</table>

## Cosa fa

- **Registra**: cattura click, movimenti, scroll e tasti mentre usi il computer, con un ritardo configurabile tra le azioni.
- **Mostra le azioni**: una tabella con comando, argomenti e commento, dove correggere, aggiungere o togliere righe prima di salvare.
- **Riproduce**: la macro parte con un tasto e si ferma con un altro; lo stato dice se è disattivata, in attesa del tasto o in esecuzione.
- **Salva su file**: la macro è un file di testo, leggibile e modificabile anche a mano.
- **Variazione casuale**: un'azione aggiunge un margine casuale ai tempi, così la riproduzione non è identica al millisecondo.

## Architettura

Python con PyQt5 per l'interfaccia e `pynput` per leggere e simulare mouse e tastiera. I listener girano su thread separati e comunicano con la finestra tramite i segnali di Qt, così il thread dell'interfaccia non viene toccato da fuori.

`MacroManager` registra le azioni e le salva, `RunnableMacro` è il thread che le esegue una dopo l'altra, `ActionManager` scopre le azioni disponibili e le usa per interpretare ogni riga della macro. In tutto sono nove azioni: tasto, click, movimento, scroll, attesa, pressione di un tasto, scrittura, casuale e stop.

## Scelte tecniche

- **Un file per azione**: ogni azione è una classe in `libraries/dynamicActions/action/actions/`, e il manager la trova scandendo la cartella con `importlib` e `inspect`. Aggiungere un'azione significa aggiungere un file, senza toccare il parser.
- **Macro come testo**: una riga per azione, con argomenti tra parentesi e commento dopo `#`. Si legge, si corregge e si versiona come codice.
- **Comandi sconosciuti non bloccanti**: se un comando non esiste, diventa un'azione invalida e la macro resta caricabile invece di fallire.
- **Casualità come stato condiviso**: l'azione casuale non agisce da sola, imposta un valore che le azioni di attesa e movimento leggono per aggiungere jitter ai tempi.
- **Interfaccia e input separati**: i listener non disegnano nulla, emettono segnali; è la parte che rende l'app stabile mentre registra.

## Stato e limiti

Funziona su macOS e richiede i permessi di accessibilità per controllare mouse e tastiera. È un progetto personale, concluso nel 2024.

I limiti: le macro dipendono dalla posizione delle finestre e dalla risoluzione, quindi non sono portabili tra schermi diversi; e non c'è un controllo su cosa la macro faccia, quindi una registrazione sbagliata si riproduce così com'è.
