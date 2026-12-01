# Ansible Distro Configure Playbooks

Ansible roles and playbooks to configure different *nix distros.

## Prerequisite

- [mise][mise] - `mise install` then `uv sync` installs the pinned `ansible-core` / `ansible-lint` / `molecule`.
  Run via `uv run`, e.g. `uv run ansible-playbook site.yml --ask-become-pass`.
- [`git-crypt`][git-crypt] - optional, for encrypted `host_vars/*.yml`. Not using it:
  `rm .gitattributes && cp host_vars/laptop.lan.yml.example host_vars/laptop.lan.yml` (per host).

[mise]: https://mise.jdx.dev/
[git-crypt]: https://github.com/AGWA/git-crypt

## Playbook: distro-install

See [`distro-install`](https://git.sr.ht/~a14m/ansible-distro-install).

## Playbook: distro-configure

Configure SSH login (user/key/port) for `username` in `~/.ssh/config`, then:

```bash
tee ~/.ssh/config << EOF
Host *.lan
  User u53rnam3
  Port 1337
  ForwardAgent yes
  StreamLocalBindUnlink yes
EOF

git clone https://git.sr.ht/~a14m/ansible-distro-configure /opt/distro-configure
cp /opt/distro-configure/host_vars/${HOSTNAME}.lan.yml.example /opt/distro-configure/host_vars/${HOSTNAME}.lan.yml

cd /opt/distro-configure
ansible-galaxy install -r requirements.yml
ansible-playbook site.yml --ask-become-pass --limit ${HOSTNAME}.lan
```

Note: the `vhost` role is delegated to `proxy.home.arpa` (an LXC on `pve-01.lan`); when that host is down (e.g. while
reinstalling the Proxmox node), add `--skip-tags vhost` to skip the vhost configuration.

## Services

`*.home.arpa` resolves straight to a host's own IP - direct, plain HTTP, no vhost. `*.internal` goes through the
central Caddy on `proxy.home.arpa` - no port, self-signed TLS via Caddy's internal CA (`.internal` is IANA-reserved
for this, RFC 9476). Override any `*.internal` name with the role's `*_hostname` var. FQDNs resolve via Pi-hole
(`pihole_dns_hosts` in `host_vars/rpi5.lan.yml`).

### On `rpi5.lan`

| Service | `*.home.arpa` | `*.internal` | Description |
| --- | --- | --- | --- |
| Pi-hole | [`dns.home.arpa`](http://dns.home.arpa:8081/) | [`dns.internal`](https://dns.internal) | DNS filtering and ad blocking |
| WireGuard Portal | [`vpn.home.arpa`](http://vpn.home.arpa:8080/) | [`vpn.internal`](https://vpn.internal) | WireGuard VPN management UI |
| Garage S3 API | [`s3.home.arpa`](http://s3.home.arpa:3900/) | [`s3.internal`](https://s3.internal) | S3-compatible object store API |
| Garage webui | [`s3.home.arpa`](http://s3.home.arpa:3909/) | [`web.s3.internal`](https://web.s3.internal) | Garage admin UI |

### LXC containers on Proxmox VE

Each container runs on the node set by `pve_lxc_node` in its `host_vars`

| Service | `*.home.arpa` | `*.internal` | Description |
| --- | --- | --- | --- |
| Grafana | [`monitor.home.arpa`](http://monitor.home.arpa:3000/) | [`monitor.internal`](https://monitor.internal) | Metrics dashboards |
| Prometheus | [`metrics.home.arpa`](http://metrics.home.arpa:9090/) | [`metrics.internal`](https://metrics.internal) | Metrics collection |
| cgit | [`git.home.arpa`](http://git.home.arpa:3000/) | - | Git browsing and SSH push/clone |
| Radicale | [`caldav.home.arpa`](http://caldav.home.arpa:5232/.web/) | - | CalDAV/CardDAV server |
| Tailscale | `tailscale-01.home.arpa`<br>`tailscale-02.home.arpa` | - | Subnet routers and exit nodes |
| Headscale | `headscale.home.arpa` | - | Tailscale control server |
| Loki | `logs.home.arpa` | - | Log aggregation |
| Wallos | [`subscriptions.home.arpa`](http://subscriptions.home.arpa:8282/) | [`subscriptions.internal`](https://subscriptions.internal) | Subscription tracker |
| CouchDB | `notes.home.arpa` | [`notes.internal`](https://notes.internal) | Obsidian LiveSync backend |
| qBittorrent | `downloads.home.arpa` | [`downloads.internal`](https://downloads.internal) | Torrent client (VPN) |
| Prowlarr | `downloads.home.arpa` | [`search.internal`](https://search.internal) | Indexer manager |
| Sonarr | `media.home.arpa` | [`shows.internal`](https://shows.internal) | TV shows |
| Radarr | `media.home.arpa` | [`movies.internal`](https://movies.internal) | Movies |
| Bazarr | `media.home.arpa` | [`subtitles.internal`](https://subtitles.internal) | Subtitles |
| Jellyfin | `streaming.home.arpa` | [`streaming.internal`](https://streaming.internal) | Media server |
| Seerr | `requests.home.arpa` | [`requests.internal`](https://requests.internal) | Media requests |
| Proxmox VE | [`pve-01.lan`](https://pve-01.lan:8006/)<br>[`pve-02.lan`](https://pve-02.lan:8006/) | - | Hypervisor web UI |

- Tailscale runs one per PVE node (failover), without an HTTP vhost.
- Headscale is public over IPv6, LAN-only on IPv4.
- Loki is queried directly on port 3100.
- qBittorrent is bound to the VPN; Prowlarr and Bazarr serve Sonarr/Radarr.
- The Proxmox VE web UI runs on the nodes themselves.

`cgit_hostname` / `radicale_hostname` can instead be a public domain, for access outside the LAN via the
`cloudflared` tunnel (`cgit_clone_prefix` keeps the LAN clone URL separate).

## Trusting the Internal CA

`*.internal` certs come from Caddy's local CA, so devices warn until they trust it once. The `caddy` role serves
it at `http://proxy.home.arpa/certificate` (plain HTTP - it has to work before anything is trusted). Open that URL
on the device (LAN or via the Tailscale subnet routers) and import it; on macOS an explicit
"Always Trust" is required. Full per-platform steps in `roles/caddy/README.md`.

## Firewall

Every host runs `ufw` (`roles/ufw`), deny-all inbound, with explicit `ufw_rules` per host. **Every host's
`ufw_rules` must include its own `ssh_port` allow entry** - there's no implicit default, and applying the role
without one locks the host out over SSH (recover via `pve-01.lan`'s console for LXCs, physical/BMC console
otherwise). Copy the SSH entry from an existing `host_vars/*.yml`.

Most container admin UIs only allow `proxy.home.arpa` as source. For direct browser access to a locked-down
service, use an SSH local forward instead of widening the rule:

```bash
ssh -L 8080:localhost:5232 caldav.home.arpa   # then open http://localhost:8080/.web/
```

## Special Thanks

- [Jeff Geerling](https://www.jeffgeerling.com/), whose open-source work I learned a **LOT** from.
