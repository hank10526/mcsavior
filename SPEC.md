專案規格書：麥當勞月底救星（預算飽足感最大化配餐器）1. 專案概述與作業規範專案名稱：McSavior 麥當勞月底救星核心目標：使用者輸入「預算上限」與「優惠持有狀態」，系統在預算內透過演算法自動組合出飽足感（總熱量/份量）最大化的台灣麥當勞餐點組合。技術與部署規範（配合課程作業要求）：單一檔案架構：所有 HTML 結構、CSS 樣式與 JavaScript 邏輯、菜單資料必須全部整合在單一 index.html 檔案中（不拆分成多個 .css 或 .js 檔）。零依賴直接運行：本機雙擊 index.html 即可透過瀏覽器正常開啟與互動操作，無需架設後端伺服器。GitHub Pages 部署：上傳至 GitHub Repository 根目錄後，開啟 GitHub Pages 即可直接公開訪問。2. 檔案結構與內嵌資料設計2.1 專案目錄結構mcsavior/
├── index.html   # 核心網頁（內含 HTML + <style> CSS + <script> JS 與菜單資料）
└── SPEC.md      # 本專案規格書
2.2 內建菜單資料結構（寫在 <script> 內的 MENU_DATA 物件）為確保單一 index.html 離線也能運作，將最新台灣麥當勞菜單直接定義為 JavaScript 物件（同時支援選配的「價格微調彈窗」，方便日後手動改價）：const MENU_DATA = {
  last_updated: "2026-12-01",
  // 1. 一般單點
  single_items: [
    { id: "b01", name: "吉事漢堡", category: "main", price: 48, kcal: 300, satiety_score: 35 },
    { id: "b02", name: "麥香鷄", category: "main", price: 48, kcal: 360, satiety_score: 40 },
    { id: "b03", name: "麥香魚", category: "main", price: 52, kcal: 330, satiety_score: 38 },
    { id: "b04", name: "雙層牛肉吉事堡", category: "main", price: 69, kcal: 450, satiety_score: 55 },
    { id: "b05", name: "勁辣鷄腿堡", category: "main", price: 78, kcal: 490, satiety_score: 60 },
    { id: "b06", name: "大麥克", category: "main", price: 78, kcal: 550, satiety_score: 65 },
    { id: "s01", name: "小薯", category: "side", price: 40, kcal: 230, satiety_score: 25 },
    { id: "s02", name: "中薯", category: "side", price: 50, kcal: 330, satiety_score: 35 },
    { id: "s03", name: "大薯", category: "side", price: 66, kcal: 470, satiety_score: 50 },
    { id: "s04", name: "麥克鷄塊(6塊)", category: "side", price: 66, kcal: 270, satiety_score: 35 },
    { id: "s05", name: "蘋果派", category: "side", price: 38, kcal: 230, satiety_score: 25 },
    { id: "d01", name: "小杯玉米湯", category: "drink", price: 42, kcal: 90, satiety_score: 15 },
    { id: "d02", name: "中杯可樂", category: "drink", price: 38, kcal: 150, satiety_score: 10 }
  ],
  // 2. 超值全餐（主餐 + 中薯 + 中飲）
  combo_meals: [
    { id: "c01", name: "雙層牛肉吉事堡+中薯+中飲", price: 134, kcal: 930, satiety_score: 100 },
    { id: "c02", name: "勁辣鷄腿堡+中薯+中飲", price: 143, kcal: 970, satiety_score: 105 },
    { id: "c03", name: "大麥克+中薯+中飲", price: 143, kcal: 1030, satiety_score: 110 }
  ],
  // 3. 1+1 星級點 ($50 / $69)
  one_plus_one: {
    tier_50: {
      price: 50,
      red_zone: [
        { name: "吉事漢堡", orig_price: 48, kcal: 300, satiety_score: 35 },
        { name: "麥香鷄", orig_price: 48, kcal: 360, satiety_score: 40 },
        { name: "麥克鷄塊(4塊)", orig_price: 48, kcal: 180, satiety_score: 25 }
      ],
      white_zone: [
        { name: "小杯玉米湯", orig_price: 42, kcal: 90, satiety_score: 15 },
        { name: "小杯可樂", orig_price: 33, kcal: 110, satiety_score: 8 }
      ]
    },
    tier_69: {
      price: 69,
      red_zone: [
        { name: "雙層牛肉吉事堡", orig_price: 69, kcal: 450, satiety_score: 55 },
        { name: "麥克鷄塊(6塊)", orig_price: 66, kcal: 270, satiety_score: 35 },
        { name: "勁辣香鷄翅(2塊)", orig_price: 49, kcal: 260, satiety_score: 30 }
      ],
      white_zone: [
        { name: "小薯", orig_price: 40, kcal: 230, satiety_score: 25 },
        { name: "小杯玉米湯", orig_price: 42, kcal: 90, satiety_score: 15 }
      ]
    }
  },
  // 4. 甜心卡（買 A 送 B）
  sweetheart_card: {
    zone_a: [
      { name: "大薯", price: 66, kcal: 470, satiety_score: 50 },
      { name: "麥克鷄塊(6塊)", price: 66, kcal: 270, satiety_score: 35 },
      { name: "大杯可樂", price: 45, kcal: 210, satiety_score: 12 }
    ],
    zone_b: [
      { name: "小薯", orig_price: 40, kcal: 230, satiety_score: 25 },
      { name: "蛋捲冰淇淋", orig_price: 18, kcal: 140, satiety_score: 15 },
      { name: "中杯飲料", orig_price: 38, kcal: 150, satiety_score: 10 }
    ]
  }
};
3. 核心演算法與功能需求3.1 飽足感最大化演算法（背包問題變形）輸入條件：budget：預算上限（預設 150 元，支援滑桿與數字輸入，範圍 50 ~ 500 元）。hasSweetheartCard：是否持有甜心卡（Boolean，預設開啟）。mustHaveDrink：是否強制至少包含一杯飲料或湯品（Boolean，預設開啟，避免配出全乾糧）。候選池生成：將「一般單點」、「超值全餐」加入候選池（記錄原價 orig_price 與實際花費 price）。將「1+1 星級點 ($50 / $69)」的紅區與白區兩兩配對，生成獨立組合包加入候選池。若 hasSweetheartCard == true，將「甜心卡 A區 + B區」配對生成買一送一組合包加入候選池。最佳化計算（動態規劃 / 貪婪回溯 + 隨機變化）：目標函數：在 $\sum \text{Price} \le \text{Budget}$ 的條件下，最大化 $\sum \text{satiety\_score}$（次要指標為總熱量 $\text{kcal}$）。防呆限制：同一個單品或優惠組合最多重複 2 次（避免預算 300 元全部配成 6 組 1+1 麥香雞）。產出結果：計算出 Top 3 推薦組合（第 1 名為最高飽足感「最強飽足王」，第 2、3 名透過權重微調提供「不同主食變化」）。3.2 前端 UI / UX 規格（寫在 <style> 中）視覺風格：採用麥當勞經典紅（#DA291C）、起司黃（#FFC72C）搭配溫暖米白底色，RWD 響應式設計（手機與電腦皆可順暢操作）。互動控制台：預算輸入框 + 同步滑桿 + 快速金額按鈕（$100、$150、$200、$300）。開關切換（Toggle）：我有甜心卡、一定要有飲料/湯。主按鈕：「🍔 一鍵幫我配餐」與「🎲 換一組試試」。結果展示區（卡片式點餐攻略）：每張推薦卡片清楚顯示：組合總價、預算剩餘、總熱量 (kcal)、飽足感指數，以及現省金額徽章（原價總和 - 實際花費）。條列式點餐步驟（例如：1. [1+1星級點 $50] 麥香鷄 + 小杯玉米湯、2. [甜心卡 $66] 買大薯 送 小薯），讓使用者在點餐機可以直接照按。自訂價格小工具（加分互動功能）：提供一個可收合的「⚙️ 調整菜單價格」彈窗，讓使用者在網頁上就能修改品項價格並存入瀏覽器 localStorage（附帶一鍵恢復預設值按鈕），解決單檔版日後漲價的維護問題。4. Vibe Coding 與 GitHub Pages 執行步驟步驟一：使用 AI 生成單一 index.html將本規格書貼給 AI，並下達以下 Prompt：「請根據這份 SPEC.md，幫我寫出一個完整的單一檔案 index.html。所有的 CSS 請放在 <style> 標籤內，所有的 JavaScript 與 MENU_DATA 請放在 <script> 標籤內。確保不依賴任何外部本地檔案，雙擊 index.html 就能直接開啟並流暢操作。」步驟二：本機測試將 AI 產出的程式碼存為 index.html。直接雙擊開啟，測試不同預算（如 $80、$150、$250）、切換甜心卡開關，確認配餐結果與金額計算正確。步驟三：上傳至 GitHub 並開啟 GitHub Pages在 GitHub 建立一個新的公開 Repository（例如 mcdonalds-saver）。上傳 index.html（以及這份 SPEC.md 作為專案說明文件）。前往 Repository 的 Settings → Pages → 在 Branch 選擇 main 與 / (root) 後點擊 Save。等待約 1 分鐘取得公開網址，即可分享給同學與老師操作！