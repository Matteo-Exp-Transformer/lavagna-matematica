# STATO — lavagna-matematica
Aggiornato: 2026-12-05 · Nota: sessioni/2026-12-05-1809-revisore-chatgpt-chat-audit-prd.md

## Dove siamo
Fondamenta definite: vocabolario, componenti, struttura a cassetti; nessun codice del nucleo alla baseline.
Prototipi in `prototipi/`. Ramo matteo: audit GM e PRD 0.1 in bozza, da condividere con PR, non approvati.

## Fatto in questa chat
- Audit Graspable Math in `docs/audit/graspable-math-2026-12-05.md` (3bb4a455): 27 sezioni, evidenze, formule, fonti, limiti.
- `docs/PRD.md` (c359611a): distingue decisioni da proposte, MVP, prove, premortem, cancelli; nessun PRD precedente trovato.
- Nessun codice, nuova libreria o decisione canonica modificati.

## Prossimo passo
Confutare e validare il PRD con revisione indipendente, Neo e Tommaso; finito quando i rilievi hanno esito motivato, i requisiti MVP sono verificabili e le approvazioni sono registrate. Poi scheda contratto concetti con skill progetta.

## Decisioni prese
- Restano quelle di docs/decisioni.md: LIM, docente e studente, nessun voto, MVP equazioni/frazioni.
- Errore visibile e segnato, nuova scelta; 6 Gessetti; Libreria senza suggerire la risposta.
- Selezione, Attesa, Aggiunta e Menu azioni come da vocabolario; cassetti e un solo writer del nucleo.
- PRD è proposta, non sostituisce le decisioni. Rami personali, nessun merge senza OK.

## Aperto
- Revisione matematica e UX del PRD → Tommaso e Neo, revisore indipendente.
- Contratto concetti e licenza Compute Engine → scheda e fonti ufficiali.
- Accesso Tommaso → invito dal titolare.
- Test diretti GM, commenti audio non trascritti, fonti e casi limite → prova comune e trascrizione affidabile.

## Da leggere per ripartire
AGENTS.md, STATO.md, docs/PRD.md, docs/audit/graspable-math-2026-12-05.md, docs/decisioni.md, docs/vocabolario.md, docs/componenti.md.

## Come verificare
Confrontare D del PRD con fonti canoniche; verificare audit e PR. In locale: `python <memory>/strumenti/controlla.py .`; scheda successiva: `controlla_scheda.py`. Non eseguiti in chat.
