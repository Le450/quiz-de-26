# PROJECT_STATUS.md — État du développement de Mon D.E

> À mettre à jour à la fin de chaque session par l'assistant qui a travaillé (Claude ou Codex). Ne jamais déclarer « terminé » sans vérification dans le code ou test réel.

- Dernière mise à jour : 2026-12-07
- Mise à jour par : Claude (session d'initialisation de la mémoire partagée)
- Branche : `main`
- Dernier commit pertinent : `87aa7ba` (2026-12-07, ajout des 4 fichiers de mémoire). Dernier commit touchant l'application : `9583e53` (2026-12-06)
- Arbre de travail avant cette session : propre (aucune modification locale)

## 1. Terminé et vérifié

| Élément | Vérification |
|---|---|
| Syntaxe JavaScript des 6 scripts de `index.html` | `new Function()` sous Node : 6 sur 6 valides (2026-12-07) |
| Présence de `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` à la racine | Fichiers listés |
| Enregistrement du service worker (`./sw.js`) | Présent dans le code |
| Partage d'une question via `navigator.share` avec repli | Code lu (présence). Test sur téléphone : À confirmer |

## 2. Présent dans le code mais non testé

Sujets et anciens D.E, RN 2025 et 2026, quiz personnalisé, examen chronométré avec brouillon, plan de révision, compte à rebours, défi du jour, cas cliniques, révision éclair, marques, badges, recherche, profil, sauvegarde et restauration, signalement, export PDF intégré avec page « Sommaire ». Détail dans `PROJECT_CONTEXT.md` §4.

## 3. En cours

| Élément | Détail |
|---|---|
| Projet Android Capacitor | Créé hors dépôt le 2026-12-07 (`mon-de-app.zip`, Capacitor 7, plugins Share et Filesystem, dossier `android/` généré). Non compilé. Icônes provisoires. Premier lancement sur téléphone non fait. Identifiant `ci.monde.app` à confirmer |

## 4. Non commencé

- Filigrane graphique sur les PDF (cahier 4.3).
- Sommaire cliquable et signets dans les PDF (cahier 4.4).
- Enregistrement du PDF dans Téléchargements côté Android avec confirmation, ouverture et partage (cahier 4.2). Le crochet `MondeAndroid.savePdf` existe dans `index.html` sans côté natif connu.
- Détection de capture d'écran (cahier 4.5).
- Paiement et agrégateur (cahier 5).
- Publication Play Store.

## 5. Bugs connus

- Première ligne parasite dans `README.md` : `[README (1).md](https://github.com/user-attachments/files/...)`. À corriger avec accord du propriétaire.
- Aucun autre bug documenté. À confirmer par le propriétaire.

## 6. Difficultés techniques

- `index.html` fait ~2 Mo et ~12 900 lignes, avec de nombreuses surcouches de fonctions (`_go`, `_show`, `_check`, `_end`, `_menu`). Une modification mal placée casse l'enchaînement.
- Aucun test automatisé dans le dépôt.
- Le téléchargement de PDF dans une application installée dépend de l'architecture (PWA ou APK). Non tranché pour la production.
- Aucun accès au dépôt en écriture depuis la session Claude du 2026-12-07 (lecture seule).

## 7. Derniers fichiers modifiés

- Dernier commit `9583e53` : `index.html` (18 ajouts, 16 suppressions).
- Commit `87aa7ba` : ajout de `AGENTS.md`, `CLAUDE.md`, `PROJECT_CONTEXT.md`, `PROJECT_STATUS.md`. Aucun fichier existant modifié.

## 8. Tests effectués

| Date | Test | Résultat |
|---|---|---|
| 2026-12-07 | Contrôle de syntaxe des 6 scripts inline | Réussi |
| 2026-12-07 | Test fonctionnel dans un navigateur ou sur téléphone | Non effectué |

## 9. Changements non validés

- Aucun. Les quatre fichiers de mémoire sont commités et poussés (`87aa7ba`, vérifié le 2026-12-07).

## 10. Prochaine tâche recommandée

1. Après le D.E : lancer le projet Capacitor sur téléphone, puis traiter le cahier dans l'ordre : PDF (filigrane, sommaire, téléchargement), puis paiement.

## 11. Journal des sessions

| Date | Assistant | Résumé |
|---|---|---|
| 2026-12-07 | Claude | Analyse du dépôt. Création des fichiers de mémoire (poussés par le propriétaire, `87aa7ba`). Projet Android Capacitor préparé hors dépôt |
