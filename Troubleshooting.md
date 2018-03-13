<h2>Console says error in PtTracker.json</h2>

1. Please valadate your json file here https://jsonlint.com/ which will tell you if it has an error and what line it is on. 
2. The default config with 3 transfers should look like this 

```
{
  "General": {
    "UserId": "123456",
    "LicenseKey": "XXXX-XXXX-XXXX-XXXX",
    "BotName": "",
    "Port": 3000,
    "FiatCurrency": "USD",
    "SslEnabled": "false"
  },
  "ProfitTrailer": {
    "WebUrl": "http://localhost:8081",
    "WebPassword": "letmein"
  },
  "Transfers": {
    "01/01/2018": 0.01,
    "01/02/2018": 0.01,
    "01/03/2018": 0.01
  }
}
```

3. The most commor error is having improper spacing on lines or having an extra comma / missing a comma after each line in a string except the last.