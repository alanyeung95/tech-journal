# Download Jump-Host Setup and Usage

The jump host is the restricted server used to download approved artifacts that cannot be fetched by kkRepo. It must not provide general Internet access to development or build servers.

```mermaid
flowchart LR
    Admin[Administrator] -->|SSH + MFA| Jump[Jump host]
    Jump -->|Allowlisted HTTP/HTTPS| Proxy[Controlled egress proxy]
    Proxy --> Internet((Approved sources))
    Jump -->|Artifact + checksum| Staging[Quarantine/staging]
    Staging -->|Malware, signature, approval| Repo[kkRepo]
    Repo --> Dev[Development/build servers]
```

## Server setup

Use a minimal supported Ubuntu LTS installation. Start with:

```bash
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install -y openssh-server ufw curl wget ca-certificates gnupg rsync
```

Create a dedicated operator account:

```bash
sudo useradd -m -s /bin/bash jumpadmin
sudo passwd -l jumpadmin
```

Install the user's SSH public key through the organization's approved process.

### Hardening

Create `/etc/ssh/sshd_config.d/99-jump-host.conf`:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowTcpForwarding no
AllowAgentForwarding no
GatewayPorts no
PermitTunnel no
AllowGroups jumpadmin
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
```

Apply the SSH configuration:

```bash
sudo sshd -t
sudo systemctl enable --now ssh
sudo systemctl restart ssh
```

Configure the firewall with only the approved management subnet, outbound proxy, and staging host:

```bash
sudo ufw default deny incoming
sudo ufw default deny routed
sudo ufw default deny outgoing

sudo ufw allow in from 10.50.10.0/24 to any port 22 proto tcp
sudo ufw allow out to 10.50.20.10 port 3128 proto tcp
sudo ufw allow out to 10.50.30.10 port 22 proto tcp

sudo ufw enable
sudo ufw status verbose
```

Replace these example addresses with the real management network, proxy, and staging server.

Disable routing on the host:

```bash
sudo tee /etc/sysctl.d/99-jump-host.conf >/dev/null <<'EOF'
net.ipv4.ip_forward = 0
net.ipv6.conf.all.forwarding = 0
EOF
sudo sysctl --system
```

## Download directories

Create restricted quarantine directories:

```bash
sudo install -d -m 0750 -o root -g jumpadmin /srv/download/incoming
sudo install -d -m 0750 -o root -g jumpadmin /srv/download/approved
sudo install -d -m 0750 -o root -g jumpadmin /srv/download/rejected
sudo install -d -m 0750 -o root -g jumpadmin /srv/download/manifests
```

Keep downloaded files separate from `/` or `/var`. Mount a dedicated filesystem at `/srv/download` if necessary.

Every download needs a change or request ID. Record the source URL, package coordinate, version or digest, destination repository, requester, approver, and download timestamp.

## Download usage

Set the optional approved proxy for the current session:

```bash
export HTTP_PROXY=http://10.50.20.10:3128
export HTTPS_PROXY=http://10.50.20.10:3128
export NO_PROXY=localhost,127.0.0.1,10.0.0.0/8
```

Download a file with HTTPS and create a checksum manifest:

```bash
REQUEST_ID=CHG-1234
SOURCE_URL='https://vendor.example/software-1.2.3.tar.gz'
OUT=/srv/download/incoming/$REQUEST_ID

mkdir -m 0700 -p "$OUT"
cd "$OUT"
curl --fail --location --show-error --proto '=https' --remote-name "$SOURCE_URL"
sha256sum * | tee SHA256SUMS
```

Download and save a Docker image when this is explicitly approved:

```bash
sudo apt-get install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker jumpadmin

docker pull vendor.example/team/app:1.2.3
docker save -o /srv/download/incoming/CHG-1234/app-1.2.3.tar \
  vendor.example/team/app:1.2.3
sha256sum /srv/download/incoming/CHG-1234/app-1.2.3.tar
```

Download an npm package:

```bash
mkdir -p /srv/download/incoming/CHG-1234/npm
cd /srv/download/incoming/CHG-1234/npm
npm pack @scope/package@1.2.3
sha256sum *.tgz
```

Download an APT package:

```bash
mkdir -p /srv/download/incoming/CHG-1234/apt
cd /srv/download/incoming/CHG-1234/apt
curl --fail --location --remote-name \
  https://vendor.example/pool/demo-package_1.2.3-1_amd64.deb
sha256sum *.deb
```

Do not execute downloaded scripts, installers, package builders, or container images on the jump host unless it is an explicitly isolated validation task.

## Transfer and approval

Send files and their checksum manifest to the staging server:

```bash
rsync -avP -e "ssh -i ~/.ssh/staging_key -o IdentitiesOnly=yes" \
  /srv/download/incoming/CHG-1234/ \
  transfer@staging.example.internal:/srv/quarantine/CHG-1234/
```

On staging, verify:

1. the file set matches `SHA256SUMS`;
2. the SHA-256 hashes match;
3. vendor signatures or upstream hashes are valid;
4. malware and vulnerability scans pass;
5. archives contain no unsafe paths or unexpected executables;
6. an authorized approver approves the artifact;
7. the artifact is imported into the matching hosted kkRepo repository.

Move only approved artifacts to `/srv/download/approved`. Keep failed artifacts in `/srv/download/rejected` and delete them according to retention policy.

## kkRepo import

Run imports from staging with a dedicated, least-privilege account.

Raw file:

```bash
curl --fail --show-error --upload-file software-1.2.3.tar.gz \
  --user "$KKREPO_USER:$KKREPO_PASSWORD" \
  https://kkrepo.example.internal/repository/raw-hosted/releases/software-1.2.3.tar.gz
```

Docker image:

```bash
docker load -i app-1.2.3.tar
docker tag vendor.example/team/app:1.2.3 \
  kkrepo.example.internal/docker-hosted/team/app:1.2.3
docker login kkrepo.example.internal
docker push kkrepo.example.internal/docker-hosted/team/app:1.2.3
```

npm package:

```bash
npm publish package-1.2.3.tgz \
  --registry https://kkrepo.example.internal/repository/npm-hosted/
```

APT package:

```bash
curl --fail --show-error \
  --user "$KKREPO_USER:$KKREPO_PASSWORD" \
  --header 'Content-Type: multipart/form-data' \
  --data-binary @demo-package_1.2.3-1_amd64.deb \
  https://kkrepo.example.internal/repository/apt-hosted/
```

Use HTTPS and the production kkRepo hostname. Do not expose the quickstart's plain HTTP port 19090 outside the isolated local trial network.

## Audit and maintenance

Record at least:

- SSH logins and sudo use;
- request/change ID;
- source and destination;
- SHA-256 checksums and file sizes;
- scan and signature results;
- approver and approval time;
- staging transfer and kkRepo import result.

Monitor disk usage, SSH failures, firewall denies, proxy availability, pending quarantine items, and OS security updates.

If compromise is suspected: block the host at the firewall, revoke SSH and staging credentials, isolate downloaded files, preserve audit logs, and rebuild the host from a trusted image.
