# STATO — lavagna-matematica
Aggiornato: 2026-12-05 · Nota: sessioni/2026-12-05-1740-coordinatore-claude-cloud-rami.md

## Dove siamo
Fondamenta: vocabolario dell'interfaccia, componenti, struttura a cassetti per agenti in parallelo. Nessun codice del nucleo.
Prototipi visibili: prototipo 1 (frazioni ed espressione) e tavola delle fondamenta, in `prototipi/`.

## Fatto in questa chat
- Repo predisposta per il lavoro in due: `COLLABORARE.md`, sezione «Lavoro in due» in `AGENTS.md`, `docs/decisioni.md` (14 decisioni), `idee/`, modello di PR.
- Rami creati: `main` (codice e comunicazione), `matteo`, `tommaso`. `main` si aggiorna con PR dai rami personali.
- Neo e Tommaso alla pari su tutto, interfaccia compresa.

## Prossimo passo
Scheda del contratto dei concetti (skill progetta); finito quando la scheda passa `controlla_scheda.py`.

## Decisioni prese
- Alla lavagna toccano prof e studente. MVP su equazioni e frazioni.
- Errore: si esegue, si mostra la conseguenza, poi si segna come errata e si rifà la scelta.
- La libreria accende ciò su cui un concetto si può applicare, senza suggerire.
- Struttura «si aggiunge, non si cancella»: un file per concetto, esercizio, animazione.
- Errori: 6 per esercizio; finiti, si mostra lo svolgimento giusto e l'esercizio riparte.
- Selezione: tratteggio leggero, linea piena nera/bianca, attesa ~3 s con «Salta», aggiunta di pezzi compatibili, menu con anche le azioni sbagliate, barra in alto con Libreria.

## Aperto
- Tommaso non ha ancora accesso alla repo → Neo lo invita da GitHub (Settings → Collaborators).
- Licenza di Compute Engine → verifica sulla repo ufficiale.
- Provare Graspable Math insieme → serve una sessione con Matteo e Tommaso.

## Da leggere per ripartire
AGENTS.md, questo file, COLLABORARE.md, docs/decisioni.md, docs/vocabolario.md.

## Come verificare
`python3 <memory>/strumenti/controlla.py .` deve uscire senza errori.
