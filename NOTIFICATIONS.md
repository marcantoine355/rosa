# Notifications Rosa (sans rien installer sur le téléphone)

## 1. Mettre à jour GitHub
1. Dépôt rosa > Add file > Upload files : glissez index.html et sw.js. Commit changes.
2. Ouvrez .github/workflows/alarme.yml > crayon (Edit) > effacez tout > collez le contenu
   du nouveau alarme.yml > Commit changes.
   (S'il n'existe pas encore : Add file > Create new file, nom .github/workflows/alarme.yml.)

## 2. Règles Firebase
Firestore Database > Règles : remplacez tout par firestore.rules, avec vos deux adresses Gmail. Publier.

## 3. Créer la clé de notification (une seule fois)
1. Firebase > roue dentée > Paramètres du projet > onglet Cloud Messaging.
2. Vérifiez que « API Firebase Cloud Messaging (V1) » est « Activée ».
3. En bas, « Configuration Web » > « Certificats Web Push » > « Générer une paire de clés ».
4. Copiez la longue clé qui apparaît (elle commence souvent par B).
5. Ouvrez Rosa > Réglages > « Clé de notification » > collez > Enregistrer la clé.
   À faire une seule fois : la clé est partagée avec l'autre téléphone.

## 4. Sur chaque téléphone
Rosa > Réglages > « Activer les notifications » > Autoriser.
Le message « ✓ Notifications activées sur ce téléphone » apparaît.

## 5. Clé secrète pour GitHub (si pas encore fait)
1. Firebase > Paramètres du projet > Comptes de service > Générer une nouvelle clé privée.
2. GitHub > Settings > Secrets and variables > Actions > New repository secret.
   Name : FIREBASE_KEY. Secret : tout le contenu du fichier .json. Add secret.
3. Supprimez le fichier .json de l'ordinateur.

## 6. Tester
GitHub > onglet Actions > Alarme Rosa > Run workflow > Run workflow.
Dans la minute, chaque téléphone reçoit « Rosa : test de l'alarme ».

## Bon à savoir
- L'alarme de 21h arrive entre 21h00 et environ 21h30 (GitHub vérifie toutes les 15 minutes).
- Si le dépôt reste 60 jours sans modification, GitHub met l'alarme en pause et envoie un e-mail :
  onglet Actions > Enable workflow.
- Si une notification n'arrive pas : Paramètres Android > Applis > Rosa (ou Chrome) > Notifications > autorisées,
  et désactivez l'optimisation de batterie pour Chrome.
