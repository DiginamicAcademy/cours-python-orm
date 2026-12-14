[← Chapitre précédent](../01-la-base-et-ses-reglages.md) · [Sommaire](../Readme.md) · [TD suivant →](TD-02-creer-deux-tables-et-les-remplir.md)

# TD-01 - Connexion à la base

> **Nature :** mise en route, en autonomie · **Code :** SQL puis Python · **Livrable :** un dossier `td01/` et quatre lignes de compte rendu

## Objectifs

Ce TD ne vous demande pas encore d'écrire du SQL utile. Il vous demande de prouver que vous atteignez la base, que vous savez où vous êtes quand vous y êtes, et que votre code sait s'y connecter sans écrire un mot de passe dans un fichier.

À l'issue de ce TD, vous serez capable de :

- démarrer l'environnement fourni et vérifier qu'il est prêt, plutôt que de l'espérer ;
- ouvrir une session SQL dans le conteneur avec le compte applicatif ;
- nommer ce que vous voyez : quel serveur, quel compte, quelle base, quels droits ;
- sortir la chaîne de connexion du code et la mettre dans un fichier ignoré par git ;
- construire un moteur de connexion et prouver qu'il atteint réellement la base.

> 📖 Vocabulaire et acronymes : [glossaire du cours](../A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le contexte et le livrable](#td-01-i-le-contexte-et-le-livrable)
- [II. Étape A - Monter l'environnement](#td-01-ii-etape-a-monter-l-environnement)
- [III. Étape B - Entrer dans le serveur](#td-01-iii-etape-b-entrer-dans-le-serveur)
- [IV. Étape C - Situer la session](#td-01-iv-etape-c-situer-la-session)
- [V. Étape D - La chaîne de connexion](#td-01-v-etape-d-la-chaine-de-connexion)
- [VI. Étape E - Le moteur](#td-01-vi-etape-e-le-moteur)
- [VII. Étape F - La preuve](#td-01-vii-etape-f-la-preuve)
- [VIII. Auto-évaluation](#td-01-viii-auto-evaluation)

<a id="td-01-i-le-contexte-et-le-livrable"></a>

## I. Le contexte et le livrable

Le cours fournit un dossier `environnement/` qui décrit deux services : un serveur MariaDB, qui garde les données, et phpMyAdmin, qui les montre dans un navigateur. Le serveur porte une base nommée `reservations` et un compte applicatif nommé `app_reservations`. La base est vide : c'est normal, et c'est le sujet du TD 02.

Vous travaillez sur votre machine. Le serveur tourne dans un conteneur, donc à l'intérieur d'un espace séparé, avec son propre système de fichiers et son propre réseau. C'est la raison pour laquelle « se connecter à la base » demande de savoir de quel côté on se trouve.

**Ce que vous rendez**, dans un dossier `td01/` :

- `connexion.py`, le script qui atteint la base ;
- `.env`, le fichier des valeurs locales, qui ne part jamais sur le dépôt ;
- `.env.example`, les mêmes clés sans les valeurs, qui part sur le dépôt ;
- un compte rendu de quatre lignes qui répond aux questions de l'étape C.

<a id="td-01-ii-etape-a-monter-l-environnement"></a>

## II. Étape A - Monter l'environnement

Dans le dossier `environnement/`, copiez le modèle de configuration, puis renseignez les deux mots de passe qu'il réclame.

```bash
cp .env.example .env
docker compose up -d
docker compose ps
```

Le fichier `.env` doit contenir au minimum `DB_ROOT_PASSWORD` et `DB_PASSWORD`. Le compose refuse de démarrer sans eux : la variable est écrite `${DB_ROOT_PASSWORD:?definir dans .env}`, et le point d'interrogation fait échouer la commande plutôt que de démarrer avec un mot de passe vide.

**Votre travail.** Attendez que la colonne d'état affiche `healthy`, puis répondez :

- que signifie exactement `healthy` ici, et qui le décide ?
- pourquoi `phpMyAdmin` ne démarre-t-il pas en même temps que le serveur ?
- que se passe-t-il si vous lancez `docker compose down -v` puis `up -d` ?

<a id="td-01-iii-etape-b-entrer-dans-le-serveur"></a>

## III. Étape B - Entrer dans le serveur

Ouvrez une session SQL dans le conteneur, avec le compte applicatif et non avec `root`.

```bash
docker compose exec db mariadb -u app_reservations -p reservations
```

Le client demande le mot de passe de `app_reservations`, celui que vous avez mis dans `DB_PASSWORD`. Une fois la session ouverte, exécutez ces quatre commandes, une par une, et notez ce que chacune vous apprend.

```sql
SELECT USER(), DATABASE();
SHOW DATABASES;
SHOW TABLES;
STATUS;
```

`SHOW TABLES` rend une liste vide. Ce n'est pas une erreur : la base existe, elle ne contient encore aucune table. Vous verrez au TD 02 ce que vous y mettrez.

<a id="td-01-iv-etape-c-situer-la-session"></a>

## IV. Étape C - Situer la session

Répondez par écrit, en quatre lignes, aux quatre questions suivantes. Une phrase par réponse, et la commande qui vous l'a donnée.

- **Quel serveur ?** La version de MariaDB, et le fait qu'elle tourne dans un conteneur et non sur votre machine.
- **Quel compte ?** Le nom du compte, et ce que son choix interdit qu'un compte `root` permettrait.
- **Quelle base ?** Son nom, et comment vous savez qu'elle est sélectionnée plutôt que supposée.
- **Quels droits ?** L'étendue réelle du compte, telle que `SHOW GRANTS;` la déclare.

<a id="td-01-v-etape-d-la-chaine-de-connexion"></a>

## V. Étape D - La chaîne de connexion

Créez `td01/.env`, avec les cinq valeurs qui décrivent une connexion. Adaptez le port seulement si vous l'avez changé dans le compose.

```
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=reservations
DB_USER=app_reservations
DB_PASSWORD=le-mot-de-passe-choisi
```

Créez ensuite `td01/.env.example`, avec les mêmes clés et des valeurs vides, puis vérifiez que git ignore bien le premier et pas le second.

```bash
git check-ignore -v .env
git check-ignore -v .env.example
```

La première commande doit afficher une ligne, la seconde doit rester silencieuse. Une intention ne prouve rien : c'est la commande qui le fait.

<a id="td-01-vi-etape-e-le-moteur"></a>

## VI. Étape E - Le moteur

Installez les trois paquets, puis écrivez `td01/connexion.py`.

```bash
pip install sqlmodel python-dotenv pymysql
```

Le script doit : charger le fichier `.env`, construire une adresse de connexion à partir des variables, créer un moteur, et afficher cette adresse **sans le mot de passe**. Aucun secret ne doit apparaître dans le code.

Trois contraintes, et elles sont le cœur du TD :

- l'adresse nomme le pilote `pymysql` ;
- le mot de passe n'est écrit nulle part dans le fichier `.py` ;
- le script fonctionne depuis n'importe quel dossier d'où vous le lancez, ou bien il explique pourquoi il exige d'être lancé depuis `td01/`.

<a id="td-01-vii-etape-f-la-preuve"></a>

## VII. Étape F - La preuve

Deux exécutions, dans cet ordre.

La première doit réussir : une requête `SELECT 1` exécutée à travers le moteur, et son résultat affiché.

La seconde doit échouer : changez un caractère du mot de passe dans `.env`, relancez le même script, et lisez l'erreur. Puis remettez la bonne valeur.

Notez dans votre compte rendu le message exact de l'échec. Ce message est la preuve que la valeur vient du fichier, et non d'ailleurs.

<a id="td-01-viii-auto-evaluation"></a>

## VIII. Auto-évaluation

Cochez ce que vous avez réellement fait, sans complaisance. Une case non cochée est une piste de révision, pas une faute.

- [ ] Les deux conteneurs tournent, et `docker compose ps` affiche `healthy`.
- [ ] J'ai ouvert une session SQL avec le compte applicatif, pas avec `root`.
- [ ] Je sais dire quelle base est sélectionnée, et par quelle commande je l'ai su.
- [ ] Je sais dire ce que ce compte a le droit de faire, et ce qu'il n'a pas le droit.
- [ ] `.env` est ignoré par git, et je peux le démontrer par une commande.
- [ ] Mon code ne contient aucun mot de passe en clair.
- [ ] `SELECT 1` passe par le moteur, et pas par une autre connexion.
- [ ] J'ai vu l'erreur d'un mot de passe faux, et je sais la reconnaître.

<details>
<summary>Corrigé - Étape A, monter l'environnement</summary>

`healthy` n'est pas déclaré par le compose : il vient de la sonde de santé du service `db`, qui exécute toutes les dix secondes `healthcheck.sh --connect --innodb_initialized` **à l'intérieur** du conteneur. Tant que cette commande échoue, l'état reste `starting` ; au dixième essai manqué, il passe à `unhealthy`. `healthy` signifie donc une seule chose : le serveur accepte une connexion et son moteur de stockage est prêt.

phpMyAdmin ne démarre pas en même temps, parce que le compose le lui interdit :

```yaml
    depends_on:
      db:
        condition: service_healthy
```

La condition n'est pas « le conteneur est lancé », c'est « il est sain ». Un conteneur lancé n'est pas un serveur prêt : MariaDB met plusieurs secondes à initialiser ses fichiers avant d'accepter la première connexion.

`docker compose down -v` supprime les conteneurs **et** le volume `db_data`. La base revient donc vide au démarrage suivant : les tables et les lignes ont disparu, le compte applicatif et la base sont recréés par les variables du compose. `down` sans `-v` conserve le volume, donc les données.

</details>

<details>
<summary>Corrigé - Étapes B et C, les commandes et les quatre réponses</summary>

```sql
SELECT USER(), DATABASE();
```

`USER()` rend le compte et l'hôte vus par le serveur, par exemple `app_reservations@localhost`. `DATABASE()` rend la base sélectionnée, `reservations`, ou `NULL` si aucune ne l'est. La base entre parenthèses à la fin de la commande `mariadb` est ce qui la sélectionne : sans elle, `DATABASE()` rend `NULL`, et les commandes suivantes échouent avec « No database selected ».

```sql
SHOW DATABASES;
```

La liste dépend des droits du compte. `app_reservations` ne voit que `reservations` ; un compte `root` les verrait toutes, y compris les bases de service du serveur.

```sql
SHOW TABLES;
```

Liste vide : la base ne contient aucune table. C'est un état normal, et c'est celui dans lequel le TD 02 viendra écrire.

```sql
STATUS;
```

Rend la version du serveur, le compte courant, la base courante, le jeu de caractères et l'interclassement de la connexion. C'est la commande qui répond à « où suis-je » d'un seul coup.

```sql
SHOW GRANTS;
```

Rend les droits effectifs du compte, par exemple `GRANT ALL PRIVILEGES ON reservations.* TO app_reservations@%`. Ils portent sur la base `reservations` et sur elle seule : c'est la raison d'être du compte applicatif. Un code qui n'a pas le droit de supprimer une base ne peut pas la supprimer, même si un défaut le lui demande.

Les quatre réponses attendues, en une phrase chacune :

- **Quel serveur** : MariaDB 11.4, dans le conteneur `cours-sql-mariadb`, joignable depuis votre machine sur `127.0.0.1:3306`.
- **Quel compte** : `app_reservations`, qui ne peut rien faire hors de la base `reservations`, là où `root` administre tout le serveur.
- **Quelle base** : `reservations`, sélectionnée parce que son nom est écrit à la fin de la commande `mariadb`, ce que `DATABASE()` confirme.
- **Quels droits** : ceux que `SHOW GRANTS` affiche, tous limités à `reservations.*`.

</details>

<details>
<summary>Corrigé - Étape D, le fichier et le silence de git</summary>

`git check-ignore -v .env` affiche trois choses : le fichier `.gitignore` qui a décidé, le numéro de sa ligne, et le motif appliqué, par exemple `.env`. C'est tout l'intérêt du `-v` : sans lui, la commande ne dit que le fichier est ignoré, sans dire par quoi.

`git check-ignore -v .env.example` ne doit rien afficher. Si elle affiche quelque chose, c'est que le motif est trop large : `.env*` attrape aussi le modèle, et le modèle doit partir sur le dépôt. Le bon motif ignore `.env` seul, et le fichier `environnement/.gitignore` du cours prévoit déjà l'exception pour `.env.example`.

Attention à l'ordre : `.gitignore` protège à partir du moment où il est écrit. Un `.env` commité une fois reste dans l'historique, même après avoir été ignoré, et il faut réécrire l'historique pour l'en retirer. C'est la raison pour laquelle le fichier s'écrit avant le premier commit, jamais après.

</details>

<details>
<summary>Corrigé - Étapes E et F, le moteur, et ce que SQLModel apporte ici</summary>

```python
from dotenv import load_dotenv
import os
from sqlmodel import create_engine

load_dotenv()

url = (
    f"mysql+pymysql://{os.environ['DB_USER']}:{os.environ['DB_PASSWORD']}"
    f"@{os.environ['DB_HOST']}:{os.environ['DB_PORT']}/{os.environ['DB_NAME']}"
)
engine = create_engine(url)

masque = url.replace(os.environ['DB_PASSWORD'], '***')
print(masque)
```

La preuve, dans le même fichier ou dans un second :

```python
with engine.connect() as connexion:
    print(connexion.exec_driver_sql("SELECT 1").scalar())
```

Résultat attendu : `1`. Et le message d'erreur, quand le mot de passe est faux :

```
sqlalchemy.exc.OperationalError: (pymysql.err.OperationalError) (1045, "Access denied for user 'app_reservations'@'localhost' (using password: YES)")
```

#### Ce que SQLModel apporte ici

`create_engine` reçoit une adresse unique, et cette adresse nomme son pilote : `mysql+pymysql`. Le moteur sait donc quel paquet parler au serveur, et le code n'a plus à connaître ni l'hôte, ni le compte, ni le mot de passe : il les a lus ailleurs. C'est ce déplacement qui rend la même base utilisable en local et sur un serveur, sans changer une ligne.

`create_engine` ne se connecte pas. Il construit un objet qui ouvrira une connexion au premier usage, puis la rendra à un pool au lieu de la fermer. C'est pourquoi la preuve est une requête et non un `print` : tant que rien ne demande la base, rien ne prouve qu'on l'atteint.

SQLModel ne lit pas les fichiers `.env`. C'est `load_dotenv()` qui place les valeurs dans l'environnement du processus, et `os.environ` qui les relit. Séparer les deux est volontaire : le moteur ne dépend pas de python-dotenv, et un serveur qui reçoit ses variables autrement, par l'environnement de la machine, fonctionne sans changer le code.

Enfin, l'adresse construite n'est jamais affichée avec le mot de passe. Un journal de démarrage qui contient un secret est une fuite : il suffit qu'il soit recopié une fois pour que le mot de passe soit à refaire.

</details>

---

[← Chapitre précédent](../01-la-base-et-ses-reglages.md) · [Sommaire](../Readme.md) · [TD suivant →](TD-02-creer-deux-tables-et-les-remplir.md)
