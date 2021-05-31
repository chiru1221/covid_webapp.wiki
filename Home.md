# Welcome to the covid_webapp wiki!

- 入退出の報告  
![base](https://github.com/chiru1221/covid_webapp/blob/main/fig/base.gif?raw=true)

- 換気時刻の報告  
最終退出者の帰宅報告後，換気時刻の確認画面へ遷移し換気時刻が報告される．
![ventil](https://github.com/chiru1221/covid_webapp/blob/main/fig/ventilation.gif?raw=true)

- 換気時刻の確認  
以下の URL から，換気時刻の管理ができる．  
確定を押しても報告はされない．  
`http://~~~/ventilation`

- リマインダー  
以下の URL から，slack へ換気時刻のリマインドを設定できる．  
`http://~~~/remind?minutes`  
パラメータ minutes を指定することで何分後が設定できる．  
デフォルトは 120 分．  

- 居残り検知  
23:55 に退出していない場合，slack へ通知が流れると同時に，換気時刻の報告が行われる．  
退出報告忘れの場合は，日付時刻を修正し報告しておくこと．  
まだ居残る場合は，一度退出報告をし，日付が変わってから入室報告を行う必要がある．  

- 入退出の報告（簡易版）  
以下の URL にいくつかパラメータを指定することで，  
入退出の報告をワンクリックで行うことができる．  
`http://~~~/direct`  
    - パラメータ  
    name: 名前  
    kind: 報告内容，{検温 or 手洗い or 帰宅}  
    temp: 検温結果（検温のみ）  

- 行動サイクルによるアクセス拒否  
検温 -> 手洗い -> 帰宅 のサイクルで報告を受け付ける．  
ネットワークのエラーなど，別の方法で報告した場合は時刻を修正し，  
"別でメール送信済み"項目にチェックをいれ報告を行う必要がある．  
