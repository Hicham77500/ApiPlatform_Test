# Système d'Authentification JWT - API Platform

## ✅ Installation Terminée

Le système d'authentification JWT a été configuré avec succès pour votre API Platform.

## 🔑 Fonctionnalités Implémentées

### 1. Entité User
- ✅ Entité User avec `UserInterface` et `PasswordAuthenticatedUserInterface`
- ✅ Champs: id, email, password (hashé), name, roles
- ✅ Validation unique de l'email
- ✅ Repository avec support de mise à jour automatique du mot de passe

### 2. Authentification JWT
- ✅ Installation de `lexik/jwt-authentication-bundle`
- ✅ Génération des clés privée/publique JWT
- ✅ Configuration des firewalls Symfony

### 3. Endpoints API

#### 📝 **POST /api/register** - Inscription
Créer un nouveau compte utilisateur

**Request:**
```bash
curl -k -X POST https://localhost/api/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "votre_mot_de_passe",
    "name": "Nom Utilisateur"
  }'
```

**Response:**
```json
{
  "message": "User registered successfully",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "name": "Nom Utilisateur"
  }
}
```

#### 🔐 **POST /api/login** - Connexion
Obtenir un token JWT

**Request:**
```bash
curl -k -X POST https://localhost/api/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "votre_mot_de_passe"
  }'
```

**Response:**
```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9..."
}
```

#### 👤 **GET /api/me** - Profil utilisateur
Récupérer les informations de l'utilisateur connecté (nécessite authentification)

**Request:**
```bash
curl -k https://localhost/api/me \
  -H "Authorization: Bearer VOTRE_TOKEN_JWT"
```

**Response:**
```json
{
  "id": 1,
  "email": "user@example.com",
  "name": "Nom Utilisateur",
  "roles": ["ROLE_USER"]
}
```

## 🛡️ Configuration de Sécurité

### Access Control
- `/api/login` - Accès public
- `/api/register` - Accès public  
- `/api/**` - Authentification requise (JWT)

### Firewalls
1. **login** - Gère la connexion avec json_login
2. **api** - Protège toutes les routes /api avec JWT
3. **main** - Firewall par défaut

## 🗄️ Base de Données

La table `user` a été créée avec la structure suivante:
- id (auto-increment)
- email (unique)
- password (hashé)
- name (nullable)
- roles (json)

## 🚀 Démarrer le Projet

```bash
# Démarrer les conteneurs Docker
docker compose up -d

# Vérifier l'état
docker compose ps

# Voir les logs
docker compose logs -f php
```

## 🔧 Commandes Utiles

```bash
# Créer une migration
docker compose exec php php bin/console make:migration

# Exécuter les migrations
docker compose exec php php bin/console doctrine:migrations:migrate

# Créer un utilisateur en CLI
docker compose exec php php bin/console app:create-user

# Régénérer les clés JWT
docker compose exec php php bin/console lexik:jwt:generate-keypair --overwrite
```

## 📝 Exemple Complet

```bash
# 1. Inscription
curl -k -X POST https://localhost/api/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123","name":"Test"}'

# 2. Connexion et récupération du token
TOKEN=$(curl -k -X POST https://localhost/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123"}' \
  | jq -r '.token')

# 3. Accès aux ressources protégées
curl -k https://localhost/api/me \
  -H "Authorization: Bearer $TOKEN"
```

## 📁 Fichiers Modifiés/Créés

- `api/src/Entity/User.php` - Entité utilisateur
- `api/src/Repository/UserRepository.php` - Repository
- `api/src/Controller/AuthController.php` - Contrôleur d'authentification
- `api/config/packages/security.yaml` - Configuration sécurité
- `api/config/routes.yaml` - Routes personnalisées
- `api/config/jwt/` - Clés JWT (privée/publique)
- `api/migrations/Version*.php` - Migration de la table user

## ⚠️ Notes Importantes

1. **HTTPS**: Le serveur redirige automatiquement HTTP vers HTTPS
2. **Certificat SSL**: Utiliser `-k` avec curl pour ignorer le certificat auto-signé en dev
3. **Token JWT**: Les tokens expirent après 1 heure par défaut
4. **Sécurité**: En production, changez les clés JWT et les mots de passe par défaut

## 🔐 Sécuriser vos Endpoints API Platform

Pour sécuriser vos ressources API Platform, ajoutez l'attribut `security` :

```php
#[ApiResource(
    security: "is_granted('ROLE_USER')",
    operations: [
        new Get(security: "is_granted('ROLE_USER')"),
        new GetCollection(security: "is_granted('ROLE_USER')"),
        new Post(security: "is_granted('ROLE_ADMIN')"),
        new Put(security: "is_granted('ROLE_USER') and object.getOwner() == user"),
        new Delete(security: "is_granted('ROLE_ADMIN')"),
    ]
)]
class YourEntity
{
    // ...
}
```

## 📚 Documentation

- [Lexik JWT Bundle](https://github.com/lexik/LexikJWTAuthenticationBundle)
- [Symfony Security](https://symfony.com/doc/current/security.html)
- [API Platform Security](https://api-platform.com/docs/core/security/)
