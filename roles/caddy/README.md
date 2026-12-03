# Ansible Role: caddy

Installs Caddy with an internal CA (`cert_issuer internal`) and imports vhosts from `/etc/caddy/sites/*.caddy`.

## Variables

- `caddy_metrics_port` dedicated `/metrics`-only listener; empty (default) disables it.
- `caddy_acme_email` Let's Encrypt account email for vhosts using a real ACME issuer.
- The internal CA root comes from the `root-ca` role (`root_ca_cert` / `root_ca_key` to pin it).

## CA root certificate

Serves the internal CA root at `http://{{ inventory_hostname }}/certificate` over **plain HTTP** (trust has to
bootstrap before HTTPS works):

- `rewrite * /root.crt` is unconditional, so the sibling `root.key` is never reachable.
- `Content-Type: application/x-x509-ca-cert` + `Content-Disposition: attachment; filename=root.crt` so browsers
  treat it as an installable cert with a `.crt` name (the URL is extensionless).
- Serves the file, not the admin API (`/pki/ca/local/certificates`) - that bundles root+intermediate, which iOS
  can't install as one cert.

## Root CA

The `root-ca` role puts the root in `/etc/ssl/root-ca/` (pinned from `root_ca_cert`/`root_ca_key`, or generated
name-constrained) and the `pki` app points at it. Unpinned, a rebuilt host gets a new root, so every device has to
re-trust it. Intermediate and leaf certs stay in Caddy's storage and are reissued from it. See
`roles/root-ca/README.md` to generate a pinned pair.

## Trusting the root

- **Linux** (system store - curl/wget/Chromium):
  - Arch: `sudo trust anchor --store root.crt`
  - Debian/Ubuntu/Alpine: `sudo cp root.crt /usr/local/share/ca-certificates/ && sudo update-ca-certificates`
  - Fedora/RHEL: `sudo cp root.crt /etc/pki/ca-trust/source/anchors/ && sudo update-ca-trust extract`
- **Firefox** (any OS) uses its own store: Settings -> Certificates -> Authorities -> Import -> trust for websites.
- **macOS**: a plain Keychain import isn't trusted by Chrome/Safari (`ERR_CERT_AUTHORITY_INVALID`); set explicit
  trust: `sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain root.crt`, then
  restart the browser. Homebrew `curl` may pass without this (own CA bundle). With corporate TLS inspection
  (e.g. Netskope) it can still fail - needs an IT steering bypass for `*.internal`.
- **Windows**: `certutil` / Group Policy.
- **Mobile**: install via the browser's profile prompt (iOS: Safari only, then Settings -> General -> About ->
  Certificate Trust Settings -> enable full trust). If nothing prompts, open the file from Files or send it by mail.
