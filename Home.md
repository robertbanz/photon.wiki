# What is this?
This is a collection of software required to run Photon, the original LaserTag game. While the hardware is from 1985, this software runs on reasonably modern off-the-shelf hardware. However, the following specialty hardware is required:

* Photon PODs. GR21 or later ROMs.
* A Photon Central Radio and interface cable. (TODO: provide serial pinout)
* An serial-to-IRDA transceiver, such as [this](http://www.amazon.com/RS232-Serial-Receptor-Infrared-Adapter/dp/B006ZF1O7W)

# The Components
## Game Computer Software (_bin/main_)
The center of everything. It runs the game and keeps score.

## cr_daemon (_bin/cr_daemon_)
Implements a network protocol that interfaces with the central radio via a custom kernel driver.

## et (_bin/et_)
The entry terminal. This is the primary user interface to the system.

## cgdisplay & pgdisplay (_bin/cgdisplay and bin/pgdisplay_)
These programs provide for current game scores (cgdisplay) and previous game scores (pgdisplay).

## The Database (postgres)
The Photon software uses Postgresql to store database and game state. All of the above components (except for the cr_daemon) use it for durable storage.

# Platform Requirements
All of these components (with exception of cr_daemon) will run on any modern UNIX-like operating system. It was originally developed for FreeBSD, and some functionality expects BSD-like interfaces (such as the Game Computer's sound mixer controls). But the important requirements are software:
* tcl8.6 / wish8.6
* libpgtcl
* tcllib
* libtk-img
* mplayer
* tclx
* postgres

## Requirements for the cr_daemon
The CR daemon has some special needs, as it's job is to interface with a kernel module written for FreeBSD 2.2.x that provides for the specific timing requirements for the time-division-multiplexed communications with the central radio. See the readme file in libsrc/cycldvr for more information on setting this up.
TODO: This needs more documentation.



