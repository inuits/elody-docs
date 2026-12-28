# Getting Started

This page gets you from an empty machine to a running Elody, and from there to
a new client of your own. The examples use the [garage network](/example-domain),
so the new client is called `garage`.

## Local setup

All local development happens in **elody-common**: one repository that clones
the shared services, the GraphQL modules, the PWA and every client next to each
other, and runs them with Docker Compose behind a single Traefik on port 8000.

### Prerequisites

- Docker with the Compose plugin (or `docker-compose`, see `DOCKER_COMPOSE` in `.env`)
- [Task](https://taskfile.dev/installation/), the task runner (`task` or `go-task`)
- Git, with SSH access to the Inuits GitLab and GitHub repositories
- Python 3, used by `task add-static-key-to-env`

Every `task` that works on a client asks you which one first: it lists the
folders in `clients/`.

### First run

```bash
git clone <elody-common repository> elody-common
cd elody-common

task setup-env              # clone + pull every repo, create the .env files, build the shared images
task build-client           # build the client's collection-api and dashboard images
task start-client           # start the shared containers (if needed) and the client's
task import-keycloak-realm  # create the client's Keycloak realm
task import-mongo-data      # load the client's initial data
task add-static-key-to-env  # write STATIC_JWT and friends to the client's .env
task start-client           # restart so the services pick up the token
task generate               # generate the GraphQL types for the PWA and the GraphQL service
task links                  # print the URLs of everything that runs
```

What each step does:

| Task | What it does |
|---|---|
| `setup-env` | Clones every repository in `repositories.txt` (and each client's own `repositories.txt`), pulls them, recreates every `.env` from its `.env.dist`, writes the `pip.conf` files and builds the shared images. |
| `build-client` | Builds the client images. The collection-api image is `collection-api` plus the client's collection module; the dashboard image is the PWA plus the client's GraphQL service. |
| `start-client` | Starts the shared stack (`task start-root`: Traefik, Keycloak, MongoDB, ArangoDB, RabbitMQ, MinIO, …) when it is not up yet, then the client's `frontend` and `backend` profiles. |
| `import-keycloak-realm` | Imports `clients/<client>/docker-compose/keycloak/realm-export.json` into the shared Keycloak. |
| `import-mongo-data` | Runs `clients/<client>/docker-compose/mongo/init-data.js` in the shared MongoDB. |
| `add-static-key-to-env` | Asks Keycloak for a token and writes `STATIC_JWT`, `STATIC_ISSUER`, `STATIC_PUBLIC_KEY` and `REQUIRE_TOKEN=True` to the client's `.env`. Needs the realm. |
| `generate` | Runs codegen in the `dashboard` container and copies the generated types back to the host, so your IDE sees them. It is interactive: run it from a terminal. |

Open the app at `http://dashboard.<client>.localhost:8000`. The realms that
ship with the clients have a `developers@inuits.eu` / `developers` user; check
the realm export if that one does not work.

::: tip `*.localhost`
Most systems and browsers resolve every `*.localhost` name to `127.0.0.1`, so
there is nothing to add to `/etc/hosts`. If a URL does not resolve, add it there.
:::

### Day to day

| You changed… | Run |
|---|---|
| Vue, GraphQL service or module code | Nothing: the sources are bind-mounted and reload on save. |
| A `*.queries.ts` file or a schema | `task generate` |
| A dependency (`package.json`, `requirements.txt`) or a Dockerfile | `task build-client`, then `task start-client` |
| Nothing, you just want the latest code | `task pull-repos` |

Stop a client with `task stop-client`, the shared stack with `task stop-root`.
`task status` shows the branch and local changes of every repository, which
matters: elody-common is a folder of independent git repositories, and a
`git status` at the top does not see changes in `collection-api/`,
`inuits-dams-pwa/` or a client.

### When it goes wrong

- **Keycloak or Mongo import fails.** The realm or database already exists.
  Delete the client's realm in the Keycloak admin (`http://keycloak.localhost:8000/auth`,
  `admin` / `admin`) and its MongoDB database (MongoDB Compass is the easy way),
  import again and rerun `task add-static-key-to-env`.
- **Requests come back 401 after `setup-env`.** `setup-env` recreates every
  `.env` from `.env.dist`, which throws away `STATIC_JWT`. Rerun
  `task add-static-key-to-env`. Put changes you want to keep in `.env.dist`,
  never only in `.env`.
- **collection-api fails at boot after switching clients.** Rebuild the
  client (`task build-client`), and look in `collection-api/api/apps/` for
  files another client's mounts left behind. Also compare the client's `.env` with its `.env.dist`
  for keys that were added since you created it.
- **Logs.** Dozzle at `http://dozzle.localhost:8000` shows every container.

## A new Elody client

A client is everything that makes Elody *one customer's* application: its
entity types and their rules, its screens, its theme, its users. The platform
itself stays shared. A client is a folder in `clients/`, holding its own git
repository and, inside it, two more.

```
clients/garage/                        # the client repository
├── .env.dist                          # names, URLs, realm, database of this client
├── docker-compose.yml                 # the client's collection-api and dashboard
├── repositories.txt                   # the two repositories below
├── Taskfile.yml                       # clone-repos, links, client-only tasks
├── docker-compose/
│   ├── elody/role_scope_mapping.json  # roles → scopes
│   ├── elody/token_schema.json        # where roles and tenants live in the token
│   ├── keycloak/realm-export.json     # realm, OIDC client, users
│   └── mongo/init-data.js             # tenants, users, seed data
├── scripts/generate-admin-token.py    # used by add-static-key-to-env
├── client-collection-module/          # repository: the backend customization
└── client-frontend/
    └── inuits-dams-graphql-service/   # repository: the UI customization
```

### 1. Create the repositories and register the client

Create three empty repositories: the client, its collection module and its
GraphQL service. The quickest start is to copy an existing client and rename
it, as long as you search for the old name everywhere afterwards
(`grep -ri <old-client> clients/garage`) — it hides in `.env.dist`, the realm,
the compose file, file names and class names.

Add the client to elody-common's `repositories.txt`:

```
<client repository url> clients/garage
```

and list its two inner repositories in `clients/garage/repositories.txt`:

```
<collection module url> client-collection-module
<graphql service url>   client-frontend/inuits-dams-graphql-service
```

`task clone-repos` (part of `setup-env`) now clones all three.

### 2. Name the client in `.env.dist`

The client's `.env.dist` ties everything together. The values that must be
unique per client:

```bash
PROJECT_DOMAIN=garage.localhost
PROJECT_FOLDER=garage                      # the folder in clients/; the Dockerfiles copy from it
TRAEFIK_PROJECT_NAMESPACE=garage           # prefixes routers, images and container aliases
COMPOSE_PROJECT_NAME=inuits-elody-garage

COLLECTION_API_URL=http://collection-api-garage:5000/
DAMS_FRONTEND_URL=http://dashboard.${PROJECT_DOMAIN}:${PROJECT_PORT}

LOCAL_KEYCLOAK_REALM=garage
ALLOWED_ISSUERS='http://keycloak.localhost:8000/auth/realms/garage'
OAUTH_BASE_URL=http://keycloak:8000/auth/realms/garage
OAUTH_BASE_URL_FRONTEND=http://keycloak.localhost:8000/auth/realms/garage
OAUTH_CLIENT_ID=garage-dashboard

DB_ENGINE=mongo
MONGODB_DB_NAME=garage
MQ_EXCHANGE=garage
```

The realm name, the OIDC client id and the database name must match what you
put in `realm-export.json` and `init-data.js` in step 5.

### 3. The compose file

`clients/garage/docker-compose.yml` defines at least two services, both built
from elody-common's root with `PROJECT_FOLDER` as build argument:

- `collection-api` (profile `backend`), from `docker-compose/collection-api/Dockerfile`,
  with elody-common's `collection-api/api` bind-mounted and the client's
  `app_list.json`, `mappers.py` and `apps/garage/` mounted on top of it
- `dashboard` (profile `frontend`), from `docker-compose/frontend/dashboard.Dockerfile`,
  with the PWA, `modules/` and `packages/` bind-mounted so code reloads

Both join the shared `elody` network. Shared services the client needs, such
as the storage API or the transcoder, come in through `include:` of
elody-common's `docker-compose-include-*.yml` files; anything only this client
needs goes in its own compose file.

### 4. The collection module: backend

The collection module is a Python package the collection-api loads at boot. It
holds the client's object configurations, validators, policies and extra
endpoints, in `api/apps/`:

```
client-collection-module/api/apps/
├── app_list.json        # the app: its resources and its policies
├── mappers.py           # entity type → object configuration, storage, features
└── garage/
    ├── object_configurations/   # one per entity type
    ├── validation/              # JSON schema per entity type
    ├── policies/                # authentication and authorization
    └── resources/               # extra endpoints
```

- **`app_list.json`** declares the app, the resources it adds and the
  authentication and authorization policies that guard them.
- **`mappers.py`** maps every entity type (`garage`, `employee`, `car`, …) to
  its object configuration in `OBJECT_CONFIGURATION_MAPPER`, and switches on
  optional behaviour in `FEATURES`.
- **An object configuration** subclasses the base configuration and decides,
  for one type, its collection, how ids are made, how it is validated and
  serialized, and the hooks before and after a write.

For deployment, the module's own `docker/Dockerfile` copies `api/` onto a
pinned `dams-collection` image; locally, the compose file mounts it onto the
`collection-api/` checkout instead, so a change reloads without a build. See
[Elody Collection](/services/elody-collection/) and
[Policies & Permissions](/services/elody-collection/policies-and-permissions).

### 5. Keycloak, tokens and seed data

- **`keycloak/realm-export.json`**: the `garage` realm, an OIDC client
  `garage-dashboard` whose redirect URIs allow `http://dashboard.garage.localhost:8000/*`,
  the roles from the [running example](/example-domain#roles) and a developer user.
- **`elody/token_schema.json`** and **`elody/role_scope_mapping.json`**: where
  the collection-api finds roles and tenants in a token, and what each role may do.
- **`mongo/init-data.js`**: the database, a tenant per garage and the users
  that link to them.

### 6. The GraphQL service: frontend

The PWA is the same for every client. What a client shows is decided by its
GraphQL service, which starts an Elody instance with the shared modules and a
module of its own:

```ts
// src/main.ts
import { ElodyInstance } from "@elody/base-graphql";
import { mediafileModule } from "@elody/mediafile-module";
import { garageModule, garageAppConfig } from "./garageModule";

new ElodyInstance({
  appConfig: garageAppConfig,
  modules: [mediafileModule, garageModule],
}).start();
```

Next to it, in `src/`:

| File | Holds |
|---|---|
| `garageAppConfig.ts` | URLs, OAuth, application title and locale, feature switches, routes |
| `garageModule.ts` | `defineElodyModule({...})`: schema, resolvers, translations, input fields, permissions |
| `garageSchema.schema.ts` | The GraphQL types of the client's entities, `enum Entitytyping`, `enum RouteNames` |
| `garageResolver.ts` | `Entity.__resolveType` and the resolvers of each type |
| `garageRoutes.ts` | The PWA routes: overview and detail pages per type |
| `garageTheme.ts` | The client theme, see [Client theming](/design-system/client-theming) |
| `queries/garage.queries.ts` | Menu, and the fragments that wire every entity in |
| `queries/entities/*.queries.ts` | Per type: list teaser, detail view, filters, sort options, create form |
| `translations/en.json`, `nl.json` | Labels |

`dashboard/client-customization/` holds the logo and favicon.

Read [GraphQL-Driven UI](/services/elody-frontend/graphql-driven-ui) for how
queries become screens, and [GraphQL Modules](/services/elody-frontend/graphql-modules)
for how the instance merges modules.

### 7. Run it

```bash
task setup-env               # clones the new client and creates its .env
task build-client            # choose garage
task start-client
task import-keycloak-realm
task import-mongo-data
task add-static-key-to-env
task start-client
task generate
```

Log in at `http://dashboard.garage.localhost:8000`.

### Adding an entity type

Every new type touches both halves, in this order:

1. **Backend**: a validator and an object configuration, registered in
   `mappers.py`.
2. **Schema and resolver**: `type Car implements Entity`, `car` in
   `Entitytyping`, a branch in `Entity.__resolveType`.
3. **Queries**: `queries/entities/car.queries.ts` with the teaser, the detail
   view, filters, sort options and the create form, wired into the fragments
   in `garage.queries.ts`.
4. **Route, menu item and translations**.
5. **`task generate`**, then reload the app.
