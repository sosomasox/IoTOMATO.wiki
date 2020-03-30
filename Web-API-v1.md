## 概要
IoTOMATOでは、デバイス部のセンシングデバイスから収集したデータをローカルサービス部で稼働しているサーバから取得するためのAPIを公開しています。  
学内ネットワークに接続されている場合、センサーデータを取得することができます。  
本ページではWeb API v1で取得可能なセンサーデータについて説明します。  
**センサーデータを取得する各APIの仕様に関しましてはセンサーデータの種類に対して張られているリンクから閲覧できます。**


## センサデータの種類
APIで取得可能なセンサデータは大きく2種類に分けられます。  
栽培している植物や野菜を取り巻く環境に関する**環境データ**と土壌に関する**土壌データ**です。


## 環境データについて
環境データは、栽培している植物や野菜を取り巻く**環境**に関するデータです。

- ### [温度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF-%E6%B8%A9%E5%BA%A6) \[℃\]

- ### [湿度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF-%E6%B9%BF%E5%BA%A6) \[％\]

- ### [気圧](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF-%E6%B0%97%E5%9C%A7) \[hPa\]

- ### [照度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF-%E7%85%A7%E5%BA%A6) \[lux\]

- ### [二酸化炭素濃度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF-%E4%BA%8C%E9%85%B8%E5%8C%96%E7%82%AD%E7%B4%A0%E6%BF%83%E5%BA%A6) \[ppm\]

- ### [水位](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E7%92%B0%E5%A2%83%E3%83%87%E3%83%BC%E3%82%BF-%E6%B0%B4%E4%BD%8D) \[cm\]


## 土壌データついて
環境データは、栽培している植物や野菜を取り巻く**土壌**に関するデータです。

- ### [体積含水率](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E5%9C%9F%E5%A3%8C%E3%83%87%E3%83%BC%E3%82%BF-%E4%BD%93%E7%A9%8D%E5%90%AB%E6%B0%B4%E7%8E%87) \[%\]

- ### [電気伝導度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E5%9C%9F%E5%A3%8C%E3%83%87%E3%83%BC%E3%82%BF-%E9%9B%BB%E6%B0%97%E4%BC%9D%E5%B0%8E%E5%BA%A6) \[S/m\]

- ### [温度](https://github.com/izewfktvy533zjmn/IoTOMATO/wiki/Web-API-v1-:-%E5%9C%9F%E5%A3%8C%E3%83%87%E3%83%BC%E3%82%BF-%E6%B8%A9%E5%BA%A6) \[℃\]