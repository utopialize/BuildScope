# BuildScope — Dashboard Design System

**Version:** 1.0 · Proposed normative visual specification · Builder Kit V2

## 1. Purpose and references

BuildScope should feel like a premium development intelligence workspace, not a generic admin template. The interface makes the history of building software tangible, explorable and enjoyable without rewarding unnecessary work or AI consumption.

Canonical visual reference: [`buildscope-dashboard-concept.jpeg`](../../docs/media/buildscope-dashboard-concept.jpeg), embedded in the repository README. See also [the functional dashboard specification](ANALYTICS-DASHBOARD.md), the analytics referential, architecture and data specification. The concept is illustrative, not a screenshot of a working product. Inspect the actual image before implementation; record its revision and any discrepancies with this specification. The visual reference governs composition and mood; functional and data contracts govern behavior and truthfulness. Never copy illustrative values into real mode.

This specification applies to the reference implementation and Starter Kit. Builder Kit users may customize the theme. It does not impose a frontend framework, game engine or project structure. Preserve existing working collectors and dashboard functionality when adopting it.

## 2. Visual direction

- Dark graphite workspace, restrained lavender identity, teal secondary series, amber for meaningful cautions. Quiet, editorial, technical and precise. References in spirit: Linear, Vercel, Raycast and GitHub Insights, without copying their branding.
- Dense but breathable desktop composition: aligned cards, consistent baselines, clear typography, modest corner radii and subtle borders. Avoid excessive gradients, glassmorphism, neon, oversized headings, decorative illustrations, heavy shadows and generic template styling.
- BuildScope identity remains consistent across projects; project colors and optional logos are subordinate accents. Use the actual reference logo if available as a usable asset; otherwise use a simple scope/waveform mark, not a screenshot crop.
- Local fonts and assets only; no external CDN, telemetry, runtime AI or internet requirement.

## 3. Design tokens

The following are proposed implementation defaults from the original concept brief, not pixel measurements from the generated image. Adjust after inspecting the canonical reference and testing contrast. Centralize in CSS custom properties or equivalent theme tokens; do not scatter literal colors.

| Token | Default | Role |
|---|---|---|
| `--bg` | `#101217` | Application canvas |
| `--surface` | `#181B23` | Cards and navigation |
| `--surface-raised` | `#20242E` | Menus and hover surfaces |
| `--border` | `#292E39` | Subtle separators |
| `--text` | `#F0F1F5` | Primary text |
| `--muted` | `#A4AAB9` | Secondary text |
| `--accent` | `#A99AF4` | Selection, primary chart series |
| `--secondary` | `#65C5B2` | Secondary series, healthy state |
| `--warning` | `#E5B86D` | Caution, estimated data |
| `--error` | `#F08A91` | Failure |

Use a 4 px spacing base (4, 8, 12, 16, 24, 32). Cards: 10–12 px radius, 16–20 px padding, 1 px border. Controls: 34–40 px high on desktop, larger touch targets on mobile. Body 13–14 px, labels 12 px, page titles 24–28 px, KPI values 28–34 px. Use a local system sans-serif stack and tabular numerals; monospace for identifiers and paths where appropriate. Ensure contrast meets WCAG AA, including text on accent surfaces. Provide visible keyboard focus independent of color.

## 4. Application shell

Desktop reference viewport: 1440 × 900 CSS pixels; also test 1920 × 1080. Use a persistent left sidebar approximately 220–248 px wide, main content with 24–32 px gutters, and a 12-column fluid grid with 16 px gaps. Avoid a fixed screenshot-sized canvas.

Sidebar: identity, project/portfolio selector, grouped navigation, bottom local-first status and last successful refresh. Active item has restrained accent treatment and clear text. Group domain-specific pages only when applicable. Collapse navigation at intermediate widths; use a keyboard-accessible drawer on small screens.

Header: page title and contextual subtitle, selected project or portfolio, period control, relevant filters, refresh action/status. Preserve scope when navigating. Show active filters and a clear reset action. Refresh must execute only a supported local operation; otherwise show the documented CLI command and reload action. Never simulate a successful refresh.

