# Audit di prodotto — Graspable Math
**Data:** 2026-12-05 · **Stato:** benchmark documentale e osservativo, da confutare · **Autore:** ChatGPT (GPT-6.2).
**Oggetto:** analisi funzionale, UX, motore matematico, ecosistema e opportunità progettuali.

## Provenienza e limiti
Consolidamento integrale dei contenuti sostanziali del report consegnato in chat il 05/12, con riferimenti e ricostruzioni matematiche. Ricerca di prodotto precedente su sito ufficiale, tutorial, API, integrazioni e ricerche scientifiche; non è una nuova verifica dal vivo. Registrazione schermo 5:59, fotogrammi campionati e momenti specifici. Traccia audio estratta, ma nessuna trascrizione affidabile dei commenti vocali: non attribuire parole o intenzioni ai partecipanti. Video/audio originali non pubblicati nella repo (pubblica). I tempi sono approssimativi; passaggi ricostruiti, non log di eventi. Distinguere O = osservato, D = documentato nel report precedente (fonte da ricontrollare), I = inferenza, V = verifica necessaria, P = proposta nostra. Le osservazioni non certificano la correttezza universale del prodotto. I punteggi non sono misurazioni.

## I — Ricerca di prodotto
### 1. Identificazione
| Caratteristica | Descrizione |
|---|---|
| Prodotto | Graspable Math |
| Società | Graspable Inc. |
| Fondatori indicati nella ricerca | David Landy, Erik Weitnauer, Erin Ottmar |
| Categoria | EdTech, matematica interattiva |
| Tipologia | Lavagna digitale con manipolazione simbolica |
| Tecnologia distintiva | Dynamic Algebra Notation |
| Interfaccia nel video | Graspable Math Scratchpad |
| Destinatari | Studenti, insegnanti, istituti scolastici, sviluppatori |
| Piattaforma | Web, mouse e touch |
| Integrazioni | GeoGebra, Google Classroom, applicazioni web via API |

Origine interdisciplinare: informatica, matematica, psicologia cognitiva, ricerca sull'apprendimento; contributi di Indiana University e Worcester Polytechnic Institute. Fonte: https://www.graspablemath.com/about ; https://www.wpi.edu/news/math-motion .

