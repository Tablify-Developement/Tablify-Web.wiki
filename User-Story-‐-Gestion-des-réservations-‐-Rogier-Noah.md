## 🚀 US008 - Recherche de restaurants
**Code** : US008

**Auteur** : Rogier Noah

**Priorité** : Haute

**Date de création** : 24/02/2025

### 🔷 Description
**En tant que** client,

**Je souhaite** pouvoir rechercher des restaurants en fonction de critères tels que la localisation, le type de cuisine, et les disponibilités,

**Afin de** trouver un restaurant qui correspond à mes préférences et réserver une table.

### 🔷 Valeur pour le client
Permet aux clients de trouver facilement des restaurants qui correspondent à leurs critères de recherche, facilitant ainsi la réservation de tables.

### 🔷 Critères d'acceptation

- Un formulaire de recherche permet de filtrer les restaurants par localisation, type de cuisine, et disponibilités.
- Les résultats de la recherche sont affichés en temps réel.
- Les restaurants disponibles sont triés par pertinence.

### 🔷 Scénario de test
1. **Scénario 1 : Recherche réussie**
    1. L'utilisateur remplit le formulaire de recherche avec des critères valides.
    2. Les résultats de la recherche sont affichés avec les restaurants correspondants.
2. **Scénario 2 : Aucun résultat trouvé**
    1. L'utilisateur remplit le formulaire de recherche avec des critères trop restrictifs.
    2. Un message indique qu'aucun restaurant ne correspond aux critères.
3. **Scénario 3 : Recherche avec filtres**
    1. L'utilisateur applique des filtres supplémentaires (ex : notation, prix).
    2. Les résultats sont mis à jour en fonction des filtres appliqués.

### 🔷 Dépendances
- Dépend de la base de données des restaurants pour récupérer les informations.
- Dépend du système de gestion des disponibilités pour afficher les restaurants disponibles.

### 🔷 Tâches Techniques
1. Implémenter un formulaire de recherche avec filtres.
2. Développer la logique backend pour récupérer les restaurants correspondants.
3. Afficher les résultats de la recherche en temps réel.

### 🔷 Prérequis techniques

- Base de données (PostgreSQL) : Table **restaurants** avec les champs **id, nom, localisation, type_cuisine, disponibilités**.
- API : Endpoint **GET /restaurants/search** pour gérer la recherche.
- Frontend : Formulaire de recherche en React avec gestion des filtres.

### 🔷 Complexité estimée : Moyenne
**Durée estimée** : 2 jours 

**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL)
***


## 🚀 US009 - Réservation d'une table
**Code** : US009

**Auteur** : Rogier Noah

**Priorité** : Haute

**Date de création** : 24/02/2025

### 🔷 Description
**En tant que** client,

**Je souhaite** pouvoir réserver une table dans un restaurant sélectionné,

**Afin de** garantir ma place à la date et l'heure souhaitées.

### 🔷 Valeur pour le client
Permet aux clients de réserver une table en ligne, évitant ainsi les attentes et les désagréments liés à la réservation téléphonique.

### 🔷 Critères d'acceptation

- Un formulaire de réservation permet de sélectionner la date, l'heure, et le nombre de personnes.
- La réservation est confirmée par e-mail/SMS.
- Les disponibilités sont mises à jour en temps réel.

### 🔷 Scénario de test
1. **Scénario 1 : Réservation réussie**
    1. L'utilisateur sélectionne un restaurant et remplit le formulaire de réservation.
    2. La réservation est confirmée et un e-mail/SMS est envoyé.
2. **Scénario 2 : Réservation échouée (plus de disponibilités)**
    1. L'utilisateur tente de réserver une table à une heure déjà complète.
    2. Un message d'erreur indique qu'aucune table n'est disponible.
3. **Scénario 3 : Modification de la réservation**
    1. L'utilisateur modifie la date ou l'heure de sa réservation.
    2. La réservation est mise à jour et un e-mail/SMS de confirmation est envoyé.

### 🔷 Dépendances
- Dépend du système de gestion des disponibilités pour vérifier les créneaux disponibles.
- Dépend du système de notifications pour l'envoi des confirmations.

### 🔷 Tâches Techniques
1. Implémenter un formulaire de réservation avec sélection de la date et de l'heure.
2. Développer la logique backend pour enregistrer la réservation.
3. Intégrer un service de notifications pour l'envoi des confirmations.

### 🔷 Prérequis techniques

