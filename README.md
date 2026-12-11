# Calcolatore Codice Fiscale in Python

Libreria e script sviluppati in **Python** per il calcolo e la generazione del Codice Fiscale italiano a partire dai dati anagrafici dell'utente.

## Descrizione

Il progetto implementa l'algoritmo ufficiale dell'Agenzia delle Entrate per determinare i 16 caratteri alfanumerici del Codice Fiscale.

### Funzionalità principali
- **Elaborazione dati anagrafici:** estrazione delle consonanti e vocali per la codifica di cognome (3 caratteri) e nome (3 caratteri).
- **Codifica data di nascita e sesso:** conversione dell'anno, del mese (tramite tabella alfabetica) e del giorno di nascita (con incremento di +40 per il sesso femminile).
- **Codice catastale e carattere di controllo:** gestione del codice del comune/stato estero di nascita e calcolo dell'ultimo carattere di verifica (CIN) tramite algoritmo di parità/dispari.

## Struttura del Repository

- `libC.py` — Modulo Python contenente le funzioni di calcolo, le tabelle di conversione e la logica di generazione del Codice Fiscale.

## Come utilizzare il progetto

1. Assicurati di avere **Python 3** installato sul tuo computer.
2. Clona o scarica questo repository nella tua cartella di lavoro.
3. Importa il modulo `libC` nel tuo script principale oppure eseguilo direttamente da terminale:
   ```bash
   python libC.py
   ```

## Tecnologie utilizzate

- **Linguaggio:** Python 3

## Autori

Progetto realizzato da:
- **Alessandro Milani** — [@Alessandro-Milani](https://github.com/Alessandro-Milani)
- **Alessio Crotti** — [@crottialessio](https://github.com/crottialessio)
- **Thomas Brattico** - [@BRATTICOTHOMAS](https://github.com/BRATTICOTHOMAS)
