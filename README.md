# multi-user-sync · Claude Code Skill

> **從 0 到 production-grade 多人同編工具的完整實戰手冊。**
>
> 蒸餾自 Fandora 6 天、93+ commits、實戰踩過的 6 大歷史災難。

---

## 這個 Skill 解決什麼

任何想做「**2+ 人即時協作工具**」的非工程師創業者 / vibe coder，都會撞上同一批 sync bugs：

- ❌ 資料覆蓋（A 還沒存完，B save 把 A 吞掉）
- ❌ 刪除復活（A 刪了 X，B 的舊狀態又推回雲端）
- ❌ 新增消失（A 點「+ 新增」，2 秒內被別人 broadcast 蓋掉）
- ❌ 打字丟字（兩人同編 textarea、字元交錯丟失）
- ❌ scroll 跳頂端（別人 save 觸發本地 re-render，user 捲軸歸零）
- ❌ 災難覆蓋（某 edge case 讓「範例 IP」推回雲端，全公司資料蒸發）

這個 Skill 把這 6 個坑 + 對應的修法**全部寫成 Claude 看得懂的 system prompt**。

下次你跟 Claude 說「我要做個多人協作工具」、Claude 會自動 load 這份 + 按 4 層保護架構幫你蓋。

## 4 層保護架構

```
Layer 1：鎖機制（軟提醒誰在編輯）
Layer 2：樂觀鎖 + 3-way merge（資料完整性核心）
Layer 3：Broadcast handler（別人寫完我怎麼接）
Layer 4：Yjs CRDT（textarea 字元級不丟字）
   +
Side-channel：Presence（誰上線、誰在哪）
```

詳見 [SKILL.md](./SKILL.md)。

---

## 如何安裝（給其他 Claude Code 使用者）

### 方式 A：直接 clone 到 user-level skills（推薦）

```bash
# 直接 clone 到對的位置
git clone https://github.com/komashiromomo/multi-user-sync-skill.git \
  ~/.claude/skills/multi-user-sync

# 之後想拿最新版
cd ~/.claude/skills/multi-user-sync && git pull
```

### 方式 B：用 symlink（如果你想放在別處編輯）

```bash
git clone https://github.com/komashiromomo/multi-user-sync-skill.git ~/my-skills/multi-user-sync
ln -s ~/my-skills/multi-user-sync ~/.claude/skills/multi-user-sync
```

### 方式 C：只下載 SKILL.md（不 clone repo）

```bash
mkdir -p ~/.claude/skills/multi-user-sync
curl -L https://raw.githubusercontent.com/komashiromomo/multi-user-sync-skill/main/SKILL.md \
  -o ~/.claude/skills/multi-user-sync/SKILL.md
```

⚠️ 方式 C 拿不到後續更新，建議只用在「先試試看」階段。

---

## 安裝後怎麼用

裝完後**不用做任何事**。下次任何 Claude Code session 提到：

- 「我要做個多人協作工具」
- 「兩個人同時編輯怎麼辦」
- 「即時同步」「conflict」「CRDT」...

Claude 會自動 load 這個 skill、按裡面的規範回答 / 寫 code。

詳細觸發詞清單見 [SKILL.md 的 description 區段](./SKILL.md)。

---

## 適用場景

✅ **適合**：
- 想自己 vibe coding 一個 multi-user app（看板、財估、表單、白板...）
- 非工程師創業者用 Claude Code 蓋產品工具
- 從未做過 realtime sync、不知道從哪開始

❌ **不適合**：
- 單機 / 單用戶 app（用不到）
- 純讀資料、無寫入（看板 / Dashboard 唯讀）
- 寫入有自然 isolation（每個 user 寫自己的 row）

## 技術前提

Skill 內容假設你用：
- **Supabase**（auth + db + realtime + RLS）
- **Vercel**（部署）
- **單一 HTML 檔**（CSS + JS inline，AI 好讀）
- **Yjs**（textarea 字元級 CRDT，可選）

如果你用其他 stack（React + Next + Firebase 之類），核心原則仍適用、但實作 snippet 要自己 port。

---

## 貢獻

歡迎其他創業者 / vibe coders 把自己踩過的 sync 坑寫成 PR：

1. Fork
2. 在 SKILL.md 加新 pattern（用「我撞過 X 災難、root cause Y、修法 Z」結構）
3. 開 PR、附上你的場景說明

不接受純理論討論 — 必須是**實際踩過、有 commit / repo 為證**的教訓。

---

## 範例 implementation

這個 Skill 是從 Fandora 財估工具開發過程蒸餾出來的：

- 6 天 93+ commits 跨 5 月底 - 6 月初
- Multi-user CRDT 同步 + 目標當責系統 + AI 助理
- 開發成本：~$100 USD（Claude API + Anthropic API）vs 傳統委外 3-6 個月 NT$100-250 萬

Repo 是 private 不能直接看，但開發實錄分享文（包含 timeline + 教訓）會公開：
- [TODO: 補完整實錄分享文連結]

---

## License

MIT — 自由用、改、發布。Commercial use OK。

如果這份 skill 救了你的時間，不需要 attribution（但歡迎 star ⭐ 給後人看見）。

---

## 作者

[komashiro@fandora.co](mailto:komashiro@fandora.co) — Fandora Shop CEO、IP 商品授權公司。

非工程師、用 Claude Code 蓋公司內部工具。

歡迎其他創業者交流 vibe coding 經驗。
