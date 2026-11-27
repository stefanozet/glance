# ADR-002: scopo del prodotto

- **Stato:** ACCETTATO (2026-11-27), con i punti aperti indicati in fondo
- **Sostituisce:** l'obiettivo "simulazione realistica" della prima versione

## Decisione
Glance è uno **strumento di allenamento della mira e della reattività per giocatori di FPS**. Non simula la realtà: simula **le convenzioni dei FPS moderni** (stile Battlefield e Call of Duty), con regole configurabili, così che le abilità allenate si trasferiscano a quei giochi.

## Decisioni collegate
| # | Decisione | Conseguenza |
|---|---|---|
| D1 | Balistica realistica fuori scopo | `biblioteca/01` diventa riferimento di archivio. **Resta però la balistica "da gioco"**: i FPS citati usano proiettili con velocità finita e caduta (vedi `biblioteca/07` §3) |
| D2 | Stile grafico pulito, non fotorealistico | si chiude il rischio sugli asset 3D; restano critici audio e feedback |
| D3 | Armi: pistola, carabina, fucile, con nomi e caratteristiche ispirati a modelli reali | rischio IP da gestire (`biblioteca/09`) |
| D4 | Bersagli: fissi, a scomparsa (da terra o da dietro ostacoli), in movimento, **civili da non colpire** | introduce l'allenamento decisionale (shoot/no-shoot) |
| D5 | Multiplayer: poligono condiviso, budget zero, nessun anti-cheat dedicato | hosting gratuito e design che renda l'imbroglio poco conveniente (`biblioteca/05` §5) |

## Cosa cambia nella biblioteca
- **Si abbassa di priorità:** balistica esterna (01), fattori fisiologici (03). Restano come riferimento per eventuali modalità "milsim".
- **Si alza di priorità:** meccaniche dei FPS (07), scienza dell'allenamento della mira (08), proprietà intellettuale (09).
- Il rinculo (04) resta, ma il modello di riferimento diventa quello *da gioco*: pattern, kick visivo, recupero. Il modello fisico resta come base per derivare i parametri.

## Rischio principale (non eliminabile, solo misurabile)
**Non esiste evidenza controllata che gli aim trainer migliorino le prestazioni nei giochi.** È dimostrato che misurano la mira in modo affidabile e che si migliora *dentro* l'allenatore. Il trasferimento è un'ipotesi (vedi `biblioteca/08` §1). Mitigazione: rendere il trasferimento *plausibile* (sensibilità, FOV e regole identiche al gioco di destinazione) e misurabile (statistiche esportabili).
