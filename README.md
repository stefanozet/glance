# Glance: aim trainer FPS per il web

Strumento gratuito, giocabile dal browser, per allenare la mira e la reattività dei giocatori di FPS. Simula le **convenzioni dei FPS moderni** (sensibilità, FOV, rinculo, TTK), non la realtà.

Fase attuale: **analisi e biblioteca di riferimento**. Non c'è ancora codice di gioco.

## Indice
- [`docs/00-punti-aperti.md`](docs/00-punti-aperti.md): obiezioni, domande aperte, rischi
- Decisioni
  - [ADR-001 · Stack tecnologico](docs/decisioni/ADR-001-stack-tecnologico.md) (proposto)
  - [ADR-002 · Scopo del prodotto](docs/decisioni/ADR-002-scopo-del-prodotto.md) (accettato)
- Biblioteca di riferimento: priorità alta
  - [07 · Meccaniche dei FPS moderni](docs/biblioteca/07-meccaniche-fps.md)
  - [08 · Scienza dell'allenamento della mira](docs/biblioteca/08-allenamento-mira.md)
  - [09 · Proprietà intellettuale](docs/biblioteca/09-proprieta-intellettuale.md)
  - [04 · Rinculo e contraccolpo](docs/biblioteca/04-rinculo.md)
  - [05 · Netcode, multiplayer e hosting gratuito](docs/biblioteca/05-netcode-multiplayer.md)
  - [06 · Asset gratuiti e licenze](docs/biblioteca/06-asset-gratuiti.md)
- Biblioteca di riferimento: archivio / priorità bassa
  - [01 · Balistica esterna](docs/biblioteca/01-balistica-esterna.md)
  - [02 · Armi e munizioni reali](docs/biblioteca/02-armi-munizioni.md), con dati in [`data/reference-weapons.json`](data/reference-weapons.json)
  - [03 · Fattori umani ed effetti fisiologici](docs/biblioteca/03-tiratore-fattori-umani.md)
  - [99 · Fonti e lacune](docs/biblioteca/99-fonti-e-lacune.md)

## Convenzioni della biblioteca
- Ogni affermazione porta un link alla fonte. I dati hanno un livello di affidabilità (A/B/C).
- Le fonti in contraddizione vengono riportate entrambe. Le stime di design sono marcate come tali.
