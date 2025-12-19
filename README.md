# 🐳 Docker Compose - Base de Données et Outils de Gestion

Ce projet configure un environnement complet avec PostgreSQL, MariaDB, pgAdmin4 et phpMyAdmin utilisant Docker Compose.

## 📋 Prérequis

- [Docker](https://www.docker.com/products/docker-desktop) installé et en cours d'exécution
- [Docker Compose](https://docs.docker.com/compose/install/) v1.29 ou supérieur
- Au minimum 2 GB de RAM disponible

## 🚀 Démarrage rapide

### 1. Cloner le repository
```bash
git clone https://github.com/amare53/docker_pgsql_mariadb.git
cd docker_pgsql_mariadb
```

### 2. Lancer les conteneurs
```bash
docker compose up -d
```

### 3. Vérifier l'état des services
```bash
docker-compose ps
```

### 4. Arrêter les conteneurs
```bash
docker-compose down
```

## 💻 Outils de gestion Web

### pgAdmin4 (PostgreSQL)
- **URL:** http://localhost:8081
- **Email:** `root@gmail.com`
- **Mot de passe:** `root`

**Étapes pour ajouter le serveur PostgreSQL:**
1. Se connecter à pgAdmin4
2. Cliquer sur "Add New Server"
3. Onglet "General" → Nom: `postgres_db`
4. Onglet "Connection":
   - Host: `postgres` (nom du conteneur)
   - Port: `5432`
   - Username: `postgres`
   - Password: `postgres`
5. Sauvegarder

### phpMyAdmin (MariaDB)
- **URL:** http://localhost:8082
- **Utilisateur:** `root`
- **Mot de passe:** `root`

## 📦 Architecture

```
docker-compose.yml
├── PostgreSQL (postgres:18-alpine3.23)
├── MariaDB (mariadb:12)
├── pgAdmin4 (dpage/pgadmin4:9.4)
└── phpMyAdmin (phpmyadmin:5.2.3)
```

Tous les services sont connectés via un réseau Docker personnalisé `db_network` pour une communication optimale.

Les données sont conservées même après l'arrêt des conteneurs.
## 🔧 Configuration des Variables d'Environnement


## 📄 License

Ce projet est sous license MIT. Voir le fichier LICENSE pour plus de détails.

## 👤 Auteur

[Aime Nzolo](https://github.com/amare53)

---

**Dernière mise à jour:** Décembre 2025

