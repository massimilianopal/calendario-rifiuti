# Calendario raccolta rifiuti

Calendario bilingue per il sito **Tra il Verde e il Mare**. Mostra agli ospiti le sere in cui esporre i rifiuti per il ritiro del giorno successivo.

- Versione italiana e inglese.
- Vista mensile su desktop e lista su mobile.
- Indicazione dei sabati senza raccolta.
- Evidenziazione del giorno corrente.
- Integrazione nel sito tramite iframe con altezza automatica.

## Aggiornamento degli eventi

Le pagine `/it/` e `/en/` leggono entrambe il calendario **Rifiuti Ortona**
(`GOOGLE_CALENDAR_ID_IT` in `assets/config.js`). Inserisci gli eventi in italiano
la sera precedente alla data di raccolta, dalle 21:00 alle 23:59 (Europe/Rome).
Per le festività verifica le variazioni nell’ecocalendario comunale.

La pagina inglese traduce i titoli tramite `englishTitles` in `assets/app.js`.
La mappa include anche i titoli degli anni precedenti. Per una nuova categoria,
aggiungi la traduzione alla mappa. In sua assenza resta visibile il titolo italiano.
