# PROJECT_STATUS.md — État du développement de Mon D.E

> À mettre à jour à la fin de chaque session par l'assistant qui a travaillé (Claude ou Codex). Ne jamais déclarer « terminé » sans vérification dans le code ou test réel.

- Dernière mise à jour : 2026-12-25
- Mise à jour par : Claude
- Branche : `main`
- Dernier commit observé de `quiz-de-26` : `e9c00ac` (2026-12-08, PDF avec identité, partage à deux boutons). Dernier commit observé de `mon_de-apk` : `c41aafa`
- Arbre de travail : la version locale d'`index.html` est plus récente que `e9c00ac` (voir §9)

## 1. Terminé et vérifié

| Élément | Vérification |
|---|---|
| Syntaxe JavaScript des 6 scripts de `index.html` | `new Function()` sous Node : 6 sur 6 valides (2026-12-07) |
| Présence de `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` à la racine | Fichiers listés |
| Enregistrement du service worker (`./sw.js`) | Présent dans le code |
| Partage d'une question via `navigator.share` avec repli | Code lu (présence). Test sur téléphone : À confirmer |

| APK Android (`Le450/mon_de-apk`, commit `ebc5de7`, ancien `apk.yml` racine supprimé par `c41aafa`) | Compilation verte. Release avec `MON-DE.apk` et `MON-DE.aab` (numéro de release : À confirmer). Installée par le propriétaire sur son téléphone |
| Téléchargement d'un PDF dans l'APK : enregistrement dans Téléchargements, boîte « Ouvrir / Partager » | Validé sur téléphone par le propriétaire le 2026-12-07 (version Android : À confirmer) |
| Partage d'une question (ancienne version), sauvegarde de progression par fichier, mode hors ligne dans l'APK | Déclarés fonctionnels par le propriétaire le 2026-12-07 |
| PDF : filigrane « MON D.E » en diagonale, lien officiel en pied de page, sommaire cliquable et signets (PDF à plusieurs sections) | Poussé dans `e9c00ac`. Fichiers générés validés avec qpdf et pypdf. Test sur téléphone : À confirmer |
| Disposition ordinateur (≥ 900 px), survol, raccourcis clavier | Testé dans Chrome sans interface graphique (2026-12-08). Pas encore poussé (§9) |
| Partage d'une question : un seul bouton « Partager », fenêtre de choix avec ou sans réponse | Texte généré testé dans Chrome sans interface graphique. Pas encore poussé (§9). Test sur téléphone : non effectué |

## 1 bis. Travaux du 2026-12-09 (Supabase, comptes, filières, version test)

| Élément | État |
|---|---|
| Espace Réviser : « Compléments du résumé » de pédiatrie (7 rubriques, texte seul) | Dans `index.html` (production). Poussé par le propriétaire |
| Serveur Supabase (projet `mon-de`, ref `onbphwzveljizxipvrcw`, offre gratuite) : bucket public `content`, tables `profiles`, `progress`, `entitlements`, déclencheur à la création de compte (`supabase_setup.sql`) | Exécuté par le propriétaire. Le connecteur Supabase de Claude pointe vers un autre compte : tout le SQL est livré en fichier |
| Contenu à distance : `manifest.json` + fichiers (`ped_res.json`), cache sur l'appareil, repli sur le contenu intégré | Testé (simulation), en production |
| Compte facultatif + progression en ligne (inscription, connexion, envoi, récupération, déconnexion) | Testé sur téléphone par le propriétaire, en production |
| Version test : dépôt `Le450/quiz-de-26-test`, fichier `index-test.html`, bandeau « VERSION TEST », dossier `test/` du bucket, icône avec point rouge (`icon-test-*.png`, `manifest-test.webmanifest`) | Livré. Les étudiants ne sont pas touchés |
| Test : écran d'inscription, profil (nom, avatar ou photo), écran filière puis niveau (listes déroulantes), profil modifiable, connexion sur un autre appareil | Testé en simulation. Essai sur téléphone : À confirmer |
| Test : accès par filière et niveau (tableau `FIL_ACC`) : IDE L3 = tout (sans Gynécologie, SR-PF, Santé publique 2) ; SFM L3 = Pédiatrie, Santé publique, Santé publique 2, Gynécologie, SR-PF ; autres niveaux, ASI/ASO et TBM = tout grisé « en cours de téléversement » | Testé en simulation |
| Test : sections SFM intégrées depuis le fichier du propriétaire (Gynécologie 7 sujets, SR-PF 8, Santé publique 2, cas cliniques) | Testé en simulation |

