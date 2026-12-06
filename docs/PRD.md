# PRD — Lavagna matematica interattiva per la LIM
**Versione:** 0.1 · **Data:** 2026-12-05 · **Stato:** BOZZA DA CONFUTARE E VALIDARE, NON AUTORIZZA IMPLEMENTAZIONE.
**Fonti canoniche:** [decisioni](decisioni.md), [vocabolario](vocabolario.md), [componenti](componenti.md), [stato](../STATO.md), [collaborazione](../COLLABORARE.md).
**Benchmark:** [audit Graspable Math](audit/graspable-math-2026-12-05.md).
**Baseline:** main 4dea0935259322abd67f8607b49a16db69fae2f5. I rami personali erano identici a main all'avvio.
**Legenda:** D = decisione già registrata; P = proposta da validare; H = ipotesi confutabile; A = aperto. Le decisioni registrate prevalgono su questa bozza. Nessuna nuova libreria, contratto del nucleo o funzione è approvata da questo documento.

## 1. Visione, problema e utenti
D: lavagna digitale per insegnare matematica in istituto tecnico. L'esercizio non si guarda soltanto: si afferra. Il docente e lo studente toccano la LIM, selezionano Elementi e Gruppi e applicano concetti matematici. Serve a spiegare, non a valutare: nessun voto.
H: nella lezione tradizionale, ricopiare formule e passaggi sottrae attenzione alla scelta delle regole. Un ambiente dinamico può rendere visibili struttura, cause e conseguenze senza sostituire il ragionamento.
Utenti primari: docente che guida una dimostrazione e studente che interagisce davanti alla classe; secondari: classe che osserva, docente che prepara gli esercizi (strumenti di creazione dopo MVP).
Job-to-be-done: «Quando spiego o affronto un esercizio, voglio scegliere la parte matematica rilevante e applicare una regola, vedere cosa cambia e capire perché, così che il procedimento diventi discutibile e non una sequenza da memorizzare».
Non assumere che la stessa esperienza sia ottimale per studio autonomo, telefono, classi diverse o università.

## 2. Differenziazione rispetto a Graspable Math
| Area | Benchmark (audit) | Direzione della nostra lavagna |
|---|---|---|
| Interazione | Drag/click/touch di termini | D: Preselezione, Selezione, Maniglie, Scatto, Attesa, Aggiunta, Menu azioni |
| Semantica | Espressione strutturata e riscritture locali | D: Modello ad albero, Gruppi afferrabili |
| Scelta | Gesti e formule compatibili | D: concetti dalla Libreria e azioni dal menu; non suggerire la risposta corretta |
| Errore | Tendenza a impedire trasformazioni invalide (documentato, da verificare) | D: eseguire l'errore didattico, mostrarne conseguenza, segnalarlo e rifare la scelta |
| Feedback | Aiuti, spiegazioni, derivazioni | D: Sequenza con giudizio sulle azioni e Gessetti; P: spiegazione della regola con motivazione precisa |
| Destinazione | Ecosistema scuola, lavagna, attività | D: LIM e spiegazione, niente voto né piattaforma LMS nel MVP |
| Formula contestuale | Matching e sostituzione parametri | P: riusare l'idea di pattern semantici, non il codice né necessariamente l'interfaccia |
| Architettura | API pubblica; interna non verificata | D: nucleo a un writer, cassetti estensibili per concetti/esercizi/animazioni |

**Tesi da confutare:** ciò che distingue il nostro progetto non è avere più trasformazioni di GM, ma far emergere la scelta matematica e permettere di discutere anche le scelte sbagliate. Non trasformare il progetto in un clone di GM o in un CAS che risolve tutto.

## 3. Perimetro
### MVP — requisiti già decisi
- Equazioni e frazioni (D); P: partire da equazioni di primo grado a coefficienti razionali, inclusi segni e parentesi elementari quando richiesti dai concetti approvati.
- Esercizi predefiniti e interazione sulla LIM; docente e studente con gli stessi strumenti.
- Selezione strutturale, menu di concetti applicabili e alternative errate, Libreria, feedback, Sequenza, Gessetti.
- Concetti ed esercizi aggiungibili come file indipendenti; il nucleo li scopre senza modifiche manuali per ogni nuovo concetto.
- P: affidabilità della matematica prima dell'ampiezza dei contenuti; se un'operazione non può essere rappresentata correttamente, dichiarare il limite, non inventare un risultato.

