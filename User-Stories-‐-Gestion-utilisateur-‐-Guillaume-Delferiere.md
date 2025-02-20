## 🚀 US013 - Inscription d'un utilisateur
**Code** :US013

**Auteur** : Guillaume DELFERIERE

**Priorité** : Haute

**Date de création** : 18-02-2025

### 🔷 Description
**En tant que** nouvel  utilisateur,

**Je souhaite** pouvoir m'inscrire via un formulaire

**Afin de** créer un compte et accéder aux fonctionnalités de l'application

### 🔷 Valeur pour le client
Permet aux nouveaux utilisateurs d'accéder à l'application et d'utiliser ses fonctionnalités,
comme la réservation de tables

### 🔷 Critères d'acceptation

- Un formulaire doit contenir les champs : nom, prénom, email, mot de passe avec confirmation
- Une validation des champs est effectuée (mot de passe sécurisé, email valide)
- Un email de confirmation est envoyé à l'utilisateur après l'inscription
  (à voir si c'est possible ou pas)

### 🔷 Scénario de test
1. **Scénario 1 : Inscription réussie**
    1. L'utilisateur remplit le formulaire avec des informations valides
    2. Le compte est créé dans la base de données
    3. (Un email de confirmation est envoyé)
2. **Scénario 2 : Inscription échouée (email déjà utilisé)**
    1. L'utilisateur tente de s'inscrire avec un email déjà existant
    2. Un message d'erreur s'affiche indiquant que le mail est déjà pris
3. **Scénario 3 : Inscription échouée (mot de passe trop faible)**
    1. L'utilisateur entre un mot de passe ne respectant pas les critères de sécurité
    2. Le système affiche une erreur demandant un mot de passe plus sécurisé

### 🔷 Dépendances

- (Dépend du système de gestion des mails pour l'envoi du mail de confirmation)

### 🔷 Tâches Techniques
1. Implémenter un formulaire d'inscription avec validation
2. Développer la logique backend pour la création d'un compte utilisateur
3. (Mettre en place l'envoi d'un email de confirmation via un service (SendGrid par exemple))

### 🔷 Prérequis techniques

- Base de données (PostgreSQL) : Table **users** avec les champs **id, nom, prenom, email, password_hash, is_verified**
- API : endpoint **Post /auth/register** pour gérer l'inscription
- Frontend : Formulaire d'inscription en React avec validation des champs

### 🔷 Complexité estimée : Moyenne
**Durée estimée** : 1 jour 

**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL), Email service (SendGrid)
***
## 🚀 US014 - Connexion utilisateur
**Code** : US014

**Auteur** : Guillaume DELFERIERE

**Priorité** : Haute

**Date de création** : 18-02-2025

### 🔷 Description
**En tant qu'** utilisateur enregistré,

**Je souhaite** pouvoir me connecter en utilisant mon email et mon mot de passe,

**Afin d'** accéder à mon compte et utiliser les fonctionnalités de l'application

### 🔷 Valeur pour le client
Permet aux utilisateurs enregistrés d'accéder à leurs réservations et préférences personnelles

### 🔷 Critères d'acceptation :

- La connexion se fait via un formulaire avec un email et un mot de passe
- Un message d'erreur s'affiche en cas d'identifiant incorrects
- Une session utilisateur est créée après connexion

### 🔷 Scénario de test
1. **Scénario 1 : Connexion réussie**
    1. L'utilisateur entre son identifiant et son mot de passe correctement
    2. La session est créée et l'utilisateur est redirigé vers son espace personnel
2. **Scénario 2 : Connexion échouée (mot de passe incorrect)**
    1. L'utilisateur entre un mauvais mot de passe
    2. Un message d'erreur s'affiche indiquant que les informations sont incorrectes
3. **Scénario 3 : Connexion échouée (compte inexistant)**
    1. L'utilisateur tente de se connecter avec un email non enregistré
    2. Le système affiche un message indiquant que le compte n'existe pas

### 🔷 Dépendances
Dépend du système de gestion des sessions utilisateur et de la base de données utilisateur

### 🔷 Tâches Techniques
1. Implémenter un formulaire de connexion avec validation des champs
2. Développer la logique backend pour l'authentification des utilisateurs
3. Mettre en place la gestion des sessions et tokens d'authentification (JWT)

### 🔷 Prérequis techniques

- Base de données (PostgreSQL) : Table **users** avec les champs **email, password_hash**
- API : Endpoint **Post /auth/login** pour gérer la connexion
- Frontend : Formulaire de connexion en React avec gestion des erreurs

### 🔷 Complexité estimée : Moyenne
**Durée estimée** : 1 jour 

**Ressources** : Frontend(React, ShadCN), Backend(Node.js, PostgreSQL)
***

## 🚀 US015 - Interface utilisateur

**Code**: US015  
**Auteur**: Guillaume DELFERIERE  
**Priorité**: Haute  
**Date de création**: 18-02-2025

### 🔷 **Description**
**En tant qu'** utilisateur connecté,  
**Je souhaite** avoir une interface utilisateur **Settings** avec des rubriques regroupant les informations personnelles, les préférences, les centres d'intérêt,  
**Afin d'** avoir une centralisation de mes informations.


### 🔷 **Valeur pour le client**
Permet à l'utilisateur d'avoir toutes ses informations regroupées sur une seule page pour améliorer son expérience d'utilisation.


### 🔷 **Critères d'acceptation**
- Une page **Settings** regroupant des rubriques sur les informations personnelles, les préférences et les centres d'intérêt.
- Les modifications sont enregistrées et appliquées immédiatement.
- L'interface est intuitive et facile à naviguer.


### 🔷 **Scénario de test**
1. **Scénario 1 : Accès à la page Settings**
   - L'utilisateur se connecte à son compte.
   - L'utilisateur accède à la page **Settings**.
   - La page affiche les rubriques : Informations personnelles, Préférences, Centres d'intérêt.

2. 🔷 **Scénario 2 : Modification des informations personnelles**
   - L'utilisateur accède à la rubrique "Informations personnelles".
   - L'utilisateur modifie son nom et enregistre les changements.
   - Les modifications sont enregistrées et affichées immédiatement.

3. 🔷 **Scénario 3 : Modification des préférences**
   - L'utilisateur accède à la rubrique "Préférences".
   - L'utilisateur modifie ses préférences de langue et enregistre les changements.
   - Les modifications sont appliquées immédiatement à l'interface.

4. 🔷 **Scénario 4 : Modification des centres d'intérêt**
   - L'utilisateur accède à la rubrique "Centres d'intérêt".
   - L'utilisateur ajoute un nouveau centre d'intérêt et enregistre les changements.
   - Les modifications sont enregistrées et utilisées pour les recommandations.


### 🔷 **Dépendances**
- Dépend de la **gestion des utilisateurs** pour l'authentification et la récupération des informations.
- Dépend de la **gestion des préférences** et des **centres d'intérêt** pour l'affichage et la mise à jour des données.
 

### 🔷 **Tâches techniques**
1. Implémenter une page **Settings** avec différentes rubriques (Informations personnelles, Préférences, Centres d'intérêt).
2. Créer des formulaires pour chaque rubrique permettant la modification des données.
3. Mettre en place la sauvegarde immédiate des modifications dans la base de données.
4. Assurer la synchronisation des modifications avec l'interface utilisateur.
 

### 🔷 **Prérequis techniques**
- Base de données (PostgreSQL) : Tables `users`, `preferences`, `interests` pour stocker les informations.
- API : Endpoints pour la récupération et la mise à jour des informations (`GET /users/settings`, `PUT /users/settings`).
- Framework Frontend : ShadCN pour les interfaces utilisateur et les formulaires.


### 🔷 **Complexité estimée**
**Durée estimée** : 1 jour  
**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL).
 
*** 
## 🚀 US016 - Mise à jour des préférences utilisateur
**Code** : US016

**Auteur** : Guillaume DELFERIERE

**Priorité** : Haute

**Date de création** : 18-02-2025

### 🔷 Description
**En tant qu'** utilisateur connecté,

**Je souhaite** pouvoir mettre à jour mes préférences (langue, notifications, etc.)

**Afin de** personnaliser mon expérience sur la plateforme

### 🔷 Valeur pour le client
Permet à l'utilisateur de personnaliser son expérience en fonction de ses préférences, 
améliorant ainsi son confort d'utilisation

### 🔷 Critères d'acceptation :

- Une rubrique **Préférences** dans la page **Settings** permet l'édition des préférences
- Les modifications sont enregistrées et appliquées immédiatement
- Les préférences sont utilisées pour personnaliser l'interface et les notifications

### 🔷 Scénario de test
1. **Scénario 1 : Mise à jour des préférences**
   1. L'utilisateur accède à la page **Préférences**
   2. L'utilisateur modifie ses préférences et enregistre les changements
   3. Les préférences sont mises à jour dans la base de données
2. **Scénario 2 : Application des préférences**
   1. L'utilisateur modifie la langue de l'interface
   2. L'interface est immédiatement mise à jour avec la nouvelle langue


### 🔷 Dépendances
Dépend du système de gestion des utilisateurs pour l'authentification et la récupération des préférences

### 🔷 Tâches Techniques
1. Implémenter une rubrique **Préférences** dans la page settings avec un formulaire d'édition
2. Enregistrer les préférences dans la base de données
3. Appliquer les préférences à l'interface et aux notifications

### 🔷 Prérequis techniques

- Base de données (PostgreSQL) : Table **preferences** pour enregistrer les préférences des utilisateurs
- API : Endpoint **Put /users/preferences** pour la mise à jour des préférences
- Framework Frontend : ShadCN pour les formulaires de modifications

### 🔷 Complexité estimée : Moyenne
**Durée estimée** : 1 jour

**Ressources** : Frontend(React, ShadCN), Backend(Node.js, PostgreSQL)
***

## 🚀 US017 - Mise à jour des centres d'intérêts
**Code** : US017

**Auteur** : Guillaume DELFERIERE

**Priorité** : Haute

**Date de création** : 18-02-2025

### 🔷 Description:
**En tant que** utilisateur connecté,  
**Je souhaite** pouvoir mettre à jour mes centres d'intérêt (sports, musique, voyages, etc.),  
**Afin de** recevoir des recommandations personnalisées. 

### 🔷 Valeur pour le client:
Permet à l'utilisateur de recevoir des recommandations 
et des contenus personnalisés en fonction de ses centres d'intérêt.  

### 🔷 Critères d'acceptation
- Une rubrique **Centres d'intérêt** dans la page **Settings** permet l’édition des centres d'intérêt.
- Les modifications sont enregistrées et utilisées pour les recommandations.
- Les recommandations sont mises à jour en fonction des nouveaux centres d'intérêt.  

### 🔷 Scénario de test :
1. **Scénario 1 : Mise à jour des centres d'intérêt**
   - L'utilisateur accède à la page "Centres d'intérêt".
   - L'utilisateur modifie ses centres d'intérêt et enregistre les changements.
   - Les centres d'intérêt sont mis à jour dans la base de données.

2. **Scénario 2 : Application des centres d'intérêt**
   - L'utilisateur ajoute un nouveau centre d'intérêt.
   - Le système propose des recommandations basées sur le nouveau centre d'intérêt.  

### 🔷 Dépendances :
- Dépend de la **gestion des utilisateurs** pour l'authentification et la récupération des centres d'intérêt.  

### 🔷 Tâches techniques :
1. Implémenter une rubrique **Centres d'intérêt** dans la page **Settings** avec un formulaire d'édition.
2. Enregistrer les centres d'intérêt dans la base de données.
3. Utiliser les centres d'intérêt pour les recommandations.  

### 🔷 Prérequis techniques :
- Base de données (PostgreSQL) : Table `interests` pour enregistrer les centres d'intérêt des utilisateurs.
- API : Endpoint `PUT /users/interests` pour la mise à jour des centres d'intérêt.
- Framework Frontend : ShadCN pour les formulaires de modification. 

### 🔷 Complexité estimée : Moyenne
**Durée estimée** : 1 jour  
**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL).