Mises à jour du 2026-12-10 (version test) :
- SFM L3 : Anciens D.E, Révision nationale, Mélange national, Plan de révision, Études de cas, Recherche, Défi du jour, Révision éclair et Attention sont ouverts et filtrés par matière (Pédiatrie, Santé publique, Gynécologie, SR-PF).
- IDE L3 ne voit plus Gynécologie, SR-PF ni Santé publique 2.
- ASI/ASO : matières listées en attente (Médecine, Chirurgie, Santé publique, Pédiatrie, Hygiène hospitalière), sans contenu. Question ouverte : le contenu IDE existant vaut-il pour ASI/ASO L3 ? [À compléter]
- TBM : matières listées en attente (Parasitologie, Bactériologie-Virologie, Biochimie, Immunologie, Hématologie), sans contenu.
- Priorité : les L3. L1 et L2 restent grisés pour toutes les filières.
- `PASSAGE_EN_PRODUCTION.md` : liste d'étapes et retour arrière. À ne pas appliquer avant validation.

À faire par le propriétaire : exécuter `supabase_profil.sql` (colonnes filière, niveau, avatar ; AXI/AXO renommé ASI/ASO), téléverser `content/` à la racine du bucket et dans `test/`, pousser les fichiers test.

## 1 ter. Travaux du 2026-12-14 (après le D.E : nouvelle année, appli neuve)

