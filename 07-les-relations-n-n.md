[← Chapitre précédent](06-update-and-delete.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-transactions.md)

# 07 - Les relations N..N

## Objectifs

Une clé étrangère est une colonne : une valeur, donc une ligne visée, donc un
seul parent, et plusieurs enfants possibles. C'est une relation un-à-plusieurs, et
la mécanique n'écrit rien d'autre. Le jour où les deux côtés sont plusieurs, la
colonne ne suffit plus.

Ce chapitre en tire la conséquence : une salle porte plusieurs équipements, un
équipement équipe plusieurs salles, donc le N..N se découpe en deux
un-à-plusieurs, avec une table au milieu. On la crée, on la remplit, on la
traverse dans les deux sens. Un aparté termine sur le un-à-un, qui ressemble au
un-à-plusieurs à une contrainte près.

À l'issue de ce chapitre, vous serez capable de :

- expliquer pourquoi une clé étrangère ne peut pas écrire un plusieurs-à-plusieurs ;
- créer une table de liaison, sa clé primaire composée et ses colonnes
  obligatoires ;
- poser les clés étrangères après la création des tables, sous un nom qu'on
  retrouve, et remplir la liaison sans doublon ;
- la lire dans les deux sens, une jointure par saut, et distinguer le un-à-un du
  un-à-plusieurs.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [Le schéma que l'on met en place](#07-le-schema-que-l-on-met-en-place)
- [I. Pourquoi une troisième table](#07-i-pourquoi-une-troisieme-table)
- [II. Remplir la liaison](#07-ii-remplir-la-liaison)
- [Aparté - le One to One](#07-aparte-le-one-to-one)
- [Le TD 06](#07-le-td-06)
- [Correction - Une liaison, écrite en SQLModel](#07-correction-une-liaison-ecrite-en-sqlmodel)
- [Ce qu'il faut retenir](#07-ce-qu-il-faut-retenir)

<a id="07-le-schema-que-l-on-met-en-place"></a>

## Le schéma que l'on met en place

![Salle, réservation et équipement, reliés par la table de liaison](assets/deck/schema-nn.svg)

- Une salle accueille plusieurs réservations, une réservation ne vise qu'une
  salle : le 1..N est déjà en place.
- Une salle porte plusieurs équipements, un équipement équipe plusieurs salles :
  c'est le N..N.
- `salle_equipement` ne porte aucune donnée propre, seulement ses deux références.

Le schéma du cours gagne `equipement` et `salle_equipement`, puis `facture` dans
l'aparté. Les salles du jeu portent les numéros 1, 2 et 3, soit A101, B204 et
A102.

<a id="07-i-pourquoi-une-troisieme-table"></a>

## I. Pourquoi une troisième table

### A. Ce qu'une clé étrangère sait écrire

Une colonne ne contient qu'une valeur, qui désigne une ligne d'une autre table, et
plusieurs lignes peuvent désigner la même. C'est une relation un-à-plusieurs, jamais
l'inverse : plusieurs enfants pour un parent, pas plusieurs parents pour un enfant.

L'essayer dans les deux sens le montre. Une colonne vers un équipement dans `salle`
donnerait un équipement par salle ; une colonne vers une salle dans `equipement`
donnerait une salle par projecteur. Les deux phrases sont fausses ici.

La tentation tient alors dans une colonne unique :

```sql
CREATE TABLE salle (
  ...
  equipements VARCHAR(200)   -- 'projecteur, tableau blanc'
);
```

Elle rend service une journée, puis se paie trois fois.

- Une liste dans une case : chercher un projecteur demande `LIKE '%projecteur%'`,
  qui trouve aussi le projecteur portable.
- Aucune contrainte : trois fois le même nom, ou une faute de frappe, passent sans
  un mot.
- Retirer un équipement oblige à réécrire la chaîne, et la longueur finira par
  manquer.

Le découpage est mécanique : deux un-à-plusieurs, et une table au milieu, qui est
le côté plusieurs des deux. Une salle a plusieurs lignes de liaison, une ligne vise
une salle ; un équipement a plusieurs lignes, une ligne vise un équipement. Le N..N
a disparu.

### B. La table de liaison

```sql
CREATE TABLE equipement (
  id  INT PRIMARY KEY,
  nom VARCHAR(80) NOT NULL
);

CREATE TABLE salle_equipement (
  salle_id      INT NOT NULL,
  equipement_id INT NOT NULL,
  PRIMARY KEY (salle_id, equipement_id)
);
```

La clé primaire porte sur les deux colonnes à la fois : `(1, 1)` et `(1, 2)`
cohabitent, `(1, 1)` deux fois non.

La table ne porte rien d'autre : ni nom, ni date, ni quantité. Elle ne décrit pas
un objet, elle constate un fait. Les deux colonnes sont `NOT NULL`, sans quoi une
ligne à moitié renseignée ne relierait rien.

Si la liaison portait une donnée propre, une date d'installation, elle deviendrait
une entité : un identifiant à elle, et la paire plus unique.

### C. Les clés étrangères, après la table

Les deux tables ci-dessus ont été créées sans clé étrangère, et la base les a
acceptées. Une contrainte n'est pas un morceau de la table : c'est un objet de la
base, posé après coup.

```sql
ALTER TABLE salle_equipement
  ADD CONSTRAINT fk_se_salle
  FOREIGN KEY (salle_id) REFERENCES salle(id);

ALTER TABLE salle_equipement
  ADD CONSTRAINT fk_se_equipement
  FOREIGN KEY (equipement_id) REFERENCES equipement(id);
```

Chacune fait un des deux un-à-plusieurs : après la première, `salle_id` ne peut
plus désigner une salle absente ; après la seconde, `equipement_id` non plus. Deux
clés étrangères, et le N..N est décrit.

Le nom compte : c'est lui que la base emploie quand elle refuse une écriture, et
lui qu'on passe à `DROP FOREIGN KEY` pour retirer la contrainte.

L'effet se voit aussi à la suppression : un équipement qu'une salle utilise ne se
supprime plus, le défaut étant `RESTRICT`. Et sur sqlite, l'ajout d'une contrainte
par `ALTER TABLE` est refusé : la clé étrangère s'écrit dans le `CREATE TABLE`. Le
cours travaille sur MariaDB.

<a id="07-ii-remplir-la-liaison"></a>

## II. Remplir la liaison

### A. Une paire, pas une entité

```sql
INSERT INTO equipement (id, nom) VALUES
  (1, 'projecteur'), (2, 'tableau blanc'), (3, 'visioconférence');

INSERT INTO salle_equipement (salle_id, equipement_id) VALUES
  (1, 1), (1, 2), (2, 1), (3, 3);
```

Quatre paires : A101 a un projecteur et un tableau blanc, B204 un projecteur, A102
la visioconférence. Le projecteur porte le numéro 1 dans deux salles, la salle 1
porte deux lignes : le plusieurs est des deux côtés, et il ne se voit que dans la
table du milieu.

Réinsérer `(1, 1)` est refusé par la clé primaire. Le refus est le seul signal :
aucune colonne ne prévient qu'un projecteur est déjà installé en A101.

### B. Lire à travers la liaison

```sql
SELECT s.nom AS salle, e.nom AS equipement
FROM salle AS s
JOIN salle_equipement AS se ON se.salle_id = s.id
JOIN equipement AS e ON e.id = se.equipement_id
ORDER BY s.nom;
```

| salle | equipement |
| --- | --- |
| A101 | projecteur |
| A101 | tableau blanc |
| A102 | visioconférence |
| B204 | projecteur |

Quatre lignes pour trois salles : une par paire, et non un doublon.

La table de liaison se joint comme une autre ; le moteur ne voit que deux clés
étrangères suivies l'une après l'autre.

Le sens inverse demande un autre filtre, pas une autre requête : `WHERE e.id = 1`
donne les salles équipées d'un projecteur, et l'ordre des `JOIN` ne change rien.

Une salle sans équipement ne sort pas d'une jointure interne ; c'est un `LEFT JOIN`
qui la garde, avec un `NULL` en face.

<a id="07-aparte-le-one-to-one"></a>

## Aparté - le One to One

Une réservation a au plus une facture, une facture appartient à une seule
réservation : les deux côtés sont un, et aucune troisième table n'est nécessaire.

```sql
CREATE TABLE facture (
  id             INT PRIMARY KEY,
  montant        DECIMAL(8,2) NOT NULL,
  reservation_id INT NOT NULL UNIQUE,
  CONSTRAINT fk_facture_reservation
    FOREIGN KEY (reservation_id) REFERENCES reservation(id)
);
```

La mécanique est celle du un-à-plusieurs, plus un `UNIQUE` sur la clé étrangère :
c'est lui qui limite à une, sans quoi la clé autoriserait plusieurs factures pour
la même réservation.

Deux contraintes, deux travaux : `NOT NULL` exige une réservation, `UNIQUE`
limite le nombre. Deux refus en découlent, et se vérifient en les provoquant ;
s'y ajoute une variante de schéma, où le doublon devient impossible par
construction, sans qu'aucun refus n'ait à se produire.

- Une deuxième facture sur la même réservation, refusée par l'`UNIQUE`.
- Une facture sans réservation, refusée par le `NOT NULL`.
- Dans la variante sans `id`, où `reservation_id` devient la clé primaire, la
  colonne `id` disparaît et le doublon devient impossible par construction.

Retirez `UNIQUE`, et le schéma accepte deux factures pour une réservation sans rien
dire. C'est la contrainte qui porte la règle du métier, pas la clé étrangère.

<a id="07-le-td-06"></a>

## Le TD 06

[TD 06 - Créer et interroger une relation N..N](TD/TD-06-les-relations-n-n.md)

Le TD reprend le travail sur la discothèque : albums et artistes au lieu de salles
et d'équipements. Rien n'y change de nature, tout y change de noms, ce qui est le
test.

Vous y créez la liaison, posez ses deux clés étrangères après coup, la remplissez
de six paires, la lisez dans les deux sens, puis l'écrivez en SQLModel.

<a id="07-correction-une-liaison-ecrite-en-sqlmodel"></a>

## Correction - Une liaison, écrite en SQLModel

Un modèle de table ordinaire, avec deux clés primaires.

```python
class AlbumArtiste(SQLModel, table=True):
    album_id: int = Field(foreign_key="album.id", primary_key=True)
    artiste_id: int = Field(foreign_key="artiste.id", primary_key=True)
```

Deux `primary_key=True` font la clé composée : c'est le
`PRIMARY KEY (album_id, artiste_id)` du SQL, écrit en attributs. Les `foreign_key`
nomment une table et une colonne, séparées par un point.

La lecture joint la liaison deux fois, une par saut.

```python
select(Album, Artiste)
    .join(AlbumArtiste, AlbumArtiste.album_id == Album.id)
    .join(Artiste, Artiste.id == AlbumArtiste.artiste_id)
```

`select(Album, Artiste)` demande deux objets par ligne : la session rend des
couples, qu'on déballe en `for album, artiste in lignes`. Chaque `.join` porte son
`ON` en second argument.

`Relationship(link_model=...)` évite ces jointures et permet de naviguer en Python ;
la version ci-dessus reste celle qui montre le SQL produit.

<a id="07-ce-qu-il-faut-retenir"></a>

## Ce qu'il faut retenir

- Une clé étrangère n'écrit qu'une relation un-à-plusieurs : une colonne, une
  valeur, un parent.
- Un plusieurs-à-plusieurs se découpe en deux un-à-plusieurs, avec une table de
  liaison au milieu.
- La clé primaire d'une liaison est composée des deux clés étrangères : la paire
  est unique par construction.
- Une contrainte se pose après coup, se nomme, et se retrouve par son nom.
- Lire un N..N coûte une jointure par saut et rend une ligne par paire, pas une
  ligne par entité.
- Le un-à-un est un un-à-plusieurs avec `UNIQUE` sur la clé étrangère ; `NOT NULL`
  et `UNIQUE` y font deux travaux distincts.

---

[← Chapitre précédent](06-update-and-delete.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-transactions.md)
