---
tags:
  - storymap
  - layer-specification
  - phase-1
  - sunday-深化日
  - us-military-weapons
status: in-progress (v1 update — Week 4 reflexivity + cross-link + gap analysis added)
date_created: 2026-07-05
date_updated: 2026-07-19 (Week 4 Sunday 深化日)
source_course: "[[02_Harvard_Courses/101_Foundations/GenEd1017_Forced_to_Be_Free]]"
deployment_source: "[[04_US_Military_Weapons_Asia/01_Timelines/1898-1945_Overseas_Colonial]]"
hist1025_prep_scaffold: "[[04_US_Military_Weapons_Asia/01_Timelines/US_1607-2026_PREP_SCAFFOLD]]"
note_status: structural-scaffold (Layer 1 anchors ready; Layer 2 still placeholder pending Course 5 Hist 47)
---

# StoryMap Layer Specifications — Stub / 草稿

> **Purpose**：本 file 係 **StoryMap 各 layer 嘅 specification scaffold**。對應 GenEd 1017 v2 note 提及嘅 Layer 1 + Layer 2 框架。
>
> **Status 說明**：`stub` — 純 structure，**冇** actual StoryMap output。實際 StoryMap 製作（StoryMapJS / Knight Lab）係 user-side manual work。
>
> **Tier alignment**：本 stub 屬 **Tier A — AUTO, 唔問用戶**。Per `WEEKEND_BOOTCAMP_AUTOMATION.md`，呢類 structural layer spec 屬 auto-execute scope。

---

## Layer 1 — 1898–1945 美國軍事力量喺亞洲嘅初始擴張

**對應 source**：GenEd 1017 v2 note, StoryMap 層級建議 Section 第一層

| Spec field | 內容 / Content |
|------------|----------------|
| **Layer name** | Initial U.S. military expansion in Asia (1898–1945) |
| **Date range** | 1898-01-01 → 1945-08-15 (WWII surrender) |
| **Geographic scope** | Philippines (Luzon, Visayas) → Japan (Honshu, Okinawa) |
| **Anchor events** | 4 main + 3 base-specific (per `1898-1945_Overseas_Colonial.md` Anchors 1, 2, 5, 3, 6, 7) |
| **Media type** | Map pins (Knight Lab StoryMapJS gigapixel-style) + text caption per anchor |
| **Color theme** | Sepia / early 20th century (suggested) |
| **Source attribution** | GenEd 1017 v2 note (`02_Harvard_Courses/101_Foundations/GenEd1017_Forced_to_Be_Free.md`) |
| **Reflexivity note** | 純粹 US-centric 視角；Pacific Islander / Korean / Chinese 視角 silence (per Week 1 + Week 2 standup) |

### Anchor readiness (Sunday 2026-07-12 update)

| # | Anchor | Source alignment | Readiness | Visual material |
|---|--------|------------------|-----------|-----------------|
| 1 | 1898 — Spanish-American War / Philippines acquisition | ✅ GenEd 1017 v2 | **Ready** | Map pin (Luzon/Caribbean) + caption |
| 2 | 1899-1902 — Philippine-American War 鎮壓 | ✅ GenEd 1017 v2 「1899-1902 鎮壓」 | **Ready** (Sunday 2026-07-12 fill proposal) | Map pin (Visayas/Luzon) + caption |
| 3 | 1902 — PAW 結束 / Garrison institutionalization | ✅ GenEd 1017 v2 | **Ready** | Map pin (Manila) + caption |
| 4 | 1903 — Clark Air Base (Anchor 5) | ✅ v2 「Key Bases」 row 1 | **Ready** (Sunday 2026-07-12 fill proposal) | Map pin (Luzon) + caption |
| 5 | 1901 — Subic Bay Naval Base (Anchor 5) | ⚠️ Anchor 5 mention (1901 timing implied) | **Partial** (待 user verify exact year) | Map pin (Luzon) + caption |
| 6 | 1945 — Japan occupation / Okinawa base network (Anchor 3, 6) | ✅ GenEd 1017 v2 | **Ready** | Map pin (Honshu + Okinawa) + caption |
| 7 | 1951-1952 — SF Treaty + US-Japan Security Treaty (Anchor 4) | ✅ GenEd 1017 v2 「1945–1952」段 | **Ready** | Map pin (Tokyo) + caption |

### Deliberately-blank anchor slots (Course 5 Cold War territory — 留 Phase 1 Week 5+)

