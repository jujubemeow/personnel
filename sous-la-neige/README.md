# Sous la neige

*Un livre animé en papier découpé, à ouvrir dans le navigateur*

Une maison bleue et blanche sous la neige, vue de devant puis de derrière, et un chat noir et blanc qui joue autour. Quand on tourne la page, la maison se plie et se redresse avec elle, comme dans un vrai livre pop-up.

![La couverture, le devant, le derrière et la nuit](apercu.jpg)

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
| Tirer le bord d'une page, `←` `→` ou les boutons | tourner la page |
| Glisser sur le reste de l'image | tourner autour de la maison |
| Molette ou deux doigts | zoomer |
| Curseur « Lumière » | passer de l'aube à la nuit |
| Toucher une fenêtre | l'allumer ou l'éteindre |
| Toucher la neige | appeler le chat |
| Toucher le chat | il saute ou se roule dans la neige |
| Toucher un arbre | le secouer |

## Pages

1. **Couverture** : l'arrière de la maison, vu d'un peu plus haut. Le chat dort en boule sur le toit.
2. **Devant** : le porche et son tas de bois, la couronne, le bac rayé, les hortensias séchés.
3. **Derrière** : le long balcon blanc, la balancelle, le chemin déneigé, la clôture que le chat saute.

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
| la page de devant, la page de derrière | `function front()`, `function back()` |
| la couverture | `function paintCover()` |
| la taille du chat | `SIZE` |
| ce que fait le chat | `class Cat` |

Les commentaires du code sont en chinois.

## Bibliothèque et police

- [three.js](https://threejs.org) r170 (licence MIT)
- [EB Garamond](https://fonts.google.com/specimen/EB+Garamond) (licence OFL), chargée depuis Google Fonts