- Base de données (PostgreSQL) : Table **reservations** avec les champs **id, restaurant_id, user_id, date, heure, nombre_personnes**.
- API : Endpoint **POST /reservations** pour gérer la réservation.
- Frontend : Formulaire de réservation en React avec sélection de la date et de l'heure.

### 🔷 Complexité estimée : Haute
**Durée estimée** : 3 jours 

**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL), Service de notifications (Twilio, SendGrid)
***


## 🚀 US0010 - Confirmation de réservation par e-mail/SMS
**Code** : US0010

**Auteur** : Rogier Noah

**Priorité** : Moyenne

**Date de création** : 24/02/2025

### 🔷 Description
**En tant que** client,

**Je souhaite** recevoir une confirmation de ma réservation par e-mail ou SMS,

**Afin de** avoir une preuve de ma réservation et être informé des détails.

### 🔷 Valeur pour le client
Assure que le client reçoit une confirmation de sa réservation, renforçant ainsi la confiance dans le système de réservation.

### 🔷 Critères d'acceptation

- Un e-mail/SMS est envoyé après chaque réservation réussie.
- Le message contient les détails de la réservation (date, heure, restaurant).
- Le système gère les échecs d'envoi de notifications.

### 🔷 Scénario de test
1. **Scénario 1 : Envoi réussi**
    1. L'utilisateur effectue une réservation.
    2. Un e-mail/SMS est envoyé avec les détails de la réservation.
2. **Scénario 2 : Échec d'envoi**
    1. L'utilisateur effectue une réservation, mais le service de notifications est indisponible.
    2. Le système enregistre l'échec et tente de renvoyer la notification plus tard.

### 🔷 Dépendances
- Dépend du système de notifications pour l'envoi des e-mails/SMS.

### 🔷 Tâches Techniques
1. Intégrer un service de notifications (Twilio, SendGrid).
2. Configurer les templates d'e-mails/SMS pour les confirmations de réservation.
3. Gérer les échecs d'envoi et les relances.

### 🔷 Prérequis techniques

- Service de notifications (Twilio, SendGrid).
- API : Endpoint **POST /notifications** pour l'envoi des confirmations.
- Base de données : Table **notifications** pour enregistrer les tentatives d'envoi.

### 🔷 Complexité estimée : Moyenne
**Durée estimée** : 2 jours 

**Ressources** : Backend (Node.js), Service de notifications (Twilio, SendGrid)
***


## 🚀 US0011 - Annulation de réservation
**Code** : US0011

**Auteur** : Rogier Noah

**Priorité** : Moyenne

**Date de création** : 24/02/2025

### 🔷 Description
**En tant que** client,

**Je souhaite** pouvoir annuler une réservation,

**Afin de** libérer ma table si je ne peux plus venir.

### 🔷 Valeur pour le client
Permet aux clients de gérer leurs réservations de manière flexible, en annulant si nécessaire, et de libérer des tables pour d'autres clients.

### 🔷 Critères d'acceptation

- Une option d'annulation est disponible dans les détails de la réservation.
- La réservation est supprimée de la base de données après annulation.
- Un e-mail/SMS de confirmation d'annulation est envoyé.

### 🔷 Scénario de test
1. **Scénario 1 : Annulation réussie**
    1. L'utilisateur accède aux détails de sa réservation.
    2. L'utilisateur clique sur l'option d'annulation.
    3. La réservation est supprimée et un e-mail/SMS de confirmation est envoyé.
2. **Scénario 2 : Annulation après délai**
    1. L'utilisateur tente d'annuler une réservation après le délai autorisé.
    2. Un message d'erreur indique que l'annulation n'est plus possible.

### 🔷 Dépendances
- Dépend du système de gestion des réservations pour supprimer la réservation.
- Dépend du système de notifications pour l'envoi des confirmations d'annulation.

### 🔷 Tâches Techniques
1. Implémenter une option d'annulation dans les détails de la réservation.
2. Développer la logique backend pour supprimer la réservation.
3. Intégrer un service de notifications pour l'envoi des confirmations d'annulation.

### 🔷 Prérequis techniques

- Base de données (PostgreSQL) : Table **reservations** pour enregistrer les réservations.
- API : Endpoint **DELETE /reservations** pour gérer l'annulation.
- Service de notifications (Twilio, SendGrid).

### 🔷 Complexité estimée : Moyenne
**Durée estimée** : 2 jours 

**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL), Service de notifications (Twilio, SendGrid)
***