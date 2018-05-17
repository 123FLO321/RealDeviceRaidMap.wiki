### Download the latest release
- Download the latest release here: https://github.com/123FLO321/RealDeviceRaidMap/releases

### Install requirements
- Install Xcode
- Install Docker
- Install homebrew `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
- Install imagemagick 7+ `brew install tesseract`
- Install tesseract `brew install tesseract`

### Load Docker Container
- Start docker
- Import the docker image `docker load < raid-map.tar`
- Tag the image using `docker tag #IMAGE_ID# raid-map:latest`
- Open Kitematic and create a container from the raid-map image
- Setup the following environment variables (change the values):
```
SERVER_NAME=My RaidMapHelper
SERVER_HOST=0.0.0.0
SERVER_PORT=8181
DB_HOST=1.2.3.4
DB_PORT=3306
DB_USERNAME=user
DB_PASSWORD=password
DB_DBNAME=monocledb
TIMEZONE_SECONDS=0
```
- Start the container

### MySQL 
- Create the following table in the monocle database
```
CREATE TABLE `raid_images` (
  `hash` varchar(50) NOT NULL,
  `gym_id` int(11) DEFAULT NULL,
  `pokemon_id` smallint(6) unsigned DEFAULT NULL,
  `created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`hash`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1
```

### Xcode
- Open Control/RDRaidMapCtrl.xcodeproj
- Enter and choose your Signing Certificate for RDRaidMapCtrlUITests
- Edit/Rename Route.gpx
- Open Scripts/startTests.scpt
- Enter your device name(s) and their Routes
- Connect and unlock the devices
- Start startTests.scpt

Now users solve the raid-images on the host/port entered above.
If a raid/boss combination get screenshoted again after it has been solved it will appear on the map automatically.