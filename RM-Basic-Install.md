_all credit goes to https://rocketmap.readthedocs.io/  all documentation was taken from there and modified for forks of the master._
# Basic Installation

These instructions cover an installation from the develop branch in git.

## Prerequisites

Follow one of the guides below to get the basic prerequisites installed:

 * :doc:`osx`
 * :doc:`windows`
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


### $$$$$$$$$$$$ Deprecated, kept for reference $$$$$$$$$$$$$$$

Read through the available options and set all the required CLI flags to start your own server. At a minimum you will need to provide a location, account login credentials, and a :doc:`google maps key <google-maps>`.

The most basic config you could use would look something like this:

 python ./runserver.py -ac accounts.csv -st 10 \
 -l "a street address or lat/lng coords here" -k "MAPS_KEY_HERE" \

Let's run through this startup command to make sure you understand what flags are being set.
Things to Know
**************

 * You may want to use more than one account to scan with RocketMap. `Here <https://rocketmap.readthedocs.io/en/develop/first-run/multi-account.html>`_ is how to use as many accounts as your heart desires.
 * Your accounts need to complete the tutorial before they will be any use to RocketMap! `Here <https://rocketmap.readthedocs.io/en/develop/first-run/tutorial.html>`_ is how do that with RM.
 * You might experience your accounts encountering Captchas at some point. `Here <https://rocketmap.readthedocs.io/en/develop/first-run/captchas.html>`_ is how we handle those.
 * Due to recent updates, you might experience a shaddow ban. `Here <https://rocketmap.readthedocs.io/en/develop/first-run/Blinding.html>`_ is what you need to know.
 * All of these flags can be set inside of a configuration file to avoid clutter in the command line. Go `here <http://rocketmap.readthedocs.io/en/develop/first-run/configuration-files.html>`_ to see how.
 * A full list of all commands are available `here. <https://rocketmap.readthedocs.io/en/develop/first-run/commandline.html>`_
 * A few tools to help you along the way are located `here. <https://rocketmap.readthedocs.io/en/develop/extras/Community-Tools.html>`_




Watch the `latest changes <https://github.com/RocketMap/RocketMap/commits/develop>`_ on `Discord <https://discord.gg/RocketMap>`_ to know when updating will require commands other than above.

IMPORTANT Some updates will include database changes that run on first startup. You should run only one``runserver.py`` command until you are certain that the DB has been updated. You will know almost immediately that your DB needs updating if **Detected database version x, updating to x** is printed in the console. This can take a while so please be patient. Once it's done, you can start all your instances like you normally would.
