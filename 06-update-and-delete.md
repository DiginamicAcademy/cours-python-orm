[← Chapitre précédent](05-lire-compter-agreger-et-grouper.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-les-relations-n-n.md)

# 06 - Update and delete

## Objectifs

Une lecture ratée coûte une attente. Une écriture ratée coûte des données, et parfois celles d'une autre table. La différence tient à un mot dans la requête, `WHERE`, qui décide de l'ensemble des lignes visées.

Ce chapitre traite les deux ordres qui modifient l'existant, puis ce qui les rend délicats : une ligne peut être retenue par une autre table.

À l'issue de ce chapitre, vous serez capable de :

- écrire un ordre dont la portée est celle que vous décidez ;
- lire le nombre de lignes touchées, et en tirer une conclusion ;
- reconnaître le refus d'une clé étrangère et l'erreur 1451 qui le porte ;
- choisir ce que la suppression d'un parent entraîne chez ses enfants ;
- modifier une ligne en SQLModel, et distinguer ce geste d'une écriture en masse.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Mettre à jour et supprimer](#06-i-mettre-a-jour)
- [II. Une ligne que d'autres retiennent](#06-ii-une-ligne-que-d-autres-retiennent)
- [Le TD 05](#06-le-td-05)
- [Correction - Une écriture, écrite en SQLModel](#06-correction-une-ecriture-ecrite-en-sqlmodel)
- [Ce qu'il faut retenir](#06-ce-qu-il-faut-retenir)

<a id="06-i-mettre-a-jour"></a>

## I. Mettre à jour et supprimer

### A. Mettre à jour

Un `UPDATE` réécrit les colonnes nommées dans `SET`, sur les lignes que le `WHERE` laisse passer. Tout se joue là.

```sql
-- ⚠️ sans WHERE, toutes les lignes de la table sont touchées
UPDATE salle
SET places = places + 2;

UPDATE salle
SET places = places + 2
WHERE etage = 2;
```

La seconde requête ne rend que les salles du deuxième étage, la première touche toutes les lignes de la table. Ni l'une ni l'autre ne rend de lignes : un `UPDATE` répond par un nombre de lignes touchées, et c'est le seul retour. Il faut le lire.

`places = places + 2` mérite un mot. La partie droite est lue avant l'écriture : la base prend la valeur actuelle de la colonne sur chaque ligne visée, y ajoute deux, et range le résultat. L'ordre est relatif, pas absolu : deux exécutions successives ajoutent quatre places.

Le nombre renvoyé signale aussi les erreurs de portée. Quarante lignes touchées là où vous en attendiez une disent un `WHERE` qui ne visait pas ce que vous croyiez.

### B. Supprimer

Un `DELETE` retire des lignes entières. Il n'a aucune colonne à nommer : `FROM` choisit la table, `WHERE` choisit les lignes.

```sql
-- ⚠️ sans WHERE, la table est vidée
DELETE FROM reservation;

DELETE FROM reservation
WHERE fin < '2026-12-01';

DELETE FROM salle
WHERE id = 1;   -- refusé si des réservations existent
```

`DELETE` est idempotent : la seconde exécution de la même requête supprime zéro ligne, et c'est le comportement normal. Une suppression qui ne trouve rien n'est pas une erreur, c'est un ordre déjà satisfait.

La troisième requête, elle, n'est pas là par symétrie. C'est la seule des trois qui puisse être refusée, alors qu'elle ne vise qu'une ligne et qu'elle est parfaitement écrite.

<a id="06-ii-une-ligne-que-d-autres-retiennent"></a>

## II. Une ligne que d'autres retiennent

Une réservation désigne sa salle par `salle_id`. Tant que cette réservation existe, la salle est retenue : sa ligne ne peut pas disparaître sous les pieds de la référence qui la vise.

### A. La clé étrangère qui refuse

La base contrôle la contrainte avant d'écrire. Supprimer la salle 1 alors qu'une réservation la désigne ne supprime rien : le serveur lève l'erreur 1451, dont le message commence par `Cannot delete or update a parent row`.

Deux mots de ce message disent la mécanique. Le parent est la ligne qu'on supprime, l'enfant celle qui la référence par sa clé étrangère. Le refus porte sur la requête entière : les lignes déjà supprimées avant celle qui bloque reviennent, et la table reste dans son état d'avant.

La sortie n'est pas de forcer la suppression : on traite les enfants d'abord, en les supprimant ou en les rattachant à une autre salle, puis on revient au parent. Une application qui reçoit ce refus le traduit en réponse lisible.

### B. La cascade

`RESTRICT` est le comportement par défaut, et c'est un choix parmi d'autres. La clause se déclare à la création de la contrainte, ou se repose après coup.

```sql
ALTER TABLE reservation
  DROP FOREIGN KEY fk_reservation_salle;

ALTER TABLE reservation
  ADD CONSTRAINT fk_reservation_salle
  FOREIGN KEY (salle_id) REFERENCES salle(id)
  ON DELETE CASCADE;
```

Retirer puis reposer est la seule façon de changer la clause : elle appartient à la contrainte, pas à la table. `ON DELETE` dit ce qui arrive aux enfants quand le parent part, `ON UPDATE` ce qui leur arrive quand la clé du parent change.

| | `ON DELETE` : la salle disparaît | `ON UPDATE` : son `id` change |
| --- | --- | --- |
| `RESTRICT` | erreur, la salle ne part pas : c'est le défaut | erreur, l'`id` ne change pas : c'est le défaut |
| `CASCADE` | ses réservations partent avec elle | leur `salle_id` suit le nouvel `id` |
| `SET NULL` | leur `salle_id` passe à `NULL` | leur `salle_id` passe à `NULL` |

Les deux clauses acceptent la même liste : `RESTRICT`, `CASCADE`, `SET NULL`, `NO ACTION` et `SET DEFAULT`.

- `RESTRICT` est le défaut de l'une comme de l'autre.
- `NO ACTION` se comporte comme `RESTRICT`.
- `SET DEFAULT` figure dans la grammaire sans être supporté par InnoDB : l'écrire ne pose donc pas la contrainte attendue.
- `SET NULL` demande une colonne qui accepte `NULL` : sur une colonne obligatoire, il n'y a aucune valeur à écrire.

`CASCADE` s'écrit en connaissance de cause : il efface des lignes que la requête ne nommait pas. `ON UPDATE`, lui, ne se déclenchera jamais ici. Un `id` en `AUTO_INCREMENT` n'est pas réécrit, donc la clé du parent ne change pas, et la clause n'a rien à faire.

### C. Ce que la suppression entraîne

Une suppression en cascade transforme un ordre d'une ligne en une opération dont personne ne connaît l'ampleur au moment de l'écrire. Le seul moyen de la connaître est de compter les enfants avant, par un `SELECT` portant le même `WHERE`.

La suppression massive obéit à la même logique. `DELETE FROM reservation WHERE fin < '2026-12-01'` ne dit pas combien de lignes elle emporte ; le compte rendu le dit après coup, et il est alors trop tard pour hésiter. La requête de comptage, elle, répond avant le geste.

Une suppression validée ne se défait pas. Avant validation, l'écriture reste annulable ; après, seules les sauvegardes rendent les lignes, et un `id` supprimé n'est jamais réattribué.

Cette fenêtre est plus étroite qu'elle en a l'air. En autocommit, le réglage par défaut du serveur et celui du client SQL que vous utilisez, chaque ordre est validé dès qu'il est exécuté : il n'y a aucune fenêtre. Le chapitre 08 ouvre les transactions, qui la rouvrent.

<a id="06-le-td-05"></a>

## Le TD 05

Le TD 05 met ces gestes à l'épreuve sur la discothèque : modifier une ligne et lire le compte, mesurer la portée d'un `UPDATE` sans `WHERE`, se faire refuser par une clé étrangère, passer la contrainte en cascade, puis refaire le travail en SQLModel.

[TD 05 - Modifier et supprimer](TD/TD-05-modifier-et-supprimer.md)

<a id="06-correction-une-ecriture-ecrite-en-sqlmodel"></a>

## Correction - Une écriture, écrite en SQLModel

Un objet chargé par une session est suivi : la session connaît sa valeur d'origine et sa valeur courante. Modifier un attribut suffit donc à préparer un `UPDATE`, que le `commit` envoie.

```python
piste = session.get(Piste, 3)
piste.duree += 10
session.commit()
```

Aucun `UPDATE` n'est écrit, et `session.add()` n'est pas nécessaire : l'objet est déjà suivi, puisqu'il vient de cette session. Un objet construit à la main est au contraire transitoire : il faut l'ajouter, et le `flush` envoie un `INSERT`, quelle que soit la clé qu'il porte. Sur la table du cours, un objet portant `id=3` lève un doublon de clé, il ne met pas la ligne à jour. Pour modifier une ligne existante sans l'avoir lue, l'outil est `merge()`, qui la recharge avant d'écrire la différence.

Pour toucher beaucoup de lignes d'un coup, la forme en masse n'envoie qu'une requête et ne lit rien.

```python
session.exec(
    update(Piste)
    .where(Piste.album_id == 1)
    .values(duree=Piste.duree + 100)
)
session.commit()
```

Le `where` joue exactement le rôle du `WHERE` en SQL : sans lui, toutes les lignes de la table passent. La différence entre les deux formes n'est pas le résultat, mais le coût : la première lit une ligne pour en écrire une, la seconde n'en lit aucune et laisse la base calculer.

Supprimer suit le même chemin, avec un décalage de calendrier. Le refus d'une clé étrangère n'arrive pas au `delete()`, mais au `commit`, sous forme d'`IntegrityError`. La session doit alors être remise d'aplomb par un `rollback` avant de servir à autre chose.

```python
salle = session.get(Salle, 1)
session.delete(salle)
try:
    session.commit()
except IntegrityError:
    session.rollback()
```

<a id="06-ce-qu-il-faut-retenir"></a>

## Ce qu'il faut retenir

- Le `WHERE` décide de la portée. Sans lui, l'ordre s'applique à la table entière, sans confirmation.
- La base rend un nombre de lignes touchées : c'est le seul retour, et il se lit.
- Un `DELETE` est idempotent : la seconde exécution supprime zéro ligne, et c'est normal.
- Une clé étrangère retient le parent, et la base refuse la suppression par l'erreur 1451.
- `RESTRICT` est le défaut des deux clauses ; `CASCADE` efface des lignes qu'on n'a pas nommées.
- `ON UPDATE` ne se déclenche jamais sur un `id` en `AUTO_INCREMENT`.
- En SQLModel, on modifie l'objet et le `commit` écrit la différence ; en masse, `update().values()` ne lit rien.

---

[← Chapitre précédent](05-lire-compter-agreger-et-grouper.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-les-relations-n-n.md)
