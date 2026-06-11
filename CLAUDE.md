# CLAUDE.md — ai-sandbox-blueprints

Guidance for Claude Code working in this repo.

## What this repo is

A safe blueprint-authoring sandbox. Every change is a probe-PR — small,
well-bounded, disposable. **Never push to `main` directly.** Always open a
PR for review.

## What this repo is NOT

- Not a production blueprint catalog
- Not a tenant-onboarding template

## Workflow

1. Survey existing blueprints via the `octo-mesh` MCP server
   (`list_blueprints`, `get_blueprint_history`).
2. Author new blueprint folders under `Blueprints/<Id>-<semver>/`. Use
   the existing `Sandbox-1.0.0/` as a structural template.
3. Each blueprint folder ships a `blueprint.yaml` + `seed-data/entities.yaml`.
4. One blueprint per PR. Do not bundle.
5. Open the PR with `gh pr create` — body lists what entities were added /
   changed, with the semVer-bump rationale.

## Conventions

- `blueprintId`: PascalCase name + semver, e.g. `EnergyCommunity-1.4.0`.
- `ckModelDependencies`: semVer-range interval syntax `[3.22.0,4.0)`.
  **Not** the legacy `blueprintDependencies` field.
- Entity `rtId`: hand-picked, well-known, GUID-shaped string. Re-apply
  matches on this; never auto-generate.
- `rtWellKnownName`: cross-blueprint handle. Conflicts fail the install.

## Things to never do

- Do not bundle CK-model migrations into the blueprint folder — those live
  in `ConstructionKit/migrations/<from>-to-<to>.yaml`, separately.
- Do not edit existing blueprints (e.g. `Sandbox-1.0.0/`) unless the goal
  explicitly says so — they are reference scaffolds for newcomers.
- Do not invoke `install_blueprint` / `update_blueprint --confirm=true` from
  this workspace. The PR is the gate.
