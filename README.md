# momo-packs · 默墨公開簽章文案包

Ed25519-signed static content packs and manifest distribution for **Momo (默墨)** — a deterministic, ink-wash BaZi reading app with **zero runtime AI**.  
**默墨（八字水墨解析 App）** 的公開簽章文案包發布庫：採確定性排盤與預寫文案庫，**執行時零 AI**。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/images/cover-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./docs/images/cover-light.png">
    <img src="./docs/images/cover-light.png" alt="momo-packs — signed content packs for Momo" width="100%">
  </picture>
</p>

## App Preview (Demo Data Only) · 實機畫面預覽（示範資料）

<p align="center">
  <img src="./docs/images/screen-home.jpg" alt="Momo home screen" width="28%">
  <img src="./docs/images/screen-report.jpg" alt="Momo reading report view" width="28%">
  <img src="./docs/images/screen-chart.jpg" alt="Momo four-pillar chart using demo birth date 1990/05/15" width="28%">
</p>

<sub>*All screenshots use a placeholder demo profile (`1990/05/15 14:30`). Companion iOS app **默墨** status: `in review`（審查中）。*</sub>

## Pack Contents (`packs/`) · 文案包結構

- `manifest.json` — version index, pack list, key ID, and per-pack SHA-256 digests（版本清單、金鑰 ID 與各包雜湊值）
- `manifest.json.sig` — detached Ed25519 signature over the manifest（清單簽章）
- `public_key.txt` — verification public key pinned by the client app（驗證用公鑰）
- Compressed bundles (`*.json.gz`): `core`, `daymaster`, `elements`, `interactions`, `patterns`, `tengods`, `advice`

## Verification & Update Flow · 驗證與更新流程

1. Client fetches `packs/manifest.json` and `packs/manifest.json.sig`（App 啟動時抓取清單與簽章）.
2. Verifies the **Ed25519 signature** (`keyId` + `public_key.txt`)（驗簽確保來源可信）.
3. Checks each bundle's **SHA-256** digest and downloads only changed `*.json.gz` files（只下載有變動的文案包）.

Publishing pipeline · 發布流程（from private authoring source）:

```text
approved review → allowlist → build_packs.py → verify_packs.py → publish to packs/
```

## Links & Privacy · 連結與隱私

- **Privacy Policy · 隱私權政策**: [privacy.html](https://jimmy77733.github.io/momo-packs/privacy.html)
- **Author · 作者**: [Jimmy](https://github.com/jimmy77733)

## License · 授權

See [LICENSE](./LICENSE) for repository licensing terms（詳見 LICENSE）.
