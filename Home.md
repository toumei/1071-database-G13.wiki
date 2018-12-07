Welcome to the 1071-database-G13 wiki!

### 命名相關
* 學生宿舍網路維修管理系統，簡稱 **ResNetCMMS**
  * residence network (ResNet)
  * computerized maintenance management system (CMMS)

### 基本需求：
1. 基於web的DB操作
1. 資料需求
1. ER model
1. 關聯模式
1. demo測試資料
---

### 使用的套件
* mysql2
* passport
* passport-local
* passport-jwt
* jsonwebtoken
* axios
---

基礎流程：
1. 首頁：(假的)住輔組官網
    * 點選修繕系統
1. 登入頁面：sign in、sign up
    * 輸入學號、密碼
1. 維修系統
    * 一般使用者：list、add、search
      * 觀看自己目前的報修紀錄
      * 新增報修單 [範例](http://goo.gl/Zoqimd)
      * 查詢自己以前的報修紀錄
    * 工作人員：list、add、edit、search
      * 觀看目前的報修單，填寫其維修單 [範例](https://goo.gl/4TDbEA)
      * 新增、編輯、查詢報修單
    * 單位負責人：list、add、edit、delete、search
      * 觀看目前的報修單、審核維修單
      * CRUD 報修單、維修單
    * DB管理員：list、add、edit、delete、search
      * CRUD MySQL Table
---