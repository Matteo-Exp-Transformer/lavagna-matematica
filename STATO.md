# STATO — lavagna-matematica
Aggiornato: 2026-12-05 · Nota: sessioni/2026-12-05-1700-coordinatore-claude-cloud-errori-bagliore.md

## Dove siamo
Fondamenta: vocabolario dell'interfaccia, componenti, struttura a cassetti per agenti in parallelo. Nessun codice del nucleo.
Prototipi visibili: prototipo 1 (frazioni ed espressione) e tavola delle fondamenta, in `prototipi/`.

## Fatto in questa chat
- Demo della selezione leggera in `prototipi/fondamenta.html` (preselezione tratteggiata, attesa 3 s, aggiunta, maniglie, bottoni rapidi), provata in browser.
- `docs/vocabolario.md` riscritto con le risposte di Matteo: tutte le 15 voci certe (scatto «per ora»).
- Compatibili durante l'attesa: bagliore che pulsa.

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
- Licenza di Compute Engine → verifica sulla repo ufficiale.
- Provare Graspable Math insieme → serve una sessione con Matteo e Tommaso.
- Repo non ancora in `progetti.md` di memory → OK di Matteo al push su memory.

## Da leggere per ripartire
AGENTS.md, questo file, docs/vocabolario.md, docs/componenti.md.

## Come verificare
`python3 <memory>/strumenti/controlla.py .` deve uscire senza errori.
