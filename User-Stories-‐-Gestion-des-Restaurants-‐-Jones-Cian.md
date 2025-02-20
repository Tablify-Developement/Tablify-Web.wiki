# User Stories - Gestion des Restaurants

---

## **US001 - Configuration des Horaires d'Ouverture**

**Code**: US001  
**Auteur**: Jones Cian  
**Priorité**: Haute  
**Date de création**: 2025-02-11

---

### **Description**:
**En tant que** Restaurant,  
**Je souhaite** pouvoir configurer mes horaires d'ouverture,  
**Afin de** permettre aux clients de savoir quand je suis disponible pour les réservations.

---

### **Valeur pour le client**:
Permet au restaurant de définir des horaires d'ouverture qui seront visibles pour les clients lors de la recherche et de la réservation, assurant ainsi une expérience fluide et réaliste.

---

### **Critères d'acceptation** :
- Le restaurant peut définir des horaires pour chaque jour de la semaine.
- Les horaires doivent être validés avant d'être enregistrés.
- Un message d'erreur est affiché si les horaires sont incohérents (par exemple, horaires de fermeture avant les horaires d'ouverture).
- Une fois enregistrés, les horaires sont immédiatement visibles sur le profil du restaurant.

---

### **Scénario de test** :
1. **Scénario 1 : Horaires valides**  
   - L'utilisateur remplit le formulaire avec des horaires valides.
   - Le système valide et sauvegarde les horaires.
   - Les horaires sont visibles dans la vue du restaurant.

2. **Scénario 2 : Horaires invalides**  
   - L'utilisateur remplit le formulaire avec des horaires incohérents (ex : heure de fermeture avant heure d'ouverture).
   - Le système affiche un message d'erreur et empêche l'enregistrement.

---

### **Dépendances** :
- Aucune dépendance directe avec d'autres US pour cette fonctionnalité.

---

### **Tâches techniques** :
1. Implémenter un formulaire de saisie des horaires d'ouverture dans l'interface utilisateur (UI).
2. Valider les horaires via le backend en utilisant des règles de validation appropriées.
3. Mettre à jour la base de données pour enregistrer les horaires.
4. Créer des tests automatisés pour la validation des horaires (tests frontend et backend).

---

### **Prérequis techniques** :
- Base de données (PostgreSQL) : Table `restaurants` avec un champ pour les horaires d'ouverture.
- API : Endpoint `POST /restaurants/{id}/hours` pour l'enregistrement des horaires.
- Framework Frontend : ShadCN pour la création des formulaires et validation visuelle.

---

### **Complexité estimée** : Moyenne  
**Durée estimée** : 1 jour  
**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL).

---

### **Liens vers les maquettes** :
- [Lien vers la maquette de configuration des horaires d'ouverture]

---

### **Notes supplémentaires** :
- Ajouter un système de validation côté serveur pour garantir que l'heure de fermeture ne soit jamais avant l'heure d'ouverture.
- Prévoir un cas où un restaurant n'a pas besoin de spécifier des horaires pour certains jours de la semaine (ex: jours fermés).

---

## **US002 - Gestion des Tables Disponibles**

**Code**: US002  
**Auteur**: Jones Cian  
**Priorité**: Haute  
**Date de création**: 2025-02-11

---

### **Description**:
**En tant que** Restaurant,  
**Je souhaite** pouvoir configurer et gérer le nombre de tables disponibles à chaque créneau horaire,  
**Afin de** contrôler la capacité de mon restaurant et éviter les sur-réservations.

---

### **Valeur pour le client**:
Permet au restaurant de gérer ses ressources (tables), d'adapter ses réservations selon la capacité de son établissement, et d'offrir une expérience de réservation en temps réel aux clients.

---

### **Critères d'acceptation** :
- Le restaurant peut définir le nombre de tables disponibles pour chaque créneau horaire.
- Les clients voient en temps réel le nombre de tables disponibles lors de la réservation.
- Un message d'alerte est affiché lorsque toutes les tables sont réservées pour un créneau.
- Les réservations sont automatiquement mises à jour lorsque des tables sont ajoutées ou supprimées.

---

### **Scénario de test** :
1. **Scénario 1 : Réservation avec tables disponibles**  
   - Le restaurant configure les tables disponibles pour un créneau horaire donné.
   - Le client réserve une table. Le nombre de tables disponibles diminue en conséquence.

2. **Scénario 2 : Réservation avec aucune table disponible**  
   - Le client tente de réserver une table pour un créneau déjà complet.
   - Le système affiche un message indiquant que toutes les tables sont réservées.

---

### **Dépendances** :
- Dépend de la **configuration des horaires d'ouverture** (US001) pour fonctionner correctement.

---

### **Tâches techniques** :
1. Implémenter un champ dans le formulaire pour la gestion des tables (nombre de tables disponibles).
2. Créer des endpoints API pour récupérer et mettre à jour les données des tables disponibles.
3. Mettre en place des alertes frontend pour indiquer les créneaux complets.
4. Créer des tests automatisés pour valider la gestion des tables.

---

### **Prérequis techniques** :
- Base de données (PostgreSQL) : Table `tables` associée à chaque restaurant pour gérer la disponibilité des tables.
- API : Endpoint `GET /restaurants/{id}/tables` pour récupérer la disponibilité des tables.
- Frontend : Intégration avec ShadCN pour gérer l'interface de configuration des tables.

---

### **Complexité estimée** : Haute  
**Durée estimée** : 2 jours  
**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL).

