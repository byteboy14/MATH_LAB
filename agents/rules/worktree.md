# Règle — worktree et branche de chantier

Version : v2 — 2026-12-29
Source : `AGENTS.md`, `agents/rules/plan.md`
Révision du 2026-12-29 : le message descriptif du merge commit est conditionné à la suppression du worktree après la fusion.

## Principe

- `main` est la seule base de travail.
- Chaque chantier reçoit un worktree et une branche créés depuis `main`.
- Une seule branche de chantier vivante à la fois.

## Emplacement

- Dossier parent dédié : `/home/tedidev/Projects/MATH_LAB-worktrees/`.
- Si le dossier parent n'existe pas, le créer avant le worktree : `mkdir -p ../MATH_LAB-worktrees`.
- Le nom du dossier du worktree est le nom de la branche avec `/` remplacé par `-` : `chore/agents-structure` donne `chore-agents-structure`.
- Un worktree n'est jamais créé en frère direct de `MATH_LAB`.

## Ouverture

- Chantier : `git worktree add ../MATH_LAB-worktrees/<type>-<slug> -b <type>/<slug> main`.
- La création se fait depuis le dépôt `main`, jamais depuis un autre worktree.
- Le travail, les calculs et les commits se font dans le worktree créé.
- `main` n'est jamais modifié directement.

## Interdiction d'écriture directe

- **`main`** : aucune écriture directe. Sont interdits `git commit`, `git commit --amend`, `git rebase`, `git reset`, `git cherry-pick`, `git revert`, `git tag` et `git push`.
- Seule écriture admise sur `main` : `git merge --no-ff <branche>` exécuté par `plan`, après autorisation écrite de l'utilisateur.
- Toute modification naît sur une branche créée depuis `main` dans son propre worktree.
- Une écriture directe sur `main` se défait sans `revert` : `git reset --hard` au commit antérieur, puis recréation de la branche de chantier à son dernier commit.

## Fin de chantier

- Fin de chantier : merge `--no-ff` dans `main`, puis suppression du worktree et de la branche.
- Le merge n'est exécuté qu'après autorisation écrite de l'utilisateur, avec la commande exacte proposée en fin de réponse.
- Toute fusion n'est jamais exécutée dans la même réponse que sa proposition : une pause sépare toujours la commande proposée de son exécution, et chaque fusion exige un accord écrit distinct.
- Toute fusion est produite par `git merge --no-ff <branche>`.
- Si le worktree est supprimé après la fusion, le merge commit porte un message approprié au travail fusionné :
  - sujet : `Merge branch '<branche>'` ;
  - corps : résumé du travail de la branche, lignes de 72 caractères maximum.
- Si le worktree n'est pas supprimé, le merge commit garde le message par défaut de Git.
- La suppression de la branche seule ne déclenche pas la condition du message descriptif.
- Un merge exécuté sans autorisation se défait, jamais par un `revert` : `git reset --hard` sur `main` ramène son pointeur au commit antérieur, puis la branche de chantier est recréée à son dernier commit pour que rien ne soit perdu.
- Toute suppression — worktree, branche, fichier — exige une ligne explicite du plan d'exécution portant le marqueur orange `🟠`.

## Interdits

- Worktree créé en frère direct de `MATH_LAB`.
- Écriture directe sur `main`.
- Suppression d'un worktree avec des modifications non commitées.
- Partage d'un worktree entre deux chantiers.
