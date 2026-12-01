# Démarrage — FranchiseGuide V0.31.0

## Migration

Exporter V0.30 en JSON ou `.fgbackup` et conserver le fichier hors du navigateur. Fermer les anciens onglets/lanceurs et extraire V0.31 dans un nouveau dossier. Garder le même navigateur, profil et adresse locale pour retrouver la bibliothèque.

Le portable reste **V11**, le conteneur protégé **V1**. Les accès locaux ont de nouvelles références internes : **ne pas alterner V0.30 et V0.31 sur le même stockage**. Les exports portables ne contiennent ni ces références, ni les clés, ni les sessions. Les snapshots dans le même profil ne remplacent pas une copie indépendante.

## PC et Web

PC : Java17+ requis, non embarqué. Dans la Suite : `desktop/FranchiseGuide-PC.bat` (Windows) ou `bash desktop/FranchiseGuide-PC.sh` (Linux/macOS). Dans l'archive PC, les lanceurs sont à la racine. JAR compilé dans `desktop/dist` ou `dist`. Le navigateur utilise `http://127.0.0.1:47631/` ; garder le lanceur ouvert. Ce n'est pas un EXE autonome ; l'interface graphique Windows/macOS n'a pas été testée.

Web personnel : Node22+ requis. Depuis la racine de la Suite ou du Web séparé :
```sh
node server/start.cjs
```
Ouvrir `http://127.0.0.1:47632/`. Aucune installation npm requise pour utiliser ce serveur personnel ; les dépendances déclarées concernent la QA. Les deux ports sont deux origines avec des bibliothèques séparées. Transférer par export/import si nécessaire. Pas de double-clic file://. Ce serveur n'est pas un backend Internet public multiutilisateur.

## Sans clés utilisateur

Séries, Films, Jeux ou Livres → **+ Ajouter / rechercher**. Les sources publiques TVmaze, Apple/iTunes, FreeToGame et Open Library restent disponibles sous réserve du réseau et de leur portée. Une fiche manuelle reste possible. Les accès riches TMDb/RAWG et connexions optionnelles demandent toujours une configuration éditeur ou personnelle autorisée. Aucun accès privé préactivé n'est livré.

Un Client ID Trakt seul reste admis pour les lectures publiques historiques ; il ne constitue pas une autorisation OAuth. Les deux champs vides laissent la configuration éditeur s'appliquer lorsqu'elle existe.

## Réglages fiables

Le formulaire montre les différences non enregistrées sans répéter les valeurs des accès. Langue : `fr`, `fr-FR`, `en-US` ; pays : deux lettres comme `FR`. La casse est normalisée, la couverture réelle d'un fournisseur n'est pas garantie par ce contrôle syntaxique. Les nombres entiers admis sont : agenda0–36500jours (zéro=sans limite), Trakt1–168h, sauvegardes1–1440min, volume0–100.

**Préparer les préférences par défaut** ne change que le brouillon public, garde les accès initiaux et attend Enregistrer. Fermer un brouillon modifié demande confirmation. Le formulaire expire après dix minutes ; les réglages ou la session modifiés ailleurs rendent l'ancien brouillon non applicable. Une note ou un visionnage étranger à cette modification reste conservé.

Changer l'application/secret Trakt est refusé pendant la synchronisation et demande confirmation si le compte est connecté. L'enregistrement doit réussir avant l'invalidation de l'ancienne autorisation. Changer seulement TMDb/RAWG ne déconnecte pas Trakt.

## Refus de stockage et reprise

Un refus de l'écriture principale garde la sélection des anciens accès. Un candidat non sélectionné peut néanmoins rester dans le magasin séparé **en clair**. Ce protocole n'est ni du chiffrement ni une transaction multi-stockages atomique. Le format Web conserve deux ensembles au maximum ; la prochaine modification d'accès retire les anciens candidats inutiles.

Si les données sont modifiées/effacées dans une autre fenêtre, la vue périmée devient consultable en lecture seule et ses lectures sont invalidées. Exporter sa copie ou recharger les données enregistrées. Sans Web Locks, garder un seul onglet d'édition. Aucun mécanisme local ne rappelle un POST déjà reçu par un fournisseur.

Un magasin d'accès illisible ou un ensemble sélectionné absent ne sélectionne pas automatiquement un autre ensemble. Une copie brute de récupération peut contenir des données privées : ne pas la diffuser. Les exports portables nettoyés sont distincts. Un ancien jeton impossible à effacer reste bloqué par sa liaison d'application après un changement réussi, avec demande de reconnexion.

## Android et validation

Android est fourni en sources : validation, sélecteurs et liaison Trakt adaptés. Les règles JVM et le contrôle non graphique contre signatures ne sont pas un build SDK/Compose ; aucun APK/AAB, stockage SharedPreferences réel ou test téléphone n'est annoncé. Le résumé/reset complet Web n'est pas ajouté à l'UI native.

Le `.fgbackup` existant protège un fichier d'export, pas la base active ou les credentials. La phrase oubliée n'est pas récupérable ; l'export JSON reste disponible. Voir REGLAGES_ET_REPRISE.md et QA_REPORT.md (sous docs/ dans la Suite).

Le dossier Drive contient des logiciels et rapports, pas une sauvegarde automatique de la bibliothèque personnelle.
