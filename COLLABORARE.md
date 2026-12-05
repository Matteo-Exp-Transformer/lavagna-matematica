# Come lavoriamo in due (Neo e Tommaso)

Ognuno lavora quando può, con il proprio agente (Claude, Codex o ChatGPT). Non serve essere collegati insieme:
la repo tiene il filo. Tre regole bastano.

## 1. Per iniziare una chat di lavoro
Incolla all'agente questa frase:

> Repo lavagna-matematica, branch <matteo | tommaso>. Leggi AGENTS.md e STATO.md di questa repo ed esegui il prossimo passo.
> A fine chat scrivo «chiudi».

L'agente legge dove siamo arrivati, anche se l'ultimo a lavorare è stato l'altro.

## 2. Mentre lavori
- **Un'idea o un dubbio?** Dillo all'agente: lo salva in `idee/`, un file per idea, con il tuo nome. Non si perde niente e nessuno sovrascrive l'altro.
- **Una decisione?** L'agente la aggiunge in fondo a `docs/decisioni.md`, con data e nome di chi l'ha presa.
  Siete uguali su tutto, interfaccia compresa. Tommaso è il riferimento per la matematica e le formule.
  Una decisione già scritta non si riapre senza un fatto nuovo.
- **I rami.** `main` è la versione condivisa: codice e comunicazione. `matteo` e `tommaso` sono i vostri
  rami di lavoro (Neo è Matteo). Ognuno lavora sul suo; quando il lavoro è pronto l'agente lo porta in `main`
  con una proposta di modifica (PR). Così due lavori fatti in momenti diversi non si pestano i piedi.

## 3. Per finire
Scrivi «chiudi». L'agente aggiorna `STATO.md` (dove siamo, prossimo passo) e lascia una nota in `sessioni/`.
Chi apre la chat dopo, tu o l'altro, riparte da `main` e da lì.

## Dove guardare
| Voglio sapere… | Apro |
|---|---|
| a che punto siamo | `STATO.md` |
| cosa abbiamo deciso | `docs/decisioni.md` |
| come si chiamano i pezzi | `docs/vocabolario.md` |
| cosa ha fatto l'altro | l'ultima nota in `sessioni/` |
| le idee in sospeso | `idee/` |
| la lavagna da provare | `prototipi/` (apri il file nel browser) |