### Non-obiettivi MVP
Niente voti o classifiche (D), account studenti, dati reali, compiti online, AI generativa, riconoscimento immagini/PDF, collaborazione remota, esportazione avanzata, grafici/GeoGebra, geometria/trigonometria, sistemi, numeri complessi, calcolo universitario. Editor di formule per nuovi esercizi (MathLive) dopo MVP secondo componenti. Nessuna di queste estensioni è promessa; valutarle in un futuro cancello.

## 4. Flussi utente e vocabolario ufficiale
### F1 — dall'Elemento al concetto
1. Il cursore o il dito individua un Elemento/Gruppo; Preselezione tratteggiata leggera.
2. Tocco → Selezione con linea piena nera (bianca su fondo scuro), mai rossa. Maniglie piccole, area di presa larga; trascinabile anche la linea. Scatto al Gruppo sensato (D per ora).
3. Attesa ~3 secondi, progressione sottile sotto la Selezione. Aggiunta: pezzi compatibili pulsano leggermente; toccarli li aggiunge, incompatibili ignorati. Bottoni rapidi: Indietro di 1, Blocca selezione, Salta l'attesa (tondi, semitrasparenti, icona).
4. Menu azioni: mostra le azioni pertinenti al contesto, comprese quelle didatticamente errate. Non evidenzia quella corretta.
5. Scelta → trasformazione locale → conseguenza visibile → giudizio nella Sequenza. Se errata, rifare la scelta; se valida, proseguire.
P: rendere esplicito il rapporto tra espressione prima/dopo e regola scelta, senza calcolare automaticamente il resto.

### F2 — dalla Libreria all'espressione
Barra strumenti in alto con concetti a portata di mano e Libreria. Si sceglie un concetto per argomento; si accendono i pezzi ai quali si può applicare senza suggerire la soluzione giusta. Se non ci sono corrispondenze, P: mostrare un messaggio neutro (es. nessun Gruppo compatibile), senza consumare Gessetti per semplice navigazione.

### F3 — errore e recupero
D: l'errore viene eseguito, se ne vede la conseguenza, viene segnato errato, si rifà la scelta. D: 6 Gessetti per esercizio; finiti, mostrare svolgimento giusto completo e ripartire da capo. D: nessun voto.
P: separare lo stato matematico valido dalla conseguenza errata mostrata temporaneamente. Non rendere la conseguenza falsa una trasformazione equivalente; non proseguire su di essa come se fosse valida. Conservare traccia della scelta errata nella Sequenza. A: quale gesto ripristina lo stato, come si gestisce Indietro rispetto ai Gessetti, se un errore ripetuto costa ancora un Gessetto, come si presenta la dimostrazione finale. Tommaso con Neo devono validarli prima del contratto definitivo.

### F4 — esempio della demo
Per x/2 + 1/3 = 5/6 (D, vocabolario): numeratore/denominatore → singolo numero; bordo sinistro frazione con segno → segno e frazione; linea di frazione → frazione intera; + → operazione con due termini; lato dell'uguale → membro corrispondente. Durante Aggiunta: denominatore con denominatore, numeratore con numeratore, frazione con frazione, termine con termine; operazioni, membri ed equazione non si sommano nella demo.
P: caso didattico di accettazione: denominatori 2,3,6 → mcm 6; moltiplicare entrambi i membri per 6 → 3x+2=5 → 3x=3 → x=1. Non è obbligatorio seguire questo percorso: valutare anche altri passaggi equivalenti. L'interfaccia deve conservare i passaggi espliciti, non saltare al risultato.

