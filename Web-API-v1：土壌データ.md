## 概要
IoTOMATOのデバイス部では植物や野菜などを取り巻く _**"土壌"**_ に関する**土壌データ**を収集しています。  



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
       "devices_num": 4,
       "sensor_type": [
        "temperature",
        "humidity",
        "pressure",
        "light",
        "co2",
        "water_level"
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
        "temperature",
        "humidity",
        "pressure",
        "light",
        "co2",
        "water_level"
      ]
    },
    {
      "device_id": "2",
      "sensors": [
        "temperature",
        "humidity",
        "light"
      ]
    },
    {
      "device_id": "3",
      "sensors": [
        "temperature",
        "humidity",
        "light"
      ]
    },
    {
      "device_id": "4",
      "sensors": [
        "temperature",
        "humidity",
        "pressure"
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
        "temperature",
        "humidity",
        "pressure",
        "light",
        "co2",
        "water_level"
      ]
    }
}
```