## 🚀 US018 - Suppression du compte utilisateur
**Code** : US018

**Auteur** : Guillaume DELFERIERE

**Priorité** : Moyenne

**Date de création** : 18-02-2025

### 🔷 Description
**En tant qu'** utilisateur,

**Je souhaite** pouvoir supprimer définitivement mon compte,

**Afin de** ne plus utiliser l'application et de supprimer mes données

### 🔷 Valeur pour le client
Permet à l'utilisateur de supprimer son compte et toutes ses données personnelles de la plateforme,
assurant ainsi le respect de sa vie privée

### 🔷 Critères d'acceptation
1. Une option de suppression disponible dans les paramètres du compte
2. Une confirmation est requise avant suppression
3. Toutes les données personnelles de l'utilisateur sont supprimées de la base de données

### 🔷 Scénario de test
1. **Scénario 1 : Suppression du compte**
   1. L'utilisateur accède aux paramètres de son compte
   2. L'utilisateur clique sur l'option de suppression du compte
   3. Le système demande une confirmation
   4. L'utilisateur confirme la suppression
   5. Le compte et les données associées sont supprimés de la base de données
2. Scénario 2 : Annulation de la suppression**
   1. L'utilisateur accède aux paramètres du compte
   2. L'utilisateur clique sur l'option de suppression du compte
   3. Le système demande une confirmation
   4. L'utilisateur annule la suppression
   5. Le compte reste actif et les données sont conservées

