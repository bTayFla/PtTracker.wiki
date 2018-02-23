1. Change trading.logHistory in the application.properties file in your ProfitTrailer folder to prevent data removal:

	```trading.logHistory = 365```

2. Download the zip file from <b><a href="http://pttracker.net/update/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">Official Download</a></b>. Extract the PtTracker.zip and move all the files directly into your ProfitTrailer Folder (same directory as profittrailer.jar and application.properties)

3. Open PtTracker.json in your favorite text editor, add your username, license key, starting value, and any deposits and withdrawals then save and close the file.

	* <b>StartingValue</b> is the balance you started with when you first purchased the bot and is needed to calculate your current balance. If you do not update this, your balance will not be accurate. If you do not know your starting value you can put a number you think is close then once it is running there will be a fix button on the top right next to current value. Click this button and put your actual current value and it will tell you how much your starting balance was.

	* <b>Deposits/Withdrawls</b> can be added by editing the transfers section in PtTracker.json. Simple add the date (mm/dd/yyyy format) and a positive or negative value. (Do not add a comma to the last item or PtTracker will not work.)

		```
		"Transfers": {
		"01/07/2018": "0.06",
		"02/02/2018": "-0.02",
		"02/14/2018": "0.8"
		}
		```

4. After installing PtTracker, <b><a href="https://cesanta.com/binary.html">Download Mongoose</a></b> and place the executable file in your ProfitTrailer Folder (same directory as profittrailer.jar and application.properties)<br>

5. Follow this <b><a href="http://mywindowshub.com/how-to-unblock-a-file-in-windows-10/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">guide</a></b> to unblock the mongoose executable file and the Run_Profit_Tracker.bat file.

6. Run the Run_Profit_Tracker.bat file. On the first run you will be asked if you want a password. If you want to set a password you must say yes and set the username and password, otherwise say no. The tracker webpage will open at which point you must log in if you set a password. On subsequent runs if you did set a password and want to reset it say yes and if you want to continue using the same password say no. 

7. If you do plan to access this from other devices other than the host machine please <b><a href="http://pttracker.net/license/changeIP/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">register the host IP.</a></b> and open the port on your firewall using this <b><a href="https://www.youtube.com/watch?v=2AcqibSJ8ng" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">guide.</a></b>

8. <b>If running multiple bots/exchanges.</b> Edit the mongoose.conf file in the second bot and change the port to a new port (ex. 8085). All other steps are the same.