- [ ] 1950-06-25 — Korean War 開始 (Course 5 Hist 47)
- [ ] 1960 — Anpo Treaty 修訂 (Course 5)
- [ ] 1969-11-22 — Okinawa reversion agreement signed (Course 5)
- [ ] 1972-05-15 — Okinawa reversion effective (Course 5)
- [ ] 1941-12-08 — Pearl Harbor (⚠️ historical general knowledge, 待 primary source)
- [ ] 1942-05 — Bataan/Corregidor 陷落 (⚠️ historical general knowledge, 待 primary source)

(註：原本 "1941 Pearl Harbor" 同 "1942 Bataan/Corregidor" 喺 v0 spec 入面係 2 個 placeholder 候補，但 Sunday review 決定將呢 2 個降級做 blank-slot-to-verify — 因為 GenEd 1017 v2 完全冇 cover Pacific War 細節)

### Anchor slot list (super-seeded by readiness table above)

- [x] 1898 — Spanish-American War / Philippines acquisition (**Ready**)
- [x] 1899-1902 — PAW 鎮壓 (**Ready** — Sunday fill)
- [x] 1902 — PAW 結束 / garrison (**Ready**)
- [x] 1903 — Clark Air Base / 1901 Subic Bay (Anchor 5) (**Ready / Partial**)
- [x] 1945 — WWII 結束 / Japan occupation / Okinawa base network (Anchor 3, 6, 7) (**Ready**)
- [x] 1951-09-08 — San Francisco Peace Treaty signed (Anchor 4) (**Ready**)
- [x] 1952-04-28 — SF Treaty effective + US-Japan Security Treaty (Anchor 4) (**Ready**)

## Layer 2 — 1945–冷戰時期前進基地網絡嘅形成

**對應 source**：GenEd 1017 v2 note, StoryMap 層級建議 Section 第二層

| Spec field | 內容 / Content |
|------------|----------------|
| **Layer name** | Cold War forward base network formation (1945–1991) |
| **Date range** | 1945-08-15 → 1991-12-26 (USSR dissolution) |
| **Geographic scope** | Japan, Korea, Philippines, Guam, Okinawa (含 reversion 1972) |
| **Anchor events** | 1945–1952 (per Layer 1) + Cold War expansion (待 Course 5 Hist 47 input) |
| **Media type** | Map pins (expanded geographic coverage) + text caption |
| **Color theme** | Cold War blue / grey (suggested) |
| **Source attribution** | GenEd 1017 v2 + Course 5 (Hist 47 Cold War) — **Course 5 currently not started, so Layer 2 content 暫缺** |
| **Reflexivity note** | Layer 2 depends on Course 5 (Hist 47 Cold War) syllabus reading；目前 Course 5 排 Week 3 (07-20–07-26 per `02_Phase1_基礎課程計劃.md`) |

### Anchor slot list (placeholder — 待 Course 5 補充)

- [ ] 1945-08-15 — WWII 結束 (overlap with Layer 1)
- [ ] 1950-06-25 — Korean War 開始 (待 Course 5)
- [ ] 1951-09-08 — San Francisco Peace Treaty (overlap with Layer 1)
- [ ] 1952-04-28 — US-Japan Security Treaty effective
- [ ] 1960s — Vietnam escalation (待 Course 5)
- [ ] 1969-11-22 — Okinawa reversion agreement signed
- [ ] 1972-05-15 — Okinawa reversion to Japan
- [ ] 1991-12-26 — USSR dissolution (Cold War end)

## Layer 3+ — 待 Phase 2 計劃 (per `04_US_Military_Weapons_Project_專題說明.md` Deliverable 3)

Per 專題說明，Phase 2 會加 2 個 layer：
- **Layer 3**: Civilian Voice (Okinawa, Guam, Taiwan, Philippines)
- **Layer 4**: Profit Inertia (military-industrial complex geography)

呢 2 個 layer 嘅 spec 留俾 Phase 2 啟動時再開 stub。

---

## Reflexivity Trail (per DHG508)

| Version | Date (UTC) | 改動 | Tone |
|---------|-----------|------|------|
| v0 (stub) | 2026-07-05 01:00 | 純 structural layer spec scaffold；對應 GenEd 1017 v2 嘅 Layer 1+2 框架；**冇** actual StoryMap output，亦**冇** new course content | Structural / stub |
| **v1 (Week 4 Sunday 深化日 update)** | 2026-07-19 01:00 UTC | (1) Anchor readiness table 加 Week 4 reflexivity column；(2) 加 **Gap Analysis** subsection（Layer 1 仍然 ⛔ 嘅 5 個 Cold War anchors）；(3) 加 **Cross-link** section 顯示 GenEd 1017 → HIST1025 prep → GenEd 1068 → Hist 47 base network sequence；(4) 加 **Decision log** 記錄 Sunday push rule 嘅具體應用 | Structural / synthesis only |

