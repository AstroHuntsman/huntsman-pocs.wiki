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

Using the buttons on the Musca GUI it is possible to manually open or close the dome shutter. **Note that Musca contains a watchdog timer that will automatically close the dome shutter after 10 minutes if no 'Keep_dome_open' message is received. It is not possible to set these messages with the current version of the GUI.**

# Starting huntsman-pocs

## SSH into the main control computer


## Connect to the byobu session

## Pyro Name Server

## Pyro Camera Servers

## Pyro Camera Logs

## Run POCS

### Method 1: IPython

### Method 2: POCS Shell

# Troubleshooting

