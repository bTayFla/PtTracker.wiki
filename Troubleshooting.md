<h2>Console says "There was a Problem reading PtTracker configuration file: Unexpected string in JSON"</h2>

<img src="https://media.discordapp.net/attachments/415769827941154827/423195885569179648/unknown.png">

1. Please valadate your json file here https://jsonlint.com/ which will tell you if it has an error and what line it is on. 

2. The default config with 3 transfers should look like this 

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

3. The most commor error is having improper spacing on lines or having an extra comma / missing a comma after each line in a string except the last.

<h2>Console says can not log into ProfitTrailer</h2>

1. Stop the PtTracker application.

2. Make sure your WebUrl is correct WITH the correct port ending.

3. Make sure your WebPassword is correct.

4. Make sure PT is running.

5. Start the PtTracker application.

<h2>Nothing shows up in the monitoring screen when I run</h2>

1. Refresh the page and wait 30 seconds and refresh again.

2. Stop the PtTracker application.

3. Make sure "FiatCurrency": "USD", is an actual fiat and not any base pair (BTC, ETH, XMR, USDT and BNB)

4. Start the PtTracker application.

<h2>Nothing starts when I try to run it</h2>

1. If on Windows please make sure you unblocked the application using the setup guide for windows

2. Make a virus protection exemption for the whole PtTracker folder as sometimes webservers do get flagged as viruses. 

<h2>Pulling data from first bot on multi-bot setup</h2>

1. Delete your second PtTracker folder and do a fresh install using the "Multi-Bot Setup Guide"