# SkopeUI Agent Guide

SkopeUI is a Nuxt 4 frontend for paleoclimate dataset discovery, study-area selection, raster visualization, and time-series analysis. Application code lives under `app/`.

## Working Conventions

- Run Node and npm commands in Docker; do not use host-installed tooling. Prefer the root Make targets.
- Citation assets in `app/generated/` are generated and ignored. Generate them through `make citations`; do not edit them directly.
- The API URL comes from `runtimeConfig.public.apiBase` (`NUXT_PUBLIC_API_BASE`) at container startup. Staging must use `https://staging-api.openskope.org`. Make selects the environment default; `SKOPE_API_HOST_URL` remains a supported Make override. The Git build ID is compiled into Nuxt app config via `SKOPE_BUILD_ID`.
- Pinia stores in `app/stores/` are authoritative for application state. Shared utilities belong in `app/utils/`.
- Use PascalCase for Vue components, `useCamelCase` for composables, camelCase for utility and store modules, and kebab-case for tests and middleware. Preserve Nuxt route filename conventions.
- Browser-dependent map components use the `.client.vue` suffix.
- Keep study-area persistence behind `useStudyArea`. The application supports one active study feature, and circles must become polygons before persistence or API submission.
- Preserve the study-area guard on the visualize and analyze routes (`middleware/requires-study-area.ts`): without an area they redirect to the select-area page.
- Raster work uses MapLibre with the `skope-api` tile gateway. Do not add direct storage coupling or restore GeoServer/WMS paths.

## Shared content and styling

- The static website (`openskope/openskope.github.io`) owns reusable, shareable
  project content and styling. Consume its reviewed `shared/web/` bundle through
  `make deps-web-assets`; do not independently edit imported content or styles.
- `app/web-assets.lock.json` pins the full source commit and file checksums.
  `app/vendor/web-assets/` and the root `CITATION.cff` are imported copies.
  Normal builds verify local files without fetching the website or a moving
  upstream branch.
- The app owns application behavior, including state, data interaction, dialogs
  and consent enforcement. Shared citation/terms text does not own that behavior.
- Keep the dependency one-way: website source to app bundle. Never require the
  website build to consume app source or app build artifacts. Coordinate changes
  to shared schemas and CSS classes with both rendering adapters.
- See [shared web assets](docs/shared-web-assets.md) for updates and validation.

## Fonts

Follow [font maintenance](docs/fonts.md). Keep Bitter branding and Source Sans 3
body/control fonts aligned with the website. Font metadata and checksums live in
`app/fonts.lock.json`; builds/type checks verify local files without network font
fetches. Use `make fonts` for restores and review any deliberate hash update.

## Validation

Use `make test` for full Nuxt type checking and the Vitest suite. Use `make typecheck` for the type check alone; it includes Vue templates and TypeScript tests. Use `make build ENVIRONMENT=staging` to validate the deployable Nuxt image and `make config ENVIRONMENT=staging` to inspect resolved Compose configuration.

## Coordinated SKOPE releases

Follow the [shared release sequence](https://github.com/openskope/openskope.github.io/blob/main/AGENTS.md#coordinated-skope-releases) and use its release record.

- Before merging the candidate, import the reviewed website commit with
  `make deps-web-assets WEB_ASSETS_REVISION=<sha>`. Verify that the remote can
  supply the pin, the root and vendored citations agree, and `make citations`
  generates the expected author list and release text. Link the website commit
  in the release record. Keep app help links on the stable guide during promotion
  unless the matching version-specific guide is already published.
- Pin the paired API source in `app/contracts/skope-api.revision` and run
  `make check-api-contract SKOPE_API_CHECKOUT=<checkout>` against it. Complete
  `make test` and verify the generated citation text and BibTeX. Select a
  successful default-branch push build for the merged UI commit.
- Use the [maintainer checklist](docs/staging-maintainer-checklist.md) for
  integrated staging QA and production verification. Record the UI footer's
  full revision, the API revision, and the CI run, attempt, and UI image ID.
  Promote the retained staging-tested push image using the same explicit
  `DEPLOY_IMAGES` bundle with `make deploy-production`. Retain the previous
  known-good image and its source revision for rollback.
- Give the release owner the verified UI SHA for the tag and the website guide
  pin. Compare the tag with the deployed footer's full source revision. The
  human-readable build label may have been generated before the tag existed.

## Git And Decisions

- Use Conventional Commit messages and keep commits logically scoped. Treat the diff as the record of what changed; commit bodies should capture why and any non-obvious decisions.
- Do not create commits unless the user explicitly asks.
- Use scopes only for established repository areas.
- For non-trivial changes, use concise lowercase `-` bullets for rationale, tradeoffs, or operationally relevant details that are not evident from the diff.
- Omit a body when it would only restate the subject or diff.
- Prefer branch-wide issue references in the pull request description. Do not repeat the same issue footer across every commit in a branch. Add a lowercase commit footer only when standalone traceability matters, such as for a direct fix, backport, or independently cherry-picked change.
- Architectural decisions live in `.agents/decisions/`. Add an ADR only for durable, cross-cutting choices; preserve accepted ADRs and supersede them with a new ADR when a decision changes.
- Consider whether a frontend feature or change would be significantly simpler with coordinating backend changes in `openskope/skope-api`.
