# GDAT V2 — Adaptateurs

## Interface commune
Chaque adaptateur expose identifiant, version, capacités, `detect(context)`, `collect(context, checkpoint, mode)` et diagnostics. Détection non destructive avec preuves et confiance ; plusieurs adaptateurs peuvent coexister. Résultat : faits normalisés, provenance, couverture, nouveau checkpoint et erreurs. Aucun accès hors racines autorisées. Les formats inconnus échouent proprement. Fixtures anonymisées pour chaque version de format prise en charge.

## Catalogue de détection et collecte
| Famille | Signaux possibles | Mesures |
|---|---|---|
| Git | métadonnées Git, worktrees | commits SHA uniques, refs, diffs, tags, churn |
| Autres VCS | métadonnées et CLI détectées | historique équivalent si disponible |
| Fichiers | inventaire, extensions, signatures | stock, tailles, doublons, catégories |
| Langages | extensions, manifestes, parseurs | LOC, fonctions, complexité selon support |
| Agents | journaux locaux autorisés, métadonnées | sessions, événements, tokens, outils, modèles |
| Godot | project.godot | scènes, nœuds, ressources, signaux, autoloads |
| Unity | Assets, ProjectSettings, Packages | scènes, prefabs, composants, ressources, builds |
| Unreal | .uproject, Content, Source | maps, assets, modules, blueprints si inspectables |
| Web | manifestes npm et imports | frameworks, scènes/entités si structurées, bundles |
| Autres moteurs | manifestes ou profil explicite | métriques natives documentées |
| 3D | formats sources et échange, outils installés | meshes, triangles, rigs, animations, matériaux |
| 2D | sprites, atlas, tilesets, formats sources | dimensions, frames, couches, animations |
| Audio | métadonnées médias et manifestes | durée, formats, pistes, taille |
| QA | JUnit, JSON, rapports structurés | tests, résultats, erreurs, benchmarks |
| Projet | issues exportées, manifests, docs | tâches, jalons, décisions, R&D |
| Externe | exports autorisés et annotations | générations, coûts, sélections |

## Règles spécifiques
Git : distinguer historique accessible, branche de référence et union des refs ; ne pas compter les merges comme nouvelles lignes sans méthode explicite. Détecter shallow clones et historique réécrit. Branches supprimées et PR non observables restent inconnues. Inventaire : séparer sources, dépendances, caches, builds, fichiers suivis et non suivis ; ne pas suivre les symlinks hors périmètre. Ne pas assimiler création Git à génération IA.

Agents : découvrir les formats réels de Codex, Claude Code, Gemini CLI et autres outils présents, sans présumer de chemins ni de champs. Mapper compteurs cumulatifs/différentiels et sémantique du cache par fournisseur ; ne pas sommer sous-totaux inclus. Identifiants parent/enfant et événements uniques ; détecter reprises, doublons et copies. Attribution par racine, alias, métadonnées explicites ou annotation ; jamais par simple nom de dossier. Les sessions ambiguës restent non attribuées ; les événements multi-projets ne sont répartis que sur preuve ou règle documentée. Ne conserver que les métadonnées nécessaires, pas le texte des conversations.

Moteurs et art : distinguer assets uniques, instances, LOD et géométrie évaluée ; ne pas assimiler nombre de scènes à contenu jouable. Inspection statique en priorité ; outils natifs facultatifs et autorisés pour mesures profondes. Ne jamais ouvrir un projet non fiable en mode exécution. Les équivalences entre moteurs sont explicites, sinon métriques natives séparées.

QA : conserver configuration matérielle, version, build, paramètres, scénario et protocole. Les comparaisons incompatibles sont signalées. Documentation : règles déterministes sur formats structurés ; analyse sémantique initiale enregistrée comme annotation, non répétée automatiquement.

## Extension
Un nouvel adaptateur ne modifie pas le cœur : enregistrement de capacités, schéma, métriques, tests et documentation. Aucun adaptateur obligatoire sauf socle de stockage ; absence d’outil = non applicable ou indisponible selon le contexte. Rapport de couverture pour chaque adaptateur et chaque métrique.
