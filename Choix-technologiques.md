# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# Choix des technologies

## 1. Backend

### Technologies choisies avec justification

Nous avons choisi **Node.js** avec **Express.js** pour le backend.

#### 1.1 Justification du choix

- **Performance et scalabilité** : Modèle asynchrone et non-bloquant, idéal pour les applications en temps réel.
- **Écosystème riche** : Large variété de modules disponibles via NPM.
- **Uniformité du langage** : Utilisation de JavaScript sur toute la stack.

#### Comparaison

- **Django (Python)** : Moins adapté aux systèmes asynchrones.
- **Spring Boot (Java)** : Plus complexe et lourd.

---

## 2. Backend : base de données

### Technologies choisies avec justification

Nous avons choisi **PostgreSQL** comme base de données.

#### 2.1 Justification du choix

- **Fiabilité et intégrité** : Support ACID complet.
- **Performance** : Meilleure gestion des transactions complexes.
- **Extensibilité** : Support natif du JSON tout en restant SQL.

#### Comparaison

- **MongoDB** : Moins efficace pour les relations complexes.
- **MySQL** : Moins performant sur des requêtes analytiques.

---

## 3. Frontend

### Technologies choisies avec justification

Nous avons choisi **Next.js** avec **TailwindCSS**.

#### 3.1 Justification du choix

**Next.js** :
- Rendu côté serveur (SSR) et statique (SSG) pour de meilleures performances.
- Gestion du routage et des API routes intégrée.

**Comparaison** :
- **Vue.js** : Moins flexible en SSR.
- **Angular** : Plus complexe.

**TailwindCSS** :
- Utility-first pour un style rapide et efficace.
- CSS optimisé, contrairement à Bootstrap.