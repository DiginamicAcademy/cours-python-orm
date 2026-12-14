# Environnement de travail

Une base MariaDB et phpMyAdmin, deux conteneurs, rien d'autre.

## Démarrer

    cd environnement
    cp .env.example .env
    # renseigner DB_ROOT_PASSWORD et DB_PASSWORD dans .env
    docker compose up -d

- phpMyAdmin : http://localhost:8080
- MariaDB : localhost:3306

## Ce que vous obtenez

- une base `reservations`, en `utf8mb4` et `utf8mb4_general_ci` ;
- un compte applicatif `app_reservations`, qui n'a de droits que sur cette base ;
- un compte `root`, qui sert à administrer et qu'on ne met jamais dans du code.

## Arrêter, reprendre, repartir de zéro

    docker compose stop      # arrête, garde les données
    docker compose start     # reprend
    docker compose down      # supprime les conteneurs, garde les données
    docker compose down -v   # supprime aussi les données

`down -v` efface la base. C'est le geste de remise à zéro, pas celui de fin de
journée.

## Ce qui est protégé, et ce qui ne l'est pas

- Les mots de passe vivent dans `.env`, qui n'est pas versionné.
- Les deux ports n'écoutent que sur `127.0.0.1` : rien n'est joignable depuis le
  réseau de la salle.
- Les images sont épinglées à une version précise, pas à `latest`.
- Le conteneur de base déclare une sonde de santé, et phpMyAdmin attend qu'elle
  réponde avant de démarrer.

Ce n'est pas un environnement de production : pas de TLS, pas de sauvegarde
planifiée, pas de réplication, pas de gestionnaire de secrets. Le but est une
base qui tourne en dix secondes sur un poste d'apprenant.
