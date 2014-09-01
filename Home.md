## DOWNLOADING

First of all, you will need to download these 2 folders:
* scisola
* scisola_tools

## USAGE

#### scisola
Contains the scisola source code.

#### scisola_tools/ISOLA
Contains the ISOLA source code calibrated for scisola software (actually scisola_tools/ISOLA).

#### scisola_tools/crustal.dat
A sample of the crustal model that will be used. You can modify it at your needs.


## INSTALLATION

* You need to install these python libraries (some of them are already installed):
    + PyQt4 (4.8.4)
    + ObsPy (0.8.4)
    + matplotlib (1.3.1)
    + numpy (1.7.1)
    + multiprocessing (0.70a1)
    + MySQLdb (1.2.3)
    + psycopg2 (2.5.1)
    + logging (0.5.1.2)
    + distutils (2.7.4)
    + decimal (1.7)
    + mpl_toolkits
    + PIL
    + subprocess
    + shutil
    + codecs
    + operator
    + os
    + time
    + sys
    + datetime

    Python language version: (2.7.4):
* You have to compile the ISOLA code by running the compile.sh but you need to have already installed the gfortran at your Linux OS.


## EXECUTION

If the entire installation process is completed.
You just execute the file scisola/scisola.py by running >>> `python scisola.py`
