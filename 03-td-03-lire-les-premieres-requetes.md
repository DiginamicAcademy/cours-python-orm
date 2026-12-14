[← Chapitre précédent](03-persister-et-interroger.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)

# TD-03 - Lire, les premières requêtes

> **Nature :** atelier de lecture, en autonomie · **Code :** SQL puis Python · **Livrable :** un dossier `td03/` et deux fichiers

## Objectifs

Ce TD ne crée rien et ne remplit rien : il lit. Vous reprenez les tables du TD 02, telles quelles, et vous leur posez des questions. Chaque question s'écrit d'abord en SQL, puis se traduit en SQLModel.

À l'issue de ce TD, vous serez capable de :

- choisir les colonnes qui sortent, plutôt que de tout demander ;
- filtrer les lignes sur une comparaison ;
- combiner deux conditions avec `AND`, puis filtrer sur plusieurs valeurs avec `IN` ;
- écrire la même lecture en SQLModel, avec `select` et `where` ;
- dire, pour chaque requête, combien de lignes elle doit rendre et pourquoi.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le sujet et le livrable](#td-03-i-le-sujet-et-le-livrable)
- [II. Les données du TD 02](#td-03-ii-les-donnees-du-td-02)
- [III. Exercice 1 - Choisir les colonnes](#td-03-iii-exercice-1-choisir-les-colonnes)
- [IV. Exercice 2 - Filtrer les lignes](#td-03-iv-exercice-2-filtrer-les-lignes)
- [V. Exercice 3 - Filtrer sur plusieurs valeurs](#td-03-v-exercice-3-filtrer-sur-plusieurs-valeurs)
- [VI. Exercice 4 - Les mêmes lectures en SQLModel](#td-03-vi-exercice-4-les-memes-lectures-en-sqlmodel)
- [VII. Auto-évaluation](#td-03-vii-auto-evaluation)

<a id="td-03-i-le-sujet-et-le-livrable"></a>

## I. Le sujet et le livrable

Vous travaillez toujours sur la discothèque du TD 02 : des albums, et les pistes qu'ils contiennent. Les tables existent et sont remplies. Aucune instruction de ce TD ne les modifie.

**Ce que vous rendez**, dans un dossier `td03/` :

- `requetes.sql`, avec les requêtes des exercices 1 à 3, chacune précédée d'un commentaire qui dit ce qu'elle cherche ;
- `lectures.py`, avec l'exercice 4 ;
- `connexion.py`, repris du TD 02.

Avant chaque requête, écrivez en commentaire le nombre de lignes que vous attendez. Vous comparerez ensuite avec ce que la base rend : c'est là que se voit une erreur de raisonnement, avant même de la voir à l'écran.

<a id="td-03-ii-les-donnees-du-td-02"></a>

## II. Les données du TD 02

Si votre base ne contient plus ces lignes, rejouez les deux `INSERT` du TD 02. Tout ce qui suit s'appuie sur ces valeurs exactes.

`album`

| id | titre | annee |
| --- | --- | --- |
| 1 | Kind of Blue | 1959 |
| 2 | A Love Supreme | 1965 |
| 3 | Bitches Brew | 1970 |

`piste`

| id | titre | duree | album_id |
| --- | --- | --- | --- |
| 1 | So What | 545 | 1 |
| 2 | Freddie Freeloader | 586 | 1 |
| 3 | Blue in Green | 337 | 1 |
| 4 | All Blues | 693 | 1 |
| 5 | Acknowledgement | 469 | 2 |
| 6 | Psalm | 428 | 2 |
| 7 | Pharaoh''s Dance | 1220 | 3 |
| 8 | Sanctuary | 606 | 3 |

La durée est en secondes. Neuf minutes et cinq secondes s'écrivent `545`.

<a id="td-03-iii-exercice-1-choisir-les-colonnes"></a>

## III. Exercice 1 - Choisir les colonnes

Trois requêtes, dans cet ordre :

1. toutes les colonnes de tous les albums ;
2. seulement le titre et l'année des albums ;
3. seulement le titre et la durée des pistes.

Pour chacune, dites avant de l'exécuter combien de lignes et combien de colonnes vont sortir.

<details>
<summary>Corrigé - Exercice 1</summary>

```sql
-- 3 lignes, 3 colonnes : tout, dans l'ordre du schéma
SELECT * FROM album;

-- 3 lignes, 2 colonnes : ce qu'on demande seulement
SELECT titre, annee FROM album;

-- 8 lignes, 2 colonnes
SELECT titre, duree FROM piste;
```

`SELECT *` rend les colonnes dans l'ordre où elles ont été créées. Il dépanne, mais il fait voyager des colonnes dont on n'a pas besoin, et il change de forme le jour où la table change.

Le nombre de lignes ne dépend pas des colonnes demandées, seulement des tables lues et des filtres.

</details>

<a id="td-03-iv-exercice-2-filtrer-les-lignes"></a>

## IV. Exercice 2 - Filtrer les lignes

Trois requêtes :

1. les pistes qui durent plus de 500 secondes ;
2. les albums parus avant 1960 ;
3. les pistes de l'album 1 qui durent moins de 400 secondes.

La troisième demande deux conditions à la fois.

<details>
<summary>Corrigé - Exercice 2</summary>

```sql
-- 5 lignes : So What, Freddie Freeloader, All Blues, Pharaoh's Dance, Sanctuary
SELECT titre, duree FROM piste WHERE duree > 500;

-- 1 ligne : Kind of Blue
SELECT titre, annee FROM album WHERE annee < 1960;

-- 1 ligne : Blue in Green
SELECT titre, duree FROM piste
WHERE album_id = 1 AND duree < 400;
```

`AND` garde la ligne quand les deux conditions sont vraies. Sur des nombres, `>` et `<` excluent la valeur citée : `duree < 400` ne garde pas une piste de 400 secondes pile.

Les trois requêtes lisent une seule table. Deux conditions sur la même table ne demandent aucune jointure.

</details>

<a id="td-03-v-exercice-3-filtrer-sur-plusieurs-valeurs"></a>

## V. Exercice 3 - Filtrer sur plusieurs valeurs

Deux requêtes :

1. les pistes des albums 1 et 3 ;
2. les albums parus en 1959 ou en 1970.

Écrivez chacune deux fois : une fois avec `OR`, une fois avec `IN`. Les deux formes rendent le même résultat.

<details>
<summary>Corrigé - Exercice 3</summary>

```sql
-- 6 lignes, par OR
SELECT titre, album_id FROM piste WHERE album_id = 1 OR album_id = 3;

-- 6 lignes, les mêmes, par IN
SELECT titre, album_id FROM piste WHERE album_id IN (1, 3);

-- 2 lignes : Kind of Blue et Bitches Brew
SELECT titre, annee FROM album WHERE annee IN (1959, 1970);
```

`IN (1, 3)` est un raccourci pour une suite de `OR` sur la même colonne. Dès qu'il y a plus de deux valeurs, `IN` reste lisible là où les `OR` s'empilent.

Deux conditions sur des colonnes différentes ne s'écrivent pas avec `IN` : c'est `AND` qui les relie.

</details>

<a id="td-03-vi-exercice-4-les-memes-lectures-en-sqlmodel"></a>

## VI. Exercice 4 - Les mêmes lectures en SQLModel

Reprenez les trois requêtes de l'exercice 2 et écrivez-les en SQLModel, dans `lectures.py`. Le cours projette la traduction ; ce TD la fait écrire.

Le point de départ, à compléter :

```python
from sqlmodel import Session, select
from connexion import engine
from modeles import Album, Piste

with Session(engine) as session:
    requete = select(Album)
    for album in session.exec(requete):
        print(album.titre, album.annee)
```

Affichez ensuite les trois résultats de l'exercice 2, puis comparez-les à ce que la base vous a rendu en SQL. Les lignes doivent être les mêmes, dans le même ordre.

<details>
<summary>Corrigé - Exercice 4</summary>

```python
from sqlmodel import Session, select
from connexion import engine
from modeles import Album, Piste

with Session(engine) as session:
    # les pistes de plus de 500 secondes
    longues = session.exec(select(Piste).where(Piste.duree > 500)).all()

    # les albums parus avant 1960
    anciens = session.exec(select(Album).where(Album.annee < 1960)).all()

    # les pistes de l'album 1 qui durent moins de 400 secondes
    courtes = session.exec(
        select(Piste)
        .where(Piste.album_id == 1)
        .where(Piste.duree < 400)
    ).all()

for piste in longues:
    print(piste.titre, piste.duree)

for album in anciens:
    print(album.titre, album.annee)

for piste in courtes:
    print(piste.titre, piste.duree)
```

`select(Album)` désigne la table. `.where(...)` prend une comparaison écrite avec la colonne de la classe, pas avec une chaîne de caractères.

Deux `.where()` de suite valent un `AND` : c'est la même chose que la troisième requête de l'exercice 2.

Le résultat est fait d'objets : `album.titre` fonctionne, `album["titre"]` non. La base n'a rien rendu de différent, c'est la forme qui change.

</details>

<a id="td-03-vii-auto-evaluation"></a>

## VII. Auto-évaluation

Cochez ce que vous avez réellement fait, sans complaisance. Une case non cochée est une piste de révision, pas une faute.

- [ ] Mes trois requêtes de l'exercice 1 sortent le nombre de lignes et de colonnes que j'avais annoncé.
- [ ] Je sais expliquer pourquoi `SELECT *` n'est pas la bonne réponse par défaut.
- [ ] Ma requête à deux conditions de l'exercice 2 rend une seule ligne, et je sais dire laquelle des deux conditions écarte quoi.
- [ ] J'ai écrit chaque requête de l'exercice 3 en `OR` et en `IN`, et obtenu le même résultat.
- [ ] Mon `lectures.py` rend les mêmes lignes que mes requêtes SQL de l'exercice 2.
- [ ] Je sais dire ce que fait `session.exec`, et ce que fait `.where`.
- [ ] Je peux montrer la différence entre `album.titre` et `album["titre"]`.

---

[← Chapitre précédent](03-persister-et-interroger.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)
