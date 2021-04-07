※ 2021/04/07時点での情報

基本的な部分として6つのendpointを用意しています

```
GET  /v1/sources/:id/feeds # feedの一覧を取得
GET  /v1/sources/          # 登録済みRSSの一覧を取得
POST /v1/sources/          # 新しいRSSの登録
POST /v1/sources/:id/feeds # 新しいfeedの登録（batch処理などでcallされることを想定）
POST /v1/sources/preview   # RSSのpreviewを取得（登録処理はしない）
POST /v1/sources/:id/feeds/:feed_id/interest # クリックされたfeedの登録
``` 

コマンド例
```
# GET  /v1/sources/:source_id/feeds
curl -X GET -H "Content-Type: application/json" localhost:10330/v1/sources/1/feeds

# GET  /v1/sources/
curl -X GET -H "Content-Type: application/json" localhost:10330/v1/sources

# POST /v1/sources/preview
curl -X POST -H "Content-Type: application/json" -d '{"url":"https://b.hatena.ne.jp/hotentry/it.rss"}' localhost:10330/v1/preview
```