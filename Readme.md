# Python et les bases de données

Un programme Python qui garde ses données dans des dictionnaires les perd au
premier redémarrage. Ce cours apprend à les ranger dans une base, à écrire le
schéma qui les tient, et à interroger cette base depuis Python avec SQLModel.

Deux journées, trois chapitres, un exercice par chapitre avec son corrigé. Aucune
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

**Journée 1 : le modèle et sa traduction.** Le chapitre 01 décide le schéma :
tables, clés, cardinalités, contraintes, nullabilité, et ce que l'application
devra savoir répondre. Le chapitre 02 fait passer ce schéma dans du code, avec
SQLModel : modèles de table, moteur, session, relations, cycle de vie d'une
session.

**Journée 2 : l'usage.** Le chapitre 03 branche les opérations sur la base :
créer, lire, modifier, supprimer, filtrer, trier, paginer, et traiter les trois
cas qui séparent une démonstration d'une application : la ligne absente, la ligne
en double, la collection vide.

## Le contenu du cours

- [01 - Modéliser une base](01-modeliser-une-base.md)
- [02 - SQLModel : tables et relations](02-sqlmodel-tables-et-relations.md)
- [03 - Persister et interroger](03-persister-et-interroger.md)
- [A - Glossaire et ressources](A-Glossaire-et-ressources.md)

## La pile employée

Python 3.13, SQLModel 0.0.50, SQLAlchemy 2.1, Pydantic 2.

```bash
pip install "sqlmodel==0.0.50"
```

Les sorties citées dans les chapitres ont été obtenues sur ces versions : un
message d'erreur recopié d'une autre installation peut différer sans que le code
soit faux.
