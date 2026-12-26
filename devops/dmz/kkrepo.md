# KKRepo client setup guide

This guide configures development hosts to retrieve approved artifacts from the internal **kkRepo** service rather than directly from public registries. It covers Docker images, npm packages, Conda packages, and Ubuntu APT packages. The upstream project supports 24 repository formats; consult its [compatibility matrix](https://github.com/klboke/kkRepo/blob/main/docs/en/compatibility-matrix.md) for the current format and repository-type support.

> **Before you begin:** obtain the actual kkrepo hostname, repository names, authentication method, and CA certificate from the repository administrator. The examples below use `kkrepo.example.internal:19090`; replace the hostname and repository names with your deployment's values. kkRepo's documented Docker Compose quickstart publishes HTTP on host port `19090` and management/health endpoints on `19091`. For production, terminate TLS at an approved reverse proxy/load balancer and use the resulting HTTPS hostname; do not expose the quickstart's plain-HTTP endpoint to untrusted networks.

## Prerequisites

- DNS resolves the kkrepo hostname from the client network.
- Firewall rules permit clients to reach only the required kkRepo service port. The quickstart's client port is `19090`; production should normally expose HTTPS through a reverse proxy/load balancer and keep management port `19091` restricted.
- The host trusts the internal TLS issuing CA. Install the CA through the organization's approved process; do not disable certificate verification or mark the registry as insecure to work around certificate errors.
- The repository administrator has enabled the required repository types and upstreams, and granted read access to the client or its service account.
- For an isolated network, the repository must already contain the required package/image or be populated by an approved synchronization/import process.

Example values used below:

| Setting                                                       | Quickstart example                                              |
| ------------------------------------------------------------- | --------------------------------------------------------------- |
| Client service endpoint                                       | `http://kkrepo.example.internal:19090`                          |
| Management/health endpoint (restrict to operators/monitoring) | `http://kkrepo.example.internal:19091`                          |
| Docker registry repository                                    | `kkrepo.example.internal:19090/<docker-repo>`                   |
| npm repository                                                | `http://kkrepo.example.internal:19090/repository/<npm-repo>/`   |
| Conda channel repository                                      | `http://kkrepo.example.internal:19090/repository/<conda-repo>/` |
| APT repository                                                | `http://kkrepo.example.internal:19090/repository/<apt-repo>/`   |

## Start a quick trial on port 19090

The upstream quickstart uses Docker Compose to start kkRepo with MySQL and a local File blob store. It publishes the client/admin/browse endpoint on host port `19090`; health and Prometheus management endpoints are on `19091`. This is for a local trial, not a production topology.

Download the script first so it can be reviewed, then run it from an empty working directory:

```bash
curl -fsSLO https://raw.githubusercontent.com/klboke/kkrepo/main/scripts/quickstart.sh
KKREPO_HTTP_PORT=19090 bash quickstart.sh
```

Open `http://127.0.0.1:19090/admin/` and set the initial `admin` password. Create a blob store named `default`, then create repositories from **Admin → Repositories**. For remote package access, create the needed format-specific proxy/hosted repository (and group when supported) and configure its upstream before using the client recipes below.

```text
Admin console: http://127.0.0.1:19090/admin/
Browse UI:    http://127.0.0.1:19090/browse/
Health:       http://127.0.0.1:19091/actuator/health
Prometheus:   http://127.0.0.1:19091/actuator/prometheus
```

The quickstart writes configuration and generated secrets in its working directory. Do not reuse its default trial secrets or local File storage for a production deployment. See the upstream [build and deployment guide](https://github.com/klboke/kkRepo/blob/main/docs/en/build-deployment-guide.md) for production deployment requirements.

## KKRepo internal architecture

kkRepo is a self-hosted, Nexus-compatible artifact repository. Its production architecture uses one or more application replicas, a shared MySQL 8 or PostgreSQL 12+ database, and shared blob storage (OSS/S3 recommended). The diagram below follows the upstream project's documented topology. A reverse proxy/load balancer and horizontally scaled replicas are production deployment choices; the Docker Compose quickstart is a local-trial setup using one app container, a database container, and a File blob store volume.

```mermaid
flowchart LR
    subgraph Clients[Trusted network clients]
        Dev[Developer workstations]
        CI[Build and CI workers]
    end

    subgraph DMZ[DMZ — kkRepo]
        LB[DNS / reverse proxy / load balancer\nproduction TLS entry point]
        App[kkRepo application replicas\nSpring Boot server + protocol handlers + UIs]
        DB[(Shared MySQL 8 or PostgreSQL 12+\nmetadata · users · permissions · sessions · jobs)]
        Blob[Shared OSS/S3 blob store\npackages · images · cached artifacts]
        Cache[Rebuildable in-process TTL caches]
        Egress[Controlled egress proxy / firewall]
        Upstream[Allowlisted upstream registries]
        Admin[Admin console /admin/]
        Browse[Repository browser /browse/]
        Mgmt[Management port\nhealth · metrics]

        LB --> App
        App <--> DB
        App <--> Blob
        App -. hot cache .-> Cache
        App -->|Proxy repository cache miss| Egress --> Upstream
        App --- Admin
        App --- Browse
        App --- Mgmt
    end

    Dev -->|Repository protocols over HTTP(S)| LB
    CI -->|Repository protocols over HTTP(S)| LB
```

### Component responsibilities

- **Application replicas:** kkRepo runs as a Spring Boot server assembled with protocol modules, admin UI, and browse UI. Every replica can serve client traffic; replicas coordinate through the shared database rather than depending on unique local state.
- **Database:** MySQL 8 or PostgreSQL 12+ stores repository definitions, assets/components, users, roles, permissions, sessions, audit data, migration state, and cross-replica coordination.
- **Blob storage:** artifact bytes and cached upstream files are stored separately from relational metadata. File storage is suitable for a local trial; kkRepo recommends OSS/S3 for production (Azure Blob is also supported). Use shared durable storage for replicas.
- **In-process caches:** local TTL caches are rebuildable performance optimizations. Database-backed watermarks/coordination keep cache loss or a replica restart from affecting correctness.
- **Repository types:** hosted repositories store internal releases; proxy repositories cache upstream dependencies on demand; group repositories expose multiple repositories through a single read URL. Check format-specific support before selecting a repository type—APT, for example, does not support group repositories per the current format matrix.
- **Protocol routes:** most package clients use `/repository/<repo>/<artifact-path>`. Docker/OCI uses Registry V2 routes, generally `/v2/<repo>/<image>/...`; repository-level Docker connector ports can instead map directly to one repository. The quickstart's published client endpoint is host port `19090` mapped to container port `8080`.
- **Management endpoints:** the quickstart maps host port `19091` to management container port `8081`, which serves health/metrics. Keep this port restricted to monitoring and operators. Admin console and browse UI are served by the application at `/admin/` and `/browse/` on the client endpoint.
- **Authentication and authorization:** local accounts, LDAP, and OIDC are supported, along with API keys/protocol tokens and sessions. Permissions are repository-oriented; use dedicated least-privilege CI identities.
- **Controlled egress:** proxy repositories may fetch an upstream on cache miss. Restrict this application egress to approved upstreams. Clients inside the restricted network use kkRepo rather than receiving unrestricted Internet egress.
- **Operations:** monitor application, database, and storage health; back up the shared database and blob store together and test restores. Production recommends multiple application replicas, independent database/storage services, and at least two application replicas for HA.

### Request and artifact flows

1. A developer or CI worker resolves the internal kkRepo name and sends a package request to the endpoint, typically `http(s)://<host>:19090/repository/<repo>/...`; Docker clients use the configured Registry V2 route.
2. kkRepo authenticates the request when required, checks repository permissions, selects the format handler, and resolves the repository and asset metadata from the shared relational database.
3. Hosted assets and already-cached proxy assets are streamed from the shared blob store. For a proxy cache miss, kkRepo may fetch from the configured upstream; it stores only complete, validated cacheable artifacts. Group repositories query members in configured order.
4. Metadata and access decisions are shared across replicas. Each replica's local cache is rebuildable, so restarting an app node should not lose repository contents or migration state.
5. In environments requiring manual import, the jump-host/staging process remains an organization-specific control layered around kkRepo: validate artifacts and upload them to a hosted repository using the supported protocol/admin workflow.

This architecture reflects the upstream project's current documentation; deployment details still depend on the selected release and configuration. See the [kkRepo architecture guide](https://github.com/klboke/kkRepo/blob/main/docs/en/architecture.md) and [build and deployment guide](https://github.com/klboke/kkRepo/blob/main/docs/en/build-deployment-guide.md) for updated details.

## Docker / OCI images

Create a Docker proxy, hosted, or group repository in kkRepo and use its repository name in the image reference. kkRepo supports Registry HTTP API V2 routing; with the shared quickstart entry point, the path is `<host>:19090/<repo>/<image>:<tag>`. Docker expects HTTPS for a non-local registry: the upstream quickstart's HTTP-only port `19090` needs a TLS reverse proxy in front for normal Docker use. Do not work around this by disabling TLS verification or enabling an insecure registry outside a disposable isolated lab. Do not assume Docker's `registry-mirrors` setting will map requests to a kkRepo repository path.

For example, assuming a repository named `docker-proxy` is configured:

```bash
docker login kkrepo.example.internal:19090
docker pull kkrepo.example.internal:19090/docker-proxy/library/alpine:3.20
```

For a hosted image, tag and push to the hosted repository path:

```bash
docker tag my-app:1.2.3 kkrepo.example.internal:19090/docker-hosted/team/my-app:1.2.3
docker push kkrepo.example.internal:19090/docker-hosted/team/my-app:1.2.3
```

Repository names (`docker-proxy`, `docker-hosted`) are examples; create them in kkRepo and configure upstream/proxy settings in Admin. Use `https://` and the production TLS hostname when TLS terminates at the reverse proxy. Authenticate with an individual or managed service account, avoid credentials in image names/configuration, and install the approved CA in Docker's trust store if required. See the upstream [Docker / OCI client recipe](https://github.com/klboke/kkRepo/blob/main/docs/en/client-recipes.md#docker--oci).

## npm packages

Set the npm registry for the current project (preferred when only that project should use kkrepo):

```bash
npm config set registry http://kkrepo.example.internal:19090/repository/npm-group/ --location=project
npm config get registry
npm install
```

Alternatively, add a project `.npmrc` file:

```ini
registry=http://kkrepo.example.internal:19090/repository/npm-group/
always-auth=true
```

Use the exact endpoint and authentication instructions from the administrator; `always-auth` may not be required by every repository. Keep access tokens out of committed `.npmrc` files. For token-based authentication, use a user-level or CI secret-managed configuration, for example:

```ini
//kkrepo.example.internal:19090/repository/npm-group/:_authToken=${NPM_TOKEN}
```

Supply `NPM_TOKEN` through the approved secret store/CI environment. For production, use the HTTPS hostname exposed by the TLS reverse proxy. Use `npm-hosted` for publishing (for example `npm publish --registry http://kkrepo.example.internal:19090/repository/npm-hosted/`) and `npm-group` for installs; create and configure these repositories in Admin. Confirm package scopes and lockfile behavior with the team. See the upstream [npm client recipe](https://github.com/klboke/kkRepo/blob/main/docs/en/client-recipes.md#npm).

## Conda packages

Add the internal channel using the exact URL supplied by the administrator:

```bash
conda config --add channels http://kkrepo.example.internal:19090/repository/conda-group/
conda config --set channel_priority strict
conda config --show channels
```

Then install a package, explicitly preferring the internal channel when appropriate:

```bash
conda create -y -n demo-env --override-channels -c http://kkrepo.example.internal:19090/repository/conda-group/ numpy
```

For a project-specific configuration, create or update `.condarc` in the project directory instead of changing the user's global Conda configuration:

```yaml
channels:
  - http://kkrepo.example.internal:19090/repository/conda-group/
channel_priority: strict
show_channel_urls: true
```

For repeatable installs, `--override-channels` ensures this command resolves only from the specified internal channel. Create `conda-group` with `conda-hosted` before `conda-proxy` if private packages should take priority over upstream packages. For private repositories, use a protected `~/.netrc` rather than storing credentials in `.condarc`. Use the production HTTPS hostname in production; do not disable TLS validation. See the upstream [Conda client recipe](https://github.com/klboke/kkRepo/blob/main/docs/en/client-recipes.md#conda).

## Ubuntu APT packages

kkRepo implements APT/Debian repositories; it is not itself a generic HTTP forward proxy. Create an `apt-hosted` repository for internally published packages or an `apt-proxy` repository for an upstream Debian/Ubuntu archive. The current format matrix supports APT hosted and proxy repositories, but not APT group repositories. Confirm the distribution/suite, component, and key settings in the repository configuration before adding the client source.

### Configure a signed internal Ubuntu mirror

Download the public signing key for the configured hosted repository over kkRepo, then install it into a dedicated keyring. Replace the sample repository name with the actual `apt-hosted` repository. Obtain/verify the expected key fingerprint with the administrator; do not use `apt-key` or bypass signature checking.

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl --fail --show-error --user "$KKREPO_USER" \
    -o /tmp/kkrepo-apt.asc \
    http://kkrepo.example.internal:19090/repository/apt-hosted/gpg.key
sudo install -m 0644 /tmp/kkrepo-apt.asc /etc/apt/keyrings/kkrepo-apt.asc
rm -f /tmp/kkrepo-apt.asc
```

Create `/etc/apt/sources.list.d/kkrepo.list`. Replace the repository name, suite, and component with values configured in kkRepo (the example uses `stable main`):

```text
deb [signed-by=/etc/apt/keyrings/kkrepo-apt.asc] http://kkrepo.example.internal:19090/repository/apt-hosted stable main
```

Keep repository credentials out of the source URL. For an authenticated repository, create `/etc/apt/auth.conf.d/kkrepo.conf`:

```text
machine kkrepo.example.internal:19090/repository/apt-hosted/
login <username>
password <password-or-token>
```

Protect the credentials file and update/install:

```bash
sudo chmod 0600 /etc/apt/auth.conf.d/kkrepo.conf
sudo apt-get update
sudo apt-get install -y <package-name>
```

Use the production HTTPS hostname in production. For `apt-proxy`, use the upstream's expected suite/components and its configured signing behavior/key rather than assuming it shares the hosted repository key. Only `apt-hosted` accepts package uploads; `apt-proxy` is read-only. See the upstream [APT/Debian client recipe](https://github.com/klboke/kkRepo/blob/main/docs/en/client-recipes.md#apt--debian).

## Verification and troubleshooting

1. Check name resolution and HTTP(S) connectivity to the configured endpoint; use HTTPS in production.
2. Confirm the client is using the intended registry/channel/source (`docker info`, `npm config get registry`, `conda config --show channels`, or `apt-cache policy`).
3. If an artifact is missing, ask the kkrepo administrator to verify its upstream/cache policy, synchronization status, and access permissions; do not route around the controlled repository from a restricted client.
4. For TLS errors, confirm the host clock and approved CA trust chain. Do not turn off TLS or package-signature validation.
5. For authentication failures, verify repository permissions and use the organization's supported credential helper or secret store.

## Advantages and disadvantages

### Advantages

- **Controlled egress:** clients can retrieve approved artifacts without having direct Internet access.
- **Faster and more reliable builds:** cached or locally hosted artifacts reduce repeated external downloads and upstream outages' impact.
- **Central policy and auditability:** administrators can allowlist upstreams, manage access, log downloads, and support vulnerability/license review workflows.
- **Reproducibility:** pinned and retained artifacts can make builds more consistent, provided retention and immutability policies are configured.
- **Reduced external dependency:** internal builds can continue using cached/hosted artifacts during temporary Internet or vendor outages.

### Disadvantages and operational costs

- **Service dependency:** an outage, storage issue, or DNS/TLS problem at kkrepo can block installs and builds unless resilient replicas or a documented recovery path exist.
- **Maintenance overhead:** repositories require storage, backups, upgrades, monitoring, access management, certificate renewal, and upstream synchronization.
- **Cache staleness and gaps:** new versions may not be available until fetched/synchronized, and cache eviction or incomplete mirrors can cause misses.
- **Upstream coverage limitations:** not every registry feature, distribution, platform, or package format is necessarily supported by the chosen repository product.
- **Security is not automatic:** a proxy/cache alone does not guarantee that artifacts are safe. Signing verification, scanning, provenance, approval, and retention policies still need to be designed and operated.
- **Configuration complexity:** clients have different URL, authentication, TLS, and repository-signing mechanisms; incorrect configuration can expose credentials or unintentionally use public sources.
- **Storage and bandwidth costs:** retaining container layers and package versions can consume significant capacity and require cleanup/retention policies.

## Operational recommendations

- Prefer HTTPS, least-privilege read-only client credentials, managed CA trust, and repository-side audit logs.
- Restrict upstream egress to required registry hosts and repository synchronization services; keep ordinary development/build hosts off direct Internet egress.
- Separate proxy/cache repositories from curated hosted repositories when approval or release promotion is required.
- Define retention, cleanup, backup/restore, availability, incident response, and ownership before relying on kkrepo for production builds.
- Pin dependency versions and container image digests where reproducibility matters; retain the corresponding artifacts according to policy.
- Treat downloaded files not served by kkrepo as untrusted until they pass the organization's staging, scanning, checksum, and approval process.
