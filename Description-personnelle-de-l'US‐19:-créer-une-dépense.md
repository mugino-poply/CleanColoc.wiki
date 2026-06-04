> **Projet :** CleanColoc  
> **Statut :** Implémentée  
> **Auteur :** AMORY Hippolyte  

---

## 1. Titre de la User Story

En tant que membre d'une colocation,  
je veux ajouter une dépense partagée,  
afin de garder une trace de ce que j'ai avancé pour le groupe et que la répartition entre colocataires soit calculée automatiquement.

---

## 2. Description Complète

Cette fonctionnalité permet à un membre d'une colocation de saisir une dépense qu'il a avancée pour le compte du groupe (courses, loyer, électricité, sortie commune…). À la création, le système calcule automatiquement la part due par chaque membre sélectionné et persiste ces parts en base. C'est la brique fondatrice de tout le module financier : sans dépense, pas de solde, pas de remboursement, pas de simplification de dettes (US-21).

**Contexte :** L'utilisateur navigue sur la page `/colocation/[id]/expenses` depuis son dashboard. Il voit la liste des dépenses existantes, ses soldes nets, et un bouton "+ Ajouter une dépense" en haut à droite.

**Parcours utilisateur :**

1. L'utilisateur clique sur "+ Ajouter une dépense" - une modale s'ouvre (`ExpenseModal`).
2. Il renseigne un titre, un montant en euros (avec décimales), une catégorie libre, une date (pré-remplie à aujourd'hui) et éventuellement une description.
3. Il sélectionne les membres concernés via des checkboxes - par défaut tous les membres de la colocation sont cochés, lui inclus.
4. À la validation, le frontend convertit le montant en centimes (multiplication par 100, arrondi) et envoie le tout au backend.
5. Le backend exécute une transaction Sequelize atomique : création de l'`Expense` + création des `ExpenseShare` pour chaque bénéficiaire. Le payeur est automatiquement l'utilisateur connecté (extrait du JWT).
6. Sur succès, la modale se ferme, la liste se rafraîchit, les soldes sont recalculés à la volée.

**Contrainte métier fondamentale : tous les montants sont stockés en centimes (INT), jamais en float ni en DECIMAL.** Manipuler de l'argent en flottant produit inévitablement des arrondis incorrects (`0.1 + 0.2 !== 0.3`). On stocke `1250` pour 12,50 €. Le frontend convertit à la saisie et à l'affichage. C'est une règle non-négociable du projet, appliquée et garantie au niveau du modèle Sequelize (type `INTEGER`) et de la migration.

**Algorithme de répartition à parts égales :** pour un montant `M` en centimes réparti entre `n` membres, la part de base est `Math.floor(M / n)`. Le reste (`M mod n`, compris entre 0 et n−1 centimes) est ajouté à la part du premier membre de la liste. Ainsi la somme des parts est strictement égale au montant total - pas un centime ne se perd, et l'écart maximal entre deux parts est d'un centime.

**Pattern snapshot appliqué au payeur et aux bénéficiaires :** au moment de la création, le `username` du payeur est figé dans la colonne `payerUsername` de l'`Expense`, et le `username` de chaque bénéficiaire est figé dans la colonne `memberUsername` de l'`ExpenseShare`. Si un utilisateur change de pseudo plus tard, ou si son compte est supprimé (`SET NULL` sur la FK), l'historique financier reste lisible. On ne join jamais sur des données qui peuvent muter quand il s'agit de comptabilité.

---

## 3. Maquette d'écran

**Modale `ExpenseModal` - formulaire de création :**

<img width="927" height="524" alt="Modal-creation-depense" src="https://github.com/user-attachments/assets/b972bbcc-c788-402a-815b-00bc829a4575" />


**Design system appliqué :** modale en `rgba(255,255,255,.1)` + `backdrop-blur` + `border-radius 24px`, inputs en `rgba(255,255,255,.12)`, checkboxes shadcn/ui restylées, titre Bebas Neue, corps DM Sans, boutons pill (Annuler outline blanc, Créer solide blanc avec texte `#3d6124`), animation `fadeUp` à l'ouverture.

---

## 4. Contraintes de Validation (Acceptance Criteria)

| ID | Critère | Test de validation |
|----|---------|-------------------|
| AC-01 | Authentification | `POST /api/colocations/:id/expenses` sans JWT ou avec token invalide -> 401. |
| AC-02 | Appartenance à la colocation | Le middleware `requireColocationMember` vérifie que l'utilisateur connecté est membre actif de la colocation cible. Sinon -> 403. |
| AC-03 | Champs obligatoires | `title`, `amount`, `category`, `date` sont requis. Si l'un est absent ou vide -> 400 avec message explicite. Validation aussi côté frontend pour le retour immédiat sans appel réseau. |
| AC-04 | Montant strictement positif | `amount` doit être un entier strictement supérieur à 0 (en centimes). Un montant à 0 ou négatif -> 400. |
| AC-05 | Montant en centimes | Le backend ne reçoit jamais de float. Le frontend convertit `12.50 €` en `1250` avant l'appel. La colonne en base est `INTEGER`. |
| AC-06 | Payeur automatique | Le `payerId` est extrait du JWT, jamais accepté depuis le body. Impossible de créer une dépense au nom d'un autre membre. |
| AC-07 | Sélection des bénéficiaires | `memberIds` est un tableau non vide d'UUID. Chaque ID doit correspondre à un membre actif de la colocation. Si un ID est invalide ou hors colocation -> 400. Par défaut côté UI, tous les membres sont sélectionnés. |
| AC-08 | Répartition exacte | La somme des `amountCents` des ExpenseShare créées est strictement égale au `totalAmountCents` de l'Expense. Le remainder éventuel est absorbé par la première part. |
| AC-09 | Atomicité | La création de l'Expense et de ses ExpenseShare se fait dans une seule transaction Sequelize. Si une part échoue, l'Expense n'est pas persistée. Aucun état intermédiaire visible en base. |
| AC-10 | Snapshots | `payerUsername` est figé sur l'Expense, `memberUsername` figé sur chaque ExpenseShare. Vérifiable en mutant un username après création - le détail de la dépense doit toujours afficher l'ancien. |
| AC-11 | Soft delete préparé | Les tables Expenses et ExpenseShares sont `paranoid: true`. Aucune dépense ne sera jamais supprimée physiquement, conformément à la règle projet pour les données financières. |
| AC-12 | Réponse 201 | En cas de succès, le backend retourne 201 avec l'objet Expense complet incluant ses ExpenseShare imbriquées. |

---

## 5. Informations Techniques & Découpe

### Détails Techniques

**Frontend** - Page Next.js App Router (`client/app/colocation/[id]/expenses/page.tsx`) avec composant modal `ExpenseModal.tsx`. État local React pour les champs, conversion euros -> centimes au submit (`Math.round(parseFloat(amount) * 100)`). Appel API via `apiFetchAuth`. Part indicative `~X €` recalculée en temps réel à chaque toggle de checkbox via `useMemo` pour l'UX. `NEXT_PUBLIC_API_URL` comme seule source d'URL.

**Backend** - Route `POST /api/colocations/:id/expenses` dans `colocationRoutes.ts` (parce qu'elle est imbriquée sous `/colocations/:id/`), protégée par `authenticateToken` + `requireColocationMember`. Logique métier dans `expenseController.ts` -> `createExpense()`. La fonction ouvre une transaction Sequelize, crée l'Expense, calcule les parts (`Math.floor` + remainder sur la première), crée les ExpenseShare en `bulkCreate` dans la même transaction, commit ou rollback selon le résultat. Architecture MVC stricte : aucune logique dans la route.

**Base de données** - Deux migrations Sequelize CLI versionnées : `create-expenses` (UUID, colocationId FK, payerId FK SET NULL, title, description, category VARCHAR, totalAmountCents INTEGER, date, payerUsername snapshot, paranoid, index sur colocationId/payerId/date) et `create-expense-shares` (UUID, expenseId FK, userId FK SET NULL, amountCents INTEGER, memberUsername snapshot, paranoid, index sur expenseId/userId). Les FK passent en `SET NULL` plutôt qu'en `CASCADE` parce que les snapshots préservent la lisibilité même si le compte disparaît.

### Découpe en Tâches Techniques

- [x] **DB** - Migration `create-expenses.js` : table Expenses avec UUID, totalAmountCents INTEGER, snapshot payerUsername, soft delete, index sur colocationId/payerId/date
- [x] **DB** - Migration `create-expense-shares.js` : table ExpenseShares avec amountCents INTEGER, snapshot memberUsername, soft delete, index sur expenseId/userId
- [x] **Backend** - Modèles Sequelize `Expense.ts` et `ExpenseShare.ts` avec associations `belongsTo`/`hasMany`, `paranoid: true`
- [x] **Backend** - `createExpense()` dans `expenseController.ts` : validation des inputs, ouverture transaction, calcul Math.floor + remainder, création Expense + ExpenseShare en bulk, commit/rollback
- [x] **Backend** - Route `POST /api/colocations/:id/expenses` dans `colocationRoutes.ts` avec middleware `requireColocationMember` et documentation Swagger complète (201, 400, 401, 403, 500)
- [x] **Frontend** - Composant `ExpenseModal.tsx` : formulaire glassmorphism, conversion euros -> centimes, checkboxes membres, part indicative en temps réel via `useMemo`
- [x] **Frontend** - Intégration dans `page.tsx` : bouton "+ Ajouter une dépense", refetch après création, mise à jour des soldes

---

## 6. Informations Supplémentaires

N'ayant pas reçu le mail concernant les US persos, je n'ai appris que fin mai via les membres de mon groupe que l'on devait en présenter une.
L'information n'étant inscrite nulle part, j'ai fait ce que j'ai pu, en utilisant le même template que l'[US perso de Gaspard](https://github.com/mugino-poply/CleanColoc/wiki/Description-personnelle-d'une-User-Story). J'espère répondre aux consignes et que vous serez compréhensif quant à la date de publication.