# EB Enterprise 官網鏡像（中文版）

`https://ccconan.github.io/eb-site-mirror/`

## 結構
- `index.html` — 官網首頁（英文原文；右下角「中文」掣切換全站中文）
- `<slug>/index.html` × 77 — 每個官網路頁一個資料夾，路徑與官網 `ebenterprise.co/<slug>/` 一致
- `_assets/` — 圖片、CSS、字體等靜態資源（`.nojekyll` 已加，底線開頭資料夾不會被 Jekyll 忽略）

## 說明
- 全站 5,533 條英文原文已配中文翻譯，切換狀態用 `?lang=zh` 或右下角按鈕。
- 已加 `noindex`，唔會被搜尋引擎收錄。
- 頁面路徑刻意保持與官網一致，朋友用 `/i-shape-mini/` 這類路徑可直接打開。
