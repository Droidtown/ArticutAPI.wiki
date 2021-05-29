# ArticutEXL 是 Excel 裡的 Articut 外掛
![](https://www.droidtown.co/static/public_img/ArticutEXL/ArticutEXL.png)

### 注意！Excel 需為 Office 365、Office for Mac 2019 或更新的版本才適用

透過 Script Lab 的外掛系統，ArticutAPI 和 Microsoft Excel 可整合在一起進行操作。大致上分成兩個階段：

## 階段一：環境準備
1. 在你的 Excel 中加入 Script Lab 功能 (本項操作只需做一次)
  - 開啟 Excel 程式，依序點擊 [插入 (Insert)] 和 [增益集 (Add-ins)]
![](https://www.droidtown.co/static/public_img/ArticutEXL/InitScriptLab01.png)
  - 在增益集的搜尋列中尋找 `Script lab` 按下搜尋後，找到 "Script Lab, a Microsoft Gra..." 並點擊 [新增]
![](https://www.droidtown.co/static/public_img/ArticutEXL/InitScriptLab02.png)
  - 接著，就能在你的 Excel 工具列中看到多了一個 `Script lab` 的選項了。
![](https://www.droidtown.co/static/public_img/ArticutEXL/InitScriptLab03.png)

2. 在 Script Lab 中加入 ArticutEXL 的功能 (本項操作只需做一次)
  - 依序點擊 [Script Lab] -> [Code] -> [Import] 分類  
![](https://www.droidtown.co/static/public_img/ArticutEXL/InstallArticutEXL01.png)
  - 接著在瀏覽器裡輸入 [https://bitly.com/ArticutEXL](https://bitly.com/ArticutEXL) 打開 ArticutEXL 的 Gist URL. 
![](https://www.droidtown.co/static/public_img/ArticutEXL/InstallArticutEXL02.png)
  - 找到網址列的 Gist URL
![](https://www.droidtown.co/static/public_img/ArticutEXL/InstallArticutEXL03.png)
  - 複製網址列的 Gist URL
![](https://www.droidtown.co/static/public_img/ArticutEXL/InstallArticutEXL04.png)
  - 回到 Excel 的介面中，點擊 Script Lab 上排最右方的 [Import]，將剛才複製的 URL 貼入下方的輸入欄，接著點擊最下面的 [Import] 鈕。
![](https://www.droidtown.co/static/public_img/ArticutEXL/InstallArticutEXL05.png)
  - 若跳出詢問您是否要「信任 (Trust)」這個程式的來源，請點擊 [Trust]
![](https://www.droidtown.co/static/public_img/ArticutEXL/InstallArticutEXL06.png)
  - 最後，依序點擊 [Run] -> [Run in this pane] 的按鈕，就全部完裝完成了。
![](https://www.droidtown.co/static/public_img/ArticutEXL/InstallArticutEXL07.png)

## 階段二：操作說明
1. 開啟一個新的 Excel 檔案
2. 啟動 Script Lab
3. 點擊 [Run]
4. 點擊 [Create Sheet] 
5. 填入使用者帳號/API_key
6. 點擊 [Run Articut]
7. 開始操作