- [Prerequisites](#prerequisites)
- [AvaIre Watchdog](#avaire-watchdog)
  - [AvaIre Watchdog Windows](#avaire-watchdog-windows)
  - [AvaIre Watchdog Linux](#avaire-watchdog-linux)
  - [AvaIre Watchdog MacOS](#avaire-watchdog-macos)
- [AvaIre](#avaire)
  - [AvaIre Windows](#avaire-windows)
  - [AvaIre Linux](#avaire-linux)
  - [AvaIre MacOS](#avaire-macos)
- [Note](#note)
- [Monitoring with Portainer](#monitoring)
  
<a name="prerequisites"></a>
## Prerequisites
- [Docker Engine](https://docs.docker.com/install/linux/docker-ce/ubuntu/) 18.06 or higher is needed.
- [docker Compose](https://docs.docker.com/compose/install/) 1.23.0 or higher is needed.
- Correctely filled out config.yml and constants.yml.
- Terminal/PowerShell access.
- Optional, sudo/admin on Linux/MacOS rights to make the symbolic link (easier navigation).
- Optional, git to clone the repo of AvaIre or Watchdog (easier then downloading the zip, and unzipping it).

<a name="avaire-watchdog"></a>
## AvaIre Watchdog
The following sub chapters will explain how to build AvaIre Watchdog with Docker-Compose.
The Watchdog is the recommended choice to host on Docker, as it will automatically update the AvaIre.jar file when a new update is available. 

<a name="avaire-watchdog-windows"></a>
### Windows
Make sure that the following drive is shared with Docker. No need to run the command below.
![Shared Drives](https://msdnshared.blob.core.windows.net/media/2016/06/d4w-shared-drives.png)

Make sure that all files are in one folder when following these steps!
With PowerShell **(NO ADMIN)** execute the following commands. 
```
git clone https://github.com/avaire/watchdog
cd watchdog/
```
Add the config.yml and constants.yml files if you haven't already.
```
docker-compose up --build -d wdavairedb
docker-compose up --no-start --build wdavaire
New-Item -ItemType directory -Path C:\wdavaire
Move-Item -Path .\con*.yml -Destination C:\wdavaire
docker-compose up -d wdavaire
docker-compose logs -f
```
The last command will show the logs of both the database and Watchdog. Use ctrl + c to exit out of this.

<a name="avaire-watchdog-linux"></a>
### Linux
Make sure that all files are in one folder when following these steps!
```
git clone https://github.com/avaire/watchdog
cd watchdog/
```
Add the config.yml and constants.yml files if you haven't already.
```
sed 's/C:\\//g' docker-compose.yml > docker-compose.yml.temp
mv docker-compose.yml.temp docker-compose.yml
docker-compose up --build -d wdavairedb
docker-compose up --no-start --build wdavaire
sudo ln -s /var/lib/docker/volumes/watchdog_wdavaire/_data/ /wdavaire
chmod 744 con*.yml
mv con*.yml /wdavaire
docker-compose start wdavaire
docker-compose logs -f & sleep 20 ; kill $!
```
The last command will show the logs of both the database and Watchdog. You will exit out of it automatically.
<a name="avaire-watchdog-macos"></a>
### MacOS
Make sure that all files are in one folder when following these steps!
```
git clone https://github.com/avaire/watchdog
cd watchdog/
```
Add the config.yml and constants.yml files if you haven't already.
```
sed 's/C:\\//g' docker-compose.yml > docker-compose.yml.temp
sed '16 s/- /- ~\//' docker-compose.yml.temp > docker-compose.yml
rm docker-compose.yml.temp
docker-compose up --build -d wdavairedb
docker-compose up --no-start --build wdavaire
sudo ln -s ~/wdavaire /wdavaire
docker-compose up -d wdavaire
mv con*.yml ~/wdavaire
docker-compose logs -f & sleep 20 ; kill $!
```
The last command will show the logs of both the database and Watchdog. You will exit out of it automatically.

<a name="avaire"></a>
## AvaIre
The following sub chapters will explain how to build AvaIre with Docker-Compose.
The Watchdog is the recommended choice to host on Docker, as it will automatically update the AvaIre.jar file when a new update is available.
The AvaIre method would only be able to update if the image is rebuilt every time `git pull` is omitted.

<a name="avaire-windows"></a>
### Windows
Make sure that the following drive is shared with Docker. No need to run the command below.
![Shared Drives](https://msdnshared.blob.core.windows.net/media/2016/06/d4w-shared-drives.png)

Make sure that all files are in one folder when following these steps!
With PowerShell **(NO ADMIN)** execute the following commands. 
```
git clone https://github.com/avaire/watchdog
cd watchdog/
```
Add the config.yml and constants.yml files if you haven't already.
```
docker-compose up --build -d avairedb
docker-compose up --no-start --build avaire
New-Item -ItemType directory -Path C:\avaire
Move-Item -Path .\con*.yml -Destination C:\avaire
docker-compose up -d avaire
docker-compose logs -f
```
The last command will show the logs of both the database and Watchdog. Use ctrl + c to exit out of this.

<a name="avaire-linux"></a>
### Linux
Make sure that all files are in one folder when following these steps!
```
git clone https://github.com/avaire/watchdog
cd watchdog/
```
Add the config.yml and constants.yml files if you haven't already.
```
sed 's/C:\\//g' docker-compose.yml > docker-compose.yml.temp
mv docker-compose.yml.temp docker-compose.yml
docker-compose up --build -d avairedb
docker-compose up --no-start --build avaire
sudo ln -s /var/lib/docker/volumes/avaire_avaire/_data/ /avaire
chmod 744 con*.yml
mv con*.yml /avaire
docker-compose start avaire
docker-compose logs -f & sleep 20 ; kill $!
```
The last command will show the logs of both the database and Watchdog. You will exit out of it automatically.

<a name="avaire-macos"></a>
### MacOS
Make sure that all files are in one folder when following these steps!
```
git clone https://github.com/avaire/watchdog
cd watchdog/
```
Add the config.yml and constants.yml files if you haven't already.
```
sed 's/C:\\//g' docker-compose.yml > docker-compose.yml.temp
sed '16 s/- /- ~\//' docker-compose.yml.temp > docker-compose.yml
rm docker-compose.yml.temp
docker-compose up --build -d avairedb
docker-compose up --no-start --build avaire
sudo ln -s ~/avaire /avaire
docker-compose up -d avaire
mv con*.yml ~/avaire
docker-compose logs -f & sleep 20 ; kill $!
```
The last command will show the logs of both the database and Watchdog. You will exit out of it automatically.

<a name="common-commands"></a>
## Note
The following chapter explains some common commands users use when deploying with Docker. Also, some additional information that might come in handy.
The /wdavaire and /avaire are symbolic links that refer to a volume on macOS and Linux.
The C:\wdavaire and C:\avaire are directly attached volumes on Windows.

The volume is made by composer so that the files are accessible by the user and the container.
In here, you can find all the files AvaIre (Watchdog) uses and creates.

If you would need to edit the config.yml, you will find it by going to the above volume of your platform.
Plugins and backgrounds can also be easily adjusted to the user preference, trough the storage folder traditional logs can be retrieved.

If Watchdog is used, it's also possible to change the AvaIre.jar if the user so desires.

<a name="monitoring"></a>
## Monitor (Watchdog) AvaIre with Portainer
With [Portainer](https://www.portainer.io/installation/) docker containers can be monitored and managed.