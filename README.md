# API Platform - Projet d'Entraînement 🚀

Mon projet personnel pour maîtriser **API Platform**, Symfony et les architectures modernes d'API.

## 📚 Stack Technique

- **Backend**: PHP 8.4 + Symfony + API Platform
- **Database**: PostgreSQL
- **Frontend**: Next.js (React)
- **Authentication**: JWT
- **Containerization**: Docker & Docker Compose

## 🎯 Objectifs d'Apprentissage

- ✅ Créer une API REST robuste avec API Platform
- ✅ Implémenter un système d'authentification JWT
- ✅ Maîtriser Doctrine ORM et les migrations
- ✅ Sécuriser les endpoints avec des règles d'accès
- ✅ Deployer avec Docker
- ✅ Créer une interface frontend avec Next.js

## 🚀 Démarrage rapide

### Prérequis
- Docker & Docker Compose
- Git

### Installation

```bash
git clone <votre-repo>
cd api-platform-4.1.0
docker compose up -d
```

L'API est disponible à `https://localhost`

## 📁 Structure du projet

```
├── api/               # Backend Symfony + API Platform
│   ├── src/
│   │   ├── Entity/    # Entités (User, Greeting...)
│   │   ├── Controller/
│   │   └── Repository/
│   └── config/        # Configuration Symfony
├── pwa/              # Frontend Next.js
└── docker-compose.yaml
```

## 🔐 Authentification

Système JWT implémenté:
- **POST /api/register** - Inscription
- **POST /api/login** - Connexion (récupère le token)
- **GET /api/me** - Profil utilisateur (authentification requise)

## 📖 Documentation

Pour plus de détails, voir [AUTH_SETUP.md](AUTH_SETUP.md)
