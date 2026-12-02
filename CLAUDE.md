# arch-int-vpn (fork of binhex/arch-int-vpn)

VPN layer (OpenVPN/WireGuard, PIA port forwarding, iptables kill switch, privoxy, microsocks) for the DelugeVPN fork chain.

## Changes vs upstream (binhex/arch-int-vpn @ d0b109e)

- Dockerfile: `FROM ghcr.io/dazzxxx/arch-base:latest`; `image.source` label points at this fork.
- README.md: fork notice added at the top (credits binhex, links his archive
  announcement); replaces binhex's retirement warning.
- Workflows: binhex's release/manual workflows removed; replaced by `build.yml`.
- **Fix 1** (commit a00ab8c), `run/local/tools.sh` `resolve_vpn_endpoints()` and
  `run/root/openvpn.sh`: OpenVPN was given the IPs of PIA helper hosts
  (`www.privateinternetaccess.com`, `piaproxy.net`, `serverlist.piaservers.net`,
  Cloudflare 104.18.x / 104.19.x / 172.64.x) as `--remote` servers and timed out.
  - New `VPN_REMOTE_SERVER_IP_LIST` = IPs of the user's `VPN_REMOTE_SERVER`
    entries only; used for `--remote` options in `add_remote_server_ip()`.
  - `VPN_REMOTE_IP_LIST` unchanged (all IPs incl. helper hosts); still used by
    `iptable.sh` / `iptable-init.sh` allow rules, needed for token/port-forward API calls.
  - `vpn_remote_array` (`/tmp/endpoints`, read by `round_robin_endpoint_ip` in
    `openvpn.sh` and `wireguard.sh`) now stores each host's own IPs instead of the
    cumulative list, and excludes `piaproxy.net` like the other helper hosts.
    Previously a reconnect could point `piaproxy.net` or a second VPN server at
    the wrong IP in `/etc/hosts`.
- **Fix 2** (commit 360cbe0, upstream issue #455), `run/local/tools.sh`
  `pia_port_forward_check()`: PIA .ovpn files use `<region>.privacy.network`,
  the server list API returns `<region>.pvt.site`. The check now compares the
  region prefix (before the first dot) exactly, and logs which API entry matched.

## Code map

- `build/root/install.sh` - build-time install; also generates the runtime
  init that sources `run/root/iptable-init.sh` (calls `resolve_vpn_endpoints`)
  and then `start.sh` -> `openvpn.sh` / `wireguard.sh`. Exported vars from
  `resolve_vpn_endpoints` reach `openvpn.sh` through that same shell.
- `run/local/tools.sh` - shared functions (DNS resolution, PIA token / port forward, round robin).
- `run/root/openvpn.sh`, `wireguard.sh`, `iptable*.sh` - run as root.

## Image chain

All three are forks of binhex's repos (GPL-3; keep `LICENSE` and the
`org.opencontainers.image.authors="binhex"` label). binhex archived his VPN
images; his registry images are removed on 1 March 2027. This fork chain builds
everything into the owner's own registry so nothing depends on `ghcr.io/binhex`.

| Repo (github.com/DazzXXX/...) | Built FROM | Image |
|---|---|---|
| arch-base | `scratch` (downloads Arch bootstrap tarball) | `ghcr.io/dazzxxx/arch-base` |
| arch-int-vpn | `ghcr.io/dazzxxx/arch-base:latest` | `ghcr.io/dazzxxx/arch-int-vpn` |
| arch-delugevpn | `ghcr.io/dazzxxx/arch-int-vpn:latest` | `ghcr.io/dazzxxx/arch-delugevpn` |

Image names on ghcr must be lowercase (`dazzxxx`, not `DazzXXX`).
Only amd64 is built (target: Synology NAS, DSM, kernel 4.4, PIA over OpenVPN
with `STRICT_PORT_FORWARD=yes`). arm64 build paths are left in the scripts but unused.

Remotes in local clones: `origin` = the fork, `upstream` = binhex.

## Build (GitHub Actions)

`.github/workflows/build.yml` (identical in all three repos) replaces binhex's
workflows, which used his reusable templates and secrets and pushed to his
Docker Hub / Quay / GHCR. It:

- runs on `workflow_dispatch` (inputs: `tag`, blank = `YYYYMMDD01`; `latest`,
  default true) and on any tag push;
- builds `linux/amd64` only, with `provenance: false` (plain manifest, for
  Synology's older docker engine);
- pushes `ghcr.io/dazzxxx/<repo>:<tag>` and `:latest` using `GITHUB_TOKEN`;
- passes build args `APPNAME` (repo name minus `arch-`) and `RELEASETAG`
  (the tag; only recorded in `/etc/image-build-info`, any value works).

**Build order: arch-base -> arch-int-vpn -> arch-delugevpn.** Each build pulls
the previous image's `:latest`, so wait for one to finish before starting the
next. There is no automatic chaining (that would need a PAT secret).

Rebuild everything, e.g. to pick up new Arch packages / Deluge / OpenVPN:

```bash
gh workflow run build.yml -R DazzXXX/arch-base       # wait for success
gh workflow run build.yml -R DazzXXX/arch-int-vpn    # wait for success
gh workflow run build.yml -R DazzXXX/arch-delugevpn
gh run watch -R DazzXXX/<repo>                       # follow a run
```

Or push a tag: `git tag 2026120101 && git push origin 2026120101`.

One-time setup (already needed for the first build):
- Actions must be enabled on each fork (GitHub disables them on new forks).
- The ghcr packages should be **public** (package settings -> visibility), so the
  next build in the chain and the NAS can pull without credentials. If kept
  private, each downstream repo needs read access granted in the upstream
  package's settings, and the NAS needs a PAT with `read:packages`.
- Pushing workflow file changes needs a `gh` token with the `workflow` scope
  (`gh auth refresh -s workflow`).

## Known external build-time dependencies (not in the registry)

- `binhex/scripts` (GitHub, master, unpinned): `arch-base` install.sh downloads
  `refresh.sh`, which clones it to `/usr/local/bin/system`; `refresh.sh`,
  `upd.sh`, `github.sh` etc. come from there. Fetched at **build time only**.
  If binhex deletes or breaks that repo, builds fail: fork it and change the
  URL in `arch-base/build/common/root/install.sh` (and `refresh.sh`'s clone URL).
- Arch Linux mirrors (unpinned, so each rebuild gets current packages),
  Yelp/dumb-init releases, rofl0r/microsocks, crates.io (boringtun-cli), 7-zip.org.

## Rules for changes

- Keep patches minimal and reviewable; no behaviour changes beyond the documented ones.
- Run `shellcheck` on changed shell scripts (repo has `.shellcheckrc` in arch-int-vpn);
  compare against upstream's output, which already has warnings.
- Never write PIA credentials into any file, commit or log.
- Syncing with upstream (if binhex ever pushes again): `git fetch upstream &&
  git merge upstream/master`, then re-check the FROM lines and workflows.
