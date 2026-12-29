# GDAT V2 — Dashboard premium

## Intention
Créer une expérience de journal de studio et d’exploration analytique, pas une interface administrative générique. Interface responsive, locale, en français par défaut, textes internationalisables. Thème neutre premium configurable par projet (palette, logo, typographie locale, couverture facultative). Ne pas générer d’assets ni imposer une identité artistique. Graphiques ECharts ou alternative locale justifiée, sans CDN. Aucun chiffre fictif dans le mode réel.

## Navigation
| Vue | Contenu |
|---|---|
| Portfolio | projets, activité, coûts, temps, comparaison compatible |
| Overview | KPI, évolution, faits marquants, couverture |
| Timeline | jalons, sessions, commits, versions, heatmap |
| AI Intelligence | tokens, cache, modèles, sessions, coûts, attribution |
| Engineering | Git, code, fichiers, dette, builds |
| World & Gameplay | scènes, systèmes, contenu jouable |
| Art & Assets | 2D/3D, textures, animations, variantes |
| Sound & Music | pistes, SFX, durées, sélection |
| Research Lab | hypothèses, expériences, intégration |
| Quality Lab | tests, bugs, benchmarks, stabilité |
| Agent Performance | autonomie, corrections, comparaison contextualisée |
| Data Explorer | recherche, tableaux, filtres, exports |
| Data Integrity | sources, méthodes, couverture, fraîcheur, erreurs |

## Interactions
Sélecteur projet/portefeuille ; filtres période, version, sprint ou équivalent, modèle, fournisseur, catégorie. Filtres cohérents entre graphiques et tableaux, réinitialisation visible. Drill-down depuis KPI vers série, événements et provenance. Graphiques flux/cumul, distributions, heatmaps, comparatifs, timeline et treemap si pertinent. Ne pas afficher un graphique incompatible avec la nature des données. Comparaisons avec unités et périodes alignées ; avertir si couverture différente. Export filtré CSV/JSON. Actualisation locale via script ou endpoint strictement limité et protégé si explicitement implémenté ; sinon afficher la commande et recharger les exports.

## Design et ludification
Hiérarchie éditoriale, espaces généreux, contraste, chiffres tabulaires, micro-interactions sobres, états de chargement, navigation clavier. Jalons réels, records contextualisés, rétrospectives mensuelles et cartes de progression ; aucun score arbitraire, aucun encouragement à consommer davantage de tokens. Afficher les limites des records (période observée). Pages non applicables masquées ; pages applicables sans données expliquées. Inconnu ≠ zéro. Données estimées visuellement distinguées sans surcharger l’interface.

## Réception UX
Tester mobile et desktop, clavier, focus, contraste WCAG AA visé, réduction des animations, graphiques accessibles via tableaux, erreurs réseau local et exports manquants. Vérifier filtres et drill-down sur données réelles et fixtures isolées. Échapper les chaînes issues des sources, ne pas afficher de HTML non fiable. Aucun secret, chemin personnel ou prompt brut. Prévoir volumes importants (pagination, agrégation, chargement différé). Fournir captures si navigateur disponible et signaler tests non exécutés.

## Visual Design System

The official BuildScope visual direction, design tokens,
component specifications and visual acceptance criteria
are defined in:

[Dashboard Design System](ANALYTICS-DASHBOARD-DESIGN-SYSTEM.md).