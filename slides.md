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

- Un SGBD est un serveur : il écoute, authentifie, sauvegarde.

![h:250](assets/deck/schema-vocabulaire.svg)

- Normaliser, c'est ranger les données pour que chaque fait n'existe qu'à un seul endroit.
- 1FN : une case, une valeur. Pas de liste dans une colonne.
- 2FN : une colonne dépend de toute la clé, jamais d'une partie.
- 3FN : une colonne ne dépend pas d'une autre colonne qui n'est pas la clé.

<div class="glossaire"><strong>FN</strong> : forme normale. Une base est en 1FN, 2FN ou 3FN selon les dépendances qu'elle a éliminées.</div>

---

## II. Le charset

- `ascii` : 128 caractères, l'alphabet latin non accentué et la ponctuation. `é` n'y existe pas.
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

---

## II. UPPER et LOWER

```sql
SELECT UPPER('élodie');   --  ÉLODIE
```

- Elles changent la casse, jamais les accents : `ÉLODIE` n'est pas `ELODIE`.
- Comparer sur `UPPER(colonne)` empêche la base d'utiliser l'index : elle transforme chaque ligne avant de comparer.
- En `_ci`, la casse est déjà ignorée : la fonction ne sert à rien.
- En `_bin`, elle ne suffit pas : il reste l'accent.

---

## II. La démonstration

```sql
CREATE DATABASE reservations
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_general_ci;
```

```sql
SELECT nom FROM salle WHERE nom = 'elodie';
--  Élodie
-- la même base en utf8mb4_bin ne rend aucune ligne
```

- `utf8` seul n'est pas `utf8mb4` : sur MariaDB il vaut `utf8mb3`, trois octets au maximum, et refuse tout caractère qui en demande quatre.
- `utf8mb4` va jusqu'à quatre octets. C'est celui qu'on écrit, toujours.

> La requête n'a pas changé, la donnée non plus. Le résultat, si.

---

## III. L'utilisateur applicatif

- `root` administre. Il ne fait pas tourner l'application.
- Un compte applicatif, avec les seuls droits nécessaires.

```sql
CREATE USER 'app_reservations'@'localhost' IDENTIFIED BY '...';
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

- `AUTO_INCREMENT` : la base attribue l'identifiant.
- `DEFAULT` : la valeur existe quand on ne la donne pas.
- `NULL` : l'absence est autorisée, et devra être traitée partout.

```sql
CREATE TABLE salle (
  id      INT AUTO_INCREMENT PRIMARY KEY,
  nom     VARCHAR(80) NOT NULL UNIQUE,
  etage   INT NULL,
  places  INT NOT NULL DEFAULT 0,
  CONSTRAINT places_positives CHECK (places >= 0)
);
```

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
  id      INT AUTO_INCREMENT PRIMARY KEY,
  nom     VARCHAR(80) NOT NULL UNIQUE,
  etage   INT NULL,
  places  INT NOT NULL DEFAULT 0,
  CONSTRAINT places_positives CHECK (places >= 0)
) ENGINE=InnoDB;
```

- `PRIMARY KEY` : l'identifiant, unique et non nul.
- `NOT NULL` : la colonne doit recevoir une valeur.
- `UNIQUE` : deux salles ne peuvent pas porter le même nom.
- `CHECK` : la base refuse une valeur hors bornes.

---

## I. Créer une table, les contraintes

- Une contrainte se **nomme**, sinon la base en invente un nom que personne ne saura lire dans un message d'erreur.
- Elle se vérifie **à chaque écriture**, pas au moment de la déclaration.
- `UNIQUE` crée un index : il accélère la recherche de ce nom.
- Une contrainte se retire : `ALTER TABLE salle DROP INDEX nom;`

> Une contrainte qui n'a pas de nom s'appelle `salle_chk_1`, et personne ne sait ce qu'elle protège.

---

## I. Créer une table, la clé étrangère

```sql
CREATE TABLE reservation (
  id       INT AUTO_INCREMENT PRIMARY KEY,
  salle_id INT NOT NULL,
  debut    DATETIME NOT NULL,
  fin      DATETIME NOT NULL,
  CONSTRAINT fk_reservation_salle
    FOREIGN KEY (salle_id) REFERENCES salle(id)
    ON DELETE RESTRICT ON UPDATE CASCADE
);
```

- `RESTRICT` : impossible de supprimer une salle qui a des réservations.
- `CASCADE` : si l'identifiant d'une salle change, la réservation suit.
- `SET NULL` : la réservation perd sa salle, et devient orpheline volontaire.

---

## II. Insérer

