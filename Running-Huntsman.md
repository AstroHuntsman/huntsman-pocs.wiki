# Prerequisites

## Google Drive access

A lot of important technical information about Huntsman and its systems are kept in a Google Drive folder, 'huntsman important documents'. Before observing you should ensure you have access to this folder. Of particular use is the 'Hardware Device Info' document, which contains the IP addresses and account credentials for the Huntsman systems you will need to connect to.

## VPN access

In order to access any Huntsman systems you will need to be connected to the Huntsman VPN. It is an L2TP/IPsec VPN and the credentials needed to connect can be found in the 'Hardware Device Info' document. Mac OS X has native support for this VPN type, for Ubuntu Linux you may need to install `network-manager-l2tp` and `network-manager-l2tp` before configuring the VPN in Network Manager.

## VNC client

In order to remotely operate Huntsman's main control computer you will need to connect to it over VNC. In order to do this you will need a VNC client (e.g. Remmina) installed on your computer.

# Preparation

## Webcams

Open both the external and internal webcams in browser tabs. The IP addresses and account details are in the Hardware Device Info document. Do a visual check for bad weather, people in the dome or anything else potentially obstructing the movement of the mount. The internal webcam and can pan, tile and zoom.

### Dome lights

To view the inside of the dome when it is dark outside it will be necessary to turn on the dome interior lights. These can be controlled via the 'Colours for Hue' app on the main control computer. Connect via VNC and click the light globe icon in the taskbar. Remember to turn them off again before observing.

## Weather

Huntsman has its own weather station (AAG CloudWatcher with anemometer) to enable it to make its own decisions about whether conditions are suitable for observing or not. Nonetheless it is a good idea to check other weather resources, e.g.

