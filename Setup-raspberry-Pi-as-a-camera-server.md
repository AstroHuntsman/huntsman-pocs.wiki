## Set up access to Pi

* via MicroSD card reader, install rasberian image as described at [this link](https://www.raspberrypi.org/documentation/installation/installing-images/). Use the lite version, as we don't really need desktop functionality and this frees up a lot of space.
* Enable ssh access, put MicroSD card into reader (Sarah has one) and add a file named `ssh` with no extension to the top directory (boot)
* If accessing the pi locally, you can just use `ssh pi@raspberrypi.local` for the first login. Use default username and password: pi, raspberry
* add users for huntsman with admin privileges: `sudo adduser huntsman` if it asks for room number etc, just press enter until it asks if your information is correct.
* change hostname: `sudo nano /etc/hostname`
* also change hostname in here: `sudo nano /etc/hosts`
* log out, and power down and disconnect the pi to make the changes, then log back in as `pi@pi-name.local` with raspberry as the password. 
* give huntsman sudo privileges `sudo usermod -a -G sudo huntsman` 
* To auto ssh into the Pi itself from e.g. the control computer, follow instructions at [this link](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md).
* logout/login as huntsman. This will look something like `huntsman@pi-name.local` then delete default pi user as its has a known password: `sudo deluser pi`
* Use `ssh-copy-id` to enable autologin to control computer so sshfs works.
* Turn off LEDs for dome using the steps outlined at [this link](https://github.com/AstroHuntsman/huntsman-dome/issues/15).

## Setting up a docker-less version

See [this link](https://github.com/panoptes/POCS/wiki/RaspPi:-POCS-and-the-Pi).

## Setting up a docker version

### Add user to necessary groups
```
sudo usermod -a -G dialout,plugdev,netdev,users,input,spi,i2c,gpio huntsman
```

### Install packages
```
sudo apt-get update
sudo apt-get -y install git python3-pip byobu vim grc
```

### Set-up environment variables
```
echo -e "\n#HUNTSMAN-POCS" >> ~/.bashrc
echo "export PANDIR=/var/huntsman" >> ~/.bashrc
echo 'export HUNTSMAN_POCS=$PANDIR/huntsman-pocs' >> ~/.bashrc
source ~/.bashrc
```

### Install minimal Huntsman-POCS
```
sudo mkdir -p $PANDIR
sudo chown -R huntsman $PANDIR
cd $PANDIR
git clone https://github.com/AstroHuntsman/huntsman-pocs.git
```

### Install and set-up docker
```
sudo apt-get install apt-transport-https ca-certificates software-properties-common -y
curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh
sudo usermod -aG docker huntsman
sudo pip3 install docker-compose
```

### Pull the camera docker image
```
docker pull huntsmanarray/camera:latest
```