---

### **Liens vers les maquettes** :
- [Lien vers la maquette de gestion des tables disponibles]

---

## **US003 - Création et Gestion des Restaurants**

**Code**: US003  
**Auteur**: Jones Cian  
**Priorité**: Haute  
**Date de création**: 2025-02-11

---

### **Description**:
**En tant que** Utilisateur,  
**Je souhaite** pouvoir créer un nouveau restaurant et le lier à des informations de gestion (nom, adresse, contact, etc.),  
**Afin de** permettre au restaurant de commencer à utiliser la plateforme pour gérer ses réservations et ses horaires.

---

### **Valeur pour le client**:
Permet à un restaurant de s'inscrire sur la plateforme, d'être visible pour les clients et de commencer à gérer ses activités de manière centralisée.

---

### **Critères d'acceptation** :
- Le processus de création du restaurant inclut la saisie du nom, de l'adresse, du contact et de la description.
- Le restaurant doit être validé par un administrateur et activé après la confirmation.
- Une fois le restaurant créé, l'utilisateur peut voir et gérer ses informations depuis le backend.
- Un email de confirmation est envoyé à l'email associé au restaurant.

---

### **Scénario de test** :
1. **Scénario 1 : Création d'un restaurant**  
   - L'utilisateur saisit les informations nécessaires pour créer un restaurant.
   - Le restaurant est ajouté à la base de données et visible dans le dashboard de l'administrateur.
   - L'administrateur valide le restaurant.
   - Un email de confirmation est envoyé.

2. **Scénario 2 : Échec de la création (champ manquant)**  
   - L'utilisateur soumet un formulaire incomplet.
   - Le système affiche un message d'erreur et empêche la création du restaurant.

---

### **Dépendances** :
- Dépend de la **gestion des utilisateurs** pour l'authentification et l'envoi de mails.

---

### **Tâches techniques** :
1. Implémenter un formulaire d'inscription pour les restaurants.
2. Créer un backend pour gérer la création et la validation des restaurants.
3. Mettre en place l'envoi d'un email de confirmation via un service comme SendGrid.

---

### **Prérequis techniques** :
- Base de données (PostgreSQL) : Table `restaurants` pour enregistrer les informations des restaurants.
- API : Endpoint `POST /admin/restaurants` pour la création de restaurants.
- Framework Frontend : ShadCN pour les formulaires de création.

---

### **Complexité estimée** : Haute  
**Durée estimée** : 2 jours  
**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL), Email service (SendGrid).

---

### **Liens vers les maquettes** :
- [Lien vers la maquette de création du restaurant]

---

## **US004 - Dashboard Restaurant**

**Code**: US004  
**Auteur**: Jones Cian  
**Priorité**: Haute  
**Date de création**: 2025-02-11

---

### **Description**:
**En tant que** Restaurant,  
**Je souhaite** avoir un dashboard complet qui me permet de visualiser et gérer mes réservations, mes horaires et mes tables,  
**Afin de** mieux organiser mes opérations et améliorer l'expérience client.

---

### **Valeur pour le client**:
Le restaurant peut gérer en temps réel toutes les informations essentielles pour son activité (réservations, horaires, tables), ce qui permet une gestion plus efficace.

---

### **Critères d'acceptation** :
- Le dashboard affiche les réservations actuelles et futures du restaurant.
- Le restaurant peut modifier ses horaires et la disponibilité de ses tables directement depuis le dashboard.
- Des statistiques basiques sont affichées (nombre de réservations par jour, etc.).

---

### **Scénario de test** :
1. **Scénario 1 : Consultation du dashboard**  
   - L'utilisateur accède à son dashboard via un lien sécurisé.
   - Toutes les informations relatives aux réservations et à la gestion des tables sont visibles.

2. **Scénario 2 : Modification des horaires et des tables**  
   - L'utilisateur peut modifier ses horaires et la disponibilité des tables depuis le dashboard.
   - Les modifications sont immédiatement appliquées.

---

### **Dépendances** :
- Dépend des US de **gestion des horaires** (US001) et **gestion des tables** (US002).

