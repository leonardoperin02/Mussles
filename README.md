# Analisi del dataset Mussels

## Introduzione
Questa repository contiene il progetto di analisi statistica del dataset `Mussels`. Il dataset origina dallo studio *Distribution of freshwater mussels: coastal rivers as biogeographic islands* (1974) a cura di J.J. Sepkoski, Jr. e Michael A. Rex. Lo scopo principale dello studio è valutare e individuare quali fattori influenzano la distribuzione e il numero di specie di cozze di acqua dolce in 44 fiumi della costa orientale degli Stati Uniti, situati tra la baia di St. Lawrence e lo stato dell'Alabama.

Le variabili incluse nel dataset e analizzate nello studio sono:
* `Species`: numero totale di specie di cozze presenti nel fiume osservato.
* `Area` / `ln(Area)`: area di drenaggio del fiume misurata in miglia quadrate e il suo logaritmo naturale.
* `Stepping Stones to AC`: distanza stimata in termini di prossimità ("saltelli") dal sistema fluviale Alabama-Coosa.
* `Stepping Stones to AP`: distanza dal fiume Apalachicola.
* `Stepping Stones to SV`: distanza dal fiume Savannah.
* `Stepping Stones to SL`: distanza dal fiume St. Lawrence.
* `Nitrate`: concentrazione di nitrati ($NO_3$) nelle acque dei fiumi, misurata in parti per milione.
* `Solid Residue`: concentrazione di residuo fisso (sali minerali e oligoelementi) nelle acque.
* `Hydronium`: concentrazione di ioni idronio nell'acqua, un fattore fondamentale strettamente correlato al pH.

## Modelli e Risultati
Per comprendere le relazioni tra le variabili e stimare il numero di specie di cozze, sono stati valutati e adattati due modelli: un modello lineare multiplo e un modello lineare generalizzato di Poisson. 

Il modello di Poisson con funzione di legame canonica si è dimostrato il più appropriato per descrivere i dati, presentando l'indice di bontà di adattamento (AIC) migliore. Le variabili esplicative risultate statisticamente significative per il modello finale includono: il logaritmo dell'area del fiume, la prossimità al fiume Apalachicola, la concentrazione di residuo fisso e i livelli di ioni idronio. I risultati ecologici suggeriscono che una minore concentrazione di ioni idronio e di residuo fisso, unitamente a una maggior vicinanza al fiume Apalachicola, favoriscono sensibilmente l'aumento della biodiversità di queste specie.

## Contenuto della Repository
All'interno di questa cartella sono presenti i seguenti file:
* `relazione.pdf`: il documento finale completo di analisi esplorative univariate e bivariate, validazione teorica dei modelli statistici e interpretazione formale dei risultati.
* `report.Rmd`: il codice sorgente in formato R Markdown utilizzato per effettuare l'importazione dei dati, le visualizzazioni grafiche (violin plot, curve LOESS) e la stima dei modelli con il software R.
* `mussels2.txt`: il file di testo contenente il dataset originale utilizzato per le elaborazioni.

## Autori
Progetto accademico realizzato per il Corso di Laurea in Statistica per le Tecnologie e le Scienze presso l'Università degli Studi di Padova.
* Leonardo Perin
* Stefano Terrone