### 🔷 Dépendances
Dépend de la gestion des utilisateurs pour l'authentification et la suppression des données

### 🔷 Tâches Techniques
1. Implémenter une option de suppression de compte dans les paramètres
2. Mettre en place une confirmation avant suppression
3. Supprimer toutes les données personnelles de l'utilisateur de la base de données

### 🔷 Prérequis techniques
1. Base de données(PostgreSQL) : Table **users** pour enregistrer les informations des utilisateurs
2. API : Endpoint **DELETE /users** pour la suppression de compte
3. Framework Frontend : ShadCN pour les interfaces de paramètres

### 🔷 Complexité estimée : Moyenne
**Durée estimée** : 1 jour

**Ressources** : Frontend(React, ShadCN), Backend(Node.js, PostgreSQL)
***

## 🚀 US019 - Déconnexion d'un utilisateur
**Code** : US019

**Auteur** : Guillaume DELFERIERE

**Priorité** : Moyenne

**Date de création** : 18-02-2025

### 🔷 Description
**En tant qu'** utilisateur connecté,

**Je souhaite** pouvoir me déconnecter,

**Afin de** sécuriser mon compte et mettre fin à ma session

### 🔷 Valeur pour le client
Assure la sécurité du compte utilisateur et évite les accés non autorisés

