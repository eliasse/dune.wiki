Welcome to the dune wiki!

### Cross-compiling with Visual Studio Code on a Ubuntu VM
1. Get toolchain for Raspberry Pi: https://github.com/raspberrypi/tools
2. Install C/C++ and CMake Tools extensions in VSC.
3. Run command CMake: Edit User-local CMake Kits in VSC
4. Add an entry pointing to the tools in the following fashion:

```json
{
    "name": "RPi",
    "compilers": {
      "C": "/home/parallels/ANKA/pi-tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/bin/arm-linux-gnueabihf-gcc",
      "CXX": "/home/parallels/ANKA/pi-tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/bin/arm-linux-gnueabihf-g++"
    },
    "keep": true
}
```

5. Open the DUNE root directory in VSC and open the CMakeLists file.
6. Select the new kit 'RPi' from the bottom panel with the tools symbol.
7. Try building the project, should work... 

### Making a package and moving it to Raspberry Pi
The build files should appear in dune/build. Go to the build directory in a terminal 
and run the command **make package**. A tarball with a name like **dune-2020.01.0-arm-32bit-linux-glibc-gcc4x.tar.bz2** is made.
Transfer the package to the RPi:
`scp dune-2020.01.0-arm-32bit-linux-glibc-gcc4x.tar.bz2 pi@192.168.1.xxx:~/`

### Running DUNE
`bin/dune -c configuration-file -p Simulation`

Example:
`bin/dune -c duck1 -p Simulation`

### Official DUNE Wiki
https://github.com/LSTS/dune/wiki


