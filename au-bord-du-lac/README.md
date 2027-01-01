# Au bord du lac

*Un livre animé en papier découpé, à ouvrir dans le navigateur*

Une maison bleue et blanche en haut de sa pente, un ponton, un grand lac, et un chat noir et blanc qui se promène autour. Le livre s'ouvre sous la neige, comme sur sa couverture ; au bout de quelques secondes la glace fond et le printemps arrive. Ensuite, chaque fois qu'on secoue un arbre, la saison suivante se répand en ondes autour de son pied, sans changer de page. La maison, les arbres et le lac restent exactement à leur place.

![La couverture, le printemps côté rue, une nuit d'été côté lac, l'automne côté rue, un soir d'automne côté lac et l'hiver côté lac](apercu.jpg)

## Ouvrir le livre

**En ligne :** <https://jujubemeow.github.io/personnel/au-bord-du-lac/>

Le livre marche sur ordinateur et sur téléphone. Il a besoin de WebGL, la 3D du navigateur. Sur un appareil lent, l'image devient un peu moins fine, mais le livre s'ouvre à la même vitesse. Si un message signale que la 3D manque, il faut activer l'accélération matérielle dans les réglages du navigateur, puis le relancer.

Pour l'essayer sur son ordinateur :

```bash
python3 -m http.server 8000
```

puis ouvrir <http://localhost:8000/au-bord-du-lac/> si la commande est lancée à la racine du dépôt.

## Commandes

Il n'y a pas de boutons : tout se fait dans l'image.

| Geste | Action |
| --- | --- |
| Toucher la couverture ou la tirer | ouvrir le livre, qui s'ouvre aussi tout seul |
| Toucher le titre, ou dézoomer jusqu'au bout | le refermer |
| Glisser | tourner autour de la maison, sans limite |
| Molette ou deux doigts | zoomer |
| Secouer un arbre qui perd ses feuilles (le tenir et bouger de gauche à droite) | passer à la saison suivante |
| Déplacer le soleil ou la lune | changer la lumière, de l'aube à la nuit |
| Toucher le soleil ou la lune | passer au moment suivant de la journée |
| Toucher une fenêtre ou la lanterne de l'atelier | l'allumer ou l'éteindre |
| Toucher le sol | appeler le chat |
| Toucher le chat | il ronronne, saute ou se roule par terre ; s'il dort, il se réveille |

Au clavier : `Entrée` ouvre le livre, `←` `→` tournent autour de la maison, `Tab` mène au titre, à la lumière et à l'arbre.

Les saisons avancent dans l'ordre : printemps, été, automne, hiver, puis de nouveau printemps. Si personne ne secoue d'arbre pendant une vingtaine de secondes, le grand arbre le fait une fois tout seul et laisse tomber quelques pétales, pour montrer le geste.

Le son démarre au premier toucher et s'arrête quand on referme le livre ou qu'on change d'onglet.

## Ce qu'on y voit

- **Le printemps** : vingt-cinq secondes de pluie, puis quinze secondes d'éclaircie et un petit morceau d'arc-en-ciel. Le pommetier est en fleurs, des tulipes poussent côté lac. Une famille de ratons laveurs dérive sur un tronc et, au loin, deux silhouettes traversent le lac en barque sous un seul parapluie.
- **L'été** : les hortensias fleurissent et des pétales volent ; à la nuit tombée, ils deviennent des lucioles. Des bernaches du Canada nagent en file avec leurs petits. Au loin, une silhouette nage, une autre avance debout sur une planche à pagaie.
- **L'automne** : les érables, les feuilles qui tombent, le pommier chargé de pommes. Un castor et son petit traversent le lac. Sur l'autre rive, une silhouette se promène avec un panier et cueille, une autre l'accompagne.
- **L'hiver** : la neige, les hortensias emballés et le lac gelé, où deux silhouettes dansent. Une biche et son faon marchent vers la forêt et laissent leurs traces, devant la maison comme derrière.
- **Côté rue** : un seul étage, le porche et son tas de bois, le bac rayé, les massifs.
- **Côté lac** : la maison a deux étages, avec le grand balcon blanc. Le jardin descend en pente douce jusqu'au ponton et au canoë rouge.
- **La lumière** : le soleil et la lune laissent sur l'eau une fine colonne de reflets, qui les suit quand on les déplace. Elle disparaît sous la pluie et quand on regarde le lac d'en haut.
- **Le chat** : il court, saute, s'assoit et fait sa toilette. Il va sur la glace en hiver, mais jamais dans l'eau le reste de l'année. La nuit, si on le laisse tranquille, il monte dormir sur le toit, contre la cheminée, comme sur la couverture ; s'il pleut, il s'abrite.
- **Les sons** : la pluie, l'eau, le vent et les feuilles, très doucement ; presque rien les nuits d'hiver. Ils sont fabriqués par le code, il n'y a aucun enregistrement.

## Contenu du dossier

```text
au-bord-du-lac/
├── README.md
├── index.html            textes, dessins, animations et sons
├── three.module.min.js   bibliothèque 3D
└── apercu.jpg
```

Le dossier s'appelait d'abord « sous-la-neige ». Ce dossier existe toujours à côté, avec une seule petite page qui mène à la nouvelle adresse : les anciens liens marchent encore.

Il n'y a aucune image dans la page : les pièces de papier, la couverture, les silhouettes et le chat sont dessinés par le code de `index.html`.

| Pour changer… | Chercher dans `index.html` |
| --- | --- |
| les couleurs du papier | `const C` (hiver), `const PR` (printemps), `const ET` (été), `const AU` (automne) |
| la lumière selon l'heure | `const SKY` |
| l'ordre des saisons et leurs titres | `const SAISONS`, `PREMIERE` |
| la maison, l'atelier et les arbres du jardin | `function home(A)` |
| la pente du jardin et le bord du lac | `const PROF`, `const yard`, `const wave` |
| l'eau, ses reflets et la lumière dessus, la glace | `const eau`, `const laque`, `const glace` |
| la pluie, l'éclaircie, l'arc-en-ciel | `const meteo`, `const arc` |
| la forêt, l'autre rive, la route | `const foret`, `const lointain`, `const chemin` |
| les arbres qui changent la saison | `const ARBRES` |
| la taille des silhouettes | `const ADULTE`, `HF`, `HM` |
| la danse sur la glace | `const POSES`, `const SUITE` |
| la promenade au panier | `const CHEMIN` |
| les animaux du lac | `OIES`, `CASTORS`, `RATONS` |
| la biche et son faon | `const troupeau` |
| la couverture | `function paintCover()` |
| ce que fait le chat | `class Cat` |
| les sons | `const son` |

Les commentaires du code sont en chinois.

## Bibliothèque et police

- [three.js](https://threejs.org) r170 (licence MIT)
- [EB Garamond](https://fonts.google.com/specimen/EB+Garamond) (licence OFL), réduite aux lettres utiles et jointe à la page

La page ne demande rien à un autre site, sauf si la copie de three.js du dossier ne se charge pas : elle essaie alors jsDelivr.
