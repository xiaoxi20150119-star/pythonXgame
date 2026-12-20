# Implementation Plan: 移動平台

**Branch**: `001-moving-platform` | **Date**: 2026-12-06 | **Spec**: [規格文件](./spec.md)

**Input**: Feature specification from `/specs/001-moving-platform/spec.md`

## Summary

在既有 Doodle Jump 的單一 `prjAI.py` 中新增藍色移動平台。分數超過 50 分後，上方新生成的一般平台有 25% 機率設定為移動平台；移動平台每幀水平移動 3 像素並在視窗左右邊界反向。彈簧會記住所屬平台，平台移動後彈簧同步置中於平台上方。紅色特殊平台與遊戲開始平台維持不動。

本計畫只產出設計與驗證文件，不修改任何 Python 程式碼；實際程式修改留給後續 `/speckit.implement`。

## Technical Context

**Language/Version**: Python 3；此專案目前可使用 Python 3.14 執行。

**Primary Dependencies**: pygame、Python 內建 `random`、`sys`、`os` 模組。

**Storage**: 不使用資料庫或外部儲存；遊戲狀態保留在既有記憶體變數與物件中。

**Testing**: 不撰寫自動化測試；依章程以實際開啟 Pygame 視窗並用鍵盤真人操作進行手動驗收。

**Target Platform**: Mac；沿用現有桌面視窗遊戲，視窗尺寸為 400 × 600。

**Project Type**: 單一檔案 Pygame 桌面遊戲。

**Performance Goals**: 維持既有 60 FPS 主迴圈；平台與彈簧更新只操作少量矩形物件。

**Constraints**:

- 只修改 `prjAI.py`，不得拆檔、重構無關程式或新增套件。
- 只使用 pygame 與 Python 內建模組。
- 新註解使用繁體中文，程式變數與函式名稱維持英文。
- 所有 Spec Kit 文件使用繁體中文。

**Scale/Scope**: 一項功能；涉及既有 `Platform`、`Spring` 類別與主迴圈更新順序。

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

- 語言一致性：通過；規格、研究、資料模型、介面約定及快速指南均使用繁體中文。
- 善一檔案：通過；計畫限制實作只修改 `prjAI.py`。
- 最小依賴：通過；僅沿用 pygame 與 Python 內建模組。
- 保持既有結構：通過；沿用 `Platform`、`Spring`、`Player` 類別及現有主迴圈，不進行無關重構。
- 階段職責：通過；目前只寫計畫文件，不修改程式碼。
- 一次一功能：通過；本計畫只處理移動平台與彈簧跟隨。
- 真人視窗驗收：通過；驗收指南要求實際開啟遊戲並用鍵盤操作。

## Phase 0 研究摘要

已在 `research.md` 完成決策，重點如下：

- 在 `Platform` 類別加入 `is_moving`、`speed` 與 `update(bg_x)`。
- 用正負 `speed` 表示左右方向；碰邊時反向並限制座標於視窗範圍。
- 在 `Spring` 類別加入 `platform` 與 `follow_platform()`。
- 彈簧在建立時接收所屬平台；平台移動後彈簧依平台中心更新 x。
- `update_camera()` 負責分數門檻與 25% 隨機決定。
- 主迴圈依序呼叫平台更新、彈簧跟隨，再進行碰撞檢查。
- 移動平台優先使用藍色 sprite，失敗時繪製藍色矩形。

## Phase 1 設計摘要

### 資料模型

詳見 `data-model.md`。

- `Platform` 新增 `is_moving` 與 `speed`。
- `Platform.update(bg_x)`負責移動及碰邊反向。
- `Spring` 新增 `platform`，並由 `follow_platform()`維持水平置中。
- 紅色特殊平台與開始平台維持 `is_moving=False`。

### 介面約定

詳見 `contracts/platform-spring.md`。

- 平台建立可傳入 `is_moving` 與 `speed`。
- 彈簧建立時傳入所屬平台。
- 主迴圈更新順序固定為平台更新後再彈簧跟隨。

### 快速驗證

詳見 `quickstart.md`。

驗證內容涵蓋分數門檻、水平移動與碰邊反向、彈簧同步、例外平台及圖片回退；必須實際執行遊戲並用鍵盤操作。

## 實作指向（只供後續 implement 使用）

以下是計畫中的檔案內修改位置，不在此階段執行：

1. `load_doodle_sprites()` 加入藍色平台 sprite key：`moving_platform`，座標 `(0, 36, 116, 30)`。
2. `Platform.__init__()` 加入 `is_moving=False` 與 `speed=3`。
3. `Platform.update(bg_x)` 根據移動旗標更新 x，碰到左右邊界時反向並限制矩形範圍。
4. `Platform.draw()` 在移動平台且有 sprite 時繪製藍色平台；無 sprite 時繪製藍色矩形。
5. `Spring.__init__()` 加入 `platform=None`；建立彈簧時傳入所屬平台。
6. `Spring.follow_platform()` 讓彈簧中心 x 與平台中心 x 相同。
7. `update_camera()` 新平台建立時，分數超過 50 且為一般平台時，以 25% 機率設定 `is_moving=True`；紅色特殊平台與開始平台不移動。
8. `reset_game()`建立彈簧時把平台傳入 `Spring`。
9. 主迴圈在 `update_camera()` 後、碰撞檢查前呼叫所有平台的 `update(bg_x)`，再呼叫所有彈簧的 `follow_platform()`。

## Project Structure

### Documentation (this feature)

```text
specs/001-moving-platform/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── platform-spring.md
├── spec.md
└── checklists/
    └── requirements.md
```

### Source Code (repository root)

```text
class10/
└── prjai.py                # 唯一允許修改的程式檔

fonts/
image/                      # 現有資產目錄；本功能不新增程式套件
```

實際功能只在 `class10/prjai.py` 修改。規格與計畫文件位於 `specs/001-moving-platform/`。

**Structure Decision**: 維持現有單一檔案 Pygame 結構；不建立模型、服務或測試目錄，不拆分平台、彈簧與主迴圈邏輯。

## Constitution Check（Phase 1 後重新檢查）

- 單一檔案限制：通過；實作指向僅包含 `class10/prjai.py`。
- 不新增套件：通過；技術依賴仍只有 pygame與內建模組。
- 一次一功能：通過；只涵蓋移動平台與彈簧跟隨。
- 無程式碼變更：通過；計畫階段只建立本計畫與設計文件。
- 手動驗收：通過；完成後由後續 implement 引導實際開啟視窗與鍵盤操作。

## Complexity Tracking

> 無章程違規，不需要複雜度豁免。

| Violation | Why Needed | Simpler Alternative Rejected Because |
| --------- | ---------- | ------------------------------------ |
| 無        | 無         | 無                                   |
