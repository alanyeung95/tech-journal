# KKRepo client setup guide

This guide configures development hosts to retrieve approved artifacts from the internal **kkrepo** service rather than directly from public registries. It covers Docker images, npm packages, Conda packages, and Ubuntu APT packages.

> **Before you begin:** obtain the actual kkrepo URLs, repository names, port numbers, authentication method, and CA certificate from the repository administrator. Values such as `kkrepo.example.internal` and `<repo>` below are examples; replace them with your organization's values. The exact URL layout depends on how kkrepo is implemented (proxy/cache versus hosted repository).

## Prerequisites

- DNS resolves the kkrepo hostname from the client network.
- Firewall rules permit clients to reach only the required kkrepo service ports (prefer HTTPS/443).
- The host trusts the internal TLS issuing CA. Install the CA through the organization's approved process; do not disable certificate verification or mark the registry as insecure to work around certificate errors.
- The repository administrator has enabled the required repository types and upstreams, and granted read access to the client or its service account.
- For an isolated network, the repository must already contain the required package/image or be populated by an approved synchronization/import process.

Example values used below:

| Setting                        | Example                                              |
| ------------------------------ | ---------------------------------------------------- |
| Repository hostname            | `kkrepo.example.internal`                            |
| Docker Hub pull-through mirror | `https://kkrepo.example.internal`                    |
| npm registry                   | `https://kkrepo.example.internal/repository/npm/`    |
| Conda channel                  | `https://kkrepo.example.internal/repository/conda/`  |
| Ubuntu APT mirror              | `https://kkrepo.example.internal/repository/ubuntu/` |

## Docker images

### Configure a Docker Hub pull-through mirror

If kkrepo exposes a Docker Registry-compatible **Docker Hub pull-through cache**, configure the Docker Engine on each Linux client. Merge this setting into the existing daemon configuration instead of overwriting other settings:

```json
{
  "registry-mirrors": ["https://kkrepo.example.internal"]
}
```

Save it as `/etc/docker/daemon.json`, then restart Docker:

```bash
sudo systemctl restart docker
docker info | grep -A3 -i 'Registry Mirrors'
```

Pull and run an image using its normal Docker Hub name:

```bash
docker pull docker.io/library/alpine:3.20
docker run --rm docker.io/library/alpine:3.20 cat /etc/os-release
```

Docker's `registry-mirrors` setting applies to Docker Hub (`docker.io`); it does not automatically redirect images from every registry. For a hosted repository or a registry-specific proxy, use the repository's documented image path, for example:

```bash
docker login kkrepo.example.internal
docker pull kkrepo.example.internal/<docker-repo>/team/app:1.2.3
```

For private repositories, authenticate with an individual or managed service account. Avoid putting passwords in shell history or embedding credentials in image names, Dockerfiles, or source control. Configure the Docker daemon's trusted CA using the organization's certificate-installation procedure if its HTTPS certificate uses a private CA.

## npm packages

Set the npm registry for the current project (preferred when only that project should use kkrepo):

```bash
npm config set registry https://kkrepo.example.internal/repository/npm/ --location=project
npm config get registry
npm install
```

Alternatively, add a project `.npmrc` file:

```ini
registry=https://kkrepo.example.internal/repository/npm/
always-auth=true
```

Use the exact endpoint and authentication instructions from the administrator; `always-auth` may not be required by every repository. Keep access tokens out of committed `.npmrc` files. For token-based authentication, use a user-level or CI secret-managed configuration, for example:

```ini
//kkrepo.example.internal/repository/npm/:_authToken=${NPM_TOKEN}
```

Supply `NPM_TOKEN` through the approved secret store/CI environment. Confirm the lockfile and package scope behavior with the team before changing an existing project's registry configuration.

## Conda packages

Add the internal channel using the exact URL supplied by the administrator:

```bash
conda config --add channels https://kkrepo.example.internal/repository/conda/
conda config --set channel_priority strict
conda config --show channels
```

Then install a package, explicitly preferring the internal channel when appropriate:

```bash
conda install -c https://kkrepo.example.internal/repository/conda/ numpy
```

For a project-specific configuration, create or update `.condarc` in the project directory instead of changing the user's global Conda configuration:

```yaml
channels:
	- https://kkrepo.example.internal/repository/conda/
channel_priority: strict
```

If the organization requires all packages to come from kkrepo, remove or disallow public channels in the effective configuration and have the repository administrator ensure that approved upstream channels are available. Do not disable TLS validation with `ssl_verify: false`; install the approved CA certificate and configure Conda to trust it as required by the platform.

## Ubuntu APT packages

An APT repository mirror and an HTTP proxy are different configurations. Use the repository source configuration when kkrepo publishes a signed Ubuntu mirror/repository. Use the proxy configuration below only when kkrepo explicitly provides an APT-compatible HTTP forward proxy or cache.

### Configure a signed internal Ubuntu mirror

Install the organization's approved repository signing key into a dedicated keyring. Obtain and verify the key through the approved channel; do not use `apt-key` or bypass signature checking.

```bash
sudo install -d -m 0755 /etc/apt/keyrings
sudo install -m 0644 ./kkrepo-archive-keyring.gpg /etc/apt/keyrings/kkrepo-archive-keyring.gpg
```

Create `/etc/apt/sources.list.d/kkrepo.sources` in deb822 format. Replace the URI, suites, components, and keyring filename with the repository administrator's values. This example is for Ubuntu 24.04 LTS (`noble`):

```text
Types: deb
URIs: https://kkrepo.example.internal/repository/ubuntu/
Suites: noble noble-updates noble-security
Components: main restricted universe multiverse
Signed-By: /etc/apt/keyrings/kkrepo-archive-keyring.gpg
```

Disable or remove conflicting public Ubuntu entries only in accordance with the organization's image-management policy. Then refresh package metadata and install packages:

```bash
sudo apt-get update
sudo apt-get install -y curl ca-certificates
```

Use the Ubuntu codename appropriate to the host (`. /etc/os-release && echo "$VERSION_CODENAME"`) and only suites/components actually mirrored by kkrepo. If the repository administrator supplies a repository-specific key fingerprint, verify the key fingerprint before installing it.

### Configure APT to use a forward proxy/cache (only if provided)

If kkrepo is a forward proxy rather than an APT repository endpoint, create `/etc/apt/apt.conf.d/80kkrepo-proxy`:

```text
Acquire::http::Proxy "http://kkrepo.example.internal:3128/";
Acquire::https::Proxy "http://kkrepo.example.internal:3128/";
```

Use the actual proxy protocol and port provided by the administrator. This directs APT's HTTP(S) requests through the proxy; it does **not** make kkrepo an APT package repository and does not replace repository signing. Keep the normal approved APT sources configured, then run:

```bash
sudo apt-get update
sudo apt-get install -y <package-name>
```

Do not configure both modes unless the network/repository design specifically requires it. To remove the proxy setting, remove the drop-in file and run `sudo apt-get update`.

## Verification and troubleshooting

1. Check name resolution and HTTPS connectivity to the configured endpoint.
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
