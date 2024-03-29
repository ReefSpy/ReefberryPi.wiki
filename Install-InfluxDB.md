(refer to https://pimylifeup.com/raspberry-pi-influxdb/)

### Install InfluxDB
Add InfluxDB repository:
```
curl https://repos.influxdata.com/influxdata-archive.key | gpg --dearmor | sudo tee /usr/share/keyrings/influxdb-archive-keyring.gpg > /dev/null
```
```
echo "deb [signed-by=/usr/share/keyrings/influxdb-archive-keyring.gpg] https://repos.influxdata.com/debian stable main" | sudo tee /etc/apt/sources.list.d/influxdb.list
```
```
sudo apt update -y
sudo apt install influxdb2 -y
```
Configure for start on boot: 
```
sudo systemctl unmask influxdb
sudo systemctl enable influxdb
sudo systemctl start influxdb
```
### Initial Setup
Finish setting up InfluxDB by going to:
```
http://<serverip>:8086
```
Fill in fields and click **Continue**:
```
Username = pi 
Password = reefberry
Initial Organization Name = reefberrypi
Initial Bucket Name = test
```
![InfluxDB Setup](https://github.com/ReefSpy/ReefberryPi/blob/eda312e30b4811c10e18d58ca617424a05b1fe0f/docs/assets/InfluxDB-1.png)

### Copy API Token
Copy your API token, then click **Configure Later**. We will use it when configuring the Reefberry Pi controller.  If you lose the token a new one can always be generated later:

![InfluxDB Setup](https://github.com/ReefSpy/ReefberryPi/blob/eda312e30b4811c10e18d58ca617424a05b1fe0f/docs/assets/InfluxDB-2.png)