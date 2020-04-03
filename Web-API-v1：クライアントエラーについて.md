## クライアントエラーについて

### センシングデバイスが収集していないセンサーデータに対してリクエストした際のエラーメッセージ例
```
HTTP/1.1 404 Not Found

{
  "message": "Not Found"
  "documentation_url": "https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1%EF%BC%9A%E3%82%AF%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%83%88%E3%82%A8%E3%83%A9%E3%83%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#%E3%82%BB%E3%83%B3%E3%82%B7%E3%83%B3%E3%82%B0%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%81%8C%E5%8F%8E%E9%9B%86%E3%81%97%E3%81%A6%E3%81%84%E3%81%AA%E3%81%84%E3%82%BB%E3%83%B3%E3%82%B5%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AB%E5%AF%BE%E3%81%97%E3%81%A6%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%81%97%E3%81%9F%E9%9A%9B%E3%81%AE%E3%82%A8%E3%83%A9%E3%83%BC%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E4%BE%8B"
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