# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A Docker image that runs a [MeshCentral](https://meshcentral.com/) agent in a container, built in
two flavours from one Dockerfile: a **probe** carrying network diagnostics tools (the default, and
what the unsuffixed tags point at) and a **slim** agent-only image (`-slim` tags). There is no
application source code; the deliverable is:

- `Dockerfile` — two targets. `slim` is `debian:trixie-slim` plus `wget`/`curl`/`ca-certificates`,
  `WORKDIR /meshagent`, `entrypoint.sh` as ENTRYPOINT; `tools` builds on it and adds the
  diagnostics packages. `tools` is last, so a bare `docker build .` produces the probe.
- `entrypoint.sh` — the entire runtime logic (see below). Identical in both targets.
- `tools-smoke.sh` — proves every tool in the `tools` target is present and can exec. Shipped in
  the image (operators can run it) and run by CI before publishing.
- `docker-compose.sample.yml` (probe) and `docker-compose.slim.sample.yml` (agent only) — the
  example deployments users copy; they and the README's snippets must stay in sync.
- `.github/workflows/docker-build.yml` — shellcheck, then a build matrix over both targets,
  the tools smoke test, then push to GHCR.
- `CHANGELOG.md` — one entry per manual release, naming the image tags it published. Add the entry
  with the changes it records. Automatic Debian releases record their digests on GitHub Releases.
- `.gitattributes` — `* text=auto eol=lf`. Not cosmetic: with `core.autocrlf=true` a Windows clone
  checks the scripts out as CRLF, `docker build` bakes `#!/bin/sh\r` into the image, and the
  container dies with `exec /entrypoint.sh: no such file or directory`. Do not remove it.
- `.dockerignore` — an allowlist: `*` followed by `!entrypoint.sh` and `!tools-smoke.sh`. The
  Dockerfile COPYs those two files and nothing else, so anything else in the tree is context the
  daemon does not need. If a third file ever has to reach the image, re-include it here in the same
  commit that adds the COPY, or the build fails with a missing file.

## Runtime behaviour (entrypoint.sh)

The agent binary is **not** in the image. It is installed at first container start:

1. Require `MESH_SERVER_URL` and `MESH_GROUP_ID`; each missing one exits 1 with a message naming it.
   `MESH_SERVER_URL` must be `https://` (the installer runs as root) and loses a trailing slash.
2. If `/meshagent/.installed` exists (and the binary with it), skip installation. This is why the
   deployment mounts a volume at `/meshagent` — it makes the install a one-off and is the only state
   the image has. A volume from an older image (binary, `.msh` and `.db`, no marker) gets the marker
   and is not reinstalled. Anything else — including a leftover binary from a failed install — is
   installed again, with `meshagent.db` copied aside first and put back afterwards.
3. Otherwise download `${MESH_SERVER_URL}/meshagents?script=1` with `curl --proto =https
   --proto-redir =https` (not wget, which follows https→http redirects) to `meshinstall.sh.part`, move it
   into place, run it with the server URL and group ID, and remove it. Then verify the binary and
   `.msh` are non-empty and write the marker. Do not trust the installer's exit status: upstream's
   `meshinstall-linux.sh` exits 0 when its downloads fail, after `wget -O` has already created an
   empty `meshagent`.
4. `exec "$AGENT_BIN"` so the agent is PID 1 and receives signals directly.

Install and upgrade semantics belong in this script; there is nowhere else for them to go. Every
failure path goes through `fail()` so the container dies with a cause rather than a stack of
`set -e` silence.

## State contract

`/meshagent` holds everything: the binary, `meshagent.msh` (server URL and group) and
`meshagent.db` — the node certificate, i.e. the device's identity on the server. The installer
downloads into the working directory and the agent runs from there, which is what keeps state in
the volume; do not change `WORKDIR`, and do not `cd` in `entrypoint.sh`, or the identity moves into
the container layer and every recreate produces a duplicate device. Step 2's skip is keyed on the
`.installed` marker, which is written only after a verified install; once it is there, a missing
`.msh` or `.db` produces a warning rather than a silent re-registration.

The volume is only half the identity contract. The agent derives its NodeID from the container's
MAC address, which Docker regenerates on every start, so it resets the NodeID *inside* a preserved
`meshagent.db` — verified 2026-08-27 against the `NodeID will reset, MAC Address Mismatch` line in
`/meshagent/meshagent.log`. Both compose samples therefore pin `mac_address`, and `check_mac()`
records the address in `/meshagent/.container-mac` and warns when it moves. Persistence and a fixed
MAC are two separate prerequisites; do not let the docs imply either one suffices.

