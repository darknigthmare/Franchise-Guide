# Rapport QA — FranchiseGuide V0.27.0

Base réelle : ZIP V0.26 fourni, SHA-256 `4ba334d4cd30c8349f386a1ec8e96ac46cb8748d3afb7996ba1690397c07efed`. Exécution du7octobre2026. Le journal maître est `tests/results/v027/available-qa.json` avec la commande, la durée, le statut et le fichier de sortie de chaque étape.

## Bilan exécuté

| Famille | Résultat | Portée |
|---|---:|---|
| Campagne disponible | **61 commandes réussies,0échec** | Exclusions explicites ci-dessous ; pas la totalité d’un environnement complet |
| Node | **1 264 tests réussis**, dont45nouveaux | Logique et réseau sous réponses de test |
| Chromium | **1 140 assertions réussies**, dont38nouvelles | Vrais scripts/DOM/CSS, fournisseurs/images/stockage contrôlés |
| Kotlin JVM | **788 assertions et1scénario franchises**, dont40nouvelles | Exécution des règles pures, pas Android SDK |
| Parité JS/Kotlin | **10 comparaisons réussies** | Inclut champs d’édition normalisés et application du total |
| JAR PC | **102 contrôles HTTP et9démarrages réussis** | Vrai programme Java17 sur boucle locale, pas fenêtre Windows/macOS |
| Passerelles Java | **333 assertions réussies** | HTTP réel local, amont simulé |
| Structure | **159 contrôles réussis** | Fichiers, versions, branchements et limites ; pasE2E |
| Bootstrap | **8 contrôles réussis** | Refus de téléchargement corrompu ; partie PowerShell statique |
| Non-UI Kotlin | **Compile contre signatures** | Pas le parseur org.json réel, pas Compose ni SDK |

Les groupes Chromium sont détaillés dans `tests/results/v027/summary.json`. Les résultats hérités ne sont pas ajoutés sans réexécution. Les captures `fixture-book-editions-390/768/1360.png` sont des fixtures, pas des exemplaires récupérés en ligne.

Après harmonisation des libellés de version et de la documentation, le code non-UI a été recompilé, le JAR reconstruit, et les contrôles structure/HTTP/démarrage relancés. Cette passe supplémentaire termine aussi avec le code0 ; son journal distinct est `final-label-build-and-signature-checks.log`. Les assertions ne sont pas comptées deux fois.

## Scénarios nouveaux

- Ajout de livre sans clé, identifiant d’œuvre normalisé et total initial inconnu, sans imposer la médiane de recherche.
- Ouverture du panneau sans requête. Lecture explicite de30éditions, pages suivantes et recherche dans toutes les pages reçues.
- Couverture construite sur un ID positif, valeurs zéro/inconnues distinguées, ISBN10/13 au checksum, langue exacte et recherche sans accents.
- Page échouée conservant les précédentes ; reprise du même offset. Refus des IDs en double, autre œuvre, page incomplète, corps trop grand et pagination incohérente.
- Délai429 respecté même avec bouton manuel ; annulation rejetant une réponse tardive.
- Confirmation du total, annulation sans effet, unité autre que pages refusée, avancement trop élevé protégé.
- Application limitée au total : historique, dates, compteurs, score, texte et format conservés. Un total égal à l’avancement ne termine pas une lecture.
- Actualisation de l’œuvre préservant le total déjà choisi. Export/importV10 conservant ce total sans exporter la consultation temporaire.
- Quota de stockage injecté : état validé conservé et brouillon proposé ; aucun faux succès.
- Présentation contrôlée à390,768et1360pixels ; aucune erreur JavaScript non interceptée dans les38nouveaux scénarios.

## Défauts réellement rencontrés pendant cette passe

Le client précédent prenait une médiane d’édition pour un total personnel et assemblait mal un identifiant court d’œuvre. Ces comportements sont corrigés par les nouveaux tests et les parcours d’ajout.

La première compilation sur signatures a identifié `JSONArray.opt` absent des stubs du projet. La lecture d’un indice déjà borné utilise maintenant `get`; la compilation finale passe. Le premier contrôle structurel du plan faisait référence à `p.pages` au lieu du vrai nom `plan.pages` ; le contrôle a été corrigé, indépendamment des tests de mutation exécutés. Les anciennes fixtures de réponse d’œuvre ont reçu leur champ d’identité `key`, nécessaire au nouveau contrôle du fournisseur. Aucun test de données privées ou d’historique n’a été supprimé pour masquer une régression.

## Ce qui n’a pas été exécuté

- `tests/retro-orchestration-v014.test.cjs` : jsdom absent.
- `tests/web-dom-v014.test.cjs` : jsdom et fake-indexeddb absents.
- `GamingCodecRetroTest` et `MediaIdentityCodecTest` avec le vrai org.json : `FG_JSON_JAR` absent. Les compilations de signatures ne sont pas des exécutions du parser.
- Aucun build Android SDK/Compose,APK/AAB,appareil ou émulateur. Le panneau source natif n’a pas les couvertures et le sélecteur de langue du Web.
- Aucun vrai compte Trakt/Steam/Retro, aucune clé fournisseur privée ni appel Open Library réussi depuis l’application. La tentative publique a échoué : `curl:(6) Could not resolve host: openlibrary.org`.
- Le serveur local a réellement répondu HTTP200 avec laV0.27. La navigation Chromium a été tentée une fois et bloquée par `net::ERR_BLOCKED_BY_ADMINISTRATOR`. Trace `origin-and-provider-attempt.json`.
- L’outil agent-browser n’est pas installé ; Playwright/Chromium a servi aux suitesDOM. Aucun contournement de la politique d’origine, aucune installationPWA, persistance réelle, WebLocks multi-fenêtres ou reprise hors-ligne qualifiée.
- Pas d’API Google Drive ajoutée à l’application : le dépôt demandé concerne uniquement les livrables de code et guides. Les fichiers déposés sont relus séparément avec le connecteur Drive.

## Intégrité

Le conditionnement final compare la source Web, son miroir et les ressources du JAR. Les archivesRAR5 stockées etZIP sont relues intégralement avec libarchive, avec contrôle des chemins, des octets, des empreintes et des permissions exécutables. Chaque distribution possède son manifesteSHA256. Le JAR extrait repasse `--probe` et le serveur Web extrait reçoit une série de requêtes HTTP contrôlées. Les résultats exacts et les tailles sont dans `FranchiseGuide_V0_27_VERIFICATION_ARCHIVES.json`, séparé des archives afin d’éviter une empreinte autoréférente.

Les documents de résultats décrivent des contrôles, pas une certification commerciale, une parité complèteSeriesGuide ou une garantie d’absence de bugs.
