> **Projet :** CleanColoc  
> **Statut :** Implémentée et analysée  
> **Auteur :** AMORY Hippolyte  

---

## 1. Titre de la User Story

En tant qu'utilisateur connecté,
je veux créer une nouvelle colocation,
afin d'inviter mes colocataires et centraliser la gestion de nos tâches ménagères et dépenses partagées.

---

## 2. Description Complète

Cette fonctionnalité permet à un utilisateur authentifié de devenir le fondateur d'un nouvel espace de colocation. C'est le point d'entrée de toute la logique métier de l'application : sans colocation, aucune tâche, aucune dépense, aucun membre n'existe.

**Contexte :** Après sa connexion, si l'utilisateur ne fait partie d'aucune colocation, il est redirigé vers une page de choix (`/colocation`) qui lui propose deux options : créer ou rejoindre une colocation.

**Parcours utilisateur :**

1. L'utilisateur clique sur "Créer une colocation".
2. Il renseigne le nom de la colocation (obligatoire) et une description (optionnelle).
3. À la validation, le backend génère un code d'invitation unique à 8 caractères alphanumériques et crée l'entrée en base.
4. L'utilisateur est automatiquement enregistré comme membre avec le rôle `admin` dans la table `Memberships`.
5. Le frontend affiche un écran de succès avec le code d'invitation mis en évidence, accompagné d'un bouton "Copier" — il peut ensuite naviguer vers son dashboard.

**Contrainte métier fondamentale :** Un utilisateur ne peut appartenir qu'à une seule colocation à la fois. Cette règle est appliquée et garantie à deux niveaux : une contrainte `UNIQUE` sur la colonne `userId` dans la table `Memberships` en base de données, et une vérification explicite côté controller avant toute tentative d'insertion (réponse 409 si déjà membre). On ne se repose pas uniquement sur l'ORM.

**Cas particulier géré :** Si l'utilisateur a déjà appartenu à une colocation et en a été retiré (soft delete du Membership), le système détecte l'enregistrement soft-deleté via `findOne({ paranoid: false })` et effectue un `restore()` + `update()` au lieu d'un `create()`, pour éviter une collision sur la contrainte unique.

---

## 3. Maquette d'écran

**Page `/colocation/create` - deux états :**

**État 1: Formulaire de création**
  
<img width="1854" height="1048" alt="Capture d’écran du 2026-05-31 19-00-38" src="https://github.com/user-attachments/assets/b572bf0a-9665-457d-b28e-57b607e29fd5" />  
  
**État 2: Succès avec code d'invitation**
  
<img width="1854" height="1048" alt="Capture d’écran du 2026-05-31 19-01-12" src="https://github.com/user-attachments/assets/026829ad-f899-4f52-bc0c-4a369c6dc69d" />  
  
**Design system appliqué :** fond `#3d6124` + radial gradient vert, cards en `rgba(255,255,255,.1)` + `backdrop-blur` + `border-radius 24px`, inputs en `rgba(255,255,255,.12)`, animations `fadeUp` étagées, Bebas Neue pour tous les titres et le code d'invitation, DM Sans pour le corps.

---

## 4. Contraintes de Validation (Acceptance Criteria)

| ID | Critère | Test de validation |
|----|---------|-------------------|
| AC-01 | Authentification | `POST /api/colocations` sans JWT ou avec token invalide -> 401. |
| AC-02 | Champ obligatoire | Si `name` est absent ou vide (après trim), le controller renvoie 400 avec message explicite. Le formulaire affiche une erreur inline sans appel réseau. |
| AC-03 | Code d'invitation unique | L'`inviteCode` généré est de 8 caractères alphanumériques. La colonne `inviteCode` est déclarée `UNIQUE` en base ; une collision (probabilité infime) provoque un retry jusqu'à 5 fois. |
| AC-04 | Rôle admin | Le `Membership` créé en base pour l'utilisateur fondateur a `role = 'admin'`. Vérifiable directement en base ou via `GET /api/colocations/me`. |
| AC-05 | Contrainte unicité | Si l'utilisateur est déjà membre d'une colocation -> 409. La contrainte est enforced à la fois en base (UNIQUE sur `userId`) et en controller. |
| AC-06 | Réponse 201 | En cas de succès, le backend retourne un 201 avec l'objet colocation complet (id, name, description, inviteCode, createdAt). |
| AC-07 | Soft delete géré | Si l'utilisateur avait un Membership soft-deleté (ex : viré d'une ancienne coloc), le système le `restore()` plutôt que de planter sur la contrainte UNIQUE. |

---

## 5. Informations Techniques & Découpe

### Détails Techniques

**Frontend:** Page Next.js App Router (`client/app/colocation/create/page.tsx`) avec deux états React locaux : `'form'` et `'success'`. Appel API via `apiFetchAuth` (client HTTP centralisé qui injecte le JWT depuis l'`AuthContext`). `NEXT_PUBLIC_API_URL` comme seule source de vérité pour l'URL du backend. Pas d'URL hardcodée.

**Backend:** Route `POST /api/colocations` dans `colocationRoutes.ts`, protégée par `authenticateToken` (middleware JWT). Logique métier dans `colocationController.ts` → `createColocation()`. Architecture MVC stricte : aucune logique dans le fichier de routes.

**Base de données:** Deux migrations Sequelize CLI versionnées : `create-colocations` (table avec UUID, name, description, inviteCode UNIQUE, soft delete `paranoid: true`) et `create-memberships` (table avec FK vers Users et Colocations, contrainte UNIQUE sur `userId`, rôle ENUM `'admin'|'member'`, soft delete). Les deux migrations s'exécutent dans l'ordre chronologique garanti par les timestamps de nommage.

### Découpe en Tâches Techniques

- [x] **DB** - Migration `create-colocations.js` : table Colocations avec UUID, inviteCode UNIQUE, soft delete
- [x] **DB** - Migration `create-memberships.js` : table Memberships avec FK, UNIQUE sur userId, rôle ENUM
- [x] **Backend** - Modèles Sequelize `Colocation.ts` et `Membership.ts` avec associations
- [x] **Backend** - `createColocation()` dans `colocationController.ts` : check 409, génération inviteCode, création Membership admin
- [x] **Backend** - Route `POST /api/colocations` dans `colocationRoutes.ts` avec documentation Swagger complète (201, 400, 401, 409, 500)
- [x] **Frontend** - Page `/colocation` : deux cards glass (créer / rejoindre)
- [x] **Frontend** - Page `/colocation/create` : formulaire + état succès avec inviteCode en Bebas Neue + bouton copier


## 6. Informations Supplémentaires

N'ayant pas reçu le mail concernant les US persos, je n'ai appris que fin mai via les membres de mon groupe que l'on devait en présenter une.
L'information n'étant inscrite nulle part, j'ai fait ce que j'ai pu, en utilisant le même template que l'[US perso de Gaspard](https://github.com/mugino-poply/CleanColoc/wiki/Description-personnelle-d'une-User-Story). J'espère répondre aux consignes et que vous serez compréhensif quant à la date de publication.