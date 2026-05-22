# Groupement Bamenyam - Site Web CMS Admin

**Groupement Bamenyam** est un site web moderne avec un **CMS (Content Management System) côté admin** permettant de gérer facilement le contenu du site sans modifier le code source.

## 🎯 Description du Projet

Site institutionnel complet dédié à la préservation et la promotion du patrimoine culturel, historique et administratif du Groupement Bamenyam. La plateforme offre une interface publique riche et un système d'administration robuste pour la gestion centralisée du contenu.

## 🌟 Fonctionnalités Principales

### 📱 Frontend Public
- **Accueil** - Page d'accueil dynamique avec actualités
- **Groupement** - Présentation générale du groupement
- **Histoire** - Historique et patrimoine
- **Chefferie** - Gestion des structures de chefferie :
  - Dynastie
  - Cour royale
  - Clans
- **Infrastructures** - Ressources et équipements
- **Organisations** - CODEBA et FESCAPBAM
- **Actualités** - Blog avec articles et posts
- **Culture & Langue** - Contenu culturel et linguistique
- **Business Social** - Réseautage et business
- **Forum** - Discussions communautaires
- **Événements** - Calendrier et gestion d'événements
- **Galerie** - Galerie de photos
- **Villages** - Présentation des villages
- **Contact** - Formulaire de contact
- **Gestion des utilisateurs** - Inscription, connexion, authentification

### 🔐 Tableau de Bord Admin
- **Gestion des Pages** - Création/édition/suppression de pages
- **Gestion des Posts** - Gestion d'articles et actualités
- **Gestion des Événements** - Création et modification d'événements
- **Galerie** - Upload et gestion de photos
- **Donations** - Suivi des donations
- **Messages** - Gestion des messages de contact
- **Forum** - Modération des discussions
- **Contenus Culturels** - Gestion du patrimoine culturel
- **Cartes Villages** - Gestion des villages
- **Cartes Chefferie** - Gestion des structures de chefferie
- **Cartes Culture** - Gestion des contenus culturels
- **Cartes Associations** - Gestion des associations
- **Cartes Business** - Gestion des business cards
- **Leaders** - Gestion des leaders
- **Projets** - Gestion des projets
- **Documents** - Gestion des documents
- **Sections Diaporama** - Gestion des slides
- **Images Sections** - Upload d'images de sections
- **Utilisateurs** - Gestion des comptes admin

## 🛠️ Technologies Utilisées

### Backend
- **PHP 8+** - Langage serveur
- **MySQL/MariaDB** - Base de données relationnelle
- **PDO** - Interface de base de données

### Frontend
- **HTML5** - Markup sémantique
- **CSS3** - Stylisation avec système de tokens et composants
- **JavaScript ES6+** - Interactivité frontend
- **Éditeur Riche (Rich Text Editor)** - Pour le contenu formaté

### Architecture
- **Routing personnalisé** - Système de routage SEO-friendly
- **Architecture MVC-like** - Séparation des préoccupations
- **Système d'authentification** - Gestion des sessions et des droits d'accès
- **Upload de fichiers** - Gestion des médias et documents
- **API REST** - Endpoints pour les opérations asynchrones
- **Migrations de base de données** - Gestion du schéma DB

### Déploiement
- **Compatible WAMP/XAMPP** - Développement local
- **InfinityFree** - Hébergement production
- **Variables d'environnement** - Configuration flexible (local/production)

## 📋 Structure du Projet

```
Village/
├── admin/                    # Interface administrateur
│   ├── index.php            # Dashboard admin
│   ├── pages.php            # Gestion des pages
│   ├── posts.php            # Gestion des posts
│   ├── events.php           # Gestion des événements
│   ├── gallery.php          # Gestion galerie
│   ├── forum.php            # Modération forum
│   └── ...
├── pages/                   # Pages publiques
│   ├── home.php            # Accueil
│   ├── groupement.php      # Groupement
│   ├── histoire.php        # Histoire
│   ├── chefferie.php       # Chefferie
│   └── ...
├── api/                     # API endpoints
│   ├── posts.php           # API posts
│   └── events.php          # API événements
├── includes/                # Fichiers partagés
│   ├── bootstrap.php       # Initialisation
│   ├── Database.php        # Classe base de données
│   ├── auth.php            # Authentification
│   ├── functions.php       # Fonctions utilitaires
│   └── components.php      # Composants réutilisables
├── assets/                  # Ressources statiques
│   ├── css/                # Styles (base, components, pages)
│   ├── js/                 # Scripts JavaScript
│   └── images/             # Images
├── config.php              # Configuration application
└── index.php               # Point d'entrée
```

