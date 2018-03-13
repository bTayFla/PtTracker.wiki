1. Download the zip file from the <b><a href="https://pttracker.net/update/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">Official Download</a></b>. 

2. Unzip the PtTracker.zip to a location on your local computer. 

3. Navigate to the folder.

4. Open PtTracker.json in your favorite text editor (Like Brackets), add your UserID, LicenseKey, ProfitTrailer WebUrl, ProfitTrailer WebPassword, and any deposits and withdrawals. Here you can also change the Port or FiatCurrency; You can also add SSLEnabled or a BotName. Save and close the file. If you enabled SSL please follow the <b><a href="https://www.comodo.com/support/products/authentication_certs/setup/mac_chrome.php" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">guide to import the certificate.</a></b>

5. Now open your favorite FTP program (WinSCP, FileZilla) and login to your vps. 

6. Navigate to the location you want the PtTracker to be located (next to Profit Trailer, located in /var/opt) preferably and drag the PtTracker folder from your local machine to the vps, within the FTP program.

7. Open a terminal window (Putty) log in to your vps. 

8. Navigate to the folder, where you dropped your PtTracker folder (/var/opt).

9. Make the PtTracker file executable, by running the command: "chmod +x PtTracker"

### Starting PtTracker

10. Start by running "./PtTracker"

### Starting PtTracker with pm2

10. Create a new file on your vps via FTP. Right click where you dragged over PtTracker and create new file.
11. Name it pm2-start-ptt.json and insert the following code: 
`{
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
`

12. Run the following command "pm2 start pm2-start-ptt.json.

13. You should now be able to view PtTracker on your vps ip:3000.

14. You must log in using your ProfitTrailer Password.

15. If you do plan to access this from other devices other than the host machine please <b><a href="https://pttracker.net/license/changeIP/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">register the host IP.</a></b> and open the port on your firewall using this <b><a href="https://www.youtube.com/watch?v=cEAiVr7Ibl0" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">guide.</a></b>