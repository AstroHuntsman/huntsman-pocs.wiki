## Set up auto ssh

Just follow instructions at [this link](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md).

## Set up docker

Ssh into the Pi. 

```bash
sudo apt-get install apt-transport-https ca-certificates software-properties-common -y
curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh
sudo usermod -aG huntsman pi
```
