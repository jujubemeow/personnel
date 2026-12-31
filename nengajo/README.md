# 年賀状 (nengajō)

*Une carte de vœux japonaise animée, façon estampe gravée sur bois, à ouvrir dans le navigateur*

> **Version Japon** : une carte en japonais pour la nouvelle année 2027 (令和九年).

Une nuit de neige à Kaga : la lagune Shibayama-gata, le pavillon flottant éclairé, le mont Hakusan au loin. Deux personnes sous leurs parapluies de papier regardent le feu d'artifice. Dessous, une lettre au pinceau, écrite à la verticale sur du papier réglé.

## Ouvrir la carte

**En ligne :** <https://jujubemeow.github.io/personnel/nengajo/>

La carte marche sur ordinateur et sur téléphone. Les polices sont incluses, rien n'est chargé depuis un autre site.

Pour l'essayer sur son ordinateur :

```bash
python3 -m http.server 8000
```

puis ouvrir <http://localhost:8000/nengajo/> si la commande est lancée à la racine du dépôt.

## Commandes

| Geste | Action |
| --- | --- |
| Toucher le ciel | lancer un feu d'artifice |
| お便りを読む | descendre à la lettre (sur téléphone) |
| 音を出す / 音を消す | mettre ou couper le son |
| 花火をもう一度 | revenir à l'image et lancer le bouquet final |

Sur téléphone, le ciel reste en haut de l'écran pendant qu'on lit la lettre. Sur grand écran, la lettre et l'estampe sont côte à côte. Le son est coupé au départ. Si l'appareil demande moins d'animations, elles sont désactivées.

## Ce qu'on y voit

- **L'estampe** : trait noir, couleurs en aplats légèrement décalées, dégradés du ciel, grain du bois et marges de papier washi
- **Les feux d'artifice** : des *wabi*, d'un seul ton orangé comme à l'époque d'Edo, avec leur reflet dans l'eau
- **La lettre** : papier à filets rouges et branche de prunier pâle ; sans ponctuation, comme le veut l'usage des cartes du Nouvel An
- **La citation** : « La neige est une lettre envoyée du ciel », du physicien Nakaya Ukichirō, né à Kaga

## Contenu du dossier

```text
nengajo/
├── README.md
├── index.html    lettre, mise en page, feux d'artifice, neige et sons
├── print.webp    l'estampe
├── mask.webp     le grain du bois et les découpes, appliqués aux feux d'artifice
├── washi.webp    le papier de la lettre
└── sprig.webp    la branche de prunier
```

Les images ont été dessinées par du code. Il n'y a aucun fichier son : la cloche, le koto et les feux d'artifice sont synthétisés dans le navigateur.

| Pour changer… | Chercher dans `index.html` |
| --- | --- |
| le texte de la lettre | `class="dan"` |
| la couleur des feux d'artifice | `const stops` |
| leurs formes | `const KIND` |
| le bouquet final | `const finale` |
| la mélodie | `const SONG` |

Les inscriptions en haut et la signature en bas de l'estampe font partie de `print.webp`.

## Polices

[Yuji Syuku et Yuji Boku](https://fonts.google.com/?query=Yuji) et [Shippori Mincho](https://fonts.google.com/specimen/Shippori+Mincho) (licence OFL), réduites aux caractères utilisés. Un caractère absent des Yuji a été recomposé à partir de deux autres.
