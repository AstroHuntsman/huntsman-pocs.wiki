# Prerequisites

## Google Drive access

A lot of important technical information about Huntsman and its systems are kept in a Google Drive folder, 'huntsman important documents'. Before observing you should ensure you have access to this folder. Of particular use is the 'Hardware Device Info' document, which contains the IP addresses and account credentials for the Huntsman systems you will need to connect to.

Google drive is also used to store the config files used to run huntsman. Symlinks created in the `huntsman-pocs/conf_files/` directory point to the latest config files in the huntsman google drive. If the google drive is not mounted the symlinks will be broken so it is important to check that google drive is mounted before proceeding.

If the huntsman google drive is not mounted to the control computer file system it can be set up using the following command,
```
google-drive-ocamlfuse ~/Desktop/googledrive/
```
If required you can also recreate/refresh the symlinks using the following,
```
ln -s ~/Desktop/googledrive/huntsman\ important\ documents/subsystems/inventory/huntsman_local_dd_mm_yyyy.yaml /var/huntsman/huntsman-pocs/conf_files/huntsman_local.yaml
ln -s ~/Desktop/googledrive/huntsman\ important\ documents/subsystems/inventory/device_info_local_dd_mm_yyyy.yaml /var/huntsman/huntsman-pocs/conf_files/device_info_local.yaml
```
## VPN access

In order to access any Huntsman systems you will need to be connected to the Huntsman VPN. It is an L2TP/IPsec VPN and the credentials needed to connect can be found in the 'Hardware Device Info' document. Mac OS X has native support for this VPN type, for Ubuntu Linux you may need to install `network-manager-l2tp` and `network-manager-l2tp-gnome` before configuring the VPN in Network Manager.

## VNC client

In order to remotely operate Huntsman's main control computer you will need to connect to it over VNC. In order to do this you will need a VNC client (e.g. Remmina) installed on your computer.

# Preparation

## Webcams

Open both the external and internal webcams in browser tabs. The IP addresses and account details are in the Hardware Device Info document. Do a visual check for bad weather, people in the dome or anything else potentially obstructing the movement of the mount. The internal webcam and can pan, tilt and zoom.

### Dome lights

The dome lights are currently controlled via LightPi (huntsman pi 8) which is running deConz using the ConBeeII USB zigbee gateway. A simple web GUI called Phoscon is used to manually interface with the lights from the controlled computer. The gateway name, address and password can be found in 'Huntsman zigbee light notes' in huntsman important documents. Instructions for a manual reset of the lights which can be done on site can also be found here. 

## Weather

Huntsman has its own weather station (AAG CloudWatcher with anemometer) to enable it to make its own decisions about whether conditions are suitable for observing or not. Nonetheless it is a good idea to check other weather resources, e.g.

