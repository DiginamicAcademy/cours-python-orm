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
- Aucune connaissance d'un cadriciel web n'est nécessaire. Le chapitre 03 montre en huit lignes comment une session s'ouvre dans une requête, et n'en dit pas plus.

## Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À l'issue du module, l'apprenant est capable de :

1. décrire une base par ses tables, ses colonnes, ses clés et ses contraintes, et justifier chaque décision ;
2. décider où placer une clé étrangère, et ce qui arrive quand on supprime le parent ;
3. écrire un modèle SQLModel qui donne une table, et le distinguer d'un modèle de données qui valide une entrée ;
4. créer les tables dans une base de développement, et vérifier le schéma réellement obtenu ;
5. écrire les quatre opérations d'un CRUD avec une session, en sachant ce que chaque geste envoie à la base ;
6. filtrer, trier et paginer une collection sans deviner combien de lignes existent ;
7. distinguer une absence, un conflit et une erreur de validation, et choisir le code de statut qui va avec ;
8. compter les requêtes qu'une lecture déclenche, et reconnaître un N+1.

### Contribution au bloc

Le module ne vise aucun bloc optionnel. Il travaille les compétences suivantes de deux blocs du titre.

| Bloc | Compétence travaillée | Ce que le module en fait |
| --- | --- | --- |
| RNCP37873BC01 (Développer une application sécurisée) | Installer et configurer son environnement de travail | Le TD 01 fait démarrer l'environnement, entrer dans le serveur avec le compte applicatif et prouver que le moteur atteint la base. |
| RNCP37873BC02 (Concevoir et développer une application sécurisée organisée en couches) | Concevoir et mettre en place une base de données relationnelle | Les chapitres 01 et 02, puis les TD 02, 05 et 06, font concevoir, créer, modifier et relier des tables. |
| RNCP37873BC02 (Concevoir et développer une application sécurisée organisée en couches) | Développer des composants d'accès aux données SQL | Les chapitres 02 et 03, puis les TD 02 à 07, font écrire et interroger les données, en SQL et avec SQLModel. |

## Programme minuté

La formation se déroule sur deux journées de 7 heures, de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30. Les chapitres 01 à 03, dont le chapitre 01 en deux parties, disposent d'un support écrit ; les chapitres 04 à 09 sont présentés dans le support de présentation.

### Journée 1, la base, puis l'écriture

| Horaire | Phase | Durée |
| --- | --- | ---: |
| 9h00 - 9h15 | Accueil, objectifs et mise en route de l'environnement | 15 min |
| 9h15 - 10h00 | Chapitre 01, La base et ses réglages | 45 min |
| 10h00 - 10h15 | Pause | 15 min |
| 10h15 - 11h00 | Chapitre 01, Modéliser une base | 45 min |
| 11h00 - 12h00 | TD 01, Connexion à la base | 60 min |
| 12h00 - 12h30 | Synthèse de la matinée | 30 min |
| 12h30 - 13h30 | Pause déjeuner | 60 min |
| 13h30 - 14h15 | Chapitre 02, SQLModel : tables et relations | 45 min |
| 14h15 - 15h00 | TD 02, Créer deux tables et les remplir | 45 min |
| 15h00 - 15h15 | Pause | 15 min |
| 15h15 - 16h00 | Chapitre 03, Persister et interroger | 45 min |
| 16h00 - 17h00 | TD 03, Lire, les premières requêtes | 60 min |

### Journée 2, croiser, compter, écrire, transiger

| Horaire | Phase | Durée |
| --- | --- | ---: |
| 9h00 - 9h15 | Rappel de la journée 1 et objectifs de la journée | 15 min |
| 9h15 - 10h15 | Chapitre 04 et TD 04, Les jointures | 60 min |
| 10h15 - 10h30 | Pause | 15 min |
| 10h30 - 11h15 | Chapitre 05, Lire : compter, agréger et grouper | 45 min |
| 11h15 - 12h00 | Chapitre 06 et TD 05, Modifier et supprimer | 45 min |
| 12h00 - 12h30 | Atelier de consolidation et préparation du TP-01 | 30 min |
| 12h30 - 13h30 | Pause déjeuner | 60 min |
| 13h30 - 14h15 | Chapitre 07, Les relations N..N | 45 min |
| 14h15 - 15h00 | TD 06, Créer et interroger une relation N..N | 45 min |
| 15h00 - 15h15 | Pause | 15 min |
| 15h15 - 16h00 | Chapitre 08, Transactions | 45 min |
| 16h00 - 16h45 | TD 07, Les transactions | 45 min |
| 16h45 - 17h00 | Chapitre 09, Indexes, et synthèse du module | 15 min |

