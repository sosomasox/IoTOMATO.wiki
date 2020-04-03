## クライアントエラーについて

### 存在しないデータを取得しようとした際のエラーメッセージ例
```
HTTP/1.1 404 Not Found

{
  "message": "Not Found"
  "documentation_url": ""
}
```

### 対応していない形式のエンドポイントにアクセスした際のエラーメッセージ例
```
HTTP/1.1 400 Bad Request

{
  "message": "Bad Request"
  "documentation_url": ""
}
```