# Changelog

Releases are dated, not numbered: the git tag is `YYYYMMDD` — or `YYYYMMDD.N` for a second release
on the same day — and the image carries that tag verbatim alongside `:stable`. There is no semantic
version, because nothing here has an API to break; what matters about a release is when it was cut
and what moved.

Each entry names the image tags it published. `:stable` and `:latest` move; the dated and `sha-`
tags are what to pin and roll back to. They are only rebuilt when their workflow runs again — the
weekly rebuild refreshes `main`'s `sha-` tag — so pin by digest for a build that can never change.

## 20261218

Published `:20261218`, `:stable`, `:20261218-slim`, `:stable-slim`.

Both images were rebuilt with current Debian 13 packages. Release builds now refresh apt packages
even if the weekly build has already run.

### Changed

- Dependabot pull requests are squash-merged after the required Docker checks pass.
- `.dockerignore` is now an allowlist — `*`, then the two files the Dockerfile actually COPYs —
  instead of a list of things to leave out that had to be extended by hand and had already fallen
  behind: `docker-compose.slim.sample.yml`, `.gitattributes` and `.dockerignore` itself were being
  uploaded as build context. No effect on the published images; a COPY, not the context, decides
  what they contain.

## 20261028

Published `:20261028`, `:stable`, `:20261028-slim`, `:stable-slim`.

A security and maintenance release. The images are rebuilt on current Debian 13.7 packages; the
20260827.1 images carried fixed CRITICAL CVEs. **A deployment with an `http://` `MESH_SERVER_URL`
stops starting** — see Security below.

### Fixed

- A failed or interrupted install is no longer mistaken for a finished one. Upstream's installer
  exits 0 even when its downloads fail and leaves an empty `meshagent` behind; the container then
  skipped installation on every restart and never got an agent. `entrypoint.sh` now writes
  `/meshagent/.installed` only after the binary and `meshagent.msh` are verified, installs again
  otherwise, and keeps `meshagent.db` across the reinstall. Existing volumes that already hold
  `meshagent.db` are adopted without reinstalling.

### Security

- `:latest` now follows `main` only. Other branches publish just `:sha-<commit>`; until now any
  branch push moved `:latest`, and at the time of this change it pointed at an unmerged branch.
- The workflow is split into `plan`, `build` and `publish`. Only `publish` holds `packages: write`,
  so pull requests and the build itself run with a read-only token. `publish` runs in a GitHub
  environment per channel (`release`, `latest`, `preview`), which the repository settings can
  restrict to date tags and `main`.
- The probe sample no longer adds `NET_ADMIN`; it is commented out as an explicit opt-in. Tested:
  `tcpdump` in promiscuous mode, `arping` and `nmap -sS` all work with Docker's default `NET_RAW`.
  `NET_ADMIN` only grants changing routes, interfaces and firewall — with `network_mode: host`, the
  host's. Remove it from existing deployments unless you need exactly that.
- `MESH_SERVER_URL` must be `https://`. The installer it serves runs as root, and over plain HTTP
  anyone on the path could replace it. **A deployment with an `http://` URL stops starting** —
  switch it to the server's HTTPS address.
- The installer is downloaded with `curl --proto-redir =https` instead of `wget`, which silently
  followed an `https://` → `http://` redirect. A trailing slash on `MESH_SERVER_URL` is now stripped.
- The image runs `apt-get upgrade` at build time, so packages that come with the base image
  (perl-base, gzip, libssl, …) are as current as the ones installed on top. The 20260827.1 images
  carried fixed CRITICAL CVEs in perl-base and socat for this reason.
- CI rebuilds `main` every Monday and moves `:latest`; the cached apt layers are invalidated by an
  ISO-week build argument, so a rebuild cannot replay an old cache.
- Release tags are matched in full (`YYYYMMDD` or `YYYYMMDD.N`). The old pattern accepted
  `20261028.1-slim`, whose probe image would have overwritten the slim image of that name.
- Workflow actions are pinned by commit SHA, the checkout no longer keeps the token in
  `.git/config`, and runs on the same ref are serialised so `:latest` cannot land on an older
  build. Dependabot now keeps the action pins current.

### Added

- `entrypoint.sh` records the container's MAC address in `/meshagent/.container-mac` and warns when
  it differs from the previous start. The agent derives its NodeID from the MAC, so a MAC that
  moves resets the identity *inside* a preserved `meshagent.db` — the volume survives and the
  device still re-registers. The warning names the cause before the agent's own
  `NodeID will reset, MAC Address Mismatch` line does.

