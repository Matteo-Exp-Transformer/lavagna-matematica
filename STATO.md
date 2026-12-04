# STATO — lavagna-matematica
Aggiornato: 2026-12-04 · Nota: sessioni/2026-12-04-2210-coordinatore-claude-cloud-fondamenta.md

## Dove siamo
Fondamenta: vocabolario dell'interfaccia, componenti, struttura a cassetti per agenti in parallelo. Nessun codice del nucleo.
Prototipi visibili: prototipo 1 (frazioni ed espressione) e tavola delle fondamenta, in `prototipi/`.

## Fatto in questa chat
- Repo preparata con Metodo comune, `docs/vocabolario.md`, `docs/componenti.md`, cartelle vuote con README.
- Ricerca software esistente con fonti (in `docs/componenti.md`).

## Prossimo passo
Chiudere con Matteo le 4 domande «Da chiarire» di `docs/vocabolario.md`; finito quando ogni voce è «certo» o scartata.

## Decisioni prese
- Alla lavagna toccano prof e studente. MVP su equazioni e frazioni.
- Errore: si esegue, si mostra la conseguenza, poi si segna come errata e si rifà la scelta.
- La libreria accende ciò su cui un concetto si può applicare, senza suggerire.
- Struttura «si aggiunge, non si cancella»: un file per concetto, esercizio, animazione.

## Aperto
- Licenza di Compute Engine → verifica sulla repo ufficiale.
- Provare Graspable Math insieme → serve una sessione con Matteo e Tommaso.
- Repo non ancora in `progetti.md` di memory → OK di Matteo al push su memory.

## Da leggere per ripartire
AGENTS.md, questo file, docs/vocabolario.md, docs/componenti.md.

## Come verificare
`python3 <memory>/strumenti/controlla.py .` deve uscire senza errori.
