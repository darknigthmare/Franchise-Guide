# Bible centrale — FranchiseGuide

Audit documentaire du 18 décembre 2026 — référence main, version déclarée 0.38.0. Ce document est une nouvelle bible centrale : aucune bible unique n'a été identifiée dans l'arborescence. Il complète sans remplacer FEATURE_MATRIX, backlog.json et le classeur existant.

## Statuts et périmètre

Présent = code ou documentation identifiés, pas preuve de fonctionnement réel. Partiel = capacité limitée ou parité incomplète. À développer = absence documentée ou extension proposée. À vérifier = inventaire ou recette non effectué. La fidélité 1:1 désigne la parité fonctionnelle et des parcours avec SeriesGuide, non la copie de marque ou d'assets. La version exacte de référence et les captures comparatives restent à relever. Les extensions multimédias sont des objectifs proposés, pas des fonctionnalités livrées.

## Architecture et preuves

Android Kotlin/Compose; Web canonique `web/`; copies générées `web-preview/` et `desktop/resources/web/`; PC Java 17; serveur local Node 22; PWA; schéma portable 11. Le serveur local n'est pas un backend multiutilisateur. Le registre courant annonce 87 actions ouvertes sur 103. QA historique du 08/11 : 32 groupes JVM, 11 tests émulateur, 22 contrôles navigateur et 8 contrôles de mise à jour; aucun nouveau test exécuté dans cet audit. Verdict commercial NO-GO.

## Inventaire fonctionnel et cible

