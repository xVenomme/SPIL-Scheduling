# Dispense SPIL

Pagina interattiva per prepararsi all'esame di Simulazione dei Processi Industriali e Logistici (SPIL): gli algoritmi di scheduling e la teoria del corso.

- **13 algoritmi di scheduling**: idea in parole semplici, ricetta, esercizio modificabile risolto passo per passo con Gantt, alberi di enumerazione, piano dei tempi e curva di Pareto. Per ognuno anche una scheda "Spiegato semplice": come riconoscerlo nel testo, come fare l'esercizio, domande di teoria con la risposta.
- **15 schede di teoria** prese dalle slide del corso, con domande d'esame e, dove c'è un esercizio, un calcolatore passo per passo.
- **Come è fatto l'esame**: struttura dello scritto, metodo in 5 passi, tabella "dal testo all'algoritmo", il problema dei due contratti.
- **Conto alla rovescia** all'appello scelto: 25 gennaio 2027 o 16 febbraio 2027 (le date sono nell'array `EXAMS` in `index.html`).
- **Schede scritte come appunti**: riassunto "In 30 secondi", elenchi brevi, NB, esempi delle slide e risposte pronte alle domande di teoria.
- **Segna come studiata**: ogni scheda si può spuntare; in home c'è la barra dei progressi e quante schede al giorno servono.
- **Tema giorno / notte** con i pulsanti accanto al timer o con quello in alto a destra (senza scelta segue il sistema). Scelte e progressi restano salvati nel browser.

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
| 10 | Johnson | F2 \|\| Cmax |
| 11 | Piano dei tempi + A* | J2 \| utensili \| Cmax |
| 12 | Shifting bottleneck | Jm \|\| Cmax |
| 13 | Visita in profondità | Fm \|\| Cmax · F |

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

## Come aprirla

È un unico file `index.html`, senza installazioni: aprilo nel browser oppure pubblicalo con GitHub Pages
(Settings → Pages → Branch `main`, cartella `/ (root)`).
