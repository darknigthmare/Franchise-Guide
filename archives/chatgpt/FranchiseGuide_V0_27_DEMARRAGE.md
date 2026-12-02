# Démarrage et mise à jour — FranchiseGuide 0.27.0

## Avant de remplacer la V0.26

Exporter la bibliothèque actuelle en JSON. Conserver ce fichier en dehors du profil navigateur, puis fermer les anciens onglets et lanceurs. Extraire la nouvelle archive dans un dossier séparé. Garder le même navigateur, profil et adresse locale pour retrouver les données. Ne pas ouvrir une ancienne version pour réenregistrer les données après migration.

Le format portable reste **V10**. Les livres existants gardent leur total et leur historique. Seules les nouvelles fiches Open Library cessent de recevoir une médiane de recherche comme total personnel.

## PC — Java17+ requis

Dans la Suite : lancer `desktop/FranchiseGuide-PC.bat` sous Windows, ou `bash desktop/FranchiseGuide-PC.sh` sous Linux/macOS. Dans la distribution PC séparée, les lanceurs sont à la racine.

Le JAR est `dist/FranchiseGuide-PC.jar` dans le dossier PC. Il ouvre l’application sur `http://127.0.0.1:47631/`. Garder le lanceur ouvert. Pas d’EXE ni de Java embarqué. Le serveur et son JAR sont testés sous Linux ; la fenêtre Windows/macOS réelle n’est pas qualifiée.

## Web personnel — Node22+ requis

Depuis la racine extraite de la Suite ou du Web :

```sh
node server/start.cjs
```

Ouvrir `http://127.0.0.1:47632/`. Aucune installation npm n’est nécessaire pour utiliser ce serveur. L’origine 47632 est distincte du PC 47631 : employer l’export/import pour transférer les données entre les deux profils d’origine. Le serveur livré est personnel, en boucle locale ; pas un service public multiutilisateur préactivé.

## Livres sans clé

Ouvrir **Livres → + Ajouter / rechercher**, saisir un titre puis ajouter le résultat voulu. Les nouveaux livres commencent avec un total inconnu (0), pas la médiane des éditions.

Dans la fiche ajoutée, ouvrir **Éditions et nombre de pages · sans clé**, puis **Lire les éditions sans clé**. Cette consultation est explicite et utilise Internet. Les noms, langues, dates, formats et couvertures ne sont pas inventés. Les filtres ne portent que sur les pages reçues ; demander la suivante si nécessaire.

Pour modifier son suivi, choisir **Utiliser ce total de pages** et confirmer. Seul le total change. Si l’avancement est déjà supérieur ou si l’unité est un pourcentage/chapitre, l’application refuse : corriger le suivi volontairement dans la fiche, puis revenir. Appliquer un total égal à l’avancement ne termine pas une nouvelle lecture.

Le choix ne transforme pas l’œuvre en une fiche d’édition permanente et n’écrase pas le format personnel, le titre ou la couverture de la fiche. L’édition consultée et son ISBN ne sont pas transférés dans les sauvegardes ; le nombre de pages confirmé l’est.

## Autres sources et comptes

TVmaze, Apple/iTunes limité, FreeToGame et Open Library conservent leurs parcours publics sans clés. Les services riches TMDb/RAWG/Trakt utilisent les propres accès éditeur s’ils sont configurés sur le serveur, ou les options avancées existantes. Aucun credential privé n’est fourni dans ces fichiers. Steam et RetroAchievements conservent leurs prérequis d’accès existants.

## Android

Sources sous `app/`, version0.27.0 / versionCode27. Aucun APK/AAB et aucune compilation SDK/Compose réelle fournis. Voir `docs/BUILD.md` et le rapport QA. Le panneau natif source n’a pas toute la présentation Web (notamment les couvertures et le filtre par langue).

## Sauvegarde Drive des livrables

Les archives de programme et les guides sont classés dans **FranchiseGuide — Livraisons / V0.27 — Livres sans clé et correctifs** dans le Drive demandé. Cela n’active pas un cloud de bibliothèque dans FranchiseGuide. Continuer à exporter les données personnelles en JSON avant toute mise à jour.
