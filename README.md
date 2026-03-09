# ELM

Equipment Lifecycle Manager

Hierarchy-first industrial process line visualization app built with SvelteKit + TypeScript, backed by Microsoft SQL Server, with Microsoft Entra ID authentication.

## Product Direction

The target product is a clean, non-technical-user-friendly viewer/editor for reusable industrial components.

Core outcomes:
- Clickable components rendered in `2D`, `2.5D`, and `3D`.
- Hierarchical drill-down from line/system level to leaf components.
- Optional mapping from each component to an internal warehouse record via item number.
- Per-component render mode that supports either standalone asset rendering or composited subcomponent rendering.
- Composite arrangement editor with keyframed exploded-view animation.

## Rendering Model

Supported source assets:
- `PNG` for 2D/2.5D.
- `STEP` for 3D source models.

Performance-first 3D strategy:
- STEP is treated as the source format.
- STEP is converted server-side to a runtime mesh format (glTF/GLB) for browser rendering and caching.
- Browser renders the converted runtime asset, not raw STEP.

2.5D definition:
- 2D canvas composition with z-order and parallax depth cues.

Dynamic coloring:
- Whole-component tinting is required.
- If a component is composite, the component-owned visual portion is tinted with the component color.
- Visible subcomponents retain their own component tint.

## Composite vs Standalone Behavior

Per-component render mode:
- `Standalone`: render this component's own assets.
- `Composite`: render arranged child components and optional component-owned overlay.
- `Auto` fallback (default):
1. Prefer composite when visible child graphics exist.
2. Else use standalone if component assets exist.
3. Else render placeholder state.

On component create/edit:
- Auto-select best available mode based on current asset/subcomponent availability.
- Provide action to open arrangement/keyframe editor when composite is selected or available.

## Transform and Animation

Transform model (all render modes):
- Full `position`, `rotation`, and `scale` in 3 axes.

Composite animation model:
- Keyframed exploded-view animation per child.
- Maximum of `4` keyframes per child component for v1.

## Access and Editing Permissions

Role baseline:
- `Member`: view and interact.
- `Maintainer`: full hierarchy/component structure and visualization editing.
- `Manager`: maintainer capabilities plus hierarchy governance.

Manager-only actions:
- Set another user to `Manager`.
- Change hierarchy theme colors.
- Change hierarchy name.
- Deactivate hierarchy.
- Create hierarchy.

## Warehouse Mapping

Mapping key:
- Component-level `ItemNumber` references external/internal warehouse records.

Lookup behavior:
- Live query on component click.
- Mapping is optional; visualization works without mapping.

## UX Direction

Primary experience:
- Viewer-first UI.
- Edit controls are intentionally low-noise and non-intrusive.
- Editing occurs in clearly separated modals/panels.

Responsive target:
- Desktop-first; keep general responsiveness but no mobile-first editing requirement for v1.

## Data Model Direction

Current schema source of truth:
- `db/schema.sql`

Planned additions:
- Component render mode and fallback state.
- Component asset metadata (PNG/STEP source + converted runtime artifact pointers).
- Component-owned visual layer metadata for composite tinting.
- Child transform/layout records (position/rotation/scale).
- Keyframe records (max 4 per child).
- Component warehouse mapping (`ItemNumber`) and lightweight lookup cache metadata.

## Current API Surface

Hierarchy selection/customization:
- `POST /api/hierarchies`
- `GET /api/hierarchies/memberships`
- `POST /api/hierarchies/active`
- `POST /api/hierarchies/default`
- `POST /api/hierarchies/state`
- `POST /api/hierarchies/customization`

Hierarchy user management:
- `GET /api/hierarchy/users`
- `POST /api/hierarchy/users`
- `PATCH /api/hierarchy/users/:userOid`

Onboarding:
- `GET /api/onboarding/slides`
- `PATCH /api/onboarding/role`

Internal jobs:
- `POST /api/internal/jobs/scheduled-reminders`

## Roadmap (Phased)

1. Schema and API foundation
- Add render-mode, asset, transform, keyframe, and item-number fields/tables.
- Add CRUD endpoints for component assets/layout/keyframes.

2. Viewer rendering MVP
- Implement 2D + 2.5D PNG rendering with click/hit-testing and tinting.
- Implement 3D runtime rendering path from converted STEP assets.

3. Composite editor MVP
- Modal editor for child arrangement and transform controls.
- Keyframe authoring (up to 4 per child) and preview playback.

4. Warehouse integration
- Live lookup adapter by `ItemNumber` and component detail panel integration.

5. Hardening and quality
- Performance budgets, access hardening, auditability, and test coverage.

## Local Commands

```bash
yarn check
yarn lint
yarn test:unit
```

## Apply Schema / Seed

```bash
cat db/schema.sql | docker exec -i docker-elm-sqlserver-1 /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "$MSSQL_SA_PASSWORD" -C -d elm
cat db/seed.sql   | docker exec -i docker-elm-sqlserver-1 /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "$MSSQL_SA_PASSWORD" -C -d elm
```
