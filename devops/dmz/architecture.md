# Controlled Internet Access for Development Servers

## System architecture

```mermaid
flowchart LR
    Internet((Public Internet))

    subgraph DMZ[DMZ — controlled egress and artifact services]
        Egress[Outbound web proxy / firewall policy\nAllowlisted destinations, ports, and logging]
        Sync[Repository sync / remote-cache process]
        Repo[kkrepo\nDocker images · Conda packages · npm packages\nNode.js installers and other approved artifacts]
        Jump[Download jump host\nApproved wget/curl downloads]
        Staging[Quarantine / staging area\nMalware scan · checksum · approval]

        Sync -->|Populate cache / hosted repositories| Repo
        Jump -->|Import downloaded files| Staging
        Staging -->|Approved artifacts only| Repo
    end

    subgraph Trusted[Trusted network — development and build servers]
        Dev[Development servers]
        Build[Build / CI servers]
    end

    Sync -->|Approved upstream requests| Egress
    Jump -->|Approved outbound downloads| Egress
    Egress -->|Outbound only through policy| Internet
    Dev -->|Registry and package requests| Repo
    Build -->|Registry and package requests| Repo

    Dev -. no direct Internet route .-> Internet
    Build -. no direct Internet route .-> Internet
```

## Traffic boundaries

- Development and build servers retrieve Docker images, Conda packages, npm packages, Node.js installers, and other approved development artifacts from **kkrepo**. They have no direct Internet route.
- **kkrepo** serves internal clients and obtains upstream content through a controlled, logged, allowlisted egress path. Configure it as a proxy/cache or populate hosted repositories through an approved synchronization process.
- For resources that are not available in kkrepo, an authorized operator uses the **download jump host** to retrieve them. Files are scanned, checksummed, and approved in staging before being imported into kkrepo for consumption by internal servers.
- Firewall policy should deny unsolicited inbound connections and direct Internet egress from trusted servers. Permit only the required client-to-kkrepo protocols and narrowly scoped DMZ egress.
- The jump host is a controlled download/import path, not a general-purpose proxy or a route that lets development servers access the Internet.
