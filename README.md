# github-actions-workflows

Reusable GitHub Actions workflows (`workflow_call`) for testing, validating, tagging, and publishing Node.js packages.

## Workflow Types

- **`<min-node>-validate.yml`** (`0.10`, `0.12`, `4`, `6`, `8`, `10`, `12`) — PR validation. Runs lint, formatting, unit tests, `npm pack` verification, and coverage across all Node.js LTS releases from `<min-node>` up to the latest LTS.
- **`<min-node>-integrate.yml`** (`0.10`, `0.12`, `4`, `6`, `8`, `10`, `12`) — `main` branch integration. Runs the same Node.js test matrix (without PR lint/formatting checks) and, once all jobs pass, automatically creates and pushes a `v<version>` tag whenever `package.json` `"version"` changes.
- **`no-tests-validate.yml` / `no-tests-integrate.yml`** — Variants for packages without a test suite (PR lint/formatting on the latest LTS; automatic version tagging on `main`).
- **`publish.yml`** — Version-tag publishing. Runs on the latest Node.js LTS, publishes the package via `npm publish` using npm Trusted Publishing (`id-token: write`), and creates a GitHub Release with `npx github-release-from-cc-changelog`.

## Node.js Test Propagation Strategy

To keep CI thorough without duplicating heavy checks on every Node.js version, extra checks are distributed across the top three LTS lines:

| Tier          | Platforms       | Checks                                                                                                          |
| ------------- | --------------- | --------------------------------------------------------------------------------------------------------------- |
| Latest LTS    | Linux + Windows | `npm test` on Linux & Windows; PR `validate` also runs Prettier & ESLint on updated files                       |
| 1 LTS lower   | Linux           | `npm pack` tarball verification (extracts package, copies `test/`, links `node_modules`)                        |
| 2 LTS lower   | Linux           | Unit tests with coverage (`npm run coverage`) uploaded via `codecov/codecov-action@v5`                          |
| All lower LTS | Linux           | Plain unit tests (`npm test`); Node.js ≤ v6 installs deps with the runner's modern npm before switching Node.js |

For example, with **v26** as the latest LTS, v26 runs Linux/Windows + lint/formatting, v24 runs `npm pack`, v22 runs coverage, and v20 and older run plain Linux unit tests.

## Caching & Dependencies

- Dependencies (`~/.npm` and `node_modules`) are cached per Node.js major version:
  - Key: `npm-v<version>-${{ runner.os }}-${{ github.ref }}-${{ hashFiles('package.json') }}`
  - PR `validate` workflows fall back to `refs/heads/main-` caches; `publish.yml` reuses the latest LTS `refs/heads/main` cache key.
- Dependencies are installed with `npm update --no-save` and `npm update --save-dev --no-save`.

## Consuming Repository Expectations

- **npm scripts:** `test`, `coverage`, `lint:updated`, `prettier-check:updated` (plus `github-release-from-cc-changelog` available for `publish.yml`).
- **Secrets:** `USER_GITHUB_TOKEN` for `*-integrate.yml` (needed so pushed tags trigger `publish.yml`) and `publish.yml` (used as release author token).

## Upgrading to a New Node.js LTS

When a new Node.js LTS release becomes available:

1. **Bump `no-tests-validate.yml` and `publish.yml`** to the new latest LTS (`node-version`, cache keys, and job ID/name in `no-tests-validate.yml`).
2. **Update all `<min-node>-validate.yml` and `<min-node>-integrate.yml` workflows**, preserving the propagation tiers:
   - Add Linux + Windows jobs for the new latest LTS at the top (with PR lint/formatting in `*-validate.yml`).
   - Move `npm pack` testing to the version 1 LTS below latest.
   - Move coverage (`npm run coverage` + `codecov/codecov-action@v5`) to the version 2 LTS below latest.
   - Shift older versions down to plain Linux `npm test` jobs (removing their Windows, `npm pack`, lint, or coverage steps).
   - Update `tagIfNewVersion.needs` in every `*-integrate.yml` to list all test jobs in order.
3. **Verify formatting** with `npx prettier -c .github/workflows/*.yml`.
4. **Commit** following the Conventional Commits rules in `commitlint.config.js` (e.g., `feat: Upgrade testing up to Node.js v<N>`).
