[Sommaire](Readme.md) · [Chapitre suivant →](02-ecrire-le-schema-et-les-donnees.md)

# 01 - La base et ses réglages

## Objectifs

Une base de données ne se règle pas après coup. Le jeu de caractères, la
collation, le compte qui s'y connecte et les types des colonnes se décident
avant la première table, et se corrigent mal une fois les données écrites.

Ce chapitre traite ce travail de réglage, et le vocabulaire qui va avec.

À l'issue de ce chapitre, vous serez capable de :

- distinguer une base d'un serveur de bases de données, et dire qui écoute ;
- lire un schéma par ses tables, ses clés et ses cardinalités ;
- reconnaître une donnée mal rangée et nommer la forme normale qu'elle viole ;
- choisir un jeu de caractères et une collation, et savoir ce qui casse sinon ;
- créer un compte applicatif avec les seuls droits dont l'application a besoin ;
- choisir un type de colonne en connaissant ce qu'il garantit et ce qu'il ne
  garantit pas.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Ce qu'est une base](#01-i-ce-qu-est-une-base)
- [II. Charset et interclassement](#01-ii-charset-et-interclassement)
- [III. L'utilisateur applicatif](#01-iii-l-utilisateur-applicatif)
- [IV. Les types](#01-iv-les-types)
- [Le TD 01](#01-le-td-01)
- [Correction - Brancher Python sur la base](#01-correction-brancher-python-sur-la-base)
- [Correction - Ce que SQLModel décide](#01-correction-ce-que-sqlmodel-decide)
- [Ce qu'il faut retenir](#01-ce-qu-il-faut-retenir)

<a id="01-i-ce-qu-est-une-base"></a>

## I. Ce qu'est une base

### A. Un serveur, pas un fichier

Un fichier de données s'ouvre. Un serveur de bases de données, lui, écoute sur un
port, vérifie qui se présente, et répond à des requêtes.

Cette distinction commande tout le reste du cours.

- Le serveur garde les données, applique les contraintes et gère les accès
  concurrents.
- Le client, lui, ne touche jamais les fichiers : il envoie du texte et reçoit
  un résultat.
- Le compte utilisé par le client décide de ce qu'il peut lire et écrire.

La base du cours est une **MariaDB**, fournie avec l'environnement de travail.
Deux conséquences pratiques : les données survivent à l'arrêt du programme qui
les manipule, et deux personnes peuvent travailler sur la même base en même
temps.

> Un fichier qu'on ouvre à deux se corrompt. Un serveur qui reçoit deux requêtes
> les sérialise. C'est la raison d'être du serveur.

### B. Table, ligne, colonne

Une table range des lignes de même forme : toutes décrivent la même chose, avec
les mêmes attributs.

- Une **table** : un type d'objet que l'application connaît. `salle`,
  `reservation`, `utilisateur`.
- Une **ligne** : un objet précis de ce type. La salle A101, la réservation de
  mardi.
- Une **colonne** : un attribut commun à toutes les lignes, avec un type. Le nom
  de la salle, son étage, sa capacité.

Le vocabulaire de la théorie relationnelle ajoute un mot : la colonne s'appelle
aussi un attribut, et la ligne un tuple. Les deux vocabulaires désignent la même
chose, le cours emploie celui des développeurs.

### C. Clé primaire et clé étrangère

Une table a besoin d'un moyen sûr de désigner une de ses lignes. C'est la **clé
primaire** : une colonne, ou un groupe de colonnes, dont la valeur identifie une
ligne et une seule.

- Elle est unique : deux lignes ne peuvent pas la partager.
- Elle n'est jamais nulle : une ligne sans identité n'existe pas.
- Elle ne change pas : tout ce qui la référence suivrait le changement.

La **clé étrangère** est l'autre rôle. Elle est une colonne d'une table qui
contient la clé primaire d'une autre table, et qui exprime ainsi un lien.

    salle(id, nom, etage, places)
    reservation(id, salle_id, debut, fin)

Dans `reservation`, `id` est la clé primaire, `salle_id` la clé étrangère. Elle
désigne une ligne de `salle`, et elle n'a de sens que par rapport à elle.

> Deux clés, deux rôles. Une colonne qui identifie sa propre table est primaire ;
> une colonne qui désigne une ligne d'une autre table est étrangère.

![Deux tables, leurs colonnes, la clé primaire de l'une et la clé étrangère de l'autre, et la cardinalité un-à-plusieurs](assets/deck/schema-vocabulaire.svg)

### D. Cardinalités

La cardinalité décrit combien de lignes d'une table peuvent correspondre à une
ligne de l'autre. Elle se lit dans la phrase métier, pas dans le schéma.

- Une salle accueille **plusieurs** réservations, une réservation porte sur
  **une** salle : c'est un **un-à-plusieurs**, et la clé étrangère se place du
  côté "plusieurs", donc dans `reservation`.
- Un utilisateur réserve plusieurs salles, une salle est réservée par plusieurs
  utilisateurs : c'est un **plusieurs-à-plusieurs**, et aucune des deux tables ne
  peut porter la clé étrangère. Il faut une troisième table.

La règle de placement est mécanique : la clé étrangère va toujours du côté où il
y a plusieurs. Se tromper de côté ne se voit pas à la création, cela se voit à
la première requête qui ne peut pas répondre.

### E. Les formes normales

Ranger une base, c'est éliminer les répétitions et les dépendances qui font
qu'une même information vit à deux endroits. Les **formes normales** (FN)
numérotent ces étapes.

- **Première forme normale (1FN)** : une case, une valeur. Une colonne ne
  contient pas de liste. `salles_utilisees = 'A101, B204'` viole la 1FN.
- **Deuxième forme normale (2FN)** : chaque colonne dépend de **toute** la clé,
  pas d'une partie. Vrai seulement quand la clé est composée.
- **Troisième forme normale (3FN)** : aucune colonne ne dépend d'une autre
  colonne qui n'est pas la clé. Si `reservation` porte `salle_nom` et
  `salle_etage`, l'étage dépend de la salle et non de la réservation.

Une base en 3FN a une propriété utile : une information n'existe qu'à un seul
endroit. Corriger un étage de salle demande alors une seule écriture, et non une
chasse dans toutes les réservations.

> La normalisation n'est pas un exercice théorique. C'est la réponse à la
> question "combien d'endroits vais-je devoir corriger le jour où cette valeur
> change ?".

<a id="01-ii-charset-et-interclassement"></a>

## II. Charset et interclassement

### A. Le jeu de caractères

Le **charset**, ou jeu de caractères, décide quels caractères la base sait
stocker et comment elle les encode.

- `ascii` couvre l'alphabet latin non accentué et la ponctuation : 128
  caractères, et le `é` n'y existe pas.
- `latin1` couvre l'Europe de l'Ouest, un octet par caractère. Le `latin1` de
  MariaDB est le cp1252 : l'euro y occupe l'octet `0x80`, une place que le
  latin-1 standard laisse vide. Le grec, lui, n'y a aucune place.
- `utf8mb4` code chaque caractère sur un à quatre octets, et couvre l'Unicode
  entier.

![Quatre caractères et leur encodage dans les trois jeux](assets/deck/charsets.svg)

La table complète, caractère par caractère et code par code, se consulte ici :
[table ASCII](https://www.ascii-code.com/).

Attention à un piège de nommage : `utf8` seul n'est pas `utf8mb4`. Sur MariaDB,
`utf8` est l'alias de `utf8mb3`, qui plafonne à trois octets et refuse tout
caractère qui en demande quatre. C'est `utf8mb4` qu'on écrit, toujours, même
quand aucune donnée ne l'exige encore.

Le symptôme d'un mauvais jeu de caractères est facile à reconnaître : des points
d'interrogation à la place des lettres accentuées, ou un `Ã©` là où l'on
attendait un `é`. Ce dernier cas est un texte encodé deux fois, et il n'est pas
toujours réparable.

Sur MariaDB, le jeu de caractères se fixe à la création de la base et se
propage aux tables qui n'en déclarent pas d'autre.

    CREATE DATABASE reservations
      CHARACTER SET utf8mb4
      COLLATE utf8mb4_general_ci;

### B. La collation

La **collation**, ou interclassement, décide comment deux chaînes se comparent
et dans quel ordre elles se trient. Elle appartient à un jeu de caractères.

| Collation | L'ordre obtenu sur quatre mots |
| --- | --- |
| `utf8mb4_general_ci` | cassis, céleri, cerise, citron |
| `utf8mb4_bin` | cassis, cerise, citron, céleri |

En `_bin`, `é` s'écrit sur deux octets, `0xC3` puis `0xA9`. La comparaison
s'arrête au deuxième caractère : `0xC3` y vaut plus que le `e` de cerise
(`0x65`) et que le `i` de citron (`0x69`). Le tri compare des octets : céleri
passe derrière citron, là où un dictionnaire le place entre cassis et cerise.

    -- base en utf8mb4_general_ci
    SELECT nom FROM salle WHERE nom = 'elodie';   --  Élodie

    -- même base en utf8mb4_bin
    SELECT nom FROM salle WHERE nom = 'elodie';   --  aucune ligne

La requête est identique, la donnée aussi. Le résultat change.

### C. Ce que ça change en pratique

- Une recherche insensible à la casse en `_ci` trouve `Élodie` en tapant
  `elodie`, ce qui est le comportement attendu d'un moteur de recherche.
- En `_bin`, la même recherche ne rend rien : `elodie` et `Élodie` n'ont pas les
  mêmes octets, et la base ne devine pas l'intention.
- `UPPER()` et `LOWER()` changent la casse, jamais les accents : `UPPER('élodie')`
  rend `ÉLODIE`, qui reste différent de `ELODIE`.
- Les employer dans une comparaison, `UPPER(nom) = UPPER('elodie')`, empêche la
  base d'utiliser l'index de la colonne : elle doit transformer chaque ligne
  avant de comparer.
- Un classement `_bin` place tous les majuscules avant toutes les minuscules, ce
  qui surprend dans une liste alphabétique.
- Changer de collation sur une colonne déjà remplie réécrit la colonne et son
  index : c'est une opération à planifier, pas un réglage anodin.

<a id="01-iii-l-utilisateur-applicatif"></a>

## III. L'utilisateur applicatif

### A. Pourquoi pas root

Le compte `root` administre le serveur : il crée les bases, gère les comptes,
arrête le service. Il n'a rien à faire dans le code d'une application.

- Un identifiant `root` dans un fichier de configuration finit dans un dépôt, une
  capture d'écran ou un ticket.
- Une faille applicative qui s'exécute avec les droits de `root` atteint toutes
  les bases du serveur, pas seulement la sienne.
- Un compte dédié peut être révoqué, renommé, limité, sans toucher à
  l'administration.

C'est le principe du moindre privilège : chaque compte reçoit ce dont il a
besoin, et rien de plus.

### B. Créer un compte et ses droits

    CREATE USER 'app_reservations'@'localhost' IDENTIFIED BY 'un mot de passe';
    GRANT SELECT, INSERT, UPDATE, DELETE
      ON reservations.* TO 'app_reservations'@'localhost';
    FLUSH PRIVILEGES;

Trois choses à lire dans ces trois lignes.

- `@'localhost'` limite l'origine de la connexion à la machine elle-même.
- `ON reservations.*` limite la portée au schéma de l'application, et à lui seul.
- La liste des droits ne contient ni `DROP`, ni `CREATE`, ni `GRANT` :
  l'application lit et écrit, elle ne modifie pas la structure.

Le mot de passe ne s'écrit jamais dans le code. Il vit dans un fichier local,
`.env`, qui n'est pas versionné, et une bibliothèque le charge au démarrage.

<a id="01-iv-les-types"></a>

## IV. Les types

### A. Les familles de types

Le type d'une colonne décide de ce qu'elle accepte, de la place qu'elle occupe,
et de ce que la base refusera.

| Famille | Types | À savoir |
| --- | --- | --- |
| Entiers | `TINYINT`, `INT`, `BIGINT` | `INT` s'arrête à 2,1 milliards |
| Chaînes | `VARCHAR(n)`, `TEXT` | `VARCHAR` est borné, `TEXT` ne l'est pas |
| Décimaux | `DECIMAL(p,s)`, `FLOAT` | `DECIMAL` est exact, `FLOAT` arrondit |
| Dates | `DATE`, `DATETIME`, `TIMESTAMP` | `TIMESTAMP` porte un fuseau, pas `DATETIME` |
| Booléens | `BOOLEAN` | c'est un `TINYINT(1)` |
| Documents | `JSON` | interrogeable, mais pas indexable comme une colonne |

Pour de l'argent, `DECIMAL` et jamais `FLOAT` : `0.1 + 0.2` ne vaut pas `0.3` en
virgule flottante, et un total de facture ne supporte pas l'approximation. Un
`DECIMAL(7,2)` porte des montants exacts jusqu'à 99 999,99.

Pour un texte long et libre, `TEXT`. Pour un texte court qu'on filtre, `VARCHAR`
borné, qui permet de poser un index. Un tri sur `TEXT` se paie cher, alors qu'un
`VARCHAR` borné se trie sur une valeur courte et indexable.

### B. Les options de colonne

Le type ne dit pas tout. Trois options changent l'usage d'une colonne.

- `NOT NULL` : la colonne doit recevoir une valeur, toujours.
- `DEFAULT` : une valeur de repli s'applique quand on n'en donne pas.
- `CHECK` : une condition que toute valeur doit satisfaire.

    CREATE TABLE salle (
      nom     VARCHAR(80) NOT NULL UNIQUE,
      etage   INT,
      places  INT NOT NULL DEFAULT 0,
      CONSTRAINT places_positives CHECK (places >= 0)
    );

Cet extrait ne montre que les colonnes de données : l'identifiant, sa clé primaire
et la version réelle de la table arrivent au chapitre 02, où `places` accepte
l'absence.

L'absence de `NOT NULL` suffit à rendre une colonne nullable : écrire `NULL` après
le type est redondant, puisque c'est le comportement par défaut.

`etage` accepte donc l'absence sans qu'on ait rien déclaré, et c'est ce qu'on veut
ici : tout le monde ne sait pas à quel étage se trouve une salle, et l'absence est
ici une information légitime.

### C. Ce que le type garantit

Un type garantit ce que **le moteur** en fait. La nuance compte.

- Sur un serveur MariaDB, écrire `'douze'` dans une colonne entière échoue, et le
  refus est net.
- Sur une base embarquée plus permissive, la même écriture peut passer sans un
  mot, et la valeur se retrouver convertie en `0`.
- Une contrainte `CHECK` est vérifiée à l'écriture, pas à la déclaration.
- Une longueur `VARCHAR(80)` se contrôle à l'insertion, et ne rallonge pas la
  colonne.

D'où une habitude : après avoir créé une table, écrire une ligne fausse et
regarder ce que la base répond. Le message d'erreur dit exactement ce qui est
protégé.

<a id="01-le-td-01"></a>

## Le TD 01

Ce TD ne demande pas encore de SQL utile : vous montez l'environnement, vous
entrez dans le serveur avec le compte applicatif, et vous situez la session
avant d'écrire la moindre requête.

Vous sortez ensuite la chaîne de connexion du code vers `.env`, vous construisez
un moteur avec `create_engine`, et vous prouvez qu'il atteint réellement la base.

[TD 01 - Connexion à la base](TD/TD-01-connexion-a-la-base.md)

<a id="01-correction-brancher-python-sur-la-base"></a>

## Correction - Brancher Python sur la base

Les quatre valeurs vivent dans `.env`. Le code ne les recopie pas : il assemble
l'adresse à partir de ce que l'environnement contient.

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
- Le code ne connaît ni l'hôte, ni le compte, ni le mot de passe : il les lit
  dans l'environnement.
- `.env` reste hors du dépôt, et `.env.example` publie les mêmes clés sans les
  valeurs.

<a id="01-correction-ce-que-sqlmodel-decide"></a>

## Correction - Ce que SQLModel décide

- `create_engine` ne se connecte pas : il ouvre au premier usage, puis garde la
  connexion.
- La preuve est donc une requête : `SELECT 1` rend `1`, un `print` ne prouve
  rien.
- `load_dotenv()` remplit l'environnement, et `os.environ` le relit.
- SQLModel ne lit pas `.env` : la séparation est volontaire, un serveur reçoit
  ses variables autrement.
- Une variable absente rend `KeyError` ; un mot de passe faux rend
  `1045 Access denied`.
- L'adresse affichée masque le mot de passe : un journal recopié est une fuite.

<a id="01-ce-qu-il-faut-retenir"></a>

## Ce qu'il faut retenir

- Une base vit dans un serveur : le client envoie des requêtes, il ne touche pas
  les fichiers.
- Une clé primaire identifie une ligne, une clé étrangère en désigne une autre.
- La clé étrangère se place du côté "plusieurs", et cette décision se lit dans
  la phrase métier.
- Les trois premières formes normales répondent à une seule question : combien
  d'endroits faudra-t-il corriger quand la valeur changera ?
- `utf8mb4` se choisit à la création de la base, avec une collation `_ci` : c'est
  elle qui décide ce qu'une recherche trouve et dans quel ordre les noms sortent.
  Le reste se paie en caractères perdus ou en tris surprenants.
- L'application se connecte avec un compte à elle, limité à sa base et à quatre
  droits.
- Un type garantit ce que le moteur en fait. Le vérifier une fois vaut mieux que
  le supposer.

---

[Sommaire](Readme.md) · [Chapitre suivant →](02-ecrire-le-schema-et-les-donnees.md)
