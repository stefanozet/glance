# Risorse gratuite: asset e licenze

> Regola: **solo CC0 o licenze esplicitamente compatibili con l'uso commerciale**. Ogni asset importato va registrato in `assets/LICENSES.md` con URL, autore, licenza e data. Niente asset senza licenza verificata sulla pagina originale.

| Fonte | Contenuto | Licenza | Uso previsto |
|---|---|---|---|
| [Poly Haven](https://polyhaven.com) | HDRI, texture PBR, modelli | CC0 | cielo/illuminazione, terreno, oggetti di scena |
| [ambientCG](https://ambientcg.com) | 1500+ materiali PBR | CC0 | cemento, legno, sabbia del parapalle |
| [Quaternius, 50 Lowpoly Guns](https://quaternius.itch.io/50-lowpoly-guns) | armi low-poly | CC0 | **solo placeholder**: lo stile low-poly è incompatibile con l'obiettivo "standard professionali" |
| [Kenney, Blaster Kit](https://opengameart.org/content/blaster-kit) | blaster, bersagli, casse | CC0 | prototipazione |
| [OpenGameArt, Free Firearm Sound Library](https://opengameart.org/content/the-free-firearm-sound-library) | suoni di armi | ⚠️ **da verificare** | — |
| [Freesound](https://freesound.org) (filtro CC0) | suoni | per-file | spari, bossoli, ambiente |
| [awesome-cc0](https://www.github.com/madjin/awesome-cc0) | indice di fonti CC0 | — | ricerca |

## Il vero collo di bottiglia (punto critico)
"Solo risorse gratuite" e "standard professionali" sono **in tensione soprattutto sui modelli 3D delle armi in prima persona**. È l'oggetto che il giocatore guarda per il 100% del tempo, e i modelli CC0 di qualità AAA praticamente non esistono. Opzioni:
1. **Modellazione propria in Blender** (gratuito): massima qualità e IP pulita, ma richiede tempo o competenze.
2. **Arma stilizzata ma coerente** (art direction "clean/industrial") invece di fotorealismo: il realismo sta nel *comportamento*, non nei poligoni.
3. Asset CC-BY di qualità (Sketchfab), con attribuzione: va controllato file per file.

L'audio è il secondo punto critico: lo sparo "giusto" pesa più della grafica sul realismo percepito. Un buon sparo è stratificato (transiente meccanico, esplosione, coda/riverbero dell'ambiente, eco dal parapalle). Si può comporre da campioni CC0 più un riverbero procedurale (Web Audio `ConvolverNode`, con impulse response CC0).
