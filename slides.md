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
header: "Python et les bases de données"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"
---

<!-- _class: lead -->
<!-- _header: "" -->
<!-- _paginate: false -->

# Python et les bases de données

## Modéliser, écrire et interroger avec SQLModel

---

## Ce que couvre ce cours

- **Décider un schéma** : tables, clés, cardinalités, contraintes, nullabilité.
- **Le traduire en Python** avec SQLModel : modèles de table, moteur, session,
  relations.
- **Persister et interroger** : les quatre opérations d'un CRUD, les filtres, le
  tri, la pagination.
- **Traiter ce qui casse** : la ligne absente, la ligne en double, la collection
  vide.

---

## Le programme du cours

| # | Chapitre | Contenu |
| --- | --- | --- |
| 01 | Modéliser une base | tables, clés, cardinalités, contraintes, nullabilité |
| 02 | SQLModel : tables et relations | modèles, moteur, session, relations, cycle de vie |
| 03 | Persister et interroger | CRUD, filtres, tri, pagination, doublons, N+1 |

Un exercice par chapitre, avec son corrigé. Le glossaire du cours définit les
termes une fois pour toutes.

---

## La pile du cours

| Brique | Ce qu'elle apporte |
| --- | --- |
| SQLite | une base dans un fichier, sans serveur à installer |
| SQLAlchemy | le moteur, la session, les colonnes, le SQL émis |
| Pydantic | la validation et la sérialisation |
| SQLModel | les deux dans une seule classe annotée |

Aucune installation de serveur, aucun conteneur : le cours travaille sur un
fichier.

<div class="glossaire"><strong>SQL</strong> : Structured Query Language, langage de définition et d'interrogation des bases relationnelles.
<strong>ORM</strong> : Object-Relational Mapping, couche qui traduit les objets Python en lignes et les attributs en colonnes.
<strong>CRUD</strong> : Create, Read, Update, Delete, les quatre opérations de base sur une ressource.</div>

---

<!-- _class: intercalaire -->
<!-- header: "01 - Modéliser une base" -->
<!-- _header: "" -->

# 01 - Modéliser une base

---

## I. Trois mots, et un fichier

Une table range des lignes de même forme : toutes décrivent la même chose, avec
les mêmes attributs.

- **Une table** : un type d'objet connu de l'application.
- **Une ligne** : un objet précis de ce type.
- **Une colonne** : un attribut commun, avec un type.

```sql
CREATE TABLE livre (
    id                INTEGER PRIMARY KEY,
    titre             TEXT    NOT NULL,
    annee_publication INTEGER NOT NULL,
    auteur_id         INTEGER NOT NULL REFERENCES auteur(id)
);
```

---

## II. Le type n'est pas une garantie

SQLite applique une **affinité** de type, pas un contrôle : une colonne `INTEGER`
accepte la chaîne `'douze'` et la garde en texte.

| Table | `INSERT ... VALUES ('douze')` | Ce que la base garde |
| --- | --- | --- |
| ordinaire | accepté | `douze`, de type `text` |
| `STRICT` | refusé | rien |

- Le type documente une intention et décide du tri.
- Une table `STRICT` rend le type tenu, et l'erreur arrive plus tôt.
- Une date se range en `TEXT` au format ISO 8601, pour que l'ordre alphabétique
  suive l'ordre chronologique.

<div class="glossaire"><strong>SQLite</strong> : moteur de base de données relationnelle qui tient dans un seul fichier, sans serveur.
<strong>ISO 8601</strong> : norme d'écriture des dates et heures, par exemple 2026-12-09.
<strong>STRICT</strong> : mode de table SQLite où le type d'une colonne est réellement vérifié.</div>

---

## III. Deux clés, deux rôles

![Une salle et ses réservations : id identifie la ligne, salle_id la rattache à sa salle](assets/deck/ch01-cles.svg)

- **La clé primaire identifie une ligne** : unique, jamais NULL, stable dans le
  temps.
- La clé étrangère se place dans la table dont chaque ligne ne désigne qu'un seul
  parent.
