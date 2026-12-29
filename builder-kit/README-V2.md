# Game Development Analytics Toolkit — V2

Dossier de spécifications universelles, pas un logiciel déjà implémenté. Objectif : mesurer et explorer le développement de jeux, assisté par IA ou non, depuis un outil local indépendant multi-projets.

## Ordre de lecture
1. ANALYTICS-REFERENTIAL.md — catalogue des métriques.
2. ANALYTICS-ARCHITECTURE.md — socle et exploitation.
3. ANALYTICS-ADAPTERS.md — collecte et extensions.
4. ANALYTICS-DATA-SPECIFICATION.md — contrats et calculs.
5. ANALYTICS-DASHBOARD.md — expérience utilisateur.
6. ANALYTICS-AGENT-PROMPT.md — mission de réalisation.

## Prompt de lancement
Lis tous les documents de ce dossier et implémente la mission décrite dans ANALYTICS-AGENT-PROMPT.md. Construis le toolkit indépendant dans le dépôt courant. Utilise uniquement les projets explicitement autorisés pour la validation réelle ; si aucun n’est indiqué, commence avec des fixtures. Livre une première version fonctionnelle, testée et documentée, sans modifier les jeux ni publier quoi que ce soit.

## Principes
Indépendance projet/moteur/langage/agent/OS ; local-first ; zéro IA à l’actualisation ; provenance et confidentialité ; couverture explicite ; modularité ; comparaison responsable. Les exemples technologiques ne sont pas des obligations de support immédiat. Les choix Python/SQLite/JSON/HTML constituent le socle recommandé, modifiable uniquement avec justification et maintien des garanties.
