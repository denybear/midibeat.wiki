# TinyUSB with midi host support
Install and build [midi USB host support for raspberry pico](https://github.com/rppicomidi/tinyusb).  

I am copying below the very good build information from: [rppicomidi's midi2usbhost readme](https://github.com/rppicomidi/midi2usbhost)

## Using the forked tinyusb library
The Pico SDK uses the main repository for tinyusb as a git submodule. Until the USB Host driver for MIDI is
incorporated in the main repository for tinyusb, you will need to use my forked version. This is how I do it.

1. If you have not already done so, follow the instructions for installing the Raspberry Pi Pico SDK in Chapter 2 of the 
[Getting started with Raspberry Pi Pico](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf)
document.
2. Set the working directory to the tinyusb library
```
cd [some directory where you installed the pico SDK]/lib/tinyusb
```
3. Create an "upstream" remote.
```
git remote add upstream https://github.com/hathach/tinyusb.git
```
4. Change the "origin" remote to point at my fork
```
git remote set-url origin https://github.com/rppicomidi/tinyusb.git
```
5. Get the code from my fork into your local repository
```
git fetch origin
```
6. Get the midihost branch code branch
```
git checkout -b midihost origin/midihost
```


# Building midibeat
## Get the project code
Clone the midibeat project to a directory at the same level as the pico-sdk directory.

```
cd [one directory above the pico-sdk directory]
git clone --recurse-submodules https://github.com/denybear/midibeat.git
```
## Command Line Build (skip if you want to use Visual Studio Code)
Enter this series of commands (assumes you installed the pico-sdk and the midibeat project in the $HOME/foo directory)

```
export PICO_SDK_PATH=$HOME/foo/pico-sdk/
cd $HOME/foo/midibeat
mkdir build
cd build
cmake ..
make
```
The build should complete with no errors. The build output is in the build directory you created in the steps above.

