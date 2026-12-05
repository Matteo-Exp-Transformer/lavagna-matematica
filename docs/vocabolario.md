# Vocabolario della lavagna

Nomi ufficiali dei pezzi dell'interfaccia. «certo» = deciso da Matteo; «proposta» = da confermare.
Aggiornato: 2026-12-05 (risposte di Matteo del 05/12, ore 16:58). Demo provabile: `prototipi/fondamenta.html`.

| Nome | Cos'è e come si comporta | Stato |
|---|---|---|
| Elemento | il pezzo più piccolo: numero, lettera, segno, linea di frazione, parentesi, esponente | certo |
| Gruppo | pezzi che hanno senso insieme: segno con termine, frazione, operazione, membro | certo |
| Preselezione | tratteggio leggero e trasparente intorno a ciò che sta sotto il cursore o il dito; scorrendo di poco passa da 1 a 2 a 3 pezzi, secondo le interazioni possibili | certo |
| Selezione | al tocco: linea piena, un po' più spessa ma leggera, nera (bianca su fondo scuro), mai rossa | certo |
| Maniglie | piccole, ai lati; si allarga anche trascinando la linea stessa (area di presa più larga della linea) | certo |
| Scatto | allargando, la selezione si aggancia al gruppo sensato più vicino (domanda aperta per quando miglioreremo l'interfaccia) | certo per ora |
| Attesa | circa 3 secondi dopo il tocco, per non mettere fretta; linea sottile che si riempie sotto la selezione | certo |
| Aggiunta | durante l'attesa i pezzi compatibili pulsano con un leggero bagliore colorato; toccandoli si aggiungono; un pezzo che non interagisce (parentesi con denominatore) è ignorato | certo |
| Bottoni rapidi | piccoli tondi semitrasparenti, solo icona, accanto alla selezione: Indietro di 1, Blocca selezione, Salta l'attesa; per ora bastano questi | certo |
| Menu azioni | si apre a fine attesa; mostra tutte le azioni lecite, anche quelle che portano a un errore | certo |
| Barra strumenti | in alto: concetti a portata di mano e bottone Libreria | certo |
| Libreria | tutti i concetti per argomento; scegliendone uno si accendono i pezzi su cui si applica | certo |
| Errore | si esegue, si vede la conseguenza, poi si segna come errato e si rifà la scelta | certo |
| Sequenza | fila di tutte le azioni, con un giudizio su ognuna | certo |
| Gessetti | 6 errori per esercizio; finiti, compare lo svolgimento giusto completo, poi l'esercizio riparte da capo | certo |

## Regole di preselezione usate nella demo (equazione x/2 + 1/3 = 5/6)
| Dove sta il cursore | Cosa si preseleziona | Pezzi |
|---|---|---|
| su numeratore o denominatore | quel numero | 1 |
| sul bordo sinistro di una frazione preceduta da un segno | segno e frazione (termine) | 2 |
| sulla linea di frazione | la frazione intera | 1 gruppo |
| sul + | l'operazione con i due termini | 3 |
| sull'uguale, metà sinistra o destra | il membro sinistro o destro | 1–3 |

## Compatibilità per l'aggiunta (demo)
Si aggiungono solo pezzi dello stesso tipo: denominatore con denominatore, numeratore con numeratore,
frazione con frazione, termine con termine. Operazioni, membri ed equazione non si sommano.

## Da chiarire
- Niente di bloccante. Aperta per il futuro: lo scatto, oppure selezioni libere?