### Bibliothèque
- Existant : Séries, films, jeux, livres, franchises, favoris, listes, notes, filtres.
- Sources repérées : web/library-core.js; app/.../model/LibraryRules.kt (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Vues grille/liste compacte, tri stable, filtres combinés, sélection multiple, archivage, recherche locale, doublons et édition en lot.
- Rattachement au registre : FG-026–030, FG-046, FG-063 (plages indicatives, conserver les IDs existants).
- Recette : Ajouter, modifier, archiver et restaurer sans perte; mêmes résultats sur chaque client.

### Séries et épisodes
- Existant : Saisons, épisodes, dates de visionnage, revisionnage, spoilers, détails et lots.
- Sources repérées : web/episodes-core.js; web/episode-detail-core.js; EpisodeManager.kt (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Comparer SeriesGuide écran par écran: prochain épisode, non vus, ignorés, spéciaux, saison entière, historique, dates futures, ordre alternatif, raccourcis et actions widget.
- Rattachement au registre : FG-012–013, FG-041–043 (plages indicatives, conserver les IDs existants).
- Recette : Série longue avec spéciaux, épisodes futurs et dates inconnues; aucune confusion entre vu et ignoré.

### Films
- Existant : Fiches, suivi, notes, collection et recherche.
- Sources repérées : web/catalog-core.js; TmdbClient.kt (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Collections, éditions/coupes, durée, dates de sortie par pays, historique multiple, watchlist, cinéma et disponibilité.
- Rattachement au registre : FG-037, FG-044–048 (plages indicatives, conserver les IDs existants).
- Recette : Deux remakes homonymes restent distincts; historique aller-retour.

### Découverte et personnes
- Existant : Recherche par catégorie, catalogues publics, casting, détails TV.
- Sources repérées : web/discovery-core.js; web/people.js; PublicTvDetailsClient.kt (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Recherche globale et avancée, pagination, recommandations explicables, filtres par genre, année, pays, langue, fournisseur, personnes et crédits.
- Rattachement au registre : FG-044–051 (plages indicatives, conserver les IDs existants).
- Recette : Annulation réseau et pagination sans doublons; provenance et attribution visibles.

### Trakt
- Existant : Code appareil, file d'opérations, check-ins, historique et reprise.
- Sources repérées : web/trakt.js; web/sync-policy.js; TraktSyncWorker.kt (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Parité de synchronisation SeriesGuide: collection, watchlist, historique, notes, listes, conflits, fréquence, reprise, révocation; social et avis selon accès.
- Rattachement au registre : FG-031–040 (plages indicatives, conserver les IDs existants).
- Recette : Deux comptes de test autorisés; 401/429, timeout après acceptation, déconnexion sans fuite.

### Gaming
- Existant : Steam et RetroAchievements via passerelles locales, trophées manuels.
- Sources repérées : server/steam-auth.cjs; server/retro-bridge.cjs; GamingModels.kt (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Steam/Retro natifs; PSN, PSNProfiles, Xbox, Epic, GOG sous réserve d'accès; succès secrets, DLC, rareté, dates, progression, platine, profils multiples, temps de jeu, éditions.
- Rattachement au registre : FG-016–018, FG-052–063 (plages indicatives, conserver les IDs existants).
- Recette : Comparer profils autorisés, jeux privés, succès sans date et DLC; jamais de faux sign-in.

### Livres
- Existant : Open Library, ISBN, éditions, progression.
- Sources repérées : web/book-editions-core.js; BookSelectionRules.kt (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Comics, mangas, BD, romans, magazines, audiobooks, volumes, chapitres, omnibus, éditions, langues, auteurs, illustrateurs, formats, lecture/relecture et collection.
- Rattachement au registre : FG-019, FG-064–065, FG-069 (plages indicatives, conserver les IDs existants).
- Recette : ISBN10/13 et œuvre/édition séparés; changement d'édition sans perte de progression.

### Franchises
- Existant : Regroupements personnalisés et scanner quatre catégories.
- Sources repérées : web/franchise-core.js; web/franchise-scan-core.js; FranchiseEngine.kt (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Arbre univers/sous-franchise, continuités canon/alternatives, spin-offs, crossovers, adaptations, remakes, ordre sortie/chronologique/personnalisé, liens typés et provenance.
- Rattachement au registre : FG-066–069 (plages indicatives, conserver les IDs existants).
- Recette : Une franchise multi-support avec titres différents et œuvres partagées; ordre inconnu explicite.

### Agenda et statistiques
- Existant : Aujourd'hui, agenda, activité, statistiques, export calendrier.
- Sources repérées : web/today-core.js; web/activity-core.js; web/insights-core.js; EpisodeNotifications.kt (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Calendrier multi-médias, rappels personnalisables, fuseaux, notifications groupées, objectifs, temps passé, séries de suivi, export ICS et widgets.
- Rattachement au registre : FG-011–013, FG-041, FG-081 (plages indicatives, conserver les IDs existants).
- Recette : Changement d'heure, voyage, import ICS réel et absence de notifications dupliquées.

### Sauvegardes et migration
- Existant : Import SeriesGuide, aperçu, JSON, sauvegardes protégées, IndexedDB; dossier Web/PC au premier plan.
- Sources repérées : web/import-core.js; web/directory-backup-core.js; SeriesGuideImporter.kt (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Import versions réelles, restauration croisée, destination Android, cloud opt-in, rétention, vérification, récupération après corruption.
- Rattachement au registre : FG-070–077 (plages indicatives, conserver les IDs existants).
- Recette : Round-trip complet de chaque version supportée; interruption sans perte.

### Cloud et comptes
- Existant : Pas de synchronisation générale multiappareil livrée.
- Sources repérées : docs/RELEASE_GATES.json (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Compte FranchiseGuide, sessions, isolation, sync incrémentale, conflits, tombstones, export/suppression, révocation et reprise hors ligne.
- Rattachement au registre : FG-078–080 (plages indicatives, conserver les IDs existants).
- Recette : Deux utilisateurs isolés, deux appareils concurrents, suppression propagée et récupération.

### Interface et accessibilité
- Existant : Compose, Web responsive, panneaux de réglages.
- Sources repérées : web/app.css; FranchiseGuideApp.kt (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Inventaire visuel SeriesGuide, navigation, thèmes, densité, miniatures, états vides/erreur, clavier, TalkBack, zoom, contraste, mouvement réduit; identité graphique propre.
- Rattachement au registre : FG-026–030, FG-043 (plages indicatives, conserver les IDs existants).
- Recette : Recette clavier et lecteur d'écran, portrait/paysage, mobile et desktop.

### Distribution et sécurité
- Existant : JAR, APK debug documenté, PWA, coffre Android, rapport assistance.
- Sources repérées : desktop/src; web/sw.js; CredentialCipher.kt; .github/workflows/build.yml (chemins Kotlin abrégés sous app/src/main/java/com/franchiseguide/app).
- Cible / manquants à vérifier : Installateurs signés, AAB, PWA installée, mises à jour/rollback, SBOM, audit licences/CVE, CSP, protection secrets, politique confidentialité, support.
- Rattachement au registre : FG-007–015, FG-021–025, FG-082–094 (plages indicatives, conserver les IDs existants).
- Recette : Matrice OS/appareils, tests négatifs, signatures et preuves de droits avant publication.

## Méthode de parité 1:1

Pour chaque écran de référence : version, plateforme, capture, état initial, action, résultat, données, permissions, erreurs, hors ligne, accessibilité, différences intentionnelles, test et preuve. Statut distinct par Android/Web/PC. Ne pas clôturer une ligne sur présence de code. Priorité P0 : intégrité, sécurité, comptes réels, droits et distribution; P1 : parité SeriesGuide et native; P2 : extensions multimédias et ergonomie. Toute intégration externe exige accès autorisé, attribution, quotas, révocation et tests réels.

## Sources internes et suivi

- [Matrice](FEATURE_MATRIX.md), [registre ouvert](OPEN_WORK_REGISTER.md), [backlog](backlog.json), [Excel](FranchiseGuide_Reste_a_faire.xlsx).
- [QA](QA_REPORT.md), [portes de sortie](RELEASE_GATES.json), [commercialisation](COMMERCIAL_READINESS.md).
- [Architecture et données](SECURITY_AND_DATA.md), [franchises](FRANCHISE_ENGINE.md), [gaming](GAMING_ACHIEVEMENTS.md), [Trakt](SYNC_CENTER.md).

## Limites de cet audit

Lecture de l'arborescence et des documents de synthèse, pas revue ligne par ligne ni exécution de l'application. Aucun compte réel, capture SeriesGuide, téléphone physique, audit juridique externe ou vérification du binaire. Les 87 actions existantes restent ouvertes selon le registre; aucun statut ni Excel modifié. Les nouvelles cibles doivent être dédupliquées et affectées à des IDs lors de la prochaine passe.
