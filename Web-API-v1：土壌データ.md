
## エンドポイントの形式
```
GET http://172.29.156.52/iotomato/api/v1/soil
GET http://172.29.156.52/iotomato/api/v1/soil/devices
GET http://172.29.156.52/iotomato/api/v1/soil/devices/[device-id]
```

| パラメータ | 必須 | 説明 |
|---|---|---|
| **device-id** | 必須  | 各センシングデバイスにつけられているユニークなID |






## リクエストの例
```
GET http://172.29.156.52/iotomato/api/v1/soil
```

## レスポンスの例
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



## リクエストの例
```
GET http://172.29.156.52/iotomato/api/v1/soil/devices
```


## レスポンスの例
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



## リクエストの例
```
GET http://172.29.156.52/iotomato/api/v1/soil/devices/1
```


## レスポンスの例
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


