# Tasks: 移動平台

**Input**: Design documents from `/specs/001-moving-platform/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: 本功能規格未要求自動化測試；每個故事只保留以真實 Pygame 視窗與鍵盤操作進行的手動驗收任務。

**Organization**: 任務依使用者故事分組，讓每個故事可獨立實作、驗證與交付。

## Format: `- [ ] [TaskID] [P?] [Story?] Description with file path`

- **[P]**：可平行執行的任務；同一檔案內通常無法標記平行。
- **[Story]**：只用於使用者故事階段，例如 `[US1]`、`[US2]`、`[US3]`。
- 所有任務都必須有明確檔案路徑。

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: 確認現有遊戲與資產可供本功能實作。

- [x] T001 確認 `class10/prjai.py` 是唯一需要修改的程式檔，並閱讀既有 Platform、Spring、更新迴圈與 update_camera 位置。
- [x] T002 確認 `class10/image/src.png` 可載入藍色平台切割座標 `(0, 36, 116, 30)`，並確認 `class10/prjai.py` 使用的既有資產路徑。

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: 建立本功能所需的單一程式內共用型別與狀態基礎。

**⚠️ CRITICAL**: 此階段完成前，不應開始任何使用者故事實作。

- [x] T003 在 `class10/prjai.py` 的 Platform 類別依 data-model.md 的 `Platform.is_moving` 與 `Platform.speed` 新增移動旗標與速度屬性，保持預設平台不移動。
- [x] T004 在 `class10/prjai.py` 的 Spring 類別依 data-model.md 的 `Spring.platform` 新增所屬平台屬性，並保留既有彈簧垂直移動方法。

**Checkpoint**: Platform 與 Spring 的共用移動欄位已就位，可開始實作各使用者故事。

---

## Phase 3: User Story 1 - 高分後生成移動平台 (Priority: P1) 🎯 MVP

**Goal**: 分數超過 50 分後，上方新一般平台有 25% 機率成為藍色移動平台；平台每幀水平移動 3 像素並碰邊反向。

**Independent Test**: 執行 `class10/prjai.py`，親自操作方向鍵將分數提升到 51 分以上，持續跳躍觀察藍色平台生成、左右移動及碰邊反向。

### Implementation for User Story 1

- [x] T005 [US1] 在 `class10/prjai.py` 的 Platform 類別新增 `update(bg_x)`，只在 `Platform.is_moving=True` 時移動並依 `Platform.speed` 正負值處理左右邊界反向。
- [x] T006 [US1] 修改 `class10/prjai.py` 的 `update_camera()`，分數超過 50 且建立一般新平台時以 25% 概率設定 `is_moving=True`、速度為 3，分數 50 以下維持一般平台。
- [x] T007 [US1] 修改 `class10/prjai.py` 主迴圈，在 `update_camera()` 之後、碰撞檢查之前呼叫每個平台的 `update(bg_x)`，避免改動紅色特殊平台與開始平台的建立狀態。

**Checkpoint**: 可獨立驗證移動平台生成機率、每幀 3 像素移動與左右碰邊反向。

**Manual Acceptance**:

- [ ] T008 [US1] 實際執行 `.venv/bin/python class10/prjai.py`；親自用鍵盤讓分數超過 50，確認藍色移動平台約有 25% 機率出現在上方新一般平台。
- [ ] T009 [US1] 在遊戲視窗中親自觀察移動平台碰到左右邊緣後反向，確認其不會超出 400 像素視窗寬度。

---

## Phase 4: User Story 2 - 彈簧跟隨移動平台 (Priority: P1)

**Goal**: 彈簧記住所屬平台並同步平台左右移動，始終置於平台正上方中央。

**Independent Test**: 執行 `class10/prjai.py`，親自操作遊戲找到附在藍色移動平台上的彈簧，確認彈簧與平台同步左右移動且不飄在原地。

### Implementation for User Story 2

- [x] T010 [US2] 在 `class10/prjai.py` 的 Spring 類別新增 `follow_platform()`，依 data-model.md 的 `Spring.platform` 將彈簧水平置中於平台上方，但不改變其垂直座標。
- [x] T011 [US2] 修改 `class10/prjai.py` 的 `update_camera()`，建立彈簧時把剛建立的平台傳入 `Spring.platform`，並保留既有攝影機垂直移動與移除邏輯。
- [x] T012 [US2] 修改 `class10/prjai.py` 的 `reset_game()`，重置平台建立彈簧時也把所屬平台傳入 `Spring.platform`，開始平台彈簧仍不觸發平台移動。
- [x] T013 [US2] 修改 `class10/prjai.py` 主迴圈，在平台更新完成後、碰撞檢查之前呼叫每個彈簧的 `follow_platform()`。

**Checkpoint**: 移動平台上的彈簧可在平台左右移動時同步置中，且遊戲碰撞順序保持一致。

**Manual Acceptance**:

- [ ] T014 [US2] 實際執行 `.venv/bin/python class10/prjai.py`；親自操作方向鍵觀察至少一個附有彈簧的藍色移動平台，確認彈簧不留在原地且始終置中於平台上方。

---

## Phase 5: User Story 3 - 平台視覺與例外平台 (Priority: P2)

**Goal**: 移動平台藍色且可區分一般與特殊平台；圖片可用時使用 src.png 切圖，圖片不可用時回退藍色矩形；紅色特殊平台與開始平台不移動。

**Independent Test**: 執行 `class10/prjai.py`，親自觀察藍色移動平台、一般平台、紅色特殊平台與開始平台的外觀及是否左右移動。

### Implementation for User Story 3

- [x] T015 [US3] 在 `class10/prjai.py` 的 `load_doodle_sprites()` 新增 `moving_platform` sprite，切割座標為 `(0, 36, 116, 30)`，繪製時縮放至平台既有寬高。
- [x] T016 [US3] 修改 `class10/prjai.py` 的 Platform.draw()：移動平台優先繪製藍色 moving_platform；若 sprite 不可用則整塊繪製藍色 `(0, 120, 255)`，不改動一般與特殊平台視覺。
- [x] T017 [US3] 確認 `class10/prjai.py` 的開始平台與紅色特殊平台建立時皆使用 `is_moving=False`，並保留既有特殊平台碰撞及破裂行為。

**Checkpoint**: 移動平台具有清楚藍色視覺，例外平台維持不動且既有行為不變。

**Manual Acceptance**:

- [ ] T018 [US3] 實際執行 `.venv/bin/python class10/prjai.py`；親自觀察藍色移動平台圖片或藍色回退矩形，確認與一般平台及紅色特殊平台明顯不同。
- [ ] T019 [US3] 在遊戲視窗中親自觀察開始平台與紅色特殊平台，確認兩者整局遊戲都不左右移動。

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: 完成手動驗收前的最終一致性確認，不新增自動化測試或重構。

- [x] T020 確認 `specs/001-moving-platform/quickstart.md` 的六項手動驗收步驟可直接對應目前遊戲實作與操作方式。
- [ ] T021 實際執行 `.venv/bin/python class10/prjai.py` 完成整局遊戲體驗，使用鍵盤確認移動平台、彈簧跟隨、分數門檻、碰邊反向及例外平台沒有破壞既有遊戲流程。

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1（Setup）**：可立即開始。
- **Phase 2（Foundational）**：依 Phase 1 完成；完成後才可進入任何使用者故事。
- **User Stories（Phase 3 以上）**：都依 Phase 2 完成後進行；優先順序建議為 US1 → US2 → US3。
- **Phase 6（Polish）**：依全部實作與手動驗收完成後進行。

### User Story Dependencies

- **User Story 1（P1）**：最小可行功能，可在不實作彈簧跟隨或圖像回退的情況下先驗證移動與碰邊。
- **User Story 2（P1）**：依 US1 的 Platform.update 建立移動平台基礎，再依 Spring 關聯完成同步。
- **User Story 3（P2）**：依 US1 的移動平台型別，新增視覺與例外平台確認；不取代 US1 或 US2。

### Within Each User Story

- 類別與欄位：US1 的 Platform 基礎、US2 的 Spring 基礎先於生成邏輯。
- 生成邏輯：先完成平台建立，再完成彈簧關聯。
- 主迴圈：平台更新必須先於彈簧跟隨，再進行碰撞檢查。
- Manual Acceptance：只有實際開啟視窗並親自鍵盤操作後才能勾選。

---

## Parallel Opportunities

- 因章程限制與執行順序，本功能所有程式修改都位於同一個 `class10/prjai.py`，故主要實作任務無 `[P]` 平行標記。
- Phase 1 的資產確認與程式結構確認可由不同成員並行閱讀，但實際修改仍集中在 US 階段。
- 使用者故事可依優先順序分配：US1 完成並手動驗收後再進 US2，US3 最後確認視覺與例外平台。

## Parallel Example: User Story 1

```text
沒有可安全平行修改的程式檔，因 US1 的 Platform、update_camera 與主迴圈都在同一個 class10/prjai.py。
可平行閱讀：spec.md、data-model.md 與 contracts/platform-spring.md 的 US1 約定。
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. 完成 Phase 1：確認單一程式與資產。
2. 完成 Phase 2：建立 Platform 與 Spring 共用欄位。
3. 完成 Phase 3：實作與手動驗證 US1。
4. 停下來實際開啟遊戲視窗確認分數門檻、移動與碰邊反向。

### Incremental Delivery

1. 完成 Setup + Foundational → 功能基礎就緒。
2. 加入 US1 → 實際遊玩驗證移動平台。
3. 加入 US2 → 實際遊玩驗證彈簧跟隨。
4. 加入 US3 → 實際遊玩驗證藍色視覺與例外平台。
5. 完成 Polish → 最終整局手動驗收。

### Parallel Team Strategy

因本功能只能修改一個檔案，建議不將同一檔案拆給多人同時修改，以免覆蓋衝突。若多人參與，應依 US1 → US2 → US3 依序交接並逐故事手動驗收。

---

## Notes

- [P] 任務代表不同檔案且無依賴衝突；本功能由於只能修改 `class10/prjai.py`，故沒有程式實作 [P] 任務。
- [Story] 標籤只出現在使用者故事階段任務中。
- 不包含自動化測試任務；不把只讀程式或推論視為完成驗收。
- 每項 Manual Acceptance 必須實際打開 Pygame 視窗並親自使用鍵盤操作後才能勾選。
