# API設計

|メソッド|エンドポイント|機能|その他|
|---|---|---|---|
|GET|/users |全ユーザー取得|
|GET|/answers?user_id|あるユーザーの回答を取得する|
|POST|/answer|ユーザーの回答を送信する|bodyにtheme_id,user_id,回答内容を含めて送る
|GET|/user/user_id|ユーザー情報を取得|
|POST|/user|ユーザー情報を登録(bodyにuser_idとnameを含める)|
|GET|/theme/theme_id|お題を取得|
|GET|/answer?from_user_id=1&to_user_id=2&theme_id=1|回答画面への遷移|

# DB
|Table|column|
|---|---|
|User|id|
||name|
||is_new|
|Theme|id|
||name|
|Answer|id|
||content|
||user_id|
||theme_id|

# slack通知
- 最初の人（新規メンバー）への回答の要求
- 指名が入った人へ回答の要求

クエリパラメータ：送った人、受け取る人、お題のID(theme_id)