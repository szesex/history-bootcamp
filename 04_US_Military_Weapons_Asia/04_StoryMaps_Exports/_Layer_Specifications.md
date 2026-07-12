---
tags:
  - storymap
  - layer-specification
  - phase-1
  - stub
status: stub
date_created: 2026-07-05
source_course: "[[02_Harvard_Courses/101_Foundations/GenEd1017_Forced_to_Be_Free]]"
deployment_source: "[[04_US_Military_Weapons_Asia/01_Timelines/1898-1945_Overseas_Colonial]]"
note_status: pre-content-outline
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

**Reflexivity note**：
- 本 stub 純粹由 v2 note 嘅 StoryMap 層級建議 Section 提煉，**冇** fabricate new content
- Layer 2 嘅 anchor slot 7 個入面，5 個係待 Course 5 補充嘅 placeholder
- 兩個 layer spec 都係 **scaffolding**，實際 StoryMap 嘅 pixel layout + caption copy + media assets 全部係 user-side manual work
- per Tier A 規則，structural stub 屬 auto-execute scope，但 actual StoryMap content 屬 Tier C lock

---

## Cross-Reference

- `02_Harvard_Courses/101_Foundations/GenEd1017_Forced_to_Be_Free.md` — v2 neutral source note
- `04_US_Military_Weapons_Asia/01_Timelines/1898-1945_Overseas_Colonial.md` — Layer 1 嘅 anchor data source
- `00_大綱/04_US_Military_Weapons_Project_專題說明.md` Section 五 (5 Deliverables) — Phase 2 Layer 3+4 spec
- `00_大綱/02_Phase1_基礎課程計劃.md` — Course 5 (Hist 47) 排 Week 5 啟動

---

— End of layer specifications stub. v0 drafted 2026-07-05.
