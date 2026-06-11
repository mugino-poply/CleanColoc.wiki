> Application web SaaS pour gérer une colocation : répartir les tâches ménagères en rotation automatique équitable, suivre les dépenses partagées et calculer qui doit quoi à qui en un coup d'oeil.
> Projet livré pour le cours de Dev3 en Technologies de l'informatique à l'EPHEC. Stack : Next.js + Express + PostgreSQL, déployé sur un VPS DigitalOcean.
 
---
 
## Tester l'application
 
- **URL de prod** : https://cleancoloc.ddns.net
- **Documentation API (Swagger)** : https://cleancoloc.ddns.net/api/api-docs

### Comptes de démo
 
Deux comptes sont prévus, membres d'une même colocation de démo (un admin + un membre), pour que pouvoir tester les fonctionnalités collaboratives sans setup.
 
Compte admin  : test@test.com <details><summary>Mot de passe</summary>test1234</details>   
Compte membre : test2@test.com <details><summary>Mot de passe</summary>test1234</details>   
 
### Tester en 5 minutes
 
Pour découvrir l'app rapidement, voilà trois actions qui montrent l'essentiel :
 
1. **Se connecter avec le compte admin**, aller sur `/colocation/[id]/tasks`, créer une tâche récurrente (genre "Aspirateur", hebdomadaire). L'assignation automatique se faire au prochain tick du scheduler (chaque nuit à 23h). En attendant, il est possible de forcer une régénération via le bouton dédié.
2. **Aller dans les dépenses** (`/colocation/[id]/expenses`), ajoute une dépense partagée (par exemple "Courses, 60€, alimentation"). Elle se split automatiquement à parts égales entre tous les membres. Se reconnecter avec un autre compte pour voir que la vue change ("MOI" pour la part de l'utilisateur connecté).
3. **Aller sur `/colocation/[id]/expenses`** dans la section soldes, on voit les transactions à effectuer pour que tout le monde soit à zéro (calculées via algorithme glouton de simplification des dettes, voir page Fonctionnalités livrées section 5).
---
 
## Documentation du projet
 
Le wiki est organisé en 7 pages thématiques. Pour comprendre le projet en profondeur, l'ordre conseillé est celui-ci :
 
| Page | Quoi |
|---|---|
| [Modèle de données](https://github.com/mugino-poply/CleanColoc/wiki/3.-Mod%C3%A8le-de-donn%C3%A9es) | Les 7 entités, leurs relations, les conventions transversales (UUID, soft delete, cents, snapshots) |
| [Architecture technique](https://github.com/mugino-poply/CleanColoc/wiki/2.-Architecture-technique) | Stack, monorepo, cycle de vie d'une requête, design patterns (Singleton, Service Layer), middlewares, frontend |
| [Fonctionnalités livrées](https://github.com/mugino-poply/CleanColoc/wiki/4.-Fonctionnalit%C3%A9s) | Tous les modules : auth, colocations, tâches, rotation, dépenses, admin, PWA |
| [Déploiement et CI/CD](https://github.com/mugino-poply/CleanColoc/wiki/5.-D%C3%A9ploiement) | VPS, Nginx, Docker, PM2, pipelines GitHub Actions, secrets, dettes d'infra |
| [Tests et qualité](https://github.com/mugino-poply/CleanColoc/wiki/6.-Tests-et-qualit%C3%A9s) | Config Jest, structure des suites, couverture par fichier, approches méthodologiques |
| [Installation et exécution](https://github.com/mugino-poply/CleanColoc/wiki/1.-Installation-et-ex%C3%A9cution-locale) | Comment cloner et lancer le projet en local (prérequis, env, migrations, dev) |
| [Rapport d'avancement](https://github.com/mugino-poply/CleanColoc/wiki/7.-Rapport-d'avancement) | Phases du projet, décisions structurantes, problèmes résolus, dettes assumées |
 
---
 
## Stack en résumé
 
- **Frontend** : Next.js 16 (App Router) + TypeScript + Tailwind 4 + shadcn/ui
- **Backend** : Node.js 22 + Express 5 + TypeScript + Sequelize 6
- **Base de données** : PostgreSQL via Supabase
- **Authentification** : JWT (access token court en mémoire + refresh token long en cookie HttpOnly)
- **Scheduler** : node-cron (rotation automatique à 23h Europe/Brussels)
- **Tests** : Jest + ts-jest (181 tests, ~76% de couverture)
- **Infra prod** : VPS DigitalOcean Ubuntu 24.04, Nginx + Let's Encrypt, Docker (backend), PM2 (frontend)
- **CI/CD** : GitHub Actions (3 workflows : tests, CD backend, CD frontend)
Le détail des choix techniques et des justifications est dans la page Architecture.
 
---
 
## Équipe
 
- **Hippolyte** : backend (tâches, rotation, dépenses, admin, tests)
- **Gaspard** : authentification, PWA, responsive, infrastructure VPS et CI/CD
- **Maelys** : flows colocation (création, gestion membres, quitter)
 
---
 
## Pour les développeurs
 
Pour cloner et lancer le projet en local, voir la page Installation et exécution. En résumé :
 
```bash
git clone https://github.com/mugino-poply/CleanColoc.git
cd CleanColoc
npm run setup                              # install server + client
# Créer server/.env et client/.env.development (voir page Installation)
cd server && npx sequelize-cli db:migrate  # créer les tables
cd .. && npm run dev                       # lance backend + frontend
```
 
Backend dev sur `http://localhost:3000`, frontend dev sur `http://localhost:3002`, Swagger sur `http://localhost:3000/api-docs`.
 
---
 
## Liens utiles
 
- Repo GitHub : `https://github.com/mugino-poply/CleanColoc`
- Production : `https://cleancoloc.ddns.net`
- Documentation API Swagger : `https://cleancoloc.ddns.net/api-docs`
- Signaler un bug : `https://github.com/mugino-poply/CleanColoc/issues`