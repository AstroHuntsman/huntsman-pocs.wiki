# _THESE INSTRUCTIONS ARE OUTDATED AND HAVE BEEN SUPERSEDED BY [THIS PAGE](https://github.com/AstroHuntsman/huntsman-pocs/wiki/Running-Huntsman). DO NOT USE THESE INSTRUCTIONS TO START UP HUNTSMAN. THIS PAGE HAS BEEN RETAINED FOR REFERENCE ONLY._


# Starting Huntsman POCS

There are a few items that should be initially started. It's best to do this in something like 
`byobu` or `screen` inside a terminal so that the session doesn't die if the terminal application itself does.

## Before starting the system

The files below assume the following environment variables:

`PANDIR=/var/huntsman`  
`HUNTSMAN_POCS=${PANDIR}/huntsman-pocs`  
`POCS=${PANDIR}/POCS`  
`PAWS=${PANDIR}/PAWS`

You should also be in the `huntsman-pocs-env` conda environment:

```
source activate huntsman-pocs-env
```

> Note: If you need to create the `huntsman-pocs-env`, run the following:
>```
> conda create -n huntsman-pocs-env python-3.6 jupyter scipy numpy
> cd $POCS && pip install -r requirements.txt
> cd $HUNTSMAN_POCS && pip install -r requirements.txt
>```

## Turn on TheSkyX

Just click on the icon on the control computer. Make sure it connects to the mount.

## Starting the system

Each of the following items should be run in a separate screen:

**Message forwarder**  
This is used for forwarding messages between the various components
```
python $POCS/scripts/run_messaging_hub.py --from_config
```

**Mongo**  
Used for storing metadata
```
mongod --dbpath $PANDIR/mongo_data --logpath $PANDIR/logs/mongo.log --fork
```

**PEAS Shell**  
Reads the weather data for now
```
cd $POCS
bin/peas_shell
# Inside PEAS shell do:
load_weather
# After it loads
start
```

**Pyro4 Cameras**
The RaspberryPi cameras need a server to talk to each other:
```bash
cd $POCS
scripts/pyro_name_server.py
```

Then each Pi needs to run a copy of the camera server. Log onto the Pi by ip address, start a long-running byobu session, then start the scripts:

```bash
# After login
byobu
# In byobu session
cd /var/huntsman/POCS
scripts/pyro_camera_server.py
```


**PAWS**  
If you want to run the website:
```
cd $PANDIR/PAWS
python app.py
```

Note that if a jupyter notebook is running it will default to port 8888, same as PAWS. PAWS can be started with an optional `--port=8890`.

### Running in Jupyter Console
If you want to run Hunstman in a jupyter console do the following inside `jupyter-console`, which should be run from `$HUNTSMAN_POCS`:

```
from pocs.core import POCS
from huntsman.observatory import HuntsmanObservatory
import os
obs = HuntsmanObservatory(simulator=['weather']) # Or pass nothing as simulator
pocs = POCS(obs, messaging=True, 
            state_machine_file='{}/conf_files/state_machine.yaml'.format(os.getenv('HUNTSMAN_POCS')))
pocs.initialize()
pocs.run()
```

Current available simulators are:
* weather (doesn't check if rainy)
* dome (doesn't send real dome commands like Open/Close)
* night (I think this will run even during the day)
* mount
* camera

Options to send into HuntsmanObservatory initalisation include:
* take_flats=False (takes twilight flats if it is the right time)
* with_autoguider=True (uses AutoGuider via TheSKyX)
* hdr_mode=False (takes a few short exposures before starting the long exposures)
* run_once=False (if true, it just does one target and then parks)

### Log files
To view the running log files do:
```
grc tail -F $PANDIR/logs/<log_file_name>
```

The `log_file_name` will depend on how you run the program. For the jupyter consoles this will be `ipykernel_launcher.py-all.log`. You can look in the directory to see the latest file.

## Updating the system

To update POCS do the following:

```
cd $POCS
git pull origin develop
python setup.py install
```