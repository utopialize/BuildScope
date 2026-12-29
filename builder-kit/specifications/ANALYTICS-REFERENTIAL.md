# Game Development Analytics — Référentiel statistique

Version 2.0 — Universel, indépendant du projet et de la stack

## Objectif
Mesurer la production réelle, les ressources consommées, la qualité, l'autonomie et l'évolution d'un jeu développé avec des agents IA. Les indicateurs ci-dessous constituent un catalogue cible, non une affirmation de disponibilité des données.

## 1. Temporalité
- Date de création, âge calendaire, jours actifs.
- Temps cumulé des agents, durée active sans chevauchement, temps humain.
- Temps quotidien (moyenne, médiane, maximum), durée moyenne et maximale des sessions.
- Temps par sprint et fonctionnalité, attente, blocages, parallélisme, répartition horaire et hebdomadaire.

## 2. Ressources IA
- Tokens totaux, input, output, reasoning, cache read, cache write ; taux de cache.
- Ventilation par modèle, fournisseur, sprint, fonctionnalité, session ; moyenne, médiane, maximum ; tokens par heure.
- Requêtes, compactages, taille moyenne du contexte, limites de quota, consommation des travaux abandonnés.

## 3. Finances
- Dépenses réelles attribuables, coût API théorique, coûts par modèle, sprint, fonctionnalité et heure IA.
- Coût des expérimentations, échecs, corrections, assets, images et musique.
- Équivalent jours-homme et coût traditionnel selon plusieurs TJM : scénarios estimatifs uniquement, jamais déduits mécaniquement des heures IA.

## 4. Git
- Commits totaux, par jour, sprint et agent si attribuable.
- Branches totales, fusionnées, abandonnées ; PR, tags, releases.
- Lignes ajoutées, supprimées, modifiées ; churn, reverts, taille du dépôt et contributeurs identifiables.

## 5. Fichiers
- Fichiers actuels, créations cumulées, suppressions, modifications, renommages.
- Ventilation par extension et catégorie : code, assets, documentation, tests.
- Taille projet, sources, assets, builds ; croissance historique ; doublons et ressources potentiellement inutilisées.

## 6. Code
- LOC hors commentaires et lignes vides, par langage ; scripts, classes, fonctions, shaders.
- Complexité cyclomatique, taille moyenne et maximale des scripts, duplication, TODO/FIXME.
- Production vs expérimental, tests vs production, code généré puis supprimé.

## 7. Moteur et runtime
- Scènes, niveaux, ressources, entités, composants, scènes jouables, expérimentales et réutilisables.
- Services globaux, événements, actions input, matériaux, particules, systèmes de gameplay, transitions, interactions. Les équivalents spécifiques au moteur sont définis par les adaptateurs.
- Builds et durée des exports.

## 8. Production 2D et 3D
- Fichiers sources artistiques, modèles distincts, variantes, meshes, vertices, triangles, matériaux, textures.
- Armatures, os, animations et durée cumulée ; scripts de production, exports et formats d’échange.
- Temps de génération, correction manuelle, itérations par asset, réutilisation.

- Pour la 2D : sprites, atlas, tilesets, frames, couches, dimensions, animations et variantes.

## 9. Direction artistique
- Concept arts, planches, images générées et retenues, taux de sélection.
- Captures de développement et comparatives, palettes, variantes d'éclairage, VFX.
- Vidéos et durée cumulée.

## 10. Audio
- Compositions générées, retenues, intégrées, abandonnées ; durée de la BO.
- SFX, ambiances, variations, prompts musicaux, systèmes audio, taille des ressources.

## 11. Documentation
- Documents Markdown, mots, bibles, spécifications, rapports de sprint et réception.
- Décisions, audits, articles devlog, prompts, taille moyenne des prompts, ratio documentation/code.

## 12. Gestion de projet
- Sprints lancés, terminés, sous-sprints, correctifs.
- Tâches identifiées, terminées, abandonnées ; fonctionnalités livrées et retirées.
- Taux de réalisation, pivots, jalons, écarts prévision/réalisation.

## 13. R&D
- Laboratoires, hypothèses, variantes, expériences concluantes, non concluantes et intégrées.
- Prototypes abandonnés, temps et tokens R&D, délai de transfert en production, enseignements documentés.
- Une expérience non intégrée n'est pas nécessairement un échec.

## 14. Qualité
- Tests automatisés, exécutions, taux de réussite, recettes manuelles.
- Bugs identifiés, corrigés, ouverts, régressions, délai moyen de correction.
- Crashs, erreurs et warnings du moteur, validation au premier passage, corrections moyennes par sprint.

## 15. Performances
- FPS moyens, minimums, 1 % low, frametime, chargement, démarrage.
- RAM, VRAM, CPU, GPU, draw calls, triangles affichés, taille des scènes, évolution par version.
- Comparer uniquement des mesures réalisées sur configuration, paramètres et parcours comparables.