* [AAT Weather Data](http://aat-ops.anu.edu.au/AATdatabase/met.html)
* [2.3m/SkyMapper weather data](https://www.mso.anu.edu.au/metdata/)
* [Bureau of Meteorology](http://www.bom.gov.au/)
* [Weatherzone](https://www.weatherzone.com.au/)

## Power

Most Huntsman systems are powered via a Network Power Switch (NPS), which allows the mains power supply to each Huntsman subsystem to be turned on or off remotely. The IP address and account details for the web interface of this NPS are in the Hardware Device Info document. When you connect to the NPS you will see the Plug Status page, similar to the following:

![NPS Plug Status example](images/nps-example.png)

For observing all of the outputs should be ON, except for the currently unused A4 outlet. If any of the other outlets are turned off you need to turn them on by clicking 'Plug Control', then using the drop down menu next to the outlet to select 'On', then click 'Confirm Actions', then confirm again.

If it is necessary to power cycle part of Huntsman it can be done my selecting 'Reboot' from the Plug Control drop down menu.

## TheSkyX

Connect to the main control computer via VNC (IP address and account details in the Hardware Device Info document). If TheSkyX is not already running click the 'X' icon to start it.

### Autoguider

Click the Autoguider button in the left column to open the Autoguider tab. If the Autoguider status is 'Not Connected' click the Connect button. The status should change to 'Ready'.

### Dome

Click the Dome button to open the Dome tab. If the Dome status is 'Not Connected' click the Connect button. The status should change to 'Ready', a value should appear next to Azimuth and a rendition of the dome aperture should appear on the main display.

### Mount

Click the Telescope button to open the telescope mount tab. If the mount status is 'Not Connected' click 'Start Up' button bring up the drop down menu and click Connect Telescope. The status should be 'Parked'. If the status is something else park the mount for now by clocking the 'Shut Down' button to bring up the drop down menu and click Park.

## Dome Shutter

The Huntsman dome shutter is controlled by a microcontroller attached to the dome called Musca (a 'fly on the wall'). In normal operation this should be controlled by POCS (not yet, at the time of writing), but there is also a Tcl/Tk GUI app which can be used to manually open or close the shutter or check on the status of the dome battery and its solar charger.

To use this connect to the main control computer via VNC and, if the GUI is not already running, open a terminal window and enter: 
```
cd /var/huntsman
wish Musca_huntsman.tcl &
```
This will bring up the Musca GUI, which should show a status of 'Connected'.

![Musca GUI](images/Musca-GUI.png)

Using the buttons on the Musca GUI it is possible to manually open or close the dome shutter.

**Note that Musca contains a watchdog timer that will automatically close the dome shutter after 10 minutes if no 'Keep_dome_open' message is received. It is not possible to send these messages with the current version of the GUI.**

# Starting huntsman-pocs

## SSH into the main control computer

Connect to the main control computer via SSH as user `huntsman`, i.e. `ssh -Y huntsman@<IP address>`. The IP address and password are in the Huntsman Device Info document.

## Connect to the byobu session

One logged in to the main control computer join the byobu session by entering `byobu`.

byobu is a modern frontend for tmux/screen that enables persistent terminal sessions with multiple screens and panes. During Huntsman observing there will normally be 3 main windows, listed at the bottom of the terminal, named `POCS`, `PiLogs` and `PiCams`. Use F3/F4 to cycle through the windows, and `Ctrl-a` then an arrow key to move between panes within windows.

For working on config files, etc., it is recommended to create a new window (F2) to use as your personal working space, and rename it accordingly (F8). There are numerous guides to byobu on the internet, e.g. [this cheatsheet](https://gist.github.com/devhero/7b9a7281db0ac4ba683f).

## Pyro Name Server

The Pyro Name Server runs on the main control computers and is used by POCS to discover and connect to the distributed camera controllers (Raspberry Pi's). The name server needs to be running when the camera servers on the camera controllers are started or stopped.

The Pyro Name Server is normally run in a small pane in the top left of the POCS window. If it is not already running select the correct pane, then start it with
```
cd $HUNTSMAN_POCS
scripts/pyro_name_server.py
```

It should not normally be necessary to restart the Name Server but if you do select its pane and `Ctrl-c` to stop it, then run `scripts/pyro_name_server.py` to start it again.

## Pyro Camera Servers

The Pyro Camera Servers run on each of the distributed camera controller (Raspberry Pi's) and enable POCS to issue commands to the remote cameras. The Camera Servers for the cameras that you wish to use need to be running before starting POCS.

When a Camera Server starts it registers with the Name Server, and when the Camera Server is stopped it deregisters from the Name Server. During startup POCS queries the Name Server for a list of registered cameras and will only use those.

To disable a camera (e.g. due to a hardware fault) you just need to stop its Camera Server before starting POCS.

The Pyro Camera Servers are run in `PiCams` byobu window, which should have one pane for each camera controller. To start a Camera Server select the corresponding pane, and if necessary SSH into the camera controller (`ssh <hostname>.local`, hostnames listed in the Huntsman Device Info document), and start/join a byobu session (`byobu`).  Then start the camera controller with:
```
cd $HUNTSMAN_POCS
scripts/pyro-camera-server.py
```

To stop a camera server select the corresponding pane and `Ctrl-c`.

## Pyro Camera Logs

The detailed logs for each distributed camera controller are displayed in the `PiLogs` byobu windows, which should have one pane for each camera controller, in the same order as in the `PiCams` window. If you need to (re)start the log viewers then select the required pane, if necessary SSH into the camera controller (`ssh <hostname>.local`), and start the log viewing with:
```
cd $PANLOG
grc tail -F -n 1000 pyro_camera_server.py-all.log 
```

## Run POCS

### Method 1: IPython

Import the main libraries to run Huntsman:
```
from pocs.mount import create_mount_from_config
from pocs.scheduler import create_scheduler_from_config 
from huntsman.camera import create_cameras_from_config
from huntsman.observatory import HuntsmanObservatory
from pocs.core import POCS
from huntsman.utils import load_config
```

Set up the configuration for cameras and mount:
```
config = load_config()
cameras = create_cameras_from_config()
mount = create_mount_from_config(config)
mount.initialize()
```

Create the scheduler and observatory instances and initialize POCS:
```
scheduler = create_scheduler_from_config(config)
observatory = HuntsmanObservatory(cameras=cameras, mount=mount, scheduler=scheduler)
pocs = POCS(observatory, simulator=['power', 'weather'])
pocs.initialize()
```

Autofocus the cameras created above:

```
focus_events = observatory.autofocus_cameras()
```

Check for the status of focusing for each camera, waiting for each event to finish:
```
for i, event in enumerate(focus_events):
    event.wait()
    print(f"{i+1} cameras finished.")
```

Defocus manually a certain number of encoder units from the autofocus position found above:
```
# Number of encoder units to move from the autofocus position.
defocus_units = 20
```

```
# Defocus the given number of encoder units in each camera.
for camera in cameras.values():
    camera.focuser.move_by(defocus_units)
```

Take a given number of exposures with all of the cameras at the same time, where each exposure is saved into the corresponding directory for each camera, and with a timestamp in their names to avoid overwriting. The latter is useful when taking many consecutive exposures, specially in the Huntsman Exoplanet Mode.
```
# Import datetime to insert a timestamp in each image.
from datetime import datetime
```
```
# Set the number of exposures to take.
number_exposures = 200
```
```
# Set the exposure time in seconds.
exposure_time = 30
```
```
# Get the date for the night, and name the
# directory where the data will be saved.
night_date = datetime.utcnow().isoformat()[0:10]
data_directory = f"data_{night_date}"
```
```
for i in range(number_exposures):
    print(f"Starting exposures {i+1} of {number_exposures}")
    exposure_events = []
    for camera in cameras.values():
        timestamp = datetime.utcnow().isoformat()
        name = f"/var/huntsman/data_directory/{camera.uid}/{timestamp}.fits"
        exposure_events.append(camera.take_exposure(seconds=exposure_time,
                                                    filename=name))
        print(f"Exposure {name} started.")
    for e in exposure_events:
        e.wait() 
```
Park the mount when the observation finishes:
<br/>
<br/>
Option 1:
```
observatory.park()
```
Option 2:
```
mount.park()
```

### Method 2: POCS Shell

# Troubleshooting

