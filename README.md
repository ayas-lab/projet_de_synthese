# projet_de_synthese

# ⚠️ CONFIDENTIALITÉ

Ce projet a été réalisé dans le cadre d'un stage au sein d'une entreprise. Le code source, l'architecture et les données associées sont propriétaires. Toute divulgation, reproduction ou utilisation non autorisée est strictement interdite.

---

# Job For All - Plateforme de Gestion des Ressources Humaines

## 1. Description du projet

**Job For All** est une solution web complète dédiée à la gestion des processus de recrutement et au suivi des ressources humaines pour les structures associatives. Développée durant mon stage de fin d'études, la plateforme vise à simplifier l'interaction entre les candidats et les gestionnaires.

### Objectifs principaux :
- **Autonomie des candidats** : Espace dédié pour la création de profils, la gestion de dossiers (diplômes, expériences, compétences) et le suivi des candidatures.
- **Pilotage administratif** : Tableaux de bord avec indicateurs clés (KPIs) pour le suivi des dossiers et la gestion des utilisateurs.
- **Flexibilité de configuration** : Système de listes et de champs dynamiques permettant d'adapter la plateforme aux besoins spécifiques de chaque organisation.
- **Gestion associative** : Modules spécialisés pour la gestion du personnel, des services et des équipes au sein d'une association.
- **Sécurité renforcée** : Authentification sécurisée par jetons JWT et protection des comptes par double authentification (2FA).

---

## 2. Technologies utilisées

### Backend
- **Framework** : [Laravel 12](https://laravel.com/) (PHP 8.2)
- **Base de données** : MySQL
- **Authentification** : JWT (Tymon/jwt-auth)
- **Sécurité** : Google 2FA (pragmarx/google2fa-laravel)
- **Gestion de fichiers** : Système de stockage local/cloud

### Frontend
- **Framework** : [Next.js](https://nextjs.org/) (React)
- **Langage** : TypeScript
- **Stylisation** : Tailwind CSS
- **Gestion d'état/Appels API** : Hooks React et Fetch/Axios

### Infrastructure & Outils
- **Conteneurisation** : Docker / Laravel Sail
- **Build Tool** : Vite
- **Gestionnaires de paquets** : Composer (PHP), NPM (JS)

---

## 3. Installation

### Prérequis
- PHP 8.2+
- Node.js & NPM
- Composer
- Docker (optionnel, pour Sail)

### Backend
1. Clonez le dépôt :
   ```bash
   git clone <url_du_depot>
   ```
2. Accédez au dossier backend :
   ```bash
   cd job-for-all/backend
   ```
3. Installez les dépendances :
   ```bash
   composer install
   ```
4. Configurez l'environnement :
   ```bash
   cp .env.example .env
   php artisan key:generate
   php artisan jwt:secret
   ```
5. Lancez les migrations et les seeders :
   ```bash
   php artisan migrate --seed
   ```
6. Démarrez le serveur :
   ```bash
   php artisan serve
   ```

### Frontend
1. Accédez au dossier frontend :
   ```bash
   cd ../frontend
   ```
2. Installez les dépendances :
   ```bash
   npm install
   ```
3. Configurez l'environnement :
   ```bash
   cp .env.example .env.local
   ```
4. Lancez le serveur de développement :
   ```bash
   npm run dev
   ```

---

## 4. Variables .env

### Backend (`backend/.env`)
| Variable | Description | Exemple |
| :--- | :--- | :--- |
| `APP_NAME` | Nom de l'application | `JobForAll` |
| `APP_ENV` | Environnement (local/production) | `local` |
| `DB_HOST` | Adresse de la base de données | `127.0.0.1` |
| `DB_DATABASE` | Nom de la base de données | `your_db_name` |
| `DB_USERNAME` | Utilisateur de la base de données | `your_username` |
| `DB_PASSWORD` | Mot de passe de la base de données | `your_password` |
| `JWT_SECRET` | Clé secrète pour les tokens JWT | `your_jwt_secret_here` |

### Frontend (`frontend/.env.local`)
| Variable | Description | Exemple |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | URL de l'API Backend | `http://localhost:8000/api` |

---

## 5. Structure du projet

```text
job-for-all/
├── backend/                # API REST Laravel
│   ├── app/                # Logique métier (Models, Controllers, Services)
│   ├── config/             # Configuration du framework
│   ├── database/           # Migrations et Seeders
│   └── routes/api.php      # Définition des points d'accès API
├── frontend/               # Application Next.js
│   ├── src/app/            # Pages et Routing (App Router)
│   ├── src/components/     # Composants UI réutilisables
│   └── src/types/          # Définitions TypeScript
├── docker/                 # Configuration de l'environnement Docker
└── docs/                   # Documentation technique et références
```

---

## 6. API Endpoints (Exemples)

### Authentification
- `POST /api/auth/login` : Connexion utilisateur.
- `POST /api/auth/2fa/verify` : Vérification du code OTP (2FA).

### Espace Candidat
- `GET /api/user/profile/personal` : Récupération des informations personnelles.
- `POST /api/dossier/diplome` : Ajout d'un nouveau diplôme au dossier.

### Administration
- `GET /api/admin/dashboard/kpis` : Statistiques globales pour le tableau de bord.
- `GET /api/admin/users` : Liste des utilisateurs enregistrés.

