# HKU+Harvard History 全course 自學

**Vault Navigation Hub**

> **目標**：系統性自學 HKU 46 門 + Harvard 101 系列 18 門 + Harvard Fall 2025 32 門 = **共 96 門**歷史課程，並以 **US Military Weapons Project** 為核心應用方向，產出可用的數位歷史作品（StoryMap、網絡圖、時間線等）。
>
> **Owner**：Saba · **Last updated**：2026-06-22 · **Status**：Phase 1 bootcamp 啟動中

---

## 一、目前學習階段

**Phase 1（進行中）**：基礎框架建立

- 目標：**前 8 門核心課**（詳見 `00_大綱/02_Phase1_學習計劃.md`）
- 預計投入：45–59 小時 over 8–10 週
- 下一個里程碑：完成 8 門核心課程 + 至少 4–6 個視覺化輸出

**Phase 2（規劃中）**：主題深化（帝國史、冷戰史、中國近代史、能源/技術史）

**Phase 3（持續）**：項目合成 + 數位輸出（StoryMap + MPhil 申請作品集）

---

## 二、Vault 結構導覽

```
HKU+Harvard_History_全course_自學/
├── README.md                            ← 你而家睇緊呢個（navigation hub）
├── 00_大綱/                              ← 總覽、計劃、模板、哲學、追蹤
│   ├── 01_總覽與學習哲學.md              ← 學習哲學 + 3 鐵律
│   ├── 02_Phase1_學習計劃.md             ← Phase 1 8 門詳細計劃
│   ├── 03_袁騰飛式筆記模板.md            ← 每門課必用嘅筆記模板（YAML frontmatter）
│   ├── 04_US_Military_Weapons_Project_專題說明.md  ← 核心項目 spec + DHGA 搬遷指引
│   ├── 05_全課程列表.md                  ← 96 門 master list（Harvard + HKU）
│   └── 06_課程任務追蹤.md                ← Dataview + Tasks plugin 追蹤器
├── 01_HKU_Courses/                       ← HKU 歷史系課程筆記（待寫）
├── 02_Harvard_Courses/
│   ├── 101_Foundations/                  ← Harvard 18 門基礎課（優先）
│   │   └── GenEd1017_Forced_to_Be_Free.md  ← ✅ 第一份袁騰飛式範例
│   └── Fall_Courses/                     ← Harvard Fall 2025 課程（待寫）
├── 03_袁騰飛講義/                        ← 相關影片筆記與改編（待寫）
├── 04_US_Military_Weapons_Asia/          ← ⭐ 核心項目資料夾（最重要）
│   ├── 01_Timelines/                    ← 時間線 files（待寫）
│   ├── 02_Bases_Networks/               ← Canvas 畫美國在亞太軍事網絡（待寫）
│   ├── 03_Weapons_Tech_Evolution/       ← 武器技術進化（待寫）
│   ├── 04_StoryMaps_Exports/            ← StoryMap 輸出（待寫）
│   └── 05_3D_Models_Ideas/              ← 3D visualization 草稿（待寫）
├── 05_Digital_History_Tools/             ← StoryMap、Canvas 使用方法（待寫）
├── 06_Reading_Notes/                     ← 中英對照筆記存放區（待寫）
└── 07_Outputs_MPhil_Portfolio/           ← 未來作品集（待寫）
```

---

## 三、核心文件快速連結

| 文件 | 用途 | 優先級 |
|------|------|--------|
| `00_大綱/01_總覽與學習哲學.md` | 整體學習哲學 + vault 使用方法 | ★★★★★ |
| `00_大綱/02_Phase1_學習計劃.md` | Phase 1 前 8 門課程詳細計劃 | ★★★★★ |
| `00_大綱/03_袁騰飛式筆記模板.md` | 每門課必用嘅筆記模板 | ★★★★★ |
| `00_大綱/04_US_Military_Weapons_Project_專題說明.md` | 核心項目 spec + DHGA 搬遷指引 | ★★★★★ |
| `00_大綱/05_全課程列表.md` | 完整 96 門課程清單（已標註優先級） | ★★★★ |
| `00_大綱/06_課程任務追蹤.md` | Dataview + Tasks plugin 進度追蹤 | ★★★★ |
| `04_US_Military_Weapons_Asia/` | 所有課程最終應用與輸出 | ★★★★★ |
| `02_Harvard_Courses/101_Foundations/GenEd1017_Forced_to_Be_Free.md` | 第一份袁騰飛式範例筆記（中英對照中性 v2） | ★★★★★ |

---

## 四、US Military Weapons Project（核心項目）

所有課程學習嘅最終目的都係服務呢個項目。

**Project codename**：Grok US Military Weapons Project（美國軍事武器喺亞洲）

**研究問題**：1776–2026 年間，美國軍事技術（由燧發槍到 AI-enabled LAWS）嘅 evolution，點樣影響咗 trans-Pacific 衝突嘅 outcome？

**目前重點方向**：
- 美國由 1898 年開始喺亞洲建立軍事存在嘅演變
- 前進部署（Forward Presence）與基地網絡嘅形成
- 冷戰時期亞洲軍事架構對今日嘅影響
- Profit-driven inertia（4.6.5 章節）嘅 supply chain 結構