## Méthodes pédagogiques

- La formation alterne des présentations courtes, des démonstrations en direct et des ateliers en autonomie.
- Chaque notion est mise en pratique dans le TD qui suit le chapitre correspondant.
- Les TD se déroulent en autonomie, puis sont repris en correction collective. Chaque TD se termine par une auto-évaluation.
- Le TP-01 rassemble les acquis des sept TD dans un socle persistant.
- La formation est animée par un formateur ou une formatrice. En modalité mixte, il ou elle intervient sur place ou à distance selon l'organisation retenue.

## Moyens

- La formation peut se dérouler en présentiel, à distance ou en mode mixte, avec les moyens correspondants.
- Postes de travail équipés de Python 3.13, SQLModel 0.0.50, SQLAlchemy 2.1 et Pydantic 2.
- Environnement Docker fourni : MariaDB pour la base et phpMyAdmin pour la consulter. Les bases de développement peuvent aussi être créées avec SQLite, qui ne demande aucun serveur.
- Supports de cours fournis : chapitres, TD, glossaire et support de présentation, également publiés en PDF.
- Connexion réseau pour la modalité à distance, et salle équipée pour la modalité présentielle.
- Accompagnement par un formateur ou une formatrice pendant toute la durée du module.

## Modalités d'évaluation

Ce module ne comporte pas d'évaluation notée. Les exercices des chapitres et les TD se terminent par une auto-évaluation, sous forme de cases à cocher, qui permet de vérifier la maîtrise des gestes décrits. Le TP-01 constitue le bilan pratique du module : il rassemble le schéma, l'amorçage des données et les sept gestes du cours dans un socle persistant. Les épreuves de certification du titre sont organisées séparément du module.

## Accessibilité

La formation peut se dérouler en présentiel, à distance ou en mode mixte, ce qui permet d'adapter les conditions de suivi. Les supports sont fournis en Markdown, un format texte lisible par les lecteurs d'écran, et en PDF. Les besoins d'adaptation sont examinés avec l'organisme de formation.

## Ressources

### Chapitres

- **Chapitre 01, La base et ses réglages.** Le chapitre distingue une base d'un serveur, fixe le vocabulaire de la table, de la ligne, de la colonne, de la clé primaire, de la clé étrangère et de la cardinalité, puis rappelle les formes normales. Il traite ensuite le jeu de caractères, la collation, le compte applicatif et les types de colonnes, c'est-à-dire les décisions à prendre avant la première table. Il contribue à l'objectif 1 en donnant les critères pour décrire une base et justifier ses choix, et prépare l'objectif 4 en montrant ce qu'une base de développement doit régler.
- **Chapitre 01, Modéliser une base.** Le chapitre construit un schéma à partir des questions de l'application : types, clé primaire, clé étrangère, cardinalités, table d'association, nullabilité et contraintes. Il confronte le schéma au contrat que l'application expose, pour distinguer ce que la base garantit de ce que le code doit vérifier. Il contribue aux objectifs 1, 2 et 3.
- **Chapitre 02, SQLModel : tables et relations.** Le chapitre fait passer le schéma dans le code : modèle de table et modèle de données, moteur, session, création des tables, relations un-à-plusieurs et plusieurs-à-plusieurs, cycle de vie de la session avec add, flush, commit et rollback. Il montre ce que la classe déclare, ce que la base applique et ce qui se passe entre les deux. Il contribue aux objectifs 2, 3, 4 et 5.
- **Chapitre 03, Persister et interroger.** Le chapitre branche les opérations sur une base : insérer, lire, modifier, supprimer, filtrer, trier et paginer, puis traiter l'absence, le doublon et l'erreur de validation. Il montre ce que where() envoie réellement à la base, le chargement différé et le N+1. Il contribue aux objectifs 5, 6, 7 et 8.
- **Chapitre 04, Lire : joindre.** Le chapitre croise deux tables : jointure interne, jointure externe, filtrage sur une colonne de l'autre table et piège de NULL. Il contribue à l'objectif 1, en faisant lire un schéma par ses relations, et à l'objectif 6, en apprenant à interroger plusieurs tables ensemble.
- **Chapitre 05, Lire : compter, agréger et grouper.** Le chapitre compte, agrège et groupe avec COUNT, SUM, AVG, MIN et MAX, GROUP BY et HAVING, et rappelle l'ordre des étapes d'une requête. Il prolonge l'objectif 6 en montrant comment obtenir un résultat calculé sur une collection.
- **Chapitre 06, Update and delete.** Le chapitre met à jour et supprime des lignes, et montre ce que la clé étrangère décide quand on supprime un parent. Il contribue aux objectifs 2, 5 et 7.
- **Chapitre 07, Les relations N..N.** Le chapitre relie deux tables en plusieurs-à-plusieurs par une table d'association, avec sa clé primaire composée et ses deux clés étrangères, et traite le cas du un-à-un. Il contribue aux objectifs 1, 2 et 3.
- **Chapitre 08, Transactions.** Le chapitre ouvre les transactions : un ensemble d'écritures qui réussissent ou échouent ensemble, avec commit et rollback, et les propriétés ACID. Il contribue aux objectifs 5 et 7.
- **Chapitre 09, Indexes.** Le chapitre explique ce que la base fait pour aller vite : index, recherche dichotomique, coût d'une requête et complexité d'une jointure avec ou sans index. Il contribue à l'objectif 8, en donnant les moyens de relier une lecture lente à son coût réel.

