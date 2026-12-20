# 資料模型：移動平台

## Entity: Platform

既有平台實體沿用 `pygame.Rect`、`color`、`is_special`、`is_touched` 與 `sprites`。

### 新增欄位

- `is_moving: bool`：是否為會左右移動的平台。
- `speed: int`：水平移動速度；正值向右，負值向左，移動平台預設為 `2` 或 `-2`。

### 行為

- `update(bg_x)`：僅在 `is_moving` 為真時更新水平位置。
- 碰到左邊界時，將平台左邊限制為 `0` 且將 `speed` 反向。
- 碰到右邊界時，將平台右邊限制為 `bg_x` 且將 `speed` 反向。
- 紅色特殊平台與開始平台建立時設定 `is_moving=False`。

## Entity: Spring

既有彈簧實體沿用 `pygame.Rect`、`color` 與 `sprites`。

### 新增欄位

- `platform: Platform | None`：彈簧所隸屬的平台；一般平台與移動平台皆可傳入。

### 行為

- `follow_platform()`：若存在平台，將彈簧的水平置中位置設為平台水平中心；只計算水平座標，不改變 y 座標。
- 彈簧可沿用既有 `move_with_platform(dy)` 處理攝影機垂直位移。

## Entity: Player

本功能不新增資料欄位；既有著地、跳躍與碰撞邏輯維持不變。玩家碰到移動平台時仍沿用平台矩形的當下位置進行既有平台碰撞判定。

## 關聯與規則

- `Platform` 與 `Spring` 是可選一對多關聯：一個平台可附帶零個或一個彈簧；彈簧最多隸屬於一個平台。
- 彈簧生成時由建立平台的程式區段傳入平台物件。
- 移動平台只有上方新一般平台可在分數超過 50 時以 25% 概率建立。
- 例外平台：紅色特殊平台與遊戲開始平台不設定 `is_moving=True`。