## 5. Overview composition

Use the canonical image as the composition reference. The following wireframe describes responsive intent, not exact image coordinates.

```text
┌──────────────┬──────────────────────────────────────────────────────────┐
│ BuildScope   │ Development Overview      Period · Filters · Refresh    │
│ All projects │ [Active time] [Tokens] [Commits] [Files] [AI sessions]    │
│              │ [ Development activity / time series ] [Model mix]      │
│ Overview     │ [ Project portfolio / comparison ]    [Activity heatmap]│
│ Timeline     │ [ Production breakdown ]              [Recent milestones]│
│ AI ...       │ [ Data integrity / coverage / freshness ]              │
│ Local status │                                                          │
└──────────────┴──────────────────────────────────────────────────────────┘
```

KPI row: five compact cards when space permits, otherwise wrap. Each has a label, formatted value and unit, optional comparable delta or sparkline, and a provenance/detail affordance. Use the metric registry definitions. Active time is not session span; files created are not current file count. Never substitute one for the other. Hide deltas if the comparison is invalid. Project-specific overview replaces portfolio comparison with relevant production breakdowns or project milestones. Avoid empty decorative cards.

Development activity: selectable metric and period, clear time buckets, hover/focus details, optional previous-period comparison. Model mix: explicitly state whether distribution is by tokens, sessions or cost. Portfolio: sortable project rows, aligned units, coverage caveats. Heatmap: actual calendar activity with legend and date details. Production breakdown: measured categories only. Milestones: dated evidence, not generated achievements. Integrity: source status, coverage and freshness, linked to details.

## 6. Page design contracts

All pages share the shell, filters, cards, chart conventions and data states. Each starts with a concise summary, followed by analytical views and a drill-down table where useful.

| Page | Primary visual experience |
|---|---|
| Portfolio | Project comparison, activity trends, coverage-aware sortable table |
| Overview | KPI strip, activity, model mix, heatmap, milestones, integrity |
| Timeline | Zoomable chronological activity, event-type filters, event details |
| AI Intelligence | Token flow/cumulative toggle, model mix, cache, sessions, cost basis |
| Engineering | Commit trends, churn, file inventory, language distribution, builds |
| World & Gameplay | Scene/system/content inventories and measured progression; conditional |
| Art & Assets | Asset types, sizes, variants, animations, production history; conditional |
| Sound & Music | Audio inventory, durations, categories, revisions; conditional |
| Research Lab | Experiment timeline, hypotheses, outcomes and evidence |
| Quality Lab | Test/build trends, failures, benchmark comparisons |
| Agent Performance | Contextualized session outcomes and corrections; no arbitrary ranking |
| Data Explorer | Searchable, paginated tables, column controls, filtered CSV/JSON |
| Data Integrity | Source coverage, freshness, methods, errors, attribution and diagnostics |

Do not create fake charts merely to fill a page. Hide non-applicable domains; explain applicable but unavailable data. Support both single-project and multi-project contexts.

## 7. Components and interaction

Implement reusable primitives: application shell, sidebar item, project selector, filter bar, KPI card, chart card, legend, tooltip, status indicator, empty/error state, sortable table, pagination, detail drawer, confirmation dialog where needed. Document their variants and states. Use a consistent local icon family; icons accompany labels rather than replacing critical meaning.

- Clicking a KPI opens the matching series/events and provenance, retaining filters. Chart selection may filter the associated table; show and clear that selection explicitly.
- Period presets: 7/30/90 days, all time, custom range. Define timezone and date boundaries consistently. Persist user preferences locally without storing secrets.
- Chart controls and legends must be operable by keyboard. Provide accessible text summaries and data tables. Tooltips show exact value, unit, period, scope and relevant status.
- Use restrained 120–200 ms transitions for UI changes; honor reduced-motion preferences. No perpetual animation or fake live counters.
- Responsive behavior: desktop multi-column, tablet two-column where space permits, mobile single-column; charts resize, tables scroll within their container. No page-wide horizontal overflow at 390 px.

