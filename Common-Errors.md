<h2>Errors in PtTracker.json</h2>

1. Please valadate your json file here https://jsonlint.com/ which will tell you if it has an error and what line it is on. 
2. The default config with 3 transfers should look like this 

```
{
  "General": {
    "StartingValue": "0.04",
	"Currency": "BTC",
	"UserId": "YOUR USER ID",
	"LicenseKey": "YOUR LICENSE KEY",
	"ExchangeName": "Binance",
	"BotName": ""
  },
  "Transfers": {
   "02/01/2018": "0.00",
   "02/02/2018": "0.00",
   "02/03/2018": "0.00"
  }
}
```

3. The most commor error is having improper spacing on lines or having an extra comma / missing a comma after each line in a string except the last.