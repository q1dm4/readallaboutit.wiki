_all credit goes to https://rocketmap.readthedocs.io/  all documentation was taken from there and modified for forks of the master._

# RocketMap OSM Fork Installation on Windows

## Prerequisites

Follow one of the guides below to get the basic prerequisites installed:

 * https://github.com/q1dm4/readallaboutit/wiki/RM-Windows-Prerequisites

You will also need a MySQL server installed:


 * [MySQL Install](https://github.com/q1dm4/readallaboutit/wiki/RM-Installing-MySQL)


## Downloading the Application

* from a command prompt at the C:\ type the line below

* git clone https://github.com/cecpk/OSM-Rocketmap.git

* cd OSM-Rocketmap  (change to the directory of OSM-RocketMap)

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

### before the requirements doc, I had to manually cython, pyproj, and mysqlclient

* pip install cython

Manually install Pyproj using a whl
* go here to download https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyproj 
* Grab this file, or the 64 bit version,,,,  pyproj‑1.9.6‑cp27‑cp27m‑win32.whl and copy it into C:\OSM-Rocketmap

* pip install pyproj‑1.9.6‑cp27‑cp27m‑win32.whl

Manually install mysqlclient using a whl
* go here to download https://www.lfd.uci.edu/~gohlke/pythonlibs/#mysqlclient
* Grab this file, or the 64 bit version,,,,  pip install mysqlclient-1.4.2-cp36-cp36m-win32.whl and copy it into C:\OSM-Rocketmap

* pip install mysqlclient-1.4.2-cp36-cp36m-win32.whl

Now follow the install for the requirements doc

* pip install -r requirements.txt

## Building Front-End Assets

In order to run from a git clone, you must compile the front-end assets with node. Make sure you have node installed for your platform:

 * `Windows/OSX <https://nodejs.org/en/download/>`_ (Click the Windows or Macintosh Installer respectively)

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
* * Database Settings, db-host, db-name, db-user, db-pass
* * Enable db-cleanup
* * Location

To launch, run with the -os switch.  This launches the web portion only.
* python runserver.py -os

Once your setup is running, open your browser to http://localhost:5000 and your pokemon will begin to show up! Happy hunting!
# http://localhost:5000 

Get the Icons,, download pogo assets and then change config......
install imagemagick and update config.....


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
