# SIMMO 2.0 GESTION

## Overview

SIMMO 2.0 GESTION est une application de gestion immobilière française qui permet aux utilisateurs de gérer des membres, suivre les paiements pour des lots immobiliers (villas, appartements, terrains) et visualiser des résumés financiers. L'application est conçue pour les agences immobilières ou les sociétés de gestion immobilière opérant dans les régions francophones, utilisant la devise FCFA.

**Date de dernière mise à jour:** 15 octobre 2025

## État Actuel du Projet

- ✅ Application web fonctionnelle avec serveur Express
- ✅ Authentification Firebase configurée et opérationnelle
- ✅ Interface de connexion/inscription sans boucle de redirection
- ✅ Base de données Firebase Realtime Database
- ✅ Serveur configuré sur le port 5000
- ✅ Dépendances Node.js installées

## Préférences Utilisateur

- Langue de communication: Français
- Style de communication: Langage simple et quotidien

## Architecture du Système

### Frontend
- **Technologie**: HTML5, CSS3, JavaScript vanilla
- **Pattern d'architecture**: Application monopage (SPA) avec navigation par onglets
- **Framework UI**: CSS personnalisé avec système de design moderne utilisant des variables CSS
- **Design**: Police Inter avec design inspiré d'iOS et dégradés

### Backend
- **Serveur**: Express.js (Node.js)
- **Port**: 5000
- **Host**: 0.0.0.0 (configuré pour Replit)
- **Point d'entrée**: server.js

### Authentification et Stockage de Données
- **Authentification**: Firebase Authentication (email/password)
- **Base de données**: Firebase Realtime Database
- **Structure des données**: Données utilisateur séparées par UID
  - `users/{uid}/profile` - profil utilisateur
  - `users/{uid}/appData` - données applicatives (membres, lots, paiements)

### Fichiers Principaux
- **server.js**: Serveur Express qui sert l'application statique
- **login.html**: Page de connexion/inscription
- **index.html**: Application principale (protégée par authentification)
- **script.js**: Logique métier de l'application
- **styles.css**: Styles principaux
- **firebase-config.js**: Configuration Firebase (modules ES6)
- **main.js**: Point d'entrée Electron (non utilisé sur Replit)

## Modèles de Données

### Membres
Personnes participant au système de paiement avec lots sélectionnés et durée de paiement.

### Paiements
Enregistrements de transactions avec associations de membres, montants et dates.

### Lots
Propriétés immobilières disponibles à l'achat:
- Villas (ex: "Villa Moderne A" - 25M FCFA)
- Appartements (ex: "Appartement Standing B" - 15M FCFA)
- Terrains (ex: "Terrain Constructible C" - 8M FCFA)

## Composants UI

- **Tableau de bord**: Vue d'ensemble avec résumé mensuel et statistiques en français
- **Navigation mensuelle**: Boutons précédent/suivant pour voir l'historique
- **Formulaires**: Formulaires modaux pour ajouter/modifier membres et enregistrer paiements
- **Statistiques**: Graphiques et métriques de performance

## Flux d'Authentification

1. **Page de connexion** (login.html): 
   - Formulaire de connexion et d'inscription
   - Redirection automatique vers index.html si déjà connecté
   
2. **Application principale** (index.html):
   - Écran de chargement pendant vérification d'authentification
   - Redirection vers login.html si non connecté
   - Affichage de l'application si authentifié

3. **Déconnexion**: 
   - Bouton dans le header
   - Retour à la page de connexion

## Configuration Firebase

L'application utilise Firebase avec la configuration suivante:
- **Project ID**: simmo-21084
- **Auth Domain**: simmo-21084.firebaseapp.com
- **Database URL**: https://simmo-21084-default-rtdb.firebaseio.com

## Dépendances

### Production
- express: ^5.1.0

### Développement
- electron: ^28.0.0 (pour version desktop)
- electron-packager: ^17.0.0 (pour packaging desktop)

### CDN (Frontend)
- Firebase 9.22.0 (compat)
- Chart.js
- Font Awesome 6.0.0
- jsPDF
- html2canvas
- XLSX.js

## Déploiement sur Replit

### Configuration Actuelle
- **Workflow**: Server (node server.js)
- **Port**: 5000
- **Type de sortie**: webview

### Prérequis pour le Déploiement
- Type de déploiement: Autoscale (application web stateless)
- Commande de démarrage: `node server.js`
- Port: 5000

## Sécurité

- Cache désactivé pour les mises à jour en temps réel (headers HTTP)
- Authentification Firebase avec sessions sécurisées
- Données utilisateur isolées par UID
- HTTPS automatique via Firebase et Replit

## Notes Importantes

- L'application était initialement une application Electron (desktop) mais fonctionne maintenant comme application web
- Le fichier main.js fait référence à "SIMMO 2.0 GESTION.html" qui n'existe pas - ce fichier est pour la version Electron uniquement
- La version web utilise login.html et index.html
- Firebase gère l'authentification et le stockage en temps réel
- Toutes les données sont synchronisées entre appareils via Firebase
