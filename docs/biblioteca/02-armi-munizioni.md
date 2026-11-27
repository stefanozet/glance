# Armi e munizioni: dati di riferimento

> Stato: **v0.1**. Ogni dato porta un livello di affidabilità:
> **A** = fonte primaria/ufficiale · **B** = fonte secondaria seria (DTIC citato, misure documentate) · **C** = forum/blog, da confermare · **?** = mancante
> Il dataset macchina corrispondente è `data/reference-weapons.json`, da trattare come *bozza* finché tutti i campi non saranno almeno B.

## 1. Munizioni candidate per la fase 1

| Munizione | Palla | Massa | BC G7 | V0 tipica | Affid. |
|---|---|---|---|---|---|
| 5,56×45 M855A1 | EPR | 4,0 g (62 gr) | 0,149 (G1 0,291), attribuito a Litz | ~904 m/s (2966 fps) da canna 14,5″; ~954 m/s (3131 fps) da 20″ | C (forum che cita il libro di Litz) |
| 5,56×45 M855 | SS109 | 4,0 g (62 gr) | ? | ? | ? (esiste un report DTIC aerodinamico, da leggere) |
| 7,62×51 M80 | FMJ | 9,65 g (149 gr) | ? | ? | ? |
| 9×19 FMJ | — | 7,45 g (115 gr) | ? (G1 più adatto) | ~360 m/s | C |

Fonti: [forum AR15.com su M855A1](https://www.ar15.com/forums/general/M855A1-Accuracy-and-Velocity/5-2563018/), [DTIC ADA530895](https://apps.dtic.mil/sti/tr/pdf/ADA530895.pdf), [catalogo Winchester per munizioni militari](https://online.flippingbook.com/view/895403448).

**Azione aperta:** leggere i report DTIC su M855 (aerodinamica fino a 600 m) e trovare un BC G7 per M80 da una fonte almeno B.

## 2. Precisione meccanica (dispersione intrinseca)

| Sistema | Valore | Affid. | Nota |
|---|---|---|---|
| M4, requisito della canna | 10 colpi in 1″ verticale × 2,5″ orizzontale → **~2,5 MOA** | C | resoconto di seconda mano |
| M4, accettazione | gruppo da 5″ a 100 m → **~5 MOA** | C | contraddice il dato sopra |
| M14 (MIL-R-45012E) | ~3 MOA a 100 yd | B | |
| M855A1 / M855 da carabina da 14,5″ | 1,7 / 2,2 MOA (3 colpi, 100 yd) | C | prova sul campo, non banco |

Fonti: [American Rifleman, "The Specs of MilSpec"](https://www.americanrifleman.org/content/the-specs-of-milspec/), [DefenseReview su M855A1](https://defensereview.com/m855a1-penetrator-ammo-accuracy-how-good-is-it-really/).

**Modello per il gioco:** la dispersione meccanica è una gaussiana 2D sull'angolo di uscita, con σ derivata dall'estensione del gruppo. Per 10 colpi vale circa *estensione ≈ 3·σ_radiale*; il fattore va verificato con una simulazione Monte Carlo nei test. Con soli 3 colpi il gruppo è statisticamente povero, quindi i dati "3-shot" sottostimano la dispersione.

## 3. Proposta di arsenale per la fase 1 (da decidere)
1. **Carabina 5,56** con canna da 14,5″, mira metallica e red dot. È il caso più documentato.
2. **Pistola 9 mm**. Rinculo e mira sono molto diversi, e il contrasto mette alla prova il sistema.
3. (Opzionale) **Fucile 7,62 bolt-action con ottica**: è l'unico caso in cui la balistica a lunga distanza diventa visibile.

⚠️ **Questione legale/IP:** nomi commerciali (Colt, Glock…) e riproduzioni fedeli dell'aspetto possono essere marchi protetti. Le designazioni militari generiche (M4, M855) sono più sicure, ma un'arma "generica di classe" è la scelta più prudente. Vedi le domande aperte.
