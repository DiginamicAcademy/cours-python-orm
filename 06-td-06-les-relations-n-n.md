[← Chapitre précédent](05-td-05-modifier-et-supprimer.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-td-07-les-transactions.md)

# TD-06 - Créer et interroger une relation N..N

> **Nature :** atelier, en autonomie · **Code :** SQL puis Python · **Livrable :** un dossier `td07/` et deux fichiers

## Objectifs

Le TD précédent ajoutait des lignes. Celui-ci ajoute une relation. Un album peut avoir plusieurs artistes, un artiste peut signer plusieurs albums : c'est le N..N du chapitre 07, et il ne s'écrit pas autrement qu'avec une troisième table.

À l'issue de ce TD, vous serez capable de :

- créer une table de liaison, sa clé primaire composée et ses deux clés étrangères ;
- la remplir sans doublon, et lire ce qui s'y trouve dans les deux sens ;
- écrire la même chose en SQLModel, modèle de liaison compris ;
- requêter à travers la liaison, en SQL comme en Python.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le sujet et le livrable](#td-06-i-le-sujet-et-le-livrable)
- [II. L'état de départ](#td-06-ii-l-etat-de-depart)
- [III. Exercice 1 - Créer les deux tables](#td-06-iii-exercice-1-creer-les-deux-tables)
- [IV. Exercice 2 - Remplir la liaison](#td-06-iv-exercice-2-remplir-la-liaison)
- [V. Exercice 3 - Requêter dans les deux sens](#td-06-v-exercice-3-requeter-dans-les-deux-sens)
- [VI. Exercice 4 - Le même travail en SQLModel](#td-06-vi-exercice-4-le-meme-travail-en-sqlmodel)
- [VII. Auto-évaluation](#td-06-vii-auto-evaluation)

<a id="td-06-i-le-sujet-et-le-livrable"></a>

## I. Le sujet et le livrable

La discothèque devient crédible : on ne sait plus qui a fait quoi. `album` ne porte que son titre et son année, `piste` sa durée. L'artiste manque, et il ne rentre ni dans l'une ni dans l'autre.

**Ce que vous rendez**, dans un dossier `td07/` :

- `relations.sql`, avec les exercices 1 à 3 ;
- `relations.py`, avec l'exercice 4 ;
- `connexion.py` et `modeles.py`, repris des TD précédents.

<a id="td-06-ii-l-etat-de-depart"></a>

## II. L'état de départ

Les albums 1 à 4 existent, l'album 4 `Giant Steps` n'a aucune piste. Vous ajouterez l'album 5 au deuxième exercice.

```sql
SELECT id, titre, annee FROM album ORDER BY id;
SELECT COUNT(*) FROM piste;
```

<a id="td-06-iii-exercice-1-creer-les-deux-tables"></a>

## III. Exercice 1 - Créer les deux tables

1. Créez `artiste`, avec un identifiant et un nom obligatoire.
2. Créez `album_artiste`, avec les deux références, leur clé primaire composée, et **aucune** clé étrangère.
3. Posez les deux clés étrangères après coup, par `ALTER TABLE`, en les nommant `fk_aa_album` et `fk_aa_artiste`.

L'ordre de l'étape 3 est une contrainte de travail, pas un détail de style : c'est là qu'on voit qu'une contrainte vit dans la base, pas dans la table.

<details>
<summary>Corrigé - Exercice 1</summary>

```sql
CREATE TABLE artiste (
  id  INT PRIMARY KEY,
  nom VARCHAR(80) NOT NULL
);

CREATE TABLE album_artiste (
  album_id   INT NOT NULL,
  artiste_id INT NOT NULL,
  PRIMARY KEY (album_id, artiste_id)
);
```

```sql
ALTER TABLE album_artiste
  ADD CONSTRAINT fk_aa_album
  FOREIGN KEY (album_id) REFERENCES album(id);

ALTER TABLE album_artiste
  ADD CONSTRAINT fk_aa_artiste
  FOREIGN KEY (artiste_id) REFERENCES artiste(id);
```

La clé primaire composée porte sur les deux colonnes ensemble : `(1, 1)` et `(1, 2)` coexistent, `(1, 1)` deux fois non.

Les deux `NOT NULL` ne sont pas décoratifs. Une liaison dont une moitié manque ne relie rien, et la clé primaire l'aurait de toute façon refusée.

</details>

<a id="td-06-iv-exercice-2-remplir-la-liaison"></a>

## IV. Exercice 2 - Remplir la liaison

Ajoutez l'album 5, `Sketches of Spain`, paru en 1960, puis les trois artistes : Miles Davis, John Coltrane, Gil Evans.

Écrivez ensuite les six paires :

| album | artiste |
| --- | --- |
| Kind of Blue | Miles Davis |
| A Love Supreme | John Coltrane |
| Bitches Brew | Miles Davis |
| Giant Steps | John Coltrane |
| Sketches of Spain | Miles Davis |
| Sketches of Spain | Gil Evans |

<details>
<summary>Corrigé - Exercice 2</summary>

```sql
INSERT INTO album (id, titre, annee) VALUES (5, 'Sketches of Spain', 1960);

INSERT INTO artiste (id, nom) VALUES
  (1, 'Miles Davis'), (2, 'John Coltrane'), (3, 'Gil Evans');

INSERT INTO album_artiste (album_id, artiste_id) VALUES
  (1, 1), (2, 2), (3, 1), (4, 2), (5, 1), (5, 3);
```

Six paires, quatre albums qui n'en portent qu'une, et `Sketches of Spain` qui en porte deux : c'est le N..N, et il ne se voit que dans la table du milieu.

Réinsérer `(1, 1)` est refusé, la clé primaire composée le garde. Aucune colonne de la base ne vous prévient qu'un album a déjà cet artiste : c'est la contrainte qui le fait.

</details>

<a id="td-06-v-exercice-3-requeter-dans-les-deux-sens"></a>

## V. Exercice 3 - Requêter dans les deux sens

1. Les albums de Miles Davis, du plus ancien au plus récent.
2. Les artistes de `Sketches of Spain`, par ordre alphabétique.
3. Les albums qui portent plusieurs artistes, avec leur nombre.

Chaque requête part d'une table, traverse la liaison, et arrive à l'autre.

<details>
<summary>Corrigé - Exercice 3</summary>

```sql
-- 1. trois lignes : Kind of Blue, Sketches of Spain, Bitches Brew
SELECT a.titre, a.annee
FROM album AS a
JOIN album_artiste AS aa ON aa.album_id = a.id
WHERE aa.artiste_id = 1
ORDER BY a.annee;

-- 2. deux lignes : Gil Evans, Miles Davis
SELECT ar.nom
FROM artiste AS ar
JOIN album_artiste AS aa ON aa.artiste_id = ar.id
WHERE aa.album_id = 5
ORDER BY ar.nom;

-- 3. une ligne : Sketches of Spain, 2
SELECT a.titre, COUNT(*) AS artistes
FROM album AS a
JOIN album_artiste AS aa ON aa.album_id = a.id
GROUP BY a.id, a.titre
HAVING COUNT(*) > 1;
```

Sens album vers artiste, sens artiste vers album : c'est la même jointure, lue dans l'autre sens. La table de liaison se joint comme n'importe quelle autre table, et ne change ni le `WHERE` ni le `ORDER BY`.

La troisième requête compte les paires, pas les albums. `GROUP BY` sur l'album ramène une ligne par album ; `HAVING` garde ceux qui en ont plus d'une.

</details>

<a id="td-06-vi-exercice-4-le-meme-travail-en-sqlmodel"></a>

## VI. Exercice 4 - Le même travail en SQLModel

1. Écrivez les trois modèles : `Album`, `Artiste`, et `AlbumArtiste` avec deux clés primaires.
2. Écrivez la liaison `(1, 1)`, puis relisez-la.
3. Lisez à travers : le titre de l'album, le nom de l'artiste, sur une seule ligne de résultat.

<details>
<summary>Corrigé - Exercice 4</summary>

```python
from sqlmodel import Field, SQLModel


class Album(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    titre: str
    annee: int


class Artiste(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    nom: str


class AlbumArtiste(SQLModel, table=True):
    album_id: int = Field(foreign_key="album.id", primary_key=True)
    artiste_id: int = Field(foreign_key="artiste.id", primary_key=True)
```

Deux `primary_key=True` sur deux colonnes font la clé composée : c'est exactement le `PRIMARY KEY (album_id, artiste_id)` du SQL.

```python
from sqlmodel import Session, select
from connexion import engine
from modeles import Album, AlbumArtiste, Artiste

with Session(engine) as session:
    session.add(AlbumArtiste(album_id=1, artiste_id=1))
    session.commit()
```

```python
with Session(engine) as session:
    lignes = session.exec(
        select(Album, Artiste)
        .join(AlbumArtiste, AlbumArtiste.album_id == Album.id)
        .join(Artiste, Artiste.id == AlbumArtiste.artiste_id)
    ).all()
    for album, artiste in lignes:
        print(album.titre, "|", artiste.nom)
```

La liaison se lit comme une table à part entière, et se joint deux fois : `select(Album, Artiste)` demande les deux objets, chaque `.join` fait un des deux 1..N.

Une table de liaison n'a pas à être déclarée comme une relation dans SQLModel pour être utilisée : c'est un modèle comme un autre, et les jointures s'écrivent à la main.

</details>

<a id="td-06-vii-auto-evaluation"></a>

## VII. Auto-évaluation

- [ ] Mes deux tables existent, et `album_artiste` n'a pas de clé étrangère dans son `CREATE TABLE`.
- [ ] Les deux `ALTER TABLE` ont posé les contraintes sous leur nom.
- [ ] J'ai rempli les six paires, et j'ai vu le refus d'une paire en double.
- [ ] Je sais dire pourquoi la clé primaire doit porter les deux colonnes.
- [ ] Mes trois requêtes passent la liaison dans les deux sens.
- [ ] J'ai compté les albums à plusieurs artistes avec `GROUP BY` et `HAVING`.
- [ ] Mes trois modèles SQLModel portent la clé composée.
- [ ] J'ai lu à travers la liaison avec deux `.join` enchaînés.

---

[← Chapitre précédent](05-td-05-modifier-et-supprimer.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-td-07-les-transactions.md)
