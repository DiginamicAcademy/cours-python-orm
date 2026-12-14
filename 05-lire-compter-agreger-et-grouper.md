[← Chapitre précédent](04-lire-joindre.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-update-and-delete.md)

# 05 - Lire : compter, agréger et grouper

## Objectifs

Une lecture rend des lignes ; un comptage rend des nombres, et ces nombres ne
portent plus les lignes qui les ont produits. Une fois qu'une requête a répondu
`3`, plus rien ne dit quelles lignes ont été comptées, ni si l'une valait `NULL`.

À l'issue de ce chapitre, vous serez capable de :

- compter des lignes et des valeurs, calculer une moyenne sans se tromper de
  diviseur, et dire ce que chaque agrégat ignore ;
- découper une table en groupes, et expliquer le groupe unique que forme une
  table sans découpage ;
- filtrer des lignes avant le regroupement, des groupes après, et dire pourquoi
  les deux filtres ne s'échangent pas ;
- lire l'ordre réel d'exécution d'un `SELECT` et en déduire où chaque clause peut
  vivre.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Compter](#05-i-compter)
- [II. Filtrer les groupes](#05-ii-filtrer-les-groupes)
- [Le TD 04](#05-le-td-04)
- [Correction - Une jointure, écrite en SQLModel](#05-correction-une-jointure-ecrite-en-sqlmodel)
- [Ce qu'il faut retenir](#05-ce-qu-il-faut-retenir)

<a id="05-i-compter"></a>

## I. Compter

### A. Compter les lignes et les valeurs

`COUNT` existe en deux formes, qui ne comptent pas la même chose.

- `COUNT(*)` compte les lignes, qu'elles portent des valeurs ou non.
- `COUNT(colonne)` compte les valeurs et laisse les `NULL` de côté.

Sur les trois salles du cours, `COUNT(*)` rend 3, comme `COUNT(etage)`. Compter
`places` ne porterait que sur deux lignes : le `NULL` de B204 n'est pas une
valeur à compter.

```sql
SELECT COUNT(*) AS lignes
FROM salle;
```

Sans alias, l'en-tête de la colonne est l'expression elle-même, `COUNT(*)` ;
l'alias lui donne un nom stable et lisible.

### B. Les agrégats

Cinq fonctions prennent une colonne et rendent une valeur pour l'ensemble des
lignes : `COUNT`, `SUM`, `AVG`, `MIN` et `MAX`. Ce sont les **agrégats**. Ce sont
les cinq de ce cours : MariaDB en connaît d'autres, comme `GROUP_CONCAT`, qui
réunit les valeurs d'un groupe en une seule chaîne.

```sql
SELECT MIN(places), AVG(places) AS moyenne, MAX(places)
FROM salle;
```

`MIN` rend 6, `MAX` rend 12. `AVG` rend `9.0000`, et ce chiffre est la leçon du
chapitre : la somme des capacités connues vaut 18, divisée par deux et non par
trois, le `NULL` de B204 étant écarté. Une moyenne se calcule sur les valeurs
présentes ; l'ignorer fait publier une capacité moyenne fausse, sans erreur
levée.

`SUM` et `AVG` ignorent les `NULL`, `MIN` et `MAX` aussi. La somme d'aucune
valeur n'est donc pas zéro, mais `NULL`, qui veut dire "je ne sais pas" et non
"rien".

Un agrégat sans `GROUP BY` porte sur la table entière, qui forme un seul groupe :
la requête rend une ligne unique.

### C. Le regroupement

`GROUP BY` découpe la table en autant de groupes qu'il existe de valeurs
distinctes dans la colonne citée, et chaque groupe rend une ligne.

```sql
SELECT etage, COUNT(*), SUM(places)
FROM salle
GROUP BY etage;
```

L'étage 1 porte deux salles, l'étage 2 une seule : deux lignes, avec les totaux
de chaque groupe. `SUM(places)` de l'étage 2 vaut `NULL`, sa seule salle n'ayant
pas de capacité.

La règle : chaque colonne du `SELECT` est soit **groupée**, soit **agrégée**.
Une colonne libre n'a pas de valeur unique pour le groupe, et la base doit en
choisir une.

```sql
SELECT etage, nom, COUNT(*)   -- nom n'est ni groupé ni agrégé
FROM salle
GROUP BY etage;
```

MariaDB laisse passer : `ONLY_FULL_GROUP_BY` existe chez elle, et refuse cette
requête par l'erreur 1055 quand il est actif, mais il n'est pas dans le `sql_mode`
par défaut de la version 11.4.2. La requête passe donc en développement et change
de résultat après un changement de serveur.

Les deux refus portent des numéros différents : `1055` pour une colonne libre à
côté d'un `GROUP BY`, `1140` pour une colonne libre à côté d'un agrégat sans
`GROUP BY`.

<a id="05-ii-filtrer-les-groupes"></a>

## II. Filtrer les groupes

### A. Filtrer un groupe

`HAVING` filtre les groupes, là où `WHERE` filtre les lignes. Il s'écrit après le
`GROUP BY`, et sa condition peut porter sur un agrégat.

```sql
SELECT etage, COUNT(*), SUM(places)
FROM salle
GROUP BY etage
HAVING SUM(places) > 10;
```

Une seule ligne revient : l'étage 1, deux salles, 18 places. L'étage 2 tombe :
sa somme vaut `NULL`, et `NULL > 10` n'est ni vrai ni faux. Un groupe dont
l'agrégat est `NULL` est écarté sans message.

C'est le piège du `NULL` du chapitre 03 : une absence ne se compare pas, elle
s'écarte. Pour garder ces groupes, écrire `HAVING SUM(places) IS NULL`.

### B. L'ordre des étapes

Un `SELECT` s'écrit en commençant par le mot `SELECT`, mais la base le lit des
tables vers la sortie.

| Étape | Clause | Ce qu'elle reçoit | Ce qu'elle produit |
| --- | --- | --- | --- |
| 1 | `FROM`, `JOIN` | les tables nommées | toutes les lignes croisées |
| 2 | `WHERE` | ces lignes | les lignes qui passent le filtre |
| 3 | `GROUP BY` | ces lignes | un groupe par valeur |
| 4 | `HAVING` | ces groupes | les groupes qui passent le filtre |
| 5 | `SELECT` | ces groupes | une ligne par groupe, une seule sans `GROUP BY` |
| 6 | `DISTINCT` | ces lignes de sortie | les doublons retirés |
| 7 | `ORDER BY` | ces lignes | les lignes triées |
| 8 | `LIMIT`, `OFFSET` | ces lignes triées | la page demandée |

Deux conséquences :

- un alias du `SELECT` n'existe pas au moment du `WHERE`. MariaDB le tolère dans
  le `HAVING` et le `ORDER BY`, qui viennent après, mais c'est une tolérance de
  moteur, pas une règle de langage ;
- `ORDER BY` s'applique après le regroupement : trier des groupes se fait sur la
  colonne groupée ou sur un agrégat.

### C. WHERE avant, HAVING après

- `FROM salle` rend les trois salles : A101, B204 et A102.
- `WHERE places > 10` n'en garde qu'une, A101 : B204 n'a pas de capacité, A102 en
  a 6.
- `GROUP BY etage` forme un seul groupe, l'étage 1, avec une salle et 12 places.
- `HAVING SUM(places) > 20` écarte ce groupe, et le résultat est vide.

Les deux filtres ne s'échangent pas. Demander si l'étage 1 a au moins 15 places
donne oui tant que le `WHERE` n'a pas retiré A102, la somme valant 18 ; il donne
non si le filtre de lignes s'applique d'abord, la somme tombant à 12. Le `WHERE`
change les groupes avant qu'ils se forment, `HAVING` juge des groupes
constitués.

D'où la question avant d'écrire l'un ou l'autre : le filtre porte-t-il sur une
ligne, ou sur un calcul mené sur plusieurs lignes ?

<a id="05-le-td-04"></a>

## Le TD 04

Le [TD 04 - Les jointures](TD/TD-04-les-jointures.md) clôt les jointures et les
compte. Il vient après ce chapitre parce que son dernier exercice fait les deux à
la fois : il croise `album` et `piste`, puis compte les pistes de chaque album.

Les trois premiers exercices travaillent la jointure seule : joindre, filtrer sur
une colonne de l'autre table, garder les lignes sans correspondance. Le quatrième
demande, pour chaque album, son titre, le nombre de ses pistes et leur durée
totale, albums sans piste compris. Il réunit les deux pièges du comptage :
`COUNT(*)` compte la ligne que fabrique la jointure externe, `COUNT(p.id)` les
identifiants présents.

<a id="05-correction-une-jointure-ecrite-en-sqlmodel"></a>

## Correction - Une jointure, écrite en SQLModel

```python
from sqlmodel import select

jointure = select(Piste, Album).join(Album, Piste.album_id == Album.id)

with Session(engine) as session:
    for piste, album in session.exec(jointure):
        print(piste.titre, album.titre)
```

- `select(Piste, Album)` demande deux objets par ligne ; la boucle les déballe
  dans l'ordre du `select`, qui ne se devine pas : une `Piste`, puis un `Album`.
- `.join(Album, ...)` remplace le `JOIN ... ON ...` du SQL, condition comprise.
- `isouter=True` donne la jointure externe : Giant Steps apparaît, avec `None` en
  face.

Le comptage de l'exercice 4 suit le même chemin, avec `func.count(Piste.id)` et
`.group_by(Album.id, Album.titre)` : Giant Steps ressort avec zéro, là où
`func.count()` aurait rendu un.

<a id="05-ce-qu-il-faut-retenir"></a>

## Ce qu'il faut retenir

- `COUNT(*)` compte les lignes ; `COUNT(colonne)` compte les valeurs et laisse
  les `NULL` de côté.
- `SUM` et `AVG` ignorent les `NULL` : une moyenne se divise par le nombre de
  valeurs présentes, pas par le nombre de lignes. La somme d'aucune valeur vaut
  `NULL`, pas zéro.
- Sans `GROUP BY`, toute la table forme un seul groupe, et la requête rend une
  seule ligne.
- Chaque colonne du `SELECT` est soit groupée, soit agrégée. `ONLY_FULL_GROUP_BY`
  refuse le reste par l'erreur 1055, ou par l'erreur 1140 quand la requête agrège
  sans `GROUP BY`, mais il n'est pas actif par défaut en MariaDB 11.4.2 : le
  silence du moteur n'est pas une autorisation.
- `WHERE` filtre les lignes avant le regroupement, `HAVING` filtre les groupes
  après : le même seuil ne répond pas à la même question.
- L'exécution va de `FROM` à `LIMIT`, non de `SELECT` à `LIMIT` : d'où l'alias
  invisible dans le `WHERE`.

---

[← Chapitre précédent](04-lire-joindre.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-update-and-delete.md)
