# MON D.E · Quiz de révision du Diplôme d'État

Application de quiz pour réviser le Diplôme d'État (INFAS, Côte d'Ivoire), faite par des étudiants pour des étudiants.

**Ouvrir l'appli : https://le450.github.io/quiz-de-26/**

## Ce que tu peux faire

- Réviser les sujets D.E 2026 et les anciens D.E, par antenne et par matière, avec la correction après chaque question.
- Passer les compositions des niveaux L1, L2 et L3.
- Suivre la Révision nationale (journées J1 à J10).
- Faire un exercice sur mesure ou un examen chronométré.
- Suivre ton plan de révision jusqu'au D.E.
- Revoir tes erreurs avec la révision éclair.
- Marquer des questions, réviser les fiches, gagner des badges.
- Télécharger des sujets en PDF.

## Compte

- Le compte est obligatoire à la première ouverture : sans lui, tu ne peux pas avancer.
- Crée ton compte avec ton e-mail et un mot de passe de 6 caractères minimum.
- Choisis ton profil, ta filière (IDE, SFM, AS ou TBM) et ton niveau (L1, L2 ou L3).
- Mot de passe oublié : un lien arrive par e-mail (regarde aussi les spams). Il te ramène dans l'appli pour choisir un nouveau mot de passe.
- Ta progression est sauvegardée sur ton compte. Tu la retrouves sur un autre téléphone.

## Accès

- Phase de test : tout le contenu est ouvert.
- Après la phase de test : L1 et L2 restent gratuits. L3 devient payant (paiement unique, activation manuelle du compte).

## Hors ligne

Le contenu est téléchargé à la première ouverture, puis gardé sur ton téléphone. Il faut donc une connexion Internet au premier lancement. Ensuite l'appli fonctionne sans connexion et se met à jour quand le réseau revient.

## Installer l'appli

- **Android (Chrome)** : menu à trois points, puis « Installer l'application ».
- **iPhone (Safari)** : bouton Partager, puis « Sur l'écran d'accueil ».

Ouvre le site dans Chrome ou Safari, pas dans le navigateur de WhatsApp.

## Contact

Une question ou un problème de compte : écris à **appmonde.support@gmail.com**.

## Une erreur dans une question ?

Utilise le bouton de signalement sous la question. Les corrections sont déterminées sans corrigé officiel : en cas de doute, vérifie avec ton cours.

## Pour les développeurs

| Élément | Détail |
|---|---|
| Application | Fichier unique `index.html` (HTML, CSS et JavaScript natif, sans build) |
| Contenu | Table `epreuves` sur Supabase, lue au démarrage et mise en cache dans IndexedDB |
| Comptes | Supabase Auth, e-mails envoyés par Brevo |
| Hors ligne | `sw.js` (réseau d'abord, cache en secours) |
| Version test | Dépôt `Le450/quiz-de-26-test`, fichier `index-test.html` |
| Android | Dépôt `Le450/mon_de-apk` (WebView qui charge le site) |
| Maintenance | `.github/workflows/keepalive.yml` évite la mise en pause du projet Supabase gratuit |

Documents du projet : `PROJECT_CONTEXT.md` (architecture et décisions) et `PROJECT_STATUS.md` (état réel).

## Projet

Projet d'entraide, créé par un ancien étudiant de l'institut.
