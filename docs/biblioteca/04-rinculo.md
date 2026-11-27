# Rinculo e contraccolpo

> Stato: **v0.1**. Terminologia: in italiano *rinculo* e *contraccolpo* sono spesso sinonimi. Qui li distinguiamo:
> - **rinculo libero** = il fenomeno fisico (quantità di moto ed energia dell'arma);
> - **contraccolpo / rilevamento** = ciò che subisce il tiratore: spinta alla spalla, *muzzle rise* (sollevamento della volata), rotazione laterale e ritorno in mira.

## 1. Rinculo libero (fisica)

Conservazione della quantità di moto (metodo SAAMI):

```
m_arma · V_r = m_palla · V0 + m_carica · V_gas
V_gas ≈ f · V0      f = 1,75 fucile · f = 1,50 pistola (SAAMI)
E_r = ½ · m_arma · V_r²
```
Fonti: [Wikipedia, Free recoil](https://en.wikipedia.org/wiki/Free_recoil), [Oakland University, Free Recoil Energy](https://www.secs.oakland.edu/~latcha/FreeRecoilEnergy.htm). ⚠️ Il documento primario SAAMI "Gun Recoil – Technical" non è ancora stato letto direttamente.

### Calcolo di controllo (carabina 5,56)
Ipotesi: arma 3,4 kg, palla 4,0 g a 900 m/s, carica ~1,7 g.
```
p   = 0,004·900 + 0,0017·(1,75·900) = 3,60 + 2,68 = 6,28 N·s
V_r = 6,28 / 3,4 = 1,85 m/s
E_r = ½·3,4·1,85² ≈ 5,8 J
```
È coerente con l'ordine di grandezza di letteratura: Wikipedia riporta ~7,2 J per l'AKM in 7,62×39. **Va trasformato in test automatico** quando la libreria di fisica esisterà.

## 2. Dinamica temporale
- Biathlon (Koptyug & Ainegren, 2015): la forza di picco sale in ~10–15 ms e resta elevata per ~30–40 ms in totale ([British Library record](https://eld.bl.uk/catalog/100163626846_0x000001)).
- Fucile a canna liscia: l'evento dura nell'ordine dei 10 ms, con picchi di 1,6–2,2 kN.
- **Il proiettile lascia la canna in ~1 ms**: il rinculo che il giocatore *vede* avviene quasi tutto *dopo* l'uscita del colpo. Quindi il colpo corrente è influenzato solo da sway e grilletto, non dal proprio rinculo (salvo un piccolo *barrel time*). Il rinculo impatta il **colpo successivo**. È un punto fondamentale per la correttezza del fuoco a raffica.

## 3. Muzzle rise
Nasce dal momento torcente tra l'asse della canna (forza di rinculo) e il punto di reazione sulla spalla, che sta più in basso ([USPTO 10866052](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10866052)). Le armi con calcio in linea (AR) ne hanno meno di quelle con calcio piegato.

## 4. Modello proposto per il gioco
Il rinculo è un **sistema massa-molla-smorzatore** a 2–3 gradi di libertà (pitch, yaw, arretramento). Viene eccitato da un impulso derivato da §1 e da parametri dell'arma:

| Parametro | Origine |
|---|---|
| Impulso | calcolato (§1), non inventato |
| Braccio del momento (asse canna → spalla) | geometria dell'arma |
| Bias laterale | rotazione, mano forte; casuale con media ≠ 0 |
| Rigidezza e smorzamento della "presa" | dipendono dalla posizione e dall'abilità del tiratore |
| Ritorno in mira | la molla riporta *verso* il punto di mira, non *sul* punto: c'è un errore residuo |

Lo schema massa-molla è uno standard di settore anche nei giochi ([Unity forum, weapon recoil as spring](https://forum.unity.com/threads/weapon-recoil-as-spring.543542/)). Nel gioco però i parametri vengono di solito tarati "a sensazione". **Noi partiamo dall'impulso fisico e tariamo solo rigidezza e smorzamento**: è più difendibile e scala a nuove armi senza nuovo tuning.

**Separazione visivo/simulato:** la *camera* e il *modello dell'arma in prima persona* possono avere un rinculo visivo amplificato (game feel), ma la direzione della canna usata per la simulazione deve restare quella fisica. In multiplayer solo quest'ultima è autoritativa.
