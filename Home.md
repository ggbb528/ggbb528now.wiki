# 開發環境設置

## 前置作業

1. 安裝 [Node.js](https://nodejs.org/en/) (包含js套件管理工具 npm)
2. 將專案 clone 至本機, 指令如下 (或是推薦使用 [Github Desktop](https://desktop.github.com/))

   ```sh
   git clone https://github.com/ggbb528/ggbb528now.git
   ```

3. 專案 clone 下來後在專案根目錄下指令安裝相關的js套件

    ```sh
    npm install
    ```

## 基本說明

1. 此 Chrome 擴充套件根據 [Chrome Extension CLI](https://github.com/dutiyesh/chrome-extension-cli) 創建基本樣板後去修改
2. 已經有基本 webpack 設定, 因此開發測試與打包code只要底下兩個指令

* 開發測試 `npm run watch`
執行上面那行指令後再根據以下步驟可以在chrome的開法者模式中看見擴充套件

  1. 打開 chrome://extensions
  2. 將右上方的開法人員模式打開
  3. 點選載入未封裝項目
  4. 選擇 **ggbb528now/build** 
   
* 打包套件 `npm run build`
執行指令後再把 **build** 資料夾打包成 .zip 檔就可以上傳到 chrome 線上應用程式商店  >> [Chrome開發人員Dashboard](https://chrome.google.com/webstore/developer/dashboard)

