# ADR-001: stack tecnologico

- **Stato:** PROPOSTO (in attesa di conferma) · aggiornato dopo ADR-002
- **Data:** 2026-11-27

## Contesto
Requisiti: accesso dal web, solo risorse gratuite, qualità professionale, simulazione di tiro realistica, riuso verso un multiplayer.

## Opzioni valutate

| Criterio | three.js | Babylon.js | PlayCanvas | Godot 4 (export web) | Unity (WebGL) |
|---|---|---|---|---|---|
| Natura | libreria di rendering | engine completo | engine + editor cloud | engine completo | engine completo |
| Licenza / costo | MIT | Apache 2.0 | MIT (runtime); editor freemium | MIT | proprietaria, con soglie di ricavo |
| Peso runtime | ~170 kB core | ~1,4 MB | ~300 kB | diversi MB (WASM) | molti MB |
| WebGPU | `WebGPURenderer` raccomandato da r171, con fallback WebGL2 | sì | sì | limitato | sì |
| Ecosistema | il più grande (~5 M download/settimana) | buono, forum attivo | piccolo | grande, ma non web-first | grande, non web-first |
| Codice condiviso client/server in TS | ✅ naturale | ✅ | ✅ | ❌ (GDScript/C#) | ❌ (C#) |
| Precedente FPS web | molti indie | Shell Shockers (200 M+ giocatori, dato dichiarato) | alcuni | pochi | alcuni |

Fonti: [Utsubo 2026](https://www.utsubo.com/blog/threejs-vs-babylonjs-vs-playcanvas-comparison), [Utsubo, novità three.js 2026](https://www.utsubo.com/blog/threejs-2026-what-changed), [web.dev, WebGPU](https://web.dev/blog/webgpu-supported-major-browsers), [LogRocket](https://blog.logrocket.com/three-js-vs-babylon-js/), [VIVERSE, panoramica](https://docs.viverse.com/optimization/overview-of-3d-web-rendering-engines). ⚠️ Benchmark indipendenti e comparabili tra engine *non esistono*: i confronti di prestazioni sono indicativi.

## Decisione proposta
**TypeScript end-to-end, monorepo:**
- `packages/sim`: core di simulazione puro (balistica, sway, rinculo, RNG con seed). Zero dipendenze dal rendering, gira in browser e Node. **È il pezzo che sopravvive al passaggio al multiplayer.**
- `packages/client`: three.js (`WebGPURenderer` con fallback WebGL2), Rapier (WASM) per collisioni e raycast, Web Audio API.
- Tooling: Vite, Vitest (unit e test numerici di balistica), Playwright (smoke test E2E e screenshot di regressione; Chromium già disponibile), ESLint con regola `no-console`.
- Hosting fase 1: **GitHub Pages** o Cloudflare Pages, gratuiti e statici.
- Multiplayer (futuro, budget zero): **Cloudflare Workers + Durable Objects** (piano gratuito), un oggetto per stanza, che importa `packages/sim`. Colyseus su VPS resta l'alternativa con budget (vedi `biblioteca/05` §5). *Aggiornato dopo ADR-002.*

## Perché non Babylon.js (l'alternativa seria)
Babylon offre "di serie" più cose che con three.js dovremo integrare: physics plugin, GUI, inspector, gestione degli asset. È una scelta **legittima**, e se il team preferisce un engine "batteries-included" va ripresa in considerazione. Le ragioni per three.js:
1. l'ecosistema e la comunità più grandi riducono il rischio a lungo termine;
2. runtime più leggero, quindi caricamento migliore per un gioco web;
3. visto che il cuore del valore (`sim`) è indipendente dal renderer, il renderer è **sostituibile**. Questa scelta è la vera mitigazione del rischio.

Costo esplicito: con three.js scriviamo noi game loop, gestione delle scene, input e strumenti di debug. È più lavoro all'inizio.

## Perché non Godot/Unity
L'export web funziona, ma non consente di condividere naturalmente il codice con un server TS. È pesante da scaricare, ha vincoli sul networking web (niente UDP, solo WebSocket/WebRTC) e, per Unity, la licenza non è libera.

## Conseguenze
- Vincoli architetturali dal giorno 1: vedi `biblioteca/05-netcode-multiplayer.md` §3.
- Serve un **budget di prestazioni**: 60 fps su un portatile con GPU integrata, primo caricamento < 15 MB. Da confermare.
