---
name: kicad-projet
description: Travailler sur un projet KiCad (10) — dessin du schéma selon les règles des profs (blocs encadrés, fils dans un bloc, étiquettes globales entre blocs), contrôles ERC/DRC, dossier de fabrication (Gerber, perçages, nomenclature, position, PDF) pour JLCPCB ou PCBWay, travail à deux sur GitHub sans s'écraser, revue de schéma. À utiliser pour « vérifie ma carte », « fais le schéma », « exporte les Gerber », « commande du PCB », « travailler à deux sur KiCad », ou un fichier .kicad_pro.
---

# Projet KiCad

kicad-cli 10 : `%LOCALAPPDATA%\Programs\KiCad\10.0\bin\kicad-cli.exe`.
Projets d'école : `~/Documents/Ecole/` (vide-cave : dépôt git `glm02/projet-vide-cave`).

## Outil : contrôles et fabrication

```
python ~/.claude/skills/kicad-projet/fabrication.py <dossier-du-projet> [--sortie <dossier>] [--sans-controle]
```
ERC, DRC avec parité schéma/PCB (nombre d'erreurs par type), Gerber des
couches de fabrication + perçages en zip, nomenclature CSV (lisible par
Excel), positions CPL, schéma PDF. Ne modifie pas les fichiers du projet ;
sortie par défaut : `<projet>/fabrication/<date>/`.

## Dessiner le schéma (règles obligatoires)

Elles valent pour tout schéma créé ou modifié, quel que soit l'utilisateur. Un
schéma qui ne les suit pas est à reprendre, même si l'ERC est propre.

1. **Un bloc par fonction, encadré et titré** : alimentation, microcontrôleur,
   afficheur, programmation, liaison série, puissance, capteur, chaque bornier…
   Cadre en traits graphiques, titre en texte en haut du cadre.
2. **Dans un bloc, tout se relie par des fils**, avec un point de jonction à
   chaque T. Jamais d'étiquette à la place d'un fil, ni deux pattes qui se
   touchent sans fil entre elles.
3. **Entre deux blocs, une étiquette globale de chaque côté**, au bout d'un fil
   court qui part de la patte, avec le même nom des deux côtés. Forme : `output`
   du côté qui envoie, `input` du côté qui reçoit, `bidirectional` pour le
   secteur, les borniers et les bus.
4. **Aucune étiquette locale** : un réseau interne garde le nom donné par KiCad
   (`Net-(R1-Pad1)`) ; pour une classe de réseau, ajouter ce nom au motif de
   classe du `.kicad_pro`.
5. **Alimentations par symboles `+5V` / `GND`**, avec un `PWR_FLAG` sur chaque
   alimentation qui arrive par un connecteur.
6. **Croix (non connecté) sur chaque patte inutilisée.**
7. **Lisible** : grille de 1,27 mm, aucun texte sur un symbole ou un fil, aucun
   fil sur une patte d'un autre réseau ; décaler les voisins pour faire de la
   place.
8. **Reprendre le style du schéma existant** (cadres, formes d'étiquettes,
   sens des borniers) avant d'ajouter quoi que ce soit.

Contrôle : `fabrication.py` signale les étiquettes locales (erreur) et les
étiquettes globales présentes une seule fois. Rendre aussi le schéma en PDF et
regarder chaque zone modifiée, puis vérifier dans la netlist que chaque patte
est sur le bon réseau.

## Revue d'une carte

1. Lancer l'outil. Toute **erreur** ERC/DRC est à corriger ou à justifier
   une par une. Avertissements fréquents :
   - `lib_footprint_mismatch` : l'empreinte de la carte diffère de la
     bibliothèque (souvent sans gravité ; « Mettre à jour les empreintes
     depuis la bibliothèque » si voulu) ;
   - `unconnected_items` : piste manquante, toujours à traiter.
2. Lire le schéma PDF : alimentations et découplage (100 nF près de chaque
   circuit intégré), isolement secteur (optotriac, distances), protections
   (fusible, varistance), connecteurs repérés, valeurs et tensions des
   condensateurs.
3. PCB : largeur des pistes selon le courant (IPC-2221 ; ≈ 1 mm par ampère
   en cuivre 35 µm comme ordre de grandeur), isolement 230 V (≥ 3 mm, fente
   si besoin), plan de masse, trous de fixation, sérigraphie lisible.
4. Rendre la liste : problème, endroit (repère ou coordonnées), correction.

Fini quand l'ERC et le DRC n'ont plus d'erreur et que chaque point des
étapes 2 et 3 est vérifié ou signalé.

## Travailler à deux sur GitHub

- `.gitignore` : `*-backups/`, `fp-info-cache`, `*.lck`, `~*.lck`,
  `_autosave-*`, `*.kicad_prl`, `fabrication/`.
- Avant d'ouvrir KiCad : `git pull`. Après : enregistrer, fermer KiCad,
  `git add -A && git commit -m "<quoi>" && git push`.
- Un seul à la fois sur un même fichier (`.kicad_sch` ou `.kicad_pcb`) :
  les fusions de fichiers KiCad se passent mal. Se répartir par feuille de
  schéma hiérarchique, ou se prévenir.
- Le collègue sans git en ligne de commande : GitHub Desktop suffit (Fetch,
  Pull, Commit, Push).
- Conflit sur un fichier KiCad : ne pas fusionner à la main ; garder une
  version (`git checkout --theirs/--ours`) et refaire l'autre modification.
