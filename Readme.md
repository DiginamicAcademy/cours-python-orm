# SQL et SQLModel

Un programme Python qui garde ses données dans des dictionnaires les perd au
premier redémarrage. Ce cours apprend à les ranger dans une base, à écrire le
schéma qui les tient, et à interroger cette base depuis Python avec SQLModel.

Deux journées, neuf chapitres au support de présentation, sept TD et un TP. Aucune
installation de serveur de base de données n'est nécessaire : la MariaDB du cours
est fournie, elle se lance en une commande depuis le dossier `environnement/`.

## Ce que vous saurez faire à la fin

- décrire une base par ses tables, ses colonnes, ses clés et ses contraintes, et
  justifier chaque décision ;
- décider où placer une clé étrangère, et ce qui arrive quand on supprime le
  parent ;
- écrire un modèle SQLModel qui donne une table, et le distinguer d'un modèle de
  données qui valide une entrée ;
- créer les tables dans une base de développement, et vérifier le schéma
  réellement obtenu ;
- écrire les quatre opérations d'un CRUD avec une session, en sachant ce que
  chaque geste envoie à la base ;
- filtrer, trier et paginer une collection sans deviner combien de lignes
  existent ;
- compter, grouper et filtrer des groupes de lignes, sans confondre `WHERE` et
  `HAVING` ;
- joindre deux tables, y compris dans le cas où une ligne n'a pas de
  correspondance ;
- distinguer une absence, un doublon et un refus de contrainte, et dire lequel des
  trois la base a renvoyé ;
- écrire une transaction, et dire ce qu'elle protège et ce qu'elle ne protège pas ;
- expliquer à quoi tient la vitesse d'une requête : index, parcours de table et
  ordre de grandeur.

## Prérequis

- **Python impératif** : variables, types, fonctions, boucles, listes et
  dictionnaires. Le cours écrit des classes et des annotations de type, sans les
  enseigner.
- **Python orienté objet** : classes, héritage, attributs. SQLModel repose
  entièrement dessus.
- **Bases de données** : avoir vu ce qu'est une table, une ligne, une colonne, et
  savoir lire un `SELECT` simple. Les requêtes du cours sont données quand elles
  servent ; aucune n'est à inventer.

Aucune connaissance d'un cadriciel web n'est nécessaire. Le chapitre 03 montre la
session qui s'ouvre et se referme autour d'une lecture, en trois lignes, et c'est
tout ce qu'il en dit.

## Les deux journées

**Journée 1 : la base, puis l'écriture.** Le chapitre 01 règle la base elle-même
(charset, collation, types, utilisateur applicatif). Le chapitre 02 crée les
tables, insère, et modifie un schéma qui existe déjà. Le chapitre 03 lit : forme
d'une requête, colonnes choisies, filtres, tri et pagination.

**Journée 2 : croiser, compter, écrire, transiger.** Le chapitre 04 joint deux
tables et montre le piège de `NULL`. Le chapitre 05 compte, groupe et filtre les
groupes. Le chapitre 06 met à jour et supprime, avec ce que la clé étrangère
décide. Le chapitre 07 relie deux tables en N..N, avec son aparté sur le One to
One. Le chapitre 08 ouvre les transactions, le chapitre 09 explique ce que la
base fait pour aller vite : index et complexité.

Sept TD accompagnent le cours, sur la discothèque, quand le cours travaille sur les
salles et les réservations. Ils s'écrivent autant en SQL qu'en SQLModel, et se
rangent dans le dossier `TD/`.

## Le contenu du cours

Les neuf chapitres :

- [01 - La base et ses réglages](01-la-base-et-ses-reglages.md)
- [02 - Écrire : le schéma et les données](02-ecrire-le-schema-et-les-donnees.md)
- [03 - Lire : filtrer](03-lire-filtrer.md)
- [04 - Lire : joindre](04-lire-joindre.md)
- [05 - Lire : compter, agréger et grouper](05-lire-compter-agreger-et-grouper.md)
- [06 - Update and delete](06-update-and-delete.md)
- [07 - Les relations N..N](07-les-relations-n-n.md)
- [08 - Transactions](08-transactions.md)
- [09 - Indexes](09-indexes.md)

Les sept TD :

- [TD 01 - Connexion à la base](TD/TD-01-connexion-a-la-base.md)
- [TD 02 - Créer deux tables et les remplir](TD/TD-02-creer-deux-tables-et-les-remplir.md)
- [TD 03 - Lire, les premières requêtes](TD/TD-03-lire-les-premieres-requetes.md)
- [TD 04 - Les jointures](TD/TD-04-les-jointures.md)
- [TD 05 - Modifier et supprimer](TD/TD-05-modifier-et-supprimer.md)
- [TD 06 - Créer et interroger une relation N..N](TD/TD-06-les-relations-n-n.md)
- [TD 07 - Les transactions](TD/TD-07-les-transactions.md)

Et les annexes :

- [A - Glossaire et ressources](A-Glossaire-et-ressources.md)

## La pile employée

Python 3.13, SQLModel 0.0.50, SQLAlchemy 2.1, Pydantic 2.

```bash
pip install "sqlmodel==0.0.50"
```

Les sorties citées dans les chapitres ont été obtenues sur ces versions : un
message d'erreur recopié d'une autre installation peut différer sans que le code
soit faux.
