# Meccaniche dei FPS moderni: cosa simulare

> Stato: **v0.1**. Le fonti sono soprattutto community e giornalismo di settore: gli sviluppatori pubblicano raramente le specifiche. ⚠️ indica dati non ufficiali.

## 1. Il principio
Simulare un FPS significa riprodurre le **regole** che il giocatore ha interiorizzato, non la fisica. Tutte le regole sotto sono **parametri di un "profilo di gioco"**, non costanti. Un profilo descrive un *archetipo* (es. "arcade veloce", "tattico pesante"), non un gioco con nome (vedi `09` §3).

## 2. Mira e telecamera (la parte più importante per il trasferimento)
| Parametro | Cosa fa | Note |
|---|---|---|
| **cm/360** | distanza fisica del mouse per un giro completo | `cm/360 = 360 · 2,54 / (DPI · sens · yaw)` ([csdb.gg](https://csdb.gg/sensitivity-converter/), [west-games](https://west-games.com/cm-per-360-calculator/)) |
| **yaw** del gioco | gradi per unità di input | CS2 0,022 · Valorant 0,07 · Overwatch 2 0,0066 · Fortnite 0,00556. ⚠️ **CoD e BF non trovati**: da ricavare con una misura empirica |
| **FOV** | orizzontale o verticale, scaling Hor+ | il FOV cambia la velocità *percepita* anche a cm/360 uguale |
| **ADS** (mira con mirino) | zoom e moltiplicatore di sensibilità | metodi di conversione: per distanza sul monitor (0%, 75%, 100%…) oppure per cm/360. Va esposto all'utente |
| Accelerazione / smoothing | input grezzo | **sempre disattivati** (`pointer lock` con `unadjustedMovement: true` dove supportato) |

**Requisito chiave:** il giocatore inserisce sensibilità, DPI e FOV del suo gioco, e Glance riproduce *esattamente* la stessa rotazione. Senza questo, il trasferimento è nullo o negativo.

## 3. Proiettili
- **CoD moderno:** proiettili simulati con velocità finita da *Black Ops 4* in poi. "Hitscan" in gergo indica armi tanto veloci da sembrarlo ([Charlie Intel](https://charlieintel.com/call-of-duty-warzone/warzone-hitscan-124158), [GamesRadar](https://www.gamesradar.com/heres-why-call-of-duty-modern-warfares-weapons-may-feel-a-little-different-than-youre-used-to)).
- **Battlefield:** proiettili con caduta storica. BF6 è percepito come più "piatto" dei precedenti ⚠️ (forum EA).
- **Modello per Glance (deciso, P1):** proiettile con velocità alla bocca per arma e gravità `g_eff` per profilo; drag lineare opzionale per arma. **Niente hitscan**: il pubblico è BF/CoD.
- **Impatto sull'allenamento:** a distanze medio-lunghe il *leading* (anticipo) su bersagli mobili è un'abilità reale nei giochi, e la allena solo un modello a proiettile.

## 4. Rinculo, dispersione e precisione
| Meccanica | Descrizione | Esempi (⚠️ community) |
|---|---|---|
| **Pattern di rinculo** fisso | la sequenza di spostamenti è sempre uguale, quindi imparabile | stile CS |
| Pattern **più rumore** | pattern base più casualità | CoD: test della community non trovano un pattern unico ripetibile ([fonte](https://www.oneesports.gg/call-of-duty/slay-ride-resurgence-warzone/?nes_article=116)) |
| **Bloom / spread** | cono di dispersione che cresce con il fuoco continuo | Valorant, BF ([PCGamesN](https://www.pcgamesn.com/valorant/spray-patterns-recoil-control), [forum EA](https://forums.ea.com/discussions/battlefield-6-general-discussion-en/weapon-bloom-spread-is-fine-/12764558/replies/12764712)) |
| First-shot accuracy | il primo colpo è (quasi) perfetto | comune |
| Recupero (*recoil reset*) | ritorno verso il punto di mira tra un colpo e l'altro | comune |
| Imprecisione in movimento | spread aggiuntivo in base a velocità e stato (salto, corsa) | comune |
| Kick visivo | movimento della telecamera/arma solo estetico, separato dal punto d'impatto | dibattuto: la leggibilità prima di tutto |

Il modello massa-molla di `04-rinculo.md` resta valido. I suoi parametri diventano "pattern più rumore più molla di recupero", configurabili per arma e profilo.

## 5. Danno e letalità
- **TTK** (time to kill) e **colpi per uccidere**, con moltiplicatori per zona (testa, busto, arti) e calo del danno con la distanza.
- In un aim trainer i bersagli hanno "punti vita" come nel gioco: questo allena la *persistenza sul bersaglio*, non il singolo colpo.

## 6. Condizioni di rete (differenziante)
Nei giochi online il giocatore vede il nemico con ~50–150 ms di ritardo (interpolazione più latenza, vedi `05` §1). Un trainer *locale* allena su un mondo senza latenza. Proposta: un'opzione **"latenza simulata"** che ritarda la comparsa e il movimento dei bersagli e introduce il *peeker's advantage*. È un tratto che gli aim trainer locali in genere non hanno: ⚠️ da verificare sui concorrenti.

## 7. Comportamento dei bersagli (simulare i giocatori)
- Pattern di movimento umani: strafe A-D con cambi di direzione irregolari, accovacciamento, *peek* da dietro un ostacolo, salti.
- Le hitbox seguono una silhouette umana stilizzata, con la testa separata.