Risorse ufficiali: [sito](https://graspablemath.com), [Scratchpad](https://activities.graspablemath.com/whiteboards/new), [Canvas](https://graspablemath.com/canvas), [Activities](https://activities.graspablemath.com/), [Learning Center](https://www.graspablemath.com/learn), [GM API](https://github.com/eweitnauer/gm-api), [Expression Tree Visualization](https://graspablemath.com/tree-vis/index.html).

### 2. Elemento innovativo
Non semplice lavagna, calcolatrice o risolutore: gli oggetti matematici sono direttamente manipolabili. Un numero non è solo un carattere; una frazione ha numeratore e denominatore afferrabili; un'equazione viene trasformata anziché riscritta; il programma genera la rappresentazione del passaggio e tende a bloccare trasformazioni non consentite. La grafica è connessa alla logica. Si riduce la scrittura meccanica lasciando la scelta del procedimento all'utente. Fonte: https://graspablemath.com/howgmworks.html .

Ciclo concettuale: espressione → selezione del termine → gesto → interpretazione matematica → validazione → se consentita, animazione e nuovo stato con cronologia; se non consentita, feedback. Questo ciclo conta più della lavagna che lo ospita. Per il nostro prodotto il trattamento dell'errore è differente (vedi PRD).

## II — Audit della registrazione
### 3. Ricostruzione cronologica
| Tempo circa | Operazione | Funzionalità |
|---|---|---|
| 00:00–00:35 | Visualizzazione/ridimensionamento equazione | Zoom, navigazione |
| 00:35–00:50 | Sottrazione di 1 ai due membri | Trasformazione uguaglianze |
| 00:50–01:25 | Semplificazione dei numeri | Calcolo locale |
| 01:25–01:50 | Divisione per 3 e semplificazione | Frazioni, cancellazione |
| 01:50–02:05 | Nuova equazione | Editor |
| 02:05–02:30 | Denominatore comune | Frazioni |
| 02:30–03:20 | Riordinamento e distribuzione dei fattori | Proprietà algebriche |
| 03:20–03:55 | Quadrato di binomio | Identità notevoli |
| 03:55–04:30 | Raggruppamento dei termini simili | Scomposizione, semplificazione |
| 04:30–04:55 | Eliminazione denominatore e riordino | Trasformazione equazione |
| 04:55–05:05 | Libreria delle formule | Riconoscimento strutturale |
| 05:05–05:59 | Formula risolutiva e discriminante | Sostituzione simbolica, radicali |

### 4. Primo esempio: equazione di primo grado
Sequenza leggibile/ricostruita:
$$
\begin{aligned}
3x+1&=10\\
3x+1-1&=10-1\\
3x&=10-1\\
3x&=9\\
\frac{3x}{3}&=\frac{9}{3}\\
x&=\frac{9}{3}
\end{aligned}
$$
Conclusione matematica x=3; ultimo passaggio chiaramente leggibile prima del nuovo esercizio x=9/3.

| ID | Funzione | Comportamento |
|---|---|---|
| GM-001 | Selezione termine | Singoli elementi |
| GM-002 | Trasformazione uguaglianza | Stessa operazione su entrambi i membri |
| GM-003 | Calcolo numerico locale | 10−1 |
| GM-004 | Eliminazione termini opposti | 1−1 |
| GM-005 | Divisione dei due membri | Due frazioni |
| GM-006 | Cancellazione fattori | 3x/3 |
| GM-007 | Generazione passaggi | Righe successive |
| GM-008 | Conservazione derivazione | Stati precedenti |

Valore didattico: mostrare 3x+1−1=10−1 invece di saltare al risultato chiarisce il perché del cambio di segno. La documentazione descrive anche trascinamento attraverso l'uguale e operazioni esplicite sui due membri: https://graspablemath.com/learn/solving-equations .

### 5. Secondo esempio: equazione complessa
Input: $ \frac{x+1}{3}-\frac{(2+3x)^2}{6}=1 $.

**A — Frazioni:** 
$$
\frac{(x+1)6}{3\cdot6}-\frac{3(2+3x)^2}{3\cdot6}=1
\ \longrightarrow\
\frac{(x+1)6-3(2+3x)^2}{3\cdot6}=1
$$
Denominatore comune 18 valido, non minimo (6). P: permettere prodotto dei denominatori, minimo comune denominatore e scelta manuale.

**B — Riordinamento e distributiva:**
$$
\frac{6(x+1)-3(2+3x)^2}{3\cdot6}=1
\ \longrightarrow\
\frac{6x+6-3(2+3x)^2}{3\cdot6}=1
$$
**C — Quadrato del binomio:** $(2+3x)^2 \to 4+2\cdot2\cdot3x+9x^2 \to 4+12x+9x^2$. Doppio prodotto esplicito, non una scorciatoia.
**D — Distribuzione di ulteriori fattori:**
$$
\begin{aligned}
\frac{6x+6-3(4+12x+9x^2)}{3\cdot6}&=1\\
\frac{6x+6-(3\cdot4+3\cdot12x+3\cdot9x^2)}{3\cdot6}&=1\\
\frac{6x+6-(12+36x+27x^2)}{3\cdot6}&=1\\
\frac{6x+6-12-36x-27x^2}{3\cdot6}&=1
\end{aligned}
$$
**E — Termini simili:** $6x-36x \to x(6-36) \to -30x$. Risultato $\frac{-6-30x-27x^2}{18}=1$. Importante la trasformazione locale di un sottoinsieme senza semplificare tutto.
**F — Eliminazione denominatore e riordino:**
$$
\begin{aligned}
\frac{-6-30x-27x^2}{18}\cdot18&=18\\
-6-30x-27x^2&=18\\
-6+6-30x-27x^2&=18+6\\
-30x-27x^2&=24\\
-30x-27x^2-24&=24-24\\
-30x-27x^2-24&=0\\
-27x^2-30x-24&=0
\end{aligned}
$$

### 6. Formule contestuali (circa 04:59)
Finestra Formulas: Search, All, Algebra, Geometry, Trigonometry, Matching formulas only, Quadratic Formula (full).
Riconosce $ax^2+bx+c=0$, evidenzia l'espressione compatibile, applica $x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}$ e sostituisce a=-27, b=-30, c=-24:
$$x=\frac{-(-30)\pm\sqrt{(-30)^2-4(-27)(-24)}}{2(-27)}.$$
Inferenza: riconoscimento struttura → ricerca formule compatibili → binding parametri/coefficienti → generazione nuova espressione → nuova manipolazione. Non un semplice formulario.

### 7. Discriminante negativo
$\Delta=900-2592=-1692$; stato equivalente $x=\frac{30\pm\sqrt{-1692}}{-54}$. Si vede anche la scomposizione del radicando in -1 e 1692. Non si vede una conclusione esplicita né nei reali né nei complessi. Verifica matematica indipendente: nessuna soluzione reale; in C $x=\frac{-5\pm i\sqrt{47}}9$. Caso di test per domini, condizioni di esistenza, complessi. Non attribuire al software una capacità non osservata.

## III — Interfaccia
### 8. Struttura
Spazio bianco dominante, barre compatte, formule simili alla scrittura a mano. Barra superiore: navigazione, titolo, nuovo documento, cartella, salvataggio, impostazioni, cestino. Barra laterale: inserimento, manipolazione, selezione, testo, immagini, disegno, altri strumenti. Editor e libreria identità; undo/redo; spostamento, adattamento vista, zoom; Share Live, Copy link; Sign In; aiuto; oggetti con maniglie, selezione contestuale, modifica, indicatori derivazione. Un pulsante visibile non dimostra che salvataggio, collaborazione, importazione ecc. funzionino: non esercitati nel video.

### 9. Editor (circa 01:55)
Tastiera matematica: variabili, numeri, lettere greche, frazioni, potenze, radicali, parentesi, valore assoluto, operatori aritmetici, uguaglianze/disuguaglianze, funzioni e simboli. Inserimento strutturato, non mero testo; non richiede conoscenza di LaTeX o programmazione.

### 10. Feedback e assistenza
| Testo osservato | Significato |
|---|---|
| Try to double tap | Suggerimento sul gesto |
| See how to multiply that out? | Assistenza moltiplicazione |
| Show me | Mostrare procedimento |
| Explain | Spiegazione |
| Matching formulas only | Filtra formule compatibili |
| Click on a highlighted expression to apply or click on the whiteboard to insert | Applica a espressione riconosciuta o inserisci sulla lavagna |
Tre livelli: gesto, dimostrazione, spiegazione. Non verificato il contenuto completo delle spiegazioni né se sia AI o regole/contenuto predefinito.

### 11. Cronologia
Non solo undo: righe precedenti più tenui del passaggio attivo e indicatori circolari. La documentazione descrive Derivations con righe mostrabili/nascondibili: https://graspablemath.com/learn/derivations . Quaderno dinamico che documenta progressivamente il procedimento.

## IV — Inventario complessivo
O osservato in azione; D documentato nella ricerca precedente; V visibile ma non testato o da verificare. Le componenti del prodotto possono avere funzioni diverse.
| Funzionalità | Stato |
|---|---|
| Lavagna matematica interattiva | O |
| Zoom e spostamento vista | O |
| Inserimento espressioni | O |
| Tastiera matematica | O |
| Manipolazione singoli termini | O |
| Calcolo aritmetico locale | O |
| Semplificazione algebrica | O |
| Proprietà commutativa | O |
| Proprietà distributiva | O |
| Raccoglimento fattori | O |
| Riduzione termini simili | O |
| Sviluppo identità notevoli | O |
| Gestione frazioni | O |
| Denominatore comune | O |
| Cancellazione fattori comuni | O |
| Operazioni su due membri | O |
| Gestione segni | O |
| Potenze e radicali | O |
| Equazioni primo grado | O |
| Equazioni secondo grado | O |
| Cronologia trasformazioni | O |
| Libreria contestuale formule | O |
| Riconoscimento formule compatibili | O |
| Sostituzione coefficienti | O |
| Suggerimenti contestuali | O |
| Spiegazione approfondita | V |
| Blocco trasformazioni non consentite | D |
| Selezione simultanea più termini | D |
| Sostituzione variabili/espressioni | D |
| Tracciamento termini | D |
| Scrubbing (modifica dinamica numeri) | D |
| Segnaposto matematici | D |
| Inserimento LaTeX | D |
| Grafici interattivi GeoGebra | D |
| Strumenti geometrici | D |
| Disegno libero | D |
| Caselle testo | D |
| Undo/redo | D |
| Salvataggio/caricamento | D |
| Importazione formule da immagini | D |
| Google Classroom | D |
| Attività didattiche assegnabili | D |
| Monitoraggio procedimenti studenti | D |
| Esercizi gamificati | D |
| API sviluppatori | D |
| Condivisione live | V |
| Collaborazione simultanea e modifica concorrente | V |
| Complessi completi | V |
| Calcolo differenziale/integrale avanzato | V |
| Offline | V |
| Esportazione PDF completa | V |
| Accessibilità tastiera/screen reader | V |
Fonti: Learning Center, guide Canvas, Activities, API (link §1).

## V — Ecosistema
### 12. Componenti
Scratchpad (lavoro libero); Canvas (esplorazione/presentazione); Activities (creazione/assegnazione esercizi); Teacher Dashboard (osservazione procedimenti); Explorations (ambienti tematici); From Here to There (giochi/rompicapi algebrici); Matris (gioco sperimentale di semplificazione); GM API (integrazione); GeoGebra Math Practice (pratica assistita). Fonte https://graspablemath.com/applications.html .

### 13. Modalità
Exploration Mode evidenzia aree dove un gesto produce una trasformazione; Presentation Mode privilegia chiarezza della dimostrazione; Work Mode riduce suggerimenti e accelera lavoro. Adattamento al livello utente. Fonte https://graspablemath.com/shared/content/help-pages/user-modes.html?ver=1 .

### 14. Importazione intelligente
Ricerca precedente: marzo 2026, presentazione conversione di formule da foto/screenshot in oggetti interattivi; Explorations riportava pre-beta per equazioni da PDF didattici manipolabili sul documento. Stato e disponibilità da riconfermare. Fonte video https://www.youtube.com/watch?v=6YflIQjB7pM ; Explorations da ritrovare in fonte primaria. Flusso ipotizzato: libro/dispensa/PDF/foto → riconoscimento → oggetto matematico → manipolazione → svolgimento/documentazione.

### 15. GeoGebra
Math Practice combina motore risolutivo e tecnologia interattiva GM; suggerimenti adattivi, feedback sui passaggi, pratica guidata. Indizio di separabilità/riuso della tecnologia, non prova dell'architettura interna. Fonte https://help.geogebra.org/hc/en-us/articles/15089771663645-Introducing-GeoGebra-Math-Practice .

## VI — Tecnica e architettura
### 16. API
Repository pubblica https://github.com/eweitnauer/gm-api ; https://github.com/eweitnauer/gm-api/blob/master/API.md . Documentazione/esempi per integrare gmath in web app, non prova che l'intero prodotto sia open source.
| Componente documentato nella ricerca | Responsabilità |
|---|---|
| Canvas | Ambiente di lavoro |
| CanvasController | Interazioni |
| CanvasModel | Oggetti lavagna |
| Derivation | Procedimento |
| DerivationRow | Stato singolo |
| AlgebraModel | Rappresentazione logica |
| AlgebraView | Rappresentazione visiva |
| Action | Trasformazione matematica |
Ricontrollare nomi e versione API prima di qualunque integrazione.

### 17. Architettura concettuale (I)
Lavagna (testo/disegno/immagini/grafici) → editor (input/tastiera/rendering) → modello (termini/operatori) → interpretazione gesti (click, drag, drop, touch) → motore regole/validazione/riscrittura → motore formule e aiuto → derivazioni/stati/undo/visualizzazione → persistenza/condivisione. Ricostruzione funzionale, non infrastruttura interna verificata.

### 18. Rappresentazione semantica
Esempio 3x+1=10 come albero sintattico astratto:
~~~text
Uguaglianza
├── Addizione
│   ├── Moltiplicazione
│   │   ├── Numero: 3
│   │   └── Variabile: x
│   └── Numero: 1
└── Numero: 10
~~~
Dimostrazione pubblica sincronizzata espressione/albero: https://graspablemath.com/tree-vis/index.html . Si distinguono coefficiente, variabile, esponente, addendo, segno/operatore, numeratore/denominatore. La rappresentazione semantica è fondamentale per interazioni affidabili.

### 19. Motore trasformazioni
| Regola | Prima → dopo |
|---|---|
| Commutativa | a+b → b+a |
| Distributiva | a(b+c) → ab+ac |
| Raccoglimento | ab+ac → a(b+c) |
| Quadrato binomio | (a+b)^2 → a^2+2ab+b^2 |
| Termini simili | ax+bx → (a+b)x |
| Frazioni | a/b+c/d → (ad+bc)/bd (b,d non nulli) |
| Uguaglianza | a=b → a+c=b+c |
| Semplificazione | ab/b → a, b≠0 |
La validità e le condizioni di applicazione sono più difficili della grafica.

## VII — Valutazione critica
### 20. Punti forti e limiti
| Area | Forza | Limite/rischio da approfondire |
|---|---|---|
| Interazione | Diretta sui simboli | Apprendimento gesti |
| Matematica | Trasformazioni locali | Casi eccezionali |
| Didattica | Passaggi visibili | Gesti senza comprensione |
| Interfaccia | Pulita, poco invasiva | Funzioni poco individuabili |
| Formule | Applicazione contestuale | Copertura formulario |
| Cronologia | Procedimento conservato | Derivazioni lunghe occupano spazio |
| Calcolo | Passaggi mantenuti | Percorsi non sempre ottimali |
| Notazione | Simile a mano | Forme poco eleganti come +-30x, -(-30) |
| Aiuto | Suggerimenti | Profondità spiegazioni |
| Integrazione | API documentata | Licenze, dipendenze, condizioni commerciali |
| Collaborazione | Share Live presente | Permessi e conflitti non verificati |

### 21. Evidenze scientifiche
Ricerca precedente: From Here to There, sperimentazione randomizzata su 1.119 studenti del settimo grado, dieci scuole; Evidence for ESSA riporta effetto positivo significativo g=0,14, contenuto, non generalizzabile automaticamente a Scratchpad o altre funzioni. Fonte https://www.evidenceforessa.org/program/graspable-math-from-here-to-there-fh2t/ . Da verificare studio primario, campione, endpoint, comparatore, intervalli e trasferibilità alla LIM italiana.

### 22. Confronto qualitativo (non benchmark sperimentale)
| Caratteristica | GM | GeoGebra | Wolfram Alpha | Desmos | Lavagna tradizionale |
|---|---|---|---|---|---|
| Manipolazione diretta algebra | Centrale | Strumenti specifici | Non centrale | Non centrale | Assente |
| Risoluzione automatica | Assistita | Disponibile | Centrale | Parziale | Assente |
| Grafici | Integrabili | Centrale | Disponibili | Centrale | Manuali |
| Geometria | Integrabile | Centrale | Disponibile | Disponibile | Manuale |
| Libertà procedimento | Elevata | Elevata | Dipende strumento | Elevata | Massima |
| Cronologia interattiva | Centrale | Dipende strumento | Passaggi generati | Non centrale | Manuale |
| Didattica gestuale | Centrale | Alcune funzioni | Non centrale | Non centrale | Assente |
Posizionamento GM: ambiente di lavoro matematico interattivo, non mero risolutore.

## VIII — Opportunità progettuali del report (P; non requisiti approvati)
### 23. Roadmap di riferimento generica
| Priorità originaria | Modulo | Scopo |
|---|---|---|
| P0 | Modello semantico | Struttura formule |
| P0 | Editor | Inserimento/modifica |
| P0 | Rendering | Oggetti visibili |
| P0 | Motore regole | Trasformazioni valide |
| P0 | Gestualità | Termini/operatori |
| P0 | Cronologia | Stati |
| P1 | Animazioni | Comprensibilità |
| P1 | Libreria formule | Identità/formule risolutive |
| P1 | Riconoscimento strutturale | Compatibilità |
| P1 | Spiegazioni | Motivare passaggi |
| P1 | Domini | Condizioni di validità |
| P2 | Grafici sincronizzati | Algebra/rappresentazioni |
| P2 | Import LaTeX | Materiali |
| P2 | Import immagini/PDF | Materiali statici |
| P2 | Quaderno digitale | Lezioni/esercizi/documenti |
| P3 | Collaborazione live | Condivisione/modifica |
| P3 | AI | Aiuto personalizzato |
| P3 | Sistema didattico | Esercizi/monitoraggio/valutazione |
Queste priorità generiche sono conservate per fedeltà all'audit, NON si trasferiscono al progetto: editor dopo MVP secondo componenti, valutazione esclusa, Libreria e gestione errori sono già centrali, validità matematica è obbligatoria dall'MVP.

### 24. Test proposti (non bug dimostrati)
| Caso | Rischio |
|---|---|
| Divisione per zero | Operazione vietata |
| x/x | Perdita x≠0 |
| Divisione equazione per x | Perdita soluzione x=0 |
| Moltiplicazione per zero | Perdita equivalenza |
| Disuguaglianza × fattore negativo | Inversione verso |
| Radici quadrate | Domini |
| Logaritmi | Condizioni esistenza |
| Complessi | Discriminante negativo |
| Equazioni con parametri | Casi particolari |
| Espressioni lunghe | Prestazioni/leggibilità |
| Undo dopo molte trasformazioni | Integrità storia |
| Salva/riapri | Struttura matematica |
| Modifica simultanea | Coerenza stato |

### 25. Opportunità di superamento
Trasparenza: mostrare regola; assistenza: spiegare perché possibile/impossibile; strategie: percorsi alternativi; efficienza: confronto procedimenti; rigore: conservare condizioni di esistenza; storia: rami alternativi; AI: contesto documento; matematica universitaria: matrici, derivate, integrali, sistemi; documentazione: export riproducibile; accessibilità: alternative tastiera ai gesti; personalizzazione: notazione, suggerimenti, complessità. Da confutare secondo missione scolastica.

## IX — Valutazione complessiva
### 26. Pagella qualitativa preliminare (non test)
Originalità 9,5/10; manipolazione 9/10; potenziale didattico 9/10; esperienza visiva 8,5/10; procedimento 9/10; formule contestuali 9/10; facilità comandi 7,5/10; integrazione 8,5/10; matematica avanzata, robustezza casi limite, collaborazione/persistenza da verificare.

### 27. Conclusioni
Benchmark fondamentale per quattro aspetti: semantica, manipolazione diretta, cronologia strutturata, riconoscimento e applicazione contestuale. Studiare il legame gesto/significato/trasformazione, non copiare l'estetica. Possibile maggiore profondità matematica, ricerca, AI, rigore, documentazione: proposte non approvate. Prima di eventuale integrazione verificare condizioni API/licenza commerciale: API pubblica non equivale a open source libero. In questa repo vale la scelta esistente di non riusare codice GM; nessun codice copiato.

**Aperti:** trascrizione commenti vocali, prova diretta delle funzioni non esercitate, verifica fonti e licenze, test matematici, accessibilità, persistenza e collaborazione. Nessuna pretesa di audit del codice interno. Segue [PRD in bozza](../PRD.md) per tradurre il benchmark in ipotesi confutabili, rispettando le decisioni già registrate.
