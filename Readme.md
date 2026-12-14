# SQL et SQLModel

Un programme Python qui garde ses données dans des dictionnaires les perd au
premier redémarrage. Ce cours apprend à les ranger dans une base, à écrire le
schéma qui les tient, et à interroger cette base depuis Python avec SQLModel.

Deux journées, neuf chapitres au support de présentation, sept TD et un TP. Aucune
installation de serveur de base de données n'est nécessaire : le cours travaille
sur SQLite, une base qui tient dans un fichier.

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
- distinguer une absence, un conflit et une erreur de validation, et choisir le
  code de statut qui va avec ;
- compter les requêtes qu'une lecture déclenche, et reconnaître un N+1.

## Prérequis

- **Python impératif** : variables, types, fonctions, boucles, listes et
  dictionnaires. Le cours écrit des classes et des annotations de type, sans les
  enseigner.
- **Python orienté objet** : classes, héritage, attributs. SQLModel repose
  entièrement dessus.
- **Bases de données** : avoir vu ce qu'est une table, une ligne, une colonne, et
  savoir lire un `SELECT` simple. Les requêtes du cours sont données quand elles
  servent ; aucune n'est à inventer.

Aucune connaissance d'un cadriciel web n'est nécessaire. Le chapitre 03 montre en
huit lignes comment la session s'ouvre dans une requête, et c'est tout ce qu'il
en dit.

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

Chaque chapitre se termine par un TD, qui porte sur la discothèque du cours et
s'écrit autant en SQL qu'en SQLModel.

## Le contenu du cours

- [01 - La base et ses réglages](01-la-base-et-ses-reglages.md)
- [TD 01 - Connexion à la base](01-td-01-connexion-a-la-base.md)
- [TD 02 - Créer deux tables et les remplir](02-td-02-creer-deux-tables-et-les-remplir.md)
- [TD 03 - Lire : les premières requêtes](03-td-03-lire-les-premieres-requetes.md)
- [TD 04 - Les jointures](04-td-04-les-jointures.md)
- [TD 05 - Modifier et supprimer](05-td-05-modifier-et-supprimer.md)
- [TD 06 - Créer et interroger une relation N..N](06-td-06-les-relations-n-n.md)
- [TD 07 - Les transactions](07-td-07-les-transactions.md)
- [A - Glossaire et ressources](A-Glossaire-et-ressources.md)

## La pile employée

Python 3.13, SQLModel 0.0.50, SQLAlchemy 2.1, Pydantic 2.

```bash
pip install "sqlmodel==0.0.50"
```

Les sorties citées dans les chapitres ont été obtenues sur ces versions : un
message d'erreur recopié d'une autre installation peut différer sans que le code
soit faux.