---

### **Tâches techniques** :
1. Créer un tableau de bord dynamique avec les informations de réservation, horaires et tables.
2. Implémenter la logique de modification des horaires et des tables depuis le dashboard.
3. Ajouter des statistiques simples sur les réservations.

---

### **Prérequis techniques** :
- Base de données (PostgreSQL) : Tables pour les réservations et les horaires.
- API : Endpoints `GET /restaurants/{id}/dashboard` et `PUT /restaurants/{id}/dashboard`.

---

### **Complexité estimée** : Haute  
**Durée estimée** : 3 jours  
**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL).

---

### **Liens vers les maquettes** :
- [Lien vers la maquette du dashboard restaurant]

---

---

## **US005 - Consultation des Réservations**

**Code**: US005  
**Auteur**: Jones Cian  
**Priorité**: Haute  
**Date de création**: 2025-02-11

---

### **Description**:
**En tant que** Restaurant,  
**Je souhaite** pouvoir consulter toutes les réservations effectuées pour mes créneaux horaires,  
**Afin de** mieux préparer l'accueil des clients et ajuster mes capacités si nécessaire.

---

### **Valeur pour le client**:
Permet au restaurant de suivre les réservations en temps réel, de mieux gérer les afflux et de préparer des réponses adaptées à chaque client.

---

#### **Critères d'acceptation** :
- Le restaurant peut voir toutes les réservations effectuées pour chaque créneau horaire.
- Les réservations doivent afficher le nom du client, l'heure de la réservation, et la table attribuée.
- Les réservations doivent pouvoir être filtrées par date, statut (confirmée, annulée, etc.) et table.
- Un message d'alerte s'affiche si une réservation est annulée ou modifiée.

---

### **Scénario de test** :
1. **Scénario 1 : Consultation des réservations**  
   - L'utilisateur accède à la liste de ses réservations sur le dashboard.
   - Toutes les réservations sont listées, triées par date et heure.
   - L'utilisateur peut filtrer les réservations par date et statut.

2. **Scénario 2 : Filtrage des réservations**  
   - L'utilisateur applique un filtre pour afficher uniquement les réservations confirmées.
   - Le système affiche uniquement les réservations confirmées.

---

### **Dépendances** :
- Dépend des **tables disponibles** et **horaires d'ouverture** (US001 et US002) pour afficher des réservations valides.

---

### **Tâches techniques** :
1. Créer une interface de consultation des réservations dans le dashboard.
2. Implémenter des filtres sur la liste des réservations.
3. Mettre en place des alertes frontend et backend pour les modifications de statut des réservations.

---

### **Prérequis techniques** :
- Base de données (PostgreSQL) : Table `reservations` associée à chaque restaurant, incluant des informations sur le client, l'heure, et le statut de la réservation.
- API : Endpoint `GET /restaurants/{id}/reservations` pour récupérer les réservations.
- Framework Frontend : ShadCN pour l'interface de filtrage et d'affichage des réservations.

---

### **Complexité estimée** : Moyenne  
**Durée estimée** : 1-2 jours  
**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL).

---

### **Liens vers les maquettes** :
- [Lien vers la maquette de consultation des réservations]

---

## **US006 - Annulation d'une Réservation**

**Code**: US006  
**Auteur**: Jones Cian  
**Priorité**: Haute  
**Date de création**: 2025-02-11

---

### **Description**:
**En tant que** Client,  
**Je souhaite** pouvoir annuler une réservation que j'ai effectuée,  
**Afin de** libérer la table pour d'autres clients si mes plans changent.

---

### **Valeur pour le client**:
Permet aux clients de modifier leurs plans sans pénaliser la plateforme et libère la table pour une autre réservation.

---

### **Critères d'acceptation** :
- Le client peut annuler une réservation depuis son espace personnel ou via un lien dans l'email de confirmation.
- L'annulation doit être confirmée par un message affiché à l'utilisateur.
- Une fois annulée, la table devient à nouveau disponible pour d'autres clients.
- Le restaurant et le client reçoivent une notification confirmant l'annulation.

---

### **Scénario de test** :
1. **Scénario 1 : Annulation réussie**  
   - Le client annule une réservation via son espace personnel.
   - Le système envoie une confirmation d'annulation par email et met à jour la disponibilité de la table.

2. **Scénario 2 : Tentative d'annulation après le créneau horaire**  
   - Le client tente d'annuler une réservation après l'heure de la réservation.
   - Le système affiche un message d'erreur et empêche l'annulation.

---

### **Dépendances** :
- Dépend de la **consultation des réservations** (US005) et des **notifications** (US017).

---

### **Tâches techniques** :
1. Implémenter un bouton "Annuler la réservation" sur l'interface utilisateur du client.
2. Créer un endpoint API pour annuler la réservation.
3. Mettre à jour la base de données pour refléter l'annulation de la réservation et la libération de la table.

