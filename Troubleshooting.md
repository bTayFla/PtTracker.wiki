<h2>Console says "There was a Problem reading PtTracker configuration file: Unexpected string in JSON"</h2>

<img src="https://media.discordapp.net/attachments/415769827941154827/423195885569179648/unknown.png">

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

<h2>Console says SQLITE_ERROR: near "letter"</h2>

<img src="https://media.discordapp.net/attachments/414972283288027144/423517930819551242/unknown.png">

1. Remove all apostrophes like ' typically in bot name but if in password please change your PT password to not include these. 