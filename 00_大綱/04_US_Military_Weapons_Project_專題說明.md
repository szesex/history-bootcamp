# 04 — US Military Weapons Project 專題說明

> **Project codename：** **Grok** US Military Weapons Project（美國軍事武器在亞洲）
> **MPhil direction：** 暫定 History MPhil（capstone submission target: mid-June 2026，已過；Phase 2 重新制定 deadline）
> **Owner：** Saba
> **Status：** Phase 1 bootcamp 啟動中
> **Last updated：** 2026-06-22

---

## 一、Project 嘅一句話定位

> **1776–2026 年間，美國軍事技術（從燧發槍到 AI-enabled LAWS）嘅 evolution，點樣影響咗 trans-Pacific 衝突嘅 outcome？**

呢條問題由 **兩條 sub-question** 支撐：

1. **Convergence sub-Q：** U.S. / Chinese / Russian weapon systems 自 mid-2010s 起出現嘅 functional convergence，係結構性嘅定係表面嘅？
2. **Inertia sub-Q：** 軍事工業複合體嘅 profit logic 點樣 reinforce 咗 supply chain topology，造成 geographic risk concentration？

---

## 二、Project 嘅來源 — DHGA Capstone

呢個 Project 唔係由零開始。佢係 **DHGA Capstone** 嘅延伸 + 重新定位：

| DHGA 產出 | 內容 | Phase 1 用法 |
|-----------|------|---------------|
| **DHG501** AI Weapon Era Summary | AI 武器時代嘅 macro summary | Phase 1 Hist 47 + Hist 38 嘅 capstone-side 對照 |
| **DHG508** AI Ethics Weekly Report (Week 6-11) | 5 個 ethics dimensions：narrative framing, data completeness, critical depth, reflexivity, civilian voice | **Phase 1 嘅 reflexivity framework** |
| **DHG510** Plotly Map Significance | Plotly map significance analysis | Phase 1 Bases_Networks 嘅 reference |
| **DHGA Capstone Month 2-3** | Gephi + QGIS 嘅 network + map outputs | Phase 1 嘅 deployment 範例 |
| **DHGA Capstone Month 4** | 4.6 章節嘅 supply chain closure | Phase 1 嘅 Inertia sub-Q 起點 |

**重要：** 現有 DHGA capstone 嘅 **outputs** 全部要保留喺度。Vault 重組只係將佢哋**重新定位**做為呢個 Project 嘅 reference material，唔係刪除或取代。

### 搬遷指引（Phase 1 中段做）

Phase 1 第 4-6 週會做一輪搬遷：

```
FROM: /home/node/.openclaw/workspace/obsidian-vault/dhga-weaponhistory/
      + /home/node/.openclaw/workspace/dhga-vault/
TO:   /home/node/.openclaw/workspace/HKU+Harvard_History_全course_自學/04_US_Military_Weapons_Asia/
```

**搬遷分三層：**

1. **Source data + maps + Gephi graphs** → `04_US_Military_Weapons_Asia/03_Weapons_Tech_Evolution/`
2. **DHG508 ethics reports** → 保留原位（每週 cron 繼續出），但**加 wikilink** 由呢個 Vault 指返去
3. **Capstone chapter drafts** → `07_Outputs_MPhil_Portfolio/drafts/`

**搬遷會用 `git mv` 而唔係 `mv`**，保留 git history。

---

## 三、呢個 Project 嘅 sub-folder 設計

