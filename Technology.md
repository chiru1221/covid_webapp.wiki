# Internal Structure

- 概要  
![flow](https://github.com/chiru1221/covid_webapp/blob/main/fig/app_flow.png?raw=true)

- 動作の流れ（情報入力）  
1. ユーザーが情報を入力  
2. 情報をデータベースへ記録，および管理者へメールを送信  

- 動作の流れ（リマインド設定）  
1. ユーザーがリマインドを設定  
2. リマインダーを設定，設定した時間になったらSlackへリマインドを送信  