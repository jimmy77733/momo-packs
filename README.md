# momo-packs · 默墨公開簽章文案包

Ed25519-signed static content packs and manifest distribution for **Momo (默墨)** — a deterministic, ink-wash BaZi reading app with **zero runtime AI**.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/images/cover-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./docs/images/cover-light.png">
    <img src="./docs/images/cover-light.png" alt="momo-packs — signed content packs for Momo" width="100%">
  </picture>
</p>

## App Preview (Demo Data Only)

<p align="center">
  <img src="./docs/images/screen-home.jpg" alt="Momo home screen" width="28%">
  <img src="./docs/images/screen-report.jpg" alt="Momo reading report view" width="28%">
  <img src="./docs/images/screen-chart.jpg" alt="Momo four-pillar chart using demo birth date 1990/05/15" width="28%">
</p>

<sub>*All screenshots use a placeholder demo profile (`1990/05/15 14:30`). Companion iOS app **默墨** status: `in review`.*</sub>

## Pack Contents (`packs/`)

- `manifest.json` — version index, pack list, key ID, and per-pack SHA-256 digests
- `manifest.json.sig` — detached Ed25519 signature over the manifest
- `public_key.txt` — verification public key pinned by the client app
- Compressed content bundles (`*.json.gz`): `core`, `daymaster`, `elements`, `interactions`, `patterns`, `tengods`, `advice`

## Verification & Update Flow

1. Client fetches `packs/manifest.json` and `packs/manifest.json.sig`.
2. Verifies the **Ed25519 signature** (`keyId` + `public_key.txt`).
3. Checks each bundle's **SHA-256** digest and downloads only changed `*.json.gz` files.

Publishing pipeline (from private authoring source):

```text
approved review → allowlist → build_packs.py → verify_packs.py → publish to packs/
```

## Links & Privacy

- **Privacy Policy**: [privacy.html](https://jimmy77733.github.io/momo-packs/privacy.html)
- **Author**: [Jimmy](https://github.com/jimmy77733)

## License

See [LICENSE](./LICENSE) for repository licensing terms.
