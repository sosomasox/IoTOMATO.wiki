# Temperature Time Series

## Get Temperature Intraday Time Series
The Get Temperature Intraday Time Series endpoint returns the intraday time series for a given resource in the format requested.  
If your application has the appropriate access, your calls to a time series endpoint for a specific day (by using start and end dates on the same day or a period of 1d), the response will include extended intraday values with a one-second detail level for that day.  

### Resource URLs
There are four acceptable formats for retrieving time series data:

```
GET http://172.29.156.52/leaf-eye/api/v0/temperature/date/[date]/[end-date]/[detail-level]  
GET http://172.29.156.52/leaf-eye/api/v0/temperature/date/[date]/[end-date]/[detail-level]/time/[start-time]/[end-time]  
GET http://172.29.156.52/leaf-eye/api/v0/temperature/date/[date]/1d/[detail-level] 
GET http://172.29.156.52/leaf-eye/api/v0/temperature/date/[date]/1d/[detail-level]/time/[start-time]/[end-time]  
```

### Parameters
| Parameter | Description |
|------|--------|
| **date** |  The date, in the format yyyy-mm-dd or today.  |
| **detail-level** |  Number of data points to include. Only 1sec. Optional.  |
| **start-time** |  The start of the period, in the format HH:MM:SS. Optional.  | 
| **end-time** |  The end of the period, in the format HH:MM:SS. Optional.  | 

### Example Request
```
GET http://172.29.156.52/leaf-eye/api/v0/temperature/date/2020-03-10/1d/1sec/time/00:00:00/00:00:10  
```

### Example Response
```
{
 "temperature": [
  {
   "timestamp": "2020-03-10 00:00:00",
   "temperature": 20.45
  },
  {
   "timestamp": "2020-03-10 00:00:01",
   "temperature": 20.45
  },
  {
   "timestamp": "2020-03-10 00:00:02",
   "temperature": 20.45
  },
  {
   "timestamp": "2020-03-10 00:00:03",
   "temperature": 20.45
  },
  {
   "timestamp": "2020-03-10 00:00:04",
   "temperature": 20.45
  },
  {
   "timestamp": "2020-03-10 00:00:05",
   "temperature": 20.45
  },
  {
   "timestamp": "2020-03-10 00:00:06",
   "temperature": 20.45
  },
  {
   "timestamp": "2020-03-10 00:00:07",
   "temperature": 20.45
  },
  {
   "timestamp": "2020-03-10 00:00:08",
   "temperature": 20.45
  },
  {
   "timestamp": "2020-03-10 00:00:09",
   "temperature": 20.45
  }
 ]
}
```