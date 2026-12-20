# 技術研究：移動平台

## 決策 1：在 Platform 類別新增移動資訊

- **Decision**：在 `Platform` 類別加入 `is_moving` 與 `speed` 屬性，並加入 `update(bg_x)` 方法。
- **Rationale**：沿用既有類別結構，能將移動平台判斷、水平移動及碰邊反向集中於同一型別，不需新增檔案或套件。
- **Alternatives considered**：將移動邏輯放在主迴圈或全域函式；但這會分散既有類別封裝，且不利於平台自行維護狀態，因此不採用。

## 決策 2：以方向量控制 speed

- **Decision**：預設水平速度為正 2；碰到左邊或右邊緣時將速度乘以 -1。
- **Rationale**：維持每幀約 3 像素移動，並可直接由 `speed` 正負表示移動方向，實作簡潔。
- **Alternatives considered**：另增 `direction` 屬性；規格只要求知道移動方向，`speed` 正負即可且符合類別導向的精簡需求。

## 決策 3：Spring 記住所屬平台

- **Decision**：在 `Spring` 新增 `platform` 屬性；生成彈簧時把平台傳入，並加入 `follow_platform()` 依平台中心重算彈簧水平位置。
- **Rationale**：彈簧中心可始終維持在平台中心上方，平台移動或碰邊反向時都能同步；攝影機只移動 y 座標，不影響相對水平位置。
- **Alternatives considered**：每幀只在平台移動後直接修改彈簧 rect；此方式較不一致，且彈簧需要具備平台關聯才能在後續移動中維持置中，因此不採用。

## 決策 4：移動平台只在新生成的一般平台中決定

- **Decision**：分數超過 50 時，在 `update_camera()` 新平台建立時先排除紅色特殊平台，再以 25% 機率建立移動平台；開始平台與重置平台維持一般不移動。
- **Rationale**：規格要求只讓上方新產生的一般平台具備機率移動；這個位置最能集中管理分數門檻與隨機判定。
- **Alternatives considered**：在平台建立完成後掃描並隨機改為移動平台；這可能意外改到開始平台或特殊平台，不符合例外規則。

## 決策 5：藍色圖片與回退繪圖

- **Decision**：載入 sprite 時將 `(0, 36, 116, 30)` 加入 `moving_platform`；繪製時優先縮放此圖片；未載入時繪製藍色 `(0, 120, 255)` 矩形。
- **Rationale**：沿用既有 sprite 載入與縮放流程，只需新增一個 sprite key，圖片失敗仍可維持清楚藍色識別。
- **Alternatives considered**：每次 draw 重讀圖片；成本較高且無法保持既有快取風格，因此不採用。

## 決策 6：更新順序

- **Decision**：主迴圈中在 `update_camera()` 後、玩家碰撞檢查前，先呼叫所有平台的 `update()`，再呼叫所有彈簧的 `follow_platform()`。
- **Rationale**：讓平台先完成每幀水平位移，再讓彈簧依平台中心更新，確保玩家碰撞檢查時位置一致。
- **Alternatives considered**：先更新彈簧再更新平台；可能讓當幀彈簧短暫落後，且碰撞結果不一致，因此不採用。

## 未解決項目

- 本功能規格、既有程式結構及章程均已提供，不存在 NEEDS CLARIFICATION 項目。