## 5. Requisiti funzionali e prove
Ogni requisito D deriva dalle fonti canoniche; ogni prova e specificazione P è candidata alla validazione. Non sostituisce una scheda di lavoro.
| ID | Priorità proposta | Requisito | Criterio di accettazione candidato |
|---|---|---|---|
| RF-01 | P0 | D Modello: espressione strutturata ad albero, Gruppi afferrabili | 3x+1=10 e x/2+1/3=5/6 rappresentano segni, termini, numeratore, denominatore, operazione e membro con identità non ambigua |
| RF-02 | P0 | D Vista: ogni ramo disegnato/toccabile | selezione coerente con struttura e segni, su LIM e mouse, nessun carattere orfano |
| RF-03 | P0 | D Preselezione/Selezione/Maniglie/Scatto | demo rispetta colori, scatto, area di presa, mappa canonica; zoom/resize non disallineano bersaglio (P) |
| RF-04 | P0 | D Attesa/Aggiunta/Bottoni rapidi | timer ~3 s e Salta; aggiunte compatibili funzionano, incompatibili ignorate; blocco selezione verificabile |
| RF-05 | P0 | D Menu azioni | si apre al termine dell'Attesa/Salta; mostra alternative pertinenti anche errate, senza rivelare risposta |
| RF-06 | P0 | D Libreria/Barra strumenti | scegliere concetto accende Gruppi compatibili; nessun suggerimento sul percorso corretto |
| RF-07 | P0 | D Concetti indipendenti | aggiunta di un file di concetto conforme rende disponibile il concetto senza edit manuale del nucleo; prova da definire nella scheda |
| RF-08 | P0 | P Trasformazioni locali, esatte | 3x+1=10 → sottrarre 1 a entrambi → calcolo locale → dividere per 3 → x=3; niente semplificazione nascosta, frazioni esatte |
| RF-09 | P0 | D Errore con conseguenza, giudizio e nuova scelta | scelta errata deliberata visualizzata, motivata, segnata; stato valido recuperabile e Gessetto aggiornato |
| RF-10 | P0 | D Sequenza/Storia | conserva azioni e giudizi in ordine, Indietro non corrompe lo stato; specifica dei Gessetti da chiudere |
| RF-11 | P0 | D Gessetti | partenza 6, esaurimento mostra svolgimento completo corretto e riparte; niente punteggio/voto |
| RF-12 | P0 | D Esercizi e Animazioni a cassetti | aggiungere un esercizio o effetto senza toccare nucleo; esercizi contengono dati e svolgimento di riferimento (P) |
| RF-13 | P0 | P Vincoli matematici | divisione per zero non trattata come riscrittura valida; se non rappresentabile, feedback distinto e nessuno stato matematico falso persistente |
| RF-14 | P1 | P Spiegazione contestuale | su richiesta, mostra nome e motivazione della regola e, per l'errore, dove si rompe la validità; senza suggerire prima della scelta |
| RF-15 | P1 | P Percorsi alternativi | mcm o prodotto denominatori, operazioni equivalenti in ordine diverso; accetta la validità, non confronto con unica soluzione testuale |
| RF-16 | P2 | P Editor e formule contestuali estese | solo dopo cancello MVP; prova inserimento formula strutturata e binding simbolico; licenze e perimetro approvati |
| RF-17 | P2 | P Documentazione e import/export | solo dopo studio di esigenze reali; prove di round-trip, nessun risultato attribuito a GM senza verifica |

## 6. Copertura matematica candidata
Tommaso valida notazione, didattica, errori tipici, domini, sequenze di riferimento; Neo e Tommaso decidono prodotto/UI alla pari. Nessuna lista qui è un contratto già fissato.
| Concetto | Esempio valido | Errore candidato da discutere |
|---|---|---|
| Calcolo locale | 10-1→9 | errore di segno |
| Termini opposti | +1−1→0 | cancellare termini non opposti |
| Termini simili | 6x−36x→−30x | sommare coefficienti di termini non simili |
| Addizione/sottrazione ai membri | 3x+1=10 → 3x+1−1=10−1 | operare su un solo membro |
| Divisione membri per costante non nulla | 3x=9→3x/3=9/3 | dividere un solo membro o parte di un membro |
| Frazioni equivalenti | 1/3→2/6 | moltiplicare solo il numeratore |
| mcm e somma frazioni | 1/2+1/3→3/6+2/6→5/6 | sommare numeratori e denominatori |
| Cancellazione fattori | (3x)/3→x | cancellare addendi invece di fattori |
| Commutativa/associativa | 2+x→x+2 | invertire sottrazione o divisione |
| Distributiva | 2(x+1)→2x+2 | distribuire solo su un addendo |