### 🔷 Critères d'acceptation

- Un bouton **Déconnexion** est accessible depuis l'interface utilisateur
- La session utilisateur est détruite après la déconnexion
- L'utilisateur est redirigé vers la page d'accueil après la déconnexion

### 🔷 Scénario de test
1. **Scénario 1 : Déconnexion réussie**
   1. L'utilisateur clique sur **Déconnexion**
   2. La session est supprimée
   3. L'utilisateur est redirigé vers la page d'accueil
2. **Scénario 2 : Tentative d'accès après déconnexion**
   1. L'utilisateur se déconnecte
   2. L'utilisateur tente d'accéder à une page protégée
   3. Le système redirige l'utilisateur vers une page de connexion

### 🔷 Dépendances
Dépend du système des gestions des utilisateurs pour l'authentification et la gestion des sessions

### 🔷 Tâches Techniques
1. Ajout d'un bouton **Déconnexion** dans l'interface utilisateur
2. Invalider la session côté serveur lors de la déconnexion
3. Rediriger l'utilisateur vers la page de connexion ou d'accueil après la déconnexion

### 🔷 Prérequis techniques

- Base de données (PostgreSQL) : Table **sessions** pour gérer les sessions utilisateurs
- API : Endpoint **Post /users/logout** pour la déconnexion
- Framework Frontend : ShadCN pour les interfaces utilisateur

### 🔷 Complexité estimée : Faible

- **Durée estimée** : 1 jour
- **Ressources** : Frontend (React, ShadCN), Backend(Node.js, PostgreSQL)
***

