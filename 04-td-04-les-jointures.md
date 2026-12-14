[← Chapitre précédent](03-td-03-lire-les-premieres-requetes.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-td-05-modifier-et-supprimer.md)

# TD-04 - Les jointures

> **Nature :** atelier de lecture avancée, en autonomie · **Code :** SQL · **Livrable :** un fichier `jointures.sql` dans `td04/`

## Objectifs

Ce TD croise deux tables. Vous savez déjà lire une table ; vous allez maintenant poser une question dont la réponse est répartie entre `album` et `piste`.

À l'issue de ce TD, vous serez capable de :

- écrire une jointure interne et nommer les colonnes qui portent le même nom ;
- filtrer sur une colonne de l'autre table, dans le `WHERE` ;
- écrire une jointure externe et dire quelles lignes elle ajoute ;
- compter par album, y compris pour un album sans piste.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le sujet et le livrable](#td-04-i-le-sujet-et-le-livrable)
- [II. Les données](#td-04-ii-les-donnees)
- [III. Exercice 1 - Joindre deux tables](#td-04-iii-exercice-1-joindre-deux-tables)
- [IV. Exercice 2 - Joindre et filtrer](#td-04-iv-exercice-2-joindre-et-filtrer)
- [V. Exercice 3 - La jointure qui garde tout](#td-04-v-exercice-3-la-jointure-qui-garde-tout)
- [VI. Exercice 4 - Joindre et compter](#td-04-vi-exercice-4-joindre-et-compter)
- [VII. Auto-évaluation](#td-04-vii-auto-evaluation)

<a id="td-04-i-le-sujet-et-le-livrable"></a>

## I. Le sujet et le livrable

Même discothèque, mêmes tables : des albums, et les pistes qu'ils contiennent. La question change de forme. Jusqu'ici elle portait sur une table ; maintenant elle porte sur les deux à la fois : quel album porte telle piste, combien de pistes par album, quel album n'en porte aucune.

**Ce que vous rendez** : `td04/jointures.sql`, avec une requête par question, précédée d'un commentaire qui dit ce qu'elle cherche et combien de lignes vous attendez.

<a id="td-04-ii-les-donnees"></a>

## II. Les données

Reprenez les données du TD 02, puis ajoutez cet album, qui n'a aucune piste :

```sql
INSERT INTO album (id, titre, annee) VALUES (4, 'Giant Steps', 1960);
```

| id | titre | annee |
| --- | --- | --- |
| 1 | Kind of Blue | 1959 |
| 2 | A Love Supreme | 1965 |
| 3 | Bitches Brew | 1970 |
| 4 | Giant Steps | 1960 |

`piste` ne change pas : huit pistes, réparties sur les albums 1, 2 et 3.

Cet album sans piste n'est pas un oubli. Il sert à voir la différence entre une jointure qui ne garde que les correspondances, et une qui garde aussi les lignes sans correspondance.

<a id="td-04-iii-exercice-1-joindre-deux-tables"></a>

## III. Exercice 1 - Joindre deux tables

Affichez, pour chaque piste, son titre et le titre de son album.

Les deux tables ont une colonne qui s'appelle `titre` : nommez chaque colonne dans le résultat, sinon vous ne saurez pas laquelle est laquelle.

<details>
<summary>Corrigé - Exercice 1</summary>

```sql
-- 8 lignes : une par piste, avec l'album qui la porte
SELECT p.titre AS piste, a.titre AS album
FROM piste AS p
JOIN album AS a ON a.id = p.album_id;
```

`JOIN` croise les deux tables sur la condition du `ON` : ici, la clé étrangère égale la clé primaire.

`AS p` et `AS a` donnent un nom court à chaque table. Sans eux, il faudrait écrire `piste.titre` et `album.titre` à chaque colonne.

Une jointure interne ne rend que les lignes qui trouvent une correspondance. L'album 4, sans piste, n'apparaît donc pas.

</details>

<a id="td-04-iv-exercice-2-joindre-et-filtrer"></a>

## IV. Exercice 2 - Joindre et filtrer

1. les pistes de Kind of Blue, avec leur durée ;
2. les pistes des albums parus avant 1962, avec l'année de l'album.

Le filtre porte sur une colonne qui vient de l'autre table. C'est le cas courant, et c'est ce que la jointure rend possible.

<details>
<summary>Corrigé - Exercice 2</summary>

```sql
-- 4 lignes
SELECT p.titre, p.duree
FROM piste AS p
JOIN album AS a ON a.id = p.album_id
WHERE a.titre = 'Kind of Blue';

-- 5 lignes : les 4 de Kind of Blue et Psalm
SELECT p.titre, a.annee
FROM piste AS p
JOIN album AS a ON a.id = p.album_id
WHERE a.annee < 1962;
```

`WHERE` s'écrit après le `ON` et filtre les lignes du résultat, quelle que soit la table d'où elles viennent.

Giant Steps, paru en 1960, satisfait la condition mais n'a aucune piste : une jointure interne ne peut pas le faire apparaître, puisqu'il n'y a pas de ligne en face.

</details>

<a id="td-04-v-exercice-3-la-jointure-qui-garde-tout"></a>

## V. Exercice 3 - La jointure qui garde tout

1. affichez tous les albums et leurs pistes, y compris les albums qui n'en ont aucune ;
2. puis seulement les albums qui n'ont aucune piste.

La première rend neuf lignes. La seconde en rend une. Si votre première requête en rend huit, la jointure est du mauvais côté.

<details>
<summary>Corrigé - Exercice 3</summary>

```sql
-- 9 lignes : 8 pistes, plus Giant Steps avec un titre de piste à NULL
SELECT a.titre AS album, p.titre AS piste
FROM album AS a
LEFT JOIN piste AS p ON p.album_id = a.id;

-- 1 ligne : Giant Steps
SELECT a.titre AS album
FROM album AS a
LEFT JOIN piste AS p ON p.album_id = a.id
WHERE p.titre IS NULL;
```

`LEFT JOIN` garde toutes les lignes de la table de gauche, même celles qui ne trouvent rien à droite. Les colonnes de droite valent alors `NULL`.

`WHERE p.titre IS NULL` ne garde que ces lignes-là : c'est l'anti-jointure, et elle répond à « quels albums n'ont aucune piste ».

`IS NULL` et non `= NULL` : la seconde forme n'est jamais vraie, vous l'avez vu au cours.

Mettre `p.titre IS NULL` dans le `ON` au lieu du `WHERE` donnerait un autre résultat, et la question ne serait plus la même.

</details>

<a id="td-04-vi-exercice-4-joindre-et-compter"></a>

## VI. Exercice 4 - Joindre et compter

Affichez, pour chaque album, son titre, le nombre de pistes qu'il porte et la durée totale de ces pistes. Les albums sans piste doivent apparaître, avec zéro piste.

Attention au compteur : `COUNT(*)` compte les lignes du résultat, or Giant Steps produit bien une ligne, avec une piste à `NULL`. `COUNT(p.id)` compte les identifiants non nuls.

<details>
<summary>Corrigé - Exercice 4</summary>

```sql
SELECT a.titre,
       COUNT(p.id) AS pistes,
       SUM(p.duree) AS total
FROM album AS a
LEFT JOIN piste AS p ON p.album_id = a.id
GROUP BY a.id, a.titre;
```

| titre | pistes | total |
| --- | --- | --- |
| Kind of Blue | 4 | 2161 |
| A Love Supreme | 2 | 897 |
| Bitches Brew | 2 | 1826 |
| Giant Steps | 0 | NULL |

`COUNT(p.id)` rend zéro pour Giant Steps, parce qu'il n'y a aucun identifiant à compter. `COUNT(*)` aurait rendu un, puisqu'une ligne existe.

`SUM` d'aucune valeur vaut `NULL`, pas zéro : la durée totale d'un album sans piste n'est pas connue, elle est vide. Pour afficher zéro, il faudrait `COALESCE(SUM(p.duree), 0)`.

`GROUP BY a.id, a.titre` groupe sur les deux colonnes. Grouper sur `a.id` seul suffit en pratique, l'identifiant étant unique ; nommer aussi le titre évite de dépendre du réglage `ONLY_FULL_GROUP_BY`, qui refuserait la requête autrement.

</details>

<a id="td-04-vii-auto-evaluation"></a>

## VII. Auto-évaluation

Cochez ce que vous avez réellement fait, sans complaisance. Une case non cochée est une piste de révision, pas une faute.

- [ ] Ma jointure de l'exercice 1 rend huit lignes, et chaque colonne porte un nom lisible.
- [ ] Je sais dire pourquoi Giant Steps n'apparaît pas dans une jointure interne.
- [ ] J'ai filtré sur une colonne de l'autre table, et je sais où s'écrit ce `WHERE`.
- [ ] Ma jointure externe rend neuf lignes, et Giant Steps y porte une piste à `NULL`.
- [ ] J'ai trouvé l'album sans piste avec `IS NULL`, et non avec `= NULL`.
- [ ] Mon compteur rend zéro pour Giant Steps, et je sais pourquoi `COUNT(*)` aurait rendu un.
- [ ] Je sais expliquer pourquoi la durée totale de Giant Steps vaut `NULL` et non zéro.

---

[← Chapitre précédent](03-td-03-lire-les-premieres-requetes.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-td-05-modifier-et-supprimer.md)
