# 俄羅斯方塊遊戲開發計畫 (Premium Tetris)

這是一個基於 HTML5 Canvas、CSS3 和 Vanilla JavaScript 的現代化俄羅斯方塊遊戲。

## 使用者需求確認
- [x] 純 HTML (HTML/JS/CSS)
- [x] 箭頭控制 (上下左右)
- [x] 音效支援 (消除、旋轉、下落、遊戲結束)
- [x] 豐富色彩 (高品質配色)
- [x] 預覽下一個方塊 (Next Piece)
- [x] 儲存方塊 (Hold Piece)
- [x] 直接下落 (Hard Drop)
- [x] 左右旋轉 (順時針與逆時針)

## 視覺設計方案 (Rich Aesthetics)
- **配色**：採用深色模式，方塊使用霓虹配色 (Neon Colors)。
- **特效**：
  - 方塊發光效果 (Drop Shadows / Glow)。
  - 玻璃擬態 (Glassmorphism) 的側邊資訊欄。
  - 消除行時的粒子或閃爍動畫。
- **字體**：使用 Google Fonts (Inter 或 Outfit)。

## 技術實作細節
### 1. 遊戲邏輯 (Core Logic)
- **矩陣系統**：10x20 的網格。
- **方塊定義**：標準的 I, J, L, O, S, T, Z 七種方塊。
- **旋轉系統**：實作 SRS (Super Rotation System) 的簡化版，確保旋轉手感順暢。
- **碰撞偵測**：精確的邊界與方塊堆疊碰撞判斷。

### 2. 介面結構 (UI Structure)
- `index.html`: 主結構，整合 CSS 與 JS。

### 3. 音效處理
- 使用 Web Audio API 生成合成音效，確保無需外部音訊檔即可運作。

## 驗證計畫
### 自動化測試
- 測試方塊旋轉邊界條件。
- 測試消除行邏輯。

### 手動測試
- 確認各按鍵功能正常 (上下左右、空白、C)。
- 確認音效觸發時機。
- 確認 UI 在不同螢幕尺寸下的響應式表現。
