# Fonctions et limites — V0.31

| Fonction | Web/PC | Android source |
|---|---|---|
| Validation des réglages avant écriture | Règles et formulaire exercés | Règles JVM et raccordement source |
| Résumé sans clés, brouillon, expiration | Intégré | Pas de résumé complet natif ajouté |
| Préparation des préférences par défaut | Brouillon public, accès conservés | Non ajouté |
| Sélection cohérente des accès après refus principal | Deux slots + référence ; quota/startup contrôlés | Sélecteurs/rollback source ; disque réel non testé |
| Session liée à l'application Trakt | Échec nettoyage et ancienne liaison testés | Garde source |
| Changement TMDb/RAWG sans déconnexion Trakt | Testé | Règle source |
| Événement de modification/effacement ailleurs | Ancienne vue suspendue, export possible | Sans objet |
| Accès absents/corrompus | Récupération sans bibliothèque vide | Chemin source |
| Chiffrement des clés/base vivante | **Non** | **Non** |
| PortableV11 et conteneur protégéV1 | Conservés, refs internes exclues | Conservés |
| Android SDK/Compose, APK/AAB | Sans objet | **Non livrés/non validés** |

Les fonctions précédentes restent dans la Suite. Cette passe n'apporte ni nouvelle clé privée, ni connecteur gaming, ni cloud. Les catalogues publics restent limités à leur portée : films Apple non équivalents aux fiches TMDb, FreeToGame non exhaustif sur console/payant, TVmaze dédié aux séries. Les services riches et connexions demandent des accès autorisés.

Toujours ouverts : vrais comptes/API, installation PWA et persistance réelle, Web Locks multi-onglets, appareils Android, fenêtre graphique Windows/macOS, parité SeriesGuide exhaustive, backend public et audit indépendant. La campagne V0.31 est ciblée ; les suites Chromium historiques non exécutées et les dépendances manquantes ne sont pas comptées. Voir QA_REPORT.md.

LocalStorage reste synchrone et soumis au quota. Le candidat inactif peut rester en clair après refus. Les références de sélection ne constituent ni du chiffrement ni une transaction distribuée. Garder un seul éditeur sans Web Locks. Les dépôts Drive stockent les logiciels, pas automatiquement la bibliothèque personnelle.