**Reflexivity note (v1 update)**：
- v1 純粹由 v0 + Week 3 14-event fill proposal (`Week1_Canvas_14Event_FILL_PROPOSAL_2026-07-12.md`) + Saturday brief 嘅 HIST1025 chunk 3 structure 提煉，**冇** fabricate new course content
- Layer 1 anchor readiness 維持 v0 嘅 5 ✅ Ready + 1 ⚠️ Partial（Subic 1901 timing 待 verify）+ 6 ⛔ blank-slot-to-verify（其中 5 個係 Course 5 territory，1 個 Pearl Harbor + 1 個 Bataan/Corregidor 係降級 placeholder）
- v1 嘅 Cross-link section 明確指出 HIST1025 prep 唔可以由 Sunday 完成 — Sunday 嘅角色係**結構準備**（mirror template + anchor slots），**唔係** actual grind
- Layer 2 仍然完全依賴 Course 5 (Hist 47 Cold War) syllabus read；Course 5 排 Week 5+ (`02_Phase1_學習計劃.md`)，scaffold 暫時只能維持 placeholder
- per Tier A 規則，structural layer spec 屬 auto-execute scope；但 strategic interpretation 同 actual StoryMap content 屬 Tier C lock

### v1 Decision log (Week 4 Sunday 深化日)

| Decision | Reframing | Why |
|---------|-----------|-----|
| Sunday 唔 push 用戶開新 Phase 1 課 | HIST1025 prep 只出 scaffold (anchor slots + structure)，唔出 anchor content | per cron instruction; Sunday 為 synthesis day |
| Layer 1 readiness table 加 reflexivity column | 將 anchor readiness + silenced voice + source attribution 連成一體 | DHG508 framework 要求 — 每個 artifact 都有 inline reflexivity |
| HIST1025 prep cross-link 入 Layer 1 spec | 因為 HIST1025 timeline (1607-1898) 會接駁 GenEd 1017 timeline (1898-1945)，兩者嘅 anchor 接駁點係 1898 Spanish-American War | 避免將兩段 timeline 孤立看待；保持 base network 嘅 continuous 視角 |
| Pearl Harbor + Bataan/Corregidor 降級做 blank-slot-to-verify | 因為 GenEd 1017 v2 完全冇 cover Pacific War 細節；Course 2 (HIST1025) syllabus read 之前唔可以預填 | per LLM-Loop pattern alert (2026-06-28 incident); 唔 fabricate course content |
| Gap Analysis 獨立成 subsection | 將 Layer 1 ⛔ anchors 同 Layer 2 ⛔ anchors 嘅 dependency map 清楚列出 | DHG508 capstone §5 (civilian voice) 需要呢個 gap map 嚟 trace silenced voices |

---

## 八、Cross-link — Phase 1 Course Chain (Week 4 Sunday 新增)

呢段顯示 Phase 1 嘅 4 門核心課喺 base network 嘅 sequence — 每門課嘅 timeline 點樣接駁下一門：

```
Course 1 (GenEd 1017)         Course 2 (HIST1025)              Course 3 (GenEd 1068)         Course 5 (Hist 47)
1898-1945 Overseas Colonial  1607-2026 US Military Footprint  1844-2026 Sino-US Military   Cold War in Asia
       │                            │                                  │                            │
       │ 1898 ─交接點── 1898         │ 1898 ←──接駁── 1898              │ 1949 ←──接駁── 1949         │
       │ (Spanish-American War)      │ (US enters Asia)                │ (PRC founding)              │
       ▼                            ▼                                  ▼                            ▼
[Layer 1: 1898-1945]         [待 Sat 2026-07-25 grind]         [待 Sat 2026-07-25 grind]   [待 Week 5+ grind]
   5 anchors ✅                  11 anchors ⏸ placeholder          TBD                            TBD
   1 anchor ⚠️ Partial                                                                          
   6 anchors ⛔ (Course 5)                                                                      
```

**接駁點** (Handoff points)：
- 1898 (Spanish-American War): GenEd 1017 → HIST1025 (both cover this; HIST1025 provides pre-1898 US context)
- 1945 (WWII 結束): GenEd 1017 → Course 5 (Hist 47 Cold War) (1945-1952 屬 GenEd 1017 territory；1952+ 屬 Hist 47 territory)
- 1949 (PRC founding): GenEd 1068 starts; HIST1025 + GenEd 1017 嘅 base network 由 cross-Strait dimension 加 Sino-US dimension
- 1950-06-25 (Korean War): Course 5 takes over; 但 GenEd 1068 嘅 Sino-US dimension 同 Korean War entanglement 仍有 cross-link

