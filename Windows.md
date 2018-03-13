1. Download the zip file from the <b><a href="https://pttracker.net/update/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">Official Download</a></b>. 
2. Unzip the PtTracker.zip and move the PtTracker Folder (The Whole Folder Not The Files) into the ProfitTrailer Folder (same directory as profittrailer.jar and application.properties).
3. Navigate into the PtTracker Folder.
4. Open PtTracker.json in your favorite text editor (Like Notepad++), add your UserID, LicenseKey, ProfitTrailer WebUrl, ProfitTrailer WebPassword, and any deposits and withdrawals. Here you can also change the Port or FiatCurrency; You can also add SSLEnabled or a BotName. Save and close the file. 
5. Right click on the PtTracker.exe and click Properties (all the way at the bottom).
6. Look at the example picture below in the red box it says unblock. If your properties has this, please check the box next to unblock then click apply and ok. If yours does not have this please the properties.
[![Screenshot from Gyazo](https://gyazo.com/b1f4cf6da270e4c203bf35286acab1e4/raw)](https://gyazo.com/b1f4cf6da270e4c203bf35286acab1e4) 

4. After installing PtTracker, <b><a href="https://cesanta.com/binary.html">Download Mongoose</a></b> and place the executable file in your ProfitTrailer Folder (same directory as profittrailer.jar and application.properties)<br>

5. Follow this <b><a href="http://mywindowshub.com/how-to-unblock-a-file-in-windows-10/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">guide</a></b> to unblock the mongoose executable file and the Run_Profit_Tracker.bat file.

6. Run the Run_Profit_Tracker.bat file. On the first run you will be asked if you want a password. If you want to set a password you must say yes and set the username and password, otherwise say no. The tracker webpage will open at which point you must log in if you set a password. On subsequent runs if you did set a password and want to reset it say yes and if you want to continue using the same password say no. 

7. If you do plan to access this from other devices other than the host machine please <b><a href="https://pttracker.net/license/changeIP/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">register the host IP.</a></b> and open the port on your firewall using this <b><a href="https://www.youtube.com/watch?v=2AcqibSJ8ng" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">guide.</a></b>

8. <b>If running multiple bots/exchanges.</b> Edit the mongoose.conf file in the second bot and change the port to a new port (ex. 8085). All other steps are the same.