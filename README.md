# Amplificateur audio 1 W à transistors discrets / 1 W discrete-transistor audio amplifier

🇫🇷 [Français](#-français) · 🇬🇧 [English](#-english)

> Projet académique, cours ELE8300, Polytechnique Montréal (automne 2026)
> Réalisé en équipe avec Angelo Ouedraogo

---

## 🇫🇷 Français

### Objectif
Concevoir, fabriquer et tester un amplificateur audio mono de 1 W entièrement à transistors discrets (sans circuit intégré amplificateur), avec des circuits de protection.

### Ce que le projet comprend
- **Conception du circuit** à transistors discrets, puis optimisation suivant les commentaires du professeur : réduction de la distorsion et meilleur rejet du bruit à faible volume
- **Protections** : relais de protection du haut-parleur, bouton de réinitialisation et interrupteur thermique, tous sur le même PCB
- **PCB dans Altium Designer**, en deux variantes : composants traversants et composants CMS. La révision E (hybride CMS + traversants) a été fabriquée
- **Validation** : prototype sur platine d'essai (breadboard), puis tests de laboratoire sur le PCB

### Résultats
| Mesure | Valeur |
|---|---|
| Puissance de sortie | _à compléter_ |
| THD | _à compléter_ |
| Bande passante (−3 dB) | _à compléter_ |
| Rapport signal/bruit | _à compléter_ |

### Composants principaux
- **Étage de sortie** push-pull complémentaire TIP41C / TIP42C sur dissipateurs, avec drivers BCP56 / BCP53
- **Polarisation** de l'étage de sortie par un transistor BD139
- **Protections** : comparateurs LM339, relais Omron G5LE commandé par un MOSFET 2N7002, fusibles réarmables 1812L, LED d'état verte et rouge, bouton de réinitialisation
- Carte **hybride** : la majorité des composants en CMS (0805, SOT-23, SOT-223), les composants de puissance en traversant (TO-220, TO-126, condensateurs radiaux)

### Contenu du dépôt
```
Ampli Audio.PrjPcb        Projet Altium
Ampli Audio.SchDoc        Schéma
Ampli Audio.PcbDoc        PCB
productionFiles/
  Gerber/                 Fichiers de fabrication
  NC Drill/               Fichiers de perçage
  Pick Place/             Fichiers de placement des composants
  BOM/                    Nomenclature (Bill of Materials)
```
Le rapport de projet, les photos et les mesures seront ajoutés prochainement.

### Ce que j'ai appris
Mon initiation à la conception complète d'une carte, du schéma jusqu'à la carte assemblée : choix des composants, routage dans Altium, soudure et mise au point sur banc de mesure.

---

## 🇬🇧 English

> Academic project, ELE8300 course, Polytechnique Montréal (Fall 2026)
> Team project with Angelo Ouedraogo

### Goal
Design, build and test a 1 W mono audio amplifier made entirely of discrete transistors (no amplifier IC), with protection circuits.

### What the project covers
- **Circuit design** with discrete transistors, then optimization based on the professor's feedback: lower distortion and better noise rejection at low volume
- **Protections**: speaker protection relay, reset button and thermal switch, all on the same PCB
- **PCB in Altium Designer**, in two variants: through-hole and surface-mount (SMD). Revision E (hybrid SMD + through-hole) was fabricated
- **Validation**: breadboard prototype, then lab tests on the PCB

### Results
| Measurement | Value |
|---|---|
| Output power | _to be completed_ |
| THD | _to be completed_ |
| Bandwidth (−3 dB) | _to be completed_ |
| Signal-to-noise ratio | _to be completed_ |

### Main components
- **Output stage**: complementary TIP41C / TIP42C push-pull on heatsinks, with BCP56 / BCP53 drivers
- **Output stage biasing** with a BD139 transistor
- **Protections**: LM339 comparators, Omron G5LE relay driven by a 2N7002 MOSFET, 1812L resettable fuses, green and red status LEDs, reset button
- **Hybrid** board: most parts are SMD (0805, SOT-23, SOT-223), power parts are through-hole (TO-220, TO-126, radial capacitors)

### Repository contents
Altium project (`.PrjPcb`), schematic (`.SchDoc`), PCB (`.PcbDoc`) and production files in `productionFiles/` (Gerber, NC drill, pick and place, BOM). The project report, photos and measurements will be added soon.

### What I learned
My introduction to the full board design flow, from schematic to assembled board: component selection, routing in Altium, soldering and bench debugging.
