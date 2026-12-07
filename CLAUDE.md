# CLAUDE.md — Instructions permanentes pour Claude (Mon D.E)

Ce fichier est le jumeau de `AGENTS.md` (Codex). Les règles sont identiques pour les deux assistants. En cas de conflit entre les deux fichiers, signaler l'écart au propriétaire.

## Avant toute tâche

1. Lire `PROJECT_CONTEXT.md` (décisions et architecture) et `PROJECT_STATUS.md` (état réel).
2. Vérifier la branche active (`git branch --show-current`) et l'état (`git status`, `git log -5`).
3. Comprendre le code concerné avant de le modifier. `index.html` est monofichier et utilise des surcouches de fonctions.
4. Ne considérer aucune fonctionnalité comme terminée sans l'avoir vérifiée dans le code ou par un test.

## Règles de travail

- Préserver les fonctionnalités existantes.
- Ne faire que les modifications demandées. Pas de refonte ni de réorganisation spontanée.
- Ne supprimer aucun fichier sans accord explicite.
- Ne pas modifier le moteur (`menu`, `subj`, `go`, `show`, `check`, `end`, `rev`, `qz`, `sq`, `oy`, `oa`, `om`) sans demande explicite.
- Ne pas renommer les clés `localStorage` (`monde_*`, `quiz_*`).
- Conserver le format de question : `[texte, options, lettres réponse, explication, contexte|null, estVraiFaux]`.
- Contenu pédagogique : explication de moins de 20 mots. Incertitude : « À vérifier. ». Ne jamais inventer une donnée.
- Respecter le style existant : JavaScript natif, sans framework ni étape de build, français pour les textes visibles.
- Ne pas contredire une décision documentée dans `PROJECT_CONTEXT.md` sans en discuter avec le propriétaire.
- Ne jamais inventer l'état d'avancement. Si une information manque, écrire « À confirmer ».
- Ne jamais écraser le travail de l'autre assistant. Récupérer (`git pull`) avant de travailler.

## Préférences de communication du propriétaire (Marc)

- Réponses directes et concrètes : la réponse d'abord. Listes ou tableaux par défaut.
- Pas de mise en garde ni de morale non demandées.
- Ne pas faire réexpliquer ce qui est déjà documenté.
- Une décision confirmée est fixe : ne pas la remettre en question.
- Pas de virgule avant « et » dans les textes en français.
- Le propriétaire est développeur débutant : commandes exactes et étapes courtes.

## Tests

- Après chaque modification de `index.html` : contrôle de syntaxe des scripts (`node --check` sur le script extrait, ou équivalent) et vérification manuelle des écrans touchés.
- Si une épreuve est ajoutée : contrôle des questions et des réponses, liste des réponses incertaines.
- Indiquer précisément ce qui a été testé et ce qui ne l'a pas été.

## Fin de session (obligatoire)

1. Mettre à jour `PROJECT_STATUS.md` (date, fonctionnalités, bugs, fichiers modifiés, tests, SHA, prochaine tâche, journal).
2. Vérifier les modifications avec `git diff`.
3. Préparer un résumé : ce qui a été fait, fichiers modifiés, ce qui reste à faire, dernier SHA, prochaine étape.
4. Signaler les changements non validés.
5. Proposer un commit avec un message explicite. Pousser sur GitHub uniquement avec l'accord du propriétaire et selon les droits disponibles.

## Interdits

- Pousser sans accord.
- Supprimer ou déplacer des fichiers sans demande.
- Écrire des informations non vérifiées dans la documentation.
