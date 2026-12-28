# The Frontend Build Pipeline

Getting an Elody frontend from source to a deployable image takes **three
separate pipelines** in three different repos. Nothing builds the whole thing
in one go, and that is the single most confusing part for a new developer: a
green pipeline on the repo you edited very often means *nothing has changed
yet* for the app you are looking at.

This page covers everything up to a pushed image. What happens once that image
runs is [Production Serving](production-serving.md).

::: tip "Frontend" here means two things
The Vue PWA is only half of it. The npm packages described below
(`@elody/base-graphql`, `@elody/import-module`, …) are the **GraphQL service** layer — Node
code that runs server-side. They end up in the same deployed image as the PWA,
which is why they belong on this page, but they are not PWA packages.
:::

## The three pipelines

```
1. modules/*            ──publish──▶  Nexus (npm-private)
   (@elody/base-graphql, …)                 │
                                            │ pnpm i
2. inuits-dams-pwa      ──build────▶  dams-frontend:latest       │
   (Vue PWA source)                   (source only, no build)    │
                                            │                    │
                                            │ build stage        │
                                            ▼                    ▼
3. clients/<client>/client-frontend ──build──▶  client image ──▶ deployed
```

| # | Repo | Trigger | Output | Deployed? |
| --- | --- | --- | --- | --- |
| 1 | `modules/<module>` | version bump on default branch or a `beta/*` branch | npm package on Nexus | No |
| 2 | `inuits-dams-pwa` | push to default branch or a `beta/*` branch | `dams-frontend` image | No |
| 3 | `clients/<client>/client-frontend` | push to default branch | client image | **Yes** |

Only pipeline 3 produces something that runs. Pipelines 1 and 2 publish
ingredients that a client build later consumes.

## Where the code lives

