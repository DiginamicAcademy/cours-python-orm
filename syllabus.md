# Syllabus du module SQL et SQLModel

## Fiche signalétique

| Élément | Valeur |
| --- | --- |
| Intitulé | SQL et SQLModel |
| Titre visé | TP - Concepteur développeur d'applications (RNCP37873), niveau 6 |
| Certificateur | Ministère du Travail et des Solidarités |
| Bloc optionnel visé | Aucun bloc optionnel n'est déclaré |
| Durée | 2 jours, soit 14 heures |
| Modalité | Mixte : présentiel, distanciel ou combinaison des deux |
| Encadrement | Formateur ou formatrice |

## Public visé

La formation s'adresse aux personnes inscrites à la préparation du titre professionnel TP - Concepteur développeur d'applications (RNCP37873, niveau 6), délivré par le Ministère du Travail et des Solidarités. Aucun bloc optionnel n'est déclaré : le module s'inscrit dans le parcours du titre, sans viser de bloc optionnel particulier.

## Prérequis

- **Python impératif** : variables, types, fonctions, boucles, listes et dictionnaires. Le cours écrit des classes et des annotations de type, sans les enseigner.
- **Python orienté objet** : classes, héritage, attributs. SQLModel repose entièrement sur ces notions.
- **Bases de données** : avoir vu ce qu'est une table, une ligne et une colonne, et savoir lire un `SELECT` simple. Les requêtes du cours sont données quand elles servent ; aucune n'est à inventer.
- Aucune connaissance d'un cadriciel web n'est nécessaire. Le chapitre 03 montre la session qui s'ouvre et se referme autour d'une lecture, en trois lignes, et n'en dit pas plus.

## Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À l'issue du module, l'apprenant est capable de :

1. décrire une base par ses tables, ses colonnes, ses clés et ses contraintes, et justifier chaque décision ;
2. décider où placer une clé étrangère, et ce qui arrive quand on supprime le parent ;
3. écrire un modèle SQLModel qui donne une table, et le distinguer d'un modèle de données qui valide une entrée ;
4. créer les tables dans une base de développement, et vérifier le schéma réellement obtenu ;
5. écrire les quatre opérations d'un CRUD avec une session, en sachant ce que chaque geste envoie à la base ;
6. filtrer, trier et paginer une collection sans deviner combien de lignes existent ;
7. compter, grouper et filtrer des groupes de lignes, sans confondre `WHERE` et `HAVING` ;
8. joindre deux tables, y compris dans le cas où une ligne n'a pas de correspondance ;
9. distinguer une absence, un doublon et un refus de contrainte, et dire lequel des trois la base a renvoyé ;
10. écrire une transaction, et dire ce qu'elle protège et ce qu'elle ne protège pas ;
11. expliquer à quoi tient la vitesse d'une requête : index, parcours de table et ordre de grandeur.

### Contribution au bloc

Le module ne vise aucun bloc optionnel. Il travaille les compétences suivantes de deux blocs du titre.

| Bloc | Compétence travaillée | Ce que le module en fait |
| --- | --- | --- |
| RNCP37873BC01 (Développer une application sécurisée) | Installer et configurer son environnement de travail en fonction du projet | Le TD 01 fait démarrer l'environnement MariaDB et phpMyAdmin, installer les paquets Python, entrer dans le serveur avec le compte applicatif et prouver que le moteur atteint la base. |
| RNCP37873BC02 (Concevoir et développer une application sécurisée organisée en couches) | Concevoir et mettre en place une base de données relationnelle | Les chapitres 01, 02 et 07, puis les TD 02 et 06, font concevoir, créer, modifier et relier des tables. |
| RNCP37873BC02 (Concevoir et développer une application sécurisée organisée en couches) | Développer des composants d'accès aux données SQL | Les chapitres 02 à 09, puis les TD 02 à 07, font écrire et interroger les données, en SQL et avec SQLModel. |

