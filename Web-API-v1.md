## 概要
IoTOMATOでは、デバイス部のセンシングデバイスから収集したデータをローカルサービス部で稼働しているサーバから取得するためのAPIを公開しています。  
学内ネットワークに接続されている場合、センサーデータを取得することができます。  
本ページではWeb API v1で取得可能なセンサーデータについて説明します。  
**センサーデータを取得する各APIの仕様に関しましてはセンサーデータの種類に対して張られているリンクから閲覧できます。**



## エンドポイントの形式
データ取得に関するエンドポイントに対しては3つの形式に対応しています。
環境データ
```
GET http://172.29.156.52/iotomato/api/v1/environment/devices
GET http://172.29.156.52/iotomato/api/v1/environment/devices/[device-id]
```

| パラメータ | 必須 | 説明 |
|---|---|---|
| **device-id**    | 必須  | 各センシングデバイスにつけられているユニークなID |





## リクエストの例
```
GET http://172.29.156.52/iotomato/api/v1/environment/devices
```


## レスポンスの例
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
      ],
      "sensing_interval": 3
    },
    {
      "device_id": "2",
      "sensors": [
        "temperature",
        "humidity",
        "light"
      ],
      "sensing_interval": 3
    },
    {
      "device_id": "3",
      "sensors": [
        "temperature",
        "humidity",
        "light"
      ],
      "sensing_interval": 3
    },
    {
      "device_id": "4",
      "sensors": [
        "temperature",
        "humidity",
        "pressure"
      ],
      "sensing_interval": 1
    }   
  ]
}
```



## リクエストの例
```
GET http://172.29.156.52/iotomato/api/v1/environment/devices/1
```


## レスポンスの例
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
      ],
      "sensing_interval": 3
    }
}
```



## センサデータの種類
- ### [温度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E6%B8%A9%E5%BA%A6) \[℃\]
- ### [湿度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E6%B9%BF%E5%BA%A6) \[％\]
- ### [気圧](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E6%B0%97%E5%9C%A7) \[hPa\]
- ### [照度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%85%A7%E5%BA%A6) \[lux\]
- ### [二酸化炭素濃度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E4%BA%8C%E9%85%B8%E5%8C%96%E7%82%AD%E7%B4%A0%E6%BF%83%E5%BA%A6) \[ppm\]
- ### [水位](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E6%B0%B4%E4%BD%8D) \[cm\]
