## 温度データの取得
下記に示すエンドポイントに対してGETリクエストを送ることで、温度の時系列データを取得することができます。  
エンドポイントのパラメータの一つであるデバイスIDを指定することで、複数あるセンシングデバイスの中から特定のデバイスに対してデータの取得を行うことができます。  
また、エンドポイントのパラメータ対して特定の日付や時間、データ取得間隔を指定することでデータ取得を柔軟に行うことができます。



### エンドポイントの形式
```
GET http://172.29.156.52/iotomato/api/v1/environment/devices/[device-id]/temperature
GET http://172.29.156.52/iotomato/api/v1/environment/devices/[device-id]/temperature/date/[start-date]/[end-date]/[detail-level]
GET http://172.29.156.52/iotomato/api/v1/environment/devices/[device-id]/temperature/date/[start-date]/[end-date]/[detail-level]/time/[start-time]/[end-time]
```

| パラメータ | 必須 | 説明 |
|---|---|---|
| **device-id**    | 必須  | 各センシングデバイスにつけられているユニークなID |
| **start-date**   | 必須  | データに対する取得期間の開始日 <br> フォーマットは**yyyy-mm-dd**で日付を指定するか取得したいデータが本日の場合は**today**でも可能  |
| **end-date**     | 必須  | データに対する取得期間の終了日 <br> フォーマットは**yyyy-mm-dd**で日付を指定するか取得したいデータが終日の場合は**1day**でも可能  |
| **detail-level** | 省略可 | データ取得の間隔 <br> 取得間隔は1秒、30秒、1分、30分、1時間の中から指定が可能 <br> フォーマットは **1sec**, **30sec**, **1min**, **30min**, **1hour** <br> このパラメータが省略された場合のデータ取得間隔は30分 |
| **start-time**   | 必須 | 取得したいデータ範囲の開始時間 <br> フォーマットは**HH:MM**で時間を指定 |
| **end-time**     | 必須 | 取得したいデータ範囲の終了時間 <br> フォーマットは**HH:MM**で時間を指定 |



### リクエストの例
**説明**  
デバイスIDが1のセンシングデバイスからリクエスト発生時における最新のデータ20件を返す

```
GET http://172.29.156.52/iotomato/api/v1/environment/devices/1/temperature
```


### レスポンスの例
```
{
  "response":
  {
    "temperature": [
    {
      "timestamp": "2020-03-31 14:34:32",
      "value": 20.2
    },
    {
      "timestamp": "2020-03-31 14:34:27",
      "value": 20.2
    },
    {
      "timestamp": "2020-03-31 14:34:24",
      "value": 20.2
    },
    {
      "timestamp": "2020-03-31 14:34:23",
      "value": 20.2
    },
    {
      "timestamp": "2020-03-31 14:34:20",
      "value": 20.2
    },
    {
      "timestamp": "2020-03-31 14:34:17",
      "value": 20.2
    },
    {
      "timestamp": "2020-03-31 14:34:12",
      "value": 20.2
    },
    {
      "timestamp": "2020-03-31 14:34:09",
      "value": 20.2
    },
    {
      "timestamp": "2020-03-31 14:34:08",
      "value": 20.2
    },
    {
      "timestamp": "2020-03-31 14:34:05",
      "value": 20.2
    },
    {
      "timestamp": "2020-03-31 14:34:02",
      "value": 20.2
    },
    {
      "timestamp": "2020-03-31 14:33:59",
      "value": 20.29
    },
    {
      "timestamp": "2020-03-31 14:33:56",
      "value": 20.2
    },
    {
      "timestamp": "2020-03-31 14:33:53",
      "value": 20.29
    },
    {
      "timestamp": "2020-03-31 14:33:50",
      "value": 20.29
    },
    {
      "timestamp": "2020-03-31 14:33:47",
      "value": 20.29
    },
    {
      "timestamp": "2020-03-31 14:33:44",
      "value": 20.29
    },
    {
      "timestamp": "2020-03-31 14:33:41",
      "value": 20.4
    },
    {
      "timestamp": "2020-03-31 14:33:36",
      "value": 20.5
    },
    {
      "timestamp": "2020-03-31 14:33:33",
      "value": 20.6
    }
    ],
　　 "unit": "deg C"
  }
}
```



### リクエストの例
**説明**  
デバイスIDが1のセンシングデバイスから2020年3月31日の終日に対するデータを1時間間隔で返す

```
GET http://172.29.156.52/iotomato/api/v1/environment/devices/1/temperature/date/2020-03-31/1day/1hour
```


### レスポンスの例
```
{
  "response": [
  {
    "date": "2020-03-31",
    "temperature": [
    {
      "timestamp": "2020-03-31 00:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 01:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 02:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 03:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 04:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 05:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 06:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 07:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 08:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 09:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 10:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 11:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 12:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 13:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 14:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 15:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 16:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 17:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 18:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 19:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 20:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 21:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 22:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 23:00:00",
      "value": xx.x
    }
    ],
    "unit": "deg C"
  }
  ]
}
```



### リクエストの例
**説明**  
デバイスIDが1のセンシングデバイスから2020年3月31日から2020年4月1日までのデータを1時間間隔で返す

```
GET http://172.29.156.52/iotomato/api/v1/environment/devices/1/temperature/date/2020-03-31/2020-04-01/1hour
```


### レスポンスの例
```
{
  "response": [
  {
    "date": "2020-03-31",
    "temperature": [
    {
      "timestamp": "2020-03-31 00:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 01:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 02:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 03:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 04:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 05:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 06:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 07:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 08:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 09:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 10:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 11:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 12:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 13:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 14:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 15:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 16:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 17:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 18:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 19:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 20:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 21:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 22:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 23:00:00",
      "value": xx.x
    }
    ],
    "unit": "deg C"
  },
  {
    "date": "2020-04-01",
    "temperature": [
    {
      "timestamp": "2020-04-01 00:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-01 01:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-01 02:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-01 03:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-01 04:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-01 05:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-01 06:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-01 07:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 08:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 09:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 10:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 11:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 12:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 13:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 14:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 15:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 16:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 17:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 18:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 19:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 20:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 21:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 22:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-31 23:00:00",
      "value": xx.x
    }
    ],
    "unit": "deg C"
  }
  ]
}
```



### リクエストの例
**説明**  
デバイスIDが1のセンシングデバイスから2020年3月31日21時から2020年4月1日3時までのデータを1時間間隔で返す

```
GET http://172.29.156.52/iotomato/api/v1/environment/devices/1/temperature/date/2020-03-31/2020-04-01/1hour/time/21:00/03:00
```


### レスポンスの例
```
{
  "response": [
  {
    "date": "2020-03-31",
    "temperature": [
    {
      "timestamp": "2020-03-31 21:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 22:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-03-31 23:00:00",
      "value": xx.x
    }
    ],
    "unit": "deg C"
  },
  {
    "date": "2020-04-01",
    "temperature": [
    {
      "timestamp": "2020-04-01 00:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-01 01:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-01 02:00:00",
      "value": xx.x
    },
    {
      "timestamp": "2020-04-01 03:00:00",
      "value": xx.x
    }
    ],
    "unit": "deg C"
  }
  ]
}
```
