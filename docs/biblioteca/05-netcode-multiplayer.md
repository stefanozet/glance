# Netcode: cosa serve sapere *già adesso* per il multiplayer

> Stato: **v0.1**. Il poligono è single-player, ma alcune scelte di oggi rendono il multiplayer facile o impossibile domani.

## 1. Modello di riferimento: Source Engine (Valve)
- **Server autoritativo**, client con *prediction* del proprio movimento e *interpolation* delle entità altrui.
- Interpolazione di default di **100 ms**, così che anche perdendo uno snapshot ce ne siano sempre due validi tra cui interpolare. Gli snapshot arrivano a ~20/s ([Valve, Source Multiplayer Networking](https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking), [Interpolation](https://developer.valvesoftware.com/wiki/Interpolation)).
- **Lag compensation:** il server "riavvolge" le entità alla posizione che il client vedeva quando ha sparato, tenendo conto della sua latenza e della sua interpolazione ([Valve wiki](https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking); [s&box, lag compensation](https://sbox.game/news/november2021/lag-compensation)).

## 2. Proiettili balistici e lag compensation
La lag compensation classica è pensata per *hitscan* (raggio istantaneo). Con proiettili a tempo di volo reale (a 300 m il 5,56 impiega ~0,35 s, stima da verificare) servono scelte esplicite:
- **Opzione A:** il server simula il proiettile nel *proprio* tempo; il client mostra un tracciante predetto. È semplice e onesto, ma a latenze alte "mi ha colpito dietro il muro" peggiora.
- **Opzione B:** il server riavvolge il mondo all'istante dello sparo e fa avanzare il proiettile, controllando a ogni passo le hitbox nella posizione storica *corrispondente*. È più giusto per chi spara, ma più costoso e complesso.
- Decisione rinviata al multiplayer, ma **vincolo per oggi:** la simulazione balistica deve essere *deterministica, a passo fisso, pura* (stato in → stato out) e **condivisa tra client e server** (stesso codice TypeScript).

## 3. Vincoli architetturali che applichiamo dalla fase 1
1. **Simulazione separata dal rendering.** Il core (`packages/sim`) non importa three.js e gira anche in Node.
2. **Passo fisso** (es. 60 Hz per il gameplay, sub-step balistici da 1 ms), con il rendering interpolato ([Gaffer On Games, Fix Your Timestep](https://gafferongames.com/post/fix_your_timestep/)).
3. **Input come comandi** (`{tick, aimYaw, aimPitch, trigger, breath…}`), non letture dirette del mouse dentro la logica.
4. **RNG con seed e per sistema** (sway, dispersione…), mai `Math.random()` nel core. Questo dà replay, test riproducibili e sincronizzazione.
5. **Fisica:** Rapier offre build WASM con *determinismo cross-platform garantito* (`@dimforge/rapier3d-deterministic`, meno ottimizzata) ([Rapier, determinism](https://rapier.rs/docs/user_guides/javascript/determinism)). Il proiettile però **non** passa da Rapier come rigid body: è integrato dal nostro solutore, e Rapier serve solo per i raycast/shapecast di collisione.

## 4. Framework server candidati
| | Pro | Contro |
|---|---|---|
| **Colyseus** (0.18+) | TypeScript nativo, stesso linguaggio del client; prediction e lag compensation integrate; demo FPS "ColyStrike" | WebTransport ancora *sperimentale* e solo per l'SDK JS ([Colyseus docs](https://docs.colyseus.io/netcode/lag-compensation), [blog 0.18](https://colyseus.io/blog/colyseus-018-is-here/)) |
| **Nakama** | backend completo (account, matchmaking, leaderboard) | runtime autoritativo in Go/Lua/TS; netcode FPS da costruire a mano |
| **Custom** (Node/uWebSockets o Rust) | controllo totale | costo alto, da valutare solo con requisiti competitivi |

Trasporto: WebSocket (TCP, head-of-line blocking) oggi; **WebTransport** (QUIC, datagrammi non affidabili) è la direzione giusta per un FPS. Il supporto browser va verificato al momento della fase multiplayer.

⚠️ Le affermazioni su Colyseus vengono in buona parte dalla documentazione del vendor: vanno verificate con un prototipo.

## 5. Budget zero e assenza di anti-cheat (decisione ADR-002, D5)

### Hosting gratuito
- **Cloudflare Workers + Durable Objects** sono disponibili nel piano *Workers Free* da aprile 2025, con 100.000 richieste/giorno e 13.000 GB-s/giorno. Superata una soglia, le operazioni falliscono fino al reset delle 00:00 UTC. I Durable Object inattivi in hibernation non consumano durata ([changelog Cloudflare](https://developers.cloudflare.com/changelog/2025-04-07-durable-objects-free-tier/), [pricing](https://developers.cloudflare.com/durable-objects/platform/pricing)).
- Corrisponde bene al "poligono condiviso": **un Durable Object per stanza**, WebSocket, TypeScript. Il core `packages/sim` gira lì senza modifiche, e questo conferma la scelta di tenerlo puro.
- ⚠️ Va verificato come i *messaggi* WebSocket vengono conteggiati rispetto alla quota di richieste. Determina quanti giocatori e quale tick-rate restano gratis.
- Conseguenza: **Colyseus non gira su Durable Objects** (richiede un processo Node). Diventa l'alternativa se in futuro ci sarà un budget per un VPS.
- Ripiego a costo zero: P2P WebRTC (serve comunque un signaling, e un TURN per alcune reti). Lo sconsiglio come prima scelta: complesso e senza un'autorità.

### Senza anti-cheat: rendere l'imbroglio inutile, non impossibile
Un aimbot lato client nel browser è banale da scrivere: **va dato per scontato**. Strategie:
1. **Niente classifiche globali competitive** nella fase condivisa. Le classifiche sono tra amici o per stanza, dove l'imbroglio interessa a pochi.
2. **Validazione per re-simulazione:** lo scenario ha un seed e la simulazione è deterministica, quindi il server può rigiocare il log degli input e verificare che il punteggio dichiarato sia *coerente*. Questo blocca la falsificazione del punteggio, non l'aimbot (che produce input validi).
3. **Controlli di plausibilità:** tempi di reazione stabilmente sotto ~100 ms, velocità angolari o accelerazioni del mirino non umane, assenza di micro-correzioni. Sono euristiche con falsi positivi, quindi segnalano e non bannano.
4. **Server autoritativo sul gameplay condiviso** (posizione dei bersagli, hit registration), anche se la stanza è amichevole.