## 8. Data visualization and integrity

Use locally bundled ECharts or a justified alternative. Use line/area for temporal trends, bars for comparisons, stacked bars for compatible components, donut for a small meaningful distribution, heatmap for calendar density, and treemap only for meaningful hierarchies. Label axes and units; use zero baselines for magnitude bars. Do not smooth missing data into apparent observations. Distinguish cumulative and interval measures. Do not stack overlapping token categories unless normalized and mutually exclusive. Comparisons require compatible periods, units and coverage.

| Data state | Presentation |
|---|---|
| Measured | Normal value; source available in detail |
| Reconstructed | Explicit method label in detail and indicator where material |
| Estimated | Approximation marker and amber/outlined treatment; method and assumptions |
| Unavailable | Em dash / Not available, reason and possible remedy |
| Not applicable | Hide domain or label N/A when comparison requires it |
| True zero | Numeric 0 only when source coverage supports it |
| Stale / partial | Independent freshness or coverage warning, retain last valid value |

Show loading, empty, partial, error and stale states without replacing valid data with zeros. Never expose raw prompts, personal paths, secrets or private transcript content. Escape source strings. Keep demo fixtures isolated and conspicuously labeled on every demo page and export. Costs must distinguish estimated API-equivalent pricing from actual billed costs.

## 9. Implementation sequence for agents

1. Read all Builder Kit specifications and inspect the canonical JPEG. Inventory existing dashboard components and data contracts; capture baseline screenshots if available.
2. Record visual discrepancies, proposed adaptations and reusable components. Do not rebuild working analytics collectors to change appearance.
3. Establish tokens and shell, then implement Overview against real data contracts and isolated demo fixtures.
4. Extend shared components to remaining applicable views; wire filters, drill-down, refresh and export to real behavior.
5. Validate responsive layouts, accessibility, offline operation, privacy and data-state behavior. Capture final screenshots and compare side-by-side with the concept.
6. Document launch commands, design decisions, deviations, tests and remaining gaps. No publication or changes to another repository without authorization.

## 10. Acceptance criteria

The visual concept is a qualitative target, not a pixel-perfect contract. Generated text, illustrative numbers and impossible chart geometry are not requirements. A screenshot alone is insufficient proof of functionality.

| Gate | Required evidence |
|---|---|
| Visual fidelity | Overview screenshot at 1440×900 and 1920×1080; comparison with reference covering palette, hierarchy, density, shell and chart composition |
| Responsive | Screenshots at 768 and 390 px; no clipped controls or page overflow |
| Functional | Tested project switch, date filters, reset, drill-down, refresh and export |
| Data truth | Real values cross-checked against source; unknown, estimated, zero and stale states exercised |
| Accessibility | Keyboard navigation, focus, contrast checks, reduced motion and chart alternatives |
| Reliability | Offline launch, missing export/source, malformed input, large dataset and restart tests |
| Privacy | No raw transcripts, secrets or private paths in UI, screenshots or distributable fixtures |
| Reuse | Same components work with at least two different project profiles without hardcoded project names |

Record each gate as PASS, PARTIAL, FAIL or NOT TESTED with evidence. Visual review must include human acceptance; do not invent a fidelity percentage. Critical failures in truthfulness, privacy, navigation or launch block release. Document other deviations and obtain approval before declaring the visual design accepted.

## 11. Deliverables

- Theme tokens and reusable component implementation.
- Working dashboard, local launch and refresh instructions.
- Isolated synthetic demo dataset and real-data mode.
- Screenshots of Overview and applicable pages, desktop and mobile, with sensitive data removed from any public artifact.
- `DASHBOARD-DESIGN-RECEIPT.md`: reference revision, before/after comparison, test matrix, deviations and verdict (GO / GO WITH RESERVATIONS / NO GO).

The Starter Kit must ship the working dashboard, not require an AI agent to recreate it. The public website may use sanitized demo screenshots but is a separate deliverable.
