# Dracul'art — migration vers Firebase + GitHub Pages

Le site est maintenant un projet autonome : plus besoin de compte Claude. Les joueurs créent un compte avec un **pseudo unique et un mot de passe** (e-mail facultatif, pour récupérer le mot de passe), et apparaissent dans les classements en temps réel.

Fichiers :
- `index.html` : le site complet (4 jeux, hub, comptes, classements)
- `firebase-config.js` : ta configuration Firebase (à remplir à l'étape 2)
- `firestore.rules` : les règles de sécurité (à coller à l'étape 5)

---

## Étape 1 — Créer le projet Firebase (gratuit, sans carte bancaire)
1. Va sur https://console.firebase.google.com et connecte-toi avec un compte Google.
2. « Créer un projet », donne un nom (ex. `draculart`). Tu peux désactiver Google Analytics.
3. Reste sur le forfait **Spark** (gratuit) : ne passe jamais à « Blaze » si tu veux être sûr de ne rien payer.

## Étape 2 — Récupérer la configuration
1. Page d'accueil du projet > icône **Web (`</>`)** > donne un nom à l'app > « Enregistrer l'application ». N'active pas « Firebase Hosting ».
2. Firebase affiche un bloc `firebaseConfig = { apiKey: ..., ... }`.
3. Copie ses valeurs dans `firebase-config.js` à la place des `REMPLACE-MOI`.
   Ces valeurs ne sont **pas secrètes** (elles sont toujours visibles dans le code d'un site web). C'est la sécurité des règles (étape 5) qui protège les données.

## Étape 3 — Activer les connexions
Console > **Authentication** > « Commencer » > onglet **Sign-in method** : active uniquement **E-mail/Mot de passe** (laisse « Lien dans l'e-mail » désactivé).
Les joueurs ne voient jamais d'e-mail : le site fabrique en interne une adresse fictive `pseudo@draculart.example` pour que Firebase gère le mot de passe.
Facultatif : Authentication > **Modèles** (Templates) > crayon > langue **Français**, pour que les e-mails de validation et de récupération soient en français.

## Étape 4 — Créer la base de données
Console > **Databases & Storage** > **Firestore** > « Créer une base de données » (ou « Add database ») :
- choisis l'édition **Standard**, puis « Suivant »
- emplacement : si la liste est proposée, prends un emplacement en Europe (`eur3` ou `europe-west1`) ; **il ne pourra plus être changé ensuite**. Si l'emplacement est déjà choisi d'office ou grisé (c'est le cas quand le projet en a déjà un, par exemple à cause de Google Analytics), ce n'est pas grave : le site fonctionne de la même façon, avec simplement un tout petit peu plus de latence si le serveur est loin
- démarre en **mode production**

## Étape 5 — Coller les règles de sécurité (très important)
Firestore > onglet **Règles** > efface tout, colle le contenu de `firestore.rules` > **Publier**.

## Étape 6 — Mettre le site en ligne sur GitHub Pages
1. Crée un compte sur https://github.com puis un dépôt **public** (ex. `draculart`).
2. « Add file » > « Upload files » : dépose `index.html` et `firebase-config.js` (pas besoin de `firestore.rules`), puis « Commit changes ».
3. Dépôt > **Settings** > **Pages** > Source : « Deploy from a branch », branche `main`, dossier `/ (root)` > Save.
4. Après 1 à 2 minutes, le site est à `https://TON-PSEUDO.github.io/draculart/`.

## Étape 7 — Autoriser ton domaine
Console Firebase > **Authentication** > **Settings** > **Domaines autorisés** > « Ajouter un domaine » : `TON-PSEUDO.github.io` (sans `https://` ni chemin). Par précaution (c'est requis pour les liens et fenêtres de connexion de Firebase).

## Étape 8 — Tester
1. Ouvre le site, clique sur « Se connecter », entre un pseudo et un mot de passe (8 caractères minimum), puis « Créer un compte ».
2. Joue à Vampire Run ou Bat Flap : ton score apparaît dans le classement.
3. Vérifie dans Firestore > Données : collections `users`, `usernames`, `runs`, `scores_dino`, `scores_flappy`.
4. Si un score n'est pas enregistré, ouvre la console du navigateur (F12) pour voir l'erreur.

---

## Comptes, mots de passe et e-mail facultatif
- **Inscription** : pseudo + mot de passe obligatoires (8 caractères minimum). Le pseudo est unique et ne peut plus être changé.
- **Connexion** : pseudo + mot de passe.
- **Mot de passe oublié** : possible **uniquement si le joueur a lié un e-mail**. Dans « Mon compte », il saisit son e-mail, reçoit un lien de validation et clique dessus. Attention : une fois l'e-mail validé, le joueur se connecte avec **cet e-mail** (champ « pseudo ou e-mail ») au lieu du pseudo ; son pseudo reste affiché dans les classements. On ne peut pas garder les deux, car sinon l'adresse e-mail devrait être publique pour retrouver le compte à partir du pseudo.
- Les e-mails restent dans Firebase (Authentication > Utilisateurs), visibles de toi seul, jamais dans la base publique.
- **Sans e-mail lié, impossible de récupérer un mot de passe oublié.** Solution côté admin : supprime le compte (Authentication > Utilisateurs), puis ses documents `users/UID`, `usernames/pseudo` (et ses anciens scores `scores_.../UID` si tu veux repartir de zéro) dans Firestore. Le joueur pourra recréer un compte avec le même pseudo.
- Conseille aux joueurs un mot de passe unique et non évident : Firebase limite les tentatives, mais les pseudos sont publics.

## Records et sauvegardes liés au compte
- Les **records (HI)** de Vampire Run et Bat Flap sont ceux du **compte connecté** (lus dans Firestore). En mode invité (non connecté), ils restent propres à l'appareil.
- Le **Blood Clicker** est sauvegardé **par compte** (collection privée `saves`, lisible uniquement par son propriétaire), en plus d'un cache local propre à chaque compte. Changer de compte sur le même appareil ne transfère donc rien, et on retrouve sa progression sur n'importe quel appareil.
- La progression est envoyée au cloud environ toutes les minutes quand il y a eu de l'activité, à la déconnexion et quand l'onglet passe en arrière-plan. Si le joueur joue sur deux appareils en même temps, c'est la sauvegarde la plus avancée (sang total le plus élevé) qui est conservée au chargement.
- Un joueur qui a joué en invité avant de créer son compte retrouve sa progression : elle est rattachée au premier compte qui se connecte (une seule fois).
- **Pense à republier `firestore.rules`** (Firestore > Règles > Publier) : il contient une nouvelle règle pour `saves`.

## Ce que la sécurité garantit (et ses limites)

**Ce que les règles empêchent vraiment :**
- Modifier ou supprimer le score de quelqu'un d'autre, ou le sien à la baisse : on ne peut écrire que **son propre** document et seulement pour l'**augmenter**. La suppression est interdite à tout le monde.
- Se faire passer pour quelqu'un d'autre : le pseudo est choisi **une seule fois**, il est **unique** (insensible à la casse), et il est vérifié à chaque score, donc impossible à falsifier.
- Écrire une date truquée : elle est fixée par le serveur.
- Envoyer un score énorme sans avoir joué : au début de chaque partie, le site enregistre une « run » **horodatée par le serveur**. Les règles refusent un score supérieur à ce qu'on peut atteindre dans le temps écoulé depuis (Vampire Run : environ 36 pts/s au maximum, plafond 20 000 ; Bat Flap : environ 1,5 tuyau/s, plafond 500). Chaque nouveau record exige une nouvelle partie.

**Ce qu'aucun site statique ne peut empêcher :**
- Un tricheur déterminé peut contourner le jeu et envoyer lui-même un score **plausible** (par exemple attendre 2 minutes et envoyer le maximum théorique). Les règles le limitent aux scores d'un joueur parfait, mais ne le détectent pas. Pour une vérification totale, il faudrait rejouer la partie sur un serveur (Cloud Functions), ce qui oblige à passer au forfait Blaze avec carte bancaire.
- **Blood Clicker est le point faible** : son score dépend d'une progression sauvegardée dans le navigateur, qu'on peut modifier, et rien ne permet de borner proprement sa croissance. Les règles n'imposent que le pseudo, un plafond (1e18) et un délai de 20 s entre deux mises à jour. Si ce classement te semble trop facile à tricher, supprime la carte du hub ou le classement du clicker.

**Modération** (console Firebase) :
- Supprimer un faux score : Firestore > Données > `scores_...` > le document (son identifiant est l'UID du joueur) > supprimer.
- Bloquer un compte : Authentication > Utilisateurs > ⋮ > « Désactiver le compte ».
- Changer un pseudo : modifie `name`/`nameLower` dans `users/UID` et renomme le document dans `usernames`.

**Durcissements optionnels :**
- **App Check** (gratuit, reCAPTCHA) : Console > App Check, pour bloquer les requêtes qui ne viennent pas de ton site.

## Quotas gratuits (Spark)
Environ 50 000 lectures et 20 000 écritures par jour pour Firestore. Chaque fin de partie coûte quelques lectures/écritures ; c'est très largement suffisant pour une école. Si la limite est atteinte, la base se bloque jusqu'au lendemain, sans frais.

## Modifier le site ensuite
- **Mots du Dracu'dle** : ouvre `index.html`, cherche `const DAILY={}` et ajoute `'2026-12-23':'OMBRE'` (date `AAAA-MM-JJ`, mot de 5 lettres).
- Après chaque modification, remets `index.html` sur GitHub (Upload files, même nom) ; le site se met à jour en 1 à 2 minutes.
