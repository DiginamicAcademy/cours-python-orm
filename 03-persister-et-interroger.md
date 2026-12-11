[← Chapitre précédent](02-sqlmodel-tables-et-relations.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)

# 03 - Persister et interroger

## Objectifs

Un CRUD (*Create, Read, Update, Delete*), c'est-à-dire la création, la lecture,
la mise à jour et la suppression d'une ligne, fonctionne en mémoire jusqu'au
premier redémarrage. Ce chapitre branche les opérations sur une vraie base : il
écrit, relit, filtre, trie, pagine, et traite ce qui sépare une démonstration
d'une application : la ligne absente, la ligne en double, et la collection vide.

À l'issue de ce chapitre, vous serez capable de :

- remplacer un stockage en mémoire par des requêtes SQLModel ;
- écrire les quatre opérations du CRUD avec une session, et savoir ce que chaque
  geste envoie à la base ;
- filtrer, trier et paginer une collection sans deviner combien de lignes
  existent ;
- distinguer une absence, un conflit d'état et une erreur de validation, et
  choisir le code de statut qui va avec ;
- compter les requêtes qu'une lecture déclenche, et reconnaître un N+1.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

> ℹ️ Versions mesurées. Les sorties de ce chapitre ont été obtenues avec
> Python 3.13.5, SQLModel 0.0.50, SQLAlchemy 2.1.10 et Pydantic 2.14.4. Un
> message d'erreur ou un compte de requêtes dépend de ces versions : une sortie
> recopiée d'une autre installation peut différer sans que le code soit faux.

## Sommaire

