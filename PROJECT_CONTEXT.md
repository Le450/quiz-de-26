# PROJECT_CONTEXT.md — Mémoire permanente de Mon D.E

> Fichier de référence pour Claude et Codex. Les faits ci-dessous viennent du code du dépôt (vérifiés le 2026-12-08, mis à jour le 2026-12-14) ou des consignes du propriétaire. Toute autre information est marquée « À confirmer ».

## 1. Identité du projet

- Nom : **Mon D.E** (titre HTML : « MON D.E – Sujets D.E blanc »).
- Finalité : réviser le Diplôme d'État (D.E) infirmier de l'INFAS (Côte d'Ivoire) avec des sujets, des quiz et des fiches.
- Public cible : étudiants infirmiers (IDE) de l'INFAS. Les contenus actuels sont centrés sur la filière IDE.
- Esprit : projet d'entraide, gratuit et sans but commercial (README). Une offre payante est envisagée plus tard (voir §6).
- Propriétaire : Marc (étudiant infirmier en fin de cycle, développeur débutant, Mac, PyCharm).
- Dépôt : `Le450/quiz-de-26` (branche active observée : `main`).
- URL publique : https://le450.github.io/quiz-de-26/ (GitHub Pages).
- Langue de l'application et des échanges : français.

## 2. Architecture confirmée (vérifiée dans le code)

| Élément | Constat |
|---|---|
| Structure | Application monofichier : `index.html` (~2 Mo, ~12 900 lignes) |
| Technologies | HTML, CSS et JavaScript natif. Aucun framework. Aucune étape de build |
| PWA | `manifest.webmanifest`, `sw.js` (réseau d'abord, cache en secours), `icon-192.png`, `icon-512.png` |
| Stockage | `localStorage` par appareil (clés `monde_*` et `quiz_*`). Compte facultatif et progression en ligne via Supabase (projet `mon-de`, appels `fetch` directs, session dans `monde_auth_v1`). Contenu à distance : bucket public `content` |
| Version test | Dépôt `Le450/quiz-de-26-test`, fichier `index-test.html` (détecté par `MONDE_TEST`), dossier `test/` du bucket, icône avec point rouge. Les nouveautés y sont validées avant la production |
| Mesure d'audience | Google Analytics (gtag) intégré dans `index.html` |
| PDF | Générateur intégré sans bibliothèque (`/* Export PDF : générateur intégré */`) |
| Hébergement | GitHub Pages |
| Application Android | Dépôt séparé `Le450/mon_de-apk` : WebView Android (`ci.monde.app`) qui charge le site. Compilation par GitHub Actions (`.github/workflows/apk.yml`), APK signé publié dans les Releases. Secrets requis : `ANDROID_KEYSTORE_B64`, `ANDROID_KEYSTORE_PASS`. Pont JavaScript `MondeAndroid` (`savePdf`, `saveFile`, `shareText`) et détection de capture (Android 14+, permission `DETECT_SCREEN_CAPTURE`) appelant `window.onMondeScreenshot` |

## 3. Modèle de données et moteur (ne pas casser)

- Format d'une question : `[texte, options, lettres réponse, explication, contexte|null, estVraiFaux]`.
- Les épreuves sont dans l'objet `D`. Le menu « Ancien D.E » est dans `AN`. Les matières sont dans `MAT`.
- Fonctions du moteur à ne pas modifier sans demande explicite : `menu`, `subj`, `go`, `show`, `check`, `end`, `rev`, `qz`, `sq`, `oy`, `oa`, `om`.
- Le code enveloppe ces fonctions par des surcouches (`const _go = go;` etc.). Respecter ce motif et l'ordre des surcouches.
- Suivi « Ma progression » : module `progress`, clé `monde_progress_v1`.
- Libellé de matière : « Médecine » (pas « Soins infirmiers en médecine »).
- Explications : moins de 20 mots. Réponse incertaine : mention « À vérifier. » dans l'explication. Ne jamais inventer une donnée absente du sujet.
- Les corrigés ne sont pas fournis dans les PDF sources : les réponses sont déterminées par l'équipe.

## 4. Fonctionnalités présentes dans le code (présence vérifiée, fonctionnement non testé ici)

- Sujets D.E blanc 2026 et anciens D.E, par antenne et par matière, avec correction après chaque question.
- Révision nationale (RN) 2025 (J1 à J10) et RN 2026 (`rn`, `rn26j`).
- Quiz personnalisé (`qz`), examen chronométré (`examSetup`, `examStart`) et brouillon de composition (`monde_composition_draft_v1`).
- Plan de révision (`fxPlan`), compte à rebours vers le D.E (`DE_START`, 2026-12-12).
- Révision éclair, suivi des erreurs (`quiz_errors_v1`), défi du jour (`fxDefi`), cas cliniques (`fxCases`), cartes formules (`uxCards`).
- Questions marquées (`uxMarks`), badges (`uxBadges`), série de jours, statistiques (`fxStatsPage`).
- Recherche de questions (`fxFind`, `uxSearch`).
- Profil et avatar (`quiz_profile_v1`), thème clair ou sombre, actualités (`NEWS`).
- Sauvegarde et restauration de la progression par code ou fichier (`fxBackup`, `FX_KEYS`).
- Bouton de signalement d'erreur sous la question (`REPORT_FORM`).
- Partage d'une question : un bouton « Partager » ouvre une fenêtre de choix (avec ou sans réponse et explication). `fxShareAsk` (fenêtre), `fxShareQ(avec)` (texte, `navigator.share` avec repli). Dans l'APK : `MondeAndroid.shareText`.
- Partage du défi du jour via WhatsApp uniquement (`fxShare`).
- Export PDF intégré (`FXP`) : page « Sommaire », filigrane « MON D.E » en diagonale, lien officiel en pied de page, sommaire cliquable et signets (PDF à plusieurs sections). Le code appelle `MondeAndroid.savePdf` s'il existe.
- Disposition ordinateur (≥ 900 px) dans `<style id="fx-desktop">`, raccourcis clavier (script en fin de `index.html`).
- Bandeau de capture d'écran `#fx-shot` (`window.onMondeScreenshot`), actif seulement dans l'APK Android 14+.

## 5. Décisions confirmées par le propriétaire

- Application gratuite. Depuis le 2026-12-14, la connexion (Supabase) est obligatoire à l'ouverture : compte, profil (avatar ou photo), filière et niveau. Le premier lancement de la nouvelle année efface les données locales une fois.
- Depuis le 2026-12-14 (D.E terminé), il n'y a plus de version test séparée : un seul `index.html`. Les livraisons se font seulement à la demande du propriétaire.
- Filières : IDE, SFM, AS (Auxiliaire de santé, niveaux L1 et L2 seulement), TBM (Technicien de biologie médicale). Niveaux : L1, L2, L3. Le contenu actuel correspond aux L3 IDE et SFM. Accès réglé par le tableau `FIL_ACC`. AS, TBM, L1 et L2 grisés « en cours de téléversement », sans liste de matières.
- Les questions de la base `exo_questions` (Supabase) alimentent « Exercice personnalisé » (Sujets d'entraînement) sans mise à jour de l'appli. Les réponses des journées de révision priment sur celles du D.E blanc.
- Pas de section réservée, pas de catégorie Attention, pas de couleurs rouges ajoutées. « Quoi de neuf » repart vide.
- Hébergement sur GitHub Pages. Chaque nouvelle version est livrée sous le nom `index.html`.
- Une épreuve est intégrée à la fois. Contrôle `node --check` et contrôle des questions et réponses après chaque épreuve.
- Le moteur n'est pas modifié sans demande.
- Les travaux de développement du cahier des charges sont reportés après le D.E (décision du cahier du 2026-12-06). Le D.E est prévu le 2026-12-12 (valeur du code, à confirmer).
- Application Android : on repart du dépôt existant `Le450/mon_de-apk` (WebView). Le projet Capacitor étudié le 2026-12-07 est abandonné (doublon). Pas de compte Play Console pour l'instant.
- Lien officiel dans les PDF et les partages : https://le450.github.io/quiz-de-26/.
- Filigrane des PDF : le nom de l'application « MON D.E » (texte, pas de logo graphique).
- Partage d'une question : un seul bouton avec choix « avec » ou « sans » réponse (les deux boutons ont été supprimés).
- Détection de capture : réalisée seulement sur Android 14+ dans l'APK. Le téléphone du propriétaire est sous Android 15.
- Le côté natif Android (pont `MondeAndroid`) vit dans `mon_de-apk`. Le site l'appelle depuis `index.html`. Garder les deux synchronisés.

## 6. Cahier des charges (version de travail du 2026-12-06)

| Réf. | Demande | Constat dans le code |
|---|---|---|
| 4.1 | Bouton « Partager » natif sur chaque question avec intitulé, propositions, bonne réponse selon réglages, nom et lien | Fait : bouton unique, choix avec ou sans réponse, nom et lien. Poussé : non (version locale). Test sur téléphone : À confirmer |
| 4.2 | Téléchargement réel des PDF dans la version installée (Téléchargements, confirmation, ouvrir, partager) | Téléchargement par lien `download` et crochet `MondeAndroid.savePdf`. Côté natif dans `mon_de-apk` (workflow actif depuis le 2026-12-07). Enregistrement dans Téléchargements et boîte Ouvrir/Partager validés sur téléphone par le propriétaire |
| 4.3 | Filigrane discret sur chaque page PDF, nom et lien de l'app | Fait (texte « MON D.E » en diagonale + lien en pied). Poussé dans `e9c00ac`. Test sur téléphone : À confirmer |
| 4.4 | Sommaire cliquable et signets dans les PDF | Fait pour les PDF à plusieurs sections. Poussé dans `e9c00ac` |
| 4.5 | Détection de capture d'écran (secondaire) | Code écrit pour Android 14+ (APK). Impossible sur web et PWA. Non poussé, non testé |
| 5 | Paiement unique pour les résumés (Paystack ou Flutterwave, tests Sandbox) | Non commencé. Taux de 1,95 % et 2,5 % HT non vérifiés : ne pas utiliser |
| 3 | Espace « Réviser » (fiches par matière, chapitre, leçon, questionnaires, compositions) | À confirmer : l'état exact n'est pas établi dans le code |

## 7. Exigences d'expérience utilisateur

- Usage principal sur téléphone Android (Chrome ou application installée).
- Fonctionnement hors ligne.
- Lisibilité à l'écran et à l'impression pour les PDF (A4).
- Message clair après chaque téléchargement. Gestion des erreurs.
- Ouvrir le site dans Chrome ou Safari, pas dans le navigateur de WhatsApp (README).
- Cohérence entre version web, PWA installée et APK.

## 8. À ne pas supprimer ni modifier sans autorisation du propriétaire

- Le moteur (§3) et le format des questions.
- Les clés `localStorage` (`monde_*`, `quiz_*`) : un changement casserait les sauvegardes des utilisateurs.
- Les épreuves, les réponses et les explications existantes.
- Le suivi de progression, la sauvegarde et la restauration.
- Le bouton de signalement et son formulaire.
- Les fichiers `manifest.webmanifest`, `sw.js` et les icônes.
- Le lien public https://le450.github.io/quiz-de-26/.

## 9. Idées encore à étudier (non décidées)

- Détection de capture sur Android 13 ou moins (non prévue).
- Choix de l'agrégateur de paiement (Paystack, Flutterwave ou autre).
- Publication sur le Play Store (compte Play Console, format AAB, niveau d'API cible exigé : À vérifier, politique Google sur les applications WebView : À vérifier).
- Logo graphique pour le filigrane (le propriétaire a choisi le nom en texte pour l'instant).
- Nom de domaine propre.

## 10. Informations à confirmer

- Nature de l'application distribuée au public (PWA, APK ou autre).
- Date et heure exactes du D.E (le code indique le 2026-12-12 à 6 h).
- Budget prévisionnel et tarifs actuels des agrégateurs.
- État réel de l'espace « Réviser ».
