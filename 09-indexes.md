[← Chapitre précédent](08-transactions.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)

# 09 - Indexes

## Objectifs

Une requête lente est rarement une requête mal écrite. C'est presque toujours une
requête qui lit beaucoup de lignes pour en rendre trois.

Entre la table de mille lignes d'un exercice et celle d'un million de lignes en
production, le même `SELECT` passe de l'instant à la seconde, et la cause tient
souvent en un objet que personne n'a déclaré : l'index.

Ce chapitre dit ce qu'un index contient, ce qu'il fait gagner, ce qu'il coûte, et
comment lire le coût d'une requête en ordre de grandeur.

À l'issue de ce chapitre, vous serez capable de :

- dire ce qu'un index contient et pourquoi il est trié ;
- expliquer la recherche dichotomique et ses comparaisons ;
- nommer la complexité d'une lecture, et la distinguer d'une durée ;
- décider quoi indexer, et quoi laisser sans index ;
- reconnaître, dans une jointure, le travail que l'index supprime.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. L'index](#09-i-l-index)
- [II. La complexité, ce que coûte une requête](#09-ii-la-complexite-ce-que-coute-une-requete)
- [III. Joindre, avec ou sans index](#09-iii-joindre-avec-ou-sans-index)
- [Ce qu'il faut retenir](#09-ce-qu-il-faut-retenir)

<a id="09-i-l-index"></a>

## I. L'index

### A. Une liste triée à côté de la table

Un **index** est une structure annexe que la base tient à jour : elle range les
valeurs d'une colonne dans l'ordre, et garde avec chacune de quoi retrouver sa
ligne.

La clé primaire est indexée d'office. Sur une autre colonne, `nom` ici, l'index
est une décision : rien ne l'ajoute à votre place.

    CREATE INDEX idx_salle_nom ON salle (nom);

![Un index sur la colonne nom, trié, doublant la table salle](assets/deck/index.svg)

- Chercher une salle par son nom parcourt cette liste courte, pas les lignes de la
  table.
- La liste est triée, et c'est ce qui la rend rapide à interroger : une liste en
  désordre ne se cherche pas de la même façon.
- Chaque entrée garde la valeur et de quoi désigner la ligne : sous InnoDB, la
  valeur de la clé primaire, ce qui explique qu'une clé primaire large alourdisse
  tous les index secondaires.
- Le poids suit le type. Un `INT` pèse 4 octets et se compare en un coup ; un
  `VARCHAR(80)` en occupe jusqu'à 80 en `latin1`, jusqu'à 320 en `utf8mb4`, où un
  caractère peut en demander quatre.
- Un index se met à jour à chaque `INSERT`, `UPDATE` et `DELETE`.

### B. La recherche dichotomique

Une liste triée ne se parcourt pas depuis le début. Elle s'ouvre au milieu.

La **recherche dichotomique** compare la valeur cherchée à l'entrée du milieu,
garde la moitié qui peut la contenir, écarte l'autre. Chaque comparaison divise
par deux ce qui reste.

![La dichotomie sur huit valeurs triées : trois comparaisons au pire](assets/deck/dichotomie.svg)

- Huit valeurs : trois comparaisons au pire, huit valant deux puissance trois.
- Un million de valeurs : vingt, deux puissance vingt dépassant déjà le million.
- Le balayage des mêmes lignes en demande un million : une comparaison par ligne.
- Sur une liste non triée, la dichotomie ne peut pas conclure : elle ne sait pas
  de quel côté chercher.

Deux conditions, donc : la liste triée, et la comparaison portant sur la valeur
telle qu'elle est rangée. Un index tient les deux, en se maintenant trié à chaque
écriture. C'est ce maintien que la suite met en face de son prix.

<a id="09-ii-la-complexite-ce-que-coute-une-requete"></a>

## II. La complexité, ce que coûte une requête

### A. L'ordre de grandeur, pas la durée

La **complexité** dit comment le travail grandit avec le volume, non en combien de
secondes. Une durée dépend de la machine, du cache, du disque, de la charge ; la
complexité ne dépend que de la taille.

On l'écrit `O(...)`, qui se lit "de l'ordre de" : l'allure de la croissance, le
facteur constant mis de côté.

| Coût | Ce que fait la base | Pour un million de lignes |
| --- | --- | --- |
| `O(1)` | une entrée trouvée d'un coup | 1 opération |
| `O(log n)` | dichotomie sur une liste triée | 20 comparaisons |
| `O(n)` | toute la table lue | 1 000 000 de lignes |
| `O(n²)` | chaque ligne contre chaque ligne | 1 000 milliards de paires |

Une requête acceptable sur mille lignes devient donc inutilisable sur un million :
`O(n)` ne change pas de nature en changeant d'échelle, il change de durée, tandis
que `O(log n)` reste à une vingtaine de pas quand la table est multipliée par
mille.

D'où une phrase à ne plus écrire seule : "deux secondes" ne dit rien. "Deux
secondes pour un million de lignes" dit quelque chose.

Une requête dont la colonne filtrée n'a pas d'index est lue en `O(n)`, par
balayage complet, et rien ne le signale. C'est la cause la plus fréquente d'une
lenteur qu'on attribue au réseau.

### B. Les index ne sont pas gratuits

Un index s'écrit, se stocke et se maintient. Trois coûts, tous payés à l'écriture.

![La donnée écrite deux fois : la table, et la copie triée que chaque écriture met à jour](assets/deck/index-cout.svg)

- **De la place** : la colonne est écrite une seconde fois, avec de quoi désigner
  chaque ligne.
- **De l'écriture** : chaque `INSERT`, `UPDATE` et `DELETE` met à jour tous les
  index de la table. Une table à cinq index écrit six fois.
- **De l'entretien** : un index se fragmente, et sa reconstruction se planifie au
  lieu de se subir.

La règle tient en une phrase : on indexe ce qu'on filtre, ce qu'on trie et ce
qu'on joint, jamais tout.

- Sur `reservation`, `salle_id` et `debut` sont les deux candidats utiles : on
  joint sur l'un, on filtre et on trie sur l'autre.
- `id` n'a pas besoin du sien : la clé primaire est déjà indexée.
- Une colonne à deux valeurs, booléen ou statut, se prête mal à un index : la base
  ne diviserait le travail que par deux, et lit souvent la table.
- `LIKE '%A101'` ne peut pas descendre un index, le joker en tête empêchant de
  savoir par où commencer. `LIKE 'A101%'` le peut.

Rien de cela ne se devine depuis le code. `EXPLAIN`, placé devant une requête,
affiche le plan retenu et le nombre de lignes attendu : c'est là qu'on vérifie si
l'index existe et s'il sert.

<a id="09-iii-joindre-avec-ou-sans-index"></a>

## III. Joindre, avec ou sans index

Joindre, c'est, pour chaque ligne d'une table, aller chercher la ligne
correspondante dans l'autre. Sans index sur `salle_id`, la base n'a aucun
chemin direct entre une réservation et sa salle : elle confronte chaque
réservation à chaque salle, faute de pouvoir les rapprocher par un index.

    SELECT r.debut, s.nom
    FROM reservation r
    JOIN salle s ON s.id = r.salle_id;

Pour chaque réservation, il faut trouver la salle dont l'`id` vaut
`r.salle_id`. Ce côté ne demande rien : `salle.id` est une clé primaire, donc
indexée d'office. C'est la clé étrangère qui décide du sens dans lequel la base
travaille, et c'est `salle_id`, dans `reservation`, qui manque de son index.

![Le travail d'une jointure sans index sur `salle_id`](assets/deck/jointure-sans-index.svg)

| Cas | Ce que fait la base | Pour 10 000 réservations et 1 000 salles |
| --- | --- | --- |
| `salle_id` sans index | la base confronte chaque réservation à chaque salle, sans chemin direct entre les deux | 10 000 000 de comparaisons |
| `salle_id` indexé | la base parcourt les 10 000 réservations et descend l'index de la clé primaire de `salle` | 100 000 comparaisons |

Le résultat est identique au ligne près. Ce qui change est le travail fourni, donc
la durée. Le rapport entre les deux plans est de l'ordre de cent sur le
volume du modèle du deck, 10 000 réservations pour 1 000 salles : ce n'est pas
une constante, un autre volume le déplace.

Deux conséquences.

- L'écart ne se voit pas sur un jeu de démonstration : dix réservations sur cinq
  salles répondent vite dans les deux cas, et la requête part en production avec
  le défaut.
- Il se corrige sans toucher au `SELECT` : c'est l'index qui manque, et il
  s'ajoute à côté de la table.

Il reste une étape à ce cours. Le TP-01 demande d'écrire à la main le socle
persistant du domaine, salles et réservations, avec le schéma complet et ses
contraintes, l'amorçage des données, puis un script qui exécute les sept gestes du
cours sur cette base, `verifie.py` au vert.

<a id="09-ce-qu-il-faut-retenir"></a>

## Ce qu'il faut retenir

- Un index est une copie triée d'une colonne, avec de quoi retrouver chaque ligne.
- Sa recherche est dichotomique : chaque comparaison écarte la moitié du reste,
  vingt suffisent pour un million de valeurs.
- La complexité décrit la croissance du travail, pas une durée ; sans son volume,
  un temps ne dit rien.
- Un index se paie en place et en écriture : on indexe ce qu'on filtre, trie et
  joint, jamais tout.
- Une jointure sans index relit la table jointe pour chaque ligne ; avec index,
  elle y descend. L'écart est un ordre de grandeur.

---

[← Chapitre précédent](08-transactions.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)
