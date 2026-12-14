[← Chapitre précédent](04-td-04-les-jointures.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-td-06-les-relations-n-n.md)

# TD-05 - Modifier et supprimer

> **Nature :** atelier d'écriture, en autonomie · **Code :** SQL puis Python · **Livrable :** un dossier `td05/` et deux fichiers

## Objectifs

Ce TD écrit dans la base. Il modifie des lignes, en supprime, et regarde à chaque fois combien de lignes ont bougé. La dernière partie est la plus dense : le même travail en SQLModel, où l'on n'écrit pas d'`UPDATE` dans la plupart des cas.

À l'issue de ce TD, vous serez capable de :

- modifier une ligne désignée par sa clé primaire, et lire le nombre de lignes touchées ;
- mesurer la portée d'un `UPDATE` qui n'a pas de `WHERE`, puis revenir en arrière ;
- supprimer une ligne, et reconnaître le refus d'une clé étrangère ;
- changer une contrainte pour passer en `ON DELETE CASCADE`, et voir ce qu'elle entraîne ;
- modifier par l'objet en SQLModel, puis en masse, et savoir laquelle des deux formes vous voulez.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le sujet et le livrable](#td-05-i-le-sujet-et-le-livrable)
- [II. Les données](#td-05-ii-les-donnees)
- [III. Exercice 1 - Modifier une ligne](#td-05-iii-exercice-1-modifier-une-ligne)
- [IV. Exercice 2 - Mesurer la portée d'un UPDATE](#td-05-iv-exercice-2-mesurer-la-portee-d-un-update)
- [V. Exercice 3 - Supprimer, et se faire refuser](#td-05-v-exercice-3-supprimer-et-se-faire-refuser)
- [VI. Exercice 4 - La suppression en cascade](#td-05-vi-exercice-4-la-suppression-en-cascade)
- [VII. Exercice 5 - Le même travail en SQLModel](#td-05-vii-exercice-5-le-meme-travail-en-sqlmodel)
- [VIII. Auto-évaluation](#td-05-viii-auto-evaluation)

<a id="td-05-i-le-sujet-et-le-livrable"></a>

## I. Le sujet et le livrable

Toujours la même discothèque : `album` et `piste`, remplies au TD 02, complétées au TD 04 par un album sans piste.

**Ce que vous rendez**, dans un dossier `td05/` :

- `ecritures.sql`, avec les requêtes des exercices 1 à 4 ;
- `ecritures.py`, avec l'exercice 5 ;
- `connexion.py` et `modeles.py`, repris des TD précédents.

Chaque requête d'écriture est précédée d'un commentaire qui dit combien de lignes vous attendez. La base vous rend ce nombre à chaque exécution : c'est le seul retour dont vous disposez, et c'est celui qu'il faut lire.

Avant de commencer, notez l'état de départ. Il servira à vérifier que vous savez y revenir :

```sql
SELECT COUNT(*) FROM piste;
SELECT SUM(duree) FROM piste;
```

<a id="td-05-ii-les-donnees"></a>

## II. Les données

| id | titre | annee |
| --- | --- | --- |
| 1 | Kind of Blue | 1959 |
| 2 | A Love Supreme | 1965 |
| 3 | Bitches Brew | 1970 |
| 4 | Giant Steps | 1960 |

Huit pistes, réparties sur les albums 1, 2 et 3. L'album 4 n'en porte aucune.

Si votre base a été modifiée au TD précédent, rejouez les `INSERT` du TD 02 et le quatrième album du TD 04 avant de continuer. Les nombres attendus dans les corrigés dépendent de cet état exact.

<a id="td-05-iii-exercice-1-modifier-une-ligne"></a>

## III. Exercice 1 - Modifier une ligne

1. La piste 3 s'appelle `Blue in Green` et dure 337 secondes. Portez sa durée à 347.
2. L'album 1 est paru en 1959 ; portez son année à 1960, puis remettez-la à 1959.

Regardez à chaque fois le nombre de lignes touchées que la base vous rend.

<details>
<summary>Corrigé - Exercice 1</summary>

```sql
-- 1 ligne
UPDATE piste SET duree = 347 WHERE id = 3;

-- 1 ligne
UPDATE album SET annee = 1960 WHERE id = 1;

-- 1 ligne, retour à l'état initial
UPDATE album SET annee = 1959 WHERE id = 1;
```

Une écriture sans `WHERE` n'est pas une erreur de syntaxe : elle touche toutes les lignes, et la base le dit en rendant leur nombre.

La clause `WHERE` d'un `UPDATE` se lit exactement comme celle d'un `SELECT`. Si vous doutez de ce qu'elle vise, écrivez-la d'abord en `SELECT` et regardez les lignes qui sortent.

</details>

<a id="td-05-iv-exercice-2-mesurer-la-portee-d-un-update"></a>

## IV. Exercice 2 - Mesurer la portée d'un UPDATE

1. Ajoutez dix secondes à toutes les pistes de l'album 1. Notez le nombre de lignes touchées.
2. Ajoutez dix secondes à toutes les pistes, sans condition. Notez le nombre de lignes touchées.
3. Retirez dix secondes à toutes les pistes, puis vérifiez que la somme des durées est revenue à sa valeur de départ.

L'étape 3 n'est pas un détail : c'est ce qu'on fait quand on a touché trop large, et qu'on n'avait pas de transaction pour annuler.

<details>
<summary>Corrigé - Exercice 2</summary>

```sql
-- 4 lignes : les quatre pistes de Kind of Blue
UPDATE piste SET duree = duree + 10 WHERE album_id = 1;

-- 8 lignes : toute la table
UPDATE piste SET duree = duree + 10;

-- 8 lignes : retour à l'état initial
UPDATE piste SET duree = duree - 10;
```

`SET duree = duree + 10` calcule à partir de la valeur de chaque ligne, pas d'une constante : c'est ce qui permet d'ajouter sans connaître les durées.

Le `WHERE` d'un `UPDATE` s'applique à la ligne telle qu'elle est avant l'écriture. Une condition sur `duree` ne verrait donc pas la valeur ajoutée dans la même requête.

Sans transaction, il n'y a pas de bouton « annuler ». Le seul retour possible est une écriture inverse, écrite de mémoire, et elle se trompe dès qu'une autre écriture s'est glissée entre-temps.

</details>

<a id="td-05-v-exercice-3-supprimer-et-se-faire-refuser"></a>

## V. Exercice 3 - Supprimer, et se faire refuser

1. Supprimez la piste `Psalm`.
2. Essayez de supprimer l'album 2, qui la portait.
3. Essayez de supprimer l'album 4, qui ne porte aucune piste.

L'étape 2 doit échouer. Lisez le message d'erreur en entier : il nomme la contrainte et les deux tables.

<details>
<summary>Corrigé - Exercice 3</summary>

```sql
-- 1 ligne
DELETE FROM piste WHERE titre = 'Psalm';

-- refus : Cannot delete or update a parent row:
-- a foreign key constraint fails (`fk_piste_album`), erreur 1451
DELETE FROM album WHERE id = 2;

-- 1 ligne : Giant Steps ne porte aucune piste
DELETE FROM album WHERE id = 4;
```

La contrainte `fk_piste_album` est en `RESTRICT`, qui est le défaut : la base refuse de laisser une piste orpheline, donc elle refuse de supprimer l'album qui en porte encore une.

L'album 2 ne pouvait plus être supprimé par la piste `Psalm`, qu'on venait de supprimer, mais par les autres : `Acknowledgement` le retient toujours. Le refus porte sur la table entière, pas sur la ligne qu'on vient d'enlever.

L'album 4 part sans bruit, parce que rien ne le retient. Supprimer une ligne sans enfant n'a jamais posé de question à une base.

</details>

<a id="td-05-vi-exercice-4-la-suppression-en-cascade"></a>

## VI. Exercice 4 - La suppression en cascade

1. Changez la contrainte : supprimez-la, puis reposez-la avec `ON DELETE CASCADE`.
2. Supprimez l'album 3, et comptez les pistes restantes.
3. Remettez la contrainte en `RESTRICT` à la fin, pour laisser la base dans son état d'origine.

<details>
<summary>Corrigé - Exercice 4</summary>

```sql
ALTER TABLE piste DROP FOREIGN KEY fk_piste_album;

ALTER TABLE piste
  ADD CONSTRAINT fk_piste_album
  FOREIGN KEY (album_id) REFERENCES album(id)
  ON DELETE CASCADE;

-- 1 ligne pour l'album, et les 2 pistes de Bitches Brew partent avec lui
DELETE FROM album WHERE id = 3;

SELECT COUNT(*) FROM piste;   -- 4 restantes

-- retour en arrière
ALTER TABLE piste DROP FOREIGN KEY fk_piste_album;

ALTER TABLE piste
  ADD CONSTRAINT fk_piste_album
  FOREIGN KEY (album_id) REFERENCES album(id);
```

Le `DELETE` annonce une ligne, et c'est vrai : c'est ce que la requête demande. La cascade est un effet de la contrainte, pas de la requête, et la base ne le compte pas dans ce nombre.

`CASCADE` s'écrit en connaissance de cause. Ici, supprimer un album efface une œuvre entière, et rien dans la requête ne le laisse voir.

</details>

<a id="td-05-vii-exercice-5-le-meme-travail-en-sqlmodel"></a>

## VII. Exercice 5 - Le même travail en SQLModel

C'est la partie la plus dense du TD. Trois écritures, trois formes différentes.

1. **Par l'objet.** Lisez la piste 3, ajoutez-lui dix secondes, validez. Rien d'autre.
2. **En masse.** Ajoutez cent secondes à toutes les pistes de l'album 1, sans les lire.
3. **En suppression.** Supprimez la piste 8 par son objet, puis videz d'un coup les pistes de plus de 1000 secondes.

<details>
<summary>Corrigé - Exercice 5</summary>

```python
from sqlmodel import Session, delete, select, update
from connexion import engine
from modeles import Piste

# 1. par l'objet : lire, modifier, valider
with Session(engine) as session:
    piste = session.get(Piste, 3)
    piste.duree += 10
    session.commit()

# 2. en masse : une requete, sans lire les lignes
with Session(engine) as session:
    session.exec(
        update(Piste).where(Piste.album_id == 1).values(duree=Piste.duree + 100)
    )
    session.commit()

# 3. suppression d'un objet, puis suppression en masse
with Session(engine) as session:
    piste = session.get(Piste, 8)
    session.delete(piste)
    session.commit()

with Session(engine) as session:
    session.exec(delete(Piste).where(Piste.duree > 1000))
    session.commit()
```

`session.get(Piste, 3)` lit une ligne par sa clé primaire. L'objet rendu reste suivi par la session : modifier son attribut suffit, et le `commit` écrit la différence. Il n'y a pas d'`UPDATE` à écrire, et pas de `add` à faire sur un objet déjà suivi.

Le `UPDATE` que vous n'écrivez pas existe quand même : SQLModel le fabrique en comparant l'objet à ce qu'il a lu. C'est pour cela qu'il faut lire avant de modifier.

`update(...).values(...)` et `delete(...)` sont l'autre chemin : la base travaille seule, sans qu'aucune ligne ne remonte en Python. C'est plus rapide sur un grand volume, et c'est aussi plus dangereux, parce que rien ne vous montre ce que vous visez avant de le toucher.

Un `session.exec` d'écriture ne rend pas d'objets. Le `commit` valide, et la session relit les objets à la demande : après lui, la valeur affichée par `piste.duree` est celle de la base.

</details>

<a id="td-05-viii-auto-evaluation"></a>

## VIII. Auto-évaluation

Cochez ce que vous avez réellement fait, sans complaisance. Une case non cochée est une piste de révision, pas une faute.

- [ ] Je lis le nombre de lignes touchées à chaque écriture, et je l'avais annoncé avant.
- [ ] J'ai fait l'`UPDATE` sans `WHERE`, et j'ai su revenir à l'état initial par une écriture inverse.
- [ ] Je sais expliquer pourquoi l'album 2 refuse de partir alors que sa piste `Psalm` a été supprimée.
- [ ] J'ai changé la contrainte en `CASCADE`, supprimé un album, et compté les pistes qui sont parties.
- [ ] J'ai remis la contrainte en `RESTRICT` à la fin.
- [ ] Mon `DELETE` en cascade n'a annoncé qu'une ligne, et je sais pourquoi.
- [ ] J'ai modifié par l'objet en SQLModel, sans écrire d'`UPDATE`.
- [ ] J'ai écrit une modification en masse, et je peux dire ce qu'elle ne fait pas par rapport à la première.

---

[← Chapitre précédent](04-td-04-les-jointures.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-td-06-les-relations-n-n.md)