P: stati esatti su razionali (no arrotondamento implicito), dominio di riferimento reali per MVP, denominatori numerici non nulli nella prima iterazione; denominatori simbolici, equazioni quadratiche e formule risolutive sono banco di ricerca, non scope già approvato. Definire uguaglianza di espressioni vs equivalenza di insiemi di soluzioni. Non usare valutazione numerica a campioni come prova unica di equivalenza.
P: classificare in contratto trasformazioni valide, alternative didattiche errate ma rappresentabili, richieste non definite/non rappresentabili, interazioni fuori contesto. Solo le seconde visualizzano uno stato errato come esempio; la terza categoria richiede un feedback distinto e una decisione sulla penalità.

## 7. Architettura e contratto — ipotesi, non decisioni
D: Modello, Vista, Grab, Menu azioni, Libreria, Storia in nucleo/ con un agente nominato; Concetti, Esercizi, Animazioni, prove in cartelle indipendenti. Non cambiare codice funzionante senza scheda.
D: contratto in bozza attuale: nome/argomento, dove si applica, cosa produce, errori tipici e spiegazioni.
P: scheda del contratto da discutere con almeno:
- identità stabili dei Gruppi/Elementi, percorso nell'albero e relazione con Vista; mantenere struttura pedagogica (un CAS che canonizza immediatamente perde i pezzi su cui insegnare).
- funzione pura di applicabilità con vincoli e motivazione; identificatore di concetto/variante, parametri, albero prima/dopo, mappa delle parti modificate per animazione, giudizio, spiegazione, condizioni di validità; nessun effetto collaterale sullo stato.
- separazione di Modello matematico, stato di interazione (Attesa, Selezione ecc.) e Storia (stato valido, tentativi e Gessetti); transizioni atomiche e riproducibili.
- registrazione automatica dei cassetti, rilevazione ID duplicati, gestione concetti non conformi, prova unitaria per ogni concetto; versionare il contratto.
- svolgimento di riferimento non vincolante come unica soluzione; esercizi con condizioni, input, esiti attesi, soluzione di soccorso.
D: Compute Engine candidato (licenza da verificare), MathLive MIT dopo MVP (verificare versione/licenza), mathsteps solo idee perché archiviato, tldraw scartato, GM benchmark non riusabile come codice. Non introdurre librerie senza OK. P: confrontare nucleo/riscritture autonome con Compute Engine come validatore o rappresentazione; verificare conservazione dell'albero e precisione, non assumere che MathJSON sia già adottato.

## 8. Requisiti non funzionali e qualità
Tutti i target quantitativi sotto sono P, non misure osservate.
| ID | Area | Criterio candidato |
|---|---|---|
| RNF-01 | Correttezza | ogni trasformazione valida conserva equivalenza nel dominio dichiarato; ogni errore tipico è distinto e non diventa stato valido |
| RNF-02 | Accessibilità LIM | prova a distanza reale in classe, contrasto e leggibilità anche di passaggi lunghi; bersagli raggiungibili senza occludere formula |
| RNF-03 | Input | mouse e touch, nessun hover obbligatorio per usare il flusso; test mani/dita sulla LIM effettiva; alternativa tastiera da progettare |
| RNF-04 | Reattività | P: feedback visivo entro 100 ms p95 su hardware concordato; Attesa didattica intenzionale esclusa; niente perdita di tocco |
| RNF-05 | Coerenza | azioni atomiche, Sequenza e Gessetti consistenti dopo Indietro, errori, rapidi tocchi, ridimensionamento |
| RNF-06 | Estensibilità | un nuovo concetto/esercizio/animazione non richiede modifiche a file altrui né regressioni del nucleo |
| RNF-07 | Privacy | nessun dato personale studente, nessuna telemetria identificante o account richiesto dal MVP; repo pubblica, niente materiali privati |
| RNF-08 | Licenze e costi | nessuna dipendenza o API senza verifica licenza e approvazione; niente servizi a pagamento impliciti |
| RNF-09 | Test | prove matematiche positive/negative, test proprietà su dominio supportato e prove interazione; CI locale, niente avvii GitHub Actions extra |
| RNF-10 | Resilienza | P: validare funzionamento locale senza rete come ipotesi utile alla LIM; non promettere PWA/offline finché non testato |

