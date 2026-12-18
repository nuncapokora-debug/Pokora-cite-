# Pokora — site + application installable

Une page de liens qui s'installe comme une application (PWA). Pas de dépendance, pas de build, pas de compte à créer, et toujours gratuit sur GitHub Pages.

Les fichiers, dans l'ordre :

1. `index.html` — la page et le bouton d'installation
2. `manifest.json` — nom, icônes, couleurs de l'application
3. `sw.js` — service worker, rend l'app installable et utilisable hors connexion
4. `icons/icon-192.png` — icône Android
5. `icons/icon-512.png` — icône haute résolution
6. `icons/icon-maskable-512.png` — icône adaptative (Android la recadre)
7. `icons/apple-touch-icon.png` — icône iPhone
8. `README.md` — cette notice

## Ce qu'il y a dedans

Une page de liens (link-in-bio) : avatar avec les initiales, nom, @pokora.nunca, puis quatre boutons (TikTok, WhatsApp, GitHub, email) et un encadré « collaborations ». Design sombre, mobile d'abord, lisible sur tous les téléphones.

## 1. Personnaliser (2 minutes)

Ouvre `index.html` dans un éditeur de texte et remplace :

1. Le nom : `<h1>Pokora Nunca</h1>`
2. Le pseudo : `<div class="handle">@pokora.nunca</div>`
3. La phrase de présentation : `<p class="tagline">…</p>`
4. Les liens : chaque `href="…"` des quatre boutons. GitHub pointe encore sur `https://github.com/`, mets ton profil.
5. Les initiales de l'avatar : `<div class="avatar">PN</div>`
6. La couleur d'accent : `--accent: #25d366;` (vert WhatsApp). Remplace par `#ff2d55` pour un rose, `#5865f2` pour un violet.

## 2. Tester

Double-clique sur `index.html` : il s'ouvre dans ton navigateur. Rien d'autre à installer.

## 3. Publier gratuitement sur GitHub Pages

1. Sur https://github.com/new, crée un dépôt nommé `pokora-site`, en public.
2. Sur la page du dépôt vide : *uploading an existing file*, glisse `index.html` (le fichier, pas le zip), puis *Commit changes*.
3. Onglet *Settings* → colonne de gauche *Pages* → Source : *Deploy from a branch*, branche `main`, dossier `/ (root)`, puis *Save*.
4. Attends 1 à 2 minutes et recharge la page : l'adresse s'affiche en haut, du type `https://TON-COMPTE.github.io/pokora-site/`.

Cette adresse est publique et gratuite, sans expiration. Tu peux la mettre dans ta bio TikTok.

## 4. Nom de domaine (optionnel)

Un domaine à ton nom coûte 10 à 15 € par an. Chez GitHub Pages : *Settings* → *Pages* → *Custom domain*, puis chez ton registrar un enregistrement CNAME vers `TON-COMPTE.github.io`. Le HTTPS est généré automatiquement.

## Limites à connaître

GitHub Pages est un hébergement statique : pas de base de données, pas de paiement, pas de formulaire qui enregistre des réponses. Pour ça, il faut un serveur (ou une app Base44). Pour une page de liens, c'est largement suffisant.

## Alternative : une vraie application

Si tu veux une application installable sur Android (icône sur l'écran d'accueil, notifications), ce fichier peut devenir une PWA en ajoutant un `manifest.json` et un service worker. Dis-moi et je te l'ajoute.


## 5. L'installer comme une application

Une PWA s'installe depuis le navigateur, sans Play Store. Il faut juste que la page soit servie en HTTPS : GitHub Pages le fait automatiquement.

Sur Android, une fois le site publié :

1. Ouvre l'adresse https://TON-COMPTE.github.io/pokora-site/ dans Chrome.
2. Un bouton vert *Installer l'application* apparaît sous les liens : touche-le.
3. Sinon, passe par le menu ⋮ de Chrome, puis *Ajouter à l'écran d'accueil* ou *Installer l'application*.
4. L'icône Pokora apparaît sur l'écran d'accueil. Elle s'ouvre en plein écran, sans barre d'adresse.

Sur iPhone : Safari, bouton Partager, puis *Sur l'écran d'accueil*.

## 6. Mettre à jour l'application

Modifie `index.html`, puis augmente la version du cache dans `sw.js` (`const CACHE = "pokora-v2";`). Sans ce changement, les téléphones continuent d'afficher l'ancienne version en cache.

## Ce que la PWA ne fait pas

Elle ne donne pas accès aux notifications push (il faut un serveur pour les envoyer), ni au Play Store. Pour une vraie application Android publiée, il faut un compte développeur Google (25 € une fois) et un build APK ou AAB.
