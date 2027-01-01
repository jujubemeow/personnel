# Bonne année en musique ! (version Brésil)

*Une carte de vœux pop-up en papier découpé, à ouvrir dans le navigateur*

> **Version Brésil** : une carte pour quelqu'un qui aime la musique, à l'occasion de la nouvelle année 2027.

Quand on l'ouvre, une guitariste et un toucan à casque audio se dressent sur la page du mot « musique » d'un petit dictionnaire : *La seule langue sans subjonctif !*

## Ouvrir la carte

**En ligne :** <https://jujubemeow.github.io/personnel/bonne-annee-bresil/>

La carte marche sur ordinateur et sur téléphone. Il lui faut WebGL, la 3D du navigateur, et une connexion pour charger three.js et les polices.

Pour l'essayer sur son ordinateur :

```bash
python3 -m http.server 8000
```

puis ouvrir <http://localhost:8000/bonne-annee-bresil/> si la commande est lancée à la racine du dépôt.

## Commandes

| Geste | Action |
| --- | --- |
| Toucher la carte | l'ouvrir ou la fermer |
| Glisser | la tourner un peu à gauche ou à droite |
| Onglet « Jour » | passer au jour |
| Onglet « Nuit » | passer à la nuit : feux d'artifice, et tout le monde ferme les yeux |
| `Entrée` ou `Espace` | ouvrir ou fermer, quand la carte est sélectionnée |
| `Tab` | atteindre les boutons « Jour » et « Nuit » |

La carte s'affiche toujours de jour au départ. Un carillon à vent tinte à l'ouverture, puis doucement tant que la carte reste ouverte. Le son commence au premier toucher. Si l'appareil demande moins d'animations, elles sont désactivées.

## Ce qu'on y voit

- **La couverture** : les vagues noires et blanches des promenades de Rio
- **La musique** : une guitare, un tambour, des notes et un toucan à casque audio sur son palmier
- **Les vœux** : en français et en portugais

## Contenu du dossier

```text
bonne-annee-bresil/
├── README.md
└── index.html    textes, dessins, animations et sons
```

Il n'y a aucune image ni aucun fichier son : les dessins sont tracés par le code, et le carillon est synthétisé dans le navigateur.

| Pour changer… | Chercher dans `index.html` |
| --- | --- |
| les couleurs | `var K` |
| la guitariste | `function marArt`, `function person` |
| le palmier et le toucan | `function palmArt` |
| le tambour | `var drum` |
| le texte de la page « musique » | `var front` |
| la couverture | `var cover`, `var flags`, `var plaque`, `var year` |
| les feux d'artifice | `function burst` |
| le carillon | `var NOTES`, `function strike` |

## Bibliothèque et polices

- [three.js](https://threejs.org) r128 (licence MIT), chargée depuis cdnjs
- [Londrina Solid](https://fonts.google.com/specimen/Londrina+Solid), [Mansalva](https://fonts.google.com/specimen/Mansalva) et [Caveat](https://fonts.google.com/specimen/Caveat) (licence OFL), chargées depuis Google Fonts
