# Sous la neige

*Un livre animé en papier découpé, à ouvrir dans le navigateur*

Une maison bleue et blanche en haut de sa pente enneigée, un ponton, un grand lac gelé, et un chat noir et blanc qui joue autour. Quand on ouvre la couverture, un rabat se déplie derrière la maison et devient le jardin qui descend jusqu'au lac, puis la maison se redresse, comme dans un vrai livre pop-up. La forêt pousse autour, la neige recouvre le bord des pages, et on peut faire le tour complet.

![La couverture, le côté rue, le côté lac et la nuit](apercu.jpg)

## Ouvrir le livre

**En ligne :** <https://jujubemeow.github.io/personnel/sous-la-neige/>

Le livre marche sur ordinateur et sur téléphone. Il a besoin de WebGL, la 3D du navigateur. Si un message le signale à l'ouverture, il faut activer l'accélération matérielle dans les réglages du navigateur, puis le relancer.

Pour l'essayer sur son ordinateur :

```bash
python3 -m http.server 8000
```

puis ouvrir <http://localhost:8000/sous-la-neige/> si la commande est lancée à la racine du dépôt.

## Commandes

| Geste | Action |
| --- | --- |
| Bouton « Ouvrir le livre » / « Fermer le livre », ou tirer la couverture | ouvrir et fermer le livre |
| Glisser | tourner autour de la maison, sans limite |
| `←` `→` | tourner d'un huitième de tour |
| Molette ou deux doigts | zoomer |
| Curseur « Lumière » | passer de l'aube à la nuit ; c'est lui qui fait monter ou descendre le soleil et la lune |
| Toucher une fenêtre ou la lanterne de l'atelier | l'allumer ou l'éteindre |
| Toucher la neige ou la glace | appeler le chat |
| Toucher le chat | il saute ou se roule dans la neige |
| Toucher un arbre | le secouer |

## Ce qu'on y voit

- **La couverture** : l'arrière de la maison, vu d'un peu plus haut. Le chat dort en boule sur le toit.
- **Côté rue** : une petite route enneigée, avec ses traces de pneus, tourne vers la maison. De ce côté, un seul étage, le porche et son tas de bois, la couronne, le bac rayé, les hortensias séchés.
- **Côté lac** : la maison a deux étages, avec le grand balcon blanc et la balancelle. Le jardin descend en pente douce, entre les murets de pierre et la clôture que le chat saute.
- **Le lac** : tout est gelé et couvert de neige jusqu'à la forêt d'en face. Le chat court sur la glace et saute sur le ponton.
- **La forêt** : des sapins et des arbres nus, de plus en plus pâles au loin. Ceux qui cacheraient la maison s'enfoncent dans la neige quand on tourne.
- **L'atelier** : bardage bleu clair, porte blanche à deux battants, et un appentis à planches bleues et blanches.

## Contenu du dossier

```text
sous-la-neige/
├── README.md
├── index.html            textes, dessins, animations et sons
├── three.module.min.js   bibliothèque 3D
└── apercu.jpg
```

Il n'y a aucune image dans la page : les pièces de papier, la couverture et le chat sont dessinés par le code de `index.html`.

| Pour changer… | Chercher dans `index.html` |
| --- | --- |
| les couleurs du papier | `const C` |
| la lumière selon l'heure | `const SKY` |
| la maison, l'atelier et les arbres | `function home()` |
| la pente du jardin et le bord du lac | `const PROF`, `const yard`, `const wave` |
| le lac et la rive d'en face | `laque =`, `const loin` |
| la forêt, la route et la neige autour des pages | `const bois`, `const rue`, `const neige` |
| la couverture | `function paintCover()` |
| la taille du chat | `SIZE` |
| ce que fait le chat | `class Cat` |

Les commentaires du code sont en chinois.

## Bibliothèque et police

- [three.js](https://threejs.org) r170 (licence MIT)
- [EB Garamond](https://fonts.google.com/specimen/EB+Garamond) (licence OFL), chargée depuis Google Fonts
