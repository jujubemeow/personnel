# 中文 · Le chinois

*Une autre façon de construire une langue*

Présentation interactive en français sur la langue chinoise : une couverture et 19 pages, où l'on avance étape par étape.

![Quatre pages de la présentation](apercu.jpg)

## Ouvrir la présentation

**En ligne :** <https://jujubemeow.github.io/personnel/presentation-le-chinois/>

Sur un téléphone, on touche l'écran pour avancer. Si l'onglet manque de mémoire et se recharge, la version légère s'ouvre à la place : une image par étape, sans animation. Elle est aussi là : <https://jujubemeow.github.io/personnel/presentation-le-chinois/leger.html>

**Sans Internet :** télécharger [`Le-chinois-hors-ligne.html`](Le-chinois-hors-ligne.html) (bouton « Download raw file » sur GitHub), puis l'ouvrir dans Chrome. Tout est dans ce fichier.

Si on ouvre `index.html` directement par un double-clic, des effets manquent aux pages 1 et 7. Pour l'essayer sur son ordinateur, il faut un serveur :

```bash
python3 -m http.server 8000
```

## Commandes

| Touche | Action |
| --- | --- |
| `→`, `Espace` ou clic | étape suivante |
| `←` | étape précédente |
| `F` | plein écran |
| `M` | liste des pages |

Un clic sur un mot chinois ou sur sa prononciation le fait lire à voix haute. Les voix sont celles de l'ordinateur et du navigateur : il faut les tester avant de présenter. Le minnan n'a pas de voix.

## Pages

1. Comment dit-on « thé » dans votre langue ?
2. Deux grandes familles
3. Une langue ou plusieurs ?
4. Une même origine
5. Comment est né le mandarin standard ?
6. Les tons
7. N'offrez jamais une horloge !
8. Une grammaire sans conjugaison
9. Ce qui est difficile quand même
10. Un petit mot, une émotion
11. Que mange-t-on en chinois ?
12. Petits pièges du chinois
13. Un cheval de 3000 ans
14. Dessiner et combiner
15. Le sens et le son
16. Les caractères aujourd'hui
17. La beauté des caractères
18. La beauté de la langue
19. Retour au thé

## Contenu du dossier

```text
presentation-le-chinois/
├── README.md
├── index.html                   textes, mise en page et animations
├── leger.html                   version légère pour les téléphones
├── leger/                       ses images, une par étape
├── img/
├── fonts/
├── apercu.jpg
└── Le-chinois-hors-ligne.html   la présentation en un seul fichier
```

Le fichier hors ligne et la version légère sont des copies de la version web : après une modification, il faut les refaire.

## Sources

**Peintures**

- Page 5 : Xu Yang, *Pékin en 1767* ; portrait de Jiang Shunfu, dynastie Ming, Musée de Nankin
- Page 10 : *Dames à la coiffure fleurie*, attribué à Zhou Fang, Musée provincial du Liaoning
- Page 12 : Huizong des Song, *Pinsons et bambous* ; deux scènes d'été et d'hiver de la dynastie Song
- Page 13 : cheval de Zhao Mengfu, dynastie Yuan
- Page 18 : paysage composé à partir d'œuvres de Luo Zhichuan, Gong Kai, Ma Yuan et d'une œuvre attribuée à Zhao Lingrang

Les couleurs ont été changées et les images découpées pour la présentation.

**Porcelaines bleu et blanc**, Chine, Rijksmuseum, Amsterdam (domaine public, CC0)

- Page 1 : [théière à cartouches en forme de feuilles](http://hdl.handle.net/10934/RM0001.COLLECT.2532), vers 1700-1724, AK-RBK-16309-A
- Pages 1 et 10 : [tasse hexagonale à la grue](http://hdl.handle.net/10934/RM0001.COLLECT.23237), vers 1700, AK-RBK-14763
- Page 19 : [théière en forme de cloche à rameaux fleuris](https://hdl.handle.net/10934/RM0001.COLLECT.2529), vers 1700-1724, AK-RBK-14942-A

**Horloge** (page 7) : [horloge de cheminée](https://www.metmuseum.org/art/collection/search/204556), John et Myles Brockbanks, Londres, vers 1791-1806, Metropolitan Museum of Art, New York (domaine public, CC0)

**Polices :** Cardo, Lora, Noto Serif CJK SC et Zhi Mang Xing (licence OFL) ; FreeSerif (GPL avec exception pour les polices).
