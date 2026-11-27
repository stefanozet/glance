# Punti aperti e assunzioni da verificare

> Documento vivo per il dialogo. Ogni punto chiuso diventa un ADR in `decisioni/`.

## Chiusi (giro 1, vedi ADR-002)
- ✅ Scopo: aim trainer che simula le convenzioni dei FPS moderni, non la realtà.
- ✅ Balistica realistica fuori scopo. Resta una balistica *da gioco*: velocità finita e caduta.
- ✅ Stile grafico pulito.
- ✅ Armi: pistola, carabina, fucile, ispirate a modelli reali.
- ✅ Bersagli: fissi, a scomparsa, in movimento, civili da non colpire.
- ✅ Multiplayer: poligono condiviso, budget zero, nessun anti-cheat dedicato.

## Chiusi (giro 2)
- ✅ **P1 · Balistica da gioco:** solo proiettili con velocità finita e gravità (opzione B), niente hitscan. Pubblico di riferimento: giocatori di BF/CoD. Motivazione: a media distanza conta l'anticipo (≈63 cm a 100 m su un bersaglio a 5 m/s con proiettile a 800 m/s), non la caduta.
- ✅ **P2 · Profili di gioco: ELIMINATI in fase 1** (rivisto dopo l'emendamento 1 all'ADR-002). È l'arma a definire il comportamento. Sensibilità, FOV e moltiplicatore ADS restano impostazioni dell'utente, replicate esattamente. *Aperto:* l'utente conosce i cm/360 o solo il valore del gioco? → confluisce in D4 (convertitore).
- ✅ **P3 · Valore e misura: "il punteggio è la misura".** Pedane fisse con sequenze da seed uguali per tutti; punteggio che premia la difficoltà reale del colpo (distanza, velocità angolare, dimensione, testa, tempo di aggancio) con penalità per i civili; statistiche per componente (anticipo, aggancio, testa) come feedback di gioco; comunicazione onesta ("diventa un tiratore migliore").

## Obiezioni al giro 1 (da discutere)
1. ~~**"Trascuriamo la balistica" è in parte incompatibile con "simuliamo Battlefield e CoD".** Entrambi usano proiettili con velocità finita e caduta: CoD dal 2018, Battlefield da sempre (`biblioteca/07` §3). Proposta: una balistica semplice (velocità più gravità, nessun drag), con `hitscan` attivabile per profilo.~~ → chiuso (P1)
2. ~~**"Simulare BF e CoD" non è un unico obiettivo.** I due giochi hanno sensibilità, FOV, TTK e logiche di rinculo diverse, e diverse tra un capitolo e l'altro. Il trasferimento dipende soprattutto dal far coincidere **sensibilità (cm/360), FOV e moltiplicatore ADS** con il gioco dell'utente. Il "realismo da gioco" del rinculo conta meno.~~ → chiuso (P2)
3. ~~**Il valore del prodotto non è dimostrato.** Non esistono studi controllati sul trasferimento degli aim trainer ai giochi (`biblioteca/08` §1).~~ → chiuso (P3)
4. **Il mercato è occupato** da Aim Lab e KovaaK's, gratuiti o quasi e maturi. Senza un *perché noi* il progetto rischia di essere un clone. Differenzianti possibili: nessuna installazione (browser), **latenza di rete simulata** (`07` §6), **shoot/no-shoot** con civili, poligono condiviso con amici.
5. **"Nomi di modelli esistenti":** il precedente favorevole (Humvee v. Activision) è statunitense e riguarda un grande editore (`biblioteca/09`). Proposta: designazioni militari come M4A1 e M17, nessun marchio commerciale come Glock o Colt.

## Domande aperte (giro 2)
| # | Domanda | Perché conta | Mia proposta di default |
|---|---|---|---|
| 1 | "Fucile" significa fucile d'assalto o fucile di precisione? | cambia ottica, rinculo e tipo di esercizi | **fucile di precisione bolt-action** con ottica: completa la gamma (corto/medio/lungo raggio) |
| 2 | "Reattività al fuoco" significa reazione alla comparsa del bersaglio, o reazione a *essere colpiti* (soppressione, flinch dello schermo)? | la seconda richiede un nemico che spara | entrambe; la prima in fase 1 |
| 3 | Quale differenziante prioritario rispetto ad Aim Lab/KovaaK's? (obiezione 4) | guida la roadmap | browser + latenza simulata + shoot/no-shoot |
| 4 | Ci sono giochi di destinazione prioritari per il convertitore di sensibilità? | i valori di yaw di CoD/BF vanno misurati empiricamente | serie CoD moderna, BF6, CS2, Valorant |
| 5 | Mire: metalliche, red dot, ottica variabile? | l'ottica ingrandita è costosa da renderizzare bene | red dot e metalliche; ottica 4–8× sul fucile di precisione |
| 6 | Il giocatore si muove nella zona di tiro (strafe, accovacciarsi) o resta fermo? | il movimento cambia spread e allenamento | movimento libero nella zona di tiro |
| 7 | Piattaforme: solo desktop mouse+tastiera? E il gamepad (CoD e BF si giocano molto con il pad, e lì c'è l'aim assist)? | simulare l'aim assist del pad è un problema diverso | desktop mouse+tastiera in fase 1, gamepad in fase 2 |
| 8 | Account e statistiche persistenti? | "budget zero" esclude un database a pagamento | salvataggio locale più esportazione; cloud in seguito |
| 9 | Lingua: IT + EN? | | IT + EN |

## Rischi aggiornati
| Rischio | Prob. | Impatto | Mitigazione |
|---|---|---|---|
| Trasferimento ai giochi non reale o non percepito | media | **alto** | conversione esatta di sensibilità e FOV; statistiche oneste; nessuna promessa |
| Prodotto percepito come clone di Aim Lab/KovaaK's | alta | alto | differenzianti espliciti (obiezione 4) |
| Quota gratuita di Cloudflare insufficiente per il poligono condiviso | media | medio | tick-rate basso; misurare prima; Durable Objects in hibernation |
| Cheating nel poligono condiviso | alta | basso (senza classifiche globali) | `biblioteca/05` §5 |
| Contestazioni IP su nomi di armi o riferimenti ai giochi | bassa | alto | `biblioteca/09` §2–3 |
| Latenza del browser che falsa i tempi di reazione | alta | medio | misurarla e dichiararla (`08` §4) |
