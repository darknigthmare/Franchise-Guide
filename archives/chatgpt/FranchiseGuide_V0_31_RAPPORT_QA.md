# Rapport QA — FranchiseGuide V0.31.0

Base : **ZIP V0.30 fourni**, SHA-256 `17ea4a58f378c872d07b08428ff0e22e89454e8426d3192b81f6945872d5082f`.

## Verdict et portée

La campagne ciblée V0.31 termine avec **41 commandes réussies et aucun échec final**. Elle porte sur les réglages, la sélection d'accès après refus d'écriture et les régressions prioritaires. **Ce n'est pas la réexécution des 70 commandes de V0.30**, ni une certification de l'ensemble de l'application. Reproduction : `python3 tools/run_v031_checks.py` ; les commandes et journaux sont dans `tests/results/v031/current-qa.json`.

| Groupe | Réussites réelles | Portée |
|---|---:|---|
| Node/JavaScript | **1 427** dont **45 nouvelles** | Tous les fichiers de tests Node dont les dépendances sont présentes |
| Chromium | **284** dont **53 nouvelles** | Cinq suites, scripts/DOM/CSS réels, API/images/stockage contrôlés |
| Kotlin/JVM | **929 assertions + 1 scénario franchises** dont **32 nouvelles** | Règles exécutées sur JVM, pas Android SDK |
| Programme PC compilé | **109 HTTP + 9 démarrage** | Vrai JAR produit en bytecode Java17, testé sous Java21 de l'environnement |
| Passerelles Java | **333** | Serveurs locaux réels, réponses fournisseur et credentials fictifs |
| Structure | **195** | Existence, branchements et contenus ciblés ; pas des tests utilisateur |
| Bootstrap | **8** | Rejet de téléchargement corrompu, contrôles PowerShell en partie statiques |
| Code Kotlin non-UI | **Compilation de signatures réussie** | Stubs Android/Compose/JSON ; pas de parseur ni stockage Android réels |

Détail Chromium : base `64`, disponibilités V0.23 `71`, fiabilité recherche/Trakt V0.29 `49`, sauvegardes protégées V0.30 `47`, réglages V0.31 `53`. Les autres suites Chromium historiques ne sont pas ajoutées au bilan. La baisse du total face aux anciennes notes de livraison représente une campagne plus ciblée, pas une addition fictive d'anciens succès.

## Avant/après vérifié

`tests/reproduce_v030_settings.py` lit directement les modules du ZIP V0.30 sans les patcher. `tests/results/v031/before-v030.json` montre trois défauts :

1. Écriture principale refusée : ancienne bibliothèque et anciens accès en mémoire, nouveaux accès pourtant présents dans le magasin persistant.
2. Changement Trakt : déconnexion avant le refus de sauvegarde.
3. Région numérique et langue arbitraire sauvegardées avec fermeture du dialogue.

Le scénario V0.31 vérifie la conservation exacte de la bibliothèque et de l'ancienne autorisation, y compris lors d'un nouveau chargement des scripts alimenté avec le stockage de test. La préparation non sélectionnée peut persister, mais ne devient jamais active sans le sélecteur commis. Les tests ne prétendent pas qu'elle est effacée ou chiffrée.

## Nouveaux contrôles

Validation avant mutation, valeurs entières/ranges, normalisation locale/pays, zéro jour conservé, ClientID Trakt public sans secret permis, absence de valeurs secrètes dans le résumé et les erreurs, défauts publics préparés sans action automatique, refus des brouillons expirés ou devenus obsolètes. Les notes mises à jour hors réglages sont conservées.

Refus d'écriture principale, reprise, deux slots bornés, ancienne sélection au startup, absence de fallback vers un candidat, liaison de token et refus d'un ancien token après échec du nettoyage, changement TMDb sans déconnexion Trakt. Les exports portables ne contiennent pas les nouveaux sélecteurs ni les accès.

