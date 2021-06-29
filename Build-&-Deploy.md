# Requirements

The software runs on an Atlas 200DK board, which has `Python 3.7.5`, `ffmpeg` and the `pyACL` library installed.

### Python 3.7.5
The python version is checked in the `setup.sh` script. (See setup step below).

This scripts tests the versions of the default python3-interpreter and (if available) the interpreter at 

`/usr/local/python3.7.5/bin/python3.7`

(That is the location, python is installed to when following the _da-vinci-a-scaleable-architecture-for-neural-network-computing-v6.pdf_, page 103.)

### ffmpeg (4.1.3)
We follow the guide from the _da-vinci-a-scaleable-architecture-for-neural-network-computing-v6.pdf_, page 119.

We also need ffmpeg to support mp3, thus the installation process is different at one point: 

1) Install codecs: `sudo apt install libvpx-dev libmp3lame-dev libopus-dev libtheora-dev libvorbis-dev`

2) When running `configure`, additional flags are needed to enable the installed video- and audio-codecs: <br />
`./configure --enable-shared --enable-pic --enable-static --disable-yasm --enable-libmp3lame --enable-libopus --enable-libvpx --enable-libvorbis --enable-libtheora --enable-libx264 --enable-gpl --prefix=/home/HwHiAiUser/ascend_ddk/arm
`


### pyACL
To verify, that `pyACL` is available, one can run the script `scripts/check_acl_libary.sh`.

### OpenCV
OpenCV is automatically installed into the virtual environment, it doesn't have to be available system-wide.

<br />

# Setup
The script `scripts/setup.sh` sets up a virtual environment for python initially.

If the environment is set up already, it updates the dependencies. 

# Build
There is no explicit build step. It can be run directly after a successful setup.

# Test
To execute the tests, run the script `scripts/test.sh`.

<br />

# Run
The script `script/run.sh` starts the webservice and prints the URL. One can open it in the browser and start using the software.