# Balistica esterna

> 📦 **Archivio / priorità bassa** (ADR-002): Glance simula i FPS, non la realtà. La balistica *da gioco* è in `07-meccaniche-fps.md` §3.


> Stato: **v0.1** · Affidabilità complessiva: media. Le formule sono standard, mentre i coefficienti numerici vanno verificati sulle fonti primarie (vedi `99-fonti.md`).

## 1. Modello raccomandato: punto materiale (3-DOF) con drag tabellato G7/G1

Il proiettile è trattato come un punto con massa *m*. Su di esso agiscono la gravità e una resistenza aerodinamica che dipende dal numero di Mach. È il modello usato dai solutori commerciali come Applied Ballistics e JBM. Rispetto al 6-DOF (rotazione completa del corpo) costa molto meno e, per distanze fino a ~1000 m, l'errore resta trascurabile.

### Equazioni del moto

Stato: posizione **p**, velocità **v**. Il vento **w** è nel sistema mondo.

```
v_rel = v - w
M     = |v_rel| / c(T)                 # numero di Mach, c = velocità del suono
Cd    = Cd_ref(M)                      # tabella G7 (o G1), interpolazione lineare
a_drag = -(ρ / ρ0) * Cd_ref(M) * |v_rel| * v_rel * K / BC
a      = a_drag + g
```

La costante `K` lega BC (in lb/in²) e unità SI. Il valore corretto va ricavato da Sierra/AB e fissato in un test di regressione: non va inventato. Con l'integratore **RK4 a passo fisso** (es. 1 ms) l'errore è trascurabile a queste distanze. In alternativa, RK45 adattivo per la precomputazione.

### Perché G7 e non G1
- G1 = proiettile a base piatta, ogiva da 2 calibri. G7 = boat-tail, ogiva da 7 calibri.
- I proiettili militari e match moderni sono boat-tail, quindi G7 dà un BC quasi costante con la velocità. Con G1 il BC "varia" e va spezzato per fasce di velocità.
- Le due curve divergono soprattutto nel **transonico**, dove G7 ha più drag ([Applied Ballistics, Practical Ballistics](https://appliedballisticsllc.com/wp-content/uploads/2021/06/ABDOC118_PracticalBallistics-2021-Copyright.pdf)).
- Le tabelle G1/G7 derivano dai dati BRL/McDrag e dalle tabelle Olin Mathieson ([ballistics-engine data README](https://docs.rs/crate/ballistics-engine/0.32.0/source/data/README.md)). ⚠️ Prima di includerle nel repo va verificata la loro licenza/provenienza: i dati governativi USA sono in genere di pubblico dominio, ma la trascrizione specifica di terzi potrebbe non esserlo.

## 2. Atmosfera
- Densità dell'aria da temperatura, pressione e umidità (ICAO standard: 15 °C, 1013,25 hPa, ρ0 = 1,225 kg/m³).
- Velocità del suono: c ≈ 331,3·√(1 + T/273,15) m/s.
- Per il poligono la prima fase usa un'**atmosfera fissa per sessione**, con parametri esposti in modalità debug.

## 3. Vento
- Modello di fase 1: un vettore vento costante più raffiche come rumore 1D a bassa frequenza (Perlin/OpenSimplex). Il vento entra **solo** tramite `v_rel`: niente formule di deriva separate.
- Fase 2: un vento che varia lungo la traiettoria (segmenti), con bandierine visibili come indizio per il giocatore.

## 4. Effetti di secondo ordine
| Effetto | Ordine di grandezza a 100–300 m | Fase |
|---|---|---|
| Spin drift (derivazione giroscopica) | pochi mm a 100 m, ~cm a 300 m | 2 |
| Coriolis / Eötvös | trascurabile sotto i 500 m | no |
| Salto aerodinamico (vento trasversale → spostamento verticale) | piccolo | 2 |
| Dispersione meccanica arma + munizione | **dominante** a queste distanze (1,5–5 MOA, vedi `02-armi-munizioni.md`) | 1 |

**Spin drift, formula empirica di Litz**: `drift[in] = 1.25·(Sg + 1.2)·TOF^1.83`. Il segno dipende dal verso della rigatura (destrorsa → destra). ⚠️ Le implementazioni open source non concordano: una libreria riduce il coefficiente a 0,075 perché "sovrastima a TOF brevi" ([ballistics-engine spin_drift.rs](https://docs.rs/ballistics-engine/0.33.0/src/ballistics_engine/spin_drift.rs.html)). Prima di usarla serve la fonte primaria (Litz, *Applied Ballistics for Long Range Shooting*).

**Stabilità giroscopica, formula di Miller**: `Sg = 30m / (t²·d³·L·(1+L²)) · (V/2800)^(1/3) · correzioni atmosferiche` ([Wikipedia, Miller twist rule](https://en.wikipedia.org/wiki/Miller_twist_rule)). Sg < 1,3 è instabile, Sg ≥ 1,5 è adeguato. Serve come input per lo spin drift, non come gameplay.

## 5. Implicazioni di design (punto critico)
A **25–100 m**, con azzeramento corretto, caduta e vento producono deviazioni di pochi centimetri. La dispersione dell'arma e, soprattutto, **il tiratore** dominano l'errore. Ne segue che:
- la balistica deve essere *corretta* (ci serve per il multiplayer e per le distanze lunghe), ma non è lì che il giocatore *sente* il realismo;
- il budget di realismo percepito va speso nei fattori umani (`03-tiratore-fattori-umani.md`) e nel rinculo (`04-rinculo.md`).

Se il poligono avrà bersagli a 300 m e oltre, la balistica diventa visibile. Questa è una delle domande aperte.

## 6. Validazione (requisito professionale)
- Test di regressione contro tabelle di riferimento: caduta e velocità residua a 100/200/300 m per ogni munizione, con tolleranza dichiarata.
- Le tabelle di riferimento vanno generate con un solutore indipendente (es. JBM Ballistics online) e salvate in `data/` con data e parametri.
- Test di proprietà: energia monotona decrescente, simmetria con vento nullo, convergenza RK4 al dimezzare del passo.