## 9. Validazione, evidenze e metriche
Non usare le metriche come voti agli studenti. Misurare il prodotto senza raccogliere dati personali, con simulazioni o osservazioni autorizzate.
| Ipotesi | Esperimento | Segnale di successo candidato | Confutazione |
|---|---|---|---|
| H1 selezione strutturale facilita comprensione | stesso esercizio con lavagna tradizionale e prototipo, ordine alternato | docente/studente individuano Gruppi senza aiuto e spiegano il ruolo del segno | gesti più lenti o confusione ripetuta |
| H2 errore visibile insegna meglio del blocco | confrontare due prototipi, stessa falsa cancellazione | chi prova sa spiegare perché è errata e correggerla in esempio nuovo | impara la regola falsa o interpreta il ramo errato come valido |
| H3 Attesa/Aggiunta aiuta senza rallentare | variante con Salta, Attesa e selezioni multiple | scelta compiuta, uso di Salta comprensibile, nessun tocco perso | tempi morti o pulsazioni scambiate per suggerimenti |
| H4 Menu azioni non rivela la soluzione | osservare scelte in esercizio non guidato | alternative comprensibili, nessun indizio visivo alla correttezza | indizi involontari o sovraccarico |
| H5 struttura a cassetti scala | due concetti indipendenti creati senza modifiche al nucleo | entrambi registrati, prove verdi, nessun conflitto | necessità di patch ripetute del nucleo |
| H6 aderenza matematica | corpus con casi validi, errati, fuori dominio | tutti i casi supportati attesi passano; zero falsa equivalenza nel corpus | un caso valido marcato errato o uno falso marcato valido |

P: baseline con i due prototipi esistenti, ripetere su LIM reale; fissare con i due responsabili campione, metodo e soglie prima della prova; raccogliere tempo, richieste di aiuto, tocchi falliti, comprensione del perché, regressioni. Nessuna affermazione di efficacia didattica da un singolo video o dal risultato scientifico di altro prodotto. Audit GM §21 non dimostra efficacia di questa lavagna.

## 10. Casi avversariali e premortem
| Scenario | Causa | Controllo/cancello |
|---|---|---|
| Il programma sembra corretto ma perde soluzioni | divisione per variabile/zero, condizioni di dominio omesse | test x/x, equazione x(x−1)=0, divisione per zero; fuori scope non marcato valido |
| La Selezione visiva non coincide con Modello | segni separati, ri-render, coordinate touch/zoom | test di mappa dei Gruppi e identità stabili; confronto Modello/Vista |
| Lo studente impara la regola sbagliata | errore mostrato senza giudizio o ripristino | test F3 e revisione matematica, stato errato chiaramente distinto |
| Gessetti esauriti o Indietro corrompono Sequenza | transizioni non atomiche | test 6 errori, rapidi tocchi, annullamento, ripartenza |
| La Libreria suggerisce implicitamente il corretto | ordine, colore o filtro diverso | ispezione UX e test con azioni valide ed errate |
| Estendere concetti rompe il nucleo | contratto accoppiato alla Vista/CAS | due concetti indipendenti e revisione del contratto |
| Si costruisce un clone enorme | perimetro contaminato dalla roadmap GM | cancello MVP; nessuna estensione senza prova del bisogno |
| Si importa codice non autorizzato | confusione fra API pubblica e licenza | registro licenze, nessun codice GM copiato |
| Si dichiarano prove completate senza test | confusione fra bozza, prototipo, prodotto | matrice evidenze e revisore indipendente |
Test futuri fuori MVP da audit §24: moltiplicazione per zero, elevamento a quadrato/soluzioni estranee, disuguaglianze e verso, radicali, logaritmi, parametri, complessi/discriminante negativo, espressioni lunghe, salvataggio/riapertura e concorrenza. Eseguire solo quando supportati o per verificare corretta esclusione.

