# Punti aperti e assunzioni da verificare

> Documento vivo per il dialogo. Ogni punto chiuso diventa un ADR in `decisioni/`.

## A. Assunzioni della richiesta che vanno messe alla prova

1. **"Fuoco realistico" e "videogioco" non coincidono.** Un poligono reale è in gran parte *noia controllata*: ci si mette in posizione, si respira, si spara, si va a controllare il bersaglio. Va deciso se il prodotto è un **simulatore** (obiettivo: fedeltà misurabile e trasferibile) o un **gioco con fisica credibile** (obiettivo: sensazione). Le due cose portano a tuning, UI e metriche di successo diverse.
2. **La balistica è il fattore meno visibile alle distanze tipiche di un poligono.** A 25–100 m dominano il tiratore e la dispersione meccanica (vedi `biblioteca/01` §5). Se tutti i bersagli sono vicini, investire in G7, spin drift e atmosfera serve al multiplayer futuro, non all'esperienza attuale.
3. **"Solo risorse gratuite" + "standard professionali"** si scontrano sull'arma in prima persona e sull'audio (vedi `biblioteca/06`). Il software gratuito basta; gli *asset* gratuiti di qualità AAA no.
4. **Mouse e tastiera sono un input poco "realistico".** Il mouse è più stabile di qualsiasi mano umana: tutta la sway va *aggiunta* artificialmente sopra un input perfetto. Funziona, ma produce una sensazione da "lottare contro il gioco". Alternative da considerare: gamepad, giroscopio del telefono, WebXR (dove la sway reale delle mani c'è già).
5. **"Riusabile per un multiplayer"** è un vincolo forte e costa subito: simulazione deterministica, separazione sim/render, RNG con seed. Ne vale la pena solo se il multiplayer è un obiettivo reale e non una possibilità remota.

## B. Domande per te (in ordine di impatto)

| # | Domanda | Perché conta | Mia proposta di default |
|---|---|---|---|
| 1 | Simulatore o gioco? (punto A1) | guida tutto il tuning | gioco con fisica *calibrata sui dati* e modalità analisi |
| 2 | Distanze dei bersagli? | stabilisce se la balistica è visibile | 25 / 50 / 100 / 200 / 300 m |
| 3 | Quali armi nella fase 1? | dati, asset, rinculo | carabina 5,56 + pistola 9 mm |
| 4 | Armi reali con nome o generiche? | IP/marchi | generiche, con prestazioni ispirate a quelle reali |
| 5 | Mire: metalliche, red dot, ottica? | l'ottica ingrandita è costosa da renderizzare bene (picture-in-picture) | metalliche + red dot; ottica in fase 2 |
| 6 | Posizioni di tiro? | moltiplicatore della sway | in piedi, in ginocchio, appoggiato al bancone |
| 7 | Bersagli? | gameplay e punteggio | carta ISSF/NRA con punteggio, piastre d'acciaio reattive (suono e oscillazione) |
| 8 | Piattaforme e input? | mobile = budget GPU molto più basso | desktop mouse+tastiera prima; gamepad dopo |
| 9 | Orizzonte multiplayer: competitivo PvP o cooperativo/poligono condiviso? | anti-cheat, server autoritativo, costi | poligono condiviso (co-op) come primo passo |
| 10 | Budget di prestazioni e device minimo? | qualità grafica | portatile con GPU integrata a 60 fps |
| 11 | Lingua dell'interfaccia e pubblico? | contenuti, rating | IT + EN |
| 12 | Raffica/automatico? | più complessità per rinculo e audio | solo semiautomatico in fase 1 |

## C. Rischi identificati
| Rischio | Prob. | Impatto | Mitigazione |
|---|---|---|---|
| Asset 3D/audio sotto lo standard dichiarato | alta | alto | art direction stilizzata; modellazione propria; budget eventuale in fase 2 |
| Parametri di sway/stress non supportati dai dati | alta | medio | dichiararli come tuning; modalità analisi; playtest |
| Dati balistici di fonte debole | media | basso a distanze brevi | dataset con livelli di affidabilità; test contro un solutore indipendente |
| Contenuti con armi: policy delle piattaforme/store | media | medio | contesto sportivo/poligono; nessuna violenza su persone |
| three.js richiede più infrastruttura di un engine | media | medio | sim separata; adottare librerie mature (Rapier, postprocessing) |
