# Bonne année, mon ami ! (version Mexique)

*Une carte de vœux pop-up en papier découpé, à ouvrir dans le navigateur*

> **Version Mexique** : cette carte est destinée à un·e camarade de classe du Mexique.

Une carte pour 2027, l'année du Mouton, avec un peu de Chine, un peu de Canada et un peu de Mexique. Quand on l'ouvre, un mouton, une bernache et un tatou se dressent sur la page du mot « ami » d'un petit dictionnaire : *Personne avec qui même le subjonctif devient drôle.*

## Ouvrir la carte

**En ligne :** <https://jujubemeow.github.io/personnel/bonne-annee/>

La carte marche sur ordinateur et sur téléphone. Il lui faut WebGL, la 3D du navigateur, et une connexion pour charger three.js et les polices.

Pour l'essayer sur son ordinateur :

```bash
python3 -m http.server 8000
```

puis ouvrir <http://localhost:8000/bonne-annee/> si la commande est lancée à la racine du dépôt.

## Commandes

| Geste | Action |
| --- | --- |
| Toucher la carte | l'ouvrir ou la fermer |
| Glisser | la tourner un peu à gauche ou à droite |
| Onglet « Jour » | passer au jour |
| Onglet « Nuit » | passer à la nuit ; le mouton, la bernache et le tatou s'endorment |
| `Entrée` ou `Espace` | ouvrir ou fermer, quand la carte est sélectionnée |
| `Tab` | atteindre les boutons « Jour » et « Nuit » |

La carte s'affiche toujours de jour au départ. Un carillon à vent tinte à l'ouverture, puis doucement tant que la carte reste ouverte. Le son commence au premier toucher. Si l'appareil demande moins d'animations, elles sont désactivées.

## Ce qu'on y voit

- **Chine** : le mouton à cornes en spirale, avec ses nuages bleus porcelaine, son cordon rouge et son anneau de jade ; le sceau 羊
- **Canada** : la bernache et son écharpe rouge à feuille d'érable ; le sapin
- **Mexique** : le tatou, le nopal, les guirlandes de *papel picado* et quelques œillets d'Inde (*cempasúchil*)

## Contenu du dossier

```text
bonne-annee/
├── README.md
└── index.html    textes, dessins, animations et sons
```

Il n'y a aucune image ni aucun fichier son : les dessins sont tracés par le code, et le carillon est synthétisé dans le navigateur.

| Pour changer… | Chercher dans `index.html` |
| --- | --- |
| les couleurs | `var K` |
| le mouton, la bernache, le tatou | `goatArt`, `gooseArt`, `armaArt` |
| le texte de la page « ami » | `var front` |
| la couverture | `var cover`, `var plaque`, `var year` |
| les onglets | `function tabArt` |
| le carillon | `var NOTES`, `function strike` |

## Bibliothèque et polices

- [three.js](https://threejs.org) r128 (licence MIT), chargée depuis cdnjs
- [Londrina Solid](https://fonts.google.com/specimen/Londrina+Solid) et [Mansalva](https://fonts.google.com/specimen/Mansalva) (licence OFL), chargées depuis Google Fonts
