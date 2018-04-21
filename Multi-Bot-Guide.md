Read this then follow the exact same setup guide as per your OS!

1. Make sure to add 1 to the port so that the first bot is on 3000 and second is 3001 and so on... If you mess this up the tracker will not launch!
2. Make sure to change the WebUrl as per each pt bot you want this to pull from! If you mess this up you will pull data from the wrong bot! 
3. Also make sure to change the WebPassword, License, and Exchange or else there will be more issues!

```
{
  "General": {
    "BotName": "",
    "Port": 3000,
    "FiatCurrency": "USD",
    "SslEnabled": "false",
    "LogLevel": "info",
    "PtDataSyncSecs": 15,
    "ConfigSyncSecs": 5
  },
  "ProfitTrailer": {
    "WebUrl": "http://localhost:8081",
    "WebPassword": "letmein",
    "License": "abc123",
    "Exchange": "BINANCE"
  },
  "Transfers": {
    "01/01/2018": 0.01,
    "06/15/2018": -0.01,
    "12/30/2018": 0.01
  }
}
```