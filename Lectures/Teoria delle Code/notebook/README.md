# Come usare i notebook

Ci sono due modi. Il primo non richiede di installare nulla.

## Opzione A — Google Colab (consigliata, nessuna installazione)

1. Vai su [colab.research.google.com](https://colab.research.google.com) e accedi con un account Google.
2. Scegli **File → Carica blocco note** e seleziona il file `.ipynb`.
3. Esegui le celle in ordine con **Runtime → Esegui tutto**, oppure una alla volta con `Shift + Invio`.

Colab ha già tutte le librerie necessarie, incluso lo slider interattivo.

## Opzione B — Sul proprio computer

Serve **Python 3.10 o successivo** ([python.org/downloads](https://www.python.org/downloads/)).
Apri un terminale nella cartella che contiene questi file ed esegui:

```bash
# 1. crea un ambiente virtuale (una volta sola)
python -m venv .venv

# 2. attivalo
#    Windows:
.venv\Scripts\activate
#    macOS / Linux:
source .venv/bin/activate

# 3. installa le librerie (una volta sola)
pip install -r requirements.txt

# 4. avvia Jupyter
jupyter lab
```

Si aprirà il browser: fai doppio clic su un notebook e usa **Run → Run All Cells**.
Le volte successive bastano i passi 2 e 4.
