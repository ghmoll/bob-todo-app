# 📝 Bob Todo App

Application de gestion de tâches (Todo List) full-stack construite avec Flask (backend) et JavaScript vanilla (frontend).

## 🎯 Aperçu

Cette application démontre une architecture moderne full-stack avec :
- **Backend** : API REST Flask avec base de données SQLite
- **Frontend** : Interface responsive en HTML/CSS/JavaScript pur
- **Fonctionnalités** : CRUD complet (Create, Read, Update, Delete)

## ✨ Fonctionnalités

- ✅ Créer des todos avec titre et description
- ✅ Afficher la liste de tous les todos
- ✅ Marquer les todos comme terminés/non terminés
- ✅ Supprimer des todos
- ✅ Persistance des données dans SQLite
- ✅ Interface responsive (mobile et desktop)
- ✅ Design moderne avec animations
- ✅ Gestion d'erreurs robuste

## 🛠️ Technologies utilisées

### Backend
- **Python 3.8+**
- **Flask 3.1.3** - Framework web léger
- **Flask-CORS 5.0.0** - Gestion CORS
- **Flask-SQLAlchemy 3.1.1** - ORM pour la base de données
- **SQLite** - Base de données

### Frontend
- **HTML5** - Structure
- **CSS3** - Style responsive avec Flexbox/Grid
- **JavaScript ES6+** - Logique avec async/await
- **Fetch API** - Requêtes HTTP

## 📁 Structure du projet

```
bob-todo-app/
├── backend/                 # Backend Flask
│   ├── app.py              # Application Flask principale
│   ├── models.py           # Modèles de base de données
│   ├── database.py         # Configuration DB
│   └── requirements.txt    # Dépendances Python
│
├── frontend/                # Frontend JavaScript
│   ├── index.html         # Interface utilisateur
│   ├── styles.css         # Styles CSS
│   └── app.js             # Logique JavaScript
│
├── PLAN.md                 # Plan détaillé du projet
├── .gitignore             # Fichiers à ignorer
└── README.md              # Ce fichier
```

## 🚀 Installation et démarrage

### Prérequis

- Python 3.8 ou supérieur
- pip (gestionnaire de paquets Python)
- Un navigateur web moderne

### 1. Cloner le dépôt

```bash
git clone https://github.com/ghmoll/bob-todo-app.git
cd bob-todo-app
```

### 2. Configurer le backend

```bash
# Naviguer vers le répertoire backend
cd backend

# Créer un environnement virtuel
python3 -m venv venv

# Activer l'environnement virtuel
# Sur macOS/Linux :
source venv/bin/activate
# Sur Windows :
venv\Scripts\activate

# Installer les dépendances
pip install -r requirements.txt
```

### 3. Démarrer le serveur backend

```bash
# Depuis le répertoire backend avec venv activé
python app.py
```

Le serveur démarre sur `http://localhost:5001`

### 4. Ouvrir le frontend

```bash
# Depuis le répertoire racine
# Sur macOS :
open frontend/index.html

# Sur Linux :
xdg-open frontend/index.html

# Sur Windows :
start frontend/index.html
```

Ou simplement double-cliquez sur `frontend/index.html`

## 📡 API Endpoints

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| `GET` | `/api/todos` | Récupère tous les todos |
| `GET` | `/api/todos/<id>` | Récupère un todo spécifique |
| `POST` | `/api/todos` | Crée un nouveau todo |
| `PUT` | `/api/todos/<id>` | Met à jour un todo |
| `DELETE` | `/api/todos/<id>` | Supprime un todo |
| `GET` | `/api/health` | Health check de l'API |

## 👤 Auteur

Créé avec ❤️ par Bob AI Assistant

---

**Note** : Ce projet a été créé à des fins éducatives pour démontrer les concepts de développement full-stack moderne.