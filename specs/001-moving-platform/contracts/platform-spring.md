# 內部介面約定：Platform 與 Spring

本功能不新增網路、CLI 或外部 API；以下記錄單一 Pygame 程式內部的類別介面約定。

## Platform

### 建構參數

沿用既有參數：

- `x`, `y`, `width`, `height`, `color`, `is_special=False`, `sprites=None`

新增建議參數：

- `is_moving=False`
- `speed=3`

若只在生成移動平台時傳入 `is_moving=True` 與 `speed=3`，開始平台、一般平台及紅色特殊平台可維持不移動。

### 方法

- `update(bg_x)`：更新水平位置並處理左右邊界反向。
  - 前置：`is_moving=True`。
  - 輸入：視窗寬度 `bg_x`。
  - 行為：平台矩形的 x 加上 `speed`；碰到左界設 `rect.left=0` 且反向；碰到右界設 `rect.right=bg_x` 且反向。

- `draw(display_area)`：繪製藍色移動平台或既有一般／特殊平台。
  - 移動平台且可載入藍色 sprite 時，繪製 `moving_platform`。
  - 移動平台且無藍色 sprite 時，繪製藍色 `(0, 120, 255)` 矩形。

## Spring

### 建構參數

沿用既有參數並新增：

- `platform=None`

呼叫位置：

- `update_camera()` 新平台生成彈簧時傳入該平台。
- `reset_game()` 重置平台生成彈簧時傳入該平台。

### 方法

- `follow_platform()`：若 `platform` 存在，將彈簧水平置中於平台；不改動彈簧 y 座標。
- `move_with_platform(dy)`：沿用既有方法，只更新彈簧垂直座標。

## 主迴圈呼叫順序

1. `update_camera()`
2. 每個平台呼叫 `update(bg_x)`
3. 每個彈簧呼叫 `follow_platform()`
4. 玩家移動與重力更新
5. 彈簧碰撞與平台碰撞檢查
