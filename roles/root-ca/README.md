# Ansible Role: root-ca

Puts the root CA for the proxy's `*.internal` certificates in `root_ca_dir` (`root.crt`, `root.key`). Included by
the `caddy` and `nginx` roles, so both proxies sign with the same root and devices only trust it once.

## Role Variables

- `root_ca_dir` directory for the pair (required).
- `root_ca_group` group that reads the directory and `root.crt`, i.e. the proxy's service group (required).
- `root_ca_key_group` group that reads `root.key` (default: `root`); Caddy signs as its own user, so it passes
  `caddy`.
- `root_ca_cert` / `root_ca_key` pinned PEM pair, so a rebuilt proxy keeps the root devices trust. Undefined
  generates one on first run (a rebuilt host gets a new one, and every device has to re-trust it).

Changes notify the `Root CA changed` handler topic, which the proxy roles listen on; a caller without a listener
fails the play.

## Name constraints

A generated root only signs names under `internal`, `home.arpa` and `lan`, and no IP addresses, so a stolen key
can't impersonate other sites. A pinned root keeps whatever constraints it was created with. Generate a pinned pair
with the same constraints:

```sh
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -days 3650 \
  -keyout root.key -out root.crt -subj "/CN=Homelab Root CA" \
  -addext "basicConstraints=critical,CA:TRUE,pathlen:1" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -addext "nameConstraints=critical,permitted;DNS:internal,permitted;DNS:home.arpa,permitted;DNS:lan,excluded;IP:0.0.0.0/0.0.0.0,excluded;IP:0:0:0:0:0:0:0:0/0:0:0:0:0:0:0:0"
```

`pathlen:1` leaves room for Caddy's intermediate. Names outside the constraints (e.g. a public `cgit_hostname`)
only work where nothing verifies the certificate, like a Cloudflare tunnel with `noTLSVerify`.
