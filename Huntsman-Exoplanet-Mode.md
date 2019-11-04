## Focusing of cameras.

### Autofocus the cameras created above:

```
focus_events = observatory.autofocus_cameras()
```

### Check for the status of focusing for each camera, waiting for each event to finish:
```
for i, event in enumerate(focus_events):
    event.wait()
    print(f"{i+1} cameras finished.")
```

## Manual defocusing of cameras.

Once POCS is initialized, we can proceed to take some exposures with Huntsman. The Huntsman Telescope uses the telescope defocusing technique in order to increase the photometric precision of observations, so the first step is to autofocus the cameras and then defocusing a given number of encoder units from that autofocus position.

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

## Start exoplanet observation

We need to give a number of exposures to take with all of the cameras at the same time, where each exposure is saved into a directory with the name of each camera. We also need to give an identifier for each image name (i.e. a timestamp) in order to avoid overwriting. This is useful when taking many consecutive exposures with short exposure times, specially in this Exoplanet Mode.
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

### Park the mount when the observation finishes:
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