Everything except the client repos is public on GitHub. Note that a repo's
GitHub name, its checkout directory, and the npm package it publishes are three
different strings — see [A note on naming](#a-note-on-naming).

| Checkout directory | npm package | GitHub |
| --- | --- | --- |
| `inuits-dams-pwa/` | — (not published) | [inuits/elody-pwa](https://github.com/inuits/elody-pwa) |
| `modules/baseGraphql/` | `@elody/base-graphql` | [inuits/elody-base-graphql](https://github.com/inuits/elody-base-graphql) |
| `modules/importModule/` | `@elody/import-module` | [inuits/elody-import-module](https://github.com/inuits/elody-import-module) |
| `modules/mediafileModule/` | `@elody/mediafile-module` | [inuits/elody-mediafile-module](https://github.com/inuits/elody-mediafile-module) |
| `modules/savedSearchModule/` | `@elody/saved-search-module` | [inuits/elody-saved-search-module](https://github.com/inuits/elody-saved-search-module) |
| `clients/<client>/client-frontend/` | — (private) | internal GitLab only |

Client frontend repos are per customer and live on the internal GitLab, as do
`elody-common` itself and the Helm chart. Client Dockerfiles also differ from
one another in the details; the walkthrough below follows the common
webpack + Node setup.

### A note on naming

The platform used to be called **DAMS** and is now called **Elody**. The rename
reached the GitHub repositories but not everything else, so all three of these
refer to the same code:

| Layer | Naming | Example |
| --- | --- | --- |
| GitHub repos | **Elody** | `inuits/elody-pwa` |
| Checkout dirs & GitLab | still DAMS | `inuits-dams-pwa`, `inuits-dams-graphql-service` |
| npm packages | **Elody** scope | `@elody/base-graphql` |
| Harbor projects | partly renamed | `elody-dams-dev` |
| Harbor images | still DAMS | `inuits/dams-frontend` |

Where this page writes `inuits-dams-pwa` or `dams-frontend:latest` it means the
literal path or image name you will type — those are not stale prose. Several
client directories (`<client>-dams`) keep the old name too.

## 1. Modules publish to Nexus

Every GraphQL module — [`baseGraphql`](https://github.com/inuits/elody-base-graphql),
[`importModule`](https://github.com/inuits/elody-import-module),
[`mediafileModule`](https://github.com/inuits/elody-mediafile-module),
[`savedSearchModule`](https://github.com/inuits/elody-saved-search-module)
— is its own repo and its own npm package, published to the private Nexus
registry at `https://nexus.inuits.io/repository/npm-private`.

They all share one CI template:

```yaml
include:
  - project: 'inuits/gitlab-ci/pipeline-templates'
    file: 'pipelines/applications/graphql-module-pipeline.yml'
    ref: 'v4.20.0'
```

### The version bump *is* the release

The build job's publish step is guarded by a version check:

```bash
NPM_PACKAGE_NAME=$(node -p "require('./package.json').name")
NPM_PACKAGE_VERSION=$(node -p "require('./package.json').version")

if ! npm view "$NPM_PACKAGE_NAME" versions | grep -F "$NPM_PACKAGE_VERSION"; then
  pnpm exec graphql-codegen --config codegen.ci.ts
  pnpm build
  pnpm publish
else
  echo "Version exists, skipping."
fi
```

So the workflow is: **change code, bump `version` in `package.json`, merge to
the default branch.** That is the whole release process. Consequences worth
internalising:

- **Forget the bump and the pipeline still goes green.** It just prints
  `Version exists, skipping.` and publishes nothing. If a client build doesn't
  pick up your change, check the published version first.
- **Only the default branch publishes a release.** A feature branch runs no
  jobs at all, so merging is the publishing action. The one exception is a
  `beta/<name>` branch, which publishes a prerelease that no client picks up
  unless it opts in — see [Beta channels](#beta-channels).
- The version check uses `grep -F`, a plain substring match. A version that is
  a substring of an already-published one (`0.9.2` against a published
  `0.9.22`) would be considered existing and silently skipped. Rare, but it
  explains an otherwise impossible "nothing published" case.

Before publishing, the pipeline runs `pnpm build` (`tsc`) to produce `dist/`
and `types/`, and `codegen.ci.ts` to produce `generated-types/type-defs.ts`.
Both directories are gitignored — they only ever exist inside a CI run or a
local build.

The `test` stage runs first and gates the build. It fabricates the generated
types the module's own code imports by copying `__mock__/types.ts` to
`generated-types/type-defs.ts`, then runs vitest over any `*.test.ts` /
`*.spec.ts` it finds. No mock file, or no test files: the stage exits
successfully and the build proceeds.

### What ends up in the package

This is the part that makes the rest of the pipeline work. Each module's
`.npmignore` strips **all** TypeScript source, then re-admits three patterns:

```
*.ts
!*.d.ts
!*.schema.ts
!*.queries.ts
```

The published tarball therefore contains the compiled JavaScript, its type
declarations, **and the raw GraphQL schema and query source files**. For
`@elody/base-graphql` that's 19 files:

```
dist/…             compiled JS          ← what Node actually runs
types/…            .d.ts declarations   ← what tsc type-checks against
baseModule/baseSchema.schema.ts         ← shipped as-is
baseModule/queries/*.queries.ts         ← shipped as-is (6 files)
translations/*.json, views/seo.pug, package.json, README
```

Shipping `.schema.ts` and `.queries.ts` as source looks redundant next to the
compiled output, but it is deliberate: **the client build re-extracts them
from `node_modules` to run codegen.** Without them the client could run the
modules but could not generate types for them. See
[The codegen chain](#the-codegen-chain) below.

### Local source vs published build

`package.json` points at two different entry points:

```json
"main": "./main.ts",
"publishConfig": {
  "main": "./dist/main.js",
  "types": "./types/main.d.ts",
  "registry": "https://nexus.inuits.io/repository/npm-private"
}
```

`publishConfig` overrides the top-level fields at publish time only. So the
same repo resolves to TypeScript source when linked as a local pnpm workspace
package (development, via `link-workspace-packages=true` in the client's
`.npmrc`) and to compiled JavaScript when installed from Nexus (CI). Nothing
else needs to change between the two modes.

### How clients pick up a new version

Clients depend on modules with loose ranges, and the client Dockerfile installs
with `pnpm i --force`:

```json
"@elody/base-graphql": "*",
"@elody/import-module": "0.0.x",
"@elody/mediafile-module": "0.0.x",
"@elody/saved-search-module": "0.0.x"
```

Every repo that installs these packages has this line in its `.npmrc`:

```ini
@elody:registry=https://nexus.inuits.io/repository/npm-private/
```

It makes pnpm look for `@elody/*` in the private registry only, so a package
with the same name on public npm is never installed. Don't leave it out: the
default registry also serves public npm.

Two things follow from the loose ranges:

- **A client rebuild silently adopts new module versions**, with no change in
  the client repo. This is the module-level twin of the
  [`dams-frontend:latest` pin](#the-latest-pin) below. If a client build starts
  behaving differently and nobody touched the client, check what got published
  to Nexus.
- **A minor bump strands every client.** `0.0.x` does not match `0.1.0`. Going
  from `0.0.36` to `0.1.0` means no client picks the module up again until each
  one's range is widened by hand.

## 2. The PWA image — a source bundle, not an app

`inuits-dams-pwa`'s [`docker/Dockerfile`](https://github.com/inuits/elody-pwa/blob/master/docker/Dockerfile)
builds `elody-dams-dev/inuits/dams-frontend`, an image carrying nothing but the
PWA source tree. It deliberately does **not** ship `node_modules` and does
**not** run `vite build`:

- Client builds copy the source into their own build and run `pnpm install`
  there anyway, so shipping `node_modules` would only bloat the image
  (>1 GB versus ~15 MB of source).
- The PWA *cannot* be compiled on its own. Its GraphQL types are generated from
  the **client's** schema, which only exists in a client build.

Two details are easy to miss:

- **Unit tests gate the image.** The test stage runs `pnpm run test:unit`. The
  ship stage doesn't otherwise need anything from it, so a dummy
  `COPY --from=test-stage … /tmp/.unit-tests-passed` forces the dependency.
  Failing unit tests fail the image build.
- **The pipeline never deploys.**
  [`.gitlab-ci.yml`](https://github.com/inuits/elody-pwa/blob/master/.gitlab-ci.yml)
  is built from two GitLab CI components and only pushes to Harbor.
  `Containers/build` builds the image and pushes it to the short-lived
  `build/elody-dams` project. `Containers/deliver` then copies it to
  `elody-dams-dev` as `<pipeline>-<sha>` and `latest`. A `beta/<name>` branch
  is delivered as `beta-<name>` only and never moves `latest`.

## 3. The client image — where everything is actually built

Every client has its own frontend repo under
`clients/<client>/client-frontend/`. Its Dockerfile
(`inuits-dams-graphql-service/docker/Dockerfile`) pulls the PWA image in as a
build stage:

```docker
FROM …/elody-dams-dev/inuits/dams-frontend:latest as frontend
FROM node:22-bookworm-slim as build-stage

WORKDIR /app/inuits-dams-graphql-service
COPY ./ ./
COPY --from=frontend /app /app/inuits-dams-graphql-service/dashboard
```

The PWA source lands in `dashboard/`, *inside* the GraphQL service. From there
the build runs, in order:

1. **`pnpm i --force`** — installs the GraphQL service dependencies, including
   the module packages from Nexus. The registry URL and auth token are mounted
   as Docker build secrets (`NPM_CONFIG_REGISTRY`, `NPM_CONFIG__AUTH_TOKEN`)
   rather than baked into the image.
2. **Flatten every schema and query file into `/app/schemas`:**
   ```docker
   RUN mkdir -p /app/schemas
   RUN find /app/inuits-dams-graphql-service -type f -name "*.schema.ts" -exec cp -n {} /app/schemas \;
   RUN find /app/inuits-dams-graphql-service -type f -name "*.queries.ts" -exec cp -n {} /app/schemas \;
   ```
   The `find` walks the *whole* tree, `node_modules` included — which is
   precisely why the modules ship those files as source. The client's own
   `src/<client>Schema.schema.ts` and every module's schema and queries land
   side by side in one flat directory.
3. **`pnpm run generate && pnpm run build`** — generate the service's resolver
   types (`generated-types/type-defs.ts`) and compile the GraphQL service with
   webpack into `dist/`.
4. **Apply client customisation to `dashboard/`** — replace logo, favicon and
   CSV template from `dashboard/client-customization/`, and patch the three
   `--color-accent-*` variables in `src/assets/main.css` from that client's
   `theme.txt`.
5. **Stamp the image tag** into `dashboard/public/pwa-version.json`, which is
   how the running app reports its own version.
6. **`pnpm i && NODE_ENV=production pnpm run build` inside `dashboard/`** —
   the actual PWA build. `pnpm run build` is `run-s generate build-only`: codegen
   first, then `vite build`, producing `dashboard/dist/`.

::: warning `cp -n` into a flat directory
`-n` is no-clobber, and the target is flat, so **basenames must be unique
across the entire dependency tree**. Two modules shipping a
`fragments.queries.ts` means the second one is silently dropped and its
operations never reach codegen. Name schema and query files after their module.
:::

### The codegen chain

Type generation happens in three hops, each reading the output of the last:

| Hop | Where | Config | Reads | Produces |
| --- | --- | --- | --- | --- |
| 1 | Module CI | `codegen.ci.ts` | own `*.schema.ts` + `./node_modules/**/*.schema.ts` | module resolver types |
| 2 | Client build | `codegen.ts` | `./**/*.schema.ts` | service resolver types (`generated-types/type-defs.ts`) |
| 3 | Client build | PWA `codegen.ts` | `/app/schemas/*.schema.ts` + `/app/schemas/*.queries.ts` | PWA `src/generated-types/queries.ts` |

Hop 1 shows that modules consume their dependencies exactly the way clients do
— `@elody/base-graphql` ships its schema, and a module building against it globs that
schema out of `node_modules`. The same trick, one level down.

Hop 3 is the one that surprises people: the PWA's
[`codegen.ts`](https://github.com/inuits/elody-pwa/blob/master/codegen.ts) reads
from the **absolute path** `/app/schemas/*`, not from a relative path in its own
tree — because in a client build the schema lives in the GraphQL service, not in
the PWA.

```ts
const config: CodegenConfig = {
  schema: "/app/schemas/*.schema.ts",
  documents: "/app/schemas/*.queries.ts",
  generates: { "src/generated-types/queries.ts": { /* … */ } },
};
```

`src/generated-types/queries.ts` is gitignored, so a clean CI checkout contains
no generated types at all and the PWA image ships without them — the real file
only ever exists per client, generated at build time from that client's schema.
The `touch src/generated-types/queries.ts` in the PWA Dockerfile's test stage
exists solely so `pnpm test:unit` can resolve that import; it is not part of the
shipped image.

### The `latest` pin

The client Dockerfile references `dams-frontend:latest` (the pinned, tagged form
is commented out just above it). A client rebuild therefore picks up whatever
the newest PWA build is, including changes nobody on that client asked for. If a
client build suddenly behaves differently without a client-side change, this and
the module version ranges are the first two things to check. A client that has
opted into a [beta channel](#beta-channels) references `dams-frontend:beta-<name>`
instead.

## Deployment

The client repo's `.gitlab-ci.yml` includes the shared
`pipelines/customers/deploy-k8s.yml` template. It builds and pushes the client
image to that client's Harbor project (dev / uat / prod) and deploys via a
per-client Helm values repo:

```yaml
variables:
  APPLICATION: graphql
  HARBOR_PROJECT_DEV: <client>-dev
  HARBOR_PROJECT_UAT: <client>-uat
  HARBOR_PROJECT_PROD: <client>-prod
  VALUES_REPO: "<path>/<client>-elody-helm-values"
  VALUES_FILE: "${ENVIRONMENT_NAME}/elody.yaml"

.build:
  variables:
    PODMAN_EXTRA_FLAGS: >-
      --secret id=NPM_CONFIG_REGISTRY
      --secret id=NPM_CONFIG__AUTH_TOKEN
      --build-arg IMAGE_TAG=${IMAGE_TAG}
```

`IMAGE_TAG` is passed in as a build arg and is also the value written into
`pwa-version.json`, so the version the running app reports matches the deployed
image tag.

## Beta channels

Because every client follows `latest` and `*`, a big PWA or `@elody/base-graphql`
change reaches every client on its next rebuild. A **beta channel** lets a
change like that ship to the clients that opted in, while everyone else stays
on the current release.

A channel is a branch named `beta/<name>` in the PWA repo, in `baseGraphql`, or
in both. It publishes alongside the normal release, never instead of it:

| | Default branch | Branch `beta/redesign` |
| --- | --- | --- |
| PWA image | `dams-frontend:latest` | `dams-frontend:beta-redesign` |
| `@elody/base-graphql` | `0.10.50`, dist-tag `latest` | `0.11.0-redesign.0`, dist-tag `beta-redesign` |

The channel name is the branch's `CI_COMMIT_REF_SLUG`, so `beta/redesign`
becomes `beta-redesign`. Several channels can run side by side. Starting one
needs no CI change, only a new branch. Any other branch still runs no pipeline
at all.

### Publishing a beta of a module

A beta branch commits a **prerelease version** in `package.json`, and CI
publishes it under the channel's dist-tag instead of `latest`:

```bash
npm version prerelease --preid redesign --no-git-tag-version   # 0.11.0-redesign.0 → 0.11.0-redesign.1
```

Releasing works just like on the default branch: bump the version and push.
The build job skips a version that is already published. It also **fails** if
the version is not a prerelease, so a beta branch can never publish a normal
version number by accident.

Pick the prerelease from a version the default branch won't reach by
patch-bumping, typically the next minor. A prerelease sorts *before* its own
version (`0.10.50-redesign.0` < `0.10.50`). So a beta of `0.10.50` would be
older than a release that already exists, and a beta of `0.10.51` would clash
with the default branch's next patch release.

Clients that depend on `"@elody/base-graphql": "*"` never pick up a beta: under
semver, `*` doesn't match a prerelease. The modules' peer dependency on
`@elody/base-graphql` doesn't get in the way either. pnpm links the client's
prerelease to every module without installing a second copy.

### Opting a client in

The garage client opts into `beta-redesign` with two changes in
`clients/garage/client-frontend/inuits-dams-graphql-service/`:

```yaml
# .gitlab-ci.yml (or the FROM line of docker/Dockerfile)
FRONTEND_IMAGE: "…/elody-dams-dev/inuits/dams-frontend:beta-redesign"
```

```json
// package.json
"@elody/base-graphql": "beta-redesign",
```

Without a lockfile, each client build resolves the dist-tag again, so the
client follows the channel the same way other clients follow `latest`. To opt
out, revert both lines.

### Promoting and retiring a channel

- **Promote:** merge `beta/<name>` into the default branch and set a normal
  version in `package.json`, then point the opted-in clients back at `latest`
  and `*`.
- **Retire:** delete the branch. The leftover image tag and dist-tag don't
  affect any client that has opted out.
- **Keep it current:** merge the default branch into the beta branch
  regularly, or its clients miss fixes. The merge conflicts on the
  `package.json` version line every time the default branch bumps it. Keep the
  prerelease.

::: warning Running an opted-in client locally
Locally, the client is a pnpm workspace that links your `modules/` checkout. pnpm
only links `modules/baseGraphql` for `"@elody/base-graphql": "beta-redesign"` when the
checkout's version *is* that prerelease. Otherwise the GraphQL service installs
the beta from Nexus, while the other modules still link your local copy. You
then have two `@elody/base-graphql` instances, and the service fails at boot. Check out
`beta/redesign` in both `modules/baseGraphql` and `inuits-dams-pwa` before the
next `pnpm install`.
:::

## I changed something — what do I need to rebuild?

| You changed | To see it in a deployed client |
| --- | --- |
| A module (`modules/*`) | Bump `version`, merge → publishes to Nexus → **rebuild the client** |
| The PWA (`inuits-dams-pwa`) | Merge → rebuilds `dams-frontend:latest` → **rebuild the client** |
| The client's GraphQL service or schema | Merge → the client pipeline builds and deploys it |

Every path ends in a client rebuild. Nothing else deploys.

## Common gotchas

- **A green module pipeline may have published nothing.** No version bump means
  no publish. Check `npm view <package> versions` against your `package.json`.
- **Editing PWA code doesn't change a client until the client rebuilds.** The
  PWA pipeline only pushes a source image; the compiled output lives in the
  client image.
- **A green PWA pipeline can still break a client build.** Type generation runs
  against the client schema, so a query the PWA adds must exist in that client's
  schema — the failure only surfaces in the client pipeline.
- **`latest` and `0.0.x` mean unrelated changes ride along** with any client
  rebuild, from both the PWA image and the module packages.
- **Duplicate `*.schema.ts` / `*.queries.ts` basenames are silently dropped**
  by the flattening step's `cp -n`.
