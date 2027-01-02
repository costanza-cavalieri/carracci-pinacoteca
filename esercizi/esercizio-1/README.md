# Esercizio 1, due schede: un testo e un oggetto

Due pagine HTML con lo stesso foglio di stile esterno e lo stesso schema: la scheda di un testo (*Donna de Paradiso*, di Jacopone da Todi) e quella di un oggetto con immagine (la Madonna Addolorata).

Indirizzo: https://costanza-cavalieri.github.io/carracci-pinacoteca/esercizi/esercizio-1/

| File | Che cosa contiene |
| --- | --- |
| `index.html` | la pagina iniziale, con i link alle due schede |
| `testo.html` | la scheda del testo: metadati, versi, link ai dati, nuvola di parole di Voyant in un `<iframe>` |
| `oggetto.html` | la scheda dell'oggetto: immagine con `alt` e crediti, metadati, link ai dati |
| `stile.css` | il foglio di stile esterno, comune alle tre pagine |
| `dati/schema.csv` | lo schema comune: i campi, con tipo, obbligatorietà, a che cosa si applicano e regola |
| `dati/testo.csv`, `dati/testo.json` | la scheda del testo in CSV e in JSON |
| `dati/oggetto.csv`, `dati/oggetto.json` | la scheda dell'oggetto in CSV e in JSON |
| `testo/donna-de-paradiso.txt` | il testo semplice, che Voyant legge dall'indirizzo pubblico |
| `immagini/madonna-addolorata.jpg` | l'immagine dell'oggetto: fotografia di Sailko, CC BY-SA 4.0 |

## Fonti e licenze

- Oggetto: scheda ICCD 1800026545, Catalogo generale dei Beni Culturali
- Fotografia: Sailko, CC BY-SA 4.0
- Testo: Jacopone da Todi, *Donna de Paradiso*, pubblico dominio; trascrizione da [Wikisource](https://it.wikisource.org/wiki/Donna_de_Paradiso), CC BY-SA 4.0
- Dati delle schede: CC BY 4.0