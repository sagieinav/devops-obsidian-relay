# devops-obsidian-relay

Self-hosted real-time collaboration server for Obsidian ([EVC Team Relay](https://github.com/entire-vc/evc-team-relay)), provisioned with Ansible and run like a small production service.

> **Status:** MVP live since December 2026. Two people edit three shared vault folders live through this server. Next: off-site backups, monitoring and CI/CD.

## What it does

One command on a laptop turns a blank Ubuntu VPS into a running Team Relay server:

```bash
ansible-playbook site.yml
```

The playbook hardens the host, installs Docker, deploys the pinned Team Relay stack behind Caddy with automatic TLS, and fails the run unless the service is healthy and running the expected version. Nothing is configured on the server by hand.

## Architecture

```mermaid
flowchart LR
  A["Obsidian client"] -->|"wss + https"| C
  B["Obsidian client"] -->|"wss + https"| C
  subgraph VPS["Oracle Cloud ARM VPS (Ubuntu 24.04)"]
    C["Caddy :443 (Let's Encrypt)"] --> R["relay-server (Yjs CRDT sync)"]
    C --> CP["control-plane (users, shares, tokens)"]
    CP --> PG[("Postgres")]
    R --> M[("MinIO (docs + attachments)")]
  end
  L["Laptop: ansible-playbook"] -.->|ssh| VPS
```

- **Host:** Oracle Cloud Always Free, `VM.Standard.A1.Flex` (1 OCPU, 6 GB, arm64).
- **DNS:** DuckDNS. The bare domain serves the relay WebSocket, `cp.` the control plane; the DuckDNS wildcard covers subdomains.
- **Exposed ports:** 22, 80, 443 only. Every other service stays on the internal Docker network.

## Roles

| Role | What it does |
| --- | --- |
| `base` | Removes the Oracle image's iptables REJECT rules and lets `ufw` own the firewall (22/80/443 in, deny the rest); SSH drop-in (no root, keys only), validated with `sshd -t` before restart; unattended security upgrades with a 04:00 auto-reboot |
| `docker` | Docker Engine and the Compose plugin from Docker's apt repo |
| `relay` | Clones Team Relay at a pinned tag, renders `.env` and `relay.toml` from one set of variables, pulls the published images for that version, starts the stack, waits for `/health`, and asserts the running control-plane image is the pinned one |

The `relay` role follows the [official install guide](https://github.com/entire-vc/evc-team-relay/blob/main/docs/installation.md) step for step, so the guide doubles as a map of the role.

## Repository layout

```text
ansible.cfg              inventory path, vault password prompt
site.yml                 one play: base, docker, relay
requirements.yml         collections: community.docker, community.general, ansible.posix
inventory/
  hosts.yml              group relay, host obs-relay (no IP)
  hosts.local.yml        the real address (gitignored, create it yourself)
group_vars/all/
  vars.yml               domain, pinned version
  vault.yml              secrets, encrypted with Ansible Vault
roles/
  base/  docker/  relay/
```

## Running it

Requirements: Ansible on the control machine (built and tested with 2.22), SSH key access to the host as `ubuntu`, the vault password.

1. Install the collections:

   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

2. Create `inventory/hosts.local.yml` with the server address:

   ```yaml
   all:
     children:
       relay:
         hosts:
           obs-relay:
             ansible_host: 203.0.113.10
   ```

3. Run the playbook (it prompts for the vault password):

   ```bash
   ansible-playbook site.yml
   ```

4. Log in once at `https://cp.<domain>/admin-ui/` as the bootstrap admin and create the users. Accounts are app data, not server config, so they are not managed by Ansible.

## Secrets

Every secret lives in `group_vars/all/vault.yml`, encrypted. Templates read the `vault_*` variables directly, so a value that appears in several places (the Postgres password inside `DATABASE_URL`, the MinIO credentials in both `.env` and `relay.toml`) comes from one source and can't drift. No IP address, password or email is stored in plain text in git.

## How a run proves the service works

- `/health` on the control plane must answer 200 within 5 minutes, checked from the laptop through Caddy, so DNS, TLS and routing are covered too.
- The running control-plane container's image ID must equal the ID of the pinned image. Upstream's `/version` endpoint reports a constant API version, not the release, so the image ID is the reliable proof.
- Verified on the live server: `failed=0`, 13 containers up at about 1.2 GiB RAM, valid TLS on both hosts, `nmap` shows only 22/80/443, and a live sync test (text both ways, offline merge, rename, image) passed between two users.

## Upgrading

Database migrations run on startup and can't be undone. Before changing `relay_image_version`: stop the stack, copy `/opt/evc-team-relay/infra/data` off the server, then change the version and re-run. Rollback is that copy plus the old version.

## Known limits (MVP)

- **Backups are local only.** Upstream's daily `pg_dump` sits on the same disk, and MinIO data has no backup yet. Off-site backups are the first production task.
- **Docker-published ports bypass `ufw`.** Only Caddy publishes ports, so this is safe today, but it must stay that way.
- **Oracle's metadata-service REJECT rules** are removed with the image's iptables rules and will be restored through `ufw`'s `before.rules`.

## Roadmap

- [x] MVP: hardened VPS, TLS, pinned Team Relay stack, live folder sharing
- [ ] Off-site backups (Postgres and MinIO) with a restore drill that is actually run
- [ ] Monitoring and alerts: uptime, Grafana from the relay's Prometheus metrics, stale-backup alert
- [ ] CI/CD: `ansible-lint` and `yamllint` on every push, deploy from GitHub Actions
- [ ] Runbook: deploy, restore, upgrade, rotate secrets
