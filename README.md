# Grand Loto Français

Application web multijoueur de loto français. Le code principal est dans `index.html`.

## Prérequis

Créez un projet dans la [console Firebase](https://console.firebase.google.com/), puis :

1. Ajoutez une application web et copiez sa configuration.
2. Activez **Authentication > Sign-in method > Anonymous**.
3. Créez une base **Cloud Firestore**.

## Configuration de l’application

1. Copiez `firebase-config.example.js` en `firebase-config.js` à la racine du projet.
2. Dans `firebase-config.js`, remplacez les valeurs par la configuration de votre application web Firebase.
3. Conservez `window.__app_id` à `grand-loto-francais`.

Le fichier `firebase-config.js` est ignoré par Git. Ne le commitez pas et ne partagez pas vos clés.

## Règles Firestore

Dans Firebase, ouvrez **Firestore > Rules**, remplacez le contenu par celui de `firestore.rules`, puis publiez les règles. Le fichier `firebase.json` référence également ce fichier pour un déploiement avec la CLI Firebase.

## Utilisation

Utilisez un serveur web local pour ouvrir l’application. L’animateur crée une partie, puis partage le code du salon, le lien ou le QR code avec les joueurs.

L’hébergement de l’application reste à configurer séparément.
