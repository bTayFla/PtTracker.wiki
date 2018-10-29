<h2>Console says "There was a Problem reading PtTracker configuration file: Unexpected string in JSON"</h2>

<img src="https://media.discordapp.net/attachments/415769827941154827/423195885569179648/unknown.png">

1. Please validate your json file here https://jsonlint.com/ which will tell you if it has an error and what line it is on. 

2. The default config with 3 transfers should look like this 

**This is an example config. Please delete all comments, if you decide to copy/paste it anyway.**

```
{
  "General": {
    "BotName": "", // The name you want displayed on PtTracker
    "Port": 3000, // The port PtTracker GUI will be accessed from
    "Password": "My-PtTracker-Password", // The Password you want to use with the Tracker GUI
    "FiatCurrency": "USD", // Your base local fiat currency - **NOT CRYPTOCURRENCY** 
    "SslEnabled": "false", // If you want ssl please read the note in the step above this
    "LogLevel": "info", // can be info or debug (turn on debug if you are troubleshooting issues)
    "PtDataSyncSecs": 15, // How often it checks PT for data updates
    "ConfigSyncSecs": 5, // How often this file is checked
    "TimeFormat": 24 // Insert your time format, either 12hours or 24hours clocks
  },
  "ProfitTrailer": {
    "WebUrl": "http://localhost:8081", // The url and port of which your PT is running from
    "ServerApiToken": "letmein", // Your PT ApiToken (server.api_token in your PT application.properties file)
    "License": "abc123", // Your PT Pro License (or lifetime license)
    "Exchange": "BINANCE" // The exchange your PT License is attached to
  },
  "Transfers": {
    "01/01/2018": 0.01, // First line of transfer can be seen as your start balance.
    "06/15/2018": -0.01, // If you withdraw any funds from your pt instance add the date and transfer amount with a minus
    "12/30/2018": 0.01 // If you deposit more funds into your pt instance add the amount and date
  }
}
```

3. The most common error is having improper spacing on lines or having an extra comma / missing a comma after each line in a string except the last.

<h2>Console says can not log into ProfitTrailer OR Could not fetch data from ProfitTrailer OR says password incorrect/invalid!</h2>

1. Stop the PtTracker application.

2. Make sure your WebUrl is correct WITH the correct port.

3. Make sure your WebPassword is correct.

4. Make sure PT is running.

5. Start the PtTracker application.

6. If this continues reset your pt password! https://wiki.profittrailer.com/doku.php?id=faq#how_can_i_set_or_reset_a_password

<h2>Nothing shows up in the monitoring screen when I run</h2>

1. Refresh the page and wait 30 seconds and refresh again.

2. Stop the PtTracker application.

3. Make sure "FiatCurrency": "USD", is an actual fiat and not any base pair (BTC, ETH, XMR, USDT and BNB)

4. Start the PtTracker application.

<h2>Nothing starts when I try to run it</h2>

1. If on Windows please make sure you unblocked the application using the setup guide for windows

2. Make a virus protection exemption for the whole PtTracker folder as sometimes webservers do get flagged as viruses. 

<h2>Pulling data from first bot on multi-bot setup</h2>

1. Delete your second PtTracker folder and do a fresh install using the "Multi Bot Guide"

<h2>Could not validate license OR Crash/close on run</h2>

1. You must use your PT License with correct exchange (NOT PTTRACKER LICENSE)