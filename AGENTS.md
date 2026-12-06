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
6. Sul PC, prima di scrivere qualsiasi file: `python <cartella memory>/strumenti/turno.py entra --ruolo <ruolo> --id "<identificativo o tema>"`
   (`PROTOCOLLO.md` §1.8). Se risponde `OCCUPATO` non scrivere niente e dillo a Matteo: una cartella, una sola chat che scrive.
7. Chi decide (`PROTOCOLLO.md` §7; Matteo, 06/12/2026). Unioni, CI, chiusura di PR e rami, migrazioni e operazioni in
   produzione le decide la chat: controlli verdi, revisione indipendente, procedura della repo. Non si chiede l'OK di
   Matteo e non lo si aspetta. A Matteo: prodotto, spese, account e segreti, contatti esterni (chiesti prima del tratto,
   scritti nel «Mandato» di `ROADMAP.md`) e la prova manuale di ogni pacchetto finito: il gate, file `gate/<N>-<nome>.md`.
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

## Lavoro in due: Neo e Tommaso
Lavorano in momenti diversi, ognuno con il proprio agente. Guida per loro: `COLLABORARE.md`.
Neo è Matteo: il suo ramo si chiama `matteo`.
- Rami: `main` è la versione condivisa, con il codice e la comunicazione (STATO, decisioni, idee, note).
  `matteo` e `tommaso` sono i rami personali di lavoro. Ognuno lavora sul proprio e non tocca quello dell'altro.
- All'avvio chiedi chi è la persona (Neo o Tommaso) se non lo dice, parti dal suo ramo aggiornato con `main`
  e guarda cosa c'è sull'altro ramo: non toccare gli stessi file.
- Si porta il lavoro in `main` con una PR dal proprio ramo (modello in `.github/`). Mai push diretto su `main`.
- `STATO.md` e la nota di sessione stanno nel ramo personale. Se `STATO.md` va in conflitto, vince `main`:
  riparti da quello e riscrivi le tue righe.
- Nota di sessione: aggiungi la riga `- **Persona:** Neo | Tommaso`. Il campo «Decisioni di Matteo» resta con
  quel nome (lo vuole il controllo) ma riporta le parole di chi ha deciso, con il nome davanti.
- Idee e dubbi: un file nuovo in `idee/`. Decisioni: una riga in fondo a `docs/decisioni.md`, con data e nome.
- Neo e Tommaso hanno gli stessi diritti su tutto, interfaccia compresa. Tommaso è il riferimento per la
  matematica e le formule. Una decisione scritta si riapre solo con un fatto nuovo.
- L'agente di Tommaso può non avere accesso alla repo `memory` (è personale di Matteo): in quel caso vale il
  punto 5 del blocco «Metodo comune» qui sopra, e non è un errore.
- Unione di una PR in `main`: la decidono insieme Neo (Matteo) e Tommaso; la chat non unisce da sola. È territorio condiviso con Tommaso e resta valida anche con `PROTOCOLLO.md` §7 (Matteo, 06/12/2026).

## Confini
- Sempre: lavorare sul proprio ramo e portare in `main` con una PR, prove del proprio file, nota di fine chat in `sessioni/`.
- Chiedi: nuove librerie esterne, cambi al contratto dei concetti, unione di una PR in `main`.
- Mai: push diretto su `main`, cancellare file di altri, dati personali di studenti, chiavi nel codice.
