# 開發環境設置

## 前置作業

1. 安裝 [Node.js](https://nodejs.org/en/) (包含 js 套件管理工具 npm)
2. 將專案 clone 至本機, 指令如下 (或是推薦使用 [Github Desktop](https://desktop.github.com/))

   ```sh
   git clone https://github.com/ggbb528/ggbb528now.git
   ```

3. 專案 clone 下來後在專案根目錄下指令安裝相關的 js 套件

   ```sh
   npm install
   ```

## 環境變數設置

- 在專案根目錄新增一個 `.env` 檔案, 把 Twitch API 相關的變數填入其中
  
  ```env
  VITE_TWITCH_CLIENT_ID=<<Twitch申請的APP Client ID>>
  VITE_TWITCH_CLIENT_SECRET=<<Twitch申請的APP Client Secret>>
  ```

  ![envfile](img/4_env_files.png)

## 基本說明

~~1. 此 Chrome 擴充套件根據 [Chrome Extension CLI](https://github.com/dutiyesh/chrome-extension-cli) 創建基本樣板後去修改~~
~~2. 已經有基本 webpack 設定, 因此開發測試與打包 code 只要底下兩個指令~~

1. 此套件基於 [Vite Web Extension](https://github.com/JohnBra/vite-web-extension) 基本樣板改寫, 使用 Vite + React + Typescript + TailwindCSS 作為開發.

2. 開發與打包指令

- 開發測試 `npm run dev`
  執行指令後再根據以下步驟可以在 chrome 的開法者模式中看見擴充套件

  1. 打開 chrome://extensions
  2. 將右上方的開法人員模式打開
  3. 點選載入未封裝項目
  4. 選擇 **ggbb528now/dist**

- 打包套件 `npm run build`
  執行指令後再把 **dist** 資料夾打包成 .zip 檔就可以上傳到 chrome 線上應用程式商店 >> [Chrome 開發人員 Dashboard](https://chrome.google.com/webstore/developer/dashboard)

## 開發流程

1. `功能需求/bug修正` 會在 [projects](https://github.com/orgs/ggbb528/projects/1) 列表中, 把要做的項目 assign 給自己  
   如果是新增需求, 新增完後將項目從草稿狀態轉為 issue.
   ![projects](img/1_project.png)

2. Assign 給自己後可以點擊進該項需求的 issue 頁面, 右下角 `Development` 欄位點擊 `Create a branch` 創建該需求的 branch, 之後就可以把開發的 code commit 在該 branch 上.
   ![issue](img/2_issue.png)
   ![branch](img/3_create_branch.png)

3. 開發完後直接把 branch push 到 github, 然後再新增一個 pull request 把功能 merge 回 main branch. 大致看一下異動的程式碼有無問題, 沒問題自己審核 (本專案無 code review). 功能開發結束並成功合併後, 就可以把此 branch 從 github 上刪除.

## Branch

- `main` 此專案的主要分支
- `[id]-feature_branch` 需求分支, PR merge 後刪除
- `<version tag>` 標上 release version tag 並 push 後 github action 會自動幫忙 build 出 release package. 