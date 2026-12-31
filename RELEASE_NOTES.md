# Release Notes

## NEXT RELEASE

---

## 1.0.1

Maintenance release: no change in the server, only in its CI. The images are built again.

---

## 1.0.0

First numbered release of the fork, based on upstream Tinode v0.25.3.

### Features

- **Message content encrypted at rest** (AES-256-GCM), configured by environment variables: off, a single key, or a ring of keys.
- **Key rotation without downtime**: `tinode-postgres-rekey` brings every message onto the current key, those still in clear included.
- **Multi-arch images** (`amd64`, `arm64`) on Docker Hub.

---
