[← Chapitre précédent](02-sqlmodel-tables-et-relations.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-persister-et-interroger.md)

# TD-02 - Créer deux tables et les remplir

> **Nature :** atelier d'écriture, en autonomie · **Code :** SQL puis Python · **Livrable :** un dossier `td02/` et deux lignes de compte rendu

## Objectifs

Ce TD reprend le domaine du cours, mais pas son sujet : vous allez décrire deux tables, les créer, les remplir, et refaire exactement la même chose en SQLModel. Le même schéma, deux fois, par deux chemins différents.

À l'issue de ce TD, vous serez capable de :

- décrire deux tables et la relation qui les lie, avant d'écrire la moindre ligne ;
- créer les deux tables en SQL, dans le bon ordre, avec leur clé étrangère ;
- les remplir sans violer la clé étrangère ;
- refaire les mêmes tables en SQLModel, avec `table=True`, `Field` et `foreign_key` ;
- les remplir par une session, sans écrire une ligne de SQL ;
- vérifier que les deux chemins ont produit le même schéma, et pas seulement le même nombre de lignes.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le sujet et le livrable](#td-02-i-le-sujet-et-le-livrable)
- [II. Reprendre le TD 01](#td-02-ii-reprendre-le-td-01)
- [III. Étape A - Décrire les deux tables](#td-02-iii-etape-a-decrire-les-deux-tables)
- [IV. Étape B - Créer en SQL](#td-02-iv-etape-b-creer-en-sql)
- [V. Étape C - Remplir en SQL](#td-02-v-etape-c-remplir-en-sql)
- [VI. Étape D - Créer en SQLModel](#td-02-vi-etape-d-creer-en-sqlmodel)
- [VII. Étape E - Remplir par la session](#td-02-vii-etape-e-remplir-par-la-session)
- [VIII. Étape F - Vérifier les deux chemins](#td-02-viii-etape-f-verifier-les-deux-chemins)
- [IX. Auto-évaluation](#td-02-ix-auto-evaluation)

<a id="td-02-i-le-sujet-et-le-livrable"></a>

## I. Le sujet et le livrable

Vous travaillez sur une discothèque : des albums, et les pistes qu'ils contiennent.

- Un **album** porte un titre et une année. Il a un identifiant.
- Une **piste** porte un titre et une durée en secondes. Elle a un identifiant, et elle appartient à un seul album.

Un album porte plusieurs pistes, une piste n'appartient qu'à un album. C'est la relation un-à-plusieurs, et c'est elle qui décide de quel côté se place la clé étrangère.

Ce sujet reste le vôtre jusqu'au dernier TD : les lectures, les modifications et les suppressions des séances suivantes porteront sur ces deux tables.

**Ce que vous rendez**, dans un dossier `td02/` :

- `connexion.py`, repris du TD 01 ;
- `.env`, avec les valeurs qui marchent chez vous ;
- `schema.sql` et `donnees.sql` ;
- `modeles.py` ;
- deux lignes de compte rendu, à l'étape F.

<a id="td-02-ii-reprendre-le-td-01"></a>

## II. Reprendre le TD 01

Le TD 01 est le seul prérequis. S'il est passé, cette étape prend deux minutes. Sinon, elle suffit à démarrer : le code ci-dessous est donné, pas à réécrire.

`.env`

```
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=reservations
DB_USER=app_reservations
DB_PASSWORD=le-mot-de-passe-choisi
```

`connexion.py`

```python
from dotenv import load_dotenv
import os
from sqlmodel import create_engine

load_dotenv()

url = (
    f"mysql+pymysql://{os.environ['DB_USER']}:{os.environ['DB_PASSWORD']}"
    f"@{os.environ['DB_HOST']}:{os.environ['DB_PORT']}/{os.environ['DB_NAME']}"
)
engine = create_engine(url)
```

Vérifiez que la connexion passe, avec une requête qui ne dépend d'aucune table :

```python
with engine.connect() as connexion:
    print(connexion.exec_driver_sql("SELECT 1").scalar())
```

Le `1` s'affiche : vous pouvez commencer.

<a id="td-02-iii-etape-a-decrire-les-deux-tables"></a>

## III. Étape A - Décrire les deux tables

Sur papier, avant tout code, écrivez pour chaque table :

- son nom, au singulier, en minuscules ;
- ses colonnes, avec leur type et ce qu'elles contiennent ;
- sa clé primaire ;
- la clé étrangère, en nommant la table et la colonne qu'elle désigne.

Puis une phrase qui dit la relation dans les deux sens : un album porte combien de pistes, une piste appartient à combien d'albums.

Cette étape décide du reste. Une colonne oubliée ici se paie aux deux étapes suivantes, en double.

<a id="td-02-iv-etape-b-creer-en-sql"></a>

## IV. Étape B - Créer en SQL

Écrivez `schema.sql` avec les deux `CREATE TABLE`, et exécutez-le.

L'ordre compte. Essayez d'abord de créer `piste` avant `album`, et lisez le refus : la clé étrangère désigne une table qui doit déjà exister. Corrigez l'ordre ensuite.

Trois exigences :

- les deux clés primaires sont déclarées ;
- la clé étrangère est déclarée et **nommée** ;
- aucune colonne n'est laissée sans type.

<a id="td-02-v-etape-c-remplir-en-sql"></a>

## V. Étape C - Remplir en SQL

Écrivez `donnees.sql` et exécutez-le, après le schéma.

- **Trois albums**, avec des identifiants écrits à la main : `1`, `2`, `3`.
- **Huit pistes** au total, réparties sur les trois albums, dont au moins quatre sur un même album.

Les identifiants des pistes aussi s'écrivent à la main, et `album_id` ne peut viser qu'un album déjà inséré.

**Un essai à faire avant de corriger** : insérez une piste dont `album_id` vaut `9`. Lisez le refus, notez le message, puis retirez la ligne.

<a id="td-02-vi-etape-d-creer-en-sqlmodel"></a>

## VI. Étape D - Créer en SQLModel

Écrivez `modeles.py` : les deux mêmes tables, cette fois en classes.

Le schéma est le même, mais il est décrit dans du Python. Deux questions se posent, et vous devez répondre aux deux dans le fichier :

- comment une classe Python devient-elle une table ?
- comment une colonne devient-elle une clé étrangère ?

Terminez par l'appel qui crée les tables dans la base, puis lancez le fichier.

Les tables existent déjà, puisqu'elles sont venues du SQL. Regardez ce qui se passe : rien n'est cassé, et rien n'est dupliqué. Votre compte rendu de l'étape F dira pourquoi.

<a id="td-02-vii-etape-e-remplir-par-la-session"></a>

## VII. Étape E - Remplir par la session

Ajoutez un album, puis une piste, **sans écrire de SQL**.

Trois mots à employer : une session, un objet, un `commit`. L'identifiant de l'album ne s'écrit pas : il apparaît après l'écriture, et se relit.

Vérifiez ensuite, en SQL, que vos deux lignes sont bien dans les tables.

<a id="td-02-viii-etape-f-verifier-les-deux-chemins"></a>

## VIII. Étape F - Vérifier les deux chemins

Deux vérifications, et un compte rendu de deux lignes.

```sql
SHOW CREATE TABLE piste;
SELECT COUNT(*) FROM album;
SELECT COUNT(*) FROM piste;
```

La première doit rendre la même définition que celle produite par le SQL, clé étrangère comprise. Les deux suivantes disent combien de lignes vous avez réellement.

**Votre compte rendu**, en deux lignes :

1. ce que `create_all` a fait sur une base qui portait déjà les tables ;
2. ce que la clé étrangère a refusé pendant l'étape C, et le message exact.

<a id="td-02-ix-auto-evaluation"></a>

## IX. Auto-évaluation

Cochez ce que vous avez réellement fait, sans complaisance. Une case non cochée est une piste de révision, pas une faute.

- [ ] J'ai décrit les deux tables avant d'écrire du SQL.
- [ ] J'ai créé `album` avant `piste`, et je sais dire pourquoi.
- [ ] J'ai vu le refus d'une piste qui vise un album absent.
- [ ] Mes identifiants sont écrits à la main, comme au TD 01.
- [ ] Mes deux classes portent `table=True`.
- [ ] Ma clé étrangère nomme la table en minuscules, puis la colonne.
- [ ] J'ai rempli par la session, sans écrire une ligne de SQL.
- [ ] `SHOW CREATE TABLE piste` rend la même chose par les deux chemins.

<details>
<summary>Corrigé - Étape A, les deux tables et la relation</summary>

| Table | Colonne | Type | Rôle |
| --- | --- | --- | --- |
| `album` | `id` | `INT` | clé primaire |
| `album` | `titre` | `VARCHAR(120)` | le nom de l'album |
| `album` | `annee` | `INT` | l'année de parution |
| `piste` | `id` | `INT` | clé primaire |
| `piste` | `titre` | `VARCHAR(120)` | le nom de la piste |
| `piste` | `duree` | `INT` | la durée, en secondes |
| `piste` | `album_id` | `INT` | clé étrangère vers `album.id` |

La relation, dans les deux sens : un album porte plusieurs pistes, une piste appartient à un seul album. La clé étrangère se place donc du côté `piste`, celui des plusieurs, et elle recopie l'identifiant de l'album.

La durée en secondes plutôt qu'en minutes et secondes : une seule valeur, comparable et additionnable. Un affichage en `3:42` se calcule au moment de l'afficher, il ne se stocke pas.

</details>

<details>
<summary>Corrigé - Étape B, le schéma en SQL</summary>

```sql
CREATE TABLE album (
  id    INT PRIMARY KEY,
  titre VARCHAR(120),
  annee INT
);

CREATE TABLE piste (
  id       INT PRIMARY KEY,
  titre    VARCHAR(120),
  duree    INT,
  album_id INT,
  CONSTRAINT fk_piste_album
    FOREIGN KEY (album_id) REFERENCES album(id)
);
```

Dans l'ordre inverse, la base refuse la seconde instruction : elle ne connaît pas encore la table que la clé étrangère désigne.

```sql
CREATE TABLE piste ( ... REFERENCES album(id) );
-- ERROR 1824 (HY000): Failed to open the referenced table 'album'
```

`fk_piste_album` suit la même règle qu'au cours : le nom dit les deux tables, et il évite qu'une base en invente un illisible.

</details>

<details>
<summary>Corrigé - Étape C, les données en SQL</summary>

```sql
INSERT INTO album (id, titre, annee) VALUES
  (1, 'Kind of Blue', 1959),
  (2, 'A Love Supreme', 1965),
  (3, 'Bitches Brew', 1970);

INSERT INTO piste (id, titre, duree, album_id) VALUES
  (1, 'So What', 545, 1),
  (2, 'Freddie Freeloader', 586, 1),
  (3, 'Blue in Green', 337, 1),
  (4, 'All Blues', 693, 1),
  (5, 'Acknowledgement', 469, 2),
  (6, 'Psalm', 428, 2),
  (7, 'Pharaoh''s Dance', 1220, 3),
  (8, 'Sanctuary', 606, 3);
```

L'album 1 porte quatre pistes : c'est celui qui servira aux jointures des séances suivantes.

La piste qui vise l'album 9 :

```sql
INSERT INTO piste (id, titre, duree, album_id) VALUES (9, 'Inconnue', 200, 9);
-- Cannot add or update a child row: a foreign key constraint fails ('fk_piste_album')
```

La ligne visée n'existe pas dans `album`. La base refuse d'écrire une piste qui ne saurait pas à quel album elle appartient.

Deux apostrophes dans `Pharaoh''s Dance` : dans une chaîne SQL, l'apostrophe se double. Sinon elle ferme la chaîne, et la requête ne veut plus rien dire.

</details>

<details>
<summary>Corrigé - Étape D et E, les mêmes tables en SQLModel</summary>

```python
from sqlmodel import SQLModel, Field, Session
from connexion import engine

class Album(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    titre: str
    annee: int

class Piste(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    titre: str
    duree: int
    album_id: int = Field(foreign_key="album.id")

SQLModel.metadata.create_all(engine)

with Session(engine) as session:
    album = Album(titre="Mingus Ah Um", annee=1959)
    session.add(album)
    session.commit()
    session.refresh(album)

    piste = Piste(titre="Better Git It in Your Soul", duree=383, album_id=album.id)
    session.add(piste)
    session.commit()
    session.refresh(piste)
    print(piste.id)
```

`create_all` ne rend rien à l'écran, et c'est normal : les deux tables existaient déjà, il n'avait rien à créer.

La session se relit comme une conversation avec la base : `add` propose, `commit` écrit, `refresh` relit ce que la base a ajouté, l'identifiant compris. Sans le `refresh`, `album.id` serait resté vide, puisque c'est la base qui le décide.

## Ce que SQLModel apporte ici

`table=True` est ce qui fait la table. Sans lui, la classe reste un schéma de données : elle valide, elle ne crée rien, et `create_all` ne la voit pas.

Le type Python donne le type SQL, sans table de correspondance à tenir : `int` devient `INT`, `str` devient `VARCHAR`. Une colonne se décrit là où elle se lit.

`foreign_key="album.id"` remplace la clause `REFERENCES`, et l'écrit en minuscules, avec un point entre la table et la colonne. La contrainte n'est pas nommée à la main : l'essentiel est que la table de destination soit la bonne.

`create_all` compare avant d'agir. Il crée les tables qui manquent, ne touche pas à celles qui existent, et ne supprime jamais rien. C'est pourquoi il est sans effet ici, où le SQL a déjà fait le travail : deux chemins, un seul schéma, et aucune erreur.

</details>

---

[← Chapitre précédent](02-sqlmodel-tables-et-relations.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-persister-et-interroger.md)
