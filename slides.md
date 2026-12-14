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

## Comment lire ce cours

- **A. en SQL** : le geste, écrit à la main sur la base.
- **B. en SQLModel** : le même geste, écrit en Python.

---

## Le programme

| # | Chapitre |
| --- | --- |
| 01 | La base et ses réglages |
| 02 | Écrire : le schéma et les données |
| 03 | Lire : requêtes et agrégats |
| 04 | Écrire, protéger, livrer |

---

<!-- _class: intercalaire -->
<!-- header: "01 - La base et ses réglages" -->
<!-- _header: "" -->

# 01 - La base et ses réglages

## Ce qu'on décide avant d'écrire du code

---

## I. Ce qu'est une base

### A. En SQL

- Un SGBD est un serveur : il écoute, authentifie, sauvegarde.
- Table, ligne, colonne.
- Clé primaire : elle identifie une ligne.
- Clé étrangère : elle en désigne une dans une autre table.
- La cardinalité se lit dans la phrase métier.
- Normalisation : données atomiques, sans dépendance partielle ni transitive.

---

## I. Ce qu'est une base

### A. En SQL, un schéma qui se dégrade

```sql
-- 1FN : les deux salles tiennent dans une seule case
salles_utilisees = 'A101, B204'

-- 3FN : l'étage dépend de la salle, pas de la réservation
reservation(id, salle_nom, salle_etage, debut)
```

---

## I. Ce qu'est une base

### B. En SQLModel

- Le code traduit les cardinalités, il ne les choisit pas.
- Une classe donne un nom et des types, pas une base à jour.
- Une table au singulier, une ressource au pluriel.

```python
class Salle(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    nom: str
```

---

## II. Charset et interclassement

### A. En SQL

- `utf8mb4` encode tout l'Unicode. `latin1` ne sait pas écrire `Élodie`.
- Mauvais charset : des points d'interrogation, ou `Ã©` à la place de `é`.
- La collation décide comment on compare et comment on trie.
- `_ci` ignore la casse, `_bin` compare octet par octet.

```sql
CREATE DATABASE reservations
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

---

## II. Charset et interclassement

### A. En SQL, la démonstration

```sql
-- base en utf8mb4_unicode_ci
SELECT nom FROM salle WHERE nom = 'elodie';
--  Élodie

-- base en utf8mb4_bin
SELECT nom FROM salle WHERE nom = 'elodie';
--  aucune ligne
```

---

## II. Charset et interclassement

### B. En SQLModel

- Aucune ligne de Python ne décide du charset.
- Le choix se fait une fois, à la création de la base.
- Le changer après coup convertit toutes les colonnes texte.

---

## III. L'utilisateur applicatif

### A. En SQL

- `root` administre. Il ne fait pas tourner l'application.
- Un compte applicatif, avec les seuls droits nécessaires.

```sql
CREATE USER 'app_reservations'@'localhost' IDENTIFIED BY '...';
GRANT SELECT, INSERT, UPDATE, DELETE
  ON reservations.* TO 'app_reservations'@'localhost';
```

---

## III. L'utilisateur applicatif

### B. En SQLModel

```python
from dotenv import load_dotenv
import os
from sqlmodel import create_engine

load_dotenv()