**與 DHGA Capstone 嘅關係**：呢個 Project 係 DHGA capstone 嘅延伸 + 重新定位。Phase 1 第 4-6 週會將 DHGA 內容由 `obsidian-vault/dhga-weaponhistory/` 搬入呢個 vault 嘅 `04_US_Military_Weapons_Asia/`，用 `git mv` 保留 history。

**建議輸出類型**：
- StoryMap（多層地圖）
- Canvas 網絡圖（權力結構與基地關係）
- 時間線（關鍵轉折點）
- 結構分析筆記（**中性戰略視角**）

---

## 五、自動化工具（OpenClaw）

已設定 **Weekend History Bootcamp** Skill + Cron：

- **Cron job 名稱**：`Weekend Bootcamp Saturday` + `Weekend Bootcamp Sunday`
- **觸發時間**：每週六 + 每週日 早上 9:00 HKT（即 UTC 01:00）
- **下次觸發**：Saturday 2026-06-27（in 5d）+ Sunday 2026-06-28（in 6d）
- **功能**：自動 trigger agent turn，讀 vault 嘅 Phase 1 plan，推薦 1-2 課、中英對照、4-6hr learning plan、US Military Weapons Project output reminder
- **Delivery**：mode=announce, channel=last（你最後用緊嘅 channel — Telegram）

**Cron job IDs**（for management）：
- Saturday: `327ee7c2-0af6-4247-8c9b-9505d6eda3db`
- Sunday: `8114a8de-dd9d-4fcd-96da-6ecab3141905`

如需調整 cron 時間或 message 內容：`openclaw cron list` 然後 `openclaw cron update <id>`。

---

## 六、使用方法

### 開始學習一門新課
1. 打開 `00_大綱/03_袁騰飛式筆記模板.md`
2. 用「另存新檔」建立新筆記，檔名 `[CourseCode]_[ShortTitle].md`
3. 填好 YAML frontmatter（priority、status、target_date 等）
4. 寫完後放入 `02_Harvard_Courses/` 或 `01_HKU_Courses/`（mirror 部署到 `04_US_Military_Weapons_Asia/` 相關 sub-folder）
5. 更新 `00_大綱/06_課程任務追蹤.md` 嘅 status

### 每週末建議流程
- **週六**：主攻 1–2 門新課 + 寫中英對照筆記
- **週日**：深化 + 視覺化輸出（Canvas / StoryMap / 時間線）
- **週日晚上**：更新進度到 `00_大綱/02_Phase1_學習計劃.md` + `06_課程任務追蹤.md`
- **自動觸發**：OpenClaw Weekend Bootcamp cron 會喺 09:00 HKT 推送當日計劃

### 保持中性視角
所有分析請使用**戰略與結構性語言**，避免意識形態化表述。

具體要求：
- ✅ 用「expeditionary operations → permanent forward deployment」等 structural 描述
- ✅ 用「strategic / structural analysis」framing
- ❌ 避免「掩飾 / 漂亮話 / legitimize」等帶批判性詞彙
- ❌ 避免 simple moral binary（"successful" vs "failed" occupation）

---

## 七、Obsidian Plugins 推薦

呢個 vault 用到以下 plugins（全部免費，Obsidian Community Plugins）：

| Plugin | 用途 | 推薦指數 |
|--------|------|----------|
| **Dataview** | 由 YAML 自動 generate 表格 | ★★★★★ |
| **Tasks** | Checkbox + due date 追蹤 | ★★★★★ |
| **Excalidraw** | 手繪時間線 / 網絡圖草圖 | ★★★★ |
| **Timeline** | 歷史事件時間軸 | ★★★★ |
| **Calendar** | 課程進度日曆 | ★★★ |
| **Kanban** | Phase 1 進度板 | ★★★ |

裝完之後，`00_大綱/06_課程任務追蹤.md` 嘅 Dataview query blocks 會自動 render。

---

## 八、目前待辦事項

- [x] 完成 GenEd 1017 中英對照筆記（中性 v2，已 commit）
- [x] 建立 vault 結構 + 7 個 foundation file
- [x] Set up OpenClaw cron jobs（Sat/Sun 09:00 HKT）
- [x] Configure git remote `git@github.com:szesex/history-bootcamp.git` (2026-07-04 修正：本來寫錯 `hkuh-history-bootcamp`，已改)
- [ ] **Create GitHub repo** on github.com（user action）
- [ ] 開始寫下一門核心課程筆記（建議 HIST1025）
- [ ] 畫至少 1 張 Canvas 網絡圖
- [ ] Phase 1 中段（Week 4-6）做 DHGA capstone 內容搬遷

---

## 九、單打獨鬥都要有清晰嘅導航系統

**呢個 README 就係你嘅總入口。**

以後有新文件或階段更新，記得返嚟呢度補充連結。

**最後提醒**：歷史唔係用嚟炫耀嘅學歷，而係用嚟睇明世界、睇明權力、睇明自己位置嘅工具。

---

— Maintained by Saba + 忠邦 (Zhongbang). Last updated 2026-06-22.
