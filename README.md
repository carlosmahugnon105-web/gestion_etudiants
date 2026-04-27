# 🎓 Gestion des Étudiants

Application web de gestion des étudiants – HTML, CSS, JavaScript, PHP, MySQL.

## 📁 Structure du projet

```
gestion_etudiants/
├── index.php          → Page principale (formulaire + liste)
├── traitement.php     → Traitement de l'ajout
├── update.php         → Formulaire de modification
├── delete.php         → Suppression d'un étudiant
├── database.sql       → Script SQL (création BDD + tables)
├── config/
│   └── database.php   → Connexion PDO (à configurer)
└── assets/
    ├── css/style.css  → Style commun à toutes les pages
    └── js/script.js   → Validation JavaScript
```

## 🚀 Installation

### 1. Cloner le projet
```bash
git clone https://github.com/VOTRE_NOM/gestion_etudiants.git
cd gestion_etudiants
```

### 2. Créer la base de données
- Ouvrez **phpMyAdmin** (ou MySQL CLI)
- Importez le fichier `database.sql`
- Cela crée la base, les tables et quelques données de test

### 3. Configurer la connexion
Ouvrez `config/database.php` et modifiez :
```php
define('DB_USER', 'root');   // votre utilisateur MySQL
define('DB_PASS', '');       // votre mot de passe
```

### 4. Lancer avec XAMPP / WAMP
- Placez le dossier dans `htdocs/` (XAMPP) ou `www/` (WAMP)
- Démarrez Apache et MySQL
- Ouvrez : `http://localhost/gestion_etudiants/`

## 🔧 Fonctionnalités

| Fonctionnalité | Fichier |
|---|---|
| Ajouter un étudiant | `index.php` + `traitement.php` |
| Lister les étudiants | `index.php` |
| Modifier un étudiant | `update.php` |
| Supprimer un étudiant | `delete.php` |

## 🔒 Sécurité
- Requêtes SQL **préparées** (protection injection SQL)
- `htmlspecialchars()` pour l'affichage (protection XSS)
- Validation JavaScript côté client
- Validation PHP côté serveur

## 🌿 Git – Branches
```
main     → version stable/finale
develop  → développement en cours
```