```
04_US_Military_Weapons_Asia/
├── 01_Timelines/               ← 時間線 files（按年份 or 主題分 file）
│   ├── 1776-1898_Imperial_Background.md
│   ├── 1898-1945_Overseas_Colonial.md
│   ├── 1945-1991_Cold_War.md
│   ├── 1991-2026_AI_Era.md
│   └── _Methodology_Timeline_Construction.md
│
├── 02_Bases_Networks/          ← Canvas 畫美國在亞太軍事網絡
│   ├── Okinawa/
│   ├── Guam/
│   ├── Yokosuka/
│   ├── Alaska/
│   ├── South_Korea/
│   ├── Philippines_Subic/
│   ├── Singapore/
│   ├── Taiwan_AIT/
│   └── _Network_Topology_Canvas_Notes.md
│
├── 03_Weapons_Tech_Evolution/  ← 武器技術進化（按 community 分）
│   ├── Community_0_Convergence/      ← US/CN/RU functional convergence
│   ├── Community_1_Rupture/          ← AI + drone 新 paradigm
│   ├── Community_3_Learning/         ← structural learning edges
│   ├── Supply_Chain_4.6/             ← 4.6 軍工複合體 profit logic
│   └── _Weapon_Network_Nodes.csv     ← 32 nodes + 41 edges source
│
├── 04_StoryMaps_Exports/       ← 全部 StoryMap 輸出
│   ├── StoryMap_v1/
│   ├── StoryMap_v2/
│   └── _Layer_Specifications.md
│
└── 05_3D_Models_Ideas/         ← 3D visualization 草稿
    ├── Weapon_Scale_Comparison/
    ├── Base_Geographic_Layout/
    └── _3D_Pipeline_Notes.md
```

每個 file / sub-folder 都要遵守 **袁騰飛式筆記模板**。

---

## 四、Project 嘅 reflexivity trail（DHG508 要求）

### 已確認 reflexive decisions：

1. **Methodologically** — 用 Louvain community detection (resolution=0.5) 而唔係 pure narrative，因爲後者 reflexivity 弱。
2. **Geographically** — 同時包括 US/Allied + China/Russia control groups，避免 single-perspective framing。
3. **Temporally** — 1776-2026 嘅 250 年 range 而唔係只睇現代，因為 short time window 會 hide structural patterns。
4. **Ethically** — 必須包括 civilian voice（Okinawa, Guam, Taiwan）。無 civilian voice 嘅 military history = victor's history。

### 已確認 reflexive blind spots：

- **Pacific Islands voice**：Okinawa / Guam 暫時只係 framework placeholder。Phase 1 期間要搵 primary sources 落地。
- **Korean peninsula angle**：Korean War → 現代 Korea defense 嘅 chain 暫時比 Sino-US chain 弱。
- **Southeast Asia**：Vietnam 嘅 US military tech transfer 暫時比 Philippines 弱。Philippines 1898 起，Vietnam 1965 起，唔對稱。

---

## 五、Project 嘅 5 個 Deliverables（MPhil-grade target）

| # | Deliverable | Phase 1 目標 | Phase 2 目標 |
|---|-------------|--------------|--------------|
| 1 | **Weapon Network Graph (Gephi)** | 32 nodes, 41 edges v1 | 加到 50+ nodes, 60+ edges，加 control group |
| 2 | **Trans-Pacific Bases Canvas** | ≥ 6 個 major bases | ≥ 12 個，加 micro-bases |
| 3 | **StoryMap (5 layers)** | v1 = Timeline + Bases + Weapons | 加 Civilian Voice + Profit Inertia layers |
| 4 | **AI Ethics Weekly Report** | 維持每週五 cron | 維持 + 強化 reflexivity section |
| 5 | **MPhil Thesis Draft** | Phase 1 完有 outline | Phase 2 完有 full draft |

---

## 六、Project 嘅 Critical Reading List（Phase 1 必讀）

呢個 list 唔係 random——全部係**支持 Project 嘅 reflexivity**：

1. **Michael Ignatieff** — *Empire Lite* (1998)：occupation theory baseline
2. **Chalmers Johnson** — *Blowback* (2000)：military-industrial critique
3. **Andrew Bacevich** — *The New American Militarism* (2005)：US 嘅 militarization pattern
4. **Vine, David** — *Base Nation* (2015)：overseas bases 嘅 social cost
5. **Glenn, David** — *Taiwan Invasion* 系列：cross-strait crisis scenarios

（呢個 list 會喺 Phase 1 期間 update。每加一本要 reflexivity note。）

---

## 七、呢個 Project 嘅 Coordination with OpenClaw

- **DHG508 Ethics Cron**（每週五 15:00 UTC）→ 維持。內容只講 weekend 做過嘅 US Military Weapons Project 進度。
- **Vault Backup Cron**（每日 22:00 UTC）→ 維持。Backup 範圍擴大到包括新 Vault。
- **Weekend Bootcamp Skill**（新）→ 設定 Sat/Sun 9 AM HKT trigger，自動執行 Phase 1 plan。

---

— End of project spec. Last updated 2026-06-22 (Phase 1 啟動).
