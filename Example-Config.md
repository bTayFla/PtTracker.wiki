This is an example config. You can use this to set up your own instance of PtTracker.

If you are having issues, please see our [Troubleshooting guide](https://github.com/bTayFla/PtTracker/wiki/Troubleshooting)

```
{
  "General": {
    "BotName": "My Bot",
    "Port": 8082,
    "Password": "My-PtTracker-Password",
    "FiatCurrency": "USD",
    "SslEnabled": "false",
    "LogLevel": "info",
    "PtDataSyncSecs": 15,
    "ConfigSyncSecs": 5,
    "TimeFormat": 24
  },
  "ProfitTrailer": {
    "WebUrl": "http://localhost:8081",
    "ServerApiToken": "letmein",
    "License": "abc123",
    "Exchange": "BINANCE"
  },
  "Transfers": {
    "01/01/2018": 1,
    "06/15/2018": -0.3,
    "12/30/2018": 0.8
  }
}
```