```sql
INSERT INTO salle (nom, etage, places) VALUES ('A101', 1, 12);
INSERT INTO salle (nom, etage, places) VALUES
  ('B204', 2, 8),
  ('C305', 3, 20);
```

- Les colonnes sont nommées : l'ordre du schéma peut changer, l'insertion reste juste.
- `id` n'apparaît pas, la base l'attribue.
- `debut` et `fin` sont obligatoires, `etage` accepte `NULL`.

---

## II. Insérer depuis une requête

```sql
INSERT INTO salle_archive (nom, places)
SELECT nom, places FROM salle WHERE etage = 3;
```

- Utile pour archiver, dupliquer, ou amorcer une table de travail.
- Ne jamais écrire `INSERT ... SELECT` sur la table qu'on lit.
- Penser à `SELECT` d'abord : la requête de contrôle, c'est le même `WHERE`.

---

## II. Ce que la base refuse

| Ce qu'on essaie | Ce qui revient |
| --- | --- |
| `INSERT INTO salle (nom) VALUES ('A101')` | `Duplicate entry 'A101' for key 'nom'` |
| `INSERT INTO salle (nom, places) VALUES ('D1', -3)` | `Check constraint 'places_positives' is violated` |
| `INSERT INTO reservation (salle_id) VALUES (99)` | `Cannot add or update a child row` |
| `INSERT INTO salle (nom) VALUES (NULL)` | `Column 'nom' cannot be null` |

> Le message d'erreur de la base est un document : il nomme la contrainte violée.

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

<!-- _class: intercalaire -->
<!-- header: "03 - Lire : requêtes et agrégats" -->
<!-- _header: "" -->

# 03 - Lire : requêtes et agrégats

## Sélectionner, agréger, joindre

---

## I. Sélectionner et filtrer

```sql
SELECT nom, places FROM salle WHERE places >= 10;
SELECT DISTINCT etage FROM salle;
SELECT nom FROM salle WHERE etage IN (1, 2) AND places BETWEEN 5 AND 15;
SELECT nom FROM salle WHERE nom LIKE 'A%';
```

- La projection choisit les colonnes, le `WHERE` choisit les lignes.
- `DISTINCT` s'applique au résultat entier, pas à une colonne.
- Les alias rendent un calcul lisible : `SELECT SUM(places) AS total`.

---

## I. Le piège de NULL

```sql
SELECT nom FROM salle WHERE etage = NULL;    -- jamais de ligne
SELECT nom FROM salle WHERE etage IS NULL;   -- les salles sans étage
SELECT nom FROM salle WHERE etage <> 1;      -- exclut aussi les NULL
```

- `NULL` n'est pas une valeur, c'est une absence : `= NULL` n'est jamais vrai.
- Toute comparaison avec `NULL` vaut « inconnu », donc la ligne est écartée.
- `NOT IN (1, NULL)` ne renvoie **rien** : un seul `NULL` dans la liste suffit.

---

## I. Trier et paginer

```sql
SELECT nom, places FROM salle ORDER BY places DESC, nom ASC;
SELECT nom FROM salle ORDER BY id LIMIT 10 OFFSET 20;
```

- Sans `ORDER BY`, l'ordre des lignes n'est pas garanti, même s'il paraît stable.
- `LIMIT` sans `ORDER BY` ne rend pas « les dix premiers », il rend dix lignes.
- Une pagination stable se trie sur une colonne unique, l'identifiant.

---

## II. Agréger

```sql
SELECT COUNT(*) FROM salle;            -- le nombre de lignes
SELECT COUNT(etage) FROM salle;        -- le nombre d'étages renseignés
SELECT AVG(places) AS moyenne FROM salle;
SELECT MIN(places), MAX(places) FROM salle;
```

- `COUNT(*)` compte les lignes, `COUNT(colonne)` ignore les `NULL`.
- Un agrégat sans `GROUP BY` répond sur toute la table, en une ligne.
- `AVG` sur des entiers rend un décimal : attention au sens du nombre.

---

## II. Grouper

```sql
SELECT etage, COUNT(*) AS salles, SUM(places) AS capacite
FROM salle
GROUP BY etage
HAVING SUM(places) > 10
ORDER BY etage;
```

- `GROUP BY` fabrique une ligne par groupe.
- `HAVING` filtre les groupes, `WHERE` filtre les lignes, et l'ordre compte.
- Une colonne du `SELECT` qui n'est ni groupée ni agrégée : la base choisit une valeur, ou refuse.

---

## III. Joindre

