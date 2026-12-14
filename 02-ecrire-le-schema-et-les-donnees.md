[← Chapitre précédent](01-la-base-et-ses-reglages.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-lire-filtrer.md)

# 02 - Écrire : le schéma et les données

## Objectifs

Le chapitre précédent a réglé la base : jeu de caractères, compte applicatif,
types. Il reste à y écrire quelque chose. Trois gestes, dans cet ordre : créer
les tables, les remplir, et savoir ce qui peut encore bouger une fois qu'elles
contiennent des données.

Le troisième est celui qui coûte. Ajouter une colonne est bon marché, la
retirer ne l'est pas, et rien de tout cela ne se rattrape d'un appel magique.

À l'issue de ce chapitre, vous serez capable de :

- écrire un `CREATE TABLE` avec sa clé primaire, ses colonnes typées et sa clé
  étrangère ;
- nommer vos contraintes et lire un refus de la base sans le confondre avec une
  panne ;
- insérer une ligne avec ou sans identifiant, et dire qui attribue la clé ;
- modifier une table existante en sachant ce que chaque `ALTER TABLE` réécrit ;
- traduire deux tables en SQLModel et les remplir par une session.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Créer une table](#02-creer-une-table)
- [II. Insérer](#02-inserer)
- [III. Modifier un schéma qui existe](#02-modifier-un-schema-qui-existe)
- [Le TD 02](#02-le-td-02)
- [Correction - Les deux tables en SQLModel](#02-correction-les-deux-tables-en-sqlmodel)
- [Correction - Remplir par la session](#02-correction-remplir-par-la-session)
- [Ce qu'il faut retenir](#02-ce-qu-il-faut-retenir)

<a id="02-creer-une-table"></a>

## I. Créer une table

### A. La forme d'un CREATE TABLE

Une table se déclare en une instruction, et tout ce qu'on y décide tient ensuite
pour la vie de la table.

```sql
CREATE TABLE salle (
  id      INT PRIMARY KEY,
  nom     VARCHAR(80),
  etage   INT,
  places  INT
);
```

Trois choses s'y lisent. Le nom de la table, `salle`, en minuscules. Les
colonnes, dans un ordre que la base retient et qu'un `INSERT` sans liste de
colonnes suivra. Et `PRIMARY KEY` sur `id`, qui fait de cette colonne l'identité
de la ligne : unique, jamais nulle.

C'est `id` qui distingue deux salles, pas leur nom. Deux salles peuvent donc
porter le même nom à deux étages différents, ce qui arrive dans un bâtiment mal
numéroté.

### B. La clé étrangère

La table des réservations doit dire de quelle salle elle parle. Elle ne recopie
pas la salle, elle en garde l'identifiant.

```sql
CREATE TABLE reservation (
  id       INT PRIMARY KEY,
  salle_id INT NOT NULL,
  debut    DATETIME,
  fin      DATETIME,
  CONSTRAINT fk_reservation_salle
    FOREIGN KEY (salle_id) REFERENCES salle(id)
);
```

- La clé se place du côté "plusieurs" : une salle accueille plusieurs
  réservations, chaque réservation désigne une salle.
- `salle_id` ne contient pas la salle, seulement de quoi la retrouver.
- La base refuse une réservation dont la salle n'existe pas.
- La contrainte est nommée. Sans nom, la base en invente un, et c'est ce nom
  illisible qu'on retrouvera dans un message d'erreur des mois plus tard.
- Son nom dit les deux tables, dans l'ordre : `fk_reservation_salle`.
- Elle se vérifie à chaque écriture, pas au moment de la déclaration.

![Deux tables, deux rôles : salle accueille plusieurs reservation](assets/deck/ch01-cles.svg)

### C. Les contraintes

Une **contrainte** est une règle que la base vérifie elle-même, à chaque
écriture, quel que soit le programme qui écrit. Cinq suffisent pour ce cours.

- `PRIMARY KEY` : la ligne est identifiée, une fois et une seule.
- `NOT NULL` : la colonne reçoit toujours une valeur.
- `UNIQUE` : deux lignes ne partagent pas la même valeur.
- `CHECK` : une condition simple, évaluée sur la ligne seule.
- `FOREIGN KEY` : la valeur désigne une ligne qui existe ailleurs.

La table `salle` de la section A, une fois ses contraintes écrites :

```sql
CREATE TABLE salle (
  id     INT PRIMARY KEY,
  nom    VARCHAR(80) NOT NULL UNIQUE,
  etage  INT,
  places INT,
  CONSTRAINT places_positives CHECK (places >= 0)
);
```

`places` reste nullable : un `CHECK` ne refuse que ce qui est faux, et l'absence
n'est pas fausse.

Deux tables qui se citent ne peuvent pas se créer d'un coup, la seconde attend
la première. Déclarer la clé étrangère à part règle la question et laisse créer
les tables dans n'importe quel ordre.

```sql
ALTER TABLE reservation
  ADD CONSTRAINT fk_reservation_salle
  FOREIGN KEY (salle_id) REFERENCES salle(id);
```

> Sur SQLite, cette instruction n'existe pas : `ALTER TABLE` n'y ajoute aucune
> contrainte après coup, et la clé étrangère se déclare dans le `CREATE TABLE`,
> contrôle activé par `PRAGMA foreign_keys`.

![Cinq tables, une clé étrangère par lien et une clé primaire composée](assets/deck/ch02-relations.svg)

Sur un schéma plus large, les mêmes contraintes se répètent : une clé étrangère
par lien, et parfois une clé primaire faite de deux colonnes, quand aucune des
deux ne suffit seule à identifier la ligne.

<a id="02-inserer"></a>

## II. Insérer

Une table vide ne prouve rien. On y écrit des lignes, et c'est là que les
contraintes parlent.

### A. Avec et sans identifiant

```sql
INSERT INTO salle VALUES (1, 'A101', 1, 12);
INSERT INTO salle (id, nom, etage) VALUES (2, 'B204', 2);
INSERT INTO salle (nom, id, places, etage) VALUES ('A102', 3, 6, 1);
```

| id | nom | etage | places |
| --- | --- | --- | --- |
| 1 | A101 | 1 | 12 |
| 2 | B204 | 2 | `NULL` |
| 3 | A102 | 1 | 6 |

- Sans liste de colonnes, les valeurs suivent l'ordre du schéma, et rien dans la
  requête ne le rappelle : la première ligne est juste, la deuxième serait
  fausse écrite de la même façon.
- Nommer les colonnes les libère de cet ordre : `nom` passe avant `id` dans la
  troisième ligne, et la base s'y retrouve.
- L'identifiant s'écrit à la main : la base ne l'invente pas, et c'est à
  l'appelant de savoir quel numéro est libre.
- Une colonne omise prend sa valeur par défaut, ou `NULL` si elle l'accepte.
  `places` n'a pas de défaut, d'où le `NULL` de la ligne 2.

### B. Les six lignes du jeu de données du cours

Ces trois salles, puis les trois réservations qui suivent, forment le jeu de
données du cours : tous les chapitres suivants s'appuient sur ces six lignes.

```sql
INSERT INTO reservation (id, salle_id, debut, fin) VALUES
  (1, 1, '2026-12-15 09:00:00', '2026-12-15 10:00:00'),
  (2, 1, '2026-12-15 11:00:00', '2026-12-15 12:00:00'),
  (3, 1, '2026-12-15 14:00:00', '2026-12-15 15:00:00');
```

- Les trois réservations portent sur la salle d'identifiant 1, A101. Les deux
  autres salles restent sans réservation, ce dont le chapitre 04 a besoin.
- `debut` et `fin` sont des `DATETIME` : la valeur porte une date et une heure,
  et s'écrit entre guillemets, `'2026-12-15 09:00:00'`.
- Les trois tombent le même jour, le 15 décembre 2026 : de 09:00 à 10:00, de
  11:00 à 12:00 et de 14:00 à 15:00.

### C. L'identifiant automatique

Attribuer l'identifiant soi-même se tente en SQL :

```sql
SELECT COALESCE(MAX(id), 0) + 1 FROM salle;
```

- Sur une table vide, `MAX(id)` vaut `NULL`, d'où `COALESCE`, qui le remplace
  par zéro.
- Deux écritures simultanées lisent le même maximum : l'une des deux échoue en
  doublon, au moment où le trafic monte, pas avant.
- Une ligne supprimée laisse un trou, que le calcul suivant réutilise : un
  identifiant peut désigner successivement deux objets.

La base sait le faire mieux, avec `AUTO_INCREMENT` :

```sql
CREATE TABLE salle (
  id     INT PRIMARY KEY AUTO_INCREMENT,
  ...
);
INSERT INTO salle (nom, etage, places) VALUES ('D406', 4, 6);
```

- La liste des colonnes devient obligatoire : `id` n'est jamais cité, la base
  l'attribue, et toutes les autres colonnes doivent donc être nommées.
- La clé primaire est indexée : la base retrouve une ligne par son identifiant
  sans parcourir la table (chapitre 09).

### D. Ce que la base refuse

Une contrainte ne se voit pas à la déclaration. Elle se voit à l'écriture, dans
le message qui revient.

![Les deux tables du cours et le lien que la clé étrangère protège : salle accueille plusieurs reservation](assets/deck/schema-erreurs.svg)

| Ce qu'on essaie | Contrainte | Ce qui revient |
| --- | --- | --- |
| `INSERT INTO salle (id, nom) VALUES (5, 'A101')` | UNIQUE | `Duplicate entry 'A101' for key 'nom'` |
| `INSERT INTO salle (id, nom, places) VALUES (6, 'D1', -3)` | CHECK | `` ERROR 4025 (23000): CONSTRAINT `places_positives` failed for `reservations`.`salle` `` |
| `INSERT INTO reservation (id, salle_id) VALUES (1, 99)` | FOREIGN KEY | la salle 99 n'existe pas |
| `INSERT INTO salle (id, nom) VALUES (1, 'D1')` | PRIMARY KEY | `Duplicate entry '1' for key 'PRIMARY'` |

Ces messages sont ceux de MariaDB, le serveur du cours. Les mêmes refus existent
ailleurs dans d'autres mots : c'est la contrainte qui compte, pas la phrase.

Un cas n'a pas de phrase à citer et reste un refus : écrire `NULL` dans `nom`,
colonne `NOT NULL`, est écarté par la base. La contrainte nommée
`places_positives` a l'avantage inverse, elle se nomme dans le message, et c'est
tout l'intérêt de la nommer.

<a id="02-modifier-un-schema-qui-existe"></a>

## III. Modifier un schéma qui existe

Une table qui contient des données n'est plus une feuille blanche. `ALTER TABLE`
la modifie en place, et chaque geste a un coût différent.

### A. Ajouter une colonne

```sql
ALTER TABLE salle ADD COLUMN batiment VARCHAR(20) NULL;
```

- Bon marché, même sur une table pleine : la base ajoute la colonne et n'écrit
  rien pour les lignes existantes.
- Les lignes déjà présentes prennent `NULL`, ou la valeur par défaut si la
  colonne en déclare une.
- Une colonne `NOT NULL` sans valeur par défaut ne s'ajoute pas à une table
  pleine : la base refuse, faute de quoi remplir les lignes existantes.

### B. Changer un type avec MODIFY

```sql
ALTER TABLE salle MODIFY COLUMN nom VARCHAR(120) NOT NULL;
```

- `MODIFY` réécrit la table : chaque ligne est relue et réécrite. Sur une grosse
  table, c'est une opération à planifier, pas un à-côté.
- Élargir une colonne passe sans dommage. La rétrécir dépend de ce qu'elle
  contient déjà, et le serveur refuse ou tronque selon sa configuration.
- Le type n'est pas le seul objet de l'instruction : `NOT NULL`, la valeur par
  défaut et la collation se changent par le même `MODIFY`.

### C. Retirer une colonne

```sql
ALTER TABLE salle DROP COLUMN batiment;
```

- La colonne part avec ses valeurs. Il n'y a pas de corbeille pour une colonne.
- Une colonne engagée dans un index ou une clé étrangère ne s'enlève pas tant
  que la dépendance existe : la base refuse, et il faut défaire la dépendance
  d'abord.
- Ce qui la lisait casse : le code, une vue, un export, ou le document que sert
  votre API.

### D. Ce qui ne se rattrape pas

Trois gestes de cette section ne se défont pas d'un `ALTER` inverse : une colonne
supprimée a perdu ses valeurs, une colonne rétrécie a pu tronquer, et une
écriture refusée a laissé l'appelant sans réponse.

Poser une contrainte après coup a sa propre limite : elle échoue si les données
déjà présentes la violent.

```sql
ALTER TABLE salle ADD CONSTRAINT etage_borne CHECK (etage BETWEEN 0 AND 5);
```

Si une salle est à l'étage 6, cette ligne est refusée, et il faut corriger la
donnée d'abord, donc savoir laquelle et par quelle valeur la remplacer.

Reste le piège qui ne dit rien : `create_all` de SQLModel ne migre pas. Ajouter
un attribut au modèle `Salle`, relancer le script, et la table garde ses
anciennes colonnes sans la moindre erreur.

La première lecture échoue alors sur
`ERROR 1054 (42S22): Unknown column 'salle.batiment' in 'field list'`, sur la
table `salle` du cours. Le silence est le problème, pas le message.

Le réflexe, avant un `ALTER` sérieux : une sauvegarde, une copie de la table, et
un essai sur une base de test. La production n'est pas l'endroit où l'on découvre
qu'un `MODIFY` réécrit la table.

<a id="02-le-td-02"></a>

## Le TD 02

Le TD change de domaine et garde la méthode : un album, ses pistes, et la même
paire de tables écrite deux fois, en SQL puis en SQLModel. Vous y créez les
tables, vous les remplissez, puis vous comparez les schémas produits au lieu de
supposer qu'ils sont identiques.

[TD 02 - Créer deux tables et les remplir](TD/TD-02-creer-deux-tables-et-les-remplir.md)

<a id="02-correction-les-deux-tables-en-sqlmodel"></a>

## Correction - Les deux tables en SQLModel

Les deux tables du cours, en classes. Une seule différence avec un modèle de
données : `table=True`.

```python
from datetime import datetime
from sqlmodel import Field, SQLModel

class Salle(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    nom: str
    etage: int
    places: int

class Reservation(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    salle_id: int = Field(foreign_key="salle.id")
    debut: datetime
    fin: datetime
```

- `table=True` fait la table. Sans lui, la classe n'est qu'un schéma de
  validation, et `create_all` l'ignore.
- Le type Python donne le type SQL : `int` en `INT`, `str` en `VARCHAR`,
  `datetime` en `DATETIME`.
- `id: int | None` est nullable dans le code et `NOT NULL` dans la base : la
  valeur est attribuée à l'insertion, donc elle n'existe pas avant.
- `foreign_key="salle.id"` cite la table en minuscules, puis la colonne après le
  point.
- Une contrainte ne suit pas toujours : `nom` est `UNIQUE` en SQL et s'écrit
  `Field(unique=True)` en SQLModel, alors qu'un `CHECK` n'a pas d'équivalent
  dans `Field`.

Puis l'appel qui crée les tables :

```python
SQLModel.metadata.create_all(engine)
```

![Ce que create_all regarde : le registre des classes chargées](assets/deck/ch02-create-all.svg)

`SQLModel.metadata` est le registre des tables connues du programme. Il ne
contient que les classes chargées : un modèle qui vit dans un autre module doit
être importé, même si son nom ne sert pas dans le fichier.

```python
from modele import Reservation, Salle  # import qui déclare les tables
```

Sans cet import, les classes n'existent pas au moment de l'appel, le registre
les ignore, et `create_all` ne crée rien. Aucune exception, aucune table : c'est
l'erreur silencieuse de ce chapitre, et la seule façon de la voir est de lire ce
qui a été créé, par exemple la liste des tables du registre.

<a id="02-correction-remplir-par-la-session"></a>

## Correction - Remplir par la session

Une table créée est vide. On la remplit avec une session, sans écrire de SQL.

```python
from sqlmodel import Session

with Session(engine) as session:
    salle = Salle(nom="A101", etage=1, places=12)
    session.add(salle)
    session.commit()
    session.refresh(salle)
    print(salle.id)
```

- `Salle(...)` construit un objet en mémoire. Rien n'est parti vers la base, et
  `salle.id` vaut encore `None`.
- `add` met l'objet dans la session : il est suivi, pas encore écrit.
- `commit` écrit la ligne et attribue l'identifiant ; `refresh` relit la ligne
  pour récupérer ce que la base a décidé.
- Sortir du bloc `with` sans `commit` n'écrit rien : la session se ferme, le
  travail est perdu, sans erreur.
- `create_all` complète ce qui manque et rien de plus. Sur des tables déjà
  créées en SQL, il ne fait rien.

Un écart à regarder de près, celui que le TD fait chercher : `etage: int` et
`places: int` rendent leurs colonnes obligatoires, alors que le `CREATE TABLE` de
la section I les laissait ouvertes. Deux schémas différents, produits par deux
chemins qui se ressemblent.

<a id="02-ce-qu-il-faut-retenir"></a>

## Ce qu'il faut retenir

- Un `CREATE TABLE` décide pour la vie de la table : types, clés, contraintes.
- La clé étrangère va du côté "plusieurs", et elle se nomme.
- Une contrainte se vérifie à l'écriture : le message qui revient dit laquelle a
  parlé.
- `AUTO_INCREMENT` remplace un calcul de maximum qui échoue dès que deux
  écritures se croisent.
- `ADD COLUMN` est bon marché, `MODIFY` réécrit la table, `DROP COLUMN` perd les
  valeurs. Aucun des trois n'est une migration.
- `table=True` fait la table ; `create_all` crée celles qui manquent, à condition
  que leur classe soit importée.
- Une session ne prépare rien à la base avant `commit`.

---

[← Chapitre précédent](01-la-base-et-ses-reglages.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-lire-filtrer.md)
