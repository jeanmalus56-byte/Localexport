# Local Export — prototype Android 0.3

Projet source, pas un APK compilé. Aucun serveur intermédiaire, compte local
authentifié avec Telethon et session en mémoire. L'export est effectué dans
le stockage privé Android et la copie finale peut être enregistrée via le
sélecteur de fichiers système. Les identifiants API personnels sont demandés
dans le prototype de test ; une version publique devrait disposer de son
propre identifiant d'application conformément aux règles Telegram.

## Nouveautés 0.3
Recherche instantanée des conversations par nom, sans tenir compte des majuscules ni des accents. Liste triée A à Z, compteur de résultats et sélection explicite avant export.

## Compilation
Android Studio / JDK 17, SDK 35, Gradle 8.9 et Python 3.11 sur la machine de
compilation. Importer ce dossier puis choisir Build > Build APK(s), ou lancer
`gradle :app:assembleDebug` avec Gradle installé. Internet est nécessaire pour
récupérer les dépendances. Aucun identifiant Telegram à fournir à la compilation.

## Limites
Compilation Android et tests réels de connexion non effectués dans cet
environnement sans SDK et accès aux dépôts. Ne pas distribuer publiquement.
Tester d'abord sur un compte de test contrôlé par son propriétaire.
La session est en mémoire ; en cas d'arrêt forcé ou d'échec de révocation,
contrôler les sessions actives depuis Telegram > Paramètres > Appareils.
Pas encore de service Android de premier plan, de reprise après coupure,
de téléchargement fractionné, de chiffrement des archives ou d'affichage
HTML intégré. Un grand export demande temporairement environ deux fois
la taille des médias, et peut être interrompu par Android.
Le ZIP contient des données privées et n'est pas chiffré.
