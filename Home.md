Use the newer and more enchanced version, named Gisola, which is available at https://github.com/nikosT/Gisola

<a href="https://github.com/nikosT/Gisola">
<img src="https://github.com/nikosT/Gisola/blob/main/gisola.png" width="30%"/>
</a>
<br/><br/><br/>

***

The scisola software is no longer maintained. 

![scisola](https://github.com/nikosT/scisola/blob/master/scisola_dev/dsg/logo/logo5.png)
User Guide

***
## scisola web page
http://students.ceid.upatras.gr/~triantafyl/scisola/<br>
http://www.cslab.ntua.gr/~ntriantafyl/scisola/  (mirror)

## more
A more extensive description of scisola can be found here:<br>
http://students.ceid.upatras.gr/~triantafyl/scisola/master_thesis.pdf

## scisola mailing list
To subscribe send a blank e-mail to: scisola+subscribe@googlegroups.com<br>
To unsubscribe send a blank e-mail to: scisola+unsubscribe@googlegroups.com<br>
To send a message send an e-mail to scisola@googlegroups.com

## NEWS
scisola2http (plugin to scisola)
Features:
* Real-time MT solutions monitoring
* Quality value provision of the MT solution

By using this script, scisola can update an html webpage with new MT solutions, in real-time.
The webpage includes a google map containing marks with the solutions. A list with the latest 50 solutions, 
and a solution review for each MT calculation. It can also run a simple HTTP server for quick view.
Take a look at the [screenshots](#scisola2http).
Quality is defined according to procedure followed in the Geodynamical Institute at the National Observatory of Athens (GI-NOA) for manual MT solutions (Scognamiglio et al, 2009). Development of this scisola plugin was supported by GI-NOA.
## DOWNLOADING

First of all, you will need to download these 2 folders:
* scisola
* scisola_tools

## USAGE

| File/Folder   | Description |
|:----------|:-------------|
| **scisola** |  _contains the scisola source code_ |
| **scisola_tools/ISOLA (old)** | _contains the ISOLA source code calibrated for scisola software (actually scisola_tools/ISOLA)_|
| **scisola_tools/ISOLA15 (old)** | _contains the new ISOLA source code calibrated for scisola software (actually scisola_tools/ISOLA15)_|
| **scisola_tools/ISOLA17 (new)** | _contains the new ISOLA source code calibrated for scisola software (actually scisola_tools/ISOLA17)_|
| **scisola_tools/crustal.dat** | _a sample of the crustal model that will be used. You can modify it at your needs_ |
| **scisola_tools/scisola.sql** | _the MySQL database schema of scisola database_ |


## INSTALLATION

#### Python
* You need to install these python libraries (some of them are already installed):
    + PyQt4 (4.8.4)
    + ObsPy (1.0.1)
    + matplotlib (1.5.1)
    + numpy (1.11.0)
    + multiprocessing (0.70a1)
    + MySQLdb (1.2.3)
    + psycopg2 (2.5.1)
    + logging (0.5.1.2)
    + distutils (2.7.6)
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

    Python language version: (2.7.4)

#### ISOLA
* You have to compile the ISOLA code by running the compile.sh but you need to have already installed the gfortran at your Linux OS. After running the script, 6 files will be created: gr_xyz, elemse, isola12c, norm12c, dsretc, kagan.
Try the new ISOLA code `scisola_tools/ISOLA17` by following the same procedure and point scisola settings to the ISOLA17 directory.

#### DATABASE
* In order to install database, you have to source the database `scisola_tools/scisola.sql`. Login by shell to mysql prompt by typing at the linux OS command prompt: `mysql -u root -p`.
After that, on mysql's shell prompt, type:

  `source scisola.sql;`

In case of error in database try the alternative database: `scisola_tools/scisola_alter.sql`.

## EXECUTION

If the entire installation process is completed.
You just execute the file scisola/scisola.py by running `python scisola.py`

***

## SCREENSHOTS
Login Screen:

![scisola_main_screen](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-database%20configuration.png)

Main Screen:

![scisola_main_screen](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-scisola.png)
![scisola_main_screen2](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-scisola-1.png)

Settings Screen:

![scisola_settings](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-Settings.png)
![scisola_settings-1](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-Settings-1.png)
![scisola_settings-2](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-Settings-2.png)
![scisola_settings-3](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-Settings-3.png)

Stations/Streams Screen:

![scisola_stations](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-stations.png)

Review Screen:

![scisola_review](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-review.png)
![scisola_review-1](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-review-1.png)
![scisola_review-2](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-review-8.png)
![scisola_review-3](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-review-9.png)
![scisola_review-4](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-review-10.png)
![scisola_review-5](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-review-11.png)
![scisola_review-6](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-review-6.png)
![scisola_review-7](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-review-7.png)

Search Screen:

![scisola_search](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/Screenshot-search.png)




#scisola2http

![scisola_search](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/1.png)
![scisola_search](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/2.png)
![scisola_search](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/3.png)
![scisola_search](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/4.png)
![scisola_search](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/5.png)
![scisola_search](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/6.png)
![scisola_search](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/7.png)
![scisola_search](https://github.com/nikosT/scisola/blob/master/scisola_tools/screenshots/8.png)