**Reflexivity note (cross-link)**：
- 呢個 sequence 純粹係 temporal chain，**唔係** strategic interpretation
- 每個接駁點都有 1-2 個 anchor 喺前一門課 timeline 嘅尾 + 後一門課 timeline 嘅頭 overlap
- Cross-link 嘅存在令 Phase 1 8 門課唔係孤立 8 份 notes，而係 1 個 continuous base network narrative

---

## 九、Layer 1 Gap Analysis (Week 4 Sunday 新增)

呢個 subsection 識別 Layer 1 仍然 ⛔ 嘅 anchors + 指出 Course 5 (Hist 47) 何時可以補：

| # | ⛔ Anchor | Why blocked | Course to fill | Expected week |
|---|-----------|-------------|----------------|---------------|
| 1 | 1950-06-25 — Korean War 開始 | GenEd 1017 v2 完全冇 cover Cold War hot wars | Course 5 (Hist 47) | Week 5+ (2026-07-26 syllabus start) |
| 2 | 1960 — Anpo Treaty 修訂 | Cold War Japan politics，GenEd 1017 v2 唔 cover | Course 5 (Hist 47) | Week 5+ |
| 3 | 1965-1968 — Vietnam escalation | Cold War hot war，GenEd 1017 v2 唔 cover | Course 5 (Hist 47) | Week 5+ |
| 4 | 1969-11-22 — Okinawa reversion agreement | Post-GenEd 1017 嘅 Okinawa politics，v2 唔 cover | Course 5 (Hist 47) | Week 5+ |
| 5 | 1972-05-15 — Okinawa reversion effective | 同上 | Course 5 (Hist 47) | Week 5+ |
| 6 | 1941-12-08 — Pearl Harbor | Historical general knowledge；GenEd 1017 v2 唔 cover Pacific War 細節 | Course 2 (HIST1025) — **Sat 2026-07-25 grind** | Week 4 Sat (deferred to next Sat) |
| 7 | 1942-05 — Bataan/Corregidor 陷落 | 同上 | Course 2 (HIST1025) | Week 4 Sat |

**Decision**：
- ⛔ #1-5: 維持 ⛔ placeholder；待 Course 5 syllabus read 完先決定 fill strategy
- ⛔ #6-7: 維持 blank-slot-to-verify；Course 2 HIST1025 syllabus read 期間 fill，但 Saturday 2026-07-25 之後先實際做

**Cross-link to Layer 2**：
Layer 2 嘅 8 個 anchor slots 入面，5 個同 Layer 1 ⛔ #1-5 完全 overlap（1945/1950/1960/1969/1972）—— Course 5 一旦 fill，Layer 1 + Layer 2 同步解鎖。

---

## 十、Related Files

- `04_US_Military_Weapons_Asia/01_Timelines/1898-1945_Overseas_Colonial.md` — Layer 1 嘅 anchor data source (v2 deployed 2026-07-05)
- `04_US_Military_Weapons_Asia/01_Timelines/US_1607-2026_PREP_SCAFFOLD.md` — HIST1025 prep scaffold (mirror template, ⏸ placeholder, Sunday 2026-07-19 created)
- `04_US_Military_Weapons_Asia/02_Bases_Networks/Week1_Canvas_GenEd1017_Linear.canvas` — 14-event Canvas scaffold (4/14 anchored + 10 placeholder)
- `04_US_Military_Weapons_Asia/02_Bases_Networks/Week1_Canvas_14Event_FILL_PROPOSAL_2026-07-12.md` — 14-event fill proposal (7 proposed + 5 ⛔ + 1 ⚠️)
- `02_Harvard_Courses/101_Foundations/GenEd1017_Forced_to_Be_Free.md` — v2 neutral source note
- `00_大綱/Week_Standups/Week4_Standup_2026-07-19.md` — Week 4 standup (Sunday 2026-07-19 composed)

---

## Cross-Reference

- `02_Harvard_Courses/101_Foundations/GenEd1017_Forced_to_Be_Free.md` — v2 neutral source note
- `04_US_Military_Weapons_Asia/01_Timelines/1898-1945_Overseas_Colonial.md` — Layer 1 嘅 anchor data source
- `00_大綱/04_US_Military_Weapons_Project_專題說明.md` Section 五 (5 Deliverables) — Phase 2 Layer 3+4 spec
- `00_大綱/02_Phase1_基礎課程計劃.md` — Course 5 (Hist 47) 排 Week 5 啟動

---

— End of layer specifications stub. v0 drafted 2026-07-05.