| Élément | État |
|---|---|
| Blanc vs Révision : 11 réponses du D.E blanc alignées sur les journées de révision (la révision prime) | Fait, testé en simulation |
| « D.E Blanc 2026 » rangé dans Anciens D.E ; tuile d'accueil et entrée du menu retirées | Fait, testé |
| Fusion du fichier `index.html` du propriétaire (FX_VER 2027.01.28 : explications « Réponse retenue », sujets med25, ped25, chir3, sp4, spcas) avec la version test (comptes, filières) | Fait, testé (IDE, SFM, TBM, IDE L1) |
| Plus de version test séparée : un seul `index.html` | Décision du propriétaire |
| Effacement unique des données locales au premier lancement (clé `monde_y2027_v1`) | Fait, testé |
| Connexion obligatoire (Supabase) : se connecter, créer un compte, mot de passe oublié | Testé en simulation. Essai réel : À confirmer |
| Profil : 3 avatars ou photo de l'appareil, puis filière (IDE, SFM, AS, TBM) et niveau (L1, L2, L3 ; pas de L3 pour AS) | Testé en simulation |
| ASI/ASO renommé AS (Auxiliaire de santé). TBM = Technicien de biologie médicale. Listes de matières AS et TBM retirées | Fait. SQL `3_filiere_AS.sql` à exécuter |
| Couleurs rouges de la catégorie Attention retirées ; catégorie Attention supprimée | Fait |
| « Exercice personnalisé » dans Sujets d'entraînement : matière, nombre de questions, durée 0 à 1 h 30 | Fait, testé |
| Base de questions `exo_questions` (Supabase) : chargée par filière et niveau, cache 6 h, compte dans « Ma progression » et les erreurs | Testé en simulation |
| Section réservée (code, D.E 2026 version A) supprimée | Fait |
| « Quoi de neuf » vidé | Fait |
| Nouvelle interface (police Plus Jakarta Sans, dégradé vert d'eau vers violet, mode sombre) | Fait |
| Accueil : tuiles « Sujets d'entraînement » et « Plan de révision » à la place de « Révision nationale » ; tutoriel mis à jour | Fait, testé |
| Bouton « Commencer » de la séance du jour qui chevauchait le titre | Corrigé |

SQL exécuté par le propriétaire le 2026-12-14 : `1_tables.sql` (colonnes `filiere`, `niveau`, `avatar` confirmées par capture). À exécuter : `2_questions.sql` (903 questions, une seule fois) si la table est vide, `3_filiere_AS.sql`. À configurer : Authentication → URL Configuration.

En attente : récupération des questions et réponses des 40 formulaires Microsoft Forms de la Révision nationale 2025 avec Claude dans Chrome (extension non connectée le 2026-12-14). Contenu AS, TBM, L1 et L2 : le propriétaire travaille sur les cours.

## 1 quater. Révision nationale 2025 dans l'appli (2026-12-24)

| Élément | État |
|---|---|
| 40 sujets, 2 011 questions, clés `r5{m,p,s,c}{1..10}`, `payant`, 3 SQL par environnement | Testé sur base locale et en simulation mobile. Exécution dans Supabase : À confirmer |
| Menu 2025 : chaque matière passe du formulaire à l'appli dès que sa clé est dans Supabase (`RN25`, `rn25Tile`) | Testé en simulation avec et sans le SQL. Essai sur téléphone : À confirmer |
| Matière 2025 validée automatiquement à la fin du sujet | Testé en simulation |
| 87 réponses « À vérifier », 8 captures manquantes | En attente du propriétaire |

## 1 quinquies. Tableaux des études de cas (2026-12-25)

| Élément | État |
|---|---|
| Énoncés de santé publique en vrais tableaux. Format dans le contexte : lignes `\|a\|b\|`, titre `## `, puces `- `. Données des malades laissées en phrases (décision du propriétaire) | Validé par le propriétaire sur la version de test |
| Énoncé ouvert à la 1re question du cas puis replié sous « Voir l'énoncé du cas ». Table de Lund et Browder dans sa propre barre | Validé par le propriétaire sur la version de test |
| Questions à relier en tableau, questions à classer en liste numérotée, tableaux dans le PDF | Testé en simulation |
| 34 questions de la Révision nationale 2025 retrouvées grâce aux captures du propriétaire (Pédiatrie J2, Santé publique J1, J3, J5, J6, J9) ; cible des filles de 9 ans : 1,86 % | Calculs conformes au corrigé. Testé en simulation |
| Dessins dans l'énoncé : `![texte](nom)`, images dans `FIGS` (`index.html`) | Testé en simulation |
| SQL unique `MON_DE_mise_a_jour_prod.sql` (tableaux, 21 corrections, 34 questions, base `exo_questions` alignée). À lancer après la mise en ligne de `index.html` | Testé sur une copie de la base. Exécution en production : À confirmer |

## 1 sexies. Ergonomie, soutien et décisions RN 2025 (2026-12-25)

| Élément | État |
|---|---|
| Révision espacée : question ratée revue après 1, 3 puis 7 jours, 20 par jour au maximum. Clé `quiz_sr_v1`, sauvegardée sur le compte | Dans `index.html` et `index-test.html`. Testé dans Chrome sans interface graphique. Téléphone : À confirmer |
| Bouton retour du téléphone : une page à la fois, sans saut de menu. « ← Retour » fait de même | Testé en simulation. Téléphone : À confirmer |
| Fondu au changement d'écran supprimé ; position gardée quand on choisit une matière ou un nombre | Testé en simulation |
| Question « As-tu terminé et envoyé cette matière ? » et liens Microsoft Forms 2025 supprimés | Testé en simulation |
| « Soutenir le créateur » (L1 et L2) : menu, bas de l'accueil, après 14/20 ou plus, une fois par semaine. Clé `monde_soutien_v1` | Testé en simulation. Lien Wave « Autre montant » : À confirmer sur téléphone |
| Indication « Clavier » réservée à l'ordinateur | Testé en simulation |
| RN 2025 : 76 fiches tranchées par le propriétaire, 7 questions retirées, plus aucune réponse « À vérifier ». Même réponse reportée dans l'ancien D.E de Korhogo (`k2s` 4, 12, 29, 43) et dans `bkp` 1 | SQL testés sur une base locale : 187 sujets sur 187 conformes. À lancer par le propriétaire |

Décision du propriétaire : lancement en mars ou avril 2027 avec le site et l'APK, paiement Wave dans l'appli. Le Play Store vient plus tard.

## 2. Présent dans le code mais non testé

Sujets et anciens D.E, RN 2025 et 2026, quiz personnalisé, examen chronométré avec brouillon, plan de révision, compte à rebours, défi du jour, cas cliniques, révision éclair, marques, badges, recherche, profil, sauvegarde et restauration, signalement, export PDF intégré avec page « Sommaire ». Détail dans `PROJECT_CONTEXT.md` §4.

## 3. En cours

| Élément | Détail |
|---|---|
| Application Android | Version fonctionnelle installée. Détection de capture écrite (`apk.yml` non poussé, §9). Reste : test sur Android 9 ou moins, compte Play Console, politique Google sur les applications WebView (À vérifier), icônes et captures pour la fiche |

## 4. Non commencé

- Paiement et agrégateur (cahier 5).
- Publication Play Store.
- Détection de capture sur Android 13 ou moins (non prévue). Impossible sur web et PWA.
- Espace « Réviser » (cahier 3) : état À confirmer.

## 5. Bugs connus

- Première ligne parasite dans `README.md` : `[README (1).md](https://github.com/user-attachments/files/...)`. À corriger avec accord du propriétaire.
- Aucun autre bug documenté. À confirmer par le propriétaire.

## 6. Difficultés techniques

- `index.html` fait ~2 Mo et ~12 900 lignes, avec de nombreuses surcouches de fonctions (`_go`, `_show`, `_check`, `_end`, `_menu`). Une modification mal placée casse l'enchaînement.
- Aucun test automatisé dans le dépôt.
- Le téléchargement de PDF dans une application installée dépend de l'architecture (PWA ou APK). Non tranché pour la production.
- Aucun accès au dépôt en écriture depuis les sessions Claude (lecture seule). Le propriétaire pousse via PyCharm.
- Détection de capture : uniquement Android 14 et plus, application installée (APK). Impossible sur site web ou PWA.
- Le projet Capacitor préparé le 2026-12-07 est abandonné (doublon avec `mon_de-apk`).
- Les données de l'application (`localStorage`) sont propres à chaque installation (Chrome, PWA, APK). Une désinstallation les efface. Faire une sauvegarde avant toute nouvelle APK et installer par-dessus sans désinstaller.
- Une première installation de l'APK a fait perdre des données au propriétaire (le 2026-12-07).

## 7. Derniers fichiers modifiés

- `index.html` : `e9c00ac` (PDF, partage). Version locale plus récente : style ordinateur, raccourcis clavier, fenêtre de choix du partage, bandeau de capture.
- `mon_de-apk/.github/workflows/apk.yml` : version avec détection de capture prête, non poussée.
- `AGENTS.md`, `CLAUDE.md` : inchangés depuis `87aa7ba`.

## 8. Tests effectués

| Date | Test | Résultat |
|---|---|---|
| 2026-12-07 | Contrôle de syntaxe des 6 scripts inline | Réussi |
| 2026-12-07 | APK sur téléphone (propriétaire) : PDF avec Ouvrir/Partager, partage d'une question, sauvegarde de progression, hors ligne | Réussi (déclaré par le propriétaire) |
| 2026-12-07 | APK sur Android 9 ou moins | Non effectué |
| 2026-12-08 | Disposition téléphone et ordinateur, raccourcis clavier, texte de partage (Chrome sans interface graphique) | Réussi |
| 2026-12-08 | Validité des PDF générés (qpdf, pypdf : liens, signets, filigrane) | Réussi |
| 2026-12-08 | Nouvelles fonctions PDF, fenêtre de partage et détection de capture sur téléphone (Android 15) | Non effectué |

## 9. Changements non validés

À pousser par le propriétaire (aucun accès en écriture depuis Claude) :

1. `index.html` (dépôt `quiz-de-26`) : fenêtre de choix du partage, disposition ordinateur, raccourcis clavier, bandeau de capture.
2. `apk.yml` (dépôt `mon_de-apk`, `.github/workflows/apk.yml`) : détection de capture. Puis lancer « Run workflow ».
3. Avant d'installer la nouvelle APK : sauvegarder la progression, installer par-dessus, ne pas désinstaller.
4. Tester sur le téléphone (Android 15) : PDF, partage, capture d'écran.

## 10. Prochaine tâche recommandée

1. Pousser le nouvel `index.html`, exécuter les SQL restants, configurer les adresses de redirection, tester la connexion sur téléphone.
2. Récupérer les formulaires de la Révision nationale 2025 (Claude dans Chrome).
3. Ajouter le contenu AS, TBM, L1 et L2. Puis paiement, puis Play Store.

## 11. Journal des sessions

| Date | Assistant | Résumé |
|---|---|---|
| 2026-12-07 | Claude | Analyse du dépôt. Création des fichiers de mémoire (poussés, `87aa7ba`). Découverte de `mon_de-apk` (WebView). Capacitor abandonné. Workflow mis à jour (pont PDF, partage, AAB). APK validé sur téléphone |
| 2026-12-08 | Claude | PDF : filigrane, lien, sommaire cliquable, signets (poussé, `e9c00ac`). Partage : bouton unique avec choix avec ou sans réponse. Optimisation ordinateur et raccourcis clavier. Détection de capture (Android 14+). Mémoire mise à jour |
| 2026-12-09 | Claude | Compléments pédiatrie. Supabase : contenu à distance, compte facultatif, progression en ligne. Version test séparée. Inscription, profil, filière et niveau, accès par filière, sections SFM, logo de test. Mémoire mise à jour |
| 2026-12-10 | Claude | Version test : filtrage SFM complet, listes de matières ASI/ASO et TBM, liste de passage en production. Rapports mis à jour le 2026-12-13 |
| 2026-12-14 | Claude | Réponses blanc alignées sur la révision. Fusion avec le fichier du propriétaire. Appli neuve : connexion obligatoire, profil, filière AS. Exercice personnalisé et base `exo_questions`. Nouvelle interface. Section réservée et Attention supprimées. Quoi de neuf vidé |
| 2026-12-22 | Claude | Contenu des épreuves servi par Supabase (index.html allégé). Mot de passe oublié : `redirect_to` + écran « Nouveau mot de passe » avec œil. Œil sur tous les champs de mot de passe. Clic sur la photo du menu : ouvre Paramètres. Audit : `sw.js` ne met plus en cache les erreurs, `localStorage.clear` ciblé, filet d'erreurs global, contrastes, `fxGoTo` sans `new Function`. Ajout `keepalive.yml`. Testé avec un faux serveur Supabase, pas avec le vrai e-mail ni sur téléphone |
| 2026-12-22 | Claude | Écran de connexion : lien « Comment créer mon compte ? » qui déplie la vidéo `tuto-compte.mp4` (720×1280, 0,7 Mo, chargée à l'appui). Testé sur la version de test (poussée `d2a552c`) par le propriétaire. Non testé : lecture sur iPhone |
| 2026-12-23 | Claude | Contenu L3 payant protégé côté Supabase : `index.html` demande le catalogue (`epreuves_meta`), les questions gratuites (`epreuves_extraits`) et les épreuves autorisées pour le compte. Sujet verrouillé : écran de paiement. Cache valable 30 jours sans contrôle. Testé en local (base simulée, L1/L2/L3, IDE et SFM) ; version de test en ligne, activation d'un compte validée par le propriétaire. Lecture en production encore ouverte : fermeture (étape 4 du guide) et `OPEN=false` le jour du lancement |
| 2026-12-23 | Claude | Ergonomie (`index.html`) : barre du bas (Accueil, Réviser, Séance, Examens, Progrès ; « Sujets » en L1 et L2), menu réduit à 4 lignes, déconnexion avec confirmation (carte du compte, bas de Paramètres, menu), reprise en haut de l'accueil, bouton principal fixe pendant le quiz, un seul objectif par jour, offre d'installation jamais pendant un quiz. Sujets d'entraînement (5 à 60 questions, 0 à 1 h 30, étude de cas toujours entière, hors ligne) remplace « Attention ». L3 sans accès : 20 questions par jour après le lancement. Vérifié par le propriétaire sur la version de test (`bbf6ab2`) : barre, sujet d'entraînement, mode avion, déconnexion et reconnexion. Non testé : iPhone |
- 2026-12-24 (Claude) : Révision nationale 2025 intégrée (3 SQL `prod`, `index.html`). Base : `3f03353`. Prochaine étape : relecture des réponses « À vérifier » et captures manquantes.
- 2026-12-25 (Claude) : tableaux des études de cas, barres repliables, 21 corrections de réponses décidées par le propriétaire (`index.html` + SQL). Base : `89b2efb`. 34 questions 2025 retrouvées ; J3 Santé publique 44 et 45 supprimées (données absentes du sujet). Prochaine étape : réponses « À vérifier » de la Révision nationale 2025.
- 2026-12-25 (Claude, suite) : révision espacée, navigation, fondu, fin des formulaires 2025, « Soutenir le créateur », décisions finales RN 2025 (`index.html`, `index-test.html`, SQL en 2 parties par environnement). Base : `89b2efb` (principal) et `6d28ad6` (test). Prochaine étape : mettre en ligne la version test, lancer les 2 SQL test, vérifier sur téléphone, puis faire la production.
