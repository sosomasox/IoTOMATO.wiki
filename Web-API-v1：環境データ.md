## 概要
IoTOMATOのデバイス部では植物や野菜などを取り巻く環境に関する環境データを収集しています。  



## 環境データに関するデータの取得
下記に示すエンドポイントに対してGETリクエストを送ることで、環境データに関するデータを取得することができます。

### エンドポイントの形式
```
GET http://172.29.156.52/iotomato/api/v1/environment
```

### リクエストの例
**説明**  
環境データを収集しているセンシングデバイスの個数とセンサーデータの種類を返す

```
GET http://172.29.156.52/iotomato/api/v1/environment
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



## 環境データを収集するセンシングデバイスに関するデータの取得
下記に示すエンドポイントに対してGETリクエストを送ることで、環境データを収集するセンシングデバイスに関するデータを取得することができます。  
エンドポイントのパラメータの一つであるデバイスIDを指定することで、複数あるセンシングデバイスの中から特定のデバイスに関するデータの取得を行うことができます。

### エンドポイントの形式
```
GET http://172.29.156.52/iotomato/api/v1/environment/devices
GET http://172.29.156.52/iotomato/api/v1/environment/devices/[device-id]
```

| パラメータ | 必須 | 説明 |
|---|---|---|
| **device-id** | 必須  | 各センシングデバイスにつけられているユニークなID |


### リクエストの例
**説明**  
環境データを収集している全てのセンシングデバイスに関するデバイスIDと搭載されているセンサーの種類を返す

```
GET http://172.29.156.52/iotomato/api/v1/environment/devices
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
環境データを収集している特定のセンシングデバイスに関するデバイスIDと搭載されているセンサーの種類を返す

```
GET http://172.29.156.52/iotomato/api/v1/environment/devices/1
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



## 環境データに関するセンサーデータの取得方法について
環境データに関するセンサーデータの取得方法につきましては下記のリンクを参照してください。

- ### [温度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1%EF%BC%9A%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF%E3%80%80%E6%B8%A9%E5%BA%A6) \[℃\]
- ### [湿度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1%EF%BC%9A%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF%E3%80%80%E6%B9%BF%E5%BA%A6) \[％\]
- ### [気圧](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1%EF%BC%9A%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF%E3%80%80%E6%B0%97%E5%9C%A7) \[hPa\]
- ### [照度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1%EF%BC%9A%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF%E3%80%80%E7%85%A7%E5%BA%A6) \[lux\]
- ### [二酸化炭素濃度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1%EF%BC%9A%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF%E3%80%80%E4%BA%8C%E9%85%B8%E5%8C%96%E7%82%AD%E7%B4%A0%E6%BF%83%E5%BA%A6) \[ppm\]
- ### [水位](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1%EF%BC%9A%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF%E3%80%80%E6%B0%B4%E4%BD%8D) \[cm\]