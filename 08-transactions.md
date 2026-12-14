[← Chapitre précédent](07-les-relations-n-n.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-indexes.md)

# 08 - Transactions

## Objectifs

Une requête isolée échoue proprement : elle est refusée, la base n'a pas bougé. Deux requêtes liées, non. La première passe, la seconde est refusée ou n'arrive jamais, et la base reste à mi-chemin avec des données que le métier ne reconnaît plus.

Ce chapitre traite ce moment précis, et les quatre garanties qu'un serveur de bases de données met derrière.

À l'issue de ce chapitre, vous serez capable de :

- ouvrir une transaction, la valider ou l'annuler ;
- dire ce qu'une transaction protège, et ce qu'elle ne protège pas ;
- illustrer chacun des quatre noms que le vocabulaire associe à une transaction ;
- reconnaître en SQLModel que la session est la transaction, et que sortir sans `commit` n'écrit rien.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. La transaction](#08-i-la-transaction)
- [II. ACID](#08-ii-acid)
- [Le TD 07](#08-le-td-07)
- [Correction - Une transaction, écrite en SQLModel](#08-correction-une-transaction-ecrite-en-sqlmodel)
- [Ce qu'il faut retenir](#08-ce-qu-il-faut-retenir)

<a id="08-i-la-transaction"></a>

## I. La transaction

### A. Ouvrir, valider, annuler

Une transaction est un bloc d'écritures que le serveur traite comme un tout, avec une seule sortie possible : le bloc entier, ou rien.

    START TRANSACTION;
    UPDATE salle SET places = places - 2 WHERE id = 1;
    UPDATE salle SET places = places + 2 WHERE id = 2;
    COMMIT;   -- ou ROLLBACK;

`START TRANSACTION` ouvre le bloc. Le serveur cesse alors de valider chaque requête pour son propre compte : les deux `UPDATE` s'accumulent, invisibles des autres connexions, jusqu'au mot de la fin.

- `COMMIT` valide : tout ce que le bloc a fait devient définitif et visible des autres connexions.
- `ROLLBACK` annule : la base revient à l'état d'avant `START TRANSACTION`, et aucune ligne n'a été écrite. Une chose n'est pourtant pas rendue : un identifiant `AUTO_INCREMENT` consommé pendant l'essai est perdu, et le suivant sera plus grand.

Il n'y a pas de troisième sortie. Fermer la connexion sans avoir rien décidé vaut une annulation : le serveur défait ce qui était en attente, sans rien laisser derrière.

Sans `START TRANSACTION`, le serveur ouvre une transaction par lui-même, le temps d'une requête. C'est le mode autocommit, et c'est le réglage par défaut. Chaque écriture y est validée dès qu'elle a répondu, ce qui rend le filet inopérant pour une série qui doit tenir ensemble.

### B. Ce qu'une transaction protège

Le cas d'usage est un déplacement. Deux places passent d'une salle à une autre : deux `UPDATE`, dont la somme doit rester constante.

    UPDATE salle SET places = places - 2 WHERE id = 1;
    UPDATE salle SET places = places + 2 WHERE id = 2;

Si le programme s'interrompt entre les deux, la première écriture tient et
la seconde n'a jamais lieu. Personne n'a rien refusé, aucune contrainte n'est
violée, et la base est pourtant fausse : des places se sont évaporées et
aucune autre ne les a reçues. Une transaction enferme les deux écritures pour
que cet incident ne puisse pas laisser un demi-état.

Ce qu'elle ne protège pas mérite d'être dit tout de suite, parce que le mot rassure plus qu'il ne devrait.

- Une contrainte violée par une seule requête est refusée par la base, transaction ou pas : elle n'a pas besoin de ce filet.
- Une erreur de logique passe : une transaction valide très bien un débit sans crédit, si le code l'écrit ainsi.
- Deux transactions concurrentes qui se marchent dessus ne sont pas réglées par le bloc, mais par le choix d'un niveau d'isolation.

> Une transaction ne rend pas le code juste. Elle garantit qu'une série d'écritures ne laisse pas la base à moitié faite quand quelque chose s'interrompt.

<a id="08-ii-acid"></a>

## II. ACID

Le sigle ACID attache quatre noms à ces garanties : Atomicité, Cohérence, Isolation, Durabilité. On les retient par l'incident que chacun empêche, et non en récitant l'acronyme.

### A. Atomicité

Le bloc est l'unité, et l'unité ne se coupe pas. Si l'une des écritures est refusée, celles qui la précèdent sont défaites avec elle : la base ne garde rien d'un travail interrompu, quel que soit le nombre de requêtes déjà passées.

Dans l'exemple des deux salles, un refus sur le second `UPDATE` laisse le premier sans effet. C'est la garantie qui manque le plus visiblement quand on écrit une série de requêtes à la main, sans rien pour les tenir.

### B. Cohérence

Ce qui entre respecte les règles que le schéma déclare : clé étrangère existante, valeur unique, `NOT NULL` tenu, `CHECK` satisfait. Une transaction ne peut pas laisser une de ces règles violée dans les données.

La portée exacte du mot compte, et c'est là qu'on se trompe. La cohérence
porte sur les règles déclarées, pas sur le sens métier. Un album enregistré
avec une seule piste alors qu'il en attend deux est parfaitement cohérent :
aucune contrainte n'est violée, et pourtant les données sont fausses. Le TD 07
fabrique exactement ce cas, et il faut savoir le nommer.

### C. Isolation

Deux transactions simultanées ne se voient pas à moitié faites. Celle qui lit pendant que l'autre écrit travaille sur un état stable, et jamais sur le milieu d'un bloc en cours.

Le niveau d'isolation décide de ce que la lecture tolère. Le défaut d'InnoDB,
le moteur des tables MariaDB, est `REPEATABLE READ` : une transaction relit
les mêmes lignes sans changer d'avis en cours de route. Descendre à
`READ COMMITTED` accepte de voir les validations des autres au fil de la
session, et se choisit en connaissance de cause.

### D. Durabilité

Un `COMMIT` qui a répondu est écrit. Le serveur consigne le changement dans un journal avant de rendre la main, de sorte qu'une coupure survenue juste après ne le perde pas.

La durabilité va jusqu'à la panne du serveur, pas jusqu'à la perte du disque. Ce dernier cas relève de la sauvegarde, et un journal de transactions ne remplace pas une copie de la base.

> Une transaction qui n'a pas commité n'a rien écrit. Une qui a commité a écrit, même si le serveur tombe juste après.

<a id="08-le-td-07"></a>

## Le TD 07

Le TD met le chapitre à l'épreuve sur un album et ses deux pistes, écrits trois fois : validés, annulés, puis interrompus en cours de route. Trois états de base différents pour des instructions presque identiques, et la seule façon de distinguer une transaction d'un simple enchaînement de requêtes.

[TD 07 - Les transactions](TD/TD-07-les-transactions.md)

<a id="08-correction-une-transaction-ecrite-en-sqlmodel"></a>

## Correction - Une transaction, écrite en SQLModel

La même chose en Python, et sans une ligne de `START TRANSACTION` :

    with Session(engine) as session:
        album = Album(titre="Time Out", annee=1959)
        session.add(album)
        session.flush()
        session.add(Piste(titre="Take Five", duree=324, album_id=album.id))
        session.commit()

La session est la transaction. Elle s'ouvre à l'entrée du bloc, et c'est le serveur qui tient ce bloc ouvert jusqu'à ce qu'on tranche.

- Sortir du `with` sans `commit` annule : le `rollback` est implicite, et rien n'a été écrit.
- Chaque `commit` referme une transaction et en ouvre une autre, ce qui suit n'appartient plus à la même.
- `flush` envoie le SQL sans valider. C'est lui qui attribue `album.id`, dont la piste a besoin pour sa clé étrangère, avant que le bloc ne soit validé.

<a id="08-ce-qu-il-faut-retenir"></a>

## Ce qu'il faut retenir

- Une transaction est un bloc d'écritures qui réussit entier ou pas du tout.
- `START TRANSACTION` ouvre, `COMMIT` valide, `ROLLBACK` annule. Il n'y a pas d'autre sortie, et fermer la connexion sans trancher annule.
- En autocommit, chaque requête est sa propre transaction : une série n'est plus protégée.
- Atomicité, une écriture sur deux ne peut pas rester. Cohérence, une contrainte violée n'entre pas. Isolation, on ne lit pas un bloc à moitié fait. Durabilité, un `COMMIT` qui a répondu survit à la coupure.
- La cohérence porte sur les règles déclarées, pas sur le sens métier.
- Une session SQLModel est une transaction. `commit` valide, sortir du `with` sans `commit` n'écrit rien.

---

[← Chapitre précédent](07-les-relations-n-n.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-indexes.md)
