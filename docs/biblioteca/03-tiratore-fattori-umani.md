# Il tiratore: fattori umani ed effetti fisiologici

> 📦 **Priorità bassa** (ADR-002): utile per un eventuale profilo "milsim" e per la sezione shoot/no-shoot (§4). I FPS di riferimento usano poca sway, al massimo sull'ottica dei fucili di precisione con il trattenere il respiro.


> Stato: **v0.1**. È l'area **più delicata**: la letteratura è scarsa, spesso con campioni piccoli e risultati contrastanti. Ogni parametro di gioco qui derivato è una *calibrazione di design ispirata ai dati*, non una misura.

## 1. Oscillazione della mira (sway / "wobble area")

### Cosa dice la ricerca
- La stabilità dell'arma conta più dell'oscillazione del corpo. In una rassegna sui tiratori d'élite l'oscillazione posturale non mostrava effetti sul punteggio, mentre la stabilità *orizzontale* dell'arma, l'accuratezza della mira e il tempo di mira sì ([PLOS ONE 2021](https://journals.plos.org/plosone/article%3Fid=10.1371/journal.pone.0247353)).
- I biatleti compensano l'oscillazione del corpo ruotando l'arma ([JYX, Univ. Jyväskylä](https://jyx.jyu.fi/bitstreams/31dfc814-afe0-412d-bb1d-e9ea801a48bd/download)).
- I tiratori esperti controllano meglio la postura nei secondi che precedono il colpo ([PubMed 8850636](https://pubmed.ncbi.nlm.nih.gov/8850636/)).
- Soglia citata: per un "10" in carabina ad aria il movimento angolare al momento dello sparo deve stare sotto 0,016° ([CPA Konstanz](https://ojs.ub.uni-konstanz.de/cpa/article/view/3847/3565)).

### Modello proposto (a strati, sommati in angoli yaw/pitch)
| Strato | Forma | Parametri principali |
|---|---|---|
| Deriva posturale lenta | rumore colorato (Ornstein-Uhlenbeck) 0,1–1 Hz | ampiezza ∝ posizione (in piedi > in ginocchio > a terra > appoggiato) |
| Respirazione | sinusoide prevalentemente **verticale**, 12–20 cicli/min | ampiezza ridotta durante la pausa respiratoria naturale |
| Battito cardiaco | impulso breve a frequenza HR | ampiezza piccola, cresce con lo sforzo (vedi §3) |
| Tremore | rumore 8–12 Hz, piccolissimo | cresce con fatica e tempo di tenuta |
| Affaticamento della tenuta | ampiezza globale che **cresce dopo ~6–8 s** di mira | recupero quando si abbassa l'arma |

Riferimento di game design: Arma 3 separa la sway in *respirazione* e *presa*. Trattenere il respiro sopprime temporaneamente la componente verticale e, al rilascio, si paga un picco ([Arma 3 OPREP Weapon Sway & Fatigue](https://dev.arma3.com/post/oprep-weapon-sway-fatigue)). È un buon compromesso tra realismo e leggibilità per il giocatore.

## 2. Respirazione
I coach raccomandano di sparare nella **pausa respiratoria naturale**, tra espirazione e inspirazione, e di non trattenere un respiro profondo, che crea tensione ([AccurateShooter](https://bulletin.accurateshooter.com/?p=58986)). Meccanica di gioco: il tasto "trattieni" porta l'ampiezza respiratoria a ~0 per qualche secondo; oltre, tremore e sway crescono rapidamente.

## 3. Battito cardiaco
**Evidenza contrastante. Non presentarla come fatto.**
- Una nota tecnica dell'esercito USA su 8 tiratori esperti conclude che il battito è un *non-fattore* ([DTIC AD1008572](https://apps.dtic.mil/sti/pdfs/AD1008572.pdf)).
- Uno studio sui biatleti (Gallicchio et al., 2019) indica che conviene evitare di sparare sul picco dell'onda di pressione e che lo sforzo fisico amplifica l'effetto destabilizzante; gli élite sparano a inizio o fine dell'intervallo R-R ([Bangor University PDF](https://research.bangor.ac.uk/portal/files/34696873/2019_EJSS_Gallicchio_et_al_biathlon_shooting_phase_of_cardiac_cycle.pdf)).
- Sintesi: l'effetto è trascurabile a riposo e rilevante dopo sforzo. Nel poligono di fase 1 (statico) l'impatto è minimo; nel multiplayer (corsa → tiro) diventa importante.

## 4. Stress e frequenza cardiaca
⚠️ **Mito da evitare:** la "soglia dei 145 bpm" oltre la quale crollerebbero le abilità motorie fini *non* ha trovato riscontro in letteratura primaria nella nostra ricerca.
- Cadetti di polizia: l'HR elevata da sola non ha ridotto in modo significativo la precisione a corta distanza ([PMC8136568](https://pmc.ncbi.nlm.nih.gov/articles/PMC8136568)).
- Fatica mentale nei soldati: gli errori di *decisione* (sparare/non sparare) sono saliti dal 32% al 48%, ma la precisione del colpo non è calata ([PMC5599781](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5599781/)).
- **Implicazione:** lo stress colpisce più il giudizio e la velocità che la precisione pura. In un poligono di precisione l'effetto è minore; in scenari con bersagli amico/nemico conta.

## 5. Anticipazione del rinculo (flinch) e scatto del grilletto
- È la causa principale di scarsa precisione nei principianti: forte correlazione con il punteggio in studi dell'esercito USA del 1953–54 su M1 ([DTIC AD0477645](https://apps.dtic.mil/sti/pdfs/AD0477645.pdf)).
- È innescata da rumore e rinculo attesi e si attenua con l'abitudine.
- **Modello proposto:** un movimento della mira nei ~50–150 ms *prima* dello sparo, verso il basso e di lato (lato forte), con ampiezza ∝ (rinculo dell'arma) × (variabile "nervosismo"). ⚠️ In un videogioco questo non va mai forzato sull'input del giocatore senza feedback: il giocatore deve capire *perché* ha mancato (vedi §7).

## 6. Rumore e onda di pressione (effetti sul tiratore)
- Le armi da fuoco producono picchi di ~140–175 dB SPL. Canne corte e freni di bocca aumentano l'esposizione del tiratore. Un AR-15 resta sopra 140 dB all'orecchio anche con il silenziatore, nella maggior parte delle configurazioni ([PubMed 26821935](https://pubmed.ncbi.nlm.nih.gov/26821935/), [PMC5634813](https://pmc.ncbi.nlm.nih.gov/articles/PMC5634813)).
- Il limite raccomandato per l'orecchio adulto non protetto è 140 dB peak (OSHA, NIOSH, MIL-STD-1474E) ([PMC4896309](https://pmc.ncbi.nlm.nih.gov/articles/PMC4896309)).
- **Implicazioni per il gioco:**
  - effetto "cuffie" (protezione auricolare) di default al poligono, realistico e utile;
  - senza protezione: acufene simulato (fischio e attenuazione) dopo colpi ravvicinati, eventualmente in fase 2;
  - **sicurezza dell'utente reale:** l'audio di gioco va normalizzato e limitato (limiter sul master). Non bisogna riprodurre il livello reale.

## 7. Principio di design trasversale
Realismo e *leggibilità* sono in tensione. Un errore realistico ma invisibile frustra il giocatore. Per ogni fonte di errore serve un **segnale osservabile**: reticolo che oscilla, respiro udibile, battito nell'HUD diegetico (opzionale), replay del colpo. Proposta: una **modalità analisi** che, dopo ogni colpo, mostri la scomposizione dell'errore (sway / grilletto / meccanico / balistica). È anche uno strumento di tuning per noi.
