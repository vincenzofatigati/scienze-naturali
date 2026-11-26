# Scienze naturali interattive

Pagine web interattive di scienze naturali per la scuola secondaria di secondo grado. Ogni pagina unisce una simulazione, una spiegazione con domande guida ed esercizi con correzione automatica.

**Apri il sito:** https://vincenzofatigati.github.io/scienze-naturali/

## Le pagine

| Pagina | Cosa contiene | Link |
|---|---|---|
| **Keplero e Newton** | Cinque schede: 1ª legge (ellisse, fuochi, eccentricità, r₁ + r₂ = 2a); 2ª legge (settori di area uguale misurati in tempo reale, velocità al perielio e all'afelio); 3ª legge (orbite dei pianeti con dati reali, grafico log-log T–a, pianeta immaginario X); gravitazione di Newton (lancio di un pianeta, vettori forza e velocità, orbite chiuse e di fuga, T²/a³ = 1/M); esercizi generati a caso per ciascuna legge, con formulario e soluzioni spiegate | [Apri](https://vincenzofatigati.github.io/scienze-naturali/keplero-newton/) |

## Come usarle

- **In classe:** si aprono dal link sulla LIM o sul proiettore, senza installare niente.
- **Su Google Classroom:** basta incollare il link della singola pagina come materiale.
- **A casa:** funzionano su computer e tablet. Sul telefono funzionano, ma la simulazione si vede meglio in orizzontale.
- **Offline:** si può scaricare la repository (*Code → Download ZIP*) e aprire i file `index.html` con il browser.

## Struttura

```
scienze-naturali/
├── index.html                 pagina iniziale con l'elenco
└── keplero-newton/index.html
```

Ogni pagina è un unico file HTML con CSS e JavaScript al suo interno, senza librerie esterne e senza bisogno di compilazione. Nessuna pagina raccoglie dati degli studenti.

## Pubblicazione

Il sito è pubblicato con GitHub Pages dal ramo `main`, cartella principale.

Per aggiungere una pagina: si crea una cartella con dentro un file `index.html` e un link `← Tutte le pagine` che punta a `../`, poi si aggiungono una scheda nella pagina iniziale e una riga nella tabella qui sopra.

## Licenza

Materiali rilasciati con licenza [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.it).

---

A cura di **Vincenzo Fatigati**, Liceo Scientifico Statale "B. Cavalieri", Verbania.