- Une clé technique `id` évite de recopier une valeur métier qui change.

---

## IV. Le côté de la clé se décide par la phrase

| Relation | Exemple | Où va la clé étrangère |
| --- | --- | --- |
| un-à-un | un livre et sa fiche | dans l'une des deux, avec `UNIQUE` |
| un-à-plusieurs | un auteur et ses livres | dans la table du côté plusieurs |
| plusieurs-à-plusieurs | un livre et ses auteurs | dans une table d'association |

La question qui tranche : **peut-on avoir plusieurs parents à la fois ?** Si oui,
une colonne ne suffira jamais.

---

## V. La clé étrangère n'est tenue qu'après un réglage

![Le sort d'une insertion fautive selon que le PRAGMA a été posé ou non sur la connexion](assets/deck/ch01-fk-connexion.svg)

- Sans `PRAGMA foreign_keys = ON`, un livre peut désigner l'auteur `99`, absent.
- Le réglage vaut pour **la connexion, pas pour le fichier** : il se repose à
  chaque ouverture.
- Déclarer `REFERENCES` ne suffit donc pas à faire respecter la référence.

---

## VI. Supprimer un parent, trois réponses

![Une salle supprimée : RESTRICT refuse, CASCADE emporte les réservations, SET NULL détache la réservation](assets/deck/ch01-suppression.svg)

- `RESTRICT` oblige à traiter le cas : réaffecter les lignes, ou refuser avec un
  message.
- `CASCADE` se réserve aux dépendances réelles, où l'enfant n'existe pas sans son
  parent.
- `SET NULL` suppose une colonne nullable, donc une relation devenue facultative.

---

## VII. Plusieurs-à-plusieurs : aucune colonne ne suffit

![Un livre peut avoir plusieurs auteurs et un auteur plusieurs livres : les deux côtés portent la patte multiple](assets/deck/ch01-relations.svg)

- Une colonne contient une valeur, donc un seul auteur : **le second écrase le
  premier**.
- La table de liaison porte une clé étrangère vers chaque côté, et une clé
  primaire composée des deux.
- Une même paire ne peut donc pas exister deux fois : la base le refuse.

---

## VIII. La table d'association

![La table livre_auteur entre livre et auteur, sa clé primaire composée des deux clés étrangères](assets/deck/ch01-association.svg)

```sql
CREATE TABLE livre_auteur (
    livre_id  INTEGER NOT NULL REFERENCES livre(id),
    auteur_id INTEGER NOT NULL REFERENCES auteur(id),
    PRIMARY KEY (livre_id, auteur_id)
);
```

- Elle ne porte que les deux clés, et aucun attribut propre.
- Elle se **traverse**, elle ne se visite pas : `/livres/3/auteurs`.

---

## IX. Quand la liaison devient une entité

![Un emprunt porte son identifiant, ses deux dates et son emprunteur ; le livre le rejoint par livre_id](assets/deck/ch01-entite.svg)

- Dès qu'une liaison porte une date, un rôle ou un état, elle devient une entité
  avec son `id`.
- Sur un emprunt, la paire **n'est plus unique** : la même personne peut emprunter
  le même livre deux fois.
- C'est l'entité qui mérite une route, pas la table de liaison.

---

## X. NULL n'est pas une valeur

![h:250 Trois emprunts dont un non rendu : ce que rendent count(*), count(colonne) et un filtre sur la date de retour](assets/deck/ch01-nullabilite.svg)

| Question | Résultat sur trois emprunts dont un non rendu |
| --- | --- |
| `count(*)` | 3 lignes |
| `count(date_retour)` | 2 valeurs |
| `date_retour != '2026-11-18'` | 1 ligne, la ligne nulle est écartée |

NULL veut dire "inconnu", et `NULL = NULL` ne vaut ni vrai ni faux.

<div class="glossaire"><strong>NULL</strong> : absence d'information, distincte de la chaîne vide et de zéro ; une comparaison avec NULL rend NULL.</div>

---

## XI. Choisir la nullabilité

Trois questions, une par colonne, au moment de la conception.

1. La valeur est-elle **toujours connue** à la création ? Alors `NOT NULL`.
2. Son **absence porte-t-elle un sens** ? Une date de retour vide dit "en cours".
3. Faut-il distinguer "absent" de "vide" ? Si non, une valeur par défaut suffit.

Le cas à éviter : la colonne nullable laissée ouverte faute d'avoir tranché. Elle
devient un champ optionnel que personne ne sait interpréter.

---

## XII. Ce que les contraintes garantissent

| Contrainte | Ce qu'elle garantit | Ce qu'elle ne fait pas |
| --- | --- | --- |
| `PRIMARY KEY` | une ligne identifiée, unique | rien sur le sens de la valeur |
| `NOT NULL` | une valeur toujours présente | rien sur sa validité |
| `UNIQUE` | aucune répétition | rien sur le format |
| `FOREIGN KEY` | la valeur existe en face | rien si le PRAGMA est absent |
| `CHECK` | une condition simple | rien qui dépende d'une autre table |

Ce qui reste vrai dans dix ans va dans le schéma ; ce qui peut changer sur
décision va dans le code.

---

## XIII. Une table n'est pas une ressource

![La table de liaison se traverse par la route du livre, l'entité emprunt se visite par la sienne](assets/deck/ch01-table-ressource.svg)

- Le schéma normalise, le document rendu peut aplatir ou imbriquer.
- Un champ `NOT NULL` devient un champ requis ; une colonne nullable, un champ
  facultatif dont l'absence informe.
- Chaque contrainte devient un comportement visible : 422, 404 ou 409.

---

## XIV. Vérifier un modèle par ses questions

Un schéma ne se juge pas à son élégance, mais à sa capacité à répondre.

1. Écrire les questions que l'application devra servir, en français.
2. Nommer les tables et les colonnes qui y répondent.
3. Vérifier qu'aucune réponse n'a **deux sources**.

Une colonne `disponible` en plus de `date_retour` est l'exemple type : deux façons
de dire la même chose, qui finiront par se contredire.

---

<!-- _class: exercise -->

## Exercice 1 - Modéliser une médiathèque

Trois tables, trois règles : un livre a un seul auteur, un livre peut être
emprunté plusieurs fois, la date de retour est vide tant que le livre n'est pas
rendu.

- Nom, colonnes, types et clé primaire de chaque table.
- Clés étrangères, avec l'action de suppression et sa raison.
- Pour chaque colonne nullable, ce que signifie son absence.
- Quel changement d'énoncé ferait tomber le modèle ?

Énoncé complet : [01 - Modéliser une base, exercice 1](https://github.com/DiginamicAcademy/cours-python-orm/blob/main/01-modeliser-une-base.md#01-exercice)

---

<!-- _class: correction -->

## Corrigé - Exercice 1

- `auteur(id, nom, prenom, annee_naissance)` ; `livre(..., auteur_id)` ;
  `emprunt(..., livre_id, emprunteur, date_emprunt, date_retour)`.
- `RESTRICT` des deux côtés : supprimer un auteur emporterait le catalogue.
- Deux colonnes nullables seulement : année de naissance inconnue, livre non
  rendu.
- "Un livre peut avoir plusieurs auteurs" fait tomber le modèle, et demande une
  table d'association.

Corrigé détaillé : [exercice 1](https://github.com/DiginamicAcademy/cours-python-orm/blob/main/01-modeliser-une-base.md#01-exercice)

---

<!-- _class: intercalaire -->
<!-- header: "02 - SQLModel : tables et relations" -->
<!-- _header: "" -->

# 02 - SQLModel : tables et relations

---

## I. `table=True` : la classe devient une table

```python
class Livre(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    titre: str
    annee: int | None = None
```

- Le nom de la table est le nom de classe en minuscules, sauf `__tablename__`.
- Chaque attribut annoté est une colonne.
- **La nullabilité se lit dans l'annotation** : `str` non nullable,
  `int | None` nullable.
- `Field()` porte clé primaire, clé étrangère, index, longueur.

---

## II. Le modèle de données ne crée aucune table

```python
class LivreCreate(SQLModel):
    titre: str
    annee: int | None = None
```

| | Modèle de table | Modèle de données |
| --- | --- | --- |
| `__table__` | oui | non |
| dans `metadata` | oui | non |
| interrogeable | oui | non |
| valide une entrée | non | oui |

Aucune session ne peut l'ouvrir : il n'y a rien à ouvrir.

---

## III. Les deux se composent

- `AuteurBase` porte le domaine, sans table.
- `Auteur(AuteurBase, table=True)` ajoute la clé.
- `AuteurCreate` en hérite pour l'entrée, `AuteurRead` pour la sortie.

```python
class AuteurRead(AuteurCreate):
    id: int
```

Recopier les champs trois fois serait une faute d'entretien : une base commune,
et les contrats en héritent.

---

## IV. Moteur, pool, session, objet

![Un moteur unique ouvre des connexions à la demande ; chaque session borne un travail et ne voit que ce qui est validé](assets/deck/ch02-moteur-session.svg)

- `create_engine` ne se connecte pas : il ouvre à la demande et réutilise.
- Le moteur se crée **une fois** et se partage.
- La session borne un travail, et **ne se partage pas** entre deux fils
  d'exécution.
- `echo=True` affiche le SQL émis.

---

## V. Interroger : trois gestes

```python
auteur = session.get(Auteur, 1)
auteurs = session.exec(select(Auteur)).all()
calvino = session.exec(select(Auteur).where(Auteur.nom == "Calvino")).one()
```

| Appel | Ligne absente |
| --- | --- |
| `session.get(Auteur, 99)` | `None` |
| `session.exec(...).first()` | `None` |
| `session.exec(...).one()` | `NoResultFound` |

`session.exec` rend un objet de résultat, pas une liste.

---

## VI. Pourquoi `create_all` a besoin des modèles importés

![La classe entre dans le registre des métadonnées ; create_all ne crée que les tables absentes](assets/deck/ch02-create-all.svg)

- Le registre ne contient que les classes **chargées**.
- Un modèle dans un autre module doit être importé, même si son nom ne sert pas.
- Sans cet import, `create_all` ne crée rien, **et ne dit rien**.
- L'ordre de création respecte les dépendances : `auteur`, `livre`, `emprunt`.

---

## VII. Ce que `create_all` ne fait pas

Mesuré, sur le même fichier, en deux exécutions :

1. `livre(id, titre)` : table créée, une ligne insérée.
2. `livre(id, titre, annee)` : `create_all` passe **sans erreur**, la table garde
   deux colonnes, la lecture échoue sur `no such column: livre.annee`.

`create_all` ne compare pas le modèle au schéma réel. Il ne migre rien, et son
silence est le piège.

---

## VIII. `first`, `one`, `one_or_none`

| Méthode | Aucun résultat | Un seul | Plusieurs |
| --- | --- | --- | --- |
| `.first()` | `None` | l'objet | le premier, sans erreur |
| `.one()` | `NoResultFound` | l'objet | `MultipleResultsFound` |
| `.one_or_none()` | `None` | l'objet | `MultipleResultsFound` |

Employez `.one()` quand plusieurs résultats seraient un défaut de vos données,
`.first()` pour le premier d'une liste ordonnée.

---

## IX. Une base jetable, et deux réglages

- Un fichier temporaire, supprimé en fin de script : rien ne traîne dans le
  dépôt.
- `PRAGMA foreign_keys=ON` posé sur `connect`, donc à **chaque** connexion.
- `check_same_thread=False` est propre à SQLite et à un service web.

| Situation | Sans le PRAGMA | Avec |
| --- | --- | --- |
| livre avec `auteur_id = 99` | accepté | `FOREIGN KEY constraint failed` |
| suppression d'un auteur qui a des livres | acceptée, orphelins | refusée |

---

## X. Vérifier ce qui a été créé

Trois lectures, sans SQL à écrire :

- `sorted_tables` donne l'ordre de création.
- `table.columns` donne les colonnes et leur nullabilité.
- `table.foreign_keys` donne la cible et `ondelete`.

```text
['auteur', 'livre', 'emprunt']
livre.auteur_id -> auteur.id, RESTRICT
```

Une colonne absente de cette liste ne sera pas dans le fichier.

---

## XI. Deux formes de relation, deux écritures

![Un auteur a plusieurs livres par auteur_id ; livres et étiquettes passent par la table livreetiquette](assets/deck/ch02-relations.svg)

- `Relationship` **ne crée aucune colonne** : elle n'existe que dans le code.
- `foreign_key="auteur.id"` est une colonne, et son annotation décide de la
  nullabilité.
- `back_populates` se déclare **des deux côtés**.
- La classe citée avant sa définition se met entre guillemets : `list["Livre"]`.

---

## XII. Plusieurs-à-plusieurs : `link_model`

```python
class LivreEtiquette(SQLModel, table=True):
    livre_id: int = Field(foreign_key="livre.id", primary_key=True)
    etiquette_id: int = Field(foreign_key="etiquette.id", primary_key=True)
```

- La table de liaison a une clé primaire **composée** : la paire est unique.
- Les deux côtés citent `link_model` et déclarent `back_populates`.
- Retirer une étiquette ne supprime que la ligne de liaison.

---

## XIII. L'ordre des écritures

- Une clé étrangère impose un ordre : la ligne visée existe avant celle qui la
  cite.
- La session trie ses `INSERT` d'après la dépendance que **la clé étrangère**
  déclare entre les tables.
- Un `flush` intercalé entre l'enfant et le parent casse cet ordre, et l'erreur
  tombe sur le `flush`.

Écrire l'enfant et le parent dans une même session, sans `flush` entre les deux,
suffit à l'ordre.

---

## XIV. Les états d'un objet

![Un objet passe de construit à ajouté, puis persistant ; le commit l'expire, la fermeture le détache, le rollback le ramène à construit](assets/deck/ch02-etats-objet.svg)

- Construit, ajouté, persistant, détaché : quatre états, quatre comportements.
- Détaché, il n'y a plus de session pour relire : **l'accès lève**.
- `rollback` défait le travail de la base, **pas celui de la mémoire**.

---

## XV. add, flush, commit, rollback

![Un objet passe de l'attente à la base : add le suit, flush écrit, commit valide, rollback abandonne](assets/deck/ch02-cycle-session.svg)

- `add` place en attente : rien n'est envoyé, l'identifiant reste `None`.
- `flush` envoie le SQL : la base attribue l'identifiant.
- `commit` valide et expire les objets ; `rollback` abandonne.
- Sortir du bloc sans `commit` **équivaut à un abandon**.

---

## XVI. L'objet détaché

```text
__dict__ après commit : ['_sa_instance_state']
DetachedInstanceError
Instance <Livre at ...> is not bound to a Session
```

- Le `commit` vide les valeurs chargées : elles reviennent par un `SELECT`.
- Session fermée, le `SELECT` ne peut plus partir, et l'accès lève.
- Trois sorties : lire dans la session et rendre un modèle de données,
  `expire_on_commit=False`, ou rouvrir une session.

---

## XVII. Trois couches dans un objet

| Couche | Ce qu'elle apporte |
| --- | --- |
| Pydantic | types, bornes, champs obligatoires, `model_dump` |
| SQLAlchemy | table, colonnes, clés, sessions, SQL émis |
| SQLModel | les deux dans une classe, avec les mêmes annotations |

`table=True` est à la fois un modèle Pydantic et une classe mappée : c'est
pratique, et c'est là que naît la confusion.

---

## XVIII. Un modèle de table ne valide pas

Mesuré, sur deux classes de forme identique, l'une avec `table=True` :

| Expression | Résultat |
| --- | --- |
| `AuteurBase(nom="")` | `ValidationError`, `string_too_short` |
| `Auteur(nom="")`, `table=True` | accepté |
| `Auteur(nom="x" * 200)` | accepté, et rangé tel quel |

Un modèle de table décrit une ligne telle que la base la rend. La validation se
place du côté des modèles de données.

---

## XIX. Où poser les bornes

- `Field(max_length=80)` sur un modèle de table part en `VARCHAR(80)`, et c'est
  tout : mesuré, 200 caractères passent.
- Les bornes de valeur se posent sur les modèles d'entrée.
- La nullabilité, elle, est tenue : c'est une contrainte de colonne.
- À la sortie, `AuteurRead.model_validate(ligne)` se construit **dans** la
  session.

---

<!-- _class: exercise -->

## Exercice 2 - Écrire le schéma de la médiathèque en SQLModel

- Trois modèles de table, clés étrangères et relations dans les deux sens.
- Deux modèles de données : `AuteurCreate` avec les bornes, `AuteurRead` avec
  l'identifiant.
- Base dans un fichier temporaire, contrôle des clés étrangères activé.
- Afficher l'ordre de création, les colonnes, les clés ; provoquer deux refus et
  les citer.

Énoncé complet : [02 - SQLModel, exercice 2](https://github.com/DiginamicAcademy/cours-python-orm/blob/main/02-sqlmodel-tables-et-relations.md#02-exercice)

---

<!-- _class: correction -->

## Corrigé - Exercice 2

```text
ordre de création : ['auteur', 'livre', 'emprunt']
livre.auteur_id -> auteur.id, ondelete='RESTRICT'
auteur inexistant : FOREIGN KEY constraint failed
auteur avec livres : FOREIGN KEY constraint failed
{'nom': 'Calvino', 'prenom': 'Italo', 'annee_naissance': 1923, 'id': 1}
```

- Sans le PRAGMA, les deux refus passeraient, laissant des livres orphelins.
- `AuteurRead.model_validate(ligne)` fonctionne sur l'objet chargé, dans la
  session.

Corrigé détaillé : [exercice 2](https://github.com/DiginamicAcademy/cours-python-orm/blob/main/02-sqlmodel-tables-et-relations.md#02-exercice)

---

<!-- _class: intercalaire -->
<!-- header: "03 - Persister et interroger" -->
<!-- _header: "" -->

# 03 - Persister et interroger

---

## I. Ce qu'un dictionnaire ne garantit pas

Un dictionnaire rend trois services : il garde, il retrouve, il rend dans
l'ordre. Il lui manque quatre choses, et aucune ne se rattrape par du code.

- La **durée** : au redémarrage, le contenu disparaît.
- Le **partage** : deux processus, deux dictionnaires.
- Les **contraintes** : il accepte deux réservations qui se recouvrent.
- Les **identifiants** : `prochain_id += 1` tient tant qu'il n'y a qu'un écrivain.

---

## II. Le trajet d'une requête jusqu'à la base

![La session s'ouvre, la requête est construite, l'ORM et le moteur la traduisent en SQL, la base rend les lignes, la session se referme](assets/deck/ch03-trajet-requete.svg)

- Une session par unité de travail, bornée par un `with`.
- Le moteur se partage, la session non.
- Côté service web, l'unité de travail est la requête.

---

## III. Le modèle de table du projet

```python
class ReservationBase(SQLModel):
    salle_id: int = Field(foreign_key="salle.id", ondelete="RESTRICT", gt=0)
    debut: datetime
    fin: datetime
    demandeur: str = Field(min_length=1, max_length=80)
    effectif: int = Field(ge=1)
```

- La clé étrangère **et** la borne sur le même champ : la réservation ne peut pas
  viser une salle nulle.
- L'unicité porte sur `(salle_id, debut)`.
- Un validateur refuse un horodatage sans décalage horaire.

---

## IV. Ce qu'un `commit` écrit

![add place l'objet sans rien écrire, commit écrit et attribue l'identifiant, refresh relit la ligne, une contrainte refusée lève et impose un rollback](assets/deck/ch03-commit.svg)

- `add` : rien n'est écrit, l'identifiant reste vide.
- `commit` : la base écrit et attribue l'identifiant.
- `refresh` : relecture explicite, avant que l'expiration n'agisse.
- Une contrainte refusée lève, et impose un `rollback`.

---

## V. Lire une ligne, lire une collection

```python
reservation = session.get(Reservation, reservation_id)
if reservation is None:
    raise ValeurRefusee("Réservation inconnue")

salles = session.exec(select(Salle)).all()
```

- `get` rend `None` si la ligne n'existe pas : au code de décider.
- Une collection vide est une réponse, pas une erreur.
- Une collection de parent se vérifie **après** l'existence du parent.

---

## VI. Modifier une ligne

```python
reservation = session.get(Reservation, 1)
reservation.demandeur = "Camille Roy-Leroy"
session.commit()
```

- Un objet chargé est suivi : la session connaît son état d'origine.
- Un seul `UPDATE`, sur la seule colonne modifiée.
- `add` n'est pas nécessaire ; il le devient pour un objet construit hors session.
- Un déplacement sur un début déjà pris lève `UNIQUE constraint failed`.

---

## VII. Supprimer un parent qui a des enfants

Trois acteurs décident du résultat.

- **La base** applique `RESTRICT`, `CASCADE` ou `SET NULL`.
- **L'ORM** détache les enfants avant de supprimer, sauf `passive_deletes="all"`.
- **Votre code** traduit le refus en réponse.

```python
except IntegrityError as erreur:
    session.rollback()
    raise ConflitDusage("Des réservations sont encore rattachées à cette salle") from erreur
```

---

## VIII. Filtrer

```python
statement = select(Salle)
if capacite_min is not None:
    statement = statement.where(Salle.capacite >= capacite_min)
```

- Deux `where()` successifs se combinent en **ET**.
- Pour un OU, il faut `or_()` : le dire explicitement.
- Un `where()` oublié ne lève rien : il rend des lignes de trop.

---

## IX. Trier

```python
from sqlalchemy import desc

statement = select(Salle).order_by(desc(Salle.capacite)).limit(20)
```

- Sans `order_by()`, **aucun ordre n'est garanti**, même si SQLite semble trier.
- Le nom de colonne ne vient jamais du client : il se traduit par un
  dictionnaire.
- Une pagination sans tri déclaré saute ou répète des lignes.

---

## X. Paginer sans deviner

```python
statement = select(Salle).order_by(Salle.nom).offset(offset).limit(limit + 1)
lignes = list(session.exec(statement).all())
a_une_suite = len(lignes) > limit
return lignes[:limit], a_une_suite
```

| offset | lignes | suite |
| --- | --- | --- |
| 0 | 10 | oui |
| 20 | 5 | non |
| 24 | 1 | non |

Demander une ligne de plus évite une requête de comptage.

---

## XI. Un doublon : trois lignes de défense

![Le test préalable laisse passer deux clients, le commit tranche, la trappe traduit le refus en 409](assets/deck/ch03-doublon-defense.svg)

- La **contrainte** de table rend le doublon impossible, quel que soit le chemin.
- Le **test préalable** améliore le message, sans rien garantir.
- La **trappe** `IntegrityError` rattrape la course entre les deux.
- Les trois, dans cet ordre d'importance.

---

## XII. Un `SELECT` avant l'`INSERT` ne garantit rien

![Deux clients passent le même test et insèrent ; un seul commit aboutit, l'autre lève](assets/deck/ch03-course-select-insert.svg)

- Entre le `SELECT` et l'`INSERT`, un autre travail peut insérer la ligne.
- Les deux passent le test ; l'un des deux `commit` échoue de toute façon.
- Le recouvrement de plages, lui, n'est couvert par aucune contrainte d'unicité.

---

## XIII. Les trois refus à ne pas confondre

| Situation | Code | Ce que l'appelant comprend |
| --- | --- | --- |
| corps incomplet, type faux, plage inversée | `422` | sa charge utile est à corriger |
| identifiant inconnu, salle absente | `404` | la ressource visée n'existe pas |
| corps valide, contredit l'état de la base | `409` | sa demande est correcte, le moment non |

Une opération qui ne peut produire aucun des trois n'a pas encore de contrat.

---

## XIV. Le chargement différé, et le N+1

![Sans selectinload, une requête pour la liste puis une par ligne ; avec selectinload, deux requêtes en tout](assets/deck/ch03-n-plus-un.svg)

- Une requête pour la liste, puis **une par élément** : c'est le N+1.
- Mesuré : vingt-trois réservations sur vingt-deux salles, vingt-trois requêtes.
- `selectinload` ramène à **deux requêtes**, quel que soit le nombre de lignes.
- Les données sont justes, le coût ne l'est pas, et rien ne le signale.

---

## XV. Ce que l'ORM ne fait pas

- **Il ne migre pas.** `create_all` crée les tables absentes, rien de plus.
- **Il ne choisit pas d'index.** Une colonne filtrée sans index lit toute la
  table.
- **Il n'optimise pas vos boucles.** Une requête dans une boucle reste une
  requête dans une boucle.
- **Il ne rend pas les transactions gratuites.** Deux travaux simultanés se
  marchent dessus.

Le réflexe : lire la requête réellement envoyée, avec `echo=True`.

---

## XVI. Une requête paramétrée, et une seule forme

```python
# À ne jamais écrire
session.exec(text(f"SELECT * FROM reservation WHERE demandeur = '{demandeur}'"))

# La forme correcte
session.exec(select(Reservation).where(Reservation.demandeur == demandeur))
```

- La valeur voyage **séparément** du texte SQL.
- `Camille' OR '1'='1` est comparée telle quelle, et ne trouve rien.
- Même règle pour un tri : la colonne se traduit, elle ne s'insère pas.

<div class="glossaire"><strong>Injection SQL</strong> : faire exécuter du SQL par une entrée utilisateur, en concaténant la valeur dans le texte de la requête.
<strong>Paramètre lié</strong> : valeur envoyée au pilote séparément du texte SQL.</div>

---

<!-- _class: exercise -->

## Exercice 3 - Persister et interroger les réservations

Un script, une base dans un fichier temporaire, deux modèles de la section III.

- Vingt-cinq salles et trois réservations, puis une pagination par dix lignes.
- Une fonction de recouvrement, interrogée sur deux plages.
- Un doublon provoqué : citer l'erreur, puis montrer la session sans `rollback`.
- Vingt réservations de plus, et le compte des requêtes, avec et sans
  `selectinload`.

Énoncé complet : [03 - Persister et interroger, exercice 3](https://github.com/DiginamicAcademy/cours-python-orm/blob/main/03-persister-et-interroger.md#03-exercice)

---

<!-- _class: correction -->

## Corrigé - Exercice 3

```text
     0 |     10 |  True | Salle 01      | Salle 10
    20 |      5 | False | Salle 21      | Salle 25
refus : UNIQUE constraint failed: reservation.salle_id, reservation.debut
lecture sans rollback : PendingRollbackError
sans selectinload : 23 requêtes
avec selectinload : 2 requêtes
```

- Une plage qui commence quand l'autre finit est **libre** : inégalité stricte.
- Sans `rollback`, la session ne répond plus ; le message dit quoi faire.

Corrigé détaillé : [exercice 3](https://github.com/DiginamicAcademy/cours-python-orm/blob/main/03-persister-et-interroger.md#03-exercice)

---

## Ce qu'on emporte

- Un schéma se décide par des questions, pas par élégance : chaque contrainte
  devient un comportement visible.
- Un modèle de table décrit une ligne ; il ne protège pas une entrée.
- Une session borne un travail, et rien ne se partage.
- Le CRUD est court : ce qui prend du temps, c'est la borne de pagination, la
  condition de recouvrement, le `rollback` et le compte des requêtes.

Le glossaire reste ouvert : [A - Glossaire et ressources](https://github.com/DiginamicAcademy/cours-python-orm/blob/main/A-Glossaire-et-ressources.md)
