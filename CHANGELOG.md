# Changelog

## 1.0.0 — 2026-06-01

🎉 First public release.

完整版包含：
- 4 層保護架構（Locking / 3-way merge / Broadcast handler / Yjs CRDT）
- Side-channel Presence（在線狀態 + sidebar avatar）
- 6 個歷史災難 + 修法（Fandora M-1 至 M-45）
- 加新 sync feature 前的 7 個必問
- 上線前 stress test checklist

蒸餾來源：
- Fandora IP 財估工具 6 天 93+ commits 實戰
- 從 V4 UI 重構 → V5 multi-user CRDT → 當責系統 → AI 助理
- 涵蓋 M-1（IP 級鎖）、M-3（樂觀鎖+3way merge）、M-13（Yjs CRDT）、M-31（刪除復活）、M-33（災難防護）、M-43/M-45（broadcast 演進）等核心 patterns

未來計劃：
- 加入「v2 跨組織共享」場景補充
- 加入 React / Next.js stack 對應 snippet
- 加入更多 founders 貢獻的災難案例

請於 issue 區提案。
