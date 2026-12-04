<!-- metodo-comune: inizio — testo identico in tutte le repo, si cambia solo in memory/PROTOCOLLO.md -->
## Metodo comune (Claude, Codex, ChatGPT)
1. Leggi per primo `PROTOCOLLO.md` della repo GitHub `Matteo-Exp-Transformer/memory` (sul PC è nella cartella
   `memory` accanto a questa repo: prima aggiornala con `git pull --ff-only` in quella cartella, poi leggi).
   Dove lavori, avvio, misure, chiusura e deviazioni sono lì, uguali per tutti.
2. Poi questo file, `STATO.md` e la task. Contesto su Matteo: `wiki/index.md` di memory, quando serve.
3. Per progettare un lavoro prima del brief: il file `.claude/skills/progetta/SKILL.md` di memory.
   Per chiudere: `PROTOCOLLO.md` §3 (`STATO.md` qui, nota nuova in `sessioni/`).
4. Le regole qui sotto possono essere più severe del protocollo e restano valide; una regola che toglie un passo
   del protocollo non vale (deviazione D5).
5. Minimo se non riesci a leggere memory: chiudi comunque con `STATO.md` (max 40 righe, riga 2 `Aggiornato: AAAA-MM-GG`)
   e una nota nuova `sessioni/AAAA-MM-GG-HHMM-<ruolo>-<piattaforma>.md` con le righe Piattaforma, Obiettivo,
   Decisioni di Matteo, Risultato, Quota, Costo («non misurabile» se cloud o chat), Letti, Deviazioni (D6: memory
   non leggibile), Aperto.
<!-- metodo-comune: fine -->

# lavagna-matematica — regole di questa repo

Lavagna digitale interattiva per insegnare matematica in un istituto tecnico (prof Tommaso, con Neo/Matteo).
L'esercizio non si guarda, si afferra: si selezionano gruppi di elementi e ci si applicano concetti matematici.
Lingua: italiano, dando del tu a Matteo. Livello di rischio: R1 (prototipi, nessun dato vero, si annulla con git).

## Prima di lavorare
- Vocabolario dei pezzi dell'interfaccia: `docs/vocabolario.md`. Usa **solo** quei nomi nel codice e nei messaggi.
- Componenti, contratti e software da riusare: `docs/componenti.md`.
- Ciò che è segnato «proposta» non è deciso: non costruirlo come se lo fosse.

## Regola d'oro: si aggiunge, non si cancella
- Una funzione nuova = un file nuovo in una cartella «a cassetti» (`concetti/`, `esercizi/`, `animazioni/`).
  Il nucleo legge da solo ciò che trova lì: aggiungere un concetto non tocca il nucleo.
- Se per aggiungere qualcosa devi modificare codice che funziona, fermati e scrivilo in una scheda (`schede/`).

## Lavoro in parallelo
- `nucleo/`: un solo agente alla volta, nominato nella scheda del lavoro.
- `concetti/`, `esercizi/`, `animazioni/`, `prove/`: più agenti insieme, purché ognuno tocchi solo i propri file.
- Ogni lavoro parte da una scheda (skill `progetta` di memory) con i file che toccherà.

## Confini
- Sempre: ramo dedicato, prove del proprio file, nota di fine chat in `sessioni/`.
- Chiedi: nuove librerie esterne, cambi al contratto dei concetti, push su `main`.
- Mai: cancellare file di altri, dati personali di studenti, chiavi nel codice.
