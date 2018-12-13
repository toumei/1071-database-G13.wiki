### 寫 code 必做之事：
1. 開啟 VS code 打開到此專案
1. 在 git bash 上 git pull 更新本機檔案
1. 在 git bash 上 再次 git pull 一次 確認是否顯示 Already up to date.
1. 去 VS code 檢查檔案被更新的部分

### 上傳 github 必做之事：
1. git status (確認已修改的檔案)
1. git add . (新增檔案)
1. git commit -m "" (添加註解)
1. git push (上傳檔案)
   * 有上傳成功 
     1. git status (再次確認是否有沒新增到的檔案)
     1. git push (再次確認是否有顯示 Everything up-to-date)
   * 沒上傳成功
     1. git pull (先更新本機檔案，如果跑出一串奇怪東西請關掉程式直接去做步驟2)
     1. 去 VS code 檢查檔案
     1. git status (再次確認是否有沒新增到的檔案)
     1. git push (再次確認是否有顯示 Everything up-to-date)