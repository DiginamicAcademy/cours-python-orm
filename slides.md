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

## Une notion, deux écritures : à la main, puis dans le code

---

## Ce que couvre ce cours

- **Réglér une base** : charset, interclassement, utilisateur applicatif, types.
- **Écrire le schéma et les données** : `CREATE TABLE`, contraintes, `INSERT`, `ALTER TABLE`.
- **Lire** : `SELECT`, filtres, tri, agrégats, jointures.
- **Piloter depuis Python** : moteur, session, modèles de table, repository.
- **Livrer un socle persistant** que le cours suivant branchera sur une API.

---


## Comment se lit ce cours

Chaque section porte une notion, et se lit en deux temps.

- **A. en SQL** : le geste, écrit à la main, exécuté sur la base.
- **B. en SQLModel** : le même geste, écrit en Python.

> On ne montre pas l'outil avant la difficulté qu'il résout. On la montre, puis on l'écrit deux fois, et on compare.

---

## Le programme du cours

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

## Ce qu'on décide avant d'écrire une ligne de code

---

## I. Ce qu'est une base, et ce qu'on décide avant

### A. En SQL

- Un **SGBD est un serveur**, pas un fichier. Un serveur écoute, authentifie, sauvegarde. SQLite fait exception, et cette exception explique la moitié de ses limites.
- **Table, ligne, colonne** : ce vocabulaire ne changera plus jusqu'au dernier jour.
- **Clé primaire** identifie une ligne. **Clé étrangère** désigne une ligne d'une autre table. Deux rôles, deux colonnes, jamais la même.
- **Cardinalité** : elle se lit dans la phrase métier. « Une salle accueille plusieurs réservations » donne le sens de la clé étrangère.
- **Normalisation** : données atomiques, puis pas de dépendance partielle, puis pas de dépendance transitive.

---

## I. Ce qu'est une base, et ce qu'on décide avant

### A. En SQL, sur un exemple qu'on dégrade

Une réservation qui porte le nom de la salle et son étage duplique deux fois la même information.

```sql
-- 1FN : une colonne, une valeur. Ici, les deux salles sont dans une seule case.
salles_utilisees = 'A101, B204'

-- 3FN : l'étage dépend de la salle, pas de la réservation.
reservation(id, salle_nom, salle_etage, debut)
```

> Ce qu'on répare ici, on ne le répare plus après. La normalisation n'est pas une préférence de style, c'est ce qui empêche la même vérité d'exister à deux endroits.

---

## I. Ce qu'est une base, et ce qu'on décide avant

### B. En SQLModel

- **Le code ne choisit pas les cardinalités, il les traduit.** Une erreur de cardinalité ne se voit pas à la compilation : elle se paie à la première requête.
- Ce qu'une classe apporte : un nom, des types, et une ligne qu'on lit comme un objet.
- Ce qu'elle n'apporte pas : aucune garantie que la base existe, ni qu'elle est à jour.
- Convention du cours : **table au singulier**, ressource au pluriel le jour où il y aura des routes.

```python
class Salle(SQLModel, table=True):   # traduit une décision, ne la prend pas
    id: int | None = Field(default=None, primary_key=True)
    nom: str
```

---

## II. Charset et interclassement

### A. En SQL

- Le **charset** décide des caractères qu'on peut stocker. `utf8mb4` encode tout l'Unicode, quatre octets au plus. `latin1` ne sait pas écrire `Élodie`.
- Le symptôme d'un mauvais choix : des points d'interrogation, ou `Ã©` à la place de `é`. Ce qui a été perdu ne se récupère pas toujours.
- La **collation**, ou interclassement, décide comment la base **compare** et **trie**.
- `_ci` ignore la casse, `_bin` compare octet par octet. `general_ci` va vite, `unicode_ci` traite les accents correctement.

```sql
CREATE DATABASE reservations
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

---

## II. Charset et interclassement

### A. En SQL, la démonstration

Deux bases, même contenu, deux collations. La requête est identique.

```sql
-- base en utf8mb4_unicode_ci
SELECT nom FROM salle WHERE nom = 'elodie';
--  Élodie

-- base en utf8mb4_bin
SELECT nom FROM salle WHERE nom = 'elodie';
--  (aucune ligne)
```

> La requête n'a pas changé, la donnée n'a pas changé, le résultat si. Et rien dans le code ne le signale.

---

## II. Charset et interclassement

### B. En SQLModel

- **Rien.** Aucune ligne de Python ne décide du charset. C'est la seule notion du cours qui se décide entièrement hors du code.
- Le choix se fait **une fois**, à la création de la base, avant la première classe.
- Le modèle hérite du réglage sans le connaître. Le changer après coup, c'est convertir toutes les colonnes texte, avec le risque de perte.
- Conséquence pratique : **aucun test ne rattrapera ce choix**. Il se décide, il ne se vérifie pas.

---

## III. L'utilisateur applicatif

### A. En SQL

- `root` sert à administrer, jamais à faire tourner une application.
- Un compte applicatif a les droits dont l'application a besoin, et pas les autres.

```sql
CREATE USER 'app_reservations'@'localhost' IDENTIFIED BY '...';
GRANT SELECT, INSERT, UPDATE, DELETE
  ON reservations.* TO 'app_reservations'@'localhost';
