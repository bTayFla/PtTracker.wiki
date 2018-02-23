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

<h2>Linux</h2>

<h3>Python 2</h3>

1. Change directory into the ProfitTrailer folder using the command ```cd /path/to/your/ProfitTrailer```

2. Start up a Python web server using the command ```python -m SimpleHTTPServer 8084```

3. This will start a web server that hosts PtTracker, which will be made accessible through the following URL: http://localhost:8084/PtTracker.html OR http://{YourServerIp}:8084/PtTracker.html

4. This approach is built in to any Python installation.

5.  If you do plan to access this from other devices other than the host machine please <b><a href="http://pttracker.net/license/changeIP/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">register the host IP</a></b> and open the port on your firewall and add authentication using <b><a href="https://github.com/tianhuil/SimpleHTTPAuthServer" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">tutorial</a></b>

6. <b>If running multiple bots/exchanges.</b> Change the port to a new port (ex. 8085). All other steps are the same.

<h3>Python 3</h3>

1. Do the same steps, but use the following command instead ```python3 -m http.server 8084```

<h3>Apache</h3>

1. Install Apache using the <b><a href="https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-16-04" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">tutorial</a></b>

2. Move the PtTracker.html and PtTracker.json files to your web root (/var/www/html)

3. Copy the ProfitTrailerData.json file from PT folder to your webroot `cp /home/profitTrailer/ProfitTrailerData.json /var/www/html/ProfitTrailerData.json`

4. Create a shell script to automatically copy your Profit Trailer data to web root: `nano /var/scripts/getPtTrackerData.sh`


Add the following lines


```
#!/bin/sh
rm /var/www/html/ProfitTrailerData.json
cd /home/profitTrailer
cp /home/profitTrailer/ProfitTrailerData.json /var/www/html/ProfitTrailerData.json
cd /var/www/html
chown www-data:www-data /var/www/html/ProfitTrailerData.json
```


5. Setup crontab to run script every three minutes.<br>

	Give full permission: ```sudo chmod a+x /var/scripts/getPtTrackerData.sh```<br>
	Edit crontab: ```crontab -e command```<br>
	Add a new line: ``` */3 * * * * /var/scripts/getPtTrackerData.sh```<br>

6. If you do plan to access this from other devices other than the host machine please <b><a href="http://pttracker.net/license/changeIP/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">register the host IP.</a></b> and open the port on your firewall.

7. <b>If running multiple bots/exchanges.</b> Change the port to a new port (ex. 8085). All other steps are the same.

<h2>Raspberry Pi</h2>
<h3>Python 2</h3>

1. Change directory into the ProfitTrailer folder using the command ```cd /path/to/your/ProfitTrailer```

2. Start up a Python web server using the command ```python -m SimpleHTTPServer 8084```

3. This will start a web server that hosts PtTracker, which will be made accessible through the following URL: http://localhost:8084/PtTracker.html OR http://{YourServerIp}:8084/PtTracker.html

4. This approach is built in to any Python installation.

5.  If you do plan to access this from other devices other than the host machine please <b><a href="http://pttracker.net/license/changeIP/" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">register the host IP</a></b> and open the port on your firewall and add authentication using <b><a href="https://github.com/tianhuil/SimpleHTTPAuthServer" onclick="window.open(this.href); return false;" onkeypress="window.open(this.href); return false;">tutorial</a></b>

6. <b>If running multiple bots/exchanges.</b> Change the port to a new port (ex. 8085). All other steps are the same.

<h3>Python 3</h3>

1. Do the same steps, but use the following command instead ```python3 -m http.server 8084```

<h2>Other OS?</h2>

1. Configure your webserver to serve your ProfitTrailer folder as webroot directory locally.

2. Access with: http://localhost/PtTracker.html
