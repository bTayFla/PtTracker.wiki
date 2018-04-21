<h2>These instructions are for v2.0 and future releases only!</h2>

1. Download the zip file from the <b><a href="https://pttracker.net/update/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">Official Download</a></b>. Make sure to download the `armv7` version for Pi. 

2. Unzip the PtTracker.zip to a location on your local computer. 

3. Navigate to the folder.

4. Open `PtTracker.json` in your favorite text editor add your UserID, LicenseKey, ProfitTrailer WebUrl, ProfitTrailer WebPassword (both WebPassword and WebUrl are needed to access the data files from PT without file system access), and any deposits and withdrawals. Here you can also change the Port or FiatCurrency; You can also add SSLEnabled or a BotName. Save and close the file. If you enabled SSL (please note that ProfitTrailer must also be SSL an your WebUrl should reflect this) please follow the <b><a href="https://www.comodo.com/support/products/authentication_certs/setup/mac_chrome.php" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">guide to import the certificate.</a></b>

5. Now open your favorite FTP program (WinSCP, FileZilla) and login to your VPS. 

6. Navigate to the location you want the PtTracker to be located (next to Profit Trailer, for example) and drag the PtTracker folder from your local machine to the VPS, within the FTP program.

7. Open a Terminal window (Putty) log in to your VPS. 

8. Navigate to the folder, where you dropped your PtTracker folder in step 6.

9. Make the PtTracker file executable, by running the command: `chmod +x PtTracker`

### Starting PtTracker

10. Start by running `./PtTracker` from the PtTracker folder.

### Starting PtTracker with pm2

11. Create a new file on your VPS via FTP. Right click where you dragged over PtTracker and create new file.

12. Name it `pm2-start-ptt.json` and insert the following code: 

```json
{
  "apps": [
    {
      "name": "PTTracker",
      "cwd": "./",
      "script": "PtTracker",
      "node_args": [],
      "log_date_format": "YYYY-MM-DD HH:mm Z",
      "exec_mode": "fork",
      "autorestart": false
    }
  ]
}
```

13. Run the following command `pm2 start pm2-start-ptt.json`.

14. You should now be able to view PtTracker on your VPS ip:3000.

15. You must log in using your ProfitTrailer Password.

16. If you do plan to access this from other devices other than the host machine please <b><a href="https://pttracker.net/license/changeIP/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">register the host IP.</a></b>

17. <b>If running multiple bots/exchanges.</b> https://github.com/bTayFla/PtTracker/wiki/Multi-Bot-Guide