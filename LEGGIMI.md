# Calibroadvicebet - Prossima giornata

Prende le partite della prossima giornata di Serie A, Premier League, La Liga, Bundesliga e Ligue 1 e calcola la percentuale di 1, X, 2, 1X, X2, 12, GG, NG, Over/Under 0.5-4.5 e dei risultati esatti.

## Avvio (Windows)

1. Estrai lo zip in una cartella nuova. Non serve metterlo dentro la 9.3.
2. Doppio clic su `avvia.bat`. La prima volta installa i componenti e scarica i dati.
3. Il browser si apre da solo. I dati si aggiornano da soli all'apertura se hanno più di 6 ore.

A mano: `pip install -r requirements.txt` e poi `streamlit run app_giornata.py`.

La chiave API non serve. Con `FOOTBALL_API_KEY` nel file `.env` (parti da `.env.example`) gli orari diventano quelli ufficiali di football-data.org.

## Versione sempre online: app Android e Telegram

GitHub esegue il calcolo ogni 6 ore e pubblica una pagina che resta online anche a PC spento. È gratis con un repository **pubblico**: chiunque può vedere codice e pronostici, non le chiavi.

1. Carica nel repository il CONTENUTO di questa cartella. Controlla che ci sia anche `.github/workflows/pronostici.yml`. Mai il file `.env`.
2. **Settings > Pages > Source: GitHub Actions**.
3. **Actions > Pronostici > Run workflow**. Dopo qualche minuto l'indirizzo è `https://NOMEUTENTE.github.io/REPOSITORY/`.
4. Sul telefono apri l'indirizzo con Chrome, menu con i tre puntini, **Aggiungi a schermata Home** (o **Installa app**).

### Telegram (facoltativo)

1. Su Telegram apri **@BotFather**, manda `/newbot` e copia il token.
2. Su GitHub: **Settings > Secrets and variables > Actions > New repository secret**, nome `TELEGRAM_TOKEN`.
3. Scrivi `/start` al tuo bot, poi premi di nuovo **Run workflow**: il bot ti risponde con un codice.
4. Salva il codice come secondo segreto, `TELEGRAM_CHAT_ID`.

Ricevi un messaggio per campionato, una volta per giornata, fra le 8 e le 22 e nelle 30 ore prima della prima partita. Il pulsante "Pronostici" del bot apre la pagina dentro Telegram.

### Da sapere

- `storico/pronostici.csv` conserva i pronostici scritti prima delle partite. Da lì esce il "Bilancio reale". Non cancellarlo quando aggiorni i file.
- Se i risultati smettono di arrivare compare un avviso rosso e gli avvisi Telegram di quel campionato si fermano.
- Se tutte le fonti sono giù resta online la pagina precedente.
- GitHub sospende le esecuzioni programmate dopo 60 giorni senza modifiche al repository. Può succedere d'estate: ad agosto riattivale da **Actions > Pronostici > Enable workflow**.
- Per togliere un campionato modifica la riga `LEGHE` in `.github/workflows/pronostici.yml`.

In alternativa `app_giornata.py` funziona anche su Streamlit Community Cloud, che però mette in pausa l'app dopo 12 ore senza visite.

## Da dove arrivano i dati

| Dato | Fonte | Chiave |
|---|---|---|
| Risultati e quote Bet365 | football-data.co.uk | no |
| Quote Bet365 del prossimo turno | football-data.co.uk, `fixtures.csv` | no |
| Calendario | openfootball (date provvisorie, segnate con *) | no |
| Orari ufficiali | football-data.org | facoltativa |

Le quote del turno vengono pubblicate di solito il venerdì per il fine settimana e il martedì per gli infrasettimanali. Prima di allora l'app scrive "non ancora pubblicate".

## Come leggere un pronostico

- **Pronostico principale**: fra gli esiti sopra il 60%, quello più insolito rispetto alla media del campionato. Scegliere solo il più probabile darebbe quasi sempre Over 1.5.
- **Solidità stima** (`confidence`): 100 x accordo x (0,7 x stabilità + 0,3 x dati). Dice quanto regge la stima, non quanto è probabile vincere.
  - accordo = 1 meno la differenza massima fra Poisson e Monte Carlo su 1/X/2
  - stabilità = quota di 10.000 scenari in cui il segno favorito resta lo stesso
  - dati = partite recenti della squadra con meno storico, su 30
- **Edge** = probabilità del modello meno probabilità Bet365 senza margine.
- **EV** = probabilità del modello x quota - 1.
- **Value_Score** = punti di Edge x solidità, solo con Edge ed EV positivi. Senza quote vere questi campi restano vuoti.

## Quanto è preciso

Coefficienti scelti sulle stagioni dal 2021/22 al 2023/24, poi verificati su 3.853 partite dal 2024/25 a dicembre 2026:

| Misura | Risultato |
|---|---|
| Pronostico principale centrato | 73,2% (previsto 72,1%) |
| Segno secco 1X2 | 52,3% |
| Over/Under 2.5 | 57,3% |
| GG/NG | 55,5% |

Su 160 partite di Serie A 2026/27 le quote Bet365 sono state più precise del modello (errore 0,930 contro 0,947). Puntare 1 euro su ogni EV positivo avrebbe reso -14%. Un EV alto indica più spesso un errore del modello che un'occasione.

L'effetto stagione (`ridge_season`) è stato aggiunto dopo aver visto che nella Serie A 2026/27 si segna molto di più: sulle stagioni di taratura è neutro.

La forma delle ultime 10 partite viene calcolata e mostrata, ma pesa 0 sui numeri: nelle prove a 0,10, 0,15 e 0,30 non migliorava il risultato. Si riattiva con `form_weight` in `calibro/engine.py`.

Per rifare la verifica sui tuoi dati: `python strumenti/backtest.py`.

## Sicurezza dei dati

- Archivio proprio in `data/giornata.db`. `football.db` non viene mai aperto.
- Copia automatica prima di ogni aggiornamento in `data/backup` (ultime 10).
- Si aggiunge o si aggiorna, non si cancella. Una risposta vuota o un errore lasciano tutto com'era.
- Nella scheda **Stato dati** trovi conteggi per stagione e registro degli aggiornamenti.

## Test

`python -m unittest discover test`: 40 prove, senza Internet.

## File

- `app_giornata.py` interfaccia
- `calibro/engine.py` motore
- `calibro/sources.py` lettura dei provider
- `calibro/updater.py` aggiornamento sicuro
- `calibro/database.py` archivio
- `calibro/service.py` scelta della giornata e pronostici
- `calibro/names.py` nomi delle squadre
- `calibro/report.py` pagina dei pronostici
- `pubblica.py` calcolo eseguito da GitHub
- `calibro/sito.py` pagina installabile
- `calibro/telegram.py` avvisi
- `calibro/archivio.py` registro dei pronostici e bilancio
- `strumenti/backtest.py` verifica sullo storico
