# Dispense SPIL

Sito per preparare l'esame di Simulazione dei Processi Industriali e Logistici (SPIL): https://xvenomme.github.io/SPIL-Scheduling/

- **16 algoritmi di scheduling**: una lezione da zero con un esempio piccolissimo, come riconoscerli nel testo, ricetta, esercizio con dati modificabili risolto passo per passo (Gantt, alberi, grafi, curva di Pareto), errori tipici, domande di teoria con la risposta completa.
- **15 schede di teoria** dalle slide del corso, con calcolatori per gli esercizi di simulazione e statistica.
- **Fallo tu**: esercizi guidati con numeri sempre nuovi, corretti a ogni passaggio, per tutti gli algoritmi, per i due contratti e per 9 argomenti di simulazione e statistica. Funziona anche sugli esercizi dell'archivio.
- **A che punto sono**: percentuale per ogni argomento, pesata su quello che esce nei compiti, con la prossima cosa da fare e i passaggi in cui si sbaglia più spesso.
- **Archivio di 85 esercizi**: compiti passati, eserciziario e problemi del corso. Prima si sceglie l'algoritmo, poi si verifica il proprio risultato e si guarda lo svolgimento.
- **I miei appunti**: un quaderno per ogni argomento, con il pulsante "Appunti" in ogni scheda (o il tasto `n`). Grassetto, evidenziatore, elenchi, simboli, foto; una frase selezionata nella scheda si aggiunge con un tocco. Si rileggono e si stampano tutti insieme.
- **Riconosci l'algoritmo**: testi a caso, quattro scelte, la frase che faceva capire il metodo.
- **Ripasso**: 103 domande a carte; quelle sbagliate tornano prima.
- **Prova d'esame**: compiti veri o prova mista con il cronometro, testi da stampare, soluzioni alla consegna, storico dei punti.
- **Due contratti**: calcolatore per il problema "quale contratto conviene?".
- **Calendario di studio** fino all'appello scelto (con o senza la teoria T1–T13), **formulario** stampabile, **ricerca** (tasto `/`).
- Tema giorno / notte, uso da telefono, funziona anche senza connessione dopo la prima apertura.

Progressi e appunti restano nel browser (le foto in IndexedDB); dalla home si possono scaricare e ricaricare su un altro dispositivo.

| # | Algoritmo | Problema |
|---|-----------|----------|
| 1 | SPT | 1 \|\| ΣC |
| 2 | WSPT | 1 \|\| ΣwC |
| 3 | EDD | 1 \|\| Lmax |
| 4 | Moore | 1 \|\| ΣU |
| 5 | Lawler | 1 \| prec \| hmax |
| 6 | Branch & Bound | 1 \| r \| Lmax |
| 7 | Smith | 1 \| Tmax = 0 \| ΣC |
| 8 | Smith modificato | 1 \| Tmax ≤ Δ \| ΣC |
| 9 | Gilmore e Gomory | 1 \| s_ij \| Cmax |
| 9b | Flow shop no-wait | F2 \| no-wait \| Cmax |
| 10 | Johnson | F2 \|\| Cmax |
| 10b | Jackson (sottosequenze di Johnson) | J2 \|\| Cmax |
| 11 | Piano dei tempi + A* | J2 \| utensili \| Cmax |
| 12 | Shifting bottleneck | Jm \|\| Cmax |
| 13 | Visita in profondità (pettine) | linea con assiemature, q = 1 e q = ∞ |
| 14 | FABLE e pesi posizionali (RPW) | linea con tempo di ciclo dato, minimo numero di stazioni |

| # | Teoria | Esercizio |
|---|--------|-----------|
| T1 | Sistemi e modelli | |
| T2 | Sistemi ad eventi discreti | |
| T3 | La simulazione: quando e come | |
| T4 | Simulazione di una coda | simulazione event-oriented con LEA, N(i), T(i) |
| T5 | Probabilità e variabili aleatorie | tavole di normale, t e χ² |
| T6 | Stimatori e massima verosimiglianza | media, varianza, stime ML |
| T7 | Intervalli di confidenza | varianza nota (z) o non nota (t) |
| T8 | Test delle ipotesi e test del χ² | test del χ² |
| T9 | Test di Kolmogorov-Smirnov | test K-S con grafico |
| T10 | Analisi dei dati di input | istogramma e distribuzione empirica |
| T11 | Generare numeri casuali | generatore congruenziale, periodo, uniformità |
| T12 | Generare variabili aleatorie | trasformazione inversa, accettazione-reiezione, composizione |
| T13 | Analisi degli output | repliche, medie batch, warm-up |
| T14 | Introduzione allo scheduling | |
| T15 | Modelli di processi produttivi | |

## Come è fatto

- `index.html` contiene tutto: contenuti, risolutori e pagine. Si apre anche da solo con un doppio clic.
- `sw.js`, `manifest.webmanifest` e le icone servono per l'uso senza connessione e per aggiungere il sito alla schermata Home.
- Le date degli appelli sono nell'elenco `EXAMS`, gli esercizi in `EX`, le lezioni in `LEZ`, gli esercizi guidati in `GUIDE` (dati a caso in `RND` o nella funzione `rand` della scheda), i compiti in `PROVE`, le risposte alle domande uscite in `ASKED`.
- Pubblicazione: GitHub Pages dal branch `main`, cartella `/ (root)`.
