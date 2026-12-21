<p align="center">
  <a href="https://github.com/securemyvps/securemyvps">
    <img src="https://raw.githubusercontent.com/securemyvps/securemyvps/main/docs/assets/banner-readme-1280x320.png" alt="SecureMyVPS" width="100%">
  </a>
</p>

# SecureMyVPS

**Guided VPS hardening** with backups and rollback — built on the same checks as **[VpsInspect](https://github.com/vpsinspect/vpsinspect)**.

| You want… | Start here |
|---|---|
| Evidence and score only (no changes) | **[vpsinspect/vpsinspect](https://github.com/vpsinspect/vpsinspect)** — `audit.sh` |
| Plan + hardening guide on the same host | **`harden.sh plan`** or **[securemyvps/securemyvps](https://github.com/securemyvps/securemyvps)** |
| Preview and apply safe fixes | `apply --dry-run` → `apply` / `confirm` / `undo` |

```text
  VpsInspect (sibling)           SecureMyVPS (this org)
  ────────────────────           ──────────────────────
  audit.sh / --guide-only  ──►   harden.sh plan → apply
```

```bash
# After a read-only audit on the same machine:
curl -fsSL https://github.com/securemyvps/securemyvps/releases/latest/download/harden.sh | sudo bash -s -- plan
```

- Website: [securemyvps.com](https://securemyvps.com)
- Latest release: [securemyvps/securemyvps releases](https://github.com/securemyvps/securemyvps/releases)
- Pair with: [VpsInspect](https://github.com/vpsinspect) · [vpsinspect.com](https://vpsinspect.com)

## Security & transparency

- Official releases use immutable `v*` tags, `SHA256SUMS.txt`, and Cosign / build provenance where published.
- CI uses least-privilege tokens and full commit-SHA–pinned actions.
- Report issues privately via **GitHub Private Vulnerability Reporting** ([`SECURITY.md`](https://github.com/securemyvps/.github/blob/main/SECURITY.md)).