## 11. Roadmap e cancelli (P; non un piano esecutivo)
- G0 — confutazione PRD: controllare D contro fonti canoniche; contestare ipotesi, individuare contraddizioni e omissioni, riportare correzioni motivate. Neo e Tommaso validano prodotto; Tommaso valida matematica.
- G1 — scheda contratto concetti: resta il prossimo passo già indicato in STATO, dopo G0 o in parallelo solo come studio non vincolante. Usare skill progetta, rischio R1, approvare scelte aperte, passare controlla_scheda.py. Nessun brief prima del controllo.
- G2 — nucleo minimo con un writer: Modello/Vista/Grab, Menu azioni, Libreria/Storia con prove di transizione e contratto; nessuna implementazione ora.
- G3 — contenuti in parallelo: concetti, esercizi, animazioni indipendenti; test matematici e demo equazioni/frazioni.
- G4 — prova LIM e revisione indipendente: percorsi corretti ed errati, Gessetti, confronto con prototipo e GM; correzioni prima della convalida.
- G5 — decidere se estendere: editor, formule contestuali più complesse, accessibilità avanzata, import/export, altri argomenti; solo con evidenze.

## 12. Questioni aperte e decisioni richieste
| Tema | Chi/fatto sblocca | Impatto |
|---|---|---|
| Confini precisi primo grado/frazioni, dominio e casi esclusi | Tommaso + Neo, corpus approvato | G1 |
| Tassonomia errori rappresentabili vs impossibili, recupero, Indietro/Gessetti | Tommaso + Neo, simulazione F3 | G1 |
| Contratto di concetto e rappresentazione albero | scheda e prove comparative | G1 |
| Licenza e comportamento Compute Engine | fonti ufficiali e spike, OK per nuova dipendenza | G1/G2 |
| Accesso Tommaso | invito autorizzato dal titolare su GitHub | revisione condivisa |
| LIM effettiva, browser, risoluzione e input | prova con dispositivo reale | G4 |
| Confronto diretto GM, commenti video e fonti | sessione comune; trascrizione affidabile e verifiche con evidenze | G0/G4 |
| Scatto vs selezioni libere | evidenza da prove UX; scelta esistente vale nel frattempo | G4 |
| Dimostrazione completa dopo 6 errori | contenuti approvati e modalità visiva | G1/G3 |
| Salvataggio, offline, strumenti avanzati | bisogno misurato e successivo PRD | G5 |

## 13. Mandato di confutazione e validazione
Il revisore indipendente deve: (1) confrontare ogni D con decisioni/vocabolario/componenti e segnalare eventuali collisioni; (2) contestare il valore specifico rispetto a GM senza assumere come fatti le inferenze del benchmark; (3) proporre controesempi matematici e di interazione, soprattutto errore, dominio, Gessetti, albero; (4) verificare necessità di ogni P0 e spostare ciò che non è indispensabile; (5) produrre lista di rilievi con evidenze, gravità, correzione proposta, criterio di chiusura e decisione necessaria. Non implementare e non modificare decisioni canoniche senza accordo. Neo e Tommaso approvano le scelte di prodotto, Tommaso è riferimento matematico. Revisione di altra sessione/famiglia ai cancelli secondo metodo.
**Finito il PRD quando:** tutti i conflitti D sono risolti, requisiti MVP verificabili, ipotesi e non-obiettivi espliciti, incognite bloccanti con sblocco, licenze non assunte, approvazione di entrambi registrata. Solo allora procedere alla scheda operativa del contratto. Nessuna approvazione implicita da questo commit.
