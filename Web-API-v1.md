## 概要
IoTOMATOでは、デバイス部のセンシングデバイスから収集したデータをローカルサービス部で稼働しているサーバから取得するためのAPIを公開しています。  
学内ネットワークに接続されている場合、センサーデータを取得することができます。  
本ページでは、Web API version 1で取得可能なセンサーデータの種類について解説しています。  
各センサーデータの取得に対するAPIの仕様に関しましては　


## 取得可能なセンサデータの種類
取得可能なセンサデータ　大きく2つタイプにわけられる　
取り巻く　外気や　環境データ

土の中の


## 環境データについて
### [温度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF-%E6%B8%A9%E5%BA%A6)
単位は℃

### [湿度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF-%E6%B9%BF%E5%BA%A6)
単位は％

### [気圧](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF-%E6%B0%97%E5%9C%A7)
単位はhPa

### [照度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF-%E7%85%A7%E5%BA%A6)
単位はlux

### [二酸化炭素濃度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF-%E4%BA%8C%E9%85%B8%E5%8C%96%E7%82%AD%E7%B4%A0%E6%BF%83%E5%BA%A6)
単位はppm

### [水位](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF-%E6%B0%B4%E4%BD%8D)
タンクに溜まっている　水の　水位
単位はcm


## 土壌データついて


### [体積含水率](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E5%9C%9F%E5%A3%8C%E3%83%87%E3%83%BC%E3%82%BF-%E4%BD%93%E7%A9%8D%E5%90%AB%E6%B0%B4%E7%8E%87)
単位は%
### [電気伝導度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E5%9C%9F%E5%A3%8C%E3%83%87%E3%83%BC%E3%82%BF-%E9%9B%BB%E6%B0%97%E4%BC%9D%E5%B0%8E%E5%BA%A6)
単位はS/m
### [温度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E5%9C%9F%E5%A3%8C%E3%83%87%E3%83%BC%E3%82%BF-%E6%B8%A9%E5%BA%A6)
単位は℃