[← Chapitre précédent](03-lire-filtrer.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-lire-compter-agreger-et-grouper.md)

# 04 - Lire : joindre

## Objectifs

Une table répond aux questions qui la concernent seule. Dès que la question traverse
deux tables, il faut les croiser, et le résultat du croisement dépend entièrement de
la façon dont on l'écrit.

Ce chapitre traite la jointure : ce qu'elle garde, les formes qu'elle prend, et les
deux pièges qui la font rendre un résultat faux sans afficher d'erreur.

À l'issue de ce chapitre, vous serez capable de :

- nommer les types de jointure et dire ce que chacun conserve ;
- écrire une jointure interne sous ses deux formes et choisir celle qui se relit ;
- lire une jointure externe en distinguant les `NULL` venus des données de ceux que la
  jointure fabrique ;
- reconnaître une condition de filtre qui annule l'effet d'un `LEFT`.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Les types de jointure](#04-i-les-types-de-jointure)
- [Ce qu'il faut retenir](#04-ce-qu-il-faut-retenir)

<a id="04-i-les-types-de-jointure"></a>

## I. Les types de jointure

### A. Les formes de jointure et ce qu'elles gardent

Une jointure croise deux tables sur une condition. La question n'est jamais la
condition, elle est toujours la même : que fait-on des lignes qui n'ont pas de
correspondance de l'autre côté ?

![Les types de jointure sur deux rangées, avec la condition de chacune](assets/deck/jointures-clair.svg)

- `INNER` ne garde que les couples qui se correspondent.
- `LEFT` garde en plus les lignes de gauche sans correspondance, complétées par des
  `NULL` à droite : une absence de valeur, pas un zéro.
- `RIGHT` fait le même travail avec les lignes de droite.
- `ANTI LEFT` garde les lignes de gauche restées seules : un `LEFT JOIN` dont le
  `WHERE` ne retient que les lignes sans correspondance, `WHERE r.id IS NULL`.
- `ANTI RIGHT` fait le même travail à droite : un `RIGHT JOIN` avec
  `WHERE s.id IS NULL`.
- `CROSS` combine chaque ligne d'une table avec chaque ligne de l'autre, sans
  condition : c'est le produit cartésien.

Dans les conditions de la figure, `s` et `r` sont les alias de `salle` et de
`reservation`. L'alias est le nom court donné à une table dans une requête. Il abrège
l'écriture, et il devient obligatoire dès que les deux tables portent une colonne du
même nom, comme `id`.

Trois familles se lisent sur cette figure. La jointure interne est l'intersection :
elle ne rend que les lignes qui ont une correspondance. Les jointures externes
(`LEFT`, `RIGHT`) ajoutent une moitié sans correspondance, remplie de `NULL`. Le
produit cartésien est tout le rectangle, sans condition, et c'est rarement ce que l'on
veut.

Une forme manque en MariaDB. `FULL OUTER JOIN`, l'union des deux côtés, n'existe pas :
la syntaxe est reconnue par d'autres moteurs, MariaDB répond par une erreur de
syntaxe. On obtient le même résultat en réunissant un `LEFT` et un `RIGHT` avec
`UNION`, ce qui coûte deux requêtes pour une information rarement utile.

### B. Joindre, la jointure interne

La jointure interne a deux écritures. La première date du SQL d'origine : les tables
séparées par une virgule dans le `FROM`, et la correspondance posée dans le `WHERE`.

```sql
SELECT *
FROM reservation AS r, salle AS s
WHERE s.id = r.salle_id;
```

Le résultat porte les colonnes des deux tables, dans l'ordre du `FROM`.

| r.id | salle_id | debut | fin | s.id | nom | etage | places |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 09:00 | 10:00 | 1 | A101 | 1 | 12 |
| 2 | 1 | 11:00 | 12:00 | 1 | A101 | 1 | 12 |
| 3 | 1 | 14:00 | 15:00 | 1 | A101 | 1 | 12 |

La virgule du `FROM` joint les tables, et la correspondance tombe dans le `WHERE`,
mêlée aux filtres. Sur trois lignes, personne ne s'y perd. Sur une requête qui filtre
aussi par date, plus rien ne distingue la condition qui croise de celle qui exclut, et
c'est là que les erreurs de jointure naissent.

La seconde écriture sépare les rôles.

```sql
SELECT *
FROM reservation AS r
JOIN salle AS s ON s.id = r.salle_id;
```

Même résultat, et chaque mot-clé garde son rôle : `FROM` nomme les tables, `ON` porte
la correspondance, `WHERE` filtre. C'est la forme à préférer, pour deux raisons : elle
se relit, et elle s'étend à `LEFT` et `RIGHT` en changeant un seul mot.

Reste un défaut de confort, visible dans le tableau : les deux tables ont une colonne
`id`, et le résultat en porte deux du même nom. Un code qui lit `row.id` ne sait plus
laquelle il reçoit. En pratique, on n'écrit pas `SELECT *` : on nomme les colonnes
attendues, et on alias les colonnes homonymes.

### C. LEFT et RIGHT, avec les données

La base du cours contient trois salles et trois réservations : A101 au premier étage
avec 12 places, B204 au deuxième étage sans capacité renseignée, A102 au premier étage
avec 6 places, et les trois réservations portent toutes sur la salle d'identifiant 1,
donc sur A101. Deux salles n'ont jamais été réservées, et ce jeu minuscule suffit à
voir la différence entre les types.

Les tableaux de ce chapitre n'affichent que l'heure de `debut` et de `fin`, pour la
lisibilité : ces colonnes sont des `DATETIME`, elles portent une date et une heure.

```sql
SELECT *
FROM salle AS s
LEFT JOIN reservation AS r ON r.salle_id = s.id;
```

| s.id | nom | etage | places | r.id | salle_id | debut | fin |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | A101 | 1 | 12 | 1 | 1 | 09:00 | 10:00 |
| 1 | A101 | 1 | 12 | 2 | 1 | 11:00 | 12:00 |
| 1 | A101 | 1 | 12 | 3 | 1 | 14:00 | 15:00 |
| 2 | B204 | 2 | **`NULL`** | **`NULL`** | **`NULL`** | **`NULL`** | **`NULL`** |
| 3 | A102 | 1 | 6 | **`NULL`** | **`NULL`** | **`NULL`** | **`NULL`** |

Cinq lignes, et non trois. Le `LEFT` a conservé les deux salles sans réservation et
complété leurs colonnes de droite par des `NULL`. Un `LEFT` ne perd jamais une ligne
de sa table de gauche : c'est exactement la propriété qu'on lui demande, lister des
salles même quand elles n'ont rien à montrer.

Regardez la ligne de B204, et regardez-la deux fois. Tous ses `NULL` ne viennent pas
du même endroit. Ceux des colonnes `r.*` sont fabriqués par la jointure, faute de
réservation. Celui de `places` vient de la donnée elle-même : la capacité de cette
salle n'a jamais été renseignée. Deux `NULL` identiques à l'écran, deux causes
opposées, et une seule des deux est un défaut à corriger.

Le `RIGHT` fait le travail symétrique, en gardant la table de droite.

```sql
SELECT *
FROM salle AS s
RIGHT JOIN reservation AS r ON r.salle_id = s.id;
```

| s.id | nom | etage | places | r.id | salle_id | debut | fin |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | A101 | 1 | 12 | 1 | 1 | 09:00 | 10:00 |
| 1 | A101 | 1 | 12 | 2 | 1 | 11:00 | 12:00 |
| 1 | A101 | 1 | 12 | 3 | 1 | 14:00 | 15:00 |

Cinq lignes redeviennent trois : le `RIGHT` garde toutes les réservations et laisse
tomber les salles sans réservation. Il ne fabrique ici aucune ligne, et ce n'est pas un
hasard : `salle_id` est obligatoire des deux côtés.

Dans le modèle SQLModel, `salle_id: int` n'accepte pas `None`. En SQL, la colonne est
`salle_id INT NOT NULL` depuis le `CREATE TABLE` du chapitre 02. Une réservation sans
salle est donc refusée dans les deux cas, et un `RIGHT` ne peut rien apporter de plus
qu'un `INNER` ici.

D'où la règle d'écriture : `salle LEFT JOIN reservation` et `reservation RIGHT JOIN
salle` sont deux façons de dire la même chose. On garde la table en premier et on
écrit `LEFT`, pour que la requête se lise dans l'ordre de la question posée.

### D. Le piège de NULL

`NULL` n'est pas une valeur, c'est une absence. Toute comparaison à laquelle il
participe rend `NULL`, et un `WHERE` ne retient que ce qui vaut vrai.

```sql
SELECT nom, etage
FROM salle
WHERE etage = NULL;
```

Aucune ligne, et aucune erreur : `= NULL` n'est jamais vrai, pas même pour une ligne
dont l'étage est nul. La forme correcte est `IS NULL`, et son contraire `IS NOT NULL`.

Le même mécanisme se cache dans la négation, où il surprend davantage.

```sql
SELECT nom, etage
FROM salle
WHERE etage <> 1;
```

Sur ce jeu de données, une seule ligne revient, B204. La règle, elle, vaut pour toute
colonne nullable : `<> 1` écarte aussi les lignes dont la valeur est `NULL`, puisque la
comparaison ne rend pas vrai. Un filtre d'exclusion perd donc silencieusement les
lignes inconnues, alors qu'on attendait d'elles qu'elles restent.

Ce défaut devient un piège de jointure dès qu'un `LEFT` entre dans la requête. Voici
la question : lister les salles avec leurs réservations du matin. La réponse naïve
ajoute le filtre au `WHERE`.

```sql
SELECT s.nom, r.id, r.debut
FROM salle AS s
LEFT JOIN reservation AS r ON r.salle_id = s.id
WHERE r.debut < '2026-12-15 11:00:00';
```

Ce que rend cette requête n'est pas ce qu'on croit. Le `WHERE` s'applique après la
jointure, sur les lignes jointes : les deux salles sans réservation portent un
`r.debut` nul, la comparaison ne rend pas vrai, et elles disparaissent. Le `LEFT` a
fabriqué des lignes pour qu'elles soient écartées juste après : le résultat est celui
d'un `INNER`, et la jointure externe n'a servi à rien.

Pour conserver les salles tout en filtrant les réservations, la condition change de
place : elle passe dans le `ON`, qui décide de ce qui se joint, et non de ce qui
survit.

```sql
SELECT s.nom, r.id, r.debut
FROM salle AS s
LEFT JOIN reservation AS r
  ON r.salle_id = s.id AND r.debut < '2026-12-15 11:00:00';
```

A101 apparaît alors avec sa seule réservation du matin, et B204 comme A102 restent
dans le résultat, complétées de `NULL` à droite.

La règle tient en une phrase : un filtre sur la table de droite va dans le `ON`, un
filtre sur la table de gauche reste dans le `WHERE`. Le corollaire vaut pour les
chaînes de jointures : sur trois tables, on enchaîne les `LEFT` jusqu'au bout. Repasser
en `INNER` au milieu de la chaîne jette les lignes nulles produites avant, et annule
tout le travail des jointures externes précédentes.

<a id="04-ce-qu-il-faut-retenir"></a>

## Ce qu'il faut retenir

- Une jointure croise deux tables ; son type décide du sort des lignes sans
  correspondance.
- La jointure interne ne garde que les couples qui se correspondent ; les jointures
  externes ajoutent une moitié, remplie de `NULL`.
- `FULL OUTER JOIN` n'existe pas en MariaDB : on réunit un `LEFT` et un `RIGHT` avec
  `UNION`.
- La forme `JOIN ... ON` sépare les rôles de `FROM`, `ON` et `WHERE`, et s'étend à
  `LEFT` sans réécriture : c'est celle qu'on écrit.
- Tous les `NULL` d'un résultat ne se ressemblent pas : les uns viennent de la
  jointure, les autres de la donnée. Les distinguer est la première lecture à faire.
- `= NULL` n'est jamais vrai ; il faut `IS NULL`.
- Un filtre sur la table de droite placé dans le `WHERE` annule l'effet d'un `LEFT` :
  il va dans le `ON`.

---

[← Chapitre précédent](03-lire-filtrer.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-lire-compter-agreger-et-grouper.md)
