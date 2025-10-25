# Drupal Lab – Prêt à l’emploi avec Docker

Ce dépôt fournit un environnement Docker prêt à l’emploi pour lancer rapidement un labo Drupal moderne (PHP 8.3 + Apache, MariaDB, phpMyAdmin, Composer). L’objectif: cloner, build, et démarrer.

## Prérequis
- Docker et Docker Compose (v2)
- Ports disponibles: 8080 (Drupal), 8081 (phpMyAdmin), 3306 (optionnel si besoin d’accès DB depuis l’hôte)

## Contenu des services
- db: MariaDB 10.6
- php-apache: PHP 8.3 + Apache, extensions Drupal, Xdebug activable
- composer: image Composer 2 pour gérer les dépendances
- phpmyadmin: interface web pour la base de données

Variables d’environnement (fichier `.env`):
- DB_ROOT_PASSWORD=root
- DB_NAME=drupal
- DB_USER=drupal
- DB_PASSWORD=drupal

Hôte/identifiants DB depuis Drupal:
- Host: `db`
- Database: `drupal`
- User: `drupal`
- Password: `drupal`

## Démarrage rapide
1) Cloner le dépôt
```bash
git clone <votre-repo> drupal-lab
cd drupal-lab
```

2) Construire et lancer
```bash
docker compose build
docker compose up -d
```

3) Accéder aux services
- Drupal: http://localhost:8080
- phpMyAdmin: http://localhost:8081 (serveur: `db`, utilisateur: `drupal`, mot de passe: `drupal`)

Si un projet Drupal existe déjà dans `./drupal`, il sera servi (docroot: `./drupal/web`).

## Initialiser un nouveau projet Drupal (si `./drupal` est vide)
Deux options:

A. Via Composer (recommandé)
```bash
# Crée un projet Drupal recommandé dans ./drupal
docker compose run --rm composer create-project drupal/recommended-project .
```
Le répertoire de travail du service `composer` est mappé sur `./drupal`, donc la commande ci-dessus installera Drupal dans `./drupal`.

B. Depuis l’hôte (si Composer est installé localement)
```bash
composer create-project drupal/recommended-project drupal
```

Ensuite:
```bash
# Donne les droits d’écriture pour le labo local
mkdir -p drupal/web/sites/default/files
# En local, permissions souples (à ajuster selon votre OS)
chmod -R 777 drupal/web/sites/default/files || true
```

Relancez (si nécessaire):
```bash
docker compose up -d --build
```

Rendez-vous sur http://localhost:8080 pour l’installation web.

Paramètres à utiliser pendant l’installation Drupal (Base de données):
- Type: MariaDB/MySQL
- Hôte de la base: `db`
- Base de données: `drupal`
- Utilisateur: `drupal`
- Mot de passe: `drupal`

## Utiliser Composer et Drush
- Composer (dans le conteneur dédié, répertoire `./drupal`):
```bash
# Installer dépendances
docker compose run --rm composer install
# Mettre à jour
docker compose run --rm composer update
# Ajouter un module (ex: Drush)
docker compose run --rm composer require drush/drush
```

- Drush (après installation via Composer):
```bash
# Exécuter Drush dans le conteneur web
docker compose exec php-apache vendor/bin/drush status
```

## Xdebug
Xdebug est installé et activable via variables d’environnement:
- XDEBUG_MODE=debug
- XDEBUG_CONFIG=client_host=host.docker.internal client_port=9003

Côté IDE (PhpStorm/VS Code):
- Port de débogage: 9003
- Interpréteur distant: mappez votre projet hôte sur `/var/www/html` (docroot: `/var/www/html/web`)
- Déclenchement: cookie Xdebug ou écoute globale du débogueur

Astuce: sur Linux, `host.docker.internal` peut nécessiter Docker récent. Sinon, utilisez l’IP de votre hôte (ex.: `client_host=172.17.0.1`).

## Commandes utiles
```bash
# Voir logs
docker compose logs -f
# Shell dans le conteneur web
docker compose exec php-apache bash
# Arrêt
docker compose stop
# Arrêt + suppression des conteneurs
docker compose down
# Arrêt + suppression volumes (réinitialise la DB !)
docker compose down -v
```

## Structure et volumes
- Code Drupal: `./drupal` → monté dans `/var/www/html` (Apache sert `/var/www/html/web`)
- Données MariaDB: volume `db_data`

## Dépannage
- Page vide/erreur 404: assurez-vous que `a2enmod rewrite` est actif (déjà dans l’image) et que le docroot pointe vers `web`.
- Port déjà utilisé: modifiez les ports dans `docker-compose.yml` (8080/8081) ou libérez-les.
- `drupal/web` manquant: créez un projet via Composer (section ci‑dessus).
- Accès DB échoue: vérifiez que l’hôte est bien `db`, et que les variables `.env` correspondent.
- Xdebug ne se connecte pas: vérifiez `client_host`, pare-feu et port 9003.
