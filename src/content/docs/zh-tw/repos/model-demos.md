---
title: model-demos
description: 三件測試 AI 模型能力的 3D 網頁作品，放在同一個 repo，共用一個首頁。
repo: workingyuanyuan/model-demos
appliesTo: main 分支的 commit bed719f。這個專案沒有任何已標記的發行版。
caveat: 專案沒有 LICENSE 檔案。iPhone 18 Pro 拆解中，內部零件的深度位置與厚度屬於推估值，零件規格來自單一拆解影片。
effectiveDate: 2026-12-29
lastVerified: 2026-12-29
sources:
  - title: README.md at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/README.md
  - title: demos/the-ninth-shop/README.md at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/demos/the-ninth-shop/README.md
  - title: demos/iphone-18-pro-teardown/README.md at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/demos/iphone-18-pro-teardown/README.md
  - title: demos/beyblade-physics-lab/README.md at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/demos/beyblade-physics-lab/README.md
  - title: demos/beyblade-physics-lab/RESEARCH.md at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/demos/beyblade-physics-lab/RESEARCH.md
  - title: build.mjs at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/build.mjs
  - title: .github/workflows/pages.yml at commit bed719f
    url: https://github.com/workingyuanyuan/model-demos/blob/bed719f0f1ff6ad2cf0f70b900bde433d48c0aff/.github/workflows/pages.yml
---

## 作品

| 作品 | 模型 | 首次提交 | 內容 |
| --- | --- | --- | --- |
| [The Ninth Shop](https://yuanaruru.com/model-demos/the-ninth-shop/) | GPT-6.3 Astra 主導，與其他 AI 代理協作 | 2026-12-17 | 雨後東京商店街裡的第一人稱懸疑探索遊戲 |
| [iPhone 18 Pro 拆解](https://yuanaruru.com/model-demos/iphone-18-pro-teardown/) | Claude Opus 5.5 | 2026-11-12 | 互動拆解手機，有 18 個可拆的編號零件 |
| [戰鬥陀螺實驗室](https://yuanaruru.com/model-demos/beyblade-physics-lab/) | GPT-5.6 Sol | 2026-11-21 | 可換零件、可對撞的陀螺工作台 |

## 事實

| 欄位 | 內容 |
| --- | --- |
| 類型 | 以 three.js 建置的靜態網頁，一件作品一個資料夾 |
| 線上網站 | <https://yuanaruru.com/model-demos/> |
| 授權 | 沒有 LICENSE 檔案，GitHub 未偵測到授權。三件作品都使用的 three.js 採 MIT 授權 |
| 部署 | 推送至 `main` 會透過 GitHub Actions 建置所有作品並部署 |
| 介面語言 | 繁體中文 |
| 併入自 | `the-ninth-shop`、`iphone-18-pro-teardown`、`beyblade-physics-lab`，都保留提交紀錄 |
| 發行版 | 無 |

## 建置

```bash
git clone https://github.com/workingyuanyuan/model-demos.git
cd model-demos
node build.mjs
```

產出是 `_site/` 裡的靜態網站。部署使用 Node.js 24。

| 資料夾 | 指令 | 結果 |
| --- | --- | --- |
| `demos/the-ninth-shop` | 先 `npm ci`，再 `npm run dev` | 開發伺服器 |
| `demos/the-ninth-shop` | `npm run build` | 靜態網站，以及單檔離線版 `dist/Ameagari.html` |
| `demos/iphone-18-pro-teardown` | 先 `npm install`，再 `npm run dev` | 於 `http://localhost:5173` 啟動開發伺服器 |
| `demos/iphone-18-pro-teardown` | `npm test` | 執行組裝邏輯與零件資料的單元測試 |
| `demos/beyblade-physics-lab` | 無 | 直接開啟 `index.html`，可離線使用 |
| `demos/beyblade-physics-lab` | 先 `npm ci`，再 `npm test` | 執行物理回歸測試 |

## The Ninth Shop

- 玩家從唱片行出發，沿商店街走到河岸。老商店街有八間店可以走進去，謎題是第九間在哪裡。
- 後來的新章在公車道加了三間店，兩個原作結局仍然保留。
- 建議使用支援硬體加速的桌面版 Chrome，並戴上耳機。
- 操作：滑鼠環視、WASD 移動、Shift 奔跑、空白鍵跳躍、E 互動、H 翻看圖卡。觸控裝置可拖曳移動與環視，並有螢幕按鈕。

## iPhone 18 Pro 拆解

- 只有外露的零件可以拆下，被阻擋的零件會顯示擋住它的零件。
- 引導模式依照 WekiHome 拆解影片的順序進行，影片是 <https://youtu.be/BLKegH19KGI>，日期 2026-09-20。
- 模型外觀依據 Apple 尺寸圖，內部零件由拆解畫面量測。
- 視角：自由環繞、四個預設角度、零件特寫、X 光與爆炸圖滑桿。

## 戰鬥陀螺實驗室

- 三種刀刃配置與三種軸尖可以搭配，分解圖會拆開陀螺的三層構造。
- 對戰時可為雙方設定發射轉速、傾角與旋轉方向，並以正常速度或慢動作播放。
- 模擬採用 SI 單位與固定步進，包含接觸衝量與停止判定。
- 質量與係數是這件作品的設計值，並非市售產品的實測值。

## 目錄結構

```text
demos/
  the-ninth-shop/          Source, demo.json and cover.jpg
  iphone-18-pro-teardown/  Source, demo.json and cover.jpg
  beyblade-physics-lab/    Source, demo.json and cover.jpg
site/template.html         Template of the shared home page
build.mjs                  Builds the demos and the home page into _site/
```
