---
type: Architecture Decision
title: FrameCue 靜態 WebMCP 字幕編輯與匯出
description: 以瀏覽器內狀態、WebMCP 工具與 SRT 下載匯出組成不需後端的 FrameCue 最小工作流。
tags: [webmcp, framecue, subtitle, srt, github-pages, static-site]
status: stable
generated:
  by: codex/gpt-5
  at: 2026-09-10T04:24:23Z
sources:
  - id: framecue-readme
    resource: https://github.com/daubas/framecue-astra/blob/feature/webmcp/README.md
    title: FrameCue Astra README
  - id: framecue-agent-mvp
    resource: https://github.com/daubas/framecue-astra/blob/feature/webmcp/docs/framecue-agent-mvp.md
    title: User Agent × FrameCue WebMCP 最小 MVP
  - id: chrome-webmcp
    resource: https://developer.chrome.com/docs/ai/webmcp
    title: Chrome WebMCP 文件
  - id: github-pages
    resource: https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages
    title: What is GitHub Pages?
---

# 決策

FrameCue 的最小字幕工作流可以部署在 GitHub Pages 這類靜態主機上。使用者載入一份 SRT，字幕狀態留在瀏覽器內；User Agent 透過 [WebMCP](../concepts/webmcp.md) 提出文字修改；使用者在頁面確認後，按下匯出按鈕下載新的 SRT。

這個工作流不需要後端。GitHub Pages 提供靜態 HTML、CSS 與 JavaScript；WebMCP 工具則在瀏覽器頁面中註冊與執行。[^github-pages][^chrome-webmcp]

# 執行模型

| 工作 | 執行位置 | 說明 |
|---|---|---|
| 載入 SRT | 瀏覽器 | 使用者選取檔案，頁面解析內容 |
| 目前字幕狀態 | 瀏覽器 | 保存原始內容與目前草稿 |
| Agent 修改 | 瀏覽器 | WebMCP tool 呼叫應用程式狀態 |
| 人工確認 | 瀏覽器 | 使用者決定是否接受修改 |
| 匯出 SRT | 瀏覽器 | 產生下載檔，不寫回網站 |
| 後端 | 不需要 | MVP 不保存伺服器狀態 |

# 使用者與 Agent 分工

SRT 是此次工作的事實來源。Agent 可以讀取字幕並提出文字修改，但不直接確認、發布或覆蓋原始檔案。使用者按下匯出按鈕後，結果才交付到使用者的電腦。這延續 [人與 Agent 的協作模式](../concepts/human-agent-collaboration.md)。

# 靜態部署的邊界

這個版本不包含：

- 寫回 GitHub repository。
- 跨裝置、跨使用者的保存與同步。
- 私有 SRT、影片或審閱資料的伺服器端保存。
- 本機 `review-share` 資料夾或 Node `/review/` 路由。

若要永久保存、登入、多人協作、伺服器端處理或共享結果，再增加後端或雲端儲存。僅在瀏覽器內即時修改並下載 SRT 時，增加後端是非必要複雜度。

# 部署定位

- GH Pages：公開的 FrameCue WebMCP demo 與測試版。
- 本機或伺服器：完整 review workspace、私有素材與持久化工作流。

WebMCP 目前仍受瀏覽器支援、啟用方式、origin isolation 與 `tools` Permissions Policy 影響；靜態主機可承載頁面，但部署後仍需在支援 WebMCP 的瀏覽器中驗證工具是否可見。[^chrome-webmcp]

[^framecue-readme]: FrameCue Astra README，描述 SRT 匯入、文字修訂與字幕 SRT 匯出流程。
[^framecue-agent-mvp]: FrameCue WebMCP MVP，描述 SRT 作為事實來源及使用者保留最後確認權。
[^chrome-webmcp]: Chrome WebMCP 文件，描述頁面內工具、瀏覽器支援與安全條件。
[^github-pages]: GitHub Pages 文件，描述其提供靜態 HTML、CSS 與 JavaScript 的託管模型。
