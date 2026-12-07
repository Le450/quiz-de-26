# PROJECT_STATUS.md — État du développement de Mon D.E

> À mettre à jour à la fin de chaque session par l'assistant qui a travaillé (Claude ou Codex). Ne jamais déclarer « terminé » sans vérification dans le code ou test réel.

- Dernière mise à jour : 2026-12-07
- Mise à jour par : Claude
- Branche : `main`
- Dernier commit pertinent : `64276c7` (2026-12-07, mise à jour du statut). Dernier commit touchant l'application : `9583e53` (2026-12-06)
- Arbre de travail avant cette session : propre (aucune modification locale)

## 1. Terminé et vérifié

| Élément | Vérification |
|---|---|
| Syntaxe JavaScript des 6 scripts de `index.html` | `new Function()` sous Node : 6 sur 6 valides (2026-12-07) |
| Présence de `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` à la racine | Fichiers listés |
| Enregistrement du service worker (`./sw.js`) | Présent dans le code |
| Partage d'une question via `navigator.share` avec repli | Code lu (présence). Test sur téléphone : À confirmer |

| APK Android (`Le450/mon_de-apk`, commit `ebc5de7`, ancien `apk.yml` racine supprimé par `c41aafa`) | Compilation verte. Release avec `MON-DE.apk` et `MON-DE.aab` (numéro de release : À confirmer). Installée par le propriétaire sur son téléphone |
| Téléchargement d'un PDF dans l'APK : enregistrement dans Téléchargements, boîte « Ouvrir / Partager » | Validé sur téléphone par le propriétaire le 2026-12-07 (version Android : À confirmer) |
| Partage d'une question, sauvegarde de progression par fichier, mode hors ligne dans l'APK | Déclarés fonctionnels par le propriétaire le 2026-12-07 |

## 2. Présent dans le code mais non testé

Sujets et anciens D.E, RN 2025 et 2026, quiz personnalisé, examen chronométré avec brouillon, plan de révision, compte à rebours, défi du jour, cas cliniques, révision éclair, marques, badges, recherche, profil, sauvegarde et restauration, signalement, export PDF intégré avec page « Sommaire ». Détail dans `PROJECT_CONTEXT.md` §4.

## 3. En cours

| Élément | Détail |
|---|---|
| Application Android | Version fonctionnelle installée. Reste : test sur Android 9 ou moins, compte Play Console, politique Google sur les applications WebView (À vérifier), icônes et captures pour la fiche |

## 4. Non commencé

- Filigrane graphique sur les PDF (cahier 4.3).
- Sommaire cliquable et signets dans les PDF (cahier 4.4).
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
- Aucun accès au dépôt en écriture depuis les sessions Claude (lecture seule). Le propriétaire pousse via PyCharm.
- Le projet Capacitor préparé le 2026-12-07 est abandonné (doublon avec `mon_de-apk`).
- Les données de l'application (`localStorage`) sont propres à chaque installation (Chrome, PWA, APK). Une désinstallation les efface. Faire une sauvegarde avant toute nouvelle APK et installer par-dessus sans désinstaller.
- Une première installation de l'APK a fait perdre des données au propriétaire (le 2026-12-07).

## 7. Derniers fichiers modifiés

- Dernier commit `9583e53` : `index.html` (18 ajouts, 16 suppressions).
- Commit `87aa7ba` : ajout de `AGENTS.md`, `CLAUDE.md`, `PROJECT_CONTEXT.md`, `PROJECT_STATUS.md`. Aucun fichier existant modifié.

## 8. Tests effectués

| Date | Test | Résultat |
|---|---|---|
| 2026-12-07 | Contrôle de syntaxe des 6 scripts inline | Réussi |
| 2026-12-07 | APK sur téléphone (propriétaire) : PDF avec Ouvrir/Partager, partage d'une question, sauvegarde de progression, hors ligne | Réussi (déclaré par le propriétaire) |
| 2026-12-07 | APK sur Android 9 ou moins | Non effectué |

## 9. Changements non validés

- Aucun. Les quatre fichiers de mémoire sont commités et poussés (`87aa7ba`, vérifié le 2026-12-07).

## 10. Prochaine tâche recommandée

1. Jusqu'au D.E (2026-12-12) : aucun développement. Révisions.
2. Après le D.E : PDF (filigrane, sommaire cliquable et signets, lien officiel), puis décision sur la réponse dans le partage, puis paiement, puis Play Store.

## 11. Journal des sessions

| Date | Assistant | Résumé |
|---|---|---|
| 2026-12-07 | Claude | Analyse du dépôt. Création des fichiers de mémoire (poussés, `87aa7ba`). Découverte de `mon_de-apk` (WebView). Capacitor abandonné. Workflow mis à jour (pont PDF, partage, AAB). APK validé sur téléphone |
