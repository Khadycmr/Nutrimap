# Nutrimap

## Prérequis

- Git
- Docker Desktop
- Docker Compose

## Installation

### 1. Cloner le dépôt GitHub

```bash
git clone https://github.com/Khadycmr/Nutrimap.git
cd Nutrimap
```

### 2. Configurer les variables d'environnement

```bash
cp .env.example .env
```

Personnaliser les identifiants dans le fichier `.env`.

### 3. Démarrer les conteneurs Docker

```bash
docker compose up -d
```

### 4. Accéder au site

Ouvrir http://localhost:8080 dans un navigateur.

### 5. Arrêter les conteneurs

```bash
docker compose down
```

## Technologies utilisées

- HTML / CSS
- Nginx
- Docker Compose
- PostgreSQL

## Gestion de projet et design

- [Tableau Trello](https://trello.com/b/pw7Yi4jr/nutrimap)
- [Maquettes Figma](https://www.figma.com/design/LbLsqJjq2IwkzwJW0qyVLC/Maquettage-Nutrimap?node-id=1-4&p=f&t=06a2X5kBjYUYWUnG-0)