## Programme minuté

La formation se déroule sur deux journées de 7 heures, de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30. Elle suit les neuf chapitres du support écrit, les sept TD qui les accompagnent et le TP-01 qui clôt le module.

### Journée 1, la base, puis l'écriture

| Horaire | Phase | Durée |
| --- | --- | ---: |
| 9h00 - 9h15 | Accueil, objectifs et mise en route de l'environnement | 15 min |
| 9h15 - 10h15 | Chapitre 01, La base et ses réglages | 60 min |
| 10h15 - 10h30 | Pause | 15 min |
| 10h30 - 11h30 | TD 01, Connexion à la base | 60 min |
| 11h30 - 12h30 | Chapitre 02, Écrire : le schéma et les données | 60 min |
| 12h30 - 13h30 | Pause déjeuner | 60 min |
| 13h30 - 14h15 | TD 02, Créer deux tables et les remplir | 45 min |
| 14h15 - 15h00 | Chapitre 03, Lire : filtrer | 45 min |
| 15h00 - 15h15 | Pause | 15 min |
| 15h15 - 16h15 | TD 03, Lire, les premières requêtes | 60 min |
| 16h15 - 17h00 | Synthèse de la journée et mise en perspective | 45 min |

### Journée 2, croiser, compter, écrire, transiger

| Horaire | Phase | Durée |
| --- | --- | ---: |
| 9h00 - 9h10 | Rappel de la journée 1 et objectifs de la journée | 10 min |
| 9h10 - 9h40 | Chapitre 04, Lire : joindre | 30 min |
| 9h40 - 10h10 | Chapitre 05, Lire : compter, agréger et grouper | 30 min |
| 10h10 - 10h25 | Pause | 15 min |
| 10h25 - 11h10 | TD 04, Les jointures | 45 min |
| 11h10 - 11h40 | Chapitre 06, Update and delete | 30 min |
| 11h40 - 12h30 | TD 05, Modifier et supprimer | 50 min |
| 12h30 - 13h30 | Pause déjeuner | 60 min |
| 13h30 - 14h05 | Chapitre 07, Les relations N..N | 35 min |
| 14h05 - 14h50 | TD 06, Créer et interroger une relation N..N | 45 min |
| 14h50 - 15h05 | Pause | 15 min |
| 15h05 - 15h35 | Chapitre 08, Transactions | 30 min |
| 15h35 - 16h15 | TD 07, Les transactions | 40 min |
| 16h15 - 16h45 | Chapitre 09, Indexes | 30 min |
| 16h45 - 17h00 | Synthèse du module et présentation du TP-01 | 15 min |

## Méthodes pédagogiques

- La formation alterne des présentations courtes, des démonstrations en direct et des ateliers en autonomie.
- Les notions des chapitres 01 à 08 sont mises en pratique dans les TD qui les suivent.
- Les TD se déroulent en autonomie, puis sont repris en correction collective. Chaque TD se termine par une auto-évaluation.
- Le cours part du SQL ; les corrections des chapitres et des TD introduisent ensuite une notion SQLModel : connexion, modèles, session, `select` et `where`, jointure et comptage, écritures, relation N..N, transaction.
- Le TP-01 rassemble les acquis des sept TD dans un socle persistant.
- La formation est animée par un formateur ou une formatrice. En modalité mixte, il ou elle intervient sur place ou à distance selon l'organisation retenue.

## Moyens

- La formation peut se dérouler en présentiel, à distance ou en mode mixte, avec les moyens correspondants.
- Postes de travail équipés de Python 3.13, SQLModel 0.0.50, SQLAlchemy 2.1 et Pydantic 2.
- Environnement Docker fourni : MariaDB pour la base et phpMyAdmin pour la consulter.
- Supports de cours fournis : le support écrit (Readme, neuf chapitres et glossaire) et le support de présentation ; les sept TD sont fournis en Markdown.
- Connexion réseau pour la modalité à distance, et salle équipée pour la modalité présentielle.
- Accompagnement par un formateur ou une formatrice pendant toute la durée du module.

