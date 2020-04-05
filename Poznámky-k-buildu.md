## SimGear
`git clone https://git.code.sf.net/p/flightgear/simgear`

`cd simgear`

`mkdir build; cd build`

`cmake -DCMAKE_INSTALL_PREFIX=/usr/local/simgear ../`

`make -j 6`

`sudo make install`

## FlightGear 
`git clone https://github.com/ThunderFly-aerospace/FlightGear`

`cd FlightGear`

`mkdir build; cd build`

`SimGear_DIR="/usr/local/flightgearNext/simgear/" cmake -DCMAKE_INSTALL_PREFIX=/usr/local/flightgearNext/flightgear ../`

`make -j 6`

`sudo make install`

## FGData 
Download: https://sourceforge.net/projects/flightgear/files/fgdata-ng-boilerplate.git.tar/download

`wget https://sourceforge.net/projects/flightgear/files/fgdata-ng-boilerplate.git.tar -o fgdata-ng-boilerplate.git.tar`

`mkdir fgdata; cd fgdata`

`tar -xvf fgdata-ng-boilerplate.git.tar`

`git pull`

`git checkout --`

## Scenery (Hawai)
`Download: https://sourceforge.net/projects/flightgear/files/scenery/SceneryPack.PHNL.tgz/download`

`cd fgdata`

`mkdir Scenery`

`cd Scenery`

`tar -xvf SceneryPack.PHNL.tgz`

`mv SceneryPack.PHNL/* ../`

## reset FG settings
cd ~
rm ~/.fgfs