### Changed

- Both compose samples pin `mac_address`, and the README's Persistence section is now explicit that
  a persistent volume and a fixed MAC are two separate prerequisites, either of which alone leaves
  duplicate devices behind. Verified 2026-08-27: after pinning, the MAC change itself caused one
  final reset and the next restart logged none.

- Both compose samples set `hostname:`, and the README gains a Naming section explaining that it
  has to stay fixed. Without it Docker assigns a new random hostname on every recreate and
  MeshCentral renames the device to match on the agent's next connect. This is distinct from losing
  `meshagent.db`, which is what actually produces a *second* device.

## 20260827.1

Published `:20260827.1`, `:stable`, `:20260827.1-slim`, `:stable-slim`.

The image splits into two variants built from one Dockerfile, and **the unsuffixed tags change
meaning**: they are now a probe carrying network diagnostics tools. The agent-only image continues
unchanged under `-slim`.

### Added

- A `tools` build target adding ~25 network diagnostics tools, so MeshCentral's remote terminal
  lands somewhere you can actually work from: `ping` `arping` `fping` `traceroute` `tracepath`
  `mtr`, `dig` `nslookup` `host`, `ip` `ss` `ethtool` `lsof` `ps`, `nc` `nmap` `iperf3` `socat`
  `tcpdump`, `openssl` `smbclient` `ldapsearch` `whois`, `jq` `less` `vi`.
- `tools-smoke.sh`, which runs every one of those tools and fails if one is missing or cannot
  start. CI runs it against the built image before publishing, and it ships inside the image:
  `docker run --rm --entrypoint /tools-smoke.sh <image>`.
- `docker-compose.slim.sample.yml`, the agent-only deployment on `:stable-slim`.
- `.gitattributes` pinning the working tree to LF.

### Changed

- `:stable`, `:latest`, the dated tags and the `sha-` tags now point at the probe. The agent-only
  image moves to `:stable-slim`, `:latest-slim`, `:<date>-slim` and `:sha-<commit>-slim`.
- `docker-compose.sample.yml` deploys the probe, with `cap_add: [NET_ADMIN]` for `tcpdump` and a
  commented `network_mode: host` for watching the host's own interfaces.
- Release tags are dates rather than semantic versions, and the workflow now takes the image tag
  from the git tag name instead of the build date. The two were previously independent: re-running
  an old release's workflow would have stamped today's date onto an old commit, and two releases in
  one day would have overwritten each other. A tag on `main` that is not a date now fails the build
  rather than publishing under a surprising name.
- `dnsutils` is `bind9-dnsutils` — in Debian 13 the old name is a transitional package that
  installs cleanly and leaves no `dig` behind. This is the class of failure `tools-smoke.sh` exists
  to catch.

### Fixed

- A Windows clone produced a broken image. With `core.autocrlf=true` and no `.gitattributes`,
  `entrypoint.sh` was checked out as CRLF, `docker build` baked `#!/bin/sh\r` into the image, and
  the container died at start with `exec /entrypoint.sh: no such file or directory` — naming the
  file it had just failed to run.

### Upgrading

Deployments following `:stable` move from the agent to the probe on their next pull, and become
about 120 MB larger. Nothing else changes: both variants install the agent identically and share
the same volume contract, so the device keeps its identity across the switch. To stay on the agent
alone, repin to `:stable-slim`.

## 20260827

Published `:20260827`, `:stable`. Cut as `v1.0.0`, the only semantic version this project ever
had; that tag was retired when releases moved to dates, so this entry has no git tag of its own and
the `:20260827` image is the artefact it left behind.

First release of the rebuilt image.

### Added

- Debian 13 (trixie) base with `wget`, `curl` and `ca-certificates`.
- `entrypoint.sh`: installs the MeshCentral agent from your own server on first start, keeps it in
  the `/meshagent` volume, and `exec`s it as PID 1 so `docker stop` reaches it directly. Every
  failure path names its cause — a missing variable, an unreachable server, an installer that
  produced no binary.
- A warning when the volume survived but `meshagent.db` or `meshagent.msh` did not, rather than
  silently re-registering as a new device.
- `docker-compose.sample.yml`, MIT licence, and a build that lints the entrypoint before
  publishing anything.
