_all credit goes to https://rocketmap.readthedocs.io/  all documentation was taken from there and modified for forks of the master._
# Basic Installation

These instructions cover an installation from the develop branch in git.

## Prerequisites

Follow one of the guides below to get the basic prerequisites installed:

 * https://github.com/foreverstamp/readallaboutit/wiki/RM-Windows-Prerequisites
 * :doc:`linux`

You will also need a MySQL server installed:

 * [MySQL Install](https://github.com/foreverstamp/readallaboutit/wiki/RM-Installing-MySQL)

## Credentials
***********

* You'll need an active Pokemon Trainer Club account or Google account
* Get a :doc:`google-maps`

Downloading the Application
***************************

To run a copy from the latest ``develop`` branch in ``git`` you can clone the repository:

.. code-block:: bash

  git clone https://github.com/cecpk/OSM-Rocketmap.git

## Installing Modules

At this point you should have the following:

 * Python 2.7
 * pip
 * RocketMap application folder

First, open up your shell (``cmd.exe``/``terminal.app``) and change to the directory of RocketMap.

You can verify your installation like this:

*   python --version
*   pip --version

The output should look something like:

  $ python --version
  Python 2.7.12
  $ pip --version
  pip 8.1.2 from /usr/local/lib/python2.7/site-packages (python 2.7)

Now you can install all the Python dependencies, make sure you're still in the directory of RocketMap:

**Windows:**

before the requirements doc, I had to manually cython

* pip install cython.

Additionally I had to manually install Pyproj using a whl
* Install Pyproj on windows
* https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyproj 
* pyproj‑1.9.6‑cp27‑cp27m‑win32.whl

Now follow the install for the requirements doc

* pip install -r requirements.txt

**Linux/OSX:**

*   sudo -H pip install -r requirements.txt

## Building Front-End Assets

In order to run from a git clone, you must compile the front-end assets with node. Make sure you have node installed for your platform:

 * `Windows/OSX <https://nodejs.org/en/download/>`_ (Click the Windows or Macintosh Installer respectively)
 * Linux -- refer to the `package installation <https://nodejs.org/en/download/package-manager/>`_ for your flavor of OS"

Once node/npm is installed, open a command window and validation your install:

*   node --version
*   npm --version

The output should look something like:

  $ node --version
  v4.7.0
  $ npm --version
  3.8.9

Once node/npm is installed, you can install the node dependencies and build the front-end assets:

*   npm install

The assets should automatically build (you'd see something about "grunt build")
If that doesn't happen, you can directly run the build process:
  * npm run build


## Basic Launching
***************

You need to have a few things in place in order to launch
* Go to the configs folder, and open config.ini.example
* Rename to config.ini
* Modify these lines
* * Database Settings, db name, db user, dg pass
* * Location

To launch, run with the -os switch.  This launches the web portion only.
* python runserver.py -os

Once your setup is running, open your browser to http://localhost:5000 and your pokemon will begin to show up! Happy hunting!
# http://localhost:5000 

## Updating the Application
************************

You can update with a few quick commands:

*   git pull
*   pip install -r requirements.txt --upgrade (Prepend sudo -H on Linux)
*   npm run build

## Getting the icons to work

1. git clone this into your OSM-rocketmap directory https://github.com/ZeChrales/PogoAssets/
* you should now have a folder named PogoAssets in your osm-rocketmap folder.
2. In the rocketmap config.ini change these:
* pogo-assets: c:\osm-rocketmap\PogoAssets  (dont forget to remove the # at the begging of the line)
* generatate-images (just remove the # to make it active)
3. Install ImageMagik https://imagemagick.org/index.php
* Checked off all the options when asked what options to install.
4. Restart RocketMap
