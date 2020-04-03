
## エンドポイントの形式
```
GET http://172.29.156.52/iotomato/api/v1/environment
GET http://172.29.156.52/iotomato/api/v1/environment/devices
GET http://172.29.156.52/iotomato/api/v1/environment/devices/[device-id]
```

| パラメータ | 必須 | 説明 |
|---|---|---|
| **device-id** | 必須  | 各センシングデバイスにつけられているユニークなID |






## リクエストの例
```
GET http://172.29.156.52/iotomato/api/v1/environment
```

## レスポンスの例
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
      ]
    }
}
```