---

### **Prérequis techniques** :
- Base de données (PostgreSQL) : Mise à jour de la table `reservations` pour gérer le statut d'annulation.
- API : Endpoint `DELETE /reservations/{id}` pour annuler la réservation.
- Service de notifications : SendGrid ou Twilio pour envoyer des emails/SMS de confirmation d'annulation.

---

### **Complexité estimée** : Moyenne  
**Durée estimée** : 1 jour  
**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL), Notification service (SendGrid).

---

### **Liens vers les maquettes** :
- [Lien vers la maquette d'annulation de réservation]

---

## **US007 - Modification d'une Réservation**

**Code**: US007  
**Auteur**: Jones Cian  
**Priorité**: Moyenne  
**Date de création**: 2025-02-11

---

### **Description**:
**En tant que** Client,  
**Je souhaite** pouvoir modifier une réservation que j'ai effectuée,  
**Afin de** changer l'heure ou le nombre de personnes sans devoir annuler ma réservation.

---

### **Valeur pour le client**:
Permet une flexibilité dans les réservations, offrant une meilleure expérience utilisateur en cas de changement de plans.

---

### **Critères d'acceptation** :
- Le client peut modifier l'heure et le nombre de personnes dans sa réservation.
- Les modifications sont sauvegardées et mises à jour sur le profil du restaurant.
- Un email/SMS de confirmation est envoyé après chaque modification.

---

### **Scénario de test** :
1. **Scénario 1 : Modification d'une réservation réussie**  
   - Le client modifie sa réservation (heure et nombre de personnes).
   - Le système met à jour les informations et envoie une confirmation.

2. **Scénario 2 : Tentative de modification après le créneau horaire**  
   - Le client tente de modifier une réservation après l'heure initiale.
   - Le système affiche un message d'erreur.

---

### **Dépendances** :
- Dépend de la **consultation des réservations** (US005) et de la **gestion des tables disponibles** (US002).

---

### **Tâches techniques** :
1. Ajouter une fonctionnalité permettant au client de modifier les détails de sa réservation.
2. Créer un endpoint API pour modifier une réservation existante.
3. Mettre à jour la table `reservations` et la gestion des tables disponibles.

---

### **Prérequis techniques** :
- Base de données (PostgreSQL) : Modification de la table `reservations` pour gérer les modifications.
- API : Endpoint `PUT /reservations/{id}` pour la modification des réservations.
- Service de notifications : SendGrid ou Twilio pour les confirmations de modification.

---

### **Complexité estimée** : Moyenne  
**Durée estimée** : 1 jour  
**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL), Notification service (SendGrid).

---

### **Liens vers les maquettes** :
- [Lien vers la maquette de modification de réservation]

---

## **US008 - Gestion des Avis Clients**

**Code**: US008  
**Auteur**: Jones Cian  
**Priorité**: Moyenne  
**Date de création**: 2025-02-11

---

### **Description**:
**En tant que** Restaurant,  
**Je souhaite** pouvoir consulter et répondre aux avis des clients,  
**Afin de** maintenir une bonne relation avec ma clientèle et améliorer mon service.

---

### **Valeur pour le client**:
Permet au restaurant de recueillir des retours d'expérience, d'améliorer son service, et de maintenir un bon dialogue avec ses clients.

---

### **Critères d'acceptation** :
- Le restaurant peut consulter les avis laissés par les clients.
- Le restaurant peut répondre à un avis.
- Les réponses sont visibles pour tous les utilisateurs.

---

### **Scénario de test** :
1. **Scénario 1 : Consultation des avis**  
   - Le restaurant consulte la liste des avis laissés par les clients.
   - L'avis contient le commentaire et la note attribuée.

2. **Scénario 2 : Réponse à un avis**  
   - Le restaurant répond à un avis et la réponse est visible pour tous les utilisateurs.

---

### **Dépendances** :
- Dépend de l'**authentification des utilisateurs** et des **réservations** (US003, US005).

---

### **Tâches techniques** :
1. Implémenter une interface d'affichage des avis dans le dashboard du restaurant.
2. Créer un endpoint API pour récupérer et répondre aux avis.

---

### **Prérequis techniques** :
- Base de données (PostgreSQL) : Table `reviews` associée aux restaurants et clients.
- API : Endpoint `GET /restaurants/{id}/reviews` et `POST /reviews/{id}/reply`.

---

### **Complexité estimée** : Moyenne  
**Durée estimée** : 2 jours  
**Ressources** : Frontend (React, ShadCN), Backend (Node.js, PostgreSQL).

---

### **Liens vers les maquettes** :
- [Lien vers la maquette de gestion des avis clients]

