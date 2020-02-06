# Set up access to Pi

* To auto ssh into one, follow instructions at [this link](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md).
* Enable ssh access with monitor??
* Turn off LEDs for dome: https://github.com/AstroHuntsman/huntsman-dome/issues/15

# Setting up a docker-less version

See [this link](https://github.com/panoptes/POCS/wiki/RaspPi:-POCS-and-the-Pi).

# Setting up a docker version

## Set up docker

Ssh into the Pi. 

```bash
sudo apt-get install apt-transport-https ca-certificates software-properties-common -y
curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh
sudo usermod -aG docker huntsman
```