### Travaux dirigés

- **TD 01, Connexion à la base.** Le TD fait démarrer l'environnement MariaDB et phpMyAdmin, entrer dans le serveur avec le compte applicatif, situer la session, placer la chaîne de connexion dans un fichier ignoré par git et prouver que le moteur atteint la base. Il prépare les objectifs 4 et 5.
- **TD 02, Créer deux tables et les remplir.** Le TD décrit deux tables liées, les crée et les remplit d'abord en SQL, puis refait le même travail en SQLModel avec table=True, Field et foreign_key, avant de comparer les deux schémas. Il contribue aux objectifs 2, 3, 4 et 5.
- **TD 03, Lire, les premières requêtes.** Le TD reprend les tables du TD 02 et leur pose des questions de lecture : choix des colonnes, filtrage sur une comparaison, combinaison avec AND et filtrage avec IN, puis la même lecture en SQLModel avec select et where. Il contribue aux objectifs 5 et 6.
- **TD 04, Les jointures.** Le TD écrit une jointure interne, filtre sur une colonne de l'autre table, écrit une jointure externe et compte par album, y compris pour un album sans piste. Il contribue aux objectifs 1 et 6.
- **TD 05, Modifier et supprimer.** Le TD modifie une ligne par sa clé primaire, mesure la portée d'un UPDATE sans WHERE, supprime une ligne, rencontre le refus d'une clé étrangère, passe en ON DELETE CASCADE, puis refait le travail en SQLModel, par l'objet et en masse. Il contribue aux objectifs 2, 5 et 7.
- **TD 06, Créer et interroger une relation N..N.** Le TD crée une table de liaison avec sa clé primaire composée et ses deux clés étrangères, la remplit sans doublon, lit dans les deux sens et refait le travail en SQLModel avec un modèle de liaison. Il contribue aux objectifs 1, 2, 3 et 5.
- **TD 07, Les transactions.** Le TD ajoute un album et ses pistes en trois temps, validé, annulé, puis interrompu sans transaction, et retrouve le même comportement en SQLModel, où la session est la transaction. Il contribue aux objectifs 5 et 7.

### Travail pratique

- **TP-01, Socle persistant du domaine.** Le TP rassemble les acquis des sept TD dans un socle persistant : schéma complet des salles et des réservations avec ses contraintes, amorçage des données, script qui exécute les sept gestes du cours et vérification finale. Il mobilise les objectifs 1 à 8.

### Annexe

- **A, Glossaire et ressources.** L'annexe définit les termes du cours dans le sens qu'il leur donne, avec le chapitre qui les travaille, et renvoie aux documentations officielles de SQLModel, SQLAlchemy, SQLite, Pydantic et FastAPI. Elle soutient tous les objectifs en fixant le vocabulaire employé.

## Mise à jour

- Dernière mise à jour du syllabus : 14 décembre 2026.
- Version du cours : v0.1.0.
- Référentiel RNCP consulté le 14 décembre 2026 : https://www.francecompetences.fr/recherche/rncp/37873/
