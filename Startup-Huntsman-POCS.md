# Starting Huntsman POCS

There are a few items that should be initially started. It's best to do this in something like 
`byobu` or `screen` inside a terminal so that the session doesn't die if the terminal application itself does.

The files below assume the following environment variables:

`PANDIR=/var/panoptes`
`HUNTSMAN_POCS=${PANDIR}/huntsman-pocs`
`POCS=${PANDIR}/POCS`

You should also be in the `huntsman-pocs-env` conda environment:

```
source activate huntsman-pocs-env
```

Each of the following items should be run in a separate screen:

**Message forwarder**  
This is used for forwarding messages between the various components
```
python $POCS/scripts/start_messenger.py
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

**PAWS**  
If you want to run the website:
```
cd $PANDIR/PAWS
python app.py
```