# Amplificateur audio 1 W à transistors discrets / 1 W discrete-transistor audio amplifier

🇫🇷 [Français](#-français) · 🇬🇧 [English](#-english)

> Projet académique, cours ELE8300, Polytechnique Montréal (automne 2026)
> Réalisé en équipe avec Angelo Ouedraogo

![Photo du PCB assemblé](images/pcb-assemble.jpg)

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

### Contenu du dépôt
```
schematique/   Schémas (PDF)
pcb/           Fichiers Altium, Gerbers
mesures/       Résultats de laboratoire
images/        Photos du montage
rapport/       Rapport de projet (PDF)
```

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

### What I learned
My introduction to the full board design flow, from schematic to assembled board: component selection, routing in Altium, soldering and bench debugging.