## 16. Contenu jouable
- Durée totale et par scène, environnements, surface explorable, distance parcourable.
- Personnages, créatures, mécaniques, interactions uniques, événements narratifs, séquences scénarisées, secrets, puzzles, moments musicaux.

## 17. Autonomie agentique
- Sessions, agents, sous-agents, tâches déléguées, tâches autonomes.
- Interventions humaines, clarifications, validations, autocorrections, initiatives pertinentes, erreurs d'interprétation.
- Interruptions, reprises, appels outils, commandes CLI, échecs outils, durée sans intervention humaine.

## 18. Comparaison des modèles
- Temps, tokens, coût, commits, fonctionnalités livrées, réussite, validation initiale, corrections et interventions par modèle.
- Efficacité par domaine : programmation, 3D, DA, debugging, documentation, planification, audit.
- Contrôler difficulté, nature et périmètre des tâches ; ne pas assimiler corrélation et causalité.

## 19. KPI dérivés
| KPI | Calcul |
|---|---|
| Autonomie | Tâches terminées sans intervention intermédiaire / tâches terminées |
| Validation initiale | Livrables acceptés sans correction / livrables soumis |
| Coût fonctionnel | Coût IA attribuable / fonctionnalités validées |
| Efficacité token | Fonctionnalités validées / millions de tokens |
| Ratio de reprise | Temps de correction / temps total de production |
| Effet de levier temporel | Heures agents / heures humaines (pas une mesure de gain de productivité) |
| Parallélisation | Durée cumulée agents / union des intervalles actifs |
| Densité jouable | Minutes jouables / heures de développement, avec définition du dénominateur |

## 20. Historique
Snapshots quotidiens et par sprint : tokens, temps, coûts, code, assets, contenu jouable, dette, performances, autonomie, validation, productivité, interventions humaines.

## Sources et faisabilité
| Source | Données | Faisabilité conditionnelle |
|---|---|---|
| Git | Historique, commits, fichiers | Élevée |
| Journaux des agents | Sessions, tokens, outils, modèles | Élevée si conservés et exposés |
| Système de fichiers | Tailles, extensions | Élevée |
| Analyse statique | LOC, fonctions, complexité | Élevée |
| Adaptateurs moteur / outils artistiques | Scènes, ressources, géométrie | Élevée selon outils disponibles |
| Rapports de sprint et tests | Objectifs, décisions, qualité | Variable selon structuration |
| Générations externes | Images, musique | Variable |
| Temps humain | Pilotage et validation | Partielle |
| Production traditionnelle équivalente | Temps et coûts | Estimative |

## Méthodologie obligatoire
- Qualifier chaque valeur : mesurée, reconstruite, estimée, indisponible, non applicable. Ajouter source, méthode, unité, période, couverture et date de collecte.
- Valeur inconnue = null, jamais zéro. Distinguer stock actuel et flux historique.
- Dédupliquer sessions, événements, commits et compteurs cumulatifs ; ne pas additionner reasoning ou cache lorsqu'ils sont déjà inclus dans un total.
- Distinguer durée de session ouverte, durée d'activité observée, temps humain et temps d'exécution des outils. Documenter les approximations.
- Exclure caches, dépendances, imports générés et builds des métriques sources ; les mesurer séparément. Distinguer assets uniques et instances.
- Coûts API théoriques : tarifs datés par modèle et catégorie de token ; aucun tarif inventé. Abonnements réels séparés.
- Ne pas attribuer automatiquement un commit à un agent à partir du seul auteur Git.
- Documenter les données manquantes, les changements de méthode et les limites de comparaison.
- Ne jamais publier les journaux bruts, secrets, prompts privés ou chemins personnels.

## Architecture cible
Collecteurs indépendants activés selon les capacités détectées ; données normalisées SQLite ; exports JSON/CSV ; snapshots ; rapports quotidiens, par sprint et globaux ; dashboard HTML ; documentation méthodologique.

Phases : P01 reconstruction historique ; P02 moteur de collecte ; P03 dashboard interactif. Les collecteurs sont indépendants des projets. Voir les cinq spécifications complémentaires.

## 21. Portefeuille multi-projets
- Projets actifs, archivés, dates de dernière activité, temps et tokens attribués, non attribués et partagés.
- Comparaisons par phase, genre, technologie et type de tâche uniquement si les définitions et couvertures sont compatibles.
- Totaux globaux dédupliqués ; ne jamais additionner des ratios ni compter deux fois une session partagée.

## 22. Santé de la collecte
- Sources détectées, accessibles, prises en charge ; période couverte, événements rejetés, erreurs, fraîcheur, durée de collecte, taux d’attribution et métriques disponibles.
- Chaque indicateur du catalogue doit avoir une entrée dans le registre de métriques, même si non disponible. La couverture n’est pas un score de qualité du jeu.