Événements de stockage simulés : effacement global, suppression du store sélectionné, candidat inactif sans gel inutile de l'ancien lecteur. Les vues périmées sont suspendues et la copie visible reste exportable. Fermeture et Échap testés, y compris l'effacement immédiat des champs secrets et la garde d'un événement de fermeture tardif après réouverture. Captures à **390, 768, 1360 pixels**, sans débordement sur ces scénarios.

## Ajustements de test, pas nouvelles promesses

Le test de disponibilités V0.23 comptait globalement `[role=alert]`, y compris l'erreur masquée du nouveau dialogue Réglages. Il cible désormais `main [role=alert]` ; le rejet des pays en double n'est pas affaibli. La fixture de compte Trakt commit ses identifiants avant de créer son faux jeton, conformément au nouveau lien d'application.

Une commande de bootstrap a d'abord utilisé le mauvais nom de fichier. Son échec figure dans `first-bootstrap-command-failure.log`; le bon `bootstrap_security.py` a été exécuté ensuite avec8 succès. Ce n'était pas un défaut applicatif. La compilation de signatures alloue explicitement2Gio de tas par défaut ; ce réglage ne transforme pas les stubs en SDK.

## Non exécuté / environnement

- Deux suites nécessitent `jsdom`/`fake-indexeddb`, absents ; elles sont exclues, pas notées réussies.
- Les deux programmes de codecs nécessitant un vrai `org.json` n'ont pas été exécutés (`FG_JSON_JAR` absent). Les tests de signatures ne remplacent pas l'exécution du parser.
- Les comparaisons JavaScript/Kotlin et autres scénarios navigateur des livraisons précédentes ne sont pas tous rejoués ; leurs journaux historiques ne servent pas au nouveau total.
- Aucun Android SDK/Compose, APK/AAB, émulateur/appareil, disque SharedPreferences, notification ou WorkManager réel validé.
- Aucun compte/API fournisseur réel testé. Les clés utilisées sont factices et les réseaux contrôlés.
- La navigation vers le serveur local a été tentée : HTTP200 puis **ERR_BLOCKED_BY_ADMINISTRATOR** dans Chromium. `agent-browser` n'est pas installé. Trace : `tests/results/v031/real-origin-attempt.json`. Aucun contournement.
- Les tests de « nouveau startup » réinjectent un magasin de test. Ils ne prouvent pas la persistance après crash, la concurrence de deux vraies fenêtres ou l'installation/offline PWA.
- Le JAR est compilé avec `--release 17` et ses classes contrôlées pour Java17. Son exécution ici utilise Java21 ; le lanceur graphique Windows/macOS n'est pas exécuté.

Les47 scénarios de sauvegarde protégée conservent leur limitation : interface réelle, primitives Node WebCrypto de production via pont de test, pas WebCrypto d'une PWA installée. Les calculs JVM/Node sont exécutés réellement, mais aucune nouvelle interop bidirectionnelle n'est ajoutée à cette campagne.

## Sécurité et produit

Le protocole garde au plus deux ensembles Web en clair et sélectionne l'actif via la bibliothèque. Ce n'est ni une transaction atomique entre plusieurs stockages, ni un chiffrement de la base ou des credentials. Un candidat peut rester après échec. Un script malveillant autorisé sur l'origine reste hors de cette protection. Sans Web Locks, utiliser une seule fenêtre d'édition. Un POST distant déjà parti peut être reçu malgré l'annulation locale. **Pas d'audit indépendant, de certification commerciale ou d'absence absolue de bugs.**

## Conditionnement

Le moteur Web canonique contient67 fichiers après ajout des deux modules. Les copies `web-preview` et ressources du PC sont identiques après reconstruction finale du JAR. Chaque distribution reçoit son MANIFEST.sha256. Les trois RAR5 (stockage, pas ZIP renommé) et le ZIP sont extraits avec un lecteur indépendant pour comparer chemins, octets et permissions exécutables. Le JSON externe VERIFICATION_ARCHIVES donne les résultats effectifs, tailles et hashes. Le JAR extrait est démarré avec `--probe` et le serveur Web extrait est exercé par des requêtes HTTP sans clés. Ces vérifications d'intégrité ne garantissent pas la parité fonctionnelle totale.