## 🚀 Installation & Configuration

### Prérequis
- PHP 8.0+
- MySQL 5.7+ ou MariaDB
- Serveur web (Apache)

### Installation Locale (WAMP)

1. **Cloner le repository**
```bash
git clone https://github.com/zinki230/groupement_Bamenyam.git
cd groupement_Bamenyam
```

2. **Configurer la base de données**
```bash
cp config.sample.php config.php
# Éditer config.php avec vos paramètres DB
```

3. **Créer la base de données**
```bash
# Créer une base de données MySQL nommée 'village2'
# (ou le nom défini dans config.php)
```

4. **Exécuter les migrations**
```
Accéder à http://localhost/Village/install.php
```

5. **Accéder au site**
- Frontend: `http://localhost/Village/`
- Admin: `http://localhost/Village/admin/` (après login)

### Configuration Production (InfinityFree)
- Mettre à jour `config.php` avec les identifiants InfinityFree
- Configurer les variables d'environnement
- Déployer via FTP

## 🔑 Authentification

- Système de login/logout sécurisé
- Gestion des sessions utilisateur
- Contrôle d'accès pour l'interface admin
- Enregistrement des utilisateurs

## 📊 Base de Données

Utilise PDO pour une abstraction sécurisée de la base de données. La base de données contient les tables pour :
- Utilisateurs
- Pages
- Posts/Actualités
- Événements
- Galerie
- Forum
- Donations
- Messages de contact
- Contenus culturels
- Et autres contenus gérables

## 🎨 Styles & Thème

- Système de tokens CSS pour la cohérence visuelle
- Architecture CSS modularisée :
  - `base.css` - Styles de base
  - `components.css` - Composants réutilisables
  - `pages/` - Styles spécifiques aux pages
- Design responsive

## 🔄 API Endpoints

- **GET `/api/posts.php`** - Récupérer les posts
- **GET `/api/events.php`** - Récupérer les événements
- Autres endpoints asynchrones pour les opérations dynamiques

## 📝 Utilisation

### Pour les Visiteurs
1. Naviguer dans les différentes sections du site
2. Consulter le contenu (histoire, culture, événements, etc.)
3. Participer au forum
4. Soumettre des messages via le formulaire de contact
5. S'inscrire pour des événements

### Pour les Administrateurs
1. Se connecter à `/admin/`
2. Gérer le contenu via le tableau de bord
3. Modérer le forum et les commentaires
4. Télécharger et gérer les médias
5. Gérer les utilisateurs et les permissions

## 🔒 Sécurité

- Requêtes paramétrées PDO contre les injections SQL
- Gestion sécurisée des sessions
- Validation des entrées utilisateur
- Gestion des droits d'accès

## 📱 Responsive Design

Le site est entièrement responsive et fonctionne sur tous les appareils :
- Desktop
- Tablet
- Mobile

## 🌐 Multilingue

Support potentiel pour plusieurs langues avec gestion des contenus culturels et linguistiques.

## 📞 Support & Contact

Pour les questions ou le support, veuillez utiliser le formulaire de contact du site.

## 📄 Licence

Tous droits réservés © 2024-2026 Groupement Bamenyam

## 👨‍💻 Auteur

Développé et maintenu par l'équipe Groupement Bamenyam

---

**Note**: Ce projet utilise un système de gestion de contenu (CMS) côté admin entièrement codé en PHP, permettant une gestion flexible et centralisée du contenu sans dépendre d'une solution CMS externe.
