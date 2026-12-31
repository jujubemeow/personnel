# 包换 · Échange garanti

*Un petit sudoku rituel et satirique, à ouvrir dans le navigateur*

Une maison ordinaire en Chine, dans les années 1980. Devant l'autel rouge, un guérisseur vend des pilules censées changer une fille en garçon. En chinois, le dicton 酸儿辣女 associe l'acide aux garçons et le piment aux filles : ici, on lui demande donc d'échanger un piment contre un abricot vert. Le sudoku est la cérémonie, les six pilules sont le remède, et la suite montre ce que cela coûte à l'enfant et à sa mère.

Il n'y a aucun personnage à l'image, seulement des objets : un bol retourné, des soucoupes, une vieille télévision, un calendrier, une paire de souliers rouges brodés.

![Le guérisseur annonce ses règles, le sachet de pilules, la bannière de remerciement, le fruit que l'on ouvre et ses fils qui s'étirent, les souliers rouges près de l'enfant](apercu.jpg)

> L'œuvre parle de la préférence pour les garçons, de médicaments pris sous la contrainte et du rejet d'un enfant intersexe.

## Ouvrir la page

**En ligne :** <https://jujubemeow.github.io/personnel/bao-huan/>

La page marche sur téléphone et sur ordinateur. Les textes sont en chinois ; les principaux sont traduits plus bas. Le son démarre au premier toucher : on y entend un bébé pleurer. Le haut-parleur, en haut à droite, le coupe.

Pour l'essayer sur son ordinateur :

```bash
python3 -m http.server 8000
```

puis ouvrir <http://localhost:8000/bao-huan/> si la commande est lancée à la racine du dépôt.

## Déroulement

| Étape | Geste |
| --- | --- |
| Disposer les offrandes | toucher une case vide, puis une soucoupe ; les six sortes ne se répètent ni en ligne ni en colonne |
| Une case refuse l'offrande | c'est la place d'un piment : elle reste vide |
| Tout est en place | toucher le bol retourné |
| Donner le remède | toucher la soucoupe de pilules, une pilule à la fois |
| Ouvrir le fruit | le tirer vers la gauche ou la droite, ou le toucher plusieurs fois ; les fils entre les deux moitiés s'étirent et cassent un à un |
| La famille veut que tout devienne acide | toucher les autres cases, ou refuser avec « 不换了 » |

L'étiquette « 规矩 » (les règles), en haut à gauche, rappelle les consignes. La flèche en bas à gauche annule le dernier geste. Si l'appareil demande moins d'animations, elles sont réduites. Si le navigateur ferme la page tout seul, elle reprend à la même étape ; un rechargement volontaire recommence tout.

## Ce qui est écrit

| Chinois | Français | Qui parle |
| --- | --- | --- |
| 要换酸，先摆供。 | Pour avoir de l'acide, préparez d'abord les offrandes. | le guérisseur |
| 横竖六样，重了不灵。 | Six sortes dans chaque sens ; si l'une se répète, ça ne marche pas. | le guérisseur |
| 我心诚 | Mon cœur est sincère | le bouton |
| 辣换酸，二百块；酸换辣，没人问。 | Du piment à l'acide, deux cents yuans ; de l'acide au piment, personne ne demande. | le sachet |
| 当妈的不想吃。 | La mère ne veut pas en prendre. | |
| 苦也得咽，都是为它好。 | Même amer, il faut avaler, c'est pour son bien. | la belle-mère |
| 药到辣除 | « Le remède arrive, le piment s'en va », d'après la formule 药到病除 (le remède arrive, le mal s'en va). | la bannière offerte par la famille |
| 生男生女都一样 | Garçon ou fille, c'est pareil. | la télévision, un slogan officiel de l'époque |
| 生男生男都一样 | Garçon ou garçon, c'est pareil. | la télévision, une fois le remède « efficace » |
| 造孽，生出个怪物。 | Quel malheur, elle a mis au monde un monstre. | la grand-mère |
| 都怪她，肚子不争气。 | C'est sa faute, son ventre n'est bon à rien. | le père |
| 当妈的抹了把泪，说是辣的。 | La mère s'essuie les yeux et dit que c'est le piment. | |
| 那六粒，叫转胎丸。 | Ces six pilules s'appellent *zhuantaiwan*. | l'enfant |
| 换不了男女，只会害孩子。 | Elles ne changent pas le sexe, elles ne font que nuire à l'enfant. | l'enfant |
| 药是逼妈妈吃的，骂是我和妈妈挨的。 | Le remède, on a forcé maman à le prendre ; les insultes, c'est maman et moi qui les recevons. | l'enfant |
| 不是怪物，也不怪妈妈。 | Je ne suis pas un monstre, et ce n'est pas la faute de maman. | l'enfant |
| 心疼我的，只有妈妈。 | La seule qui ait mal pour moi, c'est maman. | l'enfant |
| 妈妈说，不酸不辣，不丢人。 | Maman dit : ni acide ni piment, il n'y a pas de honte. | l'enfant |

Les fautes de caractères sur les étiquettes, le sachet et les billets du guérisseur sont voulues.

## Contenu du dossier

```text
bao-huan/
├── README.md
├── index.html    textes, animations et sons
├── g/            objets et décor
├── t/            phrases manuscrites
├── lines.js      taille et lecture de chaque phrase
├── tex.js        toile, mur, placard et sol de terre
├── cry.js        pleurs du bébé
└── apercu.jpg
```

Les objets, la toile et le décor viennent d'images générées avec Midjourney et Nano Banana, puis détourées, retouchées et assemblées par du code. Les écritures, les billets et la bannière sont dessinés par du code. Les pleurs et les autres sons sont synthétisés, il n'y a aucun enregistrement.

| Pour changer… | Chercher dans `index.html` |
| --- | --- |
| la grille | `SOL`, `GIV` |
| les règles du guérisseur | `function how()` |
| les pilules et les répliques | `GREEN`, `WORD` |
| l'ouverture du fruit et les larmes | `FIB` (les fils), `async function pry()`, `async function weep(` |
| la pièce et le placard | `function room()`, `function place()` |
| la fin et les souliers | `async function melt()`, `async function mama(` |
| l'effet vieux téléviseur | `#tv` |

## Source

Selon la presse chinoise, les produits vendus sous le nom de *zhuantaiwan* (转胎丸 ou 转胎药) sont des androgènes, comme la méthyltestostérone. Ils ne peuvent pas changer le sexe du fœtus, mais peuvent masculiniser les organes génitaux externes d'une fille : [The Paper, 2020](https://www.thepaper.cn/newsDetail_forward_10291974).

## Polices

- [Yuji Boku](https://fonts.google.com/specimen/Yuji+Boku) (licence OFL), pour l'enseigne et les inscriptions de l'autel
- [Ma Shan Zheng](https://fonts.google.com/specimen/Ma+Shan+Zheng) (licence OFL), pour la bannière
- Noto Serif CJK et Noto Sans CJK (licence OFL), pour les caractères imprimés et comme point de départ des écritures à la main
