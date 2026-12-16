# Contribuer

Projet **SAE5.01 — site vitrine de l'association « Les Z'Associés »** (CodeIgniter 4). Le périmètre fonctionnel est décrit dans `CDC_Nous.pdf` et suivi dans Jira (projet **SAE5.01**, clé **KAN**, sur `https://dumontenzo7.atlassian.net`). Normes de code : voir `agent.md`.

Workflow simple basé sur deux branches protégées :

- `main` : version stable/rendue. **Personne n'y pousse ni n'y merge directement**, sauf via une PR `develop` → `main` (release).
- `develop` : branche d'intégration. Toutes les branches de travail partent de `develop` et y reviennent par PR.

```
feat/xxx ──PR──► develop ──PR (release)──► main
```

## Branches

Partir de `develop` à jour, une branche par tâche (une story Jira = une branche). Inclure la clé du ticket dans le nom :

```bash
git switch develop && git pull
git switch -c feat/KAN-26-liste-missions
```

Préfixes : `feat/…` (fonctionnalité), `fix/…` (correction), `refactor/…`, `docs/…`.

## Commits (Conventional Commits)

Format : `type: description courte à l'impératif`. Référencer la clé Jira quand c'est pertinent.

```
feat: afficher les missions en cartes sur l'accueil (KAN-19)
fix: corriger l'envoi par e-mail du formulaire de contact (KAN-33)
refactor: déplacer la logique des actualités dans le modèle
docs: mettre à jour le manuel d'installation
```

**Commiter au fur et à mesure**, pas un seul gros commit à la fin de la tâche :

- Un commit = **une étape cohérente et terminée** (ex. « migration + modèle », puis « CRUD admin », puis « affichage public »), pas une sauvegarde à chaque ligne.
- Chaque commit doit être **mono-sujet** et **vert** (il passe `php -l`, il ne casse rien).
- En pratique, une story donne souvent 3 à 5 commits.
- Astuce : `git add -p` permet de découper proprement des modifications en vrac avant de committer.

> Le merge de la PR se fait en **squash** (voir Pull Requests) : ces petits commits sont surtout utiles pendant le travail (lisibilité, retours en arrière, relecture) et seront regroupés en un seul sur `develop`.

## Pull Requests

1. Pousser la branche et ouvrir une PR **vers `develop`** (jamais vers `main`).
2. Remplir le template (quoi / pourquoi / comment tester) et citer la clé Jira (`KAN-xx`).
3. Au moins **1 relecture** d'un autre membre avant de merger.
4. Merger (squash conseillé), la branche est supprimée.
5. La CI (syntaxe PHP + `composer install`) doit être verte pour merger.
6. Release : quand `develop` est stable, une seule PR `develop` → `main`, relue par un autre membre.
7. Ne jamais pousser directement sur `main` ni sur `develop`.

## Suivi Jira

- Le backlog est dans le projet **SAE5.01** (clé **KAN**). Les tâches sont réparties en deux sprints : **Sprint 1** (P1, indispensable) et **Sprint 2** (P2, complémentaire).
- Prendre une story du sprint courant, la passer « En cours », créer la branche `feat/KAN-xx-…`, puis citer la clé dans les commits et la PR.
- **Fermeture des tickets** : une story ne passe en **« Terminé »** qu'une fois sa **PR relue et mergée dans `develop`** (code testé, critères d'acceptation cochés, CI verte) — jamais au simple fait d'avoir écrit le code. Tant que ce n'est pas mergé, elle reste « En cours ».

## Règles du projet

- Respecter MVC : pas de SQL dans les contrôleurs/vues, la logique va dans les modèles ou services.
- Ne jamais commiter de mot de passe, clé ou `.env` : tout passe par `.env`.
- Tester à la main le parcours modifié (visiteur et admin) avant d'ouvrir la PR.