## Modalités d'évaluation

Ce module ne comporte pas d'évaluation notée. Chaque TD se termine par une auto-évaluation, sous forme de cases à cocher, qui permet de vérifier la maîtrise des gestes décrits. Le TP-01 constitue le bilan pratique du module : il rassemble le schéma, l'amorçage des données et les sept gestes du cours dans un socle persistant, vérifié par `verifie.py`. Les épreuves de certification du titre sont organisées séparément du module.

## Accessibilité

La formation peut se dérouler en présentiel, à distance ou en mode mixte, ce qui permet d'adapter les conditions de suivi. Le support écrit et les sept TD sont fournis en Markdown, un format texte lisible par les lecteurs d'écran ; le support de présentation est commenté à l'oral. Les besoins d'adaptation sont examinés avec l'organisme de formation.

## Ressources

### Chapitres

- **Chapitre 01, La base et ses réglages.** Il distingue une base d'un serveur, fixe le vocabulaire de la table, de la ligne, de la colonne, des clés et des cardinalités, puis rappelle les formes normales. Il traite ensuite le jeu de caractères, la collation, le compte applicatif et les types de colonnes, c'est-à-dire les décisions à prendre avant la première table. Il contribue aux objectifs 1, 2 et 9 : il donne les critères pour décrire une base, placer une clé étrangère et justifier chaque choix, et montre comment la base refuse une valeur qui viole une contrainte. Il prépare l'objectif 4 en montrant ce qu'une base de développement doit régler.
- **Chapitre 02, Écrire : le schéma et les données.** Il fait écrire un `CREATE TABLE` avec sa clé primaire, ses colonnes typées, sa clé étrangère et ses contraintes nommées, puis insérer des lignes avec ou sans identifiant automatique et modifier un schéma existant. Ses corrections font passer les mêmes tables en SQLModel, avec `table=True`, `Field` et `foreign_key`. Il contribue aux objectifs 1, 2, 4 et 9, et sert les objectifs 3 et 5 par la traduction des tables et le remplissage par une session.
- **Chapitre 03, Lire : filtrer.** Il déroule les clauses d'un `SELECT`, le choix des colonnes, les filtres, les opérateurs, `IN` et `BETWEEN`, le traitement de `NULL`, le tri et la pagination. Sa correction traduit chaque lecture en `select` et `where`. Il contribue aux objectifs 5 et 6.
- **Chapitre 04, Lire : joindre.** Il nomme les types de jointure, écrit la jointure interne sous ses deux formes, lit les jointures externes et distingue les `NULL` venus des données de ceux que la jointure fabrique. Il contribue à l'objectif 8 et rappelle, pour l'objectif 1, qu'un schéma se lit par ses relations.
- **Chapitre 05, Lire : compter, agréger et grouper.** Il traite `COUNT`, `SUM`, `AVG`, `MIN` et `MAX`, le `GROUP BY`, le `HAVING` et l'ordre réel d'exécution d'un `SELECT`. Sa correction, qui joint et compte en SQLModel, prolonge l'objectif 8. Il contribue à l'objectif 7.
- **Chapitre 06, Update and delete.** Il met à jour et supprime des lignes, mesure la portée d'un ordre sans `WHERE`, lit le nombre de lignes touchées et montre ce que la clé étrangère décide quand on supprime un parent, du refus 1451 au `CASCADE`. Il contribue aux objectifs 2, 5 et 9.
- **Chapitre 07, Les relations N..N.** Il explique pourquoi une clé étrangère ne peut pas écrire un plusieurs-à-plusieurs, crée la table de liaison avec sa clé primaire composée, la remplit et la lit dans les deux sens, puis traite le un-à-un. Sa correction en fait un modèle SQLModel. Il contribue aux objectifs 1, 2 et 8, et sert l'objectif 3.
- **Chapitre 08, Transactions.** Il ouvre une transaction, la valide ou l'annule, explique l'autocommit et les quatre garanties ACID. Sa correction montre que la session SQLModel est la transaction. Il contribue à l'objectif 10 et complète l'objectif 5.
- **Chapitre 09, Indexes.** Il décrit ce que contient un index, la recherche dichotomique, la complexité d'une lecture et le coût d'une jointure avec ou sans index. Il contribue à l'objectif 11.

