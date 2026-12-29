# GDAT V2 — Spécification des données

## Modèle logique SQLite
| Entité | Champs essentiels |
|---|---|
| projects | id, label, roots, profile, created_at |
| sources | id, adapter, fingerprint, scope, coverage, last_success |
| collection_runs | id, source_id, start, end, status, diagnostics |
| checkpoints | source_id, parser_version, cursor, fingerprint |
| sessions | id, provider, model, parent_id, start, end |
| events | id, session_id, timestamp, kind, source_id |
| attribution | event/session id, project_id, evidence, allocation |
| token_usage | event_id, model, input, output, cache_read, cache_write, reasoning, semantics |
| activity_intervals | session_id, start, end, method, confidence |
| commits | repository_id, sha, timestamp, parents, stats |
| file_inventory | project_id, path_key, category, bytes, hash, snapshot_id |
| assets | id, project_id, type, native_metrics, evidence |
| milestones/tasks | id, project_id, type, status, dates |
| test_runs/benchmarks | id, project_id, build, protocol, results |
| annotations | id, target, value, author_type, evidence, revision |
| pricing | provider, model, valid_from, valid_to, currency, rates, source |
| metric_registry | id, definition, unit, aggregation, applicability, method_version |
| metric_snapshots | metric_id, scope, period, value, status, provenance |

Clés étrangères, index temporels, contraintes d’unicité, migrations transactionnelles. Les identifiants sont stables et les dates UTC ISO 8601 ; périodes demi-ouvertes [début, fin). Stocker les tokens en entiers, les durées en secondes, les tailles en octets, les coûts en unités décimales exactes. Conversion uniquement à l’affichage.

## Contrat JSON (exemple fictif de structure, valeur inconnue)
```json
{
  "schema_version": "2.0",
  "metric_id": "ai.tokens.total",
  "project_id": "example",
  "value": null,
  "unit": "token",
  "period": {"start": null, "end": null},
  "status": "unavailable",
  "source_ids": [],
  "coverage": {"fraction": null, "reason": "source not available"},
  "collected_at": null,
  "method_version": "1.0",
  "freshness": "unknown",
  "dimensions": {}
}
```
Statuts : measured, reconstructed, estimated, unavailable, not_applicable. La fraîcheur est indépendante du statut. Zéro uniquement si observé sur un périmètre couvert. Une valeur partielle porte sa couverture et ne se présente pas comme un total exhaustif. Dénominateur nul = ratio null. Registre avec formule, source, type stock/flux/ratio, agrégation autorisée et limites pour chaque indicateur.

## Calculs sensibles
- Tokens : normaliser les deltas par compteur et session ; gérer resets et champs inclus ; préserver catégories inconnues. Ne pas déduire le coût API d’un total sans ventilation compatible.
- Temps : durée ouverte distincte des intervalles d’activité observés ou estimés. Seuil d’inactivité configurable et versionné ; aucun temps humain déduit de l’attente agent. Union des intervalles pour le temps non chevauché, somme pour le temps cumulé.
- Attribution : une session globale unique ; répartition par événement si possible. Allocations exclusives dont la somme ne dépasse pas 1 ; reliquat non attribué. Ne pas sommer les totaux de projets si leur périmètre se chevauche.
- Coûts : tarifs datés et sourcés, devise explicite ; conversions datées facultatives. Abonnements et coût API théorique séparés. Aucun tarif inventé.
- Ratios : recalculer à partir des numérateurs et dénominateurs agrégés ; jamais moyenne naïve des pourcentages. Comparaison des modèles stratifiée par tâche et difficulté si connue.
- Historique : distinguer reconstruction Git et snapshots réellement observés ; ne pas rétroprojeter l’état actuel des assets.

## Exports
Manifeste versionné, summary.json, timeline.json, metrics.json, sessions.json (métadonnées filtrées), coverage.json ; pagination ou partitions pour volumes importants ; CSV avec protection contre injection de formules. JSONL facultatif pour événements normalisés, pas de journaux bruts. Annotations séparées, révisables, jamais écrasées par collecte. Validation de schéma avant publication atomique. Aucune donnée privée dans les exemples ou fixtures.
