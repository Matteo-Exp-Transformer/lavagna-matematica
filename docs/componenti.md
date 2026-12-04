# Componenti e software da riusare

Aggiornato: 2026-12-04

## Componenti
| Componente | Cartella | Compito | Chi ci lavora |
|---|---|---|---|
| Modello | `nucleo/` | l'esercizio come albero: ogni ramo è un gruppo afferrabile | un agente alla volta |
| Vista | `nucleo/` | disegna l'albero, ogni ramo un pezzo toccabile | un agente alla volta |
| Grab | `nucleo/` | anteprima, cornice, maniglie, scatto | un agente alla volta |
| Menu azioni | `nucleo/` | mostra i concetti applicabili alla selezione | un agente alla volta |
| Libreria | `nucleo/` | elenca i concetti per argomento, li accende | un agente alla volta |
| Storia | `nucleo/` | sequenza, Indietro, gessetti, giudizio | un agente alla volta |
| Concetti | `concetti/` | un file per concetto (contratto sotto) | in parallelo |
| Esercizi | `esercizi/` | un file di dati per esercizio | in parallelo |
| Animazioni | `animazioni/` | un file per effetto | in parallelo |

## Contratto di un concetto (bozza, da fissare nella prima scheda del nucleo)
Ogni file in `concetti/` risponde a quattro domande:
1. nome e argomento (come compare in libreria);
2. dove si applica: dato l'albero, quali gruppi può toccare;
3. cosa produce: dato un gruppo, il nuovo albero;
4. errori tipici: versioni sbagliate da mostrare, ognuna con la spiegazione.

## Software esistente
Segni: (A) fonte primaria letta, (B) da verificare.
| Programma | Uso per noi | Fonte |
|---|---|---|
| Graspable Math | parente più vicino (algebra trascinabile); da provare, non riusabile come codice | https://www.wpi.edu/news/math-motion (A) |
| MathLive (MIT) | editor di formule per scrivere esercizi nuovi, dopo l'MVP | https://github.com/arnog/mathlive (A) |
| Compute Engine | albero MathJSON e calcoli dei concetti; licenza da verificare | https://npmjs.com/package/@cortex-js/compute-engine (B) |
| mathsteps | archiviato ad agosto 2024: solo elenco di idee | https://github.com/google/mathsteps (A) |
| tldraw | scartato: uso commerciale a pagamento | https://tldraw.dev/blog/license-update-for-the-tldraw-sdk (A, 2023) |