* [AAT Weather Data](http://aat-ops.anu.edu.au/AATdatabase/met.html)
* [2.3m/SkyMapper weather data](https://www.mso.anu.edu.au/metdata/)
* [Bureau of Meteorology](https://weather.bom.gov.au/location/r66nhfc-coonabarabran#radarMap)
* [Weatherzone](https://www.weatherzone.com.au/nsw/cw-slopes-plains/coonabarabran)

## Power

Most Huntsman systems are powered via a Network Power Switch (NPS), which allows the mains power supply to each Huntsman subsystem to be turned on or off remotely. The IP address and account details for the web interface of this NPS are in the Hardware Device Info document. When you connect to the NPS you will see the Plug Status page, similar to the following:

![NPS Plug Status example](images/nps-example.png)

For observing all of the outputs should be ON, except for the currently unused A4 outlet. If any of the other outlets are turned off you need to turn them on by clicking 'Plug Control', then using the drop down menu next to the outlet to select 'On', then click 'Confirm Actions', then confirm again.

If it is necessary to power cycle part of Huntsman it can be done my selecting 'Reboot' from the Plug Control drop down menu.

## DomePi

Connect to the Dome Pi (huntsmanpi010) via SSH as user `huntsman`, i.e. `ssh -Y huntsman@<IP address>`. The IP address and password are in the Huntsman Device Info document. Once logged in to the Dome Pi join the byobu session by entering `byobu`.

The byobu session should consists of a screen split horizontally into two panes. The top pane is used to start the python gRPC server that communicates with TheSkyX. It will display both `notice` level log messages from the dome control logger as well as `warning` level log messages from the server logger in the terminal. If you need to restart the dome server it can be done using the following commands:
```
cd ~/huntsman-dome/domehunter/gRPC-server/
python huntsman_dome_server.py -r
```
Here the `-r` tells the server to start in "real hardware" mode, you could also add a `-l` to enable debugging lights. To get help and a full description of command line options for the server use:
```
python huntsman_dome_server.py -h
```
The dome control and server loggers also log to files at the lowest log level (`debug`). These can be found in `~/huntsman-dome/domehunter/logs/` as `domepi_*.log` and `server_log_yyyy_mm_dd.log` where the `yyyy_mm_dd` represents a date. The lower byobu pane is used to to display the lower level log messages from the server, which is useful for understanding the communication from TheSkyX and the server. The server log display can be set up by entering the follow commands:
```
cd ~/huntsman-dome/domehunter/logs/
tail -F -n 1000 server_log_yyyy_mm_dd.log
```

## TheSkyX

Connect to the main control computer via VNC (IP address and account details in the Hardware Device Info document). If TheSkyX is not already running click the 'X' icon to start it.

### Autoguider

Click the Autoguider button in the left column to open the Autoguider tab. If the Autoguider status is 'Not Connected' click the Connect button. The status should change to 'Ready'.

### Dome

Click the Dome button to open the Dome tab. If the Dome status is 'Not Connected' click the Connect button. The status should change to 'Ready', a value should appear next to Azimuth and a rendition of the dome aperture should appear on the main display. You should then home the dome by pressing the 'Find Home' button in the TheSkyX Dome window.

### Mount

Click the Telescope button to open the telescope mount tab. If the mount status is 'Not Connected' click the 'Start Up' button to bring up the drop down menu and click Connect Telescope. The status should be 'Parked'. If the status is something else park the mount for now by clicking the 'Shut Down' button to bring up the drop down menu and click Park.

## Dome Shutter

The Huntsman dome shutter is controlled by a microcontroller attached to the dome called Musca (a 'fly on the wall'). In normal operation this should be controlled by POCS (not yet, at the time of writing), but there is also a Tcl/Tk GUI app which can be used to manually open or close the shutter or check on the status of the dome battery and its solar charger. Alternatively the dome shutter can also be controlled from an iPython console.

Initially you will have to check that the control computer is paired to the Musca/TinyOS bluetooth device that controls the shutter. The default bluetooth device manager on ubuntu tends to be a bit temperamental, so it is advisable to use the alternative "blueman" bluetooth manager. This can be launched from terminal as follows,
```
sudo blueman-manager
```
Once launched you will then need to check that the control computer is paired to the Musca/TinyOS. Sometimes you will be prompted to set a new pin for the device. If this occurs simply input the current Musca pin (1234) and it should pair. Once a bluetooth connection is established to the Musca serial port, it will show up as `/dev/rfcomm0`.

To use the Musca GUI, connect to the main control computer via VNC and, if the GUI is not already running, open a terminal window and enter: 
```
cd /var/huntsman
wish Musca_huntsman.tcl &
```
This will bring up the Musca GUI, which should show a status of 'Connected'.

![Musca GUI](images/Musca-GUI.png)

Using the buttons on the Musca GUI it is possible to manually open or close the dome shutter.

**Note that Musca contains a watchdog timer that will automatically close the dome shutter after 10 minutes if no 'Keep_dome_open' message is received. It is not possible to send these messages with the current version of the GUI.**

The alternative is to control the dome shutter within an iPython console. The commands for creating the dome object for controlling the shutter are outlined below,
```
from huntsman.dome.musca import HuntsmanDome
from huntsman.utils import load_config
config = load_config()
dome = HuntsmanDome(config=config)
# get info about battery voltage and shutter status
dome.status()
dome.open()
dome.close()
```
# Starting huntsman-pocs

## SSH into the main control computer

Connect to the main control computer via SSH as user `huntsman`, i.e. `ssh -Y huntsman@<IP address>`. The IP address and password are in the Huntsman Device Info document.

## Connect to the byobu session

Once logged in to the main control computer join the byobu session by entering `byobu`.

byobu is a modern frontend for tmux/screen that enables persistent terminal sessions with multiple screens and panes. During Huntsman observing there will normally be 3 main windows, listed at the bottom of the terminal, named `POCS`, `PiLogs` and `PiCams`. Use F3/F4 to cycle through the windows, and `Ctrl-a` then an arrow key to move between panes within windows.

For working on config files, etc., it is recommended to create a new window (F2) to use as your personal working space, and rename it accordingly (F8). There are numerous guides to byobu on the internet, e.g. [this cheatsheet](https://gist.github.com/devhero/7b9a7281db0ac4ba683f).

## Pyro Name Server

The Pyro Name Server runs on the main control computers and is used by POCS to discover and connect to the distributed devices (e.g. Raspberry Pi's) and the config server. The name server needs to be running when the camera servers on the camera controllers are started or stopped.

The Pyro Name Server is normally run in a small pane in the top left of the POCS window. If it is not already running select the correct pane, then start it with

```
cd $HUNTSMAN_POCS
scripts/pyro_name_server.py
```

It should not normally be necessary to restart the Name Server but if you do select its pane and `Ctrl-c` to stop it, then run `scripts/pyro_name_server.py` to start it again.

## Pyro Configuration Server (config server)

The config server should run on the main control computer and is used by the distributed devices (e.g. Raspberry Pi's) to obtain individual configuration information (e.g. device type, lens ID, filter, etc). The config server must be running before the devices will operate correctly.

To run the server:

```
python $HUNTSMAN-POCS/scripts/start_config_server.py
```

The configuration file required by the config server is called `device_info_local.yaml` and should be located in $HUNTSMAN-POCS/conf_files. In future, the config server should be able to generate the contents of `device_info_local.yaml` via the everything management system.

A template for `device_info_local.yaml` is available in the Google Drive shared space.

## Pyro Camera Servers

The Pyro Camera Servers run on each of the distributed camera controller (Raspberry Pi's) and enable POCS to issue commands to the remote cameras. The Camera Servers for the cameras that you wish to use need to be running before starting POCS.

When a Camera Server starts it registers with the Name Server, and when the Camera Server is stopped it deregisters from the Name Server. During startup POCS queries the Name Server for a list of registered cameras and will only use those. To disable a camera (e.g. due to a hardware fault) you just need to stop its Camera Server before starting POCS.

Running the Pyro Camera Server can now be accomplished by a single command:

```
$HUNTSMAN-POCS/scripts/run_device_container.sh
```

This downloads the latest Docker image, queries the config server for the type of the device (i.e. a camera) and starts the camera server. Note that passwordless SSH access between the device and control computer should be set up to start the container without password prompts.

If you do not want to run the Docker version (which is automatically kept updated with the develop branch), follow the steps below...

The Pyro Camera Servers are run in `PiCams` byobu window, which should have one pane for each camera controller. To start a Camera Server select the corresponding pane, and if necessary SSH into the camera controller (`ssh <hostname>.local`, hostnames listed in the Huntsman Device Info document), and start/join a byobu session (`byobu`).  Then start the camera controller with:
```
cd $HUNTSMAN_POCS
scripts/pyro_camera_server.py
[password]
```
*To start all camera servers at once you can use shift-F9 to enter a command for all of the panes in the current byobu window.*

To stop a camera server select the corresponding pane and `Ctrl-c`.

## Pyro Camera Logs

The detailed logs for each distributed camera controller are displayed in the `PiLogs` byobu windows, which should have one pane for each camera controller, in the same order as in the `PiCams` window. If you need to (re)start the log viewers then select the required pane, if necessary SSH into the camera controller (`ssh <hostname>.local`), and start the log viewing with:
```
cd $PANLOG
grc tail -F -n 1000 pyro_camera_server.py-all.log 
```

Again it can be useful to use shift-F9 to start all the log viewing at once, though you'll have to add an escape character to the $:
```
cd \$PANLOG
grc tail -F -n 1000 pyro_camera_server.py-all.log 
```

## POCS logs

The main POCS logs are displayed in the right pane of the `POCS` byobu window. If they are not already being display then start the log viewing by selecting the pane and entering:
```
cd $PANLOG
grc tail -F -n 1000 ipython-all.log
```

## NGAS server

The NGAS server is responsible for archiving data with AAO. This should be running on the control computer before POCS is run.

```
cd $PANDIR/dcngas 
sudo docker-compose -f docker-compose.huntsman.yml up
```

Sometimes this can fail if the previous server was not shut down properly. In this case, run this first:

```
sudo docker-compose -f docker-compose.huntsman.yml down
```

## PEAS

The purpose of PEAS is to periodically update the database used by POCS with new weather information. It is important to ensure the PEAS loop is up and running before starting POCS. This can be accomplished via PEAS shell: 

```
$cd $POCS
$bin/peas_shell
# Inside PEAS shell do:
PEAS > load_weather
# After it loads
PEAS > start
```

## Run POCS

### Method 1: IPython

If it's not already running start IPython in the lower left panel of the `POCS` byobu window with `ipython`.

#### Import the necessary libraries:
```
from pocs.mount import create_mount_from_config
from pocs.scheduler import create_scheduler_from_config 
from huntsman.camera import create_cameras_from_config
from huntsman.observatory import HuntsmanObservatory
from pocs.core import POCS
from huntsman.utils import load_config
```

#### Load Huntsman configuration
```
config = load_config()
```
This will load the Huntsman configuration from `$HUNTSMAN_POCS/conf_files/huntsman.yaml` and `$HUNTSMAN_POCS/conf_files/huntsman_local.yaml`. `huntsman.yaml` contains the Huntsman defaults (and should not be edited) while any sections present in `huntsman_local.yaml` will override the corresponding sections in `huntsman.yaml`.

#### Create cameras
```
cameras = create_cameras_from_config()
```
This creates a dictionary of `Camera` instances for all locally connected and/or distributed cameras. The step will initialise the hardware of each camera in turn, which can take a long time (several minutes). You can follow the progress in the POCS log and Pyro Camera Server logs.

#### Create mount
```
mount = create_mount_from_config(config)
mount.initialize()
```
The creates the connection to TheSkyX that is used to control the telescope mount, and initialises it.

#### Create the scheduler
```
scheduler = create_scheduler_from_config(config)
```

#### Create the observatory
```
observatory = HuntsmanObservatory(cameras=cameras, mount=mount, scheduler=scheduler, with_autoguider=True, take_flats=True)
```

#### Create POCS
```
pocs = POCS(observatory, simulator=['power',])
pocs.initialize()
```
The `simulator` argument is a list of hardware subsystems that should be replaced by simulators. For Huntsman we need to use the 'power' simulator because unlike PANOPTES we do not have a mains power supply monitor (yet). Other occasionally useful options that can be added to the list are 'night' (forces POCS to act as if its always nighttime to allow daytime testing) and 'weather' (ignores weather data and pretends the weather is always suitable for observing).

#### Run POCS:
```
pocs.run()
```
This starts automated observing mode. Once running the only way to stop POCS is via POCS Shell, or by `Ctrl-c` in the IPython session where `pocs.run()` was called.

#### Park Huntsman
```
pocs.park()
```
When running POCS should automatically park at the end of the night, or if the weather becomes unsuitable. If you have stopped POCS and need to manually park Huntsman however this is the command to do it. 

At the moment this only parks the mount, it does not close the dome shutter or rotate the dome to the park position. To close the dome shutter use the Musca GUI, and to park the dome at the correct position use the Dome tab in TheSkyX. After the mount has finished parking click 'GotoAz' and enter 30 degrees. Once the dome has rotated into position click 'Park' to ensure it stays put.

#### Power down
```
pocs.power_down()
```
This command will park the mount (and, once implemented, the dome) then disconnect from TheSkyX.

#### Clean up

To close connections to all hardware and start afresh first park (or power down) and then exit the IPython session with `Ctrl-d`. It is not normally necessary to shut down either the Camera Servers or the Name Server. These can be left running unless there is a need to update the software, or a problem with a camera.

### Method 2: POCS Shell

# Troubleshooting

## Quick setup and run command sequence

The following in an ipython session will setup and run POCS. Uncomment `os.environ` command to trick POCS into thinking it is time for evening twilight flats.

```python
from pocs.mount import create_mount_from_config
from pocs.scheduler import create_scheduler_from_config
from huntsman.camera import create_cameras_from_config
from huntsman.observatory import HuntsmanObservatory 
from pocs.core import POCS
from huntsman.utils import load_config
import os
config = load_config()
os.environ['POCSTIME'] = "2019-12-13 09:35:00"
cameras = create_cameras_from_config() 
mount = create_mount_from_config(config)  
mount.initialize()
scheduler = create_scheduler_from_config(config) 
observatory = HuntsmanObservatory(cameras=cameras, mount=mount, scheduler=scheduler, with_autoguider=True, take_flats=True) 
pocs = POCS(observatory, simulator=['power','weather']) 
pocs.initialize()
pocs.run()    
```

## Checkout alternative branch

First give access to your fork:
```
cd $POCS/../huntsman-pocs
git remote add lspitler https://github.com/lspitler/huntsman-pocs.git
git fetch lspitler
```

Then check out your branch and make sure its installed via setup.py:
```
git checkout remotes/lspitler/flat_field_debug
python setup.py develop
```

Be sure to set back to default:

```
cd $POCS/../huntsman-pocs
git checkout origin develop
git pull origin develop
python setup.py develop
```

## Setting observing time to test different POCS states

From command line can set to just before evening twilight calibration sequence (time UTC):
```
export POCS_TIME="2019-12-13 09:30:00"
```

*Remember* to unset this environment variable when finished:
```
unset POCS_TIME
```

Can also set/unset from e.g. jupyter notebook or ipython:
```
import os
os.environ['POCSTIME'] = "2019-12-13 09:30:00"

#and unset
del os.environ['POCSTIME']
```

## Old IERS A file

When running POCs, you may encounter a warning that looks like: 
```
Interpolating from IERS_auto using predictive values that are more than 30 days old
```
This is problematic as it means Huntsman does not know what time it is and can therefore behave unexpectedly. To fix this, ensure that the latest version of astropy is installed. You can then try and manually download the IERS files:
```
from astropy.utils.data import download_file
from astropy.utils.iers import IERS_A_URL
download_file(IERS_A_URL, cache=True)
```
If that doesn't work (e.g. because of a HTTPError), then you can try and download from a mirror instead:
```
from astropy.utils.iers import IERS_A_URL_MIRROR
download_file(IERS_A_URL_MIRROR, cache=True)
```
You may find additional information [here](https://github.com/astropy/astropy/issues/9499).

## Reboot into BIOS
If, for whatever reason, you need to boot into BIOS on the control computer you can use the following command,
```
sudo systemctl reboot --firmware-setup
```
The normal method of pressing a specific key during start up does not appear to work for the control computer.

## Dome Home position not triggering
Occasionally the dome controller will stop detecting when the dome passes the home position. This seems to occur when moving the dome for the first time after a couple of days of inactivity. Manually (or through TheSkyX GUI) sending the dome back and forth over the home position (using webcam for reference) appears to "fix" the problem. Restarting the dome control server running on the domepi also appears to help.