FLUSH PRIVILEGES;
```

> Un compte applicatif compromis ne détruit pas les autres bases du serveur. C'est toute la différence avec `root`, et elle ne coûte que ces trois lignes.

---

## III. L'utilisateur applicatif

### B. En SQLModel

C'est exactement ce que consomme `create_engine`, et rien de plus.

```python
import os
from dotenv import load_dotenv
from sqlmodel import create_engine

load_dotenv()

engine = create_engine(
    f"mysql+pymysql://{os.environ['DB_USER']}:{os.environ['DB_PASSWORD']}"
    f"@{os.environ['DB_HOST']}:{os.environ['DB_PORT']}/{os.environ['DB_NAME']}",
    echo=False,
)
```

- Le fichier `.env` porte les valeurs, le code les lit, le `.gitignore` les garde hors du dépôt.
- Changer de machine ne touche pas au code : seule l'adresse change.

---

## IV. Les types

### A. En SQL

| Type | Ce qu'il accepte | Le piège |
| --- | --- | --- |
| `INT` | -2,1 à 2,1 milliards | trop petit pour un identifiant à forte volumétrie |
| `VARCHAR(n)` | n caractères | `n` se choisit, il ne se rallonge pas sans `ALTER` |
| `TEXT` | long, non indexable en entier | trier dessus coûte cher |
| `DECIMAL(7,2)` | 99 999,99 exact | `FLOAT` arrondit, jamais pour de l'argent |
| `DATE`, `DATETIME` | date, date et heure | pas de fuseau : il se décide ailleurs |
| `BOOLEAN` | vrai ou faux | c'est un `TINYINT(1)` déguisé |

---

## IV. Les types

### A. En SQL, les trois options qui changent l'usage

```sql
CREATE TABLE salle (
  id      INT AUTO_INCREMENT PRIMARY KEY,
  nom     VARCHAR(80) NOT NULL UNIQUE,
  etage   INT NULL,
  places  INT NOT NULL DEFAULT 0,
  CONSTRAINT places_positives CHECK (places >= 0)
);
```

- `AUTO_INCREMENT` : la base attribue l'identifiant, le code ne l'invente pas.
- `DEFAULT` : la valeur existe quand on ne la donne pas.
- `NULL` : l'absence est autorisée, et elle devra être traitée partout où la colonne est lue.

---

## IV. Les types

### B. En SQLModel

| Annotation Python | Type SQL obtenu | Ce qu'elle change |
| --- | --- | --- |
| `int` | `INTEGER` | non nul par défaut |
| `str` | `VARCHAR` | sans longueur explicite si non bornée |
| `Decimal` | `DECIMAL` | exact, pour l'argent |
| `date`, `datetime` | `DATE`, `DATETIME` | pas de fuseau porté par le type |
| `bool` | `BOOLEAN` | stocké comme un entier |

- `int | None` rend la colonne nullable. Ce n'est pas une commodité de typage, c'est une décision de schéma.
- `Field(max_length=80)` borne la validation du modèle, **pas** la colonne en base : la contrainte réelle se pose en SQL.

---

## IV. Les types

### B. En SQLModel, ce que l'affinité ne tient pas

Sur un moteur qui applique les types, une chaîne ne rentre pas dans une colonne entière. Sur SQLite, si.

```python
# SQLite accepte ceci sans un mot
INSERT INTO salle (nom, places) VALUES ('B204', 'douze')
```

> Le cours travaille sur un serveur, MariaDB, précisément pour que ce genre d'erreur se voie. Ce que le type garantit dépend du moteur, et le savoir fait partie du métier.

---

<!-- _class: intercalaire -->
<!-- header: "02 - Écrire : le schéma et les données" -->
<!-- _header: "" -->

# 02 - Écrire : le schéma et les données

## Créer, insérer, corriger

---

## I. Créer une table

### A. En SQL

`CREATE TABLE` avec ses colonnes, ses types, sa clé primaire, ses contraintes, sa clé étrangère, et l'action de suppression avec sa raison.

---

## I. Créer une table

### B. En SQLModel

`table=True`, `Field`, `foreign_key`, `ondelete`, `__table_args__`. Ce que le registre des modèles exige pour que `create_all` voie la table.

---

## II. Insérer

### A. En SQL

`INSERT` d'une ligne, puis de plusieurs. `INSERT ... SELECT`. Les requêtes de contrôle, qui ne sont pas du confort.

---

## II. Insérer

### B. En SQLModel

Moteur, session, `add`, `flush`, `commit`, `rollback`. Et l'ordre des écritures quand deux tables sont liées par une clé étrangère.

---

## III. Modifier un schéma qui existe

### A. En SQL

`ALTER TABLE` : ajouter une colonne, changer un type, poser une contrainte après coup. Ce qu'on fait dès que la base contient des données.

---

## III. Modifier un schéma qui existe

### B. En SQLModel

`create_all` ne migre pas. Il ne voit pas les écarts, ne les signale pas, et l'échec arrive plus tard, ailleurs. Ce que cela impose de faire autrement.

---

<!-- _class: intercalaire -->
<!-- header: "03 - Lire : requêtes et agrégats" -->
<!-- _header: "" -->

# 03 - Lire : requêtes et agrégats

## Sélectionner, agréger, joindre

---

## I. Sélectionner et filtrer

### A. En SQL

`SELECT` avec projection et alias, `DISTINCT`, `WHERE`, `IN`, `BETWEEN`, `LIKE`, le piège de `NULL`, `ORDER BY`, `LIMIT` et `OFFSET`.

---

## I. Sélectionner et filtrer

### B. En SQLModel

`select()`, `where`, `order_by`, `limit` et `offset`. Le résultat est une collection d'objets, pas des lignes. `first` contre `one`.

---

## II. Agréger

### A. En SQL

`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`, et la différence décisive entre `COUNT(*)` et `COUNT(colonne)`.

---

## II. Agréger

### B. En SQLModel

`func.count`, `group_by`. Et la leçon honnête : pour un agrégat, redescendre en SQL n'est pas une faute.

---

## III. Joindre

### A. En SQL

`INNER`, `LEFT`, la ligne qui double sans qu'on l'ait demandé, l'anti-jointure. Ce qu'un `JOIN` répond et qu'aucune autre écriture ne remplace.

---

## III. Joindre

### B. En SQLModel

`selectinload` contre le N+1, avec le comptage des requêtes avant et après. Puis le `JOIN` qu'on écrit quand même dans une application réelle.

> C'est la section où le miroir se fend : l'ORM évite la jointure dans le cas courant et ne l'élimine jamais. Le tout-ORM et le tout-SQL sont deux erreurs symétriques.

---

<!-- _class: intercalaire -->
<!-- header: "04 - Écrire, protéger, livrer" -->
<!-- _header: "" -->

# 04 - Écrire, protéger, livrer

## Modifier, transiger, se défendre, rendre

---

## I. Mettre à jour et supprimer

### A. En SQL

`UPDATE` et `DELETE`, la règle du `WHERE`, viser puis tirer. Et le refus de la base quand une clé étrangère tient.

---

## I. Mettre à jour et supprimer

### B. En SQLModel

Lire l'objet, le modifier, le commiter. Supprimer. L'idempotence d'un `DELETE`, et `passive_deletes` quand la base doit agir seule.

---

## II. La transaction

### A. En SQL

`BEGIN`, `COMMIT`, `ROLLBACK`, ACID, l'autocommit. La démonstration à deux sessions, qui montre ce qu'aucune explication ne remplace.

---

## II. La transaction

### B. En SQLModel

`commit`, `rollback`, `expire_on_commit`, et l'objet détaché qui lève une erreur là où on ne l'attendait pas.

---

## III. Ce que le code protège

### A. En SQL, la faille exécutée pour de vrai

```python
email = "' OR '1'='1"
curseur.execute(f"SELECT * FROM utilisateur WHERE email = '{email}'")
#  toute la table sort
```

Puis la parade, et sa mécanique :

```python
curseur.execute("SELECT * FROM utilisateur WHERE email = %s", (email,))
```

> La requête préparée n'est pas la faille, elle en est le remède. La valeur liée ne devient jamais du code.

---

## III. Ce que le code protège

### B. En SQLModel

- `where()` envoie un **paramètre lié** par construction : l'écriture fautive n'est pas à portée de main.
- `text(f"...")` reste la trappe ouverte, et elle existe même avec un ORM.
- Ce que l'ORM ne protège pas : une règle métier, une borne, une contrainte de contrôle. Elles se posent en base ou dans le modèle, pas dans l'espoir.

---

## IV. Le TP-00 : conception du back-end

Le socle persistant du domaine, livré à plat, sans HTTP, sans test automatisé.

- Le schéma écrit deux fois, et vérifié à la base.
- L'amorçage des données.
- Six opérations dans le repository : créer, lire, lister, filtrer, modifier, supprimer.
- Les trois refus rendus distinctement : absent, doublon, contrainte violée.
- `verifie.py` au vert.

> Ce socle est le point de départ du TP-01, huit jours plus tard. Il n'est pas noté, il est publié.

---

## Ce qu'on emporte

- Une base se règle **avant** d'être écrite : charset, collation, utilisateur, types.
- Un schéma se décide en cardinalités, pas en colonnes.
- Le SQL reste nécessaire : il écrit, il lit, il joint, et il explique ce que l'ORM fait à sa place.
- L'ORM n'est pas une abstraction morale, c'est un outil qui a un domaine et des limites.
- Le socle persistant est livré, et le cours suivant le branche.

---
