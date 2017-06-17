# API List
## ルームを開く
- `curl -X POST <url>/api/v0/rooms -d "name=<room_name>" -d "username=<user_name>"`でルーム作成
  * ルームが存在しない場合は`{"result": "created", "room_name":<room_name>}`が返ってくる。この際ルームが作成される。このときは、次項のGETで相手が到着するまで待ってください。
  * ルームが存在する場合は`{"result": "connected", "room_name": <room_name>}`が返ってくる。チャットの処理へ移行してくらさい。

- `curl -X GET <url>/api/v0/rooms -d "name=<room_name>" -d "username=<user_name>"`で、相方が到着したか確認
  * 相方が到着した場合は`{"result": "connected", "room_name": <room_name>}`が返ってくる。チャットの処理へ移行してください。
  * 相方が到着してない場合には`{"result": "waiting", "room_name": <room_name>}`が返ってくる。少し時間をおいて、もう一度GETしてくらはい

## チャットを行う
- `curl -X POST <url>/api/v0/rooms/{:roomname} -d "username=<username> -d "message=<message> -d "perfume=<true/false>"`でメッセージを投稿
  * 成功すると`{"result": "created"}`が返ってくる
- `curl -X GET <url>/api/v0/rooms/{:roomname}`でメッセージを取得
  * 今は100件分を取得
  * 基本は時間が最近からの順になっているはず
  * `[{"username":<username>,"message":<massage>,"perfume":<true/false>,"created_at":"0000-00-00T00:00:00.000Z"}, ...]`
## ルームを閉じる処理を書くべきだと思うが、とりあえずはなし