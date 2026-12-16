# minio-mirror

Unmodified mirror of the last community MinIO images, used only by [Projekt-Manager](https://github.com/Projekt-Manager-Org/Projekt-Manager)'s dev stack and CI. Upstream is archived and its images are gone from Docker Hub and quay.io — see [ADR-0003](https://github.com/Projekt-Manager-Org/Projekt-Manager/blob/main/docs/adr/0003-deployment-infrastructure-vps-docker-compose-github-actions.md).

Not used by Projekt-Manager's `main` since 2026-12-16: its dev stack and CI moved to Silo, a maintained MinIO fork ([ADR-0022 § Amendments](https://github.com/Projekt-Manager-Org/Projekt-Manager/blob/main/docs/adr/0022-binary-storage-b2-compliance-object-lock.md#amendments)). Kept as a fallback should Silo's images disappear, and for older commits, which still pull these images.

**Do not delete** this repo, its release, or the packages below: they are the last published copy.

## Images

| Package | Tag | Digest (amd64, = upstream) | Source commit |
| --- | --- | --- | --- |
| [`ghcr.io/projekt-manager-org/minio`](https://github.com/orgs/Projekt-Manager-Org/packages/container/package/minio) | `RELEASE.2025-09-07T16-13-09Z` | `sha256:a1a8bd4ac40ad7881a245bab97323e18f971e4d4cba2c2007ec1bedd21cbaba2` | [`minio/minio@07c3a429`](https://github.com/minio/minio/tree/RELEASE.2025-09-07T16-13-09Z) |
| [`ghcr.io/projekt-manager-org/mc`](https://github.com/orgs/Projekt-Manager-Org/packages/container/package/mc) | `RELEASE.2025-08-13T08-35-41Z` | `sha256:eb4ea9884b77704230e2423e9004d2fa738dc272876b9cc41a297d29443b8780` | [`minio/mc@7394ce0d`](https://github.com/minio/mc/tree/RELEASE.2025-08-13T08-35-41Z) |

Each binary's `--version` reports the commit above.

## Source and licenses

- **MinIO server and client** — AGPL-3.0 ([LICENSE](LICENSE)), © MinIO, Inc. Corresponding source: the [`source` release](../../releases/tag/source) of this repo (tag archives of the commits above, with `SHA256SUMS`), mirrored in case upstream disappears.
- **Base image** — Red Hat UBI 9 micro, redistributable under the [UBI EULA](https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI). Source for its packages: `registry.access.redhat.com/ubi9/ubi-micro:9.6-1754467928-source`.

License and credits files also ship inside each image under `/licenses/`.
