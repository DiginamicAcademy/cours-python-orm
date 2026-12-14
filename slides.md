---
marp: true
theme: default
style: |
  section {
    background: #121114;
    color: #ccc;
    font-size: 20px;
    padding: 60px;
    font-family: "Segoe UI", "Noto Sans", sans-serif;
  }
  h1, h2, h3 { color: #8393f0; }
  h1 { font-size: 50px; }
  h2 { font-size: 34px; }
  h3 { font-size: 26px; }
  strong { color: inherit; font-weight: 700; }
  table { font-size: 0.85em; }
  section img { max-height: 360px; }
  section pre { font-size: 0.9em; }
  section .glossaire { position: absolute; left: 150px; right: 90px; bottom: 31px; font-size: 0.6em; line-height: 1.3; color: #c8c4d0; text-align: center; white-space: pre-line; }
  section tr, section td { background-color: transparent !important; }
  section th { background-color: #272133 !important; font-weight: bolder; }
  th { color: #8393f0; }
  pre { background: #17151a; color: #ccc; }
  pre code, pre code.hljs, .hljs { color: inherit !important; }
  blockquote { border-left: 4px solid #67b26f; padding-left: 16px; color: inherit; opacity: 0.9; font-style: normal; }
  header { color: inherit; opacity: 0.7; font-size: 0.6em; }
  section.lead { justify-content: center; text-align: center; }
  section.lead footer, section.intercalaire footer { display: none; }
  section.lead h1 { font-size: 60px; }
  section.lead h2 { font-size: 26px; color: inherit; opacity: 0.72; font-weight: normal; }
  section.statement { justify-content: center; }
  section.statement h1 { font-size: 44px; }
  section.intercalaire { justify-content: center; text-align: center; }
  section.intercalaire h1 { font-size: 42px; }
  section.intercalaire h2 { font-size: 24px; color: inherit; opacity: 0.72; font-weight: normal; }
  section.intercalaire ul { font-size: 0.8em; text-align: left; display: inline-block; margin: 1.2em auto 0; }
  section.exercise { border-top: 10px solid #4a90d9; }
  section .demo { margin-top: 10px; padding: 6px 0 6px 12px; border-left: 3px solid #7c5ce6; font-size: 0.78em; line-height: 1.35; }
  section.split { display: grid; grid-template-columns: 1fr 1fr; column-gap: 30px; align-items: center; }
  section.split > h2 { grid-column: 1 / -1; }
  section.split > *:not(h2):not(ul):not(ol) { grid-column: 1; }
  section.split > ul, section.split > ol { grid-column: 2; }
  section.split img { max-height: 430px; width: auto; }
  section .demo code { font-size: 0.95em; }
  section .demo strong { color: inherit; }
  section.correction { border-top: 10px solid #67b26f; }
  section.serre table { font-size: 0.78em; }
  section.serre th, section.serre td { padding: 2px 10px; }
  .duo { display: flex; gap: 56px; justify-content: center; align-items: flex-start; }
  section.duo-large .duo { width: 100%; }
  section.duo-large .duo > div { flex: 1 1 0; min-width: 0; }
  pre.sql { padding: 14px 18px; border-radius: 8px; }
  .faux { color: #e06a5f; font-weight: 700; }
  .juste { color: #67b26f; font-weight: 700; }
  .agregat { color: #e8a33d; font-weight: 700; }
  .note { color: #8b8b97; }
  section.etapes > table, section.etapes > marp-pre, section.etapes > p { margin: 4px 0; }
  section hr { border: none; border-top: 1px solid #3a3744; margin: 10px 0; }
  .duo p { margin: 0 0 4px; }
  .duo table { margin: 0; }
  .hljs-keyword, .hljs-built_in { color: #8261f1; }
  .hljs-string { color: #298b52; }
  .hljs-number { color: #d24e45; }
  .hljs-comment { color: #717c88; }
  .hljs-title, .hljs-function { color: #9d6d0e; }
  .hljs-type, .hljs-params { color: #118797; }
paginate: true
header: "SQL et SQLModel"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"
---

<!-- _class: lead -->
<!-- _header: "" -->
<!-- _paginate: false -->

# SQL et SQLModel

## Une notion, deux écritures

---

## L'environnement du cours

```bash
cd environnement
cp .env.example .env      # renseigner les deux mots de passe
docker compose up -d
```

- phpMyAdmin : `http://localhost:8080` pour voir et manipuler la base.
- MariaDB : `localhost:3306`, base `reservations`, compte applicatif `app_reservations`.
- Les mots de passe vivent dans `.env`, qui n'est jamais versionné.
- Les ports n'écoutent que sur votre machine, pas sur le réseau de la salle.
- `docker compose down -v` remet la base à zéro.

---

<!-- _class: serre -->

## Le programme

| # | Chapitre | # | Chapitre |
| --- | --- | --- | --- |
| 01 | La base et ses réglages | 06 | Update and delete |
| 02 | Écrire : le schéma et les données | 07 | Les relations N..N |
| 03 | Lire : filtrer | 08 | Transactions |
| 04 | Lire : joindre | 09 | Indexes |
| 05 | Lire : compter, agréger et grouper | | |

---

<!-- _class: intercalaire -->
<!-- header: "01 - La base et ses réglages" -->
<!-- _header: "" -->

# 01 - La base et ses réglages

## Ce qu'on décide avant d'écrire du code

---

## I. Ce qu'est une base

- Un SGBD est un serveur : il écoute, authentifie, sauvegarde.

![h:250](assets/deck/schema-vocabulaire.svg)

- Normaliser, c'est ranger les données pour que chaque fait n'existe qu'à un seul endroit.
- 1FN : une case, une valeur. Pas de liste dans une colonne.
- 2FN : une colonne dépend de toute la clé, jamais d'une partie.
- 3FN : une colonne ne dépend pas d'une autre colonne qui n'est pas la clé.

<div class="glossaire"><strong>FN</strong> : forme normale. Une base est en 1FN, 2FN ou 3FN selon les dépendances qu'elle a éliminées.</div>

---

## II. Le charset

- `ascii` : 128 caractères, sans accents. `é` n'y existe pas.
- `latin1` : 256 caractères, l'Europe de l'Ouest, un octet par caractère.
- `utf8mb4` : tout l'Unicode, de un à quatre octets par caractère.

![h:250](assets/deck/charsets.svg)

- La table complète, caractère par caractère : [table ASCII](https://www.ascii-code.com/).

---

## II. La collation

- La collation décide comment deux chaînes se comparent et dans quel ordre elles se trient.

| Collation | L'ordre obtenu |
| --- | --- |
| `utf8mb4_general_ci` | cassis, céleri, cerise, citron |
| `utf8mb4_bin` | cassis, cerise, citron, céleri |

- La collation ne trie pas seulement : elle décide aussi ce qu'une recherche trouve.
- En `_general_ci`, chercher `elodie` trouve `Élodie`.
- En `_bin`, la même recherche ne rend rien : sans l'accent, la chaîne n'est pas la même.
- Même souci avec la casse : `E` et `e`.

---

## II. Le même SELECT, deux collations

```sql
CREATE DATABASE reservations
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_general_ci;
-- utf8mb4 : jusqu'à 4 octets par caractère
```

```sql
SELECT nom FROM salle WHERE nom = 'elodie';
--  Élodie
-- la même base en utf8mb4_bin ne rend aucune ligne
```

> La requête n'a pas changé, la donnée non plus. Le résultat, si.

---

## III. L'utilisateur applicatif

- `root` administre. Il ne fait pas tourner l'application.
- Un compte applicatif, avec les seuls droits nécessaires.

```sql
CREATE USER 'app_reservations'@'localhost' IDENTIFIED BY '...';  -- remplacer '...' par le mot de passe
GRANT SELECT, INSERT, UPDATE, DELETE
  ON reservations.* TO 'app_reservations'@'localhost';
FLUSH PRIVILEGES;
```

> Un compte applicatif compromis ne détruit pas les autres bases du serveur.

---

## IV. Les types

| Type | Ce qu'il accepte | Le piège |
| --- | --- | --- |
| `INT` | ± 2,1 milliards | trop petit pour un gros volume |
| `VARCHAR(n)` | n caractères | la longueur ne se rallonge pas sans `ALTER` |
| `TEXT` | long | trier dessus coûte cher |
| `DECIMAL(7,2)` | 99 999,99 exact | `FLOAT` arrondit |
| `DATE`, `DATETIME` | date, date et heure | pas de fuseau |
| `BOOLEAN` | vrai ou faux | c'est un `TINYINT(1)` |

---

## IV. Les types, et leurs options

- `NOT NULL` : la colonne doit recevoir une valeur.
- Sans `NOT NULL`, l'absence est permise : `NULL` est le défaut, pas une option à déclarer.
- `DEFAULT` : la valeur existe quand on ne la donne pas.
- `CHECK` : une condition que toute valeur doit satisfaire, et la base refuse le reste.

```sql
CREATE TABLE salle (
  nom     VARCHAR(80) NOT NULL UNIQUE,
  etage   INT,
  places  INT NOT NULL DEFAULT 0,
  CONSTRAINT places_positives CHECK (places >= 0)
);
```

---

<!-- _class: exercise -->

## [TD 01 - Connexion à la base](TD/TD-01-connexion-a-la-base.md)

---

<!-- _class: correction -->

## Correction - Brancher Python sur la base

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

- L'adresse nomme son pilote : `mysql+pymysql`, le paquet qui parle au serveur.
- Le code ne connaît ni l'hôte, ni le compte, ni le mot de passe : il les lit ailleurs.

---

<!-- _class: correction -->

## Correction - Ce que SQLModel décide

- `create_engine` ne se connecte pas : il ouvre au premier usage, puis garde la connexion.
- La preuve est donc une requête : `SELECT 1` rend `1`, un `print` ne prouve rien.
- `load_dotenv()` met les valeurs dans l'environnement, `os.environ` les relit.
- SQLModel ne lit pas `.env` : la séparation est volontaire, un serveur reçoit ses variables autrement.
- Un mot de passe faux rend `1045 Access denied` ; une variable absente rend `KeyError`.
- L'adresse affichée masque le mot de passe : un journal recopié est une fuite.

---

<!-- _class: intercalaire -->
<!-- header: "02 - Écrire : le schéma et les données" -->
<!-- _header: "" -->

# 02 - Écrire : le schéma et les données

## Créer, insérer, corriger

---

## I. Créer une table

```sql
CREATE TABLE salle (
  id      INT PRIMARY KEY,
  nom     VARCHAR(80),
  etage   INT,
  places  INT
);
```

- `PRIMARY KEY` : l'identifiant de la ligne, unique et non nul.
- Grâce à `id`, deux salles peuvent porter le même nom à des étages différents : c'est l'identifiant qui distingue les lignes, pas le nom.

---

## I. Créer une table, la clé étrangère

```sql
CREATE TABLE reservation (
  id       INT PRIMARY KEY,
  salle_id INT,
  debut    DATETIME,
  fin      DATETIME,
  CONSTRAINT fk_reservation_salle
    FOREIGN KEY (salle_id) REFERENCES salle(id)
);
```

- Elle se place du côté "plusieurs" : une salle, plusieurs réservations.
- `salle_id` ne contient pas la salle, seulement de quoi la retrouver : son identifiant.
- La base refuse une réservation dont la salle n'existe pas.
- Une contrainte se nomme, sinon la base en invente un illisible.
- Son nom dit les deux tables : `fk_reservation_salle`.
- Elle se vérifie **à chaque écriture**, pas au moment de la déclaration.

---

## I. Créer une table, les contraintes

```sql
CREATE TABLE reservation (
  id       INT PRIMARY KEY,
  salle_id INT,
  debut    DATETIME,
  fin      DATETIME
);

ALTER TABLE reservation
  ADD CONSTRAINT fk_reservation_salle
  FOREIGN KEY (salle_id) REFERENCES salle(id);
```

- Déclarer la clé à part permet de créer les tables dans n'importe quel ordre.
- Deux tables qui se référencent ne peuvent pas se créer d'un coup : la seconde attend la première.

---

## II. Insérer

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

- Sans la liste des colonnes, les valeurs suivent l'ordre du schéma, et rien ne le rappelle.
- Nommer les colonnes permet de les écrire dans n'importe quel ordre : ici `nom` passe avant `id`.
- L'identifiant s'écrit à la main : la base ne l'invente pas.
- Une colonne omise prend sa valeur par défaut, ou `NULL` si elle l'accepte.

---

## II. Insérer, l'identifiant

```sql
-- sans AUTO_INCREMENT : l'application choisit
SELECT COALESCE(MAX(id), 0) + 1 FROM salle;
```

- Sur une table vide, `MAX(id)` vaut `NULL` : `COALESCE` le remplace par zéro.
- ⚠️ Deux écritures simultanées lisent le même maximum, l'une échoue en doublon.
- Une ligne supprimée laisse un trou, que le calcul suivant réutilise.

```sql
-- avec AUTO_INCREMENT : la base attribue
CREATE TABLE salle (
  id     INT PRIMARY KEY AUTO_INCREMENT,
  nom    VARCHAR(80),
  etage  INT,
  places INT
);
INSERT INTO salle (nom, etage, places) VALUES ('D406', 4, 6);
```

- La liste des colonnes devient obligatoire : `id` n'est jamais cité, la base l'attribue, et toutes les autres colonnes doivent donc être nommées.
- La clé primaire est indexée : la base retrouve une ligne par son `id` sans parcourir la table (→ 09).

---

<!-- _class: serre -->

## II. Ce que la base refuse

![h:155](assets/deck/schema-erreurs.svg)

| Ce qu'on essaie | Contrainte | Ce qui revient |
| --- | --- | --- |
| `INSERT INTO salle (id, nom) VALUES (5, 'A101')` | UNIQUE | `Duplicate entry 'A101' for key 'nom'` |
| `INSERT INTO salle (id, nom, places) VALUES (6, 'D1', -3)` | CHECK | `` ERROR 4025 (23000): CONSTRAINT `places_positives` failed for `reservations`.`salle` `` |
| `INSERT INTO reservation (id, salle_id) VALUES (1, 99)` | FOREIGN KEY | la salle 99 n'existe pas |
| `INSERT INTO salle (id, nom) VALUES (1, 'D1')` | PRIMARY KEY | `Duplicate entry '1' for key 'PRIMARY'` |

---

## III. Modifier un schéma qui existe

```sql
ALTER TABLE salle ADD COLUMN batiment VARCHAR(20) NULL;
ALTER TABLE salle MODIFY COLUMN nom VARCHAR(120) NOT NULL;
ALTER TABLE salle ADD CONSTRAINT etage_borne CHECK (etage BETWEEN 0 AND 5);
```

- Ajouter une colonne est bon marché, même sur une table pleine.
- Changer un type réécrit la table : c'est une opération à planifier.
- Poser une contrainte échoue si les données existantes la violent.

---

<!-- _class: exercise -->

## [TD 02 - Créer deux tables et les remplir](TD/TD-02-creer-deux-tables-et-les-remplir.md)

---

<!-- _class: correction -->

## Correction - Les deux tables en SQLModel

```python
from datetime import datetime
from sqlmodel import SQLModel, Field

class Salle(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    nom: str
    etage: int
    places: int

class Reservation(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    debut: datetime
    fin: datetime
    salle_id: int = Field(foreign_key="salle.id")

SQLModel.metadata.create_all(engine)
```

- `table=True` fait la table : sans lui, la classe n'est qu'un schéma.
- Le type Python donne le type SQL : `int` en `INT`, `str` en `VARCHAR`.
- `foreign_key="salle.id"` : la table en minuscules, la colonne après le point.

---

<!-- _class: correction -->

## Correction - Remplir par la session

```python
from sqlmodel import Session

with Session(engine) as session:
    salle = Salle(nom="A101", etage=1, places=12)
    session.add(salle)
    session.commit()
    session.refresh(salle)
    print(salle.id)
```

- `add` met l'objet dans la session : rien n'est écrit avant le `commit`.
- `commit` écrit et attribue l'identifiant, `refresh` le relit.
- `create_all` complète ce qui manque : sur les tables du SQL, il ne fait rien.

---

## Trois chapitres pour lire (SELECT)

- **03 Filtrer** : choisir les lignes et les colonnes.
- **04 Joindre** : croiser deux tables.
- **05 Agréger** : compter, grouper, résumer.

<div class="duo">
<div>
<p><code>salle</code></p>

<table>
<thead><tr><th>id</th><th>nom</th><th>etage</th><th>places</th></tr></thead>
<tbody>
<tr><td>1</td><td>A101</td><td>1</td><td>12</td></tr>
<tr><td>2</td><td>B204</td><td>2</td><td><code>NULL</code></td></tr>
<tr><td>3</td><td>A102</td><td>1</td><td>6</td></tr>
</tbody>
</table>
</div>
<div>
<p><code>reservation</code></p>

<table>
<thead><tr><th>id</th><th>salle_id</th><th>debut</th><th>fin</th></tr></thead>
<tbody>
<tr><td>1</td><td>1</td><td>09:00</td><td>10:00</td></tr>
<tr><td>2</td><td>1</td><td>11:00</td><td>12:00</td></tr>
<tr><td>3</td><td>1</td><td>14:00</td><td>15:00</td></tr>
</tbody>
</table>
</div>
</div>

---

<!-- _class: intercalaire -->
<!-- header: "03 - Lire : filtrer" -->
<!-- _header: "" -->

# 03 - Lire : filtrer

## Choisir les lignes et les colonnes

---

## I. La forme d'une requête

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
```

| Écriture | Ce qu'elle fait |
| --- | --- |
| `ORDER BY nom ASC` | trie du plus petit au plus grand, `DESC` fait l'inverse |
| `LIMIT m` | ne rend que les `m` premières lignes |
| `OFFSET n` | saute les `n` premières lignes |

---

## I. Choisir les colonnes

```sql
SELECT * FROM salle;
SELECT nom, places FROM salle;
```

- `*` rend toutes les colonnes, dans l'ordre du schéma.
- Nommer les colonnes restreint le résultat ; l'ordre de la liste est celui des colonnes rendues.

---

## I. Les opérateurs et les mots-clés

```sql
SELECT nom, places FROM salle WHERE nom = 'A101';
```

- Sans `WHERE`, la requête rend toutes les lignes.

| Opérateur | Ce qu'il fait |
| --- | --- |
| `=` | égal à |
| `<>` | différent de |
| `>` `<` `>=` `<=` | plus grand, plus petit, et leurs égalités |
| `AND` | les deux conditions doivent être vraies |
| `OR` | une seule suffit |
| `NOT` | inverse la condition |
| `IN` | la valeur est dans une liste |
| `BETWEEN` | la valeur est dans un intervalle, bornes comprises |
| `LIKE` | la valeur suit un motif, `%` pour plusieurs caractères, `_` pour un seul |

---

## I. Filtrer les lignes

```sql
SELECT nom, places FROM salle WHERE places >= 10;
SELECT nom, places FROM salle WHERE places >= 10 AND places <= 20;
```

- Deux conditions se combinent avec `AND` : ici, au moins 10 et au plus 20.

```sql
SELECT nom, places FROM salle WHERE places BETWEEN 10 AND 20;
```

- `BETWEEN 10 AND 20` dit la même chose, bornes comprises.

---

## I. Filtrer sur plusieurs valeurs

```sql
SELECT nom FROM salle WHERE etage = 1 OR etage = 2;
```

- `OR` garde la ligne dès qu'une des deux conditions est vraie.

```sql
SELECT nom FROM salle WHERE etage IN (1, 2);
```

- `IN (1, 2)` dit la même chose, en une seule comparaison.

---

## I. Filtrer autrement

```sql
SELECT DISTINCT etage FROM salle;
SELECT nom FROM salle WHERE nom LIKE 'A%';
```

- `DISTINCT` s'applique au résultat entier, pas à une colonne.
- `LIKE` compare un motif : `%` remplace une suite de caractères, `_` un seul.

---

## I. Trier et paginer

```sql
SELECT nom, places FROM salle ORDER BY places DESC, nom ASC;
SELECT nom FROM salle ORDER BY id LIMIT 10 OFFSET 20;
```

- Sans `ORDER BY`, l'ordre des lignes n'est pas garanti, même s'il paraît stable.
- `LIMIT` sans `ORDER BY` ne rend pas "les dix premiers", il rend dix lignes.
- Une pagination stable se trie sur une colonne unique, l'identifiant.

---

<!-- _class: exercise -->

## [TD 03 - Lire, les premières requêtes](TD/TD-03-lire-les-premieres-requetes.md)

---

<!-- _class: correction -->

## Ce que devient un SELECT en SQLModel

```python
from sqlmodel import select

requete = select(Album).where(Album.annee < 1960)

with Session(engine) as session:
    for album in session.exec(requete):
        print(album.titre, album.annee)
```

- `select(Album)` désigne la table, `.where(...)` le filtre : la requête s'écrit avec les colonnes de la classe.
- `where` prend une comparaison Python, jamais une chaîne de caractères.
- Deux `.where()` de suite valent un `AND`.
- Le résultat est fait d'objets : `album.titre`, pas `album["titre"]`.

---

<!-- _class: intercalaire -->
<!-- header: "04 - Lire : joindre" -->
<!-- _header: "" -->

# 04 - Lire : joindre

## Croiser deux tables

---

## I. Les types de jointure

![w:1000](assets/deck/jointures.svg)

- Dans les contraintes, `s` et `r` sont les alias de `salle` et `reservation`.

---

<!-- _class: serre -->

## I. Joindre

```sql
SELECT *
FROM reservation AS r, salle AS s
WHERE s.id = r.salle_id;
```

| r.id | salle_id | debut | fin | s.id | nom | etage | places |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 09:00 | 10:00 | 1 | A101 | 1 | 12 |
| 2 | 1 | 11:00 | 12:00 | 1 | A101 | 1 | 12 |
| 3 | 1 | 14:00 | 15:00 | 1 | A101 | 1 | 12 |

- La virgule du `FROM` joint les tables, et la correspondance tombe dans le `WHERE`, mêlée aux filtres.

```sql
SELECT *
FROM reservation AS r
JOIN salle AS s ON s.id = r.salle_id;
```

- Même résultat, et chaque mot-clé garde son rôle : `FROM` nomme les tables, `ON` porte la correspondance, `WHERE` filtre.
- C'est la forme à préférer : elle se lit mieux, et elle s'étend à `LEFT` et `RIGHT` sans réécrire la requête.

---

<!-- _class: serre duo-large -->

## I. LEFT et RIGHT, avec les données

<div class="duo">
<div>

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

</div>
<div>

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

</div>
</div>

---

<!-- _class: serre -->

## I. Le piège de NULL

```sql
SELECT nom, etage
FROM salle
WHERE etage = NULL;
```

| nom | etage |
| --- | --- |
| *aucune ligne* | |

- `NULL` n'est pas une valeur, c'est une absence : `= NULL` n'est jamais vrai, sans être une erreur.

```sql
SELECT nom, etage
FROM salle
WHERE etage <> 1;
```

| nom | etage |
| --- | --- |
| B204 | 2 |

- `<> 1` écarte aussi les lignes dont la valeur est `NULL`.

---

<!-- _class: intercalaire -->
<!-- header: "05 - Lire : compter, agréger et grouper" -->
<!-- _header: "" -->

# 05 - Lire : compter, agréger et grouper

---

<!-- _class: serre -->

## I. Compter

```sql
SELECT COUNT(*) AS lignes
FROM salle;
```

| lignes |
| --- |
| 3 |

```sql
SELECT COUNT(etage) AS etages
FROM salle;
```

| etages |
| --- |
| 3 |

```sql
SELECT MIN(places), AVG(places) AS moyenne, MAX(places)
FROM salle;
```

| MIN(places) | moyenne | MAX(places) |
| --- | --- | --- |
| 6 | 9.0000 | 12 |

---

<!-- _class: serre -->

## I. Grouper

<pre class="sql"><span class="note">-- la bonne façon</span>
SELECT <span class="juste">etage</span>, <span class="agregat">COUNT(*)</span>, <span class="agregat">SUM(places)</span>
FROM salle
GROUP BY <span class="juste">etage</span>;</pre>

<hr>

<pre class="sql"><span class="note">-- deux mauvaises façons</span>
SELECT <span class="faux">etage, nom</span>, <span class="agregat">COUNT(*)</span>   <span class="note">-- nom n'est ni groupé ni agrégé</span>
FROM salle
GROUP BY <span class="faux">etage</span>;

SELECT <span class="faux">etage</span>, <span class="agregat">COUNT(*)</span>
FROM salle;   <span class="faux">-- aucun GROUP BY</span></pre>

- Avec `ONLY_FULL_GROUP_BY`, les deux requêtes du bas sont refusées, erreur 1055.

---

<!-- _class: serre -->

## II. Filtrer les groupes

<pre class="sql">SELECT <span class="juste">etage</span>, COUNT(*), <span class="agregat">SUM(places)</span>
FROM salle
GROUP BY <span class="juste">etage</span>
HAVING <span class="agregat">SUM(places)</span> &gt; 10;</pre>

| etage | COUNT(*) | SUM(places) |
| --- | --- | --- |
| 1 | 2 | 18 |

- Le `HAVING` s'écrit après le `GROUP BY` et filtre les groupes, pas les lignes.
- L'étage 2 tombe : sa somme vaut `NULL`, et `NULL > 10` n'est ni vrai ni faux.

---

<!-- _class: serre -->

## II. L'ordre des étapes

![h:360](assets/deck/ordre-execution-sql.png)

---

<!-- _class: serre etapes duo-large -->

## II. WHERE avant, HAVING après

<div class="duo">
<div>

```sql
FROM salle
```

| id | nom | etage | places |
| --- | --- | --- | --- |
| 1 | A101 | 1 | 12 |
| 2 | B204 | 2 | `NULL` |
| 3 | A102 | 1 | 6 |

```sql
WHERE places > 10
```

| id | nom | etage | places |
| --- | --- | --- | --- |
| 1 | A101 | 1 | 12 |

</div>
<div>

```sql
GROUP BY etage
```

| etage | COUNT(*) | SUM(places) |
| --- | --- | --- |
| 1 | 1 | 12 |

```sql
HAVING SUM(places) > 20
```

| etage | COUNT(*) | SUM(places) |
| --- | --- | --- |

</div>
</div>

---

<!-- _class: exercise -->

## [TD 04 - Les jointures](TD/TD-04-les-jointures.md)

---

<!-- _class: correction -->

## Correction - Une jointure, écrite en SQLModel

```python
from sqlmodel import select

jointure = select(Piste, Album).join(Album, Piste.album_id == Album.id)

with Session(engine) as session:
    for piste, album in session.exec(jointure):
        print(piste.titre, album.titre)
```

- `select(Piste, Album)` demande deux objets par ligne : la boucle les déballe dans l'ordre.
- `.join(Album, ...)` remplace le `JOIN ... ON ...` du SQL, condition comprise.
- `isouter=True` donne la jointure externe : Giant Steps apparaît, avec `None` en face.

---

<!-- _class: intercalaire -->
<!-- header: "06 - Update and delete" -->
<!-- _header: "" -->

# 06 - Update and delete

## Changer une ligne, et ce que ça entraîne

---

## I. Mettre à jour

```sql
UPDATE salle
SET places = places + 2;   -- ⚠️ sans WHERE, toutes les lignes sont touchées

UPDATE salle
SET places = places + 2
WHERE etage = 2;
```

- La base rend le nombre de lignes touchées : le lire, à chaque fois.

---

## I. Supprimer

```sql
DELETE FROM reservation;   -- ⚠️ sans WHERE, la table est vidée

DELETE FROM reservation
WHERE fin < '2026-12-01';

DELETE FROM salle
WHERE id = 12;   -- refusé si des réservations existent
```

- `DELETE` est idempotent : la seconde exécution supprime zéro ligne, et c'est normal.

---

## II. Une ligne que d'autres retiennent

```sql
ALTER TABLE reservation
  DROP FOREIGN KEY fk_reservation_salle;

ALTER TABLE reservation
  ADD CONSTRAINT fk_reservation_salle
  FOREIGN KEY (salle_id) REFERENCES salle(id)
  ON DELETE CASCADE;
```

| | `ON DELETE` : la salle disparaît | `ON UPDATE` : son `id` change |
| --- | --- | --- |
| `RESTRICT` | erreur, la salle ne part pas : c'est le défaut | erreur, l'`id` ne change pas : c'est le défaut |
| `CASCADE` | ses réservations partent avec elle | leur `salle_id` suit le nouvel `id` |
| `SET NULL` | leur `salle_id` passe à `NULL` | leur `salle_id` passe à `NULL` |

- La clause se pose à la création comme ici, et se change en retirant puis en reposant la contrainte.
- `CASCADE` s'écrit en connaissance de cause : il efface des lignes qu'on n'a pas nommées.
- `ON UPDATE` ne se déclenche jamais ici : un `id` `AUTO_INCREMENT` n'est pas réécrit.

---

<!-- _class: exercise -->

## [TD 05 - Modifier et supprimer](TD/TD-05-modifier-et-supprimer.md)

---

<!-- _class: correction -->

## Correction - Une écriture, écrite en SQLModel

```python
piste = session.get(Piste, 3)
piste.duree += 10
session.commit()
```

```python
session.exec(
    update(Piste).where(Piste.album_id == 1).values(duree=Piste.duree + 100)
)
session.commit()
```

- Pas d'`UPDATE` à écrire : on lit l'objet, on le modifie, le `commit` écrit la différence.
- En masse, `update(...).values(...)` envoie une seule requête, sans rien lire.

---

<!-- _class: intercalaire -->
<!-- header: "07 - Les relations N..N" -->
<!-- _header: "" -->

# 07 - Les relations N..N

## Deux tables, et une troisième pour les relier

---

## Le schéma que l'on met en place

![h:360](assets/deck/schema-nn.svg)

- Une salle accueille plusieurs réservations, une réservation ne vise qu'une salle : le 1..N est déjà là.
- Une salle porte plusieurs équipements, un équipement est dans plusieurs salles : c'est le N..N.
- `salle_equipement` ne porte aucune donnée propre, seulement ses deux références.

---

## I. Pourquoi une troisième table

```sql
-- une seule valeur par colonne : voilà le problème
CREATE TABLE salle (
  ...
  equipements VARCHAR(200)   -- 'projecteur, tableau blanc'
);
```

- Une clé étrangère n'écrit qu'une chose : le 1..N. Une colonne pointe vers une ligne, plusieurs lignes peuvent viser la même.
- Le N..N ne s'écrit pas de cette façon : ni la salle ni l'équipement ne peut tenir une seule référence à l'autre.
- On le découpe alors en deux 1..N, avec une table au milieu : elle pointe vers une salle d'un côté, vers un équipement de l'autre.

---

<!-- _class: serre -->

## I. La table de liaison

```sql
CREATE TABLE equipement (
  id  INT PRIMARY KEY,
  nom VARCHAR(80) NOT NULL
);

CREATE TABLE salle_equipement (
  salle_id      INT NOT NULL,
  equipement_id INT NOT NULL,
  PRIMARY KEY (salle_id, equipement_id)
);
```

- La clé primaire est composée des deux colonnes : une même paire ne peut exister deux fois.
- La table ne porte que la liaison, aucune donnée propre.
- Les deux colonnes sont obligatoires : une liaison à moitié renseignée ne veut rien dire.

---

## I. Les clés étrangères, après la table

```sql
ALTER TABLE salle_equipement
  ADD CONSTRAINT fk_se_salle
  FOREIGN KEY (salle_id) REFERENCES salle(id);

ALTER TABLE salle_equipement
  ADD CONSTRAINT fk_se_equipement
  FOREIGN KEY (equipement_id) REFERENCES equipement(id);
```

- Une contrainte se pose aussi bien dans le `CREATE TABLE` qu'après coup : la table peut exister avant elle.
- Chaque clé étrangère fait un des deux 1..N : deux clés, et le N..N a disparu.
- Nommer la contrainte n'est pas décoratif : c'est ce nom qui permet de la retirer ou de la changer.

---

## II. Remplir la liaison

```sql
INSERT INTO equipement (id, nom) VALUES
  (1, 'projecteur'), (2, 'tableau blanc'), (3, 'visioconférence');

INSERT INTO salle_equipement (salle_id, equipement_id) VALUES
  (1, 1), (1, 2), (2, 1), (3, 3);
```

- Une ligne de liaison est une paire, pas une entité : elle n'a ni nom ni durée.
- Le projecteur porte le numéro 1 dans deux salles : c'est le N de chaque côté.
- Réinsérer la même paire est refusé, la clé primaire la garde.

---

<!-- _class: serre -->

## II. Lire à travers la liaison

```sql
SELECT s.nom AS salle, e.nom AS equipement
FROM salle AS s
JOIN salle_equipement AS se ON se.salle_id = s.id
JOIN equipement AS e ON e.id = se.equipement_id
ORDER BY s.nom;
```

| salle | equipement |
| --- | --- |
| A101 | projecteur |
| A101 | tableau blanc |
| A102 | visioconférence |
| B204 | projecteur |

- Deux jointures, une par saut : salle vers la liaison, liaison vers l'équipement.
- Le résultat porte plus de lignes que de salles, et c'est normal : une ligne par paire.

---

## Aparté - le One to One

```sql
CREATE TABLE facture (
  id             INT PRIMARY KEY,
  montant        DECIMAL(8,2) NOT NULL,
  reservation_id INT NOT NULL UNIQUE,
  CONSTRAINT fk_facture_reservation
    FOREIGN KEY (reservation_id) REFERENCES reservation(id)
);
```

- Une réservation a au plus une facture, une facture appartient à une seule réservation.
- Même mécanique que le 1..N, plus une contrainte `UNIQUE` sur la clé étrangère : c'est elle qui limite à un.
- Sans `UNIQUE`, la clé étrangère autoriserait plusieurs factures pour la même réservation.
- La clé étrangère peut elle-même devenir la clé primaire, et la colonne `id` disparaît.

---

<!-- _class: exercise -->

## [TD 06 - Créer et interroger une relation N..N](TD/TD-06-les-relations-n-n.md)

---

<!-- _class: correction -->

## Correction - Une liaison, écrite en SQLModel

```python
class AlbumArtiste(SQLModel, table=True):
    album_id: int = Field(foreign_key="album.id", primary_key=True)
    artiste_id: int = Field(foreign_key="artiste.id", primary_key=True)
```

```python
select(Album, Artiste)
    .join(AlbumArtiste, AlbumArtiste.album_id == Album.id)
    .join(Artiste, Artiste.id == AlbumArtiste.artiste_id)
```

- Deux `primary_key=True` font la clé composée, comme le `PRIMARY KEY (a, b)` du SQL.
- La liaison se joint deux fois : `select(Album, Artiste)` demande deux objets par ligne.
- Un `.join` par saut, la condition du `ON` comprise dans le second argument.

---

<!-- _class: intercalaire -->
<!-- header: "08 - Transactions" -->
<!-- _header: "" -->

# 08 - Transactions

## Une seule unité, ou rien

---

## I. La transaction

```sql
START TRANSACTION;
UPDATE salle SET places = places - 2 WHERE id = 1;
UPDATE salle SET places = places + 2 WHERE id = 2;
COMMIT;   -- ou ROLLBACK;
```

- Les deux écritures réussissent ensemble, ou aucune.
- `ROLLBACK` annule tout ce qui n'est pas encore commité.
- En autocommit, chaque requête est sa propre transaction, et le filet disparaît.

---

## I. ACID

| Garantie | Ce qu'elle empêche |
| --- | --- |
| Atomicité | une écriture sur deux passe |
| Cohérence | une contrainte violée reste dans les données |
| Isolation | deux transactions se lisent à moitié faites |
| Durabilité | un commit perdu au redémarrage |

> Une transaction qui n'a pas `COMMIT` n'a rien écrit. Une qui a commité a écrit, même si le serveur tombe juste après.

---

<!-- _class: exercise -->

## [TD 07 - Les transactions](TD/TD-07-les-transactions.md)

---

<!-- _class: correction -->

## Correction - Une transaction, écrite en SQLModel

```python
with Session(engine) as session:
    album = Album(titre="Time Out", annee=1959)
    session.add(album)
    session.flush()
    session.add(Piste(titre="Take Five", duree=324, album_id=album.id))
    session.commit()
```

- La session **est** la transaction : il n'y a pas de `START TRANSACTION` à écrire.
- Sortir du `with` sans `commit` annule : le `rollback` est implicite.
- Chaque `commit` en referme une et en ouvre une autre, ce qui suit n'est plus dans la même.

---

<!-- _class: intercalaire -->
<!-- header: "09 - Indexes" -->
<!-- _header: "" -->

# 09 - Indexes

## Pourquoi une jointure peut prendre une seconde ou une heure

---

## I. L'index

![h:250](assets/deck/index.svg)

- La clé primaire est indexée d'office ; un index peut aussi se poser sur une autre colonne, ici `nom`.
- Chercher par `nom` parcourt cette liste courte, pas les lignes de la table.
- La recherche est dichotomique : à chaque comparaison, la moitié des entrées restantes s'écarte.
- Un `INT` se compare en un coup et pèse 4 octets ; un `VARCHAR(80)`, jusqu'à 80.
- Chaque index coûte à l'écriture : il se met à jour à chaque `INSERT`, `UPDATE`, `DELETE`.

---

## I. La recherche dichotomique

![w:820](assets/deck/dichotomie.svg)

- Chaque comparaison écarte la moitié des valeurs restantes.
- Huit valeurs : 3 comparaisons au pire. Un million : 20.
- Un balayage des mêmes lignes en demande un million.
- Sur une liste non triée, la dichotomie ne peut pas conclure.

---

## II. La complexité, ce que coûte une requête

La complexité dit comment le travail grandit avec les données, pas en combien de secondes. On l'écrit `O(...)` : l'ordre de grandeur, le facteur constant mis de côté.

| Coût | Ce que fait la base | Pour un million de lignes |
| --- | --- | --- |
| `O(1)` | une entrée trouvée d'un coup | 1 opération |
| `O(log n)` | dichotomie sur une liste triée | 20 comparaisons |
| `O(n)` | toute la table lue | 1 000 000 de lignes |
| `O(n²)` | chaque ligne contre chaque ligne | 1 000 milliards de paires |

---

## II. Les index ne sont pas gratuits

![w:900](assets/deck/index-cout.svg)

- Un index garde une copie triée de la colonne, avec le pointeur vers chaque ligne : la donnée est écrite deux fois.
- Chaque `INSERT`, `UPDATE`, `DELETE` met à jour tous les index de la table.
- On indexe ce qu'on filtre, trie ou joint, jamais tout : `salle_id` et `debut` sur `reservation`, et pas `id`, déjà clé primaire.

---

<!-- _class: serre -->

## III. Joindre, avec ou sans index

![w:780](assets/deck/jointure-sans-index.svg)

| Cas | Ce que fait la base | Pour 10 000 réservations et 1 000 salles |
| --- | --- | --- |
| sans index sur `salle_id` | chaque réservation relit les 1 000 salles | 10 000 000 de comparaisons |
| avec index sur `salle_id` | chaque réservation descend l'index, une dizaine de pas | 100 000 comparaisons |

- Le résultat est identique au ligne près : c'est le travail fourni qui change d'ordre de grandeur, d'un facteur cent ici.

---

<!-- header: "" -->

## Le TP-01

Le socle persistant du domaine, écrit à la main, sans framework ni test automatisé.

- Le schéma complet, salles et réservations, avec ses contraintes.
- L'amorçage des données.
- Un script qui exécute les sept gestes du cours sur cette base.
- `verifie.py` au vert.

---

<!-- _class: lead -->
<!-- _header: "" -->
<!-- _paginate: false -->

# Fin

## Merci de votre attention
