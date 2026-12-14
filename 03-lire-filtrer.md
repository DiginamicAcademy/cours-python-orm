[← Chapitre précédent](02-ecrire-le-schema-et-les-donnees.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-lire-joindre.md)

# 03 - Lire : filtrer

## Objectifs

Une lecture qui rend toute une table n'est pas une lecture, c'est un transfert. Ce
qui distingue une requête utile d'un vidage de base tient en deux décisions :
quelles colonnes sortent, et quelles lignes sont gardées.

À l'issue de ce chapitre, vous serez capable de :

- écrire un `SELECT` dans l'ordre de ses clauses, et savoir lesquelles sont
  facultatives ;
- choisir les colonnes qui sortent plutôt que de toutes les demander ;
- filtrer des lignes sur une comparaison, puis combiner deux conditions ;
- remplacer une suite de `OR` par `IN` ;
- traiter l'absence d'une valeur, qui ne se compare pas avec `=` ;
- trier, borner et paginer un résultat sans dépendre d'un ordre qui n'existe pas ;
- traduire chacune de ces lectures en SQLModel.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. La forme d'une requête](#03-i-la-forme-d-une-requete)
- [Le TD 03](#03-le-td-03)
- [Correction - Ce que devient un SELECT en SQLModel](#03-correction-ce-que-devient-un-select-en-sqlmodel)
- [Ce qu'il faut retenir](#03-ce-qu-il-faut-retenir)

<a id="03-i-la-forme-d-une-requete"></a>

## I. La forme d'une requête

### A. Les sept clauses

Une requête de lecture s'écrit toujours dans le même ordre, et chaque clause a un
rôle.

```sql
SELECT          -- les colonnes rendues
  colonnes
FROM            -- la table lue
  table
WHERE           -- les lignes gardées
  condition sur les lignes
GROUP BY        -- les lignes rassemblées par valeur
  colonne de regroupement
HAVING          -- les groupes gardés
  condition sur les groupes
ORDER BY        -- l'ordre de sortie
  colonne
LIMIT           -- le nombre de lignes rendues
  n
```

`SELECT` et `FROM` sont les deux seules clauses obligatoires. Tout le reste est
facultatif : une requête sans autre clause rend la table entière.

`GROUP BY` et `HAVING`, qui rassemblent des lignes pour compter ou moyenner, sont
laissés de côté ; les cinq autres clauses sont l'objet de ce qui suit.

### B. Choisir les colonnes

```sql
SELECT * FROM salle;
SELECT nom, places FROM salle;
```

L'étoile rend toutes les colonnes, dans l'ordre du schéma, celui où elles ont été
créées. Nommer les colonnes restreint le résultat, et l'ordre de la liste est
celui des colonnes rendues : `SELECT places, nom` sort les deux dans l'autre sens.

Le nombre de lignes ne dépend jamais des colonnes demandées, seulement des tables
lues et des filtres appliqués.

`SELECT *` dépanne à la console, et se paie ailleurs : les colonnes inutiles
voyagent jusqu'au client, et la forme du résultat change le jour où une colonne
est ajoutée.

### C. Les opérateurs et les mots-clés

```sql
SELECT nom, places FROM salle WHERE nom = 'A101';
```

Sans `WHERE`, la requête rend toutes les lignes ; avec, elle ne garde que celles
dont la condition est vraie.

| Opérateur | Ce qu'il fait |
| --- | --- |
| `=` | égal à |
| `<>` | différent de |
| `>` `<` `>=` `<=` | plus grand, plus petit, et leurs égalités |
| `BETWEEN ... AND ...` | dans un intervalle, bornes comprises |

`<>` et `!=` font exactement la même chose : aucune des deux écritures n'est plus
correcte que l'autre.

Les mots-clés se placent entre deux conditions : `AND` exige que les deux soient
vraies, `OR` se contente d'une seule, `NOT` inverse une condition.

`AND` se lie plus fort que `OR` : `a OR b AND c` se lit `a OR (b AND c)`. Devant
un mélange des deux, les parenthèses ne sont pas une élégance : elles sont la
seule façon de dire ce qu'on veut dire.

Une valeur texte s'écrit entre guillemets simples, une valeur numérique sans.
Comparer un texte dépend de l'interclassement de la colonne : en `_ci`,
`= 'a101'` trouve `A101` ; en `_bin`, la même comparaison ne rend rien.

### D. Filtrer les lignes

```sql
SELECT nom, places FROM salle WHERE places >= 10 AND places <= 20;
```

`BETWEEN` dit la même chose en une comparaison.

```sql
SELECT nom, places FROM salle WHERE places BETWEEN 10 AND 20;
```

Les bornes sont incluses : `BETWEEN 10 AND 20` garde 10 et 20, là où
`> 10 AND < 20` les écarte tous les deux.

Reste l'absence. `etage` accepte `NULL` pour une salle dont l'étage est inconnu,
et l'absence ne se compare à rien.

```sql
SELECT nom FROM salle WHERE etage = NULL;    -- ne rend jamais aucune ligne
SELECT nom FROM salle WHERE etage IS NULL;   -- rend les salles sans étage
```

`NULL` n'est pas une valeur, c'est l'absence de valeur : `NULL = NULL` ne vaut ni
vrai ni faux, et la comparaison rend `NULL`, que le filtre traite comme non
satisfait. Le test d'absence s'écrit `IS NULL`, son contraire `IS NOT NULL`. Le
même piège attend `<>` : `etage <> 1` écarte en silence la ligne dont l'étage est
inconnu.

### E. Filtrer sur plusieurs valeurs

```sql
SELECT nom FROM salle WHERE etage = 1 OR etage = 2;
SELECT nom FROM salle WHERE etage IN (1, 2);
```

Les deux requêtes rendent le même résultat. `IN` est le raccourci d'une suite de
`OR` portant sur la même colonne, et il devient le seul lisible dès la troisième
valeur : quatre `OR` empilés se relisent mal.

`IN` ne relie que des valeurs d'une même colonne ; deux conditions sur deux
colonnes différentes s'écrivent avec `AND`. `NOT IN` existe, pour écarter une
liste de valeurs.

### F. Filtrer autrement

```sql
SELECT DISTINCT etage FROM salle;
SELECT nom FROM salle WHERE nom LIKE 'A%';
```

`DISTINCT` porte sur la ligne entière du résultat, pas sur une colonne. Avec deux
colonnes demandées, deux lignes ne sont doublons que si les deux valeurs sont
identiques : `SELECT DISTINCT etage, places` rend une ligne par couple, pas par
étage.

`LIKE` compare un motif, pas une valeur. `%` remplace une suite de caractères, y
compris vide, et `_` remplace un seul caractère : `'A%'` garde tout ce qui
commence par A, `'_101'` les valeurs de quatre caractères finissant par 101.
Comme `=`, `LIKE` suit l'interclassement de la colonne.

### G. Trier et paginer

```sql
SELECT nom, places FROM salle ORDER BY places DESC, nom ASC;
SELECT nom FROM salle ORDER BY id LIMIT 10 OFFSET 20;
```

`ORDER BY` accepte plusieurs colonnes, et leur ordre compte : ici par places
décroissantes, deux salles de même capacité départagées par leur nom croissant.
`ASC` est le défaut, `DESC` l'inverse.

Sans `ORDER BY`, l'ordre n'est pas garanti, même s'il paraît stable : le moteur
rend souvent les lignes dans l'ordre d'insertion, et cet ordre change
après une suppression ou un changement de version. Une pagination bâtie dessus
saute ou répète des lignes.

`LIMIT` borne le nombre de lignes, `OFFSET` en saute un nombre. `LIMIT 10` sans
`ORDER BY` ne rend donc pas les dix premières lignes, il en rend dix, sans dire
lesquelles. Une pagination stable se trie sur une colonne unique, l'identifiant.

L'écriture des deux clauses n'est pas la même partout : MariaDB écrit
`LIMIT n OFFSET m`, et SQLite accepte en plus `LIMIT m, n`, où l'ordre des deux
nombres s'inverse. Recopier l'une dans l'autre base ne lève aucune erreur : la
requête rend simplement d'autres lignes.

<a id="03-le-td-03"></a>

## Le TD 03

Le TD met ces clauses en pratique sur la discothèque du TD 02, dont les tables
sont déjà remplies. Chaque question s'écrit en SQL, puis se traduit en SQLModel,
et le nombre de lignes attendu s'annonce avant l'exécution : c'est là que se voit
une erreur de raisonnement.

[TD 03 - Lire, les premières requêtes](TD/TD-03-lire-les-premieres-requetes.md)

<a id="03-correction-ce-que-devient-un-select-en-sqlmodel"></a>

## Correction - Ce que devient un SELECT en SQLModel

```python
from sqlmodel import Session, select

requete = select(Album).where(Album.annee < 1960)

with Session(engine) as session:
    for album in session.exec(requete):
        print(album.titre, album.annee)
```

Quatre choses se lisent dans ces sept lignes.

- `select(Album)` désigne la table à lire, et non ses colonnes : l'équivalent du
  `FROM`.
- `.where(...)` porte le filtre, et prend une comparaison Python écrite avec les
  colonnes de la classe, jamais une chaîne : elle ferait passer la valeur dans le
  texte de la requête, et ouvrirait la porte à une injection SQL.
- Deux `.where()` de suite valent un `AND`. Pour un `OR`, il faut le dire, avec
  `or_` de SQLAlchemy.
- Le résultat est fait d'objets : `album.titre` fonctionne, `album["titre"]` non.

`session.exec(requete)` exécute la requête et rend un résultat parcourable ;
`.all()` en fait une liste, `.first()` en prend la première ligne ou `None`. La
requête ne part pas à sa construction : elle est un objet, que la session
transforme en lecture.

Le bloc `with` borne la session : à la sortie, les objets ne sont plus rattachés à
rien, et un attribut non chargé lève `DetachedInstanceError`.

<a id="03-ce-qu-il-faut-retenir"></a>

## Ce qu'il faut retenir

- Un `SELECT` s'écrit dans l'ordre de ses clauses ; seules `SELECT` et `FROM` sont
  obligatoires.
- `AND` se lie plus fort que `OR` : devant un mélange, on met des parenthèses.
- `NULL` n'est pas une valeur : `= NULL` ne rend rien, `IS NULL` teste l'absence,
  et `<>` écarte en silence la ligne sans valeur.
- `IN` remplace une suite de `OR` sur une même colonne, `BETWEEN` une double
  borne, bornes comprises.
- Sans `ORDER BY`, aucun ordre n'est garanti ; une pagination se trie sur une
  colonne unique.
- En SQLModel, `select` et `where` désignent la table et le filtre, et le résultat
  est fait d'objets lus pendant que la session est ouverte.

---

[← Chapitre précédent](02-ecrire-le-schema-et-les-donnees.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-lire-joindre.md)
