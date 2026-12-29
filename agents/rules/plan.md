# Règles du plan

Version : v1 — 2026-12-29
Source : `AGENTS.md`

## Plan d'exécution

- **Plan d'exécution complet en tête de chaque réponse.** Tant qu'un chantier est ouvert, chaque réponse commence par le tableau à six colonnes `ID`, `Travail`, `Agent`, `Fichiers`, `Commit`, `État`. Le tableau est réécrit en entier à chaque réponse, même sans changement.
- **Une action par tâche.** Chaque ligne du plan d'exécution décrit une seule action, formulée par un verbe et son objet, sans phrase composée ni verbe supplémentaire.
- **Marquage orange des suppressions.** Toute action de suppression ou de destruction est interdite tant qu'elle n'est pas écrite explicitement dans le plan d'exécution ; sa ligne porte alors le marqueur orange `🟠` au début de la cellule `Travail`.
- **Chaque étape affiche son agent, ses fichiers et son commit.** Le plan d'exécution est un tableau à six colonnes fixes : `ID`, `Travail`, `Agent`, `Fichiers`, `Commit`, `État`.
  - `Travail` commence par un verbe et décrit le contenu du changement sans répéter les chemins déjà présents dans `Fichiers`.
  - `Agent` contient le nom exact de l'agent qui exécute l'étape (`plan`), ou `—` quand l'étape ne produit aucune action d'agent.
  - `Fichiers` contient les chemins relatifs au dépôt, séparés par des virgules, ou `—` quand l'étape ne modifie aucun fichier.
  - `Commit` contient le message exact entre accents graves, suivi de sa longueur en caractères (`· 43`), ou `—` pour une étape qui ne produit pas de commit.
  - Un message de commit n'est jamais abrégé, résumé ni renvoyé à un autre tableau.
  - Une étape validée garde sa ligne et change d'état ; elle n'est jamais retirée du tableau.
- Chaque question est suivie de la recommandation par défaut : « si tu ne réponds pas, je fais X ».

## Agent principal

- `plan` est l'agent principal unique du dépôt.
- Il planifie, travaille directement sur les fichiers et tient Git.
- Il n'existe aucun sous-agent : le travail n'est pas délégué.
- Il respecte la posture d'apprentissage de `AGENTS.md`.
- Toute opération Git suit `agents/rules/worktree.md`.

## Commits

- Format : `type(scope) : message`, avec un espace avant les deux-points.
- `scope` : nom court et sémantique de la zone touchée (`agents`, `opencode`, `numerical-analysis`, etc.).
- `message` : impératif anglais, 72 caractères maximum, sans point final.
- Corps facultatif, séparé du sujet par une ligne vide, lignes de 72 caractères maximum, en anglais, expliquant le *pourquoi*.
- Vérification avant chaque commit : `git log -1 --format=%s | awk '{print length}'` doit renvoyer une valeur inférieure ou égale à 72.
- Types principaux : `docs` (documentation uniquement), `chore` (outillage, configuration), `feat`, `fix`, `refactor`, `test`.
- Les noms de branches et les messages de commit sont en anglais ; la conversation et la documentation de pilotage restent en français.
- Un commit = un changement cohérent.
- Toute décision structurante est écrite dans `AGENTS.md` ou dans `agents/rules/`.

## Worktrees

- Règle complète : `agents/rules/worktree.md`.
- `main` est la seule base de travail. Chaque chantier reçoit son propre worktree et sa propre branche créés depuis `main`.
- Le chantier se termine par `git merge --no-ff` dans `main`, autorisé par écrit, puis par la suppression du worktree et de la branche.
- Pause obligatoire avant toute fusion : commande proposée en fin de réponse, arrêt, puis accord écrit distinct pour cette seule fusion.
