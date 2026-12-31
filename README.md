# momo-packs

默墨文案包公開產出：packs/manifest.json + packs/manifest.json.sig + packs/public_key.txt + packs/*.json.gz

App 更新功能實作後，啟動載入時抓 packs/manifest.json，驗 Ed25519 簽章（keyId）與各包 SHA-256，只下載有變的包。

新增文案包流程：私人源頭審核 approved -> 加入白名單 -> build_packs.py -> verify_packs.py -> 發布。