```sql
SELECT r.id, s.nom, r.debut
FROM reservation AS r
JOIN salle AS s ON s.id = r.salle_id
WHERE r.debut >= '2027-01-06';
```

- `JOIN` croise deux tables sur une égalité, déclarée dans `ON`.
- L'alias de table évite d'écrire deux fois le nom complet.
- Sans `ON`, la requête rend le produit des deux tables.

---

## III. La ligne qui double

Trois réservations dans la salle A101, une requête naïve, et le compte qui ment.

```sql
SELECT s.nom, COUNT(*) AS lignes
FROM salle AS s JOIN reservation AS r ON r.salle_id = s.id
GROUP BY s.nom;
--  A101 | 3

SELECT COUNT(*) FROM salle AS s JOIN reservation AS r ON r.salle_id = s.id;
--  3, alors qu'il n'y a qu'une salle
```

- La jointure duplique la ligne de gauche à chaque correspondance.
- Pour compter des salles, compter `DISTINCT s.id`.

---

## III. LEFT et l'anti-jointure

```sql
-- toutes les salles, réservées ou non
SELECT s.nom, r.id
FROM salle AS s LEFT JOIN reservation AS r ON r.salle_id = s.id;

-- celles qui n'ont aucune réservation
SELECT s.nom
FROM salle AS s LEFT JOIN reservation AS r ON r.salle_id = s.id
WHERE r.id IS NULL;
```

- `LEFT JOIN` garde toutes les lignes de gauche, et remplit de `NULL` à droite.
- Le test `IS NULL` sur la table de droite devient l'anti-jointure.
- `INNER JOIN` aurait supprimé les salles sans réservation : le résultat est différent.

---

<!-- _class: intercalaire -->
<!-- header: "04 - Écrire, protéger, livrer" -->
<!-- _header: "" -->

# 04 - Écrire, protéger, livrer

## Modifier, transiger, se défendre, rendre

---

## I. Mettre à jour

```sql
-- viser d'abord
SELECT id, nom FROM salle WHERE etage = 2;
-- puis tirer
UPDATE salle SET places = places + 2 WHERE etage = 2;
```

- Sans `WHERE`, l'`UPDATE` touche toutes les lignes de la table.
- `SELECT` avant `UPDATE` : la même clause, relue, avant d'écrire.
- La base rend le nombre de lignes touchées : le lire, à chaque fois.

---

## I. Supprimer

```sql
DELETE FROM reservation WHERE fin < '2026-12-01';
DELETE FROM salle WHERE id = 12;   -- refusé si des réservations existent
```

- Sans `WHERE`, la table est vidée.
- `DELETE` est idempotent : la seconde exécution supprime zéro ligne, et c'est normal.
- `ON DELETE RESTRICT` transforme une suppression dangereuse en erreur.

---

## II. La transaction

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

## II. ACID

| Garantie | Ce qu'elle empêche |
| --- | --- |
| Atomicité | une écriture sur deux passe |
| Cohérence | une contrainte violée reste dans les données |
| Isolation | deux transactions se lisent à moitié faites |
| Durabilité | un commit perdu au redémarrage |

> Une transaction qui n'a pas `COMMIT` n'a rien écrit. Une qui a commité a écrit, même si le serveur tombe juste après.

---

## III. Ce que le code protège

```python
email = "' OR '1'='1"
curseur.execute(f"SELECT * FROM utilisateur WHERE email = '{email}'")
#  la table entière sort
```

- La valeur saisie devient du code : elle ferme la chaîne et en ouvre une autre.
- Ce n'est pas une question de nettoyage de chaîne, c'est une question de grammaire.
- La même faille existe dans un `INSERT`, un `UPDATE`, un `DELETE`.

---

## III. La parade

```python
curseur.execute("SELECT * FROM utilisateur WHERE email = %s", (email,))
```

- La requête part au serveur avant les valeurs : la valeur ne peut pas changer la grammaire.
- Un paramètre lié, jamais un formatage, jamais une concaténation.
- Le moindre privilège complète : le compte applicatif n'a que les droits nécessaires.

---

## IV. Le TP-00

Le socle persistant du domaine, écrit à la main, sans framework ni test automatisé.

- Le schéma complet, salles et réservations, avec ses contraintes.
- L'amorçage des données.
- Un script qui exécute les sept gestes du cours sur cette base.
- `verifie.py` au vert.

---

## Ce qu'on emporte

- Une base se règle avant d'être écrite : charset, collation, utilisateur, types.
- Un schéma se décide en cardinalités.
- Le SQL écrit, lit, joint, et il explique tout le reste.
- Une contrainte qui n'a pas de nom ne protège personne.

---
