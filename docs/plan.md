# Repository plan

This file contains unfinished work only.

## Now

### #148 — measured generic build telemetry

Port accepted catalog host timing and shallow exact-head PR checkout to the
released Forge adapter. Full build and CI gates on the template's current pin.
No native worker rewrite, model changes, or release-pin changes. Audit actual
release replay process lifecycle separately before any further optimization.


### #111 — make STL export quality explicit and adapter-owned

Keep `artifacts: [stl]` backward compatible as a generic STL request with no
quality override. Allow an optional explicit STL quality in model-local
`ci.yml`; carry only explicit quality intent into the build plan and let the
active CAD-engine adapter own default behavior and native option mapping.

### #97 — use Forge release version and restore local bootstrap

Use the Forge release tag directly as the model-project dependency version.
Remove the redundant SHA pin and add a root `bootstrap.ps1` that installs the
same released version used by CI.

## Accepted architecture

- work branch selection from matching `build.yml`;
- incremental `dev` CI from the last successful integration baseline;
- full `main` CI;
- cancel-in-progress;
- item-local impact/watch metadata;
- directory-local model build priority;
- explicit physical-model dependency graph for assembly impact;
- `process: false` keeps a model owner discoverable and explicitly selectable
  on a matching work branch while excluding it from automatic/full permanent-lane
  model selection and automatic dependent expansion;
- local merge-policy owns all source-branch integration and dispatches target CI;
- standalone cleanup removes merged temporary branches;
- direct Forge -> JSON -> one SolidCraft replay batch;
- Forge v0.19.0 / SolidCraft 0.49.0 / runtime v0.3.6 baseline;
- generated `build` branch with `dev/` and `main/` scopes;
- compact model `ci.yml` with optional primary snapshot camera;
- physical model owners may expand into multiple build variants;
- Pages links durable CAD artifacts from `build` and never republishes them;
- Pages publishes stable `/` and development `/dev/` presentation as one generated `gh-pages` tree.

## Next

Complete #97 against the current released Forge baseline.
