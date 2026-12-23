# StreamBox

Plateforme de streaming de films et séries libres de droits.

## Prérequis

- Git
- Docker Desktop

## Installation

```bash
git clone https://github.com/A-sabri/StreamBox-app.git
cd StreamBox-app
cp .env.example .env
docker compose up -d
```

Modifier le mot de passe dans `.env` avant le premier lancement.
Le site est ensuite disponible sur http://localhost:8080.

Pour l'arrêter : `docker compose down`

## Services

| Service | Image | Rôle |
|---|---|---|
| web | nginx:alpine | Affiche le dossier `public/` sur le port 8080 |
| db | postgres:16-alpine | Base de données, sur un réseau interne |

## Liens

- Suivi agile : https://trello.com/b/wtGWTq2v
- Maquettes et prototype : https://www.figma.com/design/PHFIUSa86PUXmlNXngkNT7