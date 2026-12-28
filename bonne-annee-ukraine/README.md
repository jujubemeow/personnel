# Bonne année à toute la famille ! (version Ukraine)

*Une carte de vœux pop-up en papier découpé, à ouvrir dans le navigateur*

> **Version Ukraine** : une carte simple et joyeuse pour la nouvelle année 2027. L'autre version est dans [`bonne-annee`](../bonne-annee/).

Quand on l'ouvre, une famille se dresse à côté d'une maison blanche, sur la page du mot « chez-soi » d'un petit dictionnaire : *L'endroit où l'on rit, où l'on danse et où l'on mange toujours trop !*

## Ouvrir la carte

**En ligne :** <https://jujubemeow.github.io/personnel/bonne-annee-ukraine/>

La carte marche sur ordinateur et sur téléphone. Il lui faut WebGL, la 3D du navigateur, et une connexion pour charger three.js et les polices.

Pour l'essayer sur son ordinateur :

```bash
python3 -m http.server 8000
```

puis ouvrir <http://localhost:8000/bonne-annee-ukraine/> si la commande est lancée à la racine du dépôt.

## Commandes

| Geste | Action |
| --- | --- |
| Toucher la carte | l'ouvrir ou la fermer |
| Glisser | la tourner un peu à gauche ou à droite |
| Onglet « Jour » | passer au jour |
| Onglet « Nuit » | passer à la nuit : feux d'artifice, et la maison s'allume |
| `Entrée` ou `Espace` | ouvrir ou fermer, quand la carte est sélectionnée |
| `Tab` | atteindre les boutons « Jour » et « Nuit » |

La carte s'affiche toujours de jour au départ. Un carillon à vent tinte à l'ouverture, puis doucement tant que la carte reste ouverte. Le son commence au premier toucher. Si l'appareil demande moins d'animations, elles sont désactivées.

## Ce qu'on y voit

- **La couverture** : une bande de broderie ukrainienne au point de croix et une petite fille à couronne de fleurs
- **La maison** : une *khata* blanche au toit de chaume, avec un nid de cigogne, et des tournesols devant
- **Les vœux** : en français, en ukrainien et en espagnol

## Contenu du dossier

```text
bonne-annee-ukraine/
├── README.md
└── index.html    textes, dessins, animations et sons
```

Il n'y a aucune image ni aucun fichier son : les dessins sont tracés par le code, et le carillon est synthétisé dans le navigateur.

| Pour changer… | Chercher dans `index.html` |
| --- | --- |
| les couleurs | `var K` |
| les personnages | `function person`, `var CO` |
| la maison et la cigogne | `function homeArt` |
| le texte de la page « chez-soi » | `var front` |
| la couverture | `var cover`, `var flags`, `var plaque`, `var year` |
| les feux d'artifice | `function burst` |
| le carillon | `var NOTES`, `function strike` |

## Bibliothèque et polices

- [three.js](https://threejs.org) r128 (licence MIT), chargée depuis cdnjs
- [Londrina Solid](https://fonts.google.com/specimen/Londrina+Solid), [Mansalva](https://fonts.google.com/specimen/Mansalva) et [Caveat](https://fonts.google.com/specimen/Caveat) (licence OFL), chargées depuis Google Fonts
