# Amplificateur audio 1 W à transistors discrets / 1 W discrete-transistor audio amplifier

🇫🇷 [Français](#-français) · 🇬🇧 [English](#-english)

> Projet académique, cours ELE8300 (Circuits analogiques avancés), Polytechnique Montréal (automne 2026)
> Réalisé en équipe avec Angelo Ouedraogo

<p align="center">
  <img src="images/prototype-dessus.jpg" width="49%" alt="PCB assemblé, face dessus / assembled PCB, top side">
  <img src="images/prototype-dessous.jpg" width="49%" alt="PCB assemblé, face dessous / assembled PCB, bottom side">
</p>
<p align="center">
  <img src="images/prototype-dissipateurs.jpg" width="49%" alt="Dissipateurs et thermostat / heatsinks and thermostat">
  <img src="images/prototype-dessus-angle.jpg" width="49%" alt="Vue en angle / angled view">
</p>
<p align="center"><em>Prototype assemblé sur le PCB rév. E. Sur la face dessous, on voit les fils de reprise de masse ajoutés pendant le déverminage.<br>
Prototype assembled on PCB rev. E. The bottom side shows the ground rework wires added during debugging.</em></p>

---

## 🇫🇷 Français

### Objectif
Concevoir, simuler, monter et caractériser un amplificateur audio de 1 W sur 8 Ω dont tout le chemin du signal est à transistors discrets, puis le réaliser sur un circuit imprimé double face dessiné par l'équipe.

### Architecture
Amplificateur classe AB alimenté en ±9 V, à trois étages actifs bouclés par une contre-réaction globale (gain ≈ 10) :
- **Étage d'entrée différentiel** : paire PNP faible bruit BC860C, source de queue à miroir de courant, charge active
- **Étage de gain** : émetteur commun chargé par une source de courant, compensation Miller (pôle dominant)
- **Étage de sortie classe AB** : pilotes BCP56 / BCP53, transistors de puissance TIP41C / TIP42C, polarisation par multiplicateur de VBE (BD139) monté sur le dissipateur, limitation de courant
- **Protection du haut-parleur** : relais temporisé, détection de tension continue en sortie, sous-tension des rails, thermostat 70 °C sur le dissipateur, défaut mémorisé jusqu'au réarmement par bouton. Les deux comparateurs LM339 sont les seuls circuits intégrés, hors du chemin du signal

### Démarche
1. **Conception et simulation** (ngspice) : six révisions. La révision C, avec charges actives et rails filtrés, répondait à la demande du professeur de réduire la distorsion et le bruit
2. **Validation bloc par bloc sur plaque d'essai**
3. **PCB double face sous Altium Designer** (99,1 × 59,1 mm, composants CMS et traversants). La rév. E a été fabriquée le 9 novembre 2026, puis assemblée et mise en service
4. **Déverminage de la rév. E** : îlots de masse non reliés et empreintes de transistors de puissance inversées, contournés sur la carte puis corrigés dans une **rév. F** (DRC Altium : 0 violation, pas encore fabriquée)

### Résultats mesurés
| Grandeur | Mesure | Montage |
|---|---|---|
| Gain à 1 kHz | 10,2 | PCB rév. E |
| Offset de sortie | ≈ 2 mV | PCB rév. E |
| Courant de repos | ≈ 12 mA | PCB rév. E |
| Délai de connexion du relais | ≈ 2 s | PCB rév. E |
| Puissance sans écrêtage (1 kHz, 8,2 Ω) | 1,01 W | Plaque d'essai |
| Puissance maximale avant écrêtage | 2,27 W | Plaque d'essai |
| Réponse 20 Hz – 20 kHz (sans charge) | à ± 0,3 dB | Plaque d'essai |
| Coupure haute à −3 dB (sans charge) | ≈ 202 kHz | Plaque d'essai |
| Temps de montée (carré 1 kHz) | 1,74 µs, sans dépassement | Plaque d'essai |
| Rendement à 1 W | 33 % | Plaque d'essai |

En simulation (ngspice), la révision retenue donne une THD de 0,009 % à 1 W, un bruit de sortie de 11 µV (20 Hz – 20 kHz), un PSRR de 66 dB à 100 Hz et une marge de phase de 77°.

**Limites.** La distorsion mesurée à l'oscilloscope (THD apparente de 0,35 à 0,7 %) et le bruit (mesuré dans une bande de 20 MHz) ne permettent pas de vérifier les cibles : une mesure avec un analyseur audio reste à faire. La puissance de 1 W, la réponse en fréquence et les seuils de protection restent à confirmer sur le PCB.

### Contenu du dépôt
```
Ampli Audio.PrjPcb        Projet Altium
Ampli Audio.SchDoc        Schéma
Ampli Audio.PcbDoc        PCB (rév. F)
Ampli Audio.OutJob        Configuration des sorties de fabrication
productionFiles/          Gerber, perçage NC, placement, nomenclature
images/                   Photos du prototype
```
Note : la nomenclature exportée par Altium contient des valeurs génériques pour certains condensateurs (par exemple C10 = 470 pF sur la carte). Les valeurs vérifiées sont dans le rapport.

### Ce que j'ai appris
Mon initiation à la réalisation complète d'une carte analogique, du schéma jusqu'à la carte assemblée. J'ai surtout retenu deux leçons du déverminage : vérifier l'empreinte d'un composant monté sur dissipateur dans son sens de montage réel, et contrôler la continuité des masses sur la carte nue avant l'assemblage.

---

## 🇬🇧 English

> Academic project, ELE8300 course (Advanced Analog Circuits), Polytechnique Montréal (Fall 2026)
> Team project with Angelo Ouedraogo

### Goal
Design, simulate, build and characterize a 1 W / 8 Ω audio amplifier whose whole signal path uses discrete transistors, then build it on a double-sided PCB designed by the team.

### Architecture
Class AB amplifier on ±9 V rails, with three active stages and global negative feedback (gain ≈ 10):
- **Differential input stage**: low-noise BC860C PNP pair, current-mirror tail source, active load
- **Gain stage**: common emitter with current-source load, Miller compensation (dominant pole)
- **Class AB output stage**: BCP56 / BCP53 drivers, TIP41C / TIP42C power transistors, VBE-multiplier bias (BD139) on the heatsink, current limiting
- **Speaker protection**: delayed relay, DC-offset detection, rail undervoltage, 70 °C thermostat on the heatsink, latched fault with reset button. The two LM339 comparators are the only ICs, outside the signal path

### Approach
1. **Design and simulation** (ngspice): six revisions. Revision C, with active loads and filtered rails, answered the professor's request for lower distortion and noise
2. **Block-by-block validation on a breadboard**
3. **Double-sided PCB in Altium Designer** (99.1 × 59.1 mm, SMD and through-hole). Rev. E was fabricated on 9 November 2026, then assembled and brought up
4. **Debugging rev. E**: unconnected ground islands and reversed power-transistor footprints, worked around on the board and fixed in a **rev. F** (Altium DRC: 0 violations, not yet fabricated)

### Measured results
| Quantity | Measurement | Setup |
|---|---|---|
| Gain at 1 kHz | 10.2 | PCB rev. E |
| Output offset | ≈ 2 mV | PCB rev. E |
| Quiescent current | ≈ 12 mA | PCB rev. E |
| Relay connection delay | ≈ 2 s | PCB rev. E |
| Unclipped power (1 kHz, 8.2 Ω) | 1.01 W | Breadboard |
| Maximum power before clipping | 2.27 W | Breadboard |
| 20 Hz – 20 kHz response (no load) | within ± 0.3 dB | Breadboard |
| −3 dB upper cutoff (no load) | ≈ 202 kHz | Breadboard |
| Rise time (1 kHz square) | 1.74 µs, no overshoot | Breadboard |
| Efficiency at 1 W | 33% | Breadboard |

In simulation (ngspice), the selected revision gives 0.009% THD at 1 W, 11 µV output noise (20 Hz – 20 kHz), 66 dB PSRR at 100 Hz and a 77° phase margin.

**Limitations.** The distortion measured with the oscilloscope (apparent THD of 0.35 to 0.7%) and the noise (measured over a 20 MHz bandwidth) cannot confirm the targets; a measurement with an audio analyzer is still needed. The 1 W output, frequency response and protection thresholds remain to be confirmed on the PCB.

### Repository contents
Altium project (`.PrjPcb`), schematic (`.SchDoc`), PCB (`.PcbDoc`, rev. F), output job (`.OutJob`), production files in `productionFiles/` (Gerber, NC drill, pick and place, BOM) and prototype photos in `images/`. Note: the Altium BOM export shows generic values for some capacitors; the verified values are in the report.

### What I learned
My introduction to building a complete analog board, from schematic to assembled board. Two lessons from debugging stood out: check the footprint of a heatsink-mounted part in its real mounting orientation, and check ground continuity on the bare board before assembly.
