# Fonti e lacune della ricerca

## Fonti primarie da acquisire (priorità)
| # | Fonte | Perché | Stato |
|---|---|---|---|
| 1 | Litz, *Applied Ballistics for Long Range Shooting* / *Ballistic Performance of Rifle Bullets* | BC G7 misurati, spin drift | ❌ a pagamento: valutare l'acquisto o fonti alternative |
| 2 | Tabelle drag G1/G7 (BRL/McDrag) | cuore del solutore | 🔶 da reperire una trascrizione di provenienza chiara |
| 3 | SAAMI, "Gun Recoil – Technical" | fattore gas 1,75 / 1,50 | 🔶 non letto |
| 4 | DTIC, aerodinamica M855 fino a 600 m | Cd(M) reale del 5,56 | 🔶 identificato, non letto |
| 5 | [Sierra, Equations of Bullet Flight](https://www.sierrabullets.com/?p=17414) | derivazione delle equazioni | 🔶 identificato |
| 6 | [AB, How External Ballistics Programs Work](https://appliedballisticsllc.com/wp-content/uploads/2021/06/How-External-Ballistics-Programs-Work.pdf) | architettura del solutore | 🔶 identificato |
| 7 | [DTIC ADA607593, Direct-Fire Trajectory Model](https://apps.dtic.mil/sti/pdfs/ADA607593.pdf) | modello transonico/subsonico | 🔶 identificato |
| 8 | Tesi UCT sulla dinamica del tiro in piedi | forze spalla/piedi/presa | 🔶 solo l'indice |

## Lacune note (non coperte dalla ricerca)
- Spettro reale (frequenza e ampiezza in mrad) della sway di tiratori medi, *non* élite: i dati trovati sono su tiratori olimpici.
- Dati quantitativi su fatica fisica e precisione (non solo fatica mentale).
- Dinamica del muzzle rise per carabine: i dati sono su fucili da biathlon e a canna liscia.
- BC G7 di M80 e M855 da fonte di affidabilità almeno B.

## Implementazioni open source di riferimento (non fonti di verità)
- [`ballistics-engine` (Rust)](https://docs.rs/crate/ballistics-engine/0.14.1/source/README.md): RK4/RK45, G1/G7, spin drift, rinculo. Utile per *confrontare* risultati; la licenza va verificata prima di prendere codice.

## Metodo
Ogni affermazione nella biblioteca porta un link. Quando le fonti si contraddicono, entrambe sono riportate. Le stime di design sono marcate come tali. Le fonti di tipo forum/blog/vendor sono segnalate con ⚠️.
