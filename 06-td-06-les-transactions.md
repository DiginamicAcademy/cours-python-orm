[← Chapitre précédent](05-td-05-modifier-et-supprimer.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-td-07-les-relations-n-n.md)

# TD-06 - Les transactions

> **Nature :** atelier, en autonomie · **Code :** SQL puis Python · **Livrable :** un dossier `td06/` et deux fichiers

## Objectifs

Ce TD écrit plusieurs lignes qui doivent tenir ensemble. Un album et ses pistes, ce n'est pas trois écritures indépendantes : c'est un tout, qui existe entièrement ou pas du tout. La transaction est ce qui le garantit.

À l'issue de ce TD, vous serez capable de :

- regrouper plusieurs écritures dans une transaction et la valider d'un bloc ;
- annuler une transaction, et montrer que rien n'a été écrit ;
- reconnaître ce que produit une interruption sans transaction ;
- retrouver la même chose en SQLModel, où la session est la transaction.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le sujet et le livrable](#td-06-i-le-sujet-et-le-livrable)
- [II. L'état de départ](#td-06-ii-l-etat-de-depart)
- [III. Exercice 1 - Une écriture en deux temps](#td-06-iii-exercice-1-une-ecriture-en-deux-temps)
- [IV. Exercice 2 - La même, annulée](#td-06-iv-exercice-2-la-meme-annulee)
- [V. Exercice 3 - Sans transaction](#td-06-v-exercice-3-sans-transaction)
- [VI. Exercice 4 - La session est la transaction](#td-06-vi-exercice-4-la-session-est-la-transaction)
- [VII. Auto-évaluation](#td-06-vii-auto-evaluation)

<a id="td-06-i-le-sujet-et-le-livrable"></a>

## I. Le sujet et le livrable

Même discothèque, mêmes tables. Vous allez y ajouter un album et ses pistes, trois fois de suite, de trois façons différentes : validée, annulée, puis interrompue en cours de route.

**Ce que vous rendez**, dans un dossier `td06/` :

- `transactions.sql`, avec les exercices 1 à 3 ;
- `transactions.py`, avec l'exercice 4 ;
- `connexion.py` et `modeles.py`, repris des TD précédents.

Avant chaque transaction, dites ce que la base contiendra après. C'est la seule façon de vérifier autre chose que « la requête n'a pas planté ».

<a id="td-06-ii-l-etat-de-depart"></a>

## II. L'état de départ

L'album 4, `Giant Steps`, ne porte aucune piste. Les albums 1, 2 et 3 portent leurs huit pistes.

```sql
SELECT id, titre, annee FROM album ORDER BY id;
SELECT COUNT(*) FROM piste;
```

Notez les deux résultats. Tout ce qui suit se vérifie par rapport à cet état.

<a id="td-06-iii-exercice-1-une-ecriture-en-deux-temps"></a>

## III. Exercice 1 - Une écriture en deux temps

Ajoutez l'album 5, `Time Out`, paru en 1959, et ses deux pistes : la piste 9, `Blue Rondo à la Turk`, 403 secondes, et la piste 10, `Take Five`, 324 secondes. Le tout dans une seule transaction, validée à la fin.

Puis vérifiez : trois lignes de plus, et l'album 5 porte bien ses deux pistes.

<details>
<summary>Corrigé - Exercice 1</summary>

```sql
START TRANSACTION;

INSERT INTO album (id, titre, annee) VALUES (5, 'Time Out', 1959);
INSERT INTO piste (id, titre, duree, album_id) VALUES (9, 'Blue Rondo à la Turk', 403, 5);
INSERT INTO piste (id, titre, duree, album_id) VALUES (10, 'Take Five', 324, 5);

COMMIT;

SELECT id, titre FROM album WHERE id = 5;
SELECT id, titre FROM piste WHERE album_id = 5;
```

`START TRANSACTION` ouvre le bloc. Les trois `INSERT` s'accumulent sans être visibles des autres connexions. `COMMIT` les écrit tous à la fois.

Tant que le `COMMIT` n'a pas parlé, une autre session ouverte sur la même base ne voit rien de ce que vous avez écrit.

</details>

<a id="td-06-iv-exercice-2-la-meme-annulee"></a>

## IV. Exercice 2 - La même, annulée

Refaites exactement la même chose, mais terminez par `ROLLBACK` au lieu de `COMMIT`. Mêmes identifiants, mêmes valeurs.

Vérifiez que la base est revenue exactement à son état de départ : ni album 5, ni piste 9, ni piste 10. Les identifiants sont de nouveau libres, ce qui prouve qu'aucune ligne n'a été écrite.

<details>
<summary>Corrigé - Exercice 2</summary>

```sql
START TRANSACTION;

INSERT INTO album (id, titre, annee) VALUES (5, 'Time Out', 1959);
INSERT INTO piste (id, titre, duree, album_id) VALUES (9, 'Blue Rondo à la Turk', 403, 5);
INSERT INTO piste (id, titre, duree, album_id) VALUES (10, 'Take Five', 324, 5);

ROLLBACK;

SELECT COUNT(*) FROM album;   -- 4
SELECT COUNT(*) FROM piste;   -- 8
```

`ROLLBACK` défait tout ce que la transaction a fait, sans exception. C'est le bouton « annuler » que l'`UPDATE` sans `WHERE` n'avait pas au TD 05.

Une transaction se termine toujours de l'une des deux façons : validée ou annulée. Il n'y a pas de troisième sortie.

</details>

<a id="td-06-v-exercice-3-sans-transaction"></a>

## V. Exercice 3 - Sans transaction

1. Faites les trois mêmes `INSERT`, sans `START TRANSACTION`.
2. Simulez une interruption : n'exécutez que les deux premiers, puis fermez la session SQL et ouvrez-en une autre.
3. Regardez ce que contient la base.

Puis nettoyez, pour laisser la base dans son état de départ :

```sql
DELETE FROM piste WHERE album_id = 5;
DELETE FROM album WHERE id = 5;
```

<details>
<summary>Corrigé - Exercice 3</summary>

```sql
INSERT INTO album (id, titre, annee) VALUES (5, 'Time Out', 1959);
INSERT INTO piste (id, titre, duree, album_id) VALUES (9, 'Blue Rondo à la Turk', 403, 5);
-- interruption ici : la connexion est fermée

-- dans une nouvelle session :
SELECT id, titre FROM album WHERE id = 5;        -- l'album est là
SELECT COUNT(*) FROM piste WHERE album_id = 5;   -- 1 seule piste
```

Sans `START TRANSACTION`, chaque requête est sa propre transaction : le serveur est en `autocommit`, et il valide dès qu'il a répondu.

L'interruption laisse une base cohérente au sens des contraintes, et fausse au sens du métier : un album avec une piste au lieu de deux. Aucune contrainte ne peut s'y opposer, parce que rien n'est en violation.

C'est le cas que la transaction existe pour empêcher. Sans elle, il n'y a pas d'écriture « en deux temps », seulement deux écritures.

</details>

<a id="td-06-vi-exercice-4-la-session-est-la-transaction"></a>

## VI. Exercice 4 - La session est la transaction

Trois écritures à faire en SQLModel :

1. une transaction validée : ajoutez l'album `Time Out` et ses deux pistes dans une même session, avec un seul `commit` à la fin ;
2. une transaction annulée : les mêmes ajouts, mais sortez de la session **sans** `commit` ;
3. une transaction mixte : un `commit` après l'album, un `rollback` après la première piste.

Pour chacune, dites ce que la base contient après, avant de regarder.

<details>
<summary>Corrigé - Exercice 4</summary>

```python
from sqlmodel import Session, select
from connexion import engine
from modeles import Album, Piste

# 1. validee d'un bloc
with Session(engine) as session:
    album = Album(titre="Time Out", annee=1959)
    session.add(album)
    session.flush()              # attribue album.id sans valider
    session.add(Piste(titre="Blue Rondo à la Turk", duree=403, album_id=album.id))
    session.add(Piste(titre="Take Five", duree=324, album_id=album.id))
    session.commit()

# 2. sortie sans commit : rien n'est ecrit
with Session(engine) as session:
    session.add(Album(titre="Mingus Ah Um", annee=1959))
# la session se ferme ici, sans commit

# 3. mixte : l'album reste, la piste non
with Session(engine) as session:
    session.add(Album(titre="A Love Supreme", annee=1965))
    session.commit()
    session.add(Piste(titre="Resolution", duree=437, album_id=1))
    session.rollback()
```

`Session` **est** la transaction. Il n'y a pas de `START TRANSACTION` à écrire : elle s'ouvre avec la session et se referme au premier `commit` ou `rollback`.

Sortir du bloc `with` sans `commit` annule : le `rollback` est alors implicite. Ce n'est pas une erreur silencieuse, c'est la garantie qu'un `with` ne laisse rien derrière lui.

Chaque `commit` referme une transaction et en ouvre une autre. Dans la troisième écriture, l'album est donc bel et bien dans la base, et la piste n'y est pas : les deux ajouts n'appartenaient pas à la même transaction.

Sous une session ouverte, un `add` non validé est visible **de cette session seule** : elle relit ce qu'elle a en attente. Une autre session ne le voit pas.

`flush` envoie les `INSERT` à la base sans valider, ce qui suffit à obtenir l'identifiant attribué. Sans lui, `album.id` resterait vide au moment d'écrire les pistes.

</details>

<a id="td-06-vii-auto-evaluation"></a>

## VII. Auto-évaluation

Cochez ce que vous avez réellement fait, sans complaisance. Une case non cochée est une piste de révision, pas une faute.

- [ ] Ma transaction de l'exercice 1 a été validée, et l'album 5 porte bien ses deux pistes.
- [ ] Mon `ROLLBACK` de l'exercice 2 a tout annulé, identifiants compris.
- [ ] J'ai provoqué l'interruption de l'exercice 3, et j'ai vu la base à moitié écrite.
- [ ] Je sais dire pourquoi aucune contrainte n'empêche cette base à moitié écrite.
- [ ] Je sais dire ce qu'une session SQLModel a en commun avec `START TRANSACTION`.
- [ ] J'ai sorti une session sans `commit`, et j'ai constaté que rien n'avait été écrit.
- [ ] Je peux expliquer pourquoi l'album de la troisième écriture reste et la piste non.
- [ ] Je sais dire ce que `flush` fait, et ce qu'il ne fait pas.

---

[← Chapitre précédent](05-td-05-modifier-et-supprimer.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-td-07-les-relations-n-n.md)
