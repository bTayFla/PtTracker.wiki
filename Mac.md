<h2>These instructions are for v2.0 and future releases only!</h2>

1. Download the zip file from the <b><a href="https://pttracker.net/update/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">Official Download</a></b>. 

2. Unzip the PtTracker.zip and move the PtTracker Folder (The Whole Folder Not The Files) next to the ProfitTrailer Folder (ex. Both ProfitTrailer and PtTracker folders are on the desktop next to each other).

3. Navigate into the PtTracker Folder.

4. Open PtTracker.json in your favorite text editor (Like Brackets), add your UserID, LicenseKey, ProfitTrailer WebUrl, ProfitTrailer WebPassword (both WebPassword and WebUrl are needed to access the data files from PT without file system access), and any deposits and withdrawals. Here you can also change the Port or FiatCurrency; You can also add SSLEnabled or a BotName. Save and close the file. If you enabled SSL (please note that ProfitTrailer must also be SSL an your WebUrl should reflect this) please follow the <b><a href="https://www.comodo.com/support/products/authentication_certs/setup/mac_chrome.php" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">guide to import the certificate.</a></b>

5. Open Terminal and navigate to the PtTracker folder and run `./PtTracker` at which point your PtTracker monitoring page will open in your default browser.

6. You must log in using your ProfitTrailer Password.

7. If you do plan to access this from other devices other than the host machine please <b><a href="https://pttracker.net/license/changeIP/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">register the host IP</a></b> and open the port on your firewall using this <b><a href="https://www.youtube.com/watch?v=cEAiVr7Ibl0" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">guide.</a></b>

8. <b>If running multiple bots/exchanges.</b> You must complete all steps above the same way (skip 9), however, on step 4 please change the port to one above the default/last one for each additional bot. 