Note MeshCentral's installer also runs `./meshagent -fullinstall`, which copies the agent to a
system path and tries to register a service — both useless in a container. See the open issue on
bypassing the installer.

## Build, run, test

No build system beyond Docker itself. Verify changes by building and running:

```sh
docker build -t docker-meshcentral-agent .                       # the probe (target: tools)
docker build --target slim -t docker-meshcentral-agent:slim .    # the agent alone

docker run --rm -v ./meshagent-data:/meshagent \
  -e MESH_SERVER_URL="https://your-meshcentral-server.com" \
  -e MESH_GROUP_ID="your-group-id" \
  docker-meshcentral-agent

docker run --rm --entrypoint /tools-smoke.sh docker-meshcentral-agent
```

`entrypoint.sh` and `tools-smoke.sh` are `#!/bin/sh` (POSIX, not bash) — CI runs
`shellcheck --shell=sh` on both and fails the build before anything is pushed, so run it locally
after editing.

There is no test suite for the agent path — it needs a real MeshCentral server. The tools *are*
tested: `tools-smoke.sh` checks each binary with `command -v` and then execs it, failing only on
126/127. Exit status is otherwise ignored, because several of these tools exit non-zero for
`--version`. Add a `check` line whenever you add a package; that file is the list CI enforces.

## Image composition

Three things about the Dockerfile that look like oversights but are not:

- **The multi-stage split is about purpose, not size.** `tools` builds *on* `slim` rather than
  copying out of it, so nothing is discarded and both images share every layer of the agent. The
  size-saving kind of multi-stage was measured and rejected (2026-08-26, amd64, `docker images`):
  base `debian:trixie-slim` 75.0 MB, the agent image 98.6 MB, and a variant copying only the
  binaries and their libraries 93.4 MB — with both `wget` and `curl` failing to start for want of
  transitive libraries. Nothing is compiled here and all three packages are runtime dependencies of
  the first-start install, so a builder stage has nothing to discard. Do not re-open that without
  new evidence. Current sizes (2026-08-27, `du -sx` inside the container, so not comparable to the
  figures above): `slim` 100 MB, `tools` 221 MB.
- **`bind9-dnsutils`, not `dnsutils`.** In trixie `dnsutils` is a transitional package: apt
  installs it happily and no `dig` appears. This class of failure is exactly what `tools-smoke.sh`
  exists to catch, and it will catch the next one on a base bump.
- **`curl` is not redundant with `wget`.** MeshCentral's `meshinstall-linux.sh` downloads with
  `wget … || curl …`; curl is its fallback path. Removing it breaks installs whenever wget fails.

## Publishing

The build and publishing workflow has these jobs:

- `plan` (read-only) lints the scripts and decides the **channel** and the tag names, once for both
  targets.
- `build` (read-only, matrix) builds each target with `load: true`, runs `tools-smoke.sh` in the
  probe, and fills the GHA cache.
- `publish` (`packages: write`, matrix) runs only when the channel is not `none`, in the GitHub
  environment of the same name, and pushes as a cache hit on `build`. Each target reports the digest
  it actually pushed.
- `compare-stable` compares the installed Debian package names and versions of those exact images
  with the corresponding Stable images. It also reruns the tools smoke test against the published
  digest. The weekly run performs this comparison. Manual dispatch on `main` can enable it with
  `check_stable`.
- `release-stable` runs after a successful weekly comparison with package changes. It tags the tested
  digests with the run's UTC date and ID, creates the GitHub release, then moves both Stable tags.

Pull requests therefore never get a token that can write packages. `build` and `publish` run once per
matrix target, and the matrix `suffix` is appended to each tag: `''` for `tools`, `-slim` for
`slim`. **The unsuffixed tags are the probe** — deployments follow `:stable` and get the tools.

Release tags are dates — `YYYYMMDD`, or `YYYYMMDD.N` for a second release the same day — and the
image tag is `$GITHUB_REF_NAME` verbatim, not `date +%Y%m%d`. Those were previously independent,
which meant re-running an old release's workflow stamped today onto an old commit, and two releases
in one day silently overwrote each other. A tag on `main` in any other shape now fails the step
with an `::error::` rather than publishing. No semantic versions: nothing here has an API to break.

