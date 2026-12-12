<div align="center">

<img src="assets/hero.gif" width="100%" alt="插畫：Jiang 在窗邊的工作桌前寫程式，身旁有幾隻貓和一面掛滿皮革工具的洞洞板"/>

[![Open to Work](https://img.shields.io/badge/Open_to_Work-Frontend-42B883?style=flat-square)](#get-in-touch)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jiang-35495E?style=flat-square)](https://www.linkedin.com/in/wen-qing-jiang-351a04131)
[![Website](https://img.shields.io/badge/Website-viccjiang.com-35495E?style=flat-square&logo=rss&logoColor=white)](https://viccjiang.com/)

</div>

## Who I Am

我是 **Jiang**，前端工程師。

我想走進使用者的實際場景，把需求變成真正有人在用的產品。

平常用 **Vue 3、Nuxt 和 TypeScript** 開發，重視設計細節和使用體驗，也顧到效能、SEO 和無障礙。現在正往後端和雲端延伸（Node.js、PostgreSQL、Docker、AWS），並用 Claude Code 建立 AI Agent 開發流程。

工作之外喜歡皮革手作，享受把一個想法從設計做到成品的過程。

<br />

## What I Bring

- **前端為主，也寫過 API**：主力是 Vue 3、Nuxt 和 TypeScript；也用 Node.js + Express 寫過練習專案的 API，串接時更能理解後端的需求
- **AI Agent 開發流程**：用 Claude Code 的 SubAgent、Skill 和 `/loop`，把 Issue、實作、Code Review、CI 串成自動化流程，關鍵節點保留人工把關
- **前端架構與元件化**：用 Vue 3 `defineCustomElement` 和 Shadow DOM 做可重用的 Web Components，並整合進 Nuxt
- **即時通訊與數據追蹤**：用 SignalR、WebSocket 實作即時資料更新，用 GTM + GA4 設定事件追蹤
- **效能、SEO 與無障礙**：優化載入速度、做好 SEO 設定，並讓網站符合無障礙需求
- **把技術講清楚**：寫部落格、做互動式教學，把複雜的概念整理成別人看得懂的內容

<br />

## Side Projects

下班後動手做的專案，用來練新技術，也把學到的東西做成看得到、用得到的成品。

### 🏨 Luxt Hotel — 飯店訂房網站

用 Nuxt 4 開發的訂房前端，包含前台訂房流程和後台房型管理。

- 房型瀏覽、日期選擇與線上預訂，會員可註冊登入
- 前後台使用不同 layout，route middleware 檢查登入狀態，未登入會導向登入頁
- Pinia 管理狀態並持久化，vee-validate + yup 處理表單驗證
- API 層有完整的 TypeScript 型別，ESLint + Prettier 維持程式碼品質

`Nuxt 4` `Vue 3` `TypeScript` `Tailwind CSS` `Pinia`

🔗 [Demo](https://freyja-frontend-zeta.vercel.app)　📂 [Source](https://github.com/viccjiang/freyja-frontend)

### 🧱 MetaWall — 社群動態牆

前後端分離的社群平台，Nuxt 4 前端串接 Node.js + Express 的 RESTful API。

- 會員註冊登入、個人資料與密碼修改
- 發布貼文、搜尋與排序、按讚、留言、追蹤其他使用者
- ESLint 9 檢查程式碼、`nuxi typecheck` 做型別檢查，Nuxt Image 最佳化圖片

`Nuxt 4` `TypeScript` `Pinia` `Tailwind CSS` `Express`

🔗 [Demo](https://meta-wall-frontend.vercel.app)　📂 [Frontend](https://github.com/viccjiang/meta-wall-frontend)　📂 [Backend](https://github.com/viccjiang/meta_wall)

### 💬 Pulse Workspace — 即時聊天室

用 Nuxt 4 + Nitro 內建 WebSocket（crossws）做的即時聊天室，介面參考 Slack / Discord 的工作區風格。

- 即時訊息廣播、在線人數、加入／離開通知與連線狀態指示
- 連線邏輯集中在 `useChat` composable，前後端共用訊息型別

`Nuxt 4` `WebSocket` `TypeScript` `SCSS`

📂 [Source](https://github.com/viccjiang/websocket_chat_room)

### 🤖 Bloom & Co. — AI Agent 協作開發流程

在既有的花卉電商專案（Express · SQLite · EJS）上，導入一套以 Claude Code 為核心、由 Issue 驅動的 AI 開發流程。

> 🤝 **AI 協作開發**：程式碼由 Claude Code 協助實作；開發流程與 Agent 分工由我規劃，每個 PR 由我審核後合併。

- 設計 4 個 SubAgent 分工：code-reviewer、security-reviewer、test-runner，以及透過 Playwright MCP 操作瀏覽器的 e2e-tester
- `/work-issue` Skill 依 Issue 實作；`/loop` 自動領取 ready 的 Issue、查 CI、修正失敗，卡住時標成 `needs-human` 交給人處理
- 透過 Issue → PR → Review 交付「結帳優惠碼」和「我的訂單篩選與分頁」，並修正 AI Code Review 找出的 5 個問題、補上回歸測試
- GitHub Actions 自動跑單元與整合測試，並禁止 AI 修改驗收測試，守住驗收標準

`Claude Code` `SubAgent` `Skill` `GitHub Actions` `Express` `Vitest`

📂 [Source](https://github.com/viccjiang/AI_advanced_SubAgent)

<details>
<summary>More experiments</summary>

- [JIANGs Daily LAB](https://viccjiang.com/) — 我的個人部落格，用 Hugo 建置，部署在 GitHub Pages 並綁定自訂網域
- 同系列的 AI 協作練習：[Skill](https://github.com/viccjiang/AI_advanced_skill)、[GitHub Actions](https://github.com/viccjiang/AI_advanced_github_action)、[E2E 測試](https://github.com/viccjiang/AI_advanced_e2e)

</details>

<br />

## Skills & Tools

[![Skills](https://skillicons.dev/icons?i=vue,nuxt,ts,js,tailwind,sass,vite,nodejs,express,postgres,docker,aws,git,github)](https://skillicons.dev)

**Proficient**

| 類別 | 項目 |
| --- | --- |
| 前端框架 | Vue 3 · Nuxt · TypeScript · Vite |
| 架構與即時通訊 | Frontend Architecture · Reusable Web Components · SignalR · WebSocket |
| 品質與體驗 | Web Performance · SEO · Accessibility · GTM / GA4 |

**Learning Now 🌱**

| 類別 | 項目 |
| --- | --- |
| AI 輔助開發 | AI-assisted Software Development · Claude Code · Codex · Agent Workflows |
| 後端開發 | Node.js · PostgreSQL |
| 雲端架構 | AWS · Docker |
| 測試與自動化 | Automated Testing · CI/CD |

<br />

## Learning in Public

我習慣把學到的東西整理成文章和教學，部落格是 **[JIANGs Daily LAB](https://viccjiang.com/)**。

**Interactive Guides**

| Guide | What's Inside |
|------|------|
| [Shadow DOM × Vue 3 Web Components × Nuxt 4](https://shadow-dom-learning.vercel.app) | 5 章 13 節，從 Shadow DOM 基礎一路到 Monorepo Web Component 整合 Nuxt 4 |
| [Git Merge & Rebase 學習指南](https://rebase-merge.vercel.app) | 4 章 17 節，從基本觀念到團隊協作時該選哪一個 |

**Recent Posts**

- [AI 時代，工程師的下一步：把自己的價值說清楚](https://viccjiang.com/blog/ai-era-engineer-value/)
- [CSS :is() 是什麼？讓選擇器更簡潔的實用語法](https://viccjiang.com/blog/20260501_css_is_selector/)
- [GTM + GA4 事件追蹤設定](https://viccjiang.com/blog/20260409_gtm_ga_setup/)
- [Claude Code Statusline 實作筆記](https://viccjiang.com/blog/20260405_claude_code_statusline/)

👉 [More on the blog](https://viccjiang.com/blog)

<br />

## Get in Touch

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jiang-42B883?style=flat-square)](https://www.linkedin.com/in/wen-qing-jiang-351a04131)&nbsp;
[![Contact](https://img.shields.io/badge/Contact-viccjiang.com%2Fcontact-35495E?style=flat-square)](https://viccjiang.com/contact)&nbsp;
[![Website](https://img.shields.io/badge/Website-viccjiang.com-35495E?style=flat-square&logo=rss&logoColor=white)](https://viccjiang.com/)&nbsp;
[![Medium](https://img.shields.io/badge/Medium-35495E?style=flat-square&logo=medium&logoColor=white)](https://jiangsdesign.medium.com/)

</div>