engine = create_engine(
    f"mysql+pymysql://{os.environ['DB_USER']}:{os.environ['DB_PASSWORD']}"
    f"@{os.environ['DB_HOST']}:{os.environ['DB_PORT']}/{os.environ['DB_NAME']}",
)
```

- Le `.env` porte les valeurs, le `.gitignore` les garde hors du dépôt.

---

## IV. Les types

### A. En SQL

| Type | Ce qu'il accepte | Le piège |
| --- | --- | --- |
| `INT` | ± 2,1 milliards | trop petit pour un gros volume |
| `VARCHAR(n)` | n caractères | la longueur ne se rallonge pas sans `ALTER` |
| `TEXT` | long | trier dessus coûte cher |
| `DECIMAL(7,2)` | 99 999,99 exact | `FLOAT` arrondit |
| `DATE`, `DATETIME` | date, date et heure | pas de fuseau |
| `BOOLEAN` | vrai ou faux | c'est un `TINYINT(1)` |

---

## IV. Les types

### A. En SQL, les options

```sql
CREATE TABLE salle (
  id      INT AUTO_INCREMENT PRIMARY KEY,
  nom     VARCHAR(80) NOT NULL UNIQUE,
  etage   INT NULL,
  places  INT NOT NULL DEFAULT 0,
  CONSTRAINT places_positives CHECK (places >= 0)
);
```

- `AUTO_INCREMENT` : la base attribue l'identifiant.
- `DEFAULT` : la valeur existe quand on ne la donne pas.
- `NULL` : l'absence est autorisée, et devra être traitée.

---

## IV. Les types

### B. En SQLModel

| Annotation | Type SQL | Ce qu'elle change |
| --- | --- | --- |
| `int` | `INTEGER` | non nul par défaut |
| `str` | `VARCHAR` | longueur non bornée |
| `Decimal` | `DECIMAL` | exact, pour l'argent |
| `date`, `datetime` | `DATE`, `DATETIME` | pas de fuseau |
| `bool` | `BOOLEAN` | stocké comme un entier |

- `int | None` rend la colonne nullable : c'est une décision de schéma.
- `Field(max_length=80)` borne le modèle, pas la colonne.

---

## IV. Les types

### B. En SQLModel, la limite

Une chaîne ne rentre pas dans une colonne entière. Ce que le type garantit dépend du moteur.

```python
# SQLite accepte ceci sans un mot
INSERT INTO salle (nom, places) VALUES ('B204', 'douze')
```

---

<!-- _class: intercalaire -->
<!-- header: "02 - Écrire : le schéma et les données" -->
<!-- _header: "" -->

# 02 - Écrire : le schéma et les données

## Créer, insérer, corriger

---

## I. Créer une table

### A. En SQL

`CREATE TABLE` : colonnes, types, clé primaire, unicité, `NOT NULL`, `DEFAULT`, `CHECK`, clé étrangère, action de suppression.

---

## I. Créer une table

### B. En SQLModel

`table=True`, `Field`, `foreign_key`, `ondelete`, `__table_args__`. Le registre des modèles, et ce que `create_all` exige.

---

## II. Insérer

### A. En SQL

`INSERT` d'une ligne et de plusieurs, `INSERT ... SELECT`, puis les requêtes de contrôle.

---

## II. Insérer

### B. En SQLModel

Moteur, session, `add`, `flush`, `commit`, `rollback`. L'ordre des écritures entre deux tables liées.

---

## III. Modifier un schéma qui existe

### A. En SQL

`ALTER TABLE` : ajouter une colonne, changer un type, poser une contrainte après coup.

---

## III. Modifier un schéma qui existe

### B. En SQLModel

`create_all` ne migre pas : il ne voit pas les écarts et l'échec arrive plus tard, ailleurs.

---

<!-- _class: intercalaire -->
<!-- header: "03 - Lire : requêtes et agrégats" -->
<!-- _header: "" -->

# 03 - Lire : requêtes et agrégats

## Sélectionner, agréger, joindre

---

## I. Sélectionner et filtrer

### A. En SQL

`SELECT` et ses alias, `DISTINCT`, `WHERE`, `IN`, `BETWEEN`, `LIKE`, le piège de `NULL`, `ORDER BY`, `LIMIT` et `OFFSET`.

---

## I. Sélectionner et filtrer

### B. En SQLModel

`select()`, `where`, `order_by`, `limit`, `offset`. Le résultat est une collection d'objets. `first` contre `one`.

---

## II. Agréger

### A. En SQL

`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`, et `COUNT(*)` contre `COUNT(colonne)`.

---

## II. Agréger

### B. En SQLModel

`func.count`, `group_by`. Pour un agrégat, redescendre en SQL n'est pas une faute.

---

## III. Joindre

### A. En SQL

`INNER`, `LEFT`, la ligne qui double sans qu'on l'ait demandé, l'anti-jointure.

---

## III. Joindre

### B. En SQLModel

`selectinload` contre le N+1, comptage des requêtes avant et après, puis le `JOIN` qu'on écrit quand même.

> L'ORM évite la jointure dans le cas courant, il ne l'élimine jamais.

---

<!-- _class: intercalaire -->
<!-- header: "04 - Écrire, protéger, livrer" -->
<!-- _header: "" -->

# 04 - Écrire, protéger, livrer

## Modifier, transiger, se défendre, rendre

---

## I. Mettre à jour et supprimer

### A. En SQL

`UPDATE` et `DELETE`, la règle du `WHERE`, viser puis tirer, et le refus d'une clé étrangère.

---

## I. Mettre à jour et supprimer

### B. En SQLModel

Lire l'objet, le modifier, le commiter. Supprimer. L'idempotence, et `passive_deletes`.

---

## II. La transaction

### A. En SQL

`BEGIN`, `COMMIT`, `ROLLBACK`, ACID, l'autocommit. La démonstration à deux sessions.

---

## II. La transaction

### B. En SQLModel

`commit`, `rollback`, `expire_on_commit`, et l'objet détaché.

---

## III. Ce que le code protège

### A. En SQL, la faille exécutée

```python
email = "' OR '1'='1"
curseur.execute(f"SELECT * FROM utilisateur WHERE email = '{email}'")
#  toute la table sort
```

Puis la parade :

```python
curseur.execute("SELECT * FROM utilisateur WHERE email = %s", (email,))
```

> La requête préparée n'est pas la faille, elle en est le remède.

---

## III. Ce que le code protège

### B. En SQLModel

- `where()` envoie un paramètre lié par construction.
- `text(f"...")` reste la trappe ouverte.
- Une règle métier se pose en base ou dans le modèle, pas dans l'espoir.

---

## IV. Le TP-00

Le socle persistant du domaine, à plat, sans HTTP et sans test automatisé.

- Le schéma écrit deux fois, vérifié à la base.
- L'amorçage des données.
- Six opérations : créer, lire, lister, filtrer, modifier, supprimer.
- Trois refus distincts : absent, doublon, contrainte violée.
- `verifie.py` au vert.

---

## Ce qu'on emporte

- Une base se règle avant d'être écrite : charset, collation, utilisateur, types.
- Un schéma se décide en cardinalités.
- Le SQL écrit, lit, joint, et explique ce que l'ORM fait à sa place.
- L'ORM a un domaine et des limites.

---
