> **Projet :** CleanColoc  
> **Statut :** En cours d'analyse  
> **Auteur :** Munguia Coca Gaspard 

---

## 1. Titre de la User Story
**En tant qu'** utilisateur connecté,  
**je veux** créer une nouvelle colocation et y inviter mes colocataires,  
**afin de** centraliser la gestion des tâches ménagères et le suivi des dépenses partagées.

---

## 2. Description Complète
Cette fonctionnalité permet à un utilisateur de devenir l'initiateur d'un nouvel espace de colocation. 

* **Contexte :** Après sa connexion, l'utilisateur accède à un formulaire de création.
* **Parcours utilisateur :** 1. L'utilisateur clique sur "Créer une colocation".
    2. Il renseigne les informations du logement (nom, adresse, description, photo).
    3. À la validation, le système crée l'entrée en base de données.
    4. L'utilisateur est automatiquement défini comme **Administrateur** de cette colocation.
* **Fonctionnalités Admin :** Une fois la colocation créée, l'administrateur peut modifier les détails du logement, inviter des membres via un lien/code ou expulser des membres.

---

## 3. Maquette d’écran (Mockup)
*Note : Emplacement pour le lien de l'image (ex: `./assets/mockup-creation.png`)*

**Description de l'interface (React/Tailwind) :**
* **Formulaire centralisé :** * Champ texte : Nom du logement (ex: "Appartement Lyon 7").
    * Champ texte : Adresse complète.
    * Zone de texte : Description de la vie en coloc.
    * Upload : Sélecteur de fichier pour la photo de profil du logement.
* **Boutons :** "Annuler" et "Créer la colocation" (Bouton primaire avec état 'loading').

---

## 4. Contraintes de Validation (Acceptance Criteria)

| ID | Critère | Test de validation |
| :--- | :--- | :--- |
| **AC-01** | **Authentification** | La route API `POST /api/colocations` rejette la demande si le JWT est absent ou invalide. |
| **AC-02** | **Champs obligatoires** | Le formulaire affiche une erreur si le "Nom" ou l'"Adresse" sont vides. |
| **AC-03** | **Rôle Admin** | Vérifier en base de données que l'ID de l'utilisateur créateur possède le flag `is_admin: true` pour cette colocation. |
| **AC-04** | **Sécurité OWASP** | Les entrées du formulaire sont sanitizées pour éviter les injections SQL (via l'ORM Prisma/Sequelize). |

---

## 5. Informations Techniques & Découpe

### 🛠️ Détails Techniques
* **Frontend :** Composant Formulaire Next.js utilisant `useState` pour la gestion des données et `fetch` pour l'appel API.
* **Backend :** Route Express sécurisée par un middleware de vérification JWT.
* **Base de données :** Insertion dans la table `Colocations` et création d'un lien dans la table pivot `User_Colocation` avec le rôle `ADMIN`.

### 📝 Découpe en Tâches Techniques
- [ ] **DB :** Création des migrations PostgreSQL pour les tables `Colocations` et `Members`.
- [ ] **Backend :** Création du service `ColocationService.create()` avec logique métier.
- [ ] **Backend :** Création du contrôleur et de la route de création.
- [ ] **Frontend :** Création de la page `/dashboard/create-coloc`.
- [ ] **Frontend :** Intégration du formulaire avec validation des champs (Zod ou validation manuelle).
- [ ] **Tests :** Écriture d'un test d'intégration avec Supertest pour valider la création réussie.