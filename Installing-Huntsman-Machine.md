This page describes how to do a clean install of everything that is required to run Huntsman POCS.

> Note: This setup assumes a Max OSX High Sierra installation

## Setup environment

A few environment variables should be added to your `$HOME/.bash_profile`. These settings might require
opening a new terminal before they take effect.

Edit the file and add these at the end:
```
export PANUSER=huntsman
export PANDIR=/var/huntsman
export POCS=${PANDIR}/POCS
export PAWS=${PANDIR}/PAWS
export HUNTSMAN_POCS=${PANDIR}/huntsman-pocs
```

## Anaconda Python

Anaconda is used to install python and all related modules.

**Setup anaconda**
```
curl https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh -o anaconda.sh
# The -b option assumes you agree to license
bash anaconda -b -p $HOME/anaconda3
rm anaconda.sh
echo 'export PATH="$HOME/anaconda3/bin:$PATH"' >> $HOME/.bash_profile
```

**Setup Huntsman environment**
Open a new terminal and verify that you are running the anaconda version of Python. Type `python -V`
and you should see something similar to `Python 3.6.3 :: Anaconda, Inc.`.

To create a new environment with some default modules:
```
conda create -n huntsman-pocs-env python=3 numpy scipy jupyter
```
You will be prompted to confirm packages and will probably see a large number or them. This is okay
and you should agree to them. This may take a while to run.

After install we want to ensure that the terminal is always loading this environment:
```
echo 'source activate huntsman-pocs-env' >> $HOME/.bash_profile
```


### Homebrew
A few items are installed via [Homebrew](https://brew.sh/):
```
brew install pkg-config
brew install md5sha1sum
brew install cairo
brew install netpbm
brew install libpng
brew install libjpeg
brew install libz
brew install bzip2
brew install swig
brew install cfitsio
```