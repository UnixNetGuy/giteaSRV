# Gitea 

Ce dépôt contient la configuration Docker Compose pour déployer un serveur
[Gitea](https://about.gitea.com/) (forge Git auto-hébergée) pour
l'association, avec une base PostgreSQL dédiée.

## Sommaire

- [Prérequis](#prérequis)
- [Arborescence](#arborescence)
- [Configuration (`.env`)](#configuration-env)
- [Démarrage](#démarrage)
- [Première connexion / installation](#première-connexion--installation)
- [Configuration (`app.ini`)](#configuration-appini)
- [Accès SSH pour git](#accès-ssh-pour-git)
- [Reverse proxy (nginx)](#reverse-proxy-nginx)
- [Mise à jour](#mise-à-jour)
- [Sécurité](#sécurité)
- [Dépannage](#dépannage)

## Prérequis

- Docker Engine + le plugin Docker Compose (`docker compose version`)
- Un nom de domaine pointant vers le serveur (ex. `git.mon-asso.org`), si
  accès web public souhaité
- Un reverse proxy en frontal gérant le TLS (nginx dans les exemples
  ci-dessous)
- Un port dédié pour le SSH git (différent du port 22 système si celui-ci
  est déjà utilisé pour l'administration du serveur)

## Arborescence

```
.
├── compose.yml
├── .env                  # secrets et config, JAMAIS commité dans git
├── config/                # monté sur /etc/gitea (app.ini principal)
└── gitea/                 # monté sur /data/gitea (données applicatives)
    ├── actions_artifacts
    ├── actions_log
    ├── attachments
    ├── avatars
    ├── conf/app.ini        # copie générée lors de l'installation initiale
    ├── home
    ├── indexers
    ├── jwt/private.pem     # clé de signature JWT, à sauvegarder
    ├── log
    ├── packages
    ├── queues
    ├── repo-archive
    ├── repo-avatars
    ├── sessions
    └── tmp
```

> ℹ️ **Deux fichiers `app.ini` existent potentiellement** :
> `./config/app.ini` (monté sur `/etc/gitea`, c'est celui utilisé par ce
> `compose.yml`) et `./gitea/conf/app.ini` (généré par Gitea lui-même au
> premier lancement, dans le volume de données). En cas de doute sur celui
> réellement pris en compte, vérifie les logs de démarrage du conteneur.

Penser à ajouter `.env`, `gitea/jwt/`, et `postgres/` au `.gitignore` si
ce dossier est versionné.

## Configuration (`.env`)

```dotenv
# Base de données
POSTGRES_DB=gitea
POSTGRES_USER=gitea
POSTGRES_PASSWORD=change-moi

# Port SSH exposé pour les opérations git (clone/push en SSH)
GITEA_SSH_PORT=2222
```

Génère un mot de passe robuste pour PostgreSQL :

```bash
openssl rand -base64 32
```

> Note : contrairement au port web (`127.0.0.1:3000`), le port SSH est
> exposé sur toutes les interfaces (`${GITEA_SSH_PORT}:22` sans
> `127.0.0.1:`), ce qui est voulu pour permettre le `git clone`/`push` en
> SSH depuis l'extérieur.

> Note technique : les volumes nommés `gitea:` et `postgres:` déclarés en
> bas du `compose.yml` ne sont pas utilisés (les services utilisent des
> bind mounts `./gitea` et `./postgres`). Tu peux les supprimer du fichier
> sans impact.

## Démarrage

```bash
docker compose up -d
docker compose logs -f gitea-web   # vérifier s'il y a un potentiel probleme.
```


## Première connexion / installation

1. Configure ton reverse proxy pour pointer vers `127.0.0.1:3000` (voir
   exemple nginx plus bas), ou accède temporairement via un tunnel SSH si
   pas encore de reverse proxy en place.
2. Si les variables de base de données sont correctement définies dans
   l'environnement (`GITEA__database__*`), Gitea saute l'assistant
   d'installation web et démarre directement — vérifie dans les logs qu'un
   compte admin doit être créé en ligne de commande :

   ```bash
   docker compose exec gitea-web gitea admin user create \
     --username admin \
     --password "un-mot-de-passe-solide" \
     --email admin@mon-asso.org \
     --admin
   ```

3. Connecte-toi sur `https://<domaine>/user/login` avec ce compte.

## Configuration (`app.ini`)

Le fichier `config/app.ini` (monté sur `/etc/gitea`) permet de personnaliser
Gitea : nom de l'instance, inscription publique ou non, taille max des
dépôts, intégrations, etc. Après modification :

```bash
docker compose restart gitea-web
```

Recommandé : désactiver l'auto-inscription publique
si l'accès doit rester réservé aux membres (`[service]` →
`DISABLE_REGISTRATION = true`), et gérer les comptes via invitation ou
création manuelle par un admin.

## Accès SSH pour git

Les membres doivent utiliser le port défini par `GITEA_SSH_PORT` pour les
opérations git en SSH :

```bash
git clone ssh://git@git.mon-asso.org:2222/organisation/depot.git
```

Vérifie que ce port est bien ouvert dans le pare-feu du serveur.

## Reverse proxy (nginx)

Exemple minimal pour l'interface web:

```nginx
server {
    listen 443 ssl http2;
    server_name git.mon-asso.org;

    ssl_certificate     /etc/letsencrypt/live/git.mon-asso.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/git.mon-asso.org/privkey.pem;

    client_max_body_size 512M;   # autoriser les gros dépôts / LFS

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name git.mon-asso.org;
    return 301 https://$host$request_uri;
}
```

Dans `config/app.ini`, assure-toi que `ROOT_URL` correspond bien à
`https://git.mon-asso.org/`.


## Mise à jour

```bash
# Sauvegarde avant toute mise à jour 
docker compose pull
docker compose up -d
docker compose logs -f gitea-web
```

Consulte le [changelog officiel](https://github.com/go-gitea/gitea/blob/main/CHANGELOG.md)
avant un saut de version majeure, certaines versions nécessitent des
étapes de migration spécifiques.

## Sécurité

- Désactiver l'auto-inscription publique si l'accès doit rester réservé
  aux membres (`config/app.ini` → `DISABLE_REGISTRATION`).
- Sauvegarder `gitea/jwt/private.pem` : sa perte invalide les sessions et
  jetons existants.
- Restreindre l'accès admin (`/admin`) si possible (compte dédié, 2FA
  activée sur ce compte).
- Ne jamais committer `.env` dans un dépôt git public ou partagé.
- Surveiller `GITEA_SSH_PORT` : c'est un point d'entrée exposé publiquement,
  garder Gitea à jour pour les correctifs de sécurité SSH/HTTP.