### Travaux dirigés

- **TD 01, Connexion à la base.** Il fait démarrer l'environnement MariaDB et phpMyAdmin, entrer dans le serveur avec le compte applicatif, placer la chaîne de connexion dans un fichier ignoré par git et prouver que le moteur atteint la base. Il prépare les objectifs 4 et 5 et travaille l'installation et la configuration de l'environnement de travail.
- **TD 02, Créer deux tables et les remplir.** Il décrit deux tables liées, les crée et les remplit en SQL, puis refait le même travail en SQLModel avec `table=True`, `Field` et `foreign_key`, avant de comparer les deux schémas. Il contribue aux objectifs 2, 3, 4, 5 et 9.
- **TD 03, Lire, les premières requêtes.** Il pose des questions de lecture aux tables du TD 02 : choix des colonnes, filtrage sur une comparaison, combinaison avec `AND`, filtrage avec `IN`, puis la même lecture en SQLModel avec `select` et `where`. Il contribue aux objectifs 5 et 6.
- **TD 04, Les jointures.** Il écrit une jointure interne, filtre sur une colonne de l'autre table, écrit une jointure externe et compte les pistes par album, y compris pour un album sans piste. Il contribue aux objectifs 7 et 8.
- **TD 05, Modifier et supprimer.** Il modifie une ligne par sa clé primaire, mesure la portée d'un `UPDATE` sans `WHERE`, supprime une ligne, rencontre le refus d'une clé étrangère, passe en `ON DELETE CASCADE`, puis refait le travail en SQLModel, par l'objet et en masse. Il contribue aux objectifs 2, 5 et 9.
- **TD 06, Créer et interroger une relation N..N.** Il crée une table de liaison avec sa clé primaire composée et ses deux clés étrangères, la remplit sans doublon, la lit dans les deux sens et refait le travail en SQLModel avec un modèle de liaison. Il contribue aux objectifs 1, 2, 3 et 8.
- **TD 07, Les transactions.** Il ajoute un album et ses pistes en trois temps, validé, annulé, puis interrompu sans transaction, et retrouve le même comportement en SQLModel, où la session est la transaction. Il contribue aux objectifs 5 et 10.

### Travail pratique

- **TP-01, Socle persistant du domaine.** Il rassemble les acquis des sept TD dans un socle persistant : schéma complet des salles et des réservations avec ses contraintes, amorçage des données, script qui exécute les sept gestes du cours et vérification finale avec `verifie.py`. Il mobilise les objectifs 1 à 11.

### Annexe

- **Annexe A, Glossaire et ressources.** Elle définit les termes du cours dans le sens qu'il leur donne, avec le chapitre qui les travaille, et renvoie aux documentations officielles de SQLModel, SQLAlchemy, MariaDB, Pydantic et FastAPI. Elle soutient tous les objectifs en fixant le vocabulaire employé.

### Support de présentation

- **Support de présentation.** Il reprend les neuf chapitres du cours et les sept TD, avec les schémas, les exemples de code et les passerelles vers les ateliers. Il soutient l'ensemble des objectifs en donnant une vue synthétique de chaque notion avant sa mise en pratique.

## Mise à jour

- Dernière mise à jour du syllabus : 14 décembre 2026.
- Version du cours : v0.2.1.
- Référentiel RNCP consulté le 14 décembre 2026 : https://www.francecompetences.fr/recherche/rncp/37873/
