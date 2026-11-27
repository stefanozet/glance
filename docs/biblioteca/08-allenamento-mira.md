# Scienza dell'allenamento della mira e della reattività

> Stato: **v0.1**. Area con **poca ricerca controllata**: va trattata come ipotesi da validare con i nostri dati.

## 1. Cosa dice l'evidenza
- **Affidabilità della misura:** KovaaK's è risultato affidabile come strumento di misura della mira in uno studio pilota su 10 giocatori esport, con variabilità tra sessioni. Aim Lab mostra un'affidabilità da buona a eccellente sugli *hits per second* in Gridshot ([Frontiers 2024, PMC10925653](https://pmc.ncbi.nlm.nih.gov/articles/PMC10925653)).
- **Apprendimento:** su oltre 7.000 giocatori e oltre 60.000 ripetizioni di Gridshot si osserva un apprendimento motorio misurabile nei mesi ([Frontiers in Human Neuroscience 2022](https://www.frontiersin.org/journals/human-neuroscience/articles/10.3389/fnhum.2022.979293/pdf)).
- **Focus attentivo:** un focus esterno non ha dato vantaggi rispetto a uno interno in Aim Lab ([PMC10368276](https://pmc.ncbi.nlm.nih.gov/articles/PMC10368276)).
- ⚠️ **Trasferimento ai giochi: nessuno studio controllato trovato.** Le guide commerciali lo danno per scontato *a parità di sensibilità e FOV* ([aiming.pro](https://aiming.pro/does-aim-training-work)), ma è un'ipotesi.

**Implicazione:** non promettere "migliorerai nei giochi". Promettere invece "misura, allena, confronta", con statistiche oneste.

## 2. Abilità da allenare (tassonomia)
| Abilità | Esercizio tipico | Metrica |
|---|---|---|
| **Flick** (scatto su bersaglio) | bersagli statici che compaiono a caso | tempo all'impatto, errore angolare |
| **Tracking** | bersaglio mobile da seguire | % di tempo sul bersaglio |
| **Target switching** | più bersagli da abbattere in sequenza | tempo per bersaglio |
| **Reazione** | bersaglio a scomparsa dopo un ritardo casuale | tempo di reazione (stimolo → primo input utile) |
| **Decisione (shoot/no-shoot)** | bersagli ostili misti a civili | errori di commissione e di omissione, tempo di decisione |
| **Controllo del rinculo** | raffica su un bersaglio fisso | dispersione del gruppo, deviazione dal centro |
| **Crosshair placement** | angoli e ostacoli da cui sbucano bersagli | distanza angolare del mirino dal punto di comparsa |

## 3. Modelli di riferimento
- **Legge di Fitts:** `MT = a + b·log₂(D/W + 1)`. Il tempo di movimento cresce con il logaritmo del rapporto tra distanza e dimensione del bersaglio ([Wikipedia](https://en.wikipedia.org/wiki/Fitts%27s_law)). Ci serve per (1) generare scenari di difficoltà controllata e (2) normalizzare le prestazioni: l'*indice di difficoltà* rende confrontabili esercizi diversi.
- **Tempo di reazione semplice** a stimoli visivi: tipicamente ~200–250 ms negli adulti ([Wikipedia, Mental chronometry](https://en.wikipedia.org/wiki/Mental_chronometry)). Valori stabilmente sotto ~100 ms indicano anticipazione o automazione: rilevante per l'anti-cheat (`05` §5).
- Decisione sotto pressione: la fatica mentale aumenta gli errori decisionali (32% → 48%) senza ridurre la precisione ([PMC5599781](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5599781/)). Questo sostiene l'idea che i bersagli civili allenino un'abilità *distinta* dalla mira.

## 4. Requisiti di misura (qualità "professionale")
- Timestamp degli input con `event.timeStamp` (alta risoluzione), non il tempo del frame.
- Va dichiarata la **latenza del sistema** (frame, display), che si somma al tempo di reazione misurato. Non è eliminabile dal browser: si mostra come "tempo di reazione misurato", non "tempo di reazione biologico".
- Scenari con **seed**: lo stesso seed produce la stessa sequenza, così i punteggi sono confrontabili tra sessioni e giocatori.
- Esportazione CSV/JSON delle sessioni.
