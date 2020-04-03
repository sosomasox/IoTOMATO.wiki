## クライアントエラーについて

### センシングデバイスが収集していないセンサーデータに対してリクエストした際のエラーメッセージ例
```
HTTP/1.1 404 Not Found

{
  "message": "Not Found"
  "documentation_url": ""
}
```

### 存在しないURIにアクセスした際のエラーメッセージ例
```
HTTP/1.1 400 Bad Request

{
  "message": "Bad Request"
  "documentation_url": ""
}
```