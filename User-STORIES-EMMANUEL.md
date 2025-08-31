# 🚀 US001 – Modification de l’intensité des centres d’intérêt
**Code : US001**  
**Auteur : Narcisi Emmanuel**  
**Priorité : Moyenne**  
**Date de création : 27/08/2025**

## 🔷 Description
En tant qu’utilisateur,  
Je souhaite pouvoir modifier l’intensité de mes centres d’intérêt (de 1 à 5),  
Afin de recevoir des recommandations plus personnalisées.

## 🔷 Valeur pour le client
Permet à l’utilisateur d’affiner ses préférences et d’obtenir des suggestions plus pertinentes (restaurants, convives, événements).

## 🔷 Critères d’acceptation
- Un slider ou des étoiles permettent de choisir l’intensité (1–5).  
- La modification est sauvegardée automatiquement.  
- Les préférences sont mises à jour en temps réel.  
- Validation côté client et serveur (valeur entre 1 et 5).

## 🔷 Scénario de test
1. L’utilisateur ajuste un centre d’intérêt à 4/5 → Sauvegarde immédiate → Confirmation affichée.  
2. L’utilisateur entre une valeur invalide (ex. 6) → Erreur affichée, pas de sauvegarde.  
3. L’utilisateur change plusieurs centres d’intérêt rapidement → Toutes les valeurs sont bien enregistrées.

## 🔷 Dépendances
- API de gestion des centres d’intérêt.  
- Interface utilisateur existante.

## 🔷 Tâches Techniques
- Implémenter le composant UI (slider/étoiles).  
- Mettre à jour l’API PATCH `/user/interests/:id`.  
- Gérer la sauvegarde automatique avec feedback visuel.  
- Écrire des tests unitaires et e2e.

## 🔷 Prérequis techniques
- DB : Table `user_interests` avec champ `intensity` (1–5).  
- API : Endpoint de mise à jour des centres d’intérêt.  
- Frontend : React – composant dynamique pour gestion de l’intensité.



# 🚀 US002 – Recommandations de restaurants selon mes intérêts
**Code : US002**  
**Auteur : Narcisi Emmanuel**  
**Priorité : Haute**  
**Date de création : 27/08/2025**

## 🔷 Description
En tant qu’utilisateur,  
Je souhaite voir une section de restaurants recommandés selon mes centres d’intérêt et leur intensité,  
Afin de découvrir facilement les meilleures options adaptées à mon profil.

## 🔷 Valeur pour le client
Améliore la pertinence des suggestions et augmente les chances de réserver un restaurant apprécié.

## 🔷 Critères d’acceptation
- Section “Recommandés pour vous” affichée.  
- Affichage d’un score de correspondance (ex : 90%).  
- Filtres par catégorie d’intérêt disponibles.  
- Restaurants triés par pertinence (score de matching).

## 🔷 Scénario de test
1. L’utilisateur avec plusieurs intérêts voit une liste de restaurants classés par correspondance.  
2. L’utilisateur filtre par “Cuisine italienne” → seuls les restaurants correspondants apparaissent.  
3. Aucun restaurant correspondant → message d’empty state affiché avec CTA pour élargir les filtres.

## 🔷 Dépendances
- Algorithme de matching v2.  
- Données utilisateur complètes.

## 🔷 Tâches Techniques
- Implémenter l’algorithme de matching (pondération par intensité).  
- Créer le composant UI des cartes restaurants avec score.  
- Développer les filtres et tri.  
- Optimiser les performances (caching).

## 🔷 Prérequis techniques
- DB : Table `restaurants`, table `user_interests`, table `recommendations`.  
- API : Endpoint GET `/recommendations/restaurants`.  
- Frontend : Section React avec tri et filtres.
# 🚀 US003 – Vérification des restaurants (Administrateur)
**Code : US003**  
**Auteur : Narcisi Emmanuel**  
**Priorité : Moyenne**  
**Date de création : 27/08/2025**

## 🔷 Description
En tant qu’administrateur,  
Je souhaite approuver ou rejeter les nouveaux restaurants soumis,  
Afin de garantir la qualité et la fiabilité de la plateforme.

## 🔷 Valeur pour le client
Assure que seuls des restaurants vérifiés apparaissent, renforçant la confiance des utilisateurs.

## 🔷 Critères d’acceptation
- Tableau de bord listant les restaurants en attente.  
- Boutons d’approbation et de rejet (commentaire obligatoire en cas de rejet).  
- Notification email envoyée au propriétaire.  
- Historique des décisions conservé.

## 🔷 Scénario de test
1. L’admin approuve un restaurant → statut mis à jour, email envoyé au propriétaire.  
2. L’admin rejette avec motif → statut = rejeté, email avec motif envoyé.  
3. L’admin essaie d’approuver un restaurant déjà traité → erreur affichée.

## 🔷 Dépendances
- Système d’authentification admin.  
- Service email.

## 🔷 Tâches Techniques
- Créer l’interface d’administration.  
- Développer endpoints `/admin/restaurants/:id/approve|reject`.  
- Intégrer le service d’envoi d’email.  
- Journaliser toutes les actions.

## 🔷 Prérequis techniques
- DB : Table `restaurants` avec champ `status` (pending, approved, rejected).  
- API : Admin endpoints sécurisés.  
- Frontend : Dashboard React pour l’administration.
# 🚀 US004 – Voir avec qui je partage une table
**Code : US004**  
**Auteur : Narcisi Emmanuel**  
**Priorité : Haute**  
**Date de création : 27/08/2025**

## 🔷 Description
En tant qu’utilisateur,  
Je souhaite voir les profils des autres convives avant de réserver une table,  
Afin de choisir une expérience sociale qui me convient.

## 🔷 Valeur pour le client
Permet aux utilisateurs de vivre une expérience sociale enrichissante, en choisissant des tables avec des personnes compatibles.

## 🔷 Critères d’acceptation
- Affichage des profils des convives (nom, avatar, bio courte).  
- Mise en avant des centres d’intérêt communs.  
- Score de compatibilité affiché.  
- Option “Changer de table” proposée.

## 🔷 Scénario de test
1. L’utilisateur voit 3 autres convives avec leurs centres d’intérêt communs.  
2. L’utilisateur clique sur “Changer de table” → suggestions alternatives proposées.  
3. L’utilisateur non connecté → redirigé vers la connexion.

## 🔷 Dépendances
- API profils utilisateurs.  
- Algorithme de compatibilité.

## 🔷 Tâches Techniques
- Développer endpoint GET `/tables/:id/attendees`.  
- Implémenter calcul de compatibilité (vecteurs intérêts/intensité).  
- Créer composant UI `TablePreview`.  
- Gérer l’option de changement de table.

## 🔷 Prérequis techniques
- DB : Table `table_attendees`.  
- API : Endpoint compatibilité convives.  
- Frontend : Composant affichage convives.
