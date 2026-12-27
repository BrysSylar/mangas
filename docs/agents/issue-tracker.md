# Gestion des tickets — GitHub

Les tickets et spécifications sont hébergés sur
GitHub Issues dans BrysSylar/mangas.

## Conventions

Utiliser la CLI `gh`.

- Créer : `gh issue create`
- Consulter : `gh issue view <number> --comments`
- Lister : `gh issue list --state open`
- Commenter : `gh issue comment`
- Étiqueter : `gh issue edit`
- Fermer : `gh issue close`

Déduire le dépôt depuis le remote Git.

## Pull requests

PRs as a request surface: no.

## Publication

Publier une spécification revient à créer une issue GitHub.

## Wayfinder

Utiliser une issue principale `wayfinder:map`,
des sous-issues pour les tâches et les dépendances
natives GitHub pour les blocages.
