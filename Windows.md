<h2>These instructions are for v2.0 and future releases only!</h2>

1. Download the zip file from the <b><a href="https://pttracker.net/update/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">Official Download</a></b>. 

2. Unzip the PtTracker.zip and move the PtTracker Folder (The Whole Folder Not The Files) next to the ProfitTrailer Folder (ex. Both ProfitTrailer and PtTracker folders are on the desktop next to each other).

3. Navigate into the PtTracker Folder.

4. Open PtTracker.json in your favorite text editor (Like Notepad++) and configure all the settings. Save and close the file. If you enabled SSL (please note that ProfitTrailer must also be SSL an your WebUrl should reflect this) follow the <b><a href="https://www.comodo.com/support/products/authentication_certs/setup/mac_chrome.php" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">guide to import the certificate.</a></b>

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

5. Right click on the PtTracker.exe and click Properties (all the way at the bottom).

6. Look at the example picture below in the red box it says unblock. If your properties has this, please check the box next to unblock then click apply and ok. If yours does not have this please close the properties.

[![Screenshot from Gyazo](https://gyazo.com/b1f4cf6da270e4c203bf35286acab1e4/raw)](https://gyazo.com/b1f4cf6da270e4c203bf35286acab1e4) 

7. Double click the PtTracker.exe file to run it, at which point your PtTracker monitoring page will open in your default browser.

8. You must log in using your ProfitTrailer Password.

9. If you do plan to access this from other devices other than the host machine https://wiki.profittrailer.com/doku.php?id=remote_access

10. <b>If running multiple bots/exchanges.</b> https://github.com/bTayFla/PtTracker/wiki/Multi-Bot-Guide