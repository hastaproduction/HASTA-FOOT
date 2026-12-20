# HASTA FOOT

Application mobile de suivi du football créée par HASTA PRODUCTION.

## Fonctionnalités déjà intégrées
- Interface mobile sombre avec identité vert électrique.
- Navigation : En direct, Aujourd'hui, Compétitions et Favoris.
- Recherche d'équipes et de rencontres.
- Favoris enregistrés sur l'appareil.
- Installation PWA et cache hors connexion.
- Workflow GitHub Actions pour compiler un APK Android de débogage.

## Lancer l'application web
Ouvrir `index.html` avec un serveur web ou activer GitHub Pages sur la branche `main`, dossier `/ (root)`.

## Générer l'APK
1. Ouvrir l'onglet **Actions** du dépôt.
2. Sélectionner **Build HASTA FOOT APK**.
3. Appuyer sur **Run workflow** puis confirmer.
4. À la fin, ouvrir l'exécution et télécharger l'artefact **HASTA-FOOT-debug-APK**.

## Scores en direct
Les matchs actuellement visibles sont des données d'exemple et ne sont pas des résultats réels. Pour obtenir les scores réels, connecter un fournisseur de données football et stocker sa clé API dans les secrets GitHub. Ne jamais placer une clé privée dans le code client.

## Identifiant Android
`com.hastaproduction.hastafoot`
