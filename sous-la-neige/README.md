# Au bord du lac

*Un livre animé en papier découpé, à ouvrir dans le navigateur*

Une maison bleue et blanche en haut de sa pente, un ponton, un grand lac, et un chat noir et blanc qui se promène autour. Le livre s'ouvre sur l'automne ; quand on secoue un arbre, l'hiver arrive en ondes autour de son pied, sans changer de page. La maison, les arbres et le lac restent exactement à leur place.

![La couverture, l'automne côté rue, un soir d'automne côté lac et l'hiver](apercu.jpg)

## Ouvrir le livre

**En ligne :** <https://jujubemeow.github.io/personnel/sous-la-neige/>

Le livre marche sur ordinateur et sur téléphone. Il a besoin de WebGL, la 3D du navigateur. Si un message le signale à l'ouverture, il faut activer l'accélération matérielle dans les réglages du navigateur, puis le relancer.

Pour l'essayer sur son ordinateur :

```bash
python3 -m http.server 8000
```

puis ouvrir <http://localhost:8000/sous-la-neige/> si la commande est lancée à la racine du dépôt.

## Commandes

Il n'y a pas de boutons : tout se fait dans l'image.

| Geste | Action |
| --- | --- |
| Toucher la couverture ou la tirer | ouvrir le livre, qui s'ouvre aussi tout seul |
| Toucher le titre, ou dézoomer jusqu'au bout | le refermer |
| Glisser | tourner autour de la maison, sans limite |
| Molette ou deux doigts | zoomer |
| Secouer un arbre qui perd ses feuilles (le tenir et bouger de gauche à droite) | passer de l'automne à l'hiver |
| Déplacer le soleil ou la lune | changer la lumière, de l'aube à la nuit |
| Toucher le soleil ou la lune | passer au moment suivant de la journée |
| Toucher une fenêtre ou la lanterne de l'atelier | l'allumer ou l'éteindre |
| Toucher le sol | appeler le chat |
| Toucher le chat | il saute ou se roule par terre |

Au clavier : `Entrée` ouvre le livre, `←` `→` tournent autour de la maison, `Tab` mène au titre, à la lumière et à l'arbre.

Les saisons avancent dans l'ordre. Le printemps et l'été manquent encore : pour revoir l'automne après l'hiver, il faut refermer le livre et le rouvrir.

## Ce qu'on y voit

- **L'automne** : les érables, les feuilles qui tombent, un canoë rouge au bord du ponton et le lac où tout se reflète. Sur l'autre rive, une silhouette se promène avec un panier et cueille, une autre l'accompagne, et des oies sauvages passent dans le ciel. La nuit, ils ont une petite lanterne.
- **L'hiver** : la neige, les arbres nus et le lac gelé. Au loin, deux silhouettes dansent sur la glace.
- **Côté rue** : un seul étage, le porche et son tas de bois, le bac rayé, les hortensias séchés.
- **Côté lac** : la maison a deux étages, avec le grand balcon blanc. Le jardin descend en pente douce jusqu'au ponton.
- **Le chat** : il court, saute et s'assoit. Il va sur la glace en hiver, mais jamais dans l'eau en automne.
- **La couverture** : l'arrière de la maison, avec le chat endormi en boule sur le toit.

## Contenu du dossier

```text
sous-la-neige/
├── README.md
├── index.html            textes, dessins, animations et sons
├── three.module.min.js   bibliothèque 3D
└── apercu.jpg
```

Le dossier garde son premier nom, « sous-la-neige », pour que l'adresse ne change pas.

Il n'y a aucune image dans la page : les pièces de papier, la couverture, les silhouettes et le chat sont dessinés par le code de `index.html`.

| Pour changer… | Chercher dans `index.html` |
| --- | --- |
| les couleurs du papier | `const C` (hiver), `const AU` (automne) |
| la lumière selon l'heure | `const SKY` |
| l'ordre des saisons et leurs titres | `const SAISONS`, `PREMIERE` |
| la maison, l'atelier et les arbres du jardin | `function home(A)` |
| la pente du jardin et le bord du lac | `const PROF`, `const yard`, `const wave` |
| l'eau et ses reflets, la glace | `const eau`, `const laque` |
| la forêt, l'autre rive, la route | `const foret`, `const lointain`, `const chemin` |
| les arbres qui changent la saison | `const ARBRES` |
| la danse sur la glace | `const POSES`, `const SUITE` |
| la promenade au panier | `const CHEMIN` |
| la couverture | `function paintCover()` |
| ce que fait le chat | `class Cat` |

Les commentaires du code sont en chinois.

## Bibliothèque et police

- [three.js](https://threejs.org) r170 (licence MIT)
- [EB Garamond](https://fonts.google.com/specimen/EB+Garamond) (licence OFL), chargée depuis Google Fonts
