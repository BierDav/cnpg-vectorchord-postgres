# This fork

`patched` is the image the shared CloudNativePG cluster runs:
CloudNativePG's PostgreSQL 18 operand on Debian trixie with VectorChord and
TimescaleDB (community edition, TSL included), built by `Dockerfile.custom` and
published as
`ghcr.io/bierdav/cnpg-vectorchord-postgres:<pg>-vchord<vchord>-ts<timescaledb>-custom.<n>`
(also `:<pg>-vchord<vchord>-ts<timescaledb>`, which moves with every rebuild).
Images before TimescaleDB were tagged `<pg>-vchord<vchord>[-custom.<n>]`. The platform (`selfhosted-platform`,
`manifests/postgres/cluster.yaml`) pins it by digest and pre-pulls it on every
node (`charts/image-preload`).

Upstream, [tensorchord/cloudnative-vectorchord](https://github.com/tensorchord/cloudnative-vectorchord),
builds bookworm images for every PostgreSQL major from `versions.yaml`. This
fork changes none of upstream's files; it adds its own build.

## Keeping up with upstream

[fork-kit](https://github.com/BierDav/fork-kit) merges upstream `main` into
`patched` through one sync pull request. The sync runs centrally, from
BierDav/fork-kit's `sync-forks.yml`, with the fork-kit App; this repository
holds no App key. `.github/workflows/fork-kit.yml` is only the guard, which
sets the required `fork-kit/hold` status. Upstream's own `docker.yml` is
disabled here: it publishes to tensorchord's registries.

## Versions are pinned here

`Dockerfile.custom` pins the trixie base by digest, VectorChord by version
and checksum, and TimescaleDB by release tag and commit. It does not follow
upstream's `versions.yaml`; the build prints a notice when upstream builds
newer versions. To upgrade:

- PostgreSQL minor: change the `FROM` tag and digest. TimescaleDB is compiled
  in a build stage against the headers of exactly the minor the base has
  installed (`postgresql-server-dev-18` from PGDG's archive), so it follows
  without further changes. Timescale's own trixie packages are built per
  minor and depend on that minor or newer, which is why they are not used.
- VectorChord: change `VECTORCHORD_VERSION` and both checksums (from the
  release's `.deb` files). After the new image runs, `ALTER EXTENSION vchord
  UPDATE;` in the Photos database, and check the Gallery server supports
  that version first.
- TimescaleDB: change `TIMESCALEDB_VERSION` and `TIMESCALEDB_COMMIT` (the
  commit the release tag points to). After the new image runs, connect with
  `psql -X` and run `ALTER EXTENSION timescaledb UPDATE;` as the first command
  in every database that has the extension. Until then those databases ask
  for the previous version's library, which the new image no longer ships.

Every push to `patched` builds both architectures, tests them (user 26, a
fresh cluster with `vchord` and `timescaledb` preloaded, both extensions created
at the pinned versions, a `vchordrq` index, a compressed hypertable), publishes the multi-arch image and creates
a GitHub release. Pull requests into `patched` build and test only.

## Repository settings this relies on

- **A ruleset on `patched`:** a pull request and the checks `build (amd64)`,
  `build (arm64)` and `fork-kit/hold`; no force pushes or deletion.
  Repository admins may bypass it.
- **Auto-merge** and merge commits are allowed.
- The `cnpg-vectorchord-postgres` package on GHCR is public: the nodes pull it
  without credentials.
