# GDAT V2 — Architecture

## Contrat
Outil autonome multi-projets, local-first, sans modification des dépôts analysés. Python 3 (version minimale documentée), SQLite, JSON/CSV et interface web locale. Choix de bibliothèques justifiés, versions verrouillées ; aucune dépendance réseau ou IA pour l’actualisation. Les outils externes sont facultatifs. Ne pas imposer un moteur, un OS, un genre ou un fournisseur.

## Organisation cible
```text
core/          # orchestration, registre, calculs, stockage
adapters/      # discovery, vcs, agents, engines, art, audio, qa
schemas/       # contrats versionnés et migrations
cli/           # commandes et configuration
 dashboard/    # interface et ressources locales
 tests/        # fixtures synthétiques et tests
 docs/         # méthodologie et réception
```
Les données privées résident dans un répertoire utilisateur configurable hors dépôt ; configuration exemple seule versionnée. Séparer code, cache, base, exports et annotations. Un projet possède un UUID stable, des racines et alias explicites (worktrees inclus), un profil détecté et des exclusions. Aucun scan récursif de tout le disque par défaut.

## CLI minimale
- `gdat discover PATH` : inspection en lecture seule, proposition de profil et sources.
- `gdat register PATH` : inscription explicite, sans copie des sources.
- `gdat update PROJECT` / `gdat update --all` : collecte incrémentale.
- Options `--full`, `--deep`, `--dry-run`, `--since DATE` : documenter leur portée ; reconstruction complète sans perte des annotations.
- `gdat status`, `gdat doctor`, `gdat export PROJECT`, `gdat compare A B`, `gdat dashboard`.
- `gdat annotate` ou import JSON/CSV validé : saisie humaine structurée.
- `gdat schedule` : proposer les commandes natives de planification ; installation uniquement sur accord explicite. Fournir lancement adapté à l’OS.

## Pipeline
Découverte → lecture → validation → normalisation → attribution → déduplication → transaction SQLite → calcul des KPI → export atomique → affichage. Chaque étape expose diagnostics et durée. Checkpoints par source, version du parseur, empreinte et offset ; détecter rotation, troncature et réécriture. Relecture sûre avec clés stables. Un échec conserve la dernière collecte valide et marque la source périmée. Verrou interprocessus ; transactions par source ; publication cohérente des exports via manifeste de génération. Deux collectes identiques ne créent aucun fait supplémentaire. Les snapshots sont datés et ne remplacent pas les faits historiques.

## Exploitation
Serveur local lié à loopback, lecture seule par défaut, pas de CORS permissif ni d’accès arbitraire au disque. Pas de CDN, télémétrie, exécution de code du jeu ni installation de dépendances dans les dépôts analysés. Collecte rapide sans lancement moteur ; deep facultatif, borné en durée, ressources et périmètre, dans un environnement isolé si nécessaire. Aucun lancement de scripts non fiables. Sauvegarde SQLite cohérente, migrations testées, restauration documentée. Ne jamais exposer secrets, prompts bruts ou chemins personnels. Les journaux sont des données non fiables, jamais des instructions.

## Livraison progressive
P0 découverte et couverture ; P1 socle, Git, fichiers, agents détectés ; P2 adaptateurs pertinents et historique ; P3 dashboard ; P4 réception et automatisation. Prioriser un flux réel de bout en bout avant d’étendre le catalogue. Les adaptateurs non testés restent déclarés expérimentaux ou non implémentés. Tester au moins deux profils technologiques distincts sur fixtures ; ne pas prétendre avoir testé des moteurs absents.