| Channel | Event | Tags (probe / slim) |
|---|---|---|
| `release` | Date tag whose commit is an ancestor of `origin/main` | `:<tag>`, `:stable` / `:<tag>-slim`, `:stable-slim` |
| `latest` | Push to `main`, weekly schedule (Mon 04:17 UTC), dispatch on `main` | `:sha-<12>`, `:latest` / `:sha-<12>-slim`, `:latest-slim` |
| `preview` | Push to (or dispatch on) any other branch | `:sha-<12>` / `:sha-<12>-slim` |
| `none` | Pull request; tag not on `main` (plus a `::warning::`) | nothing pushed |

`plan` depends on `fetch-depth: 0` on its checkout (the ancestry test needs real history). Tag names
travel to `publish` as a space-separated output and are expanded there with the suffix, which
reaches the script through `env:` rather than being interpolated mid-script. The `release`
environment covers Stable publishing from manual tags and the weekly package update. Only `main`
publishes `:latest`. Main and tag runs share a queue to serialize both publishers.

`publish` rebuilds with the same inputs and only `cache-from`, so it is a cache hit on what `build`
tested. If the cache was evicted in between it rebuilds from scratch within the same ISO week, so
the result can differ only by a same-week Debian update. The two targets use separate cache scopes so
they do not evict each other.

The environments are where enforcement lives, and they are repository settings, not code:
`release` can allow date tags and `main`, and may require a reviewer. The `latest` environment can
allow only `main`. GitHub creates a missing environment unprotected on first use. Note the limit: anyone
who can push a branch can edit the workflow on it and drop the environment, so the environments
gate the honest path; only a registry credential that the `GITHUB_TOKEN` does not hold would close
that.

Every action is on a major that runs on **Node 24**, the runner default. Do not pin any back to a
Node 20 major; the runner warns and will eventually refuse. Actions are pinned by full commit SHA
with the version in a trailing comment, because `publish`'s token can replace published images;
`.github/dependabot.yml` updates the pins weekly. Keep both the SHA and the comment when editing.

Package freshness comes from rebuilding. `plan` emits `apt_refresh` as the ISO week for regular
builds and a unique run-and-attempt key for releases. Both the build and publish jobs use the same
value as the `APT_REFRESH` build argument. A new key invalidates the cached apt layers, and the
slim stage runs `apt-get upgrade` to refresh base-image packages. The weekly schedule refreshes
`:latest` even when nobody pushes, and release builds refresh packages even within the same week.

Base image: `trixie` is Debian 13, current stable. Check
[docker-library/official-images](https://github.com/docker-library/official-images/blob/master/library/debian)
before bumping — the tag carrying `latest` there is the current stable.

## History

`main` was rebuilt from scratch as an orphan branch and force-pushed over the original history, so
it shares no ancestry with the repository's first commits. Nothing predating that rebuild is
reachable from a branch.

## Documentation contract

`entrypoint.sh` is the source of truth for the environment variables — keep the README's
Configuration table, the README's compose snippets, `docker-compose.sample.yml` and
`docker-compose.slim.sample.yml` in agreement with it.

Both samples set `hostname:`, and the README's Naming section explains why. This is deployment
advice rather than image behaviour: the agent reports its hostname on every connect and MeshCentral
renames the device to match (`meshagent.js`, the `computer name` change path), so a container
without a fixed hostname is renamed to a fresh random string on every recreate. It does *not*
produce a second device — the identity is the public-key fingerprint of the certificate in
`meshagent.db`.

There are three distinct failure modes and the docs must keep them apart, because conflating them
sends people to delete volumes that are fine:

| Symptom | Cause | Fix |
|---|---|---|
| Device keeps getting renamed | no fixed `hostname:` | set `hostname:` |
| Duplicate device, volume was empty | volume not persisted | mount `/meshagent` |
| Duplicate device, volume intact | MAC changes each start | set `mac_address:` |

`tools-smoke.sh` is the source of truth for what the probe contains — keep the README's Variants
table in agreement with it. Adding a package means touching the Dockerfile, `tools-smoke.sh` and
that table together.

`CHANGELOG.md` records manual releases. Automatic Debian releases have their own GitHub release
notes. The README links to both.

## Operational note

`MESH_GROUP_ID` values contain `$` characters. In a compose file each must be written `$$` (or
backslash-escaped when passed from a shell), or the value is silently mangled into a broken group
ID and the agent never appears on the server.
