## Get the project
Clone the Reefberry Pi Git repository 

```
cd ~
git clone https://github.com/ReefSpy/ReefberryPi.git
```

## Setup Backend

create installation directory:
```
sudo mkdir /usr/local/bin/reefberrypi
```
copy source files to installation directory:
```
sudo cp ReefberryPi/controller/* /usr/local/bin/reefberrypi
```

Create a Python virtual environment, activate it, and install Python dependencies from requirements.txt:
```
sudo python -m venv /usr/local/bin/reefberrypi/venv
source /usr/local/bin/reefberrypi/venv/bin/activate
sudo python -m pip install -r ReefberryPi/controller/requirements.txt
```

create an initial config.ini file:
```
sudo nano /usr/local/bin/reefberrypi/config.ini
```
Enter the following values, and save (be sure to add the **InfluxDB API Token** you copied earlier!):

```
[global]
appuid = 
influxdb_host = http://localhost:8086
influxdb_org = reefberrypi
influxdb_token = REPLACE_WITH_YOUR_TOKEN_FROM EARLIER
mqtt_broker_host = localhost
mysql_host = localhost
mysql_user = pi
mysql_password = reefberry
mysql_database = reefberrypi
mysql_port = 3306
```

Give ownership of the installation directory to user **pi** and make the start script executable:
```
sudo chown -R pi: /usr/local/bin/reefberrypi/
sudo chmod +x /usr/local/bin/reefberrypi/rbp-start.sh
```

Setup the Reefberry Pi service:
```
 sudo cp /usr/local/bin/reefberrypi/reefberrypi.service /etc/systemd/system/
 sudo systemctl enable reefberrypi.service
 sudo systemctl start reefberrypi.service
```

## Setup Front End
***To save time, it might be better to compile the front end on a more powerful computer such as a Macbook and just copy the output to the Raspberry Pi, but these instructions are writen to do it on the Raspberry Pi***

First we need to install NodeJS and npm:
```
sudo apt install nodejs -y
sudo apt install npm -y
```
Before we can build the application we need to install the web dependencies (be patient, this part can take a while!):
```
cd ReefberryPi/rbp-web/
sudo npm install
```

finally, we need to edit the .env file and specify the host name and port the backend Reefberry Pi controller is running Flask on.  

On the raspberry pi that is running the backend, we need the hostname that other computers can resolve.  Some networks append .local or .home suffix to the hostname.   

```
sudo nano .env
```
enter the backend hostname.  If the computer opening the web browser can not resolve this name, it will not connect to the backend! (example reefberry.local) Make changes and save the file.

```
REACT_APP_API_HOSTNAME = {backend_hostname}
REACT_APP_API_PORT_NUM = 5000
```

Now we can build the React application (this can also take considerable time to compile on Raspberry Pi)
```
npm run build
```

copy the build output to the webserver directory
```
sudo cp -R build/* /var/www/html/
```

Installation complete! You can now access the Reefberry Pi web console.  \
Default credentials are: 

```
http://<servername>>/
```
```
user: pi 
password: reefberry
```
