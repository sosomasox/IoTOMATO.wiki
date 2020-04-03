## 概要
IoTOMATOのデバイス部では植物や野菜などを取り巻く土壌に関する土壌データを収集しています。  



## 土壌データに関するデータの取得
下記に示すエンドポイントに対してGETリクエストを送ることで、土壌データに関するデータを取得することができます。

### エンドポイントの形式
```
GET http://172.29.156.52/iotomato/api/v1/soil
```

### リクエストの例
**説明**  
土壌データを収集しているセンシングデバイスの個数とセンサーデータの種類を返す

```
GET http://172.29.156.52/iotomato/api/v1/soil
```


### レスポンスの例
```
{
  "response": 
    {
       "devices_num": 1,
       "sensor_type": [
         "vwc",
         "ec",
         "temperature"
       ]
    }
}
```



## 土壌データを収集するセンシングデバイスに関するデータの取得
下記に示すエンドポイントに対してGETリクエストを送ることで、土壌データを収集するセンシングデバイスに関するデータを取得することができます。  
エンドポイントのパラメータの一つであるデバイスIDを指定することで、複数あるセンシングデバイスの中から特定のデバイスに関するデータの取得を行うことができます。

### エンドポイントの形式
```
GET http://172.29.156.52/iotomato/api/v1/soil/devices
GET http://172.29.156.52/iotomato/api/v1/soil/devices/[device-id]
```

| パラメータ | 必須 | 説明 |
|---|---|---|
| **device-id** | 必須  | 各センシングデバイスにつけられているユニークなID |


### リクエストの例
**説明**  
土壌データを収集している全てのセンシングデバイスに関するデバイスIDと搭載されているセンサーの種類を返す

```
GET http://172.29.156.52/iotomato/api/v1/soil/devices
```


### レスポンスの例
```
{
  "response": [
    {
      "device_id": "1",
      "sensors": [
         "vwc",
         "ec",
         "temperature"
      ]
    }
  ]
}
```


### リクエストの例
**説明**  
土壌データを収集している特定のセンシングデバイスに関するデバイスIDと搭載されているセンサーの種類を返す

```
GET http://172.29.156.52/iotomato/api/v1/soil/devices/1
```


### レスポンスの例
```
{
  "response": 
    {
      "device_id": "1",
      "sensors": [
         "vwc",
         "ec",
         "temperature"
      ]
    }
}
```



## 土壌データに関するセンサーデータの取得方法について
土壌データに関するセンサーデータの取得方法につきましては下記のリンクを参照してください。

- ### [体積含水率](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1%EF%BC%9A%E5%9C%9F%E5%A3%8C%E3%83%87%E3%83%BC%E3%82%BF%E3%80%80%E4%BD%93%E7%A9%8D%E5%90%AB%E6%B0%B4%E7%8E%87) \[%\]
- ### [電気伝導度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1%EF%BC%9A%E5%9C%9F%E5%A3%8C%E3%83%87%E3%83%BC%E3%82%BF%E3%80%80%E9%9B%BB%E6%B0%97%E4%BC%9D%E5%B0%8E%E5%BA%A6) \[S/m\]
- ### [温度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1%EF%BC%9A%E5%9C%9F%E5%A3%8C%E3%83%87%E3%83%BC%E3%82%BF%E3%80%80%E6%B8%A9%E5%BA%A6) \[℃\]