- [I. De la mémoire à la base](#03-i-de-la-mémoire-à-la-base)
- [II. Écrire et relire](#03-ii-écrire-et-relire)
- [III. Modifier et supprimer](#03-iii-modifier-et-supprimer)
- [IV. Filtres, tri et pagination](#03-iv-filtres-tri-et-pagination)
- [V. Doublons et absences](#03-v-doublons-et-absences)
- [VI. Requêtes paramétrées et limites de l'ORM](#03-vi-requêtes-paramétrées-et-limites-de-l-orm)
- [Exercice](#03-exercice)

<a id="03-i-de-la-mémoire-à-la-base"></a>

## I. De la mémoire à la base

### A. Ce qu'un dictionnaire ne garantit pas

Un dictionnaire Python rend trois services : il garde les objets, il les retrouve
par une clé, il les rend dans l'ordre où ils sont arrivés. C'est assez pour écrire
une démonstration, et c'est tout ce qu'il fait.

Quatre choses lui manquent, et aucune ne se rattrape par du code applicatif.

- **La durée.** Au redémarrage, le contenu disparaît. Un rechargement du serveur
  suffit à vider la base.
- **Le partage.** Deux processus, deux dictionnaires. Avec plusieurs workers, deux
  clients ne voient pas les mêmes données.
- **Les contraintes.** Un dictionnaire accepte deux réservations de la même salle
  sur des plages qui se recouvrent, et il accepte une réservation qui désigne une
  salle supprimée. Une règle métier n'existe que si quelqu'un pense à l'écrire, et
  elle n'est vérifiée qu'à l'endroit où il l'a écrite.
- **Les identifiants.** `prochain_id += 1` fonctionne tant qu'il n'y a qu'un seul
  écrivain.

Une table apporte ces quatre propriétés, et elle les apporte à la place du code
plutôt qu'en plus du code : c'est la base qui attribue l'identifiant, c'est elle
qui refuse une ligne qui viole une contrainte, et elle seule survit à un
redémarrage.

### B. Le modèle de table

Le domaine de ce chapitre est une réservation de salles. Deux tables : la salle,
et la réservation qui la vise.

```python
# modeles.py
from datetime import datetime

from pydantic import model_validator
from sqlalchemy import CheckConstraint, UniqueConstraint
from sqlmodel import Field, Relationship, SQLModel


class SalleBase(SQLModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class Salle(SalleBase, table=True):
    id: int | None = Field(default=None, primary_key=True)

    reservations: list["Reservation"] = Relationship(
        back_populates="salle",
        passive_deletes="all",
    )

    __table_args__ = (
        CheckConstraint("length(nom) BETWEEN 1 AND 60", name="ck_salle_nom"),
        CheckConstraint("capacite BETWEEN 1 AND 500", name="ck_salle_capacite"),
    )


class ReservationBase(SQLModel):
    salle_id: int = Field(foreign_key="salle.id", ondelete="RESTRICT", gt=0)
    debut: datetime
    fin: datetime
    demandeur: str = Field(min_length=1, max_length=80)
    effectif: int = Field(ge=1)

    @model_validator(mode="after")
    def verifier_la_plage(self) -> "ReservationBase":
        """Exige un décalage horaire, et une fin postérieure au début."""
        if self.debut.tzinfo is None or self.fin.tzinfo is None:
            raise ValueError("un horodatage doit porter son décalage horaire")
        if self.fin <= self.debut:
            raise ValueError("la fin doit être postérieure au début")
        return self


class Reservation(ReservationBase, table=True):
    id: int | None = Field(default=None, primary_key=True)
    salle: Salle | None = Relationship(back_populates="reservations")

    __table_args__ = (
        UniqueConstraint("salle_id", "debut", name="uq_reservation_salle_debut"),
        CheckConstraint("fin > debut", name="ck_reservation_fin_apres_debut"),
        CheckConstraint("effectif >= 1", name="ck_reservation_effectif"),
    )
```

Six points de lecture.

- `id: int | None` avec `default=None` : `None` avant l'insertion, un entier
  après. C'est la base qui décide de la valeur, pas le code.
- `salle_id` porte à la fois une clé étrangère et une borne :
  `foreign_key="salle.id"` dit vers quoi elle pointe, `gt=0` refuse un identifiant
  nul. C'est ce champ qui interdit une réservation orpheline.
- `ondelete="RESTRICT"` est la règle posée sur la base : une salle qui porte
  encore une réservation ne se supprime pas. La section III.C montre ce qu'elle
  fait réellement.
- Les bornes écrites dans `Field` ne descendent pas dans la base.
  `Field(ge=1, le=500)` valide l'entrée et la refuse ; c'est le `CheckConstraint`
  qui empêche une capacité aberrante d'arriver par un script. Les deux couches ne
  servent pas à la même chose.
- La contrainte d'unicité porte sur le couple `(salle_id, debut)`. Elle attrape
  deux réservations de la même salle à la même seconde, pas deux plages qui se
  recouvrent : la section V.B traite ce second cas, qui demande une requête.
- Le validateur de `ReservationBase` refuse un horodatage sans décalage horaire et
  une fin antérieure ou égale au début. SQLModel range ensuite la valeur en temps
  universel coordonné (UTC) : envoyé à `09:00+01:00`, il est rendu à `08:00:00Z`.

`SalleBase` et `ReservationBase` portent les champs du domaine, les tables y
ajoutent la clé.

### C. Une session par unité de travail

Une session est une unité de travail : elle ouvre une connexion, garde en mémoire
les objets chargés, et ferme à la fin. Elle ne se partage pas entre deux
travaux.

```python
# database.py
from sqlalchemy import event
from sqlmodel import Session, create_engine

engine = create_engine(
    "sqlite:///reservations.db",
    connect_args={"check_same_thread": False},
)


@event.listens_for(engine, "connect")
def activer_cles_etrangeres(dbapi_connection, _record) -> None:
    """SQLite n'applique les clés étrangères que si on le demande, connexion par connexion."""
    curseur = dbapi_connection.cursor()
    curseur.execute("PRAGMA foreign_keys=ON")
    curseur.close()
```

Côté service web, la session s'ouvre au début de la requête et se ferme à la fin.
Une dépendance FastAPI écrit ce branchement en huit lignes, et c'est le seul
endroit du chapitre qui nomme un cadriciel :

```python
from collections.abc import Iterator
from typing import Annotated

from fastapi import Depends


def get_session() -> Iterator[Session]:
    """Ouvre une session pour une requête, et la referme quoi qu'il arrive."""
    with Session(engine) as session:
        yield session


SessionDep = Annotated[Session, Depends(get_session)]
```

`SessionDep` est le nom que le cours suivant réutilise partout : une route écrit
`session: SessionDep` et n'a plus à répéter la dépendance.

`check_same_thread=False` est propre à SQLite : FastAPI exécute une route
ordinaire dans un fil d'exécution différent de celui qui a ouvert la connexion, et
SQLite refuse ce transfert par défaut. C'est un réglage propre au moteur, à ne
recopier tel quel sur aucun autre.

> ⚠️ SQLite n'applique pas les clés étrangères par défaut. Sans le `PRAGMA`
> ci-dessus, une réservation peut désigner une salle inexistante : mesuré, la
> ligne est acceptée sans un mot. Le réglage se pose à l'ouverture de chaque
> connexion, pas dans le schéma, et il ne se devine pas à la lecture du modèle de
> table.

Les tables se créent une fois, au démarrage.

```python
from sqlmodel import SQLModel

from modeles import Reservation, Salle  # noqa: F401  (déclare les tables)

SQLModel.metadata.create_all(engine)
```

L'import des deux classes n'est pas décoratif : sans lui, elles ne sont pas
chargées au moment de l'appel, `SQLModel.metadata` les ignore, et `create_all` ne
crée rien.

<a id="03-ii-écrire-et-relire"></a>

## II. Écrire et relire

### A. Insérer une ligne

La création d'une salle est l'insertion la plus simple : rien à vérifier, la base
attribue la clé.

```python
salle = Salle(nom="Atelier", capacite=8)
session.add(salle)
session.commit()
session.refresh(salle)
```

Le déroulé mérite d'être lu ligne à ligne, parce que chaque ligne a un rôle
distinct.

1. La construction fabrique un objet de table à partir de données validées par
   son modèle de domaine.
2. `add` place l'objet dans la session. Rien n'est encore écrit.
3. `commit` écrit la transaction. C'est ici que la base attribue l'`id`, et c'est
   ici qu'une contrainte peut refuser la ligne.
4. `refresh` relit la ligne. Après un `commit`, les attributs de l'objet sont
   expirés : les lire déclenche de toute façon un `SELECT`, et `refresh` le fait
   explicitement, au lieu de le laisser arriver au milieu d'une sérialisation.

La réservation s'insère de la même façon, à une vérification près : la salle
visée doit exister.

```python
salle = session.get(Salle, reservation.salle_id)
if salle is None:
    raise ValeurRefusee("Salle inconnue")
```

Sans ce test, la clé étrangère refuse l'insertion, mais avec un message de base
(`FOREIGN KEY constraint failed`) qui ne dit rien à l'appelant sur la salle
visée.

### B. Lire une collection

Il y a deux collections : toutes les salles, et les réservations d'une salle.

```python
from sqlmodel import select

# toutes les salles
salles = session.exec(select(Salle)).all()

# les réservations d'une salle
statement = select(Reservation).where(Reservation.salle_id == salle_id)
reservations = session.exec(statement.order_by(Reservation.debut)).all()
```

`select()` construit la requête, `session.exec()` l'exécute, `.all()` rend la
liste. Une table vide rend une liste vide : ce n'est pas une erreur, c'est une
collection sans élément.

La seconde requête montre un cas que la première n'a pas : la collection est
celle d'un parent, et un parent inconnu se vérifie **avant** toute requête sur les
réservations. Rendre une liste vide pour une salle qui n'existe pas serait un
mensonge poli. La section IV revient sur ces deux requêtes pour les filtrer, les
trier et les borner.

### C. Lire une ligne par sa clé

```python
reservation = session.get(Reservation, reservation_id)
if reservation is None:
    raise ValeurRefusee("Réservation inconnue")
```

`session.get()` prend la classe et la valeur de clé primaire, et rend `None` si la
ligne n'existe pas. C'est la lecture la plus directe, et celle qui doit remplacer
`query(...).get(...)` partout où vous la croiserez.

### D. `first`, `one`, `one_or_none` : choisir le bon

Ces trois méthodes s'appliquent au résultat d'une requête, pas à une clé
primaire. Elles ne se distinguent pas par leur confort, mais par ce qu'elles font
d'un résultat inattendu.

| Méthode | Aucun résultat | Un seul | Plusieurs |
| --- | --- | --- | --- |
| `.first()` | `None` | l'objet | le premier, sans erreur |
| `.one()` | lève `NoResultFound` | l'objet | lève `MultipleResultsFound` |
| `.one_or_none()` | `None` | l'objet | lève `MultipleResultsFound` |
| `.all()` | `[]` | une liste d'un élément | tous |

La règle de choix tient en une phrase : employez `.one()` quand plusieurs
résultats seraient un défaut de vos données, `.first()` quand vous voulez
délibérément le premier d'une liste ordonnée, et `.one_or_none()` quand l'unicité
est une règle métier que vous voulez voir signalée.

```python
# La réservation la plus proche dans une salle donnée
statement = (
    select(Reservation)
    .where(Reservation.salle_id == 1)
    .order_by(Reservation.debut)
)
prochaine = session.exec(statement).first()   # None si la salle n'a aucune réservation
```

Ici `.first()` est le bon choix : une salle sans réservation n'est pas une
anomalie, et l'absence se traduit par `None`, que l'appelant décide de rendre ou
non.

<a id="03-iii-modifier-et-supprimer"></a>

## III. Modifier et supprimer

### A. Modifier une ligne

Un objet chargé dans une session est suivi : la session connaît son état d'origine
et son état courant. Modifier un attribut suffit donc à préparer un `UPDATE`, que
le `commit` exécute.

```python
reservation = session.get(Reservation, 1)
reservation.demandeur = "Camille Roy-Leroy"
session.commit()
```

Mesuré : la valeur relue dans une autre session est bien la nouvelle. La session
n'a envoyé qu'un `UPDATE`, sur la seule colonne modifiée.

Deux remarques sur le geste.

- `session.add()` n'est pas nécessaire ici : l'objet est déjà suivi, puisqu'il a
  été chargé par cette même session. L'appeler n'est pas faux, mais il n'ajoute
  rien.
- Un objet construit à la main, hors session (par exemple `Reservation(id=3,
  ...)`), n'est pas suivi. `add()` est alors indispensable, et le `commit` fera un
  `UPDATE` parce que la clé primaire existe déjà.

Une modification peut aussi se heurter à une contrainte. Déplacer une réservation
sur un début déjà pris dans la même salle ne produit pas une seconde ligne : le
`commit` lève une `IntegrityError`, dont le message mesuré est `UNIQUE constraint
failed: reservation.salle_id, reservation.debut`.

### B. Supprimer une ligne

```python
reservation = session.get(Reservation, reservation_id)
if reservation is None:
    raise ValeurRefusee("Réservation inconnue")

if reservation.debut <= datetime.now(timezone.utc):
    raise AnnulationTardive("Cette réservation a déjà commencé, elle ne s'annule plus.")

session.delete(reservation)
session.commit()
```

Le refus, ici, est une règle métier et non une absence. Une réservation dont le
début est passé ne s'annule plus : l'appelant reçoit un refus explicite, avec un
message qu'il peut afficher. La frontière retenue est le début de la réservation
lui-même, sans délai de prévenance ; c'est un choix de contrat, et il doit être
écrit quelque part, parce qu'un client a besoin de savoir à quelle heure il perd
le droit d'annuler.

Supprimer deux fois le même identifiant est un piège classique : le second appel
ne sait pas si le premier a abouti. Deux contrats possibles, et il faut en choisir
un. Répondre "inconnue" les deux fois dit la vérité sur l'état de la ressource ;
répondre "fait" dans les deux cas rend l'opération idempotente, au prix d'un
mensonge sur le premier appel. Ce qui ne se discute pas, c'est de faire les deux à
moitié.

### C. Supprimer un parent qui a des enfants

Une salle qui porte encore des réservations ne se supprime pas. Trois acteurs
décident du résultat, et les confondre est la source de la plupart des surprises.

- **La base** applique l'action déclarée sur la clé étrangère : `RESTRICT` refuse,
  `CASCADE` supprime en chaîne, `SET NULL` détache. Sans déclaration, elle
  applique son propre défaut, et ce défaut n'est pas le même d'un moteur à
  l'autre.
- **L'ORM** décide de ce qu'il envoie. Sans `passive_deletes`, il détache les
  enfants avant de supprimer le parent, en mettant leur clé étrangère à `NULL` :
  le `RESTRICT` de la base ne voit alors plus rien à protéger, et la suppression
  passe. `passive_deletes` à `"all"` lui dit de ne pas s'en mêler, et de laisser
  la base trancher.
- **Votre code** traduit le refus en réponse, comme il traduit un doublon.

La mécanique, mesurée : `session.delete()` sur une salle qui porte une réservation,
puis `commit`, lève une `IntegrityError` dont le message est `FOREIGN KEY
constraint failed`, et la salle est toujours en base après le `rollback`.

```python
salle = session.get(Salle, salle_id)
session.delete(salle)
try:
    session.commit()
except IntegrityError as erreur:
    session.rollback()
    raise ConflitDusage("Des réservations sont encore rattachées à cette salle") from erreur
```

Le message le dit, et c'est tout ce qu'une application peut faire de mieux dans ce
cas : le client doit d'abord traiter les réservations, puis revenir.

<a id="03-iv-filtres-tri-et-pagination"></a>

## IV. Filtres, tri et pagination

### A. Filtrer sur une colonne

`where()` prend une comparaison entre une colonne du modèle et une valeur Python.

```python
statement = select(Salle)
if capacite_min is not None:
    statement = statement.where(Salle.capacite >= capacite_min)
salles = session.exec(statement).all()
```

Le filtre ne s'applique que si la valeur est fournie. C'est ce qui distingue la
liste complète de celle des salles qui accueillent au moins douze personnes.

Une borne sur le nombre de lignes rendues n'est pas une décoration : sans elle,
un client peut demander un million de lignes, la base les lira toutes, et le
serveur les sérialisera toutes.

### B. Combiner plusieurs conditions

Deux `where()` successifs se combinent en ET.

```python
statement = select(Reservation).where(Reservation.salle_id == salle_id)

if apres is not None:
    statement = statement.where(Reservation.debut >= apres)
if avant is not None:
    statement = statement.where(Reservation.debut < avant)

reservations = session.exec(statement.order_by(Reservation.debut)).all()
```

Pour un OU, il faut le dire explicitement.

```python
from sqlalchemy import or_

statement = select(Reservation).where(
    or_(Reservation.salle_id == 1, Reservation.salle_id == 2)
)
```

Un `where()` oublié ne produit pas d'erreur : il produit des résultats trop
larges. Une lecture qui rend des lignes qu'elle ne devrait pas est plus difficile
à repérer qu'une lecture qui plante.

### C. Trier

`order_by()` prend une colonne, et l'ordre est croissant par défaut.

```python
from sqlalchemy import desc

statement = select(Salle).order_by(desc(Salle.capacite)).limit(20)
```

Le nom de la colonne ne vient jamais du client : il est traduit vers une colonne
connue, par un dictionnaire. Un `order_by` construit à partir d'une chaîne reçue
est une injection SQL par une autre porte.

```python
COLONNES_TRIABLES = {"nom": Salle.nom, "capacite": Salle.capacite}
colonne = COLONNES_TRIABLES.get(tri, Salle.nom)
```

Un tri sans `order_by()` n'a aucun ordre garanti. SQLite rend souvent les lignes
dans l'ordre d'insertion, ce qui donne l'illusion d'un tri : après une suppression,
ou sur une autre version du moteur, cet ordre peut changer sans prévenir. Une
pagination qui s'appuie sur un ordre non déclaré saute ou répète des lignes.

### D. Paginer sans deviner s'il reste des lignes

`offset` saute des lignes, `limit` en garde un nombre. Les deux vont ensemble, et
le tri doit être explicite.

Reste une question : comment savoir s'il existe une page suivante sans compter
toute la table ? On demande une ligne de plus que nécessaire, et on ne la rend
pas.

```python
def page_de_salles(session: Session, offset: int, limit: int) -> tuple[list[Salle], bool]:
    """Rend la page demandée, et indique s'il existe une suite."""
    statement = (
        select(Salle)
        .order_by(Salle.nom)
        .offset(offset)
        .limit(limit + 1)
    )
    lignes = list(session.exec(statement).all())
    a_une_suite = len(lignes) > limit
    return lignes[:limit], a_une_suite
```

Mesuré sur vingt-cinq salles et une page de dix : à `offset` 0 la fonction rend
dix lignes et annonce une suite ; à `offset` 20 elle en rend cinq et n'annonce
plus rien ; à `offset` 24 elle en rend une, sans suite. Le surcoût est d'une
ligne, et il évite une requête de comptage sur des tables qui grossissent. Compter
le total reste nécessaire si l'interface affiche un nombre de pages : c'est alors
une seconde requête, à écrire à part.

### E. Une liste vide est une réponse, pas une erreur

Un filtre qui ne retient rien rend une liste vide. Le refus "introuvable" est
réservé à une ressource nommée qui n'existe pas : la réservation 42 quand la ligne
42 n'est pas là, ou les réservations de la salle 42 quand la salle 42 n'est pas
là. Un client qui interroge une collection filtre un ensemble ; un ensemble vide
est un résultat.

La confusion coûte cher en pratique : une interface qui traite une liste vide
comme une erreur oblige chaque client à gérer un cas qui n'en est pas un, et
brouille la lecture des tableaux de bord.

<a id="03-v-doublons-et-absences"></a>

## V. Doublons et absences

### A. Absence : le code la décide

Une ligne absente ne lève aucune exception. `session.get()` rend `None`, une
requête rend une liste vide, et le code décide de la suite.

```python
reservation = session.get(Reservation, reservation_id)
if reservation is None:
    raise ValeurRefusee("Réservation inconnue")
```

Sans ce test, la suppression lèverait une `AttributeError` sur `None`, devenue une
erreur serveur. Une erreur serveur dit "mon programme a un défaut" ; ici, c'est
l'appelant qui vise une ressource inexistante. Le code de statut n'est pas un
détail de style : il décide qui va chercher la cause.

### B. Doublon et recouvrement : deux règles, pas une

La contrainte d'unicité de la section I.B refuse deux réservations de la même
salle au même début. Elle ne refuse pas deux réservations qui se recouvrent
partiellement : `10:00` et `10:30` sont deux débuts distincts, et la table les
accepte. Le recouvrement est donc une règle du code, appuyée sur une requête.

```python
def salle_libre(session: Session, salle_id: int, debut: datetime, fin: datetime) -> bool:
    """Deux plages se recouvrent si chacune commence avant que l'autre ne finisse."""
    statement = select(Reservation).where(
        Reservation.salle_id == salle_id,
        Reservation.debut < fin,
        Reservation.fin > debut,
    )
    return session.exec(statement).first() is None
```

La création complète, avec les trois refus qu'elle peut produire.

```python
salle = session.get(Salle, donnees.salle_id)
if salle is None:
    raise ValeurRefusee("Salle inconnue")

if donnees.effectif > salle.capacite:
    raise CapaciteDepassee(f"La salle {salle.nom} accueille au plus {salle.capacite} personnes.")

if not salle_libre(session, donnees.salle_id, donnees.debut, donnees.fin):
    raise SalleIndisponible("Cette salle est déjà réservée sur cette plage.")

reservation = Reservation.model_validate(donnees)
session.add(reservation)
try:
    session.commit()
except IntegrityError as erreur:
    session.rollback()
    raise SalleIndisponible("Cette salle est déjà réservée à cet instant.") from erreur
```

Trois gestes de la trappe, dans cet ordre.

1. **`rollback()` d'abord.** Après une erreur, la transaction est avortée côté
   base mais la session garde un état incohérent ; sans `rollback`, la session
   reste inutilisable pour la suite du travail, et l'erreur suivante sera
   incompréhensible (mesuré à l'exercice 3).
2. **Un refus de conflit ensuite.** Le conflit porte sur l'état de la base, pas
   sur la forme des données : une erreur de validation serait fausse, l'entrée est
   valide.
3. **`from erreur` pour finir.** La cause d'origine reste attachée à l'exception
   levée, ce qui la fait apparaître dans les journaux côté serveur sans la faire
   fuiter dans la réponse.

L'ordre des deux contrôles, capacité puis disponibilité, est un choix : une
demande qui violerait les deux règles reçoit le refus de capacité. Ce qui ne se
choisit pas, c'est de n'en écrire aucun des deux et de laisser la base refuser.

### C. Vérifier avant d'insérer ne suffit pas

On écrit souvent ceci :

```python
existe = session.exec(
    select(Reservation)
    .where(Reservation.salle_id == donnees.salle_id)
    .where(Reservation.debut == donnees.debut)
).first()

if existe is not None:
    raise SalleIndisponible("Cet instant est déjà réservé dans cette salle.")
```

Le message est plus précis, et c'est un vrai progrès pour l'utilisateur. Ce n'est
pas une garantie pour autant : entre le `SELECT` et l'`INSERT`, un autre travail
peut insérer la ligne. Deux clients simultanés passent tous les deux le test, et
l'un des deux `commit` échoue de toute façon.

La bonne combinaison est donc les deux, dans cet ordre d'importance :

- la **contrainte** de table, qui rend le doublon impossible quel que soit le
  chemin ;
- le **test préalable**, qui améliore le message quand il n'y a pas de course ;
- la **trappe `IntegrityError`**, qui rattrape la course quand elle a lieu.

### D. Les trois refus à ne pas confondre

| Situation | Code | Ce que l'appelant doit comprendre |
| --- | --- | --- |
| corps incomplet, type faux, champ hors bornes, plage inversée | `422` | sa charge utile est invalide, à corriger |
| identifiant inconnu dans l'adresse, salle visée absente | `404` | la ressource visée n'existe pas |
| corps valide, mais contredit l'état de la base | `409` | sa demande est correcte, le moment ne l'est pas |

Un exercice utile : pour chaque opération écrite, se demander lequel des trois
peut arriver. Une opération qui ne peut produire aucun des trois n'a pas encore
de contrat.

<a id="03-vi-requêtes-paramétrées-et-limites-de-l-orm"></a>

## VI. Requêtes paramétrées et limites de l'ORM

Une application qui range ses données dans des objets Python et les écrit dans une
base utilise un ORM (*Object-Relational Mapping*) : une couche qui traduit les
objets en lignes et les attributs en colonnes. Cette traduction rend le code
lisible, et elle cache des requêtes qu'il faut savoir lire.

### A. Ce que `where()` envoie réellement

`Reservation.demandeur == demandeur` ne produit pas un morceau de SQL :
l'expression construit un objet de requête, et la valeur voyage comme **paramètre
lié** : le pilote l'envoie séparément du texte SQL.

Cette propriété est ce qui vous protège de l'injection SQL (ou *SQL injection*),
la technique qui consiste à faire exécuter du SQL par une entrée utilisateur.
L'exemple porte sur `demandeur` : un identifiant entier ne transporte pas de
charge utile, un champ texte libre si. Comparez.

```python
# À ne jamais écrire
session.exec(text(f"SELECT * FROM reservation WHERE demandeur = '{demandeur}'"))

# La forme correcte, et la seule à employer
session.exec(select(Reservation).where(Reservation.demandeur == demandeur))
```

Avec la première ligne, une valeur comme `Camille' OR '1'='1` change le sens de la
requête. Avec la seconde, elle est comparée telle quelle, et ne trouve rien.

La même règle vaut pour un tri : un `order_by` ne prend pas le nom d'une colonne
reçu du client, il prend une colonne traduite depuis un paramètre, comme à la
section IV.C.

### B. Relations et chargement différé

La relation entre les deux tables est celle de la section I.B :
`Salle.reservations` et `Reservation.salle`, reliées par `back_populates`, la clé
étrangère du côté de la réservation. La navigation qui en résulte est commode à
l'écriture et coûteuse à l'exécution, parce qu'elle charge à la demande.

```python
# Vingt-trois réservations sur vingt-deux salles : vingt-trois requêtes
for reservation in session.exec(select(Reservation)).all():
    print(reservation.salle.nom)
```

C'est le problème dit du N+1 : une requête pour la liste, puis une par élément.
Mesuré, le compte dépend des données : vingt-trois réservations réparties sur
vingt-deux salles donnent vingt-trois requêtes, parce que la session se souvient
d'une salle déjà lue ; cent réservations sur cinq salles n'en donneraient que six.
Les données rendues sont justes, le coût ne l'est pas, et rien ne le signale.

La réponse consiste à demander les objets liés en même temps que la liste.

```python
from sqlalchemy.orm import selectinload

statement = select(Reservation).options(selectinload(Reservation.salle))
reservations = session.exec(statement).all()
```

`selectinload` émet une seconde requête qui charge toutes les salles concernées en
une fois. Mesuré sur le même jeu de données : deux requêtes, quel que soit le
nombre de lignes.

Le chargement différé se paie aussi en sortie de session : lire
`reservation.salle` sur un objet détaché, une fois la session fermée, lève une
erreur de chargement. C'est un symptôme utile : il indique presque toujours qu'un
objet a été rendu hors de la session qui l'a chargé.

### C. Ce que l'ORM ne fait pas

Un ORM écrit du SQL à votre place ; il ne le remplace pas. Quatre limites valent
d'être connues avant de le croire sur parole.

- **Il ne migre pas.** `create_all` crée les tables absentes. Renommer une
  colonne, changer un type, ajouter une contrainte sur une table pleine : c'est un
  travail de migration, hors de sa portée.
- **Il ne choisit pas d'index.** Une colonne filtrée en permanence sans index fait
  lire toute la table. Le modèle se déclare, l'index se décide en regardant les
  requêtes.
- **Il n'optimise pas vos boucles.** Une requête dans une boucle reste une requête
  dans une boucle. L'ORM rend l'écriture lisible, pas l'algorithme efficace.
- **Il ne rend pas les transactions gratuites.** Deux travaux simultanés qui
  lisent puis écrivent la même ligne se marchent dessus si rien ne les sérialise.
  C'est précisément ce que la contrainte d'unicité de la section V.B rattrape.

Le réflexe utile : lire la requête que l'ORM a réellement envoyée.
`create_engine(..., echo=True)` l'affiche dans la console, et c'est souvent la
première chose à faire quand une lecture est lente.

<a id="03-exercice"></a>

## Exercice

### Exercice 3 - Persister et interroger les réservations

On reprend le domaine de la section I : des salles, et des réservations qui les
visent. Le travail se fait dans un seul script, sur une base SQLite dans un
fichier temporaire.

Travail demandé.

1. Écrire les deux modèles de table `Salle` et `Reservation` de la section I.B,
   créer la base, et afficher l'ordre de création des tables.
2. Charger vingt-cinq salles nommées `Salle 01` à `Salle 25`, puis trois
   réservations : la salle 1 le 2026-12-14 de 10:00 à 11:00, la salle 1 le
   2026-12-14 de 14:00 à 16:00, la salle 2 le 2026-12-15 de 09:00 à 12:00. Toutes
   les dates portent leur décalage horaire.
3. Écrire `page_de_salles`, la fonction de pagination de la section IV.D, et
   l'appeler avec une page de dix à `offset` 0, 20 et 24. Afficher, pour chacune :
   le nombre de lignes rendues, l'annonce de suite, la première et la dernière
   salle.
4. Écrire `salle_libre`, la fonction de recouvrement de la section V.B, et
   l'interroger sur deux plages : le 2026-12-14 de 10:30 à 11:30 dans la salle 1,
   puis de 11:00 à 12:00. Expliquer les deux réponses.
5. Provoquer le doublon : insérer une réservation dans la salle 1 au
   2026-12-14 à 10:00, et citer l'erreur. Montrer ensuite ce qui se passe si
   l'on réutilise la session sans `rollback`, puis après `rollback`.
6. Ajouter vingt réservations, une par salle, de la salle 3 à la salle 22, puis
   compter les requêtes émises par la boucle de la section VI.B, sans
   `selectinload` et avec. Conclure en une phrase.
7. Bonus : provoquer la suppression de la salle 1, et expliquer qui refuse.

Auto-évaluation, à cocher avant de comparer :

- [ ] mes deux tables portent `table=True`, et les tables sont créées dans le bon
      ordre
- [ ] `PRAGMA foreign_keys=ON` est branché sur `connect`, à l'ouverture de chaque
      connexion
- [ ] ma pagination demande `limit + 1` lignes et n'en rend que `limit`
- [ ] mon tri de pagination est explicite
- [ ] `salle_libre` compare `debut < fin` et `fin > debut`, et rien d'autre
- [ ] après une `IntegrityError`, j'appelle `session.rollback()`
- [ ] je compte les requêtes avec un écouteur, pas à l'estime

<details>
<summary>Corrigé - Exercice 3</summary>

```python
# reservations.py
import tempfile
from datetime import datetime, timezone
from pathlib import Path

from pydantic import model_validator
from sqlalchemy import CheckConstraint, UniqueConstraint, event
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import selectinload
from sqlmodel import Field, Relationship, SQLModel, Session, create_engine, select


class SalleBase(SQLModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class Salle(SalleBase, table=True):
    id: int | None = Field(default=None, primary_key=True)

    reservations: list["Reservation"] = Relationship(
        back_populates="salle",
        passive_deletes="all",
    )

    __table_args__ = (
        CheckConstraint("length(nom) BETWEEN 1 AND 60", name="ck_salle_nom"),
        CheckConstraint("capacite BETWEEN 1 AND 500", name="ck_salle_capacite"),
    )


class ReservationBase(SQLModel):
    salle_id: int = Field(foreign_key="salle.id", ondelete="RESTRICT", gt=0)
    debut: datetime
    fin: datetime
    demandeur: str = Field(min_length=1, max_length=80)
    effectif: int = Field(ge=1)

    @model_validator(mode="after")
    def verifier_la_plage(self) -> "ReservationBase":
        """Exige un décalage horaire, et une fin postérieure au début."""
        if self.debut.tzinfo is None or self.fin.tzinfo is None:
            raise ValueError("un horodatage doit porter son décalage horaire")
        if self.fin <= self.debut:
            raise ValueError("la fin doit être postérieure au début")
        return self


class Reservation(ReservationBase, table=True):
    id: int | None = Field(default=None, primary_key=True)
    salle: Salle | None = Relationship(back_populates="reservations")

    __table_args__ = (
        UniqueConstraint("salle_id", "debut", name="uq_reservation_salle_debut"),
        CheckConstraint("fin > debut", name="ck_reservation_fin_apres_debut"),
        CheckConstraint("effectif >= 1", name="ck_reservation_effectif"),
    )


dossier = Path(tempfile.mkdtemp(prefix="reservations-"))
fichier = dossier / "dev.db"
engine = create_engine(f"sqlite:///{fichier}")

requetes = {"n": 0}


@event.listens_for(engine, "connect")
def active_les_cles_etrangeres(dbapi_connection, _record):
    """Active le contrôle des clés étrangères sur chaque connexion ouverte."""
    curseur = dbapi_connection.cursor()
    curseur.execute("PRAGMA foreign_keys=ON")
    curseur.close()


@event.listens_for(engine, "before_cursor_execute")
def compte_les_requetes(_conn, _cursor, _statement, _parameters, _context, _many):
    """Compte les ordres SQL envoyés à la base."""
    requetes["n"] += 1


SQLModel.metadata.create_all(engine)

print("ordre de création :", [table.name for table in SQLModel.metadata.sorted_tables])


def page_de_salles(session: Session, offset: int, limit: int) -> tuple[list[Salle], bool]:
    """Rend la page demandée, et indique s'il existe une suite."""
    statement = (
        select(Salle)
        .order_by(Salle.nom)
        .offset(offset)
        .limit(limit + 1)
    )
    lignes = list(session.exec(statement).all())
    a_une_suite = len(lignes) > limit
    return lignes[:limit], a_une_suite


def salle_libre(session: Session, salle_id: int, debut: datetime, fin: datetime) -> bool:
    """Deux plages se recouvrent si chacune commence avant que l'autre ne finisse."""
    statement = select(Reservation).where(
        Reservation.salle_id == salle_id,
        Reservation.debut < fin,
        Reservation.fin > debut,
    )
    return session.exec(statement).first() is None


with Session(engine) as session:
    session.add_all([
        Salle(nom=f"Salle {numero:02d}", capacite=4 + numero) for numero in range(1, 26)
    ])
    session.commit()
    print("salles en base :", len(session.exec(select(Salle)).all()))

    session.add_all([
        Reservation(salle_id=1, demandeur="Aline",
                    debut=datetime(2026, 12, 14, 10, 0, tzinfo=timezone.utc),
                    fin=datetime(2026, 12, 14, 11, 0, tzinfo=timezone.utc),
                    effectif=4),
        Reservation(salle_id=1, demandeur="Boris",
                    debut=datetime(2026, 12, 14, 14, 0, tzinfo=timezone.utc),
                    fin=datetime(2026, 12, 14, 16, 0, tzinfo=timezone.utc),
                    effectif=6),
        Reservation(salle_id=2, demandeur="Camille",
                    debut=datetime(2026, 12, 15, 9, 0, tzinfo=timezone.utc),
                    fin=datetime(2026, 12, 15, 12, 0, tzinfo=timezone.utc),
                    effectif=3),
    ])
    session.commit()
    print("réservations en base :", len(session.exec(select(Reservation)).all()))

    print()
    print("offset | lignes | suite | de            | a")
    for offset in (0, 20, 24):
        page, suite = page_de_salles(session, offset, 10)
        noms = [salle.nom for salle in page]
        debut, fin = (noms[0], noms[-1]) if noms else ("-", "-")
        print(f"{offset:>6} | {len(page):>6} | {str(suite):>5} | {debut:<13} | {fin}")

    print()
    print("10:30-11:30 dans la salle 1 :",
          salle_libre(session, 1,
                      datetime(2026, 12, 14, 10, 30, tzinfo=timezone.utc),
                      datetime(2026, 12, 14, 11, 30, tzinfo=timezone.utc)))
    print("11:00-12:00 dans la salle 1 :",
          salle_libre(session, 1,
                      datetime(2026, 12, 14, 11, 0, tzinfo=timezone.utc),
                      datetime(2026, 12, 14, 12, 0, tzinfo=timezone.utc)))

    print()
    doublon = Reservation(salle_id=1, demandeur="Danielle",
                          debut=datetime(2026, 12, 14, 10, 0, tzinfo=timezone.utc),
                          fin=datetime(2026, 12, 14, 11, 30, tzinfo=timezone.utc),
                          effectif=2)
    session.add(doublon)
    try:
        session.commit()
    except IntegrityError as erreur:
        print("refus :", erreur.orig)

    try:
        session.exec(select(Salle)).all()
    except Exception as erreur:  # noqa: BLE001
        print("lecture sans rollback :", type(erreur).__name__)

    session.rollback()
    print("après rollback :", len(session.exec(select(Salle)).all()), "salles lisibles")

    session.add_all([
        Reservation(salle_id=numero, demandeur=f"Groupe {numero}",
                    debut=datetime(2026, 12, 16, 9, 0, tzinfo=timezone.utc),
                    fin=datetime(2026, 12, 16, 10, 0, tzinfo=timezone.utc),
                    effectif=2)
        for numero in range(3, 23)
    ])
    session.commit()
    print("réservations en base :", len(session.exec(select(Reservation)).all()))

    requetes["n"] = 0
    for reservation in session.exec(select(Reservation)).all():
        reservation.salle.nom
    print("sans selectinload :", requetes["n"], "requêtes")

    requetes["n"] = 0
    statement = select(Reservation).options(selectinload(Reservation.salle))
    for reservation in session.exec(statement).all():
        reservation.salle.nom
    print("avec selectinload :", requetes["n"], "requêtes")

    try:
        session.delete(session.get(Salle, 1))
        session.commit()
    except IntegrityError as erreur:
        session.rollback()
        print("suppression de la salle 1 :", erreur.orig)
        print("salle toujours là :", session.get(Salle, 1) is not None)

fichier.unlink()
```

**Sortie mesurée.**

```text
ordre de création : ['salle', 'reservation']
salles en base : 25
réservations en base : 3

offset | lignes | suite | de            | a
     0 |     10 |  True | Salle 01      | Salle 10
    20 |      5 | False | Salle 21      | Salle 25
    24 |      1 | False | Salle 25      | Salle 25

10:30-11:30 dans la salle 1 : False
11:00-12:00 dans la salle 1 : True

refus : UNIQUE constraint failed: reservation.salle_id, reservation.debut
lecture sans rollback : PendingRollbackError
après rollback : 25 salles lisibles
réservations en base : 23
sans selectinload : 23 requêtes
avec selectinload : 2 requêtes
suppression de la salle 1 : FOREIGN KEY constraint failed
salle toujours là : True
```

**Question 3, la pagination.** `Salle 01` à `Salle 25` se trient dans l'ordre
alphabétique, qui est ici l'ordre des numéros puisque les noms sont sur deux
chiffres. À `offset` 24, il ne reste qu'une ligne : la fonction en demande deux,
n'en reçoit qu'une, et en déduit qu'il n'y a pas de suite. C'est le cas limite qui
casse les implémentations naïves, qui comparent le nombre reçu à `limit` sans
demander la ligne de trop.

**Question 4, les deux plages.** `10:30-11:30` recouvre la réservation de
`10:00-11:00` : `debut` (10:30) est antérieur à sa `fin` (11:00), et `fin`
(11:30) est postérieure à son `debut` (10:00). Les deux conditions sont vraies,
la fonction rend `False`. `11:00-12:00` ne recouvre rien : elle commence
exactement quand l'autre finit, et l'inégalité stricte `debut < fin` écarte le
cas. Une plage qui commence à l'instant où la précédente se termine est libre,
c'est un choix de contrat qu'il faut assumer explicitement.

**Question 5, le doublon.** La contrainte d'unicité porte sur `(salle_id, debut)` :
même salle, même début, la base refuse. Le second point est le plus utile en
pratique : **une session qui a reçu une `IntegrityError` ne répond plus**. Toute
lecture suivante lève `PendingRollbackError`, et son message dit quoi faire :
`first issue Session.rollback()`. Sans ce `rollback`, la suite du travail échoue,
et l'erreur affichée n'est plus celle du doublon.

**Question 6, le N+1.** Vingt-trois réservations sur vingt-deux salles : la
boucle émet vingt-trois requêtes, une par réservation plus celle de la liste,
parce qu'aucune salle n'est lue deux fois. Avec `selectinload`, deux requêtes, quel
que soit le nombre de lignes. La conclusion, en une phrase : **la navigation sur
une relation coûte une requête par objet, et `selectinload` la ramène à une
seule.**

**Question 7, la suppression.** C'est la base qui refuse, parce que
`passive_deletes="all"` a laissé l'ORM hors du coup et que la clé étrangère porte
`RESTRICT`. Si la relation n'avait pas ce levier, l'ORM aurait mis `salle_id` à
`NULL` avant de supprimer, et le `RESTRICT` n'aurait rien vu à protéger : la
réservation aurait survécu, orpheline, et la salle aurait disparu. Le message
d'erreur vaut d'être lu une fois : `FOREIGN KEY constraint failed`, sans nom de
table.

**Ce que l'exercice enseigne.** Le CRUD lui-même est court. Ce qui prend du temps,
c'est ce qui l'entoure : la borne de pagination, la condition de recouvrement, le
`rollback` après un refus, et le comptage des requêtes. Ce sont les quatre
endroits où une application qui marche en démonstration casse en production.

</details>

---

[← Chapitre précédent](02-sqlmodel-tables-et-relations.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)
