# Présentation du Projet

## Introduction au Projet
Ce projet est une application mobile offrant une expérience utilisateur intuitive et sécurisée, avec une gestion avancée d'authentification et des fonctionnalités interactives. L'application est construite avec un stack moderne :

* **Front-end** : React Native avec **Expo**
* **Back-end** : NestJS
* **Base de données** : SQLite

## Fonctionnalités Clés

### Authentification
Authentification sécurisée via **JSON Web Tokens (JWT)**, garantissant un accès restreint aux utilisateurs authentifiés.
**AsyncStorage**est utilisé pour stocker les tokens et les informations utilisateur localement, assurant une session persistante.

### Navigation Conditionnelle
Redirection automatique vers la page d'accueil si un JWT valide est présent (géré dans `CheckAccount.js`).

### Gestion des Données Utilisateurs
Extraction et utilisation des données utilisateur depuis le token JWT, pour récupérer le pseudo ou afficher des informations profil (implémenté dans `AuthUtils.js`).

### Communication API
Appels API centralisés via le module `fetch.js`, avec configuration dynamique des requêtes selon les paramètres fournis.
Prend en charge les méthodes HTTP (GET, POST, PUT, PATCH) et les en-têtes pour garantir la sécurité et l'intégrité des données.

### Téléchargement de Fichiers
Téléchargement de fichiers via l'API, permettant aux utilisateurs de récupérer des documents spécifiques.


## Architecture du Projet
L'architecture du projet est modulaire, avec une séparation claire des responsabilités entre le front-end, le back-end et la base de données.

### Front-End
**Framework : React Native** avec **Expo**pour une compatibilité multiplateforme (iOS et Android).
* **Modules principaux** : 
* * `CheckAccount.js` : Vérification de l'authentification utilisateur.
* * `AuthUtils.js` : Gestion des données utilisateur (extraction du pseudo, vérification du token).
* * `fetch.js` : Module de communication API, rendant les appels réseau modulaires et maintenables.

### Back-End
* **Framework : NestJS** pour gérer les requêtes utilisateurs et les opérations CRUD avec la base de données.
* **Structure**:
* * **Contrôleurs**: Gestion des routes et des requêtes API.
* * **Services**: Contiennent la logique métier pour traiter les demandes.
* * **Modules**: Organisent les fonctionnalités en unités indépendantes et réutilisables.

### Base de Données
* **SQLite**: Base de données relationnelle légère, adaptée aux applications mobiles en raison de sa faible empreinte mémoire.


Technologies et Packages Utilisés

### Front-End
* **React Native** : Framework pour le développement d'applications mobiles multiplateformes.
* **Expo** : Plateforme de développement pour accélérer la création d'applications React Native.
* **@react-native-async-storage/async-storage** : Stockage persistant côté client pour gérer les informations d'authentification.

### Back-End
* **NestJS**: Framework Node.js pour construire des applications web robustes et scalables.
* **SocketIO** est mis en place afin que le serveur puisse contacter le client

### Base de Données
* **SQLite**: Base de données légère, parfaite pour les applications nécessitant un stockage local.

### Autres Packages
* **jsonwebtoken**: Génération et vérification de tokens JWT pour l'authentification.
* **Headers**: Gestion des en-têtes HTTP dans `fetch.js`.
* **URLSearchParams**: Simplifie l’ajout de paramètres de requête pour les méthodes GET dans `fetch.js`.
* **SocketIO**


## Conclusion
Cette application repose sur une architecture modulaire permettant une séparation claire des responsabilités. Elle assure une gestion sécurisée de l'authentification grâce à JWT et AsyncStorage, et le back-end en NestJS garantit une API performante et maintenable. SQLite est adapté pour le stockage léger des données sur appareils mobiles. Ce projet fournit ainsi une base solide et extensible pour une application mobile performante et sécurisée.